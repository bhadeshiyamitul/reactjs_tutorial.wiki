# useMemo and useCallback Hooks (Simple Explanation)

This page explains **useMemo** and **useCallback** in very simple words, with easy examples, so anyone can understand them.

---

## Why These Hooks Exist (In Simple Terms)

In React:
- **Components re-render often**
- On every re-render:
  - Calculations run again
  - Functions are recreated again

Sometimes this is **unnecessary and slow**.

👉 `useMemo` and `useCallback` help **avoid unnecessary work**.

---

## useMemo Hook

### What does useMemo do?

`useMemo` **remembers a calculated value**.

> Think of it like:
> "I already calculated this before. If nothing changed, reuse the old result."

---

### Real-Life Example

Imagine:
- You calculate the **total bill** of 1000 items
- This calculation is slow
- But the items did **not change**

❌ Without `useMemo`: Recalculate again and again

✅ With `useMemo`: Use the old result

---

### Syntax

```jsx
const value = useMemo(() => calculation(), [dependencies]);
```

- `calculation()` → expensive logic
- `dependencies` → when these change, recalculate

---

### Simple Example

```jsx
import React, { useMemo, useState } from 'react';

function App() {
  const [count, setCount] = useState(0);

  const squared = useMemo(() => {
    console.log('Calculating square');
    return count * count;
  }, [count]);

  return (
    <div>
      <p>Square: {squared}</p>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

### What happens here?

- Square is calculated **only when `count` changes**
- React remembers the old value
- Improves performance

---

### When to use useMemo

✅ Expensive calculations
✅ Derived values from state or props
❌ Do NOT use everywhere (adds complexity)

---

## useCallback Hook

### What does useCallback do?

`useCallback` **remembers a function**.

> Think of it like:
> "Don’t create a new function every time. Reuse the same one."

---

### Why is this important?

In React:
- New function = new reference
- Child components may re-render unnecessarily

`useCallback` prevents this.

---

### Syntax

```jsx
const fn = useCallback(() => {
  // logic
}, [dependencies]);
```

---

### Simple Example

```jsx
import React, { useState, useCallback } from 'react';

const Button = React.memo(({ onClick }) => {
  console.log('Button rendered');
  return <button onClick={onClick}>Click</button>;
});

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log('Button clicked');
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <Button onClick={handleClick} />
    </div>
  );
}
```

---

### What happens here?

- `handleClick` is **not recreated** on every render
- `Button` does **not re-render unnecessarily**
- Works best with `React.memo`

---

### When to use useCallback

✅ Passing functions to child components
✅ Using `React.memo`
❌ Not needed for simple apps

---

## useMemo vs useCallback (Easy Table)

| Hook | Remembers | Used For |
|-----|----------|---------|
| useMemo | Value | Expensive calculations |
| useCallback | Function | Stable function reference |

---

## Easy Rule to Remember

🧠 **useMemo** → Remember the **result**

🧠 **useCallback** → Remember the **function**

---

## Final Tip

> ❗ Do NOT overuse these hooks
> Use them **only when performance is an issue**

---

✅ Beginner-friendly
✅ Interview-ready
✅ Real-world useful

