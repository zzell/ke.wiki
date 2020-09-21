https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part2.html \
https://www.youtube.com/watch?v=YHRO5WQGh0k&ab_channel=GopherAcademy

- **P** - Processor (represents virtual core)
- **M** - Machine (OS Thread)
- **G** - Goroutine

**Thread states:**
- **Waiting**: The Thread is stopped and waiting for something in order to continue - disk, network, system calls or synchronization calls (atomic, mutexes).
- **Runnable**: The Thread wants time on a core so it can execute its assigned machine instructions.
- **Executing**: The Thread has been placed on a core and is executing its machine instructions.

**Runqueue** - local per-thread (but there is global as well) **FIFO** queue of waiting goroutines. Global runqueue has low priority and it's checked by threads less frequently than local queues. Scheduler detects CPU-Bound goroutines and puts them to global queue. \
**Parking** - "caching" of empty threads for future using to avoid destruction and creation of new threads since thats expensive operation. \
**Spin** - before parking thread checks global queue, attempts to run GC tasks and work-steal. \
**Handoff** - transferring of blocked by IO-Bound operation thread's runqueue to other thread (parked or new). \
**Work Stealing** - if thread has empty queue but there is idle goroutines in other queues it picks goroutine from random runqueue.

***

During execution thread's state might be changed, for example during IO-Bound operation thread goes from Executing to Waiting state, so all goroutines in runqueue are blocked. In such case Scheduler performs **handoff** - transfers blocked thread's runqueue to another thread. If there are parked threads it wakes them up and give them the runqueue. If there is no have parked threads - Scheduler starts a thread. 

There is runq for each thread, if thread has empty queue, but there is work (idle goroutine) in some other queue it performs "work stealing"  - picks another random runqueue and steals idle goroutine from it. 