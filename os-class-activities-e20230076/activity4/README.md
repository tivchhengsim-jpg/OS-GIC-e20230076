
# Class Activity 4 — Shared File API

- **Student Name:** TIV Chhengsim
- **Student ID:** e20230076
- **Partner Name:** N/A — Solo simulation
- **Partner Student ID:** N/A
- **Server Machine Owner:** TIV Chhengsim
- **Server IP Address:** 127.0.0.1 (localhost)

**Testing Environment:** Ubuntu VMware virtual machine. The server and two clients were simulated using three separate terminals on the same machine.

---

## Task 1: C++ Before Mutex

![C++ before mutex](screenshots/cpp_before_mutex.png)

- **Expected score after 20 requests:** 20
- **Actual score:** 2
- **What happened:** Multiple server threads accessed the shared file at the same time without a mutex. Some threads read the same score and overwrote each other's updates, causing a race condition.

---

## Task 2: C++ After Mutex

![C++ after mutex](screenshots/cpp_after_mutex.png)

- **Expected score after 20 requests:** 20
- **Actual score:** 20
- **What changed after adding mutex:** The mutex protected the file update operation. Only one thread could read, increment, and write the score at a time, preventing lost updates.

---

## Task 3: Java Before Synchronized

![Java before synchronized](screenshots/java_before_synchronized.png)

- **Expected score after 20 requests:** 20
- **Actual score:** 2
- **What happened:** Multiple Java threads updated the shared file without synchronization. Some threads read the same value and wrote overlapping results, so the final score was lower than expected.

---

## Task 4: Java After Synchronized

![Java after synchronized](screenshots/java_after_synchronized.png)

- **Expected score after 20 requests:** 20
- **Actual score:** 20
- **What changed after adding synchronized:** The `synchronized` keyword allowed only one thread at a time to execute the score update method using the same lock. All 20 requests were processed without losing increments.

---

## Questions

### 1. Why should clients send requests to the server instead of writing the file directly?

The server controls access to the shared file. Clients send requests, and the server performs the updates. This makes it easier to manage and protect the shared resource.

### 2. Why does the server still have a race condition before mutex or synchronized?

The server creates multiple threads to handle client requests. Without synchronization, these threads can read and write the file simultaneously, causing lost updates.

### 3. In the C++ fixed version, what does `std::lock_guard<std::mutex>` protect?

It protects the critical section that reads, increments, and writes the score. It locks the mutex automatically and releases it when the lock guard goes out of scope.

### 4. In the Java fixed version, what does `synchronized` protect?

It protects the `updateScore()` method by allowing only one thread at a time to execute it using the class's lock.

### 5. Why is the final score expected to be 20 when Student A sends 10 requests and Student B sends 10 requests?

The initial score is 0, and each request increments the score by 1.

10 + 10 = 20 requests, so the expected final score is 20.

### 6. What could happen if two separate servers update the same file at the same time?

Both servers could read the same value and overwrite each other's updates, causing a race condition. A regular C++ mutex or Java synchronized method only coordinates threads sharing the same lock within one process. Separate servers would need additional coordination, such as interprocess file locking.

---

## Reflection

This activity helped me understand how race conditions happen when multiple threads update a shared resource.

In C++, I used `std::mutex` with `std::lock_guard` to protect the critical section. In Java, I used the `synchronized` keyword to protect the update method.

Before synchronization, both programs produced an incorrect final score of 2 instead of 20. After synchronization, both produced the correct score of 20.


I learned that using a single server does not automatically prevent race conditions because the server can handle multiple clients using different threads. Synchronization is necessary to protect shared data and prevent lost updates.
