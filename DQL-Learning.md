# Drop all

A. To drop all data and schema:
```
$ curl -X POST localhost:8080/alter -d '{"drop_all": true}'
```

B. To drop all data only (keep schema):
```
$ curl -X POST localhost:8080/alter -d '{"drop_op": "DATA"}'
```
# Import data

```
$ dgraph live -f 1million.rdf.gz --alpha localhost:9080 --zero localhost:5080 -c 1
```
or
```
$ docker exec -it dgraph dgraph live -f 1million.rdf.gz --alpha localhost:9080 --zero localhost:5080 -c 1
```

# Sample DQL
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

# The @normalize directive
* returns only edges listed with an alias, and
* flattens the result to remove nesting
```
{
  michael_and_pet_name(func: allofterms(name@., "Michael")) @normalize {
    name: name
    age   # this wont come out because there is no alias
    friend {
      friend_name: name
    }
  }
}
```

# Facets

```
$ curl -sH "Content-Type: application/rdf" "localhost:8080/mutate?commitNow=true" -XPOST -d $'
{
  set {
    # -- Facets on scalar predicates
    _:alice <name> "Alice" .
    _:alice <mobile> "040123456" (since=2006-01-02T15:04:05) .
    _:alice <car> "MA0123" (since=2006-02-02T13:01:09, first=true) .
  }
} | python -m json.tool
```

# Set data with json

```
{
    "set": [
        {
            "uid": "_:company1",
            "industry": "Machinery",
            "dgraph.type": "Company",
            "name": "CompanyABC"
        }
    ]
}
```