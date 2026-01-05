# useImperativeHandle Hook in React

The `useImperativeHandle` hook in React is used together with `forwardRef` to **customize the instance value that is exposed to parent components** when using refs.

It is useful when you want to **control what functions or properties a parent component can access** on a child component.

---

## 1. Why use useImperativeHandle?

- Normally, a parent can access a child component’s DOM node with `ref`.
- Sometimes, you want to **expose specific functions** instead of the full DOM node.
- `useImperativeHandle` allows **controlled exposure** of functions and properties.

---

## 2. Basic Syntax

```jsx
useImperativeHandle(ref, () => ({
  // exposed functions or properties
}), [dependencies]);
```

- `ref` → the forwarded ref from the parent
- Second argument → a function returning an object containing the properties/functions to expose
- `[dependencies]` → optional array to recompute the exposed object

---

## 3. Example: Exposing a Child Function

### Child Component

```jsx
import React, { useImperativeHandle, useRef, forwardRef } from 'react';

const Child = forwardRef((props, ref) => {
  const inputRef = useRef();

  // Expose a focusInput function to parent
  useImperativeHandle(ref, () => ({
    focusInput: () => {
      inputRef.current.focus();
    }
  }));

  return <input ref={inputRef} type="text" placeholder="Type here" />;
});

export default Child;

```

- `forwardRef` is required to pass a ref from parent to child.
- `useImperativeHandle` exposes **only `focusInput`** to the parent.

---

### Parent Component

```jsx
import React, { useRef } from 'react';
import Child from './Child';

function Parent() {
  const childRef = useRef();

  return (
    <div>
      <Child ref={childRef} />
      <button onClick={() => childRef.current.focusInput()}>
        Focus Input
      </button>
    </div>
  );
}

export default Parent;
```

- The parent can now access `focusInput()` **without direct access to the input DOM node**.
- Provides a **controlled and safe interface**.

---

## 4. Key Points

- Always use **`forwardRef`** with `useImperativeHandle`.
- Enables **encapsulation**—parent cannot access other internal methods.
- Useful for **forms, custom input components, or third-party library wrappers**.
