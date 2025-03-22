# Principle of the ReflectValue

I reflect on a structure and give it a new meaning.

1. the name of a struct for a process model can be multi-layered in its meaning, i.e. by the choice of words, by the arrangement of the words and by the difference between upper and lower case.

2. each model is an instance in which the values correspond to the current processing status.

```bash
package main

import (
	"fmt"
	"reflect"
)

type MyModel struct{}

type ReflectValue struct {
	Name     string
	Instance reflect.Value
}

func NewReflectValue(model any) *ReflectValue {

	typeOf := reflect.TypeOf(model)

	return &ReflectValue{
		Name:     typeOf.Name(),
		Instance: reflect.New(typeOf).Elem(),
	}

}

func main() {
	result := NewReflectValue(MyModel{})
	fmt.Printf("%+v", result)
}

```

The field Instance in the ReflectValue structure is a copy of the original model. 

