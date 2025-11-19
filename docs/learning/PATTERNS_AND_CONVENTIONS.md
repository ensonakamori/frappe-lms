# Patterns and Conventions

**See:** [COMPREHENSIVE_GUIDE.md#part-2-patterns-and-conventions](./COMPREHENSIVE_GUIDE.md#part-2-patterns-and-conventions) for complete guide

Quick reference for code patterns used in this project.

## Component Pattern

✅ Always use Composition API with `<script setup>`:
```vue
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>
```

## Naming Conventions

- **Components:** PascalCase (`CourseCard.vue`)
- **Variables:** camelCase (`userName`)
- **Functions:** verbNoun (`fetchCourses`)
- **API endpoints:** snake_case (`get_user_courses`)

## More Patterns

See [COMPREHENSIVE_GUIDE.md#part-2-patterns-and-conventions](./COMPREHENSIVE_GUIDE.md#part-2-patterns-and-conventions)

**Last Updated:** November 19, 2025
