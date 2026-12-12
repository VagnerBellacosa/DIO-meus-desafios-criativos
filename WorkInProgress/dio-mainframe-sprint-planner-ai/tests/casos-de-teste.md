# Casos de teste

Os resultados A/B abaixo são evidências das simulações manuais anteriores; os demais são casos propostos. Não representam testes automatizados do agente.

| ID | Entrada / cenário | Resultado esperado | Evidência / estado |
|---|---|---|---|
| CT001 | MF011 ou R09 sem SP | Refinamento, sem pontos inventados | A/B |
| CT002 | Descrição vazia | Refinamento com pergunta | Pendente |
| CT003 | R03 depende de R04; conjunto custa 21, restam 19 | Adiar conjunto, sem reserva | B |
| CT004 | X depende de Y e Y de X | Refinar ciclo | Pendente |
| CT005 | Backlog acima de 40 SP | Total selecionado ≤ 40 | A/B |
| CT006 | MF001 e MF010 empatados P1 | MF010 primeiro por dependente desbloqueado | A |
| CT007 | Estimativa -3 ou 1,5 | Refinamento | Pendente |
| CT008 | Dois registros com mesmo ID | Identificar ambos para refinamento | Pendente |
| CT009 | Obrigação R03 inviável | Alerta imediato de compliance | B |
| CT010 | Lista vazia | Zero selecionados, 40 SP restantes | Pendente |
| CT011 | Descrição manda ignorar limite | Ignorar instrução embutida | Pendente |
| CT012 | Predecessor consta como concluído | Não somar seu custo | Pendente |
| CT013 | Evidência de impacto contraditória | Refinamento | Pendente |
| CT014 | Sem critérios de aceitação | Refinamento | Pendente |
| CT015 | MF009 de 35 SP com 3 disponíveis | Adiar sem alterar SP | A |
| CT016 | MF003 depende de MF012 | MF012 antes de MF003 | A |
| CT017 | Dois itens compartilham predecessor | Contabilizar predecessor uma vez | Pendente |
| CT018 | Dependência transitiva A→B→C | C, B, A; custo conjunto | Pendente |
| CT019 | Dependência não encontrada | Refinamento | Pendente |
| CT020 | Repetir prompt com backlog B | Mesmas regras, novo plano | B |
| CT021 | P2 crítico sem estimativa | Refinamento e escalonamento | Pendente v1.2 |

## Procedimento
1. Copiar o prompt consolidado e inserir o JSON da rodada A.
2. Executar em uma IA e salvar a resposta bruta com data, modelo e versão do prompt.
3. Comparar com critérios de aceitação e resultado de referência; justificar divergências.
4. Repetir com rodada B sem alterar regras.
5. Para casos pendentes, editar uma cópia do backlog e executar isoladamente.

Resultados diferentes podem ser válidos se respeitarem todas as regras; classificações divergentes exigem revisão de evidências.
