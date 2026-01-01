# Namaste React Episode 9: Optimizing Our App - Revision Checklist

## 1. Coding Principles & Best Practices

### Single Responsibility Principle (SRP)

*   **Definition**: Each component (or function) should have **one specific job**.
*   **Example**: `RestaurantMenu` should only display data, not worry about how to fetch it.

### Modularity

*   **Definition**: Breaking code into small, manageable, and independent modules.

### Benefits of SRP/Modularity

*   **Reusable**: Use the same component/hook in multiple places.
*   **Maintainable**: Easier to fix bugs (you know exactly where to look).
*   **Testable**: Easier to write test cases for small, isolated units.

---

## 2. Custom Hooks

*   **Definition**: Custom hooks are just normal JavaScript utility functions that use React logic.
*   **Why use them?** To abstract logic (like data fetching) away from the UI component, making the code cleaner and following SRP.

### Naming Convention

*   Always start with `use` (e.g., `useRestaurantMenu`).
*   **Why?** It is a standard convention so React (and Linters) can identify it as a hook.

### File Location

*   Usually kept in a separate file within a `utils` folder.

---

## 3. Practical Hook Examples Built

### `useRestaurantMenu(resId)`

*   **Input**: `resId`
*   **Output**: `resInfo` (The restaurant data)
*   **Logic**: It manages the `useEffect` and fetch logic internally and returns the data to the component.

### `useOnlineStatus()`

*   **Input**: None
*   **Output**: Boolean (`true` for online, `false` for offline)
*   **Logic**: Uses the browser's `window.addEventListener('online', ...)` and `'offline'` inside a `useEffect` (with empty dependency array to run once).
*   **Use Case**: Showing a "You are offline" message or a Green/Red status dot.

---

## 4. App Performance & Bundling

### The Problem

*   **Bundlers** (like Parcel/Webpack) combine all files into one huge JavaScript file.
*   In large-scale apps (like MakeMyTrip or Swiggy), this file becomes too heavy (**bloated**), slowing down the initial load.

### The Solution

*   Break the app into smaller logical **chunks** (e.g., separate bundles for Flights, Hotels, or Grocery).

---

## 5. Code Splitting / Chunking

### Terminology (Synonyms)

You should know all these terms for interviews; they refer to the **same concept**:

*   **Chunking**
*   **Code Splitting**
*   **Dynamic Bundling**
*   **Lazy Loading**
*   **On-demand Loading**
*   **Dynamic Import**

### Concept

*   Only load the code for a specific feature when the user actually requests it (e.g., clicks the "Grocery" link).

---

## 6. Implementation of Lazy Loading

### `lazy()` Function

*   **Imported from**: `react`
*   **Syntax**: 
    ```javascript
    const Grocery = lazy(() => import("./components/Grocery"));
    ```
*   **Result**: It creates a separate JS file (bundle) for `Grocery` in the `dist` folder. It separates it from the main bundle.

---

## 7. Handling Lazy Loading (Suspense)

### The Error

*   If you just use `lazy`, React throws an error (`"Component suspended..."`) because the code takes a few milliseconds to fetch from the server, and React tries to render it immediately.

### `Suspense` Component

*   **Imported from**: `react`
*   **Used to**: Wrap the lazy-loaded component
*   **`fallback` prop**: Takes a piece of JSX (or a Shimmer component) to show while the bundle is loading.
*   **Syntax**: 
    ```jsx
    <Suspense fallback={<Loading />}>
      <Grocery />
    </Suspense>
    ```

---

## 8. System Design Interview Tips

*   When asked how to optimize a large-scale app, mention **Code Splitting/Lazy Loading**.
*   Explain how to logically separate bundles (e.g., by routes or major features).
*   Explain the trade-off between:
    *   **One large file** (slow initial load) 
    *   **Many small files** (on-demand loading)