# Bem vindo a Wiki do taskwise-service! 

O TaskWise Service é uma API REST desenvolvida para gerenciar tarefas de QA (Quality Assurance) com estimativas baseadas na metodologia PERT (Program Evaluation and Review Technique). O sistema permite o planejamento e acompanhamento de sprints, com controle de capacidade por nível de QA (Júnior, Pleno e Sênior), gerenciamento de tarefas de teste e dashboard de progresso.

O sistema foi projetado para suportar equipes de QA no planejamento e execução de atividades de teste, fornecendo estimativas precisas baseadas em cenários otimistas (O), mais prováveis (M) e pessimistas (P) para cada fase do trabalho. As tarefas são organizadas em sprints, permitindo controle de capacidade e acompanhamento de progresso em tempo real.

## Principais Características
* **Estimativa PERT:** Cálculo automático de horas e dias úteis baseado em estimativas O, M e P para cada fase
* **Gestão de Sprints:** Criação, edição, início e encerramento de sprints com controle de capacidade
* **Gestão de Tarefas:** CRUD completo de tarefas com controle de status e responsáveis
* **Dashboard:** Visualização de progresso, semáforo de status e tarefas bloqueadas
* **Autenticação e Autorização:** Sistema JWT com dois níveis de acesso (Admin e Read/Write)
* **Timezone e Formatação:** Suporte a múltiplos fusos horários com formatação automática de datas