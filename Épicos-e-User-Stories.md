Este documento apresenta os Épicos e User Stories do TaskWise Service, organizados de forma a facilitar o planejamento e execução do desenvolvimento em sprints ágeis. Cada épico representa uma área funcional significativa do sistema, e as user stories descrevem funcionalidades específicas do ponto de vista do usuário.

As user stories seguem o formato padrão "Como [persona], eu quero [ação] para [benefício]", permitindo que a equipe de desenvolvimento compreenda claramente o valor entregue e as necessidades do usuário. Cada user story está relacionada aos Requisitos Funcionais (RF) correspondentes, facilitando o rastreamento entre documentação e implementação.

A priorização segue a seguinte classificação:
- **Alta**: Funcionalidades críticas para o funcionamento básico do sistema
- **Média**: Funcionalidades importantes que melhoram a experiência do usuário
- **Baixa**: Funcionalidades desejáveis mas não essenciais

---

## Épico 1 - Autenticação e Acesso

**Relacionado ao:** [RF01]

Este épico abrange todas as funcionalidades relacionadas à autenticação de usuários e controle de acesso ao sistema, garantindo que apenas usuários autorizados possam acessar as funcionalidades adequadas ao seu perfil.

### User Stories

| ID | User Story | Critério de Prioridade |
|----|-----------|------------------------|
| US01 | Como usuário do sistema, eu quero fazer login com email e senha para acessar as funcionalidades do sistema. | Alta |
| US02 | Como usuário Admin, eu quero ter acesso exclusivo a funcionalidades administrativas (criação de sprints, início/encerramento, alteração de capacidade, exclusão de tarefas) para gerenciar adequadamente o sistema. | Alta |

---

## Épico 2 - Gerenciamento de Usuários

**Relacionado ao:** [RF02, RF03]

Este épico contempla as funcionalidades de cadastro, listagem e visualização de usuários do sistema, permitindo que administradores gerenciem usuários e que todos os usuários possam visualizar informações básicas de outros usuários para atribuição de responsabilidades.

### User Stories

| ID | User Story | Critério de Prioridade |
|----|-----------|------------------------|
| US03 | Como usuário não cadastrado, eu quero me registrar no sistema como usuário Read/Write para poder acessar as funcionalidades de gestão de tarefas. | Alta |
| US04 | Como usuário Admin, eu quero listar todos os usuários do sistema para ter visibilidade completa da equipe. | Alta |
| US05 | Como usuário autenticado, eu quero visualizar meus próprios dados (nome, email, perfil, data de cadastro) para verificar minhas informações no sistema. | Alta |
| US06 | Como usuário autenticado, eu quero listar usuários disponíveis com informações básicas (nome, email, perfil) para poder selecionar responsáveis ao atribuir tarefas. | Média |

---

## Épico 3 - Gerenciamento de Tarefas

**Relacionado ao:** [RF04, RF05, RF06, RF07, RF08, RF09, RF10, RF11, RF12, RF13, RF14, RF15, RF16, RF17, RF18, RF19, RF20]

Este épico engloba todas as funcionalidades relacionadas ao ciclo de vida completo das tarefas, desde a criação com estimativas PERT até a conclusão, incluindo validações, cálculos automáticos, transições de status e gerenciamento de bloqueios.

### User Stories

| ID | User Story | Critério de Prioridade |
|----|-----------|------------------------|
| US07 | Como usuário autenticado, eu quero criar tarefas informando título, descrição, estimativas para cada fase (Análise e Modelagem, Execução, Reteste, Documentação), risco e complexidade para planejar atividades de teste. | Alta |
| US08 | Como usuário autenticado, eu quero informar três estimativas (otimista, mais provável e pessimista) para cada fase da tarefa para que o sistema calcule automaticamente o tempo necessário usando a metodologia PERT. | Alta |
| US09 | Como usuário autenticado, eu quero que o sistema valide automaticamente se minhas estimativas estão corretas (otimista ≤ mais provável ≤ pessimista) para garantir dados consistentes. | Alta |
| US10 | Como usuário autenticado, eu quero que o sistema calcule automaticamente o total de horas e dias úteis da tarefa baseado nas estimativas PERT para ter uma visão clara do esforço necessário. | Alta |
| US11 | Como usuário autenticado, eu quero listar tarefas com filtros por status, sprint associada, nível de risco, complexidade e responsável para encontrar rapidamente as tarefas que preciso visualizar. | Alta |
| US12 | Como usuário autenticado, eu quero visualizar todos os detalhes de uma tarefa específica, incluindo estimativas, status, responsável e sprint associada para ter uma visão completa da tarefa. | Alta |
| US13 | Como usuário autenticado, eu quero atualizar informações de uma tarefa (título, descrição, estimativas, risco, complexidade) para manter os dados atualizados conforme o trabalho evolui. | Alta |
| US14 | Como usuário autenticado, eu quero que o sistema recalcule automaticamente o total de horas e dias úteis quando eu atualizar as estimativas das fases para manter as informações sempre precisas. | Alta |
| US15 | Como usuário autenticado, eu quero atualizar a sprint associada a uma tarefa para reorganizar o planejamento quando necessário. | Alta |
| US16 | Como usuário Admin, eu quero excluir tarefas que não são mais necessárias para manter o sistema organizado. | Média |
| US17 | Como usuário autenticado, eu quero atribuir um responsável a uma tarefa para definir quem será encarregado de executá-la. | Alta |
| US18 | Como usuário autenticado, eu quero alterar o status de uma tarefa seguindo o fluxo correto (Backlog → Em Andamento → Bloqueada/Concluída) para refletir o progresso real do trabalho. | Alta |
| US19 | Como usuário autenticado, eu quero que o sistema impeça alterar o status de tarefas não vinculadas a sprint para qualquer status além de Backlog para garantir que tarefas sejam organizadas em sprints antes de serem trabalhadas. | Alta |
| US20 | Como usuário autenticado, eu quero que o sistema impeça alterar o status de tarefas de sprints não iniciadas para garantir que apenas sprints ativas tenham tarefas em execução. | Alta |
| US21 | Como usuário autenticado, eu quero que o sistema calcule automaticamente a data de conclusão prevista quando uma tarefa entrar em andamento para saber quando a tarefa deve ser concluída. | Alta |
| US22 | Como usuário autenticado, eu quero que o sistema recalcule automaticamente a data de conclusão prevista quando eu atualizar as estimativas de uma tarefa em andamento para manter o prazo sempre atualizado. | Alta |
| US23 | Como usuário autenticado, eu quero que o sistema exija um responsável atribuído antes de permitir concluir uma tarefa para garantir rastreabilidade. | Alta |
| US24 | Como usuário autenticado, eu quero bloquear uma tarefa informando motivo e responsável pelo acompanhamento para registrar impedimentos que impedem o progresso. | Alta |
| US25 | Como usuário autenticado, eu quero que o sistema registre automaticamente a data e hora quando uma tarefa for bloqueada ou desbloqueada para ter histórico completo do trabalho. | Alta |
| US26 | Como usuário autenticado, eu quero que o sistema impeça vincular uma tarefa a mais de uma sprint simultaneamente para manter a organização e evitar conflitos. | Alta |
| US27 | Como usuário autenticado, eu quero que o sistema mantenha sincronização automática entre sprints e tarefas quando eu vincular ou desvincular tarefas para garantir consistência dos dados. | Alta |

---

## Épico 4 - Gerenciamento de Sprints

**Relacionado ao:** [RF21, RF22, RF23, RF24, RF25, RF26, RF27, RF28, RF29, RF30, RF31, RF32, RF33]

Este épico abrange todas as funcionalidades relacionadas ao planejamento e execução de sprints, incluindo criação, edição, início, encerramento, gestão de capacidade e cálculos automáticos de prazos baseados na capacidade da equipe.

### User Stories

| ID | User Story | Critério de Prioridade |
|----|-----------|------------------------|
| US28 | Como usuário Admin, eu quero criar sprints informando nome, lista opcional de tarefas e capacidade da equipe (quantidade de QAs por nível) para planejar ciclos de trabalho. | Alta |
| US29 | Como usuário autenticado, eu quero listar todas as sprints do sistema para ter visão geral do planejamento. | Alta |
| US30 | Como usuário autenticado, eu quero visualizar todos os detalhes de uma sprint específica, incluindo tarefas, capacidade da equipe e datas importantes para acompanhar o progresso. | Alta |
| US31 | Como usuário Admin, eu quero adicionar tarefas a uma sprint que ainda não foi iniciada para organizar o trabalho antes de começar a execução. | Alta |
| US32 | Como usuário Admin, eu quero remover tarefas de uma sprint que ainda não foi iniciada para ajustar o planejamento quando necessário. | Alta |
| US33 | Como usuário Admin, eu quero que o sistema impeça adicionar ou remover tarefas de sprints já iniciadas ou encerradas para manter a integridade do histórico. | Alta |
| US34 | Como usuário Admin, eu quero iniciar uma sprint quando ela estiver pronta para começar a execução do trabalho planejado. | Alta |
| US35 | Como usuário Admin, eu quero que o sistema exija pelo menos uma tarefa antes de permitir iniciar uma sprint para garantir que há trabalho a ser executado. | Alta |
| US36 | Como usuário Admin, eu quero que o sistema calcule automaticamente a data de conclusão prevista da sprint ao iniciá-la baseado na capacidade da equipe e horas totais das tarefas para saber quando a sprint deve ser concluída. | Alta |
| US37 | Como usuário Admin, eu quero encerrar uma sprint quando todo o trabalho estiver concluído para finalizar o ciclo. | Alta |
| US38 | Como usuário Admin, eu quero que o sistema exija que todas as tarefas estejam concluídas antes de permitir encerrar uma sprint para garantir que não há trabalho pendente. | Alta |
| US39 | Como usuário Admin, eu quero definir e atualizar a capacidade de uma sprint (quantidade de QAs Júnior, Pleno e Sênior) para refletir a disponibilidade real da equipe. | Alta |
| US40 | Como usuário Admin, eu quero que o sistema calcule automaticamente a capacidade diária considerando que cada QA Júnior trabalha 4,8h/dia, Pleno 6,0h/dia e Sênior 7,2h/dia para ter uma visão precisa da produtividade. | Alta |
| US41 | Como usuário Admin, eu quero que o sistema calcule automaticamente os dias úteis necessários para a sprint dividindo o total de horas das tarefas pela capacidade diária para planejar adequadamente o prazo. | Alta |
| US42 | Como usuário Admin, eu quero que o sistema recalcule automaticamente a data de conclusão prevista da sprint e das tarefas em andamento quando eu alterar a capacidade de uma sprint iniciada para manter os prazos atualizados. | Alta |

---

## Épico 5 - Dashboard e Relatórios

**Relacionado ao:** [RF34, RF35, RF36, RF37, RF38, RF39, RF40]

Este épico contempla todas as funcionalidades de visualização e análise de dados, fornecendo visibilidade sobre o progresso das sprints, status das tarefas e indicadores de saúde do projeto através de métricas e listagens organizadas.

### User Stories

| ID | User Story | Critério de Prioridade |
|----|-----------|------------------------|
| US43 | Como usuário autenticado, eu quero visualizar um resumo completo de uma sprint incluindo status, dias estimados, progresso real e esperado para ter uma visão geral do andamento. | Alta |
| US44 | Como usuário autenticado, eu quero ver o percentual de progresso real da sprint baseado nas horas de tarefas concluídas para saber quanto trabalho já foi realizado. | Alta |
| US45 | Como usuário autenticado, eu quero ver o percentual de progresso esperado da sprint baseado nos dias úteis decorridos para comparar com o progresso real e identificar atrasos. | Alta |
| US46 | Como usuário autenticado, eu quero ver um indicador visual (semáforo) do status da sprint (Verde/Amarelo/Vermelho) para identificar rapidamente se a sprint está saudável ou precisa de atenção. | Alta |
| US47 | Como usuário autenticado, eu quero ver a quantidade de tarefas agrupadas por status (Backlog, Em Andamento, Bloqueada, Concluída) na sprint para ter uma visão clara da distribuição do trabalho. | Alta |
| US48 | Como usuário autenticado, eu quero ver uma lista de todas as tarefas bloqueadas da sprint com motivo, responsável e tempo de bloqueio para identificar e resolver impedimentos rapidamente. | Alta |
| US49 | Como usuário autenticado, eu quero ver um resumo de todas as tarefas que ainda não foram vinculadas a nenhuma sprint para identificar trabalho que precisa ser planejado. | Alta |

---

## Resumo de Priorização

### Prioridade Alta - 40 User Stories
Funcionalidades críticas que formam o núcleo do sistema, incluindo autenticação, CRUD de tarefas e sprints, cálculos automáticos, validações e dashboard básico.

### Prioridade Média - 2 User Stories
Funcionalidades importantes que melhoram a experiência do usuário, como exclusão de tarefas e listagem de usuários disponíveis.

### Prioridade Baixa - 0 User Stories
Nenhuma funcionalidade foi classificada como baixa prioridade neste MVP.

---

## Observações

- As user stories estão organizadas por épico para facilitar o planejamento de sprints
- Cada user story pode ser desdobrada em tarefas técnicas durante o planejamento da sprint
- As dependências entre user stories devem ser consideradas no planejamento (ex: US07 depende de US01)
- User stories de validação e cálculos automáticos geralmente são implementadas junto com as funcionalidades principais
- O épico de Dashboard pode ser desenvolvido após os épicos de Tarefas e Sprints estarem mais maduros

