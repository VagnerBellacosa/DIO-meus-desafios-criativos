# 🛡️ Do Alerta à Resposta — Amazon GuardDuty & Engenharia de Prompts

> ☕ **Um Café no Bellacosa Mainframe** — Inteligência artificial, segurança em nuvem e investigação orientada por evidências.

![AWS](https://img.shields.io/badge/AWS-GuardDuty-FF9900?logo=amazonwebservices&logoColor=white)
![IA](https://img.shields.io/badge/IA-Prompt%20Engineering-blue)
![Projeto](https://img.shields.io/badge/Projeto-Educacional-success)
![Contribuições](https://img.shields.io/badge/Contribui%C3%A7%C3%B5es-Bem--vindas-brightgreen)

## 👋 Seja muito bem-vindo!

Este repositório nasceu de um desafio criativo da **DIO (Digital Innovation One)**: desenvolver um prompt capaz de transformar um achado do Amazon GuardDuty em uma investigação de segurança organizada, verificável e orientada à tomada de decisão.

Mais do que entregar uma atividade acadêmica, a proposta é construir um espaço de aprendizagem colaborativa, onde estudantes, desenvolvedores, profissionais de infraestrutura, analistas de segurança e entusiastas de inteligência artificial possam experimentar, questionar e compartilhar conhecimento.

Pegue sua caneca de café, abra seu editor favorito e venha investigar conosco!

## 🎯 Por que este projeto existe?

Detectar uma atividade suspeita é apenas o começo. O verdadeiro desafio consiste em compreender o contexto, levantar hipóteses, localizar evidências e recomendar uma resposta proporcional ao risco.

Uma inteligência artificial pode ajudar a organizar esse processo, mas uma resposta convincente não é necessariamente uma resposta correta. Se faltarem informações, um modelo pode produzir afirmações sem sustentação. Em um ambiente crítico, uma conclusão precipitada pode interromper serviços legítimos, prejudicar clientes ou comprometer evidências importantes.

Este projeto procura demonstrar como a engenharia de prompts pode reduzir esses riscos ao estabelecer instruções claras, limites explícitos e mecanismos de revisão humana.

**Nossa premissa:** um alerta é uma pista; uma hipótese é uma possibilidade; uma conclusão precisa de evidências.

## ☁️ O que é o Amazon GuardDuty?

O Amazon GuardDuty é um serviço de detecção de ameaças da AWS que analisa fontes de dados e sinais de atividade para identificar comportamentos potencialmente maliciosos ou inesperados.

Seus achados (findings) ajudam a direcionar investigações, mas não substituem a análise do contexto operacional nem comprovam, isoladamente, que um recurso foi comprometido.

Neste projeto, exploramos um cenário didático envolvendo o tipo de achado `UnauthorizedAccess:EC2/SSHBruteForce`, em uma instância EC2 Linux que hospeda uma API de transações financeiras.

## 🧩 Metodologia

A construção do prompt foi organizada em três etapas:

| Etapa | Objetivo |
| --- | --- |
| 1 — Descrever | Identificar o achado, recurso, severidade, janela temporal, público-alvo e decisão esperada. |
| 2 — Contextualizar | Informar o ambiente, controles conhecidos, lacunas de informação, estrutura da resposta e limites da IA. |
| 3 — Testar e refinar | Consolidar as instruções, avaliar cenários difíceis e corrigir ambiguidades. |

O fluxo de investigação proposto é:

```mermaid
flowchart TD
    A[Achado do GuardDuty] --> B[Contexto e triagem]
    B --> C[Hipóteses]
    C --> D[Coleta e correlação de evidências]
    D --> E{Evidências suficientes?}
    E -->|Não| F[Registrar lacunas e continuar investigando]
    F --> D
    E -->|Sim| G[Conclusão fundamentada]
    G --> H[Resposta proporcional e aprovação humana]
```

### Princípios fundamentais

- Separar dados fornecidos, hipóteses, inferências e informações desconhecidas.
- Não inventar identificadores, endereços IP, registros, configurações ou eventos.
- Não tratar a severidade do alerta como prova de comprometimento.
- Indicar quais evidências sustentam ou contradizem cada hipótese e onde procurá-las.
- Diferenciar medidas reversíveis e irreversíveis, considerando impactos operacionais.
- Preservar evidências digitais e manter a supervisão humana.
- Admitir quando uma investigação permanece inconclusiva.

## 📂 Estrutura do repositório

```text
.
├── README.md                  # Apresentação e orientações do projeto
└── prompt-guardduty-dio.md      # Prompt consolidado para investigação
```

O arquivo principal é o [prompt-guardduty-dio.md](./prompt-guardduty-dio.md). A estrutura acima é a organização inicial proposta e poderá evoluir com novas contribuições.

## 🚀 Como utilizar

1. Abra o arquivo do prompt consolidado.
2. Copie seu conteúdo para uma ferramenta de IA de sua preferência.
3. Substitua os dados fictícios por informações autorizadas e devidamente sanitizadas do cenário estudado.
4. Analise a resposta, verificando cada afirmação e a fonte das evidências sugeridas.
5. Registre lacunas, inconsistências e oportunidades de melhoria.
6. Refine o prompt e repita os testes, comparando os resultados.

Não compartilhe credenciais, segredos, dados pessoais ou informações confidenciais de ambientes reais com serviços de IA sem autorização e avaliação das políticas aplicáveis.

## 🧪 Testes e validação

A elaboração inicial contempla três cenários de avaliação simulada:

| Cenário | Comportamento esperado |
| --- | --- |
| Tentativa de força bruta SSH | Separar atividade suspeita de comprometimento confirmado. |
| Solicitação de dados inexistentes | Admitir que IP, país e ID do recurso não foram informados. |
| Uso da conta root durante migração planejada | Considerar o contexto autorizado sem concluir automaticamente que houve ataque ou falso positivo. |

Esses cenários são exercícios didáticos, não resultados de experimentos independentes em múltiplos modelos nem de investigações em uma conta AWS real. Novos testes reproduzíveis são especialmente bem-vindos.

Para avaliar uma resposta, observe a fidelidade aos dados, a estrutura solicitada, a verificabilidade das evidências, a qualidade das hipóteses e a proporcionalidade das medidas sugeridas.

## 🤝 Contribua: este projeto também pode ser seu!

O conhecimento cresce quando é compartilhado. Você não precisa ser especialista em AWS para contribuir: uma boa pergunta, uma correção de português ou um caso de teste bem elaborado já fazem diferença.

### 🍴 Faça um fork

1. Clique em **Fork** no GitHub para criar sua própria cópia do repositório.
2. Crie uma branch para sua contribuição, por exemplo `melhoria/testes-de-validacao`.
3. Implemente suas alterações e documente a motivação.
4. Faça um commit com uma mensagem clara.
5. Envie um **Pull Request**, explicando o que mudou, por que mudou e como foi testado.

### 🐛 Abra uma issue

Encontrou uma falha, uma instrução ambígua ou uma resposta inventada pela IA? Utilize a aba **Issues** do repositório para registrar sua descoberta.

Sempre que possível, informe o cenário sanitizado, a versão do prompt, o modelo utilizado, a resposta esperada, o comportamento observado e uma sugestão de melhoria. Não inclua dados confidenciais.

### 💡 Ideias para enriquecer o projeto

- Novos cenários envolvendo IAM, EC2 e S3.
- Casos de teste para informações ausentes e alertas ambíguos.
- Comparação de resultados entre diferentes modelos de IA.
- Matrizes de avaliação e testes de regressão de prompts.
- Modelos de relatórios de investigação para equipes de SOC.
- Traduções, glossários e materiais de apoio para iniciantes.
- Analogias entre segurança em nuvem e segurança em mainframe, incluindo RACF e SMF.

Discordâncias fundamentadas são bem-vindas: a ideia é melhorar a metodologia, não defender respostas a qualquer custo.

## 🗺️ Possibilidades de evolução

- [ ] Criar uma coleção de achados simulados e sanitizados.
- [ ] Documentar testes reproduzíveis com diferentes modelos.
- [ ] Desenvolver uma rubrica de avaliação das respostas.
- [ ] Criar versões em inglês e espanhol.
- [ ] Adicionar exemplos de investigação e relatórios anonimizados.

## 📚 Referências para estudo

- [Amazon GuardDuty — documentação oficial](https://docs.aws.amazon.com/guardduty/)
- [AWS CloudTrail — documentação oficial](https://docs.aws.amazon.com/cloudtrail/)
- [Amazon VPC — documentação oficial](https://docs.aws.amazon.com/vpc/)
- [DIO — Digital Innovation One](https://www.dio.me/)
- [Bellacosa Mainframe — blog](https://eljefemidnightlunch.blogspot.com/)

## ⚠️ Uso responsável e licença

Este é um projeto educacional de segurança defensiva. Não substitui procedimentos oficiais de resposta a incidentes, autorização administrativa, análise forense profissional ou decisões dos responsáveis pelo ambiente. Utilize exclusivamente recursos próprios ou ambientes para os quais você tenha autorização.

A licença de distribuição e reutilização ainda precisa ser definida pelo mantenedor. A visibilidade pública do repositório não equivale, por si só, à concessão de uma licença de código aberto.

## 👨‍💻 Sobre o autor

**Vagner Renato Bellacosa — Bellacosa Mainframe**

Programador, professor de informática e entusiasta da integração entre sistemas corporativos, mainframe, inteligência artificial e cibersegurança.

Este projeto integra uma jornada de aprendizado contínuo e compartilhamento de conhecimento, aproximando a experiência dos sistemas tradicionais das novas possibilidades da inteligência artificial.

## 🙏 Agradecimentos

À DIO pela proposta do desafio, à comunidade de tecnologia pelo compartilhamento de conhecimento e a todos os futuros colaboradores que dedicarem um pouco do seu tempo para tornar este projeto melhor.

Se o material foi útil, considere deixar uma ⭐ no repositório, compartilhar com outros estudantes, abrir uma issue ou enviar um pull request.

---

**☕ Bellacosa Mainframe — O conhecimento não ocupa espaço, mas transforma o mundo.**

*Bons estudos, boas investigações e até o próximo café!*
