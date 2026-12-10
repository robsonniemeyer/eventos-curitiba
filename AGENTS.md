# Diretrizes

Regras para manutenção da agenda de eventos em Curitiba ([`README.md`](./README.md)).

## Princípios

- **Agent-agnostic e reprodutível:** Estas regras são independentes de ferramenta, modelo ou plataforma. Qualquer pessoa, agente de IA ou script que siga este documento deve produzir o mesmo resultado a partir das mesmas fontes.
- **KISS e Mobile-First:** Sem emojis, sem tabelas largas, sem separadores excessivos e sem dependências externas além de Markdown padrão.

## Escopo

- **Janela:** De hoje até 1 mês à frente, inclusivo nos dois extremos, com a data de última atualização no topo do `README.md`. Eventos do dia atual permanecem listados até o fim do dia.
- **Alterações:** Eventos cancelados ou adiados para fora da janela são removidos na atualização (nunca riscados).
- **Estrutura:** Cada categoria ou local com agenda no período usa um título `##` (H2), sempre com o nome popular (ex.: `Arena da Baixada`, `Couto Pereira`, `Vila Capanema`).
- **Ordem:** `## Feriados` primeiro, seguido pelos locais em ordem alfabética. Dentro de cada seção, os itens seguem ordem cronológica crescente, com desempate por ordem alfabética do nome do evento ou feriado.
- **Feriados:** Listar apenas feriados oficiais (nacionais, estaduais e municipais). Pontos facultativos entram apenas como nota breve em itálico, quando relevantes.
- **Eventos em estádios:** Jogos de futebol masculino e shows com data e horário definidos.

## Formatação

- **Tom afirmativo:** Listar apenas o que está confirmado. Se não houver eventos ou feriados no período, omitir silenciosamente — inclusive o título `##` da seção, evitando cabeçalhos vazios.
- **Templates fixos (uma linha por item, marcador `-`, travessão `—`, zero à esquerda):**
  - Feriado: `- **DD/MM (Dia)** — Nome do feriado *(Esfera)*`
  - Evento: `- **DD/MM (Dia), HHhMM** — Nome do evento *(contexto)*`
- **Dias da semana:** Usar sempre as abreviações fixas `Dom`, `Seg`, `Ter`, `Qua`, `Qui`, `Sex`, `Sáb`.
- **Distinção jogo/show:** Jogos trazem a competição no contexto (ex.: `*(Paranaense 2027, 1ª rodada)*`); shows trazem o marcador `Show` (ex.: `*(Show)*`).
- **Horários:** Padrão 24h com zero à esquerda no fuso `America/Sao_Paulo` (ex.: `09h00`, `18h00`), sempre referente à **abertura dos portões** (sinalizado no cabeçalho do `README.md`). Para shows, usar o horário oficial de abertura dos portões; para jogos de futebol, calcular 2 horas antes do horário oficial de início da partida.
- **Notas:** Curtas e em itálico, apenas quando estritamente necessárias.

## Fontes

- Usar apenas fontes oficiais (Prefeitura, Governo Estadual/Federal, FPF, CBF, CONMEBOL, sites oficiais de clubes e agendas/bilheterias oficiais de shows) e conferência em imprensa confiável.
- Registrar toda URL consultada e a data de verificação no [`SOURCES.md`](./SOURCES.md), seguindo a mesma ordem de seções do `README.md`. Priorizar URLs fixas das páginas oficiais e incluir links pontuais apenas quando necessário para comprovar um evento específico.