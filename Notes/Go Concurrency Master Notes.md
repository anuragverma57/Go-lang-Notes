# Go Concurrency Master Notes (Goroutines + Channels + Node Comparison)

---

# 🧠 1. Core Mental Model

* **Goroutine** → lightweight concurrent function
* **Channel** → communication pipe between goroutines

> Goroutines do the work, channels move the data

---

# ⚙️ 2. Goroutines

```go
go myFunction()
```

### Key Points:

* Extremely lightweight (~2KB)
* Managed by Go runtime (not OS directly)
* Can scale to 100k+

### Scheduler (M:N Model):

* Many goroutines → few OS threads
* Uses multiple CPU cores automatically

---

# 📡 3. Channels

```go
ch := make(chan int)
```

### Send / Receive:

```go
ch <- 10   // send
val := <-ch // receive
```

---

# 🔁 4. Unbuffered Channels

```go
ch := make(chan int)
```

### Behavior:

* Send blocks until receive
* Receive blocks until send

👉 Synchronous communication

---

# 📦 5. Buffered Channels

```go
ch := make(chan int, 2)
```

### Behavior:

* Can store values
* Blocks only when buffer is full

---

# ⚠️ 6. Deadlocks

```go
ch := make(chan int)
ch <- 10
```

❌ No receiver → deadlock

Rule:

> Every send must have a receive

---

# 🔄 7. Looping over Channels

```go
for val := range ch {
    fmt.Println(val)
}
```

* Runs until channel is closed

```go
close(ch)
```

---

# ⚠️ Rules:

* Only sender should close
* Don’t send after closing

---

# 🔀 8. Select (Multiplexing)

```go
select {
case val := <-ch1:
case val := <-ch2:
}
```

### Use cases:

* Multiple inputs
* Timeout

```go
select {
case <-ch:
case <-time.After(2 * time.Second):
}
```

---

# 🧵 9. Basic Concurrent Example

```go
func fetchUser(id int, ch chan string) {
    time.Sleep(2 * time.Second)
    ch <- fmt.Sprintf("User %d", id)
}

func main() {
    ch := make(chan string)

    go fetchUser(1, ch)
    go fetchUser(2, ch)
    go fetchUser(3, ch)

    for i := 0; i < 3; i++ {
        fmt.Println(<-ch)
    }
}
```

---

# 🧠 10. Concurrency vs Parallelism

| Concept     | Meaning                             |
| ----------- | ----------------------------------- |
| Concurrency | Multiple tasks managed together     |
| Parallelism | Tasks run at same time on CPU cores |

### Node.js:

* Concurrent ✅
* Parallel ❌ (default)

### Go:

* Concurrent ✅
* Parallel ✅

---

# ⚡ 11. Node.js Comparison

### Sequential:

```js
await A
await B
```

### Concurrent:

```js
await Promise.all([A, B])
```

### Important:

* Works only for async (I/O)
* Not for CPU work

---

# ❗ 12. CPU-bound vs I/O-bound

| Type                      | Behavior     |
| ------------------------- | ------------ |
| I/O (API, DB, setTimeout) | Non-blocking |
| CPU (loops, heavy calc)   | Blocking     |

---

# 🚨 13. Key Misconceptions

### ❌ async/await = parallel → WRONG

### ❌ Promise.all = parallel → WRONG

> They only help with non-blocking tasks

---

# ⚡ 14. Why Node Fails for CPU Tasks

* Single thread
* Blocking code stops everything

```js
while(true) {}
```

---

# 🚀 15. Why Go Wins

```go
go taskA()
go taskB()
```

* Runs on multiple cores
* True parallelism

---

# 🔧 16. Concurrency Patterns

## Worker Pool

* Multiple workers process jobs

## Fan-out / Fan-in

* Fan-out → distribute work
* Fan-in → collect results

---

# ⚠️ 17. Common Mistakes

* Goroutine leaks
* Deadlocks
* Closing channel twice
* Sending to closed channel

---

# 🧠 18. Final Mental Models

### Go:

> Many workers doing work in parallel

### Node:

> One worker juggling tasks quickly

---

# 🔥 19. Golden Rules

* Goroutines are cheap → use freely
* Channels synchronize → avoid shared memory
* CPU work needs parallelism
* Async ≠ parallel

---

# 🧠 FINAL TAKEAWAY

> Concurrency is about managing tasks
> Parallelism is about executing tasks simultaneously

> Go gives both
> Node gives concurrency only (by default)

---

# 📌 Revision Cheatsheet

* go func() → start goroutine
* ch <- → send
* <-ch → receive
* make(chan T) → create channel
* close(ch) → close channel
* select {} → wait on multiple channels

---

End of Notes 🚀
