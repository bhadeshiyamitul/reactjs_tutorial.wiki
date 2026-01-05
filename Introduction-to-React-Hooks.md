# Introduction to React Hooks

React Hooks are one of the most important features in modern React. They allow you to use state and other React features **without writing class components**.

---

## What Are Hooks?

**Hooks** are special functions provided by React that let you "hook into" React features such as state, lifecycle, and context from **functional components**.

Hooks:
- Start with the prefix `use`
- Can only be used inside React function components or custom hooks
- Make components simpler and more reusable

Example:
```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

---

## Why Hooks Were Introduced

Before Hooks, React used **class components** to manage state and lifecycle methods.

### Problems with Class Components
- Complex syntax (`this`, bindings)
- Harder to reuse logic between components
- Lifecycle methods were difficult to understand
- Large components became hard to maintain

### How Hooks Solved These Problems
- Allow state and lifecycle logic in functional components
- Remove the need for `this`
- Enable logic reuse through **custom hooks**
- Make code cleaner and more readable

### Comparison Example

#### Class Component
```jsx
class Counter extends React.Component {
  state = { count: 0 };

  render() {
    return (
      <button onClick={() => this.setState({ count: this.state.count + 1 })}>
        Count: {this.state.count}
      </button>
    );
  }
}
```

#### Functional Component with Hook
```jsx
const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
};
```

---

## Rules of Hooks

To ensure Hooks work correctly, React enforces strict rules.

### 1. Call Hooks Only at the Top Level
- Do NOT call Hooks inside loops, conditions, or nested functions

❌ Incorrect:
```jsx
if (isLoggedIn) {
  useState(true);
}
```

✔ Correct:
```jsx
const [isLoggedIn, setIsLoggedIn] = useState(false);
```

---

### 2. Call Hooks Only from React Functions
Hooks can be used only:
- Inside React functional components
- Inside custom hooks

❌ Not allowed in regular JavaScript functions

---

## Common Hooks Overview

### `useState` – Managing Component State
Used to manage local component state.

```jsx
const [value, setValue] = useState('');
```

Use cases:
- Form inputs
- Toggle states
- Counters

---

### `useEffect` – Handling Side Effects

### ``useEffect(setup, dependencies?)`` 
Parameters 
* `setup` : The function with your Effect’s logic. Your setup function may also optionally return a cleanup function. When your [component commits](https://react.dev/learn/render-and-commit#step-3-react-commits-changes-to-the-dom), React will run your setup function. After every commit with changed dependencies, React will first run the cleanup function (if you provided it) with the old values, and then run your setup function with the new values. After your component is removed from the DOM, React will run your cleanup function.

* **optional** `dependencies` : The list of all reactive values referenced inside of the setup code. Reactive values include props, state, and all the variables and functions declared directly inside your component body. If your linter is [configured for React](https://react.dev/learn/editor-setup#linting), it will verify that every reactive value is correctly specified as a dependency. The list of dependencies must have a constant number of items and be written inline like [dep1, dep2, dep3]. React will compare each dependency with its previous value using the [Object.is](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is) comparison. If you omit this argument, your Effect will re-run after every commit of the component. [See the difference between passing an array of dependencies, an empty array, and no dependencies at all.](https://react.dev/reference/react/useEffect#examples-dependencies)

Used to perform side effects such as:
- API calls
- Subscriptions
- Timers

```jsx
useEffect(() => {
  fetchData();
}, []);
```

```jsx
import { useEffect, useState } from 'react';

function TimerComponent() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    // Set interval on mount
    const intervalId = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    // Cleanup: Clear interval on unmount
    return () => {
      console.log('Timer cleaned up');
      clearInterval(intervalId);
    };
  }, []); // Empty deps = mount only

  return <div>Seconds: {seconds}</div>;
}

```

---

### `useRef` – DOM Access & Mutable Values
Used to:
- Access DOM elements
- Store mutable values without re-rendering

```jsx
import { useRef } from 'react';

function InputFocus() {
  const inputRef = useRef<HTMLInputElement>(null);

  const focusInput = () => {
    inputRef.current?.focus();  // Focus the input field
  };

  return (
    <div>
      <input ref={inputRef} placeholder="Click button to focus" />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}

```

---

### `useContext` – Managing Global Data (Intro)
Used to share data globally without prop drilling.

Common use cases:
- Theme (dark/light)
- Authentication data
- Language settings

> 📌 Detailed coverage of `useContext` will be done later.

---

## Advantages of Hooks in Modern React

- Cleaner and simpler code
- Better logic reuse
- No class components required
- Easier testing
- Improved readability and maintainability
