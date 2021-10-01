## Cenário de Negócio
 - O mercado de aluguel de livros atualmente está sob demanda, já que somente existem serviços de alto porte para compras de livros, não aluguel. O aluguel de livros é mais benéfico para o mercado porque economizamos papel de impressão de livros, o valor de compra é mais alto que o de aluguel, e expandimos o conhecimento que os livros podem passar para muito mais pessoas. 

## Fronteiras do Negócio
 - O locador cadastra um livro para alugar, o cliente pode alugar este livro e enviamos para a casa dele, através de uma transportadora.

## Atividades de Negócio
 - A empresa será uma intermediária, para quem tem livros para alugar, e quem deseja alugar estes livros.
 - O locador poderá cadastrar livros, escolher o preço do aluguel, e alugar.
 - O cliente terá os livros disponíveis para alugar, e poderá realizar tal ato.

## Informações de Entrada e Saída
 - **Fluxograma da interface do locador:**

 ![Fluxograma da interface do locador](https://github.com/pedrobarretto/BOP-Inc/blob/main/fluxograma-locador.jpeg?raw=true)

 - **Fluxograma da interface do cliente:**

![Fluxograma da interface do cliente](https://github.com/pedrobarretto/BOP-Inc/blob/main/fluxograma-cliente.png?raw=true)

 - **Fluxograma da devolução:**

![Fluxograma da devolução](https://github.com/pedrobarretto/BOP-Inc/blob/main/fluxograma-devolucao.jpeg?raw=true)

## Caso de Uso
![Caso de Uso do negócio](https://github.com/pedrobarretto/BOP-Inc/blob/main/Caso%20de%20Uso.PNG?raw=true)

**Dicionário de dados:**
- **Atores:**
   - _**Cliente:**_ Responsável por alugar um livro do catálogo e, ao fim do período de aluguel, terá que devolvê-lo diretamente ao transporte.
   - _**Empresa:**_ Age como intermediário no negócio: ela recebe a notificação do pedido, analisa seu pagamento (para aprovar ou recusar) e, quando acaba o período de aluguel, notifica o cliente sobre a obrigação de devolver o livro.
   - _**Locador:**_ É ele quem irá disponibilizar seu livro para aluguel no catálogo.
   - _**Transporte:**_ Sua responsabilidade é transportar o livro de um local a outro, de acordo com o que lhe for notificado.
- **Usos:**
   - _**Aluga livro:**_ O cliente escolhe um livro disponível no catálogo para alugar por um período de tempo.
   - _**Recebe pedido:**_ A empresa recebe notificação da escolha do livro que foi solicitado para aluguel e começa a análise das informações para possibilitar o aluguel.
   - _**Notifica devolução:**_ Com o fim do período de aluguel, a empresa notifica o cliente sobre a obrigatoriedade de devolver o livro diretamente ao transporte.
   - _**Processa pagamento:**_ Analisa a forma de pagamento para aprovar ou recusar o pedido.
   - _**Disponibiliza livro:**_ O locador cria a oferta de seu livro para ser adicionado ao catálogo e um cliente poder alugá-lo.
   - _**Entrega livro:**_ Primeiro, o transporte leva o livro do locador para o cliente e, após algum tempo, tem que buscar o livro no cliente para levar ao locador de volta.

## Diagrama de Classe de Domínio

![Diagrama de Classe de Domínio](https://github.com/pedrobarretto/BOP-Inc/blob/main/DiagramaDeClasse.png?raw=true)