## DI in GO

https://uber-go.github.io/fx/get-started/

* (+) non-instrusive drop-in: use or remove the library on exising codes codes requires zero or minimal refactor / changes
* (+) very popular
* (+) support multi-implementation, decorator, module..
* (-) singleton only, transient injection not possible

https://github.com/golobby/container/

* (-) do not support multi-implementation (the last registered implementation takes precedent)
* (-) instrusive integration / tightly coupled library: use or remove the library on exising codes requires refactor/changes
  * binding requires adding specialize constructor which return the Abstraction
  * auto-wiring (aka `Fill` requires adding `container` tag to the existing codes)
* (-) nobody answer question on github repo

https://github.com/samber/do

* (+) benefit from Go generics
* (+) non instrusive integration is possible (the provider will be quite verbose in this case)
  * otherwise: instrusive integration / tightly coupled library: adding specialized constructor which take "do.injector" as input
  * automatic wiring requires adding tag `do:""` to the struct
* (+) support transient
* (-) multi-implementation injection is not possible (a random matching will be choosen)
  * (+) [this feature is on the way to V2](https://github.com/samber/do/pull/45)
* (-) development seem not very active

## Go channel

[Why do we need nil channel?](https://go-cloud-native.com/golang/nil-channels-in-go)

* Read/Write nil channel blocked forever
* Read a closed channel returns 0 (immediately)
* Write to a closed channel panic
* nil channel will never be selected (`select case` statement)
* a closed channel, will be selected immediately, and get nil value of the channel type.
Thus may cause the other channels in the select never get selected.

## Use structured concurency

<https://github.com/sourcegraph/conc>

## Guarantee that a struct implements interfaces as in C#

```go
type SomeInterface interface {  
    Method()  
}
type Implementation struct{}

func (*Implementation) Method() { fmt.Println("Hello, World!") }

var _ SomeInterface = (*Implementation)(nil) // won't compile if missing implementation
```

## Test cases

```go
package main
import "testing"

func TestToSnakeCase(t *testing.T) {  
    type testCase struct {  
        description string  
        input       string  
        expected    string  
    }

    testCases := []testCase{  
        {  
            description: "empty string",  
            input:       "",  
            expected:    "",  
        }
    }

    for _, tc := range testCases {  
        t.Run(tc.description, func(t *testing.T) {  
            actual := ToSnakeCase(tc.input)  
            if actual != tc.expected {  
                t.Errorf("expected %s, got %s", tc.expected, actual)  
            }  
        })  
    }  
}
```

## Projects layout

<https://github.com/golang-standards/project-layout/>

## Redacting sensitive log data

<https://betterstack.com/community/guides/logging/logging-in-go/#hiding-sensitive-fields-with-the-logvaluer-interface>

