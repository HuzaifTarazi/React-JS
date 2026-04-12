01:06:28 — Components Explained
1️⃣ What the Video Explains First — What is a Component?

A component in React is a reusable piece of UI (User Interface).

Instead of writing one large file for the whole UI, React breaks it into small, manageable parts.

Simple Example

Instead of building a full page like this:

Navbar + Sidebar + Content + Footer

React breaks it into components:

App
 ├ Navbar
 ├ Sidebar
 ├ Content
 └ Footer

Each part is a separate component.

2️⃣ Why Components Are Used

The instructor explains that components make code:

Reusable

Organized

Easy to maintain

Example

You can reuse a button component:

# 🟦 React Components Explained — Beginner Friendly Guide

---

## 1️⃣ What is a Component?

A **component** in React is a small, reusable piece of UI (User Interface). Instead of writing one big file for your whole app, React lets you break it into smaller, manageable parts called components.

**Example:**

Instead of building a full page like this:

```
Navbar + Sidebar + Content + Footer
```

React breaks it into components:

```
App
 ├─ Navbar
 ├─ Sidebar
 ├─ Content
 └─ Footer
```

Each part is a separate component!

---

## 2️⃣ Why Use Components?

Components make your code:
- **Reusable** (use the same button everywhere)
- **Organized** (split into logical parts)
- **Easy to maintain** (fix or update one part without breaking others)

**Example:**

```jsx
function Button() {
  return <button>Click Me</button>;
}

// Use it multiple times:
<Button />
<Button />
<Button />
```

---

## 3️⃣ Types of Components

### 1. Functional Components (Modern & Recommended)

These are just JavaScript functions!

```jsx
function Navbar() {
  return <h1>My Navbar</h1>;
}
// Or with arrow function:
const Navbar = () => {
  return <h1>My Navbar</h1>;
};
```
✔ **Use these 99% of the time!**

### 2. Class Components (Old Method)

```jsx
class Navbar extends React.Component {
  render() {
    return <h1>My Navbar</h1>;
  }
}
```
❌ Mostly outdated in modern React.

---

## 4️⃣ How Components Work

A component **returns JSX** (the code that looks like HTML but is actually JavaScript).

```jsx
function App() {
  return <h1>Hello Huzaif</h1>;
}
```

React takes this JSX and does:

```
Component → JSX → Virtual DOM → Real DOM
```

---

## 5️⃣ Nesting Components

You can put components inside other components (nesting).

```jsx
function Navbar() {
  return <h1>Navbar</h1>;
}

function App() {
  return (
    <div>
      <Navbar />
      <p>Main Content</p>
    </div>
  );
}
```

- `Navbar` is a **child** component
- `App` is the **parent** component

---

## 6️⃣ Naming Components

- **Always start component names with a capital letter!**

✔ Correct:
```jsx
function Navbar() {}
```
❌ Wrong:
```jsx
function navbar() {}
```

Why? React treats lowercase as HTML tags, not components.

---

## 7️⃣ Real Project Structure

In real projects, components are organized like this:

```
src/
 ├─ components/
 │   ├─ Navbar.jsx
 │   ├─ Footer.jsx
 │   ├─ Button.jsx
 │   └─ Card.jsx
 ├─ App.jsx
```

Each file exports a component:

```js
export default Navbar;
```
And you import it where needed:

```js
import Navbar from "./components/Navbar";
```

---

## 8️⃣ Component Composition (Advanced)

React uses **composition** (combining components together) instead of inheritance.

```jsx
function Layout() {
  return (
    <div>
      <Navbar />
      <Content />
      <Footer />
    </div>
  );
}
```

This makes your app:
- **Scalable**
- **Flexible**
- **Modular**

---

## 9️⃣ Components = Functions of UI

Think of components like functions:

**Input → Output**

```jsx
function Welcome() {
  return <h1>Hello</h1>;
}
// With props:
function Welcome({ name }) {
  return <h1>Hello {name}</h1>;
}
```

---

## 🔟 Component Re-rendering

Whenever **state** or **props** change, React re-renders the component. Thanks to the Virtual DOM, only the necessary parts update!

---

## 🎯 One-Line Summary

> A component is a reusable function that returns JSX to describe a part of the UI.

---

## 🧩 Real-World Analogy

**Think of components like LEGO blocks:**

Small pieces → Combine → Build a full application!

---

## 🗝️ Key Takeaways

- Components are the core of React
- Make code reusable and organized
- Built using functions
- Return JSX
- Can be nested
- Must start with a capital letter