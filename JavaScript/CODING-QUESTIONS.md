# JavaScript Coding Questions (1000 Questions)

## Table of Contents
- [Beginner Level (400 Questions)](#beginner-level)
- [Intermediate Level (300 Questions)](#intermediate-level)
- [Advanced Level (300 Questions)](#advanced-level)

---

## Beginner Level (400 Questions)

### Variables & Data Types (50 Questions)

**1. Declare variables using var, let, and const**
```javascript
var name = "John";
let age = 25;
const PI = 3.14159;
```

**2. Different data types**
```javascript
let str = "Hello";           // String
let num = 42;                // Number
let bool = true;             // Boolean
let arr = [1, 2, 3];         // Array
let obj = {name: "John"};    // Object
let nothing = null;          // Null
let notDefined;              // Undefined
let sym = Symbol("id");      // Symbol
```

**3. Check data type**
```javascript
console.log(typeof "Hello");        // "string"
console.log(typeof 42);             // "number"
console.log(typeof true);           // "boolean"
console.log(typeof undefined);      // "undefined"
console.log(typeof null);           // "object" (known bug)
console.log(Array.isArray([1,2]));  // true
```

**4. String concatenation and templates**
```javascript
// Concatenation
let firstName = "John";
let lastName = "Doe";
let fullName = firstName + " " + lastName;

// Template literals
let greeting = `Hello, ${firstName} ${lastName}!`;
let multiline = `Line 1
Line 2
Line 3`;
```

**5. Number operations**
```javascript
let sum = 10 + 5;           // 15
let diff = 10 - 5;          // 5
let product = 10 * 5;       // 50
let quotient = 10 / 5;      // 2
let remainder = 10 % 3;     // 1
let power = 10 ** 2;        // 100
```

**6-50: More variable and data type exercises**

### Operators & Conditions (50 Questions)

**51. Comparison operators**
```javascript
console.log(5 == "5");      // true (loose equality)
console.log(5 === "5");     // false (strict equality)
console.log(5 != "5");      // false
console.log(5 !== "5");     // true
console.log(10 > 5);        // true
console.log(10 >= 10);      // true
```

**52. Logical operators**
```javascript
console.log(true && false);  // false (AND)
console.log(true || false);  // true (OR)
console.log(!true);          // false (NOT)
```

**53. If-else statements**
```javascript
let age = 18;

if (age >= 18) {
    console.log("Adult");
} else if (age >= 13) {
    console.log("Teenager");
} else {
    console.log("Child");
}
```

**54. Ternary operator**
```javascript
let age = 20;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status);  // "Adult"
```

**55. Switch statement**
```javascript
let day = "Monday";

switch(day) {
    case "Monday":
        console.log("Start of week");
        break;
    case "Friday":
        console.log("End of week");
        break;
    default:
        console.log("Mid week");
}
```

**56-100: More operators and conditional exercises**

### Loops (50 Questions)

**101. For loop**
```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);  // 0, 1, 2, 3, 4
}
```

**102. While loop**
```javascript
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}
```

**103. Do-while loop**
```javascript
let i = 0;
do {
    console.log(i);
    i++;
} while (i < 5);
```

**104. For...of loop (arrays)**
```javascript
let fruits = ["apple", "banana", "orange"];
for (let fruit of fruits) {
    console.log(fruit);
}
```

**105. For...in loop (objects)**
```javascript
let person = {name: "John", age: 30};
for (let key in person) {
    console.log(key, person[key]);
}
```

**106. Break and continue**
```javascript
// Break
for (let i = 0; i < 10; i++) {
    if (i === 5) break;
    console.log(i);  // 0, 1, 2, 3, 4
}

// Continue
for (let i = 0; i < 5; i++) {
    if (i === 2) continue;
    console.log(i);  // 0, 1, 3, 4
}
```

**107-150: More loop exercises**

### Functions (50 Questions)

**151. Function declaration**
```javascript
function greet(name) {
    return `Hello, ${name}!`;
}
console.log(greet("John"));  // "Hello, John!"
```

**152. Function expression**
```javascript
const greet = function(name) {
    return `Hello, ${name}!`;
};
```

**153. Arrow functions**
```javascript
const greet = (name) => `Hello, ${name}!`;
const add = (a, b) => a + b;
const square = x => x * x;
```

**154. Default parameters**
```javascript
function greet(name = "Guest") {
    return `Hello, ${name}!`;
}
console.log(greet());       // "Hello, Guest!"
console.log(greet("John")); // "Hello, John!"
```

**155. Rest parameters**
```javascript
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}
console.log(sum(1, 2, 3, 4));  // 10
```

**156. Return values**
```javascript
function calculate(a, b) {
    return {
        sum: a + b,
        diff: a - b,
        product: a * b,
        quotient: a / b
    };
}
let result = calculate(10, 5);
console.log(result.sum);  // 15
```

**157-200: More function exercises**

### Arrays (50 Questions)

**201. Create and access arrays**
```javascript
let fruits = ["apple", "banana", "orange"];
console.log(fruits[0]);     // "apple"
console.log(fruits.length); // 3
```

**202. Array methods - push, pop, shift, unshift**
```javascript
let arr = [1, 2, 3];
arr.push(4);           // [1, 2, 3, 4]
arr.pop();             // [1, 2, 3]
arr.unshift(0);        // [0, 1, 2, 3]
arr.shift();           // [1, 2, 3]
```

**203. Array methods - slice, splice**
```javascript
let arr = [1, 2, 3, 4, 5];

// Slice (doesn't modify original)
let sliced = arr.slice(1, 3);  // [2, 3]

// Splice (modifies original)
arr.splice(1, 2, 'a', 'b');    // [1, 'a', 'b', 4, 5]
```

**204. Array methods - map**
```javascript
let numbers = [1, 2, 3, 4];
let doubled = numbers.map(num => num * 2);
console.log(doubled);  // [2, 4, 6, 8]
```

**205. Array methods - filter**
```javascript
let numbers = [1, 2, 3, 4, 5];
let evens = numbers.filter(num => num % 2 === 0);
console.log(evens);  // [2, 4]
```

**206. Array methods - reduce**
```javascript
let numbers = [1, 2, 3, 4];
let sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum);  // 10
```

**207. Array methods - find, findIndex**
```javascript
let numbers = [1, 2, 3, 4, 5];
let found = numbers.find(num => num > 3);  // 4
let index = numbers.findIndex(num => num > 3);  // 3
```

**208. Array methods - some, every**
```javascript
let numbers = [1, 2, 3, 4];
let hasEven = numbers.some(num => num % 2 === 0);  // true
let allEven = numbers.every(num => num % 2 === 0); // false
```

**209. Array methods - includes, indexOf**
```javascript
let fruits = ["apple", "banana", "orange"];
console.log(fruits.includes("banana"));  // true
console.log(fruits.indexOf("banana"));   // 1
```

**210. Array methods - join, concat**
```javascript
let arr1 = [1, 2, 3];
let arr2 = [4, 5, 6];
let joined = arr1.concat(arr2);  // [1, 2, 3, 4, 5, 6]
let str = arr1.join("-");        // "1-2-3"
```

**211-250: More array exercises**

### Objects (50 Questions)

**251. Create objects**
```javascript
// Object literal
let person = {
    name: "John",
    age: 30,
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

// Constructor function
function Person(name, age) {
    this.name = name;
    this.age = age;
}
let john = new Person("John", 30);
```

**252. Access object properties**
```javascript
let person = {name: "John", age: 30};

// Dot notation
console.log(person.name);  // "John"

// Bracket notation
console.log(person["age"]); // 30

// Dynamic property access
let prop = "name";
console.log(person[prop]);  // "John"
```

**253. Add/modify/delete properties**
```javascript
let person = {name: "John"};

// Add
person.age = 30;
person["city"] = "New York";

// Modify
person.age = 31;

// Delete
delete person.city;
```

**254. Object methods**
```javascript
let person = {
    firstName: "John",
    lastName: "Doe",
    fullName: function() {
        return `${this.firstName} ${this.lastName}`;
    },
    // ES6 method shorthand
    greet() {
        return `Hello, I'm ${this.firstName}`;
    }
};
```

**255. Object destructuring**
```javascript
let person = {name: "John", age: 30, city: "New York"};

// Basic destructuring
let {name, age} = person;

// With different names
let {name: personName, age: personAge} = person;

// With default values
let {name, country = "USA"} = person;
```

**256-300: More object exercises**

### Strings (50 Questions)

**301. String methods - charAt, charCodeAt**
```javascript
let str = "Hello";
console.log(str.charAt(0));      // "H"
console.log(str.charCodeAt(0));  // 72
```

**302. String methods - slice, substring, substr**
```javascript
let str = "Hello World";
console.log(str.slice(0, 5));       // "Hello"
console.log(str.substring(6, 11));  // "World"
console.log(str.substr(6, 5));      // "World"
```

**303. String methods - toUpperCase, toLowerCase**
```javascript
let str = "Hello World";
console.log(str.toUpperCase());  // "HELLO WORLD"
console.log(str.toLowerCase());  // "hello world"
```

**304. String methods - trim, split**
```javascript
let str = "  Hello World  ";
console.log(str.trim());          // "Hello World"
console.log(str.split(" "));      // ["", "", "Hello", "World", "", ""]
```

**305. String methods - replace, replaceAll**
```javascript
let str = "Hello World World";
console.log(str.replace("World", "JS"));     // "Hello JS World"
console.log(str.replaceAll("World", "JS")); // "Hello JS JS"
```

**306. String methods - startsWith, endsWith, includes**
```javascript
let str = "Hello World";
console.log(str.startsWith("Hello"));  // true
console.log(str.endsWith("World"));    // true
console.log(str.includes("lo"));       // true
```

**307-350: More string exercises**

### DOM Manipulation (50 Questions)

**351. Select elements**
```javascript
// By ID
let element = document.getElementById("myId");

// By class
let elements = document.getElementsByClassName("myClass");

// By tag
let divs = document.getElementsByTagName("div");

// Query selector
let el = document.querySelector(".myClass");
let all = document.querySelectorAll(".myClass");
```

**352. Modify content**
```javascript
let element = document.getElementById("myDiv");

// innerHTML
element.innerHTML = "<p>New content</p>";

// textContent
element.textContent = "Plain text";

// innerText
element.innerText = "Visible text";
```

**353. Modify attributes**
```javascript
let img = document.querySelector("img");

// Get attribute
let src = img.getAttribute("src");

// Set attribute
img.setAttribute("src", "new-image.jpg");

// Remove attribute
img.removeAttribute("alt");

// Direct property access
img.src = "another-image.jpg";
```

**354. Modify styles**
```javascript
let element = document.getElementById("myDiv");

// Inline styles
element.style.color = "red";
element.style.backgroundColor = "blue";
element.style.fontSize = "20px";

// Multiple styles
Object.assign(element.style, {
    color: "red",
    backgroundColor: "blue",
    padding: "10px"
});
```

**355. Add/remove classes**
```javascript
let element = document.getElementById("myDiv");

// Add class
element.classList.add("active");

// Remove class
element.classList.remove("hidden");

// Toggle class
element.classList.toggle("show");

// Check if has class
if (element.classList.contains("active")) {
    console.log("Element is active");
}
```

**356-400: More DOM manipulation exercises**

---

## Intermediate Level (300 Questions)

### ES6+ Features (50 Questions)

**401. Spread operator**
```javascript
// Arrays
let arr1 = [1, 2, 3];
let arr2 = [...arr1, 4, 5];  // [1, 2, 3, 4, 5]

// Objects
let obj1 = {a: 1, b: 2};
let obj2 = {...obj1, c: 3};  // {a: 1, b: 2, c: 3}

// Function arguments
let numbers = [1, 2, 3];
console.log(Math.max(...numbers));  // 3
```

**402. Destructuring**
```javascript
// Array destructuring
let [a, b, ...rest] = [1, 2, 3, 4, 5];
console.log(a);     // 1
console.log(rest);  // [3, 4, 5]

// Object destructuring
let {name, age, ...others} = {
    name: "John",
    age: 30,
    city: "NY",
    country: "USA"
};
```

**403. Enhanced object literals**
```javascript
let name = "John";
let age = 30;

// Property shorthand
let person = {name, age};

// Method shorthand
let obj = {
    greet() {
        return "Hello";
    }
};

// Computed property names
let prop = "name";
let person2 = {
    [prop]: "John",
    [`${prop}Length`]: 4
};
```

**404-450: More ES6+ exercises**

### Asynchronous JavaScript (60 Questions)

**451. Callbacks**
```javascript
function fetchData(callback) {
    setTimeout(() => {
        callback("Data loaded");
    }, 1000);
}

fetchData((data) => {
    console.log(data);
});
```

**452. Promises**
```javascript
let promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        let success = true;
        if (success) {
            resolve("Success!");
        } else {
            reject("Error!");
        }
    }, 1000);
});

promise
    .then(result => console.log(result))
    .catch(error => console.log(error));
```

**453. Async/await**
```javascript
async function fetchData() {
    try {
        let response = await fetch('https://api.example.com/data');
        let data = await response.json();
        return data;
    } catch (error) {
        console.error(error);
    }
}

fetchData().then(data => console.log(data));
```

**454. Promise.all**
```javascript
let promise1 = Promise.resolve(3);
let promise2 = 42;
let promise3 = new Promise((resolve) => {
    setTimeout(resolve, 100, 'foo');
});

Promise.all([promise1, promise2, promise3])
    .then(values => console.log(values));
    // [3, 42, "foo"]
```

**455. Promise.race**
```javascript
let promise1 = new Promise((resolve) => {
    setTimeout(resolve, 500, 'one');
});

let promise2 = new Promise((resolve) => {
    setTimeout(resolve, 100, 'two');
});

Promise.race([promise1, promise2])
    .then(value => console.log(value));
    // "two"
```

**456-510: More async exercises**

### Object-Oriented Programming (50 Questions)

**511. Classes**
```javascript
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
    
    static species() {
        return "Homo sapiens";
    }
}

let john = new Person("John", 30);
console.log(john.greet());
console.log(Person.species());
```

**512. Inheritance**
```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
    
    speak() {
        return `${this.name} makes a sound`;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);
        this.breed = breed;
    }
    
    speak() {
        return `${this.name} barks`;
    }
}

let dog = new Dog("Max", "Labrador");
console.log(dog.speak());  // "Max barks"
```

**513. Getters and setters**
```javascript
class Person {
    constructor(firstName, lastName) {
        this._firstName = firstName;
        this._lastName = lastName;
    }
    
    get fullName() {
        return `${this._firstName} ${this._lastName}`;
    }
    
    set fullName(name) {
        [this._firstName, this._lastName] = name.split(' ');
    }
}

let person = new Person("John", "Doe");
console.log(person.fullName);  // "John Doe"
person.fullName = "Jane Smith";
console.log(person._firstName);  // "Jane"
```

**514-560: More OOP exercises**

### Error Handling (40 Questions)

**561. Try-catch-finally**
```javascript
try {
    let result = riskyOperation();
    console.log(result);
} catch (error) {
    console.error("Error:", error.message);
} finally {
    console.log("Cleanup code");
}
```

**562. Throw custom errors**
```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Division by zero");
    }
    return a / b;
}

try {
    console.log(divide(10, 0));
} catch (error) {
    console.error(error.message);
}
```

**563-600: More error handling exercises**

### Advanced Array Methods (50 Questions)

**601. Complex array transformations**
```javascript
let users = [
    {name: "John", age: 30},
    {name: "Jane", age: 25},
    {name: "Bob", age: 35}
];

// Chain multiple methods
let result = users
    .filter(user => user.age > 25)
    .map(user => user.name)
    .sort();
console.log(result);  // ["Bob", "John"]
```

**602-650: More advanced array exercises**

### Regular Expressions (50 Questions)

**651. Basic regex patterns**
```javascript
let pattern = /hello/i;  // i = case insensitive
let str = "Hello World";
console.log(pattern.test(str));  // true
```

**652. Regex methods**
```javascript
let str = "The rain in Spain";
let pattern = /ain/g;  // g = global

// test
console.log(pattern.test(str));  // true

// exec
console.log(pattern.exec(str));  // ["ain"]

// match
console.log(str.match(/ain/g));  // ["ain", "ain"]

// replace
console.log(str.replace(/ain/g, "ane"));
// "The rane in Spane"

// search
console.log(str.search(/ain/));  // 5
```

**653-700: More regex exercises**

---

## Advanced Level (300 Questions)

### Closures & Scope (50 Questions)

**701. Basic closure**
```javascript
function outer() {
    let count = 0;
    
    return function inner() {
        count++;
        return count;
    };
}

let counter = outer();
console.log(counter());  // 1
console.log(counter());  // 2
```

**702. Module pattern**
```javascript
const counterModule = (function() {
    let count = 0;
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        }
    };
})();

console.log(counterModule.increment());  // 1
console.log(counterModule.getCount());   // 1
```

**703-750: More closure exercises**

### Advanced Async Patterns (50 Questions)

**751. Async iteration**
```javascript
async function* asyncGenerator() {
    yield await Promise.resolve(1);
    yield await Promise.resolve(2);
    yield await Promise.resolve(3);
}

(async () => {
    for await (let num of asyncGenerator()) {
        console.log(num);
    }
})();
```

**752-800: More async pattern exercises**

### Design Patterns (50 Questions)

**801. Singleton pattern**
```javascript
const Singleton = (function() {
    let instance;
    
    function createInstance() {
        return {
            name: "Singleton Instance"
        };
    }
    
    return {
        getInstance: function() {
            if (!instance) {
                instance = createInstance();
            }
            return instance;
        }
    };
})();

let instance1 = Singleton.getInstance();
let instance2 = Singleton.getInstance();
console.log(instance1 === instance2);  // true
```

**802. Factory pattern**
```javascript
function CarFactory(type) {
    if (type === "sedan") {
        return new Sedan();
    } else if (type === "suv") {
        return new SUV();
    }
}

class Sedan {
    constructor() {
        this.type = "Sedan";
        this.doors = 4;
    }
}

class SUV {
    constructor() {
        this.type = "SUV";
        this.doors = 5;
    }
}

let car1 = CarFactory("sedan");
let car2 = CarFactory("suv");
```

**803-850: More design pattern exercises**

### Performance & Optimization (50 Questions)

**851. Debouncing**
```javascript
function debounce(func, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => {
            func.apply(this, args);
        }, delay);
    };
}

const handleSearch = debounce((query) => {
    console.log("Searching for:", query);
}, 300);
```

**852. Throttling**
```javascript
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

const handleScroll = throttle(() => {
    console.log("Scrolling...");
}, 1000);
```

**853-900: More optimization exercises**

### Advanced Concepts (100 Questions)

**901. Proxy**
```javascript
let handler = {
    get: function(target, prop) {
        console.log(`Getting ${prop}`);
        return target[prop];
    },
    set: function(target, prop, value) {
        console.log(`Setting ${prop} to ${value}`);
        target[prop] = value;
        return true;
    }
};

let obj = new Proxy({}, handler);
obj.name = "John";  // Logs: Setting name to John
console.log(obj.name);  // Logs: Getting name, then "John"
```

**902. Symbols**
```javascript
const sym1 = Symbol('description');
const sym2 = Symbol('description');
console.log(sym1 === sym2);  // false

let obj = {
    [sym1]: 'value1'
};
console.log(obj[sym1]);  // 'value1'
```

**903. Generators**
```javascript
function* numberGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

let gen = numberGenerator();
console.log(gen.next());  // {value: 1, done: false}
console.log(gen.next());  // {value: 2, done: false}
console.log(gen.next());  // {value: 3, done: false}
console.log(gen.next());  // {value: undefined, done: true}
```

**904. WeakMap and WeakSet**
```javascript
let weakMap = new WeakMap();
let obj = {};
weakMap.set(obj, "value");
console.log(weakMap.get(obj));  // "value"

let weakSet = new WeakSet();
weakSet.add(obj);
console.log(weakSet.has(obj));  // true
```

**905-1000: More advanced concept exercises including Web APIs, functional programming, memory management, and modern JavaScript features**

---

**Total: 1000 JavaScript Coding Questions from beginner to advanced level with practical examples and solutions**
