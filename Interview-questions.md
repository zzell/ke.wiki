<details>
  <summary>Threads vs Goroutines</summary> 

Goroutines are user-space (green) threads conceptually similar to kernel threads manages by OS, but managed entirely by Go runtime. Initial goroutine stack takes **2KB** and it growth during runtime, they implemented in Go, faster to create, destroy, switch context. Threads are heavier, context switch takes a lot of time, and it's hard to control them.
# header
---
```
code
```
</details>

---

- [ ] CAP Theorem