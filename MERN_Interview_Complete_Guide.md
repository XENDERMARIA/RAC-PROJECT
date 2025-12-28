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
