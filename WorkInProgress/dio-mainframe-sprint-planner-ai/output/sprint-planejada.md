# Sprint planejada — Rodada A

Simulação manual documentada, sem execução externa.

Aplicação do prompt pelo ChatGPT nesta conversa, com conferência dos totais. Não representa execução de uma integração externa.

| ID | Tipo | Urgência | Impacto | Prioridade |
|---|---|---|---:|---|
| MF001 | Incidente | Alta | 5 | P1 |
| MF002 | Segurança | Alta | 5 | P2 |
| MF003 | Conformidade | Alta | 4 | P3 |
| MF004 | Performance | Média | 4 | P5 |
| MF005 | Evolução | Baixa | 3 | P7 |
| MF006 | Dívida técnica | Baixa | 2 | P9 |
| MF007 | Documentação e testes | Média | 4 | P6 |
| MF008 | Documentação e testes | Baixa | 1 | P10 |
| MF009 | Modernização | Baixa | 3 | P8 |
| MF010 | Incidente | Alta | 5 | P1 |
| MF011 | Automação | Média | 3 | P6 (refinamento) |
| MF012 | Modernização | Baixa | 2 | P8 → P3 herdada |

### Sprint proposta

| Posição | ID | Item | Tipo | Urgência | Impacto | SP | Justificativa |
|---:|---|---|---|---|---:|---:|---|
| 1 | MF010 | Duplicidade de débitos | Incidente | Alta | 5 | 8 | P1: integridade financeira comprometida; desbloqueia MF007 e vence empate |
| 2 | MF001 | ABEND S0C7 | Incidente | Alta | 5 | 8 | P1: fechamento contábil interrompido |
| 3 | MF002 | RACF | Segurança | Alta | 5 | 5 | P2: exposição crítica de dados |
| 4 | MF012 | Copybook | Modernização | Baixa | 2 | 3 | P3 herdada de MF003: predecessor obrigatório; conjunto custa 11 SP |
| 5 | MF003 | Relatório | Conformidade | Alta | 4 | 8 | P3: prazo 18/12; MF012 planejado antes |
| 6 | MF004 | SQL Db2 | Performance | Média | 4 | 5 | P5: atraso de batch comprovado; cabe nos 8 SP então disponíveis |
| 7 | MF008 | Documentação JCL | Documentação e testes | Baixa | 1 | 3 | P10: cabe nos 3 SP restantes após itens superiores inviáveis |

**Total: 40 SP. Restante: 0 SP. Ocupação: 100%.**

### Fora desta sprint

| ID | SP | Motivo |
|---|---:|---|
| MF007 | 5 | P6: MF010 selecionado, mas restam somente 3 SP após MF004 |
| MF005 | 13 | P7: 13 SP excedem os 3 SP disponíveis |
| MF009 | 35 | P8: consome 87,5% da capacidade sozinho e não cabe nos 3 SP restantes |
| MF006 | 8 | P9: excede os 3 SP disponíveis |

### Precisa de refinamento

MF011 — estimativa ausente. Pergunta: quantos Story Points a equipe atribui à melhoria de monitoramento batch após refinamento?

### Riscos e validação

MF003 exige planejamento de execução e homologação compatível com 18/12; SP não são dias e não garantem cumprimento de prazo. MF007 adiado mantém risco residual de regressão; os critérios de aceitação de MF010 continuam obrigatórios. A ocupação integral não deixa folga explícita em pontos. O Product Owner deve validar a proposta com a equipe, incluindo calendário real e capacidade para incidentes.

Reconciliação: 12 itens = 7 selecionados + 4 adiados + 1 refinamento. Backlog conhecido: 101 SP = 40 selecionados + 61 adiados. MF011 não tem estimativa e não entra na soma.

## Rodada B — teste de reutilização

| Posição | ID | Tipo | Urgência | Impacto | SP | Justificativa |
|---:|---|---|---|---:|---:|---|
| 1 | R01 | Incidente | Alta | 5 | 13 | P1: CICS indisponível |
| 2 | R02 | Segurança | Alta | 5 | 8 | P2: vulnerabilidade crítica |
| 3 | R05 | Performance | Média | 4 | 5 | P5: degradação de batch |
| 4 | R07 | Documentação e testes | Média | 4 | 5 | P6: reduz risco; R01 já planejado |
| 5 | R10 | Evolução | Baixa | 2 | 3 | P7: melhoria localizada cabe nos 9 SP disponíveis |
| 6 | R08 | Documentação e testes | Baixa | 1 | 3 | P10: cabe nos 6 SP disponíveis |

Total: 37 SP; restante: 3 SP; ocupação: 92,5%.

Fora da sprint: R03 (P3, alta, impacto 4, 8 SP) porque o conjunto R03+R04 custa 21 SP e restam apenas 19 após R01/R02; R04 (P8 original, baixa, impacto 2, 13 SP) não recebe reserva para conjunto inviável e não cabe quando avaliado independentemente, com 6 SP restantes; R06 (P8, baixa, impacto 3, 35 SP) não cabe. R04 não foi selecionado, pois não há capacidade na sua avaliação independente. R09 (P6, média, impacto 3) vai para refinamento: qual a estimativa aprovada pela equipe?

Alerta: R03 tem prazo obrigatório iminente e exige decisão imediata de replanejamento pelo Product Owner/compliance. Não se deve presumir que o adiamento seja aceitável. Reconciliação: 10 = 6 selecionados + 3 adiados + 1 refinamento. Total conhecido: 93 SP = 37 selecionados + 56 adiados.
