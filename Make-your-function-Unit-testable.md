```
case 1) MethodA(ObjectMockable input)		=> GOOD, this method is unit-testable
case 2) MethodB(ObjectNonMockable input)	=> BAD this method is not unit-testable
```
If you find the case (2) in your application, it is better to refactor it as following.

# Method with Mockable inputs is unit-testable

```
ObjectMockable = ObjectMutable or Interface
```

For example: you are developing the following method

```
public RefundOutput RefundOnCard(Card card)
```

You have only 2 choices for the input:

Choice 1) the input is a mutable object. It means that the Card class must to have all the getter setter, so that it can be created + manipulated easily in the test context.

```
class Card 
{
	public int Id {get; set;}
	public string CardType {get; set;}
	..
}
```

Choice 2) the input is a immutable BUT Mockable
```
interface ICard 
{
	public int Id {get;}
	public string CardType {get;}
	..
}

RefundOutput RefundOnCard(ICard card)
```
This way, you can make sure that your object card is not changed after calling `RefundOnCard` and we can still mock the ICard in the test context.

# Method with Non-Mockable inputs is not unit-testable
(Example of a BAD codes)

```
class Card 
{
	public int Id {get; private set;}
	public string CardType {get; private set;}
	..
}
public RefundOutput RefundOnCard(Card card)
```

In the test context we have no way to mock different `CardType` => There is no way we can unit-test the `RefundOnCard` function.








