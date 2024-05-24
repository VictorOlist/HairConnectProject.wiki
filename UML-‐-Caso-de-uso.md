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
| Descrição Detalhada  | O usuário deve estar autenticado no aplicativo. O usuário deve ter concluído um agendamento em uma barbearia registrada no aplicativo.|
| Pré-Condições  | N/A |
| Pós Condições de Sucesso | A avaliação é armazenada com sucesso no banco de dados. A média das avaliações da barbearia é atualizada. A nova avaliação é visível no perfil do barbeiro para outros usuários. |
| Pós Condição de Falha  | Se a avaliação não for armazenada devido a um erro no sistema, o usuário é notificado e a avaliação não é registrada. A média das avaliações da barbearia não é atualizada. Nenhuma nova avaliação é visível no perfil da barbearia. |
| Atores Principais | Barbeiro |
| Atores Secundários  | Usuário |
| Gatilho  | O usuário acessa a seção de avaliações no aplicativo. |
| Casos Incluídos  | US007: Suporte ao Cliente |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | O usuário acessa a seção de cadastro de barbeiro no aplicativo. |
| 2 | O usuário preenche as informações básicas do barbeiro, como nome e informações de contato. |
| 3 | O usuário fornece detalhes adicionais, como horário de funcionamento e serviços oferecidos pelo barbeiro.|
| 4 | O usuário seleciona as categorias ou especialidades do barbeiro, como cortes de cabelo, barba, tratamentos capilares, entre outros.|
| 5 | O usuário pode adicionar uma descrição sobre o barbeiro, destacando sua história, equipe, ou qualquer informação relevante.|
| 6 | O usuário define a política de agendamento, incluindo se é necessário agendar previamente, o método de agendamento (online, telefone, presencial, etc.) e políticas de cancelamento.|
| 7 | O usuário pode configurar os preços dos serviços oferecidos, se aplicável.|
| 8 | O usuário revisa todas as informações fornecidas para garantir que estejam corretas.|
| 9 | O usuário confirma o cadastro do barbeiro no aplicativo.|

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 2.1 | Se o usuário tentar cadastrar um barbeiro com um nome que já está em uso, o sistema exibe uma mensagem de erro e solicita que um nome diferente seja escolhido. |
| 2.2 | Se o usuário deixar campos obrigatórios em branco, o sistema destaca esses campos e solicita que sejam preenchidos antes de prosseguir com o cadastro.|
| 2.3 | Se o usuário carregar uma foto com tamanho ou formato inadequado, o sistema exibe uma mensagem de erro e solicita que o usuário carregue uma imagem válida.|
| 2.4 | Se o usuário desistir do cadastro, o sistema exibe uma mensagem de confirmação e retorna à página inicial do aplicativo. |

### Caso 4
| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | Este caso de uso descreve como o barbeiro gerencia sua agenda de compromissos através do aplicativo. Inclui funcionalidades de visualização de compromissos, adição de novos compromissos, edição e cancelamentos existentes, além de enviar notificações automáticas aos clientes.|
| Pré-Condições  | O barbeiro deve estar autenticado no sistema.
O sistema deve ter um calendário configurado com os horários de funcionamento do barbeiro.
Clientes devem estar registrados no sistema para receber notificações e realizar agendamentos online. |
| Pós Condições de Sucesso | O compromisso é adicionado, editado ou cancelado com sucesso na agenda do barbeiro.
O cliente recebe uma notificação sobre a alteração no compromisso (se aplicável).
A agenda do barbeiro é atualizada e refletida para visualização em tempo real. |
| Pós Condição de Falha  | O compromisso não é adicionado, editado ou cancelado devido a erros no sistema ou conflitos de horário.
O sistema exibe uma mensagem de erro apropriada e sugere ações corretivas.
Nenhuma notificação é enviada ao cliente se a operação falhar. |
| Atores Principais | Barbeiro |
| Atores Secundários  | Cliente |
| Gatilho  | O barbeiro acessa a funcionalidade de gerenciamento de agenda no aplicativo para adicionar, editar ou cancelar um compromisso.
 |
| Casos Incluídos  | -UC004.1: Visualizar Agenda
UC004.2: Adicionar Compromisso
UC004.3: Editar Compromisso
UC004.4: Cancelar Compromisso
UC004.5: Enviar Notificação de Lembrete |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | Barbeiro acessa o sistema. |
| 2 | Barbeiro navega até a seção de agenda. |
| 3 | Sistema exibe a agenda atual. |
| 4 | Barbeiro escolhe adicionar um novo compromisso. |
| 5 | Barbeiro insere os detalhes do compromisso. |
| 6 | Sistema verifica disponibilidade. |
| 7 | Sistema salva o novo compromisso. |
| 8 | Sistema envia notificação ao cliente. |
| 9 | Sistema atualiza e exibe agenda.|

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 6.1 | Se o horário escolhido estiver ocupado, o sistema mostra uma mensagem de erro e sugere horários alternativos.|
| 6.2 | O cliente pode cancelar um compromisso pelo aplicativo. O sistema atualiza a agenda do barbeiro e envia uma notificação sobre o cancelamento.|
| 6.3 | O barbeiro pode editar um compromisso existente. Após salvar as alterações, o sistema notifica o cliente sobre as novas informações.|
| 6.4 | Se o sistema falhar ao enviar uma notificação ao cliente, ele registra o erro e avisa o barbeiro para contatar o cliente manualmente. |

### Caso 5

| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | Requisito RS01  |
| Descrição Detalhada  | Este caso de uso define a questão de pagamento do serviço, seja ele relacionado ao corte de cabelo ou qualquer outro serviço contrato na agenda e realizado na barbearia.|
| Pré-Condições  | É necessário que tenha sido agendado um horário com um barbeiro e seja realizado o serviço. |
| Pós Condições de Sucesso | O pagamento é realizado e o sistema exibe a mensagem de pagamento concluído com sucesso. Assim finalizando a requisição de um serviço.|
| Pós Condição de Falha  | SO sistema exibirá uma mensagem de erro no pagamento
Será solicitado uma nova tentativa 
Caso falhe muitas vezes, o sistema recomenda o encerramento dessa solicitação de serviço.|
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | Ter sido realizado o agendamento. |
| Casos Incluídos  | Promoções |

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1 | Cliente acessa o aplicativo  |
| 2 | O cliente pede a solicitação de um serviço  |
| 3 | O cliente seleciona o seu barbeiro |
| 4 | O cliente seleciona o seu serviço  |
| 5 | O cliente seleciona a opção de pagar o serviço |
| 6 | O serviço é pago|

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 5.1 | Pagamento não realizado |
| 5.2 | Exibir mensagem de erro |
| 5.3 | Solicitar uma nova alternativa  |
| 5.4 | Caso não seja pago, cancela o agendamento |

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

## Caso 7

| CAMPO  | DESCRIÇÃO |
| ------------- | ------------- |
| Requisitos Relacionados  | RF1: O sistema deve permitir que o cliente visualize uma lista de barbeiros e cabeleireiros.
RF2: O sistema deve exibir a localização dos profissionais no mapa.
RF3: O sistema deve permitir que o cliente visualize um portfólio de trabalhos realizados.
RF4: O sistema deve permitir que o cliente agende, cancele e altere horários.
RF5: O sistema deve enviar confirmações e notificações de agendamentos.
RF6: O sistema deve oferecer suporte ao cliente via chat, telefone e e-mail.  |
| Descrição Detalhada  | Este caso de uso descreve como um cliente pode utilizar o sistema de suporte ao cliente de uma empresa para agendar horários com barbeiros e cabeleireiros, obter informações sobre a localização dos profissionais e visualizar um pequeno portfólio dos trabalhos realizados.|
| Pré-Condições  | OO cliente deve ter acesso à internet; O cliente deve possuir um dispositivo (computador, tablet ou smartphone) com um navegador web ou aplicativo móvel da empresa instalado; O barbeiro ou cabeleireiro deve estar cadastrado no sistema da empresa com suas informações atualizadas. |
| Pós Condições de Sucesso | O cliente terá um horário agendado com o barbeiro ou cabeleireiro escolhido; O cliente saberá a localização exata do profissional; O cliente poderá visualizar um portfólio de trabalhos anteriores do barbeiro ou cabeleireiro.|
| Pós Condição de Falha  | O cliente não conseguirá concluir o agendamento; O cliente receberá uma mensagem de erro explicando o motivo da falha; O cliente será orientado a tentar novamente mais tarde ou a contatar o suporte ao cliente para assistência. |
| Atores Principais | Cliente |
| Atores Secundários  | Barbeiro |
| Gatilho  | O caso de uso é iniciado quando o cliente decide agendar um serviço com um barbeiro ou cabeleireiro utilizando o sistema de suporte ao cliente da empresa. Isso pode ser motivado por diversas situações, como a necessidade de um corte de cabelo, barba ou qualquer outro serviço oferecido pelos profissionais cadastrados na plataforma. |
| Casos Incluídos  | UC001 : Agendamento de Serviço
UC002 : Avaliação do Serviço
UC003 :Cadastro de Barbeiro
UC004 : Gerenciamento de Agenda
UC005 :Pagamento de Serviço
UC006 :Promoções e Descontos
UC007 :Suporte ao Cliente|

## Fluxo Principal: O local para descrever cada um dos passos importantes na execução normal de um caso de uso

| PASSO  | AÇÃO |
| ------------- | ------------- |
| 1.Acesso ao Sistema | 1.1 - O cliente acessa o sistema de suporte ao cliente através do website ou aplicativo móvel da empresa. |
| 2.Seleção do Serviço | 2.1 - O cliente navega até a seção de barbeiros e cabeleireiros.
2.2- O cliente seleciona o tipo de serviço desejado (ex.: corte de cabelo, barba, coloração).|
| 3.Visualização de Profissionais | 3.1 - O sistema apresenta uma lista de barbeiros e cabeleireiros disponíveis.
3.2- Cada profissional listado inclui informações básicas, localização e uma amostra do portfólio.|
| 4.Escolha do Profissional | 4.1 - O cliente seleciona um barbeiro ou cabeleireiro específico para visualizar detalhes completos, incluindo o portfólio completo e avaliações de outros clientes. |
| 5.Agendamento | 5.1 - O cliente escolhe uma data e hora disponíveis para o agendamento.
5.2 - O cliente confirma o agendamento fornecendo informações adicionais necessárias (ex.: nome, contato).|
| 6.Confirmação e Localização | 6.1 - O sistema confirma o agendamento e envia uma notificação por e-mail ou mensagem.
6.2 - O sistema fornece a localização exata do barbeiro ou cabeleireiro, incluindo um mapa com direções.|
| 7.Suporte ao Cliente | 7.1 - Se necessário, o cliente pode contatar o suporte ao cliente da empresa para assistência adicional via chat, telefone ou e-mail. |

## Fluxo Alternativo: Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal.

| PASSO  | AÇÃO |
| ------------- | ------------- |
| FA1.Cliente Deseja Cancelar/Alterar Agendamento | FA1.1 - O cliente acessa a seção de "Meus Agendamentos".
FA1.2 - O cliente seleciona o agendamento que deseja cancelar ou alterar.
FA1.3 - O sistema permite o cancelamento ou alteração, confirmando a nova data e hora, se aplicável.|
| FA2.Profissional Indisponível | FA2.1 - Se o barbeiro ou cabeleireiro selecionado não estiver disponível na data escolhida, o sistema sugere alternativas.
FA2.2 - O cliente pode escolher outro horário ou outro profissional.. |

