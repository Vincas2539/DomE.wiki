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
| 2. O ator verifica o serviço e precifica de acordo com os seus parâmetros | - |
| - | 3. O sistema recebe a precificação do prestador |

### Fluxo alternativo - Passo 6 
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 6. O ator recebe a notificação de que outro prestador foi aceito | - |
| - | 7. Sistema volta para o passo 1 ou encerra o fluxo |

### Prototipo
https://www.figma.com/file/VlAyOcwtVU7UukwR5juzhw/Receber-pedido?node-id=0%3A1