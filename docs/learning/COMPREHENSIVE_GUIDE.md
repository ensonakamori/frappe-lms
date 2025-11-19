# Comprehensive Developer Guide - Data Flow, Patterns, and How-To

**Documented:** November 19, 2025 | **Combines:** Data Flow + Patterns + How-To Guides

This comprehensive guide combines practical knowledge you'll need daily: how data flows, coding patterns to follow, and step-by-step guides for common tasks.

---

## Part 1: Data Flow Guide

### Understanding Request Flow

#### Example: User Views a Course

Let's trace a complete request from browser to database and back:

**1. User Action**
```
User clicks "View Course: Introduction to Python"
Browser URL: /lms/courses/intro-to-python
```

**2. Vue Router Matches Route**
```javascript
// router.js
{
  path: '/courses/:courseName',
  name: 'CourseDetail',
  component: () => import('@/pages/CourseDetail.vue'),
  props: true
}
```

**3. Component Loads and Fetches Data**
```vue
<!-- CourseDetail.vue -->
<script setup>
import { createResource } from 'frappe-ui'
import { useRoute } from 'vue-router'

const route = useRoute()

// This automatically makes an API call
const course = createResource({
  url: 'frappe.client.get',
  params: {
    doctype: 'Course',
    name: route.params.courseName  // 'intro-to-python'
  },
  auto: true  // Fetch immediately on mount
})
</script>

<template>
  <div v-if="course.loading">Loading...</div>
  <div v-else-if="course.data">
    <h1>{{ course.data.title }}</h1>
    <p>{{ course.data.description }}</p>
  </div>
</template>
```

**4. API Request Sent**
```
GET /api/method/frappe.client.get
Content-Type: application/json

{
  "doctype": "Course",
  "name": "intro-to-python"
}
```

**5. Frappe Backend Processes**
```python
# Frappe internal code (you don't write this)
def get(doctype, name):
    # 1. Check if user is authenticated
    # 2. Check if user has permission to read Course
    # 3. Query database
    doc = frappe.get_doc(doctype, name)
    # 4. Return as JSON
    return doc.as_dict()
```

**6. Database Query**
```sql
SELECT * FROM `tabCourse`
WHERE name = 'intro-to-python'
LIMIT 1
```

**7. Response Sent Back**
```json
{
  "name": "intro-to-python",
  "title": "Introduction to Python",
  "description": "Learn Python basics",
  "instructor": "john@example.com",
  "published": 1,
  ...
}
```

**8. Vue Component Renders**
```
course.data is now populated
Template re-renders with data
User sees the course information
```

### How frappe-ui createResource Works

**Key concept:** `createResource` is a wrapper that manages API calls, loading states, and caching.

```javascript
const myResource = createResource({
  url: 'method.name',        // API endpoint
  params: { ... },           // Parameters
  auto: true,                // Auto-fetch on mount
  onSuccess(data) {          // Callback on success
    console.log(data)
  },
  onError(error) {           // Callback on error
    console.error(error)
  }
})

// Access states
myResource.data      // The response data
myResource.loading   // Boolean: is loading?
myResource.error     // Error object if failed
myResource.reload()  // Manually refetch
myResource.update(newData)  // Update local data
```

🧠 **React equivalent:** React Query's `useQuery` hook

### Common Data Flow Patterns

#### Pattern 1: Fetch on Mount

```vue
<script setup>
const courses = createResource({
  url: 'frappe.client.get_list',
  params: {
    doctype: 'Course',
    fields: ['name', 'title'],
    filters: { published: 1 }
  },
  auto: true
})
</script>

<template>
  <div v-for="course in courses.data" :key="course.name">
    {{ course.title }}
  </div>
</template>
```

#### Pattern 2: Fetch on User Action

```vue
<script setup>
const searchResults = createResource({
  url: 'lms.lms.api.search_courses',
  auto: false  // Don't fetch automatically
})

const handleSearch = (query) => {
  searchResults.fetch({ query })
}
</script>

<template>
  <input @input="handleSearch($event.target.value)" />
  <div v-for="result in searchResults.data">...</div>
</template>
```

#### Pattern 3: Create/Update Data

```vue
<script setup>
const createCourse = createResource({
  url: 'frappe.client.insert',
  onSuccess() {
    console.log('Course created!')
  }
})

const submitForm = () => {
  createCourse.submit({
    doc: {
      doctype: 'Course',
      title: 'New Course',
      description: 'Course description'
    }
  })
}
</script>

<template>
  <button @click="submitForm" :disabled="createCourse.loading">
    {{ createCourse.loading ? 'Creating...' : 'Create Course' }}
  </button>
</template>
```

---

## Part 2: Patterns and Conventions

### Vue Component Patterns

#### Pattern: Composition API with `<script setup>`

✅ **Always use this pattern:**

```vue
<script setup>
import { ref, computed } from 'vue'

// State
const count = ref(0)

// Computed
const doubled = computed(() => count.value * 2)

// Methods
const increment = () => {
  count.value++
}

// Everything is automatically exposed to template
</script>

<template>
  <div>
    <p>Count: {{ count }}, Doubled: {{ doubled }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>
```

❌ **Don't use Options API:**
```vue
<!-- Old pattern - don't use -->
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

#### Pattern: Component Props

```vue
<script setup>
// Define props with types and defaults
const props = defineProps({
  course: {
    type: Object,
    required: true
  },
  showDescription: {
    type: Boolean,
    default: true
  },
  maxLength: {
    type: Number,
    default: 100
  }
})

// Use props
console.log(props.course.title)
</script>

<template>
  <div>
    <h3>{{ course.title }}</h3>
    <p v-if="showDescription">{{ course.description }}</p>
  </div>
</template>
```

#### Pattern: Emitting Events

```vue
<script setup>
// Define events
const emit = defineEmits(['update', 'delete', 'enroll'])

// Emit events
const handleEnroll = () => {
  emit('enroll', { courseId: props.course.name })
}

const handleUpdate = (data) => {
  emit('update', data)
}
</script>

<template>
  <button @click="handleEnroll">Enroll</button>
</template>

<!-- Parent usage -->
<!-- <CourseCard @enroll="onEnroll" @update="onUpdate" /> -->
```

### Naming Conventions

#### Components
- ✅ `CourseCard.vue` - PascalCase
- ✅ `AssignmentModal.vue` - Descriptive
- ❌ `Card.vue` - Too generic
- ❌ `course-card.vue` - Use PascalCase not kebab-case

#### Variables
```javascript
// ✅ Good
const userName = ref('')
const isLoading = ref(false)
const courseList = ref([])

// ❌ Bad
const user = ref('')  // Not specific
const loading = ref(false)  // Ambiguous
const data = ref([])  // Too generic
```

#### Functions
```javascript
// ✅ Good - verb + noun
const fetchCourses = () => {}
const handleSubmit = () => {}
const validateForm = () => {}

// ❌ Bad
const courses = () => {}  // Looks like a variable
const submit = () => {}  // What is being submitted?
```

#### API Endpoints
```python
# ✅ Good
@frappe.whitelist()
def get_user_courses(user):
    pass

@frappe.whitelist()
def enroll_in_course(course, user):
    pass

# ❌ Bad
@frappe.whitelist()
def courses(user):  # What does it do?
    pass
```

### Code Organization Patterns

#### Pattern: Composables (Reusable Logic)

```javascript
// utils/useCourse.js
import { ref } from 'vue'
import { createResource } from 'frappe-ui'

export function useCourse(courseName) {
  const course = createResource({
    url: 'frappe.client.get',
    params: {
      doctype: 'Course',
      name: courseName
    },
    auto: true
  })

  const enroll = () => {
    return frappe.call('lms.lms.api.enroll_in_course', {
      course: courseName
    })
  }

  return {
    course,
    enroll,
    isLoading: course.loading,
    data: course.data
  }
}
```

Usage:
```vue
<script setup>
import { useCourse } from '@/utils/useCourse'
import { useRoute } from 'vue-router'

const route = useRoute()
const { course, enroll, isLoading } = useCourse(route.params.courseName)
</script>

<template>
  <div v-if="isLoading">Loading...</div>
  <div v-else>
    <h1>{{ course.data.title }}</h1>
    <button @click="enroll">Enroll</button>
  </div>
</template>
```

---

## Part 3: How-To Guide

### How to: Add a New Page

**Step 1: Create the page component**

```bash
# Create file
touch frontend/src/pages/MyCourse.vue
```

```vue
<!-- frontend/src/pages/MyCourse.vue -->
<script setup>
import { ref } from 'vue'

const message = ref('Hello from My Course!')
</script>

<template>
  <div class="container mx-auto p-4">
    <h1 class="text-2xl font-bold">{{ message }}</h1>
  </div>
</template>
```

**Step 2: Add route**

```javascript
// frontend/src/router.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  // ... existing routes
  {
    path: '/my-course',
    name: 'MyCourse',
    component: () => import('@/pages/MyCourse.vue')
  }
]
```

**Step 3: Link to it**

```vue
<template>
  <RouterLink to="/my-course">My Course</RouterLink>
</template>
```

**Step 4: Test**

```bash
cd frontend
yarn dev
# Visit: http://localhost:8080/my-course
```

### How to: Add a New API Endpoint

**Step 1: Add function to api.py**

```python
# lms/lms/api.py
import frappe

@frappe.whitelist()
def get_my_data(user):
    """Get custom data for a user"""
    return {
        "user": user,
        "courses": frappe.get_all("Course Enrollment",
            filters={"student": user},
            fields=["course", "progress"]
        )
    }
```

**Step 2: Call from frontend**

```vue
<script setup>
import { createResource } from 'frappe-ui'

const myData = createResource({
  url: 'lms.lms.api.get_my_data',
  params: { user: 'john@example.com' },
  auto: true
})
</script>

<template>
  <div v-if="myData.data">
    {{ myData.data.courses.length }} courses
  </div>
</template>
```

**Step 3: Test**

```bash
# Start the server
bench start

# Check the API
curl -X POST http://learning.test:8000/api/method/lms.lms.api.get_my_data \
  -H "Content-Type: application/json" \
  -d '{"user": "Administrator"}'
```

### How to: Create a Reusable Component

**Step 1: Create component**

```vue
<!-- frontend/src/components/StatusBadge.vue -->
<script setup>
const props = defineProps({
  status: {
    type: String,
    required: true,
    validator: (value) => ['active', 'inactive', 'pending'].includes(value)
  },
  size: {
    type: String,
    default: 'md'
  }
})

const statusColors = {
  active: 'bg-green-100 text-green-800',
  inactive: 'bg-gray-100 text-gray-800',
  pending: 'bg-yellow-100 text-yellow-800'
}

const sizeClasses = {
  sm: 'px-2 py-1 text-xs',
  md: 'px-3 py-1 text-sm',
  lg: 'px-4 py-2 text-base'
}
</script>

<template>
  <span
    class="rounded-full font-medium"
    :class="[statusColors[status], sizeClasses[size]]"
  >
    {{ status }}
  </span>
</template>
```

**Step 2: Use it**

```vue
<script setup>
import StatusBadge from '@/components/StatusBadge.vue'
</script>

<template>
  <StatusBadge status="active" />
  <StatusBadge status="pending" size="lg" />
</template>
```

### How to: Add Global State (Pinia Store)

**Step 1: Create store**

```javascript
// frontend/src/stores/course.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCourseStore = defineStore('course', () => {
  // State
  const enrolledCourses = ref([])
  const currentCourse = ref(null)

  // Getters (computed)
  const enrolledCount = computed(() => enrolledCourses.value.length)
  const isEnrolled = computed(() => (courseName) => {
    return enrolledCourses.value.some(c => c.name === courseName)
  })

  // Actions
  function addEnrollment(course) {
    if (!isEnrolled.value(course.name)) {
      enrolledCourses.value.push(course)
    }
  }

  function setCurrentCourse(course) {
    currentCourse.value = course
  }

  function clearEnrollments() {
    enrolledCourses.value = []
  }

  return {
    // State
    enrolledCourses,
    currentCourse,
    // Getters
    enrolledCount,
    isEnrolled,
    // Actions
    addEnrollment,
    setCurrentCourse,
    clearEnrollments
  }
})
```

**Step 2: Use in components**

```vue
<script setup>
import { useCourseStore } from '@/stores/course'

const courseStore = useCourseStore()

const handleEnroll = (course) => {
  courseStore.addEnrollment(course)
}
</script>

<template>
  <div>
    <p>Enrolled in {{ courseStore.enrolledCount }} courses</p>
    <button @click="handleEnroll(course)">Enroll</button>
  </div>
</template>
```

### How to: Handle Forms

**Pattern: Using v-model**

```vue
<script setup>
import { ref } from 'vue'
import { createResource } from 'frappe-ui'

const formData = ref({
  title: '',
  description: '',
  category: '',
  published: false
})

const errors = ref({})

const validateForm = () => {
  errors.value = {}

  if (!formData.value.title) {
    errors.value.title = 'Title is required'
  }

  if (!formData.value.description) {
    errors.value.description = 'Description is required'
  }

  return Object.keys(errors.value).length === 0
}

const createCourse = createResource({
  url: 'frappe.client.insert',
  onSuccess() {
    alert('Course created!')
    // Reset form
    formData.value = {
      title: '',
      description: '',
      category: '',
      published: false
    }
  },
  onError(error) {
    alert('Error: ' + error)
  }
})

const handleSubmit = () => {
  if (validateForm()) {
    createCourse.submit({
      doc: {
        doctype: 'Course',
        ...formData.value
      }
    })
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit" class="space-y-4">
    <!-- Title -->
    <div>
      <label class="block text-sm font-medium">Title</label>
      <input
        v-model="formData.title"
        type="text"
        class="mt-1 block w-full rounded border p-2"
        :class="{ 'border-red-500': errors.title }"
      />
      <p v-if="errors.title" class="text-red-500 text-sm mt-1">
        {{ errors.title }}
      </p>
    </div>

    <!-- Description -->
    <div>
      <label class="block text-sm font-medium">Description</label>
      <textarea
        v-model="formData.description"
        rows="4"
        class="mt-1 block w-full rounded border p-2"
        :class="{ 'border-red-500': errors.description }"
      ></textarea>
      <p v-if="errors.description" class="text-red-500 text-sm mt-1">
        {{ errors.description }}
      </p>
    </div>

    <!-- Category -->
    <div>
      <label class="block text-sm font-medium">Category</label>
      <select
        v-model="formData.category"
        class="mt-1 block w-full rounded border p-2"
      >
        <option value="">Select category</option>
        <option value="programming">Programming</option>
        <option value="design">Design</option>
        <option value="business">Business</option>
      </select>
    </div>

    <!-- Published -->
    <div>
      <label class="flex items-center">
        <input
          v-model="formData.published"
          type="checkbox"
          class="mr-2"
        />
        <span class="text-sm">Published</span>
      </label>
    </div>

    <!-- Submit -->
    <button
      type="submit"
      :disabled="createCourse.loading"
      class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:opacity-50"
    >
      {{ createCourse.loading ? 'Creating...' : 'Create Course' }}
    </button>
  </form>
</template>
```

### How to: Debug

**1. Vue DevTools**

Install the browser extension and use it to:
- Inspect component hierarchy
- View component state and props
- Check Pinia store state
- Time-travel debugging

**2. Console Logging**

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

// Watch for changes
watch(count, (newVal, oldVal) => {
  console.log('Count changed:', oldVal, '→', newVal)
})

// Log in methods
const increment = () => {
  console.log('Before:', count.value)
  count.value++
  console.log('After:', count.value)
}
</script>
```

**3. Network Tab**

Check API calls in browser DevTools → Network tab:
- Filter by "Fetch/XHR"
- Look for failed requests (red)
- Check request payload and response

**4. Backend Logging**

```python
# lms/lms/api.py
import frappe

@frappe.whitelist()
def my_function(param):
    frappe.logger().info(f"Param value: {param}")

    try:
        result = do_something(param)
        frappe.logger().info(f"Result: {result}")
        return result
    except Exception as e:
        frappe.logger().error(f"Error: {str(e)}")
        raise
```

View logs:
```bash
# In bench directory
tail -f logs/frappe.log
```

---

## Part 4: Development Workflow

### Daily Workflow

**1. Start Development**

```bash
# Terminal 1: Start Frappe
cd frappe-bench
bench start

# Terminal 2: Frontend dev server (optional, for faster HMR)
cd apps/lms/frontend
yarn dev
```

**2. Make Changes**

- Edit files in `frontend/src/` or `lms/lms/`
- Frontend changes auto-reload (HMR)
- Backend changes auto-reload (if in developer mode)

**3. Test Changes**

- Check browser at http://learning.test:8000/lms
- Use Vue DevTools
- Check console for errors
- Test API endpoints

**4. Commit Changes**

```bash
cd apps/lms

# Check status
git status

# Add changes
git add frontend/src/pages/MyPage.vue

# Commit
git commit -m "feat: add my new page"
```

### Git Workflow

**Branch naming:**
```bash
# Feature
git checkout -b feature/course-analytics

# Bug fix
git checkout -b fix/enrollment-bug

# Improvement
git checkout -b improve/course-card-ui
```

**Commit messages:**
```bash
# Format: type: description

# Types:
feat: add new feature
fix: bug fix
docs: documentation
style: formatting
refactor: code restructuring
test: add tests
chore: maintenance
```

**Examples:**
```bash
git commit -m "feat: add course search functionality"
git commit -m "fix: enrollment button not working"
git commit -m "docs: update API documentation"
git commit -m "style: format CourseCard component"
```

---

## Quick Reference

### Common Commands

```bash
# Start development
bench start

# Restart after backend changes
bench restart

# Clear cache
bench --site learning.test clear-cache

# Rebuild frontend
bench build --app lms

# Run migrations
bench --site learning.test migrate

# Create new DocType
bench new-doctype

# Backup site
bench --site learning.test backup
```

### Common Patterns Cheat Sheet

```vue
<!-- Fetch data -->
<script setup>
const data = createResource({
  url: 'method.name',
  params: {},
  auto: true
})
</script>

<!-- Conditional rendering -->
<template>
  <div v-if="condition">Show</div>
  <div v-else>Hide</div>
</template>

<!-- List rendering -->
<template>
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>

<!-- Form binding -->
<template>
  <input v-model="value" />
</template>

<!-- Event handling -->
<template>
  <button @click="handleClick">Click</button>
  <input @input="handleInput" />
  <form @submit.prevent="handleSubmit" />
</template>
```

---

## Next Steps

1. **Practice!** → [EXERCISES.md](./EXERCISES.md)
2. **Follow code tours** → [CODE_TOURS.md](./CODE_TOURS.md)
3. **Make your first contribution** → [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
4. **Get help** → [FAQ.md](./FAQ.md)

---

**Document Status:**
- ✅ **Comprehensive practical guide**
- ✅ **Covers data flow, patterns, and how-tos**
- ✅ **Real examples from the codebase**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
