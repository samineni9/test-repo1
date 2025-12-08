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

### Sample Project 1: Node.js Express API

**File: package.json**
```json
{
  "name": "express-api",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "jest",
    "lint": "eslint src/"
  },
  "dependencies": {
    "express": "^4.18.0",
    "dotenv": "^16.0.0"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "nodemon": "^3.0.0",
    "eslint": "^8.0.0"
  }
}
```

**File: src/server.js**
```javascript
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.use(express.json());

// Routes
app.get('/', (req, res) => {
  res.json({ message: 'Welcome to the API' });
});

app.get('/api/users', (req, res) => {
  const users = [
    { id: 1, name: 'John Doe' },
    { id: 2, name: 'Jane Smith' }
  ];
  res.json(users);
});

app.post('/api/users', (req, res) => {
  const newUser = req.body;
  res.status(201).json(newUser);
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});

module.exports = app;
```

**File: .github/workflows/ci.yml**
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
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
