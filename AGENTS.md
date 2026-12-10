# Agenda Curitiba — Diretrizes de Execução

**Comando imediato:** Ao receber este documento, execute a busca para hoje e responda diretamente no chat com a **agenda em Markdown limpo no topo**, seguida de `---` e do **rodapé compacto de fontes**. Não peça confirmação e não exporte arquivos.

## 1. Data e Janela
- **Data (`D+0`):** Confirmar hoje em `America/Sao_Paulo` (se incerto no ambiente, perguntar ao usuário antes de buscar).
- **Janela:** `D+0` a `D+30` (inclusivo), considerando `D+0` inteiro (`00:00`–`23:59` BRT).

## 2. Regras de Confiabilidade
- **Zero memória de treino:** Todo jogo ou show exige evidência ao vivo nesta execução com **ano (`AAAA`) confirmado** na fonte.
- **Checagem dupla:** Cada estádio só é verificado após pesquisar **jogos e shows separadamente**.
- **Falha parcial:** Fonte acessível sem eventos = **verificada**. Marcar `Não verificado` só se a fonte falhar ou sem busca web (sem web, listar ao menos os feriados).
- **Atualizações:** Prevalece a publicação mais recente; checar adiamentos, cancelamentos e trocas de local.

## 3. Escopo, Aliases e Fontes
- **Estádios:** `Arena` (Arena da Baixada / Mário Celso Petraglia / *naming rights*), `Couto` (Couto Pereira / Major Antônio Couto Pereira), `Vila` (Vila Capanema / Durival Britto e Silva).
- **Trava de confirmação:** Incluir na agenda apenas jogos e shows com **data e horário confirmados**. Horário-padrão de *Tabela Básica* (mesmo replicado em material promocional de clube) só conta como confirmado após desmembramento oficial da federação.
- **Jogos:** Apenas futebol profissional principal (clubes masculino/feminino e Seleções) com bilheteria/acesso aberto nos 3 estádios (excluir base, amador, CT e portões fechados). Validar o **estádio confirmado** e deduplicar clássicos. Nomes locais: `Athletico`, `Coritiba`, `Paraná`.
  - *Autoridade:* `conmebol.com`, `cbf.com.br`, `federacaopr.com.br` > `athletico.com.br`, `coritiba.com.br`, `paranaclube.com.br`. *Fallback:* `ge.globo.com`.
- **Shows/Eventos:** Uso de arquibancada/gramado com acesso/ingresso aberto (excluir tours, camarotes e eventos privados).
  - *Fontes:* `ingresse.com`, `eventim.com.br`, `ticketmaster.com.br`, `diskingressos.com.br` > sites dos estádios/clubes > `curitibacult.com.br`.

## 4. Feriados Oficiais em Curitiba (embutidos, sem pontos facultativos)
Incluir sempre como item próprio, sem buscar em portais governamentais:
- **Fixos:** `01/01` Confraternização Universal · `21/04` Tiradentes · `01/05` Dia do Trabalho · `07/09` Independência do Brasil · `08/09` Nossa Senhora da Luz dos Pinhais · `12/10` Nossa Senhora Aparecida · `02/11` Finados · `15/11` Proclamação da República · `20/11` Dia Nacional de Zumbi e da Consciência Negra · `25/12` Natal.
- **Móveis (Sexta-Feira Santa · Corpus Christi):** `2026` 03/04 · 04/06 | `2027` 26/03 · 27/05 | `2028` 14/04 · 15/06 | `2029` 30/03 · 31/05 | `2030` 19/04 · 20/06.
- **Eleições (feriado nacional):** 1º turno fixo (`2026` 04/10 · `2028` 01/10 · `2030` 06/10). 2º turno condicional, incluir **somente se confirmado após o 1º turno** (`2026` 25/10 · `2028` 29/10 · `2030` 27/10).

## 5. Formato de Saída
1. **Agenda (topo):** Seguir exatamente o estilo visual do Exemplo Canônico (sem `##` e sem dia da semana).
   - **Horário:** Início oficial em 24h (em shows com apenas um horário publicado, usar esse; se houver portões e show, usar o início do show).
   - **Ordem na mesma data:** `Feriado` > `HH:MM` crescente > alfabética. Eventos em dia de feriado recebem `**[Feriado]**` ao final.
   - **Sem itens:** `Nenhum feriado ou evento confirmado no período.`
2. **Rodapé (após `---`):**
   - *Opcional:* Incluir `*Sem tabela detalhada na janela: ...*` **somente** se houver campeonato na janela ainda sem horários confirmados (apenas o nome do campeonato, sem datas provisórias).
   - **Fontes:** Links Markdown compactos (`[Rótulo](URL)`) mapeando cada evento 1-para-1 e confirmando estádios sem eventos (sem URLs brutas).

## 6. Exemplo Canônico
~~~markdown
# Curitiba — Próximos 30 dias

*10/12/2026 a 09/01/2027 · Verificado em 10/12/2026: Arena, Couto, Vila*

- **19/12 · 16:00** — Alok: Áurea Tour *(Couto)*
- **25/12** — Natal *(Feriado)*
- **25/12 · 19:00** — Show Especial de Natal *(Arena)* **[Feriado]**
- **06/01 · 20:00** — Athletico x Azuriz *(Arena)*

---

*Sem tabela detalhada na janela: Campeonato Paranaense 2027*

**Fontes:** [19/12 Alok](https://...) · [25/12 Show](https://...) · [06/01 Athletico](https://...) · [Vila sem eventos](https://...)
~~~