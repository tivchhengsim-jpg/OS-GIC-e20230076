# Class Activity 2 — Processes & Inter-Process Communication

- Student Name: TIV Chhengsim
- Student ID: e20230076
- Date: November 10, 2026
- Environment: Ubuntu 26.04.1 LTS (school server) and Windows 11
- Programming Language: C

---

## Task 1: Process Creation on Linux (fork + exec)

### Compilation & Execution

The program forkchild.c uses fork() to create a child process. The child executes ls -la using execlp(), while the parent waits using waitpid().

Compilation command:

gcc -o forkchild forkchild.c

![Task 1 - Compile & Run](screenshots/task1_compile_run.png)

### Process Tree

The process tree was observed using ps -ef --forest while the child was sleeping.

![Task 1 - Process Tree](screenshots/task1_process_tree.png)

Observed process relationship:

Parent: forkchild (PID: 1711323)
    |
    +--- Child: forkchild (PID: 1711324, PPID: 1711323)
                |
                +--- execlp("ls", "ls", "-la", NULL)
                     (Child becomes ls with the same PID)

### Output

The following output was recorded in task1/result_forkchild.txt:

total 32
drwxrwxr-x 2 gic-tiv-chhengsim gic-tiv-chhengsim 4096 Nov  8 22:18 .
drwxrwxr-x 3 gic-tiv-chhengsim gic-tiv-chhengsim 4096 Nov  8 22:10 ..
-rwxrwxr-x 1 gic-tiv-chhengsim gic-tiv-chhengsim 16392 Nov  8 22:15 forkchild
-rw-rw-r-- 1 gic-tiv-chhengsim gic-tiv-chhengsim 1190 Nov  8 22:13 forkchild.c
-rw-rw-r-- 1 gic-tiv-chhengsim gic-tiv-chhengsim 0 Nov  8 22:18 result_forkchild.txt
Parent process (PID: 1710492) — creating child...
Parent: waiting for child (PID: 1710493) to finish...
Parent: child exited with status 0
Parent: done.

The output file and process-tree screenshot have different PIDs because they were captured during separate executions.

### Questions

1. What does `fork()` return to the parent? What does it return to the child?

fork() returns the child's PID to the parent process and 0 to the child process. If process creation fails, it returns -1.

2. What happens if you remove the `waitpid()` call? Why might the output look different?

Without waitpid(), the parent does not wait for the child to finish. The parent may terminate before the child, and the output order can change because the processes execute concurrently. In this program, removing waitpid() without changing the status-checking code would also make the exit-status reporting unreliable.

3. What does `execlp()` do? Why don't we see "execlp failed" when it succeeds?

execlp() replaces the current process program with another executable. In this activity, it replaces the child program with ls -la. When successful, execlp() does not return, so the error-handling statement after it is not executed.

4. Draw the process tree for your program (parent → child). Include PIDs from your output.

The observed parent process had PID 1711323, and the child had PID 1711324, with PPID 1711323. The process-tree diagram is included above.

5. Which command did you use to view the process tree? What information does each column show?

I used:

ps -ef --forest | grep '[f]orkchild'

The ps command shows running processes, -ef provides full-format information, and --forest displays the process hierarchy.

The columns are UID (process owner), PID (process ID), PPID (parent process ID), C (CPU utilization indicator), STIME (start time), TTY (terminal), TIME (CPU time), and CMD (command).

---

## Task 2: Process Creation on Windows

### Compilation & Execution

The program winprocess.c uses the Windows API CreateProcess() to launch Microsoft Paint as a child process.

Compilation and execution:

gcc -o winprocess winprocess.c
winprocess.exe

![Task 2 - Compile & Run](screenshots/task2_compile_run.png)

The program successfully launched Microsoft Paint and waited for it to close.

### Task Manager Screenshots

Processes tab:

![Task 2 - Task Manager Tree](screenshots/task2_taskmanager_tree.png)

Details tab:

![Task 2 - Task Manager Details](screenshots/task2_taskmanager_details.png)
In my Windows environment, Task Manager displayed Paint and winprocess.exe separately in the Processes tab. The Details tab showed process IDs but did not provide a Parent PID column.

To verify the actual relationship, I used PowerShell to inspect Win32_Process.

![Task 2 - Parent and Child PID Verification](screenshots/task2_parent_child_pids.png)

The results were:

Name             ProcessId    ParentProcessId
winprocess.exe    20020        17380
mspaint.exe       16708        20020

The child's ParentProcessId matched the parent program's PID.

### Questions

1. What is the key difference between how Linux creates a process (`fork` + `exec`) and how Windows does it (`CreateProcess`)?

Linux typically uses fork() to create a child process and exec() to replace its program with another executable. Windows uses CreateProcess() to create a new process and load the specified program in one operation.

2. What does `WaitForSingleObject()` do? What is its Linux equivalent?

WaitForSingleObject() makes the parent wait for a specified object. In this program, it waits until Microsoft Paint terminates. Its Linux equivalent for waiting for a child process is waitpid().

3. Why do we need to call `CloseHandle()` at the end? What happens if we don't?

CloseHandle() releases the process and thread handles obtained through CreateProcess(). Without it, handles remain open until the parent process terminates, potentially wasting resources and causing handle leaks in long-running programs.

4. In Task Manager, what was the PID of your parent program and the PID of mspaint? Do they match your program's output?

The parent winprocess.exe had PID 20020, and mspaint.exe had PID 16708. These values matched the program's output. PowerShell confirmed that Paint's ParentProcessId was 20020.

5. Compare the Processes tab (tree view) and the Details tab (PID/PPID columns). Which view makes it easier to understand the parent-child relationship? Why?

The Processes tab is convenient for viewing applications and process groups, while the Details tab provides more technical information, including PIDs. A Details view with both PID and Parent PID would be more useful for verifying the actual relationship. My Task Manager did not provide a Parent PID column, so I used PowerShell to confirm it.

---

## Task 3: Shared Memory IPC

### Compilation & Execution

The producer creates a POSIX shared memory object and writes a message. The consumer opens the same object, reads the message, and removes it.

Compilation commands:

gcc -o shm-producer shm-producer.c -lrt
gcc -o shm-consumer shm-consumer.c -lrt

![Task 3 - Compile & Run](screenshots/task3_compile_run.png)

### Output

The following output was recorded in task3_shm/result-shm-ipc.txt:

Consumer: reading from shared memory 'OS-tivchhengsim'
Consumer: message = "Hello, this is shared memory IPC!"
Consumer: shared memory unlinked.

### Questions

1. What does `shm_open()` do? How is it different from `open()`?

shm_open() creates or opens a POSIX shared memory object that processes can use to share data. Unlike open(), which is mainly used to access filesystem objects, shm_open() is specifically designed for named shared memory. Both return file descriptors.

2. What does `mmap()` do? Why is shared memory faster than other IPC methods?

mmap() maps shared memory into a process's virtual address space, allowing direct memory access. Shared memory is generally fast because processes can access the same memory region without repeatedly copying data through the operating system.

3. Why must the shared memory name match between producer and consumer?

Both processes must use the same name to access the same shared memory object. If the names differ, the consumer may fail to find the producer's object, preventing communication.

4. What does `shm_unlink()` do? What would happen if the consumer didn't call it?
shm_unlink() removes the shared memory object's name so the object can be cleaned up after it is no longer in use. Without this call, the object may remain available and consume resources until removed or cleaned up by the system.

5. If the consumer runs before the producer, what happens? Try it and describe the error.

I tested the consumer without an existing shared memory object. The program displayed:

shm_open: No such file or directory
Hint: Did you run shm-producer first?

This happened because the producer had not created the shared memory object, and the consumer opened it without O_CREAT.

---

## Task 4: Message Queue IPC

### Compilation & Execution

The sender creates a POSIX message queue and sends a message. The receiver retrieves the message and removes the queue.

Compilation commands:

gcc -o sender sender.c -lrt
gcc -o receiver receiver.c -lrt

![Task 4 - Compile & Run](screenshots/task4_compile_run.png)

### Output

The following output was recorded in task4_mq/result-mq-ipc.txt:

Receiver: message received from queue '/queue-tivchhengsim'
Receiver: message = "Hello from sender! This is message queue IPC."
Receiver: queue unlinked.

### Questions

1. How is a message queue different from shared memory? When would you use one over the other?

Shared memory allows processes to access the same memory region directly, while message queues let processes exchange separate messages. Shared memory is generally suitable for transferring large amounts of data quickly, while message queues are convenient for sending individual messages or commands.

2. Why does the queue name in `common.h` need to start with `/`?

POSIX message queues on Linux use names beginning with /. This follows the required naming convention for mq_open(). Without the leading slash, mq_open() may fail with an invalid argument error.

3. What does `mq_unlink()` do? What happens if neither the sender nor receiver calls it?

mq_unlink() removes the queue's name from the system. If neither program calls it, the queue and any remaining messages may persist after the programs terminate, consuming resources until explicitly removed or cleaned up by the system.

4. What happens if you run the receiver before the sender?

I ran the receiver when the message queue did not exist. The output was:

mq_open: No such file or directory
Hint: Did you run sender first?

This happened because the receiver attempted to open a queue that had not been created.

5. Can multiple senders send to the same queue? Can multiple receivers read from the same queue?

Yes. Multiple senders can send messages to one POSIX message queue, and multiple receivers can receive messages from it. Each message is removed when one receiver successfully receives it, so it is not automatically delivered to every receiver.

---

## Reflection

Through this activity, I learned how processes are created and how separate processes communicate. On Linux, I used fork() and execlp() to create a child process and execute another program. On Windows, I used CreateProcess() to launch Microsoft Paint and verified the parent-child relationship using process IDs.

The most interesting difference was that Linux commonly separates process creation and program replacement into fork() and exec(), while Windows uses CreateProcess() to perform both operations together.

I also learned two IPC methods: shared memory and message queues. Shared memory allows direct access to shared data, while message queues provide a structured method for sending messages. I prefer message queues for simple communication because they are easier to organize into separate messages and do not require manually coordinating access to shared memory.

Overall, the activity helped me understand process management and inter-process communication through practical C programming on Linux and Windows.
