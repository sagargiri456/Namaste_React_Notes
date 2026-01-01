# 📚 Episode 3 - JSX, Babel & React Components

---

## 🚀 1. NPM Scripts & Project Execution

### 📝 The Command Evolution

Moving away from `npx parcel index.html` to using **NPM Scripts**.

### ⚙️ package.json Scripts

Create custom scripts inside `package.json`:

```json
{
  "scripts": {
    "start": "parcel index.html",
    "build": "parcel build index.html"
  }
}
```

### 🏃 Execution

```bash
# Start development server
npm run start
# or simply
npm start

# Build for production
npm run build
```

### 🏆 Industry Standard

Using `npm start` is the **standard convention** for running projects in dev mode.

---

## ⚛️ 2. React Elements (Core React)

### 🔧 React.createElement

The **core API** to create elements:

```javascript
React.createElement(Tag, AttributesObject, Children)
```

### 💡 The Reality

> A React Element is just a **standard JavaScript Object** at the end of the day.

### 🎨 ReactDOM.createRoot & .render()

```javascript
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(element);
```

**What it does**:
1. Takes the JS Object (React Element)
2. Converts it to HTML
3. Pushes it to the DOM (replacing existing content)

### ⚠️ "Not Rendered" Pattern

A practice of putting default text in the HTML root div to detect rendering failures:

```html
<div id="root">Not Rendered</div>
```

---

## ✨ 3. JSX (JavaScript XML)

### 🚫 The Myth

> JSX is **NOT** HTML inside JavaScript

### ✅ The Definition

**JSX** is an **HTML-like** or **XML-like** syntax.

### 🎯 The Purpose

Created by Facebook developers to make code **readable** and **developer-friendly**.

Writing `React.createElement` is clumsy:

```javascript
// ❌ Without JSX (Clumsy)
React.createElement('h1', { className: 'title' }, 'Hello World');

// ✅ With JSX (Clean)
<h1 className="title">Hello World</h1>
```

### 🤔 Valid JS?

**No!** JSX is **not valid JavaScript**. JS Engines (browsers) cannot understand it natively.

### 🔄 Behind the Scenes

```
JSX → Babel → React.createElement → JS Objects → HTML
```

---

## 🔧 4. Babel & Transpilation

### 👨‍💼 The Manager

**Parcel** manages Babel automatically.

### 🔄 The Transpiler

**Babel** is the package responsible for converting JSX into code that browsers/React can understand.

```javascript
// Before Babel (JSX)
const element = <h1>Hello</h1>;

// After Babel (JavaScript)
const element = React.createElement('h1', null, 'Hello');
```

### 🕰️ Legacy Support

Babel also converts newer **ES6+ code** into older ES versions for older browsers.

### 🌳 Abstract Syntax Tree (AST)

Babel parses code into an **AST** to transform it.

---

## 📋 5. JSX Syntax Rules

### 🔤 Attributes

Use **camelCase** for attributes:

| HTML | JSX |
|------|-----|
| `tabindex` | `tabIndex` |
| `onclick` | `onClick` |
| `onchange` | `onChange` |

### 🎨 Class Attribute

Use `className` instead of `class`:

```jsx
// ❌ Wrong
<div class="container">

// ✅ Correct
<div className="container">
```

**Why?** `class` is a reserved keyword in JavaScript.

### 📦 Multi-line JSX

Must be wrapped in **parentheses** `()`:

```jsx
const element = (
  <div>
    <h1>Title</h1>
    <p>Description</p>
  </div>
);
```

This tells Babel where the JSX starts and ends.

---

## 🧩 6. React Components

### 🎯 Everything is a Component

Buttons, Headers, Cards, Modals, Forms... **Everything!**

### 📊 Two Types

| Type | Description | Status |
|------|-------------|--------|
| **Class-based Components** | Uses JS Classes | 🕰️ Old way |
| **Functional Components** | Uses JS Functions | ✅ Modern/Standard |

### 📝 Functional Component Definition

> A normal JavaScript function that returns some piece of JSX (or a React Element)

```javascript
// Arrow function (Industry standard)
const HeaderComponent = () => {
  return <h1>Hello World</h1>;
};

// Regular function (Also works)
function HeaderComponent() {
  return <h1>Hello World</h1>;
}
```

### 🔤 Naming Convention

Component names **MUST** start with a **Capital Letter**:

```javascript
// ✅ Correct
const HeaderComponent = () => { ... };

// ❌ Wrong
const headerComponent = () => { ... };
```

### 🎨 Return Syntax

```javascript
// Explicit return
const Component1 = () => {
  return <h1>Hello</h1>;
};

// Implicit return (no curly braces)
const Component2 = () => (
  <h1>Hello</h1>
);
```

---

## 🎬 7. Component Rendering

### 📦 Rendering Elements

```javascript
const heading = <h1>Hello</h1>;
root.render(heading); // Variables
```

### 🧩 Rendering Components

```javascript
const HeadingComponent = () => <h1>Hello</h1>;
root.render(<HeadingComponent />); // Component syntax
```

Babel understands the `< />` syntax as a component.

---

## 🏗️ 8. Component Composition

### 📖 Definition

**Putting one component inside another component** (Composing components).

```jsx
const Title = () => <h1>Title</h1>;

const Header = () => (
  <div>
    <Title />
    <nav>Navigation</nav>
  </div>
);
```

### 🔄 Interoperability

You can mix and match:

| Combination | Example |
|-------------|---------|
| **Component inside Component** | `<Header><Title /></Header>` |
| **React Element inside Component** | `const elem = <h1>Hi</h1>; <Header>{elem}</Header>` |
| **Component inside React Element** | `const elem = <div><Title /></div>` |

---

## 🦸 9. The Superpower of JSX `{}`

### ⚡ Curly Braces Power

You can write **any JavaScript expression** inside `{ }` within JSX.

### 📝 Examples

```jsx
const Component = () => {
  const number = 42;
  const name = "React";
  
  return (
    <div>
      {/* Variables */}
      <p>{number}</p>
      
      {/* Math */}
      <p>{100 + 200}</p>
      
      {/* Functions */}
      <p>{console.log("test")}</p>
      
      {/* Expressions */}
      <p>{name.toUpperCase()}</p>
    </div>
  );
};
```

### 🔒 Sanitization (Security)

> JSX automatically **sanitizes** data inside `{}`. This prevents **Cross-Site Scripting (XSS)** attacks.

If a malicious API sends a `<script>` tag, JSX **escapes** it:

```jsx
const maliciousData = "<script>alert('hacked')</script>";
<div>{maliciousData}</div> // Rendered as text, not executed
```

---

## 🎭 10. Three Ways to Call a Functional Component

Since a functional component is just a **JS function**, all three work inside JSX:

### 1️⃣ Standard JSX Syntax (Recommended)

```jsx
<Title />
```

### 2️⃣ With Closing Tag

```jsx
<Title></Title>
```

### 3️⃣ As a Function Call

```jsx
{Title()}
```

**Note**: The first two are preferred as they follow React conventions.

---

## 🛠️ 11. VS Code Extensions Recommended

Enhance your development experience with these extensions:

| Extension | Purpose |
|-----------|---------|
| **Prettier** | Code formatting |
| **Bracket Pair Colorizer** | Easier reading of nested brackets |
| **ESLint** | Linting errors |
| **Better Comments** | Highlighting comments |

---

**📌 Key Takeaway**: JSX is a powerful syntax that makes React code readable and maintainable. Combined with Babel's transpilation, it provides a seamless development experience!