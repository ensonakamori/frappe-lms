# Testing Guide

**Documented:** November 19, 2025

## E2E Tests (Cypress)

```bash
# Run Cypress tests
cd frappe-lms
yarn test-local
```

This opens Cypress UI for running E2E tests.

## Backend Tests (Python)

```bash
cd apps/lms
python -m pytest lms/tests/
```

## Writing Tests

For now, focus on manual testing. Test automation is an advanced topic.

### Manual Testing Checklist

- [ ] Feature works as expected
- [ ] No console errors
- [ ] Works on desktop
- [ ] Works on mobile
- [ ] Loading states work
- [ ] Error states work
- [ ] Edge cases handled

**Last Updated:** November 19, 2025
