# Vue.js for React Developers - Complete Guide (Zero Vue Knowledge Required)

**Documented:** November 19, 2025 | **Prerequisites:** You know React.js well, Vue.js not at all

This guide assumes you're a competent React developer who has **NEVER worked with Vue.js**. We'll build your Vue.js knowledge entirely from your existing React knowledge.

---

## Table of Contents

1. [The Big Picture: React vs Vue](#the-big-picture-react-vs-vue)
2. [Your First Vue Component](#your-first-vue-component)
3. [Component Structure: SFC (Single File Components)](#component-structure-sfc-single-file-components)
4. [State Management: ref() vs useState](#state-management-ref-vs-usestate)
5. [Props: Exactly Like React (Almost)](#props-exactly-like-react-almost)
6. [Events: Different Syntax, Same Concept](#events-different-syntax-same-concept)
7. [Conditional Rendering: v-if vs {condition && ...}](#conditional-rendering-v-if-vs-condition--)
8. [List Rendering: v-for vs .map()](#list-rendering-v-for-vs-map)
9. [Side Effects: watch() vs useEffect](#side-effects-watch-vs-useeffect)
10. [Computed Values: computed() vs useMemo](#computed-values-computed-vs-usememo)
11. [Refs: ref() template refs vs useRef](#refs-ref-template-refs-vs-useref)
12. [Forms and Two-Way Binding: v-model](#forms-and-two-way-binding-v-model)
13. [Component Communication](#component-communication)
14. [Lifecycle: Vue's equivalent to useEffect](#lifecycle-vues-equivalent-to-useeffect)
15. [Custom Hooks vs Composables](#custom-hooks-vs-composables)
16. [Context vs Provide/Inject](#context-vs-provideinject)
17. [Routing: React Router vs Vue Router](#routing-react-router-vs-vue-router)
18. [State Management: Redux/Zustand vs Pinia](#state-management-reduxzustand-vs-pinia)
19. [Common Pitfalls for React Developers](#common-pitfalls-for-react-developers)
20. [Cheat Sheet](#cheat-sheet)

---

## The Big Picture: React vs Vue

### Philosophical Differences

**React Philosophy:**
- "JavaScript-first" - Everything is JavaScript (JSX)
- Explicit state updates (`setState`, `setCount`)
- Unidirectional data flow
- More opinionated about immutability
- Larger ecosystem, more choices

**Vue Philosophy:**
- "Template-first" - HTML-like templates (but JSX is also supported)
- Reactive state (automatic updates)
- Unidirectional data flow (same as React)
- More "batteries included" (official router, state management)
- Gentler learning curve

### Both Are Component-Based

✅ Both use components as building blocks
✅ Both have virtual DOM
✅ Both are reactive
✅ Both support TypeScript
✅ Both have excellent developer tools

### Key Technical Difference

**React:** You manually trigger re-renders by updating state

```jsx
const [count, setCount] = useState(0)
setCount(count + 1) // Manually trigger re-render
```

**Vue:** Reactivity is automatic - just mutate the value

```javascript
const count = ref(0)
count.value++ // Automatically triggers re-render
```

---

## Your First Vue Component

### React Component You Know

```jsx
// Counter.jsx
import { useState } from 'react'

function Counter() {
  const [count, setCount] = useState(0)

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  )
}

export default Counter
```

### Vue Equivalent (Composition API with `<script setup>`)

```vue
<!-- Counter.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="count++">
      Increment
    </button>
  </div>
</template>
```

### Let's Break This Down

#### 1. File Extension
- React: `.jsx` or `.js`
- Vue: `.vue` (Single File Component)

#### 2. Import Statement
- React: `import { useState } from 'react'`
- Vue: `import { ref } from 'vue'`

#### 3. State Declaration
- React: `const [count, setCount] = useState(0)`
- Vue: `const count = ref(0)`

🧠 **Mental Model:**
- React: State is a pair `[value, setter]`
- Vue: State is a reactive object with `.value` property

#### 4. Template Syntax
- React: JSX - `{count}` for interpolation
- Vue: Templates - `{{ count }}` for interpolation

#### 5. Event Handling
- React: `onClick={() => setCount(count + 1)}`
- Vue: `@click="count++"`

🎯 **Remember This:**
- React: `onClick={handler}`
- Vue: `@click="handler"` (@ is shorthand for `v-on:`)

---

## Component Structure: SFC (Single File Components)

Vue uses **Single File Components (SFCs)** - everything in one `.vue` file.

### Anatomy of a .vue File

```vue
<!-- MyComponent.vue -->

<!-- 1. SCRIPT: JavaScript/TypeScript logic -->
<script setup>
// This is like the function body of your React component
import { ref } from 'vue'

const message = ref('Hello Vue!')
const handleClick = () => {
  console.log('Clicked!')
}
</script>

<!-- 2. TEMPLATE: HTML markup -->
<template>
  <!-- This is like your JSX return statement -->
  <div>
    <p>{{ message }}</p>
    <button @click="handleClick">Click me</button>
  </div>
</template>

<!-- 3. STYLE: CSS (optional) -->
<style scoped>
/* scoped means CSS only applies to this component */
p {
  color: blue;
}
</style>
```

### React Equivalent

```jsx
// MyComponent.jsx
import { useState } from 'react'
import './MyComponent.css' // Separate CSS file

function MyComponent() {
  const [message] = useState('Hello React!')

  const handleClick = () => {
    console.log('Clicked!')
  }

  return (
    <div>
      <p>{message}</p>
      <button onClick={handleClick}>Click me</button>
    </div>
  )
}

export default MyComponent
```

🧠 **Mental Model:**
- `<script setup>` = Your React function component body
- `<template>` = Your JSX return statement
- `<style scoped>` = CSS Modules or styled-components

### What is `<script setup>`?

`<script setup>` is Vue 3's **Composition API** syntax - it's the most similar to React Hooks.

**Without `<script setup>` (old Options API):**
```vue
<script>
export default {
  data() {
    return { count: 0 }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>
```

**With `<script setup>` (Composition API - use this!):**
```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const increment = () => {
  count.value++
}
</script>
```

✅ **Always use `<script setup>`** - it's most similar to React's functional components with hooks.

---

## State Management: ref() vs useState

### React useState

```jsx
const [count, setCount] = useState(0)
const [user, setUser] = useState({ name: 'John', age: 30 })

// Update state
setCount(count + 1)
setUser({ ...user, age: 31 }) // Must use spread to maintain immutability
```

### Vue ref()

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const user = ref({ name: 'John', age: 30 })

// Update state
count.value++
user.value.age = 31 // Direct mutation is OK!
</script>
```

### Critical Differences

#### 1. The `.value` Property

In `<script setup>`, you MUST use `.value`:

```javascript
const count = ref(0)

// ❌ WRONG
count++

// ✅ CORRECT
count.value++

// Reading
console.log(count.value) // 0
```

In `<template>`, Vue **automatically unwraps** refs (no `.value` needed):

```vue
<template>
  <!-- ✅ CORRECT - no .value needed in template -->
  <p>{{ count }}</p>
  <button @click="count++">Increment</button>
</template>
```

🎯 **Remember This:**
- **In `<script>`:** Always use `.value`
- **In `<template>`:** Never use `.value` (automatic unwrapping)

#### 2. Mutability

**React:** State is immutable - always create new objects

```jsx
// React way
setUser({ ...user, age: 31 })
setItems([...items, newItem])
```

**Vue:** Direct mutation is fine (and encouraged)

```javascript
// Vue way
user.value.age = 31
items.value.push(newItem)
```

### When to Use `reactive()` Instead

Vue also has `reactive()` for objects:

```javascript
import { reactive } from 'vue'

const user = reactive({ name: 'John', age: 30 })

// No .value needed!
user.age = 31
console.log(user.name) // 'John'
```

🧠 **Mental Model:**
- `ref()` - Like `useState`, works with any value, needs `.value`
- `reactive()` - Like `useState` but only for objects, no `.value`

**Recommendation:** Stick with `ref()` for consistency - it's simpler.

---

## Props: Exactly Like React (Almost)

### React Props

```jsx
// Parent.jsx
function Parent() {
  return <Child name="John" age={30} onUpdate={(val) => console.log(val)} />
}

// Child.jsx
function Child({ name, age, onUpdate }) {
  return (
    <div>
      <p>{name} is {age} years old</p>
      <button onClick={() => onUpdate('clicked')}>Update</button>
    </div>
  )
}
```

### Vue Props

```vue
<!-- Parent.vue -->
<script setup>
const handleUpdate = (val) => {
  console.log(val)
}
</script>

<template>
  <Child name="John" :age="30" @update="handleUpdate" />
</template>

<!-- Child.vue -->
<script setup>
// Define props (like PropTypes)
const props = defineProps({
  name: String,
  age: Number
})

// Define events (like callbacks)
const emit = defineEmits(['update'])
</script>

<template>
  <div>
    <p>{{ props.name }} is {{ props.age }} years old</p>
    <button @click="emit('update', 'clicked')">Update</button>
  </div>
</template>
```

### Key Differences

#### 1. Dynamic Props Need `:`

**Vue:**
```vue
<!-- Static prop (string) -->
<Child name="John" />

<!-- Dynamic prop (JavaScript expression) - needs : -->
<Child :age="30" />
<Child :items="myArray" />
<Child :is-active="true" />
```

**React:**
```jsx
{/* Everything in {} is dynamic */}
<Child name="John" age={30} items={myArray} isActive={true} />
```

🎯 **Remember:** In Vue, `:` makes a prop dynamic (JavaScript expression)

#### 2. Events vs Callbacks

**React:** Pass functions as props

```jsx
<Child onClick={handleClick} onUpdate={handleUpdate} />
```

**Vue:** Use `emit` for child-to-parent communication

```vue
<!-- Parent -->
<Child @click="handleClick" @update="handleUpdate" />

<!-- Child -->
<script setup>
const emit = defineEmits(['click', 'update'])

const doSomething = () => {
  emit('click', someData)
}
</script>
```

#### 3. Prop Validation

**React (with PropTypes):**
```jsx
import PropTypes from 'prop-types'

Child.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number
}
```

**Vue:**
```vue
<script setup>
const props = defineProps({
  name: {
    type: String,
    required: true
  },
  age: {
    type: Number,
    default: 0
  }
})
</script>
```

---

## Events: Different Syntax, Same Concept

### React Event Handling

```jsx
function MyComponent() {
  const handleClick = (e) => {
    console.log('Clicked!', e)
  }

  const handleInput = (e) => {
    console.log(e.target.value)
  }

  return (
    <>
      <button onClick={handleClick}>Click</button>
      <input onChange={handleInput} />
      <button onClick={() => console.log('Inline')}>Inline</button>
    </>
  )
}
```

### Vue Event Handling

```vue
<script setup>
const handleClick = (e) => {
  console.log('Clicked!', e)
}

const handleInput = (e) => {
  console.log(e.target.value)
}
</script>

<template>
  <button @click="handleClick">Click</button>
  <input @input="handleInput" />
  <button @click="console.log('Inline')">Inline</button>
</template>
```

### Event Syntax Comparison

| React | Vue | Event |
|-------|-----|-------|
| `onClick` | `@click` | Click event |
| `onChange` | `@input` or `@change` | Input change |
| `onSubmit` | `@submit` | Form submit |
| `onMouseEnter` | `@mouseenter` | Mouse enter |
| `onKeyDown` | `@keydown` | Key down |

🎯 **Pattern:** React uses `onEventName`, Vue uses `@eventname` (lowercase)

### Event Modifiers (Vue Superpower!)

Vue has built-in event modifiers - super convenient:

```vue
<template>
  <!-- Prevent default -->
  <form @submit.prevent="handleSubmit">

  <!-- Stop propagation -->
  <button @click.stop="handleClick">

  <!-- Only trigger once -->
  <button @click.once="handleClick">

  <!-- Chain modifiers -->
  <form @submit.prevent.stop="handleSubmit">

  <!-- Key modifiers -->
  <input @keyup.enter="handleEnter" />
  <input @keyup.esc="handleEsc" />
</template>
```

**React equivalent:**
```jsx
<form onSubmit={(e) => { e.preventDefault(); handleSubmit() }}>
<button onClick={(e) => { e.stopPropagation(); handleClick() }}>
<input onKeyUp={(e) => { if (e.key === 'Enter') handleEnter() }} />
```

✅ Vue modifiers save a lot of boilerplate!

---

## Conditional Rendering: v-if vs {condition && ...}

### React Conditional Rendering

```jsx
function MyComponent({ isLoggedIn, user, items }) {
  return (
    <div>
      {/* Conditional rendering */}
      {isLoggedIn && <p>Welcome back!</p>}

      {/* If-else */}
      {user ? (
        <p>Hello, {user.name}</p>
      ) : (
        <p>Please log in</p>
      )}

      {/* Multiple conditions */}
      {items.length === 0 ? (
        <p>No items</p>
      ) : items.length < 5 ? (
        <p>Few items</p>
      ) : (
        <p>Many items</p>
      )}
    </div>
  )
}
```

### Vue Conditional Rendering

```vue
<script setup>
import { ref } from 'vue'

const isLoggedIn = ref(true)
const user = ref({ name: 'John' })
const items = ref([])
</script>

<template>
  <div>
    <!-- v-if for conditional rendering -->
    <p v-if="isLoggedIn">Welcome back!</p>

    <!-- v-if / v-else -->
    <p v-if="user">Hello, {{ user.name }}</p>
    <p v-else>Please log in</p>

    <!-- v-if / v-else-if / v-else -->
    <p v-if="items.length === 0">No items</p>
    <p v-else-if="items.length < 5">Few items</p>
    <p v-else>Many items</p>
  </div>
</template>
```

### v-if vs v-show

Vue has two ways to conditionally display elements:

**`v-if`** - Conditionally renders element (like React)
```vue
<p v-if="isVisible">This is added/removed from DOM</p>
```

**`v-show`** - Toggles CSS `display` property
```vue
<p v-show="isVisible">This stays in DOM, just hidden</p>
```

🧠 **Mental Model:**
- `v-if` = React's conditional rendering (removed from DOM)
- `v-show` = React's `style={{ display: isVisible ? 'block' : 'none' }}`

**When to use:**
- `v-if` - Infrequent toggles, expensive render
- `v-show` - Frequent toggles, cheap render

---

## List Rendering: v-for vs .map()

### React List Rendering

```jsx
function MyComponent() {
  const items = ['Apple', 'Banana', 'Orange']
  const users = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' }
  ]

  return (
    <div>
      {/* Simple array */}
      <ul>
        {items.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>

      {/* Array of objects */}
      <ul>
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  )
}
```

### Vue List Rendering

```vue
<script setup>
import { ref } from 'vue'

const items = ref(['Apple', 'Banana', 'Orange'])
const users = ref([
  { id: 1, name: 'John' },
  { id: 2, name: 'Jane' }
])
</script>

<template>
  <div>
    <!-- Simple array -->
    <ul>
      <li v-for="(item, index) in items" :key="index">
        {{ item }}
      </li>
    </ul>

    <!-- Array of objects -->
    <ul>
      <li v-for="user in users" :key="user.id">
        {{ user.name }}
      </li>
    </ul>
  </div>
</template>
```

### Key Differences

#### 1. Syntax

**React:**
```jsx
{items.map(item => <li key={item.id}>{item.name}</li>)}
```

**Vue:**
```vue
<li v-for="item in items" :key="item.id">{{ item.name }}</li>
```

#### 2. The `:key` Attribute

Both React and Vue require keys for list items:

**React:** `key={item.id}`
**Vue:** `:key="item.id"` (`:` makes it dynamic)

#### 3. Index Access

**React:**
```jsx
{items.map((item, index) => ...)}
```

**Vue:**
```vue
<li v-for="(item, index) in items" :key="index">
```

### v-for with Objects

Vue can iterate over object properties:

```vue
<script setup>
const user = ref({
  name: 'John',
  age: 30,
  city: 'NYC'
})
</script>

<template>
  <ul>
    <li v-for="(value, key) in user" :key="key">
      {{ key }}: {{ value }}
    </li>
  </ul>
  <!-- Outputs:
    name: John
    age: 30
    city: NYC
  -->
</template>
```

**React equivalent:**
```jsx
{Object.entries(user).map(([key, value]) => (
  <li key={key}>{key}: {value}</li>
))}
```

---

## Side Effects: watch() vs useEffect

### React useEffect

```jsx
import { useState, useEffect } from 'react'

function MyComponent() {
  const [count, setCount] = useState(0)
  const [user, setUser] = useState(null)

  // Run once on mount
  useEffect(() => {
    console.log('Component mounted')
    return () => console.log('Cleanup')
  }, [])

  // Run when count changes
  useEffect(() => {
    console.log('Count changed:', count)
  }, [count])

  // Run when count or user changes
  useEffect(() => {
    console.log('Count or user changed')
  }, [count, user])

  return <div>Count: {count}</div>
}
```

### Vue watch() and watchEffect()

```vue
<script setup>
import { ref, watch, watchEffect, onMounted, onUnmounted } from 'vue'

const count = ref(0)
const user = ref(null)

// Run once on mount
onMounted(() => {
  console.log('Component mounted')
})

onUnmounted(() => {
  console.log('Cleanup')
})

// Watch specific value
watch(count, (newValue, oldValue) => {
  console.log('Count changed:', newValue, oldValue)
})

// Watch multiple values
watch([count, user], ([newCount, newUser], [oldCount, oldUser]) => {
  console.log('Count or user changed')
})

// Auto-track dependencies (like useEffect with no deps array)
watchEffect(() => {
  console.log('This runs when count or user changes:', count.value, user.value)
})
</script>

<template>
  <div>Count: {{ count }}</div>
</template>
```

### Key Differences

#### 1. Lifecycle Hooks

**React:**
```jsx
useEffect(() => {
  // Mount logic
  return () => {
    // Unmount logic
  }
}, [])
```

**Vue:**
```javascript
onMounted(() => {
  // Mount logic
})

onUnmounted(() => {
  // Unmount logic
})
```

#### 2. Watching Specific Values

**React:**
```jsx
useEffect(() => {
  // Runs when count changes
}, [count])
```

**Vue:**
```javascript
watch(count, (newValue, oldValue) => {
  // Runs when count changes
  // You get both new and old values!
})
```

#### 3. Auto-Tracking Dependencies

**React:**
```jsx
useEffect(() => {
  console.log(count, user) // Must list in deps array
}, [count, user])
```

**Vue:**
```javascript
watchEffect(() => {
  console.log(count.value, user.value) // Auto-tracked!
})
```

✅ Vue's `watchEffect` automatically tracks reactive dependencies - no dependency array needed!

### Complete Lifecycle Comparison

| React | Vue | When |
|-------|-----|------|
| `useEffect(() => {}, [])` | `onMounted()` | Component mounted |
| `useEffect(() => { return cleanup }, [])` | `onUnmounted()` | Before unmount |
| `useEffect(() => {}, [dep])` | `watch(dep, callback)` | When dep changes |
| `useEffect(() => {})` | `watchEffect(callback)` | Auto-track deps |

---

## Computed Values: computed() vs useMemo

### React useMemo

```jsx
import { useState, useMemo } from 'react'

function MyComponent() {
  const [items, setItems] = useState([1, 2, 3, 4, 5])
  const [filter, setFilter] = useState('even')

  const filteredItems = useMemo(() => {
    console.log('Computing filtered items...')
    return filter === 'even'
      ? items.filter(i => i % 2 === 0)
      : items.filter(i => i % 2 !== 0)
  }, [items, filter])

  const total = useMemo(() => {
    return items.reduce((sum, item) => sum + item, 0)
  }, [items])

  return (
    <div>
      <p>Filtered: {filteredItems.join(', ')}</p>
      <p>Total: {total}</p>
    </div>
  )
}
```

### Vue computed()

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([1, 2, 3, 4, 5])
const filter = ref('even')

const filteredItems = computed(() => {
  console.log('Computing filtered items...')
  return filter.value === 'even'
    ? items.value.filter(i => i % 2 === 0)
    : items.value.filter(i => i % 2 !== 0)
})

const total = computed(() => {
  return items.value.reduce((sum, item) => sum + item, 0)
})
</script>

<template>
  <div>
    <p>Filtered: {{ filteredItems.join(', ') }}</p>
    <p>Total: {{ total }}</p>
  </div>
</template>
```

### Key Differences

#### 1. No Dependency Array

**React:** Must specify dependencies
```jsx
const value = useMemo(() => expensive(a, b), [a, b])
```

**Vue:** Auto-tracks dependencies
```javascript
const value = computed(() => expensive(a.value, b.value))
// Automatically re-computes when a or b changes
```

#### 2. Access Pattern

**React:**
```jsx
const fullName = useMemo(() => `${firstName} ${lastName}`, [firstName, lastName])
console.log(fullName) // Direct access
```

**Vue:**
```javascript
const fullName = computed(() => `${firstName.value} ${lastName.value}`)
console.log(fullName.value) // Need .value in script
```

```vue
<template>
  {{ fullName }} <!-- No .value in template -->
</template>
```

### When to Use Computed

✅ **Use computed when:**
- Deriving values from reactive state
- Need caching/memoization
- Value is used in template

❌ **Don't use computed for:**
- Side effects (use `watch` instead)
- Async operations (use `watch` or methods)

---

## Refs: ref() Template Refs vs useRef

This is confusing because Vue's `ref()` serves TWO purposes!

### 1. Reactive State (covered earlier)

```javascript
const count = ref(0) // Reactive state
```

### 2. Template Refs (like React's useRef)

**React useRef:**
```jsx
import { useRef, useEffect } from 'react'

function MyComponent() {
  const inputRef = useRef(null)

  useEffect(() => {
    inputRef.current.focus()
  }, [])

  const handleClick = () => {
    console.log(inputRef.current.value)
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>Log Value</button>
    </>
  )
}
```

**Vue Template Ref:**
```vue
<script setup>
import { ref, onMounted } from 'vue'

const inputRef = ref(null)

onMounted(() => {
  inputRef.value.focus()
})

const handleClick = () => {
  console.log(inputRef.value.value)
}
</script>

<template>
  <input ref="inputRef" />
  <button @click="handleClick">Log Value</button>
</template>
```

### How Template Refs Work

1. Create a ref: `const inputRef = ref(null)`
2. Bind to element: `<input ref="inputRef" />`
3. Access DOM element: `inputRef.value` (after mount)

⚠️ **Confusing:** Same `ref()` function, two different uses!
- `ref(0)` - Reactive state
- `ref(null)` then `<el ref="...">` - DOM reference

---

## Forms and Two-Way Binding: v-model

Vue has built-in two-way binding - super convenient for forms!

### React Form Handling (Controlled Components)

```jsx
import { useState } from 'react'

function MyForm() {
  const [name, setName] = useState('')
  const [email, setEmail] = useState('')
  const [agreed, setAgreed] = useState(false)
  const [country, setCountry] = useState('usa')

  const handleSubmit = (e) => {
    e.preventDefault()
    console.log({ name, email, agreed, country })
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        type="checkbox"
        checked={agreed}
        onChange={(e) => setAgreed(e.target.checked)}
      />
      <select
        value={country}
        onChange={(e) => setCountry(e.target.value)}
      >
        <option value="usa">USA</option>
        <option value="uk">UK</option>
      </select>
      <button type="submit">Submit</button>
    </form>
  )
}
```

### Vue Form Handling (v-model)

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const agreed = ref(false)
const country = ref('usa')

const handleSubmit = () => {
  console.log({
    name: name.value,
    email: email.value,
    agreed: agreed.value,
    country: country.value
  })
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <input v-model="name" />
    <input v-model="email" />
    <input type="checkbox" v-model="agreed" />
    <select v-model="country">
      <option value="usa">USA</option>
      <option value="uk">UK</option>
    </select>
    <button type="submit">Submit</button>
  </form>
</template>
```

### v-model Breakdown

**React (manual two-way binding):**
```jsx
<input
  value={name}
  onChange={(e) => setName(e.target.value)}
/>
```

**Vue (automatic two-way binding):**
```vue
<input v-model="name" />
```

🎯 **That's it!** `v-model` handles both `value` and `@input` for you.

### v-model Modifiers

Vue has convenient modifiers:

```vue
<template>
  <!-- Trim whitespace -->
  <input v-model.trim="name" />

  <!-- Convert to number -->
  <input v-model.number="age" />

  <!-- Update on change instead of input -->
  <input v-model.lazy="description" />
</template>
```

**React equivalent:**
```jsx
<input
  value={name}
  onChange={(e) => setName(e.target.value.trim())}
/>
<input
  value={age}
  onChange={(e) => setAge(Number(e.target.value))}
/>
<input
  value={description}
  onBlur={(e) => setDescription(e.target.value)}
/>
```

---

## Component Communication

### Parent → Child (Props)

Same in both React and Vue - covered in [Props section](#props-exactly-like-react-almost).

### Child → Parent

**React:** Pass callback functions

```jsx
// Parent
function Parent() {
  const handleUpdate = (data) => {
    console.log(data)
  }

  return <Child onUpdate={handleUpdate} />
}

// Child
function Child({ onUpdate }) {
  return <button onClick={() => onUpdate('data')}>Click</button>
}
```

**Vue:** Use emit

```vue
<!-- Parent.vue -->
<script setup>
const handleUpdate = (data) => {
  console.log(data)
}
</script>

<template>
  <Child @update="handleUpdate" />
</template>

<!-- Child.vue -->
<script setup>
const emit = defineEmits(['update'])

const doSomething = () => {
  emit('update', 'data')
}
</script>

<template>
  <button @click="doSomething">Click</button>
</template>
```

---

## Lifecycle: Vue's Equivalent to useEffect

Comprehensive lifecycle comparison:

| React Hook | Vue Composition API | Description |
|------------|-------------------|-------------|
| `useEffect(() => {}, [])` (mount) | `onMounted(() => {})` | After component is mounted |
| `useEffect(() => { return cleanup })` | `onUnmounted(() => {})` | Before component unmounts |
| `useEffect(() => {})` (every render) | `onUpdated(() => {})` | After component updates |
| `useEffect(() => {}, [dep])` | `watch(dep, () => {})` | When dependency changes |
| N/A | `onBeforeMount(() => {})` | Before component mounts |
| N/A | `onBeforeUnmount(() => {})` | Before component unmounts |
| N/A | `onBeforeUpdate(() => {})` | Before component updates |

**Complete example:**

```vue
<script setup>
import {
  ref,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted
} from 'vue'

const count = ref(0)

onBeforeMount(() => {
  console.log('1. Before mount - DOM not available yet')
})

onMounted(() => {
  console.log('2. Mounted - DOM is available, make API calls here')
  // Like useEffect(() => {}, [])
})

onBeforeUpdate(() => {
  console.log('3. Before update - DOM hasn't updated yet')
})

onUpdated(() => {
  console.log('4. Updated - DOM has updated')
})

onBeforeUnmount(() => {
  console.log('5. Before unmount - cleanup starts')
})

onUnmounted(() => {
  console.log('6. Unmounted - component removed')
  // Like useEffect cleanup
})
</script>

<template>
  <div>{{ count }}</div>
</template>
```

---

## Custom Hooks vs Composables

The concepts are identical - just different names!

### React Custom Hook

```jsx
// useCounter.js
import { useState } from 'react'

export function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue)

  const increment = () => setCount(c => c + 1)
  const decrement = () => setCount(c => c - 1)
  const reset = () => setCount(initialValue)

  return { count, increment, decrement, reset }
}

// Usage in component
import { useCounter } from './useCounter'

function MyComponent() {
  const { count, increment, decrement, reset } = useCounter(10)

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  )
}
```

### Vue Composable

```javascript
// useCounter.js
import { ref } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)

  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = initialValue

  return { count, increment, decrement, reset }
}
```

```vue
<!-- Usage in component -->
<script setup>
import { useCounter } from './useCounter'

const { count, increment, decrement, reset } = useCounter(10)
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

✅ **Identical pattern!** If you can write React hooks, you can write Vue composables.

🎯 **Naming convention:**
- React: `useSomething`
- Vue: `useSomething` (same!)

---

## Context vs Provide/Inject

### React Context

```jsx
// UserContext.jsx
import { createContext, useContext, useState } from 'react'

const UserContext = createContext()

export function UserProvider({ children }) {
  const [user, setUser] = useState({ name: 'John' })

  return (
    <UserContext.Provider value={{ user, setUser }}>
      {children}
    </UserContext.Provider>
  )
}

export function useUser() {
  return useContext(UserContext)
}

// App.jsx
function App() {
  return (
    <UserProvider>
      <DeepChild />
    </UserProvider>
  )
}

// DeepChild.jsx
function DeepChild() {
  const { user, setUser } = useUser()
  return <p>{user.name}</p>
}
```

### Vue Provide/Inject

```vue
<!-- App.vue (Provider) -->
<script setup>
import { ref, provide } from 'vue'

const user = ref({ name: 'John' })
const updateUser = (newUser) => {
  user.value = newUser
}

// Provide to all descendants
provide('user', user)
provide('updateUser', updateUser)
</script>

<template>
  <DeepChild />
</template>

<!-- DeepChild.vue (Consumer) -->
<script setup>
import { inject } from 'vue'

const user = inject('user')
const updateUser = inject('updateUser')
</script>

<template>
  <p>{{ user.name }}</p>
</template>
```

### Key Differences

**React:**
1. Create context
2. Wrap with Provider
3. Use useContext hook

**Vue:**
1. `provide` in ancestor
2. `inject` in descendant
3. No wrapper component needed

---

## Routing: React Router vs Vue Router

### React Router v6

```jsx
// App.jsx
import { BrowserRouter, Routes, Route, Link, useParams, useNavigate } from 'react-router-dom'

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/users/123">User 123</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<User />} />
      </Routes>
    </BrowserRouter>
  )
}

function User() {
  const { id } = useParams()
  const navigate = useNavigate()

  return (
    <div>
      <p>User ID: {id}</p>
      <button onClick={() => navigate('/') }>Go Home</button>
    </div>
  )
}
```

### Vue Router

```javascript
// router.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About },
  { path: '/users/:id', component: User, props: true }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

```vue
<!-- App.vue -->
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()
</script>

<template>
  <nav>
    <RouterLink to="/">Home</RouterLink>
    <RouterLink to="/about">About</RouterLink>
    <RouterLink to="/users/123">User 123</RouterLink>
  </nav>

  <RouterView />
</template>

<!-- User.vue -->
<script setup>
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const userId = route.params.id

const goHome = () => {
  router.push('/')
}
</script>

<template>
  <div>
    <p>User ID: {{ userId }}</p>
    <button @click="goHome">Go Home</button>
  </div>
</template>
```

### Comparison

| React Router | Vue Router | Purpose |
|-------------|-----------|---------|
| `<BrowserRouter>` | `createRouter({ history: createWebHistory() })` | Router setup |
| `<Routes>` + `<Route>` | `routes` array | Route definitions |
| `<Link to="/">` | `<RouterLink to="/">` | Navigation link |
| `<Outlet />` | `<RouterView />` | Render matched route |
| `useParams()` | `useRoute().params` | Get route params |
| `useNavigate()` | `useRouter().push()` | Programmatic navigation |
| `useLocation()` | `useRoute()` | Current route info |

---

## State Management: Redux/Zustand vs Pinia

### Zustand (React)

```jsx
// store.js
import create from 'zustand'

export const useStore = create((set) => ({
  count: 0,
  user: null,
  increment: () => set((state) => ({ count: state.count + 1 })),
  setUser: (user) => set({ user })
}))

// Component.jsx
function MyComponent() {
  const count = useStore((state) => state.count)
  const increment = useStore((state) => state.increment)

  return <button onClick={increment}>{count}</button>
}
```

### Pinia (Vue)

```javascript
// stores/counter.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const user = ref(null)

  function increment() {
    count.value++
  }

  function setUser(newUser) {
    user.value = newUser
  }

  return { count, user, increment, setUser }
})
```

```vue
<!-- Component.vue -->
<script setup>
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()
</script>

<template>
  <button @click="store.increment">{{ store.count }}</button>
</template>
```

### Comparison

**Similarities:**
- ✅ Similar API and patterns
- ✅ No boilerplate like Redux
- ✅ TypeScript support
- ✅ DevTools integration

**Differences:**
- Zustand uses selectors: `useStore(state => state.count)`
- Pinia directly accesses: `store.count`
- Pinia has better Vue DevTools integration

---

## Common Pitfalls for React Developers

### Pitfall 1: Forgetting `.value`

❌ **Wrong:**
```javascript
const count = ref(0)
console.log(count) // { value: 0 } - the ref object!
count++ // Wrong!
```

✅ **Correct:**
```javascript
const count = ref(0)
console.log(count.value) // 0
count.value++
```

### Pitfall 2: Using `.value` in Templates

❌ **Wrong:**
```vue
<template>
  <p>{{ count.value }}</p>
</template>
```

✅ **Correct:**
```vue
<template>
  <p>{{ count }}</p>
</template>
```

### Pitfall 3: Using Curly Braces for Props

❌ **Wrong:**
```vue
<Child :name={user.name} />
```

✅ **Correct:**
```vue
<Child :name="user.name" />
```

### Pitfall 4: Treating Props as Reactive

❌ **Wrong:**
```vue
<script setup>
const props = defineProps(['count'])

// Props are readonly!
props.count++ // ERROR!
</script>
```

✅ **Correct:**
```vue
<script setup>
const props = defineProps(['count'])
const localCount = ref(props.count)

localCount.value++ // OK
</script>
```

### Pitfall 5: Using Array Index as Key

This is bad in both React AND Vue:

❌ **Wrong:**
```vue
<li v-for="(item, index) in items" :key="index">
```

✅ **Correct:**
```vue
<li v-for="item in items" :key="item.id">
```

---

## Cheat Sheet

### Quick Reference

```vue
<script setup>
import { ref, reactive, computed, watch, onMounted } from 'vue'

// State
const count = ref(0)                    // Like useState
const user = reactive({ name: 'John' }) // Like useState for objects

// Computed
const doubled = computed(() => count.value * 2) // Like useMemo

// Watch
watch(count, (newVal) => {              // Like useEffect with deps
  console.log('Count changed:', newVal)
})

// Lifecycle
onMounted(() => {                       // Like useEffect(() => {}, [])
  console.log('Mounted')
})

// Methods
const increment = () => {
  count.value++
}
</script>

<template>
  <!-- Interpolation -->
  <p>{{ count }}</p>

  <!-- Bind attribute -->
  <img :src="imageUrl" :alt="imageAlt" />

  <!-- Event handling -->
  <button @click="increment">Click</button>
  <button @click="count++">Inline</button>

  <!-- Conditional -->
  <p v-if="count > 10">Greater than 10</p>
  <p v-else>10 or less</p>

  <!-- List -->
  <li v-for="item in items" :key="item.id">{{ item.name }}</li>

  <!-- Two-way binding -->
  <input v-model="message" />

  <!-- Class binding -->
  <div :class="{ active: isActive, 'text-bold': isBold }"></div>
  <div :class="['base-class', { active: isActive }]"></div>

  <!-- Style binding -->
  <div :style="{ color: textColor, fontSize: fontSize + 'px' }"></div>
</template>
```

### Syntax Translation Table

| Concept | React | Vue |
|---------|-------|-----|
| Interpolation | `{value}` | `{{ value }}` |
| Prop binding | `prop={value}` | `:prop="value"` |
| Event | `onClick={handler}` | `@click="handler"` |
| Conditional | `{cond && <El/>}` | `<El v-if="cond" />` |
| List | `{arr.map(...)}` | `<El v-for="..." />` |
| Two-way binding | `value={x} onChange={...}` | `v-model="x"` |
| Ref | `ref.current` | `ref.value` (script) / `ref` (template) |

---

## Next Steps

1. **Practice!** → [EXERCISES.md](./EXERCISES.md) - Try Exercise #1
2. **Read actual code** → [CODE_TOURS.md](./CODE_TOURS.md) - Follow Tour #1
3. **Deep dive** → [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md) - Vue.js section
4. **Official docs** → https://vuejs.org/guide/introduction.html

---

**Document Status:**
- ✅ **Complete Vue.js guide for React developers**
- ✅ **Assumes ZERO Vue knowledge**
- ✅ **Side-by-side comparisons throughout**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
