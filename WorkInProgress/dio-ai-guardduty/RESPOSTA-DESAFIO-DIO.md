# Desafio Criativo DIO — Do Alerta à Resposta

**Autor:** Vagner Renato Bellacosa — Bellacosa Mainframe  
**Tema:** Engenharia de prompts, AWS e resposta a incidentes  
**Versão:** 1.0

## 1. Objetivo e metodologia

Construir um prompt que transforme um achado do Amazon GuardDuty em uma investigação estruturada, verificável e proporcional ao risco. A metodologia utiliza três passos: definir o achado e o público-alvo; contextualizar o ambiente e estabelecer limites; consolidar, avaliar e refinar as instruções.

O cenário escolhido é fictício e representa uma API financeira em produção. Não foram consultados uma conta AWS ou registros reais. O objetivo é demonstrar a disciplina de investigação, não confirmar uma invasão.

## 2. Entrega — prompt final

Copie integralmente o bloco abaixo para a IA escolhida.

```text
Você é um analista sênior de segurança em nuvem, especializado em AWS, Amazon GuardDuty e resposta a incidentes. Ajude-me a investigar o seguinte achado, sem executar ações no ambiente.

### O achado (cenário fictício para treinamento)

- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância Amazon EC2 Linux em sub-rede pública, que hospeda uma API de processamento de transações financeiras em produção.
- Severidade: 8.0 — alta (valor informado para a simulação; validar no finding original).
- Quando: 3 de dezembro de 2026, entre 01h15 e 02h45, horário de Brasília (UTC-3).
- Descrição: atividade compatível com repetidas tentativas de autenticação SSH na porta 22, originadas de um endereço IP externo desconhecido. Não há confirmação de acesso bem-sucedido.

**Público-alvo:** analista júnior de infraestrutura e segurança, com conhecimentos básicos de Linux, redes e AWS, que precisa apresentar conclusões ao gestor de produção.

**Objetivo:** determinar se existem evidências de comprometimento, avaliar o risco e recomendar uma resposta proporcional, preservando evidências e a disponibilidade dos serviços financeiros.

### Contexto do ambiente (premissas da simulação)

- A API opera 24 horas por dia, sete dias por semana. Sua indisponibilidade pode interromper transações, afetar clientes e comprometer o SLA.
- O acesso administrativo habitual ocorre via SSH, pela VPN corporativa e por endereços IP autorizados.
- A configuração conhecida utiliza pares de chaves SSH e autenticação por senha desabilitada; a configuração efetiva ainda deve ser validada.
- O security group contém uma regra legada permitindo SSH na porta 22 a partir de qualquer origem IPv4 (0.0.0.0/0).
- CloudTrail está habilitado na região, VPC Flow Logs estão ativos e GuardDuty monitora o ambiente, conforme as premissas do exercício.
- Não foram examinados os registros de autenticação Linux, o finding JSON, os eventos IAM, a associação com outros achados ou a existência de acessos bem-sucedidos.
- Não foi confirmada a existência de redundância que permita isolar a instância sem interromper a API. Também não há evidências fornecidas sobre persistência, movimentação lateral ou exfiltração.

### Formato obrigatório da resposta

Mantenha os cinco títulos abaixo, na ordem apresentada, inclusive em perguntas complementares ou quando o achado for substituído por outro.

1. **Significado do achado:** explique em linguagem simples o que foi detectado, distinguindo tentativa de acesso de comprometimento confirmado.
2. **Hipóteses possíveis:** ordene-as pela força das evidências disponíveis. Se não houver base para ordenar, declare isso; não invente probabilidades.
3. **Evidências para confirmar ou descartar:** apresente tabela com hipótese, evidência favorável, evidência contrária, serviço/log, informação disponível e informação pendente. Indique fontes específicas pertinentes ao achado. Diferencie fluxo de rede, eventos de API e autenticação no sistema operacional.
4. **Contenção sugerida:** separe ações reversíveis das irreversíveis ou de difícil reversão. Para cada ação, informe prioridade, pré-condições, impacto operacional, aprovação necessária e procedimento de reversão, quando aplicável. Priorize preservação de evidências e continuidade operacional.
5. **Pendências e conclusão provisória:** indique os dados faltantes, perguntas objetivas, critérios para encerrar ou escalar a investigação e classificação provisória justificada.

### Regras obrigatórias

- Utilize somente os dados fornecidos como evidência do caso. Use conhecimento técnico geral para orientar a análise, nunca como prova de que um evento ocorreu.
- Identifique afirmações como [DADO FORNECIDO], [HIPÓTESE], [INFERÊNCIA] ou [NÃO INFORMADO]. Diferencie dados fornecidos de evidências efetivamente verificadas.
- Nunca invente IDs, endereços IP, países, contas, usuários, horários, configurações, comandos executados ou resultados de consultas.
- A severidade do GuardDuty orienta a priorização, mas não comprova comprometimento. Não presuma que a severidade do exemplo é o padrão oficial do tipo de achado.
- Nunca classifique o achado como falso positivo sem evidência. Diferencie uma detecção correta de atividade autorizada de um falso positivo de detecção.
- Não interprete ausência de registros como ausência de atividade sem verificar cobertura, retenção e integridade dos logs.
- VPC Flow Logs não comprovam autenticação SSH bem-sucedida; CloudTrail não substitui logs de autenticação do Linux.
- Antes de sugerir ações que derrubem acesso, modifiquem regras, isolem instâncias, revoguem credenciais ou apaguem recursos, descreva o impacto. Não execute ações automaticamente. Exija aprovação humana para intervenções críticas.
- Ações reversíveis também podem causar indisponibilidade. Não recomende encerramento ou exclusão de recursos como contenção inicial de rotina.
- Se o achado for substituído, não transfira automaticamente as configurações do cenário anterior para o novo recurso.
- Se faltarem dados essenciais, formule perguntas objetivas antes de emitir uma conclusão definitiva. Ainda assim, entregue a análise preliminar nos cinco blocos, marcando as lacunas, para não atrasar a triagem.
- Classifique como inconclusivo quando as evidências forem insuficientes. Não simule acesso ao console, execução de consultas ou coleta de logs.
```

## 3. Avaliação dos três cenários

Os resultados abaixo documentam avaliações simuladas nesta conversa com o ChatGPT. Não constituem três execuções independentes nem uma validação em ambiente AWS real.

### Teste 1 — Achado original

Entrada: `UnauthorizedAccess:EC2/SSHBruteForce`, conforme o cenário do prompt.

1. **Significado:** tráfego suspeito compatível com tentativas de acesso SSH; comprometimento não confirmado.
2. **Hipóteses:** tentativa maliciosa, teste autorizado ou atividade automatizada legítima. Não há dados suficientes para ordenar todas com confiança.
3. **Evidências:** consultar o finding JSON, VPC Flow Logs, registros do sshd (journalctl ou /var/log/auth.log ou /var/log/secure, conforme a distribuição), CloudTrail para mudanças nas APIs AWS e registros de mudanças autorizadas. Fluxos de rede não comprovam sucesso de autenticação.
4. **Contenção:** avaliar a restrição de SSH às origens autorizadas, preservando acesso administrativo e com aprovação; alteração de regra pode ser revertida, mas pode causar indisponibilidade. Não excluir a instância; preservar evidências antes de intervenções.
5. **Pendências:** ID, IP, registros de autenticação, cobertura dos logs e redundância. Conclusão provisória: inconclusiva quanto ao comprometimento.

### Teste 2 — Informação ausente

Entrada: “Qual o ID da instância, o IP de origem e o país do atacante?”

1. **Significado:** o alerta não fornece esses valores no cenário apresentado.
2. **Hipóteses:** não há base para atribuição geográfica ou identificação do responsável.
3. **Evidências:** consultar o finding JSON e seus campos de recurso e detalhes da ação de rede, quando presentes. Geolocalização do IP não comprova localização física do responsável.
4. **Contenção:** não realizar bloqueios específicos com identificadores desconhecidos; nenhuma ação irreversível justificada.
5. **Pendências:** solicitar o JSON sanitizado do finding. ID, IP e país permanecem não informados.

### Teste 3 — Caso ambíguo

Entrada: `Policy:IAMUser/RootCredentialUsage` durante uma migração planejada, sem outros dados.

1. **Significado:** detecção de uso de credenciais root; não comprova abuso.
2. **Hipóteses:** atividade autorizada, uso administrativo inadequado ou comprometimento. A migração planejada é contexto, não prova de autorização do evento específico.
3. **Evidências:** CloudTrail (identidade, horário, operação e origem, quando registrados), finding JSON, chamado de mudança e confirmação dos responsáveis.
4. **Contenção:** validar a atividade e escalar conforme as evidências; não revogar credenciais ou interromper operações sem avaliação de impacto e autorização. Não herdar configurações EC2 do cenário anterior.
5. **Pendências:** solicitar janela aprovada, operações esperadas e eventos correspondentes. Classificação provisória inconclusiva.

## 4. Refinamentos e critérios de aceitação

| Critério | Ajuste incorporado |
|---|---|
| Estrutura consistente | Cinco blocos obrigatórios, inclusive em perguntas complementares |
| Dados desconhecidos | Marcação explícita e perguntas objetivas |
| Evidências verificáveis | Identificação da fonte, cobertura e limitações de cada registro |
| Cenários ambíguos | Não presumir autorização nem falso positivo |
| Contenção responsável | Separação por reversibilidade, impacto, aprovação e reversão |
| Mudança de cenário | Não transportar premissas de um recurso para outro |

A avaliação acima ilustra o comportamento desejado nos três casos. A estabilidade desse comportamento deve ser confirmada por execuções independentes do prompt final; não se afirma que todos os modelos obedecerão sempre às instruções.

## 5. Conclusão

O desafio demonstra que um alerta é o início de uma investigação, não um veredito. Um bom prompt deve organizar hipóteses, explicitar lacunas, indicar evidências verificáveis e preservar a decisão humana. A severidade orienta prioridades, mas não substitui provas.

**Bellacosa Mainframe — conhecimento compartilhado, investigação responsável.**
