# Auditoria e Logs das Operações no Banco de Dados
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