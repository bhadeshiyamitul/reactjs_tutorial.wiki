# JSX / TSX – JavaScript (or TypeScript) XML

JSX and TSX are core concepts in React. They allow you to write UI code that looks similar to HTML while using the full power of JavaScript or TypeScript.

---

## What is JSX / TSX?

### JSX (JavaScript XML)
**JSX** is a syntax extension for JavaScript that allows you to write HTML-like code inside JavaScript files. React components commonly return JSX to describe what the UI should look like.

Example:
```jsx
const element = <h1>Hello, React!</h1>;
```

### TSX (TypeScript XML)
**TSX** is the TypeScript version of JSX. It provides **type safety** while writing React components.

Example:
```tsx
const message: string = "Hello React";
const element = <h1>{message}</h1>;
```

> JSX and TSX are not HTML — they are transformed into JavaScript by build tools like Vite or Babel.

---

## Why JSX / TSX is Used in React

JSX / TSX makes React code:

- **More readable** – UI and logic stay together
- **Declarative** – describe what UI should look like
- **Easier to maintain** – component-based structure
- **Powerful** – full access to JavaScript / TypeScript inside UI

Without JSX, the same UI would look like this:
```js
React.createElement('h1', null, 'Hello React');
```

JSX / TSX simplifies this syntax dramatically.

---

## JSX / TSX Syntax Rules

When writing JSX or TSX, you must follow these rules:

### 1. One Parent Element
A component must return a **single parent element**.

✔ Correct:
```jsx
return (
  <div>
    <h1>Title</h1>
    <p>Description</p>
  </div>
);
```

You can also use fragments:
```jsx
return (
  <>
    <h1>Title</h1>
    <p>Description</p>
  </>
);
```

---

### 2. Use `className` Instead of `class`
```jsx
<div className="container">Content</div>
```

---

### 3. JSX is Case-Sensitive
- HTML elements → lowercase (`div`, `span`)
- Components → PascalCase (`UserCard`, `Header`)

---

### 4. Self-Closing Tags Must End with `/`
```jsx
<img src="logo.png" />
<input type="text" />
```

---

### 5. Inline Styles Use Objects
```jsx
<div style={{ color: 'red', fontSize: '16px' }}>
  Styled Text
</div>
```

---

## Embedding JavaScript or TypeScript Expressions in JSX / TSX

You can embed JavaScript or TypeScript expressions using **curly braces `{}`**.

### Variables
```jsx
const name = "User";
<h1>Hello, {name}</h1>
```

---

### Expressions
```jsx
<h2>{2 + 2}</h2>
```

---

### Conditional Expressions
```jsx
{isLoading ? <Loader/> : <Component/>}
```

---

### Function Calls
```jsx
function getGreeting(name: string) {
  return `Hello, ${name}`;
}

<h1>{getGreeting('User')}</h1>
```

---

### Rendering Lists
```jsx
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}
```

---

## JSX vs TSX (Quick Comparison)

| Feature | JSX | TSX |
|------|-----|-----|
| Language | JavaScript | TypeScript |
| Type Safety | ❌ No | ✅ Yes |
| Error Detection | Runtime | Compile-time |
| Recommended For | Beginners | Large & scalable apps |
