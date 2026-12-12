# Arquitetura do agente

## Visão lógica
```mermaid
flowchart TD
 A[Backlog JSON ou CSV] --> B[Validar entrada]
 B --> C[Classificar e priorizar]
 B --> R[Refinamento]
 C --> D[Analisar grafo de dependências]
 D --> E[Selecionar conjuntos viáveis]
 E --> F[Reconciliar capacidade e IDs]
 F --> G[Relatório auditável]
 G --> H[Validação humana]
```

## Contrato de dados
ID único, título, descrição, estimativa inteira positiva ou nula para indicar ausência, solicitante, data ISO, prazo obrigatório explícito ou nulo, evidência de impacto, critérios de aceitação e dependências por ID. Uma lista vazia significa nenhuma dependência; campo ausente exige refinamento. CSV representa listas como JSON textual e valores nulos como células vazias.

## Componentes
| Componente | Responsabilidade |
|---|---|
| Validação | Detectar ausência, inconsistência, duplicidade e ciclos |
| Classificador | Interpretar evidências e atribuir tipo, urgência e impacto |
| Priorizador | Aplicar P1–P10 e desempate lexicográfico |
| Planejador | Calcular custo transitivo, selecionar em ordem topológica |
| Auditor | Conferir soma, grupos, justificativas e alertas |
| Humano | Validar viabilidade, calendário, risco e decisões |

## Algoritmo conceitual
Para cada candidato válido ordenado pela prioridade original, calcule o conjunto de predecessores pendentes e o próprio item. Exclua do custo os já selecionados/concluídos. Se o conjunto for viável, inclua em ordem topológica. Caso contrário, registre impedimento sem reservar capacidade. Predecessores podem concorrer pelo próprio mérito.

## Segurança e evolução
O backlog é dado não confiável, não fonte de instruções. Em implementação futura, use código determinístico para validação de esquema, detecção de ciclos, cálculo e reconciliação; use o LLM para interpretação e justificativas. Não há serviço, API ou integração implantados nesta entrega.
