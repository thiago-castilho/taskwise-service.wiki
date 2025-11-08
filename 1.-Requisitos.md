# Requisitos Funcionais
### Autenticação

| ID | Requisito Funcional | Descrição | Prioridade |
|----|---------------------|-----------|------------|
| RF01 | Autenticação e Autorização | O sistema deve permitir que usuários façam login com email e senha para acessar o sistema. Usuários Admin devem ter acesso exclusivo a funcionalidades administrativas (criação de sprints, início/encerramento, alteração de capacidade, exclusão de tarefas). | Alta |

### Usuários

| ID | Requisito Funcional | Descrição | Prioridade |
|----|---------------------|-----------|------------|
| RF02 | Gerenciamento de Usuários | O sistema deve permitir o cadastro de usuários Read/Write, listagem de todos os usuários (apenas Admin), listagem de usuários disponíveis (qualquer autenticado) e visualização dos próprios dados do usuário logado. O sistema deve suportar dois perfis: Admin (acesso total) e Read/Write (acesso limitado). | Alta |
| RF03 | Listagem de Usuários Disponíveis | O sistema deve permitir que qualquer usuário autenticado liste usuários disponíveis para seleção como responsáveis em tarefas, exibindo apenas informações básicas como nome, email e perfil de acesso. | Média |

### Tarefas

| ID | Requisito Funcional | Descrição | Prioridade |
|----|---------------------|-----------|------------|
| RF04 | Criação de Tarefas | O sistema deve permitir a criação de tarefas com título, descrição, estimativas para cada fase de trabalho (Análise e Modelagem, Execução, Reteste, Documentação), além de risco e complexidade. Para cada fase, o usuário deve informar três estimativas: otimista (menor tempo possível), mais provável (tempo esperado) e pessimista (maior tempo possível). O sistema deve calcular automaticamente o total de horas e dias úteis necessários para a tarefa usando a metodologia PERT. | Alta |
| RF05 | Validação PERT | O sistema deve validar que cada fase contenha as três estimativas obrigatórias (otimista, mais provável e pessimista) e que a estimativa otimista seja menor ou igual à mais provável, que por sua vez seja menor ou igual à pessimista. Caso contrário, o sistema deve informar o erro de forma clara ao usuário. | Alta |
| RF06 | Cálculo Automático de Estimativas | O sistema deve calcular automaticamente o total de horas necessárias para a tarefa somando as estimativas de todas as fases, e o total de dias úteis dividindo as horas totais pela carga de trabalho diária padrão (6 horas por dia). As horas devem ser apresentadas com uma casa decimal e os dias úteis devem ser arredondados para números inteiros. | Alta |
| RF07 | Listagem e Filtragem de Tarefas | O sistema deve permitir listar tarefas com filtros por status, sprint associada, nível de risco, complexidade e responsável atribuído. | Alta |
| RF08 | Visualização Individual de Tarefas | O sistema deve permitir visualizar todos os detalhes de uma tarefa específica, incluindo suas estimativas, status atual, responsável e informações de vinculação com sprints. | Alta |
| RF09 | Atualização de Tarefas | O sistema deve permitir atualizar título, descrição, estimativas das fases, risco, complexidade e sprint associada de uma tarefa. Ao atualizar as estimativas das fases, o sistema deve recalcular automaticamente o total de horas e dias úteis. Se a tarefa estiver em andamento, a data de conclusão prevista deve ser recalculada com base na nova estimativa. Ao alterar a sprint associada, o sistema deve garantir que a tarefa não esteja vinculada a outra sprint e manter a sincronização entre a tarefa e a sprint. | Alta |
| RF10 | Exclusão de Tarefas | O sistema deve permitir que usuários Admin excluam tarefas. Ao excluir uma tarefa, o sistema deve remover automaticamente sua vinculação com a sprint associada, se houver. | Média |
| RF11 | Atribuição de Responsável | O sistema deve permitir que qualquer usuário autenticado atribua um responsável a uma tarefa. O responsável deve ser um usuário válido cadastrado no sistema. | Alta |
| RF12 | Transição de Status de Tarefas | O sistema deve controlar as mudanças de status seguindo regras específicas: uma tarefa em Backlog só pode passar para Em Andamento; uma tarefa Em Andamento pode ser bloqueada ou concluída; uma tarefa bloqueada só pode voltar para Em Andamento. Tarefas concluídas não podem ter seu status alterado. | Alta |
| RF13 | Restrição de Status para Tarefas sem Sprint | O sistema deve garantir que tarefas não vinculadas a nenhuma sprint só possam ter status "Backlog". Tentativas de alterar o status para qualquer outro valor devem ser bloqueadas, informando ao usuário que é necessário vincular a tarefa a uma sprint primeiro. | Alta |
| RF14 | Restrição de Status para Sprint não Iniciada | O sistema deve impedir a alteração de status de tarefas vinculadas a sprints que ainda não foram iniciadas. Apenas após o início da sprint é permitido alterar o status das tarefas. | Alta |
| RF15 | Cálculo de Data de Conclusão Prevista | O sistema deve calcular automaticamente a data de conclusão prevista de uma tarefa quando seu status muda para "Em Andamento". O cálculo deve considerar apenas dias úteis (excluindo sábados e domingos) a partir do momento da mudança de status, com horário de conclusão fixado para o final do expediente (18:00). | Alta |
| RF16 | Recalculo Dinâmico de Data de Conclusão | O sistema deve recalcular automaticamente a data de conclusão prevista de uma tarefa em andamento quando suas estimativas forem atualizadas, usando a nova estimativa de dias úteis. | Alta |
| RF17 | Validação para Conclusão de Tarefas | O sistema deve exigir que uma tarefa tenha um responsável atribuído antes de permitir a conclusão. Caso contrário, o sistema deve informar que é necessário atribuir um responsável primeiro. | Alta |
| RF18 | Gerenciamento de Bloqueios | O sistema deve permitir bloquear tarefas informando o motivo do bloqueio e o responsável pelo acompanhamento. Ao bloquear, o sistema deve registrar a data e hora do bloqueio. Ao desbloquear (voltar para "Em Andamento"), o sistema deve registrar automaticamente a data e hora da resolução. | Alta |
| RF19 | Exclusividade de Tarefa em Sprint | O sistema deve garantir que uma tarefa não possa estar vinculada a mais de uma sprint simultaneamente. Tentativas de vincular uma tarefa já associada a outra sprint devem ser bloqueadas, informando que é necessário remover a tarefa da sprint atual primeiro. | Alta |
| RF20 | Sincronização Sprint-Tarefa | O sistema deve manter a sincronização entre sprints e tarefas. Ao vincular uma tarefa a uma sprint, o sistema deve atualizar tanto a lista de tarefas da sprint quanto a informação de sprint na tarefa. Ao remover uma tarefa de uma sprint, o sistema deve limpar ambas as referências. | Alta |

### Sprints

| ID | Requisito Funcional | Descrição | Prioridade |
|----|---------------------|-----------|------------|
| RF21 | Criação de Sprints | O sistema deve permitir que usuários Admin criem sprints com nome, lista opcional de tarefas e capacidade da equipe (quantidade de QAs por nível: Júnior, Pleno e Sênior). A sprint é criada no status "Criada" e, se a capacidade não for informada, será considerada como zero em todos os níveis. | Alta |
| RF22 | Listagem de Sprints | O sistema deve permitir listar todas as sprints do sistema, mostrando informações básicas como nome, status e quantidade de tarefas. | Alta |
| RF23 | Visualização Individual de Sprints | O sistema deve permitir visualizar todos os detalhes de uma sprint específica, incluindo suas tarefas, capacidade da equipe, datas importantes e status atual. | Alta |
| RF24 | Edição de Sprints | O sistema deve permitir que usuários Admin editem sprints ainda não iniciadas, adicionando ou removendo tarefas. A sprint não pode ter tarefas adicionadas ou removidas após ser iniciada ou encerrada. | Alta |
| RF25 | Adição de Tarefas a Sprint | O sistema deve permitir adicionar tarefas a uma sprint que ainda não foi iniciada. Deve validar que nenhuma tarefa já esteja vinculada a outra sprint e manter a sincronização entre a sprint e as tarefas. | Alta |
| RF26 | Remoção de Tarefas de Sprint | O sistema deve permitir remover tarefas de uma sprint que ainda não foi iniciada. Ao remover, o sistema deve desvincular a tarefa da sprint, removendo a referência em ambos os lados. | Alta |
| RF27 | Início de Sprint | O sistema deve permitir que usuários Admin iniciem sprints, mudando seu status de "Criada" para "Iniciada". A sprint deve ter pelo menos uma tarefa para ser iniciada. Ao iniciar, o sistema deve registrar a data e hora de início e calcular a data de conclusão prevista baseada na capacidade da equipe e no total de horas das tarefas. | Alta |
| RF28 | Encerramento de Sprint | O sistema deve permitir que usuários Admin encerrem sprints, mudando seu status de "Iniciada" para "Encerrada". Uma sprint só pode ser encerrada se todas as suas tarefas estiverem concluídas. Caso contrário, o sistema deve informar que existem tarefas pendentes. | Alta |
| RF29 | Gestão de Capacidade de Sprint | O sistema deve permitir que usuários Admin definam e atualizem a capacidade de uma sprint (quantidade de QAs Júnior, Pleno e Sênior). A capacidade afeta o cálculo de dias úteis necessários para a sprint. Para sprints já iniciadas, alterar a capacidade deve recalcular a data de conclusão prevista tanto da sprint quanto das tarefas em andamento. | Alta |
| RF30 | Cálculo de Capacidade Diária | O sistema deve calcular a capacidade diária de uma sprint considerando que cada QA Júnior trabalha 4,8 horas por dia, cada QA Pleno trabalha 6,0 horas por dia e cada QA Sênior trabalha 7,2 horas por dia. A soma total representa as horas produtivas disponíveis por dia para a sprint. | Alta |
| RF31 | Cálculo de Dias Úteis da Sprint | O sistema deve calcular os dias úteis necessários para completar uma sprint dividindo o total de horas estimadas de todas as tarefas pela capacidade diária da equipe. O resultado deve ser apresentado com uma casa decimal. | Alta |
| RF32 | Cálculo de Data de Conclusão da Sprint | O sistema deve calcular automaticamente a data de conclusão prevista de uma sprint ao iniciá-la, somando os dias úteis necessários a partir da data de início, com horário fixado para o final do expediente (18:00). | Alta |
| RF33 | Recalculo de Data de Conclusão da Sprint | O sistema deve recalcular a data de conclusão prevista de uma sprint iniciada quando sua capacidade for alterada, usando a nova capacidade para recalcular os dias úteis necessários. | Alta |

### Dashboard

| ID | Requisito Funcional | Descrição | Prioridade |
|----|---------------------|-----------|------------|
| RF34 | Dashboard de Sprint | O sistema deve fornecer um resumo completo de uma sprint, incluindo: status atual da sprint, dias úteis estimados para conclusão, percentual de progresso real e esperado, indicador visual de status (semáforo: Verde/Amarelo/Vermelho), quantidade de tarefas por status, lista de tarefas bloqueadas e lista de tarefas que ainda não foram vinculadas a nenhuma sprint. | Alta |
| RF35 | Cálculo de Progresso Real | O sistema deve calcular o progresso real de uma sprint baseado na proporção de horas de tarefas concluídas em relação ao total de horas estimadas da sprint, apresentado como percentual com uma casa decimal. | Alta |
| RF36 | Cálculo de Progresso Esperado | O sistema deve calcular o progresso esperado de uma sprint iniciada baseado na proporção de dias úteis decorridos desde o início em relação aos dias úteis planejados para conclusão, apresentado como percentual com uma casa decimal. | Alta |
| RF37 | Semáforo de Status | O sistema deve calcular e exibir um indicador visual (semáforo) do status da sprint: Verde indica que a sprint não foi iniciada ou que o progresso está adequado sem bloqueios; Amarelo indica que o progresso está adequado mas existem tarefas bloqueadas; Vermelho indica que o progresso real está abaixo do esperado. | Alta |
| RF38 | Listagem de Tarefas Bloqueadas | O sistema deve listar todas as tarefas bloqueadas de uma sprint no dashboard, mostrando título, motivo do bloqueio, responsável pelo acompanhamento e há quantos dias úteis a tarefa está bloqueada. | Alta |
| RF39 | Listagem de Tarefas sem Sprint | O sistema deve incluir no dashboard um resumo com o total e a lista de todas as tarefas que ainda não foram vinculadas a nenhuma sprint, mostrando título, status atual e há quantos dias úteis a tarefa foi criada. | Alta |
| RF40 | Contagem de Tarefas por Status | O sistema deve contar e apresentar a quantidade de tarefas da sprint agrupadas por status (Backlog, Em Andamento, Bloqueada, Concluída). A contagem deve considerar apenas as tarefas que realmente pertencem à sprint. | Alta |

---
# Requisitos Não-Funcionais
Os requisitos não funcionais definem as características de qualidade, desempenho, segurança e usabilidade do TaskWise Service. Estes requisitos não descrevem funcionalidades específicas, mas sim como o sistema deve se comportar em termos de segurança, performance, confiabilidade, manutenibilidade e experiência do usuário.

Estes requisitos garantem que o sistema seja seguro, eficiente, fácil de usar e manter, proporcionando uma experiência adequada tanto para desenvolvedores que integram com a API quanto para usuários finais que utilizam o sistema.

### Segurança

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF01 | Autenticação por Token | O sistema deve exigir autenticação através de token de acesso para todas as operações, exceto login e cadastro de usuários. O token deve ser enviado no cabeçalho da requisição e ter validade de 12 horas. | Alta |
| RNF02 | Proteção de Senhas | O sistema deve armazenar senhas de usuários de forma criptografada, utilizando algoritmo de hash seguro. As senhas nunca devem ser retornadas em respostas da API, mesmo de forma criptografada. | Alta |
| RNF03 | Controle de Acesso por Perfil | O sistema deve implementar controle de acesso baseado em perfis de usuário, garantindo que apenas usuários Admin possam acessar funcionalidades administrativas. Tentativas de acesso não autorizado devem retornar mensagem clara de proibição. | Alta |
| RNF04 | Validação de Token | O sistema deve validar a autenticidade e validade do token em cada requisição. Tokens inválidos, expirados ou ausentes devem resultar em resposta de não autorizado, impedindo acesso não autenticado. | Alta |

### Performance

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF05 | Paginação de Resultados | O sistema deve implementar paginação em listagens para evitar sobrecarga. A paginação padrão deve ser de 20 itens por página, com limite máximo de 100 itens por página. As respostas devem incluir informações sobre total de itens e número de páginas disponíveis. | Média |
| RNF06 | Limite de Tamanho de Página | O sistema deve limitar o número máximo de itens retornados por página para evitar sobrecarga de memória e tempo de resposta. Requisições que excedam o limite devem ser ajustadas automaticamente para o valor máximo permitido. | Média |

### Usabilidade

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF07 | Formatação de Datas e Horas | O sistema deve formatar automaticamente todas as datas e horas nas respostas da API de acordo com o fuso horário do usuário. O formato padrão deve ser "DD-MM-YYYY HH:mm". O sistema deve detectar automaticamente o fuso horário através do cabeçalho da requisição ou parâmetro de consulta, com fallback para detecção baseada no idioma do navegador. | Média |
| RNF08 | Mensagens de Erro Claras | O sistema deve retornar mensagens de erro claras e descritivas, informando ao usuário o que ocorreu e, quando aplicável, qual campo está incorreto. As mensagens devem ser em português e orientar o usuário sobre como corrigir o problema. | Alta |
| RNF09 | Documentação da API | O sistema deve fornecer documentação completa e interativa da API através de interface Swagger, permitindo que desenvolvedores visualizem todos os endpoints disponíveis, seus parâmetros, formatos de requisição e resposta, além de testar as funcionalidades diretamente na interface. | Média |
| RNF10 | Formato Padronizado de Erros | O sistema deve retornar erros em formato padronizado, sempre como um array de objetos contendo código do erro, campo relacionado (quando aplicável) e mensagem descritiva. Isso facilita o tratamento de erros pelos sistemas clientes. | Alta |

### Confiabilidade

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF11 | Tratamento de Erros | O sistema deve tratar adequadamente todos os erros, garantindo que nenhuma informação sensível seja exposta em mensagens de erro. Erros internos não devem expor detalhes técnicos ao usuário final, mas devem ser registrados para análise. | Alta |
| RNF12 | Validação de Dados de Entrada | O sistema deve validar todos os dados de entrada antes de processá-los, garantindo que valores obrigatórios estejam presentes, tipos de dados estejam corretos e regras de negócio sejam respeitadas. Validações devem ocorrer antes de qualquer processamento. | Alta |
| RNF13 | Rastreabilidade de Requisições | O sistema deve incluir um identificador único em todas as respostas, permitindo rastrear requisições específicas para fins de depuração e suporte. O identificador deve ser retornado no cabeçalho da resposta e pode ser fornecido pelo cliente ou gerado automaticamente pelo sistema. | Baixa |
| RNF14 | Consistência de Dados | O sistema deve garantir a consistência dos dados, especialmente em operações que envolvem múltiplas entidades relacionadas (como sprints e tarefas). Alterações devem ser atômicas ou garantir sincronização adequada entre entidades relacionadas. | Alta |

### Manutenibilidade

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF15 | Estrutura Modular | O sistema deve ser organizado em módulos bem definidos, separando responsabilidades entre camadas de rotas, controladores, serviços e repositórios. Isso facilita manutenção, testes e evolução do sistema. | Média |
| RNF16 | Configuração por Variáveis de Ambiente | O sistema deve permitir configuração através de variáveis de ambiente, como porta do servidor e chave secreta para tokens, permitindo diferentes configurações para desenvolvimento, teste e produção sem alterar código. | Média |

### Portabilidade

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF17 | Compatibilidade com Node.js | O sistema deve ser compatível com Node.js versão 18 ou superior, garantindo acesso a recursos modernos da plataforma e segurança através de atualizações suportadas. | Alta |
| RNF18 | Formato de Dados Padrão | O sistema deve utilizar formatos de dados padrão da indústria (JSON para requisições e respostas, ISO 8601 para datas internas), garantindo compatibilidade com diferentes sistemas e ferramentas. | Média |

### Escalabilidade

| ID | Requisito Não-Funcional | Descrição | Prioridade |
|----|--------------------------|-----------|------------|
| RNF19 | Armazenamento em Memória | O sistema utiliza armazenamento em memória para dados, adequado para MVP e desenvolvimento. O sistema deve ser projetado de forma que a migração para banco de dados persistente seja facilitada pela separação de camadas. | Baixa |

