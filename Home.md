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

O sistema se resume a uma aplicação web que irá servir como um chat, através do qual os usuários irão conseguir solicitar para o assistente alguma palavra ou tópico sobre o qual ele quer aprender em um determinado idioma. A partir dessa entrada, o chat irá criar flashcards em um formato, para que os usuários consigam adicionar os cartões ao software de repetição espaçada (spaced repetition software - SRS) Anki de maneira semi-automática, agilizando o processo mecânico da criação deles e concentrando as informações do vocabulário ou tópico de aprendizado do estudante em um único sistema.

### 3. Envolvimento

#### 3.1. Abrangência

O sistema abrange todos os estudantes que utilizam o Anki no seu dia-a-dia para estudos de qualquer idioma de modalidade oral-auditiva.

#### 3.2. Papel dos Atores

##### 3.2.1. Google Login API

|Descrição    |API responsável por gerenciar o login no sistema|
|-------------|-------------------|
|Papel        |Gerenciar o login do usuário e seus dados pessoais, utilizando o protocolo OAuth2 para se comunicar com o Ankit 
|Representante|Google.

##### 3.2.2. Anki-X

|Descrição    |Modelo personalizado de Chat GPT específico para a criação de modelos de flashcards do Anki de diversos tipos|
|-------------|-------------------|
|Papel        |Receber entradas dos estudantes, que irão conter comandos para gerar flashcards de um assunto ou termo específico em um idioma e retornar a definição ou definições para os termos do tema.
|Representante|Chat GPT, disponibilizado pela OpenAI.

##### 3.2.3. Estudante

|Descrição    |Estudante cadastrado no sistema que utiliza o Anki para fazer flashcards nos seus estudos|
|-------------|-------------------|
|Papel        |Criar conta; utilizar o chat para indicar o tópico de vocabulário ou palavra específica sobre o qual deseja aprender para criação dos modelos de flashcards; utilizar CSV gerado pelo Ankit para a adição de cards a qualquer baralho; ver estatísticas sobre seu aprendizado, como: número de flashcards adicionados, quais idiomas estou estudando, quais cards têm áudio ou não, entre outros.
|Representante|Estudante de idiomas autodidata ou matriculado em alguma instituição.

## Diagrama de Casos de Uso

![Ankit - Casos de Uso](https://github.com/gentil-eilison/Ankit-Backend/assets/64379460/20f69642-0714-460d-80b4-9587ebc6cecb)

## Modelo Lógico

![Ankit - Modelo Lógico](https://github.com/gentil-eilison/Ankit-Backend/assets/64379460/22ba72b0-f36d-4b38-bb43-0b0f83b0539e)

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