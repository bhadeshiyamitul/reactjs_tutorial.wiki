# React Components

Components are the **building blocks of React applications**. Everything you see on the screen in a React app is made up of components.

---

## What Are Components?

A **component** is a reusable piece of UI that controls its own structure, behavior, and styling. Components allow you to split the UI into independent, manageable parts.

### Key Benefits of Components:
- Reusability
- Better code organization
- Easier maintenance
- Scalable application structure

In React, components return **JSX / TSX** that describes what should appear on the screen.

---

## Functional Components

Modern React applications primarily use **functional components**.

A functional component is a JavaScript or TypeScript function that:
- Accepts `props` as input
- Returns JSX / TSX

### Basic Functional Component Example
```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}
```

### Arrow Function Component
```jsx
const Welcome = () => {
  return <h1>Welcome to React</h1>;
};
```

### With Props
```jsx
const User = ({ name }) => {
  return <h2>Hello, {name}</h2>;
};
```

> ✅ Functional components are simple, readable, and work seamlessly with React Hooks.

---

## Component Naming Conventions

React follows specific naming rules for components.

### Naming Rules:
- Component names **must start with a capital letter**
- Use **PascalCase** for component names

✔ Correct:
```jsx
UserProfile
Header
LoginForm
```

❌ Incorrect:
```jsx
userProfile
header
loginform
```

### Why Capital Letters Matter?
React treats lowercase tags as HTML elements and uppercase names as custom components.

---

## Reusable UI Components

One of React’s biggest strengths is the ability to create **reusable UI components**.

### Example: Button Component
```jsx
const Button = ({ label, onClick }) => {
  return (
    <button onClick={onClick}>
      {label}
    </button>
  );
};
```

### Reusing the Component
```jsx
<Button label="Save" onClick={handleSave} />
<Button label="Delete" onClick={handleDelete} />
```

### Benefits of Reusable Components:
- Avoid code duplication
- Consistent UI design
- Faster development
- Easier updates

---

## Component Composition

Components can be combined together to build complex UIs.

```jsx
const Card = ({ children }) => {
  return <div className="card">{children}</div>;
};
```

```jsx
<Card>
  <h2>Title</h2>
  <p>Description</p>
</Card>
```

