> [GoF] 
> "Provide an interface for creating families of related or dependent objects without specifying their concrete classes."

Como enunciado, o pattern Abstract Factory tem como objetivos tornar a aplicação independente de como seus objetos são criados e tornar a comum criação de de objetos diferentes, porém dependentes ou relacionados entre si.

Benefícios do uso deste pattern são:
* Desacoplamento do código, centralizando a criação de objetos em um único lugar e tirando essa responsabilidade da aplicação, o que também facilita refactoring

* Centralizar a criação de famílias de objetos relacionados

* Criação de Mocks para execução de testes unitários

Código de exemplo _[aqui](https://github.com/mviegas/GoF/tree/master/MateusViegas.GoF/AbstractFactory)_.

**Importante**: o termo *abstract* faz referência ao uso de abstração através de uma interface, e não ao uso de uma classe abstrata, embora classes abstratas possam ser usadas para facilitar a implementação.

A implementação desse pattern faz referência direta ao conceito de injeção de dependências (DI), uma vez que a classe cliente possuirá a referência apenas à interface da factory. Dessa forma, a instanciação dos objetos será feita por um objeto resolvido em tempo de execução.