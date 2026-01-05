# Handling Events in React

Handling events is essential for building **interactive React applications**. Events allow users to interact with the UI through actions like clicking buttons, typing in inputs, submitting forms, and more.

---

## Event Handling in React

React handles events in a way that is **very similar to JavaScript**, but with some important differences:

- Event names use **camelCase** (`onClick`, `onChange`)
- Event handlers are passed as **functions**, not strings
- React uses a **Synthetic Event** system for better performance and consistency

Example:
```jsx
<button onClick={handleClick}>Click Me</button>
```

---

## onClick Event

The `onClick` event is triggered when a user clicks an element.

### Basic Example
```jsx
function ClickExample() {
  const handleClick = () => {
    alert('Button clicked');
  };

  return <button onClick={handleClick}>Click</button>;
}
```

---

## onChange Event

The `onChange` event is commonly used with form inputs to track user input.

### Input Example
```jsx
import { useState } from 'react';

function InputExample() {
  const [value, setValue] = useState('');

  return (
    <input
      type="text"
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  );
}
```

---

## Passing Parameters to Event Handlers

Sometimes you need to pass custom data to an event handler.

### Using Arrow Function (Recommended)
```jsx
<button onClick={() => handleDelete(id)}>Delete</button>
```

```jsx
const handleDelete = (id) => {
  console.log('Delete item:', id);
};
```

---

### ❌ Incorrect Way (Do Not Do This)

```jsx
<button onClick={handleDelete(id)}>Delete</button>
```

This will execute immediately instead of on click.

---

## Event Object (Synthetic Event)

React automatically passes an **event object** to event handlers.

```jsx
const handleSubmit = (event) => {
  event.preventDefault();
  console.log('Form submitted');
};
```

Common properties:
- `event.target.value`
- `event.preventDefault()`
- `event.stopPropagation()`

---

## Commonly Used React Events (Easy to Understand)

### onSubmit
Used for form submission.

```jsx
<form onSubmit={handleSubmit}>
  <button type="submit">Submit</button>
</form>
```

---

### onMouseEnter / onMouseLeave
Triggered when the mouse enters or leaves an element.

```jsx
<div onMouseEnter={() => setHover(true)} onMouseLeave={() => setHover(false)}>
  Hover Me
</div>
```

---

### onKeyDown / onKeyUp
Triggered when a keyboard key is pressed or released.

```jsx
<input onKeyDown={(e) => console.log(e.key)} />
```

---

### onFocus / onBlur
Used for focus handling in inputs.

```jsx
<input onFocus={() => console.log('Focused')} onBlur={() => console.log('Blurred')} />
```

---

## Inline vs Separate Event Handlers

### Inline Handler
```jsx
<button onClick={() => setCount(count + 1)}>+</button>
```

### Separate Function (Recommended for complex logic)
```jsx
const increment = () => setCount(count + 1);
<button onClick={increment}>+</button>
```

---

## Common Mistakes to Avoid

- Calling the function instead of passing it
- Mutating state directly inside event handlers
- Writing heavy logic inline

