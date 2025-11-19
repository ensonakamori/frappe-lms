# Making Your First Contribution

**Documented:** November 19, 2025 | **Purpose:** Guide to your first PR

This guide will help you make your first meaningful contribution to Frappe LMS.

---

## Before You Start

### Prerequisites

- [ ] Completed [GETTING_STARTED.md](./GETTING_STARTED.md) setup
- [ ] Read [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)
- [ ] Completed at least 3 exercises from [EXERCISES.md](./EXERCISES.md)
- [ ] Followed code tours in [CODE_TOURS.md](./CODE_TOURS.md)
- [ ] App running locally

### Skills Check

You should be comfortable with:
- ✅ Creating Vue components
- ✅ Using `ref()` and `computed()`
- ✅ Making API calls with `createResource`
- ✅ Basic Git commands
- ❓ If not, go back and practice more!

---

## Step 1: Find an Issue

### Good First Issues

Look for issues labeled:
- `good first issue`
- `beginner friendly`
- `documentation`
- `enhancement`

### Where to Find Them

1. **GitHub Issues:** https://github.com/frappe/lms/issues
2. **Filter by labels:** "good first issue"
3. **Telegram group:** https://t.me/frappelms

### Ideal First Contributions

✅ **Good choices:**
- Fix typos in UI text
- Improve button styling
- Add loading states
- Add helpful error messages
- Improve form validation
- Add keyboard shortcuts
- Accessibility improvements

❌ **Avoid for first PR:**
- Major architecture changes
- Database migrations
- Authentication changes
- Performance optimizations

---

## Step 2: Set Up Your Branch

```bash
# Make sure you're on the latest code
cd apps/lms
git checkout develop
git pull origin develop

# Create a new branch
# Format: type/short-description
git checkout -b fix/course-card-styling
# or
git checkout -b feat/add-search-filter
# or
git checkout -b docs/update-readme
```

**Branch naming:**
- `fix/` - Bug fixes
- `feat/` - New features
- `docs/` - Documentation
- `refactor/` - Code improvements
- `test/` - Adding tests

---

## Step 3: Make Your Changes

### Example: Fix Course Card Styling

**Issue:** "Course cards have inconsistent padding on mobile"

**Solution:**

1. **Find the file:**
   ```bash
   # Search for CourseCard component
   find frontend/src -name "CourseCard.vue"
   ```

2. **Open and edit:**
   ```vue
   <!-- frontend/src/components/CourseCard.vue -->
   <template>
     <div class="course-card p-4 md:p-6">  <!-- Changed padding -->
       <h3>{{ course.title }}</h3>
     </div>
   </template>
   ```

3. **Test on different screen sizes:**
   - Desktop (>1024px)
   - Tablet (768-1024px)
   - Mobile (<768px)

4. **Check for console errors**

### Example: Add Loading Skeleton

**Issue:** "Show skeleton instead of 'Loading...' text"

**Solution:**

1. **Create skeleton component:**
   ```vue
   <!-- frontend/src/components/CourseSkeleton.vue -->
   <template>
     <div class="animate-pulse">
       <div class="h-48 bg-gray-200 rounded mb-4"></div>
       <div class="h-6 bg-gray-200 rounded w-3/4 mb-2"></div>
       <div class="h-4 bg-gray-200 rounded w-full"></div>
     </div>
   </template>
   ```

2. **Use it:**
   ```vue
   <!-- In Courses.vue -->
   <script setup>
   import CourseSkeleton from '@/components/CourseSkeleton.vue'
   </script>

   <template>
     <div v-if="courses.loading" class="grid grid-cols-3 gap-4">
       <CourseSkeleton v-for="i in 6" :key="i" />
     </div>
   </template>
   ```

---

## Step 4: Test Thoroughly

### Testing Checklist

- [ ] Feature works as expected
- [ ] No console errors
- [ ] No console warnings
- [ ] Works on desktop
- [ ] Works on mobile
- [ ] Works in different browsers (Chrome, Firefox, Safari)
- [ ] Doesn't break existing functionality
- [ ] Loading states work
- [ ] Error states work
- [ ] Edge cases handled

### Manual Testing

```bash
# Start the app
bench start

# Visit affected pages
# Click around
# Try to break it!
```

---

## Step 5: Commit Your Changes

### Write a Good Commit Message

**Format:**
```
type: brief description

Detailed explanation (optional)
- What changed
- Why it changed
- Any breaking changes
```

**Examples:**

```bash
# Good ✅
git commit -m "fix: course card padding on mobile screens

- Changed padding from p-4 to p-4 md:p-6
- Ensures consistent spacing across screen sizes
- Tested on iPhone 12 and iPad"

# Good ✅
git commit -m "feat: add loading skeleton for course cards

- Created CourseSkeleton component
- Replaced 'Loading...' text with skeleton
- Improves perceived performance"

# Bad ❌
git commit -m "fix stuff"

# Bad ❌
git commit -m "updated files"
```

### Commit Command

```bash
# Stage your changes
git add frontend/src/components/CourseCard.vue

# Commit
git commit -m "fix: course card padding on mobile screens"

# Check your commit
git log -1
```

---

## Step 6: Push Your Branch

```bash
# Push to your branch
git push -u origin fix/course-card-styling

# If push fails, make sure branch name follows pattern: claude/*
# This is configured in the project settings
```

---

## Step 7: Create a Pull Request

### Before Creating PR

- [ ] All tests passing locally
- [ ] No console errors
- [ ] Code follows project conventions
- [ ] Commit messages are clear
- [ ] Branch is up to date with develop

### PR Title

Follow the same format as commit messages:

```
fix: Course card padding on mobile screens
feat: Add loading skeleton for course cards
docs: Update getting started guide
```

### PR Description Template

```markdown
## Description
Brief description of what this PR does.

## Changes
- List of changes
- What was added/modified
- Why it was needed

## Screenshots (if UI changes)
Before:
[Attach screenshot]

After:
[Attach screenshot]

## Testing
- [ ] Tested on desktop
- [ ] Tested on mobile
- [ ] No console errors
- [ ] Works in Chrome, Firefox, Safari

## Related Issue
Closes #123
```

### Example PR

```markdown
## Description
Fixes inconsistent padding on course cards across different screen sizes.

## Changes
- Updated CourseCard.vue padding classes
- Changed from `p-4` to `p-4 md:p-6`
- Ensures 16px padding on mobile, 24px on desktop

## Screenshots
Before:
[Screenshot showing cramped mobile view]

After:
[Screenshot showing improved spacing]

## Testing
- [x] Tested on iPhone 12 Pro (375px width)
- [x] Tested on iPad Pro (1024px width)
- [x] Tested on Desktop (1920px width)
- [x] No console errors
- [x] Works in Chrome, Firefox, Safari

## Related Issue
Closes #456
```

---

## Step 8: Address Review Feedback

### When Reviewers Request Changes

1. **Read the feedback carefully**
2. **Ask questions** if anything is unclear
3. **Make the requested changes**
4. **Push to the same branch** (PR updates automatically)
5. **Respond to comments** when done

### Example Exchange

**Reviewer:** "Can you add error handling for when the API fails?"

**You:** "Good catch! I've added a try-catch block and an error message. See the latest commit."

**Reviewer:** "Perfect! Approving now."

---

## Common Mistakes to Avoid

### ❌ Don't:

1. **Don't commit `node_modules/`** or build files
2. **Don't push to `develop`** or `main` directly
3. **Don't make unrelated changes** in one PR
4. **Don't use `git push --force`** without understanding why
5. **Don't copy-paste code** without understanding it

### ✅ Do:

1. **Keep PRs focused** - one feature/fix per PR
2. **Test thoroughly** before pushing
3. **Write clear commit messages**
4. **Ask for help** when stuck
5. **Be patient** - reviews take time

---

## Suggested First Issues

### 1. UI Improvements

- Add hover effects to buttons
- Improve form field styling
- Add transitions/animations
- Fix responsive design issues

### 2. User Experience

- Add loading skeletons
- Improve error messages
- Add keyboard shortcuts
- Add tooltips

### 3. Code Quality

- Add missing prop types
- Improve variable naming
- Add code comments
- Extract duplicated code

### 4. Documentation

- Fix typos
- Add code examples
- Update outdated docs
- Add JSDoc comments

---

## Getting Help

### When You're Stuck

1. **Check the docs** - [README.md](./README.md)
2. **Ask in Telegram** - https://t.me/frappelms
3. **Comment on the issue** - Tag maintainers
4. **Search similar issues** - Maybe someone had the same problem

### What to Include When Asking

- What you're trying to do
- What you've tried
- Error messages (full text)
- Screenshots (if UI issue)
- Your environment (OS, browser, Node version)

---

## After Your PR is Merged

### Celebrate! 🎉

You're now a contributor!

### Next Steps

1. **Update your local develop branch:**
   ```bash
   git checkout develop
   git pull origin develop
   ```

2. **Delete your feature branch:**
   ```bash
   git branch -d fix/course-card-styling
   ```

3. **Find your next issue!**

### Building Your Skills

Each contribution teaches you more:

1st PR: Small UI fix
2nd PR: Add a small feature
3rd PR: Improve existing feature
4th PR: Fix a bug
5th PR: Major feature!

---

## Contribution Guidelines

### Code Style

- Use Prettier for formatting
- Follow existing patterns
- Use meaningful variable names
- Add comments for complex logic

### Vue/JavaScript

- Use Composition API (`<script setup>`)
- Use `ref()` for reactive state
- Use `computed()` for derived state
- Use PascalCase for components

### Python

- Follow PEP 8
- Use docstrings
- Use type hints (if possible)
- Keep functions small and focused

### Commit Messages

```
type: short description (50 chars or less)

More detailed explanation if needed (wrap at 72 chars).

- Bullet points for multiple changes
- Use present tense: "add" not "added"
- Use imperative: "fix" not "fixes"

Closes #123
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## Resources

- **GitHub PR Guide:** https://docs.github.com/en/pull-requests
- **Git Basics:** https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control
- **Vue Style Guide:** https://vuejs.org/style-guide/
- **Frappe Docs:** https://frappeframework.com/docs

---

**Document Status:**
- ✅ **Complete guide to first contribution**
- ✅ **Step-by-step walkthrough**
- ✅ **Examples and templates**
- ✅ **Current as of November 2025**

**Last Updated:** November 19, 2025
