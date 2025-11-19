# API Documentation

**Documented:** November 19, 2025

## Auto-Generated REST API

Frappe auto-generates REST API for all DocTypes.

### List Documents

```
GET /api/resource/{doctype}
```

### Get One Document

```
GET /api/resource/{doctype}/{name}
```

### Create Document

```
POST /api/resource/{doctype}
```

### Update Document

```
PUT /api/resource/{doctype}/{name}
```

### Delete Document

```
DELETE /api/resource/{doctype}/{name}
```

## Custom Endpoints

See `lms/lms/api.py` for custom endpoints.

**From Frontend:**
```javascript
const data = createResource({
  url: 'lms.lms.api.function_name',
  params: { ... }
})
```

## Reference

- **Frappe Client API:** https://frappeframework.com/docs/user/en/api/rest
- **Code:** `lms/lms/api.py`

**Last Updated:** November 19, 2025
