# Namaste React Episode 7: Finding the Path - Revision Checklist

## 1. Deep Dive into `useEffect`

### Behavior based on Dependency Array

The `useEffect` hook behaves differently based on how you configure its dependency array:

- **No Dependency Array**: 
  ```javascript
  useEffect(() => { 
    // Called after every render
  })
  ```
  ⚠️ Runs after **every** component render.

- **Empty Dependency Array**: 
  ```javascript
  useEffect(() => { 
    // Called only once after initial render
  }, [])
  ```
  ✅ Runs **only once** after the initial render (similar to `componentDidMount`).

- **With Dependencies**: 
  ```javascript
  useEffect(() => { 
    // Called when btnName changes
  }, [btnName])
  ```
  🔄 Runs every time the specific state variable (`btnName`) changes.

---

## 2. Deep Dive into `useState`

### Best Practices / Rules

- ❌ **Never** create state variables outside the component
- ✅ **Always** call `useState` at the top level of the component
- ❌ **Never** use `useState` inside:
  - Conditions (`if`/`else`)
  - Loops (`for`, `while`)
  - Nested functions

> **Why?** This ensures consistency in React's reconciliation process and maintains the order of hooks.

---

## 3. Setup & Installation (React Router)

### Getting Started

- **Library**: `react-router-dom`
- **Installation Command**: 
  ```bash
  npm i react-router-dom
  ```
- **Version**: Tutorial uses version **6** (latest)

---

## 4. Creating Routes (Basic)

### Key Components

#### `createBrowserRouter`
A function imported from `react-router-dom` to define the routing configuration.

**Configuration**: Takes an array of objects, where each object defines:
- `path`: The URL route
- `element`: The component to load

```javascript
const appRouter = createBrowserRouter([
  {
    path: "/",
    element: <Home />
  },
  {
    path: "/about",
    element: <About />
  }
])
```

#### `RouterProvider`
A component used to provide the routing configuration to the app.

```javascript
<RouterProvider router={appRouter} />
```

---

## 5. Error Handling in Routing

### Error Configuration

- **Default Behavior**: React Router DOM provides a default "Not Found" UI for invalid URLs
- **`errorElement`**: Property in route configuration to define a custom error component

```javascript
{
  path: "/",
  element: <Home />,
  errorElement: <ErrorPage />
}
```

### `useRouteError` Hook

A hook provided by `react-router-dom` to catch and display specific error details:

```javascript
const error = useRouteError();
console.log(error.status, error.statusText);
```

---

## 6. Nested Routing & Children

### The Problem
How to keep the Header/Footer intact while changing only the body content based on the URL?

### Solution: Nested Routes

#### `children` Property
Define nested routes in the route configuration array:

```javascript
{
  path: "/",
  element: <AppLayout />,
  children: [
    {
      path: "/about",
      element: <About />
    },
    {
      path: "/contact",
      element: <Contact />
    }
  ]
}
```

#### `<Outlet />` Component
A component from `react-router-dom` that acts as a **placeholder** or **"tunnel"**.

- Place it in the parent component where child components should render based on the URL
- Child routes will be rendered inside the `<Outlet />`

```javascript
function AppLayout() {
  return (
    <div>
      <Header />
      <Outlet />  {/* Child routes render here */}
      <Footer />
    </div>
  )
}
```

---

## 7. Linking & Navigation

### ❌ Anchor Tag (`<a>`)
**Never use this in React!** It causes a full page reload (Server-Side Routing behavior).

### ✅ `<Link>` Component

Imported from `react-router-dom`.

**Syntax**:
```javascript
<Link to="/about">About</Link>
```

**Behavior**: Updates the UI without reloading the browser (Client-Side Routing).

**Behind the Scenes**: 
- In the DOM/HTML, `<Link>` is converted to a standard `<a>` tag
- React intercepts the click to prevent page reload

---

## 8. Routing Concepts

### Single Page Application (SPA)
- The browser does **not** reload the page
- Only components are interchanged via JavaScript
- Provides a seamless user experience

### Client-Side Routing
- **No network call** is made to fetch a new HTML page when navigating
- Components are already loaded or loaded dynamically on the client side
- Fast and responsive navigation

### Server-Side Routing
- Traditional approach where clicking a link makes a network call to the server
- Fetches a new HTML page (causes full reload)
- Slower user experience

---

## 9. Dynamic Routing

### Syntax
Use a colon (`:`) in the path to make it dynamic:

```javascript
{
  path: "/restaurant/:resId",
  element: <RestaurantMenu />
}
```

### `useParams` Hook
A hook to read the dynamic parameters from the URL inside the component:

```javascript
const { resId } = useParams();
```

### Use Case
Use the `resId` fetched from the URL to construct dynamic API calls:

```javascript
const { resId } = useParams();
const apiUrl = `https://api.example.com/restaurant/${resId}/menu`;
```

---

## 10. General Tips & Best Practices

### Interview Skills
💡 **"Speak while you code"**: A crucial skill for technical interviews

### Component Creation
- `rafce` shortcut: Good for speed
- ⚠️ Beginners should type components manually to build muscle memory

### Map Keys
When using `.map()` to render a list of `<Link>` components:
- The `key` prop must go on the **parent** `<Link>` component
- Not on the child card component

```javascript
{restaurants.map((restaurant) => (
  <Link key={restaurant.id} to={`/restaurant/${restaurant.id}`}>
    <RestaurantCard data={restaurant} />
  </Link>
))}
```

### Optional Chaining (`?.`)
Essential when dealing with deeply nested JSON data (like Swiggy's API) to prevent app crashes:

```javascript
const restaurantName = data?.restaurant?.info?.name;
```

---

**Happy Learning! 🚀**