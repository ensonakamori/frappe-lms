# Code Tours - Guided Walks Through the Codebase

**Documented:** November 19, 2025 | **Purpose:** Learn by exploring real code

Follow these guided tours to understand how real features work in Frappe LMS.

---

## Tour #1: Simple Vue Component (15 min)

**File:** `frontend/src/components/CourseCard.vue`

**What you'll learn:** Component structure, props, events, Tailwind styling

**The Tour:**

1. **Open the file:** `frontend/src/components/CourseCard.vue`

2. **Look at the `<script setup>` section:**
   ```vue
   <script setup>
   const props = defineProps({
     course: Object,
     // This component receives a course object as a prop
   })

   const emit = defineEmits(['click'])
   // Can emit a 'click' event to parent
   </script>
   ```

   🧠 **React equivalent:**
   ```jsx
   function CourseCard({ course, onClick }) {
     // props as function parameters
   }
   ```

3. **Look at the template:**
   - See how `{{ course.title }}` interpolates data
   - Notice `@click="emit('click', course)"` for event handling
   - Check Tailwind classes for styling

4. **Usage:** Search for `<CourseCard` to see how it's used in parent components

**Key Takeaways:**
- ✅ Props defined with `defineProps()`
- ✅ Events emitted with `defineEmits()`
- ✅ Template uses double curly braces `{{ }}`
- ✅ Tailwind CSS for styling

---

## Tour #2: API Request Flow (30 min)

**Journey:** From button click → API call → database → response → UI update

**Starting Point:** `frontend/src/pages/CourseDetail.vue`

**The Tour:**

**Step 1: Component loads and fetches data**

Open: `frontend/src/pages/CourseDetail.vue`

```vue
<script setup>
const course = createResource({
  url: 'frappe.client.get',
  params: {
    doctype: 'Course',
    name: route.params.courseName  // From URL params
  },
  auto: true  // Fetches immediately when component mounts
})
</script>
```

**Step 2: frappe-ui makes the API call**

The `createResource` function (from frappe-ui library):
- Makes POST request to `/api/method/frappe.client.get`
- Includes session cookies for authentication
- Handles loading/error states automatically

**Step 3: Frappe backend receives request**

Frappe's built-in `frappe.client.get` method:
1. Checks user authentication
2. Checks user has permission to read this course
3. Queries database

**Step 4: Database query**

```sql
SELECT * FROM `tabCourse`
WHERE name = 'intro-to-python'
```

**Step 5: Response returns**

```json
{
  "name": "intro-to-python",
  "title": "Introduction to Python",
  "description": "...",
  ...
}
```

**Step 6: Component reactively updates**

```vue
<template>
  <!-- Vue automatically re-renders when course.data changes -->
  <h1>{{ course.data.title }}</h1>
</template>
```

**Key Takeaways:**
- ✅ `createResource` handles fetch/loading/error automatically
- ✅ Frappe handles authentication and permissions
- ✅ Vue reactivity updates UI automatically
- ✅ No manual loading state management needed

---

## Tour #3: State Management with Pinia (20 min)

**Files:**
- Store: `frontend/src/stores/user.js`
- Usage: Various components

**The Tour:**

**Step 1: Store definition**

Open: `frontend/src/stores/user.js`

```javascript
import { defineStore } from 'pinia'
import { createResource } from 'frappe-ui'

export const usersStore = defineStore('lms-users', () => {
  // This createResource fetches user info
  let userResource = createResource({
    url: 'lms.lms.api.get_user_info',
    auto: true  // Fetch on app load
  })

  return {
    userResource  // Expose to components
  }
})
```

**Step 2: Used in main.js**

Open: `frontend/src/main.js`

```javascript
import { usersStore } from './stores/user'

const { userResource } = usersStore()
app.provide('$user', userResource)  // Make available globally
```

**Step 3: Used in components**

Search for `inject('$user')` to see usage examples.

Example:
```vue
<script setup>
import { inject } from 'vue'

const user = inject('$user')
</script>

<template>
  <div v-if="user.data">
    Welcome {{ user.data.full_name }}
  </div>
</template>
```

**Key Takeaways:**
- ✅ Stores centralize shared state
- ✅ Can be injected globally with `provide/inject`
- ✅ Reactive - updates propagate to all consumers

---

## Tour #4: Routing (25 min)

**Files:**
- Routes: `frontend/src/router.js`
- Example page: `frontend/src/pages/Lesson.vue`

**The Tour:**

**Step 1: Route definition**

Open: `frontend/src/router.js`

```javascript
{
  path: '/courses/:courseName/learn/:chapterNumber-:lessonNumber',
  name: 'Lesson',
  component: () => import('@/pages/Lesson.vue'),
  props: true  // Pass route params as props
}
```

**Breakdown:**
- `:courseName` - Dynamic segment
- `:chapterNumber-:lessonNumber` - Multiple params in one segment
- `props: true` - Converts route params to component props

**Step 2: Using route params**

Open: `frontend/src/pages/Lesson.vue`

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

// Access params
const courseName = route.params.courseName
const chapterNumber = route.params.chapterNumber
const lessonNumber = route.params.lessonNumber
</script>
```

**Step 3: Navigating programmatically**

```vue
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goToCourse = (courseName) => {
  router.push(`/courses/${courseName}`)
}

const goBack = () => {
  router.back()
}
</script>
```

**Step 4: Declarative navigation**

```vue
<template>
  <RouterLink :to="`/courses/${course.name}`">
    View Course
  </RouterLink>
</template>
```

**Key Takeaways:**
- ✅ Dynamic routes with `:param` syntax
- ✅ Access with `useRoute().params`
- ✅ Navigate with `useRouter().push()`
- ✅ Declarative links with `<RouterLink>`

---

## Tour #5: Form Handling (30 min)

**File:** `frontend/src/pages/LessonForm.vue`

**The Tour:**

**Step 1: Form state**

```vue
<script setup>
import { ref } from 'vue'

const lesson = ref({
  title: '',
  content: '',
  type: 'Article'
})
</script>
```

**Step 2: Form binding with v-model**

```vue
<template>
  <!-- Two-way binding -->
  <input v-model="lesson.title" />

  <!-- Select -->
  <select v-model="lesson.type">
    <option value="Article">Article</option>
    <option value="Video">Video</option>
  </select>

  <!-- Checkbox -->
  <input v-model="lesson.published" type="checkbox" />
</template>
```

**Step 3: Validation**

```vue
<script setup>
const errors = ref({})

const validate = () => {
  errors.value = {}

  if (!lesson.value.title) {
    errors.value.title = 'Title is required'
  }

  return Object.keys(errors.value).length === 0
}
</script>

<template>
  <div>
    <input v-model="lesson.title" />
    <span v-if="errors.title" class="text-red-500">
      {{ errors.title }}
    </span>
  </div>
</template>
```

**Step 4: Submission**

```vue
<script setup>
const saveLesson = createResource({
  url: 'frappe.client.insert',
  onSuccess() {
    console.log('Saved!')
  }
})

const handleSubmit = () => {
  if (validate()) {
    saveLesson.submit({
      doc: {
        doctype: 'Lesson',
        ...lesson.value
      }
    })
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <!-- Form fields -->
    <button type="submit" :disabled="saveLesson.loading">
      {{ saveLesson.loading ? 'Saving...' : 'Save' }}
    </button>
  </form>
</template>
```

**Key Takeaways:**
- ✅ `v-model` for two-way binding
- ✅ `@submit.prevent` to prevent default form submission
- ✅ Validation before submission
- ✅ Disable button during submission

---

## Tour #6: Backend API Endpoint (20 min)

**File:** `lms/lms/api.py`

**The Tour:**

**Step 1: Simple API endpoint**

```python
@frappe.whitelist()
def get_user_info():
    """Get current user information"""
    user = frappe.session.user

    return {
        "name": user,
        "full_name": frappe.db.get_value("User", user, "full_name"),
        "email": user
    }
```

**Breakdown:**
- `@frappe.whitelist()` - Makes function callable via API
- `frappe.session.user` - Current logged-in user
- `frappe.db.get_value()` - Query database
- Return dict - Auto-converted to JSON

**Step 2: Endpoint with parameters**

```python
@frappe.whitelist()
def enroll_in_course(course):
    """Enroll current user in a course"""
    student = frappe.session.user

    # Create enrollment document
    enrollment = frappe.get_doc({
        "doctype": "Course Enrollment",
        "course": course,
        "student": student
    })

    # Save to database
    enrollment.insert()

    return {"success": True}
```

**Step 3: Called from frontend**

```vue
<script setup>
const enroll = createResource({
  url: 'lms.lms.api.enroll_in_course',
  onSuccess() {
    alert('Enrolled!')
  }
})

const handleEnroll = () => {
  enroll.submit({ course: 'intro-to-python' })
}
</script>
```

**Step 4: Guest access**

```python
@frappe.whitelist(allow_guest=True)
def get_public_courses():
    """Get courses available to everyone"""
    return frappe.get_all(
        "Course",
        filters={"published": 1},
        fields=["name", "title", "description"]
    )
```

`allow_guest=True` allows unauthenticated access

**Key Takeaways:**
- ✅ `@frappe.whitelist()` exposes functions as API
- ✅ Frappe handles authentication automatically
- ✅ Return dicts/lists - auto-converted to JSON
- ✅ Use `allow_guest=True` for public endpoints

---

## Tour #7: DocType (Database Model) (25 min)

**Files:**
- Schema: `lms/lms/doctype/course/course.json`
- Logic: `lms/lms/doctype/course/course.py`

**The Tour:**

**Step 1: Schema definition (JSON)**

The JSON file defines the database structure:

```json
{
  "name": "Course",
  "fields": [
    {
      "fieldname": "title",
      "fieldtype": "Data",
      "label": "Title",
      "reqd": 1
    },
    {
      "fieldname": "description",
      "fieldtype": "Text Editor",
      "label": "Description"
    },
    {
      "fieldname": "instructor",
      "fieldtype": "Link",
      "options": "User",
      "label": "Instructor"
    }
  ]
}
```

This creates a database table: `tabCourse`

**Step 2: Business logic (Python)**

```python
class Course(Document):
    def validate(self):
        """Called before saving"""
        if not self.title:
            frappe.throw("Title is required")

    def on_update(self):
        """Called after saving"""
        self.update_enrolled_count()

    def update_enrolled_count(self):
        """Custom method"""
        count = frappe.db.count("Course Enrollment",
            {"course": self.name})
        self.db_set("enrolled_count", count)
```

**Step 3: Querying from frontend**

```vue
<script setup>
const course = createResource({
  url: 'frappe.client.get',
  params: {
    doctype: 'Course',
    name: 'intro-to-python'
  }
})
</script>
```

**Key Takeaways:**
- ✅ JSON defines database schema
- ✅ Python class defines business logic
- ✅ Frappe auto-generates REST API
- ✅ Hooks like `validate()`, `on_update()` control behavior

---

## Self-Guided Tours

After completing the guided tours, explore these on your own:

1. **Quiz System** - `frontend/src/components/Quiz.vue`
2. **Assignment Submission** - `frontend/src/pages/AssignmentSubmission.vue`
3. **Batch Management** - `frontend/src/pages/Batch.vue`
4. **Settings Page** - `frontend/src/components/Settings/`
5. **Modal Patterns** - `frontend/src/components/Modals/`

---

## Next Steps

1. **Practice** → [EXERCISES.md](./EXERCISES.md)
2. **Contribute** → [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
3. **Reference** → [COMPREHENSIVE_GUIDE.md](./COMPREHENSIVE_GUIDE.md)

---

**Document Status:**
- ✅ **7 guided code tours**
- ✅ **Real code from the project**
- ✅ **Progressively building knowledge**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
