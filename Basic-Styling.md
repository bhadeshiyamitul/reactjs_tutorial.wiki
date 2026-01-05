# Basic Styling in React

Styling is an essential part of building React applications. React supports multiple ways to apply styles, from simple inline styles to dynamic and conditional styling.

---

## Inline Styles

Inline styles in React are written as **JavaScript objects** instead of CSS strings.

### Example
```jsx
function InlineStyleExample() {
  return (
    <h1 style={{ color: 'blue', fontSize: '24px' }}>
      Hello React
    </h1>
  );
}
```

### Key Points
- Style names use **camelCase** (`backgroundColor`, `fontSize`)
- Values are usually strings
- Best for **small, dynamic styles**

---

## CSS Files in React

The most common and recommended approach for beginners.

### Create a CSS File
```css
/* styles.css */
.title {
  color: green;
  font-size: 22px;
}
```

### Import CSS File
```jsx
import './styles.css';

function CssFileExample() {
  return <h1 className="title">Styled with CSS</h1>;
}
```

---

## Class-Based Styling

React uses `className` instead of `class` because `class` is a reserved keyword in JavaScript.

### Example
```jsx
function ClassExample() {
  return <button className="btn primary">Click Me</button>;
}
```

```css
.btn {
  padding: 10px 16px;
}

.primary {
  background-color: blue;
  color: white;
}
```

---

## Conditional Styling

Conditional styling allows styles to change based on state or props.

### Using Ternary Operator
```jsx
function ConditionalStyle({ isActive }) {
  return (
    <div className={isActive ? 'active' : 'inactive'}>
      Status
    </div>
  );
}
```

```css
.active { color: green; }
.inactive { color: red; }
```

---

### Conditional Inline Styles
```jsx
function InlineConditional({ error }) {
  return (
    <p style={{ color: error ? 'red' : 'black' }}>
      Message
    </p>
  );
}
```

---

## Combining Multiple Classes

```jsx
<div className={`card ${isSelected ? 'selected' : ''}`}>
  Card Content
</div>
```

---

## Common Mistakes to Avoid

- Using `class` instead of `className`
- Overusing inline styles for large layouts
- Writing complex logic inside JSX