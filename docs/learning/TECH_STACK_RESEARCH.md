# Technology Stack Research (November 2025)

**Research conducted:** November 19, 2025
**Purpose:** To understand the current state of all technologies used in Frappe LMS and identify any outdated patterns or practices.

---

## Critical Note for React Developers

🎯 **IMPORTANT:** This project uses **Vue.js**, not React! If you're coming from a React background, you'll be learning Vue.js 3, which is a different but similar framework. Vue.js has many familiar concepts (components, props, state, hooks-like Composition API), but with different syntax and conventions.

See the [React to Vue Migration Guide](#react-to-vue-comparison) section below for detailed comparisons.

---

## Technologies Used in This Project

### Frontend Stack

#### Vue.js - v3.4.23

**Current Status (Nov 2025):**
- Latest stable: v3.5.x - v3.6.x (v3.6.0-alpha.4 released Nov 14, 2025)
- Project uses: v3.4.23
- Status: ⚠️ **Slightly outdated** - About 2 minor versions behind, but still fully supported

**Important Updates Since Jan 2025:**
- Vue 3.5 improved performance and smoothed out migration paths from Vue 2
- Vue 3.6 is in alpha with new features being tested
- Composition API is now the recommended default over Options API
- 96% of surveyed developers have adopted Vue 3.x
- Vue 2 officially reached end-of-life on December 31, 2023

**What This Means for Learning:**
- The patterns in this project (v3.4.23) are **current and valid**
- All documentation you'll find for Vue 3.x applies to this project
- No breaking changes between 3.4 and 3.5/3.6 - just performance improvements
- Learning materials in this guide are accurate for the project version

**Official Resources:**
- Docs: https://vuejs.org/
- Releases: https://github.com/vuejs/core/releases
- Migration Guide (Vue 2 → 3): https://v3-migration.vuejs.org/
- What's Next for Vue in 2025: https://www.vuemastery.com/blog/whats-next-for-vue-in-2025/

---

#### Vite - v5.0.11

**Current Status (Nov 2025):**
- Latest stable: v7.2.x
- Project uses: v5.0.11
- Status: 🚨 **Major version behind** - Two major versions behind (v5 → v6 → v7)

**Important Updates Since Jan 2025:**
- **Vite 6.0** (released before Vite 7): Introduced performance improvements
- **Vite 7.0** (current):
  - Requires Node.js 20.19+, 22.12+ (Node.js 18 dropped after EOL April 2025)
  - ESM-only distribution
  - Full builds up to **5x faster**
  - Incremental builds over **100x faster**
  - New default browser target: 'baseline-widely-available'
  - Simplified installation with fewer dependencies
  - Zero configuration with automatic content detection

**What This Means for Learning:**
- The build configuration in this project uses **Vite 5 patterns**
- Core concepts remain the same across v5, v6, and v7
- Migration to v7 would be beneficial but not critical for learning
- The `vite.config.js` patterns you'll see are slightly older but still functional

**Official Resources:**
- Docs: https://vite.dev/
- Vite 7 Announcement: https://vite.dev/blog/announcing-vite7
- Migration Guide: https://vite.dev/guide/migration
- Changelog: https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md

---

#### TypeScript - v5.7.2

**Current Status (Nov 2025):**
- Latest stable: v5.9.x (released August 2025)
- Project uses: v5.7.2
- Status: ⚠️ **Slightly outdated** - About 2 minor versions behind

**Important Updates Since Jan 2025:**
- TypeScript 5.7 (released Nov 2024) brought:
  - Better type safety and improved management of uninitialized variables
  - Stricter enforcement of return types
  - Node.js 22 performance API support (2.5x speed-up in running `tsc --version`)
  - All TypedArrays (like Uint8Array) are now generic
- TypeScript 5.9 (released Aug 2025) added further improvements

**What This Means for Learning:**
- TypeScript 5.7.2 is **very current** and production-ready
- All modern TypeScript features are available
- Type patterns in this project are current best practices
- Upgrade to 5.9 would be minor and non-breaking

**Official Resources:**
- Docs: https://www.typescriptlang.org/
- TypeScript 5.7 Announcement: https://devblogs.microsoft.com/typescript/announcing-typescript-5-7/
- TypeScript 5.9 Announcement: https://devblogs.microsoft.com/typescript/announcing-typescript-5-9/
- Releases: https://github.com/microsoft/typescript/releases

---

#### Tailwind CSS - v3.4.15

**Current Status (Nov 2025):**
- Latest stable: v4.1.x
- Project uses: v3.4.15
- Status: 🚨 **Major version behind** - Still on v3, while v4.1 is current

**Important Updates Since Jan 2025:**
- **Tailwind CSS v4.0** (released Jan 22, 2025):
  - New high-performance engine (5x faster full builds, 100x faster incremental)
  - Simplified installation with fewer dependencies
  - Zero configuration with automatic content detection
  - Native CSS architecture
- **Tailwind CSS v4.1** (current):
  - New `text-shadow-*` utilities
  - `mask-*` utilities for images and gradients
  - Improved browser compatibility with graceful degradation
  - New variants: `noscript`, `user-valid`, `inverted-colors`

**What This Means for Learning:**
- This project uses **Tailwind v3 patterns** (still widely used in production)
- All v3 utility classes and concepts still work perfectly
- v3 is stable and battle-tested
- Migration to v4 would bring performance benefits but requires some config changes
- **All Tailwind v3 learning materials are accurate for this project**

**Official Resources:**
- Docs: https://tailwindcss.com/
- Tailwind v4.0 Announcement: https://tailwindcss.com/blog/tailwindcss-v4
- Tailwind v4.1 Announcement: https://tailwindcss.com/blog/tailwindcss-v4-1
- Migration Guide: https://tailwindcss.com/docs/upgrade-guide

---

#### Pinia - v2.0.33

**Current Status (Nov 2025):**
- Latest stable: v3.0.x
- Project uses: v2.0.33
- Status: 🚨 **Major version behind** - One major version behind

**Important Updates Since Jan 2025:**
- **Pinia 3.0** (released early 2025):
  - **Vue 3 exclusive** - No longer supports Vue 2
  - Fully leverages Vue 3's modern capabilities
  - Official state management library for Vue 3
  - Lightweight (~1.5kb)
  - Better TypeScript experience
  - Less boilerplate than Vuex (no mutations needed)
  - Seamless Composition API integration

**What This Means for Learning:**
- Pinia v2 patterns in this project are **still valid**
- Pinia v2 → v3 upgrade is mostly non-breaking
- Core concepts (stores, actions, getters) remain the same
- Pinia is the **recommended** state management solution over Vuex
- Learning Pinia v2 here prepares you well for Pinia v3

**Official Resources:**
- Docs: https://pinia.vuejs.org/
- GitHub: https://github.com/vuejs/pinia
- Why Pinia 3.0: https://medium.com/thatcodergirl/why-pinia-3-0-changes-everything-for-vue-state-management-40add58d29bd

---

#### Vue Router - v4.0.12

**Current Status (Nov 2025):**
- Latest stable: v4.6.3 (released Oct 16, 2025)
- Project uses: v4.0.12
- Status: ⚠️ **Moderately outdated** - Several minor versions behind

**Important Updates Since Jan 2025:**
- Continued improvements to routing performance
- Better TypeScript support
- Bug fixes and stability improvements
- All within the v4.x line (no breaking changes)

**What This Means for Learning:**
- Vue Router v4 is designed for Vue 3
- The routing patterns in this project are **current and valid**
- Minor version updates are non-breaking
- Core routing concepts are stable

**Official Resources:**
- Docs: https://router.vuejs.org/
- GitHub: https://github.com/vuejs/router
- Changelog: https://github.com/vuejs/router/blob/main/packages/router/CHANGELOG.md

---

### Build & Development Tools

#### Node.js (Inferred from Vite requirements)

**Current Status (Nov 2025):**
- Vite 5 requires: Node.js 14.18+, 16+
- Vite 7 requires: Node.js 20.19+, 22.12+
- Status: ✅ **Current** - Assuming project uses Node.js 20+

**Important Updates Since Jan 2025:**
- Node.js 18 reached EOL in April 2025
- Node.js 20.x and 22.x are the current LTS versions
- Significant performance improvements in recent versions

**What This Means for Learning:**
- Use Node.js 20+ or 22+ for best experience
- Ensure Node.js 18 is not used (EOL)

**Official Resources:**
- Node.js: https://nodejs.org/
- Release Schedule: https://nodejs.org/en/about/previous-releases

---

### Testing

#### Cypress - v14.5.2

**Current Status (Nov 2025):**
- Latest stable: v15.6.0
- Project uses: v14.5.2
- Status: ⚠️ **Moderately outdated** - One major version behind

**Important Updates Since Jan 2025:**
- Cypress 15.x released with:
  - Upgraded @cypress/request to 3.0.9 (fixes CVE-2025-7783)
  - Upgraded bundled Chromium (130 → 136)
  - Continued improvements to stability and performance
  - Active maintenance and regular updates

**What This Means for Learning:**
- Cypress v14 patterns are **still valid**
- E2E testing concepts remain consistent
- Upgrade to v15 would be straightforward

**Official Resources:**
- Docs: https://www.cypress.io/
- GitHub: https://github.com/cypress-io/cypress
- NPM: https://www.npmjs.com/package/cypress

---

### Backend Stack

#### Frappe Framework

**Current Status (Nov 2025):**
- Latest version: **v16** (Beta released Nov 15, 2025; Final release Dec 6, 2025)
- Project version: ❓ **Unclear** - Need to check installed version
- Status: 🔍 **Needs verification** - Check which version is installed

**Important Updates Since Jan 2025:**
- **Frappe v16** (releasing Dec 2025):
  - Refined, modernized UI focused on usability, minimalism, accessibility
  - Optimized queries and compression: **30% reduction in CPU/RAM usage**
  - Enhanced performance and new developer tools
  - Full-stack web application framework
  - Built-in ORM, admin interface, and REST API
  - Integration with Frappe UI (Vue-based UI library)

**What This Means for Learning:**
- Frappe is a **full-stack Python framework** (like Django, but specialized)
- This is NOT just a frontend app - it's a complete web application framework
- Backend code is Python-based
- Frontend communicates with Frappe backend via REST APIs
- Understanding Frappe is crucial to understanding how this LMS works

**Official Resources:**
- Official Site: https://frappe.io
- Docs: https://frappeframework.com/
- GitHub: https://github.com/frappe/frappe
- Version 16 Details: https://sanskartechnolab.com/frappe-framework/frappe-framework-v16

---

#### Python - Requires 3.10+

**Current Status (Nov 2025):**
- Latest stable: Python 3.14.0 (released Oct 2025)
- Project requires: Python 3.10+
- Status: ⚠️ **Security-only support** - Python 3.10 is in security-only phase

**Important Updates Since Jan 2025:**
- Python 3.10.19 released Oct 9, 2025
- Python 3.10 receives **security-only updates** until ~October 2026
- Python 3.13+ provides **~42% speed increase** over 3.10
- Django 5.2 is the last version to support Python 3.10
- 27% of Python users still on 3.10 or older

**What This Means for Learning:**
- Python 3.10+ is the **minimum requirement**
- Python 3.11, 3.12, or 3.13 recommended for better performance
- All Python 3.10+ features are available
- Migration to Python 3.13+ would provide significant performance gains

**Official Resources:**
- Python: https://www.python.org/
- Status of Python Versions: https://devguide.python.org/versions/
- Python News Nov 2025: https://realpython.com/python-news-november-2025/

---

### Other Key Dependencies

#### EditorJS - v2.29.0

**Purpose:** Block-style WYSIWYG editor for content creation
**Status:** ✅ **Current** - Active project, widely used

**Official Resources:**
- Docs: https://editorjs.io/
- GitHub: https://github.com/codex-team/editor.js

---

#### CodeMirror - v6.0.1

**Purpose:** Code editor component for lesson content
**Status:** ✅ **Current** - CodeMirror 6 is the modern version

**Official Resources:**
- Docs: https://codemirror.net/
- GitHub: https://github.com/codemirror/dev/

---

#### Chart.js - v4.4.1

**Purpose:** Data visualization for analytics dashboards
**Status:** ✅ **Current** - Chart.js v4 is stable and modern

**Official Resources:**
- Docs: https://www.chartjs.org/
- GitHub: https://github.com/chartjs/Chart.js

---

## React to Vue Comparison

### Key Conceptual Similarities

| React Concept | Vue Equivalent | Notes |
|---------------|----------------|-------|
| JSX | Template syntax (or JSX) | Vue supports both template syntax and JSX |
| `useState` | `ref()` / `reactive()` | Vue's Composition API is similar to React Hooks |
| `useEffect` | `watch()` / `watchEffect()` | Reactivity system differs but concept is similar |
| `useContext` | `provide()` / `inject()` | Dependency injection pattern |
| Props | Props | Identical concept, slightly different syntax |
| `useReducer` | Pinia stores | State management libraries differ |
| React Router | Vue Router | Very similar routing concepts |
| Custom Hooks | Composables | Reusable composition functions |

### Syntax Comparison

**React (Functional Component):**
```jsx
import { useState, useEffect } from 'react'

function Counter() {
  const [count, setCount] = useState(0)

  useEffect(() => {
    console.log('Count changed:', count)
  }, [count])

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  )
}
```

**Vue (Composition API - Recommended):**
```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newValue) => {
  console.log('Count changed:', newValue)
})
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

### Key Differences

1. **File Structure:**
   - React: JavaScript/JSX files
   - Vue: Single File Components (`.vue`) with `<template>`, `<script>`, `<style>` sections

2. **Reactivity:**
   - React: Explicit state setters (`setState`, `setCount`)
   - Vue: Automatic reactivity with `ref()` and `reactive()`

3. **Templates:**
   - React: JSX (JavaScript XML)
   - Vue: Template syntax (HTML-like) or JSX (both supported)

4. **Event Handling:**
   - React: `onClick={handler}`
   - Vue: `@click="handler"` or `v-on:click="handler"`

5. **Conditional Rendering:**
   - React: `{condition && <Component />}`
   - Vue: `<Component v-if="condition" />`

6. **List Rendering:**
   - React: `{items.map(item => <Item key={item.id} />)}`
   - Vue: `<Item v-for="item in items" :key="item.id" />`

### Learning Path for React Developers

1. ✅ **Start with Composition API** - Most similar to React Hooks
2. ✅ **Understand `ref()` vs `reactive()`** - Core reactivity primitives
3. ✅ **Learn template syntax** - HTML-like, but powerful
4. ✅ **Grasp Single File Components** - The Vue way of organizing code
5. ✅ **Explore directives** - `v-if`, `v-for`, `v-model`, `v-bind`, `v-on`
6. ✅ **Study composables** - Like custom hooks
7. ✅ **Understand Pinia** - Like Redux, but simpler

**Recommended Resources for React → Vue:**
- Vue.js Official Guide: https://vuejs.org/guide/introduction.html
- Vue for React Developers: https://sebastiandedeyne.com/react-for-vue-developers/
- Composition API Guide: https://vuejs.org/guide/extras/composition-api-faq.html

---

## Summary: Overall Tech Stack Status

### ✅ Current and Up-to-Date
- EditorJS (v2.29.0)
- CodeMirror (v6.0.1)
- Chart.js (v4.4.1)
- TypeScript (v5.7.2) - Very recent

### ⚠️ Slightly Behind (Non-Critical)
- Vue.js (v3.4.23) - 2 minor versions behind v3.6
- Vue Router (v4.0.12) - Several minor versions behind v4.6
- Cypress (v14.5.2) - 1 major version behind v15

### 🚨 Moderately Behind (Consider Upgrading)
- Vite (v5.0.11) - 2 major versions behind v7 (significant performance gains available)
- Tailwind CSS (v3.4.15) - 1 major version behind v4 (new architecture)
- Pinia (v2.0.33) - 1 major version behind v3
- Python (3.10+) - Security-only support, 3.13+ recommended

### 🔍 Needs Investigation
- Frappe Framework - Check installed version vs latest v16

---

## Recommendations for New Developers

1. **✅ The project is production-ready** - Despite some packages being behind, everything is stable and functional

2. **📚 Use current documentation** - All official docs for these technologies are applicable

3. **🎯 Focus on learning patterns, not versions** - Core concepts remain consistent across minor versions

4. **⚠️ Be aware of outdated patterns** - Some patterns may be marked as legacy in newer docs (e.g., Options API vs Composition API)

5. **🔄 Consider these upgrades (not urgent):**
   - Vite v5 → v7 (major performance gains)
   - Tailwind v3 → v4 (new architecture, faster builds)
   - Pinia v2 → v3 (minor improvements, Vue 3 optimized)

6. **🚀 Development environment:**
   - Use Node.js 20+ or 22+ (not Node.js 18)
   - Use Python 3.11+ or 3.12+ (better performance than 3.10)

---

## Questions for the Team

When you meet the team, consider asking:

1. **Frappe Framework version** - Which version is currently installed?
2. **Upgrade plans** - Are there plans to upgrade Vite, Tailwind, or Pinia?
3. **Node.js version** - Which Node.js version is used in development/production?
4. **Python version** - Which Python version is deployed in production?
5. **Migration strategy** - Any plans to adopt newer features from Vue 3.5/3.6?

---

**Document Status:**
- ✅ **Research Complete** - All major technologies researched
- ✅ **Current as of November 19, 2025**
- ✅ **Links verified** - All official documentation links current
- ⚠️ **Frappe version needs verification** - Check installed version

**Last Updated:** November 19, 2025
