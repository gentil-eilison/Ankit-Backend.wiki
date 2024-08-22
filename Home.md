# Wiki do Ankit

Esta wiki tem como objetivo mostrar toda a documentação construida no processo de implementação do Ankit.

## Responsáveis

### 1. ADS5V

#### Líderes de Projeto

Irlan Arley Targino Moreira e Demétrios Araújo Magalhães Coutinho

#### Desenvolvedores

Gentil Ályson Jácome Fernandes e Gentil Kadson Jácome Fernandes

## Documento de Visão do Sistema

### 1. Objetivo

O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema **Ankit - Plataforma de Criação de Flashcards de Idiomas**, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades.
O Documento de Visão do Sistema documenta apenas as necessidades e funcionalidades do sistema e deve ser alterado ao término de cada projeto de software.

### 2. Descrição do Produto

O sistema se resume a uma aplicação *web* que irá servir como um *chat*, através do qual os usuários irão conseguir solicitar para o assistente alguma palavra ou tópico sobre o qual ele quer aprender em um determinado idioma. A partir dessa entrada, o chat irá criar *flashcards* em um formato, para que os usuários consigam adicionar os cartões ao *software* de repetição espaçada (*spaced repetition software* - SRS) Anki de maneira semi-automática, agilizando o processo mecânico da criação deles e concentrando as informações do vocabulário ou tópico de aprendizado do estudante em um único sistema.

### 3. Envolvimento

#### 3.1. Abrangência

O sistema abrange todos os estudantes que utilizam o Anki no seu dia-a-dia para estudos de qualquer idioma de modalidade oral-auditiva.

#### 3.2. Papel dos Atores

##### 3.2.1. Google Login API

|Descrição    |API responsável por gerenciar o login no sistema|
|-------------|-------------------|
|Papel        |Gerenciar o login do usuário e seus dados pessoais, utilizando o protocolo OAuth2 para se comunicar com o Ankit 
|Representante|Google.

##### 3.2.2. ChatGPT

|Descrição    |Modelo de inteligência artificial que gera texto como resposta a partir de entradas do usuário|
|-------------|-------------------|
|Papel        |Receber entradas dos estudantes, que irão conter comandos para gerar flashcards de um assunto ou termo específico em um idioma e retornar a definição ou definições para os termos do tema.
|Representante|Chat GPT, disponibilizado pela OpenAI.

##### 3.2.3. Estudante

|Descrição    |Estudante cadastrado no sistema que utiliza o Anki para fazer flashcards nos seus estudos|
|-------------|-------------------|
|Papel        |Criar conta; utilizar o chat para indicar o tópico de vocabulário ou palavra específica sobre o qual deseja aprender para criação dos modelos de *flashcards*; utilizar CSV gerado pelo Ankit para a adição de cards a qualquer baralho; ver estatísticas sobre seu aprendizado, como: número de *flashcards* adicionados, quais idiomas estou estudando, entre outros.
|Representante|Estudante de idiomas autodidata ou matriculado em alguma instituição.

## Diagrama de Casos de Uso

![Ankit - Casos de Uso Final](https://github.com/user-attachments/assets/e5c5890c-47f9-473e-94a6-fe279cb0405c)

## Modelo Lógico

![Modelo Lógico - Ankit Atualizado Uaite](https://github.com/gentil-eilison/Ankit-Backend/assets/64379448/c29ea363-ef26-4db1-a3f7-3b8e0a49e569)

## Requisitos Funcionais (*User Stories*)

### Relativos à conta

#### RF001: Criar Uma Conta Através da Plataforma

- **Prioridade**: 8;

- **História de usuário**: Como um estudante,
eu quero ser capaz de criar uma conta utilizando a plataforma,
para que eu possa entrar e começar a organizar minhas sessões de estudo em diferentes idiomas;

- **Critérios de aceitação**: Dado que eu não tenha uma conta, ao entrar no site, preencher o formulário de criação de conta e enviá-lo, eu devo ser capaz de entrar na plataforma.

#### RF002: Criar Uma Conta Utilizando Login Social do Google

- **Prioridade**: 9;

- **História de usuário**: Como um estudante, 
eu quero ter a possibilidade de criar uma conta utilizando as credenciais da minha conta Google 
para que eu, através dela, consiga me cadastrar no site para então estudar os idiomas que desejo, sem precisar lembrar de mais uma conta;

- **Critérios de aceitação**: Dado que eu não tenha conta, ao entrar no site, utilizar o botão que permita eu criar uma conta utilizando minhas credenciais Google, Para que eu consiga entrar na plataforma e estudar idiomas com o Anki de maneira prática.

#### RF003: Associar Uma Conta Google a Um Email Já Cadastrado de Mesmo Valor e Vice-versa

- **Prioridade**: 1;

- **História de usuário**: Como um estudante,
eu quero ser capaz de vincular minha conta à minha conta Google e vice-versa,
para que eu possa entrar e começar a organizar minhas sessões de estudo em diferentes idiomas com uma única conta;

- **Critérios de aceitação**: Dado que eu tenha um email igual ao da minha conta Google cadastrado ou que eu tenha criado uma conta usando o login social da Google,
ao entrar no site de uma dessas formas,
eu devo ter minhas contas ou a possibilidade de torná-las uma associada à outra e ser capaz de logar por uma ou outra.

#### RF004: Desassociar Uma Conta Google a Uma Conta Já Cadastrada

- **Prioridade**: 1;

- **História de usuário**: Como um estudante,
eu quero ser capaz de desvincular minha conta de uma determinada conta Google previamente associada,
para que eu possa, posteriormente, associar a outra conta Google;

- **Critérios de aceitação**: Dado que eu tenha um email igual ao da minha conta Google cadastrado e uma conta Google associada,
ao desassociar essa conta,
devo ser capaz de associar outra conta a ela e logar utilizando a nova conta.

#### RF005: Atualizar Dados Pessoais e Educativos

- **Prioridade**: 6;

- **História de usuário**: Como um estudante,
eu quero poder atualizar meus dados pessoais e educacionais, como nacionalidade, grau de escolaridade, nome, dentre outros,
para que a plataforma possa me ajudar de maneira mais específica.

- **Critérios de aceitação**: Dado que possuo uma conta e estou no sistema,
ao entrar no site e modificar meus dados na plataforma,
eu devo ser capaz de vê-los atualizados no meu perfil.

#### RF006 Visualização de Estatísticas Pessoais

- **Prioridade**: 7;

- **História de usuário**: Como um estudante,
eu quero conseguir visualizar as estatísticas dos meus estudos em um determinado idioma ou considerando todos os idiomas que estudo,
para que eu possa melhorar/monitorar o meu progresso dos meus estudos nos idiomas que estudo na plataforma;

- **Critérios de aceitação**: Dado que eu esteja logado no sistema, tenha pelo menos uma sessão de estudos cadastrada,
ao navegar para a página de geração de estatísticas,
eu devo ter acesso a todos os dados sobre aquele idioma ou idiomas relativos a minha conta.

#### RF007: Exclusão de Conta

- **Prioridade**: 1;

- **História de usuário**: Como estudante,
eu desejo ter a capacidade de excluir a minha conta da plataforma caso decida que não vou mais utilizá-lá,
para que eu não tenha mais uma conta ativa inutilizada;
 
- **Critérios de aceitação**: Dado que eu esteja logado no sistema,
ao utilizar a interface para informar e confirmar que desejo excluir a conta,
não devo mais ser capaz de logar com ela e aparecer nas estatísticas.

### Relativos a Estudos

#### RF008: Geração de Um Arquivo CSV Com a(s) Frase(s) de Um Idioma a Serem Adicionadas

- **Prioridade**: 10;

- **História de usuário**: Como um estudante,
eu quero ser capaz de gerar um arquivo CSV contendo todos os dados possíveis das frases geradas para serem adicionados no Anki
para que eu possa importar esse arquivo no aplicativo do Anki e então adicionar os cards de forma automática;

- **Critérios de aceitação**: Dado que eu tenha requisitado *N* cards para um determinado idioma,
ao clicar no botão de baixar todas as informações para os cards de forma organizada em um arquivo CSV,
eu devo conseguir ter acesso ao arquivo e usá-lo para importação no Anki.

#### RF009: Criação de Uma Sessão de Estudos de Um Idioma

- **Prioridade**: 10;

- **História de usuário**: Como um estudante,
eu quero iniciar uma sessão, como se fosse uma conversa com a IA, para estudar um determinado idioma,
para que eu consiga fazer perguntas e ganhar conhecimento sobre determinado vocabulário;

- **Critérios de aceitação**: Dado que eu esteja logado no sistema,
ao selecionar o idioma ativo e criar uma sessão de estudos,
eu devo ser capaz de ver uma tela de conversação com a IA, indicando que a sessão foi iniciada.

#### RF010: Solicitar Geração de Flashcard de Um Determinado Termo

- **Prioridade**: 10;

- **História de usuário**: Como um estudante,
eu quero ser capaz de solicitar ao Ankit a criação de uma *preview* de *flashcard* contendo uma frase e a definição ou tradução de um determinado termo do idioma utilizado na sessão de estudos,
para que eu possa aprender sobre ele e, posteriormente, ser capaz de adicionar a informação ao meu Anki;

- **Critérios de aceitação**: Dado que eu esteja logado e em uma sessão de estudos,
ao informar à plataforma que quero aprender uma nova palavra e informá-la,
eu devo ser capaz de ver a sua definição ou tradução, indicando qual será a frente e o verso do cartão.

#### RF011: Solicitar Geração de Flashcards Sobre um Determinado Tópico

- **Prioridade**: 10;

- **História de usuário**: Como um estudante,
eu quero ser capaz de solicitar, através de algum tópico, *N* *flashcards* com as diversas palavras que fazem parte deste tópico
para que eu possa ser capaz de ter informações sobre aquele tema de forma centralizada e formatada para o meu Anki;

- **Critérios de aceitação**: Dado que eu esteja logado e em uma sessão de estudos,
quando eu informar que quero aprender o vocabulário de um determinado tópico,
o Ankit deve me retornar uma lista formatada de *flashcards* com vocabulário diversificado sobre o tópico informado.

#### RF012: Encerrar Sessão de Estudo

- **Prioridade**: 8;

- **História de usuário**: Como estudante,
eu quero ser capaz de finalizar a sessão de estudos de um determinado idioma no Ankit de maneira segura,
para que eu possa realizar outra tarefa na plataforma;

- **Critérios de aceitação**: Dado que eu esteja logado e em uma sessão de estudos ativa,
ao utilizar a navegação do site para encerrar a sessão,
devo ver uma confirmação de que a sessão foi encerrada e ser redirecionado para outra página.

## Detalhamento de Requisitos

### RF-001 (Requisito Funcional Especificado: Criação de conta do usuário por meio da plataforma)

**Descrição:** O sistema deve permitir que usuários consigam criar contas, a partir de um formulário, no sistema sem depender de provedores de login.

**Detalhamento:**

-   A partir da tela de login, o usuário que não tiver uma conta poderá utilizar a interface para ser direcionado ao formulário de criação de conta;

-   O usuário irá preencher seus dados pessoais e de estudos de idiomas, sendo eles: nome completo; e-mail, senha, nível de escolaridade e nacionalidade;

-   A conta do usuário será criada, e ele será levado à página principal do sistema.

**Critérios de Aceitação:**

1.  Usabilidade: O formulário deve fornecer informações suficientes para o preenchimento correto dos campos, incluindo informações sobre erros do usuário e máscaras. Além disso, o formulário deve apresentar campo de confirmação de senha;

2.  Segurança: O formulário deve possuir validação na parte do cliente.

### RF-002 (Requisito Funcional Especificado: Criar uma conta utilizando login social do Google)

**Descrição:** O sistema deve permitir que os usuários consigam criar suas contas/logar no sistema a partir de sua conta Google.

**Detalhamento:**

-   A partir da tela de login, o usuário clica no botão de realizar login/cadastramento da conta para que haja a autenticação pela Google;

-   Se ele já tiver uma conta associada ao Ankit com o mesmo e-mail do Gmail, o usuário será informado que já existe uma conta com o e-mail utilizado;

-   Se não houver uma conta associada ao Ankit, a conta do usuário é criada através da API da Google.

-   O usuário é redirecionado a uma página de formulário de detalhamento de sua conta do Ankit, onde irá preencher seus dados para poder acessar a plataforma, sendo estes: nome completo, nível de escolaridade e nacionalidade;

-   A conta do usuário será criada, e ele será levado à página principal do sistema.

**Critérios de Aceitação:**

1.  Usabilidade: O formulário deve fornecer informações suficientes para o preenchimento correto dos campos, incluindo informações sobre erros do usuário e máscaras. Além disso, o formulário deve apresentar campo de confirmação de senha;

2.  Segurança: O formulário deve possuir validação na parte do cliente.

### RF-003 (Requisito Funcional Especificado: Associação de conta Google com conta já criada)

**Descrição:** O sistema deve permitir que um usuário que tenha criado um conta por meio do formulário da plataforma associe essa conta à sua conta Google, tornando possível que ele consiga fazer login com as duas contas.

**Detalhamento:**

-   A partir da tela de perfil pessoal, o usuário poderá verificar o estado de associação a alguma conta Google;

-   Caso esse estado indique que não há associação, o usuário poderá utilizar a interface, através de um clique de botão, que deseja fazer uma associação;

-   Uma nova janela será aberta com o formulário de autenticação da Google, possibilitando o usuário a seleção da conta;

-   A conta é associada àquela criada através da plataforma.

-   Caso o usuário queira desassociar a sua conta do Ankit da sua conta Google, basta clicar no botão de remover a associação.

**Critérios de Aceitação:**

1.  Usabilidade: A indicação de estado de associação não pode ser ambígua, permitindo que o usuário veja claramente se ela existe ou não; A associação ou desassociação deve ser realizada, no máximo, por 2 cliques (excluindo os da conta Google). Além disso, devem ser exibidos *feedbacks* informativos sobre erros;

2.  Segurança: A conta Google não pode ser associada a 2 ou mais contas criadas por meio da plataforma.

### RF-004 (Requisito Funcional Especificado: Atualizar dados pessoais e educativos)

**Descrição:** O sistema deve permitir que, uma vez que a conta do usuário seja criada, haja a possibilidade dele alterar qualquer dado -- desde que não seja o e-mail -- em sua página do perfil. São eles: o nome; a senha; o nível de escolaridade e a nacionalidade.

**Detalhamento:**

-   Na página do perfil, o usuário poderá ir no(s) campo(s) do formulário onde está(ão) contido(as) a(s) informação(ões) que ele deseja alterar;

-   Depois disso, basta clicar no botão de salvar alterações ou, no caso de redefinição de senha, ir para o link informado no e-mail.

**Critérios de Aceitação:**

1.  Usabilidade: o formulário deve possuir máscaras e informações suficientes em seus campos para que o usuário consiga preenchê-lo da forma correta, evitando erros;

2.  Segurança: O formulário deverá ser validado pelo cliente.

### RF-005 (Requisito Funcional Especificado: Visualização de dados estatísticos de estudo pessoais)

**Descrição:** O sistema deve permitir que o usuário visualize um apanhado geral de seus dados de estudo na plataforma, contendo diversas informações sobre sua utilização do Ankit ao longo do tempo.

**Detalhamento:**

-   Na página do usuário, o sistema deve apresentar a ele os seus dados sobre a utilização da plataforma, com a possibilidade de filtrar por: neste mês, últimos seis meses e neste ano;

-   O sistema deve apresentar dados como: quantidade de sessões por idioma estudado; estimativa de quantidade de cards adicionados para cada idioma; ofensiva de dias na plataforma; e tempo total de estudo na plataforma, que é resultado do tempo decorrido de cada sessão de estudo iniciada e terminada.

**Critérios de Aceitação:**

1.  Performance: O tempo de atualização das informações a partir do filtro deve ser rápido;

2.  Usabilidade: A disposição das informações na interface deve ser feita da maneira mais clara possível, sem sobreposição de informações e de fácil identificação e leitura por parte do usuário.

### RF-006 (Requisito Funcional Especificado: Estudo de vocabulário de um determinado idioma a partir de uma sessão de estudo)

**Descrição:** O sistema deve permitir que o usuário crie uma sessão de estudo de um idioma informado em seu cadastro, possibilitando a ele a solicitação da criação de um ou mais *flashcards* para o Anki.

**Detalhamento:**

-   A partir da página principal, o usuário deve ser capaz de criar uma sessão de estudo por meio do clique de um botão e posterior seleção do idioma e um nome para a seção de estudo;

-   Ao entrar na sessão de estudo, o usuário indicará ao assistente se ele deseja aprender sobre uma palavra ou um tema específico de vocabulário;

-   O usuário irá digitar a palavra ou tópico sobre o qual deseja aprender;

-   O usuário também deverá informar qual tipo de *flashcard* ele deseja utilizar: básico, intermediário ou avançado;

-   O assistente irá devolver para o usuário modelos de *flashcard* para o Anki;

-   O usuário irá informar se deseja realizar o *download* do arquivo *comma separated values* (CSV), contendo a informação de todos os *cards* para adição semi-automática ao Anki;

-   O usuário também pode optar por copiar e colar os modelos e os arquivos para o seu Anki.

**Critérios de Aceitação:**

1.  Usabilidade: A interação com o assistente deve ser feita de maneira análoga ao Chat GPT, com dados mais controlados antes do usuário informar realmente algo ao assistente; A interface deve ser projetada de modo que minimize o máximo possível os erros de *prompt* cometidos pelo usuário; Caso haja erros com os serviços utilizados, informar o usuário de maneira adequada, mantendo-o ciente dos problemas que são da aplicação;

2.  Performance: O tempo de resposta do sistema a partir do *prompt* do usuário deve ser de, no máximo, alguns segundos.

### RF-007 (Requisito Funcional Especificado: Exclusão de conta)

**Descrição:** O Ankit deve permitir que um usuário consiga realizar a deleção de sua conta, desde que haja uma cadastrada no sistema -- associada a sua conta Google ou não.

**Detalhamento:**

-   Na página de perfil do usuário, ele deve conseguir excluir sua conta através de um botão. Apertar neste botão irá abrir um modal de confirmação;

-   Para que haja a deleção de conta, o usuário tem que clicar no botão de confirmação de exclusão de conta.

**Critérios de Aceitação:**

1.  Usabilidade: é obrigatório a inclusão de um modal para confirmar a exclusão da conta, visto que o usuário pode clicar sem querer no botão de deleção.

2. Segurança: Todos os dados relacionados a esse usuário deverão ser apagados do sistema.

## Auditoria e Logs das Operações no Banco de Dados
A auditoria e registro das operações realizadas dentro do banco de dados será feita com a biblioteca *django-simple-history*. Ela foi escolhida por ser bastante poderosa, tendo diversas funcionalidades, como buscar uma instância de um modelo em uma data ou alteração específica, que se integram bem à API utilizada para manipular os modelos do Django, mesmo apresentando alguns pontos negativos.

Dessa forma, a auditoria será responsabilidade total da biblioteca, que realizará todas as operações necessárias para registrar as alterações nos modelos. Essas alterações são as de adição, alteração e remoção de tuplas do banco de dados. Efetivamente, cada tabela que representa uma entidade e que escolhemos fazer o registro das operações terá uma tabela equivalente com o prefixo `nomeapp_historicalnomemodelo`, que irá armazenar os seguintes atributos:

| Nome do atributo | Função |
|-------------------|--------|
*history_id* | É o ID único do registro da alteração
*id* | É o ID da tupla cuja alteração está sendo registrada
*history_date* | Data e hora da alteração
*history_change_reason* | Texto com o porquê da alteração. É opcional, possuindo valor `NULL` como padrão.
*history_type* | Indica qual operação foi feita. Os valores possíveis são 3: `+`, indicando adição de uma tupla; `-`, indicando a remoção dela; e `~`, indicando uma alteração.
*history_user_id* | ID do usuário que realizou a alteração

Os atributos descritos na tabela acima estão presentes em todas as tabelas criadas pela biblioteca para o registro. Além deles, são armazenados também todos os atributos dos modelos cujo auditoria está sendo feito naquela tabela. Assim, será possível ter um snapshot do modelo no momento específico daquela operação. As alterações relativas a chaves estrangeiras que não necessitam de uma tabela intermediária também estão incluídas nesses atributos, contendo somente a chave primária da tabela que é referenciada. Entretanto, as relações muitos para muitos terão tabelas próprias para registrar as alterações. Essas tabelas são nomeadas seguindo o seguinte padrão: `nomeapp_historicalnomemodelo_nomeatributom2m`. Ela conterá os atributos descritos na tabela abaixo:

| Nome do Atributo | Função |
|------------------|--------|
*m2m_history_id* | Identifica a mudança de maneira única para cada par de chave estrangeira atual
*id* | Identifica a mudança no relacionamento como um todo, indicando em qual mudança cada uma das chaves estrangeiras “entrou”.
*history_id* | Identifica em qual mudança da tupla as chaves estrangeiras foram alteradas, referenciando o `history_id` da tabela histórica do modelo que tem, na sua definição, o campo `ManyToManyField`. Será igual para todas as tuplas que foram adicionadas ou removidas em uma mesma mudança.

De maneira análoga a como acontece com as tabelas comuns, esses atributos estarão presentes em todas as relações responsáveis por registrar as mudanças nas chaves estrangeiras. Além delas, também são armazenados os *ids* dos dois modelos que estão se relacionando através dessa chave estrangeira.

A *django-simple-history* também permite que um superusuário administrador consiga visualizar esse histórico de mudanças na interface administrativa do Django, então será possível ter um administrador para verificar esses *logs* caso haja problema em alguma parte do sistema.

## Processo de Software Utilizado
O processo de software utilizado foi o Kanban, que atende bem às nossas necessidades, visto que o nosso time de desenvolvimento é composto de somente duas pessoas. Ele também nos permite visualizar o andamento das tarefas de maneira clara. Ainda, o Kanban nos dá a possibilidade de trabalhar com prazos mais flexíveis e que podemos ajustar à nossa rotina de modo que adapte o fluxo de trabalho ao tempo disponível, sem a complexidade de definir intervalos de implementação bem estabelecidos de outras metodologias como o Scrum. Como a nossa rotina é puxada, pensar no tamanho das tarefas e associar elas às suas sprints de forma adequada iria levar muito tempo e seria para um projeto muito simples.

## Arquitetura de Software Utilizada

![image](https://github.com/gentil-eilison/Ankit-Backend/assets/64379460/0541412d-f96f-42fb-94e4-37852142edcb)
