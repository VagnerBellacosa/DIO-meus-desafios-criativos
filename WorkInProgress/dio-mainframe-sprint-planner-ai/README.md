# Mainframe Sprint Planner AI

> Engenharia de prompts aplicada ao planejamento de sprints COBOL e IBM Z.

**Autor:** Vagner Renato Bellacosa — Bellacosa Mainframe  
**Versão:** 1.2 | **Projeto educacional:** Desafio DIO

## Objetivo
Agente baseado em prompt para classificar, priorizar e planejar backlogs bancários fictícios, respeitando 40 Story Points, dependências, segurança e conformidade. Não é um aplicativo executável nem possui integração com sistemas reais.

## Como usar
1. Abra [o prompt final](prompts/prompt-final.md) e copie o bloco de texto.
2. Substitua o marcador BACKLOG pelo conteúdo de [backlog-exemplo.json](data/backlog-exemplo.json).
3. Execute em uma IA de sua preferência.
4. Compare a resposta com [a sprint de referência](output/sprint-planejada.md) e [os critérios de aceitação](tests/criterios-aceitacao.md).
5. Repita com [a rodada B](data/backlog-rodada-b.json) sem modificar o prompt.

## Documentação
- [Proposta](docs/proposta-projeto.md)
- [Arquitetura](docs/arquitetura-agente.md)
- [Regras de priorização](docs/regras-priorizacao.md)
- [Definição do agente](prompts/01-definicao-agente.md)
- [Classificação](prompts/02-classificacao-backlog.md)
- [Priorização](prompts/03-priorizacao.md)
- [Planejamento](prompts/04-planejamento-sprint.md)
- [Casos de teste](tests/casos-de-teste.md)
- [Relatório executivo](output/relatorio-executivo.md)

## Dados
Os backlogs A e B estão disponíveis em JSON e CSV. São integralmente sintéticos. A capacidade e o calendário são didáticos.

## Resultados de referência
A: 40/40 SP, sete selecionados. B: 37/40 SP, seis selecionados. Ambas separam uma demanda sem estimativa. As simulações são manuais; não houve teste independente em outro modelo. A versão 1.2 esclarece escalonamento de prioridades críticas e a aplicação de herança somente em conjuntos viáveis.

## Entrega DIO
Publique o conteúdo em repositório público e submeta a URL de `prompts/prompt-final.md`, verificando o acesso em janela anônima. Nenhuma publicação foi efetuada por esta entrega.

## Filosofia
Mudam as ferramentas. Permanecem os princípios da engenharia. Decisões finais pertencem às pessoas responsáveis pelo produto e pela operação.
