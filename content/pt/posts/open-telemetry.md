---
title: "O Que É OpenTelemetry"
date: 2026-12-26T10:00:00+08:00
draft: false
translationKey: open-telemetry
summary: "OpenTelemetry é um padrão e conjunto de ferramentas de observabilidade independente de fornecedor que unifica APIs de instrumentação, protocolo de transporte e convenções de campos para métricas, logs e traces. Este artigo explica sua origem, os papéis da API, SDK, OTLP, Collector e convenções semânticas, e como os dados fluem das aplicações até qualquer backend."
tags: [opentelemetry, observability, tracing, standards]
categories: [deep-dive]
---

## Em uma frase

OpenTelemetry (abreviado como OTel) é um padrão e conjunto de ferramentas open-source de observabilidade, independente de fornecedor. Ele define como os dados de telemetria devem ser instrumentados, transportados e nomeados, além de fornecer um SDK unificado e um agente de coleta que enviam métricas, logs e traces das suas aplicações para o backend de sua escolha.

Pense nele como a tomada universal e o padrão de contêineres da observabilidade. No passado, cada fornecedor tinha seu próprio formato de plugue e tamanho de contêiner; uma vez conectados, seus dados ficavam presos àquele ecossistema. O OTel padroniza tanto a interface quanto a embalagem. A carga continua sendo sua; para qual armazém você a envia fica a seu critério.

## Por que existe

Para entender o OTel, vale olhar para o período de fragmentação de padrões que ele encerrou.

- Por volta de 2016, a Uber lançou o OpenTracing para unificar a API de tracing: aplicações instrumentam contra uma interface padrão, enquanto o backend por trás — Jaeger ou Zipkin — se torna uma escolha de implantação.
- Em 2018, o Google lançou o OpenCensus, outra biblioteca de instrumentação unificada, com escopo mais amplo cobrindo tanto métricas quanto traces.
- Os dois projetos se sobrepunham e competiam, obrigando usuários a escolher entre dois padrões. Em 2019 eles se fundiram no OpenTelemetry, aceito na CNCF em maio daquele ano.
- Traces atingiram a versão estável 1.0 em 2021, com métricas e logs amadurecendo nos anos seguintes; o projeto passou para o estágio de incubação da CNCF em agosto de 2021. Em maio de 2026, o OpenTelemetry se graduou, tornando-se um dos projetos de maior maturidade da CNCF.

A dor anterior era o aprisionamento tecnológico (vendor lock-in): uma aplicação escrita contra o SDK do fornecedor A ficava com formato de dados, comportamento de amostragem e API de backend amarrados àquele fornecedor. Trocar de backend — de um SaaS comercial para Jaeger/Tempo auto-hospedado, ou para outro provedor de nuvem — frequentemente significava reescrever toda a instrumentação, e logs, métricas e traces deixavam de se alinhar. O objetivo do OTel foi desacoplar a instrumentação do backend: instrumente contra APIs padrão, envie dados por um protocolo padrão e permita que qualquer backend os receba.

## O que ele unifica

O OTel é mais do que um SDK. Ele unifica quatro frentes.

**Um modelo unificado de sinais.** Métricas, logs e traces são os três sinais centrais, e novos sinais como profiles estão sendo incorporados. Eles deixam de ser coletados isoladamente: os Spans de um Trace, os logs e as métricas da mesma requisição carregam contexto e atributos de recurso compartilhados e permitem navegar de um para o outro. Essa é a ideia de "os sinais precisam se conectar entre si" discutida em [O Que É Observabilidade](/pt/posts/what-is-observability/), e o OTel fornece a base padronizada para que essa correlação funcione.

**Convenções unificadas de campos — convenções semânticas (semantic conventions).** Apenas um formato comum não basta. Se o fornecedor A chama um campo de `http.url` e o fornecedor B chama de `url`, os dados ainda não se alinham. O OTel define um conjunto padrão de nomes de atributos como `service.name`, `http.request.method`, `http.response.status_code`, `http.route` e `db.system`, com convenções para HTTP, bancos de dados, RPC e mensageria. Todo backend lê o mesmo vocabulário, tornando dashboards e consultas reutilizáveis.

**Um protocolo unificado de transporte, o OTLP.** O OpenTelemetry Protocol é baseado em Protobuf, opera sobre gRPC ou HTTP e define como os sinais são codificados e agrupados em lotes. Qualquer backend que implemente OTLP pode recebê-lo. Ele se tornou o padrão de fato da indústria, e a maioria das grandes plataformas de observabilidade aceita OTLP diretamente.

**Um pipeline unificado de coleta, o Collector.** O Collector é um agente independente escrito em Go que fica entre as aplicações e os backends, operando em um pipeline receivers → processors → exporters: ele recebe OTLP ou outros formatos, depois agrupa em lotes, filtra, mascara dados sensíveis, enriquece atributos, aplica tail-based sampling e encaminha para um ou mais backends.

## Como os dados fluem

Um caminho típico de requisição funciona assim:

Dentro do processo da aplicação, a API define o que registrar — Spans, Meters, LogRecords — enquanto o SDK gera os dados, aplica amostragem e agrupa em lotes, anexando um Resource que descreve quem os produziu: nome do serviço, versão, ID da instância, ambiente de implantação. Conforme a requisição cruza fronteiras entre serviços, o contexto com trace ID e span ID é propagado no cabeçalho `traceparent`, definido pela especificação W3C Trace Context (Recomendação do W3C desde 2020). O serviço downstream extrai esse contexto e cria Spans filhos, costurando um Trace completo.

```text
App A (SDK/Agent) ──OTLP──▶ Collector ──▶ Backends de Tracing / Métricas / Logs
App B (SDK/Agent) ──OTLP──↗
```

O Collector costuma ser implantado em um de dois formatos:

- **Agent**: executado junto à aplicação, por exemplo como DaemonSet ou Sidecar, recebendo e processando tráfego local antes de encaminhar.
- **Gateway**: implantado de forma independente no cluster, agregando vários Agents e cuidando de tail sampling centralizado, roteamento e gestão de credenciais.

Abaixo está uma configuração mínima do Collector:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
processors:
  batch:
  resource:
    attributes:
      - key: deployment.environment
        value: prod
exporters:
  otlp:
    endpoint: backend:4317
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlp]
```

Também é possível instrumentar sem alterar o código. Basta anexar o agente oficial de Java ao comando de inicialização para que frameworks HTTP comuns, clientes de banco de dados e chamadas RPC sejam instrumentados automaticamente:

```bash
java -javaagent:opentelemetry-javaagent.jar -jar payment-service.jar
```

## Um exemplo concreto

Retome o incidente de aumento na taxa de falhas de pagamento do artigo anterior. O serviço de pagamentos é em Java e o serviço de pedidos é em Python. Antes, cada time usava o SDK de um fornecedor diferente: tracing ficava na plataforma A, métricas na plataforma B e logs na plataforma C; durante um incidente, só era possível juntá-los usando timestamps e parâmetros manuais.

Com OTel:

1. O serviço de pagamentos em Java anexa o agente de instrumentação automática, e o serviço de pedidos em Python usa o SDK do OTel, adicionando no código apenas alguns atributos de negócio, como canal de pagamento e código de erro.
2. Ambos os serviços propagam contexto pelo cabeçalho `traceparent`, de modo que as chamadas gateway → pedidos → pagamentos → canal de pagamento caem no mesmo Trace com atributos padronizados como `service.name` e `http.route`.
3. Todos os sinais fluem via OTLP para o Collector, que adiciona `deployment.environment`, agrupa os dados em lotes e aplica amostragem para preservar requisições com erro, antes de exportar para os backends auto-hospedados de tracing e métricas do time.
4. Durante a investigação, você primeiro recorta métricas por versão e canal, salta pelo Trace ID até o Span do serviço de pagamentos e então correlaciona os logs daquele mesmo Trace para ver os detalhes do timeout downstream — exatamente o fluxo de investigação descrito no artigo anterior.

Se mais tarde o time trocar um SaaS comercial por uma plataforma auto-hospedada — ou o contrário — normalmente basta alterar a configuração do exporter no Collector. O código de instrumentação nas aplicações não muda. Esse é o valor prático do desacoplamento.

## Equívocos comuns

- **"OTel é apenas uma ferramenta de tracing."** Ele cobre métricas, logs e traces, com profiles e outros sinais novos a caminho. Tracing é apenas a parte mais conhecida.
- **"OTel é um backend ou uma plataforma de APM."** Não é. Ele não armazena, consulta, alerta nem visualiza; isso é papel do backend. O OTel resolve como os dados são coletados e transportados — está mais para o sistema postal e as embalagens padronizadas do que para a agência de correios em si.
- **"Integrar o SDK significa ter observabilidade."** Observabilidade é uma propriedade do sistema. Taxas de amostragem, quais campos de convenções semânticas você utiliza, se os rótulos de Resource estão completos, se a propagação de contexto não quebra e como o Collector é desenhado determinam se os dados permitem investigação aprofundada. A instrumentação é apenas o primeiro passo.
- **"O Collector é obrigatório."** Não é; o SDK pode enviar OTLP direto para um backend. Porém, ambientes de produção geralmente adotam o Collector porque processamento centralizado, retentativas, limitação de taxa, tail sampling, isolamento de credenciais e roteamento para múltiplos backends vivem ali, evitando configurar credenciais em cada aplicação.
- **"A instrumentação automática substitui totalmente a instrumentação manual."** Agentes cobrem frameworks padrão de HTTP, bancos de dados e RPC, mas a semântica de negócio — valor do pedido, canal, tenant, códigos de erro customizados — ainda precisa da API, e protocolos não padronizados exigem instrumentação manual.
- **"Independência de fornecedor significa que backends são intercambiáveis."** A neutralidade de protocolo resolve transporte e ingestão; os backends continuam diferindo muito em capacidade de consulta, retenção, alertas e modelo de preço. Convenções semânticas e política de amostragem ainda precisam de governança, ou os dados que chegarem em qualquer backend ficarão "impossíveis de consultar e desalinhados".

## Maturidade atual

Em 2026, o OTel é o padrão de fato para observabilidade cloud-native: a CNCF anunciou sua graduação em maio de 2026, e os principais fornecedores de backend e projetos open-source suportam OTLP amplamente. No nível da especificação, as especificações centrais de tracing e métricas, o protocolo e a Logs Bridge API e SDK são estáveis, mas as implementações por linguagem variam — o suporte a logs é estável em Java, Go, .NET e PHP, enquanto Python e JavaScript ainda estão alcançando o mesmo patamar; o sinal de Profiles segue em desenvolvimento.

A coleta também está se expandindo. Além de SDKs e agentes automáticos, a comunidade lançou a primeira versão alpha do OpenTelemetry eBPF Instrumentation (OBI) em novembro de 2025, usando eBPF para coletar telemetria de forma não intrusiva na camada do kernel — útil para códigos que você não pode modificar e para ambientes poliglotas.

## Resumo

OpenTelemetry é o padrão unificado para dados de observabilidade: a API/SDK cuida da instrumentação, o OTLP cuida do transporte, as convenções semânticas fornecem um vocabulário comum, o Collector realiza o processamento centralizado e o backend fica à sua escolha. Nascido da fusão entre OpenTracing e OpenCensus, seu valor central está em desacoplar a instrumentação de fornecedores e permitir que os três sinais fluam com contexto compartilhado e se conectem entre si. Seus limites também importam: ele não é uma plataforma, não substitui um backend e integrar um SDK, por si só, não entrega observabilidade.

Os próximos artigos aprofundarão essa base: como a propagação de contexto realmente funciona, como escolher estratégias de amostragem, como estruturar logs e correlacioná-los com Traces e como operar o Collector em produção.

## Leitura adicional

- [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry Status (maturity by language)](https://opentelemetry.io/status/)
- [OpenTelemetry is a CNCF Graduated Project](https://opentelemetry.io/blog/2026/otel-graduates/)
- [CNCF — OpenTelemetry project page](https://www.cncf.io/projects/opentelemetry/)
- [W3C Trace Context specification](https://www.w3.org/TR/trace-context/)
