# Estórias de Usuário
|| Estórias de Usuário |Prioridade|
|----|:----:|:----:|
|US001| Como Cliente, quero um relatório mensal de vendas realizadas, para verificar minhas vendas mensais.|Must|
|US002| Como Cliente, quero um bloqueio de agenda para a minha escolha, para não gerar agendamentos em horários que não atendemos.|Should|
|US003| Como Cliente, não quero que mostre a localização exata da loja, para ter mais privacidade.|Won't|
|US004| Como Cliente, quero um modo para personalizar ícones, e catálogo, para mostrar meus serviços ao cliente.|Could|
|US005| Como Usuário gostaria que o sistema deve sincronizasse os agendamentos em tempo real, de forma que as informações estejam sempre atualizadas tanto para o cliente quanto para a empresa prestadora do serviço.|Must|
|US006| Como Cliente, quero que o aplicativo sempre notifique o usuário que marcou horário com antecedência para não gerar atrasos nos atendimentos.|Should|
|US007| Como Cliente, não quero que mostre nenhuma informação pessoal minha para minha própria privacidade.|Won't|
|US008| Como Cliente, quero que tenha um portfólio dos meus trabalhos no aplicativo para facilitar ideias de cortes de cabelo.|Could|
|US009| Como CEO, quero uma taxa de 5% de comissão por agendamento, para obter lucro e investir no software.|Must|
|US010| Como Cliente, quero sugestões de Barbearias perto de minha localização, para facilitar minha locomoção.|Should|
|US011| Como CEO, quero que seja obrigatório a comprovação de documentos do Cliente e Barbearia, para melhor segurança de ambos.|Must|
|US012| Como Cliente, quero um clube de fidelidade, para fazer o cabelo/barba com mais frequência e mais barato.|Could|
|US013| Como Cliente, Quero Ter Acesso a Revistas e Entretenimento Durante Minha Espera na Barbearia, Para Passar o Tempo de Forma Agradável.|Won't|
|US014| Como Cliente, Quero Ter Acesso a um Calendário Online Com os Horários Disponíveis dos Barbeiros.|Should|
|US015| Como Cliente, Quero Poder Visualizar os Serviços Oferecidos e Seus Preços Antes de Agendar um Horário.| Must|
|US016| Como Cliente, Quero Poder Avaliar e Deixar Feedback Sobre Minha Experiência na Barbearia.| Must|
|US017| Como Cliente, quero receber notificações por e-mail ou mensagem de texto para confirmar meus agendamentos de corte de cabelo.| Must|
|US018| Como Cliente, desejo visualizar a disponibilidade dos cabeleireiros em tempo real para poder escolher o horário mais conveniente para meu corte de cabelo.|Should|
|US019| Como Cliente, quero ter a opção de cancelar meu agendamento de corte de cabelo caso surja algum imprevisto.| Must|
|US020| Como Barbeiro, desejo ter acesso ao histórico de cortes e preferências de cada cliente para oferecer um serviço mais personalizado.|Should|
|US021| Como um cliente da barbearia, eu quero poder encontrar facilmente barbeiros disponíveis e próximos a mim para agendar cortes de cabelo, de forma rápida e conveniente| Must|
|US022| Como um profissional de barbearia, eu quero poder cadastrar meu perfil na Plataforma, incluindo uma biografia, galeria de fotos dos meus trabalhos anteriores e uma avaliação de 0 a 5 estrelas, para atrair mais clientes e impulsionar meu negócio.| Should|
|US023| Como um proprietário de barbearia, eu quero ter acesso a um sistema de gestão completo na plataforma, incluindo funcionalidades como agendamento de serviços, controle de estoque, relatórios financeiros e ferramentas de marketing, para impulsionar o faturamento e a fidelização de clientes no meu estabelecimento.|Could|
|US024| Como cliente eu quero ser notificado de possíveis promoções e alterações de preço na plataforma quando ocorreram, o mais rápido possível|Should|
|US025| Como Barbeiro, gostaria de gerar postagens das atividades da barbearia em caso de promoções ou de reformas|Must|
|US026| Como Barbeiro, gostaria de ver o perfil do meu cliente para saber quais outras barbearias ele já visitou|Won't|
|US027| Como Barbeiro, gostaria de um relatório de avalições semanalmente dos meus clientes, do que acharam dos cortes e do atendimento|Must|
|US028| Como Barbeiro, gostaria de um painel que mostrasse meu desempenho durante a semana em forma de gráfico |Should|

# Requisitos Funcionais

||Requisito Funcional 1|Estória|
|:----|:----:|----:|
|Função|Geração de Relatório Mensal de Vendas.|US001|
|Descrição|Esta função deve permitir ao usuário gerar um relatório mensal das vendas realizadas, incluindo detalhes como total de vendas e a receita total mensal.||
|Entradas|Mês e ano para o relatório.||
|Origem|O usuário do aplicativo de vendas.||
|Saidas|Relatório mensal das vendas.||
|Destino|Tela do usuário.||
|Ação|[1]O usuário deve inserir o mês, [2]Ano para o qual deseja o relatório, [3]O sistema gera e exibe o relatório, [4]O sistema permite o salvamento do Arquivo, [5]O processo está concluído.||
|Pré-Condição|O usuário deve estar aprovado no sistema. Deve haver dados de vendas disponíveis para o mês e ano especificados.||
|Pós-Condição|o Relatório de vendas para o mês e ano é gerado e exibido para o usuário.||
|Efeitos colaterais|Nenhum||

||Requisito Funcional 2|Estória|
|:----|:----:|----:|
|Função|Atualizar agendamentos no aplicativo da barbearia.|US005|
|Descrição|Esta função permite que o sistema atualize automaticamente os agendamentos dos clientes quando novos horários são agendados ou cancelados.||
|Entradas|Novos agendamentos, cancelamentos de horários.||
|Origem|Cliente ou usuário.||
|Saidas|Atualização do calendário de agendamentos no aplicativo.||
|Destino|Aplicativo da barbearia.||
|Ação|O sistema verifica se o horário está disponível, adiciona ou remove o agendamento conforme necessário e atualiza o calendário de agendamentos.||
|Pré-Condição|O cliente deve estar autenticado no aplicativo.||
|Pós-Condição|O agendamento é atualizado no aplicativo, refletindo alterações feitas.||
|Efeitos colaterais|Nenhum, além da atualização do calendário de agendamentos.||

||Requisito Funcional 3|Estória|
|:----|:----:|----:|
|Função|Sugerir Barbearias perto da localização do Cliente.|US010|
|Descrição|Mostra as Barbearias mais perto do Cliente, junto com suas demonstrações de serviços, avaliação e comentários sobre a barbearia.||
|Entradas|Localização do Cliente||
|Origem|O aparelho eletrônico com a localização do Cliente.||
|Saidas|Sugestões de Barbearias perto da localização do Cliente.||
|Destino|Tela do Cliente.||
|Ação|O Cliente deve ativar a localização em seu aparelho ou inserir manualmente determinada localização, assim que o Cliente colocar sua localização, clicar no botão “sugestão de barbearias próximas”, assim irá aparecer todas as sugestões .||
|Pré-Condição|O Cliente deve ter sua conta cadastrada no software||
|Pós-Condição|As Barbearias próximas ficam na categoria de “Barbearias recomendadas” na conta do Cliente.||
|Efeitos colaterais|Nenhum||

||Requisito Funcional 4|Estória|
|:----|:----:|----:|
|Função|Sistema de Visualização de Serviços e Preços|US015|
|Descrição|Esta história de usuário visa permitir que os clientes visualizem os serviços oferecidos pela barbearia, juntamente com seus preços, antes de agendar um horário.
||
|Entradas|Página ou seção específica no site ou aplicativo da barbearia dedicada à visualização de serviços e preços.||
|Origem|Cliente que deseja agendar um horário na barbearia.||
|Saidas|Lista de serviços oferecidos pela barbearia, juntamente com seus respectivos preços, apresentados de forma clara e organizada.||
|Destino|Cliente que acessa o site ou aplicativo da barbearia em busca de informações sobre os serviços disponíveis e seus preços.||
|Ação|Permitir que o cliente navegue facilmente por uma lista de serviços oferecidos pela barbearia, com descrições detalhadas de cada serviço e seus preços correspondentes.
||
|Pré-Condição|O cliente acessa o site ou aplicativo da barbearia.||
|Pós-Condição|O cliente obtém informações completas sobre os serviços oferecidos pela barbearia e seus preços, permitindo que ele tome uma decisão informada antes de agendar um horário.||
|Efeitos colaterais|Melhoria da transparência e da experiência do cliente, potencial aumento na satisfação do cliente e na taxa de conversão de agendamentos.||

||Requisito Funcional 5|Estória|
|:----|:----:|----:|
|Função|Sistema de Histórico de Cortes e Preferências do Cliente|US020|
|Descrição|Esta história de usuário tem como objetivo permitir que os barbeiros acessem facilmente o histórico de cortes e preferências de cada cliente, a fim de oferecer um serviço mais personalizado e satisfatório.||
|Entradas|Interface específica no sistema de agendamento do barbeiro, com acesso restrito aos profissionais.||
|Origem| Barbeiro que deseja fornecer um serviço personalizado e de alta qualidade aos clientes.||
|Saidas|Registro detalhado de cada corte de cabelo realizado para o cliente, incluindo estilo, técnicas utilizadas, produtos preferidos pelo cliente, feedbacks anteriores e quaisquer outras preferências registradas.||
|Destino| Barbeiro que está atendendo o cliente e precisa de informações precisas sobre seu histórico de cortes e preferências.||
|Ação|Permitir que o barbeiro acesse facilmente o histórico de cortes e preferências de cada cliente através de uma interface intuitiva e de fácil navegação, possibilitando uma rápida consulta durante o atendimento.||
|Pré-Condição|O barbeiro está logado no sistema de agendamento e possui permissão para acessar os registros dos clientes.||
|Pós-Condição|O barbeiro obtém acesso ao histórico completo de cortes e preferências do cliente, permitindo uma abordagem mais personalizada e eficaz durante o atendimento.||
|Efeitos colaterais|Melhoria na qualidade do serviço prestado, aumento da satisfação do cliente, fidelização do cliente e possível aumento nas vendas de serviços adicionais com base nas preferências registradas.
||

||Requisito Funcional 6|Estória|
|:----|:----:|----:|
|Função|Notificar ocasionais mudanças de valores e promoções|US024|
|Descrição|Essa função visa gerar uma notificação para o cliente quando ocorrer mudanças em valores de corte de cabelo e outros serviços. Ocasionalmente quando houver promoções||
|Entradas|Valores alterados||
|Origem|Barbeiro||
|Saidas|Notificação com os valores alterados||
|Destino|Cliente final||
|Ação|[1]Fazer alteração de valores [2]Gerar uma notificação dessa mudança [3] Enviar para o cliente final||
|Pré-Condição|Haver alteração de valores ou promoções||
|Pós-Condição|Enviar a notificação ao cliente||
|Efeitos colaterais|Sem efeitos negativos||

||Requisito Funcional 7|Estória|
|:----|:----:|----:|
|Função|Relatório de avaliações e feedbacks semanais|US027|
|Descrição|Gerar um relatório com as informações das avaliações que o barbeiro recebeu durante a semana, como foi a experiencia do cliente e o qual a opnião do cliente sobre o serviço||
|Entradas|Avaliações e descrições dos clientes||
|Origem|Clientes e depois ser gerado pelo aplicativo||
|Saidas|Relatório com todos os feedbacks da semana||
|Destino|Ao perfil do Barbeiro||
|Ação|[1] Coletar os dados das avaliações dos clientes [2] compilar essas informações [3] Gerar um relatório [4] enviar para o barbeiro ao final de cada semana||
|Pré-Condição|Que sejam feitas avaliações||
|Pós-Condição|Emissão dos relatórios||
|Efeitos colaterais|Sem efeitos negativos||

# Requisitos não funcionais

|Nome| Descrição| ISO/IEC 25010|
|:---|:----:|---:|
|RNF001| O aplicativo deve possuir uma interface fluída e, permitindo que os usuários agendem.| Usabilidade|
|RNF002| O aplicativo deve apresentar tempos de resposta rápida de 2 minutos por acesso, garantindo uma experiência rápida para o usuário.| Desempenho|
|RNF003| O aplicativo deve proteger as informações pessoais dos usuários e garantir a confidencialidade dos dados. Isso inclui a implementação de criptografia de dados.| Segurança|
|RNF004| O aplicativo deve ser compatível com diferentes sistemas operacionais móveis, como Android 11 e Android 12.| Compatibilidade|
|RNF005| O sistema deve ser intuitivo e de fácil utilização tanto para os usuários quanto para os clientes, com uma interface amigável que permita a rápida realização de agendamentos e cancelamentos.| Usabilidade|
|RNF006| O sistema deve ser capaz de lidar com um grande volume de usuários simultâneos de até 500 usuários sem queda significativa no desempenho, garantindo uma resposta rápida mesmo em horários de pico.| Desempenho|
|RNF007| O sistema deve proteger os dados dos clientes, garantindo a confidencialidade das informações pessoais e financeiras, além de prevenir acessos não autorizados aos dados do sistema.| Segurança|
|RNF008| O aplicativo deve ser adequado a diferentes tamanhos de tela| Compatibilidade|
|RNF009| O Aplicativo deve ter uma autenticação robusta para cadastro de Usuários.| Segurança|
|RNF010| O Aplicativo deve ter escalabilidade para lidar com aumento de tráfego de Usuários.| Desempenho|
|RNF011| O Aplicativo deve ter diversas configurações de acessibilidade para pessoas com deficiência.| Usabilidade|
|RNF012| O Aplicativo deve ser compatível com diferentes sistemas operacionais, como Windows e Linux.| Compatibilidade|
|RNF013| O sistema deve ter uma disponibilidade constante da função de avaliação e feedback dos clientes.| Desempenho|
|RNF014| O sistema deve fornecer acesso ao calendário online de horários disponíveis dos barbeiros.| Desempenho|
|RNF015| O sistema deve garantir uma visualização fluida para os clientes fornecendo os serviços oferecidos e seus preços antes da reserva do horário.| Segurança|
|RNF016| O sistema deve oferecer uma interação com o clientes contendo a função de avaliação e feedback sobre sua| Usuário|
|RNF017| O sistema deve garantir que a função de avaliação e feedback dos clientes esteja sempre disponível para que os clientes possam fornecer feedback sobre sua experiência na barbearia a qualquer momento.| Desempenho|
|RNF018| O sistema deve fornecer acesso rápido e eficiente ao calendário online de horários disponíveis dos barbeiros para que os clientes possam agendar seus cortes de cabelo com facilidade.| Desempenho|
|RNF019| O sistema deve oferecer uma interação segura com os clientes, incluindo a função de avaliação e feedback sobre sua experiência na barbearia, garantindo a segurança das informações pessoais dos clientes durante o processo.| Segurança|
|RNF020| O sistema deve garantir uma visualização fluida para os clientes ao apresentar os serviços oferecidos e seus preços antes da reserva do horário, proporcionando uma experiência de navegação sem interrupções.| Usabilidade|
|RNF021| O Sistema deve ter a linguagem português [BR] nativa| Compatibilidade|
|RNF022| O Sistema deve funcionar em período integral, sempre que o usuário quiser| Usabilidade|
|RNF023| O sistema precisa ser leve o bastante para não prejudicar o aparelho do usuário| Desempenho|
|RNF024| O aplicativo deve ser projetado de forma modular e com documentação clara, facilitando futuras atualizações, correções e melhorias.| Desempenho|
|RNF025| O sistema deve ser facilmente mantido e atualizado, permitindo que correções, melhorias e novas funcionalidades sejam implementadas de forma eficiente e sem impactar negativamente na operação| Usabilidade|
|RNF026| O Sistema deve ser capaz de usar API's de segurança em etapas para evitar invasões| Segurança|
|RNF027| O sistema deve conter critérios de acesso, como uso obrigatório de email e numero de celular| Segurança|
|RNF028| O Sistema deve conter verificação de segurança para prevenir contas criadas por robos| Segurança|

# Matriz de rastreabilidade

|Requisito de sistema|US001| US002| US003| US004| US005| US006| US007| US008| US009| US010| US011| US012| US013| US014| US015| US016| US017| US018| US019| US020| US021| US022| US023| US024| US025| US026| US027| US028|
|:---|:----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:|
|RS001|x||||||||||||||||||||||||||||
|RS002||x|||||||||||||||||||||||||||
|RS003| ||x||||||||||||||||||||||||||
|RS004 ||||x|||||||||||||||||||||||||
|RS005 |||||x||||||||||||||||||||||||
|RS006 ||||||x|||||||||||||||||||||||
|RS007 |||||||x||||||||||||||||||||||
|RS008 ||||||||x|||||||||||||||||||||
|RS009 |||||||||x||||||||||||||||||||
|RS010 ||||||||||x|||||||||||||||||||
|RS011 |||||||||||x||||||||||||||||||
|RS012 ||||||||||||x|||||||||||||||||
|RS013 |||||||||||||x||||||||||||||||
|RS014 ||||||||||||||x|||||||||||||||
|RS015 |||||||||||||||x||||||||||||||
|RS016 ||||||||||||||||x|||||||||||||
|RS017 |||||||||||||||||x||||||||||||
|RS018 ||||||||||||||||||x|||||||||||
|RS019 |||||||||||||||||||x||||||||||
|RS020 ||||||||||||||||||||x|||||||||
|RS021 |||||||||||||||||||||x||||||||
|RS022 ||||||||||||||||||||||x|||||||
|RS023 |||||||||||||||||||||||x||||||
|RS024 ||||||||||||||||||||||||x|||||
|RS025 |||||||||||||||||||||||||x||||
|RS026 ||||||||||||||||||||||||||x|||
|RS027 |||||||||||||||||||||||||||x||
|RS028 ||||||||||||||||||||||||||||x|