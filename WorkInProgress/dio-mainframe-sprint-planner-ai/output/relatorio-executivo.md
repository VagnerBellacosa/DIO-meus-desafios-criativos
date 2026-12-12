# Relatório executivo

**Projeto:** Mainframe Sprint Planner AI | **Autor:** Vagner Renato Bellacosa

| Indicador | Rodada A | Rodada B |
|---|---:|---:|
| Demandas recebidas | 12 | 10 |
| Selecionadas | 7 | 6 |
| Adiadas | 4 | 3 |
| Refinamento | 1 | 1 |
| SP conhecidos | 101 | 93 |
| SP planejados | 40 | 37 |
| SP adiados | 61 | 56 |
| Capacidade restante | 0 | 3 |
| Ocupação | 100% | 92,5% |

## Achados
A: MF012 precede MF003; MF011 não tem estimativa; MF009 de 35 SP não cabe. MF010 vence o empate P1 por desbloquear MF007. B: R03 e R04 custam 21 SP, mas restam 19 após os itens críticos; não se reserva capacidade para o conjunto inviável.

## Recomendações
Escalar R03 imediatamente ao Product Owner/compliance. Validar prazo MF003 e risco de regressão MF007. Confirmar calendário e capacidade real, incluindo feriados e suporte operacional. A janela de 14–25/12 é apenas didática.

## Limites
As duas rodadas foram simulações manuais documentadas no material anterior. Nesta montagem foram conferidos os arquivos e a aritmética, não executado um agente independente. A versão 1.2 explicita escalonamento P1–P3 e herança apenas em conjuntos viáveis; não foi submetida a nova rodada independente de LLM. Não existe implantação nem publicação externa.
