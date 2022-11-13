# Substantivos utilizados
## Para a criação das classes analisamos o nosso cenário de negócio e separamos os substantivos:
- Usuário:
  - Contratante;
  - Prestador;
- Pedido;
- Endereço;
- Serviço;
- Orçamento.

# Diagrama de classes
![image](https://user-images.githubusercontent.com/108551966/201549319-f87562ef-b204-4e81-9b59-4a11d318b752.png)

# Dicionário

## Usuário
- O usuário é a classe pai dos diferentes possíveis tipos de usuário, que são, contratante e prestador.

| Atributos | Descrição |
| :---------: | --------- |
| Nome | Nome do usuário |
| CPF | CPF do usuário |
| Telefone | Telefone de contato do usuário |


## Pedido
- O Pedido é a classe que representa o pedido efetuado pelo contratante, e realizado pelo prestador.

| Atributos | Descrição |
| :---------: | --------- |
| Valor | Valor denominado para o serviço |
| Status | Etapa de realização do serviço |
| Serviço | Indica qual o tipo de serviço, será herdado da classe "Tipo de serviço" |
| Endereço | Endereço onde o serviço será realizado, selecionado pelo contratante |


## Endereço
- O endereço é a classe relacionada ao contratante, que armazena os possíveis endereços à realizar pedidos.

| Atributos | Descrição |
| :---------: | --------- |
| CEP | CEP do endereço |
| Número | Número do endereço |
| Complemento | Complemento do endereço |


## Serviço
- O Tipo de serviço é a classe que especifica qual ou quais serviços serão realizados dentro do pedido.

| Atributos | Descrição |
| :---------: | --------- |
| Tipo | Tipo de serviço selecionado para tal pedido |
| Cômodo | Cômodo a ser realizado o serviço |


## Orçamento
- O Orçamento é a classe relacionada aos valores indicados, pelos prestadores, ao serviço.

| Atributos | Descrição |
| :---------: | --------- |
| Valor | Valor para o serviço |


# Multiplicidades
- O Pedido deve ser solicitado por apenas um contratante e realizado por apenas um prestador. Porém o contratante pode solicitar vários pedidos e o prestador também pode realizar vários pedidos;
- Um pedido terá varios orçamentos, enviados por vários prestadores;
- Um pedido terá apenas um serviço e um endereço;
- Um contratante pode ter vários endereços, um por pedido;
- O prestador e o contratante são filhas da classe Usuário.


