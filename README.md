# Git Branching and Merging Lab - Starter Repository

Welcome to the Git Branching and Merging Lab! This repository contains a simple calculator application that you'll use to practice essential Git workflows.

## 🎯 Learning Objectives

By completing this lab, you will learn how to:
- Create and manage Git branches
- Make commits following best practices
- Create and review pull requests
- Merge branches effectively
- Resolve merge conflicts
- Work collaboratively using Git

## 📁 Repository Structure

```
branching-merging-starter/
├── src/
│   └── index.js          # Calculator implementation
├── test/
│   └── app.test.js       # Test suite
├── .github/
│   └── workflows/
│       └── ci.yml        # CI/CD configuration
├── README.md             # This file
├── CONTRIBUTING.md       # Contribution guidelines
└── package.json          # Project configuration
```

## 🚀 Getting Started

### Prerequisites

- Git installed on your machine
- Node.js (v18 or higher)
- A GitHub account
- A code editor (VS Code, Sublime, etc.)

### Setup Instructions

1. **Fork this repository** to your own GitHub account

2. **Clone your fork** to your local machine:
   ```bash
   git clone https://github.com/YOUR_USERNAME/branching-merging-starter-repo.git
   cd branching-merging-starter-repo
   ```

3. **Install dependencies**:
   ```bash
   npm install
   ```

4. **Run the tests** to ensure everything is working:
   ```bash
   npm test
   ```

## 📝 Lab Instructions

### Exercise 1: Create a Feature Branch

1. Create a new branch for adding a modulo function:
   ```bash
   git checkout -b feature/add-modulo
   ```

2. Add the modulo function to `src/index.js`:
   ```javascript
   function modulo(a, b) {
     if (b === 0) {
       throw new Error('Cannot modulo by zero');
     }
     return a % b;
   }
   ```

3. Export the function and add tests in `test/app.test.js`

4. Commit your changes with a descriptive message:
   ```bash
   git add .
   git commit -m "feat: add modulo function with tests"
   ```

5. Push your branch and create a pull request:
   ```bash
   git push origin feature/add-modulo
   ```

### Exercise 2: Create Another Feature Branch

1. Switch back to main and create a new branch:
   ```bash
   git checkout main
   git checkout -b feature/add-power
   ```

2. Add a power function to `src/index.js`:
   ```javascript
   function power(base, exponent) {
     return Math.pow(base, exponent);
   }
   ```

3. Export the function, add tests, commit, and push

### Exercise 3: Practice Merging

1. Merge your first feature branch:
   - Go to GitHub and review your PR
   - Ensure CI passes
   - Merge the pull request
   - Pull the changes locally:
     ```bash
     git checkout main
     git pull origin main
     ```

2. Rebase or merge your second feature branch with the updated main

### Exercise 4: Resolve Merge Conflicts (Advanced)

Your instructor may create intentional conflicts for you to practice resolving. When you encounter a conflict:

1. Identify the conflicting files
2. Open the files and look for conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Decide which changes to keep
4. Remove the conflict markers
5. Test your changes
6. Commit the resolution

## 🧪 Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage
```

## 📋 Best Practices

- **Always create a branch** for new features or bug fixes
- **Write descriptive commit messages** following the conventional commits format
- **Keep commits focused** - one logical change per commit
- **Test before committing** - ensure all tests pass
- **Pull before push** - keep your branch up to date
- **Review your own PR** before requesting reviews from others

## 🔧 Troubleshooting

### Tests fail after cloning
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Branch is behind main
```bash
git checkout main
git pull origin main
git checkout your-branch
git rebase main
```

### Accidental commit to main
```bash
git reset HEAD~1
git checkout -b feature/your-feature
git add .
git commit -m "your message"
```

## 📚 Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)

## 🤝 Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## ✨ Acknowledgments

This lab is designed to help students learn Git branching and merging in a practical, hands-on way. Happy coding!

---

**Need help?** Open an issue or ask your instructor for assistance.