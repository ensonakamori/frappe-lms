# Debugging Guide

**Documented:** November 19, 2025

## Browser DevTools

### Vue DevTools

1. Install extension
2. Open browser DevTools → Vue tab
3. Inspect components, state, Pinia stores

### Console

```javascript
// Log in component
console.log('Value:', myValue.value)

// Watch changes
watch(myValue, (newVal) => {
  console.log('Changed to:', newVal)
})
```

### Network Tab

- Filter by "Fetch/XHR"
- Check failed requests (red)
- Inspect request/response

## Backend Debugging

```python
# In Python code
import frappe
frappe.logger().info(f"Debug: {value}")
```

View logs:
```bash
tail -f frappe-bench/logs/frappe.log
```

## Common Issues

See [FAQ.md#common-errors](./FAQ.md#common-errors)

**Last Updated:** November 19, 2025
