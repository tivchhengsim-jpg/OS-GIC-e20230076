 

# OS Lab 05 — Threads, Kernel Workers & Process Signals

## 1. Objective

Practice POSIX threads in C, wait for worker completion using pthread_join(), and understand the difference between thread completion and mutual exclusion.

## 2. Personal Values

| Worker | ID | Steps | Result |
|---|---|---|---|
| A | 5 | 5 | 25 |
| B | 6 | 3 | 18 |

## 3. Core 1 — Two Workers

The program creates two worker threads using pthread_create().

Each worker adds its ID to its result once per step.

Main calls pthread_join() for both workers before printing their results. The program also checks the return code of each join.

Normal results:
- Worker A: 5 × 5 = 25
- Worker B: 6 × 3 = 18

Both workers finish before main reports the final results.

## 4. Core 2 — Changed Case

A separate copy of the program was tested with different step counts.

- Worker A: 0 steps, result = 0
- Worker B: 1 step, result = 6

Both workers still require pthread_join(), including the worker with zero steps.

The program completed successfully.

## 5. Thread Memory and Synchronization

### Shared Memory

Threads belonging to the same process share an address space. Main can access results written by its worker threads.

### Thread Completion

pthread_join() waits until a specified worker has finished.

Joining each worker before reading its result ensures that main does not read that worker's result before completion.

### Mutual Exclusion

pthread_join() does not prevent two workers from updating the same shared variable simultaneously.

A mutex can protect shared data from conflicting concurrent updates.

nanosleep() only introduces a delay. It does not guarantee synchronization or prevent race conditions.

## 6. Testing and Verification

The program was compiled using:

gcc -Wall -Wextra -pthread threads/two_workers.c -o threads/two_workers

The normal and changed test results were saved in:
- evidence/normal.txt
- evidence/changed.txt

The oslab check reported all 5 milestones as PASS.

## 7. Conclusion

This lab demonstrated how POSIX threads execute concurrently, how pthread_join() ensures worker completion, and why mutual exclusion is a separate requirement when threads update shared data.
