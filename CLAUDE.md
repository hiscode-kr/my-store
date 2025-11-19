# CLAUDE.md - AI Assistant Guide for my-store

This document provides comprehensive guidance for AI assistants working with this codebase.

## Project Overview

**Repository**: my-store
**Status**: New/Uninitialized Project
**Last Updated**: 2025-11-19

This repository is intended for a store/e-commerce application. The project structure and technology stack will be documented here as development progresses.

---

## Quick Reference

### Common Commands

```bash
# Development (update when project is initialized)
npm install          # Install dependencies
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
npm run lint         # Run linter
```

### Key Directories

```
my-store/
├── CLAUDE.md        # This file - AI assistant guide
├── README.md        # Project documentation (to be created)
├── package.json     # Dependencies and scripts (to be created)
├── src/             # Source code (to be created)
│   ├── components/  # Reusable UI components
│   ├── pages/       # Page components/routes
│   ├── services/    # API and business logic
│   ├── hooks/       # Custom React hooks
│   ├── utils/       # Utility functions
│   ├── types/       # TypeScript type definitions
│   └── styles/      # Global styles
├── public/          # Static assets
├── tests/           # Test files
└── config/          # Configuration files
```

---

## Development Workflow

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Hotfixes: `hotfix/<description>`
- AI-assisted branches: `claude/<session-id>`

### Commit Message Format

Use conventional commits:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
- `feat(cart): add item quantity selector`
- `fix(auth): resolve token refresh issue`
- `docs(readme): update installation instructions`

### Pull Request Process

1. Create feature branch from main
2. Make changes with atomic commits
3. Write/update tests
4. Update documentation
5. Create PR with clear description
6. Request review

---

## Code Conventions

### General Principles

- **DRY**: Don't Repeat Yourself
- **KISS**: Keep It Simple, Stupid
- **SOLID**: Follow SOLID principles for maintainable code
- **Clean Code**: Write self-documenting code with clear naming

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `ProductCard.tsx` |
| Hooks | camelCase with 'use' prefix | `useCart.ts` |
| Utilities | camelCase | `formatPrice.ts` |
| Constants | UPPER_SNAKE_CASE | `API_BASE_URL` |
| Types/Interfaces | PascalCase | `Product`, `CartItem` |
| CSS Classes | kebab-case or BEM | `product-card`, `product-card__title` |

### File Organization

- One component per file
- Co-locate related files (component, styles, tests)
- Index files for clean imports
- Separate concerns (UI, logic, data)

### TypeScript Guidelines

- Use strict mode
- Avoid `any` type - use `unknown` if type is truly unknown
- Define interfaces for all data structures
- Use type guards for runtime type checking
- Export types from dedicated type files

---

## Testing Guidelines

### Test Structure

```
tests/
├── unit/           # Unit tests for individual functions/components
├── integration/    # Integration tests for feature workflows
└── e2e/            # End-to-end tests
```

### Testing Principles

- Write tests for all new features
- Maintain minimum 80% code coverage
- Test edge cases and error states
- Use meaningful test descriptions
- Mock external dependencies

### Test Naming

```typescript
describe('ComponentName', () => {
  it('should [expected behavior] when [condition]', () => {
    // test implementation
  });
});
```

---

## Security Practices

### Code Security

- Never commit secrets or API keys
- Use environment variables for sensitive data
- Sanitize all user inputs
- Implement proper authentication/authorization
- Follow OWASP Top 10 guidelines

### Sensitive Files to Never Commit

- `.env` files (use `.env.example` as template)
- `credentials.json`
- Private keys (`*.pem`, `*.key`)
- Database dumps
- IDE settings with credentials

---

## Environment Configuration

### Environment Variables

Create `.env.local` for local development (never commit):

```bash
# API Configuration
API_BASE_URL=http://localhost:3000/api
API_KEY=your-api-key

# Database
DATABASE_URL=your-database-url

# Authentication
AUTH_SECRET=your-auth-secret
```

### Configuration Files

- `.env.example` - Template for environment variables
- `next.config.js` / `vite.config.ts` - Build configuration
- `tsconfig.json` - TypeScript configuration
- `.eslintrc.js` - Linting rules
- `.prettierrc` - Code formatting

---

## Performance Guidelines

- Lazy load components and routes
- Optimize images (use WebP, proper sizing)
- Implement proper caching strategies
- Minimize bundle size
- Use React.memo for expensive renders
- Profile and optimize database queries

---

## Documentation Standards

### Code Comments

- Use JSDoc for functions and components
- Explain "why", not "what"
- Keep comments up to date
- Document complex algorithms

```typescript
/**
 * Calculates the total price including tax and discounts
 * @param items - Cart items with quantities
 * @param taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @returns Total price in cents
 */
function calculateTotal(items: CartItem[], taxRate: number): number {
  // Implementation
}
```

### README Updates

Update README.md when:
- Adding new features
- Changing setup instructions
- Modifying API endpoints
- Updating dependencies

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read First**: Always read relevant files before making changes
2. **Understand Context**: Check related components and dependencies
3. **Follow Patterns**: Match existing code style and patterns
4. **Test Changes**: Run tests after modifications
5. **Document Changes**: Update relevant documentation

### Common Tasks

#### Adding a New Component

1. Create component file in appropriate directory
2. Add TypeScript types/interfaces
3. Implement component logic
4. Add styles (CSS modules or styled-components)
5. Write unit tests
6. Export from index file
7. Document props with JSDoc

#### Fixing a Bug

1. Reproduce the issue
2. Identify root cause
3. Write failing test
4. Implement fix
5. Verify test passes
6. Check for regressions
7. Update changelog if applicable

#### Adding a New Feature

1. Understand requirements
2. Plan implementation approach
3. Create necessary files/components
4. Implement core functionality
5. Add error handling
6. Write comprehensive tests
7. Update documentation
8. Create PR with clear description

### Things to Avoid

- Making changes without reading the file first
- Ignoring existing patterns and conventions
- Skipping tests for "simple" changes
- Committing sensitive data
- Making overly large commits
- Leaving console.logs in production code

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Dependencies not installing | Delete `node_modules` and `package-lock.json`, then `npm install` |
| TypeScript errors | Run `npm run typecheck` and fix type issues |
| Tests failing | Check test output, update snapshots if needed |
| Build failing | Check console for errors, verify environment variables |

---

## Resources

### Project Links

- Repository: (add link)
- Documentation: (add link)
- Issue Tracker: (add link)
- CI/CD Pipeline: (add link)

### External Documentation

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Next.js Documentation](https://nextjs.org/docs) (if applicable)
- [Testing Library](https://testing-library.com/docs/)

---

## Changelog

### 2025-11-19
- Initial CLAUDE.md created
- Repository initialized (empty state)
- Template structure established for future development

---

## Notes for Future Updates

As the project develops, update this document with:

- [ ] Specific tech stack details (React/Next.js/Vue, etc.)
- [ ] Actual directory structure
- [ ] Database schema information
- [ ] API endpoint documentation
- [ ] Deployment procedures
- [ ] Specific testing requirements
- [ ] Third-party service integrations
- [ ] Performance benchmarks
- [ ] Accessibility requirements
