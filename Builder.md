> [GoF] "Separate the construction of a complex object from its representation so that the same construction process can create different representations." 

Esse padrão deve ser usado quando se deseja criar um objeto complexo independente das partes que compõe esse objeto e quando esse a construção desse objeto deve permitir a criação de diferentes representações do mesmo. Isso permite a criação passo a passo do objeto, uma vez que sua construção e representação estão separadas, e é justamente essa criação passo a passo que difere o Builder dos outros patterns de construção, uma vez que estes outros constroem o objeto complexo de uma só vez.

O pattern Builder é implementado através dos seguintes componentes:
* Builder: uma interface que define as partes do objeto que serão criadas por quem a implementa.
* ConcreteBuilder: uma ou mais classe(s) concreta(s) que implementa(m) a interface Builder, construindo assim cada parte do objeto como definido na interface.
* Director: classe que une as partes construídas e retorna o objeto complexo montado e construído. Pode criar mais de uma representação diferente de Builder.
* Product: classe que representa o objeto complexo a ser construído por ConcreteBuilder.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/Builder_UML_class_diagram.svg/500px-Builder_UML_class_diagram.svg.png)

### Observações Importantes

 * _Builder vs Abstract Factory_: Enquanto o pattern Builder foca em construir um objeto complexo passo-a-passo, o pattern Abstract Factory foca em padronizar a construção de uma família de objetos relacionados ou dependentes entre si, sejam estes simples ou complexos. O Builder retorna o objeto construído como um produto de vários passos, já o Abstract Factory retorna o objeto construído imediatamente.

### Exemplo

Uma lanchonete do tipo fast-food que vende três tipos de menus (bebida, prato principal, acompanhamento e sobremesa)de refeição: um combo infantil, um combo "saudável" e um combo principal. Nesse caso foi criada uma interface IComboBuilder que exerce o papel de _Builder abstrato_ e especifica que as mesmas partes dos combos devem ser montadas para todo Combo que for pedido. 

```c#
public interface IComboBuilder
{
    Combo Combo { get; set; }

    void AddDrink();

    void AddMainDish();

    void AddSideDish();

    void AddDessert();
}
```

Como _Builders concretos_ existem o MainComboBuilder, o HealthyComboBuilder e o ChildComboBuilder, que são responsáveis por construir cada tipo de Combo. 


```c#
public class ChildComboBuilder : IComboBuilder
{
    public Combo Combo { get; set; }

    public ChildComboBuilder()
    {
        Combo = new Combo("Child Combo");
    }

    public void AddDrink()
    {
        Combo.Drink = DrinkEnum.OrangeJuice;
    }

    public void AddMainDish()
    {
        Combo.MainDish = MainDishEnum.ChickenNuggets;
    }

    public void AddSideDish()
    {
        Combo.SideDish = SideDishEnum.Fries;
    }

    public void AddDessert()
    {
        Combo.Dessert = DessertEnum.IceCream;
    }
}
```

O _Product_ é o Combo que for construído e o _Director_ é um Waiter que efetua o pedido.

```c#
public class Waiter
{
    public void OrderCombo(IComboBuilder builder)
    {
        builder.AddDrink();
        builder.AddMainDish();
        builder.AddSideDish();
        builder.AddDessert();
    }
}

public class Combo
{
    private string _name;

    public Combo(string name)
    {
        _name = name;
    }

    public override string ToString()
    {
        return _name;
    }

    public DrinkEnum Drink { get; set; }
    public MainDishEnum MainDish { get; set; }
    public SideDishEnum SideDish { get; set; }
    public DessertEnum Dessert { get; set; }
}
```

Finalmente, quem for efetuar o pedido necessita apenas passar o _Builder_ correspondente ao combo do pedido para o _Director_ e este saberá executar o pedido conforme solicitado.

```c#
public Combo PlaceOrder(string input)
{
    Waiter waiter = new Waiter();
    IComboBuilder builder;

    if (input == "M")
    {
        builder = new MainComboBuilder();
        waiter.OrderCombo(builder);
        return builder.Combo;
    }
    else if (input == "C")
    {
        builder = new ChildComboBuilder();
        waiter.OrderCombo(builder);
        return builder.Combo;
    }
    else if (input == "H")
    {
        builder = new HealthyComboBuilder();
        waiter.OrderCombo(builder);
        return builder.Combo;
    }

    return null;
}
```
[Código completo do exemplo neste link.](https://github.com/mviegas/GoF/tree/master/MateusViegas.GoF/2%20-%20Builder)
