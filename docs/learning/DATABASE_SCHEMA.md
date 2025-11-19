# Database Schema

**Documented:** November 19, 2025

## Main DocTypes

### Course
- Fields: title, description, instructor, published, image
- Related: Lesson, Chapter, Course Enrollment

### Lesson
- Fields: title, content, course, chapter, lesson_index
- Types: Article, Video, Quiz

### Course Enrollment
- Fields: course, student, progress, completion_date

### Quiz
- Fields: title, questions, passing_score

### Assignment
- Fields: title, description, course

## Viewing Schema

1. Open Frappe desk: `http://learning.test:8000/app`
2. Go to: Customize → DocType
3. Search for doctype (e.g., "Course")
4. View fields

## Querying

**Python:**
```python
frappe.get_all("Course", fields=["name", "title"])
```

**JavaScript:**
```javascript
createResource({
  url: 'frappe.client.get_list',
  params: { doctype: 'Course' }
})
```

**Last Updated:** November 19, 2025
