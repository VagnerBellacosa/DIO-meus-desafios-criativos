# Regras de priorização e classificação

CLASSIFICAÇÃO
Tipo: incidente de produção, correção de defeito, segurança, conformidade, performance, automação operacional, documentação e testes, evolução funcional, modernização ou dívida técnica.
Urgência alta: indisponibilidade crítica, prejuízo financeiro ativo, vulnerabilidade crítica, integridade comprometida ou prazo obrigatório dentro da sprint. Média: degradação com contorno, redução de risco ou evolução com prazo definido. Baixa: melhoria preventiva ou opcional sem urgência comprovada.
Impacto 5: integridade financeira, indisponibilidade crítica ou exposição crítica comprovada; 4: efeito operacional relevante ou obrigação regulatória; 3: efeito moderado em produtividade ou serviço; 2: efeito localizado; 1: efeito mínimo. Use apenas evidências fornecidas. Não invente métricas. Se não houver evidência suficiente, encaminhe para refinamento.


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


## Interpretação operacional
A ordem é lexicográfica, não uma soma de pesos. A herança é aplicada apenas a conjuntos viáveis; o custo de cada predecessor é contado uma vez. O plano não é uma otimização global. Em empate completo, o ID resolve de maneira estável.

## Matriz auxiliar
Impacto (1–5) × urgência (baixa=1, média=2, alta=3): 1–3 baixo, 4–7 moderado, 8–11 alto, 12–15 crítico. É um indicador didático de criticidade, não substitui P1–P10 nem constitui avaliação formal de risco.

Itens P1–P3 adiados exigem escalonamento humano. Não se deve aguardar a sprint para tratar incidentes ativos.
