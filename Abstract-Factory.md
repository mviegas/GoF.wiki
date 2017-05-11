# Abstract Factory

> [GoF] 
> "Provide an interface for creating families of related or dependent objects without specifying their concrete classes."

Como enunciado, o pattern Abstract Factory tem como objetivos tornar a aplicação independente de como seus objetos são criados e tornar a comum criação de de objetos diferentes, porém dependentes ou relacionados entre si.

Um dos benefícios desse pattern é o desacoplamento de código e o isolamento de classes concretas, de modo a facilitar tarefas como testes e refactoring. 

Pode ser usado como exemplo deste pattern, uma Factory para conexões com bancos de dados. _[Ver código]()_