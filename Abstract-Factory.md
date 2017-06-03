### Definição
> "Fornecer uma interface para criação de famílias de objetos relacionados ou dependentes sem especificar suas classes concretas" [GoF] 

### Estrutura

![](https://www.l2f.inesc-id.pt/~david/wiki/pt/images/thumb/a/a6/Abstract-factory-dpcd.png/700px-Abstract-factory-dpcd.png)

* _Factory abstrata_: interface ou classe abstrata utilizada para definir as operações que fabricam produtos abstratos.
* _Factory concreta_: objeto com implementação das operações definidas na factory abstrata.
* _Produto abstrato_: interface ou classe abstrata para definir um produto comum.
* _Produto concreto_: objeto que implementa o produto abstrato e que será criado pela factory concreta correspondente.
* _Cliente_: usa a abstração de factory.

### Exemplo

Um restaurante que vende refeições prontas e oferece apenas dois tipos de refeição: uma refeição básica, com refrigerante, cheeseburguer e sundae, e uma refeição saudável, com suco, sanduíche de frango e porção de salada de frutas. As refeições servidas são fixas, ou seja, não é permitido alterar nada, e são compostas por um sanduíche, uma sobremesa e uma bebida.

Podemos abstrair o processo de fabricação dessas refeições através deste pattern:

1. Deve-se criar uma factory abstrata de Refeição.
2. A factory abstrata terá métodos para fabricar uma bebida, um sanduíche e uma sobremesa.
3. Bebida, sanduíche e sobremesa são produtos abstratos. Refrigerante e suco, por exemplo, são produtos concretos do tipo Bebida.
4. Também deve-se criar duas factories concretas, uma para a refeição do tipo saudável e outra para a refeição do tipo básica, que implementarão cada uma a factory abstrata corespondente.

Código de exemplo completo _[aqui](https://github.com/mviegas/GoF/tree/master/MateusViegas.GoF/AbstractFactory)_.

### Vantagens

_Isolamento de classes concretas_: a responsabilidade de criação está encapsulada na factory, de forma que o cliente manipula instâncias através das classes abstratas e está isolado da implementação.

_Facilidade na troca de famílias de produtos_: a factory concreta só aparece no código no lugar onde é instanciada. Dessa forma, fica fácil mudar a factory concreta que a aplicação usa como também trocar toda uma família de produtos.

_Maior consistência de produtos_: os produtos de uma família são projetados para serem usados somente naquela família, o que é facilitado neste pattern.

### Desvantagens

_Dificuldade de suportar novos tipos de produtos_: a factory abstrata fixa o conjunto de produtos que serão criados, de forma que a inclusão de um novo produto torna necessário estender a factory abstrata, o que envolve mudar todas as classes que herdam dela. Contudo, isso pode ser contornado em linguagens com tipos dinamicamente definidos, como tipos genéricos em C#.
