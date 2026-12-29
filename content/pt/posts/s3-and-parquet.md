---
title: "Por que os novos bancos de dados analíticos escolhem S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "Muitos bancos de dados analíticos modernos, bancos de séries temporais e backends de observabilidade escolhem armazenamento de objetos (protocolo S3) com Apache Parquet. Este artigo explica os três gargalos do armazenamento próprio tradicional, o que S3 e Parquet resolvem, o caminho típico de leitura e escrita em motores voltados para armazenamento de objetos e os limites dessa combinação em latência, arquivos pequenos e buscas pontuais."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## Em uma frase

Muitos bancos de dados analíticos modernos, bancos de séries temporais e backends de logs, traces e wide events usam armazenamento de objetos (protocolo S3) combinado com Apache Parquet na base. O motivo é direto: as duas partes mais caras e difíceis de manter em um banco de dados — persistência durável e formato de arquivo em disco — já têm padrões maduros e amplamente adotados. Usar o que já funciona libera o time para focar em buffer de escrita, índices, cache e motor de consultas.

Com isso, os dados ficam direto em um armazenamento de objetos barato e elástico, os nós de computação operam como camada de execução sem estado e os arquivos deixam de ficar presos a um único banco.

## Por que o armazenamento próprio sofre em escala

Antigamente, construir um banco distribuído analítico ou de observabilidade costumava significar cuidar da própria camada de armazenamento: anexar SSDs locais ou volumes em bloco na nuvem em cada nó, implementar sharding, replicação e recuperação de falhas e definir um formato proprietário de arquivo em disco.

Com volumes pequenos isso funciona sem sustos. Quando os dados chegam à casa dos terabytes ou petabytes, três problemas passam a pesar cada vez mais:

- **Armazenamento e computação acoplados fazem o custo subir junto com os dados frios**. Estender a retenção de 7 para 90 dias raramente se resolve apenas plugando mais discos; na prática exige adicionar nós inteiros com CPU e memória, deixando boa parte da computação parada só para segurar histórico que quase ninguém lê.
- **Carga operacional pesada**. Nó fora do ar exige reconstruir réplicas; escalar para cima ou para baixo envolve mover terabytes de shards; replicar entre zonas consome banda e abre espaço para split-brain. Muitas vezes a equipe gasta mais energia garantindo que os dados continuem intactos no disco do que melhorando as consultas.
- **Dados presos em formatos proprietários**. Depois que os registros entram nos arquivos privados de um motor, outras ferramentas analíticas, jobs em lote ou scripts de auditoria não conseguem lê-los diretamente, obrigando a manter pipelines de exportação e uma segunda cópia.

Em observabilidade, esse cenário aparece com ainda mais força. Logs, traces e [wide events](/pt/posts/wide-events/) chegam em volume alto, com dezenas ou centenas de campos por registro. A maior parte nunca mais será aberta depois de gravada, mas na hora de investigar um incidente ou revisar o [SLO](/pt/posts/service-level-objectives/) mensal, o time precisa varrer qualquer combinação de dimensões de alta cardinalidade em segundos. Manter dezenas de dias de histórico em um cluster inteiro de disco local torna a conta difícil de sustentar.

## Por que S3 (armazenamento de objetos)

Ninguém adota armazenamento de objetos por velocidade pura. Pelo contrário: a latência de uma requisição isolada fica em dezenas de milissegundos, arquivos não aceitam edição no local e não existe semântica POSIX. A escolha acontece por três motivos mais fundamentais:

**1. Custo baixo e alta durabilidade já resolvidos.** Cobra-se pelo volume efetivamente armazenado, sem precisar reservar discos vazios para picos, com custo mensal por GB que costuma ser uma fração — às vezes um décimo — do armazenamento em bloco em nuvem. Erasure coding entre zonas, múltiplas réplicas e troca de discos com falha ficam por conta da camada inferior, poupando o banco da parte mais delicada de replicação distribuída e rebalanceamento.

**2. Computação realmente sem estado.** Quando a única fonte da verdade está no armazenamento de objetos, os nós de computação não carregam terabytes de estado local. Em picos de consulta, dá para subir rapidamente um grupo de nós para varrer dados em paralelo e reduzir para uma escala mínima nos períodos calmos; se uma máquina cai, basta subir outra sem esperar horas para reconstruir réplicas.

**3. Throughput alto sobre uma interface universal.** Chamar armazenamento de objetos de "lento" costuma misturar latência por requisição com throughput agregado. Redes modernas em nuvem entregam dezenas a centenas de Gbps. O artigo da VLDB 2023 *Exploiting Cloud Object Storage for High-Performance Analytics* mostrou que, com alta concorrência e leituras de blocos grandes por intervalo, motores analíticos consultando direto do armazenamento de objetos atingem throughput próximo ao de data warehouses com cache em SSD local. Além disso, a API S3 virou padrão comum em nuvens públicas, nuvens privadas e data centers próprios: escrever contra `PUT`, `GET` e `Range GET` permite rodar em ambientes diferentes sem retrabalho.

## Por que Parquet

Só o armazenamento de objetos não basta. Jogar JSON bruto ou logs em texto direto no S3 barateia o espaço, mas obriga toda consulta a baixar lotes inteiros de arquivos e fazer parse linha por linha, esgotando rede e CPU.

O Apache Parquet resolve como ler o mínimo necessário de um armazenamento de alta latência e processar rápido o que foi lido. A estrutura geral de um arquivo Parquet é esta:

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

Esse layout traz quatro ganhos diretos em cima de armazenamento de objetos:

- **Poda de colunas com HTTP `Range GET`**. Consultas analíticas costumam usar só três ou quatro campos dentre 80 (como tempo, código de status, canal e duração). O motor lê primeiro o Footer no final do arquivo para descobrir os offsets em bytes das colunas desejadas e busca só esses trechos via `Range GET`; as outras dezenas de colunas nem trafegam na rede. Em [wide events](/pt/posts/wide-events/) com muitos campos, a economia de banda é grande.
- **Alta taxa de compressão, reduzindo armazenamento e leitura ao mesmo tempo**. Valores da mesma coluna têm o mesmo tipo e repetição local alta. Codificação por dicionário (Dictionary), RLE (run-length encoding) e Delta combinadas com Zstd ou Snappy costumam reduzir eventos estruturados para cerca de um décimo do JSON original.
- **Estatísticas para pular blocos inteiros (Predicate Pushdown)**. O Footer e o Page Index guardam mínimo, máximo e contagem de nulos de cada Row Group e Page, além de Bloom filters opcionais. Ao filtrar por janela de tempo, código de status ou nome de serviço, ler o Footer já basta para descartar grande parte dos blocos sem baixá-los.
- **Formato aberto e propício à execução vetorizada**. Dados colunares decodificados entram direto em formatos colunares em memória (como Apache Arrow) e aproveitam instruções SIMD da CPU para agregar em lote, sem montar objetos linha a linha. Como a especificação é pública, jobs offline e outros motores conseguem ler os mesmos arquivos sem passar por um único sistema.

## As quatro camadas que transformam isso em um banco de dados

S3 cuida da persistência de objetos grandes e imutáveis; Parquet cuida do layout colunar em arquivo. Juntos, porém, eles ainda não formam um banco de dados — não resolvem escrita em tempo real, acúmulo de arquivos pequenos, consistência transacional entre vários arquivos nem latência de consultas quentes. Arquiteturas modernas orientadas a armazenamento de objetos (Object-Storage-First, também chamadas de Zero-Disk) costumam adicionar quatro camadas por cima:

```text
Fluxo de escrita (OTLP / SQL / Batch)
        │
        ▼
  Nós de ingestão (buffer em memória + WAL em disco/objetos)
        │  Agrupar em lote, ordenar, codificar por coluna e enviar via PUT
        ▼
  ┌──────────────────────────────────────────────────────────┐
  │            Armazenamento de objetos (API S3)             │
  │    Arquivos Parquet imutáveis + Manifesto (Manifest)     │
  └───────────────┬──────────────────────────────────┬───────┘
                  │ Compactação em segundo plano     │ Range GET (por coluna/bloco)
                  ▼                                  ▼
     Mesclar arquivos pequenos / expirar    Nós sem estado (+ cache NVMe/RAM local)
```

1. **Buffer de escrita e WAL**: registros novos não vão um a um para o S3. Os nós de ingestão acumulam lotes em memória por tempo ou partição e gravam um write-ahead log (WAL — em muitas arquiteturas recentes, pequenos lotes de WAL também vão direto para armazenamento de objetos de baixa latência ou uma camada leve de log) para evitar perda. Quando o lote atinge um limite de tamanho ou tempo, vira um arquivo Parquet gravado em um único `PUT`.
2. **Compactação em segundo plano (Compaction)**: flushes frequentes geram muitos arquivos Parquet pequenos, o que degrada varreduras e aumenta a conta de requisições de API. Tarefas em segundo plano mesclam de forma assíncrona esses arquivos picados em arquivos maiores, de dezenas a centenas de MB, reordenando por dimensões quentes como tempo e nome do serviço para melhorar a filtragem por Min/Max e removendo dados expirados.
3. **Manifesto de metadados e snapshots (Manifest / Catalog)**: o armazenamento de objetos não oferece transações entre múltiplos arquivos. O banco mantém um manifesto (ou adota um formato aberto de tabela, como Apache Iceberg) registrando quais arquivos Parquet fazem parte do snapshot válido atual e quais intervalos cada um cobre. Depois de gravar os arquivos, atualiza o manifesto atomicamente para que toda leitura veja um estado consistente.
4. **Disco local reduzido a cache somente leitura**: nós de consulta continuam usando NVMe local e memória para guardar blocos quentes e Footers em cache, mas o disco local deixa de guardar a única cópia dos dados. Se acerta o cache, responde em menos de um segundo; se o nó reinicia ou precisa ser trocado, busca na origem no S3, simplificando bastante a operação.

Comparando as duas abordagens lado a lado:

| Dimensão | Arquitetura tradicional em disco local / bloco | Arquitetura desacoplada S3 + Parquet |
|---|---|---|
| Armazenamento e computação | Fortemente acoplados; aumentar espaço costuma exigir mais computação | Desacoplados; nós de consulta escalam conforme a demanda |
| Durabilidade e réplicas | Banco gerencia sharding, réplicas e recuperação de falhas | Delegadas à camada de armazenamento de objetos |
| Custo de retenção longa | Alto; costuma separar cluster quente e arquivo frio difícil de consultar | Baixo; dezenas de dias ou anos ficam na mesma camada, sempre consultáveis |
| Arquivos e ecossistema | Formato proprietário preso a um único motor | Formato colunar aberto, legível direto por vários motores |
| Principais desafios | Escala lenta e rebalanceamento pesado em quedas de nó | Controle de arquivos pequenos, visibilidade de escrita, índices pontuais e custo de API |

## Um exemplo concreto

Voltemos ao serviço de pagamentos dos artigos anteriores.

O fluxo de pagamentos gera diariamente vários TB de [wide events](/pt/posts/wide-events/) e spans de trace via [OpenTelemetry](/pt/posts/open-telemetry/). Os dashboards do dia a dia olham quase sempre os últimos 15 minutos, mas ao investigar falhas de borda ou fazer uma revisão trimestral, a equipe precisa puxar detalhes de erro de 25 dias atrás filtrando por `tenant.id`, `service.version` e `payment.channel` — exatamente o detalhamento em dimensões arbitrárias descrito em [O Que É Observabilidade](/pt/posts/what-is-observability/).

Antes, com um cluster de SSDs locais, o orçamento costumava limitar a retenção quente a 7 dias; o restante era apagado ou compactado em arquivo frio. Quando era preciso consultar algo de 25 dias atrás, só a restauração dos dados já levava meia hora ou várias horas.

Com um backend baseado em S3 + Parquet:

1. O Collector envia wide events e spans para os nós de ingestão, que ordenam os dados em memória por `service.name` e tempo e gravam um arquivo Parquet no armazenamento de objetos a cada algumas dezenas de segundos, com cerca de um décimo do tamanho do JSON original; a compactação em segundo plano junta os arquivos menores em blocos de centenas de MB.
2. Nas consultas rotineiras da última uma ou duas horas e durante incidentes ao vivo, os blocos quentes acertam a memória e o cache NVMe local dos nós de consulta, com resposta muito próxima à de um cluster em disco local.
3. Para investigar erros 502 da versão `2.4.1` em determinado canal há 25 dias, o motor consulta o Manifesto para achar os arquivos Parquet daquele dia, lê os Footers para descartar Row Groups sem 502 ou sem essa versão e dispara `Range GET` em paralelo trazendo só quatro campos (`timestamp`, `tenant.id`, `downstream.duration.ms` e `error.type`), entregando o resultado em segundos.
4. Consultar algo de 5 minutos atrás ou de 60 dias atrás passa pelo mesmo ponto de entrada e pelo mesmo conjunto de dados, sem migração quente/fria nem descongelamento manual.

## Custos e limites que não dá para ignorar

Essa arquitetura está se tornando comum, mas está longe de servir para tudo. Antes de escolher e implementar, cinco restrições concretas precisam entrar na conta:

- **Não serve para atualizações frequentes de linha única nem OLTP em milissegundos**. Armazenamento de objetos não permite alterar arquivos no local e Parquet foi feito para leitura e escrita em lote de arquivos imutáveis. Para dezenas de milhares de débitos de saldo por segundo, mudanças pontuais de estado e transações estritas, bancos OLTP orientados a linhas continuam insubstituíveis. Tentar atualizar linhas individuais com frequência em Parquet obriga a gravar arquivos de remoção (*delete files*) sem parar, fazendo a amplificação de leitura e o custo de compactação saírem do controle.
- **Arquivos pequenos derrubam o desempenho e inflam a conta de API**. Se os lotes de flush forem pequenos demais, ou se os diretórios forem particionados simultaneamente por dezenas de milhares de tenants, o armazenamento de objetos enche rapidamente de arquivos de poucos KB. Além de a varredura ficar muito mais lenta, o custo por quantidade de requisições `PUT`, `GET` e `LIST` pode passar o próprio custo de armazenamento.
- **Visibilidade em tempo real e picos de latência de cauda**. Agrupar em lote introduz um atraso de alguns segundos até dezenas de segundos para o dado entrar em Parquet. Se o dado precisa aparecer na consulta em menos de dois segundos após a escrita, o motor precisa mesclar na hora da consulta os dados quentes ainda em memória/WAL com o histórico em Parquet no S3, o que aumenta bem a complexidade. Além disso, o armazenamento de objetos apresenta picos esporádicos na casa das centenas de milissegundos; dashboards de produção e consultas concorrentes dependem de cache local, pré-leitura ou requisições redundantes (*hedged requests*), além de isolar a compactação em segundo plano para que ela não dispute CPU e banda com as consultas.
- **Buscas pontuais de alta cardinalidade precisam de índices extras**. Min/Max poda muito bem campos ordenados como timestamps, mas quase não ajuda em identificadores aleatórios como `trace_id`, `order.id` ou `user.id` — o intervalo entre mínimo e máximo de quase todo Row Group acaba cobrindo o ID procurado. Para buscar por `trace_id` em milissegundos, ainda é preciso planejar chaves de ordenação, usar Bloom filters ou manter índices invertidos ou secundários.
- **Custo de tráfego entre regiões passa despercebido com facilidade**. Armazenamento de objetos só sai barato quando os nós de computação e o bucket ficam na mesma região; puxar grandes volumes de dados entre regiões pode transformar a taxa de saída de rede na maior parte da fatura.

Na hora de avaliar opções, três pontos já filtram a maior parte das decisões: verificar se a carga é majoritariamente de escrita por adição com varreduras e agregações por intervalo; checar se a retenção é longa o suficiente (manter só 3 dias de dados quentíssimos totalmente em memória traz pouco ganho com armazenamento de objetos); e confirmar se o sistema realmente usa um formato aberto de tabela em vez de usar o S3 como disco comum enquanto tranca metadados e índices em formato proprietário.

## Equívocos comuns

- **"S3 tem dezenas de milissegundos de latência, então a consulta vai ser lenta"**. Um `GET` isolado realmente perde para um NVMe local, mas consultas analíticas dependem do throughput agregado após poda e da taxa de acerto do cache. Com descarte de blocos pelo Footer, `Range GET` por coluna, leitura concorrente e cache local, respostas em menos de um segundo ou poucos segundos são comuns.
- **"Jogar JSON direto no S3 já economiza, para que complicar com Parquet"**. Guardar JSON realmente custa pouco, mas sem poda de colunas, com compressão baixa e sem estatísticas por bloco, cada consulta baixa e desserializa arquivos inteiros de texto. O que se economiza em disco se perde em tempo de varredura e poder computacional.
- **"Migrar para armazenamento de objetos sai sempre mais barato que disco local"**. Isso só vale com arquivos em tamanho saudável, cache eficiente e computação na mesma região do armazenamento. Arquivos pequenos fora de controle ou dashboards sem cache relendo o S3 a cada minuto podem gerar mais gasto com API e computação do que um cluster em disco local.
- **"Usar Parquet acaba com o aprisionamento a fornecedor"**. O formato de arquivo aberto cobre só a camada mais baixa. Se o protocolo de escrita, o catálogo de metadados, os índices secundários e o dialeto de consulta forem proprietários, migrar continua trabalhoso. O que reduz aprisionamento de verdade é combinar formato de arquivo aberto, formato de tabela aberto e protocolos padrão de entrada (como OTLP em observabilidade).

## Resumo

A migração dos bancos de dados analíticos modernos para S3 + Parquet reflete, no fundo, uma divisão de responsabilidades tornada possível por infraestrutura madura: o armazenamento de objetos assume a base barata e de alta durabilidade, e o Parquet assume a camada de arquivo com poda de colunas, alta compressão e descarte por bloco. Apoiados nessas duas peças, os bancos deixam de carregar a complexidade do armazenamento distribuído, escalam a computação conforme o volume de consultas e permitem manter dezenas de terabytes de wide events e traces online e consultáveis a custo viável. Ainda assim, o controle de arquivos pequenos, a integração com dados quentes em tempo real, os índices para busca pontual de alta cardinalidade e a fronteira com OLTP não somem — e, na prática, o que define se um sistema funciona bem são justamente essas camadas construídas em cima de S3 e Parquet.

## Leitura recomendada

- [Documentação oficial do Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [Documentação oficial do Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentação oficial do Apache Iceberg — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
