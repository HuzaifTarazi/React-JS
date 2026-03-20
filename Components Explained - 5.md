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

function Button() {
  return <button>Click Me</button>;
}

Use it multiple times:

<Button />
<Button />
<Button />
3️⃣ Types of Components (Important)
1. Functional Components (Modern & Recommended)

These are simple JavaScript functions.

Example:

function Navbar() {
  return <h1>My Navbar</h1>;
}

Or arrow function:

const Navbar = () => {
  return <h1>My Navbar</h1>;
};

✔ This is what you will use 99% of the time.

2. Class Components (Old Method)

Example:

class Navbar extends React.Component {
  render() {
    return <h1>My Navbar</h1>;
  }
}

❌ Mostly outdated in modern React

4️⃣ How Components Work (Core Idea)

A component returns JSX.

Example:

function App() {
  return <h1>Hello Huzaif</h1>;
}

React takes this JSX and:

Component → JSX → Virtual DOM → Real DOM
5️⃣ Using Components Inside Other Components

Components can be nested.

Example:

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

Here:

Navbar is a child component

App is the parent component

6️⃣ Important Rule — Component Naming

Component names must:

Start with a capital letter

✔ Correct:

function Navbar() {}

❌ Wrong:

function navbar() {}

Why?

React treats lowercase as HTML tags, not components.

7️⃣ Real Project Structure Using Components

In real projects, components are stored like this:

src/
 ├ components/
 │   ├ Navbar.jsx
 │   ├ Footer.jsx
 │   ├ Button.jsx
 │   └ Card.jsx
 ├ App.jsx

Each file exports a component.

Example:

export default Navbar;

Then import it:

import Navbar from "./components/Navbar";
8️⃣ Advanced Concept — Component Composition

React follows a pattern called composition.

Instead of inheritance, React builds UI by combining components.

Example:

function Layout() {
  return (
    <div>
      <Navbar />
      <Content />
      <Footer />
    </div>
  );
}

This makes applications:

scalable

flexible

modular

9️⃣ Important Concept the Video Might Not Go Deep Into
Components = Functions of UI

Think of components like functions:

Input → Output

Example:

function Welcome() {
  return <h1>Hello</h1>;
}

Later (with props):

function Welcome({ name }) {
  return <h1>Hello {name}</h1>;
}
🔟 Component Re-rendering (Important for Future)

Whenever:

state changes

props change

React re-renders the component.

But thanks to the Virtual DOM, only necessary updates happen.

🎯 Simple One-Line Understanding

A component is a reusable function that returns JSX to describe a part of the UI.

Real-World Analogy

Think of components like LEGO blocks:

Small pieces → Combine → Build full application
Key Takeaways

Components are the core of React

They make code reusable and organized

Built using functions

Return JSX

Can be nested

Must start with capital letter