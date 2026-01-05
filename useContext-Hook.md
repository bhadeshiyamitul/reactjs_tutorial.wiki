# useContext Hook in React

The `useContext` hook is a powerful feature in React that allows functional components to **access and share global data** without passing props through every component level.

---

## 1. What is useContext?

`useContext` is a **React Hook** used to access the value of a **Context object**. It helps to avoid **prop drilling** by providing a way for components to consume global or shared data.

- It works only with **functional components**.
- It is commonly used for **themes, authentication, language settings**, and other global data.

---

## 2. Creating a Context

```jsx
import React, { createContext } from 'react';

// Create a Context with default value 'light'
export const ThemeContext = createContext('light');
```

- `ThemeContext` is the Context object.
- `'light'` is the default value if no Provider exists.

---

## 3. Providing Context

Wrap the component tree with a **Provider** to share data.

```jsx
import React from 'react';
import { ThemeContext } from './ThemeContext';
import Layout from './Layout';

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Layout />
    </ThemeContext.Provider>
  );
}

export default App;
```

- `value="dark"` is the data shared with child components.
- Components inside `Layout` can now access this value.

---

## 4. Consuming Context with useContext

```jsx
import React, { useContext } from 'react';
import { ThemeContext } from './ThemeContext';

function Button() {
  const theme = useContext(ThemeContext);

  return (
    <button style={{
      backgroundColor: theme === 'dark' ? '#333' : '#eee',
      color: theme === 'dark' ? '#fff' : '#000'
    }}>
      Click Me
    </button>
  );
}

export default Button;
```

- `useContext(ThemeContext)` gives the current value from the nearest Provider.
- If no Provider exists, it uses the **default value**.

---

## 5. Example: User Authentication Context

### AuthContext.js
```jsx
import { createContext } from 'react';

export const AuthContext = createContext({ user: null, login: () => {}, logout: () => {} });
```

### App.js
```jsx
import React, { useState } from 'react';
import { AuthContext } from './AuthContext';
import Dashboard from './Dashboard';

function App() {
  const [user, setUser] = useState(null);

  const login = (name) => setUser({ name });
  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      <Dashboard />
    </AuthContext.Provider>
  );
}

export default App;
```

### Dashboard.js
```jsx
import React, { useContext } from 'react';
import { AuthContext } from './AuthContext';

function Dashboard() {
  const { user, login, logout } = useContext(AuthContext);

  return (
    <div>
      {user ? (
        <>
          <h2>Welcome {user.name}</h2>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <button onClick={() => login('Dip')}>Login</button>
      )}
    </div>
  );
}

export default Dashboard;
```

✅ This pattern is commonly used for **authentication, themes, or global settings**.

---

## 6. Key Rules

1. Only works in **functional components**.
2. Must use the **Context object** created by `createContext`.
3. The **Provider** wraps the components needing access.
4. Updates happen automatically when Provider value changes.
5. `useContext` does not replace **state**; it provides access to global data.

---

## 7. Advantages

- Eliminates **prop drilling**.
- Makes code **cleaner** and more maintainable.
- Easy to **share global data** across multiple components.