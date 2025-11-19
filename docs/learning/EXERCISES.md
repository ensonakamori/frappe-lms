# Hands-On Exercises

**Documented:** November 19, 2025 | **Purpose:** Learn by doing

Complete these exercises in order to build your skills progressively. Each exercise teaches key concepts while working with real code.

---

## Exercise #1: Your First Vue Component (30 min)

**Goal:** Create a simple Vue component and understand basic concepts

**What you'll learn:**
- Vue component structure
- `ref()` for state
- Template syntax
- Event handling

**Task:** Create a counter component

**Step 1: Create the component**

```bash
touch frontend/src/components/MyCounter.vue
```

**Step 2: Write the code**

```vue
<!-- frontend/src/components/MyCounter.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)
const step = ref(1)

const increment = () => {
  count.value += step.value
}

const decrement = () => {
  count.value -= step.value
}

const reset = () => {
  count.value = 0
}
</script>

<template>
  <div class="p-6 max-w-md mx-auto bg-white rounded-lg shadow">
    <h2 class="text-2xl font-bold mb-4">Counter</h2>

    <div class="text-4xl font-bold text-center mb-6">
      {{ count }}
    </div>

    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium mb-2">Step:</label>
        <input
          v-model.number="step"
          type="number"
          class="w-full border rounded px-3 py-2"
        />
      </div>

      <div class="flex gap-2">
        <button
          @click="decrement"
          class="flex-1 bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600"
        >
          -
        </button>
        <button
          @click="reset"
          class="flex-1 bg-gray-500 text-white px-4 py-2 rounded hover:bg-gray-600"
        >
          Reset
        </button>
        <button
          @click="increment"
          class="flex-1 bg-green-500 text-white px-4 py-2 rounded hover:bg-green-600"
        >
          +
        </button>
      </div>
    </div>
  </div>
</template>
```

**Step 3: Use it in a page**

Add to `frontend/src/pages/Home/Home.vue` (temporarily):

```vue
<script setup>
import MyCounter from '@/components/MyCounter.vue'
</script>

<template>
  <div>
    <!-- Existing home content -->

    <!-- Add your counter -->
    <MyCounter />
  </div>
</template>
```

**Step 4: Test**

```bash
# Start the app
bench start

# Visit http://learning.test:8000/lms
# You should see your counter
```

**✅ Success criteria:**
- Counter displays current value
- Buttons increment/decrement by step amount
- Reset button sets count to 0
- Step input changes increment amount

**🎯 Bonus challenges:**
1. Add a "double" button that multiplies count by 2
2. Disable decrement when count is 0
3. Add color coding: green for positive, red for negative
4. Save count to localStorage

---

## Exercise #2: Fetching Data from API (45 min)

**Goal:** Learn to fetch data using `createResource`

**What you'll learn:**
- Using `createResource` from frappe-ui
- Loading and error states
- Displaying API data
- Conditional rendering

**Task:** Create a "My Courses" component

**Step 1: Create component**

```bash
touch frontend/src/components/MyCourses.vue
```

**Step 2: Fetch and display courses**

```vue
<!-- frontend/src/components/MyCourses.vue -->
<script setup>
import { createResource } from 'frappe-ui'

const courses = createResource({
  url: 'frappe.client.get_list',
  params: {
    doctype: 'Course',
    fields: ['name', 'title', 'description', 'image'],
    filters: { published: 1 },
    limit: 6
  },
  auto: true
})
</script>

<template>
  <div class="p-6">
    <h2 class="text-2xl font-bold mb-6">Courses</h2>

    <!-- Loading State -->
    <div v-if="courses.loading" class="text-center py-8">
      <p>Loading courses...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="courses.error" class="text-red-500 py-8">
      <p>Error loading courses: {{ courses.error }}</p>
      <button
        @click="courses.reload()"
        class="mt-4 px-4 py-2 bg-blue-500 text-white rounded"
      >
        Retry
      </button>
    </div>

    <!-- Success State -->
    <div v-else-if="courses.data" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <div
        v-for="course in courses.data"
        :key="course.name"
        class="border rounded-lg p-4 hover:shadow-lg transition"
      >
        <img
          v-if="course.image"
          :src="course.image"
          :alt="course.title"
          class="w-full h-48 object-cover rounded mb-4"
        />
        <h3 class="text-xl font-bold mb-2">{{ course.title }}</h3>
        <p class="text-gray-600 text-sm">{{ course.description }}</p>
      </div>
    </div>

    <!-- Empty State -->
    <div v-else class="text-center py-8 text-gray-500">
      <p>No courses found</p>
    </div>
  </div>
</template>
```

**Step 3: Add to a page**

Update `frontend/src/pages/Home/Home.vue`:

```vue
<script setup>
import MyCourses from '@/components/MyCourses.vue'
</script>

<template>
  <div>
    <MyCourses />
  </div>
</template>
```

**✅ Success criteria:**
- Shows loading state while fetching
- Displays courses in a grid
- Shows error state if fetch fails
- Handles empty state

**🎯 Bonus challenges:**
1. Add a search input to filter courses
2. Add pagination
3. Add a "Load More" button
4. Click on course to navigate to course detail page

---

## Exercise #3: Create a New Page with Routing (60 min)

**Goal:** Understand Vue Router and create a complete page

**What you'll learn:**
- Adding routes
- Route params
- Navigation
- Combining components

**Task:** Create an "About" page

**Step 1: Create page component**

```bash
touch frontend/src/pages/About.vue
```

```vue
<!-- frontend/src/pages/About.vue -->
<script setup>
import { ref } from 'vue'

const stats = ref([
  { label: 'Students', value: '10,000+' },
  { label: 'Courses', value: '250+' },
  { label: 'Instructors', value: '50+' },
  { label: 'Completion Rate', value: '85%' }
])

const features = ref([
  {
    title: 'Self-Paced Learning',
    description: 'Learn at your own pace with flexible schedules',
    icon: '🎯'
  },
  {
    title: 'Expert Instructors',
    description: 'Learn from industry professionals',
    icon: '👨‍🏫'
  },
  {
    title: 'Certifications',
    description: 'Earn certificates upon completion',
    icon: '🏆'
  },
  {
    title: 'Community Support',
    description: 'Join a community of learners',
    icon: '👥'
  }
])
</script>

<template>
  <div class="container mx-auto px-4 py-8">
    <!-- Hero -->
    <div class="text-center mb-12">
      <h1 class="text-4xl font-bold mb-4">About Frappe LMS</h1>
      <p class="text-xl text-gray-600 max-w-2xl mx-auto">
        An open-source learning management system built for the modern web
      </p>
    </div>

    <!-- Stats -->
    <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-12">
      <div
        v-for="stat in stats"
        :key="stat.label"
        class="text-center p-6 bg-gray-50 rounded-lg"
      >
        <div class="text-3xl font-bold text-blue-600 mb-2">
          {{ stat.value }}
        </div>
        <div class="text-gray-600">{{ stat.label }}</div>
      </div>
    </div>

    <!-- Features -->
    <div class="mb-12">
      <h2 class="text-3xl font-bold text-center mb-8">Why Choose Us</h2>
      <div class="grid md:grid-cols-2 gap-6">
        <div
          v-for="feature in features"
          :key="feature.title"
          class="p-6 border rounded-lg hover:shadow-lg transition"
        >
          <div class="text-4xl mb-4">{{ feature.icon }}</div>
          <h3 class="text-xl font-bold mb-2">{{ feature.title }}</h3>
          <p class="text-gray-600">{{ feature.description }}</p>
        </div>
      </div>
    </div>

    <!-- CTA -->
    <div class="text-center bg-blue-50 p-8 rounded-lg">
      <h2 class="text-2xl font-bold mb-4">Ready to Start Learning?</h2>
      <RouterLink
        to="/courses"
        class="inline-block px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition"
      >
        Browse Courses
      </RouterLink>
    </div>
  </div>
</template>
```

**Step 2: Add route**

Edit `frontend/src/router.js`:

```javascript
const routes = [
  // ... existing routes
  {
    path: '/about',
    name: 'About',
    component: () => import('@/pages/About.vue')
  }
]
```

**Step 3: Add navigation link**

In your sidebar or header component, add:

```vue
<template>
  <RouterLink to="/about">About</RouterLink>
</template>
```

**✅ Success criteria:**
- Page accessible at `/lms/about`
- Stats display correctly
- Features render in grid
- "Browse Courses" link navigates to courses page

**🎯 Bonus challenges:**
1. Fetch real stats from API
2. Add animations when scrolling into view
3. Add a contact form
4. Make it responsive

---

## Exercise #4: Working with Pinia Store (45 min)

**Goal:** Learn global state management

**What you'll learn:**
- Creating a Pinia store
- Using store in components
- Actions and getters
- State persistence

**Task:** Create a favorites/bookmarks feature

**Step 1: Create store**

```bash
touch frontend/src/stores/favorites.js
```

```javascript
// frontend/src/stores/favorites.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useFavoritesStore = defineStore('favorites', () => {
  // State
  const favoriteCourses = ref([])

  // Getters
  const favoriteCount = computed(() => favoriteCourses.value.length)

  const isFavorite = computed(() => (courseId) => {
    return favoriteCourses.value.some(c => c.name === courseId)
  })

  // Actions
  function addFavorite(course) {
    if (!isFavorite.value(course.name)) {
      favoriteCourses.value.push(course)
      saveTolocalStorage()
    }
  }

  function removeFavorite(courseId) {
    const index = favoriteCourses.value.findIndex(c => c.name === courseId)
    if (index > -1) {
      favoriteCourses.value.splice(index, 1)
      saveToLocalStorage()
    }
  }

  function toggleFavorite(course) {
    if (isFavorite.value(course.name)) {
      removeFavorite(course.name)
    } else {
      addFavorite(course)
    }
  }

  function clearAll() {
    favoriteCourses.value = []
    saveToLocalStorage()
  }

  // Persistence
  function saveToLocalStorage() {
    localStorage.setItem('favorites', JSON.stringify(favoriteCourses.value))
  }

  function loadFromLocalStorage() {
    const saved = localStorage.getItem('favorites')
    if (saved) {
      favoriteCourses.value = JSON.parse(saved)
    }
  }

  // Load on init
  loadFromLocalStorage()

  return {
    favoriteCourses,
    favoriteCount,
    isFavorite,
    addFavorite,
    removeFavorite,
    toggleFavorite,
    clearAll
  }
})
```

**Step 2: Use in component**

```vue
<!-- frontend/src/components/CourseCardWithFavorite.vue -->
<script setup>
import { useFavoritesStore } from '@/stores/favorites'

const props = defineProps({
  course: Object
})

const favStore = useFavoritesStore()
</script>

<template>
  <div class="border rounded-lg p-4 relative">
    <button
      @click="favStore.toggleFavorite(course)"
      class="absolute top-4 right-4 text-2xl"
      :class="favStore.isFavorite(course.name) ? 'text-red-500' : 'text-gray-300'"
    >
      {{ favStore.isFavorite(course.name) ? '❤️' : '🤍' }}
    </button>

    <h3 class="text-xl font-bold mb-2">{{ course.title }}</h3>
    <p class="text-gray-600">{{ course.description }}</p>
  </div>
</template>
```

**Step 3: Create favorites page**

```vue
<!-- frontend/src/pages/MyFavorites.vue -->
<script setup>
import { useFavoritesStore } from '@/stores/favorites'

const favStore = useFavoritesStore()
</script>

<template>
  <div class="container mx-auto p-6">
    <div class="flex justify-between items-center mb-6">
      <h1 class="text-3xl font-bold">My Favorites</h1>
      <div class="text-gray-600">
        {{ favStore.favoriteCount }} courses
      </div>
    </div>

    <div v-if="favStore.favoriteCount === 0" class="text-center py-12 text-gray-500">
      <p class="text-xl">No favorites yet</p>
      <RouterLink to="/courses" class="text-blue-500 hover:underline mt-4 inline-block">
        Browse courses
      </RouterLink>
    </div>

    <div v-else class="space-y-4">
      <div
        v-for="course in favStore.favoriteCourses"
        :key="course.name"
        class="border rounded-lg p-4 flex justify-between items-center"
      >
        <div>
          <h3 class="font-bold">{{ course.title }}</h3>
          <p class="text-sm text-gray-600">{{ course.description }}</p>
        </div>
        <button
          @click="favStore.removeFavorite(course.name)"
          class="text-red-500 hover:text-red-700"
        >
          Remove
        </button>
      </div>

      <button
        @click="favStore.clearAll"
        class="w-full py-2 border border-red-500 text-red-500 rounded hover:bg-red-50"
      >
        Clear All
      </button>
    </div>
  </div>
</template>
```

**✅ Success criteria:**
- Can add/remove favorites
- Favorites persist after page reload
- Favorite count updates correctly
- Heart icon toggles color

---

## Exercise #5: Make Your First Real Contribution (2-3 hours)

**Goal:** Fix a real bug or add a small feature

**What you'll learn:**
- Finding issues
- Understanding existing code
- Making changes
- Testing
- Creating a PR

**Task:** Pick one of these starter issues (or find your own)

**Option A: Fix a UI Bug**
- Find a small UI inconsistency
- Fix the styling
- Test across different screen sizes

**Option B: Improve User Experience**
- Add loading skeletons instead of "Loading..."
- Add transition animations
- Improve error messages

**Option C: Add a Small Feature**
- Add "Recently Viewed" courses using localStorage
- Add keyboard shortcuts (e.g., ESC to close modal)
- Add dark mode toggle

**Steps:**

1. **Find the code** you need to change
2. **Understand** how it currently works
3. **Make** your changes
4. **Test** thoroughly
5. **Commit** with a good message
6. **(If ready) Create a PR**

**✅ Success criteria:**
- Code works as expected
- No console errors
- Tested in browser
- Clean commit message

---

## Completion Checklist

Track your progress:

- [ ] Exercise #1: Counter component
- [ ] Exercise #2: Fetching data
- [ ] Exercise #3: New page with routing
- [ ] Exercise #4: Pinia store
- [ ] Exercise #5: Real contribution
- [ ] Bonus challenges (optional)

---

## Next Steps

After completing these exercises:

1. **Review patterns** → [COMPREHENSIVE_GUIDE.md](./COMPREHENSIVE_GUIDE.md)
2. **Follow code tours** → [CODE_TOURS.md](./CODE_TOURS.md)
3. **Contribute** → [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
4. **Get help** → [FAQ.md](./FAQ.md)

---

**Document Status:**
- ✅ **5 progressive exercises**
- ✅ **Hands-on coding practice**
- ✅ **Bonus challenges for advanced learners**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
