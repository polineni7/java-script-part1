## 🧠 **JavaScript Notes for Learning**

### 🟢 1. **Basics**

**What is JavaScript?**

- A programming language that runs in browsers (and in Node.js for backend).
- Used to make web pages interactive.

**Variables**

```js
let name = 'Ram'; // can be reassigned
const age = 30; // constant
var country = 'India'; // old way (avoid)
```

**Data Types**

- String → `"Hello"`
- Number → `42`
- Boolean → `true` or `false`
- Object → `{ name: "Ram" }`
- Array → `[1, 2, 3]`
- Null, Undefined, Symbol, BigInt

---

### 🟡 2. **Operators**

```js
+  -  *  /  %     // arithmetic
==  === != !==     // comparison
&&  ||  !          // logical
++  --              // increment/decrement
+=  -=  *=  /=      // assignment
```

`===` checks both value and type (recommended).

---

### 🟣 3. **Control Flow**

**If / else**

```js
if (age > 18) {
  console.log('Adult');
} else {
  console.log('Minor');
}
```

**Switch**

```js
switch (day) {
  case 'Mon':
    console.log('Monday');
    break;
  default:
    console.log('Other day');
}
```

**Loops**

```js
for (let i = 0; i < 5; i++) console.log(i);
while (count < 5) count++;
do {
  console.log(i);
} while (i < 5);
```

---

### 🔵 4. **Functions**

```js
function add(a, b) {
  return a + b;
}

const multiply = (a, b) => a * b; // arrow function
```

---

### 🟠 5. **Arrays**

```js
const fruits = ['apple', 'banana', 'mango'];
fruits.push('grape');
fruits.pop();

fruits.forEach((f) => console.log(f));
const upper = fruits.map((f) => f.toUpperCase());
const long = fruits.filter((f) => f.length > 5);
```

---

### 🟤 6. **Objects**

```js
const user = {
  name: 'Ram',
  age: 30,
  greet() {
    console.log('Hello ' + this.name);
  },
};
user.greet();
```

---

### ⚫ 7. **DOM Manipulation (Browser)**

```js
document.getElementById('title').innerText = 'Hello JS';
document.querySelector('.btn').addEventListener('click', () => {
  alert('Button clicked!');
});
```

---

### 🔴 8. **Async JavaScript**

**Promises**

```js
fetch('https://api.example.com/data')
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error(err));
```

**Async/Await**

```js
async function getData() {
  try {
    const res = await fetch('https://api.example.com/data');
    const data = await res.json();
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

---

### ⚪ 9. **ES6+ Features**

- Template literals → `` `Hello ${name}` ``
- Destructuring → `const { name, age } = user;`
- Spread operator → `{ ...user, city: "Delhi" }`
- Modules → `export` / `import`

---

### 🟢 10. **Classes & OOP**

**Classes (ES6+)**

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
}

const p1 = new Person('Ram', 30);
p1.greet();
```

**Inheritance**

```js
class Student extends Person {
  constructor(name, age, grade) {
    super(name, age);
    this.grade = grade;
  }
}

const s1 = new Student('Kumar', 21, 'A');
```

---

### 🟡 11. **Error Handling**

```js
try {
  let result = riskyOperation();
} catch (err) {
  console.error('Error:', err.message);
} finally {
  console.log('Always runs');
}
```

You can create custom errors:

```js
throw new Error('Something went wrong');
```

---

### 🟣 12. **Set & Map**

**Set** → unique values

```js
const nums = new Set([1, 2, 2, 3]);
nums.add(4);
console.log(nums.size); // 3
```

**Map** → key-value pairs

```js
const user = new Map();
user.set('name', 'Ram');
console.log(user.get('name'));
```

---

### 🔵 13. **JSON (JavaScript Object Notation)**

Used for data exchange (e.g. APIs)

```js
const obj = { name: 'Ram', age: 30 };
const json = JSON.stringify(obj); // object → JSON
const parsed = JSON.parse(json); // JSON → object
```

---

### 🟠 14. **Timers**

```js
setTimeout(() => console.log('After 2s'), 2000);
setInterval(() => console.log('Every second'), 1000);
```

To stop:

```js
let timer = setInterval(...);
clearInterval(timer);
```

---

### 🟤 15. **Modules (Import / Export)**

📁 `math.js`

```js
export function add(a, b) {
  return a + b;
}
export const pi = 3.14;
```

📁 `main.js`

```js
import { add, pi } from './math.js';
console.log(add(2, 3), pi);
```

---

### ⚫ 16. **LocalStorage / SessionStorage**

```js
localStorage.setItem('name', 'Ram');
console.log(localStorage.getItem('name'));
localStorage.removeItem('name');
localStorage.clear();
```

---

### 🔴 17. **Destructuring & Spread**

```js
const user = { name: 'Ram', age: 30 };
const { name, age } = user;

const arr = [1, 2, 3];
const newArr = [...arr, 4, 5];
```

---

### ⚪ 18. **Closures**

A function inside another function that “remembers” the outer scope.

```js
function counter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}

const increment = counter();
console.log(increment()); // 1
console.log(increment()); // 2
```

---

### 🟣 19. **Callbacks, Promises, Async/Await**

**Callback Hell**

```js
doStep1(() => {
  doStep2(() => {
    doStep3(() => console.log('Done'));
  });
});
```

**Promise Chain**

```js
doStep1().then(doStep2).then(doStep3).catch(console.error);
```

**Async/Await (simpler)**

```js
async function run() {
  await doStep1();
  await doStep2();
  await doStep3();
}
```

---

### 🧩 20. **Event Loop & Execution Order**

- JS is **single-threaded**, but async tasks (like fetch, setTimeout) use the event loop.
- Execution order: **Call Stack → Web APIs → Callback Queue → Event Loop**

Example:

```js
console.log('Start');
setTimeout(() => console.log('Middle'), 0);
console.log('End');
// Output: Start → End → Middle
```

---

### 🪄 21. **Optional Chaining & Nullish Coalescing**

```js
let user = { profile: { name: 'Ram' } };
console.log(user.profile?.name); // Safe access

let username = null;
console.log(username ?? 'Guest'); // 'Guest'
```

---

### 🧱 22. **Useful Browser APIs**

- `fetch()` → network requests
- `navigator.geolocation` → user location
- `localStorage/sessionStorage` → storage
- `document.cookie` → cookies
- `console` → debugging

---

### ⚙️ 23. **JS Best Practices**

✅ Use `const` / `let` (avoid `var`)
✅ Keep functions small
✅ Write meaningful variable names
✅ Handle errors properly
✅ Use `===` instead of `==`
✅ Don’t block the main thread with heavy loops
✅ Use async functions for I/O

---

### 🧠 24. **Bonus: Common Interview Concepts**

- **Hoisting** → variable/function declarations are moved to top of scope.
- **Scope** → global, function, block.
- **this keyword** → depends on call context.
- **Prototype chain** → how inheritance works in JS.
- **Event bubbling** → events propagate from child → parent.

---

### 🟢 25. **Hoisting Deep Dive**

JavaScript moves variable & function _declarations_ to the top of their scope before execution.

```js
console.log(a); // undefined
var a = 10;

sayHi(); // works
function sayHi() {
  console.log('Hello');
}
```

🧩 `let` and `const` are hoisted too, but stay in a **temporal dead zone** until declared.

---

### 🟡 26. **The `this` Keyword**

`this` refers to the current execution context.

```js
const person = {
  name: 'Ram',
  show() {
    console.log(this.name);
  },
};
person.show(); // Ram

const f = person.show;
f(); // undefined (in strict mode)
```

**Fix with arrow function:**
Arrow functions don’t have their own `this`.

```js
const arrow = () => console.log(this);
```

---

### 🟣 27. **Prototype & Inheritance**

Every JS object has a hidden link to another object → its **prototype**.

```js
function Car(name) {
  this.name = name;
}
Car.prototype.drive = function () {
  console.log(`${this.name} is driving`);
};
const bmw = new Car('BMW');
bmw.drive();
```

---

### 🔵 28. **Event Bubbling & Capturing**

- **Bubbling** → child → parent (default)
- **Capturing** → parent → child

```js
element.addEventListener('click', handler, true); // capturing
element.addEventListener('click', handler, false); // bubbling
```

To stop bubbling:

```js
event.stopPropagation();
```

---

### 🟠 29. **Debouncing & Throttling**

Used to optimize performance (e.g., search input, resize events).

**Debounce** → wait for pause in events

```js
function debounce(fn, delay) {
  let timeout;
  return function (...args) {
    clearTimeout(timeout);
    timeout = setTimeout(() => fn.apply(this, args), delay);
  };
}
window.addEventListener(
  'resize',
  debounce(() => console.log('Resized'), 500),
);
```

**Throttle** → run function at fixed intervals

```js
function throttle(fn, limit) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall >= limit) {
      lastCall = now;
      fn.apply(this, args);
    }
  };
}
```

---

### 🟤 30. **Promises Internals**

A **Promise** is an object representing the eventual result of an async operation.

```js
const promise = new Promise((resolve, reject) => {
  setTimeout(() => resolve('Done'), 1000);
});

promise.then(console.log).catch(console.error);
```

Promise utilities:

```js
Promise.all([p1, p2, p3]);   // wait for all
Promise.race([p1, p2]);      // first one wins
Promise.allSettled([...]);   // wait for all, even rejected
```

---

### ⚫ 31. **Generators & Iterators**

Used to pause/resume functions.

```js
function* gen() {
  yield 1;
  yield 2;
  yield 3;
}
const it = gen();
console.log(it.next().value); // 1
```

---

### 🔴 32. **Modules – Dynamic Import**

```js
import('./math.js').then((module) => {
  console.log(module.add(2, 3));
});
```

---

### ⚪ 33. **Event Delegation**

Attach one listener to a parent instead of many children.

```js
document.querySelector('#list').addEventListener('click', (e) => {
  if (e.target.tagName === 'LI') {
    console.log('Clicked:', e.target.textContent);
  }
});
```

---

### 🟣 34. **Fetch API with POST**

```js
async function sendData() {
  const res = await fetch('https://api.example.com/user', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: 'Ram' }),
  });
  const data = await res.json();
  console.log(data);
}
```

---

### 🟢 35. **Web Storage APIs**

- **localStorage** → persists even after reload
- **sessionStorage** → cleared when tab closes
- **cookies** → stored per domain

```js
document.cookie = 'theme=dark; expires=Fri, 31 Dec 2025';
```

---

### 🟡 36. **Shadow DOM & Web Components**

Used for creating reusable UI components with encapsulation.

```js
class MyCard extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
    this.shadowRoot.innerHTML = `<p>Hello Shadow DOM!</p>`;
  }
}
customElements.define('my-card', MyCard);
```

---

### 🟣 37. **Async Patterns**

**Parallel execution**

```js
await Promise.all([task1(), task2(), task3()]);
```

**Sequential execution**

```js
for (const task of tasks) {
  await task();
}
```

---

### 🔵 38. **Memory & Performance Tips**

✅ Use `const` & `let` correctly
✅ Avoid memory leaks (unremoved event listeners, timers)
✅ Use **debounce/throttle** for scroll or resize events
✅ Use **lazy loading** for images
✅ Minify & bundle JS for production

---

### 🟠 39. **Modern JS Tools & Ecosystem**

- **Node.js** – run JS on the server
- **npm / yarn** – package managers
- **Webpack / Vite / Parcel** – bundlers
- **Babel** – converts modern JS to older versions
- **ESLint / Prettier** – code style & linting

---

### 🧩 40. **Practical Projects to Build**

✅ Form Validator
✅ Weather App (using `fetch()`)
✅ Notes App (with localStorage)
✅ Expense Tracker
✅ Infinite Scroll Gallery
✅ API-based Movie Search
✅ Mini Chat App (with WebSocket or Firebase)

---

### ⚙️ 41. **Interview-Level JS Concepts**

- **Currying**

  ```js
  const add = (a) => (b) => a + b;
  console.log(add(2)(3)); // 5
  ```

- **Memoization**

  ```js
  const memo = (fn) => {
    const cache = {};
    return (x) => cache[x] || (cache[x] = fn(x));
  };
  ```

- **Deep Copy vs Shallow Copy**

  ```js
  const copy = JSON.parse(JSON.stringify(obj)); // deep copy
  ```

---

### 🧠 42. **JavaScript Design Patterns (Brief)**

- **Module Pattern** – hide private variables
- **Observer Pattern** – event listeners system
- **Singleton Pattern** – only one instance
- **Factory Pattern** – create objects dynamically

---

### 🟢 43. **Event Loop, Microtasks & Macrotasks**

The **event loop** decides _when_ callbacks run.

```js
console.log('Start');
setTimeout(() => console.log('Timeout'), 0);
Promise.resolve().then(() => console.log('Promise'));
console.log('End');

// Output → Start → End → Promise → Timeout
```

🧩 **Microtasks** = Promises, MutationObserver
🧩 **Macrotasks** = setTimeout, setInterval, I/O

---

### 🟡 44. **Garbage Collection & Memory Leaks**

JS frees unused memory automatically.
But leaks happen when you keep references alive.

❌ Bad:

```js
let arr = [];
setInterval(() => arr.push(Math.random()), 1000); // never cleared
```

✅ Good:

```js
let timer = setInterval(...);
clearInterval(timer);
arr = null;
```

Tip: check memory in **Chrome DevTools → Memory tab**.

---

### 🟣 45. **Service Workers & Offline Web Apps**

Service workers enable caching & background tasks.

```js
navigator.serviceWorker.register('/sw.js');
```

📂 `sw.js`

```js
self.addEventListener('install', (e) =>
  e.waitUntil(caches.open('v1').then((c) => c.addAll(['/', '/index.html']))),
);
self.addEventListener('fetch', (e) =>
  e.respondWith(caches.match(e.request).then((r) => r || fetch(e.request))),
);
```

✅ Used in **PWAs (Progressive Web Apps)**

---

### 🔵 46. **WebSockets & Real-Time Apps**

Enable bi-directional communication.

```js
const socket = new WebSocket('wss://echo.websocket.org');

socket.onopen = () => socket.send('Hello Server');
socket.onmessage = (e) => console.log('Received:', e.data);
```

Used in chat apps, stock tickers, live dashboards.

---

### 🟠 47. **Modules & Build Tools (ES Modules vs CommonJS)**

**ES Modules (Browser)**

```js
export const greet = () => console.log('Hi');
import { greet } from './greet.js';
```

**CommonJS (Node.js)**

```js
module.exports = greet;
const greet = require('./greet');
```

Modern projects use bundlers like **Vite**, **Webpack**, or **Rollup**.

---

### 🟤 48. **Node.js Basics (Backend JS)**

```js
const http = require('http');
const server = http.createServer((req, res) => {
  res.end('Hello from Node!');
});
server.listen(3000);
```

Use frameworks:

- **Express.js** → web APIs
- **Socket.io** → real-time
- **Mongoose** → MongoDB ORM

---

### ⚫ 49. **EventEmitter in Node.js**

```js
const EventEmitter = require('events');
const emitter = new EventEmitter();

emitter.on('greet', (name) => console.log(`Hello ${name}`));
emitter.emit('greet', 'Ram');
```

---

### 🔴 50. **Streams & Buffers**

Used for large-file handling (video, logs, etc.).

```js
const fs = require('fs');
const read = fs.createReadStream('file.txt', 'utf8');
read.on('data', (chunk) => console.log(chunk));
```

---

### ⚪ 51. **Security Best Practices**

✅ Escape user input (to avoid XSS)
✅ Don’t store secrets in JS files
✅ Use HTTPS
✅ Validate inputs both client & server side
✅ Use `Content-Security-Policy` headers

---

### 🟣 52. **Functional Programming Concepts**

- **Pure Functions** → no side effects
- **Higher-Order Functions** → take/return functions
- **Immutability** → don’t modify input
- **Composition** → combine functions

Example:

```js
const double = (x) => x * 2;
const square = (x) => x * x;
const composed = (x) => square(double(x)); // composition
```

---

### 🟢 53. **Currying & Partial Application**

```js
const add = (a) => (b) => (c) => a + b + c;
console.log(add(2)(3)(4)); // 9
```

Partial:

```js
function multiply(a, b, c) {
  return a * b * c;
}
const double = multiply.bind(null, 2);
console.log(double(3, 4)); // 24
```

---

### 🟡 54. **Async Iterators**

```js
async function* fetchPages() {
  let page = 1;
  while (page <= 3) {
    const data = await fetch(`/api?page=${page}`).then((r) => r.json());
    yield data;
    page++;
  }
}

for await (const d of fetchPages()) console.log(d);
```

---

### 🟣 55. **Symbols & Well-Known Symbols**

Unique and immutable identifiers.

```js
const id = Symbol('id');
const obj = { [id]: 123 };
```

---

### 🔵 56. **Proxy & Reflect API**

Intercept and redefine object behavior.

```js
const user = { name: 'Ram' };
const proxy = new Proxy(user, {
  get: (t, p) => (p in t ? t[p] : 'Not Found'),
});
console.log(proxy.name, proxy.age); // Ram, Not Found
```

---

### 🟠 57. **Intl API (Localization)**

```js
const num = 123456.789;
console.log(new Intl.NumberFormat('en-IN').format(num));
console.log(new Intl.DateTimeFormat('fr-FR').format(new Date()));
```

---

### 🟤 58. **Web Workers (Multi-Threading in JS)**

Run heavy tasks off the main thread.

📂 `worker.js`

```js
self.onmessage = (e) => {
  self.postMessage(e.data * 2);
};
```

📂 `main.js`

```js
const worker = new Worker('worker.js');
worker.postMessage(5);
worker.onmessage = (e) => console.log(e.data);
```

---

### ⚫ 59. **Testing & Tooling**

Use:

- **Jest / Mocha** → unit tests
- **Playwright / Cypress** → UI tests
- **ESLint / Prettier** → style & linting
- **Vitest** → modern testing with Vite

Example:

```js
test('sum', () => {
  expect(add(2, 3)).toBe(5);
});
```

---

### 🧩 60. **Modern Project Structure (Frontend + Backend)**

```
/project
 ├─ /src
 │   ├─ index.js
 │   ├─ utils/
 │   ├─ components/
 ├─ /public
 │   ├─ index.html
 ├─ package.json
 ├─ .env
 └─ .eslintrc.js
```

---

### ⚙️ 61. **Real-World Optimization Tips**

✅ Minimize DOM reflows
✅ Use `requestAnimationFrame()` for animations
✅ Use `webp` images
✅ Lazy load JS modules
✅ Cache data locally (IndexedDB or localStorage)
✅ Code-split routes

---

### 🧠 62. **Next Level Topics to Explore**

- TypeScript → typed JS
- Deno → modern JS runtime
- WebAssembly (WASM)
- React Hooks & Context
- Serverless functions
- GraphQL APIs
- RxJS (reactive programming)
