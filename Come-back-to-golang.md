
In 2018, I tried Golang - the rising star, there are many things I love about this language but in the end, I did not go all out. Here are some dissatisfaction which prevented me to promote Go as my first class programming language (in 2018)

## Ugly codes: too verbose

You often have to type codes than other languages to do the same thing. The main reasons are
  * The language is minimalist, no sugar syntax
  * Missing generics Support
  * Error Handling: error as a value so codes are usually bloat with `if err != nil {..}`

Ironically all of these things are what Go developers are proud about..
 * The language is keep minimalist, no sugar syntax => any developer can quickly learn the language and be productive in a very short time.
 * Missing generics Support => there was no reason for support Generics and we can use the powerful `go generate` instead
 * Error as a normal return value which should always be handle properly

## Scare driver support

Prior 2018, you won't have the driver of mongodb for Go, not only mongodb, there was not much support for go for everything I needed: ORM, database scaffolding tools, swagger, prometheus..

## GOPATH and GOROOT and dependencies management

Go was really bad at this. Before "go mod", .

