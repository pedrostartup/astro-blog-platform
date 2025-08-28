# 🤝 Contributing to Astro Blog Platform

Thank you for your interest in contributing to the Astro Blog Platform! This document provides guidelines and information for contributors.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Reporting Bugs](#reporting-bugs)
- [Feature Requests](#feature-requests)

## 📜 Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## 🚀 How Can I Contribute?

### Reporting Bugs

- Use the GitHub issue tracker
- Include detailed steps to reproduce the bug
- Provide your operating system and browser information
- Include screenshots if applicable

### Suggesting Enhancements

- Use the GitHub issue tracker
- Clearly describe the enhancement
- Explain why this enhancement would be useful
- Include mockups or examples if possible

### Pull Requests

- Fork the repository
- Create a feature branch
- Make your changes
- Test thoroughly
- Submit a pull request

## 🛠️ Development Setup

### Prerequisites

- Node.js (v18.0.0 or higher)
- npm (v8.0.0 or higher)
- Git

### Setup Steps

1. **Fork and Clone**
   ```bash
   git clone https://github.com/yourusername/astro-blog-platform.git
   cd astro-blog-platform
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

## 🔄 Pull Request Process

1. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Your Changes**
   - Follow the coding standards
   - Write tests if applicable
   - Update documentation

3. **Test Your Changes**
   ```bash
   npm run build
   npm run preview
   ```

4. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

5. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Use the PR template
   - Describe your changes clearly
   - Link any related issues

## 📝 Coding Standards

### General Guidelines

- **Code Style**: Follow the existing code style
- **Comments**: Add comments for complex logic
- **Naming**: Use descriptive variable and function names
- **Error Handling**: Implement proper error handling

### Astro Specific

- **Components**: Use `.astro` extension for Astro components
- **Props**: Define TypeScript interfaces for component props
- **Styling**: Use Tailwind CSS classes
- **SEO**: Include proper meta tags and structured data

### TypeScript

- **Types**: Define proper TypeScript types
- **Interfaces**: Use interfaces for object shapes
- **Generics**: Use generics when appropriate

### CSS/Tailwind

- **Utility Classes**: Prefer Tailwind utility classes
- **Custom CSS**: Use component-scoped styles when needed
- **Responsive**: Ensure mobile-first responsive design

## 🧪 Testing Guidelines

### Manual Testing

1. **Cross-browser Testing**
   - Chrome, Firefox, Safari, Edge
   - Mobile browsers

2. **Responsive Testing**
   - Desktop (1200px+)
   - Tablet (768px-1199px)
   - Mobile (<768px)

3. **Functionality Testing**
   - All navigation links work
   - Forms submit correctly
   - Images load properly
   - Admin dashboard functions

### Performance Testing

- Run Lighthouse audits
- Check Core Web Vitals
- Verify image optimization
- Test loading times

## 🐛 Reporting Bugs

### Bug Report Template

```markdown
**Bug Description**
A clear description of what the bug is.

**Steps to Reproduce**
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

**Expected Behavior**
What you expected to happen.

**Actual Behavior**
What actually happened.

**Screenshots**
If applicable, add screenshots.

**Environment**
- OS: [e.g. macOS, Windows, Linux]
- Browser: [e.g. Chrome, Firefox, Safari]
- Version: [e.g. 22]

**Additional Context**
Any other context about the problem.
```

## 💡 Feature Requests

### Feature Request Template

```markdown
**Feature Description**
A clear description of the feature you'd like to see.

**Problem Statement**
What problem does this feature solve?

**Proposed Solution**
How would you like this feature to work?

**Alternative Solutions**
Any alternative solutions you've considered.

**Additional Context**
Any other context or screenshots.
```

## 📚 Documentation

### Updating Documentation

- Keep README.md up to date
- Update component documentation
- Add inline code comments
- Update API documentation if applicable

### Documentation Standards

- Use clear, concise language
- Include code examples
- Add screenshots for UI changes
- Keep documentation in sync with code

## 🏷️ Commit Message Format

Use conventional commit format:

```
type(scope): description

[optional body]

[optional footer]
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

### Examples

```
feat(blog): add pagination to blog listing
fix(admin): resolve dashboard loading issue
docs(readme): update installation instructions
style(components): improve button hover states
```

## 🔍 Review Process

1. **Code Review**: All PRs require review
2. **Testing**: Ensure all tests pass
3. **Documentation**: Update docs if needed
4. **Approval**: At least one maintainer approval required

## 🎉 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- GitHub contributors page

## 📞 Getting Help

- **Issues**: [GitHub Issues](https://github.com/yourusername/astro-blog-platform/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/astro-blog-platform/discussions)
- **Documentation**: [Astro Docs](https://docs.astro.build/)

Thank you for contributing to the Astro Blog Platform! 🚀
