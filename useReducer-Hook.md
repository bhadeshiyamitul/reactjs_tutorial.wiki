# useReducer Hook in React

The `useReducer` hook is a React Hook used to manage **complex state logic** in functional components. It is an alternative to `useState`, especially useful when:
- The state depends on previous state values
- The state has multiple sub-values
- You want to consolidate state logic in one place

---

## 1. Basic Syntax

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

- `state` → current state value
- `dispatch` → function to send an action to the reducer
- `reducer` → a function `(state, action) => newState`
- `initialState` → starting state value

---

## 2. Reducer Function

The reducer defines how the state changes in response to actions.

```jsx
function reducer(state, action) {
  switch(action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      return state;
  }
}
```

- Receives `state` and `action`
- Returns **new state**
- Must be **pure** (no side-effects)

---

## 3. Counter Example

```jsx
import React, { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
  switch(action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset': return initialState;
    default: return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}

export default Counter;
```

- `dispatch({ type: 'increment' })` sends an action to the reducer.
- State updates are **predictable** and centralized.

---

## 4. Managing Complex State

`useReducer` shines when the state has **multiple fields**.

```jsx
const initialState = { count: 0, step: 1 };

function reducer(state, action) {
  switch(action.type) {
    case 'increment': return { ...state, count: state.count + state.step };
    case 'decrement': return { ...state, count: state.count - state.step };
    case 'setStep': return { ...state, step: action.payload };
    default: return state;
  }
}
```

### Component Example
```jsx
function CounterWithStep() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count}</p>
      <input
        type="number"
        value={state.step}
        onChange={(e) => dispatch({ type: 'setStep', payload: Number(e.target.value) })}
      />
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
    </div>
  );
}
```

---

## 5. Lazy Initialization

For expensive initial states, `useReducer` supports lazy initialization:

```jsx
const initialState = 0;
function init(initialCount) {
  return { count: initialCount };
}

const [state, dispatch] = useReducer(reducer, initialState, init);
```

- `init` is called **once** during the first render.
- Efficient for performance-critical applications.

---

## 6. Advantages of useReducer

- **Centralized state logic** in one reducer function
- **Predictable state updates** (pure function)
- Easier to manage **complex or multiple sub-states**
- Works well with **context** for global state management

---

## 7. Common Mistakes

- Mutating the state directly inside the reducer
- Forgetting to return the **new state**
- Performing side-effects inside the reducer (should be pure)

