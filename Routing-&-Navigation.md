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

## Passing and Accessing State During Navigation

React Router v7 allows you to **pass state while navigating** and access it in the destination component.

### Navigate with State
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

### Access State in Target Component
```jsx
import { useLocation } from 'react-router-dom';

function ProductDetail() {
  const location = useLocation();
  const { product } = location.state || {};

  return (
    <div>
      <h2>Product Name: {product?.name}</h2>
      <p>Product ID: {product?.id}</p>
    </div>
  );
}
```

- `navigate` second argument `{ state: { ... } }` passes custom state.
- `useLocation()` retrieves the state in the destination component.

---

## Dynamic Routing with URL Parameters

### Route Definition
```jsx
{ path: '/users/:id', element: <User /> }
```

### Access Params with `useParams`
```jsx
import { useParams } from 'react-router-dom';

function User() {
  const { id } = useParams();
  return <h2>User ID: {id}</h2>;
}
```

---

## Programmatic Navigation with `useNavigate`

```jsx
import { useNavigate } from 'react-router-dom';

function Login() {
  const navigate = useNavigate();

  const handleLogin = () => {
    navigate('/dashboard', { state: { loggedIn: true } });
  };

  return <button onClick={handleLogin}>Login</button>;
}
```

- The `state` object can pass any data needed for the target route.

### Access the state in Dashboard
```jsx
import { useLocation } from 'react-router-dom';

function Dashboard() {
  const location = useLocation();
  const { loggedIn } = location.state || {};

  return <h2>{loggedIn ? 'Welcome back!' : 'Please log in'}</h2>;
}
```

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
export const userLoader = async () => {
  return fetch('/api/user');
};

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
- Not handling `state` when navigating (may be undefined)

