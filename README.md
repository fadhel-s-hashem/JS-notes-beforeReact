# JS-notes-beforeReact

### @. Key Array Methods (`map`, `filter`, `find`, `includes`) 

React relies heavily on non-mutating array methods to transform data into UI components.

#### `map()` 
Transforms each item in an array and returns a new array. Used in React to render lists of UI elements.

```javascript
// standere way

// const prices = [5, 10, 15]
// const newPrice = prices.map((price)=> {
//     return price + 2
// })

//  console.log(prices);
//  console.log(newPrice);
//===============================================
const prices = [5, 10, 15]
// if arrow function is one line only dont need {} or return
const newPrice = prices.map((price)=> price + 2)

 console.log(prices);
 console.log(newPrice);
```

#### `filter()` 
Returns a new array containing only the items that pass a specific condition.

```javascript
// Filter products under 600
const cheapProducts = products.filter((product) => product.price < 600);
```

#### `find()` 
Retrieves the **first single item** that matches a condition.

```javascript
const singleProduct = products.find((product) => product.id === 1);
```

#### `includes()` 
Checks if an array contains a specific primitive value, returning `true` or `false`.

```javascript
const categories = ['electronics', 'books'];
const isElectronicsSelected = categories.includes('electronics'); // true
```

---

### @. Destructuring (Objects & Arrays) 

Destructuring allows you to unpack values from objects or elements from arrays directly into distinct variables.

#### Object Destructuring
Variable names must match the property names of the object.

```javascript
const user = { firstName: 'John', lastName: 'Doe', age: 30 };

// Standard way
// const firstName = user.firstName;
// const lastName = user.lastName;

// Destructuring way
const { firstName, lastName } = user;
}
console.log(irstName) --> John
=========================
const themeColor = {
    dark: 'blue',
    light: 'yellow', 
    cute: 'pink,'
}
let chosenTheme ='dark'
console.log(themeColor[chosenTheme])--> blue
```

#### Array Destructuring
Uses square brackets `[]` to unpack elements by order/position.

```javascript
const favoriteFoods = ['burger', 'pizza', 'shawarma']
const [firstChoice, secondChoice] = favoriteFoods 
console.log(firstChoice, secondChoice); --> burger pizza

```

### @. Default parameters

````javascript
const greetUser = (name = 'Guest') => {
    console.log(`welcome ${name}`)
}
greetUser()
--> welcome Guest
````

---

### @. Spread Operator (`...`) 

The spread operator allows you to expand/copy all elements of an array or properties of an object into a new container without modifying (mutating) the original.

#### Immutable Array Copying

```javascript
const numbers = [1, 2];

// Push mutates the original array (Avoid in React state!)
// numbers.push(3);

// Spread creates a new array without modifying the original
const newNumbers = [...numbers, 3];
// numbers -> [1, 2]
// newNumbers -> [1, 2, 3]
```

#### Immutable Object Copying

```javascript
const user = { name: 'Alice', role: 'user' };

// Create updated object
const updatedUser = { ...user, role: 'admin' };
```
---

### @. Ternary Operator (`? :`) 

A concise, single-line conditional syntax used extensively for inline conditional rendering in React.

```javascript
// Syntax: condition ? expressionIfTrue : expressionIfFalse

const inStock = true;
const statusText = inStock ? 'Available' : 'Sold Out';

// standerd way
const ifStatusText = ""; 
if (inStock){
ifStatusText = 'availbel'
} else {ifStatusText = 'Sold Out'}
```

---

### @. Logical AND Operator (`&&`) 

Short-circuit evaluation: if the expression on the left is `true`, the expression on the right is executed/rendered. If `false`, nothing is rendered.

```javascript
const isOnSale = true;

// In React JSX:
// {isOnSale && <span className="badge">Sale!</span>}
```

---

### @. using varibels as property (key) names
````javascript
const userSettings = {
    [settingName]: 'dark'
}

console.log(userSettings) --> { theme: 'dark' }
=============================
let fieldName = 'email'
const user = {
    username: 'coolga123',
    [fieldName]: 'example@gmail.com'
}
console.log(user.email); --> example@gmail.com
````

---

### @. Optional Chaining (`?.`) & Nullish Coalescing (`??`) 

#### Optional Chaining (`?.`) [00:04:30]
Safely accesses nested object properties without throwing an error if the parent object is `null` or `undefined` (ideal for fetching asynchronous data).

```javascript
const signINUser = null

const username = signINUser?.name || 'Guest'
console.log(`Welcome ${username}`); -->  Welcome Guest
```

#### Nullish Coalescing Operator (`??`) 
Provides a fallback value **only** when the left side is `null` or `undefined` (unlike `||` which also triggers on `0` or `""`).

```javascript
const firstName = null;
const displayName = firstName ?? 'Guest'; // 'Guest'

const count = 0;
const total = count ?? 10; // 0 (does not trigger fallback because 0 is not null/undefined)
```

---

### @. ES6 Modules (`import` / `export`) 

React applications break code into reusable modular component files.

#### Exporting a Component (`Button.jsx`)

```javascript
function Button() {
  return <button>Click Me</button>;
}

export default Button;
```

#### Importing a Component (`App.jsx`)

```javascript
import Button from './Button';

function App() {
  return (
    <div>
      <h1>Main App</h1>
      <Button/>
    </div>
  );
}
```

---

### @. Asynchronous JavaScript & Promises 

When fetching API data in React, operations occur asynchronously using Promises (`pending`, `fulfilled`, or `rejected`).

#### Promises `.then()` / `.catch()`

```javascript
fetch('[https://api.example.com/data](https://api.example.com/data)')
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error(error));
```

#### `async` / `await`

```javascript
async function fetchData() {
  try {
    const response = await fetch('[https://api.example.com/data](https://api.example.com/data)');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```
