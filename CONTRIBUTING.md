# Contributing to Persistent Terminal API

First off, thank you for considering contributing to Persistent Terminal API! It's people like you that make this project better for AI assistants and developers everywhere.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Testing](#testing)

## 📜 Code of Conduct

This project adheres to a Code of Conduct. By participating, you are expected to uphold this code. Please be respectful and constructive in all interactions.

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear descriptive title**
- **Detailed steps to reproduce**
- **Expected vs actual behavior**
- **Environment details** (OS, Node.js version, etc.)
- **Error logs** if applicable

**Bug Report Template:**

```markdown
## Description
[Clear description of the bug]

## Steps to Reproduce
1. Start the server with...
2. Send request to...
3. Observe error...

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- OS: [e.g., macOS 14.0]
- Node.js: [e.g., v20.0.0]
- Version: [e.g., 1.0.0]

## Logs
```
[Paste relevant logs]
```
```

### Suggesting Features

Feature requests are welcome! Please provide:

- **Clear use case** - Why is this feature needed?
- **Proposed solution** - How should it work?
- **Alternatives considered** - What other approaches did you think about?
- **Impact** - Who will benefit from this?

### Pull Requests

We actively welcome your pull requests:

1. Fork the repo and create your branch from `main`
2. If you've added code, add tests
3. Ensure the test suite passes
4. Update documentation if needed
5. Follow the coding standards
6. Submit the PR with a clear description

## 🛠️ Development Setup

### Prerequisites

- Node.js >= 18.0.0
- npm or yarn
- Git

### Setup Steps

```bash
# 1. Fork and clone the repository
git clone https://github.com/yourusername/persistent-terminal-api.git
cd persistent-terminal-api

# 2. Install dependencies
npm install

# 3. Copy environment file
cp .env.example .env

# 4. Start development server
npm run dev

# 5. In another terminal, start frontend
cd frontend
node server.js
```

### Project Structure

```
src/
├── index.ts              # Entry point
├── server.ts             # Express setup
├── routes/               # API routes
├── controllers/          # Request handlers
├── services/             # Business logic
│   ├── terminalManager.ts
│   └── outputBuffer.ts
├── middleware/           # Express middleware
└── types/                # TypeScript types

frontend/
├── server.js             # Static server
├── index.html            # Web UI
└── app.js                # Frontend logic
```

## 🔄 Pull Request Process

### 1. Branch Naming

Use descriptive branch names:

- `feature/add-websocket-support`
- `fix/terminal-memory-leak`
- `docs/update-api-examples`
- `refactor/improve-buffer-logic`

### 2. Making Changes

```bash
# Create feature branch
git checkout -b feature/amazing-feature

# Make your changes
# ... edit files ...

# Stage changes
git add .

# Commit with clear message
git commit -m "feat: add WebSocket support for real-time output"

# Push to your fork
git push origin feature/amazing-feature
```

### 3. PR Checklist

Before submitting, ensure:

- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No new warnings introduced
- [ ] Tests added/updated (when applicable)
- [ ] All tests pass
- [ ] Branch is up-to-date with main

### 4. PR Description Template

```markdown
## Description
[Brief description of changes]

## Type of Change
- [ ] Bug fix (non-breaking change)
- [ ] New feature (non-breaking change)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Related Issue
Fixes #[issue_number]

## Testing
[Describe testing performed]

## Screenshots (if applicable)
[Add screenshots]

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] Tests added/pass
```

## 📝 Coding Standards

### TypeScript Style

```typescript
// ✅ Good: Clear naming, typed parameters
export async function createTerminal(options: TerminalOptions): Promise<TerminalSession> {
  const { userId, cwd, shell } = options;
  
  if (!userId || !cwd) {
    throw new Error('userId and cwd are required');
  }
  
  // Implementation...
}

// ❌ Bad: Unclear naming, missing types
export async function create(opts: any) {
  if (!opts.u || !opts.c) throw new Error('err');
  // ...
}
```

### Code Organization

1. **Imports** - Group by external → internal → types
2. **Constants** - Define at top of file
3. **Functions** - Export public functions, keep helpers private
4. **Error Handling** - Always handle errors gracefully

### Error Messages

```typescript
// ✅ Good: Descriptive, actionable
throw new Error('userId (用户标识) 参数是必填的，请指定唯一的用户标识（如: claude-assistant-1, gpt-bot-2）');

// ❌ Bad: Vague
throw new Error('Invalid input');
```

## 📦 Commit Guidelines

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

### Examples

```bash
# Feature
git commit -m "feat(api): add WebSocket support for real-time terminal output"

# Bug fix
git commit -m "fix(buffer): resolve memory leak in circular buffer"

# Documentation
git commit -m "docs(readme): add Python client example"

# Breaking change
git commit -m "feat(api)!: change output format to include metadata

BREAKING CHANGE: Output response structure has changed.
Old: { output: string }
New: { output: string, metadata: {...} }"
```

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- terminalManager.test.ts

# Run with coverage
npm run test:coverage
```

### Writing Tests

```typescript
// Example test
describe('TerminalManager', () => {
  it('should create terminal with required parameters', async () => {
    const manager = new TerminalManager();
    const session = await manager.createTerminal({
      userId: 'test-user',
      cwd: '/tmp'
    });
    
    expect(session.userId).toBe('test-user');
    expect(session.cwd).toBe('/tmp');
    expect(session.status).toBe('active');
  });
  
  it('should throw error when userId is missing', async () => {
    const manager = new TerminalManager();
    
    await expect(manager.createTerminal({ cwd: '/tmp' }))
      .rejects.toThrow('userId is required');
  });
});
```

## 🎯 Areas for Contribution

We especially welcome contributions in:

### High Priority
- [ ] Authentication & authorization system
- [ ] Rate limiting middleware
- [ ] WebSocket support for real-time output
- [ ] Comprehensive test suite
- [ ] Docker containerization

### Medium Priority
- [ ] Terminal session recording/playback
- [ ] Advanced output filtering
- [ ] Metrics & monitoring integration
- [ ] Command history tracking
- [ ] Multi-shell support improvements

### Low Priority
- [ ] Additional language client libraries
- [ ] UI/UX improvements
- [ ] Documentation translations
- [ ] Example integrations

## 📚 Documentation

When updating documentation:

- Keep language clear and concise
- Provide code examples
- Update both English and Chinese docs when applicable
- Test all command examples
- Add screenshots for UI changes

## 🔍 Code Review Process

1. **Automated Checks** - CI/CD must pass
2. **Maintainer Review** - At least one maintainer approval required
3. **Community Feedback** - Address any community comments
4. **Final Approval** - Merge when all requirements met

### Review Timeline

- Initial review: Within 48 hours
- Follow-up reviews: Within 24 hours
- Merge: After final approval

## ❓ Questions?

- 📖 Check [Documentation](./PROMPT.md)
- 💬 Open a [Discussion](https://github.com/yourusername/persistent-terminal-api/discussions)
- 🐛 Create an [Issue](https://github.com/yourusername/persistent-terminal-api/issues)

## 🙏 Thank You!

Your contributions make this project better for everyone. We appreciate your time and effort!

---

**Happy Coding!** 🚀
