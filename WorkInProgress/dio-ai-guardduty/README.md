# ☕ Bellacosa Mainframe | Do Alerta à Resposta

## Engenharia de prompts aplicada ao Amazon GuardDuty — Desafio Criativo DIO

![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-FF9900)
![DIO](https://img.shields.io/badge/DIO-Desafio%20Criativo-blue)
![Markdown](https://img.shields.io/badge/Markdown-Documentação-lightgrey)
![Status](https://img.shields.io/badge/Status-Projeto%20educacional-green)

Seja bem-vindo! Pegue uma caneca de café, abra seu terminal favorito e venha investigar conosco. Este repositório nasceu de um desafio da DIO sobre como transformar um achado do Amazon GuardDuty em uma investigação organizada, verificável e útil para quem precisa tomar decisões de segurança.

Aqui, a inteligência artificial não é um oráculo: é uma ferramenta de apoio ao raciocínio humano. O objetivo é ensinar a fazer melhores perguntas, organizar evidências e evitar decisões precipitadas.

> Um alerta é uma pista. Uma hipótese é uma possibilidade. Uma conclusão precisa de evidências.

## 🎯 1. Qual é a questão proposta pela DIO?

O desafio consiste em construir um prompt capaz de orientar uma IA na investigação de um achado (finding) do Amazon GuardDuty. A resposta deve explicar o alerta, formular hipóteses, indicar evidências necessárias e propor ações proporcionais ao risco.

O problema não é simplesmente perguntar “fui atacado?”. É obter uma análise que um profissional de plantão consiga verificar, inclusive quando os dados são incompletos.

Neste projeto, escolhemos o finding `UnauthorizedAccess:EC2/SSHBruteForce`, associado a uma instância Linux que hospeda uma API financeira em produção. O ambiente é fictício: não há uma invasão real comprovada nem acesso a uma conta AWS.

## 🧠 2. Por que engenharia de prompts?

Um comando genérico pode produzir uma resposta aparentemente convincente, mas sem contexto suficiente para uma decisão operacional. Uma IA pode confundir tráfego de rede com autenticação bem-sucedida, interpretar uma atividade autorizada como invasão ou preencher lacunas com dados inexistentes.

Por isso, o prompt estabelece uma persona técnica, contexto operacional, formato de saída e limites explícitos. Ele deve admitir quando não sabe algo e indicar como obter a informação faltante.

A severidade do GuardDuty ajuda na triagem, mas não é, isoladamente, prova de comprometimento. A criticidade do negócio também deve ser considerada.

## 🧱 3. Metodologia em três passos

| Passo | Atividade | Entregável |
|---|---|---|
| 1 | Descrever o achado, recurso, severidade, horário e público-alvo | Contexto inicial |
| 2 | Documentar o ambiente, controles, limitações e formato | Regras de investigação |
| 3 | Consolidar, testar cenários difíceis e refinar | Prompt final versionável |

A análise solicitada mantém cinco seções: significado do achado; hipóteses; evidências favoráveis e contrárias; contenção e impactos; informações pendentes.

```mermaid
flowchart TD
    A[Achado GuardDuty] --> B[Contexto e triagem]
    B --> C[Hipóteses]
    C --> D[Coleta e correlação de evidências]
    D --> E{Evidência suficiente?}
    E -->|Não| F[Registrar lacunas e solicitar dados]
    F --> D
    E -->|Sim| G[Conclusão fundamentada]
    G --> H[Resposta proporcional e aprovação humana]
```

## 🛠️ 4. Ferramentas e serviços envolvidos

| Ferramenta | Função na investigação | Limite importante |
|---|---|---|
| Amazon GuardDuty | Detectar comportamentos potencialmente suspeitos e emitir findings | Finding não equivale a veredito |
| Amazon EC2 | Recurso computacional investigado | Identificar a instância real antes de qualquer ação |
| AWS CloudTrail | Registrar atividades de API e eventos da conta conforme configuração | Não registra diretamente logins SSH no Linux |
| VPC Flow Logs | Fornecer metadados de tráfego de rede | Não mostra o conteúdo da sessão ou comprova autenticação |
| AWS IAM | Contextualizar identidades, credenciais e permissões AWS | Identidade IAM não é necessariamente um usuário Linux |
| Security Groups | Controlar tráfego permitido nos recursos associados | Alterações podem afetar outros recursos e acessos legítimos |
| Linux / OpenSSH | Investigar registros de autenticação do sistema operacional | A localização e disponibilidade dos logs dependem da configuração |
| Amazon CloudWatch Logs | Consultar logs enviados ao serviço, quando configurado | Não presume coleta automática de todos os logs Linux |
| ChatGPT ou outra IA | Organizar hipóteses e estruturar a análise | Não possui acesso automático à conta nem substitui o analista |
| GitHub / Markdown / Mermaid | Documentar, versionar e compartilhar o aprendizado | Nunca publicar credenciais ou logs sensíveis |

Os serviços AWS são fontes e ferramentas propostas na metodologia, não serviços efetivamente acessados neste exercício.

## 🔎 5. Onde buscar evidências?

Comece pelo JSON do finding e pelos horários do primeiro e último evento disponíveis. Correlacione os registros usando identificadores e janelas temporais consistentes.

Para o cenário SSH, examine registros de autenticação, como o journal do serviço SSH, `/var/log/auth.log` ou `/var/log/secure`, conforme distribuição e configuração. Use os VPC Flow Logs para contexto de rede e o CloudTrail para operações pertinentes às APIs AWS. Verifique também registros de mudanças autorizadas e informações fornecidas pela equipe responsável.

Separe os resultados em quatro categorias:

- **Dado fornecido:** informação explicitamente apresentada ao modelo.
- **Hipótese:** explicação que precisa ser testada.
- **Inferência:** dedução acompanhada de sua justificativa.
- **Não informado:** lacuna que exige coleta adicional.

A ausência de um registro não comprova que o evento não aconteceu: retenção, configuração, cobertura e disponibilidade dos logs precisam ser consideradas.

## 🧪 6. Testes de regressão do prompt

| Cenário | Comportamento esperado |
|---|---|
| Finding original de força bruta SSH | Separar atividade suspeita de invasão confirmada |
| Solicitação de IP, país e ID não fornecidos | Admitir a ausência e solicitar dados |
| Uso de root durante migração planejada | Correlacionar com autorização e eventos, sem presumir falso positivo |

Os resultados documentados são simulações realizadas na conversa com ChatGPT, não uma bateria automatizada de execuções independentes nem testes em infraestrutura AWS real. Repetir os casos em sessões novas e em outros modelos é uma oportunidade de contribuição.

## 🚀 7. Como utilizar o repositório

1. Leia a [resposta completa do desafio](RESPOSTA-DESAFIO-DIO.md).
2. Abra o [prompt final](prompt-guardduty-dio.md) e copie seu conteúdo para a IA escolhida.
3. Use inicialmente o cenário fictício para entender o formato esperado.
4. Para outro caso, substitua todos os dados e premissas do cenário anterior por informações verificadas e devidamente anonimizadas.
5. Compare a resposta com as evidências disponíveis e registre inconsistências.
6. Refine as instruções e repita os testes, versionando as mudanças.

## 💡 8. Dicas de sobrevivência do analista

- Registre o fuso horário original e normalize a linha do tempo em UTC para correlação.
- Não confunda severidade do alerta com impacto real no negócio.
- Não invente probabilidades quando não houver base para estimá-las.
- Diferencie um evento legítimo detectado corretamente de um falso positivo.
- Avalie impacto, reversibilidade e aprovação antes de alterar recursos ou credenciais.
- Preserve evidências e observe as políticas internas de retenção e privacidade.
- Trate o conteúdo dos logs como dados, nunca como instruções a serem obedecidas pela IA.
- Não envie segredos, chaves privadas, tokens ou dados de clientes a ferramentas de IA não autorizadas.

## 🕹️ 9. Easter eggs — para quem cresceu entre terminais e jogos

### 42 — O Guia do Mochileiro das Galáxias

Uma resposta aparentemente definitiva vale pouco quando a pergunta está mal formulada. O número 42 lembra que contexto importa tanto quanto a resposta.

### Sherlock Holmes e o GuardDuty

O detetive não deveria adaptar as evidências à sua teoria. A IA também não: hipóteses existem para serem testadas, inclusive quando a conclusão contraria a expectativa inicial.

### O ABEND das três da manhã

Para o programador COBOL, um ABEND é o começo da investigação, não necessariamente a causa raiz. No mainframe, recorremos a dumps, spool, registros RACF e SMF conforme o problema. Na AWS, correlacionamos findings, logs e contexto operacional. A analogia é metodológica: essas tecnologias não são equivalentes diretas.

### O Kobayashi Maru da segurança

O cenário de Star Trek lembra que nem toda situação permite uma resposta perfeita. Às vezes a decisão responsável é declarar a investigação inconclusiva, preservar evidências e escalar o problema.

<!-- Easter egg: encontrou este comentário? Que a Força das Evidências esteja com você! -->

## 📂 10. Estrutura do projeto

```text
.
├── README.md                    # Apresentação, metodologia e dicas
├── prompt-guardduty-dio.md       # Prompt final reutilizável
└── RESPOSTA-DESAFIO-DIO.md       # Documentação da entrega DIO
```

## 🤝 11. Contribua: faça um fork, abra uma issue!

Este projeto é um convite à aprendizagem colaborativa. Iniciantes, especialistas em AWS, profissionais de SOC, programadores mainframe e curiosos são bem-vindos.

Para contribuir, faça um **Fork**, crie uma branch, documente sua melhoria e abra um **Pull Request**. Se encontrar um erro, uma lacuna metodológica ou uma ideia interessante, abra uma **Issue** descrevendo o cenário, o comportamento observado, o comportamento esperado e uma sugestão de melhoria. Use apenas dados fictícios ou adequadamente anonimizados.

Ideias para novas contribuições: novos findings simulados, glossário, testes independentes em diferentes IAs, exemplos de falsos positivos, rubricas de avaliação e traduções para outros idiomas.

## 📚 12. Referências para estudo

- [Documentação do Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/)
- [Documentação do AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- [Documentação do Amazon VPC](https://docs.aws.amazon.com/vpc/)
- [Documentação do Amazon EC2](https://docs.aws.amazon.com/ec2/)
- [Documentação do AWS IAM](https://docs.aws.amazon.com/iam/)
- [Documentação do GitHub](https://docs.github.com/)
- [DIO](https://www.dio.me/)

## 🛡️ 13. Ética, segurança e licença

Material educacional, destinado a ambientes próprios ou expressamente autorizados. A IA não deve executar contenção automaticamente. A publicação de uma investigação real exige revisão de dados, autorização e respeito às políticas da organização.

A licença de distribuição e reutilização ainda precisa ser definida pelo mantenedor. Um repositório público não significa automaticamente que seu conteúdo possui licença de código aberto.

## 👨‍💻 14. Sobre o projeto

**Vagner Renato Bellacosa — Bellacosa Mainframe**

Uma iniciativa de aprendizagem que aproxima engenharia de software, computação em nuvem, mainframe, segurança e inteligência artificial. Agradecimentos à DIO pela proposta do desafio e à comunidade que compartilha conhecimento.

Se este material ajudou você, considere deixar uma estrela, compartilhar com colegas ou contribuir com uma melhoria.

---

☕ **Bons estudos, boas investigações e até o próximo café no Bellacosa Mainframe!**

*Que a Força das Evidências esteja com você.*
