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
    navigate('/dashboard');
  };

  return <button onClick={handleLogin}>Login</button>;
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
