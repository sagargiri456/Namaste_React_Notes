# 📚 Episode 5 - React Fundamentals & Best Practices

---

## 📁 1. File Structure & Best Practices

### 🎯 Separation of Concerns
- **Don't write all code in `App.js`**
- Create separate files for separate components
- Keep your codebase organized and maintainable

### 📂 The `src` Folder
- **Industry convention**: Keep all source code inside a `src` folder

### 🗂️ Folder Organization

```
src/
├── components/     # Component files (e.g., Header.js, Body.js)
└── utils/          # Hardcoded strings, URLs, and mock data
    └── config/     # Configuration files
```

### 📝 File Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| **Component Files** | Start with Capital Letter | `Header.js`, `Body.js` |
| **Utility Files** | Start with lowercase | `constants.js`, `mockData.js` |

### 💡 Best Practices

- **Extensions**: `.js` vs `.jsx` is a personal preference; React treats them similarly
- **File Length**: Keep files under **100 lines** for readability
- **Hardcoded Data**: ❌ Never keep hardcoded data (URLs, JSON data) inside component files
  - ✅ Move them to a separate file (e.g., `mockData.js`, `constants.js`)

---

## 📦 2. JavaScript Modules (Import/Export)

### 🔹 Default Export/Import

**When to use**: When a file exports **one main thing**

```javascript
// Export
export default ComponentName;

// Import
import ComponentName from "./path";
```

### 🔸 Named Export/Import

**When to use**: When a file exports **multiple things** (e.g., multiple constants)

```javascript
// Export
export const CDN_URL = "...";
export const API_KEY = "...";

// Import (Must use curly braces)
import { CDN_URL, API_KEY } from "./path";
```

### 🤔 Can You Mix Them?

**Homework**: Yes! A file can have **both** a default export and named exports.

---

## 🖱️ 3. Event Handling in React

### ✨ Event Attributes
- Use **camelCase** attributes: `onClick`, `onMouseOver`, `onChange`

### 🔄 Callback Function
- Pass a **callback function** to the event handler

```javascript
// Example
<button onClick={() => { console.log("Clicked") }}>
  Click Me
</button>
```

---

## 🪝 4. React Hooks (Introduction)

### 📖 Definition
- Hooks are **normal JavaScript utility functions** written by Facebook developers
- They give functional components **"superpowers"** 🦸

### 🎯 Purpose
- Add **state** management to functional components
- Add **lifecycle** features to functional components

### ⭐ The Big Two
- `useState` - State management
- `useEffect` - Side effects & lifecycle

---

## 🔄 5. The `useState` Hook

### 🎯 Purpose
To create **local State Variables** (Super Powerful React Variables)

### 📥 Import
```javascript
import { useState } from "react"; // Named import
```

### 📝 Syntax

```javascript
const [listOfRestaurants, setListOfRestaurants] = useState(defaultValue);
```

### ⚙️ How It Works

| Component | Description |
|-----------|-------------|
| **State Variable** (`listOfRestaurants`) | Holds the current data |
| **Setter Function** (`setListOfRestaurants`) | Used to update the state |

### ⚠️ Important Rules

- ❌ **Never** modify a state variable directly (e.g., `list = []`)
- ✅ **Always** use the setter function

### 🔍 Array Destructuring

The syntax `const [x, y] = useState()` is standard **JavaScript Array Destructuring**

- `useState` returns an array:
  - **Index 0**: The value
  - **Index 1**: The setter function

---

## ⚛️ 6. React Architecture & "Under the Hood"

### 🎨 UI vs Data Layer
React keeps the **UI layer** in sync with the **Data layer**

### 🔄 Re-rendering Logic
Whenever a **state variable updates**, React **re-renders** the component

### 🌳 Virtual DOM

> The Virtual DOM is **not** the actual DOM

- ✅ It is a **representation** of the Actual DOM
- 🔧 Technically, it is a **JavaScript Object** (React Elements)

### 🔀 Reconciliation
The algorithm React uses to **differentiate one tree from another** to determine which parts need to be changed

### ⚡ React Fiber
- The **new reconciliation engine** introduced in **React 16**
- Responsible for the **speed and efficiency** of React

### 🔍 Diff Algorithm

```
Old Virtual DOM  →  Compare  →  New Virtual DOM
                      ↓
                Find Differences
                      ↓
            Update Only Changed Parts
                      ↓
                  Actual DOM
```

**How it works**:
1. Finds the **"diff"** (difference) between the Old Virtual DOM and the New Virtual DOM
2. Compares **Objects** (which is fast), not HTML nodes
3. Calculates what changed and updates **only that specific portion** in the Actual DOM

### 🚀 Why is React Fast?

Because it performs **efficient DOM manipulation** using:
- ✅ Virtual DOM
- ✅ Diff Algorithm
- ✅ React Fiber

---

## 🛠️ 7. Feature Built in this Episode

### 🎯 Filter Logic

**Goal**: Create a **"Top Rated Restaurants"** button that filters the list to show only items with a rating **> 4**

```javascript
const filterTopRated = () => {
  const filteredList = listOfRestaurants.filter(
    (restaurant) => restaurant.rating > 4
  );
  setListOfRestaurants(filteredList);
};
```

### 💡 Key Takeaway

This demonstrated that updating the state variable (`setListOfRestaurants`) **automatically refreshes the UI** with the filtered data.

---

**📌 Remember**: React's power comes from its ability to efficiently sync the UI with your data!