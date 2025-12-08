# Complete GitHub Guide with Examples

## Table of Contents
1. [Introduction to GitHub](#introduction-to-github)
2. [Git Basics](#git-basics)
3. [GitHub Repositories](#github-repositories)
4. [Branching and Merging](#branching-and-merging)
5. [Pull Requests](#pull-requests)
6. [GitHub Actions (CI/CD)](#github-actions-cicd)
7. [GitHub Issues and Projects](#github-issues-and-projects)
8. [Collaboration Features](#collaboration-features)
9. [Advanced Topics](#advanced-topics)
10. [Sample Projects](#sample-projects)

---

## Introduction to GitHub

### What is GitHub?
GitHub is a cloud-based platform for version control and collaboration. It uses Git to track changes in code and enables developers to work together on projects.

### Key Concepts
- **Repository (Repo)**: A project folder containing all files and their version history
- **Commit**: A saved snapshot of your changes
- **Branch**: A parallel version of your repository
- **Pull Request (PR)**: A proposal to merge changes from one branch to another
- **Fork**: A personal copy of someone else's repository

### Benefits
- Version control and history tracking
- Collaboration with team members
- Code review and quality assurance
- CI/CD automation
- Project management tools

---

## Git Basics

### Installation and Setup

```bash
# Install Git (Windows)
# Download from: https://git-scm.com/download/win

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify configuration
git config --list
```

### Basic Git Commands

```bash
# Initialize a new repository
git init

# Clone an existing repository
git clone https://github.com/username/repository.git

# Check repository status
git status

# Add files to staging area
git add filename.txt          # Add specific file
git add .                     # Add all files

# Commit changes
git commit -m "Your commit message"

# View commit history
git log
git log --oneline             # Compact view

# View changes
git diff                      # Uncommitted changes
git diff --staged             # Staged changes
```

### Working with Remote Repositories

```bash
# Add remote repository
git remote add origin https://github.com/username/repo.git

# View remotes
git remote -v

# Push changes to remote
git push origin main

# Pull changes from remote
git pull origin main

# Fetch changes without merging
git fetch origin
```

---

## GitHub Repositories

### Creating a New Repository

**Via GitHub Web:**
1. Click "+" icon → "New repository"
2. Enter repository name
3. Add description (optional)
4. Choose public or private
5. Initialize with README (optional)
6. Add .gitignore and license
7. Click "Create repository"

**Via Command Line:**

```bash
# Create local repository
mkdir my-project
cd my-project
git init

# Create README
echo "# My Project" >> README.md
git add README.md
git commit -m "Initial commit"

# Connect to GitHub
git remote add origin https://github.com/username/my-project.git
git push -u origin main
```

### Repository Structure Best Practices

```
my-project/
├── .github/
│   ├── workflows/          # GitHub Actions
│   └── ISSUE_TEMPLATE/     # Issue templates
├── src/                    # Source code
├── tests/                  # Test files
├── docs/                   # Documentation
├── .gitignore             # Files to ignore
├── README.md              # Project overview
├── LICENSE                # License file
└── package.json           # Dependencies (for Node.js)
```

### Sample .gitignore File

```gitignore
# Node.js
node_modules/
npm-debug.log
.env

# Python
__pycache__/
*.py[cod]
venv/
.pytest_cache/

# Java
*.class
*.jar
target/

# IDEs
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Build outputs
dist/
build/
*.log
```

---

## Branching and Merging

### Branch Concepts
Branches allow you to work on features independently without affecting the main codebase.

### Branch Commands

```bash
# List branches
git branch                    # Local branches
git branch -r                 # Remote branches
git branch -a                 # All branches

# Create new branch
git branch feature/new-feature

# Switch to branch
git checkout feature/new-feature
# OR (newer syntax)
git switch feature/new-feature

# Create and switch in one command
git checkout -b feature/new-feature
# OR
git switch -c feature/new-feature

# Delete branch
git branch -d feature/new-feature       # Safe delete
git branch -D feature/new-feature       # Force delete

# Delete remote branch
git push origin --delete feature/new-feature
```

### Merging Branches

```bash
# Merge feature branch into main
git checkout main
git merge feature/new-feature

# Abort merge if conflicts
git merge --abort

# Continue merge after resolving conflicts
git add .
git commit -m "Resolved merge conflicts"
```

### Merge Conflict Example

```bash
# File: app.js
<<<<<<< HEAD
function greet() {
  console.log("Hello from main!");
}
=======
function greet() {
  console.log("Hello from feature!");
}
>>>>>>> feature/new-feature

# Resolve by choosing one or combining:
function greet() {
  console.log("Hello from updated version!");
}

# Then commit
git add app.js
git commit -m "Resolved greeting conflict"
```

### Branch Strategies

**1. Git Flow:**
```
main (production)
  ├── develop (integration)
  │   ├── feature/user-auth
  │   ├── feature/payment
  │   └── feature/dashboard
  ├── release/v1.0
  └── hotfix/critical-bug
```

**2. GitHub Flow (simpler):**
```
main (production)
  ├── feature/add-login
  ├── feature/update-ui
  └── bugfix/fix-crash
```

---

## Pull Requests

### Creating a Pull Request

**Via GitHub Web:**
1. Push your branch to GitHub
2. Go to repository → "Pull requests" → "New pull request"
3. Select base branch (e.g., `main`) and compare branch (e.g., `feature/new-feature`)
4. Add title and description
5. Request reviewers
6. Add labels and assignees
7. Click "Create pull request"

**Via Command Line (using GitHub CLI):**

```bash
# Install GitHub CLI
# https://cli.github.com/

# Create PR
gh pr create --title "Add new feature" --body "Description of changes"

# View PRs
gh pr list

# Checkout a PR
gh pr checkout 123

# Merge PR
gh pr merge 123
```

### Pull Request Best Practices

**Good PR Title:**
```
✅ Add user authentication with JWT
✅ Fix: Resolve memory leak in data processor
✅ Refactor: Simplify database connection logic
```

**Good PR Description Template:**

```markdown
## Description
Brief summary of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Implemented user login
- Added password encryption
- Created user session management

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Screenshots (if applicable)
[Add screenshots]

## Related Issues
Fixes #123
```

### Code Review Process

```bash
# Reviewer checks out the PR branch
git fetch origin
git checkout feature/new-feature

# Run tests
npm test

# Review code changes
git diff main...feature/new-feature

# Add review comments on GitHub
# Approve or request changes
```

---

## GitHub Actions (CI/CD)

### What are GitHub Actions?
Automated workflows that run on specific events (push, pull request, schedule, etc.)

### Basic Workflow Structure

```yaml
name: Workflow Name
on: [trigger events]
jobs:
  job-name:
    runs-on: runner-type
    steps:
      - name: Step name
        run: commands
```

### Example 1: Node.js CI/CD Pipeline

```yaml
# .github/workflows/nodejs-ci.yml
name: Node.js CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [16.x, 18.x, 20.x]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Setup Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run tests
      run: npm test
    
    - name: Build project
      run: npm run build
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        files: ./coverage/lcov.info
```

### Example 2: Python Application Workflow

```yaml
# .github/workflows/python-app.yml
name: Python Application

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python 3.10
      uses: actions/setup-python@v4
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-cov flake8
    
    - name: Lint with flake8
      run: |
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
    
    - name: Run tests
      run: |
        pytest tests/ --cov=src --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
```

### Example 3: Docker Build and Push

```yaml
# .github/workflows/docker-build.yml
name: Docker Build and Push

on:
  push:
    branches: [ main ]
    tags:
      - 'v*'

jobs:
  docker:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout
      uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to DockerHub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKERHUB_USERNAME }}
        password: ${{ secrets.DOCKERHUB_TOKEN }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: myusername/myapp
    
    - name: Build and push
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
```

### Example 4: Deploy to AWS

```yaml
# .github/workflows/deploy-aws.yml
name: Deploy to AWS

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    
    - name: Deploy to S3
      run: |
        aws s3 sync ./build s3://my-bucket --delete
    
    - name: Invalidate CloudFront
      run: |
        aws cloudfront create-invalidation \
          --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
          --paths "/*"
```

### Example 5: Scheduled Workflow (Cron Job)

```yaml
# .github/workflows/scheduled-task.yml
name: Daily Database Backup

on:
  schedule:
    - cron: '0 2 * * *'  # Run at 2 AM daily
  workflow_dispatch:      # Allow manual trigger

jobs:
  backup:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout
      uses: actions/checkout@v3
    
    - name: Run backup script
      run: |
        ./scripts/backup-database.sh
    
    - name: Upload to S3
      run: |
        aws s3 cp backup.sql s3://backups/$(date +%Y%m%d).sql
```

### Secrets Management

```yaml
# Using secrets in workflows
- name: Deploy to production
  env:
    API_KEY: ${{ secrets.API_KEY }}
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: |
    echo "Deploying with API key"
    ./deploy.sh
```

**Add secrets:**
1. Go to repository → Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Enter name and value
4. Click "Add secret"

---

## GitHub Issues and Projects

### Creating Issues

**Issue Template Example:**

```markdown
<!-- .github/ISSUE_TEMPLATE/bug_report.md -->
---
name: Bug Report
about: Create a report to help us improve
title: '[BUG] '
labels: bug
assignees: ''
---

## Description
A clear description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [e.g. Windows 10]
- Browser: [e.g. Chrome 120]
- Version: [e.g. 1.0.0]

## Screenshots
Add screenshots if applicable
```

### Using Labels

Common label scheme:
```
bug          - Something isn't working
enhancement  - New feature request
documentation - Documentation improvements
good first issue - Good for newcomers
help wanted  - Extra attention needed
priority: high - High priority
status: in progress - Currently being worked on
```

### GitHub Projects (Kanban Board)

Create project board:
1. Go to repository → Projects → New project
2. Choose template (Board, Table, Roadmap)
3. Add columns: To Do, In Progress, Done
4. Link issues and PRs to cards

---

## Collaboration Features

### Forking and Contributing

```bash
# 1. Fork repository on GitHub (click Fork button)

# 2. Clone your fork
git clone https://github.com/your-username/repo.git
cd repo

# 3. Add upstream remote
git remote add upstream https://github.com/original-owner/repo.git

# 4. Create feature branch
git checkout -b feature/my-contribution

# 5. Make changes and commit
git add .
git commit -m "Add my contribution"

# 6. Push to your fork
git push origin feature/my-contribution

# 7. Create pull request on GitHub

# 8. Keep fork updated
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

### Code Owners

```
# .github/CODEOWNERS
# Global owners
* @team-lead

# Specific directories
/docs/ @documentation-team
/src/api/ @backend-team
/src/ui/ @frontend-team

# Specific files
package.json @team-lead @devops-team
*.yml @devops-team
```

### Branch Protection Rules

**Configure in Settings → Branches:**
- Require pull request reviews
- Require status checks to pass
- Require branches to be up to date
- Require signed commits
- Include administrators
- Restrict who can push

---

## Advanced Topics

### GitHub API Usage

```python
# Python example using PyGithub
from github import Github

# Authentication
g = Github("your_access_token")

# Get repository
repo = g.get_repo("username/repository")

# List issues
for issue in repo.get_issues(state='open'):
    print(f"#{issue.number}: {issue.title}")

# Create issue
repo.create_issue(
    title="New bug report",
    body="Description of the bug",
    labels=["bug"]
)

# List pull requests
for pr in repo.get_pulls(state='open'):
    print(f"PR #{pr.number}: {pr.title}")
```

```javascript
// JavaScript example using Octokit
const { Octokit } = require("@octokit/rest");

const octokit = new Octokit({
  auth: 'your_personal_access_token'
});

// List repositories
async function listRepos() {
  const { data } = await octokit.repos.listForAuthenticatedUser();
  data.forEach(repo => console.log(repo.name));
}

// Create issue
async function createIssue() {
  await octokit.issues.create({
    owner: 'username',
    repo: 'repository',
    title: 'New issue',
    body: 'Issue description'
  });
}
```

### Git Hooks

```bash
# .git/hooks/pre-commit
#!/bin/sh

echo "Running pre-commit checks..."

# Run linter
npm run lint
if [ $? -ne 0 ]; then
  echo "Linting failed. Please fix errors before committing."
  exit 1
fi

# Run tests
npm test
if [ $? -ne 0 ]; then
  echo "Tests failed. Please fix before committing."
  exit 1
fi

echo "All checks passed!"
```

### Git Rebase

```bash
# Update feature branch with main
git checkout feature/my-feature
git rebase main

# Interactive rebase (squash commits)
git rebase -i HEAD~3

# In editor, change 'pick' to 'squash' for commits to combine
pick abc123 First commit
squash def456 Second commit
squash ghi789 Third commit

# Continue after resolving conflicts
git rebase --continue

# Abort rebase
git rebase --abort
```

### Git Stash

```bash
# Save uncommitted changes
git stash save "Work in progress"

# List stashes
git stash list

# Apply most recent stash
git stash apply

# Apply specific stash
git stash apply stash@{1}

# Apply and remove stash
git stash pop

# Delete stash
git stash drop stash@{0}

# Clear all stashes
git stash clear
```

### Submodules

```bash
# Add submodule
git submodule add https://github.com/user/library.git libs/library

# Clone repo with submodules
git clone --recursive https://github.com/user/repo.git

# Update submodules
git submodule update --init --recursive

# Pull latest changes in submodule
cd libs/library
git pull origin main
cd ../..
git add libs/library
git commit -m "Update submodule"
```

---

## Sample Projects

### Sample Project 1: Complete Node.js Express REST API

**GitHub Repository Examples:**
- **Official Express Examples**: https://github.com/expressjs/express/tree/master/examples
- **Node.js Best Practices**: https://github.com/goldbergyoni/nodebestpractices
- **Real World App**: https://github.com/gothinkster/node-express-realworld-example-app
- **MERN Stack**: https://github.com/amazingandyyy/mern-stack-example

#### Project Structure
```
nodejs-express-api/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy.yml
│       └── security-scan.yml
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   └── userController.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── userRoutes.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── errorHandler.js
│   ├── utils/
│   │   └── validator.js
│   └── server.js
├── tests/
│   ├── unit/
│   │   └── user.test.js
│   └── integration/
│       └── api.test.js
├── .env.example
├── .eslintrc.json
├── .gitignore
├── Dockerfile
├── package.json
└── README.md
```

#### File: package.json
```json
{
  "name": "nodejs-express-api",
  "version": "1.0.0",
  "description": "A comprehensive Express.js REST API",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "jest --coverage",
    "test:watch": "jest --watch",
    "test:integration": "jest --testPathPattern=integration",
    "lint": "eslint src/ tests/",
    "lint:fix": "eslint src/ tests/ --fix",
    "format": "prettier --write \"src/**/*.js\" \"tests/**/*.js\"",
    "prepare": "husky install"
  },
  "keywords": ["express", "api", "rest", "nodejs"],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2",
    "dotenv": "^16.3.1",
    "mongoose": "^7.5.0",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "express-validator": "^7.0.1",
    "helmet": "^7.0.0",
    "cors": "^2.8.5",
    "morgan": "^1.10.0",
    "compression": "^1.7.4"
  },
  "devDependencies": {
    "jest": "^29.6.4",
    "supertest": "^6.3.3",
    "nodemon": "^3.0.1",
    "eslint": "^8.48.0",
    "prettier": "^3.0.3",
    "husky": "^8.0.3",
    "lint-staged": "^14.0.1"
  },
  "jest": {
    "testEnvironment": "node",
    "coveragePathIgnorePatterns": ["/node_modules/"],
    "collectCoverageFrom": ["src/**/*.js"]
  },
  "lint-staged": {
    "*.js": ["eslint --fix", "prettier --write"]
  }
}
```

#### File: src/server.js
```javascript
require('dotenv').config();
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const morgan = require('morgan');
const compression = require('compression');

const userRoutes = require('./routes/userRoutes');
const errorHandler = require('./middleware/errorHandler');
const { connectDB } = require('./config/database');

const app = express();
const port = process.env.PORT || 3000;

// Database connection
connectDB();

// Security middleware
app.use(helmet());
app.use(cors());
app.use(compression());

// Logging
app.use(morgan('combined'));

// Body parsing
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Health check
app.get('/health', (req, res) => {
  res.status(200).json({ 
    status: 'UP', 
    timestamp: new Date().toISOString() 
  });
});

// API Routes
app.get('/', (req, res) => {
  res.json({ 
    message: 'Welcome to Express API',
    version: '1.0.0',
    endpoints: {
      health: '/health',
      users: '/api/users',
      docs: '/api/docs'
    }
  });
});

app.use('/api/users', userRoutes);

// 404 handler
app.use((req, res) => {
  res.status(404).json({ error: 'Route not found' });
});

// Error handling middleware
app.use(errorHandler);

// Start server
if (process.env.NODE_ENV !== 'test') {
  app.listen(port, () => {
    console.log(`🚀 Server running on port ${port}`);
    console.log(`📊 Environment: ${process.env.NODE_ENV || 'development'}`);
  });
}

module.exports = app;
```

#### File: src/config/database.js
```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/expressdb', {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log(`✅ MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    console.error(`❌ MongoDB Connection Error: ${error.message}`);
    process.exit(1);
  }
};

module.exports = { connectDB };
```

#### File: src/models/User.js
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    minlength: 2,
    maxlength: 50
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, 'Please provide a valid email']
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: 6,
    select: false
  },
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
}, {
  timestamps: true
});

// Hash password before saving
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

// Compare password method
userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

#### File: src/controllers/userController.js
```javascript
const User = require('../models/User');
const jwt = require('jsonwebtoken');

// Generate JWT Token
const generateToken = (userId) => {
  return jwt.sign({ id: userId }, process.env.JWT_SECRET || 'secret', {
    expiresIn: '7d'
  });
};

// @desc    Get all users
// @route   GET /api/users
// @access  Public
exports.getAllUsers = async (req, res, next) => {
  try {
    const users = await User.find().select('-password');
    res.status(200).json({
      success: true,
      count: users.length,
      data: users
    });
  } catch (error) {
    next(error);
  }
};

// @desc    Get single user
// @route   GET /api/users/:id
// @access  Public
exports.getUserById = async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id).select('-password');
    if (!user) {
      return res.status(404).json({ 
        success: false, 
        error: 'User not found' 
      });
    }
    res.status(200).json({ success: true, data: user });
  } catch (error) {
    next(error);
  }
};

// @desc    Create user
// @route   POST /api/users
// @access  Public
exports.createUser = async (req, res, next) => {
  try {
    const { name, email, password } = req.body;
    
    // Check if user exists
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({ 
        success: false, 
        error: 'User already exists' 
      });
    }
    
    const user = await User.create({ name, email, password });
    const token = generateToken(user._id);
    
    res.status(201).json({
      success: true,
      data: {
        id: user._id,
        name: user.name,
        email: user.email,
        token
      }
    });
  } catch (error) {
    next(error);
  }
};

// @desc    Update user
// @route   PUT /api/users/:id
// @access  Private
exports.updateUser = async (req, res, next) => {
  try {
    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    ).select('-password');
    
    if (!user) {
      return res.status(404).json({ 
        success: false, 
        error: 'User not found' 
      });
    }
    
    res.status(200).json({ success: true, data: user });
  } catch (error) {
    next(error);
  }
};

// @desc    Delete user
// @route   DELETE /api/users/:id
// @access  Private
exports.deleteUser = async (req, res, next) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id);
    
    if (!user) {
      return res.status(404).json({ 
        success: false, 
        error: 'User not found' 
      });
    }
    
    res.status(200).json({ 
      success: true, 
      message: 'User deleted successfully' 
    });
  } catch (error) {
    next(error);
  }
};
```

#### File: src/routes/userRoutes.js
```javascript
const express = require('express');
const router = express.Router();
const { body } = require('express-validator');
const {
  getAllUsers,
  getUserById,
  createUser,
  updateUser,
  deleteUser
} = require('../controllers/userController');

// Validation middleware
const validateUser = [
  body('name').trim().isLength({ min: 2 }).withMessage('Name must be at least 2 characters'),
  body('email').isEmail().withMessage('Please provide a valid email'),
  body('password').isLength({ min: 6 }).withMessage('Password must be at least 6 characters')
];

router.route('/')
  .get(getAllUsers)
  .post(validateUser, createUser);

router.route('/:id')
  .get(getUserById)
  .put(updateUser)
  .delete(deleteUser);

module.exports = router;
```

#### File: src/middleware/errorHandler.js
```javascript
const errorHandler = (err, req, res, next) => {
  console.error(err.stack);

  // Mongoose validation error
  if (err.name === 'ValidationError') {
    const errors = Object.values(err.errors).map(e => e.message);
    return res.status(400).json({
      success: false,
      error: 'Validation Error',
      details: errors
    });
  }

  // Mongoose duplicate key error
  if (err.code === 11000) {
    return res.status(400).json({
      success: false,
      error: 'Duplicate field value entered'
    });
  }

  // JWT errors
  if (err.name === 'JsonWebTokenError') {
    return res.status(401).json({
      success: false,
      error: 'Invalid token'
    });
  }

  // Default error
  res.status(err.statusCode || 500).json({
    success: false,
    error: err.message || 'Server Error'
  });
};

module.exports = errorHandler;
```

#### File: src/middleware/auth.js
```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');

exports.protect = async (req, res, next) => {
  let token;

  if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return res.status(401).json({
      success: false,
      error: 'Not authorized to access this route'
    });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET || 'secret');
    req.user = await User.findById(decoded.id);
    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      error: 'Not authorized to access this route'
    });
  }
};
```

#### File: tests/unit/user.test.js
```javascript
const User = require('../../src/models/User');

describe('User Model', () => {
  it('should create a valid user', () => {
    const userData = {
      name: 'John Doe',
      email: 'john@example.com',
      password: 'password123'
    };
    
    const user = new User(userData);
    expect(user.name).toBe(userData.name);
    expect(user.email).toBe(userData.email);
  });

  it('should require email', () => {
    const user = new User({
      name: 'John Doe',
      password: 'password123'
    });
    
    const error = user.validateSync();
    expect(error.errors.email).toBeDefined();
  });
});
```

#### File: tests/integration/api.test.js
```javascript
const request = require('supertest');
const app = require('../../src/server');

describe('User API Integration Tests', () => {
  it('GET / should return welcome message', async () => {
    const res = await request(app).get('/');
    expect(res.statusCode).toBe(200);
    expect(res.body).toHaveProperty('message');
  });

  it('GET /api/users should return all users', async () => {
    const res = await request(app).get('/api/users');
    expect(res.statusCode).toBe(200);
    expect(res.body).toHaveProperty('success', true);
    expect(res.body).toHaveProperty('data');
  });

  it('POST /api/users should create new user', async () => {
    const newUser = {
      name: 'Test User',
      email: `test${Date.now()}@example.com`,
      password: 'password123'
    };
    
    const res = await request(app)
      .post('/api/users')
      .send(newUser);
    
    expect(res.statusCode).toBe(201);
    expect(res.body.success).toBe(true);
    expect(res.body.data).toHaveProperty('token');
  });
});
```

#### File: .env.example
```env
# Server Configuration
NODE_ENV=development
PORT=3000

# Database
MONGODB_URI=mongodb://localhost:27017/expressdb

# JWT Secret
JWT_SECRET=your_jwt_secret_key_here

# CORS
CORS_ORIGIN=http://localhost:3000
```

#### File: .eslintrc.json
```json
{
  "env": {
    "node": true,
    "es2021": true,
    "jest": true
  },
  "extends": "eslint:recommended",
  "parserOptions": {
    "ecmaVersion": 12
  },
  "rules": {
    "indent": ["error", 2],
    "quotes": ["error", "single"],
    "semi": ["error", "always"],
    "no-console": "off"
  }
}
```

#### File: Dockerfile
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

EXPOSE 3000

USER node

CMD ["node", "src/server.js"]
```

#### File: .github/workflows/ci.yml
```yaml
name: Node.js CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [16.x, 18.x, 20.x]
    
    services:
      mongodb:
        image: mongo:6
        ports:
          - 27017:27017
        options: >-
          --health-cmd "mongosh --eval 'db.adminCommand({ping: 1})'"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Setup Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run tests with coverage
      run: npm test
      env:
        MONGODB_URI: mongodb://localhost:27017/test-db
        JWT_SECRET: test-secret
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        files: ./coverage/lcov.info
        flags: unittests
    
    - name: Build check
      run: npm run start & sleep 5 && kill $!
  
  lint:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: npm ci
    - run: npm run lint

#### File: .github/workflows/deploy.yml
```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Build Docker image
      run: |
        docker build -t myapp:${{ github.sha }} .
        docker tag myapp:${{ github.sha }} myapp:latest
    
    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: Push Docker image
      run: |
        docker push myapp:${{ github.sha }}
        docker push myapp:latest
    
    - name: Deploy to server
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SERVER_HOST }}
        username: ${{ secrets.SERVER_USER }}
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        script: |
          cd /app
          docker-compose pull
          docker-compose up -d
          docker system prune -f
```

#### File: .github/workflows/security-scan.yml
```yaml
name: Security Scan

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sunday

jobs:
  security:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Run npm audit
      run: npm audit --audit-level=moderate
      continue-on-error: true
    
    - name: Run Snyk security scan
      uses: snyk/actions/node@master
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      with:
        args: --severity-threshold=high
    
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: 'fs'
        scan-ref: '.'
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: Upload Trivy results to GitHub Security
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'
```

#### File: docker-compose.yml
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - MONGODB_URI=mongodb://mongo:27017/expressdb
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      - mongo
    restart: unless-stopped
  
  mongo:
    image: mongo:6
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    restart: unless-stopped

volumes:
  mongo-data:
```

#### File: README.md
```markdown
# Node.js Express REST API

A production-ready Express.js REST API with MongoDB, authentication, and comprehensive testing.

## 🚀 Features

- ✅ RESTful API design
- ✅ MongoDB with Mongoose ODM
- ✅ JWT Authentication
- ✅ Input validation
- ✅ Error handling
- ✅ Security best practices (Helmet, CORS)
- ✅ Logging with Morgan
- ✅ Comprehensive testing (Unit + Integration)
- ✅ CI/CD with GitHub Actions
- ✅ Docker support

## 📋 Prerequisites

- Node.js 16+ 
- MongoDB 6+
- npm or yarn

## 🛠️ Installation

\`\`\`bash
# Clone repository
git clone https://github.com/yourusername/nodejs-express-api.git
cd nodejs-express-api

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env
# Edit .env with your configuration

# Start MongoDB (if local)
mongod

# Run in development mode
npm run dev

# Run in production mode
npm start
\`\`\`

## 🧪 Testing

\`\`\`bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run integration tests only
npm run test:integration

# Run with coverage
npm test -- --coverage
\`\`\`

## 📚 API Documentation

### Base URL
\`http://localhost:3000\`

### Endpoints

#### Health Check
\`\`\`
GET /health
\`\`\`

#### Users

**Get All Users**
\`\`\`
GET /api/users
\`\`\`

**Get Single User**
\`\`\`
GET /api/users/:id
\`\`\`

**Create User**
\`\`\`
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
\`\`\`

**Update User**
\`\`\`
PUT /api/users/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Updated Name"
}
\`\`\`

**Delete User**
\`\`\`
DELETE /api/users/:id
Authorization: Bearer <token>
\`\`\`

## 🐳 Docker

\`\`\`bash
# Build image
docker build -t nodejs-express-api .

# Run container
docker run -p 3000:3000 nodejs-express-api

# Using docker-compose
docker-compose up -d
\`\`\`

## 🔧 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| NODE_ENV | Environment mode | development |
| PORT | Server port | 3000 |
| MONGODB_URI | MongoDB connection string | mongodb://localhost:27017/expressdb |
| JWT_SECRET | Secret key for JWT | (required) |

## 📦 Project Structure

\`\`\`
src/
├── config/         # Configuration files
├── controllers/    # Route controllers
├── middleware/     # Custom middleware
├── models/         # Database models
├── routes/         # API routes
├── utils/          # Utility functions
└── server.js       # App entry point
\`\`\`

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (\`git checkout -b feature/amazing-feature\`)
3. Commit your changes (\`git commit -m 'Add amazing feature'\`)
4. Push to the branch (\`git push origin feature/amazing-feature\`)
5. Open a Pull Request

## 📝 License

MIT License - see LICENSE file for details

## 🔗 Links

- [Express.js Documentation](https://expressjs.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [GitHub Actions Documentation](https://docs.github.com/actions)
\`\`\`

---

### Additional Node.js GitHub Actions Examples

#### Example: Automated Release and Changelog

**File: .github/workflows/release.yml**
```yaml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'

jobs:
  release:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      with:
        fetch-depth: 0
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        registry-url: 'https://registry.npmjs.org'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
    
    - name: Generate changelog
      id: changelog
      uses: metcalfc/changelog-generator@v4.0.1
      with:
        myToken: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Create GitHub Release
      uses: actions/create-release@v1
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      with:
        tag_name: ${{ github.ref }}
        release_name: Release ${{ github.ref }}
        body: ${{ steps.changelog.outputs.changelog }}
        draft: false
        prerelease: false
    
    - name: Publish to NPM
      run: npm publish
      env:
        NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

#### Example: Code Quality and Performance

**File: .github/workflows/code-quality.yml**
```yaml
name: Code Quality

on:
  pull_request:
    branches: [ main ]

jobs:
  quality:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run ESLint
      run: npm run lint -- --format json --output-file eslint-report.json
      continue-on-error: true
    
    - name: Annotate code with ESLint results
      uses: ataylorme/eslint-annotate-action@v2
      with:
        repo-token: ${{ secrets.GITHUB_TOKEN }}
        report-json: eslint-report.json
    
    - name: Check code formatting
      run: npx prettier --check "src/**/*.js"
    
    - name: Run complexity analysis
      run: npx complexity-report src/
    
    - name: Bundle size check
      uses: andresz1/size-limit-action@v1
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
```

#### Example: Performance Testing

**File: .github/workflows/performance.yml**
```yaml
name: Performance Testing

on:
  pull_request:
    branches: [ main ]

jobs:
  performance:
    runs-on: ubuntu-latest
    
    services:
      mongodb:
        image: mongo:6
        ports:
          - 27017:27017
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: |
        npm ci
        npm install -g artillery
    
    - name: Start server
      run: npm start &
      env:
        NODE_ENV: test
        MONGODB_URI: mongodb://localhost:27017/test
    
    - name: Wait for server
      run: npx wait-on http://localhost:3000/health
    
    - name: Run load tests
      run: artillery run tests/performance/load-test.yml
    
    - name: Upload performance report
      uses: actions/upload-artifact@v3
      with:
        name: performance-report
        path: artillery-report.html
```

**File: tests/performance/load-test.yml**
```yaml
config:
  target: "http://localhost:3000"
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 120
      arrivalRate: 50
      name: "Sustained load"
    - duration: 60
      arrivalRate: 100
      name: "Peak load"

scenarios:
  - name: "Get users endpoint"
    flow:
      - get:
          url: "/api/users"
      - think: 1
      - get:
          url: "/api/users/{{ $randomNumber(1, 100) }}"
```

#### Example: Database Migration

**File: .github/workflows/migration.yml**
```yaml
name: Database Migration

on:
  push:
    branches: [ main ]
    paths:
      - 'migrations/**'

jobs:
  migrate:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run migrations
      run: npm run migrate:up
      env:
        MONGODB_URI: ${{ secrets.PROD_MONGODB_URI }}
    
    - name: Verify migration
      run: npm run migrate:status
    
    - name: Notify on Slack
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        text: 'Database migration completed'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
      if: always()
```

---

### Node.js Project Best Practices

#### 1. Package.json Scripts Organization
```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "debug": "node --inspect src/server.js",
    "test": "jest --coverage",
    "test:unit": "jest tests/unit",
    "test:integration": "jest tests/integration",
    "test:watch": "jest --watch",
    "test:e2e": "jest tests/e2e",
    "lint": "eslint src/ tests/",
    "lint:fix": "eslint src/ tests/ --fix",
    "format": "prettier --write \"**/*.{js,json,md}\"",
    "format:check": "prettier --check \"**/*.{js,json,md}\"",
    "validate": "npm run lint && npm run format:check && npm test",
    "build": "babel src -d dist",
    "migrate:up": "node scripts/migrate.js up",
    "migrate:down": "node scripts/migrate.js down",
    "seed": "node scripts/seed.js",
    "docs": "jsdoc -c jsdoc.json",
    "prepare": "husky install",
    "pre-commit": "lint-staged"
  }
}
```

#### 2. Husky Git Hooks Setup
```json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "pre-push": "npm test",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  },
  "lint-staged": {
    "*.js": [
      "eslint --fix",
      "prettier --write",
      "jest --findRelatedTests"
    ],
    "*.{json,md}": [
      "prettier --write"
    ]
  }
}
```

#### 3. Environment-based Configuration

**File: src/config/index.js**
```javascript
require('dotenv').config();

const config = {
  env: process.env.NODE_ENV || 'development',
  port: process.env.PORT || 3000,
  
  database: {
    uri: process.env.MONGODB_URI || 'mongodb://localhost:27017/app',
    options: {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    }
  },
  
  jwt: {
    secret: process.env.JWT_SECRET || 'dev-secret',
    expiresIn: process.env.JWT_EXPIRES_IN || '7d'
  },
  
  cors: {
    origin: process.env.CORS_ORIGIN || '*',
    credentials: true
  },
  
  logging: {
    level: process.env.LOG_LEVEL || 'info',
    format: process.env.NODE_ENV === 'production' ? 'json' : 'dev'
  },
  
  redis: {
    host: process.env.REDIS_HOST || 'localhost',
    port: process.env.REDIS_PORT || 6379,
    password: process.env.REDIS_PASSWORD
  }
};

module.exports = config;
```

#### 4. Logging Setup with Winston

**File: src/config/logger.js**
```javascript
const winston = require('winston');
const config = require('./index');

const logger = winston.createLogger({
  level: config.logging.level,
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
});

if (config.env !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.combine(
      winston.format.colorize(),
      winston.format.simple()
    )
  }));
}

module.exports = logger;
```

---

### Useful Node.js GitHub Repositories to Learn From

1. **Express.js Examples**: https://github.com/expressjs/express/tree/master/examples
2. **Node.js Best Practices**: https://github.com/goldbergyoni/nodebestpractices
3. **Real World Example App**: https://github.com/gothinkster/node-express-realworld-example-app
4. **MERN Stack Example**: https://github.com/amazingandyyy/mern-stack-example
5. **Node.js Starter**: https://github.com/hagopj13/node-express-boilerplate
6. **Microservices Example**: https://github.com/sqshq/piggymetrics
7. **GraphQL API**: https://github.com/apollographql/apollo-server
8. **Nest.js Framework**: https://github.com/nestjs/nest
9. **Fastify Framework**: https://github.com/fastify/fastify
10. **Serverless Framework**: https://github.com/serverless/serverless

---
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

### Sample Project 2: Python Flask API

**File: requirements.txt**
```
Flask==2.3.0
pytest==7.4.0
python-dotenv==1.0.0
```

**File: app.py**
```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route('/')
def home():
    return jsonify({'message': 'Welcome to Flask API'})

@app.route('/api/users', methods=['GET'])
def get_users():
    users = [
        {'id': 1, 'name': 'John Doe'},
        {'id': 2, 'name': 'Jane Smith'}
    ]
    return jsonify(users)

@app.route('/api/users', methods=['POST'])
def create_user():
    data = request.get_json()
    return jsonify(data), 201

if __name__ == '__main__':
    app.run(debug=True)
```

**File: tests/test_app.py**
```python
import pytest
from app import app

@pytest.fixture
def client():
    with app.test_client() as client:
        yield client

def test_home(client):
    response = client.get('/')
    assert response.status_code == 200
    assert b'Welcome' in response.data

def test_get_users(client):
    response = client.get('/api/users')
    assert response.status_code == 200
    data = response.get_json()
    assert len(data) == 2
```

**File: .github/workflows/python-ci.yml**
```yaml
name: Python CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - run: |
          pip install -r requirements.txt
          pytest
```

### Sample Project 3: React Application

**File: package.json**
```json
{
  "name": "react-app",
  "version": "1.0.0",
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1"
  }
}
```

**File: src/App.js**
```javascript
import React, { useState, useEffect } from 'react';
import './App.css';

function App() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchUsers();
  }, []);

  const fetchUsers = async () => {
    try {
      const response = await fetch('/api/users');
      const data = await response.json();
      setUsers(data);
      setLoading(false);
    } catch (error) {
      console.error('Error fetching users:', error);
      setLoading(false);
    }
  };

  if (loading) return <div>Loading...</div>;

  return (
    <div className="App">
      <h1>User List</h1>
      <ul>
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}

export default App;
```

**File: .github/workflows/react-ci.yml**
```yaml
name: React CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - run: npm test -- --watchAll=false
```

---

## Useful Git Commands Cheat Sheet

```bash
# Configuration
git config --global user.name "Name"
git config --global user.email "email@example.com"

# Repository
git init
git clone <url>

# Status & History
git status
git log
git log --oneline --graph --all

# Staging & Committing
git add <file>
git add .
git commit -m "message"
git commit --amend

# Branching
git branch
git branch <name>
git checkout <branch>
git checkout -b <branch>
git merge <branch>
git branch -d <branch>

# Remote
git remote -v
git remote add origin <url>
git push origin <branch>
git pull origin <branch>
git fetch

# Undoing Changes
git reset HEAD <file>
git checkout -- <file>
git revert <commit>
git reset --hard <commit>

# Stashing
git stash
git stash list
git stash apply
git stash pop

# Tags
git tag v1.0.0
git push origin v1.0.0
git tag -d v1.0.0

# Advanced
git rebase <branch>
git cherry-pick <commit>
git bisect start
```

---

## Best Practices Summary

### Commit Messages
```
✅ Good:
- Add user authentication feature
- Fix: Resolve null pointer exception in UserService
- Refactor: Extract database logic into repository pattern
- Docs: Update API documentation for v2.0

❌ Bad:
- fixed stuff
- updates
- asdfasdf
- commit
```

### Branch Naming
```
✅ Good:
- feature/user-authentication
- bugfix/fix-login-error
- hotfix/critical-security-patch
- release/v1.2.0

❌ Bad:
- new-branch
- test
- my-work
- branch1
```

### Pull Request Size
- Keep PRs small and focused (< 400 lines changed)
- One feature or fix per PR
- Write clear descriptions
- Link related issues

### Code Review
- Review within 24 hours
- Be constructive and respectful
- Test the changes locally
- Check for edge cases
- Verify documentation updates

---

## Additional Resources

### Official Documentation
- **Git**: https://git-scm.com/doc
- **GitHub Docs**: https://docs.github.com
- **GitHub Actions**: https://docs.github.com/en/actions

### Learning Resources
- **GitHub Skills**: https://skills.github.com
- **Git Branching Game**: https://learngitbranching.js.org
- **Pro Git Book**: https://git-scm.com/book

### Tools
- **GitHub CLI**: https://cli.github.com
- **GitHub Desktop**: https://desktop.github.com
- **VS Code Git Integration**: Built-in

### Community
- **GitHub Community**: https://github.community
- **GitHub Blog**: https://github.blog
- **Stack Overflow**: Tag [github] or [git]

---

## Conclusion

This guide covers the essential and advanced topics of GitHub and Git. Practice these concepts with real projects to build proficiency. Start with simple repositories and gradually work on more complex projects with collaboration and CI/CD pipelines.

Remember:
- Commit often with meaningful messages
- Use branches for features and fixes
- Write clear pull request descriptions
- Review code thoroughly
- Automate with GitHub Actions
- Document your projects well

Happy coding! 🚀
