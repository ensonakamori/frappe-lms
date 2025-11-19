# Technology Stack Guide

**See:** [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) for version details and current status

This guide provides quick reference for each technology used in Frappe LMS.

---

## Vue.js 3 - Frontend Framework

**Version:** 3.4.23 (see [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md#vuejs---v3423))

**Complete Guide:** [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)

**Key Features:**
- Composition API with `<script setup>`
- Reactive state with `ref()` and `reactive()`
- Component-based architecture
- Virtual DOM

**Official Docs:** https://vuejs.org/

---

## Pinia - State Management

**Version:** 2.0.33

**What it is:** Official state management for Vue 3 (replaces Vuex)

**Quick Start:**
```javascript
// stores/myStore.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useMyStore = defineStore('myStore', () => {
  const count = ref(0)
  function increment() {
    count.value++
  }
  return { count, increment }
})
```

**Official Docs:** https://pinia.vuejs.org/

---

## Tailwind CSS - Styling

**Version:** 3.4.15

**Quick Reference:**
- `flex`, `grid` - Layout
- `p-4`, `m-2` - Spacing
- `text-blue-500` - Colors
- `rounded-lg` - Border radius
- `hover:bg-gray-100` - Hover states

**Official Docs:** https://tailwindcss.com/

---

## Frappe Framework - Backend

**Complete Guide:** See [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md#backend-architecture-frappe-framework)

**Key Concepts:**
- DocTypes (database models)
- Auto-generated REST API
- Built-in ORM
- Background jobs with Redis Queue

**Official Docs:** https://frappeframework.com/docs

---

## All Technologies

See [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) for:
- Complete list of all technologies
- Current versions vs latest (Nov 2025)
- Upgrade recommendations
- Official documentation links

---

**Last Updated:** November 19, 2025
