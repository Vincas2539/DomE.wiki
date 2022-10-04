### Caso de Uso Receber pedido - Visão Prestador

| **Identificador** | **UC002** |
| ------------- | ------------- |
| **Nome** | Receber pedidos |
| **Atores** | Prestador |
| **Sumário** | O prestador recebe o pedido de serviço e precifica |
| **Complexidade** | Alta |
| **Pré condições**  | Não pode estar realizando um serviço, e o usuário deve estar logado no sistema |
| **Pós condições**  | Envia o valor para o prestador |
| **Pontos de inclusão** | Não há |
| **Pontos de extensão** | UC001 |

### Fluxo Principal
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| - | 1. O sistema encaminha a solicitação de um pedido realizado para os prestadores recebido do UC001 |
| 2. O ator verifica o serviço e precifica de acordo com os seus parâmetros | - |
| - | 3. O sistema recebe diversas precificações de diversos prestadores<br> 4. Filtra os preços e volta para o UC001 |
| - | 5. O sistema envia para o ator que a sua proposta foi aceita, juntamente das informações do contratante |
| 6. O ator recebe a notificação de que o serviço foi aceito<br> 7. Realiza o serviço para o contratante<br> 8. Indica que o serviço foi finalizado | - |
| - | 9. O sistema recebe a indicação de serviço finalizado, de ambas as partes, e paga o prestador<br> 10. Encerra o fluxo |

### Fluxo alternativo - Passo 6 
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 6. O ator recebe a notificação de que outro prestador foi aceito | - |
| - | 7. Sistema volta para o passo 1 ou encerra o fluxo |

### Prototipo
![image](https://user-images.githubusercontent.com/108551966/193828821-418e4534-62e3-403e-99e9-adec18235e73.png)
https://www.figma.com/file/VlAyOcwtVU7UukwR5juzhw/Receber-pedido?node-id=0%3A1