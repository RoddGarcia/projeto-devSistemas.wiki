# Cenário de negócio / Concepção
1. O problema ou oportunidade percebida;
	A oportunidade percebida pelo grupo foi a da necessidade da criação de um aplicativo que gerenciasse a estadia de idosos em casas de repouso. Os responsáveis teriam controle do aplicativo recebendo informações acerca da saúde de seus parentes.

2. A razão ou justificativa para esta demanda;
	Por motivos diversos, idosos passam a morar em asilos para receberem o cuidado dos profissionais de saúde. Muitos parentes acabam não tendo muitas oportunidades ou fácil deslocamento para visitá-los, por isso o aplicativo entrega o status da estadia e saúde do paciente. Os idosos receberão um relógio o qual registra suas atividades físicas no sistema.

3. A descrição sucinta do produto de software que será produzido;
	A casa de repouso precisa de um sistema que permita monitorar a saúde e o bem-estar dos idosos em tempo real, a fim de garantir que eles estejam recebendo os cuidados necessários. O sistema deve permitir o monitoramento da atividade física, padrões de sono, pressão arterial, nível de glicose no sangue e outros indicadores de saúde. Além disso, o sistema deve permitir que os funcionários da casa de repouso gerenciem as informações dos residentes, incluindo informações médicas, agendamento de consultas médicas e medicamentos prescritos. Os idosos também terão a possibilidade de enviar suas opiniões sobre o atendimento, além de um feedback de como estão se sentindo fisicamente em tempo real.

4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;
	Clientes: Parentes dos idosos e Idosos;
	Usuários e envolvidos/impactados: Idosos.

5. Identifique os principais critérios de qualidade para o produto.
1 - Identificar necessidades do cliente;
2 - Sistema claro e direto sendo de fácil utilização para clientes e usuários;
3 - Monitoramento e relatórios durante todo o acompanhamento do usuário;
4 - Feedback de clientes e usuários sobre o funcionamento do sistema.	

# Modelo de caso de uso
1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);
	Clientes)
Cadastrar ou logar no sistema;
Verificar exames do residente;
Entrar em contato com a casa de repouso;
Consultar calendário de atividades;
	Funcionário)
Cadastrar ou logar no sistema;
Gerencia informações sobre os pacientes;
Entrar em contato com o cliente;
Atualizar calendário de atividades;
	Casa de Repouso (Empresa)) 
Enviar orçamentos ao cliente;

2. Descrever os casos de uso de forma resumida;
CADASTRAR OU LOGAR NO SISTEMA: O indivíduo deve escolher o tipo de login: Cliente ou Funcionário. O sistema será usado caso a pessoa possua cadastro no aplicativo, cadastro este que possui dados como e-mail, senha e código de hospedagem. 
VERIFICAR EXAMES DO RESIDENTE: O usuário pode monitorar as atividades físicas, pressão arterial, glicose no sangue e qualidades do sono do hóspede.
ENTRAR EM CONTATO COM A CASA DE REPOUSO: O usuário terá um chat para entrar em contato com o enfermeiro responsável pelo hóspede.
CONSULTAR CALENDÁRIO DE ATIVIDADES: O usuário terá acesso às informações que serão postadas no calendário de atividades.
GERENCIA INFORMAÇÕES SOBRE OS PACIENTES: O funcionário terá o poder de editar o relatório. Nele, os dados do hóspede poderão ser utilizados de acordo com os resultados dos exames.
ATUALIZAR CALENDÁRIO DE ATIVIDADES: O funcionário pode alterar as informações de eventos que serão realizados no ano.
ENVIAR ORÇAMENTOS AO CLIENTE: O sistema enviará os custos da casa de repouso, incluindo estadia, atividades, exames e outros.

3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;
https://docs.google.com/spreadsheets/d/1a7dfjLxOr-q5Z8teFpLYJ9K_7YZ3CFFZiDGxPByU1pA/edit?usp=sharing

4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.

![image](https://user-images.githubusercontent.com/85592905/224772186-ca51eeb5-998c-47c2-8061-14a229ff11af.png)

Modelo de Domínio:

![image](https://user-images.githubusercontent.com/85592905/224772411-1cfdc83f-4516-4600-93f9-50255654d6b5.png)

Prototipagem:

![image](https://user-images.githubusercontent.com/85592905/224772667-92a06d67-e511-4917-b5af-8eb03b7f3db6.png)

# Levantamento e especificação de requisitos

## Funcional
> Características
* O aplicativo deve permitir o cadastro dos responsáveis pelos idosos hospedados na casa de repouso.
* O aplicativo deve permitir o registro de informações médicas relevantes dos idosos.
* O aplicativo deve permitir o registro de horários de medicação dos idosos.
* O aplicativo deve permitir o registro de horários de alimentação dos idosos.
* O aplicativo deve permitir a visualização do histórico médico dos idosos.
* O aplicativo deve permitir a visualização de informações sobre a casa de repouso, como serviços oferecidos, horários de visita, etc.

> Capacidades
* O aplicativo deve ser capaz de gerenciar informações de vários idosos simultaneamente.
* O aplicativo deve ser capaz de enviar notificações aos responsáveis sobre a saúde e atividades dos idosos.
* O aplicativo deve ser capaz de gerar relatórios sobre a saúde e atividades dos idosos.

> Segurança
* Toda utilização requer autenticação do usuário para acessar informações sobre os idosos.
* Para usuários da gerência, a autenticação deve ser realizada utilizando um código gerado mensalmente como duplo fator de verificação.
* O aplicativo deve garantir a privacidade dos dados dos idosos e seus respectivos responsáveis.
* O aplicativo deve garantir a integridade dos dados, evitando a perda ou corrupção de informações.

## Usabilidade
> Fatores Humanos
* O aplicativo deve ser fácil de usar para os responsáveis pelos idosos, independente de sua idade ou nível de conhecimento em tecnologia.
* O aplicativo deve ser intuitivo e ter uma interface simples e clara.
* Velocidade, praticidade e isenção de erros são importantes para o aplicativo, já que o aplicativo visa atualizar o responsável de acordo com as informações do idoso. As funções estarão organizadas de maneira clara no aplicativo.

## Confiabilidade
> Frequência de falhas
* O aplicativo deve ser capaz de operar sem falhas por longos períodos de tempo, sem a necessidade de reinicialização ou manutenção frequente.
* O aplicativo deve ser capaz de lidar com uma grande quantidade de dados e usuários sem sobrecarregar o sistema e causar falhas.
> Capacidade de recuperação
* O aplicativo deve ser capaz de se recuperar de falhas sem perda de dados ou interrupção prolongada do serviço através do armazenamento periódico em backup.
> Previsibilidade
* O aplicativo deve ser capaz de lidar com diferentes condições e cenários de uso de forma consistente e confiável.
* O aplicativo deve ser confiável e manter as informações dos idosos e seus respectivos responsáveis seguras e privadas.
* O aplicativo deve estar disponível para acesso 24 horas por dia, 7 dias por semana.

## Desempenho
* O aplicativo deve ter um tempo de resposta rápido para que os responsáveis possam acessar as informações de seus parentes rapidamente.
* O aplicativo deve ser capaz de suportar um grande número de usuários simultâneos.
## Suporte
* O aplicativo fornece uma aba de feedback para o usuário entrar em contato com a casa de repouso.
* O aplicativo deve ser fácil de manter e atualizar.
* O aplicativo deve exibir um pop-up quando ocorrer algum bug para que o usuário envie o relatório a uma equipe de suporte.
Não-funcional

> Implementação
* O aplicativo deve ser projetado para operar dentro dos limites de recursos disponíveis, como memória e armazenamento.
> Interface
* O aplicativo deve ser capaz de se integrar com sistemas de gerenciamento de exames ou financeiros, respeitando as limitações e protocolos de cada interface.
> Operações
* O aplicativo deve ser capaz de gerenciar seus recursos e operações dentro do sistema operacional em que está instalado, como gerenciamento de processos e uso de recursos.
> Questões legais
O aplicativo deve cumprir com as obrigações da LGPD.


## Regra de Negócio

* Licenças e Certificações: A casa de repouso deve ter todas as licenças e certificações necessárias para operar, garantindo que esteja em conformidade com as leis e regulamentos locais.

* Admissão de Residentes: A casa de repouso deve ter políticas claras sobre quem é elegível para morar na casa, como requisitos de idade, saúde e situação financeira. A admissão também pode incluir entrevistas com os residentes e suas famílias para garantir que a casa de repouso possa fornecer o atendimento adequado.

* Cuidados de Saúde: A casa de repouso deve fornecer cuidados de saúde adequados, como assistência médica, medicação e serviços de enfermagem. É importante ter profissionais de saúde experientes e qualificados disponíveis para atender às necessidades dos residentes.

* Serviços e Atividades: A casa de repouso deve oferecer serviços e atividades adequados aos residentes, como transporte, recreação, terapia ocupacional e fisioterapia. Isso ajuda a garantir que os residentes possam manter um estilo de vida ativo e envolvente.

* Privacidade e Dignidade: A casa de repouso deve respeitar a privacidade e dignidade dos residentes, oferecendo quartos privativos e espaços comuns confortáveis e limpos. Os residentes devem ser tratados com respeito e dignidade em todas as interações.

* Comunicação com Famílias: A casa de repouso deve ter uma política clara de comunicação com as famílias dos residentes, fornecendo atualizações regulares sobre a saúde e o bem-estar dos residentes. As famílias também devem ter a oportunidade de fornecer feedback e fazer perguntas sobre a operação da casa.

* Segurança: A casa de repouso deve ter medidas adequadas de segurança para proteger os residentes e as instalações, incluindo equipamentos de segurança, sistemas de alarme e protocolos de emergência.

# GRASP

Apesar da simplicidade do caso de uso escolhido, para uma boa experiência de usuário no projeto, é crucial que a etapa de login do aplicativo seja rápida e segura. No diagrama de sequência acima, foram aplicados padrões GRASP nos objetos “telaLogin” e “controleLogin”. Os padrões GRASP são um conjunto de padrões de design orientado a objetos que ajudam a definir responsabilidades adequadas aos objetos. 
A classe telaLogin foi definida como padrão Indireção, pois ela tem a função de gerenciar toda a interação do cliente com o sistema, atuando como mediadora entre ambos, coletando os dados necessários e encaminhando os mesmos para a classe controladora. Já a classe controleLogin é representada pelo padrão Controller, que tem como função coordenar as interações entre outras classes, neste caso representado pela interface de usuário (telaLogin) e as classes novaSenha e menuPrincipal. Além disso, é o primeiro objeto além da camada UI que recebe e coordena operações do sistema. Todos os dados de usuário e autenticação passam pela classe controladora, reforçando sua importância.
Os padrões GRASP são necessários para a construção de aplicações de baixo acoplamento, alta coesão e alta modularidade. Ao separar funções bem definidas para cada classe, o desenvolvimento e manutenção das aplicações é muito mais facilitado. Apesar da classe controleLogin ter sido considerada do tipo Controller em nosso diagrama, mesmo ocasionalmente criando uma instância da classe novaSenha, foi decidida sua implementação dessa maneira pois a natureza de ambas é altamente ligada ao banco de dados do sistema, além de não enxergarmos a necessidade de uma classe Creator, devido ao tamanho e complexidade reduzida do sistema.


![Diagrama de Sequência - GRASP](https://user-images.githubusercontent.com/85592905/236964445-be9c26d8-0e17-4a59-94ae-bab318594dd2.png)

# Modularização

![image](https://github.com/RoddGarcia/projeto-devSistemas/assets/85592905/5cbda637-780c-43f8-9944-f641902dcbde)

O projeto de modularização proposto acima foi baseado nos princípios SOLID e busca suprir todas as necessidades do sistema para a casa de repouso. Em primeira notação, foi utilizado o princípio da inversão de dependência, que prioriza as dependências em abstrações, não objetos concretos. Também frisamos a importância dos outros princípios, mas destacamos mais dois em especial, o princípio de única responsabilidade e o princípio de aberto/fechado, pois levamos em consideração futuras modificações ao sistema e tentamos projetá-lo da maneira mais "modularizada" possível, possibilitando grande versatilidade na manutenção e atualização do código.

Descrevendo o projeto em si, a maneira mais fácil de analisá-lo é "de baixo para cima". Começamos com o componente SGBD, que representa nossa base de dados relacional, onde se armazenará tudo de importante ao sistema, e fornece conexão da interface a 3 outros componentes, GerenciadorContas, Orçamento e GerenciadorPacientes. 

O GerenciadorContas representa a interface que gerenciará as contas, dados e senhas dos usuários/clientes, e fornece conexão para dois outros componentes, o Interface Login/Cadastro e Pagamento, ou seja, as partes que envolvem mudanças nas contas ou "status" dos usuários estão separadas do componente que retém estas informações, protegendo-as de qualquer mudança feita nestes outros componentes.

Já o componente orçamento diz respeito às informações financeiras dos clientes e da instituição. Além de requisitar integração com o SGBD, requisita conexão com o componente Pagamento, sendo ligado indiretamente, mas de forma natural, aos próprios clientes. Ao separar o pagamento da estrutura financeira em si, podemos organizar o código sem perder a ligação do cliente com a instituição, e a manutenção desta área tão sensível é grandemente facilitada.

Por último, temos o componente GerenciadorPacientes, que diz respeito aos hóspedes da casa de repouso, gerenciando as informações referentes a condição de saúde dos pacientes, seus exames feitos e a fazer, os dados e documentos de cada um, etc. Este componente fornece conexão ao componente GerenciadorEventos, que age como um calendário e aloca cada hóspede para uma atividade. Juntos, estes dois componentes formam grande parte da interface de usuário, e cada alteração na estrutura destes componentes pode ser feita de maneira indepêndente e não afetará outras partes do sistema.

#Arquitetura do sistema

![apresentacaoaplicacao](https://github.com/RoddGarcia/projeto-devSistemas/assets/85592905/e2d43efa-ca44-42a7-9d9e-2b4866eaca70)
