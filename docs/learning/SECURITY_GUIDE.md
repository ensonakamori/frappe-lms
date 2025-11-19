# Security Guide

**Documented:** November 19, 2025

## Frontend Security

### XSS Prevention

✅ Vue automatically escapes HTML in templates:
```vue
<p>{{ userInput }}</p>  <!-- Safe -->
```

❌ Don't use `v-html` with user input:
```vue
<div v-html="userInput"></div>  <!-- Dangerous! -->
```

### API Calls

✅ Frappe handles authentication automatically
✅ Always validate on backend, not just frontend
✅ Never expose sensitive data in frontend code

## Backend Security

Frappe provides:
- Built-in authentication
- Permission system
- SQL injection prevention (ORM)
- CSRF protection

## Best Practices

1. Never commit secrets or API keys
2. Use `.env` files for sensitive config (never commit)
3. Validate user input on backend
4. Check permissions before database operations
5. Use HTTPS in production

**Last Updated:** November 19, 2025
