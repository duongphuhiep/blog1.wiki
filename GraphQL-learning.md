# Product, User, Review

```graphql
type Product  {
	productID: ID! 
	name: String @search(by:[term]) 
	reviews: [Review] @hasInverse(field:about) 
}

type Customer  {
	username: String! @search(by:[hash,regexp]) @id
	reviews: [Review] @hasInverse(field:by) 
}

type Review  {
	id: ID! 
	about: Product! 
	by: Customer! 
	comment: String @search(by:[fulltext]) 
	rating: Int @search 
}
```