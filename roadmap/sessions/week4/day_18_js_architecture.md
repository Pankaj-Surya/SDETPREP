# **Week 4 – Day 1: JavaScript Call Stack, Event Loop, Microtasks and Macrotasks**

Advanced JavaScript

SDET Interview Preparation

60 minutes

**Today's goal:** Understand how JavaScript executes synchronous and asynchronous code, and how the event loop manages callbacks and Promises.

This is one of the most important JavaScript concepts for Playwright because browser automation relies heavily on asynchronous operations such as navigation, API calls, clicks and waiting for elements.

## **1. Today's study plan**

| Time        | What we will learn                            |
| ----------- | --------------------------------------------- |
| 11:00–11:10 | JavaScript runtime and call stack             |
| 11:10–11:25 | Event loop, Web APIs and task queues          |
| 11:25–11:40 | Microtasks vs macrotasks, interview scenarios |
| 11:40–12:00 | Predict execution order coding exercises      |

## **2. How does JavaScript execute code?**

JavaScript is traditionally described as a **single-threaded language**.

This means JavaScript executes one piece of JavaScript code at a time on its main execution thread.

Consider:

```
console.log("Start");

console.log("Processing");

console.log("End");
```

Output:

```
Start
Processing
End
```

JavaScript executes these statements in order.

But what happens when we introduce asynchronous operations such as timers, API calls or Promises?

```
console.log("Start");

setTimeout(() => {
    console.log("Timer completed");
}, 1000);

console.log("End");
```

Output:

```
Start
End
Timer completed
```

Why did the timer execute later?

To understand this, we need to learn four concepts:

1. Call Stack
2. Web APIs / Runtime APIs
3. Task Queues
4. Event Loop

## **3. Call Stack**

The call stack is a data structure JavaScript uses to track function execution.

It follows the **LIFO principle**:

Last In, First Out.

Example:

```
function first() {
    console.log("First function");
    second();
}

function second() {
    console.log("Second function");
    third();
}

function third() {
    console.log("Third function");
}

first();
```

Output:

```
First function
Second function
Third function
```

### **How the call stack works**

```
first() is called
      |
      v
+-------------+
|   first()   |
+-------------+

second() is called
      |
      v
+-------------+
|  second()   |
+-------------+
|   first()   |
+-------------+

third() is called
      |
      v
+-------------+
|   third()   |
+-------------+
|  second()   |
+-------------+
|   first()   |
+-------------+

third() completes → removed
second() completes → removed
first() completes → removed
```

The stack becomes empty when all synchronous function calls finish.

**Interview answer:**

The call stack is a JavaScript mechanism that keeps track of function calls. It follows the Last In, First Out principle. When a function is called, it is pushed onto the stack, and when it completes, it is popped off.

## **4. What happens with asynchronous operations?**

JavaScript runtime environments provide APIs to handle asynchronous operations.

For example:

- `setTimeout()` – schedules a callback.
- `fetch()` – performs network requests.
- DOM events – handle browser interactions.
- Promise operations – represent asynchronous results.

Consider:

```
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

console.log("C");
```

Output:

```
A
C
B
```

Even though the timer is set to zero milliseconds, its callback does not execute immediately.

It is scheduled to run after the current synchronous code finishes.

### **Execution flow**

```
        JavaScript Code
               |
               v
          Call Stack
               |
               | setTimeout()
               v
          Runtime API
               |
               | Timer completes
               v
          Task Queue
               |
               v
          Event Loop
               |
               | Stack is empty
               v
          Call Stack
               |
               v
        Execute callback
```

The event loop coordinates when queued callbacks can execute.

## **5. Event Loop**

The **event loop** is the mechanism that coordinates synchronous code and asynchronous callbacks.

Its main responsibility is to check whether the call stack is empty and then schedule queued callbacks for execution.

A simplified execution model:

```
          JavaScript Code
                 |
                 v
             Call Stack
                 |
                 v
       Is synchronous code finished?
                 |
                 v
        Process Microtask Queue
                 |
                 v
       Is Microtask Queue empty?
                 |
                 v
         Process next Task
                 |
                 v
             Event Loop
                 |
                 +------> Repeat
```

The important execution order in the browser is:

1. Execute all synchronous JavaScript.
2. Execute pending microtasks until the microtask queue is empty.
3. Process the next task (often called a macrotask).
4. Repeat the process.

Microtasks created by other microtasks are also processed before moving to the next task.

## **6. Microtasks vs Macrotasks**

Very important interview topic

JavaScript has different queues for scheduling callbacks.

### **A. Microtasks**

Microtasks are higher-priority queued callbacks that execute after the current synchronous code finishes, before the next task.

Common examples:

- Promise `.then()`
- Promise `.catch()`
- Promise `.finally()`
- `queueMicrotask()`

### **B. Macrotasks (Tasks)**

Macrotasks, more accurately called tasks in browser terminology, are scheduled for execution in a later event-loop iteration.

Common examples:

- `setTimeout()`
- `setInterval()`
- DOM events
- Many browser event callbacks

### **Difference**

| Microtasks                                  | Macrotasks / Tasks                       |
| ------------------------------------------- | ---------------------------------------- |
| Higher priority at the microtask checkpoint | Run in a later task                      |
| Promise callbacks                           | Timer callbacks                          |
| `queueMicrotask()`                          | `setTimeout()`                           |
| Processed until the queue is empty          | One task is processed per task iteration |

### **Example 1: Promise vs setTimeout**

```
console.log("Start");

setTimeout(() => {
    console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

Output:

```
Start
End
Promise
Timeout
```

Why?

- `Start` executes synchronously.
- `setTimeout` schedules a task.
- Promise `.then()` schedules a microtask.
- `End` executes synchronously.
- The microtask runs before the next timer task.
- The timer callback runs afterward.

### **Example 2: Multiple microtasks**

```
console.log("A");

Promise.resolve().then(() => {
    console.log("B");
});

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```

Output:

```
A
D
B
C
```

Both Promise callbacks are queued as microtasks in the order they were scheduled.

### **Example 3: Microtask created inside a microtask**

```
console.log("Start");

Promise.resolve().then(() => {
    console.log("Promise 1");

    Promise.resolve().then(() => {
        console.log("Promise 2");
    });
});

setTimeout(() => {
    console.log("Timeout");
}, 0);

console.log("End");
```

Output:

```
Start
End
Promise 1
Promise 2
Timeout
```

Notice that `Promise 2` also runs before the timer. The event loop continues processing microtasks until the queue is empty.

**Interview answer:**

Microtasks and tasks are two ways of scheduling asynchronous callbacks. Promise callbacks are microtasks, while timer callbacks such as `setTimeout` are tasks. After synchronous execution finishes, JavaScript processes the microtask queue before moving to the next task.

## **7. Understand the complete execution flow**

Let's combine everything.

```
console.log("1");

setTimeout(() => {
    console.log("2");
}, 0);

Promise.resolve().then(() => {
    console.log("3");
});

console.log("4");
```

**Execution walkthrough**

1. **Print 1**

   Synchronous statement executes immediately.
2. **Schedule 2**

   `setTimeout` schedules its callback as a future task.
3. **Schedule 3**

   Promise `.then()` schedules a microtask.
4. **Print 4**

   Remaining synchronous statement executes.
5. **Print 3**

   Microtask queue is processed first.
6. **Print 2**

   Timer task executes afterward.

# **1 → 4 → 3 → 2**

This is the execution order you should be able to explain confidently in an interview.

## **8. Real-world SDET example: Playwright automation**

Why should an SDET understand the event loop?

Because Playwright frequently interacts with asynchronous browser operations.

Consider this test:

```
import { test, expect } from '@playwright/test';

test('Verify product page', async ({ page }) => {

    console.log('Test started');

    await page.goto('https://example.com');

    console.log('Page navigation completed');

    await page.getByRole('button', {
        name: 'Add to cart'
    }).click();

    console.log('Product added');

});
```

What happens here?

1. The test starts executing.
2. `page.goto()` initiates navigation and returns a Promise.
3. `await` pauses this async function until navigation completes.
4. The function resumes after the Promise settles successfully.
5. Playwright performs the click.
6. The test continues after the click operation completes.

### **What does await actually do?**

`await` pauses execution of the current async function until the awaited Promise settles. It does not block the entire JavaScript thread.

Other JavaScript work can continue while the function is suspended.

### **Common SDET mistake**

Incorrect:

```
test('Verify product', async ({ page }) => {

    page.goto('https://example.com');

    await page.getByRole('button', {
        name: 'Add to cart'
    }).click();

});
```

The navigation Promise is not awaited. This can cause the click to run before navigation has completed.

Correct:

```
test('Verify product', async ({ page }) => {

    await page.goto('https://example.com');

    await page.getByRole('button', {
        name: 'Add to cart'
    }).click();

});
```

**Interview answer:**

Understanding the event loop helps me understand asynchronous execution in Playwright. Browser navigation, clicks and API requests return Promises. I use `async/await` to sequence dependent operations and avoid executing steps before earlier operations have completed.

## **9. Common interview questions**

**Q1. Is JavaScript single-threaded?**

JavaScript execution on the main thread is generally single-threaded. However, the runtime can perform asynchronous work through browser or Node.js APIs, and other facilities such as Web Workers can execute JavaScript on separate threads.

**Q2. What is the call stack?**

It tracks function execution and follows Last In, First Out.

**Q3. What is the event loop?**

It coordinates the execution of queued callbacks after the current synchronous code has completed.

**Q4. What is the difference between microtasks and macrotasks?**

Microtasks, such as Promise callbacks, run before the next task, such as a timer callback.

**Q5. Does&#x20;**`setTimeout(fn, 0)`**&#x20;execute immediately?**

No. It schedules a callback for a future task. Zero milliseconds does not mean immediate execution.

**Q6. Does&#x20;**`await`**&#x20;block JavaScript execution?**

No. It suspends the current async function while allowing the rest of the JavaScript runtime to continue working.

**Q7. What happens if a Promise callback schedules another Promise callback?**

The new microtask is added to the microtask queue and processed before the next task.

**Q8. What happens if we execute a long-running synchronous loop?**

It blocks the main JavaScript thread. The browser may become unresponsive, and queued callbacks cannot run until the synchronous work finishes.

**Q9. Why do we use async/await in Playwright?**

To handle asynchronous browser and API operations and ensure dependent steps execute in the correct order.

**Q10. Can the event loop cause race conditions?**

Yes. When multiple asynchronous operations complete in an unpredictable order, code can produce incorrect results if dependencies and shared state are not managed properly.

## **10. Coding practice – Predict the execution order**

These are common JavaScript interview questions. Try predicting each output before reading the answer.

### **Problem 1 – Basic event loop**

```
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

Answer

```
A
D
C
B
```

Reason: Synchronous code → microtask → timer task.

### **Problem 2 – Multiple timers and Promises**

```
console.log("Start");

setTimeout(() => console.log("Timer 1"), 0);

Promise.resolve().then(() => {
    console.log("Promise 1");
});

setTimeout(() => console.log("Timer 2"), 0);

Promise.resolve().then(() => {
    console.log("Promise 2");
});

console.log("End");
```

Answer

```
Start
End
Promise 1
Promise 2
Timer 1
Timer 2
```

Reason: Both synchronous statements execute first. Then both queued microtasks execute in order, followed by the timer tasks in their scheduling order.

### **Problem 3 – Nested Promise and timer**

```
console.log("1");

setTimeout(() => {
    console.log("2");

    Promise.resolve().then(() => {
        console.log("3");
    });
}, 0);

Promise.resolve().then(() => {
    console.log("4");

    setTimeout(() => {
        console.log("5");
    }, 0);
});

console.log("6");
```

Answer

```
1
6
4
2
3
5
```

Reason:

1. `1` and `6` execute synchronously.
2. Promise microtask prints `4` and schedules another timer.
3. The first timer prints `2` and schedules a microtask.
4. That microtask prints `3` before the next timer.
5. The second timer prints `5`.

## **11. Practical assignment – Solved**

### **Assignment 1: Explain the output**

```
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

Promise.resolve().then(() => {
    console.log("D");
});

console.log("E");
```

**Solution:**

```
A
E
C
D
B
```

### **Assignment 2: Create a Promise and schedule a callback**

```
function getUser() {
    return new Promise((resolve) => {
        resolve("User fetched successfully");
    });
}

console.log("Start");

getUser().then((message) => {
    console.log(message);
});

console.log("End");
```

**Output:**

```
Start
End
User fetched successfully
```

The Promise is resolved immediately, but its `.then()` callback runs as a microtask.

### **Assignment 3: Demonstrate that await does not block the whole thread**

```
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Data received");
        }, 1000);
    });
}

async function main() {
    console.log("Inside main - Start");

    const result = await getData();

    console.log(result);
    console.log("Inside main - End");
}

console.log("Program Start");

main();

console.log("Program End");
```

**Output:**

```
Program Start
Inside main - Start
Program End
Data received
Inside main - End
```

The `main()` function pauses at `await`, but the outer synchronous code continues executing.

### **Assignment 4: Find the problem**

```
async function getOrder() {
    const order = fetchOrder();

    console.log(order.status);
}
```

**Problem:** `fetchOrder()` returns a Promise, but the code tries to access `status` before resolving it.

**Correct solution:**

```
async function getOrder() {
    const order = await fetchOrder();

    console.log(order.status);
}
```

Assumption: `fetchOrder()` is an asynchronous function returning a Promise that resolves to an order object.

## **12. Quick revision cheat sheet**

| Concept          | Simple definition                                        |
| ---------------- | -------------------------------------------------------- |
| Single-threaded  | Main JavaScript execution thread runs one task at a time |
| Call Stack       | Tracks function execution                                |
| LIFO             | Last In, First Out                                       |
| Runtime APIs     | Handle asynchronous operations                           |
| Event Loop       | Coordinates queued callbacks                             |
| Microtask        | Promise callback, `queueMicrotask()`                     |
| Task / Macrotask | Timer and event callbacks                                |
| Promise          | Represents an eventual asynchronous result               |
| `await`          | Suspends the current async function                      |
| Blocking code    | Prevents other work on the same thread from running      |

### **Execution order to remember**

```
1. Synchronous JavaScript
          |
          v
2. Microtask Queue
          |
          v
3. Next Task (e.g. setTimeout)
          |
          v
4. Repeat
```

## **13. Today's assessment**

**Week 4 Day 1 quiz**

0/5 answered

**Q1. What is the call stack?**

A queue for API responses

A structure that tracks function calls

A place where timers are stored

**Q2. What is the output?**

console.log('A');\
setTimeout(() => console.log('B'), 0);\
Promise.resolve().then(() => console.log('C'));\
console.log('D');

A B C D

A D C B

A C D B

**Q3. Which runs first after synchronous code finishes?**

setTimeout callback

Promise .then callback

Both always run simultaneously

**Q4. Does await block the entire JavaScript thread?**

Yes

No, it suspends the current async function

Only when used with fetch

**Q5. What happens when a synchronous infinite loop runs?**

The event loop continues normally

The main JavaScript thread is blocked

All Promises execute immediately

Submit answers

## **14. Day 1 completion checklist**

Use this checklist to evaluate your practical understanding.

- I can explain the call stack and LIFO.
- I understand how asynchronous operations are scheduled.
- I can explain the event loop.
- I understand microtasks vs tasks.
- I can predict Promise and `setTimeout` execution order.
- I understand why Playwright uses `async/await`.

**Today's mastery target:** Without looking at notes, explain why a Promise callback executes before a `setTimeout` callback and demonstrate it with code.

**Next lesson – Week 4 Day 2:** Promise states, `.then()`, `.catch()`, `.finally()` and creating custom Promises. We will also practise handling API success and failure scenarios.

![How await frees the JS thread](await-macrotask-microtask.gif)
