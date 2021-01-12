# Scheduler

https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part2.html \
https://www.youtube.com/watch?v=YHRO5WQGh0k&ab_channel=GopherAcademy

### Threads vs Goroutines
Goroutines are user-space (green) threads (coroutines) conceptually similar to kernel threads manages by OS,
but managed entirely by Go runtime and run on top of the OS Threads. Initial goroutine stack takes **2KB** and 
it growth during runtime, they implemented in Go, faster to create, destroy, switch context. Threads are heavier, context 
switch takes a lot of time, it's hard to control them and communicate.

### OS Threads
Every running program creates a Process and each Process is given an initial Thread. 
Threads have the ability to create more Threads. All these different Threads run 
independently of each other and scheduling decisions are made at the Thread level, 
not at the Process level. Threads can run concurrently (each taking a turn on an 
individual core), or in parallel (each running at the same time on different cores).

**Thread states:**
- **Waiting**: The Thread is stopped and waiting for something in order to continue (disk, network), 
the operating system (system calls) or synchronization calls (atomic, mutexes).
- **Runnable:** The Thread wants time on a core, so it can execute its assigned machine instructions.
- **Executing**: The Thread has been placed on a core and is executing its machine instructions.

### OS Scheduler
> Context switch is heavy operation

The physical act of swapping Threads on a core is called a ***context switch***. 
A context switch happens when the scheduler pulls an Executing thread off a core and replaces 
it with a **Runnable** Thread. The Thread that was selected from the run queue moves into 
an **Executing** state. The Thread that was pulled can move back into a **Runnable** state 
(if it still has the ability to run), or into a **Waiting** state (if was replaced because 
of an IO-Bound type of request).

> *If I used 2 Threads per core, it took longer to get all the work done, because I had idle time 
> when I could have been getting work done. If I used 4 Threads per core, it also took longer, 
> because I had more latency in context switches. The balance of 3 Threads per core, for whatever 
> reason, always seemed to be the magic number on NT.*

### Go Scheduler
Scheduler is the orchestrator of Go programs.

- **P** - logical processors (equals to virtual cores).
- **M** - machine. Every P is assigned an OS Thread (“M”). This Thread is still managed 
by the OS and the OS is still responsible for placing the Thread on a Core for execution. 
- **G** - goroutine.

During execution, threads might be assigned from one core to another, for example during IO-Bound operation 
(disc, network) thread goes from Executing to Waiting state, so all goroutines in queue are blocked. 
In this case Scheduler unassigns these goroutines from current thread, and processor (P) and it's queue is 
moved to another OS Thread.

```
When goroutine makes synchronous syscall, OS blocks that thread.
```

Scheduler actions:
- **Context-Switch** - pulling executing goroutine/thread off the core and replacement it with runnable goroutine/thread
- **Runqueue** - local per-thread (but there is a global as well) **FIFO** queue of waiting goroutines. 
Global runqueue has low priority and it's checked by threads less frequently than local queues. Scheduler 
detects CPU-Bound (those with heavy executions) goroutines and puts them to the global queue.
- **Parking** - "caching" of empty threads for future using to avoid destruction and creation of new threads since thats expensive operation.
- **Handoff** - transferring of blocked by IO-Bound operation thread's runqueue to other thread (parked or new).
- **Work Stealing** - if thread has empty queue but there is idle goroutines in other queues it picks goroutine from random runqueue.

```
If thread has no job, OS will context-switch it off the Core.
```

When Goroutine_1 makes synchronous syscall it's **Thread_1 being blocked by the OS**, at this point, Scheduler 
detaches Thread_1 from the P with the blocking Goroutine_1 still attached. Then Scheduler brings in another Thread_2 
(parked or new), transfers runqueue from old Thread to the new one (**handoff**), and picks next Goroutine_2 from 
the queue. When blocking syscall is finished, previous Goroutine_1 can move back into the runqueue 
(to the very end (FIFO)). Thread_1 is going to park. [Thread_2 replaces Thread_1].

Scheduler has global runqueue in addition to distributed queues, this runqueue is low-proirity and it's checked
by threads less frequently than local queues, before thread is going to park, it does "spin" - it's checking global 
queue, attempt to run GC tasks, and work-steal.
