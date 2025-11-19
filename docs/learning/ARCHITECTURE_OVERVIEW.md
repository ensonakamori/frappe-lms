# Architecture Overview - Frappe LMS

**Documented:** November 19, 2025 | **For:** React developers new to Vue and Frappe

This document explains the high-level architecture of Frappe LMS. After reading this, you'll understand how all the pieces fit together.

---

## Table of Contents

1. [The 10,000-Foot View](#the-10000-foot-view)
2. [Tech Stack Summary](#tech-stack-summary)
3. [Frontend Architecture (Vue.js)](#frontend-architecture-vuejs)
4. [Backend Architecture (Frappe Framework)](#backend-architecture-frappe-framework)
5. [How Frontend and Backend Communicate](#how-frontend-and-backend-communicate)
6. [Database Layer](#database-layer)
7. [Request Lifecycle](#request-lifecycle)
8. [Key Architectural Patterns](#key-architectural-patterns)
9. [File Organization](#file-organization)

---

## The 10,000-Foot View

### What is Frappe LMS?

Frappe LMS is a **Learning Management System** built on two main parts:

```
┌─────────────────────────────────────────────────────┐
│                   Frappe LMS                        │
├──────────────────────┬──────────────────────────────┤
│      FRONTEND        │         BACKEND              │
│                      │                              │
│  Vue.js 3 + Vite     │   Frappe Framework (Python)  │
│  - Components        │   - ORM (DocTypes)          │
│  - Pages             │   - API Endpoints           │
│  - Routing           │   - Business Logic          │
│  - State (Pinia)     │   - Authentication          │
│  - UI (Tailwind)     │   - Background Jobs         │
└──────────────────────┴──────────────────────────────┘
          ↓                        ↓
    User's Browser            Web Server
                               ↓
                          MariaDB Database
```

### For React Developers: Mental Model

If you've worked with a typical React app:

**Traditional MERN Stack:**
- React frontend
- Express.js API
- MongoDB database
- Node.js runtime

**Frappe LMS Stack:**
- Vue.js frontend (instead of React)
- Frappe API (instead of Express)
- MariaDB database (instead of MongoDB)
- Python runtime (instead of Node.js)

🧠 **Think of Frappe as:** Django + Admin Panel + ORM + API Generator all in one

---

## Tech Stack Summary

### Frontend
- **Framework:** Vue.js 3 (Composition API)
- **Build Tool:** Vite 5
- **Router:** Vue Router 4
- **State:** Pinia 2
- **Styling:** Tailwind CSS 3
- **Language:** JavaScript + TypeScript
- **UI Components:** Frappe UI library

### Backend
- **Framework:** Frappe Framework (Python)
- **Language:** Python 3.10+
- **Database:** MariaDB 10.6+
- **ORM:** Frappe ORM (built-in)
- **Cache:** Redis
- **Task Queue:** Redis Queue (RQ)
- **API:** REST (auto-generated from DocTypes)

📚 **Details:** [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)

---

## Frontend Architecture (Vue.js)

### Directory Structure

```
frontend/
├── src/
│   ├── main.js              # App entry point
│   ├── App.vue              # Root component
│   ├── router.js            # Route definitions
│   │
│   ├── pages/               # Route components (like Next.js pages)
│   │   ├── Home/
│   │   │   └── Home.vue
│   │   ├── Courses.vue
│   │   ├── CourseDetail.vue
│   │   └── Lesson.vue
│   │
│   ├── components/          # Reusable components
│   │   ├── CourseCard.vue
│   │   ├── Quiz.vue
│   │   └── Modals/
│   │
│   ├── stores/              # Pinia state stores
│   │   ├── user.js
│   │   ├── session.js
│   │   └── settings.js
│   │
│   └── utils/               # Helper functions
│       ├── index.js
│       └── composables.js
│
├── package.json
└── vite.config.js          # Vite configuration
```

### Key Concepts

#### 1. Single Page Application (SPA)

Like your React apps, this is an SPA:
- Client-side routing (Vue Router)
- No page reloads when navigating
- Fast, app-like experience

#### 2. Component-Based

Everything is a component:

```vue
<!-- CourseCard.vue -->
<script setup>
const props = defineProps({
  course: Object
})
</script>

<template>
  <div class="course-card">
    <h3>{{ course.title }}</h3>
    <p>{{ course.description }}</p>
  </div>
</template>
```

#### 3. Pages vs Components

**Pages** (in `src/pages/`):
- Mapped to routes
- Top-level views
- Examples: Home, Courses, Lesson

**Components** (in `src/components/`):
- Reusable UI pieces
- Used inside pages
- Examples: CourseCard, Quiz, Button

#### 4. State Management (Pinia)

Global state lives in stores:

```javascript
// stores/user.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useUserStore = defineStore('user', () => {
  const currentUser = ref(null)
  const isLoggedIn = ref(false)

  return { currentUser, isLoggedIn }
})
```

Used in components:

```vue
<script setup>
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()
</script>

<template>
  <p v-if="userStore.isLoggedIn">Welcome {{ userStore.currentUser.name }}</p>
</template>
```

🧠 **React equivalent:** Redux, Zustand, or Context API

---

## Backend Architecture (Frappe Framework)

### What is Frappe Framework?

Frappe is a **full-stack web framework** written in Python. Think of it as:
- Django (web framework) +
- Django Admin (admin interface) +
- Django REST Framework (API) +
- Celery (background jobs) +
- Much more

### Directory Structure

```
lms/                         # The Frappe app
├── lms/                     # Main module
│   ├── doctype/             # Database models (like Django models)
│   │   ├── course/
│   │   │   ├── course.py    # Course model logic
│   │   │   └── course.json  # Course schema definition
│   │   ├── lesson/
│   │   └── quiz/
│   │
│   ├── api.py               # API endpoints
│   ├── utils.py             # Helper functions
│   └── user.py              # User-related logic
│
├── hooks.py                 # App hooks and configuration
└── patches/                 # Database migrations
```

### Key Concepts

#### 1. DocTypes (Database Models)

**DocType** = Database model + admin form + API

Example: `Course` DocType

**Schema (course.json):**
```json
{
  "name": "Course",
  "fields": [
    {"fieldname": "title", "fieldtype": "Data"},
    {"fieldname": "description", "fieldtype": "Text"},
    {"fieldname": "instructor", "fieldtype": "Link", "options": "User"}
  ]
}
```

**Logic (course.py):**
```python
import frappe
from frappe.model.document import Document

class Course(Document):
    def validate(self):
        # Custom validation
        if not self.title:
            frappe.throw("Title is required")

    def on_submit(self):
        # Called when course is published
        self.send_notifications()
```

🧠 **React equivalent:** Think of DocTypes like Mongoose schemas + REST controllers combined

#### 2. API Endpoints

Frappe provides two types of APIs:

**A. Auto-generated REST API** (from DocTypes):
```
GET    /api/resource/Course              # List courses
GET    /api/resource/Course/{name}       # Get course
POST   /api/resource/Course              # Create course
PUT    /api/resource/Course/{name}       # Update course
DELETE /api/resource/Course/{name}       # Delete course
```

**B. Custom API endpoints** (in `api.py`):
```python
# lms/lms/api.py
import frappe

@frappe.whitelist()
def get_user_info():
    """Custom API endpoint"""
    user = frappe.session.user
    return {
        "name": user,
        "full_name": frappe.db.get_value("User", user, "full_name")
    }
```

Called from frontend:
```javascript
// Frontend call
const response = await fetch('/api/method/lms.lms.api.get_user_info')
const data = await response.json()
```

#### 3. Frappe UI Library Integration

The frontend uses `frappe-ui` library for API calls:

```javascript
import { createResource } from 'frappe-ui'

const userInfo = createResource({
  url: 'lms.lms.api.get_user_info',
  auto: true  // Auto-fetch on mount
})

// Access data
console.log(userInfo.data)
```

---

## How Frontend and Backend Communicate

### Request Flow

```
┌─────────────┐
│   Browser   │
│  (Vue.js)   │
└──────┬──────┘
       │ 1. User clicks "View Course"
       │
       ▼
┌─────────────────────┐
│   Vue Router        │
│  routes to /course  │
└──────┬──────────────┘
       │ 2. CourseDetail.vue loads
       │
       ▼
┌──────────────────────┐
│  createResource()    │
│  (frappe-ui)         │
└──────┬───────────────┘
       │ 3. HTTP GET /api/resource/Course/course-name
       │
       ▼
┌──────────────────────────────┐
│   Frappe Backend (Python)    │
│  1. Authenticate user         │
│  2. Check permissions         │
│  3. Query database            │
│  4. Return JSON               │
└──────┬───────────────────────┘
       │ 4. JSON response
       ▼
┌──────────────────────┐
│  Vue Component       │
│  Renders course data │
└──────────────────────┘
```

### Example: Fetching a Course

**Frontend (Vue):**
```vue
<!-- CourseDetail.vue -->
<script setup>
import { createResource } from 'frappe-ui'
import { useRoute } from 'vue-router'

const route = useRoute()

// Fetch course data
const course = createResource({
  url: 'frappe.client.get',
  params: {
    doctype: 'Course',
    name: route.params.courseName
  },
  auto: true
})
</script>

<template>
  <div v-if="course.data">
    <h1>{{ course.data.title }}</h1>
    <p>{{ course.data.description }}</p>
  </div>
  <div v-else-if="course.loading">
    Loading...
  </div>
</template>
```

**Backend (Frappe):**
```python
# Auto-handled by Frappe!
# The Course DocType definition is enough
```

---

## Database Layer

### MariaDB Structure

Frappe automatically creates database tables from DocTypes:

**DocType Definition:**
```json
{
  "name": "Course",
  "fields": [
    {"fieldname": "title", "fieldtype": "Data"},
    {"fieldname": "description", "fieldtype": "Text"}
  ]
}
```

**Generated Table:**
```sql
CREATE TABLE `tabCourse` (
  `name` VARCHAR(140) PRIMARY KEY,
  `title` VARCHAR(140),
  `description` TEXT,
  `creation` DATETIME,
  `modified` DATETIME,
  `owner` VARCHAR(140),
  `modified_by` VARCHAR(140)
);
```

🎯 **Key Point:** You rarely write SQL directly - Frappe ORM handles it

### Querying Data

**Python (Backend):**
```python
# Get all courses
courses = frappe.get_all('Course', fields=['title', 'description'])

# Get specific course
course = frappe.get_doc('Course', 'intro-to-python')

# Create course
course = frappe.get_doc({
    'doctype': 'Course',
    'title': 'New Course'
})
course.insert()
```

**JavaScript (Frontend):**
```javascript
// Using frappe-ui
const courses = createResource({
  url: 'frappe.client.get_list',
  params: {
    doctype: 'Course',
    fields: ['title', 'description']
  }
})
```

---

## Request Lifecycle

### Complete Flow: User Views a Course

1. **User navigates** to `/courses/intro-to-python`

2. **Vue Router** matches route and loads `CourseDetail.vue`

3. **Component mounts**, `createResource` auto-fetches:
   ```
   GET /api/resource/Course/intro-to-python
   ```

4. **Frappe receives request:**
   - Checks session (is user logged in?)
   - Checks permissions (can user view this course?)
   - Queries database
   - Returns JSON

5. **Vue component** receives data and renders

6. **User clicks "Enroll"**

7. **Vue emits** `@click` event, calls API:
   ```javascript
   await frappe.call('lms.lms.api.enroll_in_course', {
     course: 'intro-to-python'
   })
   ```

8. **Backend processes:**
   ```python
   @frappe.whitelist()
   def enroll_in_course(course):
       enrollment = frappe.get_doc({
           'doctype': 'Course Enrollment',
           'course': course,
           'student': frappe.session.user
       })
       enrollment.insert()
       return {'success': True}
   ```

9. **Frontend updates** UI to show enrolled state

---

## Key Architectural Patterns

### 1. Component Composition

**Pattern:** Small, focused components composed together

```vue
<!-- Lesson.vue -->
<template>
  <div>
    <LessonHeader :lesson="lesson" />
    <LessonContent :content="lesson.content" />
    <LessonQuiz v-if="lesson.quiz" :quiz="lesson.quiz" />
    <LessonNavigation :prev="prev" :next="next" />
  </div>
</template>
```

### 2. Resource Pattern (frappe-ui)

**Pattern:** Declarative data fetching

```javascript
const courses = createResource({
  url: 'frappe.client.get_list',
  params: { doctype: 'Course' },
  auto: true,
  onSuccess(data) {
    console.log('Courses loaded:', data)
  }
})

// Access:
courses.data     // The data
courses.loading  // Loading state
courses.error    // Error state
courses.reload() // Refetch
```

🧠 **React equivalent:** React Query / SWR

### 3. Store Pattern (Pinia)

**Pattern:** Global state in stores

```javascript
// stores/user.js
export const useUserStore = defineStore('user', () => {
  const user = ref(null)
  const isLoggedIn = computed(() => !!user.value)

  function login(userData) {
    user.value = userData
  }

  return { user, isLoggedIn, login }
})
```

### 4. Composables Pattern

**Pattern:** Reusable logic (like React hooks)

```javascript
// useForm.js
export function useForm(initialValues) {
  const values = ref(initialValues)
  const errors = ref({})

  const validate = () => {
    // Validation logic
  }

  const submit = async () => {
    if (validate()) {
      // Submit logic
    }
  }

  return { values, errors, validate, submit }
}
```

---

## File Organization

### Frontend Files You'll Edit Most

```
frontend/src/
├── pages/              # Add new pages here
│   └── MyCourse.vue
│
├── components/         # Add reusable components
│   └── MyComponent.vue
│
├── stores/             # Add global state
│   └── myStore.js
│
├── utils/              # Add helper functions
│   └── myHelper.js
│
└── router.js           # Add routes here
```

### Backend Files You'll Edit Most

```
lms/lms/
├── doctype/            # Add new models
│   └── my_model/
│
├── api.py              # Add API endpoints
│
└── utils.py            # Add helper functions
```

---

## Next Steps

1. **Understand the structure** → [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
2. **See it in action** → [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
3. **Follow a tour** → [CODE_TOURS.md](./CODE_TOURS.md)
4. **Learn the patterns** → [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)

---

**Document Status:**
- ✅ **Complete architecture overview**
- ✅ **Explains frontend and backend separately**
- ✅ **Shows how they communicate**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
