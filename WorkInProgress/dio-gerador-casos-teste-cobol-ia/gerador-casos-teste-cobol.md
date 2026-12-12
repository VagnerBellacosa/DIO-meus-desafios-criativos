# Desafio Criativo DIO — Gerador de casos de teste COBOL

Autor: Vagner Renato Bellacosa

## Prompt final refinado

Atue como analista de qualidade de software sênior especializado em sistemas financeiros, COBOL e IBM z/OS. Gere casos de teste para a funcionalidade abaixo.

**Funcionalidade:** processamento de saque bancário.

**Produto:** sistema bancário corporativo com processamento transacional COBOL em IBM z/OS.

**Usuário:** cliente autenticado e autorizado a movimentar a conta.

### Caminho principal
1. O cliente solicita um saque.
2. O sistema recebe a identificação da conta, identificador único da solicitação e valor.
3. O programa valida conta, autorização, valor, saldo e limites.
4. O sistema verifica duplicidade.
5. Se aprovado, debita o saldo, atualiza o total diário e registra a transação.
6. Informa a aprovação e o saldo atualizado.

### Regras de negócio fictícias para o exercício
- RN01: a conta deve existir.
- RN02: a conta deve estar ativa.
- RN03: o cliente deve estar autenticado e autorizado.
- RN04: o valor é obrigatório.
- RN05: o valor deve ser numérico, com até duas casas decimais.
- RN06: saque mínimo de R$ 10,00.
- RN07: saque máximo de R$ 1.000,00 por operação.
- RN08: limite diário acumulado de R$ 2.000,00.
- RN09: o saque não pode ultrapassar o saldo disponível.
- RN10: aprovação atualiza saldo, total diário e registro da transação.
- RN11: rejeição não altera saldo nem total diário.
- RN12: uma solicitação não pode ser processada financeiramente duas vezes.
- RN13: rejeição informa seu motivo.

### Cobertura obrigatória
- Caminho feliz: saque válido completo.
- Alternativo: saque integral ou múltiplos saques válidos.
- Erro: violação de cada regra de entrada, autorização e limite.
- Borda: imediatamente abaixo, no limite e imediatamente acima dos limites monetários, usando incrementos de R$ 0,01.
- Integridade: atualização correta e ausência de alterações indevidas.
- Segurança: ausência de autenticação ou autorização.
- Duplicidade: reenvio da mesma solicitação.
- Recuperação: falhas internas, identificando resultados pendentes de especificação.

### Formato
Gere 30 casos distintos em tabela Markdown com exatamente estas colunas: ID, Título, Tipo, Pré-condição, Passos, Resultado esperado. Indique no título as regras relacionadas. Use valores concretos, inclusive saldo e total diário iniciais e esperados quando aplicável. Isole cada validação, mantendo as demais válidas. Para regras de integridade e saída, descreva a condição que caracterizaria falha no teste, em vez de inventar entradas inválidas.

### Restrições
Não invente campos, telas, botões, mensagens literais, códigos de retorno ou regras. Não repita cenários. Não escreva resultados vagos. Informe aprovação ou rejeição, motivo semântico e efeitos financeiros observáveis. Use dados fictícios. Não assuma que uma rejeição tem mensagem textual específica. Não assuma política de rollback, concorrência, arredondamento ou reinicialização do limite diário: marque resultados indefinidos como pendentes. Diferencie elaboração de execução real.

Antes da tabela, liste ambiguidades. Ao final, apresente matriz de cobertura, riscos e melhorias do prompt. Se 30 casos não forem suficientes, sinalize a cobertura faltante sem ocultá-la.
