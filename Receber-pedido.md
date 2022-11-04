### Caso de Uso Receber pedido - Visão Prestador

| **Identificador** | **UC002** |
| ------------- | ------------- |
| **Nome** | Receber pedido de serviço e precifica o serviço |
| **Atores** | Prestador |
| **Sumário** | O prestador recebe o pedido de serviço e precifica |
| **Complexidade** | Alta |
| **Pré condições**  | Não pode estar realizando um serviço, e o usuário deve estar logado no sistema |
| **Pós condições**  | Envia o valor para o prestador |
| **Pontos de inclusão** | Não há |
| **Pontos de extensão** | Não há |

### Fluxo Principal
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| - | 1. O sistema encaminha a solicitação de um pedido realizado para o prestador|
| 2. O ator recebe e verifica e aceita o serviço | - |
| - | 3. O sistema solicita o orçamento do pedido |
| 4. O ator precifica o serviço e confirma o envio para o sistema | - |
| - | 2. O sistema recebe a precificação do prestador e encerra o fluxo |

### Fluxo alternativo - Passo 2 
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 2. O ator recebe e verifica e recusa o serviço | - |
| - | 3. O sistema notifica que o serviço foi recusado e encerra ofluxo |

<br><br>
## Prototipação
### Fluxo Principal
|2. Recebe e aceita o serviço| 3. Precifica o serviço |
| ------------- | ------------- |
|<img alt="Recebe serviço" src="https://user-images.githubusercontent.com/108551966/200006383-e4292b19-c035-4899-8ec0-fe35c47f5d98.png" width=200px>| <img alt="Precifica serviço" src="https://user-images.githubusercontent.com/108551966/200006376-079bfb64-1e76-41b2-b674-684ee55a89f3.png" width=200px> |

## Fluxo Alternativo
|2. Recebe e recusa o serviço| 3. Notificação do serviço recusado |
| ------------- | ------------- |
|<img alt="Recebe serviço" src="https://user-images.githubusercontent.com/108551966/200006383-e4292b19-c035-4899-8ec0-fe35c47f5d98.png" width=200px>| <img alt="Pedido recusado" src="https://user-images.githubusercontent.com/108551966/200007650-7da608c9-380a-4f49-9875-cf546c2d6820.png" width=200px> |


