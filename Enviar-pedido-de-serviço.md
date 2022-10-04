### Caso de Uso Solicitar - Visão Usuário

| Identificador | UC001 |
| ------------- | ------------- |
| Nome | Solicitar serviço |
| Atores | Contratante  |
| Sumário | O contratante solicita um serviço |
| Complexidade | Alta |
| Pré condições  | O usuário deve estar logado no sistema |
| Pós condições  | Não há |
| Pontos de inclusão | Não há  |
| Pontos de extensão | UC002 |

### Fluxo Principal
| Ações do contratante | Ações do sistema |
| ------------- | ------------- |
| 1. O contratante solicita um serviço | - |
| - | 2. O sistema recebe a solicitação de serviço<br> 3. O sistema encaminha a solicitação para diversos prestadores<br> 4. O sistema espera a resposta do UC002<br> 5. O sistema envia o preço do serviço para o contratante |
| 6. O contratante recebe o preço do serviço<br> 7. O contratante aceita o preço do serviço<br> 8. O contratante envia o pagamento do serviço ao sistema | - |
| - | 9. O sistema recebe o pagamento do serviço |
| 10. O contratante sinaliza o término do serviço | - |
| - | 11. O sistema dá fim à solicitação<br> 12. Encerra o fluxo

### Fluxo alternativo - Passo 7 
| Ações do contratante | Ações do sistema |
| ------------- | ------------- |
| 7. O contratante nega o preço do serviço | - |
| - | 8. O sistema dá fim à solicitação |

### Prototipo
![image](https://user-images.githubusercontent.com/108551966/193828821-418e4534-62e3-403e-99e9-adec18235e73.png)
https://www.figma.com/file/N80qu3BKlRgummij4REP0t/Enviar-pedido?node-id=0%3A1

