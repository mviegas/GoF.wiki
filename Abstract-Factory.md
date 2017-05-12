> [GoF] 
> "Provide an interface for creating families of related or dependent objects without specifying their concrete classes."

Como enunciado, o pattern Abstract Factory tem como objetivos tornar a aplicação independente de como seus objetos são criados e tornar a comum criação de de objetos diferentes, porém dependentes ou relacionados entre si.

Benefícios do uso deste pattern são:
* Desacoplamento do código, centralizando a criação de objetos em um único lugar e tirando essa responsabilidade da aplicação, o que também facilita refactoring

* Centralizar a criação de famílias de objetos relacionados

* Criação de Mocks para execução de testes unitários

Pode ser usado como exemplo deste pattern, uma Factory para conexões com bancos de dados _[(ver código)]()_.

**Importante**: o termo *abstract* faz referência ao uso de abstração através de uma interface, e não ao uso de uma classe abstrata, embora classes abstratas possam ser usadas para facilitar a implementação.