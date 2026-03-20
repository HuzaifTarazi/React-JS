01:26:02 — Understanding Props
1️⃣ What the Video Explains First — What are Props?

In React, props (short for properties) are used to pass data from one component to another.

Specifically:

Parent Component → passes data → Child Component
2️⃣ Basic Example (From Video Style)
Parent Component
function App() {
return <Welcome name="Huzaif" />;
}
Child Component
function Welcome(props) {
return <h1>Hello {props.name}</h1>;
}

Output:

Hello Huzaif
3️⃣ How Props Work Internally

Props are passed like HTML attributes, but they are actually JavaScript values.

<Component propName="value" />

React collects all props into an object:

props = {
name: "Huzaif"
}
4️⃣ Cleaner Way — Destructuring Props

Instead of writing:

function Welcome(props) {
return <h1>{props.name}</h1>;
}

Use destructuring:

function Welcome({ name }) {
return <h1>{name}</h1>;
}

✔ Cleaner
✔ More readable
✔ Industry standard

5️⃣ Passing Multiple Props

You can pass multiple values:

function App() {
return <User name="Huzaif" age={22} />;
}

Child component:

function User({ name, age }) {
return (
<h1>
{name} is {age} years old
</h1>
);
}
6️⃣ Props Can Be Different Data Types

Props are not just strings.

You can pass:

Numbers
<Component count={10} />
Booleans
<Component isLoggedIn={true} />
Arrays
<Component items={[1, 2, 3]} />
Objects
<Component user={{ name: "Huzaif", age: 22 }} />
Functions (Very Important)
function handleClick() {
console.log("Clicked");
}

<Button onClick={handleClick} />
7️⃣ Props Are Read-Only (Very Important Rule)

Props are immutable.

❌ Wrong:

props.name = "Ali";

✔ Correct:

Props should only be used, not modified.

8️⃣ Real Example — Reusable Component
function Card({ title, description }) {
return (
<div>
<h2>{title}</h2>
<p>{description}</p>
</div>
);
}

Use it multiple times:

<Card title="React" description="UI Library" />
<Card title="JavaScript" description="Programming Language" />

This is how real-world apps are built.

9️⃣ children Prop (Very Important Concept)

React provides a special prop called children.

Example:

function Wrapper({ children }) {
return <div>{children}</div>;
}

Usage:

<Wrapper>
  <h1>Hello</h1>
</Wrapper>

Here:

children = <h1>Hello</h1>

This allows component nesting and flexible layouts.

🔟 Props Flow (Important Architecture Concept)

Props follow one-way data flow:

Parent → Child → Child → Child

Data only moves downwards, not upwards.

1️⃣1️⃣ Advanced Insight — Props vs State

Many beginners confuse this.

Props State
Passed from parent Managed inside component
Read-only Can be changed
External data Internal data
1️⃣2️⃣ Real Developer Thinking

When building UI, you think like this:

What data does this component need?

Then pass it as props.

🎯 One-Line Definition

Props are inputs to a component used to pass data from parent to child.

🔥 Professional Insight (Important for You)

In real React applications:

Props are used to connect components

They help create dynamic UI

They make components reusable and flexible

Without props, components would be static and useless.

🧠 Mental Model (Remember This)
Component = Function
Props = Parameters (Inputs)

Example:

function Welcome(name) {
return "Hello " + name;
}

React version:

function Welcome({ name }) {
return <h1>Hello {name}</h1>;
}
Key Takeaways

Props pass data between components

They are read-only

They support multiple data types

They follow one-way data flow

They make components reusable
