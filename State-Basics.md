# State Basics in React

State is a fundamental concept in React that allows components to **store and manage dynamic data**. When state changes, React automatically re-renders the component to reflect the updated data.

---

## What Is State?

**State** is a built-in object in React used to hold data that **can change over time** and affects how a component behaves or renders.

Key characteristics of state:
- State is **local** to a component
- State is **mutable** (can be updated)
- When state changes, the component **re-renders**

Example:
```jsx
const [count, setCount] = useState(0);
```

---

## Difference Between Props and State

| Feature | Props | State |
|------|------|-------|
| Purpose | Pass data to component | Manage internal data |
| Mutability | Immutable | Mutable |
| Ownership | Parent component | Component itself |
| Updates | From parent | Inside component |
| Use case | Configuration | Interactivity |

> 📌 Props control *what a component receives*, state controls *how a component behaves*.

---

## Using the `useState` Hook

The `useState` hook is used to add state to functional components.

### Basic Syntax
```jsx
import { useState } from 'react';

const [stateValue, setStateValue] = useState(initialValue);
```

- `stateValue` → current state
- `setStateValue` → function to update state
- `initialValue` → starting value of state

---

### Example: Counter Component

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
    </div>
  );
}
```

---

## Updating State Correctly

State updates must be done **using the setter function** provided by `useState`.

### ❌ Incorrect Way
```jsx
count = count + 1; // Do not mutate state directly
```

---

### ✔ Correct Way
```jsx
setCount(count + 1);
```

---

### Using Previous State (Recommended)

When the new state depends on the previous state, always use a callback.

```jsx
setCount(prevCount => prevCount + 1);
```

This ensures correct updates, especially when multiple state updates happen quickly.

---

## Updating State with Objects

State should be **replaced**, not mutated.

```jsx
const [user, setUser] = useState({ name: 'Dip', age: 25 });

setUser(prev => ({
  ...prev,
  age: 26
}));
```

---

## Updating State with Arrays

```jsx
const [items, setItems] = useState([]);

setItems(prev => [...prev, 'New Item']);
```

---

## Common Mistakes to Avoid

- Mutating state directly
- Forgetting to use previous state
- Overusing state when props are enough


