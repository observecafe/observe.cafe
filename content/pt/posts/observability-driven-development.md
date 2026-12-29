---
title: "O Que É Desenvolvimento Orientado à Observabilidade"
date: 2026-12-26T15:00:00+08:00
draft: false
translationKey: observability-driven-development
summary: "O desenvolvimento orientado à observabilidade (ODD) traz evidências de produção para dentro do processo de desenvolvimento: defina primeiro as perguntas e os dados necessários, entregue a instrumentação junto com o código, valide com sinais reais após o lançamento e alimente a próxima iteração. Este artigo explora seu ciclo e limites, e explica por que ele importa ainda mais na era da programação com IA."
tags: [observability-driven-development, odd, ai-coding, engineering-culture, observability]
categories: [deep-dive]
---

## Em uma frase

Desenvolvimento Orientado à Observabilidade (ODD, de *Observability-Driven Development*) significa decidir, antes de escrever o código, como você vai observá-lo quando ele estiver em produção.

Na prática: liste as perguntas que essa mudança precisa responder, defina os campos necessários, escreva a instrumentação junto com a funcionalidade e, após o lançamento, valide suas hipóteses com dados reais antes de decidir o que ajustar em seguida. O comportamento em produção passa a ser entrada para o desenvolvimento, não apenas um relatório operacional depois do fato.

## Partindo da separação entre desenvolvimento e monitoramento

Um fluxo comum é: desenvolvedores constroem e lançam uma funcionalidade; monitoramento e alertas são adicionados depois pela equipe de operações, muitas vezes só depois que algo quebra.

Isso funciona em sistemas simples. Mas em sistemas distribuídos, muitas falhas nascem de condições que só se alinham em produção — tráfego real, volume de dados, instabilidade em serviços downstream, versões misturadas. Ambientes de teste não conseguem reproduzir tudo isso. Esses "desconhecidos desconhecidos" escapam tanto dos testes quanto dos alertas de limiar.

O ODD inverte essa ordem: a observabilidade começa no momento do design, e quem escreveu o código também é responsável por enxergar como ele se comporta em produção.

## O que é ODD na prática

O termo surgiu por volta de 2018–2019 junto com a disseminação de sistemas distribuídos e práticas de DevOps. Ele se diferencia do monitoramento tradicional:

- O monitoramento acontece depois do lançamento, vigiando falhas conhecidas contra limiares imaginados com antecedência.
- O ODD descreve o comportamento do sistema com eventos estruturados e usa esses eventos para explorar problemas que ninguém previu — uma forma de "testes orientados a eventos" em produção.

"Orientado" (driven) significa duas coisas: as perguntas decidem quais dados coletar (instrumentação guiada por dados) e os dados de produção decidem se uma funcionalidade realmente funciona (decisões baseadas em evidências), em vez de tratar "testes passaram, sem erros" como linha de chegada. É a mesma ideia de [O Que É Observabilidade](/pt/posts/what-is-observability/), transformada em hábito cotidiano de desenvolvimento.

## Um ciclo: da pergunta à revisão

O ODD é um ciclo contínuo em cinco etapas:

1. **Pergunta**: o que eu mais quero verificar após o lançamento? Ex.: "a nova rota reduz a taxa de timeout?"
2. **Dados**: quais campos são necessários? Rota, canal, código de status, duração downstream, tipo de erro.
3. **Construção**: escrever a instrumentação no código e fazer commit, revisão e release junto com a funcionalidade.
4. **Uso**: consultar os dados após o lançamento para responder à pergunta original.
5. **Revisão**: os dados foram suficientes? Falta adicionar campos, ajustar dimensões ou rever o plano? E então reiniciar o ciclo.

Ele combina naturalmente com [wide events](/pt/posts/wide-events/): perguntas definem campos, campos formam um wide event, e qualquer recorte fica possível na hora da consulta. A nomenclatura dos campos segue o padrão [OpenTelemetry](/pt/posts/open-telemetry/), de modo que o ciclo não precise ser reconstruído do zero a cada vez.

## Não é "adicionar dashboards depois do lançamento"

ODD não é montar dashboards quando algo quebra. Dashboards adicionados posteriormente refletem sobretudo aquilo que pareceu relevante vigiar naquele momento e continuam presos a problemas conhecidos.

ODD é antecipação: a instrumentação é planejada na fase de design como parte da funcionalidade, e a revisão de código pergunta "como vamos verificar isso após o lançamento?". Os campos são versionados com o código; dashboards e alertas são subprodutos da consulta a eventos que já existem, e não telas vazias construídas primeiro.

Em outras palavras, o que vai para produção não é apenas o código de negócio, mas também a instrumentação necessária para verificar se ele está se comportando como esperado.

## ODD, TDD e SLO: diferenças e conexões

Os três enfatizam "defina o critério primeiro e depois verifique o feedback", mas ocupam pontos diferentes na entrega.

O TDD (desenvolvimento orientado a testes) segue o ciclo vermelho–verde–refatorar. Ele roda antes do lançamento e responde "o código atende à especificação que defini antes?" — casos determinísticos, rápidos e repetíveis. O ODD roda em produção e responde "como o sistema realmente se comporta sob tráfego e dependências reais?" — cenários desconhecidos, com feedback na forma de eventos para consultar e interpretar, não asserções de passou/falhou.

| Dimensão | TDD | ODD |
|---|---|---|
| Momento do feedback | Pré-lançamento (dev, testes) | Pós-lançamento (produção) |
| Pergunta respondida | Atende à especificação esperada? | O que está acontecendo no mundo real? |
| Forma do feedback | Passou/falhou, determinístico | Eventos, métricas e traces para consultar e interpretar |
| Cobertura | Casos pensados com antecedência | Comportamentos e combinações não previstos |
| Artefato principal | Código de teste | Instrumentação, eventos, dados consultáveis |

Os dois compartilham a mesma raiz: ambos são ciclos curtos de feedback que antecipam a verificação — testes antes da implementação, desenho de observabilidade antes do lançamento. Mas eles se complementam em vez de competir. O TDD impede regressões nos caminhos conhecidos; o ODD cobre realidades de produção que testes não alcançam. Inversamente, um erro que um teste unitário pegaria barato sai muito mais caro para descobrir via telemetria depois do release.

Os [SLOs](/pt/posts/service-level-objectives/) ocupam a terceira posição: eles estabelecem metas e uma régua de referência, não uma etapa de verificação. O ODD é o meio cotidiano para cumprir um SLO — o SLO define "taxa de sucesso ≥ 99,9%", e o ODD coleta essa taxa e verifica se o código novo a afetou. Sem um SLO, as perguntas do ODD perdem rumo; sem ODD, o SLO fica sem uma fonte estável de dados.

Olhando para o fluxo de entrega, cada etapa cobre uma parte: o TDD protege os caminhos conhecidos antes do lançamento, o deploy coloca a mudança no ar, o ODD ajuda o time a enxergar o comportamento real após o lançamento e o SLO usa o orçamento de erros para decidir se é hora de pausar releases. A IA pode ajudar a escrever testes e adicionar instrumentação, mas o que verificar, quais campos coletar e quão alta deve ser a meta continuam sendo decisões humanas.

## Um exemplo concreto

Um serviço de pagamentos está lançando uma nova rota de canal. O caminho tradicional é desenvolver, testar, publicar e ficar esperando alertas.

Com ODD:

- Antes de programar, escreva as perguntas: a taxa de sucesso da nova rota é maior? Como ficam os timeouts e o p95? As falhas se concentram em algum canal ou versão?
- Defina os campos e agregue-os em um wide event — `payment.route`, `http.response.status_code`, `downstream.duration.ms` — commitados junto com o código e verificados na revisão.
- Libere para um pequeno percentual do tráfego e recorte por rota e versão: os timeouts caíram, mas um canal na nova versão apresenta um lote de erros 502.
- Um trace aponta para um caso de borda no protocolo do canal; corrija, faça novo deploy e confirme a recuperação com os mesmos dados.

Nenhuma reclamação de cliente, nenhuma instrumentação de última hora. Os mesmos dados alimentam o orçamento de erros do SLO.

## O que o desenvolvimento com IA muda

A programação com IA automatiza a parte de "escrever código" do ciclo. Antes, o volume de código produzido era limitado pela compreensão de quem o escrevia; hoje, assistentes e agentes geram grandes volumes de código, testes e commits em minutos, aumentando a frequência de lançamentos.

Duas consequências decorrem disso: mais mudanças significam maior probabilidade de falhas e combinações inéditas; e o código passa a ser escrito por uma combinação humano–modelo, com grande parte nunca tendo sido redigida linha por linha por uma pessoa de engenharia, enfraquecendo a intuição sobre o comportamento interno quando algo quebra.

## O ponto cego no código gerado por IA

Um estudo de 2026 pediu a modelos que gerassem serviços com falhas injetadas. O código executou e produziu muitos logs, mas apenas uma pequena fração das falhas injetadas pôde ser localizada usando os sinais emitidos; mesmo instruir o modelo explicitamente a melhorar a observabilidade trouxe ganhos limitados.

Isso bate com a prática: a IA vai bem no caminho feliz, mas frequentemente não sabe onde nem como registrar caminhos de exceção. Seus logs podem sair como texto não estruturado, sem trace IDs nem contexto de negócio, e continuam impossíveis de consultar quando algo dá errado. A IA aumenta o volume de código produzido, não a qualidade da observabilidade. Somando o não determinismo — o mesmo pedido pode gerar implementações diferentes — os testes não cobrem todas as variantes, fazendo da telemetria real em produção a única camada de verificação que cobre todo o comportamento.

## Observabilidade como camada de feedback para ciclos com IA

O ciclo de desenvolvimento passa a ser:

```text
Planejar → Gerar → Implantar → Testar → Observar → Alimentar o próximo plano com as observações
```

A primeira metade é acelerada pela IA; a parte após a implantação precisa ser sustentada pela observabilidade. Quando agentes conseguem ler traces, logs e métricas e ajustar a próxima geração, a telemetria vira insumo para sua autocorreção — evidência estruturada sobre qual requisição, rota, downstream e taxa de erro, em vez de uma mensagem de erro que um humano precisa traduzir.

Isso eleva a régua da instrumentação: sinais destinados à IA precisam ser estruturados, nomeados de forma consistente e carregar contexto completo, ou o agente se perde no ruído exatamente como um humano. Convenções semânticas, wide events e propagação de contexto passam a importar ainda mais porque humanos e máquinas leem os mesmos fatos consultáveis.

Sem uma camada confiável de observação, rodar esse ciclo de forma autônoma é perigoso: um agente pode iterar sobre feedback errado e amplificar um problema pequeno em uma alteração grande. É preciso enxergar com clareza antes de deixá-lo mudar coisas por conta própria.

## Observar a própria IA e o novo papel da engenharia

ODD também significa observar o próprio agente: quais ferramentas ele chama, quais arquivos lê, quantos tokens consome, se ultrapassa limites. A abordagem comum é limitar primeiro o raio de impacto — um responsável por tarefa, um diretório por workspace, confirmação obrigatória para pushes em branches compartilhadas — e depois usar métricas para acompanhar comportamento e custo dentro desses limites.

O papel da engenharia muda. Escrever manualmente cada linha deixa de ser o valor central; torna-se mais importante:

- definir o que conta como sucesso e o que conta como falha;
- projetar SLIs/SLOs e modelos de campos utilizáveis tanto por humanos quanto por máquinas;
- ler evidências para julgar se uma mudança feita por IA melhorou o sistema ou introduziu risco;
- estabelecer limites e orçamentos para os agentes.

Com menos tempo gasto escrevendo código à mão, saber formular boas perguntas e projetar campos e SLOs com clareza passa a pesar mais; as convenções de instrumentação tornam-se um trabalho de design tão importante quanto interfaces e estruturas de dados.

## Como implementar

1. **Comece cada demanda com uma pergunta a responder após o lançamento**, mesmo que em uma frase; se você não consegue formulá-la, ainda não pensou bem no porquê de entregar aquilo.
2. **Torne a instrumentação parte dos critérios de aceite**: eventos principais, campos e contexto de trace precisam estar presentes, ou o trabalho não está pronto.
3. **Reutilize wide events e convenções semânticas** com nomenclatura e granularidade unificadas — especialmente ao alimentar dados para a IA.
4. **Verifique no lançamento, começando pequeno**: consulte os dados planejados logo após um canary, como etapa fixa, em vez de esperar por alertas.
5. **Devolva as revisões para a próxima iteração**: adicione instrumentação se faltarem dados, revise hipóteses se o julgamento estava errado.
6. **Restrinja o código gerado por IA**: exija eventos estruturados com contexto de trace nos padrões de código e nos prompts dos agentes; dê aos agentes ferramentas de consulta para autocorreção, mas mantenha aprovação humana para mudanças críticas.

## Equívocos comuns

- **ODD é apenas mais monitoramento e dashboards**: dashboards são resultado; o centro está em perguntas antecipadas, instrumentação entregue com o código e decisões guiadas por evidências.
- **Se a IA escreve código, humanos não precisam de observabilidade**: quanto mais código gerado e não determinístico existe, mais evidência de produção é necessária.
- **Instrumentação automática resolve tudo sozinha**: ela cobre frameworks padrão; caminhos de exceção e campos de negócio ainda precisam de design intencional.
- **ODD serve apenas para grandes empresas**: times pequenos podem adotá-lo com o hábito de definir perguntas antes de instrumentar, usando ferramentas leves.
- **ODD substitui testes**: testes cobrem caminhos conhecidos, ODD lida com combinações desconhecidas em produção; ambos se complementam.
- **Observabilidade é trabalho de operações**: o ODD devolve isso para quem desenvolve — quem escreve o código precisa conseguir enxergar seu comportamento em produção.

## Resumo

O ODD traz o ciclo "perguntar–coletar–verificar–revisar" para a fase de desenvolvimento, fazendo com que os dados reais de produção orientem as mudanças. Ele complementa os testes e fornece a base de dados para os SLOs. Como a IA acelera a produção de código e torna inviável revisar cada comportamento linha por linha, a telemetria de produção passa a ser a base comum para validar mudanças e restringir agentes. Primeiro é preciso enxergar o sistema com clareza; só depois faz sentido automatizar alterações de código.

Os próximos artigos abordarão propagação de contexto e amostragem, como conectar logs estruturados a wide events, como operar o Collector em produção e governança da observabilidade de agentes de IA.

## Leitura adicional

- [Martin Fowler — TestDrivenDevelopment](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- [InfoQ — Observability-Driven Development (Chinese edition)](https://www.infoq.cn/article/l*miqlqk3jkagq2bsivt)
- [Can Large Language Models Generate Observability-Aware Code? (arXiv, 2026)](https://arxiv.org/html/2607.05785)
- [Thoughtworks — What agents do when you're not looking](https://www.thoughtworks.com/insights/blog/generative-ai/what-agents-do-when-you-arent-looking)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/concepts/)
