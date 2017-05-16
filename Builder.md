> [GoF] "Separate the construction of a complex object from its representation so that the same construction process can create different representations." 

Esse padrão deve ser usado quando se deseja criar um objeto complexo independente das partes que compõe esse objeto e quando esse a construção desse objeto deve permitir a criação de diferentes representações do mesmo. Isso permite a criação passo a passo do objeto, uma vez que sua construção e representação estão separadas, e é justamente essa criação passo a passo que difere o Builder dos outros patterns de construção, uma vez que estes outros constroem o objeto complexo de uma só vez.

O pattern Builder é implementado através dos seguintes componentes:
* Builder: uma interface que define as partes do objeto que serão criadas por quem a implementa.
* ConcreteBuilder: uma ou mais classe(s) concreta(s) que implementa(m) a interface Builder, construindo assim cada parte do objeto como definido na interface.
* Director: classe que une as partes construídas e retorna o objeto complexo montado e construído. Pode criar mais de uma representação diferente de Builder.
* Product: classe que representa o objeto complexo a ser construído por ConcreteBuilder.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/Builder_UML_class_diagram.svg/500px-Builder_UML_class_diagram.svg.png)
