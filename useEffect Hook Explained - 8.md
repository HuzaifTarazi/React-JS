# 🧠 useEffect Hook Explained

## What is useEffect?

`useEffect` is a React Hook that lets you run code after your component renders. It’s designed for handling side effects—anything that affects something outside the component, like fetching data, updating the DOM, or setting up subscriptions.

**Basic syntax:**

```js
useEffect(() => {
  // side effect logic
}, [dependencies]);
```

**How it works:**
- React renders the UI first
- Then, `useEffect` runs your side effect code

This separation is crucial:
- **Render logic:** JSX/UI
- **Side effect logic:** External work (API calls, DOM updates, etc.)

All external work should go inside `useEffect`.

---

## 🧠 What is the purpose of useEffect?

The main purpose is to **run code that should happen after rendering**.

**Common examples:**
- Fetching API data
- Saving to `localStorage`
- Listening to browser events
- Setting timers
- Connecting to websockets
- Syncing with third-party libraries
- Updating the browser title

These are called **side effects**.

---

## 🧠 Real syntax explained

```js
useEffect(() => {
  console.log("effect running");
}, []);
```

**Breakdown:**

1. **Callback function:**
   ```js
   () => {
     console.log("effect running");
   }
   ```
   This is the function React runs after render. It contains your effect logic.

2. **Dependency array:**
   ```js
   []
   ```
   This controls **when** the effect runs. This is the most important part of `useEffect`.

---

## 🧠 3 ways useEffect runs

### 1. Empty dependency array `[]`
Runs **only once** after the first render (component mount).

```js
useEffect(() => {
  console.log("runs once");
}, []);
```

**Use cases:**
- API calls
- Event listeners
- Initial setup

Equivalent to class component’s `componentDidMount()`.

---

### 2. With dependencies `[value]`
Runs on **first render** and **every time the dependency changes**.

```js
useEffect(() => {
  console.log("count changed");
}, [count]);
```

**Use case:** Syncing with changing state or props.

---

### 3. No dependency array
Runs **after every render**.

```js
useEffect(() => {
  console.log("every render");
});
```

**Usually avoid this** unless you specifically need to run code after every render, as it can cause performance issues.

---

## 🧠 Where is useEffect mostly used?

### 1. API fetching (MOST COMMON)

```js
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => res.json())
      .then(data => setUsers(data));
  }, []);

  return (
    <div>
      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

---

### 2. Saving to localStorage

```js
useEffect(() => {
  localStorage.setItem("theme", theme);
}, [theme]);
```

Whenever `theme` changes, localStorage updates. Used in todo apps, theme toggles, carts, auth tokens, etc.

---

### 3. Browser tab title

```js
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);
```

---

### 4. Event listeners

```js
useEffect(() => {
  const handleResize = () => {
    console.log(window.innerWidth);
  };

  window.addEventListener("resize", handleResize);

  return () => {
    window.removeEventListener("resize", handleResize);
  };
}, []);
```

Used for responsive layouts, window resize detection, keyboard events, scroll tracking, etc.

---

### 5. Timers / intervals

```js
useEffect(() => {
  const id = setInterval(() => {
    console.log("running");
  }, 1000);

  return () => clearInterval(id);
}, []);
```

Used in clocks, countdowns, auto-refresh dashboards, etc.

---

### 6. Authentication check

```js
useEffect(() => {
  const token = localStorage.getItem("token");
  if (token) {
    setIsLoggedIn(true);
  }
}, []);
```

Used in protected routes and authentication flows.

---

## 🧠 Very important: Cleanup function

**Cleanup** is extremely important to avoid memory leaks and bugs.

```js
useEffect(() => {
  // setup logic
  return () => {
    // cleanup logic
  };
}, []);
```

**Cleanup runs when:**
- The component unmounts
- Before the effect re-runs (if dependencies change)

**Example:**

```js
useEffect(() => {
  const id = setInterval(() => {
    console.log("tick");
  }, 1000);

  return () => clearInterval(id);
}, []);
```

Without cleanup, you risk memory leaks, multiple intervals, and bugs.

---

## 🧠 When should you use useEffect?

Use it when **something needs to happen after render and involves the outside world**:
- API calls
- DOM updates
- Storage
- Timers
- Browser APIs
- Third-party libraries

**Professional rule:** If it’s about syncing with something outside React, use `useEffect`.

---

## ❌ When NOT to use useEffect

React docs say: **If you’re not syncing with an external system, you probably don’t need an Effect.**

**Wrong usage:**
```js
useEffect(() => {
  setFullName(firstName + lastName);
}, [firstName, lastName]);
```
This causes extra renders and is unnecessary.

**Better:**
```js
const fullName = firstName + lastName;
```
Calculate directly in render logic.

---

## 🧠 Most common mistakes

1. **Infinite loop**
   ```js
   useEffect(() => {
     setCount(count + 1);
   }, [count]);
   ```
   This keeps re-running forever. Always be careful with state updates inside effects.

2. **Missing cleanup**
   ```js
   useEffect(() => {
     window.addEventListener("resize", handleResize);
   }, []);
   ```
   Always clean up event listeners and subscriptions.

3. **Missing dependency**
   ```js
   useEffect(() => {
     console.log(count);
   }, []);
   ```
   If you use `count` inside the effect, it should be in the dependency array: `[count]`.

---

## 🧠 Professional mental model

- Render UI with JSX
- Synchronize external systems with `useEffect`

**In MERN stack projects, you’ll use useEffect for:**
- API fetching
- Auth checks
- localStorage sync
- Window events
- Timers
- Dashboard refreshes
- Third-party libraries

These are the most common real-world uses for `useEffect`.
