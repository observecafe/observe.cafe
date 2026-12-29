---
title: "Por que Arrow e DataFusion formam uma boa dupla"
date: 2026-12-29T13:00:00+08:00
draft: false
translationKey: arrow-and-datafusion
summary: "Depois de padronizar a persistência em S3 e Parquet, bancos de dados analíticos ainda enfrentam dois problemas: o custo de converter formatos em memória e o esforço de reescrever um motor de consultas do zero. Este artigo explica o papel de cada componente, mostra por que adotar Arrow como modelo interno no DataFusion reduz atrito da leitura ao transporte e aponta os limites práticos dessa combinação."
tags: [arrow, datafusion, storage, query-engine, observability]
categories: [deep-dive]
---

## Em uma frase

Apache Arrow é uma especificação de formato colunar em memória e de transporte que define como os dados ficam organizados na RAM e como são trocados diretamente entre componentes; Apache DataFusion é um motor de consultas embarcado escrito em Rust que adota o Arrow como modelo interno de dados desde o início.

Os dois funcionam bem juntos por dois motivos diretos: o DataFusion não precisa inventar um formato próprio em memória, passando lotes Arrow tanto entre seus operadores quanto nas interfaces de extensão; e o Arrow, acompanhado do DataFusion, deixa de ser apenas uma especificação de layout de memória e ganha parser SQL, otimizador de consultas e execução vetorizada multithread.

## O que ainda falta depois de padronizar o disco

No artigo anterior, [Por que os novos bancos de dados analíticos escolhem S3 + Parquet](/pt/posts/s3-and-parquet/), vimos que muitos bancos analíticos e backends de observabilidade delegaram a persistência para armazenamento de objetos e Parquet. Guardar bem os arquivos, porém, resolve só metade do trabalho. Na hora de transformar isso em um sistema consultável, surgem logo dois problemas pesados de engenharia.

O primeiro é o custo de converter formatos o tempo todo. Bancos tradicionais, frameworks analíticos e drivers de cliente usam estruturas próprias em memória: os dados são decodificados do arquivo para o formato interno do motor, convertidos de novo ao passar para um plugin externo ou para Python e empacotados linha por linha ao atravessar JDBC/ODBC até o cliente. Quando o volume cresce, boa parte da CPU vai embora em serialização e cópia, enquanto o filtro e a agregação propriamente ditos ficam com a menor parcela do tempo.

O segundo é a dificuldade de escrever um bom motor de consultas do zero. Parser SQL, checagem de tipos, poda de colunas, pushdown de predicados, reordenação de joins, escalonamento de pipelines multithread, limites de memória e spill para disco — cada peça exige trabalho pesado. Se cada equipe de banco de séries temporais, logs ou wide events reescrever tudo por conta própria, o projeto leva anos.

O Arrow ataca o primeiro problema; o DataFusion ataca o segundo.

## O papel de cada um

Separar bem a fronteira entre os dois ajuda a enxergar por que o encaixe é natural.

**Apache Arrow** não é banco de dados nem formato de arquivo em disco. Ele define como os dados ficam dispostos por coluna na memória, tendo como unidade básica o `RecordBatch` (um conjunto de arrays colunares `Array` com o mesmo número de linhas):

- Valores da mesma coluna ficam lado a lado em memória contígua, nulos são marcados em um bitmap separado e strings de tamanho variável usam um array de offsets junto com um buffer contínuo de bytes. Esse layout aproveita melhor o cache e permite que a CPU processe lotes inteiros com instruções SIMD, sem seguir ponteiros registro por registro como ocorre em objetos orientados a linhas.
- Quando dois componentes entendem o mesmo layout, trocar dados na mesma máquina entre linguagens ou processos diferentes (via C Data Interface ou memória compartilhada) exige apenas passar ponteiros e metadados, evitando cópias e desserialização.
- Na rede, o Arrow Flight e o Flight SQL usam gRPC para transmitir lotes Arrow em streaming, eliminando o empacotamento e desempacotamento linha a linha de protocolos como JDBC/ODBC.

**Apache DataFusion**, por sua vez, não é um banco pronto para subir isolado, mas uma biblioteca Rust de motor de consultas feita para ser embarcada. Ele nasceu dentro do próprio repositório do Apache Arrow e se tornou um projeto independente de topo da Apache em abril de 2024.

Sua principal diferença em relação a bancos monolíticos está na arquitetura aberta de extensões — o artigo da ACM SIGMOD 2024 *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* cataloga mais de uma dezena de pontos de extensão:

- `TableProvider` e `CatalogProvider` permitem expor arquivos Parquet, tabelas Iceberg, buffers em memória ou armazenamento próprio como tabelas lógicas;
- a abstração `ObjectStore` conecta direto com armazenamento de objetos compatível com S3 e com disco local;
- `OptimizerRule`, `PhysicalOptimizerRule` e `ExecutionPlan` permitem injetar pushdown para índices próprios, poda de partições ou operadores específicos nas fases de otimização e execução;
- há suporte a UDF/UDAF personalizadas e também é possível pular o SQL, traduzindo PromQL, buscas de log ou uma DSL própria diretamente em planos lógicos para o motor executar.

Somado ao fato de Rust não ter pausas de garbage collector e oferecer controle previsível de memória, o sistema hospedeiro pode embarcar o DataFusion no próprio processo e concentrar esforço no caminho de escrita, nos índices e nas regras do domínio.

## Por que os dois funcionam tão bem juntos

Muitos motores no mercado sabem importar e exportar Arrow, mas a ligação entre DataFusion e Arrow é mais estreita. A diferença aparece em três pontos.

**Primeiro: Arrow é o formato interno do DataFusion, não uma camada externa de adaptação.** Vários motores tradicionais adicionam compatibilidade convertendo sua estrutura interna para Arrow apenas na entrada e na saída, enquanto continuam executando operadores em formato privado — pagando uma conversão extra no meio. O DataFusion usa `RecordBatch` de ponta a ponta desde o início (`SendableRecordBatchStream`): Filter, HashAggregate, Sort e Join recebem e produzem exatamente a mesma estrutura, e o processamento chama diretamente os kernels vetorizados da biblioteca Arrow em Rust (`arrow-rs`).

**Segundo: o Arrow viabiliza de fato o modelo embarcado do DataFusion.** A proposta do DataFusion é deixar o sistema hospedeiro plugar fontes de dados, funções e operadores próprios. Se essas interfaces usassem tipos privados do motor, cada fronteira — conectar uma fonte externa, escrever uma agregação customizada ou enviar resultados para Python e serviços vizinhos — exigiria código de adaptação. Com `RecordBatch` como contrato único, qualquer ponto de extensão recebe lotes colunares padrão, e o resultado pronto sai direto por Arrow Flight ou atravessa para outra linguagem via C Data Interface.

**Terceiro: o ecossistema Rust fecha o caminho completo do S3 + Parquet até o cliente.** A biblioteca `parquet-rs`, do mesmo ecossistema Arrow em Rust, lê blocos de colunas e decodifica diretamente para `RecordBatch`, respeitando poda de colunas, filtragem por estatísticas de Row Group e salto via Page Index empurrados pelo DataFusion. O fluxo completo fica assim:

```text
Arquivos Parquet no armazenamento de objetos (S3)
        │  Range GET + poda via Footer + poda de colunas
        ▼
  parquet-rs ──▶ decodificação para Arrow RecordBatch
        │
        ▼
  Pipeline do DataFusion (Filter → HashAggregate → Sort)
        │  RecordBatch entre operadores, reutilizando kernels vetorizados do arrow-rs
        ▼
  Arrow Flight / Flight SQL / C Data Interface
        │
        ▼
  Dashboards / BI / Python / serviços consumidores
```

Juntando com o artigo anterior, a divisão em camadas comum aos bancos de dados analíticos modernos fica próxima disto:

| Camada | Componentes comuns | Responsabilidade |
|---|---|---|
| Persistência | Armazenamento de objetos (protocolo S3) | Custo baixo, alta durabilidade e separação entre armazenamento e computação |
| Formato de arquivo | Apache Parquet | Poda de colunas, alta compressão e poda por estatísticas de bloco |
| Formato de tabela e metadados | Apache Iceberg / Manifesto | Isolamento de snapshot, evolução de partições e commit atômico |
| Memória e transporte | Apache Arrow / Arrow Flight | Layout colunar em memória, troca entre componentes e envio de lotes em rede |
| Planejamento e execução | Apache DataFusion | Otimizador, execução paralela multithread e extensibilidade modular |

Antes, construir um banco significava escrever do bloco em disco até o driver de cliente. Hoje cada camada conta com componentes abertos que evoluem de forma independente, permitindo que o time construa apenas o que é específico do seu caso.

## Um exemplo concreto em observabilidade

Seguindo com o serviço de pagamentos do artigo anterior, [Por que os novos bancos de dados analíticos escolhem S3 + Parquet](/pt/posts/s3-and-parquet/).

O fluxo de pagamentos gera [wide events](/pt/posts/wide-events/) continuamente via [OpenTelemetry](/pt/posts/open-telemetry/), com o histórico gravado em lotes Parquet no armazenamento de objetos. Na prática de plantão, porém, existe uma exigência difícil de contornar: durante um incidente, o time precisa consultar registros de 25 dias atrás e, ao mesmo tempo, ver eventos que chegaram nos últimos 10 segundos e ainda não viraram Parquet, calculando percentis de latência e taxa de erro por `payment.channel` e `service.version`.

Com Arrow e DataFusion na camada de consulta, o desenho costuma seguir quatro passos:

1. Os eventos em tempo real que chegam à ingestão não são expostos um por um; em janelas curtas (algumas centenas de milissegundos ou alguns milhares de linhas), são empacotados em pequenos `RecordBatch` do Arrow e mantidos em um buffer quente em memória.
2. O time implementa um `TableProvider` próprio que une sob a mesma tabela lógica os lotes presentes no buffer quente em memória e os arquivos Parquet históricos no S3 correspondentes ao intervalo de tempo.
3. Um engenheiro faz a consulta seguindo a linha de investigação descrita em [O Que É Observabilidade](/pt/posts/what-is-observability/): filtra `service.version = '2.4.1'` e `http.response.status_code = 502`, pedindo só quatro colunas (`timestamp`, `tenant.id`, `downstream.duration.ms` e `error.type`). O DataFusion empurra automaticamente janela de tempo, predicados e poda de colunas tanto para o caminho quente quanto para o histórico.
4. O histórico usa `Range GET` para pular Row Groups irrelevantes e decodifica direto para `RecordBatch`; o caminho quente entrega os `RecordBatch` que já estão em memória. As duas frentes se juntam no mesmo operador de agregação multithread e o resultado segue por Arrow Flight para o dashboard ou script de investigação.

Não é preciso manter dois motores de consulta paralelos para dados quentes e frios, nem escrever um otimizador SQL e um agregador de percentis do zero.

## Limites práticos na hora de colocar em produção

Evitar a reescrita de um motor de execução não significa que adicionar o DataFusion ao projeto resolve tudo. Na prática, quatro responsabilidades continuam na mão de quem constrói o sistema:

- **Ele cuida só da execução de consultas, não do armazenamento nem da coordenação distribuída**. O DataFusion entrega um motor multithread em nó único. WAL de escrita, compactação de arquivos pequenos, distribuição de tarefas entre nós com tolerância a falhas, controle de acesso e isolamento multitenant precisam ser feitos pelo sistema hospedeiro ou combinados com outros componentes.
- **Agregações de alta cardinalidade podem esgotar a memória rapidamente**. Consultas de observabilidade frequentemente fazem `GROUP BY` ou join por campos de alta cardinalidade como `user.id` e `trace_id`, fazendo o uso de RAM disparar. Antes de ir para produção, é necessário configurar limites no pool de memória (`MemoryPool`), escolher um tamanho adequado de lote e validar o caminho de spill para disco (*spill-to-disk*) para que uma consulta ampla não derrube o nó por OOM.
- **Lotes pequenos demais e tabelas largas com schema instável derrubam o rendimento**. Execução vetorizada depende de arrays contíguos com milhares de linhas por lote e tipos estáveis. Se o buffer quente fatiar dados em lotes de poucas dezenas de linhas, ou se wide events introduzirem centenas de colunas esparsas e dinâmicas o tempo todo, mesclar lotes e alinhar schemas vira rapidamente o novo gargalo de CPU.
- **Extensões profundas trazem custo de manutenção nas atualizações**. Quem usa apenas as APIs de alto nível (SQL ou DataFrame) atualiza de versão com menos atrito; quem implementa muitos traits internos (como operadores físicos e regras de otimização próprios) precisa reservar tempo para refatoração e testes de regressão a cada atualização grande, porque o projeto evolui rápido.

## Equívocos comuns

- **"Basta escolher entre Arrow e Parquet"**. Eles resolvem fases diferentes: Parquet foca em armazenamento em disco, priorizando compressão e salto de blocos; Arrow foca em computação em memória, priorizando layout contíguo e acesso barato. O padrão é gravar em Parquet e ler em memória como Arrow.
- **"Com Arrow tudo vira zero-copy do início ao fim"**. Zero-copy evita principalmente conversões de formato e cópias inteiras entre componentes ou linguagens. Descomprimir e decodificar Parquet, compactar arrays após um filtro e enviar bytes pela rede continuam alocando e copiando memória; ajuste de desempenho ainda depende de profiling real.
- **"Quem não programa em Rust não consegue usar DataFusion"**. A biblioteca principal é em Rust, mas existem bindings oficiais para Python, além da opção de expor o nó de consultas como um serviço Arrow Flight SQL para outras linguagens ou trocar lotes dentro do mesmo processo via C Data Interface.
- **"Trocar para Arrow + DataFusion acelera qualquer consulta em uma ordem de grandeza"**. Em varreduras e agregações colunares acima de milhões de linhas o ganho é claro. Mas se a lentidão vem de excesso de arquivos pequenos no armazenamento de objetos, falta de particionamento e índice, ou de uma carga OLTP de leituras e escritas pontuais em milissegundos, trocar o motor de execução não resolve a causa raiz.

## Resumo

Arrow e DataFusion formam uma boa dupla não por novidade conceitual, mas porque suas responsabilidades se encaixam sem folga: o Arrow elimina o custo de conversão entre componentes com um formato colunar único para memória e transporte, e o DataFusion constrói otimizador e execução vetorizada multithread diretamente sobre esse formato em uma biblioteca Rust embarcada. Sobre S3 e Parquet, cada camada — armazenamento, arquivo, tabela, memória e execução — cumpre seu papel, dispensando reescrever tudo do zero ao criar um banco analítico ou backend de observabilidade. Vale apenas manter a expectativa calibrada: o motor resolve a execução das consultas, mas escrita durável, compactação de arquivos pequenos e proteção de memória sob alta cardinalidade continuam sendo trabalho do sistema hospedeiro.

## Leitura recomendada

- [Documentação oficial do Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentação oficial do Apache Arrow — Arrow Flight RPC](https://arrow.apache.org/docs/format/Flight.html)
- [Documentação oficial do Apache Arrow — Arrow Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html)
- [Documentação oficial do Apache DataFusion — Introduction & User Guide](https://datafusion.apache.org/user-guide/introduction.html)
- Andrew Lamb et al., *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* (ACM SIGMOD 2024)
