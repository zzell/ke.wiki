### Reflection: Rules of usage, reflect.Type, reflect.Value, Struct tags
https://blog.golang.org/laws-of-reflection\
https://github.com/golang/go/blob/master/src/reflect/type.go

1) Reflection goes from interface value to reflection object.
2) Reflection goes from reflection object to interface value.
3) To modify a reflection object, the value must be settable.
Settable value - pointer value.

Reflection in computing is the ability of a program to examine its own structure, particularly through types.
A variable of interface type stores a pair: the concrete value assigned to the variable, and that value's type descriptor. To be more precise, the value is the underlying concrete data item that implements the interface and the type describes the full type of that item.

```go
func TypeOf(i interface{}) Type
func ValueOf(i interface{}) Value
```

`reflect.Type` and `reflect.Value` are interfaces describing type and value of interface.
These two are just examining interface's descriptor `itab *itable` to find out the underlying
type and it's value. Passing non-interface value to these function just converts them to 
empty `interface{}`.
