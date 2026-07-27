
# Synchronous vs Asynchronous Program
The idea behind asynchronous programming is that you never want the computer to be waiting around doing nothing.
Always keep the computer busy.

In a traditional java program. instrucitons are executed sequentially (one-after-the-other).

```java
// Synchronous Example
System.out.println("1. Order pizza");

// The program stops here and waits 5 full seconds before moving on
Thread.sleep(5000); 

System.out.println("2. Eat pizza");
System.out.println("3. Call a friend");
```

However if you want the computer to keep working even when while there is a task that is 
taking a long time, you can write this asynchronous code instead:

```java
// Asynchronous Example using CompletableFuture
System.out.println("1. Order pizza");

// Start baking in the background (doesn't block the program!)
CompletableFuture.runAsync(() -> {
    try { Thread.sleep(5000); } catch (Exception e) {}
    System.out.println("2. Eat pizza (Buzzer rang!)");
});

// The program immediately skips ahead to this line without waiting!
System.out.println("3. Call a friend");



# CompletableFuture
Java offer people a way to write non-blocking asynchronous code using 
CompleteableFuture and ExecutorService.



# PromiseGraph
**PromiseGraph** is an internal Google library for writing asynchronous java code.

The idea is to model asynchronous execution as a graph:
* Nodes = transformations 
* Edges = dependencies




Idea:
* Synchronous java
* Asynchronous java
  * Decrease latency (have the program run faster)
  * Maximize throughput (increase the number of requests processed per second)
  * Increase developer velocity (easier to add code)