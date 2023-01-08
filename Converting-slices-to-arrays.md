## Concept

This document will cover how to convert a slice of a type into an array of the same type, containing the same data, in Go. It will cover basic concepts like *what is a slice* and *what is an array*, as well as all the nuances to using either; and lastly how to convert one into the other.

For this particular approach I will not be using the `copy(dest, src []T)` built-in function, but using the `unsafe` package to extract the backing array from a slice, instead. It is a very straight-forward process as can be seen in this document besides a few catches, of course.

Finally there is a section for benchmarks where both approaches (with using `copy()` and with pointer manipulation) to see how the approach differs from the simplest one, side by side.

This document was written with Go currently on version 1.19, on January 2023.

______________________

## Specification

### What is an array

An array in Go is a collection of items of a certain type, with a fixed-length. To quote [the Go specification document for arrays](https://go.dev/ref/spec#Array_types): 

> An array is a numbered sequence of elements of a single type, called the element type. The number of elements is called the length of the array and is never negative.
>
> The length is part of the array's type; it must evaluate to a non-negative [constant](https://go.dev/ref/spec#Constants) [representable](https://go.dev/ref/spec#Representability) by a value of type int. The length of array a can be discovered using the built-in function [len](https://go.dev/ref/spec#Length_and_capacity). The elements can be addressed by integer [indices](https://go.dev/ref/spec#Index_expressions) 0 through len(a)-1.

#### Constant values for the array size

It's important to note the part where the length of the array is a **constant int value**. This will be key later on, but it's significant to underline that constants do not work the same way as variables -- they are compiled with your code, and are immutable during runtime (they cannot change). More on constants / variables, below.

Having a constant value for the array length, in a nutshell, limits how you create arrays. The following examples **are not** possible in Go:

```go
package main

import "fmt"

func ToArr[T any](slice []T, size int) any {
	v := [size]T{}               // error: ./prog.go:8:8: invalid array length size
	copy(v[:], slice)
	return v
}

func Grow[T any](slice []T, size int) any {
	v := [len(slice) + size]T{}  // error: ./prog.go:14:8: array length len(slice) + size (value of type int) must be constant
	copy(v[:], slice)
	return v
}

func main() {
	ints := []int{1, 2, 3}
	newInts := ToArr[int](ints, 5)
	expanded := Grow[int](ints, 2)
	fmt.Printf("%v %T", expanded, expanded)
	fmt.Printf("%v %T", newInts, newInts)
}
```

#### What it means to have a fixed length

Since the length is fixed, it's impossible to add more items to an array that is already full, as it results in an index-out-of-bounds error when building the binary. Take [the following example](https://go.dev/play/p/AU6kvPWDrmu):

```go
package main

import "fmt"

func main() {
	ints := [3]int{1, 2, 3}
	ints[3] = 4
	fmt.Println(ints)
}
```

This code results in the following error when building the binary:

```
./prog.go:9:7: invalid argument: index 3 out of bounds [0:3]
```

When working with arrays, to append a value to it you would need to create a new array (of the new size); copy the previous array's contents; then modify the new index(es) with the desired values, [like this example](https://go.dev/play/p/_TtKCcBzbku):

```go
package main

import "fmt"

func main() {
	ints := [3]int{1, 2, 3}
	newInts := [5]int{}
	copy(newInts[:], ints[:])
	newInts[3] = 4
	newInts[4] = 5
	fmt.Printf("%v %T", newInts, newInts) // prints: [1 2 3 4 5] [5]int
}
```


### What is a slice

Like an array, a slice is a collection if items of a certain type, but with variable capacity. This means that the caller can use the `append([]T, ...T)` built-in function "expand" the backing array just like in the last example, while also abstracting this whole concept of having a constant int value for a capacity. To quote [the Go specification document for arrays](https://go.dev/ref/spec#Slice_types): 

> A slice is a descriptor for a contiguous segment of an underlying array and provides access to a numbered sequence of elements from that array. A slice type denotes the set of all slices of arrays of its element type. The number of elements is called the length of the slice and is never negative. The value of an uninitialized slice is nil.
>
> The length of a slice s can be discovered by the built-in function [len](https://go.dev/ref/spec#Length_and_capacity); unlike with arrays it may change during execution. The elements can be addressed by integer [indices](https://go.dev/ref/spec#Index_expressions) 0 through len(s)-1. The slice index of a given element may be less than the index of the same element in the underlying array.
>
> A slice, once initialized, is always associated with an underlying array that holds its elements. A slice therefore shares storage with its array and with other slices of the same array; by contrast, distinct arrays always represent distinct storage.
>
> The array underlying a slice may extend past the end of the slice. The capacity is a measure of that extent: it is the sum of the length of the slice and the length of the array beyond the slice; a slice of length up to that capacity can be created by [slicing](https://go.dev/ref/spec#Slice_expressions) a new one from the original slice. The capacity of a slice a can be discovered using the built-in function [cap(a)](https://go.dev/ref/spec#Length_and_capacity).

This part explains how a slice is a data structure with three elements: a pointer to the backing array containing the data in the slice, the length of the slice (how many items have been added to the slice), and the capacity of the slice (how many items the slice is able to store). Capacity in a slice is not a limitation, it is actually a threshold before a `grow` operation occurs. This `grow` operation will be similar to the example in the Arrays section, when expanding an array. It involves spawning a new array (of greater length), copying the items into it, and returning the new array. In the realm of slices, the pointer to the backing array is replaced, and the capacity updated. The length would only grow as the caller added items into the slice.

Go makes it all so simple in the context that it is a statically-typed programming language. This amount of flexibility under-the-hood is truly appreciated when you dive into it.

#### How does it break down?

For this, it's great to refer the [*Go Slices intro* blog post](https://go.dev/blog/slices-intro). It explains exactly how these concepts work (with images!) in-depth.

Besides this document, it's great to look at Go's source code for the slices definition, in [`src/runtime/slice.go`](https://github.com/golang/go/blob/master/src/runtime/slice.go#L15-L19); which is showing this exact representation:

```go
type slice struct {
	array unsafe.Pointer
	len   int
	cap   int
}
```
