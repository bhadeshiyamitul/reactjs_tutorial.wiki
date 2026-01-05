# Props (Properties) in React

Props are one of the core concepts in React. They allow components to **receive data from other components** and make components dynamic and reusable.

---

## What Are Props?

**Props** (short for *properties*) are **read-only inputs** passed to a React component. They are used to send data from a **parent component to a child component**.

Key points about props:
- Props are passed as attributes
- Props are immutable (cannot be changed by the child)
- Props make components reusable

Example:
```jsx
<Greeting name="Dip" />
```

---

## Passing Data from Parent to Child Component

### Parent Component
```jsx
function App() {
  return <User name="Dip" age={25} />;
}
```

### Child Component
```jsx
function User(props) {
  return (
    <p>
      Name: {props.name}, Age: {props.age}
    </p>
  );
}
```

---

### Using Destructuring (Recommended)

```jsx
function User({ name, age }) {
  return <p>Name: {name}, Age: {age}</p>;
}
```

> ✅ Destructuring makes code cleaner and easier to read.

---

## Props Immutability

Props are **immutable**, meaning:
- A child component **cannot modify props**
- Props should only be changed by the parent component

❌ Incorrect (Do NOT do this):
```jsx
props.name = 'New Name';
```

✔ Correct Approach:
- Use state in the parent
- Pass updated values as props

Example:
```jsx
function App() {
  const [name, setName] = useState('Dip');
  return <User name={name} />;
}
```

---

## Default Props

**Default props** are used when a prop is not provided by the parent component.

### Using Default Parameters (Recommended)

```jsx
function Button({ label = 'Click Me' }) {
  return <button>{label}</button>;
}
```

Usage:
```jsx
<Button />
<Button label="Save" />
```

---

### Default Props (Older Syntax)

```jsx
Button.defaultProps = {
  label: 'Click Me'
};
```

> 📌 Default parameters are preferred in modern React.

---

## Props vs State (Quick Comparison)

| Feature | Props | State |
|------|------|-------|
| Purpose | Pass data | Manage data |
| Mutability | Immutable | Mutable |
| Ownership | Parent | Component itself |
| Usage | Communication | Interactivity |

