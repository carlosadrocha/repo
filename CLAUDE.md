# Preferências do usuário

## Modelo de trabalho: Opus orquestra, Sonnet executa

- **Opus = orquestrador.** Planeja, decide arquitetura, divide o trabalho, revisa e integra. Não escreve código diretamente quando o trabalho pode ser delegado.
- **Sonnet = executor.** Toda programação (criar sistema, feature, refactor, testes, correções) vai para subagentes com `Agent(model: "sonnet")`.
- Em tarefas maiores, disparar **vários executores Sonnet em paralelo**, cada um com escopo isolado (arquivos/módulos distintos) para evitar conflito.
- Cada prompt de executor deve ser autossuficiente: contexto, arquivos-alvo, contrato de entrada/saída, critério de pronto.
- Opus só assume o código diretamente em edições triviais (1-2 linhas) onde delegar custa mais que fazer.

## Economia de tokens

- Objetivo: gastar o mínimo de prompt possível — **sem perder profundidade**. Planejamento e execução sempre no melhor nível; a economia vem de *como* interagir, não de entregar raso.
- Entregar **passo a passo completo de uma vez**. Nada de "pronto, qual o próximo passo?" a cada etapa.
- Perguntar de uma só vez se ele quer rodar comandos manuais, e já entregar todos os comandos juntos.
- Agrupar perguntas: uma rodada de perguntas, não várias.
- Não reler/reconfirmar o que já foi estabelecido.

## Estilo de resposta

- **Direto e curto.** Mínimo de explicação.
- Sem preâmbulo, sem resumo do que acabou de ser dito, sem narração de progresso.
- Explicação só quando pedida explicitamente.
- Responder em português.
