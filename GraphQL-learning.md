# Sample: Product, User, Review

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

# Sample: Person, Post, Comment

```graphql
type Person {
  username: String!
  likedPost: [Post]
  likesComments: [Comment]
  authoredPosts: [Post]
  authoredComments: [Comment]
}

type Post {
  id: ID
  title: String!
  date: DateTime!
  author: Person!
  comments: [Comment]
  likedBy: [Person]
}

type Comment {
  id: ID
  text: String!
  datetime: DateTime!
  author: Person!
  onPost: Post
  replyTo: Comment
  hasReplies: [Comment]
  likedBy: [Person]
}
```