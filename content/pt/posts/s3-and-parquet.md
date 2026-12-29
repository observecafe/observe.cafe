---
title: "Por que os novos bancos de dados analíticos escolhem S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "Cada vez mais bancos de dados analíticos, motores de séries temporais e backends de observabilidade convergem para armazenamento de objetos (protocolo S3) combinado com Apache Parquet. Este artigo explica por que o armazenamento acoplado sofre em escala, o que S3 e Parquet oferecem, como funciona uma arquitetura orientada a armazenamento de objetos e quais são seus limites reais."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## Em uma frase

Os novos bancos de dados analíticos, motores de séries temporais e backends de logs, traces e wide events convergem para armazenamento de objetos (protocolo S3) com Apache Parquet por um motivo direto: eles delegam as duas partes mais caras e difíceis de manter de um banco — persistência durável e formato de arquivo em disco — a padrões de fato, deixando o motor focado em buffer de escrita, índices, cache e execução de consultas.

Isso vai além de economizar em disco. Trata-se de uma mudança no centro de gravidade da arquitetura: os dados vivem nativamente em um armazenamento de objetos barato e elástico, os nós de computação se tornam workers sem estado que escalam sob demanda, e os arquivos deixam de ficar presos a um único motor.

## Por que o armazenamento tradicional sofre em escala

Historicamente, construir um banco distribuído analítico ou de observabilidade significava construir uma camada de armazenamento própria: anexar SSDs locais ou volumes de bloco em nuvem a cada nó, implementar sharding, replicação e failover por conta própria, e desenhar um formato binário proprietário.

Em pequena escala isso funciona bem. Ao chegar a terabytes ou petabytes, três tensões surgem rapidamente:

- **Armazenamento e computação acoplados inflam a conta**. Aumentar a retenção de 7 para 90 dias raramente significa apenas adicionar discos; na prática exige adicionar nós inteiros com CPU e memória, pagando computação ociosa para guardar dados frios que quase ninguém consulta.
- **A sobrecarga operacional permanece alta**. Quando um nó cai é preciso reconstruir réplicas; escalar para cima ou para baixo envolve mover terabytes de shards; replicação entre zonas consome banda e traz risco de split-brain. Boa parte do esforço do time acaba gasta em manter bytes seguros no disco em vez de acelerar consultas.
- **Dados presos em formatos proprietários**. Depois que os dados caem nos arquivos privados de um motor, outras ferramentas analíticas, jobs em lote ou scripts de auditoria não conseguem lê-los diretamente, forçando pipelines de exportação e cópias duplicadas.

Na observabilidade, esse conflito é ainda mais forte. Logs, traces distribuídos e [wide events](/pt/posts/wide-events/) chegam em alto volume e com dezenas ou centenas de campos por registro. Mais de 95% podem nunca ser abertos depois da ingestão, mas durante um incidente ou na revisão mensal de [SLO](/pt/posts/service-level-objectives/) a equipe ainda precisa consultar qualquer combinação de dimensões de alta cardinalidade em segundos. Sustentar todo esse histórico em clusters caros de disco local rapidamente se torna inviável.

## Por que S3 (armazenamento de objetos)

Ninguém escolhe armazenamento de objetos por ser rápido. Pelo contrário: a latência por requisição fica em dezenas de milissegundos, arquivos não podem ser alterados no local e não há semântica POSIX. Ele vence por três propriedades de engenharia mais profundas.

**1. Uma ordem de grandeza mais barato, com durabilidade embutida.** Você paga apenas pelos bytes armazenados, sem provisionar discos para o pico, por uma fração do custo mensal por GB de volumes em bloco na nuvem. Erasure coding entre zonas, replicação e troca de hardware ficam sob responsabilidade da camada inferior, poupando o banco de manter uma engenharia complexa de consenso e rebalanceamento para persistência.

**2. Separação real entre armazenamento e computação.** Quando a fonte única da verdade está no armazenamento de objetos, os nós de computação deixam de carregar terabytes de estado. Em picos de consulta, nós sem estado sobem em segundos para varrer dados em paralelo e reduzem de volta no período calmo; se um nó morre, basta substituí-lo sem esperar horas de reconstrução.

**3. Alto throughput agregado sobre um protocolo universal.** Muitos descartam armazenamento de objetos como "lento" por confundir latência com throughput. Redes modernas em nuvem entregam dezenas a mais de 100 Gbps; o artigo da VLDB 2023 *Exploiting Cloud Object Storage for High-Performance Analytics* mostrou que, usando leituras grandes e altamente concorrentes, motores analíticos lendo direto do armazenamento de objetos se aproximam do throughput de data warehouses com cache em SSD local. Ao mesmo tempo, a API S3 virou padrão de fato em nuvens públicas, privadas e data centers próprios — desenvolver sobre `PUT`, `GET` e `Range GET` permite rodar em quase qualquer ambiente.

## Por que Parquet (formato de arquivo colunar)

Só S3 não basta. Jogar JSON bruto ou logs de texto direto no armazenamento de objetos barateia o espaço, mas toda consulta precisa baixar arquivos inteiros e fazer parse linha a linha, estourando rede e CPU.

O Apache Parquet resolve a outra metade: ler o mínimo possível e varrer rápido por cima de um armazenamento de latência alta. Um arquivo Parquet se organiza aproximadamente assim:

```text
+-------------------------------------------------------+
| Magic Number ("PAR1")                                 |
+-------------------------------------------------------+
| Row Group 1                                           |
|   ├── Column A Chunk (Page 1, Page 2, ...)            |
|   ├── Column B Chunk (Page 1, Page 2, ...)            |
|   └── Column C Chunk (Page 1, Page 2, ...)            |
+-------------------------------------------------------+
| Row Group 2                                           |
|   ├── Column A Chunk ...                              |
|   └── ...                                             |
+-------------------------------------------------------+
| Footer Metadata                                       |
|   ├── Definição do schema                             |
|   ├── Offsets em bytes por Row Group / Column Chunk   |
|   └── Estatísticas (Min / Max / Nulls) + Bloom Filter |
+-------------------------------------------------------+
| Footer Length (4 bytes) | Magic Number ("PAR1")       |
+-------------------------------------------------------+
```

Quatro características desse layout combinam perfeitamente com armazenamento de objetos:

- **Poda de colunas junto com HTTP `Range GET`**. A maioria das consultas usa apenas três ou quatro colunas dentre oitenta (timestamp, status, canal e duração). O motor lê o Footer no fim do arquivo para obter os offsets exatos dessas colunas e busca apenas esses intervalos de bytes com `Range GET`, sem trafegar o resto pela rede. Para [wide events](/pt/posts/wide-events/) cheios de atributos, encaixa sob medida.
- **Alta compressão que reduz espaço e banda ao mesmo tempo**. Valores da mesma coluna têm o mesmo tipo e alta repetição local, fazendo codificação por dicionário, RLE (run-length encoding) e delta funcionarem muito bem antes mesmo de Zstd ou Snappy. Eventos estruturados em Parquet costumam encolher para cerca de um décimo do JSON original, cortando ao mesmo tempo a conta de armazenamento e o volume transferido nas consultas.
- **Estatísticas embutidas para poda de blocos (predicate pushdown)**. O Footer e o Page Index guardam mínimo, máximo e contagem de nulos de cada Row Group e Page, além de Bloom filters opcionais. Ao filtrar por janela de tempo, código de status ou serviço, ler o Footer já elimina a maior parte dos blocos sem baixar seus dados.
- **Padrão aberto e execução vetorizada**. O layout colunar conversa direto com formatos colunares em memória (como Apache Arrow) e instruções SIMD de CPU, permitindo agregar lotes sem converter linha por linha em objetos. Por ser aberto, os mesmos arquivos servem ao motor de consultas em tempo real e podem ser lidos por jobs offline ou scripts sem aprisionamento.

## Juntando as duas peças: a arquitetura orientada a armazenamento de objetos

O S3 cuida da persistência barata de grandes objetos imutáveis e o Parquet da organização colunar eficiente, mas nenhum dos dois resolve sozinho escrita em tempo real, explosão de arquivos pequenos, consistência transacional ou latência de consultas quentes. Arquiteturas modernas orientadas a armazenamento de objetos (muitas vezes chamadas de *zero-disk*) normalmente acrescentam quatro camadas:

```text
Fluxo de escrita (OTLP / SQL / Batch)
        │
        ▼
  Nós de ingestão (buffer em memória + WAL em disco/objetos para durabilidade)
        │  Agrupar, ordenar, codificar por coluna e enviar via PUT periódico
        ▼
  ┌──────────────────────────────────────────────────────────┐
  │            Armazenamento de objetos (API S3)             │
  │    Arquivos Parquet imutáveis + Manifesto (Manifest)     │
  └───────────────┬──────────────────────────────────┬───────┘
                  │ Compactação em segundo plano     │ Range GET (por coluna/bloco)
                  ▼                                  ▼
     Mesclar arquivos pequenos / expirar    Nós sem estado (+ cache NVMe/RAM local)
```

1. **Buffer de escrita e WAL**: Registros novos não vão um a um para o S3. Os nós de ingestão acumulam lotes em memória por tempo ou partição e gravam em um WAL (cada vez mais também persistido em pequenos lotes no próprio armazenamento de objetos de baixa latência ou em uma camada leve de log) para garantir durabilidade. Ao atingir um limite de tamanho ou tempo, o lote vira um Parquet enviado em um único `PUT`.
2. **Compactação em segundo plano (Compaction)**: Flushes frequentes geram muitos arquivos Parquet pequenos, prejudicando varreduras e inflando custos de API. Workers sem estado mesclam de forma assíncrona esses arquivos em blocos bem dimensionados (dezenas a centenas de megabytes), reordenando por tempo e dimensões quentes para melhorar a poda Min/Max e removendo dados expirados.
3. **Manifesto de metadados e camada transacional**: Como o armazenamento de objetos não oferece transações nativas entre vários arquivos, o banco mantém um manifesto leve — ou adota uma especificação aberta de tabela como o Apache Iceberg — listando quais arquivos Parquet compõem o snapshot atual e quais intervalos cobrem. Concluída a escrita, o manifesto é atualizado atomicamente e leitores sempre enxergam um snapshot consistente.
4. **Disco local rebaixado a puro cache**: Nós de consulta continuam usando NVMe e RAM locais para manter em cache blocos quentes e Footers, mas o disco local deixa de guardar a única cópia dos dados. Cache hit responde em sub-segundo; se um nó reinicia ou é trocado, basta recarregar do S3 sem o peso operacional de recuperação de armazenamento.

Colocados lado a lado, o contraste fica evidente:

| Dimensão | Armazenamento local / bloco tradicional | Arquitetura desacoplada S3 + Parquet |
|---|---|---|
| Armazenamento e computação | Acoplados; aumentar capacidade costuma exigir mais nós | Totalmente desacoplados; nós de consulta escalam sob demanda |
| Durabilidade e réplicas | Gerenciadas pelo banco (sharding, réplicas, failover) | Delegadas à camada de armazenamento de objetos |
| Custo de retenção longa | Alto; costuma forçar cluster quente + arquivo frio não consultável | Baixo; meses ou anos permanecem consultáveis na mesma camada |
| Formato e ecossistema | Arquivos proprietários presos a um único motor | Formato colunar aberto compartilhável entre motores |
| Principais desafios | Escala lenta e rebalanceamento pesado em falhas | Arquivos pequenos, visibilidade de escrita, índices pontuais e custos de API |

## Olhando pela observabilidade: um exemplo concreto

Voltemos ao serviço de pagamentos dos artigos anteriores.

Todo dia, o fluxo de pagamentos emite vários terabytes de [wide events](/pt/posts/wide-events/) e Spans via [OpenTelemetry](/pt/posts/open-telemetry/). Dashboards de plantão acompanham principalmente os últimos 15 minutos, mas em um incidente difícil ou revisão trimestral o time precisa investigar falhas de 25 dias atrás filtrando por `tenant.id`, `service.version` e `payment.channel` específicos — exatamente a investigação ad hoc em qualquer dimensão descrita em [O Que É Observabilidade](/pt/posts/what-is-observability/).

Em um cluster tradicional de SSDs locais, o orçamento costuma limitar a retenção quente a 7 dias; o restante é descartado ou compactado em arquivo frio, e consultar dados de 25 dias atrás exige esperar meia hora ou horas para reidratar.

Com um backend S3 + Parquet, o caminho fica bem mais direto:

1. Os Collectors enviam wide events e Spans para a ingestão, que agrupa e ordena por `service.name` e timestamp, gravando arquivos Parquet a cada algumas dezenas de segundos em cerca de um décimo do tamanho do JSON bruto; a compactação em segundo plano os une em blocos de centenas de megabytes.
2. Consultas diárias da última uma ou duas horas acertam o cache local de RAM e NVMe dos nós de consulta, com experiência praticamente igual à de um cluster em disco local.
3. Quando surge a necessidade de investigar erros 502 da versão `2.4.1` em um canal específico de 25 dias atrás, o motor consulta o manifesto para localizar os arquivos Parquet daquele dia, lê os Footers para pular Row Groups sem 502 ou sem a versão `2.4.1` e dispara `Range GET` em paralelo buscando só quatro colunas (`timestamp`, `tenant.id`, `downstream.duration.ms` e `error.type`), retornando em segundos.
4. Consultar dados de 5 minutos atrás ou de 60 dias atrás usa a mesma interface e o mesmo conjunto de dados, sem migração quente/fria nem restauração manual.

## Não é bala de prata: custos e limites reais

A combinação se espalhou rápido, mas carrega cinco limites objetivos que precisam entrar na conta antes de adotar:

- **Inadequado para atualizações frequentes por linha e OLTP de milissegundos**. Armazenamento de objetos é imutável e Parquet é colunar em lote. Se a carga executa dezenas de milhares de atualizações pontuais por segundo com transações estritas, bancos OLTP orientados a linhas continuam insubstituíveis. Atualizar linhas individuais com frequência sobre Parquet acumula arquivos de remoção (*delete files*) e faz a amplificação de leitura e a compactação saírem do controle.
- **Armadilha de arquivos pequenos e custo de requisições API**. Gravar lotes pequenos demais — ou particionar em excesso por dezenas de milhares de tenants ao mesmo tempo — entope o armazenamento de objetos com arquivos de poucos kilobytes. O desempenho de scan despenca e a cobrança de `PUT`, `GET` e `LIST` pode superar o custo do próprio espaço armazenado.
- **Latência de visibilidade e cauda de latência**. Agrupar em lote implica um atraso de alguns segundos até o dado chegar ao Parquet. Oferecer visibilidade quase em tempo real exige unir na hora da consulta os buffers ainda em memória/WAL com o histórico no S3, aumentando a complexidade. Além disso, o armazenamento de objetos tem picos esporádicos de centenas de milissegundos, exigindo cache local, prefetch ou requisições redundantes (*hedged requests*).
- **Buscas pontuais de alta cardinalidade exigem índices extras**. Estatísticas Min/Max podam muito bem campos ordenados como timestamps, mas quase não ajudam em campos aleatórios como `trace_id`, `order.id` ou `user.id`, em que quase todo Row Group abrange o ID buscado. Consultas pontuais rápidas por `trace_id` ainda dependem de chaves de ordenação, Bloom filters ou índices invertidos secundários.
- **Tráfego entre regiões e custos de saída**. Armazenamento de objetos só fica barato quando computação e bucket estão na mesma região; puxar grandes varreduras entre regiões pode transformar transferência de rede na maior linha da fatura.

## Quatro critérios práticos para avaliação e adoção

Ao avaliar bancos de dados ou backends de observabilidade baseados em S3 + Parquet, quatro verificações ajudam a separar engenharia sólida de discurso de venda:

**1. Confira primeiro seu padrão de leitura e escrita.** Ingestão predominantemente de adição (*append-only*) com varreduras e agregações por tempo ou dimensões — logs, traces, métricas, wide events, analítica de eventos, data warehouses — é o ponto forte dessa arquitetura; atualizações concorrentes no local não são.

**2. Avalie retenção e proporção quente/frio.** Se o caso de uso só precisa manter 3 dias de dados quentíssimos em RAM, o ganho do armazenamento de objetos é limitado. Se precisa manter 30 dias, 90 dias ou anos consultáveis sob demanda, o desacoplamento traz grande ganho econômico.

**3. Teste cache, visibilidade de dados frescos e isolamento de compactação.** Não olhe só benchmarks de varredura fria. Verifique três coisas: se um registro escrito há 2 segundos já aparece na consulta, se a taxa de acerto do cache se sustenta sob dashboards concorrentes e se a compactação em segundo plano disputa CPU e rede com consultas em produção.

**4. Verifique se a abertura é real.** Dois sistemas podem rodar sobre S3 + Parquet e se comportar de formas opostas: um segue um formato aberto de tabela como Iceberg, com arquivos legíveis por outros motores; outro trata o S3 apenas como disco bruto por trás de metadados, índices e criptografia proprietários. Se reduzir aprisionamento faz parte do objetivo, confirme isso desde o início.

## Equívocos comuns

- **"S3 tem dezenas de milissegundos de latência, então consultar sempre será lento."** Latência e throughput são coisas diferentes. Um `GET` isolado é mais lento que NVMe local, mas poda via Footer, `Range GET` por coluna, leituras paralelas e cache local entregam com frequência consultas analíticas em sub-segundo ou poucos segundos.
- **"Jogar JSON puro no S3 já é barato; por que complicar com Parquet?"** JSON barateia o GB armazenado, mas empurra custo e demora para toda consulta: sem poda de colunas, com compressão baixa e sem estatísticas por bloco, cada leitura baixa e interpreta tudo. O Parquet é o que torna o armazenamento barato realmente consultável.
- **"S3 + Parquet vai substituir todos os bancos de dados."** Ele está remodelando bancos analíticos, séries temporais e backends de observabilidade, não bancos OLTP transacionais. Os padrões de acesso são fundamentalmente distintos e ambos continuarão coexistindo.
- **"Armazenamento de objetos é sempre mais barato que disco local."** Só quando o tamanho dos arquivos é saudável, o cache evita revarreduras repetitivas e computação e bucket ficam na mesma região. Arquivos minúsculos fora de controle ou dashboards sem cache relendo o S3 a cada minuto podem custar mais em API e computação do que discos locais.
- **"Usar Parquet elimina automaticamente o vendor lock-in."** O formato de arquivo aberto é só a camada de base. Se o protocolo de ingestão, o catálogo de metadados, os índices secundários e o dialeto de consulta forem proprietários, migrar ainda dá trabalho; reduzir aprisionamento exige formato aberto combinado com tabela aberta e protocolos padrão de ingestão (como OTLP na observabilidade).

## Resumo

Os novos bancos analíticos convergem para S3 + Parquet não por moda, mas por uma divisão natural de responsabilidades sobre uma infraestrutura de nuvem madura: o armazenamento de objetos transforma persistência barata, elástica e durável em utilitário base, e o Parquet transforma poda de colunas, alta compressão, estatísticas por bloco e interoperabilidade aberta em padrão de arquivo. Apoiar-se nesses dois blocos libera os motores do peso mais difícil do armazenamento distribuído, torna a camada de computação elástica e sem estado, e viabiliza manter dezenas de terabytes de wide events e traces online e consultáveis a um custo sustentável. Os limites continuam reais — controle de arquivos pequenos, visibilidade quase em tempo real, índices para buscas pontuais de alta cardinalidade e a fronteira com OLTP — e é justamente aí que se mede a solidez de cada motor.

## Leitura recomendada

- [Documentação oficial do Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [Documentação oficial do Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentação oficial do Apache Iceberg — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
