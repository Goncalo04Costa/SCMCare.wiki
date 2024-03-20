# Exposição do problema seguindo-se o  Levantamento e Especificação de Requisitos

### Introdução ao problema
A eficiente gestão e organização de dados são pilares essenciais para o pleno funcionamento de qualquer instituição, especialmente quando essa instituição está totalmente comprometida com o bem-estar das pessoas. 
A Unidade de Cuidados Continuados Integrados (UCCI) de Santo António, com os seus nove anos de existência, ainda carece de um sistema consolidado para o armazenamento de informações. Atualmente, dados importantes são dispersos, com alguns registados em suportes de papel e outros confiados às plataformas "Teams" da Microsoft. Esta fragmentação pode gerar complicações futuras na localização eficaz de informações vitais.
É evidente a necessidade de uma mudança na abordagem atual de gestão, adotando algo mais eficaz. Esta proposta visa o desenvolvimento de um sistema exclusivo para a UCCI, destinado a centralizar todas as informações e permitir a realização de ações necessárias de forma eficiente. Procura-se criar um sistema completo e simples, acessível a todos os membros da UCCI, com o objetivo claro de reduzir falhas de comunicação e evitar a perda de informações cruciais, problemas que já impactaram a instituição no passado.

Esta iniciativa não apenas melhorará a eficácia operacional da UCCI, mas também fortalecerá a qualidade do atendimento prestado aos pacientes, garantindo uma gestão de dados mais segura, organizada e acessível.


###  Requisitos Funcionais


| Cargo             | Tarefa                                               |
|-------------------|------------------------------------------------------|
| Administrativo    | Fazer inserção, remoção e alteração de dados dos utentes |
| Administrativo    | Aceder às fichas dos utentes                         |
| Enfermeiro        | Registar quantidade de medicamentos em posse         |
| Diretora          | Fazer pedidos de medicamentos                         |
| Enfermeiro/Médico/Fisioterapeuta/Terapeutas/Animadora | Registar a avaliação do utente            |
| Médico            | Fazer alterações à medicação dos utentes              |
| Diretora          | Fazer pedidos de materiais necessários                |
| Diretora          | Receber notificação quando um medicamento atingir limite mínimo |
| Auxiliar          | Registar limpeza dos quartos, identificando o tipo de limpeza, ID do quarto e horário de limpeza |
| Administrativo    | Verificar se a mensalidade do utente está paga       |
| Diretora          | Receber notificação quando a quantidade de materiais atingir limite mínimo |
| Funcionário       | Ter acesso ao meu horário                             |
| Administrativo    | Nomear um auxiliar disponível para acompanhamento de consulta se necessário |
| Fisioterapeuta    | Agendar sessões de fisioterapia para os utentes       |
| Diretora          | Notificar Funcionários                                |
| Monitora          | Receber notificação quando um equipamento avaria      |
| Cuidador          | Responder ao pedido de acompanhamento de consulta    |
| Funcionário       | Fazer Pedido de Férias                                |
| Engenheiro        | Marcar uma hora para a realização do equipamento avariado |
| Funcionário       | Relatar necessidade de material                       |
| Administrativo    | Registar entrada de medicamentos com a supervisão de enfermeiro coordenadora |
| Enfermeiro        | Registar utilização de medicamentos                   |
| Funcionário       | Fazer Pedido de Refeição                              |
| Monitora          | Fazer atualização stock materiais de 15 em 15 dias   |
| Administrativo    | Obter a resposta por parte do familiar responsável quanto ao acompanhamento da consulta |
| Administrativo    | Imprimir as fichas dos utentes                        |
| Enfermeiro/Administrativo | Aceder os horários de todos os funcionários    |
| Funcionário       | Ter acesso aos horários dos restantes funcionários da minha categoria |
| Administrativo    | Abrir Mensalidade                                     |
| Funcionário       | Reportar uma avaria                                   |




### Requisitos não funcionais

| Categoria            | Subcategoria                   | Explicação  |
|----------------------|--------------------------------|-------------|
| Segurança            | Controlo de Acesso              | Implementar um sistema rigoroso de controlo de acesso, garantindo que apenas utilizadores autorizados tenham permissão para visualizar ou manipular informações sensíveis. |
| Segurança            | Monitoramento de Tempo Real     | Estabelecer um sistema de monitoramento em tempo real para detectar e responder a atividades suspeitas ou violações de segurança. |
| Desempenho e Performance | Tempo de resposta              | O sistema deve ser capaz de lidar com um número específico de transações simultâneas e operações comuns, garantindo um tempo de resposta aceitável (menos de 5 segundos) mesmo durante períodos de pico de uso. O tempo de carregamento das páginas e a resposta a solicitações do utilizador devem ser otimizados para proporcionar uma experiência fluida. |
| Compatibilidade       | Compatibilidade de Plataformas  | O sistema deve ser projetado para ser executado em diferentes plataformas, como Windows, MacOS e Linux, garantindo flexibilidade e acessibilidade para os utilizadores. |
| Disponibilidade       | Reação da Inatividade           | O sistema deve perder a conexão quando o utilizador não faz qualquer ação durante um intervalo de 10 minutos. |
| Segurança de Dados     |                             |O sistema deve estar em conformidade com regulamentações locais e nacionais de privacidade e segurança de dados, como a Lei Geral de Proteção de Dados (LGPD). |
| Auditabilidade        |                              | O sistema deve manter registos detalhados de atividades, permitindo auditorias para garantir a conformidade e rastrear alterações críticas nos dados. |
| Manutenção            |                              | O código do sistema deve ser bem documentado, facilitando a manutenção por parte da equipa de desenvolvimento ou futuros desenvolvedores. Atualizações e manutenções do sistema devem ser realizadas com o mínimo impacto nas operações cotidianas. |
| Cultura Organizacional | Treino e Sensibilização        | Oferecer treinos sobre práticas seguras de manuseamento de dados e informações sensíveis, com conscientização sobre ameaças cibernéticas e a importância de senhas seguras. |
| Cultura Organizacional | Responsabilidade Compartilhada | Estabelecer a compreensão de que a segurança da informação é responsabilidade de todos na instituição, desde os níveis mais altos da administração até aos membros da equipa base. |
| Escalabilidade        |                              | O sistema deve ser capaz de se adaptar conforme o crescimento da instituição, suportando um aumento no número de utilizadores e volumes de dados sem comprometer o desempenho. |
| Confiabilidade        |                              | Deve ser implementado um sistema de backup regular para garantir a recuperação de dados em caso de falhas no sistema ou perda de dados. O sistema deve ser capaz de se recuperar automaticamente de falhas, minimizando o impacto nas operações diárias. |
| Usabilidade           |                              | A interface do utilizador deve ser intuitiva e amigável, com o objetivo de minimizar o tempo de treino para novos utilizadores. O sistema deve ser acessível, considerando diferentes necessidades, como interfaces adaptáveis para utilizadores com deficiências visuais ou motoras. |


### Regras de Negócio
| Regra | Descrição |
|-------|-----------|
| RN.01 | Cada funcionário deverá ter a sua conta criada para poder aceder ao sistema. |
| RN.02 | Para poder aceder às suas funcionalidades, deve iniciar a sessão na sua respectiva conta. |
| RN.03 | O sistema deve deixar um histórico com todas as ações realizadas. |
| RN.04 | O pagamento da mensalidade deve ser realizado até no máximo dia 10 do mês seguinte à respectiva mensalidade. |
| RN.05 | A reserva da senha de refeição deve ser feita no máximo até as 10h do dia da senha que se quer reservar. |
| RN.06 | O sistema deve funcionar em navegador "Google Chrome". |
| RN.07 | O sistema deve apenas permitir que o responsável responda ao pedido de acompanhamento de consulta até 24h depois de ele ter sido efetuado. |
| RN.08 | Os funcionários só podem fazer o cancelamento da sua senha de refeição até ao dia da mesma às 10h. |


### Processos de Negócio

#### 1º) Pedido de Material
O processo de pedido de material inicia-se quando um funcionário identifica a necessidade de novos materiais ou por um alerta de stock baixo emitido à diretora. Neste processo, a diretora pode ver no sistema uma lista de materiais ordenados pelo stock (menor stock em cima), e encomendar a partir dessa mesma lista novos materiais. Para fazer a encomenda basta carregar na opção de encomendar no material pretendido, onde confirma a quantidade que deseja encomendar.
Esse pedido é recebido pela responsável do armazém onde verifica a quantidade existente do mesmo e se é suficiente para a conclusão do pedido.
No caso de não houver materiais suficientes, a responsável do armazém envia os materiais existentes e regista no sistema a quantidade enviada. Mais tarde, quando tiver disponível, envia os restantes e o inventário é atualizado em conformidade.
O processo só é concluído quando a quantidade total de materiais pedidos é enviada.


#### 2º) Agendamento de Consultas
O processo de negócio de agendamento de consultas inicia-se ao receber uma carta a notificar a marcação de uma consulta, o administrativo responsável faz o registo da marcação no sistema de acordo com os dados recebidos. É enviada uma notificação ao acompanhante responsável, ao qual este necessita de confirmar a sua disponibilidade. Caso não responda dentro do prazo definido e não haja confirmação do acompanhante, tenta-se a alteração da data da consulta. 
Caso os procedimentos anteriores não tenham sucesso, é nomeado um funcionário para o acompanhamento.
Depois da confirmação do acompanhamento, o processo termina.


#### 3º) Reparação de equipamentos
O processo de negócio de reparação de equipamentos inicia-se quando ocorre uma avaria em um equipamento. A monitora é notificada imediatamente, onde esta verifica se o mesmo está avariado, e se for o caso, faz um pedido de reparação.
O engenheiro recebe o pedido, analisa a sua gravidade e agenda uma data para a reparação. 
No dia, o engenheiro realiza a reparação do equipamento e quando terminada, informa a monitora da conclusão da mesma. Esta, de seguida, verifica se o equipamento está reparado com sucesso e termina o processo. 
No caso do equipamento não estar ainda totalmente reparado, é efetuado novamente um pedido de reparação ao engenheiro. 
Dessa forma, o processo abrange desde a notificação inicial da avaria até à conclusão bem-sucedida da reparação.
