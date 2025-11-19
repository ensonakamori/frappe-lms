# Welcome to Frappe LMS - Developer Learning Path

**Welcome aboard!** This comprehensive guide will help you onboard into the Frappe LMS project. Whether you're coming from a React background or new to Vue.js entirely, this learning path is designed to get you contributing confidently within 2-3 weeks.

**Documented:** November 19, 2025 | **Tech Stack Research:** [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)

---

## 🎯 Critical First Note

**This project uses Vue.js 3, NOT React!** If you're a React developer, don't worry - Vue.js shares many similar concepts (components, props, state management, hooks-like Composition API), just with different syntax. We've created special guides to help you make the transition smoothly.

---

## 📋 Table of Contents

1. [Quick Start](#quick-start)
2. [Your Learning Journey](#your-learning-journey)
3. [Documentation Index](#documentation-index)
4. [Key Concepts for React Developers](#key-concepts-for-react-developers)
5. [Getting Help](#getting-help)

---

## 🚀 Quick Start

### Absolute First Steps

1. **Read the Tech Stack Research** → [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)
   - Understand what technologies are used and their current status (Nov 2025)
   - See the React vs Vue comparison
   - Learn which versions we're using

2. **Set Up Your Environment** → [GETTING_STARTED.md](./GETTING_STARTED.md)
   - Install prerequisites (Node.js 20+, Python 3.11+, etc.)
   - Clone and set up the project
   - Run your first build
   - Verify everything works

3. **Understand the Architecture** → [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
   - High-level system overview
   - How frontend and backend communicate
   - Key architectural patterns

4. **React Developers: Start Here!** → [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)
   - Side-by-side React vs Vue comparisons
   - Mental model translation
   - Common pitfalls and how to avoid them

---

## 🗺️ Your Learning Journey

### Week 1: Foundation & Environment

**Goal:** Get comfortable with the development environment and understand the architecture.

#### Day 1-2: Setup & Tech Stack
- [ ] Read [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)
- [ ] Complete [GETTING_STARTED.md](./GETTING_STARTED.md) setup
- [ ] Read [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
- [ ] Browse [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
- [ ] Run the app locally and explore the UI

#### Day 3-4: Vue.js Fundamentals (for React Developers)
- [ ] Read [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md) cover-to-cover
- [ ] Study [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md) - Vue.js section
- [ ] Follow Code Tour #1: "Simple Vue Component" in [CODE_TOURS.md](./CODE_TOURS.md)
- [ ] Complete Exercise #1: "Your First Vue Component" in [EXERCISES.md](./EXERCISES.md)
- [ ] Official Vue.js tutorial: https://vuejs.org/tutorial/

#### Day 5: Frappe Framework Basics
- [ ] Read [FRAPPE_FRAMEWORK_GUIDE.md](./FRAPPE_FRAMEWORK_GUIDE.md)
- [ ] Understand [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
- [ ] Follow Code Tour #2: "API Request Flow" in [CODE_TOURS.md](./CODE_TOURS.md)
- [ ] Explore the Frappe admin panel

### Week 2: Deep Dive & Patterns

**Goal:** Master Vue.js patterns, state management, and understand the codebase structure.

#### Day 6-7: Component Patterns & State
- [ ] Read [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)
- [ ] Study Pinia state management in [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md#pinia)
- [ ] Follow Code Tour #3: "State Management with Pinia" in [CODE_TOURS.md](./CODE_TOURS.md)
- [ ] Complete Exercise #2: "Add a Counter Store" in [EXERCISES.md](./EXERCISES.md)

#### Day 8-9: Routing & Navigation
- [ ] Study Vue Router in [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md#vue-router)
- [ ] Understand routing patterns in [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)
- [ ] Follow Code Tour #4: "Adding a New Route" in [CODE_TOURS.md](./CODE_TOURS.md)
- [ ] Complete Exercise #3: "Create a New Page" in [EXERCISES.md](./EXERCISES.md)

#### Day 10: How-Tos & Common Tasks
- [ ] Read [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) - all sections
- [ ] Try "How to Add a New API Endpoint"
- [ ] Try "How to Create a Form"
- [ ] Read [DEVELOPMENT_WORKFLOW.md](./DEVELOPMENT_WORKFLOW.md)

### Week 3: Contribution & Advanced Topics

**Goal:** Make your first contributions and understand advanced patterns.

#### Day 11-12: Testing & Debugging
- [ ] Read [TESTING_GUIDE.md](./TESTING_GUIDE.md)
- [ ] Write your first Cypress E2E test
- [ ] Read [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md)
- [ ] Practice debugging with Vue DevTools

#### Day 13-14: Your First Contribution
- [ ] Review [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
- [ ] Pick a "good first issue" from the suggestions
- [ ] Complete Exercise #5: "Fix a Real Bug" in [EXERCISES.md](./EXERCISES.md)
- [ ] Submit your first PR!

#### Day 15: Advanced Topics (Optional)
- [ ] Read [SECURITY_GUIDE.md](./SECURITY_GUIDE.md) (if relevant to your work)
- [ ] Study [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)
- [ ] Review [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)
- [ ] Explore advanced patterns in [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)

---

## 📚 Documentation Index

### Essential Reading (Start Here)

| Document | Purpose | When to Read |
|----------|---------|-------------|
| [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) | Current status of all technologies (Nov 2025) | **Day 1** - Read first! |
| [GETTING_STARTED.md](./GETTING_STARTED.md) | Environment setup and installation | **Day 1** - Essential |
| [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) | System architecture and design | **Day 1-2** - Essential |
| [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md) | Vue.js guide for React developers | **Day 2-3** - React devs start here! |

### Foundation Documents

| Document | Purpose | When to Read |
|----------|---------|-------------|
| [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) | Folder structure and organization | Day 2 |
| [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md) | Deep dive into each technology | Day 2-5 |
| [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md) | How data flows through the app | Day 5 |
| [FRAPPE_FRAMEWORK_GUIDE.md](./FRAPPE_FRAMEWORK_GUIDE.md) | Understanding the Frappe backend | Day 5 |

### Practical Guides

| Document | Purpose | When to Read |
|----------|---------|-------------|
| [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md) | Code patterns and best practices | Week 2 |
| [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) | Step-by-step guides for common tasks | Week 2-3 |
| [CODE_TOURS.md](./CODE_TOURS.md) | Guided tours through the codebase | Throughout |
| [DEVELOPMENT_WORKFLOW.md](./DEVELOPMENT_WORKFLOW.md) | Git workflow, PR process, deployment | Week 2 |

### Quality & Reference

| Document | Purpose | When to Read |
|----------|---------|-------------|
| [TESTING_GUIDE.md](./TESTING_GUIDE.md) | Writing and running tests | Week 3 |
| [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) | Debugging techniques and tools | As needed |
| [SECURITY_GUIDE.md](./SECURITY_GUIDE.md) | Security best practices | Week 3 (if applicable) |
| [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) | API endpoints reference | Reference |
| [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) | Database structure and models | Reference |

### Learning & Practice

| Document | Purpose | When to Read |
|----------|---------|-------------|
| [EXERCISES.md](./EXERCISES.md) | Hands-on coding exercises | Throughout |
| [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md) | Guide to making your first PR | Week 3 |
| [FAQ.md](./FAQ.md) | Common questions and answers | As needed |

---

## 🔑 Key Concepts for React Developers

Coming from React? Here's a quick translation guide:

### Mental Model Translation

| React Concept | Vue Equivalent | Document Reference |
|---------------|----------------|-------------------|
| JSX | Template syntax (or JSX) | [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md#jsx-vs-templates) |
| `useState` | `ref()` / `reactive()` | [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md#state-management) |
| `useEffect` | `watch()` / `watchEffect()` | [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md#side-effects) |
| `useContext` | `provide()` / `inject()` | [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md#context) |
| Custom Hooks | Composables | [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md#composables) |
| Redux | Pinia | [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md#pinia) |
| React Router | Vue Router | [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md#vue-router) |

### Key Differences to Remember

1. **File Structure:** Vue uses Single File Components (`.vue`) with `<template>`, `<script>`, and `<style>` sections
2. **Reactivity:** Vue has automatic reactivity - no need for `setState()`
3. **Directives:** Vue uses `v-if`, `v-for`, `v-model` instead of JSX patterns
4. **Setup:** Use `<script setup>` for Composition API (most similar to React hooks)

**👉 Full comparison:** [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)

---

## 🎓 Learning Resources by Technology

### Vue.js 3
- **Official Docs:** https://vuejs.org/
- **Tutorial:** https://vuejs.org/tutorial/
- **Composition API Guide:** https://vuejs.org/guide/extras/composition-api-faq.html
- **Our Guide:** [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)

### Frappe Framework
- **Official Docs:** https://frappeframework.com/
- **API Reference:** https://frappeframework.com/docs/
- **GitHub:** https://github.com/frappe/frappe
- **Our Guide:** [FRAPPE_FRAMEWORK_GUIDE.md](./FRAPPE_FRAMEWORK_GUIDE.md)

### Pinia (State Management)
- **Official Docs:** https://pinia.vuejs.org/
- **Getting Started:** https://pinia.vuejs.org/getting-started.html
- **Our Guide:** [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md#pinia)

### Tailwind CSS
- **Official Docs:** https://tailwindcss.com/
- **Utility Classes:** https://tailwindcss.com/docs/utility-first
- **Our Guide:** [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md#tailwind-css)

### TypeScript
- **Official Docs:** https://www.typescriptlang.org/
- **Handbook:** https://www.typescriptlang.org/docs/handbook/intro.html
- **Vue + TypeScript:** https://vuejs.org/guide/typescript/overview.html

---

## 🧭 Different Learning Paths

### Path 1: React Developer (Recommended for You!)

1. [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) - React vs Vue section
2. [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md) - Complete guide
3. [GETTING_STARTED.md](./GETTING_STARTED.md) - Environment setup
4. [CODE_TOURS.md](./CODE_TOURS.md) - Follow tours #1, #2, #3
5. [EXERCISES.md](./EXERCISES.md) - Complete exercises #1-3
6. [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)
7. [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md)
8. [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)

### Path 2: Backend/Python Developer

1. [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)
2. [GETTING_STARTED.md](./GETTING_STARTED.md)
3. [FRAPPE_FRAMEWORK_GUIDE.md](./FRAPPE_FRAMEWORK_GUIDE.md) - Start here!
4. [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
5. [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
6. [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)
7. [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)
8. Then learn Vue.js basics: [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)

### Path 3: Vue.js Developer (Already Know Vue!)

1. [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) - Check versions
2. [GETTING_STARTED.md](./GETTING_STARTED.md)
3. [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
4. [FRAPPE_FRAMEWORK_GUIDE.md](./FRAPPE_FRAMEWORK_GUIDE.md) - Focus here!
5. [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
6. [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)
7. [CODE_TOURS.md](./CODE_TOURS.md)
8. [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)

### Path 4: Complete Beginner

1. **External:** Vue.js Official Tutorial - https://vuejs.org/tutorial/
2. [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)
3. [GETTING_STARTED.md](./GETTING_STARTED.md)
4. [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md) - Skip React sections
5. [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md) - Read slowly
6. [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
7. [CODE_TOURS.md](./CODE_TOURS.md)
8. [EXERCISES.md](./EXERCISES.md) - Take your time!
9. Ask lots of questions!

---

## 💡 Tips for Success

### For React Developers

✅ **Do:**
- Embrace Vue's template syntax - it's powerful!
- Use `<script setup>` - it's most like React hooks
- Think in terms of reactivity, not state updates
- Use Vue DevTools (just like React DevTools)
- Read the official Vue docs - they're excellent

❌ **Don't:**
- Fight the Vue way - it's different from React, and that's okay
- Overuse `reactive()` - `ref()` is simpler for most cases
- Forget to use `.value` when accessing refs in `<script>`
- Skip learning directives (`v-if`, `v-for`, etc.)
- Assume everything works like React - check the docs

### General Tips

- **Ask questions early** - Don't struggle alone
- **Use the search** - All docs are searchable (Ctrl+F is your friend)
- **Follow the code tours** - They're designed to teach by example
- **Do the exercises** - Hands-on practice is essential
- **Read actual code** - The best learning is in the codebase itself
- **Use the Vue DevTools** - Install the browser extension
- **Check the FAQ** - [FAQ.md](./FAQ.md) - Your question might already be answered

---

## 🆘 Getting Help

### When You're Stuck

1. **Check the FAQ** → [FAQ.md](./FAQ.md)
2. **Search the docs** → Use Ctrl+F or your editor's search
3. **Use the debugging guide** → [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md)
4. **Check official docs:**
   - Vue.js: https://vuejs.org/
   - Frappe: https://frappeframework.com/
5. **Ask the team** - We're here to help!

### Community Resources

- **Frappe Discuss Forum:** https://discuss.frappe.io/c/lms/70
- **Telegram Group:** https://t.me/frappelms
- **GitHub Issues:** https://github.com/frappe/lms/issues
- **Vue.js Discord:** https://discord.com/invite/vue

### Documentation Feedback

Found an error? Something unclear? Please:
- Open an issue on GitHub
- Ask the team
- Submit a PR to improve the docs

All documentation was researched and written on **November 19, 2025**. Some information may become outdated over time.

---

## 📊 Progress Tracker

Use this checklist to track your progress:

### Week 1
- [ ] Environment set up and running
- [ ] Understood the architecture
- [ ] Completed Vue.js basics
- [ ] Read Frappe Framework guide
- [ ] Completed first 2 exercises

### Week 2
- [ ] Understand Pinia state management
- [ ] Created a new route and page
- [ ] Understand component patterns
- [ ] Know how to make API calls
- [ ] Completed exercises #3-4

### Week 3
- [ ] Written your first test
- [ ] Made your first contribution
- [ ] Comfortable debugging
- [ ] Can work independently
- [ ] Completed exercise #5

---

## 🎯 Your First Goals

**By end of Week 1:** Understand the stack, run the app, read a component
**By end of Week 2:** Create a new page, make an API call, understand patterns
**By end of Week 3:** Submit your first PR, write a test, feel confident

---

## 🚀 Ready to Start?

1. Start with → [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)
2. Then → [GETTING_STARTED.md](./GETTING_STARTED.md)
3. React Developer? → [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)

**Welcome to the team! Let's build something great together.**

---

**Document Status:**
- ✅ **Comprehensive learning path created**
- ✅ **Current as of November 19, 2025**
- ✅ **Tailored for React developers transitioning to Vue.js**
- ✅ **Links to all planned documentation**

**Last Updated:** November 19, 2025
