# Routing & Navigation in React (React Router v7)

React Router v7 builds on v6 with **data routing**, better layouts, loaders, actions, and modern navigation patterns. It is designed for scalable, real-world React applications.

---

## Why Routing Is Needed in SPAs

Single Page Applications (SPAs) load the app once and update the UI dynamically.

Routing allows:
- Multiple pages without full reloads
- Faster navigation
- Better user experience

---

## Installing React Router v7

```bash
npm install react-router-dom@latest
```

---

## Core Router Setup

### `createBrowserRouter` & `RouterProvider`

React Router v7 uses a **data router** approach.

```jsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import Home from './Home';
import About from './About';

const router = createBrowserRouter([
  { path: '/', element: <Home /> },
  { path: '/about', element: <About /> }
]);

function App() {
  return <RouterProvider router={router} />;
}
```

---

## Navigation with `<Link>` and `<NavLink>`

### `<Link>`
```jsx
import { Link } from 'react-router-dom';

<Link to="/about">About</Link>
```

### `<NavLink>` (Active Styling)
```jsx
import { NavLink } from 'react-router-dom';

<NavLink
  to="/"
  className={({ isActive }) => isActive ? 'active' : ''}
>
  Home
</NavLink>
```

---

## Passing and Accessing State During Navigation with Params

React Router v7 allows you to **pass state and URL parameters** while navigating and access them in the destination component.

### Navigate with Params and State
```jsx
import { useNavigate } from 'react-router-dom';

function ProductList() {
  const navigate = useNavigate();

  const goToProduct = (product) => {
    navigate(`/product/${product.id}`, { state: { product } });
  };

  return (
    <button onClick={() => goToProduct({ id: 1, name: 'Laptop' })}>
      View Product
    </button>
  );
}
```

- URL parameter: `/product/:id`
- State: `{ product }` passed to destination

### Route Definition
```jsx
{ path: '/product/:id', element: <ProductDetail /> }
```

### Access Params and State in Target Component
```jsx
import { useParams, useLocation } from 'react-router-dom';

function ProductDetail() {
  const { id } = useParams();
  const location = useLocation();
  const { product } = location.state || {};

  return (
    <div>
      <h2>Product ID: {id}</h2>
      <h3>Product Name: {product?.name}</h3>
    </div>
  );
}
```

- `useParams()` retrieves dynamic URL segments.
- `useLocation()` retrieves the state object passed via `navigate()`.

---

## Programmatic Navigation with `useNavigate` and State

```jsx
import { useNavigate } from 'react-router-dom';

function Login() {
  const navigate = useNavigate();

  const handleLogin = () => {
    navigate('/dashboard', { state: { loggedIn: true, user: 'John' } });
  };

  return <button onClick={handleLogin}>Login</button>;
}

function Dashboard() {
  const location = useLocation();
  const { loggedIn, user } = location.state || {};

  return (
    <h2>{loggedIn ? `Welcome back, ${user}!` : 'Please log in'}</h2>
  );
}
```

- Combine **params and state** to pass dynamic info.
- Always handle undefined state using `|| {}`.

---

## Nested Routes and Layouts

### Layout Component
```jsx
import { Outlet } from 'react-router-dom';

function DashboardLayout() {
  return (
    <div>
      <Sidebar />
      <Outlet />
    </div>
  );
}
```

### Nested Route Configuration
```jsx
const router = createBrowserRouter([
  {
    path: '/dashboard',
    element: <DashboardLayout />,
    children: [
      { path: 'profile', element: <Profile /> },
      { path: 'settings', element: <Settings /> }
    ]
  }
]);
```

---

## Loaders (Data Fetching)

Load data before rendering a route.

```jsx
export const userLoader = async () => fetch('/api/user');

{ path: '/user', element: <User />, loader: userLoader }
```

Access loader data:
```jsx
import { useLoaderData } from 'react-router-dom';
const data = useLoaderData();
```

---

## Actions (Form Handling)

Actions handle form submissions.

```jsx
export const loginAction = async ({ request }) => {
  const formData = await request.formData();
  return formData.get('email');
};
```

---

## Common Mistakes to Avoid

- Mixing v6 `<Routes>` with v7 data routers
- Forgetting `Outlet` in layouts
- Using `<a>` instead of `<Link>`
- Not handling `state` or `params` properly when navigating (may be undefined)

