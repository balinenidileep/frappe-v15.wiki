# Pull Request Template

## 🚀 Summary
Provide a clear and concise description of what this PR does and why it's needed.

**Example:**
- Fixes the bug where the modal does not close on clicking the "X" icon
- Implements new customer feedback form functionality

## 🔗 Related Issues
- Closes #[issue_number]
- Related to #[issue_number]

## ✅ Changes Made
List all significant changes in this PR:

- [ ] New features added
- [ ] Bug fixes implemented
- [ ] Code refactoring
- [ ] Documentation updates
- [ ] Dependencies updated

**Example:**
- Refactored Modal component to use React Context for state management
- Added onClick handler to close icon
- Updated test cases in Modal.test.tsx

## 🧪 Testing Instructions
1. Pull the latest changes:
   ```bash
   git pull origin [branch-name]
   ```

2. Start the development server:
   ```bash
   bench start
   ```

3. Run migrations (if needed):
   ```bash
   bench migrate
   ```

4. Test the following scenarios:
   - [ ] Test case 1
   - [ ] Test case 2

## 🖼️ Visual Changes
Add screenshots, GIFs, or videos to demonstrate:
- UI changes
- New features
- Bug fixes

## 📝 Notes for Reviewers
- Design decisions and rationale
- Edge cases handled
- Technical considerations
- Areas requiring special attention

## 📝 Commit Message Format
```
[type](scope): description

# Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code style changes (formatting, etc.)
- refactor: Code refactoring
- test: Adding or modifying tests
- chore: Maintenance tasks

# Scope (optional):
- component: Changes to specific component
- api: API-related changes
- config: Configuration changes

# Description:
- Use present tense ("add feature" not "added feature")
- Reference issue numbers if applicable
- Keep it concise and clear

# Example:
[feat](component): Add customer feedback form (#123)
``` 