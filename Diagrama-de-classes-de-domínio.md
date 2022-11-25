# Substantivos utilizados
## Para a criação das classes analisamos o nosso cenário de negócio e separamos os substantivos:
- Usuário:
- Pedido;
- Endereço;
- Serviço;
- Orçamento.

# Diagrama de classes

![Diagrama de classes](https://user-images.githubusercontent.com/108551966/204026691-a0809e35-bb21-4df1-ac57-1b2824a96a08.png)



# Dicionário

## Usuário
- Usuário é a classe representativa de um usuário, podendo-o ser prestador ou contratante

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
| Endereço | Endereço onde o serviço será realizado |


## Endereço
- O endereço é a classe relacionada ao pedido, que armazena o endereço selecionado para o pedido.

| Atributos | Descrição |
| :---------: | --------- |
| CEP | CEP do endereço |
| Número | Número do endereço |
| Complemento | Complemento do endereço |


## Serviço
- A classe serviço é relacionada com a classe usuário para quando o usuário for prestar serviços, ela determina quais serviços ele deseja prestar. De mesmo modo, o serviço é a classe que especifica qual ou quais serviços serão realizados dentro do pedido.

| Atributos | Descrição |
| :---------: | --------- |
| Tipo | Tipo de serviço selecionado para tal pedido |
| Cômodo | Cômodo a ser realizado o serviço |


## Orçamento
- O Orçamento é a classe relacionada ao pedido, que armazena os valores indicados pelos prestadores do serviço. De mesmo modo, ela se relaciona ao usuário, no qual, quando for um prestador, indica um valor para o serviço.

| Atributos | Descrição |
| :---------: | --------- |
| Valor | Valor para o serviço |


# Multiplicidades
- O Pedido é feito por um usuário. Porém o usuário pode fazer vários pedidos;
- Um usuário pode prestar vários serviços, e um serviço pode ser prestado por vários usuários;
- Um pedido terá vários orçamentos, enviado por vários usuários. Os orçamentos se relacionam com apenas um pedido;
- Um pedido terá apenas um serviço e um endereço;
- O endereço pode se relacionar com vários pedidos;
- O serviço pode estar contido em vários pedidos.




