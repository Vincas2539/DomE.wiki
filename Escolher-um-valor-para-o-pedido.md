### Caso de Uso Escolher um valor para o serviço - Visão Contratante

| **_Identificador_** | _**UC003**_ |
| ------------- | ------------- |
| **_Nome_** | Escolher um valor para o pedido |
| **_Atores_** | Contratante |
| **_Sumário_** | O usuário recebe diversos valores do sistema e escolhe o que mais convém |
| **_Complexidade_** | Média |
| **_Pré condições_** | O usuário deve estar logado no sistema e ter feito uma solicitação de serviço anterior |
| **_Pós condições_** | Escolha de um valor enviada para o sistema |
| **_Pontos de inclusão_** | UC004 - Pagar pedido |
| **_Pontos de extensão_** | Nâo há |

### Fluxo Principal
| **_Ações do ator_** | **_Ações do sistema_** |
| ------------- | ------------- |
| 1. O ator verifica os orçamentos recebidos | - |
| - | 2. O sistema mostra diversos valores para o pedido solicitado |
| 3. O ator escolhe um dos orçamentos e da início ao UC004 | - |

### Fluxo Alternativo 1 - Passo 3 (Fluxo Principal)
| **_Ações do ator_** | **_Ações do sistema_** |
| ------------- | ------------- |
| 3. O ator recusa todos os valores | - |
| - | 4. O sistema pergunta se o ator deseja cancelar o pedido ou aguardar mais preços |
| 5. O ator escolhe aguardar mais preços | - |
| - | 6. O sistema recebe a solicitação, reune mais valores e retorna para o passo 1 do fluxo principal |

### Fluxo Alternativo 3 - Passo 4 (Fluxo Alternativo 1)
| **_Ações do ator_** | **_Ações do sistema_** |
| ------------- | ------------- |
| 5. O ator escolhe cancelar o pedido | - |
| - | 6. O sistema recebe a solicitação, cancela o pedido e encerra o fluxo |

## Prototipo
### Fluxo Principal
| **O sistema mostra os valores para o pedido** |
| :-------------: |
| <img alt="Valores recebidos" src="https://user-images.githubusercontent.com/108551966/201543848-afca1b5b-e741-4c71-bb0a-e1ea02bea5b9.png" width=200px> | 
| ** O ** |
| ![image](https://user-images.githubusercontent.com/83013510/203845119-6e223f45-970c-4e7f-a286-f8e0bc05641f.png) |
 

### Fluxos Alternativos
| **O sistema pergunta se o ator deseja cancelar<br> o pedido ou aguardar mais preços** |
| :-------------: |
| <img alt="Preços recusados" src="https://user-images.githubusercontent.com/108551966/200055891-85b7b687-4874-4c28-8963-4de6131d2a41.png" width=200px> |


