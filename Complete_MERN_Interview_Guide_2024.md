# 🚀 COMPLETE MERN STACK INTERVIEW PREPARATION GUIDE
## From Beginner to Advanced - All Questions + Follow-ups

---

## TABLE OF CONTENTS
1. [JavaScript Fundamentals](#javascript-fundamentals)
2. [React.js](#reactjs)
3. [Node.js & Express.js](#nodejs--expressjs)
4. [MongoDB](#mongodb)
5. [REST APIs](#rest-apis)
6. [Authentication & Authorization](#authentication--authorization)
7. [Performance & Security](#performance--security)
8. [Deployment](#deployment)
9. [DSA for MERN Developers](#dsa-for-mern-developers)

---

## JAVASCRIPT FUNDAMENTALS

### Q1: What is the difference between `var`, `let`, and `const`?

**Interview Answer:**
"`var` is function-scoped and can be redeclared, which can cause bugs. `let` is block-scoped and can be reassigned but not redeclared. `const` is also block-scoped but cannot be reassigned, making it ideal for values that shouldn't change."

**Code Example:**
```javascript
// var - function scoped, can be redeclared
var name = "Rahul";
var name = "Priya"; // No error
console.log(name); // "Priya"

// let - block scoped, can be reassigned
let age = 25;
age = 26; // Works fine
// let age = 27; // Error: already declared

// const - block scoped, cannot be reassigned
const country = "India";
// country = "USA"; // Error: cannot reassign
```

---

#### Follow-up 1.1: What is hoisting and how does it work with var/let/const?

**Interview Answer:**
"Hoisting is JavaScript's behavior of moving declarations to the top of their scope during compilation. `var` declarations are hoisted and initialized with `undefined`. `let` and `const` are hoisted but not initialized, remaining in the Temporal Dead Zone until their declaration is encountered."

**Code Example:**
```javascript
// VAR - hoisted and initialized with undefined
console.log(x); // undefined (no error!)
var x = 5;
console.log(x); // 5

// LET/CONST - hoisted but in Temporal Dead Zone
console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 10;

// Function hoisting
sayHello(); // Works! Functions are fully hoisted
function sayHello() {
  console.log("Hello!");
}

// Function expressions are NOT hoisted
sayBye(); // TypeError: sayBye is not a function
var sayBye = function() {
  console.log("Bye!");
};
```

---

#### Follow-up 1.2: Can you modify a const object's properties?

**Interview Answer:**
"Yes! `const` prevents reassignment of the variable itself, but doesn't make objects immutable. You can modify properties, add new ones, or delete existing ones. To make an object truly immutable, use `Object.freeze()`."

**Code Example:**
```javascript
const person = {
  name: "Rahul",
  age: 25
};

// ✅ This works - modifying properties
person.age = 26;
person.city = "Mumbai";
console.log(person); // { name: "Rahul", age: 26, city: "Mumbai" }

// ❌ This fails - reassigning the variable
// person = { name: "Priya" }; // TypeError: Assignment to constant variable

// Making object immutable
const user = Object.freeze({
  name: "Priya",
  age: 24
});

user.age = 25; // Silently fails in non-strict mode
console.log(user.age); // Still 24

// Deep freeze for nested objects
function deepFreeze(obj) {
  Object.freeze(obj);
  Object.values(obj).forEach(value => {
    if (typeof value === 'object' && value !== null) {
      deepFreeze(value);
    }
  });
  return obj;
}
```

---

#### Follow-up 1.3: What is Temporal Dead Zone (TDZ)?

**Interview Answer:**
"The Temporal Dead Zone is the period between entering a scope and the actual declaration of a `let` or `const` variable. During this time, accessing the variable throws a ReferenceError. It exists to catch programming errors and ensure variables are used after declaration."

**Code Example:**
```javascript
{
  // TDZ starts here for 'x'
  console.log(x); // ReferenceError: Cannot access 'x' before initialization
  // TDZ continues...
  // TDZ continues...
  let x = 10; // TDZ ends here
  console.log(x); // 10 - Works fine now
}

// Practical example with function parameters
function example(a = b, b = 2) {
  // 'b' is in TDZ when default value for 'a' is evaluated
  return a + b;
}
example(); // ReferenceError

// Correct version
function exampleFixed(b = 2, a = b) {
  return a + b;
}
exampleFixed(); // 4
```

---

### Q2: Explain Closures in JavaScript

**Interview Answer:**
"A closure is a function that has access to variables from its outer (enclosing) function's scope, even after the outer function has returned. This allows for data privacy and creating function factories."

**Code Example:**
```javascript
function createCounter() {
  let count = 0; // Private variable
  
  return function() {
    count++; // Inner function accesses outer variable
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

---

#### Follow-up 2.1: What are the practical uses of closures?

**Interview Answer:**
"Closures are used for data privacy (encapsulation), creating factory functions, implementing module patterns, callbacks and event handlers, partial application and currying, and maintaining state in asynchronous operations."

**Code Example:**
```javascript
// 1. Data Privacy / Encapsulation
function bankAccount(initialBalance) {
  let balance = initialBalance; // Private variable
  
  return {
    deposit(amount) {
      balance += amount;
      return balance;
    },
    withdraw(amount) {
      if (amount > balance) return "Insufficient funds";
      balance -= amount;
      return balance;
    },
    getBalance() {
      return balance;
    }
  };
}

const myAccount = bankAccount(1000);
console.log(myAccount.getBalance()); // 1000
myAccount.deposit(500); // 1500
// console.log(balance); // Error: balance is not accessible

// 2. Function Factory
function multiplyBy(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = multiplyBy(2);
const triple = multiplyBy(3);
console.log(double(5)); // 10
console.log(triple(5)); // 15

// 3. Event Handlers
function setupButtons() {
  for (let i = 1; i <= 3; i++) {
    const button = document.createElement('button');
    button.textContent = `Button ${i}`;
    button.onclick = function() {
      console.log(`Button ${i} clicked`); // Closure captures 'i'
    };
  }
}

// 4. Partial Application
function greet(greeting) {
  return function(name) {
    return `${greeting}, ${name}!`;
  };
}

const sayHello = greet("Hello");
const sayNamaste = greet("Namaste");
console.log(sayHello("Rahul")); // "Hello, Rahul!"
console.log(sayNamaste("Priya")); // "Namaste, Priya!"
```

---

#### Follow-up 2.2: Can closures cause memory leaks? How?

**Interview Answer:**
"Yes, closures can cause memory leaks when they hold references to large objects or DOM elements that are no longer needed. The garbage collector can't free this memory because the closure maintains a reference. To prevent this, explicitly null out references or use WeakMap for DOM elements."

**Code Example:**
```javascript
// ❌ MEMORY LEAK EXAMPLE
function createLeak() {
  const hugeArray = new Array(1000000).fill('data');
  
  return function() {
    // This closure keeps hugeArray in memory forever
    console.log(hugeArray.length);
  };
}

const leakyFunction = createLeak();
// hugeArray can't be garbage collected even if we don't need it

// ✅ PREVENTION 1: Don't capture unnecessary variables
function preventLeak1() {
  const hugeArray = new Array(1000000).fill('data');
  const length = hugeArray.length; // Extract only what you need
  
  return function() {
    console.log(length); // Only captures 'length', not the array
  };
}

// ✅ PREVENTION 2: Clean up references
function preventLeak2() {
  let hugeArray = new Array(1000000).fill('data');
  
  const result = hugeArray.length;
  hugeArray = null; // Explicitly clear reference
  
  return function() {
    console.log(result);
  };
}

// ✅ PREVENTION 3: Use WeakMap for DOM elements
const elementData = new WeakMap();

function attachData(element, data) {
  elementData.set(element, data);
}

function getData(element) {
  return elementData.get(element);
}
// When element is removed from DOM, WeakMap allows it to be garbage collected

// DOM Event Listener Leak Example
class Component {
  constructor() {
    this.data = new Array(1000000).fill('data');
    // ❌ Creates closure that holds 'this' and this.data
    document.addEventListener('click', () => {
      console.log(this.data.length);
    });
  }
  
  destroy() {
    // Need to remove listener to free memory!
    // But we can't because we didn't save the reference
  }
}

// ✅ Fixed version
class ComponentFixed {
  constructor() {
    this.data = new Array(1000000).fill('data');
    this.handleClick = this.handleClick.bind(this);
    document.addEventListener('click', this.handleClick);
  }
  
  handleClick() {
    console.log(this.data.length);
  }
  
  destroy() {
    document.removeEventListener('click', this.handleClick);
    this.data = null; // Free memory
  }
}
```

---

#### Follow-up 2.3: Explain the classic loop closure problem

**Interview Answer:**
"The classic problem occurs when creating closures inside a loop with `var`. All closures share the same variable reference, so they all use the final value. Solutions include using `let` (block-scoped), IIFE (creates new scope), or passing the value as a parameter."

**Code Example:**
```javascript
// ❌ PROBLEM: All buttons log "3"
function createButtonsProblem() {
  for (var i = 0; i < 3; i++) {
    setTimeout(function() {
      console.log(`Button ${i}`); // All log "Button 3"
    }, 1000);
  }
}
createButtonsProblem(); // Button 3, Button 3, Button 3

// ✅ SOLUTION 1: Use 'let' (creates new binding each iteration)
function createButtonsSolution1() {
  for (let i = 0; i < 3; i++) {
    setTimeout(function() {
      console.log(`Button ${i}`); // Each has its own 'i'
    }, 1000);
  }
}
createButtonsSolution1(); // Button 0, Button 1, Button 2

// ✅ SOLUTION 2: IIFE (Immediately Invoked Function Expression)
function createButtonsSolution2() {
  for (var i = 0; i < 3; i++) {
    (function(index) {
      setTimeout(function() {
        console.log(`Button ${index}`);
      }, 1000);
    })(i); // Pass 'i' as argument, creating new scope
  }
}

// ✅ SOLUTION 3: Pass to setTimeout
function createButtonsSolution3() {
  for (var i = 0; i < 3; i++) {
    setTimeout(function(index) {
      console.log(`Button ${index}`);
    }, 1000, i); // Third parameter passes to callback
  }
}

// ✅ SOLUTION 4: Use forEach (creates new scope)
function createButtonsSolution4() {
  [0, 1, 2].forEach(function(i) {
    setTimeout(function() {
      console.log(`Button ${i}`);
    }, 1000);
  });
}

// Real-world example: Event listeners
const buttons = document.querySelectorAll('button');

// ❌ Wrong
for (var i = 0; i < buttons.length; i++) {
  buttons[i].addEventListener('click', function() {
    console.log(`Button ${i} clicked`); // All log final value
  });
}

// ✅ Correct
for (let i = 0; i < buttons.length; i++) {
  buttons[i].addEventListener('click', function() {
    console.log(`Button ${i} clicked`); // Each logs correct value
  });
}

// ✅ Or use forEach
buttons.forEach((button, i) => {
  button.addEventListener('click', function() {
    console.log(`Button ${i} clicked`);
  });
});
```

---

### Q3: What is the Event Loop in JavaScript?

**Interview Answer:**
"The event loop is JavaScript's mechanism to handle asynchronous operations. It continuously checks the call stack and callback queue. When the call stack is empty, it moves callbacks from the queue to the stack for execution. Microtasks (Promises) have higher priority than macrotasks (setTimeout)."

**Code Example:**
```javascript
console.log("Start"); // Synchronous

setTimeout(() => {
  console.log("Timeout"); // Asynchronous - goes to callback queue
}, 0);

Promise.resolve().then(() => {
  console.log("Promise"); // Asynchronous - goes to microtask queue
});

console.log("End"); // Synchronous

// Output: Start, End, Promise, Timeout
```

---

#### Follow-up 3.1: What's the difference between microtasks and macrotasks?

**Interview Answer:**
"Microtasks (Promises, queueMicrotask, MutationObserver) have higher priority and execute before macrotasks. All microtasks are processed before the next macrotask. Macrotasks include setTimeout, setInterval, I/O operations. This means Promises always execute before setTimeout, even with zero delay."

**Code Example:**
```javascript
console.log('1: Sync');

setTimeout(() => console.log('2: Macrotask 1'), 0);

Promise.resolve()
  .then(() => console.log('3: Microtask 1'))
  .then(() => console.log('4: Microtask 2'));

setTimeout(() => console.log('5: Macrotask 2'), 0);

Promise.resolve().then(() => console.log('6: Microtask 3'));

console.log('7: Sync');

/* Output Order:
1: Sync
7: Sync
3: Microtask 1
6: Microtask 3
4: Microtask 2
2: Macrotask 1
5: Macrotask 2
*/

// Detailed example showing priority
console.log('Script start');

setTimeout(function() {
  console.log('setTimeout 1');
  Promise.resolve().then(function() {
    console.log('Promise inside setTimeout');
  });
}, 0);

Promise.resolve()
  .then(function() {
    console.log('Promise 1');
    setTimeout(function() {
      console.log('setTimeout inside Promise');
    }, 0);
  })
  .then(function() {
    console.log('Promise 2');
  });

console.log('Script end');

/* Output:
Script start
Script end
Promise 1
Promise 2
setTimeout 1
Promise inside setTimeout
setTimeout inside Promise
*/

// Microtask types
queueMicrotask(() => console.log('queueMicrotask'));
Promise.resolve().then(() => console.log('Promise'));
// Both are microtasks and run before any macrotask
```

---

#### Follow-up 3.2: How does async/await work with the event loop?

**Interview Answer:**
"async/await is syntactic sugar over Promises. When `await` is encountered, the function execution pauses and returns a Promise. The rest of the function is queued as a microtask. The event loop continues executing other code, then processes the microtask when the awaited Promise resolves."

**Code Example:**
```javascript
// Understanding async/await flow
console.log('1: Start');

async function asyncFunction() {
  console.log('2: Inside async (sync)');
  
  const result = await Promise.resolve('3: Awaited value');
  // Everything after await is like .then() - becomes a microtask
  
  console.log(result);
  console.log('4: After await');
  return 'Done';
}

asyncFunction().then(result => console.log('5:', result));

console.log('6: End');

/* Output:
1: Start
2: Inside async (sync)
6: End
3: Awaited value
4: After await
5: Done
*/

// async/await is equivalent to:
function asyncFunctionEquivalent() {
  console.log('2: Inside async (sync)');
  
  return Promise.resolve('3: Awaited value')
    .then(result => {
      console.log(result);
      console.log('4: After await');
      return 'Done';
    });
}

// Multiple awaits
async function multipleAwaits() {
  console.log('A: Start');
  
  await Promise.resolve();
  console.log('B: After first await'); // Microtask 1
  
  await Promise.resolve();
  console.log('C: After second await'); // Microtask 2
}

multipleAwaits();
console.log('D: Sync after function call');

/* Output:
A: Start
D: Sync after function call
B: After first await
C: After second await
*/

// Mixing with setTimeout
async function mixedExample() {
  console.log('1');
  
  setTimeout(() => console.log('2: Macrotask'), 0);
  
  await Promise.resolve();
  console.log('3: After await (microtask)');
  
  setTimeout(() => console.log('4: Macrotask'), 0);
}

mixedExample();
console.log('5: Sync');

/* Output:
1
5: Sync
3: After await (microtask)
2: Macrotask
4: Macrotask
*/
```

---

#### Follow-up 3.3: What happens if you block the event loop?

**Interview Answer:**
"Blocking the event loop prevents JavaScript from processing any other tasks, making the application unresponsive. UI becomes frozen, timers don't fire, and no callbacks execute. This happens with CPU-intensive synchronous operations. Solutions include breaking work into chunks, using Web Workers, or making operations asynchronous."

**Code Example:**
```javascript
// ❌ BLOCKING THE EVENT LOOP
function blockingOperation() {
  console.log('Start blocking');
  
  // Simulate heavy computation
  const end = Date.now() + 5000; // Block for 5 seconds
  while (Date.now() < end) {
    // CPU intensive loop - BLOCKS everything!
  }
  
  console.log('Blocking done');
}

console.log('Before blocking');
blockingOperation();
console.log('After blocking'); // This waits 5 seconds
// During these 5 seconds, NOTHING else can execute!

// ✅ SOLUTION 1: Break into chunks with setTimeout
function nonBlockingOperation(iterations, callback) {
  let i = 0;
  
  function processChunk() {
    const chunkSize = 1000;
    const end = Math.min(i + chunkSize, iterations);
    
    // Process chunk
    for (; i < end; i++) {
      // Do work
    }
    
    if (i < iterations) {
      // More work to do - yield to event loop
      setTimeout(processChunk, 0);
    } else {
      // Done
      callback();
    }
  }
  
  processChunk();
}

nonBlockingOperation(1000000, () => {
  console.log('Non-blocking operation complete');
});
console.log('This logs immediately!');

// ✅ SOLUTION 2: Use async iteration
async function processLargeArray(array) {
  const chunkSize = 1000;
  
  for (let i = 0; i < array.length; i += chunkSize) {
    const chunk = array.slice(i, i + chunkSize);
    
    // Process chunk
    chunk.forEach(item => {
      // Do work
    });
    
    // Yield to event loop
    await new Promise(resolve => setTimeout(resolve, 0));
  }
}

// ✅ SOLUTION 3: Web Workers (for browser)
/*
// main.js
const worker = new Worker('worker.js');

worker.postMessage({ data: largeDataSet });

worker.onmessage = function(e) {
  console.log('Result from worker:', e.data);
};

// worker.js
self.onmessage = function(e) {
  // Heavy computation here doesn't block main thread
  const result = heavyComputation(e.data.data);
  self.postMessage(result);
};
*/

// Real example: Processing large dataset
function processDataBlocking(data) {
  // ❌ Blocks for large datasets
  return data.map(item => item * 2);
}

async function processDataNonBlocking(data) {
  // ✅ Processes in chunks
  const result = [];
  const chunkSize = 10000;
  
  for (let i = 0; i < data.length; i += chunkSize) {
    const chunk = data.slice(i, i + chunkSize);
    result.push(...chunk.map(item => item * 2));
    
    // Give other tasks a chance to run
    if (i + chunkSize < data.length) {
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
  
  return result;
}

// Usage
const largeData = new Array(100000).fill(1);
processDataNonBlocking(largeData).then(result => {
  console.log('Processing complete');
});
```

---

### Q4: Explain `this` keyword in JavaScript

**Interview Answer:**
"The `this` keyword refers to the object that is executing the current function. In regular functions, `this` is determined by how the function is called. In arrow functions, `this` is lexically bound, meaning it inherits from the parent scope."

**Code Example:**
```javascript
// Regular function - 'this' depends on how it's called
const person = {
  name: "Amit",
  greet: function() {
    console.log("Hi, I'm " + this.name);
  }
};

person.greet(); // "Hi, I'm Amit" - 'this' is person object

const greetFunc = person.greet;
greetFunc(); // "Hi, I'm undefined" - 'this' is window/undefined

// Arrow function - 'this' is inherited from parent scope
const person2 = {
  name: "Priya",
  greet: () => {
    console.log("Hi, I'm " + this.name); // 'this' is NOT person2
  }
};
```

---

#### Follow-up 4.1: How do call, apply, and bind work?

**Interview Answer:**
"`call` and `apply` invoke a function immediately with a specified `this` value. `call` takes arguments individually, `apply` takes them as an array. `bind` creates a new function with a bound `this` value without invoking it immediately, useful for event handlers and callbacks."

**Code Example:**
```javascript
const person = {
  name: 'Rahul',
  age: 25
};

function introduce(greeting, punctuation) {
  console.log(`${greeting}, I'm ${this.name}, ${this.age} years old${punctuation}`);
}

// CALL - invoke immediately, arguments individually
introduce.call(person, 'Hello', '!');
// Output: "Hello, I'm Rahul, 25 years old!"

// APPLY - invoke immediately, arguments as array
introduce.apply(person, ['Namaste', '.']);
// Output: "Namaste, I'm Rahul, 25 years old."

// BIND - returns new function, doesn't invoke
const boundIntroduce = introduce.bind(person, 'Hi');
boundIntroduce('!!'); // Can still pass remaining arguments
// Output: "Hi, I'm Rahul, 25 years old!!"

// Practical use case 1: Borrowing methods
const person1 = {
  name: 'Amit',
  greet() {
    console.log(`Hello, ${this.name}`);
  }
};

const person2 = { name: 'Priya' };
person1.greet.call(person2); // "Hello, Priya"

// Practical use case 2: Finding max in array
const numbers = [5, 6, 2, 3, 7];
const max = Math.max.apply(null, numbers); // 7
// Modern way: Math.max(...numbers)

// Practical use case 3: Event handlers
class Button {
  constructor(label) {
    this.label = label;
    this.clicks = 0;
  }
  
  // ❌ Wrong - loses 'this' context
  handleClickWrong() {
    this.clicks++;
    console.log(`${this.label}: ${this.clicks} clicks`);
  }
  
  // ✅ Solution 1: Bind in constructor
  constructor(label) {
    this.label = label;
    this.clicks = 0;
    this.handleClick = this.handleClick.bind(this);
  }
  
  handleClick() {
    this.clicks++;
    console.log(`${this.label}: ${this.clicks} clicks`);
  }
}

const btn = new Button('Submit');
// document.getElementById('btn').addEventListener('click', btn.handleClick);

// ✅ Solution 2: Arrow function
class ButtonArrow {
  constructor(label) {
    this.label = label;
    this.clicks = 0;
  }
  
  handleClick = () => {
    this.clicks++;
    console.log(`${this.label}: ${this.clicks} clicks`);
  }
}

// Practical use case 4: Partial application
function multiply(a, b) {
  return a * b;
}

const double = multiply.bind(null, 2); // Bind first argument
console.log(double(5)); // 10
console.log(double(10)); // 20

const triple = multiply.bind(null, 3);
console.log(triple(5)); // 15

// Chain binding
function showName() {
  console.log(this.name);
}

const bound1 = showName.bind({ name: 'First' });
const bound2 = bound1.bind({ name: 'Second' });
bound2(); // "First" - binding can't be changed!
```

---

#### Follow-up 4.2: What's the difference between arrow functions and regular functions?

**Interview Answer:**
"Arrow functions have lexical `this` binding (inherit from parent), no `arguments` object, can't be used as constructors, and have shorter syntax. Regular functions have dynamic `this` based on how they're called, have `arguments` object, can be constructors, and support `super` in classes."

**Code Example:**
```javascript
// 1. 'this' binding
const obj = {
  value: 42,
  
  regularFunction: function() {
    console.log(this.value); // 'this' is obj
  },
  
  arrowFunction: () => {
    console.log(this.value); // 'this' is from parent scope (window/undefined)
  },
  
  methodWithArrow: function() {
    const arrow = () => {
      console.log(this.value); // 'this' from parent (obj)
    };
    arrow();
  }
};

obj.regularFunction(); // 42
obj.arrowFunction(); // undefined
obj.methodWithArrow(); // 42

// 2. Arguments object
function regularFunc() {
  console.log(arguments); // Has arguments object
}

const arrowFunc = () => {
  // console.log(arguments); // ReferenceError
};

regularFunc(1, 2, 3); // [1, 2, 3]

// Arrow function workaround - rest parameters
const arrowWithRest = (...args) => {
  console.log(args); // [1, 2, 3]
};
arrowWithRest(1, 2, 3);

// 3. Constructor
function RegularConstructor(name) {
  this.name = name;
}
const obj1 = new RegularConstructor('Rahul'); // Works

const ArrowConstructor = (name) => {
  this.name = name;
};
// const obj2 = new ArrowConstructor('Priya'); // TypeError: not a constructor

// 4. Prototype
RegularConstructor.prototype.greet = function() {
  console.log(`Hi, ${this.name}`);
};
// Arrow functions don't have prototype

// 5. When to use what
class Counter {
  constructor() {
    this.count = 0;
    
    // ✅ Arrow function - preserves 'this'
    this.increment = () => {
      this.count++;
    };
  }
  
  // ✅ Regular method - when you need dynamic 'this'
  reset() {
    this.count = 0;
  }
  
  // ❌ Don't use arrow for methods (creates new function per instance)
  // increment = () => { this.count++; }
}

// 6. Array methods
const numbers = [1, 2, 3, 4, 5];

// Arrow functions are perfect for array methods
const doubled = numbers.map(n => n * 2);
const evens = numbers.filter(n => n % 2 === 0);
const sum = numbers.reduce((acc, n) => acc + n, 0);

// 7. Implicit return
const add = (a, b) => a + b; // Returns a + b
const addExplicit = (a, b) => { return a + b; };

// Object literal requires parentheses
const makeObj = (name, age) => ({ name, age });

// 8. Can't use 'super'
class Parent {
  constructor() {
    this.type = 'parent';
  }
}

class Child extends Parent {
  constructor() {
    super(); // Works in constructor
  }
  
  regularMethod() {
    super.constructor(); // Works in regular method
  }
  
  // arrowMethod = () => {
  //   super.constructor(); // SyntaxError
  // }
}
```

---

#### Follow-up 4.3: How does `this` work in classes?

**Interview Answer:**
"In class methods, `this` refers to the instance of the class. However, when methods are passed as callbacks, they lose their context. Solutions include binding in constructor, using arrow function class fields, or using arrow functions when calling the method. Arrow function fields are the modern preferred approach."

**Code Example:**
```javascript
// Basic class 'this'
class Person {
  constructor(name) {
    this.name = name;
  }
  
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }
}

const person = new Person('Rahul');
person.greet(); // "Hello, I'm Rahul" - 'this' is person

// ❌ PROBLEM: Lost context
const greetFunc = person.greet;
greetFunc(); // TypeError: Cannot read property 'name' of undefined

// ✅ SOLUTION 1: Bind in constructor
class PersonBind {
  constructor(name) {
    this.name = name;
    this.greet = this.greet.bind(this);
  }
  
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }
}

const person1 = new PersonBind('Amit');
const greet1 = person1.greet;
greet1(); // "Hello, I'm Amit" - Works!

// ✅ SOLUTION 2: Arrow function (Modern way - Recommended)
class PersonArrow {
  constructor(name) {
    this.name = name;
  }
  
  greet = () => {
    console.log(`Hello, I'm ${this.name}`);
  }
}

const person2 = new PersonArrow('Priya');
const greet2 = person2.greet;
greet2(); // "Hello, I'm Priya" - Works!

// React component example
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    
    // Option 1: Bind in constructor
    this.handleClick = this.handleClick.bind(this);
  }
  
  // Option 2: Arrow function (better)
  handleClickArrow = () => {
    this.setState({ count: this.state.count + 1 });
  }
  
  handleClick() {
    this.setState({ count: this.state.count + 1 });
  }
  
  render() {
    return (
      <div>
        {/* Both work */}
        <button onClick={this.handleClick}>Click 1</button>
        <button onClick={this.handleClickArrow}>Click 2</button>
        
        {/* ❌ Wrong - creates new function every render */}
        <button onClick={this.handleClick.bind(this)}>Click 3</button>
        <button onClick={() => this.handleClick()}>Click 4</button>
      </div>
    );
  }
}

// Static methods - 'this' refers to the class
class Calculator {
  static add(a, b) {
    return a + b;
  }
  
  static multiply = (a, b) => {
    return a * b;
  }
}

console.log(Calculator.add(5, 3)); // 8
// Static methods are called on the class, not instance

// Inheritance and 'this'
class Animal {
  constructor(name) {
    this.name = name;
  }
  
  speak() {
    console.log(`${this.name} makes a sound`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Must call super to initialize 'this'
    this.breed = breed;
  }
  
  speak() {
    super.speak(); // Call parent method
    console.log(`${this.name} barks`);
  }
}

const dog = new Dog('Buddy', 'Labrador');
dog.speak();
// Output:
// Buddy makes a sound
// Buddy barks
```

---

### Q5: What is the difference between `==` and `===`?

**Interview Answer:**
"`==` performs type coercion before comparison, which can lead to unexpected results. `===` checks both value and type without conversion. It's best practice to always use `===` to avoid bugs caused by type coercion."

**Code Example:**
```javascript
// == converts types before comparing
console.log(5 == "5");     // true (string "5" converted to number)
console.log(0 == false);   // true
console.log(null == undefined); // true

// === compares without type conversion
console.log(5 === "5");    // false (number vs string)
console.log(0 === false);  // false (number vs boolean)
console.log(null === undefined); // false
```

---

#### Follow-up 5.1: How would you compare two objects for equality?

**Interview Answer:**
"Objects are compared by reference in JavaScript, not by value. `==` and `===` both check if they're the same object in memory. To compare values, you need to manually compare properties, use JSON.stringify for simple objects, or use libraries like Lodash's isEqual for deep comparison."

**Code Example:**
```javascript
// Reference comparison
const obj1 = { name: 'Rahul', age: 25 };
const obj2 = { name: 'Rahul', age: 25 };
const obj3 = obj1;

console.log(obj1 == obj2);   // false - different objects
console.log(obj1 === obj2);  // false - different references
console.log(obj1 === obj3);  // true - same reference

// ✅ SOLUTION 1: JSON.stringify (simple objects only)
function shallowEqual(obj1, obj2) {
  return JSON.stringify(obj1) === JSON.stringify(obj2);
}

console.log(shallowEqual(obj1, obj2)); // true
// ⚠️ Limitations:
// - Property order matters
// - Doesn't work with functions, undefined, Symbols
// - Doesn't handle circular references

// ✅ SOLUTION 2: Manual comparison (shallow)
function shallowCompare(obj1, obj2) {
  const keys1 = Object.keys(obj1);
  const keys2 = Object.keys(obj2);
  
  if (keys1.length !== keys2.length) return false;
  
  for (let key of keys1) {
    if (obj1[key] !== obj2[key]) return false;
  }
  
  return true;
}

console.log(shallowCompare(obj1, obj2)); // true

// ✅ SOLUTION 3: Deep comparison
function deepEqual(obj1, obj2) {
  // Same reference
  if (obj1 === obj2) return true;
  
  // Check if both are objects
  if (
    typeof obj1 !== 'object' || obj1 === null ||
    typeof obj2 !== 'object' || obj2 === null
  ) {
    return false;
  }
  
  const keys1 = Object.keys(obj1);
  const keys2 = Object.keys(obj2);
  
  if (keys1.length !== keys2.length) return false;
  
  for (let key of keys1) {
    if (!keys2.includes(key)) return false;
    
    // Recursive comparison
    if (!deepEqual(obj1[key], obj2[key])) return false;
  }
  
  return true;
}

const nested1 = { a: 1, b: { c: 2 } };
const nested2 = { a: 1, b: { c: 2 } };
console.log(deepEqual(nested1, nested2)); // true

// ✅ SOLUTION 4: Using Lodash (production code)
// const _ = require('lodash');
// console.log(_.isEqual(obj1, obj2)); // true

// Array comparison
const arr1 = [1, 2, 3];
const arr2 = [1, 2, 3];
console.log(arr1 === arr2); // false - different references

function arrayEqual(arr1, arr2) {
  if (arr1.length !== arr2.length) return false;
  return arr1.every((val, index) => val === arr2[index]);
}

console.log(arrayEqual(arr1, arr2)); // true

// Set comparison
function setEqual(set1, set2) {
  if (set1.size !== set2.size) return false;
  for (let item of set1) {
    if (!set2.has(item)) return false;
  }
  return true;
}

const set1 = new Set([1, 2, 3]);
const set2 = new Set([1, 2, 3]);
console.log(setEqual(set1, set2)); // true
```

---

#### Follow-up 5.2: What is type coercion?

**Interview Answer:**
"Type coercion is JavaScript's automatic conversion of values from one type to another. It can be implicit (done automatically) or explicit (done manually using Number(), String(), Boolean()). Implicit coercion happens with operators like +, -, ==, which can lead to unexpected results."

**Code Example:**
```javascript
// IMPLICIT COERCION (Automatic)

// 1. String coercion with +
console.log('5' + 3);        // "53" (number to string)
console.log('Hello' + true); // "Hellotrue"
console.log('5' + null);     // "5null"

// 2. Number coercion with -, *, /
console.log('5' - 3);        // 2 (string to number)
console.log('10' * '2');     // 20
console.log('12' / '3');     // 4

// 3. Boolean coercion
if ('hello') {
  console.log('Truthy'); // All non-empty strings are truthy
}

if (0) {
  console.log('Never runs'); // 0 is falsy
}

// 4. Comparison coercion with ==
console.log(5 == '5');         // true (string to number)
console.log(0 == false);       // true
console.log('' == false);      // true
console.log(null == undefined);// true
console.log('0' == false);     // true

// EXPLICIT COERCION (Manual)

// 1. To String
const num = 42;
const str1 = String(num);        // "42"
const str2 = num.toString();     // "42"
const str3 = num + '';           // "42"

// 2. To Number
const str = '42';
const num1 = Number(str);        // 42
const num2 = parseInt(str);      // 42
const num3 = parseFloat('42.5'); // 42.5
const num4 = +str;               // 42 (unary +)

// 3. To Boolean
const bool1 = Boolean(1);        // true
const bool2 = Boolean(0);        // false
const bool3 = !!1;               // true (double negation)

// FALSY VALUES (convert to false)
const falsyValues = [
  false,
  0,
  -0,
  0n, // BigInt zero
  '', // empty string
  null,
  undefined,
  NaN
];

falsyValues.forEach(val => {
  console.log(Boolean(val)); // All false
});

// TRUTHY VALUES (everything else)
console.log(Boolean('0'));       // true (non-empty string)
console.log(Boolean('false'));   // true
console.log(Boolean([]));        // true (empty array)
console.log(Boolean({}));        // true (empty object)
console.log(Boolean(function(){})); // true

// TRICKY CASES
console.log([] + []);            // "" (empty string)
console.log([] + {});            // "[object Object]"
console.log({} + []);            // 0 (or "[object Object]" in some contexts)
console.log([1, 2] + [3, 4]);    // "1,23,4"

console.log(true + true);        // 2 (true = 1)
console.log(true + false);       // 1
console.log([] == ![]);          // true (weird!)

// Explanation of [] == ![]
// Step 1: ![] becomes false (empty array is truthy, so NOT is false)
// Step 2: [] == false
// Step 3: [] becomes "" (ToPrimitive)
// Step 4: "" == false
// Step 5: "" becomes 0, false becomes 0
// Step 6: 0 == 0 is true

// BEST PRACTICES
// ✅ Use === instead of ==
// ✅ Use explicit conversion
// ✅ Validate input types
// ❌ Don't rely on implicit coercion
```

---

#### Follow-up 5.3: When is it okay to use `==`?

**Interview Answer:**
"It's generally acceptable to use `==` when checking for `null` or `undefined` together, as `x == null` is a concise way to check for both. Some developers also use it when they specifically want type coercion. However, for most cases, `===` is recommended for clarity and to avoid bugs."

**Code Example:**
```javascript
// ✅ ACCEPTABLE USE: Checking for null/undefined
function processValue(value) {
  // Checks both null and undefined
  if (value == null) {
    console.log('Value is null or undefined');
    return;
  }
  
  // Equivalent to:
  if (value === null || value === undefined) {
    console.log('Value is null or undefined');
    return;
  }
  
  console.log('Value exists:', value);
}

processValue(null);      // Value is null or undefined
processValue(undefined); // Value is null or undefined
processValue(0);         // Value exists: 0
processValue('');        // Value exists: ''

// ✅ ACCEPTABLE: When you specifically want coercion
function checkNumber(input) {
  // Intentionally allowing "5" to equal 5
  if (input == 5) {
    return true;
  }
  return false;
}

console.log(checkNumber(5));    // true
console.log(checkNumber('5'));  // true (intended)

// ❌ PROBLEMS WITH ==

// 1. Empty string equals false
if (userInput == false) {
  // This triggers for "" too!
}

// Better:
if (!userInput) {
  // Explicitly check for falsy
}

// 2. Unexpected type conversions
const result = '0' == false; // true (surprising!)

// 3. Array comparisons
console.log([] == false);    // true (weird!)
console.log([0] == false);   // true
console.log([''] == false);  // true

// SUMMARY TABLE
/*
Comparison          | ==    | ===
--------------------|-------|-------
5 == "5"           | true  | false
0 == false         | true  | false
null == undefined  | true  | false
[] == ![]          | true  | false
'' == false        | true  | false
*/

// ✅ RECOMMENDED PRACTICE
function betterNullCheck(value) {
  // Modern approach
  if (value === null || value === undefined) {
    return 'No value';
  }
  
  // Or using nullish coalescing
  const result = value ?? 'default';
  return result;
}

// Optional chaining (modern way to handle null/undefined)
const user = {
  address: {
    city: 'Mumbai'
  }
};

console.log(user?.address?.city);      // "Mumbai"
console.log(user?.contact?.phone);     // undefined (no error)

// Nullish coalescing (better than ||)
const port = process.env.PORT ?? 3000; // Only replaces null/undefined
const port2 = process.env.PORT || 3000; // Replaces all falsy values (0, '', false)
```

---

## REACT.JS

### Q6: What is the difference between Props and State?

**Interview Answer:**
"Props are read-only data passed from parent to child components, while state is internal data managed by the component itself. Props can't be modified by the child, but state can be updated using setState or hooks like useState."

**Code Example:**
```javascript
// PROPS - passed from parent to child (read-only)
function ChildComponent(props) {
  // props.name = "New Name"; // ❌ Cannot modify props!
  return <h1>Hello, {props.name}</h1>;
}

function ParentComponent() {
  return <ChildComponent name="Rahul" />;
}

// STATE - managed within component (can be changed)
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); // State
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

---

#### Follow-up 6.1: How do you pass data from child to parent?

**Interview Answer:**
"You can't directly pass data from child to parent, but you can pass a callback function as a prop from parent to child. The child calls this function with data as arguments, effectively sending data back up to the parent component."

**Code Example:**
```javascript
// Parent component
function ParentComponent() {
  const [childData, setChildData] = useState('');
  
  // Callback function passed to child
  const handleDataFromChild = (data) => {
    setChildData(data);
    console.log('Received from child:', data);
  };
  
  return (
    <div>
      <h1>Parent Component</h1>
      <p>Data from child: {childData}</p>
      <ChildComponent onSendData={handleDataFromChild} />
    </div>
  );
}

// Child component
function ChildComponent({ onSendData }) {
  const [inputValue, setInputValue] = useState('');
  
  const handleSubmit = () => {
    // Call parent's function with data
    onSendData(inputValue);
  };
  
  return (
    <div>
      <h2>Child Component</h2>
      <input 
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
      />
      <button onClick={handleSubmit}>Send to Parent</button>
    </div>
  );
}

// More practical example: Form submission
function UserForm() {
  const [users, setUsers] = useState([]);
  
  const handleAddUser = (newUser) => {
    setUsers([...users, newUser]);
  };
  
  return (
    <div>
      <h1>Users: {users.length}</h1>
      <UserFormInput onSubmit={handleAddUser} />
      <UserList users={users} />
    </div>
  );
}

function UserFormInput({ onSubmit }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  
  const handleSubmit = (e) => {
    e.preventDefault();
    onSubmit({ name, email });
    setName('');
    setEmail('');
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      <button type="submit">Add User</button>
    </form>
  );
}

// Multiple levels deep - using Context or state management
// For deeply nested components, use Context API
const DataContext = createContext();

function GrandParent() {
  const [sharedData, setSharedData] = useState('');
  
  return (
    <DataContext.Provider value={{ sharedData, setSharedData }}>
      <Parent />
    </DataContext.Provider>
  );
}

function Parent() {
  return <Child />;
}

function Child() {
  const { sharedData, setSharedData } = useContext(DataContext);
  
  return (
    <button onClick={() => setSharedData('Data from deep child')}>
      Send to GrandParent
    </button>
  );
}
```

---

#### Follow-up 6.2: What is prop drilling and how to avoid it?

**Interview Answer:**
"Prop drilling is passing props through multiple levels of components that don't need them, just to reach a deeply nested component. Solutions include Context API for global state, component composition, state management libraries like Redux, or custom hooks for shared logic."

**Code Example:**
```javascript
// ❌ PROP DRILLING PROBLEM
function App() {
  const [user, setUser] = useState({ name: 'Rahul', role: 'admin' });
  
  return <Dashboard user={user} setUser={setUser} />;
}

function Dashboard({ user, setUser }) {
  // Dashboard doesn't use user, just passes it down
  return <Sidebar user={user} setUser={setUser} />;
}

function Sidebar({ user, setUser }) {
  // Sidebar doesn't use user, just passes it down
  return <UserProfile user={user} setUser={setUser} />;
}

function UserProfile({ user, setUser }) {
  // Finally uses user!
  return <div>{user.name} - {user.role}</div>;
}

// ✅ SOLUTION 1: Context API
import { createContext, useContext, useState } from 'react';

const UserContext = createContext();

function App() {
  const [user, setUser] = useState({ name: 'Rahul', role: 'admin' });
  
  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Dashboard />
    </UserContext.Provider>
  );
}

function Dashboard() {
  // No props needed!
  return <Sidebar />;
}

function Sidebar() {
  // No props needed!
  return <UserProfile />;
}

function UserProfile() {
  const { user, setUser } = useContext(UserContext);
  return <div>{user.name} - {user.role}</div>;
}

// ✅ SOLUTION 2: Component Composition
function App() {
  const [user, setUser] = useState({ name: 'Rahul', role: 'admin' });
  
  return (
    <Dashboard>
      <Sidebar>
        <UserProfile user={user} setUser={setUser} />
      </Sidebar>
    </Dashboard>
  );
}

function Dashboard({ children }) {
  return <div className="dashboard">{children}</div>;
}

function Sidebar({ children }) {
  return <aside>{children}</aside>;
}

// ✅ SOLUTION 3: Custom Hook
function useUser() {
  const [user, setUser] = useState({ name: 'Rahul', role: 'admin' });
  return { user, setUser };
}

// Each component that needs user can call the hook
function UserProfile() {
  const { user, setUser } = useUser();
  return <div>{user.name}</div>;
}

// ✅ SOLUTION 4: State Management (Redux/Zustand)
// Using Zustand (simpler than Redux)
import create from 'zustand';

const useStore = create((set) => ({
  user: { name: 'Rahul', role: 'admin' },
  setUser: (user) => set({ user })
}));

function UserProfile() {
  const { user, setUser } = useStore();
  return <div>{user.name}</div>;
}

// Real-world example with theme
const ThemeContext = createContext();

function App() {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Page />
    </ThemeContext.Provider>
  );
}

function Page() {
  return (
    <div>
      <Header />
      <Content />
    </div>
  );
}

function Header() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <header className={theme}>
      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        Toggle Theme
      </button>
    </header>
  );
}

function Content() {
  const { theme } = useContext(ThemeContext);
  return <main className={theme}>Content</main>;
}
```

---

#### Follow-up 6.3: When should you use state vs props?

**Interview Answer:**
"Use props when data comes from a parent component and shouldn't be modified by the child. Use state when the component needs to track changing data internally. If multiple components need the same data, lift the state up to their common parent and pass it as props."

**Code Example:**
```javascript
// ❌ WRONG: Using state when props should be used
function DisplayName() {
  const [name, setName] = useState('Rahul'); // Hardcoded - should be prop!
  return <h1>{name}</h1>;
}

// ✅ CORRECT: Use props for external data
function DisplayName({ name }) {
  return <h1>{name}</h1>;
}

// ❌ WRONG: Trying to modify props
function Counter({ count }) {
  const handleClick = () => {
    count++; // Can't modify props!
  };
  return <button onClick={handleClick}>{count}</button>;
}

// ✅ CORRECT: Use state for data that changes
function Counter() {
  const [count, setCount] = useState(0);
  const handleClick = () => {
    setCount(count + 1);
  };
  return <button onClick={handleClick}>{count}</button>;
}

// WHEN TO USE WHAT

// 1. STATE: Component-specific data that changes
function SearchBar() {
  const [query, setQuery] = useState(''); // Only SearchBar needs this
  
  return (
    <input 
      value={query}
      onChange={(e) => setQuery(e.target.value)}
    />
  );
}

// 2. PROPS: Data from parent
function SearchBar({ onSearch }) {
  const [query, setQuery] = useState('');
  
  const handleSubmit = () => {
    onSearch(query); // Send to parent via callback
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
    </form>
  );
}

// 3. LIFTING STATE: Multiple components need same data
function ProductPage() {
  const [selectedSize, setSelectedSize] = useState('M');
  
  return (
    <div>
      <SizeSelector selected={selectedSize} onSelect={setSelectedSize} />
      <PriceDisplay size={selectedSize} />
      <AddToCart size={selectedSize} />
    </div>
  );
}

// 4. DERIVED STATE: Calculate from props/state (don't store)
function Cart({ items }) {
  // ❌ Don't store total in state
  // const [total, setTotal] = useState(0);
  
  // ✅ Calculate from props
  const total = items.reduce((sum, item) => sum + item.price, 0);
  
  return <div>Total: ${total}</div>;
}

// 5. CONTROLLED vs UNCONTROLLED
// Controlled - React manages state (preferred)
function ControlledInput() {
  const [value, setValue] = useState('');
  return <input value={value} onChange={(e) => setValue(e.target.value)} />;
}

// Uncontrolled - DOM manages state
function UncontrolledInput() {
  const inputRef = useRef();
  return <input ref={inputRef} />;
}

// DECISION TREE
/*
Does data change over time?
  NO → Use props or constants
  YES →
    Does only this component need it?
      YES → Use state
      NO → Lift state to parent, pass as props
*/
```

---

### Q7: Explain useState and useEffect hooks

**Interview Answer:**
"`useState` is a hook that lets you add state to functional components, returning a state value and a function to update it. `useEffect` lets you perform side effects like data fetching, subscriptions, or DOM manipulation. It runs after render and can optionally clean up."

**Code Example:**
```javascript
import { useState, useEffect } from 'react';

function UserProfile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetch('https://api.example.com/user')
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      });
    
    return () => {
      console.log("Component unmounting");
    };
  }, []);
  
  if (loading) return <p>Loading...</p>;
  return <h1>Welcome, {user.name}</h1>;
}
```

---

#### Follow-up 7.1: What happens if you don't provide a dependency array?

**Interview Answer:**
"Without a dependency array, useEffect runs after every render, which can cause infinite loops if you update state inside it. An empty array `[]` runs only once on mount. With dependencies `[count]`, it runs when those specific values change."

**Code Example:**
```javascript
import { useState, useEffect } from 'react';

// ❌ INFINITE LOOP - No dependency array
function InfiniteLoop() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    setCount(count + 1); // Runs after every render
    // This causes re-render, which triggers useEffect again!
  }); // No dependency array
  
  return <div>{count}</div>; // Keeps incrementing forever!
}

// ✅ RUN ONCE - Empty dependency array
function RunOnce() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    console.log('Runs only once on mount');
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data));
  }, []); // Empty array = componentDidMount
  
  return <div>{data}</div>;
}

// ✅ RUN ON SPECIFIC CHANGES - With dependencies
function RunOnChange() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('Rahul');
  
  useEffect(() => {
    console.log(`Count changed to: ${count}`);
    // Only runs when 'count' changes, not when 'name' changes
  }, [count]); // Dependency array with count
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <input value={name} onChange={(e) => setName(e.target.value)} />
    </div>
  );
}

// COMPARISON TABLE
/*
Dependency Array | When useEffect Runs
----------------|---------------------
No array        | After every render
[]              | Only on mount (once)
[a]             | When 'a' changes
[a, b]          | When 'a' or 'b' changes
*/

// Real example: Fetching data based on user ID
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    console.log(`Fetching user ${userId}`);
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]); // Re-fetch when userId changes
  
  if (!user) return <div>Loading...</div>;
  return <div>{user.name}</div>;
}

// Multiple useEffects for different concerns
function Dashboard() {
  const [user, setUser] = useState(null);
  const [notifications, setNotifications] = useState([]);
  
  // Effect 1: Fetch user (runs once)
  useEffect(() => {
    fetch('/api/user')
      .then(res => res.json())
      .then(data => setUser(data));
  }, []);
  
  // Effect 2: Fetch notifications (runs when user changes)
  useEffect(() => {
    if (user) {
      fetch(`/api/notifications?userId=${user.id}`)
        .then(res => res.json())
        .then(data => setNotifications(data));
    }
  }, [user]); // Only when user is set
  
  return <div>...</div>;
}

// Objects in dependency array (common mistake)
function DataFetcher() {
  const [filters, setFilters] = useState({ category: 'tech', page: 1 });
  
  // ❌ WRONG - Creates new object reference every render
  useEffect(() => {
    fetch(`/api/data`, {
      method: 'POST',
      body: JSON.stringify({ category: 'tech', page: 1 })
    });
  }, [{ category: 'tech', page: 1 }]); // New object every time!
  
  // ✅ CORRECT - Use individual values or useMemo
  useEffect(() => {
    fetch(`/api/data`, {
      method: 'POST',
      body: JSON.stringify(filters)
    });
  }, [filters.category, filters.page]); // Track specific properties
}
```

---

#### Follow-up 7.2: How do you prevent infinite loops in useEffect?

**Interview Answer:**
"Infinite loops happen when useEffect updates state that triggers a re-render, which runs useEffect again. Prevention: use proper dependency arrays, avoid updating dependencies inside useEffect, use functional updates for state, or use refs for values that shouldn't trigger re-renders."

**Code Example:**
```javascript
import { useState, useEffect, useRef, useCallback } from 'react';

// ❌ PROBLEM 1: Missing dependency array
function InfiniteLoop1() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    setCount(count + 1); // Causes re-render → triggers useEffect → infinite loop
  }); // No dependency array!
  
  return <div>{count}</div>;
}

// ✅ SOLUTION 1: Add dependency array
function Fixed1() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    setCount(count + 1);
  }, []); // Runs only once
  
  return <div>{count}</div>;
}

// ❌ PROBLEM 2: Dependency in effect
function InfiniteLoop2() {
  const [count, setCount] = useState(0);
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetch(`/api/data?count=${count}`)
      .then(res => res.json())
      .then(result => {
        setData(result);
        setCount(count + 1); // Updates dependency!
      });
  }, [count]); // This triggers effect again!
}

// ✅ SOLUTION 2: Use functional update
function Fixed2() {
  const [count, setCount] = useState(0);
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetch(`/api/data?count=${count}`)
      .then(res => res.json())
      .then(result => {
        setData(result);
        setCount(c => c + 1); // Functional update - doesn't need count in deps
      });
  }, []); // Or limit how many times it should run
}

// ❌ PROBLEM 3: Object/Array in dependencies
function InfiniteLoop3() {
  const [data, setData] = useState(null);
  const options = { limit: 10, sort: 'asc' }; // New object every render!
  
  useEffect(() => {
    fetch('/api/data', {
      method: 'POST',
      body: JSON.stringify(options)
    })
      .then(res => res.json())
      .then(result => setData(result));
  }, [options]); // options is always "different"!
}

// ✅ SOLUTION 3: Use useMemo or move outside component
const OPTIONS = { limit: 10, sort: 'asc' }; // Outside component

function Fixed3() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetch('/api/data', {
      method: 'POST',
      body: JSON.stringify(OPTIONS)
    })
      .then(res => res.json())
      .then(result => setData(result));
  }, []); // OPTIONS is constant
  
  return <div>{data}</div>;
}

// Or use useMemo
function Fixed3Alt() {
  const [data, setData] = useState(null);
  const options = useMemo(() => ({ limit: 10, sort: 'asc' }), []);
  
  useEffect(() => {
    fetch('/api/data', {
      method: 'POST',
      body: JSON.stringify(options)
    })
      .then(res => res.json())
      .then(result => setData(result));
  }, [options]);
  
  return <div>{data}</div>;
}

// ❌ PROBLEM 4: Function in dependencies
function InfiniteLoop4() {
  const [data, setData] = useState(null);
  
  const fetchData = () => { // New function every render!
    return fetch('/api/data').then(res => res.json());
  };
  
  useEffect(() => {
    fetchData().then(result => setData(result));
  }, [fetchData]); // fetchData changes every render!
}

// ✅ SOLUTION 4: Use useCallback
function Fixed4() {
  const [data, setData] = useState(null);
  
  const fetchData = useCallback(() => {
    return fetch('/api/data').then(res => res.json());
  }, []); // Memoized function
  
  useEffect(() => {
    fetchData().then(result => setData(result));
  }, [fetchData]);
  
  return <div>{data}</div>;
}

// ✅ BETTER: Define function inside useEffect
function Fixed4Alt() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    const fetchData = () => {
      return fetch('/api/data').then(res => res.json());
    };
    
    fetchData().then(result => setData(result));
  }, []); // No external dependencies
  
  return <div>{data}</div>;
}

// Using refs for values that shouldn't trigger re-renders
function Timer() {
  const [count, setCount] = useState(0);
  const intervalRef = useRef(null);
  
  useEffect(() => {
    intervalRef.current = setInterval(() => {
      setCount(c => c + 1); // Functional update
    }, 1000);
    
    return () => clearInterval(intervalRef.current);
  }, []); // No dependencies needed!
  
  return <div>Count: {count}</div>;
}

// BEST PRACTICES SUMMARY
/*
1. Always provide dependency array
2. Use functional updates when updating state based on previous state
3. Move constants outside component
4. Use useMemo for objects/arrays in dependencies
5. Use useCallback for functions in dependencies
6. Define functions inside useEffect when possible
7. Use refs for values that shouldn't cause re-renders
8. Use ESLint's exhaustive-deps rule
*/
```

---

#### Follow-up 7.3: What's the difference between useEffect and useLayoutEffect?

**Interview Answer:**
"`useEffect` runs asynchronously after browser paint, suitable for most side effects. `useLayoutEffect` runs synchronously before browser paint, useful for DOM measurements or preventing visual flicker. Use useLayoutEffect sparingly as it can block visual updates and hurt performance."

**Code Example:**
```javascript
import { useState, useEffect, useLayoutEffect, useRef } from 'react';

// TIMING DIFFERENCE
function TimingExample() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    console.log('useEffect:', count);
    // Runs AFTER browser has painted the screen
  }, [count]);
  
  useLayoutEffect(() => {
    console.log('useLayoutEffect:', count);
    // Runs BEFORE browser paints the screen
  }, [count]);
  
  console.log('Render:', count);
  
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// Order of execution when count changes:
// 1. Render: 1
// 2. useLayoutEffect: 1 (before paint)
// 3. Browser paints
// 4. useEffect: 1 (after paint)

// ✅ USE CASE 1: Preventing flicker with useLayoutEffect
function FlickerPrevention() {
  const [height, setHeight] = useState(0);
  const divRef = useRef(null);
  
  // ❌ useEffect - causes visible flicker
  useEffect(() => {
    setHeight(divRef.current.clientHeight);
  }, []);
  
  // ✅ useLayoutEffect - no flicker
  useLayoutEffect(() => {
    setHeight(divRef.current.clientHeight);
    // Runs before paint, so user never sees wrong height
  }, []);
  
  return (
    <div ref={divRef}>
      <p>Div height: {height}px</p>
    </div>
  );
}

// ✅ USE CASE 2: DOM measurements
function TooltipPosition() {
  const [position, setPosition] = useState({ top: 0, left: 0 });
  const buttonRef = useRef(null);
  const tooltipRef = useRef(null);
  
  useLayoutEffect(() => {
    if (buttonRef.current && tooltipRef.current) {
      const buttonRect = buttonRef.current.getBoundingClientRect();
      const tooltipRect = tooltipRef.current.getBoundingClientRect();
      
      // Calculate position before browser paints
      setPosition({
        top: buttonRect.bottom + 5,
        left: buttonRect.left + (buttonRect.width / 2) - (tooltipRect.width / 2)
      });
    }
  }, []);
  
  return (
    <div>
      <button ref={buttonRef}>Hover me</button>
      <div 
        ref={tooltipRef}
        style={{ position: 'absolute', ...position }}
      >
        Tooltip
      </div>
    </div>
  );
}

// ✅ USE CASE 3: Animations/Scroll positions
function ScrollToBottom() {
  const messagesRef = useRef(null);
  const [messages, setMessages] = useState([]);
  
  useLayoutEffect(() => {
    // Scroll to bottom before paint - smooth experience
    if (messagesRef.current) {
      messagesRef.current.scrollTop = messagesRef.current.scrollHeight;
    }
  }, [messages]);
  
  return (
    <div ref={messagesRef} className="messages">
      {messages.map(msg => <div key={msg.id}>{msg.text}</div>)}
    </div>
  );
}

// ❌ WHEN NOT TO USE useLayoutEffect
function DataFetching() {
  const [data, setData] = useState(null);
  
  // ❌ Don't use useLayoutEffect for async operations
  useLayoutEffect(() => {
    fetch('/api/data') // Blocks browser paint!
      .then(res => res.json())
      .then(result => setData(result));
  }, []);
  
  // ✅ Use useEffect for async operations
  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(result => setData(result));
  }, []);
}

// Visual comparison
function VisualComparison() {
  const [show, setShow] = useState(false);
  
  // With useEffect - might see flash of old value
  useEffect(() => {
    // DOM updates visible before this runs
  }, [show]);
  
  // With useLayoutEffect - no flash
  useLayoutEffect(() => {
    // DOM updates NOT visible until this completes
  }, [show]);
}

// DECISION FLOWCHART
/*
Need to mutate DOM before paint?
  YES → useLayoutEffect
  NO → useEffect (default)

Need to read DOM measurements?
  YES → useLayoutEffect
  NO → useEffect

Async operation (fetch, setTimeout)?
  → Always useEffect

Visual flicker occurring?
  → Try useLayoutEffect

Performance issue?
  → Check if useLayoutEffect is blocking, switch to useEffect
*/

// Server-side rendering warning
function SSRComponent() {
  useLayoutEffect(() => {
    // ⚠️ Warning in SSR: useLayoutEffect does nothing on server
    // Solution: Use useEffect or check if window exists
    if (typeof window !== 'undefined') {
      // DOM operations
    }
  }, []);
}

// SUMMARY
/*
useEffect:
- Runs AFTER paint (asynchronous)
- Doesn't block browser
- Use for: data fetching, subscriptions, timers
- Default choice for most cases

useLayoutEffect:
- Runs BEFORE paint (synchronous)
- Blocks browser until complete
- Use for: DOM measurements, preventing flicker, animations
- Performance cost - use sparingly
*/
```

---

### Q8: What are Controlled vs Uncontrolled Components?

**Interview Answer:**
"Controlled components have their form data handled by React state, with value and onChange props. Uncontrolled components store their own state internally in the DOM, accessed via refs. Controlled components are preferred for better control and validation."

**Code Example:**
```javascript
import { useState, useRef } from 'react';

// CONTROLLED - React controls the input value
function ControlledForm() {
  const [name, setName] = useState('');
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Name:", name);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <button>Submit</button>
    </form>
  );
}

// UNCONTROLLED - DOM controls the input value
function UncontrolledForm() {
  const nameRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Name:", nameRef.current.value);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <button>Submit</button>
    </form>
  );
}
```

---

[CONTINUING IN NEXT FILE DUE TO LENGTH...]


#### Follow-up 8.1: When would you use uncontrolled components?

**Interview Answer:**
"Uncontrolled components are useful when integrating with non-React code, handling file uploads, or when you need simple forms without validation. They're also appropriate when you don't need instant validation or dynamic behavior. However, controlled components are generally preferred for most React applications."

**Code Example:**
```javascript
import { useRef, useState } from 'react';

// ✅ USE CASE 1: File uploads (must be uncontrolled)
function FileUpload() {
  const fileInputRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    const file = fileInputRef.current.files[0];
    console.log('File:', file.name);
    
    // Upload file
    const formData = new FormData();
    formData.append('file', file);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input type="file" ref={fileInputRef} />
      <button>Upload</button>
    </form>
  );
}

// ✅ USE CASE 2: Simple form (no validation)
function SimpleForm() {
  const nameRef = useRef();
  const emailRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({
      name: nameRef.current.value,
      email: emailRef.current.value
    });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="Rahul" />
      <input ref={emailRef} defaultValue="rahul@example.com" />
      <button>Submit</button>
    </form>
  );
}

// ✅ USE CASE 3: Integrating with non-React libraries
function DatePicker() {
  const dateRef = useRef();
  
  useEffect(() => {
    // Initialize jQuery datepicker (example)
    // $(dateRef.current).datepicker();
  }, []);
  
  return <input ref={dateRef} type="text" />;
}

// ✅ USE CASE 4: Performance optimization (large forms)
function LargeForm() {
  // Instead of managing 100+ state variables:
  const formRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    const formData = new FormData(formRef.current);
    const data = Object.fromEntries(formData);
    console.log(data);
  };
  
  return (
    <form ref={formRef} onSubmit={handleSubmit}>
      <input name="field1" defaultValue="" />
      <input name="field2" defaultValue="" />
      {/* 100+ more fields */}
      <button>Submit</button>
    </form>
  );
}

// CONTROLLED vs UNCONTROLLED - When to use
/*
Use CONTROLLED when:
- Need validation
- Need instant feedback
- Conditional rendering based on input
- Dynamic forms
- Multiple inputs depend on each other

Use UNCONTROLLED when:
- Simple forms
- File uploads
- Integrating with non-React code
- Performance critical (large forms)
- One-time submission without validation
*/

// Hybrid approach
function HybridForm() {
  const [email, setEmail] = useState(''); // Controlled for validation
  const nameRef = useRef(); // Uncontrolled for simple field
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({
      name: nameRef.current.value,
      email: email
    });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <input 
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      {email && !email.includes('@') && <span>Invalid email</span>}
      <button>Submit</button>
    </form>
  );
}
```

---

#### Follow-up 8.2: How do you validate controlled form inputs?

**Interview Answer:**
"For controlled inputs, validate onChange to provide instant feedback, or onBlur for validation after user leaves the field. Use state to track errors, and prevent submission if validation fails. Libraries like Formik and React Hook Form simplify validation with schema support using Yup or Zod."

**Code Example:**
```javascript
import { useState } from 'react';

// BASIC VALIDATION
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});
  
  const validateEmail = (email) => {
    const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return regex.test(email);
  };
  
  const handleEmailChange = (e) => {
    const value = e.target.value;
    setEmail(value);
    
    // Instant validation
    if (value && !validateEmail(value)) {
      setErrors(prev => ({ ...prev, email: 'Invalid email format' }));
    } else {
      setErrors(prev => ({ ...prev, email: '' }));
    }
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    
    const newErrors = {};
    
    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!validateEmail(email)) {
      newErrors.email = 'Invalid email format';
    }
    
    if (!password) {
      newErrors.password = 'Password is required';
    } else if (password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    setErrors(newErrors);
    
    if (Object.keys(newErrors).length === 0) {
      console.log('Form submitted:', { email, password });
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input 
          type="email"
          value={email}
          onChange={handleEmailChange}
          placeholder="Email"
        />
        {errors.email && <span style={{color: 'red'}}>{errors.email}</span>}
      </div>
      
      <div>
        <input 
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Password"
        />
        {errors.password && <span style={{color: 'red'}}>{errors.password}</span>}
      </div>
      
      <button type="submit">Login</button>
    </form>
  );
}

// ADVANCED VALIDATION - Custom hook
function useFormValidation(initialValues, validationRules) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  
  const validate = (name, value) => {
    const rule = validationRules[name];
    if (!rule) return '';
    
    if (rule.required && !value) {
      return `${name} is required`;
    }
    
    if (rule.minLength && value.length < rule.minLength) {
      return `${name} must be at least ${rule.minLength} characters`;
    }
    
    if (rule.pattern && !rule.pattern.test(value)) {
      return rule.message || `Invalid ${name}`;
    }
    
    if (rule.custom) {
      return rule.custom(value);
    }
    
    return '';
  };
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues(prev => ({ ...prev, [name]: value }));
    
    if (touched[name]) {
      const error = validate(name, value);
      setErrors(prev => ({ ...prev, [name]: error }));
    }
  };
  
  const handleBlur = (e) => {
    const { name, value } = e.target;
    setTouched(prev => ({ ...prev, [name]: true }));
    
    const error = validate(name, value);
    setErrors(prev => ({ ...prev, [name]: error }));
  };
  
  const handleSubmit = (callback) => (e) => {
    e.preventDefault();
    
    const newErrors = {};
    Object.keys(values).forEach(name => {
      const error = validate(name, values[name]);
      if (error) newErrors[name] = error;
    });
    
    setErrors(newErrors);
    
    if (Object.keys(newErrors).length === 0) {
      callback(values);
    }
  };
  
  return {
    values,
    errors,
    touched,
    handleChange,
    handleBlur,
    handleSubmit
  };
}

// Using the custom hook
function RegistrationForm() {
  const { values, errors, touched, handleChange, handleBlur, handleSubmit } = useFormValidation(
    { username: '', email: '', password: '' },
    {
      username: {
        required: true,
        minLength: 3,
        pattern: /^[a-zA-Z0-9_]+$/,
        message: 'Username can only contain letters, numbers, and underscores'
      },
      email: {
        required: true,
        pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
        message: 'Invalid email format'
      },
      password: {
        required: true,
        minLength: 8,
        custom: (value) => {
          if (!/[A-Z]/.test(value)) return 'Password must contain uppercase letter';
          if (!/[a-z]/.test(value)) return 'Password must contain lowercase letter';
          if (!/[0-9]/.test(value)) return 'Password must contain number';
          return '';
        }
      }
    }
  );
  
  const onSubmit = (formData) => {
    console.log('Valid form data:', formData);
  };
  
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input 
          name="username"
          value={values.username}
          onChange={handleChange}
          onBlur={handleBlur}
          placeholder="Username"
        />
        {touched.username && errors.username && 
          <span style={{color: 'red'}}>{errors.username}</span>
        }
      </div>
      
      <div>
        <input 
          name="email"
          value={values.email}
          onChange={handleChange}
          onBlur={handleBlur}
          placeholder="Email"
        />
        {touched.email && errors.email && 
          <span style={{color: 'red'}}>{errors.email}</span>
        }
      </div>
      
      <div>
        <input 
          type="password"
          name="password"
          value={values.password}
          onChange={handleChange}
          onBlur={handleBlur}
          placeholder="Password"
        />
        {touched.password && errors.password && 
          <span style={{color: 'red'}}>{errors.password}</span>
        }
      </div>
      
      <button type="submit">Register</button>
    </form>
  );
}

// Using React Hook Form (recommended for production)
/*
import { useForm } from 'react-hook-form';
import * as yup from 'yup';
import { yupResolver } from '@hookform/resolvers/yup';

const schema = yup.object({
  email: yup.string().email().required(),
  password: yup.string().min(8).required()
}).required();

function FormWithLibrary() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: yupResolver(schema)
  });
  
  const onSubmit = (data) => console.log(data);
  
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}
      
      <input type="password" {...register('password')} />
      {errors.password && <span>{errors.password.message}</span>}
      
      <button>Submit</button>
    </form>
  );
}
*/
```

---

#### Follow-up 8.3: What is the difference between value and defaultValue?

**Interview Answer:**
"`value` is used for controlled components - React controls the input value and it updates via onChange. `defaultValue` is for uncontrolled components - sets initial value but DOM manages subsequent changes. Using `value` without `onChange` makes the input read-only."

**Code Example:**
```javascript
import { useState, useRef } from 'react';

// ❌ WRONG: value without onChange (read-only)
function ReadOnlyInput() {
  return <input value="Can't change me!" />;
  // Warning: You provided a `value` prop without an `onChange` handler
}

// ✅ CORRECT: value with onChange (controlled)
function ControlledInput() {
  const [text, setText] = useState('Initial value');
  
  return (
    <input 
      value={text}
      onChange={(e) => setText(e.target.value)}
    />
  );
}

// ✅ CORRECT: defaultValue (uncontrolled)
function UncontrolledInput() {
  const inputRef = useRef();
  
  return (
    <div>
      <input 
        ref={inputRef}
        defaultValue="Initial value"
      />
      <button onClick={() => console.log(inputRef.current.value)}>
        Get Value
      </button>
    </div>
  );
}

// COMPARISON EXAMPLES

// 1. Controlled (value) - React has full control
function ControlledExample() {
  const [name, setName] = useState('Rahul');
  
  // You can programmatically change the value
  const reset = () => setName('');
  const setToDefault = () => setName('Rahul');
  
  return (
    <div>
      <input 
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <button onClick={reset}>Reset</button>
      <button onClick={setToDefault}>Default</button>
      <p>Current value: {name}</p>
    </div>
  );
}

// 2. Uncontrolled (defaultValue) - DOM has control
function UncontrolledExample() {
  const inputRef = useRef();
  
  // Cannot programmatically change the value easily
  const reset = () => {
    inputRef.current.value = ''; // Direct DOM manipulation
  };
  
  return (
    <div>
      <input 
        ref={inputRef}
        defaultValue="Rahul"
      />
      <button onClick={reset}>Reset</button>
      <button onClick={() => console.log(inputRef.current.value)}>
        Log Value
      </button>
    </div>
  );
}

// 3. Mixed usage (❌ Don't do this)
function MixedUsage() {
  const [value, setValue] = useState('');
  
  return (
    <input 
      value={value}
      defaultValue="Initial" // Ignored! value takes precedence
      onChange={(e) => setValue(e.target.value)}
    />
  );
}

// 4. Converting from uncontrolled to controlled
function ConvertingExample() {
  const [isControlled, setIsControlled] = useState(false);
  const [value, setValue] = useState('');
  const inputRef = useRef();
  
  const makeControlled = () => {
    setValue(inputRef.current.value); // Get current DOM value
    setIsControlled(true);
  };
  
  return (
    <div>
      {isControlled ? (
        <input 
          value={value}
          onChange={(e) => setValue(e.target.value)}
        />
      ) : (
        <input 
          ref={inputRef}
          defaultValue="Uncontrolled"
        />
      )}
      <button onClick={makeControlled}>Make Controlled</button>
    </div>
  );
}

// 5. Different input types
function InputTypes() {
  const [checked, setChecked] = useState(false);
  const [selected, setSelected] = useState('option1');
  
  return (
    <div>
      {/* Checkbox - controlled */}
      <input 
        type="checkbox"
        checked={checked}
        onChange={(e) => setChecked(e.target.checked)}
      />
      
      {/* Checkbox - uncontrolled */}
      <input 
        type="checkbox"
        defaultChecked={false}
      />
      
      {/* Select - controlled */}
      <select value={selected} onChange={(e) => setSelected(e.target.value)}>
        <option value="option1">Option 1</option>
        <option value="option2">Option 2</option>
      </select>
      
      {/* Select - uncontrolled */}
      <select defaultValue="option1">
        <option value="option1">Option 1</option>
        <option value="option2">Option 2</option>
      </select>
      
      {/* Textarea - controlled */}
      <textarea 
        value={selected}
        onChange={(e) => setSelected(e.target.value)}
      />
      
      {/* Textarea - uncontrolled */}
      <textarea defaultValue="Initial text" />
    </div>
  );
}

// KEY DIFFERENCES SUMMARY
/*
Characteristic       | value (Controlled)  | defaultValue (Uncontrolled)
---------------------|---------------------|---------------------------
Who controls value   | React state         | DOM
Can update from code | Yes                 | No (need DOM manipulation)
onChange required    | Yes                 | No
Real-time validation | Easy                | Harder
Performance          | Re-renders          | No re-renders
Use case             | Most forms          | Simple forms, file inputs
*/
```

---

### Q9: What is Virtual DOM and how does it work?

**Interview Answer:**
"Virtual DOM is an in-memory representation of the real DOM. When state changes, React creates a new Virtual DOM, compares it with the previous one using a diffing algorithm, and updates only the changed parts in the real DOM. This makes updates faster than manipulating the real DOM directly."

**Code Example:**
```javascript
// When state changes, React doesn't re-render everything
function TodoList() {
  const [todos, setTodos] = useState(['Buy milk', 'Learn React']);
  
  const addTodo = () => {
    // React creates new Virtual DOM
    // Compares with old Virtual DOM
    // Only updates the NEW todo in real DOM (not entire list)
    setTodos([...todos, 'New todo']);
  };
  
  return (
    <div>
      {todos.map((todo, index) => (
        <li key={index}>{todo}</li>
      ))}
      <button onClick={addTodo}>Add Todo</button>
    </div>
  );
}
```

---

[Continue with remaining sections...]
# MERN INTERVIEW GUIDE - PART 2
## Continuation: Remaining React + Node.js + Express + MongoDB

### Q9 FOLLOW-UPS: Virtual DOM

#### Follow-up 9.1: What is reconciliation in React?

**Interview Answer:**
"Reconciliation is React's algorithm for diffing two Virtual DOM trees to determine what needs to change in the real DOM. It uses heuristics: assumes different element types produce different trees, uses keys to identify which items changed in lists, and processes updates in batches for efficiency."

**Code Example:**
```javascript
// Reconciliation example
function UserList({ users }) {
  // When users array changes, React reconciles:
  // 1. Compares new Virtual DOM with previous
  // 2. Finds differences (added/removed/updated users)
  // 3. Updates only those DOM nodes
  
  return (
    <ul>
      {users.map(user => (
        // KEY is crucial for reconciliation!
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

// ❌ WITHOUT KEYS - Poor reconciliation
function BadList({ items }) {
  return (
    <ul>
      {items.map(item => (
        <li>{item}</li> // React can't identify which item changed
      ))}
    </ul>
  );
}

// ✅ WITH KEYS - Efficient reconciliation
function GoodList({ items }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}

// How reconciliation works:
/*
Old tree:     <div><span>A</span><span>B</span></div>
New tree:     <div><span>A</span><span>C</span></div>

Reconciliation:
1. Compare <div> - Same, keep it
2. Compare first <span> - Same content "A", keep it
3. Compare second <span> - Content changed "B" → "C", update text node only
*/

// Example with component type change
function Example1() {
  const [showButton, setShowButton] = useState(true);
  
  return (
    <div>
      {showButton ? (
        <button onClick={() => setShowButton(false)}>Click</button>
      ) : (
        <input type="text" /> // Different element type - entire element replaced
      )}
    </div>
  );
}

// Keys in action
function TodoApp() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Buy milk' },
    { id: 2, text: 'Learn React' }
  ]);
  
  const removeTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id));
    // React uses keys to identify which todo was removed
    // Only removes that specific DOM node
  };
  
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          {todo.text}
          <button onClick={() => removeTodo(todo.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

#### Follow-up 9.2: Why are keys important in lists?

**Interview Answer:**
"Keys help React identify which items have changed, been added, or removed in lists. Without keys, React re-renders all items. With stable, unique keys, React can reuse existing DOM nodes and maintain component state. Keys should be unique among siblings and stable across renders - avoid using array indices for dynamic lists."

**Code Example:**
```javascript
// ❌ ANTI-PATTERN: Using index as key
function BadTodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>{todo.text}</li>
        // Problems:
        // 1. If order changes, keys point to wrong items
        // 2. Component state gets mixed up
        // 3. Performance issues
      ))}
    </ul>
  );
}

// Problem demonstration
function ProblematicList() {
  const [items, setItems] = useState(['A', 'B', 'C']);
  
  const addAtStart = () => setItems(['NEW', ...items]);
  
  return (
    <div>
      {items.map((item, index) => (
        <ItemWithState key={index} name={item} />
      ))}
      <button onClick={addAtStart}>Add at Start</button>
      {/* 
        When adding at start with index keys:
        - 'NEW' gets key=0 (was 'A's key)
        - 'A' gets key=1 (was 'B's key)
        - 'B' gets key=2 (was 'C's key)
        - 'C' gets key=3 (new)
        
        Result: React thinks 'A' changed to 'NEW', 'B' changed to 'A', etc.
        All components re-rendered with wrong state!
      */}
    </div>
  );
}

function ItemWithState({ name }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      {name} - Count: {count}
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}

// ✅ CORRECT: Using unique ID as key
function GoodTodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}

// ✅ When you don't have IDs, generate them
import { nanoid } from 'nanoid'; // or use crypto.randomUUID()

function TodoInput() {
  const [todos, setTodos] = useState([]);
  
  const addTodo = (text) => {
    const newTodo = {
      id: nanoid(), // Generate unique ID
      text: text,
      createdAt: Date.now()
    };
    setTodos([...todos, newTodo]);
  };
  
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}

// When index as key is OKAY
function StaticList() {
  // ✅ Acceptable: List never reorders, adds, or removes items
  const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May'];
  
  return (
    <ul>
      {months.map((month, index) => (
        <li key={index}>{month}</li>
      ))}
    </ul>
  );
}

// Key rules:
/*
1. Keys must be unique among siblings
2. Keys should be stable (same item = same key)
3. Don't use Math.random() for keys (changes every render)
4. Prefer item.id over index
5. Use index only for static lists
6. Keys don't need to be globally unique, only among siblings
*/

// Example with nested lists
function NestedLists({ categories }) {
  return (
    <div>
      {categories.map(category => (
        <div key={category.id}>
          <h2>{category.name}</h2>
          <ul>
            {category.items.map(item => (
              <li key={item.id}>{item.name}</li>
              // Keys only need to be unique within this category
            ))}
          </ul>
        </div>
      ))}
    </div>
  );
}

// Performance comparison
function PerformanceExample({ items }) {
  // ❌ Slow: Without keys, React re-creates all <li> elements
  return (
    <ul>
      {items.map(item => <li>{item.name}</li>)}
    </ul>
  );
  
  // ✅ Fast: With keys, React reuses existing elements
  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}
```

---

#### Follow-up 9.3: How does the diffing algorithm work?

**Interview Answer:**
"React's diffing algorithm compares two Virtual DOM trees element by element. If root elements are different types, it destroys the old tree and builds new one. If same type, it keeps the DOM node and only updates changed attributes. For lists, it uses keys to match old and new elements. This makes reconciliation O(n) instead of O(n³)."

**Code Example:**
```javascript
// DIFFING RULES

// Rule 1: Different element types → Destroy and rebuild
function App() {
  const [showButton, setShowButton] = useState(true);
  
  return (
    <div>
      {showButton ? (
        <button>Click me</button>  // Different type
      ) : (
        <input type="text" />      // Different type
      )}
    </div>
  );
  // When toggled: button is destroyed, input is created fresh
}

// Rule 2: Same element type → Keep DOM node, update attributes
function UpdateExample() {
  const [isActive, setIsActive] = useState(false);
  
  return (
    <div className={isActive ? 'active' : 'inactive'}>
      {/* Same <div>, only className changes */}
      Content
    </div>
  );
  // React keeps the same DOM node, only updates className
}

// Rule 3: Component elements of same type → Keep instance, update props
class Counter extends Component {
  state = { count: 0 };
  
  componentDidUpdate() {
    console.log('Updated, state preserved');
  }
  
  render() {
    return <div>{this.state.count} - {this.props.label}</div>;
  }
}

function Parent() {
  const [label, setLabel] = useState('Count');
  
  return <Counter label={label} />;
  // When label changes, Counter component instance is kept
  // state.count is preserved, only props update
}

// Rule 4: Recursing on children
function Children() {
  return (
    <ul>
      <li>First</li>
      <li>Second</li>
    </ul>
  );
}

// Adding at end is efficient:
function EfficientAdd() {
  return (
    <ul>
      <li>First</li>   // Matched, kept
      <li>Second</li>  // Matched, kept
      <li>Third</li>   // New, added
    </ul>
  );
}

// ❌ Adding at beginning is inefficient without keys:
function InefficientAdd() {
  return (
    <ul>
      <li>Third</li>   // Was "First", React thinks it changed
      <li>First</li>   // Was "Second", React thinks it changed
      <li>Second</li>  // New item
    </ul>
  );
  // React mutates all three <li> elements
}

// ✅ With keys, adding at beginning is efficient:
function EfficientWithKeys() {
  return (
    <ul>
      <li key="3">Third</li>   // New, added
      <li key="1">First</li>   // Matched by key, moved
      <li key="2">Second</li>  // Matched by key, moved
    </ul>
  );
  // React recognizes items by key, just reorders them
}

// Full diffing example
function DiffingExample() {
  const [version, setVersion] = useState(1);
  
  const renderV1 = () => (
    <div className="container">
      <h1>Title</h1>
      <p>Paragraph 1</p>
      <p>Paragraph 2</p>
    </div>
  );
  
  const renderV2 = () => (
    <div className="container updated">
      <h1>New Title</h1>
      <p>Paragraph 1</p>
      <span>New element</span>
    </div>
  );
  
  /*
  Diffing process v1 → v2:
  1. <div>: Same type, keep DOM node
     - Update className: "container" → "container updated"
  2. <h1>: Same type, keep DOM node
     - Update text: "Title" → "New Title"
  3. First <p>: Same type, same text, keep as-is
  4. Second <p> → <span>: Different type
     - Destroy <p>
     - Create new <span>
  */
  
  return version === 1 ? renderV1() : renderV2();
}

// Performance implications
function PerformanceComparison() {
  // ❌ Forces full re-render (different component types)
  const [useButton, setUseButton] = useState(true);
  
  return (
    <div>
      {useButton ? (
        <ButtonComponent />
      ) : (
        <InputComponent />
      )}
    </div>
  );
  
  // ✅ Better: Same component, conditional rendering inside
  return (
    <div>
      <UnifiedComponent useButton={useButton} />
    </div>
  );
}

function UnifiedComponent({ useButton }) {
  return useButton ? <button>Click</button> : <input type="text" />;
}

// Key takeaways
/*
1. Element type comparison is cheap
2. Same type → update attributes only
3. Different type → full rebuild
4. Lists without keys → poor performance
5. Lists with keys → efficient reordering
6. O(n) complexity instead of O(n³)
*/
```

---

### Q10: Explain Component Lifecycle in React

**Interview Answer:**
"React components have three lifecycle phases: Mounting (component is created and inserted into DOM), Updating (component re-renders due to state/prop changes), and Unmounting (component is removed from DOM). In functional components, useEffect hook handles all lifecycle events."

**Code Example:**
```javascript
import { useState, useEffect } from 'react';

function UserComponent() {
  const [count, setCount] = useState(0);
  
  // MOUNTING - runs once when component appears
  useEffect(() => {
    console.log("Component mounted!");
    
    // UNMOUNTING - cleanup runs when component disappears
    return () => {
      console.log("Component will unmount!");
    };
  }, []);
  
  // UPDATING - runs when 'count' changes
  useEffect(() => {
    console.log("Count updated:", count);
  }, [count]);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Update</button>
    </div>
  );
}
```

---

[FILE CONTINUES WITH ALL REMAINING SECTIONS...]

## NODE.JS & EXPRESS.JS

### Q11: What is Middleware in Express.js?

**Interview Answer:**
"Middleware are functions that have access to request, response, and next function. They execute in sequence and can modify req/res objects, end the request-response cycle, or pass control to the next middleware using next(). Common uses include authentication, logging, and body parsing."

**Code Example:**
```javascript
const express = require('express');
const app = express();

// Middleware 1 - Runs for ALL requests
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});

// Middleware 2 - Parse JSON
app.use(express.json());

// Middleware 3 - Custom authentication
const checkAuth = (req, res, next) => {
  const token = req.headers.authorization;
  if (!token) {
    return res.status(401).json({ error: 'No token' });
  }
  next();
};

// Route with middleware
app.get('/protected', checkAuth, (req, res) => {
  res.json({ message: 'Authenticated!' });
});

app.listen(3000);
```

[Continue with all remaining questions...]


#### Follow-up 11.1: What's the difference between app.use() and app.get()?

**Interview Answer:**
"`app.use()` registers middleware that runs for all HTTP methods (GET, POST, etc.) and can match routes with prefixes. `app.get()` specifically handles GET requests for exact routes. Use `app.use()` for cross-cutting concerns like logging or authentication, and `app.get()` for specific route handlers."

**Code Example:**
```javascript
const express = require('express');
const app = express();

// app.use() - Runs for ALL HTTP methods
app.use('/api', (req, res, next) => {
  console.log('Runs for ALL /api/* routes');
  console.log('Method:', req.method); // GET, POST, PUT, DELETE, etc.
  next();
});

// app.get() - Only for GET requests
app.get('/api/users', (req, res) => {
  res.json({ message: 'GET request only' });
});

// app.post() - Only for POST requests
app.post('/api/users', (req, res) => {
  res.json({ message: 'POST request only' });
});

// COMPARISON EXAMPLES

// 1. app.use() without path - runs for EVERYTHING
app.use((req, res, next) => {
  console.log('Every single request');
  next();
});

// 2. app.use() with path - runs for all methods under that path
app.use('/admin', (req, res, next) => {
  // Runs for /admin/*, any method
  console.log('Admin area');
  next();
});

// 3. Mounting sub-routers
const userRouter = express.Router();
userRouter.get('/', (req, res) => res.send('All users'));
userRouter.post('/', (req, res) => res.send('Create user'));

app.use('/users', userRouter); // Mounts all user routes at /users

// 4. Multiple handlers
app.get(
  '/profile',
  (req, res, next) => {
    console.log('First handler');
    next();
  },
  (req, res) => {
    res.send('Profile');
  }
);

// 5. Order matters!
app.use('/test', (req, res, next) => {
  console.log('Middleware 1');
  next();
});

app.use('/test', (req, res, next) => {
  console.log('Middleware 2');
  next();
});

app.get('/test', (req, res) => {
  res.send('Test route');
});
// Output: "Middleware 1" → "Middleware 2" → "Test route"

// 6. Error handling middleware (4 parameters!)
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});

// PRACTICAL EXAMPLE
const authMiddleware = (req, res, next) => {
  if (req.headers.authorization) {
    next();
  } else {
    res.status(401).send('Unauthorized');
  }
};

// Apply to all /api routes
app.use('/api', authMiddleware);

// These all require authentication
app.get('/api/users', (req, res) => res.send('Users'));
app.post('/api/users', (req, res) => res.send('Create user'));
app.delete('/api/users/:id', (req, res) => res.send('Delete user'));

// This doesn't require authentication
app.get('/public', (req, res) => res.send('Public page'));

app.listen(3000);
```

---

#### Follow-up 11.2: How do you handle errors in middleware?

**Interview Answer:**
"Express has built-in error handling. Pass errors to `next(err)` to trigger error-handling middleware. Error middleware has 4 parameters: (err, req, res, next). It should be defined last, after all routes. For async functions, use try-catch and pass errors to next, or use async handler wrappers."

**Code Example:**
```javascript
const express = require('express');
const app = express();

// REGULAR MIDDLEWARE - Error handling
app.get('/user/:id', (req, res, next) => {
  const user = findUser(req.params.id);
  
  if (!user) {
    // Pass error to error handler
    const error = new Error('User not found');
    error.status = 404;
    return next(error);
  }
  
  res.json(user);
});

// ERROR HANDLING MIDDLEWARE (4 parameters!)
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  res.status(err.status || 500).json({
    error: {
      message: err.message,
      status: err.status || 500
    }
  });
});

// ASYNC ERROR HANDLING - Manual try-catch
app.get('/async-route', async (req, res, next) => {
  try {
    const data = await fetchData();
    res.json(data);
  } catch (err) {
    next(err); // Pass to error handler
  }
});

// BETTER: Async handler wrapper
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

app.get('/better-async', asyncHandler(async (req, res) => {
  const data = await fetchData();
  // If this throws, automatically caught and passed to error handler
  res.json(data);
}));

// CUSTOM ERROR CLASSES
class NotFoundError extends Error {
  constructor(message) {
    super(message);
    this.status = 404;
    this.name = 'NotFoundError';
  }
}

class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.status = 400;
    this.name = 'ValidationError';
  }
}

// Using custom errors
app.post('/users', asyncHandler(async (req, res) => {
  const { email, password } = req.body;
  
  if (!email || !password) {
    throw new ValidationError('Email and password required');
  }
  
  const existingUser = await User.findOne({ email });
  if (existingUser) {
    throw new ValidationError('Email already exists');
  }
  
  const user = await User.create({ email, password });
  res.status(201).json(user);
}));

// MULTIPLE ERROR HANDLERS
// Development error handler (with stack trace)
if (process.env.NODE_ENV === 'development') {
  app.use((err, req, res, next) => {
    res.status(err.status || 500).json({
      error: {
        message: err.message,
        stack: err.stack,
        status: err.status
      }
    });
  });
}

// Production error handler (no stack trace)
app.use((err, req, res, next) => {
  res.status(err.status || 500).json({
    error: {
      message: err.message,
      status: err.status || 500
    }
  });
});

// 404 HANDLER (must be after all routes)
app.use((req, res, next) => {
  const error = new Error('Route not found');
  error.status = 404;
  next(error);
});

// COMPREHENSIVE ERROR HANDLER
app.use((err, req, res, next) => {
  // Log error
  console.error({
    message: err.message,
    stack: err.stack,
    url: req.url,
    method: req.method,
    ip: req.ip,
    timestamp: new Date().toISOString()
  });
  
  // Don't expose internal errors in production
  const isOperationalError = err.status && err.status < 500;
  
  res.status(err.status || 500).json({
    error: {
      message: isOperationalError ? err.message : 'Internal server error',
      status: err.status || 500,
      ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    }
  });
});

// VALIDATION MIDDLEWARE EXAMPLE
const validateUser = (req, res, next) => {
  const { email, password } = req.body;
  
  if (!email) {
    return next(new ValidationError('Email is required'));
  }
  
  if (!password || password.length < 6) {
    return next(new ValidationError('Password must be at least 6 characters'));
  }
  
  next();
};

app.post('/register', validateUser, asyncHandler(async (req, res) => {
  const user = await User.create(req.body);
  res.status(201).json(user);
}));

// MONGOOSE ERROR HANDLING
app.use((err, req, res, next) => {
  // Mongoose validation error
  if (err.name === 'ValidationError') {
    const errors = Object.values(err.errors).map(e => e.message);
    return res.status(400).json({
      error: {
        message: 'Validation failed',
        details: errors
      }
    });
  }
  
  // Mongoose duplicate key error
  if (err.code === 11000) {
    const field = Object.keys(err.keyValue)[0];
    return res.status(400).json({
      error: {
        message: `${field} already exists`
      }
    });
  }
  
  // Mongoose cast error (invalid ObjectId)
  if (err.name === 'CastError') {
    return res.status(400).json({
      error: {
        message: 'Invalid ID format'
      }
    });
  }
  
  next(err);
});

app.listen(3000);
```

---

#### Follow-up 11.3: What is the order of middleware execution?

**Interview Answer:**
"Middleware executes in the order it's defined. First, global middleware (app.use), then route-specific middleware, then route handlers. Error middleware runs when next(err) is called or an error occurs. The last middleware should be a 404 handler for unmatched routes."

**Code Example:**
```javascript
const express = require('express');
const app = express();

// EXECUTION ORDER DEMONSTRATION

// 1. GLOBAL MIDDLEWARE (runs first for all routes)
app.use((req, res, next) => {
  console.log('1. Global middleware - runs for every request');
  next();
});

// 2. SPECIFIC PATH MIDDLEWARE
app.use('/api', (req, res, next) => {
  console.log('2. Runs for all /api/* routes');
  next();
});

// 3. BODY PARSER MIDDLEWARE
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
console.log('3. Body parsers registered');

// 4. CUSTOM MIDDLEWARE
const logger = (req, res, next) => {
  console.log('4. Logger middleware');
  next();
};

const auth = (req, res, next) => {
  console.log('5. Auth middleware');
  next();
};

// 5. ROUTE-SPECIFIC MIDDLEWARE
app.get('/protected', logger, auth, (req, res) => {
  console.log('6. Route handler');
  res.send('Protected route');
});

// Complete flow for GET /protected:
// 1. Global middleware
// 2. (skipped - not /api/*)
// 3. Body parsers
// 4. Logger middleware
// 5. Auth middleware
// 6. Route handler

// ORDER MATTERS EXAMPLE
// ❌ WRONG ORDER
app.get('/wrong', (req, res) => {
  res.send(req.body); // req.body is undefined!
});

app.use(express.json()); // Too late! Route already defined

// ✅ CORRECT ORDER
app.use(express.json()); // Parse body first

app.get('/correct', (req, res) => {
  res.send(req.body); // req.body works!
});

// MIDDLEWARE CHAIN
const step1 = (req, res, next) => {
  console.log('Step 1');
  next();
};

const step2 = (req, res, next) => {
  console.log('Step 2');
  next();
};

const step3 = (req, res, next) => {
  console.log('Step 3');
  next();
};

app.get('/chain', step1, step2, step3, (req, res) => {
  console.log('Final handler');
  res.send('Done');
});
// Output: Step 1 → Step 2 → Step 3 → Final handler

// STOPPING THE CHAIN
app.get('/stop', 
  (req, res, next) => {
    console.log('First');
    if (!req.headers.authorization) {
      return res.status(401).send('Unauthorized');
      // Doesn't call next() - chain stops!
    }
    next();
  },
  (req, res) => {
    console.log('Second - only runs if authorized');
    res.send('Success');
  }
);

// ROUTE MATCHING ORDER
app.get('/users/new', (req, res) => {
  res.send('New user form');
});

app.get('/users/:id', (req, res) => {
  res.send(`User ${req.params.id}`);
});

// GET /users/new → matches first route ✅
// If routes were reversed, /users/new would match /users/:id ❌

// TYPICAL MIDDLEWARE ORDER (Best Practice)
const app2 = express();

// 1. Security middleware
app2.use(helmet());

// 2. CORS
app2.use(cors());

// 3. Logging
app2.use(morgan('dev'));

// 4. Body parsing
app2.use(express.json());
app2.use(express.urlencoded({ extended: true }));

// 5. Static files
app2.use(express.static('public'));

// 6. Session/Auth
app2.use(session({ secret: 'secret' }));

// 7. Custom middleware
app2.use(customMiddleware);

// 8. Routes
app2.use('/api/users', userRoutes);
app2.use('/api/posts', postRoutes);

// 9. 404 handler (after all routes)
app2.use((req, res, next) => {
  res.status(404).send('Not found');
});

// 10. Error handler (last!)
app2.use((err, req, res, next) => {
  res.status(500).send('Server error');
});

// ASYNC MIDDLEWARE ORDER
app.use(async (req, res, next) => {
  console.log('Before async');
  await someAsyncOperation();
  console.log('After async');
  next();
});

app.get('/async', async (req, res) => {
  console.log('Handler');
  res.send('Done');
});

// Flow:
// "Before async" → (wait) → "After async" → "Handler"

app.listen(3000);
```

---

### Q12: What is the difference between Node.js and Express.js?

**Interview Answer:**
"Node.js is a JavaScript runtime environment that executes JavaScript on the server side. Express.js is a web framework built on top of Node.js that provides features like routing, middleware, and simpler API for building web applications. Think of Node.js as the foundation and Express as the structure built on it."

**Code Example:**
```javascript
// PLAIN NODE.JS - More code, more manual work
const http = require('http');

const server = http.createServer((req, res) => {
  if (req.url === '/api/users' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ users: ['Amit', 'Priya'] }));
  } else {
    res.writeHead(404);
    res.end('Not Found');
  }
});

server.listen(3000);

// EXPRESS.JS - Cleaner, easier
const express = require('express');
const app = express();

app.get('/api/users', (req, res) => {
  res.json({ users: ['Amit', 'Priya'] });
});

app.listen(3000);
```

---

#### Follow-up 12.1: Can you use Node.js without Express?

**Interview Answer:**
"Yes, you can build web servers using just Node.js's built-in `http` or `https` modules. However, you'll need to manually handle routing, request parsing, response formatting, middleware, and other features that Express provides. It's more work but gives complete control. Express is just one of many frameworks built on Node.js."

**Code Example:**
```javascript
// ✅ NODE.JS WITHOUT EXPRESS - Complete example
const http = require('http');
const url = require('url');
const querystring = require('querystring');

const users = [
  { id: 1, name: 'Rahul' },
  { id: 2, name: 'Priya' }
];

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url);
  const path = parsedUrl.pathname;
  const method = req.method;
  
  // Set CORS headers
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Content-Type', 'application/json');
  
  // GET /users
  if (path === '/users' && method === 'GET') {
    res.writeHead(200);
    res.end(JSON.stringify(users));
  }
  
  // GET /users/:id
  else if (path.match(/^\/users\/\d+$/) && method === 'GET') {
    const id = parseInt(path.split('/')[2]);
    const user = users.find(u => u.id === id);
    
    if (user) {
      res.writeHead(200);
      res.end(JSON.stringify(user));
    } else {
      res.writeHead(404);
      res.end(JSON.stringify({ error: 'User not found' }));
    }
  }
  
  // POST /users
  else if (path === '/users' && method === 'POST') {
    let body = '';
    
    req.on('data', chunk => {
      body += chunk.toString();
    });
    
    req.on('end', () => {
      try {
        const newUser = JSON.parse(body);
        newUser.id = users.length + 1;
        users.push(newUser);
        
        res.writeHead(201);
        res.end(JSON.stringify(newUser));
      } catch (err) {
        res.writeHead(400);
        res.end(JSON.stringify({ error: 'Invalid JSON' }));
      }
    });
  }
  
  // 404
  else {
    res.writeHead(404);
    res.end(JSON.stringify({ error: 'Not found' }));
  }
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});

// Same thing with Express (much simpler!)
const express = require('express');
const app = express();

app.use(express.json());

let expressUsers = [
  { id: 1, name: 'Rahul' },
  { id: 2, name: 'Priya' }
];

app.get('/users', (req, res) => {
  res.json(expressUsers);
});

app.get('/users/:id', (req, res) => {
  const user = expressUsers.find(u => u.id === parseInt(req.params.id));
  if (user) {
    res.json(user);
  } else {
    res.status(404).json({ error: 'User not found' });
  }
});

app.post('/users', (req, res) => {
  const newUser = {
    id: expressUsers.length + 1,
    ...req.body
  };
  expressUsers.push(newUser);
  res.status(201).json(newUser);
});

app.listen(3000);

// Other ways to use Node.js without Express:
// 1. Building CLI tools
// 2. Script automation
// 3. Building desktop apps (Electron)
// 4. Microservices
// 5. Real-time servers (Socket.io)
```

---

#### Follow-up 12.2: What are alternatives to Express?

**Interview Answer:**
"Popular Express alternatives include Koa (by Express creators, modern async/await), Fastify (faster performance, schema validation), Hapi (enterprise features), NestJS (TypeScript, Angular-like structure), and Sails.js (MVC framework). Choose based on needs: Fastify for speed, NestJS for TypeScript projects, Koa for modern syntax."

**Code Example:**
```javascript
// 1. KOA - Modern, async/await focused
const Koa = require('koa');
const Router = require('@koa/router');
const app = new Koa();
const router = new Router();

// Middleware in Koa
app.use(async (ctx, next) => {
  console.log('Request received');
  await next(); // async/await instead of callbacks
});

router.get('/users', async (ctx) => {
  ctx.body = { users: ['Rahul', 'Priya'] };
});

app.use(router.routes());
app.listen(3000);

// 2. FASTIFY - Fast, schema-based
const fastify = require('fastify')();

// Built-in schema validation
fastify.get('/users', {
  schema: {
    response: {
      200: {
        type: 'object',
        properties: {
          users: { type: 'array' }
        }
      }
    }
  }
}, async (request, reply) => {
  return { users: ['Rahul', 'Priya'] };
});

fastify.listen(3000);

// 3. HAPI - Enterprise-grade
const Hapi = require('@hapi/hapi');

const init = async () => {
  const server = Hapi.server({
    port: 3000,
    host: 'localhost'
  });
  
  server.route({
    method: 'GET',
    path: '/users',
    handler: (request, h) => {
      return { users: ['Rahul', 'Priya'] };
    }
  });
  
  await server.start();
};

init();

// 4. NESTJS - TypeScript, Decorator-based
// users.controller.ts
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return { users: ['Rahul', 'Priya'] };
  }
}

// COMPARISON TABLE
/*
Framework | Pros                          | Cons
----------|-------------------------------|------------------
Express   | Most popular, lots of plugins | Callback-based
Koa       | Modern async/await, lighter   | Smaller ecosystem
Fastify   | Fastest, schema validation    | Less middleware
Hapi      | Enterprise features           | Complex config
NestJS    | TypeScript, organized         | Steeper learning curve
*/

// When to use what:
/*
Express   → General purpose, beginners
Koa       → Modern Node.js development
Fastify   → Performance-critical apps
Hapi      → Large enterprise applications
NestJS    → TypeScript projects, teams from Angular
*/
```

---

#### Follow-up 12.3: What features does Express provide over raw Node?

**Interview Answer:**
"Express provides routing (pattern matching URLs), middleware system (composable request handlers), template engine support, static file serving, simplified request/response handling, error handling, sub-application mounting, and content negotiation. These features would require hundreds of lines of code in raw Node.js."

**Code Example:**
```javascript
const express = require('express');
const app = express();

// FEATURE 1: ROUTING
// Raw Node.js requires manual URL parsing
// Express provides clean routing
app.get('/users/:id', (req, res) => {
  const id = req.params.id; // Auto-parsed!
  res.json({ id });
});

// FEATURE 2: MIDDLEWARE SYSTEM
app.use(express.json()); // Auto-parse JSON
app.use(express.urlencoded({ extended: true })); // Parse form data

app.use((req, res, next) => {
  console.log(`${req.method} ${req.path}`);
  next();
});

// FEATURE 3: REQUEST HELPERS
app.get('/request-helpers', (req, res) => {
  console.log(req.params);   // URL parameters
  console.log(req.query);    // Query strings
  console.log(req.body);     // Parsed body
  console.log(req.cookies);  // Cookies
  console.log(req.ip);       // Client IP
  console.log(req.hostname); // Host
  console.log(req.protocol); // http/https
});

// FEATURE 4: RESPONSE HELPERS
app.get('/response-helpers', (req, res) => {
  // Instead of:
  // res.writeHead(200, { 'Content-Type': 'application/json' });
  // res.end(JSON.stringify({ message: 'Hello' }));
  
  // Just:
  res.json({ message: 'Hello' });
  
  // Other helpers:
  // res.send('text');
  // res.status(404).send('Not found');
  // res.redirect('/other-page');
  // res.download('/path/to/file.pdf');
  // res.sendFile(__dirname + '/file.html');
});

// FEATURE 5: ROUTE PARAMETERS & QUERY STRINGS
app.get('/products/:category', (req, res) => {
  const { category } = req.params;     // /products/electronics
  const { sort, page } = req.query;    // ?sort=price&page=1
  
  res.json({ category, sort, page });
});

// FEATURE 6: ROUTER (Sub-applications)
const userRouter = express.Router();

userRouter.get('/', (req, res) => res.send('All users'));
userRouter.post('/', (req, res) => res.send('Create user'));
userRouter.get('/:id', (req, res) => res.send(`User ${req.params.id}`));

app.use('/users', userRouter); // Mount at /users

// FEATURE 7: STATIC FILES
app.use(express.static('public'));
// Serves files from public/ directory
// /public/image.png → http://localhost:3000/image.png

// FEATURE 8: TEMPLATE ENGINES
app.set('view engine', 'ejs');
app.set('views', './views');

app.get('/template', (req, res) => {
  res.render('index', { title: 'Home', user: 'Rahul' });
});

// FEATURE 9: ERROR HANDLING
app.get('/error', (req, res, next) => {
  const error = new Error('Something went wrong');
  next(error); // Pass to error handler
});

app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});

// FEATURE 10: CONTENT NEGOTIATION
app.get('/data', (req, res) => {
  res.format({
    'text/plain': () => res.send('Plain text'),
    'text/html': () => res.send('<p>HTML</p>'),
    'application/json': () => res.json({ message: 'JSON' })
  });
  // Responds based on Accept header
});

// FEATURE 11: APP SETTINGS
app.set('port', process.env.PORT || 3000);
app.set('env', 'production');
app.enable('trust proxy');
app.disable('x-powered-by');

// FEATURE 12: SUB-APPS
const adminApp = express();
adminApp.get('/dashboard', (req, res) => res.send('Admin Dashboard'));

app.use('/admin', adminApp); // Mount sub-app

// WHAT YOU'D HAVE TO BUILD IN RAW NODE.JS:
/*
1. URL parser and router
2. Query string parser
3. Body parser (JSON, URL-encoded, multipart)
4. Cookie parser
5. Static file server
6. Template engine integration
7. Middleware chain system
8. Response formatting
9. Error handling system
10. Sub-application mounting
11. Parameter parsing
12. Content negotiation
... and much more!
*/

app.listen(app.get('port'), () => {
  console.log(`Server running on port ${app.get('port')}`);
});
```

---

[CONTINUING WITH MORE SECTIONS...]

### Q13: How does require() work in Node.js?

**Interview Answer:**
"`require()` is Node.js's built-in function to import modules. It reads a JavaScript file, executes it, and returns the exports object. Node caches required modules, so the same file is only loaded once. It supports CommonJS module system."

**Code Example:**
```javascript
// mathUtils.js - Creating a module
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = { add, subtract };

// app.js - Using the module
const math = require('./mathUtils');

console.log(math.add(5, 3)); // 8
console.log(math.subtract(10, 4)); // 6

// Built-in modules
const fs = require('fs');
const path = require('path');

// Third-party packages
const express = require('express');
```

---

#### Follow-up 13.1: What's the difference between require and import?

**Interview Answer:**
"`require()` is CommonJS (Node.js default), synchronous, loaded at runtime, and can be called conditionally. `import` is ES6 modules, asynchronous, loaded at parse time (before code runs), and must be at top level. Node.js now supports both with .mjs files or `"type": "module"` in package.json."

**Code Example:**
```javascript
// COMMONJS (require) - Node.js traditional
// file1.js
const express = require('express'); // Loaded synchronously

// Can be conditional
if (process.env.NODE_ENV === 'development') {
  const morgan = require('morgan');
}

// Can be anywhere
function loadModule() {
  const module = require('./module'); // Dynamic loading
}

module.exports = { something: 'value' };

// ES6 MODULES (import) - Modern JavaScript
// file2.mjs or file2.js with "type": "module" in package.json
import express from 'express'; // Loaded before code runs

// Must be at top level
// if (condition) {
//   import something from './module'; // ❌ Syntax Error
// }

// Dynamic import (async)
async function loadModule() {
  const module = await import('./module.js'); // ✅ Works
}

export const something = 'value';
export default something;

// COMPARISON TABLE
/*
Feature          | require (CommonJS)  | import (ES6)
-----------------|---------------------|------------------
Syntax           | const x = require() | import x from
When loaded      | Runtime            | Parse time
Synchronous      | Yes                | No (static)
Conditional      | Yes                | No (except dynamic)
Node.js default  | Yes                | Need flag/config
Browser support  | No                 | Yes
*/

// MIXING BOTH (in Node.js)
// package.json
{
  "type": "module" // Enable ES6 modules
}

// Now you can use import
import express from 'express';

// To use require in ES6 module:
import { createRequire } from 'module';
const require = createRequire(import.meta.url);
const data = require('./data.json'); // JSON imports need require

// PRACTICAL EXAMPLES

// CommonJS - Traditional Node.js
// user.js
class User {
  constructor(name) {
    this.name = name;
  }
}

module.exports = User;

// app.js
const User = require('./user');
const user = new User('Rahul');

// ES6 Modules
// user.mjs
export class User {
  constructor(name) {
    this.name = name;
  }
}

export default User;

// app.mjs
import User, { User as UserClass } from './user.mjs';
const user = new User('Rahul');

// EXPORTS PATTERNS

// CommonJS multiple exports
module.exports = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

// Or
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;

// ES6 named exports
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;

// ES6 default export
export default function add(a, b) {
  return a + b;
}

// IMPORTS PATTERNS

// CommonJS
const math = require('./math');
const { add, subtract } = require('./math');

// ES6
import * as math from './math.js';
import { add, subtract } from './math.js';
import add from './math.js'; // default export
import add, { subtract } from './math.js'; // default + named

// Which to use in 2024?
/*
- Node.js projects: Both work, but ES6 is becoming standard
- Browser: Use ES6 modules
- TypeScript: ES6 modules
- Legacy Node: CommonJS
- New projects: ES6 modules preferred
*/
```

---

#### Follow-up 13.2: How does module caching work?

**Interview Answer:**
"Node.js caches modules after first require(). Subsequent requires return the cached version. This means module code runs only once, even if required multiple times. The cache is stored in `require.cache`. You can clear it for hot-reloading, but it's rarely needed in production."

**Code Example:**
```javascript
// counter.js
let count = 0;

console.log('Module loaded!'); // Runs only once

function increment() {
  count++;
  return count;
}

module.exports = { increment };

// app.js
const counter1 = require('./counter'); // "Module loaded!" printed
console.log(counter1.increment()); // 1

const counter2 = require('./counter'); // Nothing printed (cached!)
console.log(counter2.increment()); // 2 (same instance!)

console.log(counter1 === counter2); // true (same object)

// CACHE DEMONSTRATION
// file1.js
require('./module'); // Loads and caches

// file2.js
require('./module'); // Returns cached version

// VIEWING THE CACHE
console.log(require.cache);
// Shows all cached modules

// CLEARING CACHE (for hot-reloading)
function clearCache(modulePath) {
  delete require.cache[require.resolve(modulePath)];
}

// Example: Hot reload
const moduleId = require.resolve('./config');
delete require.cache[moduleId];
const freshConfig = require('./config'); // Reloads from disk

// SINGLETON PATTERN (using cache)
// database.js
class Database {
  constructor() {
    console.log('Database connected!');
    this.connection = 'Connected';
  }
  
  query(sql) {
    return `Executing: ${sql}`;
  }
}

module.exports = new Database(); // Export instance

// app.js
const db1 = require('./database'); // "Database connected!"
const db2 = require('./database'); // (nothing - cached)

console.log(db1 === db2); // true (same instance)

// CACHE GOTCHAS

// 1. Different paths = Different cache entries
require('./module');
require('./folder/../module'); // Different cache entry!

// Solution: Use require.resolve()
const modulePath = require.resolve('./module');

// 2. Case sensitivity on different OS
// Linux: require('./Module') ≠ require('./module')
// Windows: require('./Module') === require('./module')

// 3. Modifying cached modules
const obj = require('./object');
obj.name = 'Modified'; // Changes persist!

const obj2 = require('./object');
console.log(obj2.name); // "Modified" (same object!)

// BEST PRACTICES

// Don't rely on caching for state management
// ❌ Bad
// config.js
let config = {};
module.exports = config; // Can be modified

// ✅ Good
// config.js
const config = { /* immutable */ };
Object.freeze(config);
module.exports = config;

// Function factories (bypass cache)
// factory.js
function createService() {
  let count = 0;
  return {
    increment: () => ++count
  };
}

module.exports = createService;

// app.js
const createService = require('./factory');
const service1 = createService(); // New instance
const service2 = createService(); // Different instance

console.log(service1 === service2); // false

// CACHE IN TESTS (common pattern)
afterEach(() => {
  // Clear specific module cache
  delete require.cache[require.resolve('./module')];
});

// CIRCULAR DEPENDENCIES (cache helps)
// a.js
const b = require('./b');
exports.name = 'A';

// b.js
const a = require('./a'); // Gets partial export (thanks to cache)
exports.name = 'B';

// Without caching, this would cause infinite loop!
```

---

#### Follow-up 13.3: What is module.exports vs exports?

**Interview Answer:**
"`module.exports` is the actual object that gets returned when you require a module. `exports` is a shorthand reference to `module.exports`. You can add properties to `exports`, but if you reassign it, you break the reference. Always use `module.exports` for reassignment."

**Code Example:**
```javascript
// UNDERSTANDING THE RELATIONSHIP
// Node.js does this internally:
const module = { exports: {} };
const exports = module.exports; // Reference to same object

// At the end, Node returns:
return module.exports; // NOT exports!

// ✅ CORRECT USAGE

// Method 1: Adding properties to exports
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
// This works because exports points to module.exports

// Method 2: Assigning to module.exports
module.exports = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

// ❌ WRONG USAGE
exports = {
  add: (a, b) => a + b
};
// This breaks the reference!
// exports now points to different object
// module.exports is still empty {}

// VISUAL DEMONSTRATION

// Example 1: Works
// math.js
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
// module.exports = { add, subtract } ✅

// app.js
const math = require('./math');
console.log(math.add(5, 3)); // 8 ✅

// Example 2: DOESN'T Work
// math.js
exports = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};
// module.exports = {} ❌ (still empty!)

// app.js
const math = require('./math');
console.log(math); // {} (empty object!)

// Example 3: Mixed usage (confusing!)
// math.js
exports.add = (a, b) => a + b;
module.exports = { subtract: (a, b) => a - b };
// module.exports overwrites everything!

// app.js
const math = require('./math');
console.log(math.add); // undefined
console.log(math.subtract); // function

// BEST PRACTICES

// ✅ GOOD: Consistent use of module.exports
module.exports = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

// ✅ GOOD: Consistent use of exports (for adding properties)
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;

// ❌ BAD: Mixing both
exports.add = () => {}; // Using exports
module.exports = {}; // Using module.exports - overwrites!

// EXPORTING CLASSES

// Method 1: Using module.exports
class User {
  constructor(name) {
    this.name = name;
  }
}
module.exports = User;

// Usage
const User = require('./user');
const user = new User('Rahul');

// Method 2: Using exports (less common for classes)
exports.User = class {
  constructor(name) {
    this.name = name;
  }
};

// Usage
const { User } = require('./user');
const user = new User('Rahul');

// EXPORTING FUNCTIONS

// Single function export
module.exports = function add(a, b) {
  return a + b;
};

// Usage
const add = require('./add');
add(5, 3);

// Multiple function exports
module.exports = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

// Or
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;

// COMMON PATTERNS

// Pattern 1: Export object
module.exports = {
  version: '1.0.0',
  config: {},
  utils: {}
};

// Pattern 2: Export class
module.exports = class MyClass {};

// Pattern 3: Export function
module.exports = function() {};

// Pattern 4: Export multiple items
exports.item1 = 'value1';
exports.item2 = 'value2';

// Pattern 5: Export with default + named
module.exports = MyClass;
module.exports.utils = { /* helpers */ };

// Usage:
const MyClass = require('./module');
const { utils } = require('./module');

// REAL-WORLD EXAMPLE

// userService.js
class UserService {
  async getUser(id) {
    // Implementation
  }
  
  async createUser(data) {
    // Implementation
  }
}

// Export instance (singleton pattern)
module.exports = new UserService();

// OR export class (allows multiple instances)
module.exports = UserService;

// OR export functions (functional style)
exports.getUser = async (id) => { /* ... */ };
exports.createUser = async (data) => { /* ... */ };
```

---

### Q14: Explain Asynchronous Programming in Node.js

**Interview Answer:**
"Node.js is asynchronous and non-blocking, meaning it doesn't wait for operations like file reading or database queries to complete. It uses callbacks, promises, or async/await to handle these operations, allowing it to handle thousands of concurrent requests efficiently."

**Code Example:**
```javascript
// CALLBACK PATTERN (old way)
const fs = require('fs');

fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log(data);
});

// PROMISE PATTERN (better)
const fsPromises = require('fs').promises;

fsPromises.readFile('file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));

// ASYNC/AWAIT PATTERN (best)
async function readFileData() {
  try {
    const data = await fsPromises.readFile('file.txt', 'utf8');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}

readFileData();
```

---

[Continue with more content...]

## MONGODB

### Q15: What is MongoDB and why use it?

**Interview Answer:**
"MongoDB is a NoSQL document database that stores data in flexible, JSON-like documents instead of tables. Unlike SQL databases with rigid schemas, MongoDB allows different documents to have different structures. It's great for applications with rapidly evolving data models and scales horizontally easily."

**Code Example:**
```javascript
// MongoDB stores data like this (flexible structure)
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "Rahul Sharma",
  "age": 28,
  "email": "rahul@example.com",
  "address": {
    "city": "Mumbai",
    "state": "Maharashtra"
  },
  "hobbies": ["reading", "cricket"]
}

// Different document can have different fields
{
  "_id": "507f1f77bcf86cd799439012",
  "name": "Priya Singh",
  "age": 25,
  "phone": "9876543210",
  "skills": ["React", "Node.js"]
  // No email or address - that's okay!
}
```

# MERN INTERVIEW GUIDE - FINAL PART
## MongoDB + REST APIs + Authentication + Security + Performance + Deployment + DSA

## MONGODB (Continued)

#### Follow-up 15.1: What's the difference between SQL and NoSQL?

**Interview Answer:**
"SQL databases use tables with fixed schemas, support ACID transactions, and scale vertically. NoSQL databases like MongoDB use flexible documents, eventual consistency (in some cases), and scale horizontally. Use SQL for complex relationships and transactions; use NoSQL for flexibility, scalability, and rapid development."

**Code Example:**
```javascript
// SQL (MySQL/PostgreSQL) - Rigid structure
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  age INT
);

INSERT INTO users VALUES (1, 'Rahul', 'rahul@email.com', 25);

// MongoDB - Flexible documents
db.users.insertOne({
  name: 'Rahul',
  email: 'rahul@email.com',
  age: 25,
  address: { city: 'Mumbai' }, // Nested data - easy!
  hobbies: ['cricket', 'reading'] // Arrays - easy!
});

// SQL JOINS vs MongoDB Embedded Documents

// SQL - Need JOINs
// users table
SELECT * FROM users WHERE id = 1;
// posts table  
SELECT * FROM posts WHERE user_id = 1;
// Need JOIN to get user with posts

// MongoDB - Embed related data
{
  _id: ObjectId("..."),
  name: "Rahul",
  posts: [
    { title: "Post 1", content: "..." },
    { title: "Post 2", content: "..." }
  ]
}
// All data in one document!

// COMPARISON TABLE
/*
Feature          | SQL                | MongoDB
-----------------|--------------------|-----------------
Data Model       | Tables/Rows        | Collections/Documents
Schema           | Fixed              | Flexible
Relationships    | JOINs              | Embedded/References
Scaling          | Vertical           | Horizontal
Transactions     | ACID               | ACID (4.0+)
Query Language   | SQL                | MongoDB Query API
Use Case         | Complex relations  | Flexible schemas
*/
```

---

#### Follow-up 15.2: When should you use MongoDB vs MySQL?

**Interview Answer:**
"Use MongoDB for: rapidly changing schemas, hierarchical data, high write loads, horizontal scaling needs, and real-time analytics. Use MySQL for: complex transactions, strict data integrity, complex JOINs, reporting with aggregations, and when data structure is well-defined and stable."

**Code Example:**
```javascript
// ✅ GOOD FOR MONGODB

// 1. Flexible schema - E-commerce products
{
  name: "Laptop",
  category: "Electronics",
  specs: {
    ram: "16GB",
    processor: "i7"
  }
}

{
  name: "T-Shirt",
  category: "Clothing",
  size: "M",
  color: "Blue"
  // Different fields - no problem!
}

// 2. Nested/Hierarchical data - Blog comments
{
  _id: "post1",
  title: "My Post",
  comments: [
    {
      user: "Rahul",
      text: "Great!",
      replies: [
        { user: "Priya", text: "Thanks!" }
      ]
    }
  ]
}

// 3. Real-time data - User activity
{
  userId: "123",
  events: [
    { type: "login", timestamp: ISODate() },
    { type: "click", page: "/products", timestamp: ISODate() }
  ]
}

// ✅ GOOD FOR MYSQL

// 1. Financial transactions (ACID required)
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

// 2. Complex relationships - E-commerce
/*
Tables: users, orders, products, order_items, payments
Complex JOINs to get order details with products and user info
*/

// 3. Reporting with aggregations
SELECT 
  category,
  COUNT(*) as total_products,
  AVG(price) as avg_price
FROM products
GROUP BY category
HAVING COUNT(*) > 10;

// DECISION TREE
/*
Need flexible schema? → MongoDB
Need strict ACID transactions? → MySQL
Hierarchical/nested data? → MongoDB
Complex multi-table JOINs? → MySQL
Need horizontal scaling? → MongoDB
Data model stable and well-defined? → MySQL
Real-time analytics? → MongoDB
Financial/banking application? → MySQL
*/
```

---

#### Follow-up 15.3: What is a document in MongoDB?

**Interview Answer:**
"A document is MongoDB's basic unit of data, similar to a row in SQL. It's a JSON-like BSON object with field-value pairs. Documents can have nested objects, arrays, and don't need to follow the same structure. Each document has a unique `_id` field auto-generated if not provided."

**Code Example:**
```javascript
// Basic document
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  name: "Rahul",
  age: 25,
  email: "rahul@example.com"
}

// Document with nested objects
{
  _id: ObjectId("..."),
  name: "Priya",
  address: {
    street: "123 Main St",
    city: "Mumbai",
    zipCode: "400001"
  },
  contact: {
    email: "priya@example.com",
    phone: "9876543210"
  }
}

// Document with arrays
{
  _id: ObjectId("..."),
  name: "Amit",
  hobbies: ["reading", "gaming", "cricket"],
  skills: [
    { name: "JavaScript", level: "Expert" },
    { name: "Python", level: "Intermediate" }
  ]
}

// Document size limit: 16MB
// Field names cannot contain dots or start with $

// USING MONGODB IN NODE.JS
const { MongoClient } = require('mongodb');

async function run() {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();
  
  const db = client.db('myapp');
  const users = db.collection('users');
  
  // Insert document
  const result = await users.insertOne({
    name: 'Rahul',
    email: 'rahul@example.com',
    createdAt: new Date()
  });
  
  console.log('Inserted ID:', result.insertedId);
  
  // Find document
  const user = await users.findOne({ name: 'Rahul' });
  console.log(user);
  
  await client.close();
}

run();
```

---

### Q16: Explain MongoDB Schema and Mongoose

**Interview Answer:**
"Mongoose is an ODM (Object Data Modeling) library for MongoDB. It provides schema-based validation, type casting, query building, and middleware. While MongoDB is schema-less, Mongoose adds structure and ensures data consistency in your application."

**Code Example:**
```javascript
const mongoose = require('mongoose');

// Define Schema
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  },
  age: {
    type: Number,
    min: 18,
    max: 100
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
});

// Create Model
const User = mongoose.model('User', userSchema);

// Using the model
async function createUser() {
  const user = new User({
    name: 'Rahul',
    email: 'rahul@example.com',
    age: 25
  });
  
  await user.save();
}
```

---

#### Follow-up 16.1: What are Mongoose middleware/hooks?

**Interview Answer:**
"Mongoose middleware (hooks) are functions that run at specific stages of document lifecycle: before/after save, validate, remove, etc. Use `pre` hooks for tasks before an operation (like hashing passwords) and `post` hooks for tasks after (like logging). They enable clean separation of concerns."

**Code Example:**
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');

const userSchema = new mongoose.Schema({
  email: String,
  password: String,
  lastLogin: Date
});

// PRE SAVE HOOK - Runs before saving
userSchema.pre('save', async function(next) {
  // 'this' refers to the document
  console.log('About to save user:', this.email);
  
  // Hash password if modified
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 10);
  }
  
  next(); // Continue to save
});

// POST SAVE HOOK - Runs after saving
userSchema.post('save', function(doc, next) {
  console.log('User saved:', doc._id);
  // Send welcome email
  next();
});

// PRE REMOVE HOOK
userSchema.pre('remove', async function(next) {
  // Delete user's posts before deleting user
  await Post.deleteMany({ userId: this._id });
  next();
});

// QUERY HOOKS
userSchema.pre('find', function(next) {
  // Runs before find queries
  console.log('Finding users...');
  this.where({ isActive: true }); // Auto-filter
  next();
});

userSchema.post('find', function(docs, next) {
  console.log(`Found ${docs.length} users`);
  next();
});

// VALIDATION HOOK
userSchema.pre('validate', function(next) {
  // Custom validation logic
  if (this.age < 18) {
    throw new Error('Must be 18 or older');
  }
  next();
});

const User = mongoose.model('User', userSchema);

// Usage
const user = new User({
  email: 'rahul@example.com',
  password: 'password123'
});

await user.save();
// Triggers: pre('validate') → pre('save') → save → post('save')

// REAL-WORLD EXAMPLES

// 1. Auto-update timestamps
userSchema.pre('save', function(next) {
  this.updatedAt = Date.now();
  next();
});

// 2. Populate references
userSchema.post('find', async function(docs) {
  for (let doc of docs) {
    await doc.populate('posts');
  }
});

// 3. Soft delete
userSchema.pre('remove', function(next) {
  this.deletedAt = Date.now();
  this.isDeleted = true;
  next();
});

// 4. Cascade delete
const postSchema = new mongoose.Schema({
  userId: mongoose.Schema.Types.ObjectId,
  title: String
});

userSchema.pre('remove', async function() {
  await mongoose.model('Post').deleteMany({ userId: this._id });
});

// HOOK TYPES
/*
Document hooks: save, remove, validate
Query hooks: find, findOne, update, delete
Aggregate hooks: aggregate
Model hooks: insertMany
*/
```

---

#### Follow-up 16.2: How do you create indexes in Mongoose?

**Interview Answer:**
"Create indexes using schema definition with `index: true` or `unique: true`, or using `schema.index()` for compound indexes. Indexes speed up queries but slow down writes. MongoDB automatically creates an index on `_id`. Use `ensureIndexes()` to create them programmatically."

**Code Example:**
```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  // Single field index
  email: {
    type: String,
    unique: true, // Creates unique index
    index: true   // Creates regular index
  },
  
  username: {
    type: String,
    index: true  // Regular index
  },
  
  age: Number,
  city: String
});

// Compound index (multiple fields)
userSchema.index({ age: 1, city: 1 }); // 1 = ascending, -1 = descending

// Text index for search
userSchema.index({ name: 'text', bio: 'text' });

// Unique compound index
userSchema.index({ email: 1, username: 1 }, { unique: true });

// Sparse index (only index documents that have the field)
userSchema.index({ phone: 1 }, { sparse: true });

// TTL index (auto-delete after time)
const sessionSchema = new mongoose.Schema({
  userId: String,
  createdAt: {
    type: Date,
    default: Date.now,
    expires: 3600 // Expires in 1 hour
  }
});

const User = mongoose.model('User', userSchema);

// Create indexes programmatically
User.createIndexes();

// Check indexes
User.collection.getIndexes().then(indexes => {
  console.log(indexes);
});

// PRACTICAL EXAMPLES

// 1. E-commerce product search
const productSchema = new mongoose.Schema({
  name: String,
  category: String,
  price: Number,
  inStock: Boolean
});

// Compound index for filtering
productSchema.index({ category: 1, price: 1 });

// Text search index
productSchema.index({ name: 'text', description: 'text' });

// Usage
Product.find({
  category: 'Electronics',
  price: { $gte: 1000, $lte: 5000 }
}); // Uses category + price index

Product.find({ $text: { $search: 'laptop gaming' } }); // Uses text index

// 2. User login optimization
const accountSchema = new mongoose.Schema({
  email: { type: String, unique: true },
  username: { type: String, unique: true }
});

// Either email or username can be used to login
// Both have separate unique indexes

// 3. Geospatial index
const locationSchema = new mongoose.Schema({
  name: String,
  location: {
    type: {
      type: String,
      enum: ['Point'],
      required: true
    },
    coordinates: {
      type: [Number],
      required: true
    }
  }
});

locationSchema.index({ location: '2dsphere' });

// Find nearby locations
Location.find({
  location: {
    $near: {
      $geometry: {
        type: 'Point',
        coordinates: [77.5946, 12.9716] // Bangalore
      },
      $maxDistance: 5000 // 5km
    }
  }
});

// INDEX BEST PRACTICES
/*
1. Index fields used in queries frequently
2. Don't over-index (each index slows writes)
3. Use compound indexes for multi-field queries
4. Monitor query performance with .explain()
5. Use unique indexes for uniqueness constraints
6. Consider sparse indexes for optional fields
7. Use TTL indexes for auto-expiring data
*/

// Checking if query uses index
User.find({ email: 'rahul@example.com' })
  .explain('executionStats')
  .then(stats => {
    console.log(stats.executionStats);
    // Look for "IXSCAN" - index scan (good!)
    // "COLLSCAN" - collection scan (bad - full table scan)
  });
```

---

## REST APIs

### Q18: What is a REST API?

**Interview Answer:**
"REST API is an architectural style for building web services using HTTP. It treats everything as a resource with a unique URL. It uses standard HTTP methods: GET (read), POST (create), PUT/PATCH (update), DELETE (delete). REST APIs are stateless, cacheable, and use JSON for data exchange."

**Code Example:**
```javascript
const express = require('express');
const app = express();
app.use(express.json());

let users = [
  { id: 1, name: 'Rahul' },
  { id: 2, name: 'Priya' }
];

// GET - Read all
app.get('/api/users', (req, res) => {
  res.json(users);
});

// GET - Read single
app.get('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
});

// POST - Create
app.post('/api/users', (req, res) => {
  const newUser = {
    id: users.length + 1,
    name: req.body.name
  };
  users.push(newUser);
  res.status(201).json(newUser);
});

// PUT - Update
app.put('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ error: 'Not found' });
  
  user.name = req.body.name;
  res.json(user);
});

// DELETE
app.delete('/api/users/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) return res.status(404).json({ error: 'Not found' });
  
  users.splice(index, 1);
  res.status(204).send();
});

app.listen(3000);
```

---

### Q20: Explain JWT Authentication

**Interview Answer:**
"JWT is a compact, URL-safe token format for authentication. It consists of three parts: Header (algorithm), Payload (user data), and Signature (verification). After login, the server creates a JWT and sends it to the client. The client includes this token in subsequent requests. The server verifies the signature to authenticate the user without database lookups."

**Code Example:**
```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const app = express();
app.use(express.json());

const SECRET_KEY = 'your-secret-key';

// LOGIN - Generate JWT
app.post('/api/login', (req, res) => {
  const { email, password } = req.body;
  
  // Verify credentials
  const user = { id: 1, email: 'rahul@example.com' };
  
  const token = jwt.sign(
    { userId: user.id, email: user.email },
    SECRET_KEY,
    { expiresIn: '24h' }
  );
  
  res.json({ token });
});

// MIDDLEWARE - Verify JWT
const authenticateToken = (req, res, next) => {
  const token = req.headers['authorization']?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token' });
  }
  
  jwt.verify(token, SECRET_KEY, (err, user) => {
    if (err) return res.status(403).json({ error: 'Invalid token' });
    req.user = user;
    next();
  });
};

// PROTECTED ROUTE
app.get('/api/profile', authenticateToken, (req, res) => {
  res.json({ user: req.user });
});

app.listen(3000);
```

---

## DSA FOR MERN DEVELOPERS

### Arrays

#### Problem 1: Two Sum
```javascript
function twoSum(nums, target) {
  const map = new Map();
  
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    
    if (map.has(complement)) {
      return [map.get(complement), i];
    }
    
    map.set(nums[i], i);
  }
  
  return null;
}

console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

#### Problem 2: Remove Duplicates
```javascript
function removeDuplicates(nums) {
  if (nums.length === 0) return 0;
  
  let uniqueIndex = 0;
  
  for (let i = 1; i < nums.length; i++) {
    if (nums[i] !== nums[uniqueIndex]) {
      uniqueIndex++;
      nums[uniqueIndex] = nums[i];
    }
  }
  
  return uniqueIndex + 1;
}

const arr = [1, 1, 2, 2, 3];
const length = removeDuplicates(arr);
console.log(arr.slice(0, length)); // [1, 2, 3]
```

### Strings

#### Problem 4: Reverse String
```javascript
function reverseString(str) {
  return str.split('').reverse().join('');
}

console.log(reverseString("hello")); // "olleh"
```

#### Problem 5: Palindrome Check
```javascript
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
  
  let left = 0;
  let right = cleaned.length - 1;
  
  while (left < right) {
    if (cleaned[left] !== cleaned[right]) {
      return false;
    }
    left++;
    right--;
  }
  
  return true;
}

console.log(isPalindrome("A man, a plan, a canal: Panama")); // true
```

---

## INTERVIEW TIPS

### Before Interview:
1. Review your projects thoroughly
2. Practice coding on whiteboard
3. Prepare questions to ask
4. Research the company

### During Interview:
1. **Think aloud** - Explain your process
2. **Ask clarifying questions**
3. **Start with brute force, then optimize**
4. **Test your code**
5. **Be honest** if you don't know

### Common Questions:
- "Tell me about yourself" → Focus on technical journey
- "What's your biggest weakness?" → Show you're improving
- "Why should we hire you?" → Match skills to requirements

---

## YOU'VE GOT THIS! 🚀

Remember:
- Everyone starts somewhere
- Mistakes are okay during interviews
- Practice daily (30 minutes minimum)
- Build projects to reinforce learning
- Stay confident!

**Good luck with your MERN stack interviews!**
