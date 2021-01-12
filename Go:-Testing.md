### Benchmarks
https://dave.cheney.net/2013/06/30/how-to-write-benchmarks-in-go

```go
// from fib_test.go
func BenchmarkFib10(b *testing.B) {
        // run the Fib function b.N times
        for n := 0; n < b.N; n++ {
                Fib(10)
        }
}
```
Each benchmark must execute the code under test b.N times. The for loop in BenchmarkFib10 will be present in every benchmark function.

```sh
# run benchmarks:
go test -bench=.

# flags:
-benchmem # shows memory allocations
-benchtime=20s # b.N execution time.
-cpuprofile=cpu.out # save cpu profile
-memprofile=mem.out # save memory profile
```

By default b.N runs benchmark for one second this may be changed with `-benchtime=20s`
Methods:
- b.ResetTimer()
- b.StopTimer()
- b.StartTimer()
