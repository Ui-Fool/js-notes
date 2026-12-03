# Scope, Execution Context, Closures & Encapsulation

## 1. Scope

Scope determines **where a variable or function can be accessed in JavaScript**.

JavaScript has three commonly discussed types of scope:

### A. Global Scope

Variables declared outside functions and blocks are generally accessible throughout their accessible script scope.

```js
let name = "Alex";

function greet() {
  console.log(name); // Alex
}

greet();
console.log(name); // Alex
```

### B. Function Scope

Variables declared inside a function are accessible only within that function and its nested scopes.

```js
function greet() {
  let message = "Hello!";
  console.log(message); // Hello!
}

greet();

// console.log(message); // ReferenceError
```

### C. Block Scope

A block is code written inside `{}`. Variables declared with `let` and `const` inside a block are accessible only within that block and its nested scopes.

```js
if (true) {
  let age = 20;
  const name = "Alex";

  console.log(age); // 20
}

// console.log(age); // ReferenceError
```

**Important:** `var` is function-scoped, not block-scoped.

```js
if (true) {
  var age = 20;
}

console.log(age); // 20
```

### Scope comparison

| Type     | Accessible where?                      |
| -------- | -------------------------------------- |
| Global   | Throughout its accessible script scope |
| Function | Inside the function and nested scopes  |
| Block    | Inside the block and nested scopes     |

---

## 2. Execution Context

An execution context is the environment in which JavaScript code is evaluated and executed.

JavaScript creates an execution context when it starts running a script and when a function is invoked.

There are two important phases:

### A. Memory Creation Phase

Before executing the code, JavaScript prepares the execution environment.

- Memory is allocated for variables and functions.
- Function declarations are available before their position in the code.
- `var` variables are initialized with `undefined`.
- `let` and `const` are allocated but remain uninitialized until their declarations are evaluated. This is related to the Temporal Dead Zone (TDZ).

### B. Execution Phase

JavaScript executes the code line by line.

- Assignments are performed.
- Expressions are evaluated.
- Functions are called.
- Their execution contexts are created when invoked.

### Example

```js
console.log(a); // undefined

var a = 10;

function greet() {
  let message = "Hello";
  console.log(message);
}

greet();
```

The global execution context is created first. When `greet()` is called, JavaScript creates a new function execution context for that invocation.

---

## 3. Lexical Scoping

Lexical scoping means that a function's access to variables is determined by **where the function is written in the code**, not where it is called.

A function can access variables from its outer scope.

```js
function outer() {
  let a = 12;

  function inner() {
    console.log(a);
  }

  inner(); // 12
}

outer();
```

Here, `inner()` can access `a` because it is declared inside `outer()`.

### Nested scope

JavaScript searches for a variable in the following order:

1. Current scope.
2. Parent scope.
3. Further outer scopes.
4. Global scope.

This process is called the **scope chain**.

If JavaScript cannot find the variable, it produces a `ReferenceError`.

### Lexical vs Dynamic Scoping

- **Lexical scoping:** Variable access depends on where a function is defined.
- **Dynamic scoping:** Variable access would depend on the calling location and runtime call chain.

JavaScript uses lexical scoping, not dynamic scoping.

---

## 4. Closures

A closure is created when a function remembers and continues to access variables from its outer lexical scope, even after that outer function has finished executing.

Normally, when a function finishes executing, its execution context is removed from the call stack. However, variables referenced by an inner function can remain accessible through a closure.

### Example

```js
function countForMe() {
  let count = 0;

  return function () {
    count++;
    console.log(count);
  };
}

const counter = countForMe();

counter(); // 1
counter(); // 2
counter(); // 3
```

### How does it work?

1. `countForMe()` is called.
2. A local variable `count` is created and initialized to `0`.
3. The function returns an inner function.
4. The outer function finishes executing.
5. The returned function still has access to `count`.
6. Every time `counter()` is called, it updates the same `count` variable.

The inner function maintains access to its surrounding lexical environment.

This behavior is called a **closure**.

### Important points

- Closures preserve access to variables from outer scopes.
- They can maintain state between function calls.
- They are useful for private variables, callbacks, event handlers, and function factories.
- A closure does not necessarily preserve every variable in the outer function; it retains the bindings it needs.

---

## 5. Encapsulation

Encapsulation means grouping data and the functions that operate on that data while controlling how that data can be accessed or modified.

In JavaScript, closures can be used to create private variables.

### Example

```js
function bankAccount(initialBalance) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      balance += amount;
    },

    withdraw(amount) {
      if (amount > balance) {
        console.log("Insufficient balance");
        return;
      }

      balance -= amount;
    },

    getBalance() {
      return balance;
    },
  };
}

const account = bankAccount(1000);

account.deposit(500);
account.withdraw(200);

console.log(account.getBalance()); // 1300

// console.log(account.balance); // undefined
```

### What happened?

- `balance` is declared inside `bankAccount()`.
- It cannot be accessed directly from outside.
- The returned methods can access and modify it through a closure.
- The account's internal data is protected from direct external access.

This is an example of encapsulation using closures.

### Why is encapsulation useful?

- Protects internal data from accidental modification.
- Controls how data is accessed.
- Makes code easier to maintain.
- Helps organize complex applications.

---

## 6. Important Real-World Uses of Closures

Closures are commonly used for:

1. **Data privacy:** Keeping variables private.
2. **State management:** Remembering values between function calls.
3. **Callbacks:** Maintaining access to variables when a callback executes later.
4. **Event listeners:** Remembering information associated with an event.
5. **Function factories:** Creating functions with different initial values.
