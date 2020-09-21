https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part2.html \
https://www.youtube.com/watch?v=YHRO5WQGh0k&ab_channel=GopherAcademy

```
There are hardware threads and software threads.

+ Software threads are threads of execution managed by the operating system.
+ Hardware threads are a feature of some processors that allow better utilisation 
  of the processor under some circumstances. They may be exposed to/by the operating 
  system as appearing to be additional cores ("hyperthreading").
```

If processor has multiple hardware threads per physical core (Hyper-Threading), each hardware thread will be presented to Go program as a virtual core. Go Scheduler operates many OS threads, it can create and decide how to use them. But it can asynchronously run no more threads than virtual cores.

```
When goroutine makes synchronous syscall, OS blocks that thread.
```

- **Context-Switch** - pulling executing goroutine/thread off the core and replacement it with runnable goroutine/thread \
- **Runqueue** - local per-thread (but there is global as well) **FIFO** queue of waiting goroutines. Global runqueue has low priority and it's checked by threads less frequently than local queues. Scheduler detects CPU-Bound goroutines and puts them to global queue. \
- **Parking** - "caching" of empty threads for future using to avoid destruction and creation of new threads since thats expensive operation. \
- **Handoff** - transferring of blocked by IO-Bound operation thread's runqueue to other thread (parked or new). \
- **Work Stealing** - if thread has empty queue but there is idle goroutines in other queues it picks goroutine from random runqueue.

```
If thread has no job, OS will context-switch it off the Core.
```

When Goroutine_1 makes synchronous syscall it's **Thread_1 being blocked by the OS**, at this point, Scheduler detaches Thread_1 from the P with the blocking Goroutine_1 still attached. Then Scheduler brings in another Thread_2 (parked or new), transfers runqueue from old Thread to the new one (**handoff**), and picks next Goroutine_2 from the queue (**work-stealing**). When blocking syscall is finished, previous Goroutine_1 can move back into the runqueue (to the very end (FIFO)). Thread_1 is going to park. [Thread_2 replaces Thread_1].