```
{
  q(func: allofterms(name@., "Michael")) {
    name
    age
    friend(orderasc: age, offset: 1, first: 2) @filter(ge(age, 27) AND le(age, 48)) {
      name@.
      age
    }
    count(friend) @filter(between(age, 27, 48))
  }
}

{
  lots_of_friends(func: ge(count(friend), 2)) {
    name@.
    age
    friend {
      name@.
    }
  }
}
```