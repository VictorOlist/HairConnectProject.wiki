# Diagrama UML - Caso de Uso

# Casos de uso detalhados


| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | Este caso de uso descreve o processo pelo qual um cliente autenticado pode agendar um serviço com um barbeiro através do aplicativo. |
| Pré-Condições  | O cliente está autenticado no aplicativo. |
| Pós Condições de Sucesso | O agendamento é registrado no sistema e o cliente recebe uma confirmação. |
| Pós Condição de Falha  | Se o caso de uso falhar, o agendamento não é registrado no sistema e o cliente não recebe uma confirmação. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O cliente seleciona a opção para agendar um serviço |
| Casos Incluídos  | N/A |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O cliente seleciona a opção para agendar um serviço |
| 2 | O sistema exibe uma lista de barbeiros disponíveis |
| 3 | O cliente escolhe o barbeiro. |
| 4 | O sistema exibe os serviços oferecidos pelo barbeiro selecionado. |
| 5 | O cliente escolhe o serviço desejado. |
| 6 | O sistema exibe os horários disponíveis para o serviço selecionado. |
| 7 | O cliente escolhe o horário. |
| 8 | O cliente confirma o agendamento |
| 9 | O sistema registra o agendamento e envia uma confirmação para o cliente. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | O Sistema verifica a disponibilidade dos barbeiros. |
| 6.2 | O Sistema identifica que os barbeiros estão indisponíveis para o horário selecionado. |
| 6.3 | O Sistema exibe uma mensagem informando ao cliente que os barbeiros não estão disponíveis para o horário selecionado e sugere que o cliente escolha outro horário ou tente novamente mais tarde. |
| 6.4 | O Cliente pode optar por selecionar outro horário disponível ou sair do processo de agendamento |

### Caso 2

| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | O caso de uso UC002 descreve o processo pelo qual um usuário do sistema Hair Connect pode avaliar o serviço de uma barbearia após a conclusão de um agendamento. Esse processo inclui a atribuição de uma nota, a redação de comentários e a submissão dessa avaliação, que ficará visível para outros usuários do sistema.|
| Pré-Condições  | O usuário deve estar autenticado no sistema Hair Connect. O usuário deve ter um agendamento concluído na barbearia que deseja avaliar. A barbearia deve estar registrada no sistema Hair Connect. |
| Pós Condições de Sucesso | A avaliação é armazenada com sucesso no banco de dados. A média de avaliações da barbearia é atualizada. A nova avaliação é visível no perfil da barbearia para outros usuários. |
| Pós Condição de Falha  | Se a avaliação não for armazenada devido a um erro no sistema, o usuário é notificado e a avaliação não é registrada. A média de avaliações da barbearia não é atualizada. Nenhuma nova avaliação é visível no perfil da barbearia. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O usuário acessa a seção de avaliações no sistema Hair Connect |
| Casos Incluídos  | US007: Suporte ao Cliente |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O usuário acessa a seção de avaliações no sistema Hair Connect |
| 2 | O sistema verifica se o usuário está autenticado. |
| 3 | O usuário seleciona a barbearia que deseja avaliar a partir da lista de agendamentos concluídos |
| 4 | O usuário atribui uma nota ao serviço (em uma escala de 1 a 5 estrelas). |
| 5 | O usuário escreve um comentário sobre o serviço prestado |
| 6 | O usuário submete a avaliação.|
| 7 | O sistema armazena a avaliação no banco de dados. |
| 8 | O sistema atualiza a média de avaliações da barbearia com a nova nota. |
| 9 | A avaliação é visível para outros usuários no perfil da barbearia. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | O Sistema verifica a disponibilidade dos barbeiros. |
| 6.2 | O Sistema identifica que os barbeiros estão indisponíveis para o horário selecionado. |
| 6.3 | O Sistema exibe uma mensagem informando ao cliente que os barbeiros não estão disponíveis para o horário selecionado e sugere que o cliente escolha outro horário ou tente novamente mais tarde. |
| 6.4 | O Cliente pode optar por selecionar outro horário disponível ou sair do processo de agendamento |

### Caso 3

| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | O caso de uso UC002 descreve o processo pelo qual um usuário do sistema Hair Connect pode avaliar o serviço de uma barbearia após a conclusão de um agendamento. Esse processo inclui a atribuição de uma nota, a redação de comentários e a submissão dessa avaliação, que ficará visível para outros usuários do sistema.|
| Pré-Condições  | O usuário deve estar autenticado no sistema Hair Connect. O usuário deve ter um agendamento concluído na barbearia que deseja avaliar. A barbearia deve estar registrada no sistema Hair Connect. |
| Pós Condições de Sucesso | A avaliação é armazenada com sucesso no banco de dados. A média de avaliações da barbearia é atualizada. A nova avaliação é visível no perfil da barbearia para outros usuários. |
| Pós Condição de Falha  | Se a avaliação não for armazenada devido a um erro no sistema, o usuário é notificado e a avaliação não é registrada. A média de avaliações da barbearia não é atualizada. Nenhuma nova avaliação é visível no perfil da barbearia. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O usuário acessa a seção de avaliações no sistema Hair Connect |
| Casos Incluídos  | US007: Suporte ao Cliente |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O usuário acessa a seção de avaliações no sistema Hair Connect |
| 2 | O sistema verifica se o usuário está autenticado. |
| 3 | O usuário seleciona a barbearia que deseja avaliar a partir da lista de agendamentos concluídos |
| 4 | O usuário atribui uma nota ao serviço (em uma escala de 1 a 5 estrelas). |
| 5 | O usuário escreve um comentário sobre o serviço prestado |
| 6 | O usuário submete a avaliação.|
| 7 | O sistema armazena a avaliação no banco de dados. |
| 8 | O sistema atualiza a média de avaliações da barbearia com a nova nota. |
| 9 | A avaliação é visível para outros usuários no perfil da barbearia. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | O Sistema verifica a disponibilidade dos barbeiros. |
| 6.2 | O Sistema identifica que os barbeiros estão indisponíveis para o horário selecionado. |
| 6.3 | O Sistema exibe uma mensagem informando ao cliente que os barbeiros não estão disponíveis para o horário selecionado e sugere que o cliente escolha outro horário ou tente novamente mais tarde. |
| 6.4 | O Cliente pode optar por selecionar outro horário disponível ou sair do processo de agendamento |

### Caso 4
| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | O caso de uso UC002 descreve o processo pelo qual um usuário do sistema Hair Connect pode avaliar o serviço de uma barbearia após a conclusão de um agendamento. Esse processo inclui a atribuição de uma nota, a redação de comentários e a submissão dessa avaliação, que ficará visível para outros usuários do sistema.|
| Pré-Condições  | O usuário deve estar autenticado no sistema Hair Connect. O usuário deve ter um agendamento concluído na barbearia que deseja avaliar. A barbearia deve estar registrada no sistema Hair Connect. |
| Pós Condições de Sucesso | A avaliação é armazenada com sucesso no banco de dados. A média de avaliações da barbearia é atualizada. A nova avaliação é visível no perfil da barbearia para outros usuários. |
| Pós Condição de Falha  | Se a avaliação não for armazenada devido a um erro no sistema, o usuário é notificado e a avaliação não é registrada. A média de avaliações da barbearia não é atualizada. Nenhuma nova avaliação é visível no perfil da barbearia. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O usuário acessa a seção de avaliações no sistema Hair Connect |
| Casos Incluídos  | US007: Suporte ao Cliente |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O usuário acessa a seção de avaliações no sistema Hair Connect |
| 2 | O sistema verifica se o usuário está autenticado. |
| 3 | O usuário seleciona a barbearia que deseja avaliar a partir da lista de agendamentos concluídos |
| 4 | O usuário atribui uma nota ao serviço (em uma escala de 1 a 5 estrelas). |
| 5 | O usuário escreve um comentário sobre o serviço prestado |
| 6 | O usuário submete a avaliação.|
| 7 | O sistema armazena a avaliação no banco de dados. |
| 8 | O sistema atualiza a média de avaliações da barbearia com a nova nota. |
| 9 | A avaliação é visível para outros usuários no perfil da barbearia. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | O Sistema verifica a disponibilidade dos barbeiros. |
| 6.2 | O Sistema identifica que os barbeiros estão indisponíveis para o horário selecionado. |
| 6.3 | O Sistema exibe uma mensagem informando ao cliente que os barbeiros não estão disponíveis para o horário selecionado e sugere que o cliente escolha outro horário ou tente novamente mais tarde. |
| 6.4 | O Cliente pode optar por selecionar outro horário disponível ou sair do processo de agendamento |

### Caso 5

| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | O caso de uso UC002 descreve o processo pelo qual um usuário do sistema Hair Connect pode avaliar o serviço de uma barbearia após a conclusão de um agendamento. Esse processo inclui a atribuição de uma nota, a redação de comentários e a submissão dessa avaliação, que ficará visível para outros usuários do sistema.|
| Pré-Condições  | O usuário deve estar autenticado no sistema Hair Connect. O usuário deve ter um agendamento concluído na barbearia que deseja avaliar. A barbearia deve estar registrada no sistema Hair Connect. |
| Pós Condições de Sucesso | A avaliação é armazenada com sucesso no banco de dados. A média de avaliações da barbearia é atualizada. A nova avaliação é visível no perfil da barbearia para outros usuários. |
| Pós Condição de Falha  | Se a avaliação não for armazenada devido a um erro no sistema, o usuário é notificado e a avaliação não é registrada. A média de avaliações da barbearia não é atualizada. Nenhuma nova avaliação é visível no perfil da barbearia. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O usuário acessa a seção de avaliações no sistema Hair Connect |
| Casos Incluídos  | US007: Suporte ao Cliente |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O usuário acessa a seção de avaliações no sistema Hair Connect |
| 2 | O sistema verifica se o usuário está autenticado. |
| 3 | O usuário seleciona a barbearia que deseja avaliar a partir da lista de agendamentos concluídos |
| 4 | O usuário atribui uma nota ao serviço (em uma escala de 1 a 5 estrelas). |
| 5 | O usuário escreve um comentário sobre o serviço prestado |
| 6 | O usuário submete a avaliação.|
| 7 | O sistema armazena a avaliação no banco de dados. |
| 8 | O sistema atualiza a média de avaliações da barbearia com a nova nota. |
| 9 | A avaliação é visível para outros usuários no perfil da barbearia. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | O Sistema verifica a disponibilidade dos barbeiros. |
| 6.2 | O Sistema identifica que os barbeiros estão indisponíveis para o horário selecionado. |
| 6.3 | O Sistema exibe uma mensagem informando ao cliente que os barbeiros não estão disponíveis para o horário selecionado e sugere que o cliente escolha outro horário ou tente novamente mais tarde. |
| 6.4 | O Cliente pode optar por selecionar outro horário disponível ou sair do processo de agendamento |

### Caso 6

| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | O caso de uso UC002 descreve o processo pelo qual um usuário do sistema Hair Connect pode avaliar o serviço de uma barbearia após a conclusão de um agendamento. Esse processo inclui a atribuição de uma nota, a redação de comentários e a submissão dessa avaliação, que ficará visível para outros usuários do sistema.|
| Pré-Condições  | O usuário deve estar autenticado no sistema Hair Connect. O usuário deve ter um agendamento concluído na barbearia que deseja avaliar. A barbearia deve estar registrada no sistema Hair Connect. |
| Pós Condições de Sucesso | A avaliação é armazenada com sucesso no banco de dados. A média de avaliações da barbearia é atualizada. A nova avaliação é visível no perfil da barbearia para outros usuários. |
| Pós Condição de Falha  | Se a avaliação não for armazenada devido a um erro no sistema, o usuário é notificado e a avaliação não é registrada. A média de avaliações da barbearia não é atualizada. Nenhuma nova avaliação é visível no perfil da barbearia. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O usuário acessa a seção de avaliações no sistema Hair Connect |
| Casos Incluídos  | US007: Suporte ao Cliente |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O usuário acessa a seção de avaliações no sistema Hair Connect |
| 2 | O sistema verifica se o usuário está autenticado. |
| 3 | O usuário seleciona a barbearia que deseja avaliar a partir da lista de agendamentos concluídos |
| 4 | O usuário atribui uma nota ao serviço (em uma escala de 1 a 5 estrelas). |
| 5 | O usuário escreve um comentário sobre o serviço prestado |
| 6 | O usuário submete a avaliação.|
| 7 | O sistema armazena a avaliação no banco de dados. |
| 8 | O sistema atualiza a média de avaliações da barbearia com a nova nota. |
| 9 | A avaliação é visível para outros usuários no perfil da barbearia. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | O Sistema verifica a disponibilidade dos barbeiros. |
| 6.2 | O Sistema identifica que os barbeiros estão indisponíveis para o horário selecionado. |
| 6.3 | O Sistema exibe uma mensagem informando ao cliente que os barbeiros não estão disponíveis para o horário selecionado e sugere que o cliente escolha outro horário ou tente novamente mais tarde. |
| 6.4 | O Cliente pode optar por selecionar outro horário disponível ou sair do processo de agendamento |








