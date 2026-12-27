---
title: "O Que É um SLO"
date: 2026-12-26T14:00:00+08:00
draft: false
translationKey: service-level-objectives
summary: "Um SLO é um compromisso quantificado de confiabilidade com janela de tempo. Este artigo parte da frustração com alertas baseados em limiares, esclarece SLI, SLO e SLA, explica orçamento de erros e alertas por taxa de consumo (burn rate), e mostra como um serviço de pagamentos define seus SLIs e SLOs na prática."
tags: [slo, error-budget, reliability, alerting, observability]
categories: [deep-dive]
---

## Em uma frase

Um SLO (Service Level Objective, ou Objetivo de Nível de Serviço) é uma **meta mensurável de confiabilidade com janela de tempo**, por exemplo: "em uma janela móvel de 30 dias, as requisições bem-sucedidas devem ser de pelo menos 99,9% e a latência p95 abaixo de 300ms."

Não é um slogan nem uma linha vermelha em um dashboard. Ele transforma "o serviço é confiável o suficiente?" em um número e organiza decisões em torno desse número. Um SLO mede a qualidade que os usuários realmente percebem, não o quão ocupadas as máquinas parecem.

## Partindo do problema com alertas

Muitos times conhecem a gestão de confiabilidade por meio de alertas — e muitas vezes se queimam primeiro com eles.

CPU acima de 80%, disco acima de 85%, latência acima de 200ms, taxa de erro acima de 1%: as regras se acumulam e os acionamentos de madrugada aumentam. A maioria desses alertas não significa que algum usuário foi realmente afetado. A CPU pode subir durante um job em lote, um disco ocupado pode pertencer a uma máquina da qual o tráfego já desviou, e um breve pico de latência pode passar despercebido por todo mundo.

No outro extremo, durante um incidente real, os alertas não conseguem dizer quão grave ele é nem quanta margem resta. Alguém escolhe "99,99% de disponibilidade por ano" do nada, sem plano para o custo desse número nem para o que acontece quando ele não é cumprido.

Um SLO resolve exatamente isso: definir o que significa "bom" para os usuários e onde começa o inaceitável, fixar isso em um número e fazer alertas e decisões girarem em torno desse número.

## SLI, SLO e SLA

Os três termos costumam ser usados como sinônimos, mas representam três camadas distintas:

- **SLI (Service Level Indicator)**: uma medição de confiabilidade, como a proporção de requisições bem-sucedidas, latência p95 ou tarefas processadas corretamente por minuto. É o valor medido.
- **SLO (Service Level Objective)**: a meta que um SLI deve atingir dentro de uma janela de tempo, como "disponibilidade ≥ 99,9% em uma janela móvel de 30 dias". É a nota de corte interna.
- **SLA (Service Level Agreement)**: um compromisso formal, geralmente contratual, com clientes, prevendo compensações como créditos ou reembolsos quando não é cumprido. É o acordo com consequências.

A relação é direta: meça com SLIs, defina metas internas com SLOs e registre o compromisso externo em um SLA. O SLO costuma ser mais rigoroso e detalhado do que o SLA, deixando folga para a promessa externa. Um SLA de 99,95% pode ficar abaixo de um SLO interno mais restrito (ou um SLA mais frouxo como 99,9% pode ficar abaixo de um SLO de 99,95%) — note que, quanto menor a porcentagem, mais frouxa é a meta.

Em resumo: o SLI é a régua, o SLO é a nota de corte e o SLA é o contrato com os clientes.

## Escolhendo bons SLIs

Metade de um bom SLO depende de escolher o SLI certo. Um erro comum é usar métricas de infraestrutura como SLIs: uso de CPU, I/O de disco, memória. Elas importam, mas descrevem o estado da máquina, não a experiência do usuário. Um serviço pode responder requisições normalmente com CPU em 100% e falhar com CPU baixa porque um downstream deu timeout.

SLIs melhores partem da perspectiva do usuário e geralmente são uma razão entre eventos bons e eventos totais:

- Disponibilidade: requisições bem-sucedidas / total de requisições. "Sucesso" precisa ser definido com cuidado — se 5xx conta como falha e se códigos de erro de negócio entram na conta deve refletir o que o usuário percebe.
- Latência: requisições dentro de um limite de latência / total de requisições, por exemplo "95% das requisições retornam em até 300ms".
- Taxa de erro: a fração de requisições com falha, que é essencialmente o inverso da disponibilidade.
- Vazão (throughput): tarefas processadas corretamente por unidade de tempo, comum em pipelines assíncronos.

Dois princípios ajudam muito. Primeiro, mantenha o conjunto pequeno e focado: dois ou três SLIs para um serviço central bastam; dezenas significam ausência de prioridade real. Segundo, precisa ser mensurável e coletado automaticamente — um SLI acompanhado manualmente raramente sobrevive a um trimestre.

Diferencie os dois cenários. Serviços orientados a requisições giram em torno de taxa de sucesso e latência. Pipelines de dados não têm "requisição de usuário", então olham para atualidade (freshness) e vazão, como "o atraso entre uma mensagem ser produzida e ficar consultável permanecer abaixo de cinco minutos".

## Quão alta deve ser a meta

O erro clássico de iniciante é mirar em 99,99% ou até 99,999%. Confiabilidade não é "quanto mais alta melhor" isoladamente; é um equilíbrio entre satisfação do usuário e custo de manutenção.

Comece pelo que os usuários e o negócio conseguem tolerar. Fluxos de pagamento, login e pedidos são sensíveis a falhas e justificam metas mais rígidas; relatórios internos e jobs offline toleram lentidão ocasional ou retentativas e não precisam de quatro noves. Olhe também para o histórico: se o serviço opera há tempos em 99,92%, exigir 99,99% amanhã significa violação constante, e a meta perde credibilidade. Uma abordagem realista é definir uma meta ligeiramente acima do patamar atual e apertá-la aos poucos, em vez de dar um salto único.

Traduzir os números em tempo de indisponibilidade torna o trade-off concreto:

| Meta de disponibilidade | Indisponibilidade permitida em 30 dias |
|---|---|
| 99% | cerca de 7,2 horas |
| 99,9% | cerca de 43 minutos |
| 99,95% | cerca de 21,6 minutos |
| 99,99% | cerca de 4,3 minutos |

Assim, 99,9% parece estar a apenas 0,1% da perfeição, mas reserva cerca de 43 minutos de indisponibilidade por mês. Se isso é suficiente ou não é uma decisão que o time precisa tomar conscientemente.

## Orçamento de erros: onde o SLO realmente mostra seu valor

O conceito complementar mais valioso é o **orçamento de erros (error budget)**, calculado de forma simples:

```text
Orçamento de erros = 1 − SLO
```

Para uma meta de 99,9%, o orçamento é de 0,1% — cerca de 43 minutos de indisponibilidade (ou um volume equivalente de requisições com falha) em 30 dias. Essa é a margem de imperfeição que o time tem permissão explícita para gastar.

Com um orçamento, a tensão entre velocidade de engenharia e confiabilidade ganha um árbitro objetivo. Quando há folga no orçamento, você pode lançar novos recursos e mudar arquitetura com tranquilidade; quando ele está quase esgotado, congelam-se mudanças arriscadas e prioriza-se estabilidade. Em vez de discutir no escuro se deve ou não publicar, o time consulta o orçamento restante: quanto risco ainda cabe assumir.

O orçamento também conecta o SLO a dados reais. Não é palpite; é calculado a partir do SLI na janela escolhida. Mais requisições falhando significam menos orçamento restante.

## Escolhendo a janela de tempo

Um SLO precisa carregar uma janela de tempo; sem ela, "99,9%" não quer dizer nada — cumprir a meta em um único dia diz pouco sobre o mês.

A escolha mais comum é uma janela móvel de 28 ou 30 dias, em que qualquer instante olha para trás nos últimos 28/30 dias. Ela é suave, de modo que uma falha não é "zerada" na virada do mês calendário, e acompanha de perto o ciclo mensal de experiência do usuário. Janelas de mês ou trimestre calendário são outra opção: fronteiras limpas facilitam relatórios externos, mas uma pequena falha no início do mês marca o mês inteiro e o comportamento nas viradas fica rígido.

Janelas móveis são mais comuns na prática. Uma janela mais longa torna o SLO mais difícil de violar, mas faz os alertas reagirem mais devagar; uma janela mais curta é mais sensível, mas dispara com oscilações normais. Esse compromisso reaparece logo a seguir nos alertas.

## Do SLO aos alertas: taxa de consumo (burn rate)

Muitos times definem SLOs, mas nunca os usam para alertar, voltando aos limiares de CPU. Isso desperdiça o SLO. Alertas orientados a SLO monitoram a **taxa de consumo do orçamento de erros (burn rate)**:

```text
taxa de consumo (burn rate) = taxa de erro real / taxa de erro permitida pelo SLO
```

Um burn rate de 1 significa que o orçamento está sendo consumido exatamente no ritmo previsto; acima de 1 significa mais rápido que o planejado; quanto maior o número, mais urgente o incidente. Se a taxa de erro permitida é 0,1% e a taxa atual é 1%, o burn rate é 10.

Alertar diretamente em "SLO violado" traz dois problemas. Uma janela longa reage tarde no início de um incidente; uma janela curta dispara com ruído normal. A abordagem madura, popularizada no *SRE Workbook*, é o **alerta multijanela e multitaxa de consumo (multi-window, multi-burn-rate)**: avalia-se uma janela longa para confirmar persistência e gravidade, e uma janela curta para que o alerta se limpe rapidamente após a recuperação; ambas precisam cruzar o limite para notificar.

Para um SLO de 99,9% em 30 dias, parâmetros iniciais típicos são:

| Nível do alerta | Janela longa | Janela curta | Burn rate | Orçamento consumido ao disparar |
|---|---|---|---|---|
| Acionamento (Page) | 1 hora | 5 minutos | 14,4× | cerca de 2% |
| Acionamento (Page) | 6 horas | 30 minutos | 6× | cerca de 5% |
| Ticket | 3 dias | 6 horas | 1× | cerca de 10% |

14,4× significa que, nesse ritmo, cerca de 2% do orçamento mensal seria consumido em uma hora — um incidente grave em andamento, que justifica acionar o plantão imediatamente. 6× corresponde a cerca de 5% em uma janela mais longa e ainda é urgente. A regra de 1× em três dias captura erosão lenta: "nessa tendência o orçamento vai acabar", o que merece um ticket, não um acionamento de madrugada. Ajuste os números conforme a janela do seu SLO e o ritmo do time.

Os alertas mudam de natureza com isso: deixam de ser "um recurso cruzou um limite" e passam a ser "a experiência do usuário está consumindo o orçamento de confiabilidade que prometemos", e cada alerta corresponde a impacto real.

## Um exemplo concreto

Retome o serviço de pagamentos. O time define dois SLOs voltados ao usuário:

- Disponibilidade: em uma janela móvel de 30 dias, taxa de sucesso de `POST /v1/payments` ≥ 99,9% (erros 5xx e códigos de negócio de falha explícita no pagamento contam como falha);
- Latência: 95% das requisições de pagamento em até 500ms na mesma janela.

Os dados de SLI não exigem um sistema separado. Os [wide events](/pt/posts/wide-events/) do serviço de pagamentos já carregam `http.response.status_code` e `duration.ms`, e as convenções semânticas do [OpenTelemetry](/pt/posts/open-telemetry/) mantêm os nomes de campos consistentes entre serviços; agregar contagens de sucesso e totais por rota no momento da consulta gera o SLI e permite comparar com o SLO e calcular o orçamento restante.

Durante o incidente de aumento na taxa de falhas, a nova versão somada a um timeout no canal empurrou os erros para 1% — dez vezes os 0,1% permitidos, um burn rate próximo de 10. A regra de 14,4× em uma hora pode ainda não ter disparado, mas a regra de 6× em seis horas alerta primeiro, e a pessoa de plantão segue o método de [O Que É Observabilidade](/pt/posts/what-is-observability/) — recortar métricas, saltar pelo Trace, ler os logs — para localizar o timeout no canal downstream. Depois, a revisão do incidente consegue citar exatamente quanto do orçamento de SLO foi consumido e se a política de congelamento de releases foi acionada, em vez de um vago "pareceu grave".

## Como implementar

**1. Comece por um ou dois serviços centrais e seus SLIs.** Inicie pelos fluxos mais sensíveis ao usuário, como pagamento, login e pedidos. Documente exatamente o que conta como sucesso para que todos os times calculem o mesmo número.

**2. Calibre as metas com base no histórico.** Observe a taxa de sucesso e a latência reais dos últimos um ou dois meses e defina uma meta alcançável, apertando-a a cada trimestre.

**3. Reutilize a telemetria existente.** Derive SLIs de métricas ou wide events sempre que possível; evite manter um pipeline paralelo de estatísticas de SLO que inevitavelmente vai divergir do principal.

**4. Defina uma política de orçamento de erros.** Permita iteração normal quando houver orçamento sobrando; congele releases arriscados e priorize trabalho de estabilidade quando ele estiver baixo. Combine essa política entre engenharia e negócio com antecedência, não durante um incidente.

**5. Alerte por burn rate, conforme a severidade.** Consumo rápido aciona o plantão; consumo lento abre ticket. Use múltiplas janelas para reduzir ruído e revise periodicamente se cada alerta correspondeu de fato a impacto ao usuário.

**6. Revise e ajuste continuamente.** Uma vez por trimestre, verifique se o SLO continua adequado: aperte se estiver frouxo demais, flexibilize se o time estiver violando o tempo todo e esclareça definições ambíguas de SLI. SLOs são documentos vivos.

## Equívocos comuns

- **"Um SLO é apenas uma linha de limiar em um dashboard."** Um limiar é monitoramento; um SLO é uma meta com janela de tempo, orçamento de erros e decisões associadas. Um vigia uma métrica isolada; o outro governa a confiabilidade geral em um período.
- **"99,99% de disponibilidade é sempre melhor."** Uma meta alta demais paralisa releases, eleva custos e perde credibilidade se for inalcançável. Alinhe a meta às necessidades dos usuários e à realidade atual.
- **"O SLA é o SLO."** O SLA é o contrato externo com consequências; o SLO é uma meta interna de gestão. Tratar o SLA diretamente como objetivo interno costuma ser frouxo demais e deixa de fora o desenho de orçamento e alertas.
- **"CPU e disco podem ser SLIs."** Eles são causas e meios, não experiência do usuário. Métricas de infraestrutura servem para alertas de recursos, mas não devem substituir SLIs orientados a requisições.
- **"Definir um SLO evita quedas."** Ele não impede falhas; ele mede seu impacto e dá base para orçamentos e alertas. Falhas continuam acontecendo — o objetivo é resposta mais rápida e decisões melhor fundamentadas.
- **"Mais alertas significam mais segurança."** Alertas desconectados do SLO são, na maioria, ruído que abafa os sinais importantes. Alertas por burn rate são valiosos justamente por serem poucos e direcionados.

## Resumo

Um SLO transforma confiabilidade em uma meta mensurável e delimitada no tempo: o SLI mede a experiência do usuário, o SLO define a nota de corte, o orçamento de erros concede uma margem explícita de imperfeição e os alertas por burn rate só notificam quando há impacto real acumulado para o usuário. Ele não substitui monitoramento nem tracing; ele organiza esses sinais para que releases, alertas e revisões tomem decisões a partir dos mesmos números. Começar com um ou dois serviços centrais, poucos SLIs e dados provenientes dos wide events e métricas que você já coleta é muito mais prático do que desenhar um sistema perfeito de SLOs para a empresa inteira logo de início.

Os próximos artigos abordarão propagação de contexto e amostragem, como estruturar logs e conectá-los a wide events e como operar o Collector em produção; política de orçamento de erros e configuração concreta de alertas multijanela podem ser aprofundadas em separado.

## Leitura adicional

- *Site Reliability Engineering: How Google Runs Production Systems*, capítulos 3, 4 e 6 (Embracing Risk, Service Level Objectives, Monitoring Distributed Systems)
- *The Site Reliability Workbook*, capítulos SLO e Alerting on SLOs (tabelas originais de parâmetros multijanela e multitaxa de consumo)
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
