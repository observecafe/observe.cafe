---
title: "O Que São Wide Events"
date: 2026-12-26T11:00:00+08:00
draft: false
translationKey: wide-events
summary: "Um wide event é um único registro estruturado que carrega o máximo de dimensões possível sobre uma unidade de trabalho, preservando campos de alta cardinalidade e adiando a agregação para o momento da consulta. Este artigo aborda por que os wide events surgiram, sua origem, como se relacionam com métricas, logs e traces, e como colocá-los em prática com OpenTelemetry."
tags: [wide-events, observability, structured-logging, tracing]
categories: [deep-dive]
---

## Em uma frase

Um wide event (evento amplo) é um único registro estruturado, tão amplo quanto for prático. Quando uma requisição, tarefa em segundo plano ou mensagem termina, você grava tudo o que pode importar em uma investigação — quem enviou, qual rota percorreu, qual versão, quanto tempo cada chamada downstream levou, o desfecho e os atributos de negócio — como campos em um só registro, deixando a agregação e os recortes para o momento da consulta.

"Amplo" (wide) significa muitos campos e dimensões, não uma linha de log comprida. Ele condensa o retrato completo de uma requisição em uma linha consultável, em vez de obrigar você a montá-lo depois a partir de uma dúzia de linhas espalhadas.

## Partindo do problema de juntar logs

Voltemos ao serviço de pagamentos. Uma requisição de pagamento atravessa gateway, autenticação, pedidos, canal de pagamento, cache e banco de dados. Os logs costumam ficar assim:

```text
10:00:01 auth ok user=u_88421
10:00:01 cache miss key=cart:9921
10:00:01 db query orders 12ms
10:00:02 channel timeout order=o_5561
10:00:02 request failed status=502
```

Cada linha registra um fato local, então durante a depuração você precisa costurá-las de volta usando trace IDs, janelas de tempo e IDs de pedido. Os logs se acumulam, mas quando você pergunta "das requisições que falharam recentemente, quantas vieram da versão nova, de um canal específico ou de um tenant específico?", esses campos estão espalhados em linhas diferentes e só podem ser correlacionados com grep e alinhamento manual.

Métricas estão no extremo oposto. Para continuarem baratas e rápidas, métricas são pré-agregadas no momento da escrita em números mais poucos rótulos de baixa cardinalidade, como serviço e código de status. Elas conseguem avisar que a taxa de falha está subindo, mas não permitem descer por dimensões como `user_id` ou `order_id` — as combinações desses valores são quase infinitas e fariam as séries temporais explodirem se usadas como rótulos.

Os wide events preenchem exatamente essa lacuna: não espalham o contexto como logs estreitos e não descartam os detalhes na pré-agregação como métricas.

## Como é um wide event

Abaixo está um wide event simplificado emitido ao final de uma requisição de pagamento:

```json
{
  "timestamp": "2026-12-26T02:15:30.120Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "service.name": "payment",
  "service.version": "2.4.1",
  "deployment.environment": "prod",
  "http.method": "POST",
  "http.route": "/v1/payments",
  "http.response.status_code": 502,
  "user.id": "u_88421",
  "tenant.id": "t_7f3",
  "region": "cn-east-1",
  "order.id": "o_5561",
  "payment.channel": "acme",
  "order.amount": 199.0,
  "currency": "CNY",
  "feature.flag.routing": "v2",
  "duration.ms": 412,
  "db.duration.ms": 12,
  "cache.duration.ms": 3,
  "downstream.duration.ms": 380,
  "error.type": "channel_timeout"
}
```

Alguns pontos chamam atenção:

- **A granularidade é uma unidade de trabalho**. Esse evento corresponde a uma requisição `POST /v1/payments`; tarefas em segundo plano, webhooks e consumo de filas seguem a mesma lógica.
- **Os campos são dimensões**. Valores de alta cardinalidade como `user.id` e `order.id` são mantidos diretamente, sem fusão antecipada.
- **Estruturado e consultável**. Cada campo tem nome e tipo; não há parsing de texto por regex.
- **Tempos e desfecho vêm incluídos**. Duração total, durações por segmento, código de status e tipo de erro ficam visíveis de uma só vez.

Implementações práticas costumam usar uma estrutura plana `chave: valor`, sem aninhamento. Os atributos do OpenTelemetry também são essencialmente pares chave-valor planos, com agrupamento semântico expresso por prefixos como `http.*` e `db.*`.

## Por que "amplo" funciona: alta cardinalidade e agregação na leitura

Wide events funcionam por dois motivos.

O primeiro é preservar dimensões de alta cardinalidade. Cardinalidade é quantos valores distintos uma dimensão possui. `payment.channel` pode ter apenas uma dúzia de valores (baixa cardinalidade, adequada para rótulos de métricas); `user.id`, `order.id` e `trace_id` são quase únicos por requisição (alta cardinalidade). Sistemas de métricas normalmente carregam apenas rótulos de baixa cardinalidade por eficiência, enquanto wide events são registros brutos em um armazenamento colunar que aceitam `GROUP BY` em qualquer campo — mesmo os de cardinalidade extrema, como IDs de usuário.

O segundo é adiar a agregação para o momento da consulta. Métricas agregam na escrita: uma requisição vira um contador ou histograma assim que chega, e os detalhes se perdem no processo. Wide events agregam na leitura: todos os eventos brutos permanecem, e o motor de consultas calcula taxas de sucesso, p95 e distribuições de falha sob demanda. As consultas consomem mais computação, mas qualquer recorte que você não previu passa a ser respondível.

É o mesmo princípio de [O Que É Observabilidade](/pt/posts/what-is-observability/): monitoramento responde "o sistema está saudável?", enquanto observabilidade precisa explicar "por que ele ficou assim?". Wide events transformam "investigar qualquer combinação de dimensões" em uma escolha de modelo de dados — mantenha os dados completos primeiro, faça as perguntas depois.

Uma descrição amplamente citada na prática de observabilidade resume assim: os dados são armazenados em eventos de log estruturados arbitrariamente amplos (muitas vezes chamados de "canonical logs" ou "service logs"), geralmente com trace ID e span ID anexados. Os eventos podem ser visualizados ao longo do tempo como um trace, recortados até um único evento ou observados de cima; você interage com eles via `GROUP BY` e quebras por dimensão. A agregação acontece na leitura e os eventos brutos ficam preservados para consultas ad hoc, permitindo derivar métricas, logs e traces a partir dos mesmos dados.

## Um conjunto de dados, três visões

Wide events não fundem métricas, logs e traces em um único sistema monolítico. Em vez disso, os três podem ser **visões diferentes dos mesmos dados de eventos**:

- Organizados no tempo e ligados por `trace_id`, os eventos formam um trace distribuído;
- Agregar `duration.ms` e `http.response.status_code` na leitura produz métricas, como taxa de sucesso e percentis de latência;
- Inspecionar todos os campos de um único evento equivale a uma linha de log estruturado.

É mais útil pensar nos "três pilares" como três formas de usar os dados do que como três bancos separados que precisam ser mantidos à força. Essa visão já existe há bastante tempo na área: a palestra *Wide Event Analytics* na USENIX LISA 2019 chamou o debate entre traces e eventos de "uma falsa dicotomia" — um Span é, por si só, um evento com atributos, e wide events também podem ser derivados de traces.

## De onde surgiu

Wide events não são uma invenção recente; sua linhagem é bem clara.

Por volta de 2019, times passaram a adicionar uma única linha de log densa em informação ao final de cada requisição, ao lado dos logs dispersos comuns, resumindo as características principais daquela requisição. A abordagem foi aplicada a todo tipo de serviço — APIs externas, webhooks, tokenização em cofres sensíveis, carregamento de páginas de dashboard. Logo perceberam que reunir os dados em uma única linha densa tornava consultas e agregações mais fáceis de escrever e mais rápidas de executar. Era praticamente a mesma ideia dos wide events, apenas na forma de uma "linha de log" naquela época.

À medida que a análise de alta cardinalidade e o rastreamento distribuído amadureceram, a ideia foi sistematizada e se tornou um formato central nas discussões sobre Observabilidade 2.0: manter as dimensões tão completas quanto possível em um único evento e derivar o restante a partir dele. Armazenamentos colunares e backends de tracing seguiram o mesmo caminho, já que um Span raiz carregando atributos ricos é, naturalmente, um wide event.

O embrião foi, portanto, "uma linha de log agregada"; com o amadurecimento de motores de consulta e tracing, evoluiu para um modelo de eventos totalmente dimensional e consultável, do qual as demais visões podem ser derivadas.

## Como se relaciona com o OpenTelemetry

Wide events tratam do modelo de dados e do design de campos; o [OpenTelemetry](/pt/posts/open-telemetry/) trata de coleta, transporte e padrões de nomenclatura. Os dois se complementam em vez de competir.

No ecossistema OTel, wide events têm dois veículos naturais:

- **Um Span raiz (ou um Span marcado como principal)**. O Span raiz de uma requisição carrega todos os atributos padrão (`http.*`, `db.*`) mais os atributos de negócio, sendo ele mesmo um wide event. O guia da comunidade *A Practitioner's Guide to Wide Events* sugere adicionar um atributo de convenção `main=true` ao Span que encapsula uma requisição completa; assim, um único `SELECT count(*) ... WHERE main = true GROUP BY http.route` revela o perfil de tráfego de cada serviço.
- **Um LogRecord**. Um log estruturado emitido ao término da requisição também funciona como wide event, sendo especialmente útil para jobs em segundo plano e mensagens assíncronas sem um contexto completo de requisição.

As convenções semânticas do OTel dão nomes consistentes a esses campos — `service.name`, `http.route`, `db.system` e assim por diante — para que o serviço A não chame um campo de `user_id` enquanto o serviço B chama de `uid`. O OTLP e o Collector entregam esses dados de forma confiável. Mas o OTel fornece o encanamento e o vocabulário; **quais campos incluir continua sendo uma decisão de design sua**.

## Um exemplo concreto

De volta ao incidente de taxa de falhas nos pagamentos.

Com wide events, o serviço de pagamentos deixa de emitir uma dúzia de linhas de log espalhadas. Ele produz um evento completo ao fim da requisição, ou agrega os atributos no Span raiz. A investigação segue mais ou menos assim:

1. Agregar eventos por `service.version` e `payment.channel`, descobrindo falhas concentradas na versão `2.4.1` e no canal `acme`;
2. Agrupar por `http.response.status_code` e confirmar que se trata de 502, e não de 4xx;
3. Puxar alguns eventos de erro: `downstream.duration.ms` chega a 380ms e `error.type = channel_timeout`, apontando para um timeout no canal downstream;
4. Para ver a cadeia de chamadas, saltar via `trace_id` até o Trace correspondente e inspecionar o Span filho no salto do canal de pagamento;
5. Para avaliar o impacto em um tenant específico, filtrar diretamente por `tenant.id` e `user.id` — essas dimensões de alta cardinalidade estavam nos eventos desde o início, sem nova instrumentação nem novo deploy.

Os mesmos eventos conseguem agregar diretamente taxa de sucesso e latência p95, servindo inclusive como fonte de dados para SLOs. O ganho é direto: a informação que uma investigação exige já viaja na coleta, em vez de ser adicionada sob a pressão de um incidente.

## Vantagens e benefícios

Quando wide events entram na rotina de engenharia, os principais retornos são:

- **Perguntas não previstas continuam respondíveis**. Eventos brutos e dimensões de alta cardinalidade são preservados, permitindo recortar por qualquer combinação durante um incidente sem adicionar instrumentação nem fazer novo deploy. Essa é a diferença fundamental frente a métricas pré-agregadas.
- **Contexto em um único lugar, sem costura manual**. Ponto de entrada, chamadas downstream, durações, resultado e atributos de negócio vivem no mesmo registro, eliminando o alinhamento manual de uma dúzia de logs estreitos por trace ID e timestamp; investigações ficam mais curtas.
- **Os três sinais permanecem alinhados**. Métricas, logs e traces derivam dos mesmos eventos, evitando o cenário de "métricas dizem A, logs dizem B e nenhum trace bate com a requisição"; linhas do tempo e estatísticas são consistentes por construção.
- **Consultas mais simples, agregações mais rápidas**. A informação fica condensada em uma linha, e os nomes dos campos são as próprias dimensões de consulta; em um armazenamento colunar, `GROUP BY` e agregações ficam mais curtos de escrever e mais rápidos de executar.
- **Correlação já vem embutida**. `trace_id`, `span_id` e `request_id` são campos comuns: eventos podem ser contados de forma independente e ainda saltar direto para o Trace completo, sem costura entre eventos e tracing.
- **Um conjunto de dados, controle de custo mais simples**. Você evita coletar e armazenar o mesmo fato separadamente para métricas, logs e traces, reduzindo escritas e retenções duplicadas; combinado com amostragem por evento (manter todos os erros, amostrar tráfego normal), o custo pode ser estimado por unidade de trabalho.
- **SLOs e análises de negócio reutilizam os mesmos dados**. Taxa de sucesso, latência e orçamento de erros são agregados direto dos eventos, evitando um relatório paralelo cujos números divergem do monitoramento; os mesmos dados também podem ser analisados por canal, tenant ou versão — uma camada analítica sobre dados do sistema.

Esses benefícios têm uma condição prévia: os campos precisam ser bem desenhados e as políticas de amostragem e retenção precisam acompanhar. Wide events reduzem a complexidade de consulta e correlação; eles não reduzem automaticamente o custo de coleta — esse é o ponto de implementação a seguir.

## Como implementar

**1. Use a granularidade de uma unidade de trabalho.** Uma requisição, uma tarefa agendada ou uma mensagem consumida corresponde a um wide event. Não quebre uma única requisição em vários eventos desconexos, ou você volta ao problema de costura.

**2. Agregue no final.** Acumule atributos em um objeto de contexto com escopo da requisição e emita uma única vez quando a resposta retornar (ou a tarefa concluir). Detalhes intermediários podem continuar como Spans filhos ou logs de debug, mas deve haver um "evento principal" por unidade.

**3. Desenhe os campos a partir das perguntas de investigação.** Comece pelo que você vai recortar e filtrar, e então liste os campos: serviço e versão, ambiente e região, rota e status, identificadores de alta cardinalidade como usuário/tenant, dimensões de negócio (canal, valor, feature flags), decomposição de durações e tipo de erro. Siga as convenções semânticas do OTel para nomes e adote um prefixo consistente para campos customizados de negócio.

**4. Adote uma convenção de main-span / main-event.** Faça com que cada serviço tenha exatamente um evento ou Span marcando a unidade completa de trabalho; caso contrário, uma enxurrada de Spans filhos distorce estatísticas de tráfego e dificulta a escrita de consultas.

**5. Planeje amostragem e custo desde o início.** Wide events são maiores por registro e retenção integral sai cara. Uma abordagem comum é head sampling como linha de base, tail sampling para reter erros e requisições lentas (mantendo requisições com erro próximas de 100%), envio em lotes pelo Collector e índices apenas nos campos mais consultados. Não retenha todos os detalhes de alta cardinalidade indefinidamente — use retenção em camadas.

**6. Não remova métricas.** Métricas estáveis, de alta frequência e baixa cardinalidade — como CPU, tamanho de fila e QPS por rota fixa — continuam mais baratas e rápidas pré-agregadas; wide events lidam com investigações complexas, desconhecidas e de alta cardinalidade. Os dois coexistem.

## Equívocos comuns

- **"Um wide event é apenas uma linha de log bem comprida."** O que importa são campos estruturados, dimensões de alta cardinalidade e capacidade de consulta — não o comprimento. Juntar texto em uma linha sem nomes de campos continua sem aceitar `GROUP BY`.
- **"Wide events substituem métricas, logs e traces."** Eles unificam o formato de armazenamento e a forma de consulta, não eliminam as outras duas visões. Métricas pré-agregadas ainda vencem em custo e latência, e a estrutura temporal de Traces é insubstituível; a afirmação precisa é "um conjunto de dados, três visões derivadas".
- **"Quanto mais amplo melhor; enfie tudo lá dentro."** Mais campos significam maior custo de ingestão, armazenamento e consulta, além de mais ruído. Desenhe conforme as necessidades de investigação; detalhes alcançáveis por Spans filhos via `trace_id` não precisam ser armazenados em duplicidade. A amplitude tem limites.
- **"Integrar OpenTelemetry automaticamente entrega wide events."** O OTel fornece o veículo, o protocolo e o padrão de nomenclatura; ele não decide os campos por você. Dimensões de negócio, agregação no nível da requisição, marcador de main-span e amostragem ainda dependem do seu design.
- **"Wide events servem apenas para requisições."** Jobs em segundo plano, webhooks, consumo de mensagens e lotes agendados também são unidades de trabalho; sem contexto HTTP, use um LogRecord ou evento customizado e inclua campos como nome do job e ID do lote.
- **"Wide events tornam logs comuns desnecessários."** Não. Logs de debug granulares e logs de bibliotecas de terceiros continuam valiosos; wide events são a espinha dorsal e o índice, enquanto logs detalhados apoiam o aprofundamento.

## Resumo

Wide events reúnem o contexto investigativo de uma unidade de trabalho em um registro estruturado de alta cardinalidade, preservando dados brutos e adiando a agregação para o momento da consulta, o que viabiliza recortes em qualquer combinação de dimensões; métricas, logs e traces podem derivar desse mesmo conjunto de dados. Eles nasceram das linhas de log canônicas e hoje contam com um veículo padronizado no OpenTelemetry, mas design de campos, amostragem e governança de custos continuam sendo trabalho real de engenharia. Ser amplo não é o objetivo; poder fazer qualquer pergunta depois é.

Os próximos artigos seguirão essa trilha: como funcionam na prática propagação de contexto e correlação de traces, como escolher estratégias de amostragem, como estruturar logs e conectá-los a wide events e como operar o Collector em produção.

## Leitura adicional

- [A Practitioner's Guide to Wide Events (the main-span convention)](https://cleskowsky.github.io/assets/papers_we_love/a_practitioners_guide_to_wide_events.pdf)
- [USENIX LISA 2019 — Wide Event Analytics](https://www.usenix.org/sites/default/files/conference/protected-files/lisa19_slides_wiedler.pdf)
