Link para apresentação em vídeo: [https://youtu.be/t82hBuiEkL0?si=BY3IgCTUoEXQ3S8u](https://youtu.be/t82hBuiEkL0?si=BY3IgCTUoEXQ3S8u)

## Diagrama completo 

As atividades realizadas com o Menus Manager são representadas pelo seguinte fluxo:

![Imagem do Diagrama](https://res.cloudinary.com/dhbepkx5t/image/upload/v1730298813/jsv0eeeequp53jjsva1g.png)

O diagrama foi construído pensando no fluxo de como um restaurante funcionaria e representando o uso do Menus Manager. Para isso, foram designados atores responsáveis por usar cada parte do sistema.

### Atores 
O diagrama faz uso de cinco atores para exemplificar o uso do sistema: Gerente, Cozinha, Atendente, Caixa e Cliente. Sendo Cliente, o único usuário não administrador do sistema, e que também representa um cliente real de um restaurante. Fora o Cliente, todos os outros atores são funções de um restaurante. O diagrama visa a função que cada ator desempenharia.

![Captura de tela de 2024-10-30 13-40-04](https://github.com/user-attachments/assets/04576c84-8b97-4e2c-9c2d-fc55da8f3dd2)

### Gerência: 
A Gerência é quem dá início ao sistema, responsável pelo gerenciamento de produtos(pratos e bebidas) disponíveis no restaurante, pela montagem do cardápio, e pelo cadastro das mesas. Embora no diagrama ele tenha a função de montagem do cardápio, os demais atores também terão permissão para fazer modificações em caso de inconsistências. 

![Captura de tela de 2024-10-30 13-40-44](https://github.com/user-attachments/assets/3114eb21-d88c-48e0-8ef3-ac7d4e2f5e9e)

### Cliente:

O Cliente é o ator que representa um consumidor real, o qual acessará o sistema por meio de um QRCode com o ID da mesa, e que tem a função de escolha dos pedidos que serão enviados para a cozinha. Para facilitar a escolha do cliente, o Menus Manager contará com filtros de produto no cardápio.

![Captura de tela de 2024-10-30 13-42-08](https://github.com/user-attachments/assets/ca8eb702-9d15-4411-9c30-300bf7b53a64)

### Cozinha:

A Cozinha é quem receberia os pedidos do cliente e também os prepararia, além de manter comunicação com o Atendente para entrega de pratos, e com indisponibilidade de pedidos. 

![Captura de tela de 2024-10-30 13-41-22](https://github.com/user-attachments/assets/186daabd-d650-455c-b74e-b41406ad0aba)

### Atendente: 

O Atendente recebe os pedidos da Cozinha para entrega, e também fica responsável pelo cancelamento de pedidos, após ser informado de um que não pode ser concluído. 

![Captura de tela de 2024-10-30 13-42-48](https://github.com/user-attachments/assets/82cc4057-b2c3-4f5a-ac1e-ad77502c0dcf)

### Caixa:

O Caixa é o ator final do diagrama, que é responsável pelo checkout do Cliente, fazendo o fechamento dos pedidos, e finalizando o fluxo do Menus Manager.

![Captura de tela de 2024-10-30 13-43-22](https://github.com/user-attachments/assets/b0dc98e8-20ee-4243-a31d-00326a279b9a)

