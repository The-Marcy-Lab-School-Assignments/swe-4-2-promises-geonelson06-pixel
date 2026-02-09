# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**

A Promise has three states:

Pending: The promise has been created but has not yet resolved or rejected. No .then() or .catch() handlers run in this state.

Fulfilled (Resolved): The promise completed successfully and produced a value. This state is handled using .then().

Rejected: The promise failed and produced an error. This state is handled using .catch().

## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**

Callback hell is problematic because deeply nested callbacks make code hard to read, difficult to debug, and error handling becomes repetitive and messy. Promise chaining solves this by flattening asynchronous steps into a linear sequence using .then(), making the code easier to read and allowing errors to be handled in one place with .catch().

## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**

If the second .then() throws an error, the remaining .then() calls are skipped and execution jumps directly to the .catch(). This behavior is useful because it centralizes error handling, prevents cascading failures, and ensures errors are handled consistently without needing separate error checks after every step.