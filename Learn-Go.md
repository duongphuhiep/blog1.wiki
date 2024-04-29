## DI in GO

https://uber-go.github.io/fx/get-started/

- Question: objects life cycle (scoped, singleton..)?

## Go channel

[Why do we need nil channel?](https://go-cloud-native.com/golang/nil-channels-in-go)

* Read/Write nil channel blocked forever
* Read a closed channel returns 0 (immediately)
* Write to a closed channel panic
* nil channel will never be selected (`select case` statement)
* a closed channel, will be selected immediately, and get nil value of the channel type.
Thus may cause the other channels in the select never get selected.
