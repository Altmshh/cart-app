## Complete CI/CD Workflow (Copy-Paste Ready)

```text
Push / Pull Request to main (ignores *.md)
                 │
                 ▼
┌─────────────────────────────────────────┐
│            1. CI Workflow               │
│        (.github/workflows/ci.yml)       │
├─────────────────────────────────────────┤
│ • Checkout code                         │
│ • Setup Node.js v20 (with npm cache)    │
│ • Install dependencies (npm ci)         │
│ • Check formatting (npm run format:check)│
│ • Run unit tests (npm test)             │
│ • Build app (npm run build)             │
└─────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│            2. Deploy Workflow           │
│      (.github/workflows/deploy.yml)     │
├─────────────────────────────────────────┤
│ Build Job:                              │
│ • Checkout code & Setup Node.js v20     │
│ • npm ci & npm run build                │
│ • Upload ./dist as Pages artifact       │
│                                         │
│ Deploy Job (needs: build):              │
│ • Deploy artifact to GitHub Pages       │
└─────────────────────────────────────────┘
                 │
                 ▼
   Live App: [https://altmshh.github.io/cart-app/](https://altmshh.github.io/cart-app/)
```

---

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
    paths-ignore:
      - "**.md"
  pull_request:
    branches: [main]
    paths-ignore:
      - "**.md"
  workflow_dispatch:

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Check formatting
        run: npm run format:check

      - name: Run tests
        run: npm test

      - name: Build app
        run: npm run build
```

### `.github/workflows/deploy.yml`

```yaml
name: Deploy

on:
  push:
    branches: [main]
    paths-ignore:
      - "**.md"
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Build app
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### 3. Hello Workflow (`.github/workflows/hello.yml`)

Starter and practice workflow covering triggers (`push`, `pull_request`, `paths-ignore`, `workflow_dispatch`), GitHub context expressions, **environment variables (`env`)**, **repository variables (`vars`)**, and **repository secrets (`secrets`)**.

```yaml
name: hello

on:
  push:
    branches: [main]
    paths-ignore:
      - "**.md"
  pull_request:
    branches: [main]
    paths-ignore:
      - "**.md"
  workflow_dispatch:

env:
  APP_ENV: development

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        env:
          STEP_MSG: "Testing env, vars, and secrets"
        run: |
          echo "Hello, ${{ github.actor }}!"
          echo "Event: ${{ github.event_name }}"
          echo "Branch/Ref: ${{ github.ref }}"
          echo "Repo: ${{ github.repository }}"
          echo "Env (workflow): $APP_ENV"
          echo "Env (step): $STEP_MSG"
          echo "Repo Variable: ${{ vars.APP_NAME }}"
          echo "Repo Secret: ${{ secrets.DEMO_TOKEN }}"
```

#### Variables & Secrets Setup (GitHub)

1. Go to **Settings → Secrets and variables → Actions**.
2. Under **Variables**, add: `APP_NAME` = `Cart App`.
3. Under **Secrets**, add: `DEMO_TOKEN` = `<your-secret-value>` (GitHub masks this as `***` in workflow logs).

````

## Commands Used (Local & GitHub Actions Runner)

### 1. Local Terminal Commands (PowerShell / Bash)

```bash
# Install dependencies (from package-lock.json, same as CI)
npm ci

# Run unit tests
npm test

# Check code formatting with Prettier
npm run format:check

# Auto-format all files with Prettier
npm run format

# Build static files into dist/
npm run build
````

### 2. Git Commands Used

```bash
# Stage specific files
git add .github/workflows/hello.yml
git add .github/workflows/ci.yml package-lock.json
git add .github/workflows/deploy.yml
git add public/index.html
git add README.md

# Commit changes
git commit -m "add workflow / format / bump version / add README"

# Push to main branch on GitHub
git push origin main
```

### 3. Linux / Shell Commands Executed on GitHub Runner (`ubuntu-latest`)

**In `hello.yml` (dynamic GitHub context expressions):**

**In `hello.yml` (expressions, env, vars, and secrets):**

```bash
echo "Hello, ${{ github.actor }}!"
echo "Event: ${{ github.event_name }}"
echo "Branch/Ref: ${{ github.ref }}"
echo "Repo: ${{ github.repository }}"
echo "Env (workflow): $APP_ENV"
echo "Env (step): $STEP_MSG"
echo "Repo Variable: ${{ vars.APP_NAME }}"
echo "Repo Secret: ${{ secrets.DEMO_TOKEN }}"
```

**In `ci.yml`:**

```bash
npm ci
npm run format:check
npm test
npm run build
```

**In `deploy.yml`:**

```bash
npm ci
npm run build
# Followed by actions/upload-pages-artifact@v3 (./dist)
# and actions/deploy-pages@v4
```
