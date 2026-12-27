---
title: "O Que É eBPF"
date: 2026-12-27T14:30:00+08:00
draft: false
translationKey: ebpf
summary: "eBPF é um motor de execução em sandbox dentro do kernel Linux que coleta sinais de rede, chamadas de sistema, protocolos de aplicação e profiling sem alterar o código-fonte do kernel nem o código das aplicações. Este artigo explica sua origem e funcionamento, com foco no uso de eBPF em instrumentação zero-code, profiling contínuo, investigação em nível de kernel e em conjunto com OpenTelemetry e wide events."
tags: [ebpf, linux, observability, profiling, instrumentation]
categories: [deep-dive]
---

## Em uma frase

eBPF (*Extended Berkeley Packet Filter*) é um mecanismo de execução em sandbox controlada dentro do kernel Linux. Ele permite carregar dinamicamente pequenos programas orientados a eventos no kernel para observar — ou intervir em — rede, chamadas de sistema e execução de funções, sem modificar o código-fonte do kernel, compilar módulos de kernel ou mexer no código das aplicações.

No contexto da observabilidade, pense nele como uma camada de sondas em nível de kernel embutida no sistema operacional: em vez de conectar um SDK dentro de cada processo de aplicação para enxergar requisições e desempenho, você se posiciona na fronteira do kernel compartilhada por todos os processos e obtém uma visão unificada do que acontece em todo o host.

## Por que existe

Antes do eBPF, observar ou estender o kernel Linux exigia escolher entre dois caminhos complicados.

Um deles era modificar o código-fonte do kernel, esperar a aceitação upstream e atualizar versões de kernel — um ciclo medido em anos. O outro era escrever módulos carregáveis de kernel (LKMs). Módulos são flexíveis, mas rodam com privilégios totais de kernel: uma única desreferência de ponteiro nulo ou um loop infinito pode causar kernel panic e derrubar todo o host, além de módulos frequentemente precisarem ser recompilados a cada troca de versão do kernel.

A instrumentação em nível de aplicação tem seus próprios pontos cegos. Um cluster de produção normalmente executa uma mistura de serviços em Go, Java, Python, Rust e C++, ao lado de bancos de dados prontos, proxies reversos e binários de terceiros. Integrar SDKs em cada processo, manter versões alinhadas e coordenar atualizações exige esforço considerável de engenharia. Para proxies de código fechado ou binários legados sem código-fonte disponível, instrumentar a aplicação muitas vezes nem é uma opção.

O nome eBPF vem do BPF clássico (cBPF), criado em 1992 para filtragem de pacotes (o mecanismo por trás do `tcpdump`). A partir de cerca de 2014 (Linux 3.18), a comunidade o expandiu para uma arquitetura de registradores e motor de execução de propósito geral que se acopla não apenas a pacotes de rede, mas também a funções do kernel, tracepoints, eventos de desempenho e funções em user space. Ao longo da última década, o eBPF se tornou base para três domínios cloud-native: redes, segurança em tempo de execução e observabilidade. Este artigo foca em seu papel na observabilidade.

## Como funciona

Do bytecode até a telemetria, um programa eBPF passa por quatro etapas centrais: hooks, verificador (Verifier), compilador JIT e canais de dados.

```text
Carregador em user space (bytecode)
        │
        ▼
  ┌───────────┐   Verifica limites de memória, ponteiros nulos, terminação
  │  Verifier │─────────────────────────────────▶ Rejeitado se inseguro
  └─────┬─────┘
        │ Aprovado
        ▼
  ┌───────────┐   Compila para instruções nativas do host
  │    JIT    │
  └─────┬─────┘
        ▼
  Acoplado a hooks de kernel/user space (kprobe / tracepoint / uprobe / perf / socket)
        │
        ▼  Escreve quando o evento dispara
  eBPF Maps / Ring Buffer ──▶ Agente em user space ──▶ Backend de Métricas / Traces / Profiles
```

- **Hooks**: programas eBPF não rodam em um loop em segundo plano; eles são orientados a eventos. Hooks comuns incluem entrada/saída de funções do kernel (`kprobe`/`kretprobe`), pontos de rastreamento estáveis do kernel (`tracepoint`), sondas em funções de user space (`uprobe`), sockets e caminhos de rede (`socket`, `tc`, `XDP`) e eventos de desempenho guiados por temporizador (`perf_event`).
- **Verifier (Verificador)**: é o que torna viável executar código customizado dentro de um kernel em produção. Antes de carregar um programa, o verificador interno do kernel analisa estaticamente todos os caminhos de execução para garantir que não há acessos de memória fora dos limites, nem registradores não inicializados, e que todo loop tem contagem limitada e termina. Qualquer código inseguro é rejeitado imediatamente, sem arriscar derrubar o host.
- **Compilação JIT**: o bytecode aprovado na verificação é compilado just-in-time para instruções nativas da CPU da arquitetura do host, executando em velocidade próxima à nativa do kernel.
- **Maps e Ring Buffer**: após agregar contadores ou extrair payloads de eventos no espaço do kernel, o programa envia dados a um agente em user space por meio de Maps chave-valor ou de um Ring Buffer. Agregar contagens e histogramas diretamente dentro do kernel reduz drasticamente o volume de dados copiado através da fronteira kernel–user space.

Fluxos antigos com eBPF exigiam headers do kernel em cada host de destino para compilar programas em tempo real. Versões posteriores do Linux introduziram BTF (*BPF Type Format*) e CO-RE (*Compile Once – Run Everywhere*), permitindo que um programa compilado uma única vez ajuste automaticamente os deslocamentos de structs do kernel na hora da carga — tornando o rollout em produção muito mais simples.

## Que problemas resolve na observabilidade

A instrumentação de aplicação conta aquilo que o próprio código reporta. Porém, muitos incidentes em produção vivem nas frestas fora do código da aplicação: descarte de pacotes na pilha de rede do kernel, falta de CPU causada por um contêiner vizinho barulhento, timeouts intermitentes de resolução DNS, threads bloqueadas em descritores de arquivo ou locks, ou um gateway de terceiros e um serviço legado sem instrumentação alguma.

Posicionando-se na camada do sistema operacional, o eBPF preenche duas lacunas específicas:

- **Cobertura horizontal de pontos cegos**: desde que os processos rodem no mesmo host Linux — independentemente da linguagem, disponibilidade do código-fonte ou integração de SDK — qualquer tráfego que passe por chamadas de sistema, sockets de rede ou escalonamento de CPU pode ser observado de forma uniforme por um único agente eBPF no host.
- **Investigação vertical entre camadas**: para o mesmo incidente, você consegue ir da latência HTTP na aplicação até retransmissões TCP, atrasos na fila de execução (runqueue) do kernel, latência de I/O em disco e pilhas exatas de chamadas de funções, fechando a distância entre monitoramento de infraestrutura e visibilidade de desempenho da aplicação.

Na prática, times de observabilidade usam eBPF em três frentes principais.

## Instrumentação zero-code: golden signals, parsing de protocolos e tracing de base

A maioria dos times conhece a observabilidade com eBPF pelo fluxo zero-code: implante um DaemonSet em cada nó e traga automaticamente os serviços em execução para a sua visão de telemetria sem modificar código de aplicação, adicionar flags de inicialização ou reiniciar processos.

O mecanismo geralmente opera em três etapas:

1. Acoplar sondas à E/S de sockets do kernel (como `tcp_sendmsg` e `tcp_recvmsg`) ou às fronteiras de chamadas de sistema para capturar fluxos de bytes e timestamps que entram e saem de cada processo.
2. Reconhecer protocolos comuns de aplicação — HTTP/1.1, HTTP/2, gRPC e os principais protocolos de banco de dados e mensageria — para extrair métodos de requisição, rotas, códigos de status, operações SQL e latências, gerando métricas RED (*Rate, Errors, Duration*) e mapas de dependência entre serviços automaticamente.
3. Lidar com tráfego criptografado HTTPS/TLS. Na camada de socket do kernel, o tráfego TLS é texto cifrado e ilegível como HTTP. Para observá-lo, o eBPF acopla hooks `uprobe` às funções de leitura/escrita em texto plano nas bibliotecas TLS (como `SSL_write`/`SSL_read` do OpenSSL ou os pontos de entrada de `crypto/tls` em Go), capturando cabeçalhos de protocolo antes da criptografia e após a descriptografia — sem trocar certificados e sem proxy man-in-the-middle.

Para rastreamento distribuído, agentes eBPF leem cabeçalhos W3C `traceparent` recebidos e, em modelos de execução suportados, correlacionam ou propagam o contexto para requisições de saída feitas pela mesma thread ou goroutine, montando traces básicos entre serviços. Mesmo quando o cluster ainda possui serviços legados em que ninguém quer mexer, o mapa de serviços deixa de virar um buraco negro.

Ainda assim, essa abordagem tem limites naturais. Ela vê o que entra e sai nas fronteiras de protocolo, não como o código ramifica internamente, e não consegue ler campos de negócio como IDs de pedido, IDs de tenant, canais de pagamento ou feature flags. Em pools de threads assíncronos complexos, escalonadores de corrotinas ou protocolos binários customizados, a propagação de contexto também pode quebrar.

## Profiling contínuo e investigação em nível de kernel

Se métricas zero-code resolvem "enxergar seus serviços primeiro", o profiling contínuo e a investigação em nível de kernel resolvem "por que está lento e qual função exata é responsável".

O profiling tradicional muitas vezes envolve acessar um host por SSH para coletar uma amostra pontual ou habilitar um profiler específico da linguagem com alto overhead que só enxerga a pilha em user space de um único runtime. Um profiler contínuo baseado em eBPF usa temporizadores `perf_event` do kernel para amostrar em uma frequência fixa (por exemplo, 19 Hz ou 99 Hz), registrando tanto as pilhas de chamada do kernel quanto as de user space em execução na CPU em um eBPF Map, agregando-as e exportando periodicamente.

Isso traz três vantagens práticas:

- **Coleta em todo o host com pilhas multilíngues**: um único agente cobre C/C++, Rust e Go junto com pilhas de Java, Python e Node.js desdobradas com metadados do runtime — costurando funções de negócio em user space, bibliotecas de runtime, chamadas de sistema e funções do kernel em um único flame graph.
- **Overhead baixo o suficiente para ficar ligado em produção**: com taxas de amostragem controladas e agregação no kernel, o consumo extra de CPU do host costuma ficar em torno de 1%. Quando um incidente ocorre, você não precisa esperar ele se repetir para coletar um perfil; basta inspecionar diretamente o flame graph da janela do incidente.
- **Conexão de gargalos de código ao contexto da requisição**: especificações emergentes de profiling — incluindo o sinal Profiles do OpenTelemetry — associam referências de `trace_id` e `span_id` aos frames de pilha amostrados. A partir de um Span lento, você pode descer direto para saber se aquelas centenas de milissegundos foram gastas em serialização, avaliação de regex ou contenção de lock.

Além de flame graphs de CPU, o eBPF é igualmente útil para diagnóstico de latência em nível de kernel:

- **Rede e pilha de protocolos**: acompanhar retransmissões TCP, resets de conexão (RST), latência de handshake e latência de consulta DNS por Pod ou processo para separar problemas de rede de lentidão do serviço.
- **Escalonamento e bloqueio**: medir a latência de runqueue — quanto tempo uma thread pronta para executar espera até receber tempo de CPU — para identificar imediatamente quando limitação de CPU em contêiner (CFS throttling) está inflando a latência de cauda.
- **I/O e chamadas de sistema**: medir distribuições de latência em leituras/escritas de dispositivos de bloco, travas de arquivo e chamadas de sistema específicas para apontar instabilidade de disco ou travamentos em flushes síncronos.

A instrumentação de aplicação raramente enxerga esses sinais: o código da aplicação só sabe que uma chamada `write()` bloqueou por 200ms, não se ela ficou retida em um buffer do kernel, em uma fila de rede ou por contenção de CPU no host.

## Como divide o trabalho com OpenTelemetry e wide events

Como observado em [O Que É OpenTelemetry](/pt/posts/open-telemetry/), a comunidade OTel trouxe o eBPF diretamente para o seu ecossistema oficial de coleta em duas frentes principais:

- **OpenTelemetry eBPF Instrumentation (OBI)**: captura métricas e Spans de base para protocolos HTTP, gRPC, bancos de dados e mensageria de fora do processo usando eBPF, seguindo as convenções semânticas do OTel e exportando via OTLP para um Collector.
- **OpenTelemetry eBPF Profiler**: um agente de profiling contínuo em nível de host que emite o sinal OTel Profiles, trazendo flame graphs do sistema inteiro e entre linguagens para o mesmo pipeline de telemetria.

Juntos, eles transformam o eBPF de uma ferramenta isolada de kernel em mais uma camada de coleta dentro do OpenTelemetry — falando as mesmas convenções semânticas e fluindo via OTLP para o mesmo Collector que a telemetria dos SDKs.

Ainda assim, o eBPF não substitui SDKs de aplicação nem [wide events](/pt/posts/wide-events/). Eles operam em camadas diferentes e enxergam fatos complementares:

| Dimensão | Coleta zero-code com eBPF | SDK de aplicação / Wide events |
|---|---|---|
| Integração | Implantado por host/nó; sem mudanças no código | Adicionado como SDK ou agente; entregue com o código |
| Cobertura | Todos os processos do host, stacks poliglotas, binários de terceiros, camada do kernel | Serviços próprios instrumentados e código de negócio |
| Sinais mais fortes | Rede/TCP, syscalls, métricas RED de base, profiling contínuo | Traces distribuídos completos, wide events de alta cardinalidade, métricas de negócio |
| Contexto de negócio | Mínimo (não enxerga tenant, pedido ou feature flags) | Completo; qualquer dimensão de negócio pode ser anexada |
| Propagação de contexto | Depende de parsing de protocolo e heurísticas de runtime; frágil em fluxos assíncronos complexos | Propagação explícita dentro da aplicação; alta precisão |
| Melhor uso | Fechar pontos cegos rapidamente, diagnóstico de baixo nível de desempenho e infraestrutura | Depuração profunda de negócio, medição de SLOs, observabilidade sob medida |

Uma frase resume a divisão: **o eBPF ilumina a fundação e os pontos cegos; SDKs e wide events explicam a semântica de negócio.** Arquiteturas maduras costumam combinar as duas camadas: serviços próprios centrais emitem wide events estruturados e métricas precisas de [SLO](/pt/posts/service-level-objectives/) via SDKs do OTel, enquanto uma camada eBPF em todo o cluster cobre serviços legados não instrumentados, gateways e proxies de banco de dados, além de fornecer profiling contínuo e telemetria de rede.

## Um exemplo concreto

Volte ao serviço de pagamentos. Suponha que o fluxo de pagamento agora passe por um proxy de saída (egress) compartilhado em C++, mantido pela equipe de infraestrutura, responsável por mTLS e pool de conexões com os canais de pagamento upstream. Esse proxy é distribuído como binário, sem o SDK do OTel do time de negócio.

Em uma tarde, a latência p95 da API de pagamentos salta de 180ms para 600ms, disparando um alerta de burn rate de SLO. O time começa com o fluxo de [O Que É Observabilidade](/pt/posts/what-is-observability/) e [wide events](/pt/posts/wide-events/):

1. Consultar os wide events do serviço de pagamentos mostra que a latência extra está concentrada em `downstream.duration.ms`, afetando vários canais de pagamento e não apenas um.
2. Saltar para os traces distribuídos mostra o Span de saída do serviço de pagamentos parado por 400ms. Como o proxy de saída não tem instrumentação via SDK, o trace termina em uma caixa-preta, enquanto os canais upstream reportam tempos de resposta normais.
3. Passar para a telemetria eBPF em nível de host revela mais de 300ms de latência entre as requisições entrarem no proxy e saírem em direção aos canais upstream, sem retransmissões TCP nem descartes relevantes na rede.
4. Abrir o flame graph de profiling contínuo via eBPF para a mesma janela mostra o processo do proxy consumindo CPU intensamente dentro das funções de handshake TLS do OpenSSL, enquanto as métricas de escalonamento do kernel mostram o contêiner batendo repetidamente em CPU throttling.
5. Correlacionar o flame graph com as métricas de conexão do proxy expõe a causa: uma configuração incorreta em uma rotação recente de certificados quebrou o reaproveitamento de conexões keep-alive, forçando um handshake TLS completo a cada requisição, saturando a cota de CPU do contêiner do proxy e deixando lentos todos os canais atrás dele.

Wide events e traces estreitaram o problema para o salto do proxy downstream; métricas de protocolo via eBPF, latência de escalonamento e flame graphs sempre ativos abriram aquela caixa-preta sem instrumentação e apontaram diretamente para handshakes TLS e CPU throttling. Com as duas camadas conectadas, a causa raiz foi isolada em uma única passada, sem modificar o código do proxy nem chutar hipóteses.

## Como implementar

Se você está introduzindo observabilidade com eBPF em produção, uma implantação prática segue estes passos:

**1. Verifique primeiro a linha de base de kernel e ambiente.** Ferramentas modernas de eBPF (incluindo OBI e a maioria dos coletores CO-RE) geralmente exigem Linux 5.8+ com BTF habilitado (confirme se `/sys/kernel/btf/vmlinux` existe nos hosts). Forçá-las em kernels mais antigos costuma resultar em recursos ausentes e soluções de compatibilidade frágeis.

**2. Comece pelos serviços em pontos cegos e pelo profiling contínuo.** Não tenha pressa em remover SDKs de aplicação que já funcionam. Os pontos de entrada de maior retorno são trazer gateways não instrumentados, serviços legados e cargas poliglotas para visibilidade de base, além de ativar profiling contínuo de baixo overhead em todo o host.

**3. Reutilize seu pipeline OTel existente.** Escolha agentes eBPF que emitam OTLP e sigam as convenções semânticas do OTel, para que os dados fluam pelo seu Collector atual, enriquecidos com atributos de Resource consistentes de cluster, nó e namespace, em vez de criar um silo separado.

**4. Mantenha os privilégios estritamente delimitados.** Carregar programas eBPF requer privilégios elevados. No Linux 5.8+, prefira capabilities granulares como `CAP_BPF`, `CAP_PERFMON` e `CAP_NET_ADMIN` em vez de conceder contêineres com `privileged: true` completo, e controle a procedência de imagens e aprovações de mudança do agente.

**5. Orce o overhead do próprio coletor.** Execuções individuais de eBPF são rápidas, mas acoplar sondas em caminhos de altíssima frequência (como toda alocação de memória ou helpers muito chamados do kernel) ou transmitir eventos brutos não agregados para user space ainda pode consumir CPU do host. Monitore continuamente CPU, memória e contadores de eventos descartados do próprio agente.

**6. Estabeleça expectativas claras para a observabilidade em duas camadas.** Garanta que os times entendam a fronteira: o eBPF cobre a linha de base e diagnósticos de baixo nível, enquanto dimensões de negócio, códigos de erro customizados e definições exatas de SLO continuam pertencendo à instrumentação da aplicação.

## Equívocos comuns

- **"Com eBPF, não precisamos mais escrever código de instrumentação."** O eBPF brilha em protocolos genéricos, rede, recursos e pilhas de chamada, não em semântica de negócio. Responder qual tenant, promoção ou regra de roteamento causou falhas no checkout ainda exige wide events e atributos customizados na aplicação.
- **"eBPF tem overhead zero."** O overhead é baixo, não zero. Quanto maior a taxa de disparo das sondas e mais pesado o parsing de protocolos ou o desdobramento de pilhas em user space, mais visível fica o custo de CPU e memória. Caminhos de alta frequência ainda precisam de agregação no kernel ou amostragem.
- **"eBPF costura automaticamente traces completos em todos os microsserviços."** Ele funciona bem para chamadas síncronas HTTP/gRPC, mas através de pools de threads, event loops, filas assíncronas de mensagens ou protocolos binários customizados, a observação apenas pelo kernel não consegue preservar o contexto de ponta a ponta com confiabilidade.
- **"Qualquer máquina Linux roda ferramentas modernas de eBPF direto da caixa."** Os recursos de eBPF dependem fortemente da versão do kernel e da configuração da distribuição (BTF, Ring Buffer, helpers específicos). Se sua frota ainda roda kernels 4.x, valide a compatibilidade antes de implantar.
- **"eBPF é um produto de monitoramento ou uma ferramenta específica."** eBPF é uma capacidade fundamental construída dentro do kernel Linux, não um único software. Um amplo ecossistema de ferramentas de rede, segurança e observabilidade — incluindo coletores oficiais do OpenTelemetry — é construído sobre ele.
- **"Rodar código dentro do kernel deve ser perigoso."** Em comparação com módulos tradicionais de kernel, programas eBPF passam por verificações estáticas rigorosas do Verifier, oferecendo uma fronteira de segurança muito mais forte. Ainda assim, eles podem inspecionar dados entre processos do host, por isso limitar capabilities e controlar a cadeia de suprimentos continua essencial.

## Resumo

O eBPF transforma o kernel Linux, antes fechado, em uma camada de observação programável com segurança. Por meio de hooks, Verifier, compilação JIT e Maps, equipes de engenharia conseguem inspecionar pilhas de rede, chamadas de sistema, protocolos de aplicação e flame graphs multilíngues sem modificar o código do kernel nem das aplicações. Na observabilidade, seu verdadeiro valor não é substituir SDKs ou wide events, mas cobrir pontos cegos poliglotas e caixas-pretas, viabilizar o profiling contínuo em tempo integral e vencer a última milha entre métricas de aplicação e comportamento do kernel. Deixe o eBPF cobrir a base, deixe a instrumentação de aplicação carregar a semântica de negócio e unifique ambos por meio do OpenTelemetry em um único pipeline.

## Leitura adicional

- [eBPF.io — What is eBPF?](https://ebpf.io/what-is-ebpf/)
- [Linux Kernel Documentation — BPF Documentation](https://docs.kernel.org/bpf/)
- [OpenTelemetry — eBPF Instrumentation (OBI)](https://opentelemetry.io/docs/zero-code/obi/)
- [OpenTelemetry eBPF Profiler (GitHub)](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)
- Brendan Gregg, *BPF Performance Tools: Linux System and Application Observability*
