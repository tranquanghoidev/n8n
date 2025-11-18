# n8n Codebase Guide for AI Assistants

This guide provides a comprehensive overview of the n8n codebase structure, development workflows, and conventions to help AI assistants effectively contribute to this project.

## Table of Contents

- [Overview](#overview)
- [Monorepo Structure](#monorepo-structure)
- [Key Directories](#key-directories)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Development Workflows](#development-workflows)
- [Testing](#testing)
- [Code Style and Formatting](#code-style-and-formatting)
- [Git Conventions](#git-conventions)
- [Common Commands](#common-commands)
- [Important Patterns](#important-patterns)
- [AI Assistant Guidelines](#ai-assistant-guidelines)

## Overview

n8n is a **fair-code** licensed workflow automation platform that combines the flexibility of code with the speed of no-code. It features:

- 400+ integrations
- Native AI capabilities (LangChain)
- Self-hostable architecture
- Enterprise-ready features (SSO, RBAC, permissions)
- Visual workflow editor (Vue 3)
- Code execution (JavaScript/Python)

**Repository**: https://github.com/n8n-io/n8n
**License**: Sustainable Use License + n8n Enterprise License
**Version**: 1.83.0

## Monorepo Structure

n8n is a **pnpm monorepo** using **Turbo** for build orchestration.

### Core Application Packages

| Package | Location | Purpose |
|---------|----------|---------|
| `n8n` | `packages/cli` | Main CLI application, backend server, Express API |
| `n8n-core` | `packages/core` | Core workflow execution engine |
| `n8n-workflow` | `packages/workflow` | Workflow definitions and interfaces |
| `n8n-nodes-base` | `packages/nodes-base` | 400+ base node integrations |
| `n8n-editor-ui` | `packages/frontend/editor-ui` | Vue 3 frontend workflow editor |

### Frontend Packages

| Package | Purpose |
|---------|---------|
| `@n8n/design-system` | Vue 3 component library (Element Plus based) |
| `@n8n/chat` | Chat widget component |
| `@n8n/composables` | Shared Vue composables |

### AI/LangChain

| Package | Purpose |
|---------|---------|
| `@n8n/nodes-langchain` | AI nodes and LangChain integrations |

### Infrastructure Packages

| Package | Purpose |
|---------|---------|
| `@n8n/config` | Configuration management with dependency injection |
| `@n8n/di` | Custom dependency injection (fork of typedi) |
| `@n8n/permissions` | Permission system (RBAC) |
| `@n8n/task-runner` | Task execution runtime |
| `@n8n/api-types` | Shared TypeScript types for API |
| `@n8n/utils` | Shared utilities |
| `@n8n/imap` | IMAP client functionality |
| `@n8n/client-oauth2` | OAuth2 client |

### Development Tools

| Package | Purpose |
|---------|---------|
| `@n8n/eslint-config` | Shared ESLint configuration |
| `@n8n/typescript-config` | Shared TypeScript configuration |
| `@n8n/vitest-config` | Vitest test configuration |
| `@n8n/storybook` | Storybook for design system |
| `@n8n/codemirror-lang` | Custom CodeMirror language support |
| `@n8n/json-schema-to-zod` | JSON schema to Zod converter |
| `@n8n/benchmark` | Performance benchmarking |
| `n8n-node-dev` | CLI for creating custom nodes |

### Testing

| Package | Purpose |
|---------|---------|
| `cypress` | Cypress E2E test suite |

## Key Directories

```
/home/user/n8n/
├── .devcontainer/          # VS Code dev container config
├── .github/                # GitHub workflows, CI/CD (20+ workflows)
│   └── workflows/          # CI for tests, releases, E2E, linting
├── .vscode/                # VS Code workspace settings
├── assets/                 # Static assets (images, screenshots)
├── cypress/                # E2E test suite (Cypress)
├── docker/                 # Docker configurations
│   └── images/            # Dockerfiles (n8n, n8n-base, n8n-custom)
├── packages/               # Main monorepo packages (27 packages)
│   ├── @n8n/              # Scoped packages (17 packages)
│   ├── cli/               # Main backend application (Express server)
│   ├── core/              # Workflow execution engine
│   ├── frontend/          # Frontend packages
│   │   ├── @n8n/chat/
│   │   ├── @n8n/composables/
│   │   ├── @n8n/design-system/
│   │   └── editor-ui/     # Main Vue 3 editor
│   ├── node-dev/          # Node development CLI
│   ├── nodes-base/        # Base nodes (400+ integrations)
│   └── workflow/          # Workflow core logic
├── patches/               # pnpm patches for dependencies
└── scripts/               # Build and automation scripts
```

## Architecture

### Backend Architecture (Node.js/TypeScript)

**Main Backend** (`packages/cli/src/`):

```
cli/src/
├── commands/              # CLI commands (oclif framework)
│   ├── db/               # Database migration commands
│   ├── export/, import/  # Workflow export/import
│   ├── ldap/            # LDAP commands (Enterprise)
│   └── user-management/ # User management commands
├── controllers/          # Express REST API controllers
├── databases/           # TypeORM configuration
│   ├── entities/        # Database models (Workflow, Execution, User, etc.)
│   ├── migrations/      # Database migrations (auto-generated)
│   └── repositories/    # Repository pattern for data access
├── services/            # Business logic services
├── scaling/             # Queue/worker management (Bull)
│   ├── pubsub/         # Redis pub/sub for distributed systems
│   └── redis/          # Redis integration
├── auth/               # Authentication (JWT, OAuth, Session)
├── webhooks/           # Webhook handling (production, test)
├── workflows/          # Workflow management
├── executions/         # Execution management and tracking
├── credentials/        # Credential management and encryption
├── push/              # WebSocket push notifications to frontend
├── public-api/        # REST API (OpenAPI/Swagger)
├── sso.ee/            # Single Sign-On (Enterprise)
├── ldap.ee/           # LDAP integration (Enterprise)
├── external-secrets.ee/ # External secrets providers (Enterprise)
├── task-runners/      # Task execution runtime
├── telemetry/         # Usage analytics
├── metrics/           # Prometheus metrics
└── eventbus/          # Event bus for audit logs
```

**Key Backend Technologies**:
- **Framework**: Express.js 4.21.1
- **CLI Framework**: Oclif 4.0.7
- **ORM**: TypeORM (custom fork @n8n/typeorm 0.3.20-12)
- **Databases**: PostgreSQL, MySQL, SQLite, MariaDB
- **Queue**: Bull 4.12.1 (Redis-based)
- **DI**: Custom @n8n/di (fork of typedi)
- **Validation**: class-validator, class-transformer, zod
- **Auth**: JWT, OAuth 1.0a/2.0, SAML

### Frontend Architecture (Vue 3)

**Main Frontend** (`packages/frontend/editor-ui/src/`):

```
editor-ui/src/
├── components/         # Vue components (600+ components)
├── views/             # Route views (workflow, credentials, settings, etc.)
├── stores/            # Pinia state management (30+ stores)
├── composables/       # Vue 3 composables
├── api/              # API client (axios-based)
├── plugins/          # Vue plugins
├── routes/           # Vue Router configuration
├── styles/           # SCSS styles
├── utils/            # Utility functions
├── mixins/           # Vue mixins (legacy)
├── models/           # TypeScript models
├── event-bus/        # Event bus
└── push-connection/  # WebSocket connection to backend
```

**Key Frontend Technologies**:
- **Framework**: Vue 3.5.13 (Composition API + Options API)
- **State Management**: Pinia 2.2.4
- **Router**: Vue Router 4.5.0
- **UI Library**: Element Plus 2.4.3 (via @n8n/design-system)
- **Workflow Canvas**: @vue-flow/core 1.42.1
- **Code Editor**: CodeMirror 6
- **Build Tool**: Vite 6.2.0
- **Testing**: Vitest 3.0.7

### Workflow Engine

**Core Workflow** (`packages/workflow/src/`):

```
workflow/src/
├── Extensions/         # Expression extensions (Date, Array, Object, String, etc.)
├── NativeMethods/     # Native method implementations
├── NodeParameters/    # Node parameter handling and validation
├── errors/           # Custom error classes
└── Workflow.ts       # Main workflow execution logic
```

**Key Classes**:
- `Workflow` - Main workflow execution
- `WorkflowDataProxy` - Data access in expressions
- `Expression` - Expression evaluation engine
- `NodeHelpers` - Utility functions for nodes

### Nodes Architecture

**Base Nodes** (`packages/nodes-base/`):

```
nodes-base/
├── credentials/       # 400+ credential definitions
├── nodes/            # 800+ node implementations
│   ├── Google/       # Google services (Gmail, Sheets, Drive, etc.)
│   ├── Slack/        # Slack integration
│   ├── Transform/    # Data transformation nodes
│   ├── HttpRequest/  # HTTP request node
│   ├── Code/         # JavaScript/Python code execution
│   └── ...           # Many more integrations
├── utils/            # Shared node utilities
└── test/             # Node tests
```

**Node Structure**:
Each node typically consists of:
- `*.node.ts` - Main node implementation
- `*.node.json` or `*.node.parameters.ts` - Node parameter definitions
- `GenericFunctions.ts` - Helper functions for API calls
- `test/` - Node-specific tests

### Enterprise Features

Directories with `.ee` suffix contain Enterprise Edition code:
- `packages/cli/src/environments.ee/` - Source control, variables
- `packages/cli/src/sso.ee/` - SSO/SAML
- `packages/cli/src/ldap.ee/` - LDAP integration
- `packages/cli/src/external-secrets.ee/` - External secret providers (AWS, Vault, etc.)
- `packages/cli/src/evaluation.ee/` - Workflow test runner

## Technology Stack

### Requirements

- **Node.js**: >=20.15
- **pnpm**: >=10.2.1
- **Python**: For native dependencies
- **Build tools**: gcc, make (Linux), windows-build-tools (Windows)

### Backend Stack

| Category | Technology |
|----------|-----------|
| Runtime | Node.js >=20.15 |
| Language | TypeScript 5.8.2 |
| Web Framework | Express 4.21.1 |
| ORM | TypeORM (custom fork) |
| Queue | Bull 4.12.1 |
| Cache | ioredis 5.3.2, cache-manager 5.2.3 |
| WebSocket | ws 8.17.1 |
| Auth | jsonwebtoken, bcryptjs, ldapts, samlify |
| Email | nodemailer |
| Template | handlebars |
| Security | helmet, csrf, express-rate-limit |
| Metrics | prom-client |
| AI/LangChain | @langchain/core |
| HTTP Client | axios 1.8.2 |
| Date/Time | luxon 3.4.4 |

### Frontend Stack

| Category | Technology |
|----------|-----------|
| Framework | Vue 3.5.13 |
| Build | Vite 6.2.0 |
| State | Pinia 2.2.4 |
| Router | Vue Router 4.5.0 |
| UI | Element Plus 2.4.3 |
| Workflow Canvas | @vue-flow/core 1.42.1 |
| Code Editor | CodeMirror 6 |
| Charts | Chart.js, vue-chartjs |
| Testing | Vitest 3.0.7 |
| HTTP Client | axios |

### Development Tools

| Tool | Version | Purpose |
|------|---------|---------|
| pnpm | 10.2.1 | Package manager |
| Turbo | 2.3.3 | Build orchestration |
| Biome | 1.9.0 | Fast formatter/linter |
| Prettier | 3.3.3 | Code formatter (Vue, YAML, Markdown) |
| ESLint | Latest | Linter |
| TypeScript | 5.8.2 | Type checking |
| Jest | 29.6.2 | Backend testing |
| Vitest | 3.0.7 | Frontend testing |
| Cypress | 13.14.2 | E2E testing |
| Lefthook | 1.7.15 | Git hooks |

## Development Workflows

### Setup

```bash
# 1. Install dependencies
pnpm install

# 2. Build all packages
pnpm build

# 3. Start development mode (all packages with hot reload)
pnpm dev

# 4. Access the editor
# Open http://localhost:5678
```

### Development Modes

```bash
# Full development mode (backend + frontend + all packages)
pnpm dev

# Backend only (excludes frontend)
pnpm dev:be

# Frontend only (includes design system)
pnpm dev:fe

# AI/LangChain nodes development
pnpm dev:ai

# Start production build
pnpm start

# Start with tunnel for webhooks
pnpm start:tunnel
```

### Build Commands

```bash
# Build all packages
pnpm build

# Build backend only
pnpm build:backend

# Build frontend only
pnpm build:frontend

# Build nodes only
pnpm build:nodes

# Clean all build artifacts
pnpm clean

# Reset repository (clean + reinstall)
pnpm reset
```

### Code Quality

```bash
# Lint all packages
pnpm lint

# Lint and fix
pnpm lintfix

# Lint specific areas
pnpm lint:backend
pnpm lint:frontend
pnpm lint:nodes

# Format code
pnpm format

# Check formatting (CI)
pnpm format:check

# Type check
pnpm typecheck
```

## Testing

### Test Structure

- **Backend Tests**: Jest 29.6.2 (unit + integration)
- **Frontend Tests**: Vitest 3.0.7 (unit)
- **E2E Tests**: Cypress 13.14.2

### Running Tests

```bash
# All tests
pnpm test

# Backend tests only
pnpm test:backend

# Frontend tests only
pnpm test:frontend

# Node tests only
pnpm test:nodes

# E2E tests (interactive with dev mode)
pnpm dev:e2e

# E2E tests (headless)
pnpm test:e2e:all

# E2E tests (interactive with built code)
pnpm test:e2e:ui
```

### Test Locations

```
packages/cli/test/
├── integration/           # Integration tests
│   ├── commands/         # CLI command tests
│   ├── task-runners/     # Task runner tests
│   └── ...
└── unit/                 # Unit tests

packages/frontend/editor-ui/src/__tests__/  # Frontend unit tests

cypress/                  # E2E tests
├── e2e/                 # Test specs
├── pages/               # Page objects
└── fixtures/            # Test data
```

### Writing Tests

**Backend (Jest)**:
```typescript
// packages/cli/test/integration/example.test.ts
import { createTestUser } from './shared/db/users';
import * as testDb from './shared/testDb';

describe('Example', () => {
	beforeAll(async () => {
		await testDb.init();
	});

	afterAll(async () => {
		await testDb.terminate();
	});

	test('should do something', async () => {
		const user = await createTestUser();
		// Test code
	});
});
```

**Frontend (Vitest)**:
```typescript
// packages/frontend/editor-ui/src/__tests__/Example.spec.ts
import { describe, it, expect } from 'vitest';
import { render } from '@testing-library/vue';
import Component from '../Component.vue';

describe('Component', () => {
	it('renders correctly', () => {
		const { getByText } = render(Component);
		expect(getByText('Hello')).toBeInTheDocument();
	});
});
```

**Node Tests** (required for all nodes):
```typescript
// packages/nodes-base/nodes/Example/test/Example.node.test.ts
import { testWorkflows, getWorkflowFilenames } from '@test/nodes/Helpers';

describe('Example Node', () => {
	const workflows = getWorkflowFilenames(__dirname);
	testWorkflows(workflows);
});
```

## Code Style and Formatting

### Formatting Rules (Biome)

**Biome Configuration** (`biome.jsonc`):
- **Indent**: Tabs (width: 2)
- **Line Width**: 100 characters
- **Line Ending**: LF
- **Quotes**: Single quotes
- **Semicolons**: Always
- **Trailing Commas**: All
- **Arrow Parens**: Always

**Note**: Vue files are formatted with Prettier, not Biome.

### Prettier (Vue, YAML, Markdown, CSS, SCSS)

Used for:
- `*.vue` files
- `*.yml` files
- `*.md` files
- `*.css`, `*.scss` files

### ESLint

Each package has its own `.eslintrc.js` with package-specific rules.

### Git Hooks (Lefthook)

**Pre-commit hooks**:
- Biome check on `*.{js,ts,json}` (staged files)
- Prettier format on `*.{vue,yml,md,css,scss}` (staged files)

Located in `lefthook.yml`.

### TypeScript Rules

- **No `ts-ignore`**: Use `ts-expect-error` with explanation if absolutely necessary
- **Strict mode**: Enabled
- **Path mappings**: Use `@/` for local imports where configured
- **Decorators**: Enabled for dependency injection

## Git Conventions

### PR Title Convention

Follow the [Angular Commit Message Convention](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit):

```
<type>(<scope>): <summary>
```

**Type** (required):
- `feat` - New feature (appears in changelog)
- `fix` - Bug fix (appears in changelog)
- `perf` - Performance improvement (appears in changelog)
- `refactor` - Code refactoring
- `test` - Adding/updating tests
- `docs` - Documentation changes
- `build` - Build system changes
- `ci` - CI/CD changes
- `chore` - Routine tasks and maintenance

**Scope** (optional):
- `API` - Public API changes
- `benchmark` - Benchmark CLI changes
- `core` - Backend/core changes
- `editor` - Frontend editor changes
- `* Node` - Specific node (e.g., `Slack Node`, `HTTP Request Node`)

**Summary**:
- Use imperative, present tense: "change" not "changed"
- Capitalize first letter
- No period at the end
- No ticket IDs
- Suffix with `(no-changelog)` to exclude from changelog

**Examples**:
```
feat(editor): Add dark mode support
fix(HTTP Request Node): Handle timeout errors correctly
perf(core): Optimize workflow execution
docs: Update contribution guidelines (no-changelog)
```

### Breaking Changes

```
feat(API)!: Remove deprecated endpoints

BREAKING CHANGE: The /v1/workflows endpoint has been removed.
Use /v2/workflows instead.

Migration:
- Replace all calls to /v1/workflows with /v2/workflows
- Update authentication to use new token format
```

**Important**:
- Add `!` after scope for breaking changes
- Include `BREAKING CHANGE:` section in PR description
- Update `packages/cli/BREAKING-CHANGES.md`

### Community PR Guidelines

**Requirements**:
1. **Small PRs**: Focus on single feature/fix per PR
2. **Tests Required**: Must include unit tests and workflow tests for nodes
3. **No `ts-ignore`**: Follow TypeScript rules strictly
4. **No Duplicated Code**: Reuse existing components and utilities
5. **Spell Check**: Use spell checker (e.g., Code Spell Checker extension)
6. **Response Time**: Address review comments within 14 days

**Auto-close scenarios**:
- No tests after 14 days
- New nodes not requested by n8n team
- Typo-only PRs

## Common Commands

### Package Management

```bash
# Install dependencies
pnpm install

# Add dependency to specific package
pnpm add <package> --filter <workspace-package>

# Example: Add lodash to editor-ui
pnpm add lodash --filter n8n-editor-ui

# Add dev dependency to root
pnpm add -D <package> -w
```

### Database

```bash
# Run migrations
pnpm start -- db:migrate

# Revert migration
pnpm start -- db:revert

# Reset database
pnpm start -- db:reset
```

### Node Development

```bash
# Create new node
cd packages/nodes-base
pnpm run create-node

# Or use node-dev CLI
npx n8n-node-dev new
```

### Binary Execution

```bash
# Run n8n directly
./packages/cli/bin/n8n

# Start as webhook
./packages/cli/bin/n8n webhook

# Start as worker
./packages/cli/bin/n8n worker
```

## Important Patterns

### Dependency Injection

n8n uses a custom DI container (`@n8n/di`):

```typescript
import { Service } from '@n8n/di';

@Service()
export class MyService {
	constructor(
		private readonly otherService: OtherService,
	) {}
}
```

### Repository Pattern

```typescript
import { Service } from '@n8n/di';
import { DataSource, Repository } from '@n8n/typeorm';
import { User } from '../entities/user';

@Service()
export class UserRepository extends Repository<User> {
	constructor(dataSource: DataSource) {
		super(User, dataSource.manager);
	}

	async findByEmail(email: string) {
		return await this.findOne({ where: { email } });
	}
}
```

### Error Handling

```typescript
import { NodeOperationError, NodeApiError } from 'n8n-workflow';

// For user errors
throw new NodeOperationError(this.getNode(), 'Invalid input');

// For API errors
throw new NodeApiError(this.getNode(), error);
```

### Vue Composables

```typescript
// packages/frontend/editor-ui/src/composables/useExample.ts
import { ref } from 'vue';

export function useExample() {
	const value = ref('');

	function doSomething() {
		// Logic
	}

	return {
		value,
		doSomething,
	};
}
```

### Pinia Stores

```typescript
// packages/frontend/editor-ui/src/stores/example.store.ts
import { defineStore } from 'pinia';
import { ref } from 'vue';

export const useExampleStore = defineStore('example', () => {
	const items = ref([]);

	async function fetchItems() {
		// Fetch logic
	}

	return {
		items,
		fetchItems,
	};
});
```

## AI Assistant Guidelines

### Before Making Changes

1. **Understand Context**: Read existing code in the affected area
2. **Check Tests**: Look for existing tests to understand behavior
3. **Follow Patterns**: Match existing code style and patterns
4. **Check Dependencies**: Understand package relationships in monorepo

### When Writing Code

1. **Location Matters**:
   - Backend logic → `packages/cli/src/`
   - Workflow engine → `packages/core/src/` or `packages/workflow/src/`
   - Frontend → `packages/frontend/editor-ui/src/`
   - Nodes → `packages/nodes-base/nodes/`
   - Shared utilities → `packages/@n8n/utils/`

2. **Always Add Tests**:
   - Unit tests for business logic
   - Integration tests for API endpoints
   - Workflow tests for nodes (required)
   - E2E tests for critical user flows (if applicable)

3. **Type Safety**:
   - No `any` types unless absolutely necessary
   - No `ts-ignore` - use `ts-expect-error` with explanation
   - Define interfaces for data structures
   - Use Zod for runtime validation

4. **Security**:
   - Never log credentials or sensitive data
   - Sanitize user inputs
   - Use parameterized queries (TypeORM handles this)
   - Validate all external inputs
   - Follow OWASP guidelines

5. **Performance**:
   - Consider workflow execution performance
   - Avoid N+1 queries (use `relations` in TypeORM)
   - Use pagination for large datasets
   - Consider memory usage for large workflows

### When Modifying Nodes

1. **Backward Compatibility**: Don't break existing workflows
2. **Versioning**: Create new version if breaking changes needed
3. **Parameters**: Reuse existing parameters when possible
4. **Tests**: Always include workflow tests (required)
5. **Documentation**: Update node descriptions and examples

### Package Modifications

**When to modify each package**:
- `packages/cli/` - API endpoints, server logic, database
- `packages/core/` - Workflow execution, contact n8n team first
- `packages/workflow/` - Workflow interfaces, contact n8n team first
- `packages/frontend/editor-ui/` - UI changes, new components
- `packages/@n8n/design-system/` - Reusable UI components
- `packages/nodes-base/` - New nodes or node improvements

### Common Pitfalls to Avoid

1. **Don't** modify core workflow execution without approval
2. **Don't** create duplicate utilities (check `@n8n/utils` first)
3. **Don't** add dependencies to root without good reason
4. **Don't** commit without running tests locally
5. **Don't** create large PRs (split into smaller ones)
6. **Don't** skip type checking (`pnpm typecheck`)
7. **Don't** forget to update tests when changing behavior

### File Naming Conventions

- **TypeScript**: `kebab-case.ts`
- **Vue Components**: `PascalCase.vue`
- **Tests**: `*.test.ts` or `*.spec.ts`
- **Node files**: `NodeName.node.ts`
- **Credential files**: `CredentialName.credentials.ts`

### Import Organization

1. External packages (node_modules)
2. Blank line
3. Internal packages (@n8n/*)
4. Blank line
5. Local imports (relative paths)

```typescript
import { Service } from '@n8n/di';
import express from 'express';

import { WorkflowRepository } from '@/databases/repositories/workflow.repository';
import { Logger } from '@/logger';

import { validateWorkflow } from './utils';
```

### Key Files to Reference

| File | Purpose |
|------|---------|
| `CONTRIBUTING.md` | Development setup and guidelines |
| `packages/cli/BREAKING-CHANGES.md` | Breaking changes documentation |
| `.github/pull_request_title_conventions.md` | PR naming rules |
| `turbo.json` | Build configuration |
| `pnpm-workspace.yaml` | Workspace configuration |
| `biome.jsonc` | Formatting rules |

### Helpful Commands for AI Assistants

```bash
# Find all files matching pattern
find packages -name "*.node.ts"

# Search for code
grep -r "searchTerm" packages/

# Check which package a file belongs to
cat packages/*/package.json | grep -A1 "name"

# Run specific package script
pnpm --filter n8n-editor-ui dev

# Check build order
cat turbo.json | grep -A10 "pipeline"
```

### Questions to Ask Before Starting

1. Which package does this change belong to?
2. Is there existing code doing something similar?
3. What tests are needed?
4. Does this affect backward compatibility?
5. Are there security implications?
6. Does this require a migration?
7. Should this be mentioned in changelog?

---

## Additional Resources

- **Documentation**: https://docs.n8n.io
- **Community Forum**: https://community.n8n.io
- **Node Development**: https://docs.n8n.io/integrations/creating-nodes/
- **API Documentation**: https://docs.n8n.io/api/
- **LangChain Integration**: https://docs.n8n.io/langchain/

---

**Last Updated**: 2025-11-18
**n8n Version**: 1.83.0
**Maintainer**: n8n team

For questions or clarifications, refer to the community forum or the contributing guide.
