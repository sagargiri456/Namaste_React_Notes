# 📚 Episode 4 - Props, Lists & Dynamic UI

---

## 📐 1. Planning & Structure

### 🎨 Planning before Coding

> **Never start coding immediately**. Create a wireframe/mockup first.

### 🏗️ App Layout

Breaking the app into major chunks:
- **Header** - Navigation and branding
- **Body** - Main content area
- **Footer** - Additional information

### 🧩 Component Composition

Thinking in terms of **Components**:

```
AppLayout
├── Header
├── Body
│   └── RestaurantContainer
│       └── RestaurantCard (multiple)
└── Footer
```

---

## ⚛️ 2. JSX & React Basics

### 🎨 `className` vs `class`

Use `className` in JSX because `class` is a reserved keyword in JavaScript.

```jsx
// ❌ Wrong
<div class="container">

// ✅ Correct
<div className="container">
```

### 🔧 JSX Expressions

Writing JavaScript inside JSX using **curly braces** `{ }`:

```jsx
const name = "React";
<h1>Hello {name}!</h1>
```

### 📦 Functional Components

Reinforcing that they are just **normal JavaScript functions** returning JSX:

```jsx
const Header = () => {
  return <header>My App</header>;
};
```

---

## 🎨 3. CSS & Styling in React

### 📄 External CSS

Writing normal CSS files and importing them:

```javascript
import './styles.css';
```

### 🎨 Inline Styling

**Important**: It is **not a string** (like HTML). It is a **JavaScript Object**.

```jsx
// Syntax
<div style={{ backgroundColor: "gray" }}>Content</div>
```

### 🔍 Understanding the Double Curly Braces

| Brace | Purpose |
|-------|---------|
| **First `{`** | Entering JavaScript mode in JSX |
| **Second `{`** | The actual object literal |

### 📝 Property Naming

Properties use **camelCase** (not kebab-case):

| CSS | JSX Inline Style |
|-----|------------------|
| `background-color` | `backgroundColor` |
| `font-size` | `fontSize` |
| `margin-top` | `marginTop` |

**Example**:

```jsx
<div style={{
  backgroundColor: "blue",
  fontSize: "16px",
  marginTop: "10px"
}}>
  Styled Content
</div>
```

---

## 🎁 4. Props (Properties)

### 📖 Definition

**Props** are used to pass data **dynamically** into a component.

### 🔄 Analogy

> Passing props to a component is **exactly the same** as passing arguments to a function.

```javascript
// Function with arguments
function greet(name) {
  return `Hello ${name}`;
}

// Component with props
const Greet = (props) => {
  return <h1>Hello {props.name}</h1>;
};
```

### 📦 React's Behavior

React wraps **all attributes** passed to a component into a single **Object** called `props`.

```jsx
// Passing props
<RestaurantCard name="Pizza Hut" cuisine="Italian" />

// Receiving props
const RestaurantCard = (props) => {
  console.log(props); // { name: "Pizza Hut", cuisine: "Italian" }
};
```

### 🔓 Destructuring

**Two ways to access props**:

#### 1️⃣ Via `props.propertyName`

```jsx
const RestaurantCard = (props) => {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.cuisine}</p>
    </div>
  );
};
```

#### 2️⃣ Destructuring on the Fly (Recommended)

```jsx
const RestaurantCard = ({ name, cuisine }) => {
  return (
    <div>
      <h2>{name}</h2>
      <p>{cuisine}</p>
    </div>
  );
};
```

---

## 🌐 5. Config-Driven UI (Industry Important Concept)

### 📖 Definition

**Controlling the UI based on data (config) sent from the backend.**

### 🎯 Use Case

Showing different offers/layouts in different cities **without changing the frontend code**:

| City | Offers | Layout |
|------|--------|--------|
| **Delhi** | 20% off | Banner A |
| **Mumbai** | Free delivery | Banner B |
| **Bangalore** | Buy 1 Get 1 | Banner C |

### 🔄 How It Works

The **backend API decides** what components to render:

```javascript
// API Response
{
  "city": "Delhi",
  "offers": ["20% off", "Free delivery on orders > ₹500"],
  "layout": "banner-a"
}

// Frontend renders based on config
const App = () => {
  const config = fetchConfigFromAPI();
  return <OfferBanner config={config} />;
};
```

### ✅ Benefits

- ✅ No frontend code changes needed
- ✅ Easy A/B testing
- ✅ Personalized user experiences
- ✅ Faster iterations

---

## 📊 6. Working with Real Data

### 🗂️ JSON Structure

Real-world API data is **complex and nested**:

```json
{
  "data": {
    "restaurants": [
      {
        "info": {
          "id": "123",
          "name": "Pizza Hut",
          "cuisines": ["Italian", "Pizza"]
        }
      }
    ]
  }
}
```

### 🔗 Optional Chaining (`?.`)

A JavaScript best practice to **safely access nested object properties**:

```javascript
// ❌ Without optional chaining (Can throw error)
const name = resData.data.info.name;

// ✅ With optional chaining (Safe)
const name = resData?.data?.info?.name;
```

If any property doesn't exist, it returns `undefined` instead of throwing an error.

### 🔍 JSON Viewer

Using **Chrome extensions** to read raw API data easily:
- JSON Formatter
- JSON Viewer

### 🌐 CDN (Content Delivery Network)

Hosting images externally (e.g., **Cloudinary**) and constructing image URLs dynamically:

```javascript
const BASE_URL = "https://cdn.cloudinary.com/images/";
const imageId = "abc123";
const imageUrl = BASE_URL + imageId;

<img src={imageUrl} alt="Restaurant" />
```

---

## 🔄 7. Rendering Lists (Dynamic UI)

### 🗺️ Map Function

Using `array.map()` to loop through data and render a component for every item:

```jsx
const restaurants = [
  { id: 1, name: "Pizza Hut" },
  { id: 2, name: "Dominos" },
  { id: 3, name: "KFC" }
];

const RestaurantList = () => {
  return (
    <div>
      {restaurants.map((restaurant) => (
        <RestaurantCard key={restaurant.id} data={restaurant} />
      ))}
    </div>
  );
};
```

### 🤔 Why `map`?

| `for` loop | `map()` |
|------------|---------|
| Imperative | Declarative |
| Mutates data | Returns new array |
| Not JSX-friendly | Perfect for JSX |

**Preferred** because it follows **functional programming principles** and returns a new array of JSX elements.

---

## 🔑 8. The `key` Prop (Crucial Concept)

### ⚠️ The Warning

> "Each child in a list should have a unique `key` prop."

### 🤔 Why We Need Keys (Reconciliation)

React needs to **uniquely identify elements** to optimize the render cycle.

### 📊 Without Keys vs With Keys

#### ❌ Without Keys

If a new item is added to a list, React might **re-render the entire list**.

```jsx
// React doesn't know which item is new
<RestaurantCard name="Pizza Hut" />
<RestaurantCard name="Dominos" />
<RestaurantCard name="KFC" /> // New item - React re-renders all
```

#### ✅ With Keys

React knows **exactly which element is new** and only inserts that one.

```jsx
<RestaurantCard key="1" name="Pizza Hut" />
<RestaurantCard key="2" name="Dominos" />
<RestaurantCard key="3" name="KFC" /> // React only renders this
```

### 🎯 What to Use

**Always use a Unique ID** (e.g., `restaurant.id`) from the data:

```jsx
{restaurants.map((restaurant) => (
  <RestaurantCard key={restaurant.id} data={restaurant} />
))}
```

### ⚠️ Index as Key (Anti-pattern)

Using the array **index** (0, 1, 2) is possible but **NOT recommended**:

```jsx
// ⚠️ Not recommended
{restaurants.map((restaurant, index) => (
  <RestaurantCard key={index} data={restaurant} />
))}
```

### 🚫 Why Index is Bad

It can cause issues if the **order of items changes** (sorting, filtering, inserting):

| Action | Problem |
|--------|---------|
| **Sorting** | Keys change, React re-renders unnecessarily |
| **Filtering** | Keys shift, state gets mixed up |
| **Inserting** | All subsequent keys change |

### 📋 The Rule

| Approach | Status |
|----------|--------|
| **No key** | ❌ Unacceptable |
| **Index key** | ⚠️ Last resort |
| **Unique ID key** | ✅ Best practice |

---

**📌 Key Takeaway**: Props make components reusable, Config-Driven UI makes apps flexible, and proper `key` usage makes React fast and efficient!