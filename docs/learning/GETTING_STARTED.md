# Getting Started with Frappe LMS Development

**Documented:** November 19, 2025 | **Stack Research:** [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)

This guide will help you set up your development environment and get the Frappe LMS project running locally.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Installation Methods](#installation-methods)
4. [Verification](#verification)
5. [Common Issues](#common-issues)
6. [Next Steps](#next-steps)

---

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

#### For Frontend Development

| Software | Minimum Version | Recommended Version | Why? |
|----------|----------------|---------------------|------|
| **Node.js** | 20.19+ | 22.12+ (LTS) | ⚠️ Node 18 reached EOL April 2025 |
| **npm** | 9.0+ | Latest | Package manager |
| **yarn** | 1.22+ | Latest | Used by this project |
| **Git** | 2.30+ | Latest | Version control |

🎯 **IMPORTANT:** Use Node.js 20+ or 22+. **Do NOT use Node.js 18** (EOL).

#### For Full-Stack Development

| Software | Minimum Version | Recommended Version | Why? |
|----------|----------------|---------------------|------|
| **Python** | 3.10+ | 3.11+ or 3.12+ | ⚠️ Python 3.10 is in security-only mode |
| **pip** | 21.0+ | Latest | Python package manager |
| **MariaDB** | 10.6+ | 10.11+ | Database (required by Frappe) |
| **Redis** | 6.0+ | 7.0+ | Caching and queues |
| **wkhtmltopdf** | 0.12.6+ | Latest | PDF generation |

### Recommended Tools

- **VS Code** or **WebStorm** - IDE with Vue.js support
- **Vue DevTools** - Browser extension for debugging
  - Chrome: https://chrome.google.com/webstore/detail/vuejs-devtools
  - Firefox: https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/
- **Git client** - GitHub Desktop, GitKraken, or command line

---

## Environment Setup

### 1. Install Node.js

✅ **Recommended Method:** Use nvm (Node Version Manager)

**On macOS/Linux:**
```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Restart terminal, then:
nvm install 22
nvm use 22
nvm alias default 22

# Verify
node --version  # Should show v22.x.x
npm --version
```

**On Windows:**
- Download nvm-windows: https://github.com/coreybutler/nvm-windows/releases
- Install Node.js 22.x
- Or download directly: https://nodejs.org/ (LTS version)

### 2. Install Yarn

```bash
# Using npm (after Node.js is installed)
npm install -g yarn

# Verify
yarn --version  # Should show 1.22.x or higher
```

### 3. Install Python (for Full-Stack Development)

✅ **Recommended:** Python 3.11 or 3.12 (better performance than 3.10)

**On macOS:**
```bash
# Using Homebrew
brew install python@3.12

# Verify
python3 --version
```

**On Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install python3.12 python3.12-dev python3-pip

# Verify
python3 --version
```

**On Windows:**
- Download from https://www.python.org/downloads/
- Ensure "Add Python to PATH" is checked during installation

### 4. Install Git

**macOS:** `brew install git`
**Ubuntu:** `sudo apt install git`
**Windows:** https://git-scm.com/downloads

---

## Installation Methods

Choose one of the following methods based on your needs:

### Method 1: Docker (Easiest for Quick Setup)

✅ **Best for:** Quick testing, Windows users, isolated environment

**Prerequisites:** Docker and docker-compose

**Steps:**

```bash
# 1. Create a directory
mkdir frappe-learning
cd frappe-learning

# 2. Download required files
wget -O docker-compose.yml https://raw.githubusercontent.com/frappe/lms/develop/docker/docker-compose.yml
wget -O init.sh https://raw.githubusercontent.com/frappe/lms/develop/docker/init.sh

# 3. Start containers
docker compose up -d

# 4. Wait for setup to complete (3-5 minutes)
docker compose logs -f

# 5. Access the app
# Open: http://lms.localhost:8000/lms
# Username: Administrator
# Password: admin
```

**Pros:**
- ✅ Fastest setup
- ✅ Isolated environment
- ✅ Works on all platforms

**Cons:**
- ❌ Slower file watching
- ❌ Less control over environment
- ❌ May need to learn Docker

### Method 2: Local Development (Recommended for Contributors)

✅ **Best for:** Active development, full control, best performance

**Prerequisites:** All software from [Prerequisites](#prerequisites) section

#### Step 1: Install Frappe Bench

**On macOS/Linux:**

```bash
# Install bench CLI
pip3 install frappe-bench

# Verify
bench --version
```

**On Windows:**
- ⚠️ Windows is not officially supported for Frappe development
- Consider using WSL2 (Windows Subsystem for Linux)

#### Step 2: Initialize Bench

```bash
# Create bench directory (frappe-bench is recommended name)
bench init frappe-bench --frappe-branch version-15

# This will:
# - Install Frappe Framework
# - Set up Python virtual environment
# - Install dependencies
# - Take 5-10 minutes

cd frappe-bench
```

#### Step 3: Create a Site

```bash
# Start services
bench start &

# In a new terminal, create site
bench new-site learning.test

# You'll be prompted to set MySQL root password
# Then set admin password for the site
```

#### Step 4: Map Site to Localhost

```bash
bench --site learning.test add-to-hosts
```

This adds an entry to `/etc/hosts`:
```
127.0.0.1    learning.test
```

#### Step 5: Get the LMS App

```bash
# Clone the LMS repository
bench get-app https://github.com/frappe/lms

# Install LMS on your site
bench --site learning.test install-app lms

# This will take 3-5 minutes
```

#### Step 6: Start Development Server

```bash
# Start all services (this stays running)
bench start

# This starts:
# - Frappe web server (port 8000)
# - SocketIO server
# - Redis
# - Background workers
# - Frontend dev server (Vite on port 8080)
```

#### Step 7: Access the Application

Open your browser to:
- **Main app:** http://learning.test:8000/lms
- **Admin desk:** http://learning.test:8000/app
- **Frontend dev server:** http://learning.test:8080 (if running separately)

**Default credentials:**
- Username: `Administrator`
- Password: (the one you set during `bench new-site`)

---

### Method 3: Frontend-Only Development

✅ **Best for:** Working only on UI, quick frontend changes

If you only need to work on the Vue.js frontend without touching backend code:

```bash
# Clone the repository
git clone https://github.com/frappe/lms.git
cd lms

# Install frontend dependencies
cd frontend
yarn install

# Start Vite dev server
yarn dev

# This starts the frontend on http://localhost:8080
```

⚠️ **Note:** You'll need a running Frappe backend to make API calls. Options:
1. Use a demo server (if available)
2. Use Docker method
3. Ask team for dev server access

---

## Verification

### Verify Your Setup

Run these commands to ensure everything is working:

```bash
# Check Node.js and npm
node --version    # Should be v20.x+ or v22.x+
npm --version
yarn --version

# Check Python
python3 --version # Should be 3.10+ (recommended 3.11+)
pip3 --version

# Check Git
git --version

# If using bench:
bench --version
bench version     # Shows versions of installed apps
```

### Test the Frontend

```bash
cd frappe-bench/apps/lms/frontend

# Verify dependencies
yarn install --check-files

# Run build (should complete without errors)
yarn build

# Start dev server
yarn dev
```

You should see:
```
  VITE v5.0.11  ready in 1234 ms

  ➜  Local:   http://localhost:8080/
  ➜  Network: use --host to expose
```

### Test the Application

1. **Open the app:** http://learning.test:8000/lms
2. **Login** with Administrator credentials
3. **Navigate** to Courses page
4. **Check console** for errors (F12 → Console)
5. **Test hot reload:** Edit a Vue file and save

✅ **Success indicators:**
- Page loads without errors
- Vue DevTools icon is active (if installed)
- Changes to frontend files trigger hot reload
- API calls work (check Network tab)

---

## Common Issues

### Issue 1: Node.js Version Error

**Error:** `Error: This version of Node.js requires ...`

**Solution:**
```bash
# Check your Node version
node --version

# If < 20.19, upgrade:
nvm install 22
nvm use 22
```

### Issue 2: Port Already in Use

**Error:** `Port 8000 is already in use`

**Solution:**
```bash
# Find and kill the process
lsof -ti:8000 | xargs kill -9

# Or change the port in bench
bench set-config -g http_port 9000
```

### Issue 3: yarn.lock Conflicts

**Error:** `Lockfile conflicts`

**Solution:**
```bash
cd frontend
rm yarn.lock
yarn install
```

### Issue 4: Frappe Bench Start Fails

**Error:** `redis-server not found`

**Solution:**
```bash
# Install Redis
# macOS:
brew install redis

# Ubuntu:
sudo apt install redis-server

# Start Redis
redis-server &
```

### Issue 5: Permission Denied (macOS/Linux)

**Error:** `EACCES: permission denied`

**Solution:**
```bash
# Fix npm permissions
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) /usr/local/lib/node_modules
```

### Issue 6: MariaDB Connection Failed

**Error:** `Access denied for user 'root'@'localhost'`

**Solution:**
```bash
# Reset MariaDB root password
mysql -u root
ALTER USER 'root'@'localhost' IDENTIFIED BY 'your_password';
FLUSH PRIVILEGES;

# Update common_site_config.json
cd frappe-bench/sites
# Edit common_site_config.json and set db_password
```

### Issue 7: wkhtmltopdf Not Found

**Error:** `wkhtmltopdf not found`

**Solution:**
```bash
# macOS:
brew install wkhtmltopdf

# Ubuntu:
sudo apt install wkhtmltopdf

# Or download from: https://wkhtmltopdf.org/downloads.html
```

---

## Development Workflow

### Daily Startup Routine

```bash
# 1. Navigate to bench directory
cd frappe-bench

# 2. Pull latest changes (if working on team)
cd apps/lms
git pull origin develop
cd ../..

# 3. Update dependencies (if package.json changed)
cd apps/lms/frontend
yarn install
cd ../../..

# 4. Start bench
bench start

# In a separate terminal (optional):
# 5. Start frontend dev server separately for faster HMR
cd apps/lms/frontend
yarn dev
```

### Helpful Commands

```bash
# Show bench status
bench status

# Restart a specific service
bench restart

# Clear cache
bench --site learning.test clear-cache

# Rebuild frontend
bench build --app lms

# Run migrations
bench --site learning.test migrate

# Update all apps
bench update

# Create a new site
bench new-site site-name.test

# Backup site
bench --site learning.test backup

# View logs
bench logs
```

---

## Project Structure Overview

After setup, your structure will look like:

```
frappe-bench/
├── apps/
│   ├── frappe/          # Frappe Framework
│   └── lms/             # Frappe LMS (our app)
│       ├── frontend/    # Vue.js frontend
│       │   ├── src/     # Source code
│       │   └── package.json
│       ├── lms/         # Python backend
│       │   ├── api.py   # API endpoints
│       │   └── doctype/ # Database models
│       └── docs/        # Documentation
│           └── learning/ # This learning path!
├── sites/
│   ├── learning.test/   # Your site
│   └── common_site_config.json
└── env/                 # Python virtual environment
```

📚 **Next:** Read [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) for detailed structure

---

## Editor Setup

### VS Code (Recommended)

**Install these extensions:**

1. **Volar** - Vue.js language support
   - Extension ID: `Vue.volar`
   - ⚠️ Disable Vetur if installed (conflicts with Volar)

2. **ESLint** - Linting
   - Extension ID: `dbaeumer.vscode-eslint`

3. **Tailwind CSS IntelliSense**
   - Extension ID: `bradlc.vscode-tailwindcss`

4. **Python** - Python support
   - Extension ID: `ms-python.python`

5. **Prettier** - Code formatting
   - Extension ID: `esbenp.prettier-vscode`

**VS Code Settings (.vscode/settings.json):**

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter"
  },
  "eslint.validate": ["javascript", "javascriptreact", "typescript", "vue"],
  "volar.takeOverMode": true
}
```

### Browser DevTools

**Install Vue DevTools:**

- **Chrome:** https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd
- **Firefox:** https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/

**Features:**
- Inspect component hierarchy
- View component state and props
- Track Pinia store state
- Time-travel debugging
- Performance profiling

---

## Environment Variables

Check `sites/common_site_config.json` for configuration:

```json
{
  "db_host": "127.0.0.1",
  "db_port": 3306,
  "redis_cache": "redis://127.0.0.1:6379",
  "redis_queue": "redis://127.0.0.1:6379",
  "redis_socketio": "redis://127.0.0.1:6379",
  "developer_mode": 1,
  "server_script_enabled": 1
}
```

⚠️ **Important:** `developer_mode: 1` enables:
- No caching
- Auto-reload on file changes
- Detailed error messages
- Debug toolbar

---

## Testing Your Setup

### Quick Smoke Test

```bash
# 1. Start bench
cd frappe-bench
bench start

# 2. In another terminal, run tests
cd apps/lms
python -m pytest lms/tests/test_utils.py

# 3. Run frontend tests (if Cypress is set up)
cd frontend
yarn test-local
```

### Create a Test Course

1. Go to http://learning.test:8000/app
2. Create a new **Course**
3. Add a **Chapter**
4. Add a **Lesson**
5. View the course on frontend: http://learning.test:8000/lms/courses/your-course

✅ If you can create and view a course, your setup is working!

---

## Next Steps

Now that your environment is set up:

1. **Read the Architecture** → [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
   - Understand how the system works

2. **React Developer?** → [VUE_FOR_REACT_DEVS.md](./VUE_FOR_REACT_DEVS.md)
   - Learn Vue.js with React comparisons

3. **Explore the Structure** → [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
   - Navigate the codebase confidently

4. **Follow a Code Tour** → [CODE_TOURS.md](./CODE_TOURS.md)
   - Guided walkthrough of key features

5. **Try an Exercise** → [EXERCISES.md](./EXERCISES.md)
   - Hands-on practice

---

## Additional Resources

- **Frappe Framework Docs:** https://frappeframework.com/docs
- **Frappe Bench Guide:** https://frappeframework.com/docs/user/en/bench
- **Installation Guide:** https://frappeframework.com/docs/user/en/installation
- **Vue.js Guide:** https://vuejs.org/guide/introduction.html
- **Troubleshooting:** [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md)

---

## Getting Help

**Stuck? Don't hesitate to ask:**

- **Team Chat** - Ask in your team channel
- **Forum:** https://discuss.frappe.io/c/lms/70
- **Telegram:** https://t.me/frappelms
- **GitHub Issues:** https://github.com/frappe/lms/issues

**Before asking:**
1. Check [FAQ.md](./FAQ.md)
2. Search the forum/issues
3. Include error messages and logs

---

**Document Status:**
- ✅ **Complete setup guide**
- ✅ **Current as of November 2025**
- ✅ **Covers Docker, Local, and Frontend-only setups**
- ✅ **Includes common issues and solutions**

**Last Updated:** November 19, 2025
