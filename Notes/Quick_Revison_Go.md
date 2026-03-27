# Go (Golang) Quick Revision Notes 🚀

> Designed for a Node.js developer transitioning to Go

---

## 1. Introduction to Go

* Compiled, statically typed language
* Built for performance & concurrency
* No runtime like Node.js (no V8, no event loop abstraction)

👉 **Node.js vs Go**

* Node: Interpreted (JIT via V8)
* Go: Compiled to binary → faster startup, no runtime dependency

---

## 2. Basic Structure

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello World")
}
```

👉 Like Node:

```js
console.log("Hello World")
```

---

## 3. Variables & Types

### Declaration

```go
var name string = "Anurag"
age := 24
```

👉 Node Equivalent:

```js
let name = "Anurag"
const age = 24
```

### Types

* int, float64, bool, string

👉 Go is **strictly typed**, unlike JS

---

## 4. Zero Values

Go assigns default values:

* int → 0
* string → ""
* bool → false

👉 JS: `undefined`
👉 Go: predictable defaults (safer)

---

## 5. Functions

```go
func add(a int, b int) int {
    return a + b
}
```

👉 JS:

```js
function add(a, b) {
  return a + b
}
```

### Multiple Return Values

```go
func divide(a, b int) (int, int) {
    return a / b, a % b
}
```

👉 No direct JS equivalent (closest: object return)

---

## 6. Control Flow

### If

```go
if x > 10 {
    fmt.Println("Big")
}
```

### For (only loop in Go)

```go
for i := 0; i < 5; i++ {
    fmt.Println(i)
}
```

👉 No `while` / `do-while`

---

## 7. Arrays & Slices

### Array (fixed)

```go
var arr [3]int = [3]int{1,2,3}
```

### Slice (dynamic)

```go
nums := []int{1,2,3}
nums = append(nums, 4)
```

👉 Node Equivalent:

```js
let nums = [1,2,3]
nums.push(4)
```

👉 Slice = Go's version of JS arrays (most used)

---

## 8. Maps (Objects in JS)

```go
m := map[string]int{
    "a": 1,
    "b": 2,
}
```

👉 JS:

```js
let obj = { a:1, b:2 }
```

---

## 9. Pointers (Important 🔥)

```go
x := 10
p := &x
fmt.Println(*p)
```

👉 JS has no pointers
👉 Closest: references (objects)

---

## 10. Structs (Classes alternative)

```go
type User struct {
    Name string
    Age  int
}

u := User{Name: "Anurag", Age: 24}
```

👉 JS:

```js
class User {
  constructor(name, age) {
    this.name = name
    this.age = age
  }
}
```

---

## 11. Methods

```go
func (u User) greet() string {
    return "Hello " + u.Name
}
```

👉 Similar to class methods in JS

---

## 12. Interfaces (VERY IMPORTANT)

```go
type Speaker interface {
    Speak() string
}
```

👉 Go uses **implicit implementation**
👉 JS: Duck typing

---

## 13. Error Handling

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a/b, nil
}
```

👉 Node:

```js
try {
  // code
} catch(e) {}
```

👉 Go avoids exceptions → uses explicit error returns

---

## 14. Goroutines (Concurrency 🔥)

```go
go func() {
    fmt.Println("Running async")
}()
```

👉 Node:

* async/await
* event loop

👉 Go:

* true concurrency (lightweight threads)

---

## 15. Channels (Communication)

```go
ch := make(chan int)

go func() {
    ch <- 10
}()

val := <-ch
```

👉 Node Equivalent:

* Promises / event emitters

👉 Go: safer concurrency (no shared memory issues)

---

## 16. Packages & Modules

```go
import "fmt"
```

👉 Node:

```js
const express = require('express')
```

---

## 17. Defer (Unique Feature)

```go
defer fmt.Println("Executed at end")
```

👉 Node equivalent: finally block

---

## 18. Concurrency Patterns

### Worker Pool (important for backend)

* Use goroutines + channels

👉 Node:

* handled by event loop

👉 Go:

* manually design concurrency patterns

---

## 19. Memory Management

* Automatic (Garbage Collection)
* No manual free like C

👉 Similar to Node.js

---

## 20. HTTP Server (Backend)

```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello"))
})

http.ListenAndServe(":8080", nil)
```

👉 Node:

```js
app.get('/', (req,res)=> res.send('Hello'))
```

---

## 21. Key Differences Summary

| Feature        | Go         | Node.js    |
| -------------- | ---------- | ---------- |
| Typing         | Static     | Dynamic    |
| Concurrency    | Goroutines | Event Loop |
| Performance    | High       | Medium     |
| Error Handling | Explicit   | Exceptions |

---

## 22. What to Focus for Interviews 🚀

* Goroutines & Channels
* Interfaces
* Error Handling
* Slices vs Arrays
* Structs & Methods
* Concurrency patterns

---

## 23. Mental Model (IMPORTANT)

👉 Think Go like:

* "C + Java simplicity + Node async"

👉 Golden Rule:

> Don't think async = event loop (Node)
> Think async = parallel execution (Go)

---

## 24. Quick Tips

* Prefer slices over arrays
* Always handle errors
* Use interfaces for abstraction
* Avoid overusing goroutines

---

## Done ✅

You are now ready for:

* Backend development in Go
* System design interviews
* Switching from Node → Go smoothly
