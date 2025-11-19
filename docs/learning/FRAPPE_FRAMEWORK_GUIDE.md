# Frappe Framework Guide for Frontend Developers

**Documented:** November 19, 2025 | **For:** React/Vue developers learning Frappe

**Note:** Most concepts are covered in [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md). This guide adds Frappe-specific details.

---

## What is Frappe?

Frappe is a full-stack web framework written in Python. Think of it as:
- Django (web framework)
- + Django Admin (auto-generated admin interface)
- + Django REST Framework (auto-generated API)
- + Celery (background jobs)
- + Much more

**For frontend developers:** You mainly interact with Frappe via its REST API. The backend team handles most Frappe-specific code.

---

## DocTypes - The Core Concept

A DocType = Database Model + Admin Form + REST API

**Example:** Course DocType

**Automatically provides:**
- Database table: `tabCourse`
- Admin form to create/edit courses
- REST API endpoints:
  - `GET /api/resource/Course` - List courses
  - `GET /api/resource/Course/{name}` - Get one course
  - `POST /api/resource/Course` - Create course
  - `PUT /api/resource/Course/{name}` - Update course
  - `DELETE /api/resource/Course/{name}` - Delete course

**From frontend:**
```javascript
const course = createResource({
  url: 'frappe.client.get',
  params: {
    doctype: 'Course',
    name: 'intro-to-python'
  }
})
```

---

## Common API Methods

### Get One Document

```javascript
const doc = createResource({
  url: 'frappe.client.get',
  params: {
    doctype: 'Course',
    name: 'course-name'
  }
})
```

### Get List

```javascript
const docs = createResource({
  url: 'frappe.client.get_list',
  params: {
    doctype: 'Course',
    fields: ['name', 'title', 'description'],
    filters: { published: 1 },
    limit: 20
  }
})
```

### Create Document

```javascript
const create = createResource({
  url: 'frappe.client.insert'
})

create.submit({
  doc: {
    doctype: 'Course',
    title: 'New Course',
    description: 'Course description'
  }
})
```

### Update Document

```javascript
const update = createResource({
  url: 'frappe.client.set_value'
})

update.submit({
  doctype: 'Course',
  name: 'course-name',
  fieldname: 'title',
  value: 'New Title'
})
```

---

## Custom API Endpoints

Backend developers create custom endpoints in `lms/lms/api.py`:

```python
@frappe.whitelist()
def enroll_in_course(course):
    # Custom logic
    return {"success": True}
```

Call from frontend:
```javascript
const enroll = createResource({
  url: 'lms.lms.api.enroll_in_course'
})

enroll.submit({ course: 'course-name' })
```

---

## Authentication

Frappe handles authentication automatically:
- Session-based (cookies)
- Automatically checks permissions
- Frontend doesn't need to handle auth tokens

**Login:** `/login` (handled by Frappe)
**Logout:** `/logout` (handled by Frappe)

**Get current user:**
```javascript
import { sessionStore } from '@/stores/session'

const { isLoggedIn } = sessionStore()
```

---

## Permissions

Frappe checks permissions automatically:
- If user doesn't have permission, API returns 403
- Configure permissions in DocType settings (backend task)

**Frontend handling:**
```javascript
const course = createResource({
  url: 'frappe.client.get',
  params: { doctype: 'Course', name: 'course-name' },
  onError(error) {
    if (error.httpStatus === 403) {
      alert('You don't have permission to view this course')
    }
  }
})
```

---

## Further Reading

- **Architecture:** [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
- **Official Docs:** https://frappeframework.com/docs
- **API Reference:** https://frappeframework.com/docs/user/en/api

---

**Last Updated:** November 19, 2025
