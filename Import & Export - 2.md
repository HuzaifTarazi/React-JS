# Import & Export (Summary)

## 1️⃣ Why Import & Export Are Used

In large applications, we do not write everything in one file.

Instead we divide the project into multiple files (modules):

- `App.js`
- `Navbar.js`
- `Footer.js`
- `ProductList.js`
- `utils.js`

Each file contains specific functionality.

To use code from another file, we use:

- `export` → to send code out of a file
- `import` → to bring code into another file

---

## 2️⃣ Export in JavaScript

Export allows a variable, function, or component to be used in another file.

There are two main types.

### 1️⃣ Default Export

A file can have only one default export.

**Example:**

`Navbar.js`
```js
function Navbar() {
  return <h1>My Website Navbar</h1>;
}

export default Navbar;
```

Now this component can be used in another file.

`App.js`
```js
import Navbar from "./Navbar";

function App() {
  return (
    <div>
      <Navbar />
    </div>
  );
}
```

**Important rule:**

When using default export, the name in import can be anything.

Example:
```js
import MyNavbar from "./Navbar";
```
Both work.

### 2️⃣ Named Export

Named export allows multiple exports from one file.

**Example:**

`math.js`
```js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
```

Importing:
```js
import { add, subtract } from "./math";
```

**Important rule:**

Named exports must use the exact same name.

---

## 3️⃣ Multiple Exports in One File

**Example:**

```js
export const name = "Huzaif";
export const age = 22;
export function greet() {
  return "Hello";
}
```

Import them:
```js
import { name, age, greet } from "./file";
```

---

## 4️⃣ Default + Named Export Together

You can use both in one file.

**Example:**

```js
export const version = "1.0";

export default function App() {
  return <h1>Hello</h1>;
}
```

Import:
```js
import App, { version } from "./App";
```

---

## 5️⃣ Why This Is Important in React

React projects are component-based.

Example project structure:

```
src/
 ├ components/
 │   ├ Navbar.js
 │   ├ Footer.js
 │   └ Button.js
 ├ App.js
 └ index.js
```

Each component is exported from its file and imported where needed.

Example:
```js
import Navbar from "./components/Navbar";
import Footer from "./components/Footer";
```

---

## 6️⃣ Why Developers Use This System

Advantages:

- ✔ Clean project structure
- ✔ Code reuse
- ✔ Easier debugging
- ✔ Organized codebase
- ✔ Scalable applications

Without modules, large apps become very messy.

### 🎯 Simple Real-World Analogy

Think of files like toolboxes:

- `math.js` → math tools
- `ui.js` → UI tools
- `auth.js` → authentication tools

`export` = giving tools
`import` = taking tools

### ⚡ Important Rule Beginners Forget

File paths must be correct.

Example:
```js
import Navbar from "./Navbar";
```
`./` means current folder.

### 📌 For You (Since You're Starting React Soon)

You will see this in almost every React file:
```js
import React from "react";
import Navbar from "./components/Navbar";
```

Understanding import/export properly now will make React much easier.
