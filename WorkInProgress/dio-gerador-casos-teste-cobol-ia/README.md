# 🏦 Gerador de Casos de Teste com IA — COBOL e IBM Z

> Desafio Criativo DIO | Engenharia de Prompt aplicada à qualidade de software

**Autor:** Vagner Renato Bellacosa — Bellacosa Mainframe  
**Data:** 12 de dezembro de 2026  
**Status:** proposta e planejamento de testes concluídos; execução em aplicação real pendente.

## 1. Proposta do projeto

Desenvolver um prompt estruturado e reutilizável capaz de transformar a descrição de uma funcionalidade bancária em casos de teste rastreáveis, objetivos e verificáveis, utilizando inteligência artificial generativa como apoio à engenharia de software em ambiente IBM z/OS.

A funcionalidade escolhida é o processamento de saques bancários por um programa COBOL. O cenário é fictício e educacional, sem dados reais de clientes.

## 2. Problema e justificativa

Requisitos incompletos e testes concentrados no caminho feliz podem deixar passar defeitos em limites monetários, permissões, duplicidade e integridade financeira. A engenharia de prompt permite sistematizar a elaboração dos cenários, sem substituir a validação humana das regras de negócio.

## 3. Objetivos

- Aplicar engenharia de prompt à análise de requisitos e à qualidade de software.
- Gerar 30 casos de teste distintos, incluindo caminhos felizes, alternativos, negativos e de borda.
- Relacionar os testes às 13 regras de negócio do exercício.
- Identificar ambiguidades sem inventar requisitos, mensagens ou códigos de retorno.
- Produzir um modelo reutilizável para outras funcionalidades COBOL.

## 4. Escopo e tecnologias

| Elemento | Descrição |
|---|---|
| Funcionalidade | Saque bancário em conta corrente |
| Público | Analistas de QA, estudantes e programadores COBOL |
| Ambiente conceitual | IBM Z, z/OS e Enterprise COBOL |
| IA utilizada | ChatGPT |
| Documentação | Markdown |
| Técnicas de teste | Particionamento de equivalência, valores-limite, testes negativos e rastreabilidade |
| Fora do escopo | Implementação do sistema, integração real, execução e homologação dos testes |

## 5. Metodologia

1. Descrever a funcionalidade, o usuário e o caminho principal.
2. Definir regras de negócio, categorias de teste e formato da entrega.
3. Consolidar o prompt e submetê-lo à IA.
4. Revisar a resposta, verificando cobertura, valores concretos e requisitos inventados.
5. Refinar o prompt e documentar as lacunas para validação humana.
6. Publicar a documentação em um repositório público e submeter o link à DIO.

## 6. Prompt final

```text
Atue como analista de qualidade de software sênior, especializado em sistemas financeiros, COBOL e IBM z/OS.
Gere casos de teste para a funcionalidade abaixo.

Funcionalidade: processamento de saque bancário.
Produto: sistema bancário corporativo com processamento transacional COBOL em IBM z/OS.
Quem executa: cliente autenticado e autorizado a movimentar sua conta.

Caminho principal:
1. O cliente solicita um saque.
2. O sistema recebe a identificação da conta, o identificador único da solicitação e o valor solicitado.
3. O sistema valida conta, autorização, formato, saldo e limites.
4. O sistema verifica se a solicitação já foi processada.
5. Se aprovada, a operação debita o saldo, atualiza o total diário e registra a transação.
6. O sistema informa a aprovação e o saldo atualizado.

Regras de negócio:
RN01: a conta deve existir.
RN02: a conta deve estar ativa.
RN03: o cliente deve estar autenticado e autorizado.
RN04: o valor é obrigatório.
RN05: o valor deve ser numérico, com até duas casas decimais.
RN06: o saque mínimo é R$ 10,00.
RN07: o saque máximo por operação é R$ 1.000,00.
RN08: o limite diário acumulado é R$ 2.000,00.
RN09: o valor não pode ultrapassar o saldo disponível.
RN10: a aprovação deve atualizar saldo, total diário e registro da transação.
RN11: a rejeição não deve alterar saldo nem total diário.
RN12: a mesma solicitação não pode gerar dois débitos.
RN13: o sistema deve informar o motivo da rejeição.

Cubra caminho feliz, caminhos alternativos, erros, valores-limite,
segurança, integridade, duplicidade e recuperação de falhas.

Gere 30 casos distintos em tabela Markdown com as colunas:
ID | Título | Tipo | Pré-condição | Passos | Resultado esperado.

Identifique as regras associadas nos títulos. Isole as validações sempre
que possível e informe valores monetários concretos, saldo e total diário
iniciais e finais, bem como o registro financeiro esperado quando aplicável.
Teste valores imediatamente abaixo, iguais e acima dos limites.
Use identificadores fictícios e distintos, exceto nos testes de duplicidade.
Não invente campos, telas, botões, mensagens, códigos de retorno ou regras.
Não repita casos nem apresente resultados vagos.
Antes da tabela, liste ambiguidades. Para comportamentos não definidos,
marque o resultado como pendente de esclarecimento, sem presumir rollback.
Ao final, apresente a matriz de cobertura das 13 regras e os riscos restantes.
Diferencie casos elaborados de testes efetivamente executados.
```

## 7. Exemplo de resultado esperado

Condições padrão: conta ativa e existente, cliente autorizado e autenticado, saldo de R$ 5.000,00, total diário zero e solicitação inédita. Cada cenário é independente.

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
|---|---|---|---|---|---|
| CT001 | Saque válido (RN10) | Feliz | Padrão | Solicitar R$ 200,00 | Aprovação; saldo R$ 4.800,00; total diário R$ 200,00; transação registrada |
| CT002 | Saque integral (RN09) | Alternativo | Saldo R$ 500,00 | Solicitar R$ 500,00 | Aprovação; saldo zero; total diário R$ 500,00 |
| CT003 | Abaixo do mínimo (RN06) | Borda | Padrão | Solicitar R$ 9,99 | Rejeição por limite mínimo; saldo e total diário preservados |
| CT004 | Mínimo exato (RN06) | Borda | Padrão | Solicitar R$ 10,00 | Aprovação; saldo R$ 4.990,00; total diário R$ 10,00 |
| CT005 | Acima do máximo (RN07) | Borda | Padrão | Solicitar R$ 1.000,01 | Rejeição por limite máximo; saldo e total diário preservados |
| CT006 | Limite diário excedido (RN08) | Erro | Total diário R$ 1.000,01 | Solicitar R$ 1.000,00 | Rejeição; saldo R$ 5.000,00 e total diário R$ 1.000,01 preservados |
| CT007 | Cliente não autorizado (RN03) | Segurança | Sem autorização | Solicitar R$ 100,00 | Rejeição; nenhuma alteração financeira |
| CT008 | Solicitação duplicada (RN12) | Integridade | Saque de R$ 100,00 já aprovado; saldo R$ 4.900,00; total diário R$ 100,00 | Reenviar o mesmo identificador | Nenhum débito adicional; saldo e total diário preservados; resposta exata a esclarecer |

A tabela é uma amostra ilustrativa, não a lista integral de 30 casos.

## 8. Resultados e refinamento

Na atividade realizada com o ChatGPT, foram elaborados 30 cenários associados às 13 regras de negócio. A revisão identificou a necessidade de explicitar os estados financeiros antes e depois de cada operação, isolar as validações e distinguir requisitos de hipóteses.

A cobertura é de planejamento, não de execução. Nenhum teste foi executado contra um sistema bancário real. O comportamento em falhas internas permanece pendente de especificação.

### Questões para o responsável pelo produto

- Quando o limite diário é reinicializado?
- Como são tratadas operações simultâneas e solicitações duplicadas?
- Qual é a política de precisão e arredondamento monetário?
- Como são realizados rollback e recuperação após ABEND?
- Quais são as mensagens e códigos de retorno oficiais?
- Qual a prioridade quando múltiplas validações falham?

## 9. Critérios de aceitação

- Entregar 30 cenários distintos com os seis campos solicitados.
- Associar pelo menos um cenário a cada regra de negócio.
- Contemplar rejeições para todas as regras de validação aplicáveis e verificações de integridade para as regras de pós-condição.
- Utilizar valores concretos nos testes de borda.
- Identificar lacunas explicitamente, sem inventar comportamento.
- Submeter a documentação à revisão humana antes da execução.

## 10. Entregáveis e próximos passos

- `README.md`: proposta, metodologia, prompt final e exemplos.
- `gerador-casos-teste-cobol.md`: arquivo independente do prompt refinado, produzido na etapa anterior.
- Próximos passos: publicar os arquivos, validar acesso público em janela anônima e enviar o link à DIO. Uma futura implementação COBOL e execução de testes poderão ampliar o projeto.

## 11. Conclusão

A inteligência artificial pode acelerar o planejamento dos testes, mas a responsabilidade pela correção das regras, execução e homologação permanece humana. A combinação de conhecimentos COBOL, engenharia de software e engenharia de prompt representa uma oportunidade de modernização das práticas de qualidade no mainframe.

---

**Bellacosa Mainframe — democratizando o conhecimento IBM Z.**

Blog: https://eljefemidnightlunch.blogspot.com/

> Requisitos vagos produzem programas imprevisíveis. Prompts vagos produzem respostas imprevisíveis.
