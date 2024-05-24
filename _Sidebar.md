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












