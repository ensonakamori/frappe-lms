# Frequently Asked Questions (FAQ)

**Documented:** November 19, 2025 | **For:** New developers joining Frappe LMS

Quick answers to common questions. If your question isn't here, ask in [Telegram](https://t.me/frappelms) or [Forum](https://discuss.frappe.io/c/lms/70).

---

## Getting Started

### Q: I'm a React developer. Can I work on this project?

**A:** Absolutely! Vue.js is very similar to React. Read [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md) - it explains everything with React comparisons.

### Q: Do I need to know Python?

**A:** For frontend work, no. For full-stack work, basic Python helps but you can learn as you go.

### Q: What's the difference between Frappe and Frappe LMS?

**A:**
- **Frappe Framework** - The full-stack web framework (like Django)
- **Frappe LMS** - An app built on Frappe Framework (this project)

---

## Development Environment

### Q: `bench start` fails with "Port 8000 already in use"

**A:**
```bash
# Find and kill the process
lsof -ti:8000 | xargs kill -9

# Or use a different port
bench set-config -g http_port 9000
```

### Q: Frontend changes aren't showing up

**A:**
```bash
# Clear cache
bench --site learning.test clear-cache

# Rebuild frontend
bench build --app lms

# Or restart bench
bench restart
```

### Q: `yarn install` fails

**A:**
```bash
cd frontend
rm -rf node_modules yarn.lock
yarn install
```

### Q: Can I use npm instead of yarn?

**A:** The project uses yarn. Stick with yarn to avoid lock file conflicts.

---

## Vue.js Questions

### Q: What's the difference between `ref()` and `reactive()`?

**A:**
- `ref()` - Works with any value, needs `.value` to access/modify
- `reactive()` - Only for objects, no `.value` needed

**Recommendation:** Use `ref()` for everything. It's simpler and more consistent.

### Q: Why do I need `.value` in script but not in template?

**A:** Vue automatically "unwraps" refs in templates. This is by design to keep templates clean.

```vue
<script setup>
const count = ref(0)
console.log(count.value) // Need .value in script
</script>

<template>
  {{ count }} <!-- No .value needed in template -->
</template>
```

### Q: How do I pass data from child to parent?

**A:** Use `emit`:

```vue
<!-- Child -->
<script setup>
const emit = defineEmits(['update'])
emit('update', data)
</script>

<!-- Parent -->
<template>
  <Child @update="handleUpdate" />
</template>
```

### Q: What's the Vue equivalent of React's useEffect?

**A:**
- For lifecycle: `onMounted()`, `onUnmounted()`
- For watching values: `watch()` or `watchEffect()`

See [VUE_FOR_REACT_DEVS.md#side-effects](./VUE_FOR_REACT_DEVS.md#side-effects-watch-vs-useeffect)

---

## Frappe Framework

### Q: What's a DocType?

**A:** A DocType is like a database model + admin form + API all in one. Define the schema in JSON, add logic in Python, and Frappe generates the REST API automatically.

### Q: How do I add a new API endpoint?

**A:**
```python
# lms/lms/api.py
@frappe.whitelist()
def my_function(param):
    return {"result": param}
```

Call from frontend:
```javascript
const data = createResource({
  url: 'lms.lms.api.my_function',
  params: { param: 'value' }
})
```

### Q: How do I query the database?

**A:**
```python
# Get all
frappe.get_all('Course', fields=['title'])

# Get one
frappe.get_doc('Course', 'course-name')

# Get value
frappe.db.get_value('Course', 'course-name', 'title')
```

---

## Routing

### Q: How do I add a new page?

**A:**
1. Create `frontend/src/pages/MyPage.vue`
2. Add route in `frontend/src/router.js`:
   ```javascript
   {
     path: '/my-page',
     name: 'MyPage',
     component: () => import('@/pages/MyPage.vue')
   }
   ```
3. Link to it: `<RouterLink to="/my-page">My Page</RouterLink>`

### Q: How do I get URL parameters?

**A:**
```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
const id = route.params.id
</script>
```

---

## Styling

### Q: Where do I add CSS?

**A:** Three options:

1. **Component scoped:**
   ```vue
   <style scoped>
   .my-class { color: blue; }
   </style>
   ```

2. **Tailwind classes (preferred):**
   ```vue
   <div class="text-blue-500 p-4">
   ```

3. **Global:**
   ```
   frontend/src/styles/index.css
   ```

### Q: How do I use Tailwind classes?

**A:** Just add them to the `class` attribute:
```vue
<div class="flex items-center justify-between p-4 bg-gray-100 rounded-lg">
```

Tailwind IntelliSense extension helps with autocomplete.

---

## State Management

### Q: When should I use Pinia vs local state?

**A:**
- **Local state (`ref`):** Component-specific, doesn't need to be shared
- **Pinia store:** Shared across multiple components, persists during navigation

### Q: How do I create a Pinia store?

**A:** See [COMPREHENSIVE_GUIDE.md](./COMPREHENSIVE_GUIDE.md#how-to-add-global-state-pinia-store)

---

## API Calls

### Q: What's `createResource`?

**A:** It's a wrapper from frappe-ui that makes API calls easier. It handles loading states, errors, and caching automatically.

Think of it like React Query's `useQuery`.

### Q: How do I handle loading states?

**A:**
```vue
<script setup>
const data = createResource({ url: '...', auto: true })
</script>

<template>
  <div v-if="data.loading">Loading...</div>
  <div v-else-if="data.error">Error: {{ data.error }}</div>
  <div v-else>{{ data.data }}</div>
</template>
```

### Q: How do I make a POST request?

**A:**
```javascript
const createCourse = createResource({
  url: 'frappe.client.insert'
})

createCourse.submit({
  doc: {
    doctype: 'Course',
    title: 'New Course'
  }
})
```

---

## Debugging

### Q: How do I debug Vue components?

**A:**
1. Install Vue DevTools browser extension
2. Open browser DevTools → Vue tab
3. Inspect components, state, and events

### Q: Console shows "Cannot read property of undefined"

**A:** Likely trying to access data before it's loaded:

```vue
<!-- ❌ Wrong -->
<template>
  <div>{{ course.title }}</div>
</template>

<!-- ✅ Correct -->
<template>
  <div v-if="course">{{ course.title }}</div>
</template>
```

### Q: Changes not showing up?

**A:**
1. Check console for errors
2. Hard refresh (Ctrl+Shift+R / Cmd+Shift+R)
3. Clear cache: `bench --site learning.test clear-cache`
4. Rebuild: `bench build --app lms`

---

## Git & Workflow

### Q: Should I commit directly to develop?

**A:** **No!** Always create a feature branch:
```bash
git checkout -b feat/my-feature
```

### Q: How do I update my branch with latest develop?

**A:**
```bash
git checkout develop
git pull origin develop
git checkout my-branch
git merge develop
```

### Q: I accidentally committed to develop. How do I fix it?

**A:**
```bash
# Create a new branch from current state
git checkout -b my-feature

# Reset develop to origin
git checkout develop
git reset --hard origin/develop
```

---

## Common Errors

### Q: "Property 'value' does not exist on type"

**A:** You're trying to access a ref without `.value`:
```javascript
const count = ref(0)
console.log(count)       // ❌ Wrong
console.log(count.value) // ✅ Correct
```

### Q: "frappe is not defined"

**A:** Import it:
```javascript
import { frappe } from 'frappe-ui'
```

### Q: "Component name should be PascalCase"

**A:** Rename your component file:
```bash
# ❌ Wrong
my-component.vue

# ✅ Correct
MyComponent.vue
```

---

## Performance

### Q: Why is my component re-rendering too much?

**A:** Check:
1. Are you creating new objects/arrays in computed/template?
2. Are refs being accessed unnecessarily?
3. Use Vue DevTools Performance tab

### Q: How do I optimize large lists?

**A:** Use `v-for` with `:key` and consider virtual scrolling for very large lists.

---

## Testing

### Q: How do I run tests?

**A:**
```bash
# E2E tests
cd cypress
yarn test-local

# Backend tests
cd apps/lms
pytest lms/tests/
```

### Q: Do I need to write tests for my PR?

**A:** Not required for small changes, but appreciated! Definitely for new features.

---

## Contributing

### Q: How do I find a good first issue?

**A:** Look for labels:
- `good first issue`
- `beginner friendly`
- `documentation`

GitHub: https://github.com/frappe/lms/issues

### Q: Can I work on an issue that's not assigned?

**A:** Yes! Comment on the issue that you're working on it.

### Q: How long should I wait for PR review?

**A:** Usually 2-5 days. If no response after a week, ping reviewers politely.

---

## Learning Resources

### Q: Where can I learn more about Vue.js?

**A:**
- Official Tutorial: https://vuejs.org/tutorial/
- Our Guide: [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)
- Vue Mastery: https://www.vuemastery.com/

### Q: Where can I learn about Frappe Framework?

**A:**
- Official Docs: https://frappeframework.com/docs
- Our Guide: [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
- Forum: https://discuss.frappe.io/

---

## Still Have Questions?

### Get Help

- **Telegram:** https://t.me/frappelms
- **Forum:** https://discuss.frappe.io/c/lms/70
- **GitHub Issues:** https://github.com/frappe/lms/issues
- **Team:** Ask in your team channel

### Before Asking

1. Search this FAQ
2. Search the documentation
3. Search GitHub issues
4. Google the error message

### When Asking

Include:
- What you're trying to do
- What you tried
- Error messages (full text)
- Screenshots (if UI issue)
- Your environment (OS, Node version, etc.)

---

**Document Status:**
- ✅ **Common questions answered**
- ✅ **Quick solutions provided**
- ✅ **Links to detailed guides**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
