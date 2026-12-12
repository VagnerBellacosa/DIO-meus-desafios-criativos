# Solução do desafio DIO — Geração de casos de teste com IA

**Autor:** Vagner Renato Bellacosa — Bellacosa Mainframe  
**Projeto:** Engenharia de prompt aplicada a sistemas bancários COBOL / IBM z/OS  
**Versão:** 1.0

## 1. Objetivo

Demonstrar a utilização de um prompt estruturado para transformar uma especificação de saque bancário em 30 casos de teste funcionais, alternativos, negativos, de borda, segurança e integridade. O cenário é fictício. A geração e revisão dos casos ocorreu no ChatGPT; nenhuma aplicação COBOL real foi executada.

## 2. Prompt final utilizado

```text
Atue como analista de qualidade de software sênior especializado em COBOL e IBM z/OS.
Gere casos de teste para o processamento de saque bancário em um sistema corporativo.
Usuário: cliente autenticado e autorizado a movimentar a conta.

Caminho principal:
1. O cliente solicita um saque, informando conta, identificador único da solicitação e valor.
2. O sistema valida conta, autorização, valor, saldo, limites e duplicidade.
3. Se aprovado, debita o saldo, atualiza o total diário e registra a transação.
4. Retorna aprovação e saldo atualizado; em caso de rejeição, informa o motivo.

Regras de negócio:
RN01: conta existente.
RN02: conta ativa.
RN03: cliente autenticado e autorizado.
RN04: valor obrigatório.
RN05: valor numérico com até duas casas decimais.
RN06: mínimo de R$ 10,00 por saque.
RN07: máximo de R$ 1.000,00 por saque.
RN08: limite diário acumulado de R$ 2.000,00.
RN09: saque não pode exceder o saldo disponível.
RN10: aprovação atualiza saldo, total diário e registro financeiro.
RN11: rejeição preserva saldo e total diário.
RN12: a mesma solicitação não pode produzir dois débitos.
RN13: rejeição informa o motivo.

Gere 30 casos distintos: caminho feliz, alternativas, erros, bordas,
segurança, integridade, duplicidade e recuperação quando aplicável.
Use tabela Markdown com ID, Título, Tipo, Pré-condição, Passos e Resultado esperado.
Identifique regras no título. Use valores concretos e teste limites em incrementos de R$ 0,01.
Isole a regra sob teste, mantendo as demais válidas quando possível.
Informe saldo e total diário finais, bem como o efeito no registro financeiro.
Não invente telas, mensagens literais, códigos de retorno ou requisitos.
Antes da tabela, liste ambiguidades. Para comportamento indefinido, marque o caso como bloqueado.
Ao final, apresente cobertura, riscos e melhorias. Não confunda geração com execução real.
```

## 3. Ambiguidades identificadas

- Horário e fuso de reinicialização do limite diário.
- Distinção entre saldo contábil, disponível e cheque especial.
- Formato externo dos valores e tratamento de separadores decimais.
- Ordem de validação quando várias regras são violadas.
- Mensagens oficiais e códigos de retorno.
- Concorrência, atomicidade, rollback e recuperação após ABEND.
- Resposta ao reenvio de identificador já processado e prazo de retenção desse identificador.

## 4. Massa de teste e convenções

Condição padrão P: conta existente e ativa; cliente autenticado e autorizado; saldo disponível inicial S = R$ 5.000,00; total diário inicial D = R$ 0,00; identificador inédito. Cada caso começa com estado independente, salvo indicação contrária. Todas as quantias nas tabelas estão em reais. A coluna Resultado esperado utiliza S e D como saldo e total diário finais. Aprovação implica registro financeiro correspondente; rejeição implica ausência de novo débito, preservação de S e D e indicação do motivo, sem presumir texto literal. Registros de auditoria de rejeição não estão especificados.

## 5. Casos de teste gerados e revisados

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
|---|---|---|---|---|---|
| CT001 | Saque normal — RN10 | Feliz | P | Solicitar 200,00; consultar estado | Aprovado; S=4.800,00; D=200,00; um registro |
| CT002 | Saque integral — RN09 | Alternativo | P; S=500,00 | Solicitar 500,00 | Aprovado; S=0,00; D=500,00; um registro |
| CT003 | Saques consecutivos — RN08 | Alternativo | P | Solicitar 500,00 e 700,00 com IDs distintos | Ambos aprovados; S=3.800,00; D=1.200,00; dois registros |
| CT004 | Conta inexistente — RN01 | Erro | Conta inexistente; demais entradas válidas | Solicitar 100,00 | Rejeitado por inexistência; nenhum débito ou registro financeiro de saque; S e D não aplicáveis |
| CT005 | Conta inativa — RN02 | Erro | P; conta inativa | Solicitar 100,00 | Rejeitado por inatividade; S=5.000,00; D=0,00 |
| CT006 | Sem autorização — RN03 | Segurança | P; cliente sem autorização | Solicitar 100,00 | Rejeitado por falta de autorização; S=5.000,00; D=0,00 |
| CT007 | Sem autenticação — RN03 | Segurança | P; cliente não autenticado | Solicitar 100,00 | Rejeitado por falta de autenticação; S=5.000,00; D=0,00 |
| CT008 | Valor ausente — RN04 | Erro | P | Omitir valor | Rejeitado por valor obrigatório; S=5.000,00; D=0,00 |
| CT009 | Valor alfabético — RN05 | Erro | P | Informar ABC | Rejeitado por formato inválido; S=5.000,00; D=0,00 |
| CT010 | Valor negativo — RN06 | Erro | P | Solicitar -50,00 | Rejeitado por valor inferior ao mínimo; S=5.000,00; D=0,00 |
| CT011 | Valor zero — RN06 | Erro | P | Solicitar 0,00 | Rejeitado por valor inferior ao mínimo; S=5.000,00; D=0,00 |
| CT012 | Abaixo do mínimo — RN06 | Borda | P | Solicitar 9,99 | Rejeitado por limite mínimo; S=5.000,00; D=0,00 |
| CT013 | Mínimo exato — RN06 | Borda | P | Solicitar 10,00 | Aprovado; S=4.990,00; D=10,00 |
| CT014 | Acima do mínimo — RN06 | Borda | P | Solicitar 10,01 | Aprovado; S=4.989,99; D=10,01 |
| CT015 | Abaixo do máximo — RN07 | Borda | P | Solicitar 999,99 | Aprovado; S=4.000,01; D=999,99 |
| CT016 | Máximo exato — RN07 | Borda | P | Solicitar 1.000,00 | Aprovado; S=4.000,00; D=1.000,00 |
| CT017 | Acima do máximo — RN07 | Borda | P | Solicitar 1.000,01 | Rejeitado por limite por operação; S=5.000,00; D=0,00 |
| CT018 | Abaixo do limite diário — RN08 | Borda | P; D=1.000,00 | Solicitar 999,99 | Aprovado; S=4.000,01; D=1.999,99 |
| CT019 | Limite diário exato — RN08 | Borda | P; D=1.000,00 | Solicitar 1.000,00 | Aprovado; S=4.000,00; D=2.000,00 |
| CT020 | Acima do limite diário — RN08 | Borda | P; D=1.000,01 | Solicitar 1.000,00 | Rejeitado por limite diário; S=5.000,00; D=1.000,01 |
| CT021 | Saldo insuficiente — RN09 | Erro | P; S=100,00 | Solicitar 200,00 | Rejeitado por saldo insuficiente; S=100,00; D=0,00 |
| CT022 | Saldo zerado — RN09 | Erro | P; S=0,00 | Solicitar 100,00 | Rejeitado por saldo insuficiente; S=0,00; D=0,00 |
| CT023 | Precisão decimal — RN05 | Erro | P | Informar valor numérico com três casas: 100,001 | Rejeitado por precisão inválida; S=5.000,00; D=0,00 |
| CT024 | Solicitação duplicada — RN12 | Integridade | P; saque de 100,00 já aprovado; S=4.900,00; D=100,00 | Reenviar mesmo ID e valor | Sem novo débito; S=4.900,00; D=100,00; um único registro financeiro; resposta exata pendente |
| CT025 | Registro financeiro — RN10 | Integridade | P | Solicitar 300,00; conferir saldo, total e registro | Aprovado; S=4.700,00; D=300,00; exatamente um registro correspondente |
| CT026 | Preservação financeira — RN11 | Integridade | P; S=100,00; D=50,00 | Solicitar 200,00; comparar estado antes/depois | Rejeitado por saldo insuficiente; S=100,00; D=50,00; nenhum novo registro financeiro |
| CT027 | Motivo da rejeição — RN13 | Validação | P; conta inativa | Solicitar 150,00; inspecionar resposta | Rejeitado; resposta identifica inatividade; S=5.000,00; D=0,00 |
| CT028 | Falha interna — RN10/RN11 | Recuperação | P; mecanismo de falha controlada a definir | Simular interrupção entre atualizações | BLOQUEADO: definir atomicidade, rollback e estado final esperado antes de executar |
| CT029 | Saldo excedido em um centavo — RN09 | Borda | P; S=100,00 | Solicitar 100,01 | Rejeitado por saldo insuficiente; S=100,00; D=0,00 |
| CT030 | Limite diário esgotado — RN08 | Erro | P; D=2.000,00 | Solicitar 10,00 | Rejeitado por limite diário; S=5.000,00; D=2.000,00 |

## 6. Matriz de rastreabilidade

| Regra | Casos principais | Situação |
|---|---|---|
| RN01 | CT004 | Planejado |
| RN02 | CT005, CT027 | Planejado |
| RN03 | CT006, CT007 | Planejado |
| RN04 | CT008 | Planejado |
| RN05 | CT009, CT023 | Planejado |
| RN06 | CT010–CT014 | Planejado |
| RN07 | CT015–CT017 | Planejado |
| RN08 | CT003, CT018–CT020, CT030 | Planejado |
| RN09 | CT002, CT021, CT022, CT029 | Planejado |
| RN10 | CT001, CT025, CT028 | Planejado; recuperação bloqueada |
| RN11 | CT026, CT028 e demais rejeições | Planejado; recuperação bloqueada |
| RN12 | CT024 | Planejado; resposta exata pendente |
| RN13 | CT027 e demais rejeições | Planejado; catálogo de mensagens pendente |

## 7. Revisão crítica e refinamento

A primeira geração foi revisada para acrescentar saldos e totais diários esperados, explicitar o isolamento das condições, separar dados fictícios de regras e impedir a invenção de mensagens. Todas as 13 regras têm associação com cenários; isso não comprova cobertura exaustiva nem aprovação em execução.

A exigência de um caso de erro para cada regra deve ser interpretada conforme sua natureza: RN10, RN11 e RN13 são invariantes verificáveis por inspeção dos resultados, não necessariamente entradas inválidas. CT025 e CT026 verificam essas invariantes, enquanto CT028 exige esclarecimento. CT027 verifica especificamente o motivo devolvido, não apenas a rejeição já contemplada no CT005.

Para uma segunda versão, acrescentar testes de saldo imediatamente abaixo do valor solicitado, saldo um centavo acima, concorrência, virada do dia, repetição simultânea e falhas de persistência após confirmação dos requisitos. A resposta exata de CT024 permanece parcialmente indefinida.

## 8. Resultado e evidências

| Indicador | Resultado |
|---|---:|
| Casos elaborados | 30 |
| Regras rastreadas | 13/13 |
| Casos com oráculo funcional principal definido | 29 |
| Casos bloqueados por requisito ausente | 1 |
| Casos executados em aplicação real | 0 |
| Casos aprovados ou reprovados em execução real | Não aferido |

A tabela constitui evidência de geração e revisão textual no ChatGPT, não evidência de execução de software.

## 9. Roteiro para execução futura em IBM Z

1. Confirmar requisitos pendentes e preparar ambiente de homologação isolado.
2. Identificar a interface real do programa COBOL e o mecanismo de persistência, sem presumir Db2, VSAM ou CICS.
3. Preparar massas fictícias independentes e registrar estado inicial.
4. Executar cada solicitação pelo canal autorizado ou harness de testes.
5. Comparar resposta, saldo, total diário e registros com os resultados esperados.
6. Registrar evidências, defeitos, versão do programa e resultado (aprovado, reprovado ou bloqueado).
7. Restaurar a massa e repetir após correções; usar JCL/SDSF se o processamento realmente for batch.

## 10. Conclusão

O desafio demonstra que requisitos explícitos e engenharia de prompt podem acelerar o planejamento de testes em sistemas COBOL. A revisão humana continua indispensável para validar regras, eliminar ambiguidades e garantir rastreabilidade. A solução está pronta para publicação como documentação educacional, não como certificação de qualidade de um sistema real.

---
**Bellacosa Mainframe — democratizando o conhecimento IBM Z.**
