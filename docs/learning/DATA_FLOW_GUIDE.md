# Data Flow Guide

**See:** [COMPREHENSIVE_GUIDE.md#part-1-data-flow-guide](./COMPREHENSIVE_GUIDE.md#part-1-data-flow-guide) for detailed explanation

This is a quick reference. The comprehensive guide has complete examples.

## Request Flow Summary

```
User Action
  ↓
Vue Router (if navigation)
  ↓
Vue Component Mount
  ↓
createResource() API Call
  ↓
Frappe Backend
  ↓
Database Query
  ↓
JSON Response
  ↓
Vue Component Update
```

## Example Flow

See full example in [COMPREHENSIVE_GUIDE.md](./COMPREHENSIVE_GUIDE.md#understanding-request-flow)

**Last Updated:** November 19, 2025
