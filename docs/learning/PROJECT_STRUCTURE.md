# Project Structure Guide

**Documented:** November 19, 2025 | **Purpose:** Navigate the codebase confidently

This guide explains the folder structure and where to find (or add) different types of files.

---

## Complete Directory Tree

```
frappe-lms/
├── frontend/                    # Vue.js frontend application
│   ├── src/
│   │   ├── main.js             # App entry point
│   │   ├── App.vue             # Root component
│   │   ├── router.js           # Route definitions
│   │   ├── socket.js           # WebSocket connection
│   │   ├── translation.js      # i18n setup
│   │   ├── telemetry.ts        # Analytics
│   │   │
│   │   ├── pages/              # 📄 Route components (40+ files)
│   │   │   ├── Home/
│   │   │   │   ├── Home.vue
│   │   │   │   ├── StudentHome.vue
│   │   │   │   └── AdminHome.vue
│   │   │   ├── Courses.vue
│   │   │   ├── CourseDetail.vue
│   │   │   ├── Lesson.vue
│   │   │   ├── LessonForm.vue
│   │   │   ├── Batch.vue
│   │   │   ├── BatchForm.vue
│   │   │   ├── Quiz.vue
│   │   │   ├── Assignments.vue
│   │   │   └── ...
│   │   │
│   │   ├── components/         # 🧩 Reusable components (100+ files)
│   │   │   ├── CourseCard.vue
│   │   │   ├── Quiz.vue
│   │   │   ├── Assignment.vue
│   │   │   ├── AppSidebar.vue
│   │   │   ├── DesktopLayout.vue
│   │   │   ├── MobileLayout.vue
│   │   │   │
│   │   │   ├── Modals/         # Modal dialogs
│   │   │   │   ├── AssessmentModal.vue
│   │   │   │   ├── DiscussionModal.vue
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── Controls/       # Form controls
│   │   │   │   ├── CodeEditor.vue
│   │   │   │   ├── Link.vue
│   │   │   │   ├── Uploader.vue
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── Settings/       # Settings components
│   │   │   │   ├── BrandSettings.vue
│   │   │   │   ├── Categories.vue
│   │   │   │   └── ...
│   │   │   │
│   │   │   └── Notes/          # Note-taking components
│   │   │       └── Notes.vue
│   │   │
│   │   ├── stores/             # 🏪 Pinia state stores
│   │   │   ├── user.js         # User state
│   │   │   ├── session.js      # Session management
│   │   │   ├── settings.js     # App settings
│   │   │   └── sidebar.js      # Sidebar state
│   │   │
│   │   ├── utils/              # 🔧 Helper functions & composables
│   │   │   ├── index.js        # General utilities
│   │   │   ├── composables.js  # Vue composables
│   │   │   ├── dialogs.js      # Dialog helpers
│   │   │   ├── quiz.js         # Quiz helpers
│   │   │   ├── assignment.js   # Assignment helpers
│   │   │   ├── upload.js       # File upload
│   │   │   ├── dayjs.js        # Date formatting
│   │   │   └── ...
│   │   │
│   │   ├── assets/             # 🎨 Static assets
│   │   │   └── images/
│   │   │
│   │   └── styles/             # 💅 Global styles
│   │       └── index.css
│   │
│   ├── public/                 # Public assets
│   ├── package.json            # Frontend dependencies
│   ├── vite.config.js          # Vite configuration
│   ├── tailwind.config.js      # Tailwind configuration
│   └── tsconfig.json           # TypeScript configuration
│
├── lms/                        # 🐍 Python backend (Frappe app)
│   ├── lms/                    # Main module
│   │   ├── __init__.py
│   │   ├── api.py              # 🚀 API endpoints (main file!)
│   │   ├── utils.py            # Python utilities
│   │   ├── user.py             # User management
│   │   ├── md.py               # Markdown processing
│   │   ├── payments.py         # Payment integration
│   │   │
│   │   ├── doctype/            # 📊 Database models (DocTypes)
│   │   │   ├── course/
│   │   │   │   ├── course.py
│   │   │   │   ├── course.json
│   │   │   │   └── course.js
│   │   │   ├── lesson/
│   │   │   ├── quiz/
│   │   │   ├── course_enrollment/
│   │   │   ├── lms_batch/
│   │   │   └── ... (80+ doctypes)
│   │   │
│   │   ├── dashboard_chart/    # Dashboard visualizations
│   │   ├── report/             # Custom reports
│   │   ├── page/               # Custom pages in desk
│   │   ├── web_form/           # Public forms
│   │   └── workspace/          # Desk workspace
│   │
│   ├── hooks.py                # ⚙️ App configuration
│   ├── install.py              # Installation logic
│   ├── routing.py              # Custom routing
│   ├── patches/                # Database migrations
│   ├── fixtures/               # Initial data
│   └── ...
│
├── docs/                       # 📚 Documentation
│   └── learning/               # ← You are here!
│       ├── README.md
│       ├── GETTING_STARTED.md
│       ├── VUE_FOR_REACT_DEVS.md
│       └── ...
│
├── cypress/                    # 🧪 E2E tests
│   ├── e2e/
│   └── fixtures/
│
├── .github/                    # GitHub configuration
│   └── workflows/
│
├── package.json                # Root package.json
├── pyproject.toml              # Python project config
├── README.md                   # Project README
└── ...
```

---

## Frontend Structure Deep Dive

### `/frontend/src/pages/` - Route Components

**Purpose:** Components that are mapped to routes

**Pattern:** One page = one route

```
pages/
├── Home/Home.vue               → /
├── Courses.vue                 → /courses
├── CourseDetail.vue            → /courses/:courseName
├── Lesson.vue                  → /courses/:courseName/learn/:chapterNumber-:lessonNumber
├── LessonForm.vue              → /courses/:courseName/learn/.../edit
├── Batch.vue                   → /batches/:batchName
└── Profile.vue                 → /user/:username
```

**When to add a file here:**
- ✅ Creating a new route/page
- ✅ Major feature that needs its own URL

**Example:**
```vue
<!-- pages/MyCourse.vue -->
<script setup>
// Page logic
</script>

<template>
  <div>My new course page</div>
</template>
```

Then add route in `router.js`:
```javascript
{
  path: '/my-course',
  name: 'MyCourse',
  component: () => import('@/pages/MyCourse.vue')
}
```

### `/frontend/src/components/` - Reusable Components

**Purpose:** Reusable UI components used across multiple pages

**Organization:**
```
components/
├── CourseCard.vue              # Simple component (one file)
├── Quiz.vue
├── Assignment.vue
│
├── Modals/                     # Related components grouped
│   ├── AssessmentModal.vue
│   ├── DiscussionModal.vue
│   └── ReviewModal.vue
│
├── Controls/                   # Form controls
│   ├── CodeEditor.vue
│   ├── Link.vue
│   └── Uploader.vue
│
└── Settings/                   # Settings-specific
    ├── BrandSettings.vue
    └── Categories.vue
```

**Naming Conventions:**
- PascalCase: `CourseCard.vue`, `AssignmentModal.vue`
- Descriptive: `BatchStudents.vue` not `Students.vue`
- Grouped in folders when related

**When to add a file here:**
- ✅ Reusable component used in 2+ places
- ✅ Self-contained UI piece (modal, card, form control)
- ❌ Not for one-off components used in only one page (keep those in the page file)

### `/frontend/src/stores/` - Pinia Stores

**Purpose:** Global application state

**Current stores:**
```
stores/
├── user.js          # Current user data
├── session.js       # Session management (isLoggedIn, etc.)
├── settings.js      # App settings
└── sidebar.js       # Sidebar collapse state
```

**When to add a file here:**
- ✅ State needed across multiple components
- ✅ State that persists during navigation
- ❌ Not for component-specific state (use `ref()` in component)

**Example:**
```javascript
// stores/course.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useCourseStore = defineStore('course', () => {
  const enrolledCourses = ref([])

  function addEnrollment(course) {
    enrolledCourses.value.push(course)
  }

  return { enrolledCourses, addEnrollment }
})
```

### `/frontend/src/utils/` - Utility Functions

**Purpose:** Helper functions, composables, and utilities

**Organization:**
```
utils/
├── index.js          # General utilities
├── composables.js    # Vue composables (like React hooks)
├── quiz.js           # Quiz-specific helpers
├── assignment.js     # Assignment helpers
├── upload.js         # File upload utilities
├── dayjs.js          # Date formatting setup
└── code.ts           # Code editor utilities
```

**When to add a file here:**
- ✅ Reusable logic (composables)
- ✅ Helper functions used in multiple components
- ✅ API call wrappers
- ✅ Data transformation utilities

**Example:**
```javascript
// utils/useDebounce.js
import { ref, watch } from 'vue'

export function useDebounce(value, delay = 300) {
  const debouncedValue = ref(value)

  watch(value, (newVal) => {
    setTimeout(() => {
      debouncedValue.value = newVal
    }, delay)
  })

  return debouncedValue
}
```

---

## Backend Structure Deep Dive

### `/lms/lms/api.py` - API Endpoints

**THE most important backend file!**

**Purpose:** Define custom API endpoints that frontend calls

**Example structure:**
```python
import frappe

@frappe.whitelist()
def get_user_info():
    """Get current user information"""
    user = frappe.session.user
    return {
        "name": user,
        "full_name": frappe.db.get_value("User", user, "full_name")
    }

@frappe.whitelist()
def enroll_in_course(course):
    """Enroll user in a course"""
    enrollment = frappe.get_doc({
        "doctype": "Course Enrollment",
        "course": course,
        "student": frappe.session.user
    })
    enrollment.insert()
    return {"success": True}

@frappe.whitelist(allow_guest=True)
def get_public_courses():
    """Get courses available to guests"""
    return frappe.get_all("Course", filters={"published": 1})
```

**Key points:**
- `@frappe.whitelist()` makes function callable via API
- `allow_guest=True` allows unauthenticated access
- Called from frontend: `lms.lms.api.function_name`

### `/lms/lms/doctype/` - Database Models

**Purpose:** Define database structure and business logic

**Structure per DocType:**
```
doctype/
└── course/
    ├── course.json       # Schema definition (fields, permissions)
    ├── course.py         # Business logic (validation, hooks)
    ├── course.js         # Client-side logic (desk form behavior)
    └── test_course.py    # Tests
```

**Example - course.py:**
```python
import frappe
from frappe.model.document import Document

class Course(Document):
    def validate(self):
        """Called before saving"""
        if not self.title:
            frappe.throw("Title is required")

    def on_submit(self):
        """Called when course is published"""
        self.send_notifications()

    def send_notifications(self):
        # Custom logic
        pass
```

**When to create a new DocType:**
- ✅ New database table needed
- ✅ New entity type (like "Certificate", "Badge")

### `/lms/lms/utils.py` - Backend Utilities

**Purpose:** Helper functions used across the backend

**Example:**
```python
import frappe

def get_user_courses(user):
    """Get all courses for a user"""
    return frappe.get_all(
        "Course Enrollment",
        filters={"student": user},
        fields=["course"]
    )

def validate_quiz_submission(quiz, answers):
    """Validate quiz submission"""
    # Validation logic
    pass
```

---

## Key Files Reference

### Files You'll Edit Often

| File | Purpose | When to Edit |
|------|---------|--------------|
| `frontend/src/router.js` | Route definitions | Adding new pages |
| `frontend/src/pages/...` | Page components | Creating/editing pages |
| `frontend/src/components/...` | Reusable components | Creating UI components |
| `frontend/src/stores/...` | Global state | Managing app state |
| `lms/lms/api.py` | API endpoints | Adding backend logic |
| `lms/lms/doctype/...` | Database models | Database changes |

### Configuration Files

| File | Purpose |
|------|---------|
| `frontend/vite.config.js` | Vite build configuration |
| `frontend/tailwind.config.js` | Tailwind CSS customization |
| `frontend/package.json` | Frontend dependencies |
| `lms/hooks.py` | Frappe app configuration |
| `pyproject.toml` | Python dependencies |

### Documentation Files

| File | Purpose |
|------|---------|
| `README.md` | Project overview |
| `docs/learning/README.md` | **Learning path hub (start here!)** |
| `docs/learning/*.md` | Detailed guides |

---

## Finding Your Way Around

### Common Tasks and Where to Look

#### Task: Add a New Page

1. Create page component: `frontend/src/pages/MyPage.vue`
2. Add route: `frontend/src/router.js`
3. Link to it: `<RouterLink to="/my-page">My Page</RouterLink>`

#### Task: Add a New API Endpoint

1. Add function: `lms/lms/api.py`
2. Use `@frappe.whitelist()` decorator
3. Call from frontend: `createResource({ url: 'lms.lms.api.my_function' })`

#### Task: Create a Reusable Component

1. Create: `frontend/src/components/MyComponent.vue`
2. Import: `import MyComponent from '@/components/MyComponent.vue'`
3. Use: `<MyComponent />`

#### Task: Add Global State

1. Create store: `frontend/src/stores/myStore.js`
2. Use in component: `const myStore = useMyStore()`

#### Task: Add a Database Table

1. Create DocType via Frappe desk: Customize → DocType → New
2. Define fields in JSON
3. Add logic in Python file
4. Query from frontend using frappe.client methods

---

## File Naming Conventions

### Frontend (Vue)

**Components:**
- ✅ PascalCase: `CourseCard.vue`, `AssignmentModal.vue`
- ✅ Descriptive: `BatchStudents.vue` not `Students.vue`
- ❌ Not kebab-case: `course-card.vue` (Vue 3 allows both, but we use PascalCase)

**Utilities:**
- ✅ camelCase: `useDebounce.js`, `formatDate.js`
- ✅ Grouped by feature: `quiz.js`, `assignment.js`

**Stores:**
- ✅ camelCase: `user.js`, `session.js`
- ✅ Singular: `user.js` not `users.js`

### Backend (Python)

**Files:**
- ✅ snake_case: `api.py`, `utils.py`, `user.py`

**DocTypes:**
- ✅ PascalCase folders: `course/`, `lms_batch/`
- ✅ snake_case files: `course.py`, `lms_batch.py`

**Functions:**
- ✅ snake_case: `get_user_info()`, `enroll_in_course()`

---

## Import Aliases

### Frontend Aliases

```javascript
// @ = /frontend/src
import MyComponent from '@/components/MyComponent.vue'
import { useUserStore } from '@/stores/user'
import { formatDate } from '@/utils'
```

**Configured in:** `frontend/vite.config.js`

```javascript
alias: {
  '@': path.resolve(__dirname, 'src'),
}
```

---

## Next Steps

1. **Understand the architecture** → [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
2. **See data flow** → [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
3. **Follow a code tour** → [CODE_TOURS.md](./CODE_TOURS.md)
4. **Learn the patterns** → [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)

---

**Document Status:**
- ✅ **Complete project structure guide**
- ✅ **Explains where to find and add files**
- ✅ **Naming conventions included**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
