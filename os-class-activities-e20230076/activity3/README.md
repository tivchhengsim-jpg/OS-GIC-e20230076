# Class Activity 3 — Socket Communication & Multithreading

- Student Name: TIV Chhengsim
- Student ID: e20230076
- Date: November 17, 2026

---

## Task 1: TCP Socket Communication (C)

### Compilation & Execution

The server and client programs were compiled using GCC and executed in separate terminals. Port 18076 was used because port 8080 was already occupied on the shared server.

The client sent "Hello from client!" and received "Hello from server!", demonstrating successful TCP communication.

![Socket exchange](screenshots/task1_socket_exchange.png)

### Answers

1. What is the role of `bind()`? Why doesn't the client call it?

bind() assigns a local IP address and port number to the server socket. The server needs a known port so clients can connect. The client does not normally need to call bind() because the operating system automatically assigns its local port during connection.

2. What does `accept()` return?

accept() returns a new socket file descriptor used to communicate with the connected client. The original listening socket remains available for additional connections.

3. What happens if the client starts before the server?

The client fails to connect because no server is listening on the destination port. During testing, the client displayed connect: Connection refused.

4. What does `htons()` do?

htons() means Host TO Network Short. It converts a 16-bit port number from the computer's byte order to network byte order (big-endian).

5. Draw the socket call sequence.

SERVER                          CLIENT
  |                               |
socket()                       socket()
  |                               |
bind()                            |
  |                               |
listen()                          |
  |                               |
accept() <------------------ connect()
  |                               |
read()  <-------------------- send()
  |                               |
send()  --------------------> read()
  |                               |
close()                        close()

---

## Task 2: POSIX Threads (C)

### Output — Without Mutex (Race Condition)

Four threads incremented a shared counter 100,000 times each.

- Expected counter: 400000
- Observed counter: 124974

The incorrect result demonstrates a race condition.

![Threads output](screenshots/task2_threads_output.png)

### Output — With Mutex (Correct)

The program was modified to use mutex locking.

- Expected counter: 400000
- Actual counter: 400000

The mutex prevented simultaneous modifications of the shared counter.

### Answers

1. What is a race condition?

A race condition happens when multiple threads access and modify shared data concurrently, causing the final result to depend on their execution order. In this activity, several threads incremented the same counter without synchronization, producing an incorrect total.

2. What does `pthread_mutex_lock()` do? Why does it fix the problem?

pthread_mutex_lock() acquires a mutex before entering a critical section. Only one thread can hold the mutex at a time. This prevents threads from modifying the shared counter simultaneously and avoids lost updates.

3. What happens if `pthread_join()` is removed?

Without pthread_join(), the main thread does not wait for worker threads to finish. If the main function returns while workers are still running, the process may terminate before all workers complete. Therefore, the final output may be missing or incomplete.

4. What is the difference between a thread and a process?

A process is an independent executing program with its own address space. A thread is an execution unit within a process. Threads of the same process share memory and resources but have separate stacks and execution states.

---

## Task 3: Java Multithreading

### ThreadDemo Output

ThreadDemo.java created three threads named Alpha, Beta, and Gamma by extending the Thread class. Each counted from 1 to 5.

### RunnableDemo Output

RunnableDemo.java used the Runnable interface to create Download, Process, and Upload tasks.

### PoolDemo Output

PoolDemo.java submitted six tasks to a fixed thread pool containing two worker threads. Tasks were executed in groups limited by the pool size.

![Java threading outputs](screenshots/task3_java_output.png)

### Answers

1. What is the difference between extending `Thread` and implementing `Runnable`? When should each be used?

Extending Thread creates a subclass that represents a thread and overrides its run() method.

Implementing Runnable defines the task separately from the thread that executes it. Runnable is usually preferred because it allows the class to extend another class and works with thread pools.

2. Why do only two tasks run simultaneously in PoolDemo?

The program uses Executors.newFixedThreadPool(2), which provides only two worker threads. The remaining tasks wait in the executor's queue until a worker becomes available.

3. What does `thread.join()` do? What happens if it is removed?

join() makes the calling thread wait until the specified thread finishes. Without it, the main thread can continue and print its completion message before the worker threads finish. The worker threads may still continue executing.

4. Why is ExecutorService better than manually creating threads for large applications?

ExecutorService provides thread pooling, task scheduling, and shutdown management. It reduces repeated thread creation and makes it easier to control concurrency when executing many tasks.

---

## Task 4: Observing Threads in Linux & Windows

### Linux — ps Output

The threads_observe program created four worker threads and one main thread.

Using ps -eLf and ps -T, five threads were observed with the same process ID but different thread IDs.

The /proc/PID/task/ directory also contained five entries.

### Linux — htop Thread View

![htop threads](screenshots/task4_htop_threads.png)

### Linux — htop Kernel Threads

Kernel threads were observed using htop Tree View. The kthreadd process had PID 2, with child threads including pool_workqueue_release, kworker/R-rcu_gp, and ksoftirqd/0.

![htop kernel threads](screenshots/task4_htop_kernel_threads.png)

### Linux — Kernel Thread Commands

The commands ps -L and ps --ppid 2 were used to examine application threads and kernel threads.

![Kernel thread commands](screenshots/task4_kernel_threads.png)

The complete observations are saved in task2_threads/result_observe_linux.txt.

### Windows — Task Manager

ThreadDemo.java was run on Windows and inspected using Task Manager's Details tab with the Threads column enabled.

![Windows Task Manager](screenshots/task4_taskmanager_threads.png)

### Answers

1. What does the LWP column mean?

LWP stands for Lightweight Process. In Linux, it identifies an individual thread. Threads within the same process share a PID but have different LWP IDs.

2. How many entries appear in `/proc/PID/task/`? Does this match the program's threads?

Five entries were observed. This matches the program's five threads: one main thread and four worker threads.

3. Why does Java show more threads than the three explicitly created?

The Java Virtual Machine creates additional internal threads for garbage collection, compilation, reference handling, and other runtime services. Therefore, the thread count shown in Task Manager can be greater than the number of application threads.

4. Compare Linux and Windows thread observation tools. Which provides more detail?

Linux provides detailed per-thread information through ps, /proc, and htop, including thread IDs, thread states, and CPU core information. Windows Task Manager provides an accessible overview of running processes and thread counts.

For this activity, Linux provided more detailed information about individual threads.

5. What is `kthreadd`? Give three examples of kernel threads.

kthreadd is the Linux kernel process responsible for managing the creation of kernel threads. Its PID is 2.

Three kernel threads observed were:

- pool_workqueue_release — PID 3
- kworker/R-rcu_gp — PID 4
- ksoftirqd/0 — PID 14
These were identified as kernel threads because their parent process ID was 2.

6. Which thread ID equals the PID? What does NLWP mean? Which CPU cores were used?

The main thread has a thread ID equal to the process PID.

NLWP means Number of Lightweight Processes. For our threaded C program, NLWP was 5.

The PSR output showed that threads were scheduled across different CPU cores, including cores 0, 1, and 2 during observation.

7. What do H and K do in htop?

H shows or hides the user threads belonging to processes. Without these rows, individual worker threads are not displayed separately.

K shows or hides kernel threads. Without them, kernel threads such as kworker and ksoftirqd are hidden from the list.

---

## Reflection

This activity helped me understand how processes communicate using TCP sockets and how multiple threads execute concurrently within a program.

In Task 1, I learned how a client connects to a server and exchanges messages. In Task 2, I observed how a race condition can produce incorrect results and how a mutex prevents the problem.

In Task 3, I learned different approaches to creating Java threads and managing tasks through a thread pool.

Task 4 helped me connect programming concepts with operating system behavior. By using ps, /proc, htop, and Windows Task Manager, I could observe threads and understand how the operating system manages them.

Understanding thread synchronization and operating system scheduling is important for developing reliable concurrent applications.
