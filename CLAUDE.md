# CLAUDE.md - AI Assistant Guide for Chahana

This document provides guidance for AI assistants working with the Chahana codebase.

## Project Overview

**Repository**: AfnoBazar-np/chahana
**Status**: Initial setup - this is a new repository

> **Note**: This document should be updated as the project develops with specific details about architecture, conventions, and workflows.

## Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd chahana

# Install dependencies (update based on project type)
# npm install          # For Node.js projects
# pip install -r requirements.txt  # For Python projects
# bundle install       # For Ruby projects

# Run development server (update command)
# npm run dev
# python manage.py runserver
# rails server
```

## Project Structure

<!-- Update this section as the project structure develops -->

```
chahana/
├── CLAUDE.md          # AI assistant guide (this file)
├── README.md          # Project documentation
├── src/               # Source code (to be created)
├── tests/             # Test files (to be created)
├── docs/              # Documentation (to be created)
└── ...
```

## Development Guidelines

### Code Style

- Write clean, readable, and self-documenting code
- Follow the established patterns in the codebase
- Keep functions/methods focused and single-purpose
- Use meaningful variable and function names

### Git Workflow

1. **Branch Naming Convention**:
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Hotfixes: `hotfix/<description>`

2. **Commit Messages**:
   - Use present tense ("Add feature" not "Added feature")
   - Be descriptive but concise
   - Reference issue numbers when applicable

3. **Pull Requests**:
   - Include a clear description of changes
   - Reference related issues
   - Ensure all tests pass before requesting review

### Testing

- Write tests for new functionality
- Run tests before committing: `npm test` (or equivalent)
- Maintain good test coverage

## Key Conventions

### For AI Assistants

When working with this codebase:

1. **Before making changes**:
   - Read and understand existing code before modifying
   - Check for existing patterns and follow them
   - Understand the full context of what you're changing

2. **Making changes**:
   - Make minimal, focused changes
   - Don't over-engineer solutions
   - Follow existing code style and conventions
   - Avoid introducing security vulnerabilities

3. **After making changes**:
   - Test your changes
   - Verify the build passes
   - Commit with clear messages

## Common Commands

<!-- Update these based on actual project setup -->

```bash
# Development
npm run dev              # Start development server
npm run build            # Build for production
npm run lint             # Run linter
npm run format           # Format code

# Testing
npm test                 # Run tests
npm run test:watch       # Run tests in watch mode
npm run test:coverage    # Run tests with coverage

# Database (if applicable)
npm run db:migrate       # Run migrations
npm run db:seed          # Seed database
```

## Architecture Notes

<!-- Document key architectural decisions here -->

- **Frontend**: TBD
- **Backend**: TBD
- **Database**: TBD
- **Authentication**: TBD
- **Deployment**: TBD

## Environment Variables

<!-- List required environment variables -->

```env
# Example environment variables (create .env file)
# DATABASE_URL=
# API_KEY=
# NODE_ENV=development
```

## Troubleshooting

### Common Issues

1. **Dependencies not installing**
   - Ensure you have the correct runtime version
   - Clear cache and reinstall: `rm -rf node_modules && npm install`

2. **Tests failing**
   - Check for environment-specific configurations
   - Ensure test database is properly set up

## Resources

- [Project Documentation](./docs/) (to be created)
- [API Documentation](./docs/api.md) (to be created)
- [Contributing Guidelines](./CONTRIBUTING.md) (to be created)

---

*Last updated: 2025-11-23*

> This file should be updated regularly as the project evolves. When significant changes are made to the project structure, conventions, or workflows, update this document accordingly.
