# Passo 03 — Priorizacao

Módulo do prompt v1.2. Combine os quatro módulos na ordem numérica ou use o prompt consolidado.

```text
PRIORIDADE (menor número vence)
P1: incidente crítico de integridade financeira ou continuidade operacional.
P2: vulnerabilidade crítica de segurança.
P3: obrigação regulatória com prazo iminente.
P4: outros defeitos que afetam clientes ou operações.
P5: performance com impacto operacional comprovado.
P6: automação e testes que reduzam riscos operacionais.
P7: evolução funcional.
P8: modernização.
P9: dívida técnica.
P10: documentação e melhorias não urgentes.
Uma dependência necessária herda a melhor prioridade do item que desbloqueia, mas conserva seu tipo, impacto e urgência originais. Registre a prioridade herdada e sua origem.

DESEMPATE
Dentro da mesma prioridade: maior urgência, maior impacto, prazo obrigatório mais próximo (sem prazo vem depois), maior número de dependentes distintos desbloqueados na lista, menor estimativa, data de solicitação mais antiga e ID em ordem crescente. Não invente datas ou dependências para desempatar.

```
