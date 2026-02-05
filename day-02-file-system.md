# Day 2: The File System — Your Project's Geography

**Module 1: Foundation**

---

## THE WHY

When you ask AI to "create a component" or "add a config file," it needs to know *where*. Every path AI generates, every import statement it writes, every file it creates—all depend on understanding file system structure. If you can't read a path, you can't verify AI put things in the right place. If you don't know what `../` means, you can't catch when AI's imports are broken. The file system is the map; without it, you're lost.

---

## THE CONCEPT

### The Hierarchy: Everything is a Tree

Your computer's file system is a tree structure. At the very top is the **root** (`/` on Mac/Linux, `C:\` on Windows). Everything else branches down from there.

```
/                           ← Root (the top)
├── Users/
│   └── jake/               ← Your home directory (~)
│       ├── Desktop/
│       ├── Documents/
│       └── projects/       ← Where your code lives
│           └── my-app/     ← A project
│               ├── src/
│               ├── package.json
│               └── README.md
├── Applications/
└── System/
```

**Key directories you'll encounter:**

| Path | What it is |
|------|------------|
| `/` | Root—the very top of the tree |
| `~` or `/Users/yourname` | Home directory—your personal space |
| `.` | Current directory (where you are right now) |
| `..` | Parent directory (one level up) |
| `./src` | The `src` folder inside current directory |
| `../other-project` | Go up one level, then into `other-project` |

### Absolute vs Relative Paths

**Absolute path**: Starts from root. Always works regardless of where you are.
```
/Users/jake/projects/my-app/src/components/Button.js
```

**Relative path**: Starts from your current location. Shorter, but context-dependent.
```
./src/components/Button.js      # If you're in my-app/
../my-app/src/components/Button.js  # If you're in a sibling folder
```

**When to use which:**
- **Absolute**: System configs, scripts that run from anywhere, telling AI exactly where something is
- **Relative**: Imports in code, project-internal references (so the project stays portable)

### Hidden Files (Dotfiles)

Files starting with `.` are hidden by default. These are usually configs:

```
my-app/
├── .git/           ← Git's internal folder (version control data)
├── .gitignore      ← Files Git should ignore
├── .env            ← Environment variables (secrets, API keys)
├── .eslintrc       ← Linter configuration
├── .prettierrc     ← Code formatter configuration
├── node_modules/   ← Installed packages (often in .gitignore)
├── src/
└── package.json
```

To see hidden files:
```bash
ls -la              # List all, including hidden, with details
```

### Modern Project Structure (2026 Standards)

A typical Next.js/React project in 2026:

```
my-app/
├── .git/
├── .env.local           ← Local environment variables
├── .gitignore
├── next.config.js       ← Next.js configuration
├── package.json         ← Project metadata + dependencies
├── package-lock.json    ← Exact dependency versions (auto-generated)
├── tsconfig.json        ← TypeScript configuration
├── public/              ← Static files (images, fonts) served as-is
│   ├── favicon.ico
│   └── images/
├── src/                 ← Source code (your actual code)
│   ├── app/             ← Next.js App Router (pages + layouts)
│   │   ├── layout.tsx   ← Root layout (wraps all pages)
│   │   ├── page.tsx     ← Home page (/)
│   │   ├── about/
│   │   │   └── page.tsx ← About page (/about)
│   │   └── api/         ← API routes
│   │       └── users/
│   │           └── route.ts
│   ├── components/      ← Reusable UI components
│   │   ├── Button.tsx
│   │   └── Header.tsx
│   ├── lib/             ← Utility functions, API clients
│   └── styles/          ← CSS/styling
└── node_modules/        ← Installed packages (DO NOT edit)
```

**Why this structure matters:**
- `src/app/` uses **file-system routing**: folder structure = URL structure
- `/about/page.tsx` automatically becomes the `/about` route
- `components/` keeps reusable pieces separate from pages
- `lib/` holds shared logic that isn't UI

### File Extensions You'll See

| Extension | What it is |
|-----------|------------|
| `.js` | JavaScript |
| `.ts` | TypeScript (JavaScript with types) |
| `.jsx` | JavaScript with React components |
| `.tsx` | TypeScript with React components |
| `.json` | Data/configuration (package.json, tsconfig.json) |
| `.md` | Markdown (documentation, READMEs) |
| `.css` | Stylesheets |
| `.env` | Environment variables |
| `.yml` / `.yaml` | Configuration (GitHub Actions, Docker) |

### Navigating: Essential Commands

```bash
pwd                     # Print Working Directory—where am I?
ls                      # List files in current directory
ls -la                  # List ALL files (including hidden) with details
cd folder-name          # Change Directory—go into a folder
cd ..                   # Go up one level
cd ~                    # Go to home directory
cd -                    # Go back to previous directory
mkdir new-folder        # Make a new directory
touch file.txt          # Create an empty file
cat file.txt            # Print file contents
less file.txt           # View file with scrolling (q to quit)
```

### Path Resolution in Code (Imports)

When you see import statements in JavaScript/TypeScript:

```typescript
// Relative imports (start with . or ..)
import Button from './components/Button';      // Same directory's components folder
import utils from '../lib/utils';              // Go up, then into lib

// Absolute imports (configured in tsconfig.json)
import Button from '@/components/Button';      // @ = src/ (common alias)
import utils from '@/lib/utils';
```

The `@/` alias is configured in `tsconfig.json`:
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

This prevents ugly imports like `../../../../components/Button`.

---

## ⚠️ OUTDATED PATTERNS TO AVOID

**AI might suggest these—reject them:**

1. **Pages Router structure** (old Next.js):
   ```
   pages/           ← OLD (pre-Next.js 13)
   └── index.js
   ```
   **Use instead:** `src/app/` with App Router (Next.js 13+)

2. **No `src/` directory**:
   ```
   components/      ← Cluttered root
   pages/
   styles/
   ```
   **Use instead:** Keep code in `src/` for cleaner organization

3. **CJS require syntax**:
   ```javascript
   const React = require('react');  // OLD CommonJS
   ```
   **Use instead:** ES Modules: `import React from 'react';`

4. **Deeply nested relative imports**:
   ```javascript
   import Thing from '../../../../components/Thing';  // Fragile, hard to read
   ```
   **Use instead:** Path aliases (`@/components/Thing`)

---

## HOW TO ASK AI FOR THIS

### Creating project structure:
> "Create a Next.js 15 project structure using App Router with TypeScript. Include: src/app for routes, src/components for reusable UI, src/lib for utilities, and proper config files. Use the @/ path alias."

### Understanding a path:
> "I'm in /Users/jake/projects/my-app/src/components. What does `../../lib/utils` resolve to? Show me the full absolute path."

### Fixing imports:
> "This import is broken: `import Button from '../../../components/Button'`. I'm in src/app/dashboard/settings/page.tsx. What's the correct relative path? Also show me how to set up a path alias instead."

### Generating a file in the right place:
> "Create a new API route for user authentication. My project uses Next.js App Router. Show me the exact file path and the code."

### Reviewing AI's structure suggestions:
> "You suggested putting this file at src/pages/api/users.ts. My project uses Next.js 15 App Router, not Pages Router. Where should API routes actually go?"

---

## RED FLAGS IN AI OUTPUT

**Watch for these problems:**

1. **Hallucinated paths**: AI invents folders that don't exist in your project
   - 🚩 Creates `src/services/` when you have no services folder
   - ✅ Check: Does this folder actually exist? Run `ls` to verify.

2. **Wrong framework conventions**: 
   - 🚩 Suggests `pages/api/` when you're using App Router (should be `src/app/api/`)
   - 🚩 Puts components in `app/components/` (should be `src/components/`)
   - ✅ Check: Does this match your project's existing structure?

3. **Broken relative paths**:
   - 🚩 Uses `./components/Button` when the file is in `src/app/dashboard/`
   - ✅ Check: Count the `../` segments. Does it actually reach the target?

4. **Missing file extensions in imports** (sometimes required):
   - 🚩 `import config from './config'` (might need `.js` or `.json`)
   - ✅ Check: Does your bundler/TypeScript config handle extensionless imports?

5. **Assuming folders exist**:
   - 🚩 "Put this in `src/hooks/useAuth.ts`" but you have no `hooks/` folder
   - ✅ Check: You'll need to create the folder first (`mkdir src/hooks`)

6. **Platform confusion**:
   - 🚩 Uses Windows paths (`C:\Users\...`) on Mac/Linux
   - 🚩 Uses backslashes (`src\components`) instead of forward slashes
   - ✅ Check: Mac/Linux always use `/`, never `\`

---

## HANDS-ON EXERCISE

**Task**: Explore a real project's structure and practice navigation.

**Prompt to use with AI:**
> "I want to understand my project structure. Here's what `ls -la` shows in my project root: [paste output]. And here's my package.json: [paste contents]. Explain what each file/folder is for, identify the framework and router type, and tell me where I'd put: (1) a new reusable Button component, (2) a new API endpoint for /api/products, (3) environment variables for a database URL."

**What to look for in AI's response:**
- Does it correctly identify your framework (Next.js, Vite, etc.)?
- Does it know if you're using App Router vs Pages Router?
- Are the suggested paths consistent with YOUR project's existing structure?
- Does it explain WHY each location is correct?

**Validation steps:**
1. Navigate to each suggested location: `cd path/to/suggested/folder`
2. Does the folder exist? If not, is that expected (you'd create it)?
3. Are there similar files already there? (Components with other components, etc.)

---

## VALIDATION CHECKLIST

Before accepting any path or file structure from AI:

- [ ] **Does the folder exist?** Run `ls path/to/folder` to verify
- [ ] **Does it match your project's conventions?** Check where similar files live
- [ ] **Is the framework version correct?** Next.js 13+ = App Router, older = Pages Router
- [ ] **Are imports using your project's style?** Check existing imports for patterns (`@/` alias? Relative only?)
- [ ] **Can you trace the path manually?** Starting from root, does each segment exist?
- [ ] **Is it the right extension?** `.ts` vs `.tsx` vs `.js` matters
- [ ] **On the right platform?** Forward slashes (`/`) for Mac/Linux, never backslashes

---

## QUICK REFERENCE

```bash
# Where am I?
pwd

# What's here?
ls -la

# Go somewhere
cd path/to/folder

# Go up
cd ..

# Go home
cd ~

# Make a folder
mkdir folder-name

# Make nested folders
mkdir -p path/to/nested/folder

# Check if path exists
ls path/to/check

# Find a file
find . -name "filename.tsx"

# Find files by pattern
find . -name "*.tsx" -path "*/components/*"
```

**Path cheat sheet:**
| Symbol | Meaning |
|--------|---------|
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |
| `./` | Explicitly "from here" |
| `../` | Go up one level |

---

*Next lesson: Package Management (npm) — understanding node_modules, package.json, and dependency management.*
