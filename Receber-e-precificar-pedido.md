### Caso de Uso Receber e precificar pedido - Visão Prestador

| **Identificador** | **UC002** |
| ------------- | ------------- |
| **Nome** | Receber e precificar pedido |
| **Atores** | Prestador |
| **Sumário** | O prestador recebe o pedido de serviço e precifica |
| **Complexidade** | Alta |
| **Pré condições**  | Não pode estar realizando um serviço, ou ter um serviço agendado <br>para o mesmo horário, e o usuário deve estar logado no sistema |
| **Pós condições**  | Envia o valor para o prestador |
| **Pontos de inclusão** | Não há |
| **Pontos de extensão** | Não há |

### Fluxo Principal
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| - | 1. O sistema encaminha a solicitação de um pedido realizado para o prestador |
| 2. O ator recebe e verifica e aceita o pedido | - |
| - | 3. O sistema solicita o orçamento do pedido |
| 4. O ator precifica o pedido e envia para o sistema | - |
| - | 2. O sistema recebe a precificação do prestador e encerra o fluxo |

### Fluxo alternativo - Passo 2 
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 2. O ator recebe e verifica e recusa o pedido | - |
| - | 3. O sistema notifica que o pedido foi recusado, retorna ao menu e encerra ofluxo |

<br><br>
## Prototipação
### Fluxo Principal
| **O ator recebe e aceita o pedido** | **O ator precifica o pedido** |
| :-------------: | :-------------: |
|<img alt="Recebe pedido" src="https://user-images.githubusercontent.com/108551966/200006383-e4292b19-c035-4899-8ec0-fe35c47f5d98.png" width=200px>| <img alt="Precifica pedido" src="https://user-images.githubusercontent.com/108551966/200006376-079bfb64-1e76-41b2-b674-684ee55a89f3.png" width=200px> |

## Fluxo Alternativo
| **O ator recebe e recusa o pedido** | **O sistema sinaliza que o pedido foi recusado** |
| :-------------: | :-------------: |
| <img alt="Recebe pedido" src="https://user-images.githubusercontent.com/108551966/200006383-e4292b19-c035-4899-8ec0-fe35c47f5d98.png" width=200px>| <img alt="Pedido recusado" src="https://user-images.githubusercontent.com/108551966/200025983-c3c2870e-d3c6-465c-bc28-86e21f9a61e6.png" width=200px> |



