# CLAUDE.md - AI Assistant Guide for Rocket Redis

## Project Overview

Rocket Redis is a desktop GUI application for managing Redis databases, built with Electron and React. It provides an intuitive interface for connecting to Redis servers, browsing databases, and viewing key contents.

**Status**: Under active development

## Tech Stack

| Layer | Technology |
|-------|------------|
| Desktop Runtime | Electron 9.1.2 |
| Frontend Framework | React 16.13.1 |
| Language | TypeScript 3.9.7 (strict mode) |
| State Management | Recoil 0.0.10 (global) + React Context (local) |
| Styling | Styled Components 5.1.1 |
| Forms | Unform 2.1.3 + Yup 0.29.2 (validation) |
| Redis Client | ioredis 4.17.3 |
| Persistent Storage | electron-store 5.2.0 |
| Build Tool | Webpack 4.44.0 |
| Testing | Jest 26.1.0 + React Testing Library |
| Package Manager | Yarn |

## Directory Structure

```
rocketredis/
├── src/                          # React application source
│   ├── atoms/                    # Recoil atoms (global state)
│   │   └── connections.ts        # Connection, database, key state
│   ├── components/               # Reusable UI components
│   │   ├── Button/
│   │   ├── EmptyContent/
│   │   ├── Form/Input/
│   │   ├── Modal/
│   │   └── ToastContainer/
│   ├── context/                  # React Context providers
│   │   ├── index.tsx             # Combined context provider
│   │   └── toast.tsx             # Toast notification context
│   ├── hooks/                    # Custom React hooks
│   │   ├── useConfig.ts
│   │   └── useWindowSize.ts
│   ├── screen/                   # Main screen layouts
│   │   ├── ConnectionsList/      # Connection management UI
│   │   ├── Header/
│   │   ├── KeyContent/           # Key value viewer
│   │   ├── KeyList/              # Database keys list
│   │   └── SearchInput/
│   ├── services/                 # Business logic layer
│   │   ├── RedisConnection.ts    # ioredis wrapper
│   │   ├── connection/           # CRUD for connections
│   │   ├── database/             # Database operations
│   │   └── key/                  # Key content loading
│   ├── store/                    # Persistent storage (electron-store)
│   │   ├── config.ts
│   │   └── connections.ts
│   ├── styles/                   # Global styling
│   │   ├── GlobalStyle.ts
│   │   ├── styled.d.ts           # Theme type declarations
│   │   └── theme.ts              # Color/background tokens
│   ├── utils/
│   ├── App.tsx                   # Root React component
│   └── global.d.ts
├── electron/                     # Electron main process
│   └── main.ts                   # App initialization, window management
├── webpack/                      # Webpack configurations
│   ├── electron.webpack.js       # Main process bundling
│   └── react.webpack.js          # Renderer process bundling
├── locales/                      # i18n translations (English)
│   └── en/
├── build/                        # App icons for all platforms
└── .github/workflows/            # CI/CD pipelines
```

## Development Commands

```bash
# Development
yarn dev              # Run full dev mode (React + Electron)
yarn dev:react        # Dev server only (localhost:4000)
yarn dev:electron     # Build and launch Electron

# Building
yarn build            # Production build (both processes)
yarn build:react      # Bundle React to dist/renderer
yarn build:electron   # Bundle Electron to dist/main.js
yarn package          # Create distributable with electron-builder

# Quality
yarn lint             # Run ESLint on src/ and electron/
yarn test             # Run Jest tests
yarn tsc              # TypeScript type checking
```

## Code Conventions

### File Organization

Components follow this structure:
```
ComponentName/
├── index.tsx         # Component logic and exports
└── styles.ts         # Styled-components definitions
```

### Naming Conventions

- **PascalCase**: Components, interfaces, types
- **camelCase**: Functions, variables, hooks
- **Interfaces**: Prefix with `I` (e.g., `IConnection`, `IDatabase`)
- **Hooks**: Prefix with `use` (e.g., `useConfig`, `useWindowSize`)
- **Services**: Suffix with purpose (e.g., `CreateConnectionService`, `LoadKeyContent`)

### TypeScript

- Strict mode enabled
- Use interfaces for object shapes
- Export types alongside implementations
- Explicit return types on service functions

### React Patterns

```tsx
// Component structure
import React, { memo } from 'react'
import { Container } from './styles'

interface ComponentProps {
  prop: string
}

const Component: React.FC<ComponentProps> = ({ prop }) => {
  return <Container>{prop}</Container>
}

export default memo(Component)
```

### Import Order (enforced by ESLint)

1. React imports
2. External modules (alphabetized)
3. Internal modules (parent, sibling, index)

### Prettier Configuration

- No semicolons
- Single quotes
- No trailing commas
- Arrow function parentheses: avoid when possible
- Line endings: auto

## State Management

### Recoil Atoms (Global State)

Located in `src/atoms/connections.ts`:

| Atom | Type | Purpose |
|------|------|---------|
| `connectionsState` | `IConnection[]` | All saved Redis connections |
| `currentConnectionState` | `IConnection \| undefined` | Currently selected connection |
| `currentDatabaseState` | `IDatabase \| undefined` | Currently selected database |
| `currentKeyState` | `string \| undefined` | Currently selected key |

### React Context (Local State)

- `ToastContext`: Toast notification system in `src/context/toast.tsx`

### Persistent Storage

electron-store with JSON schema validation in `src/store/`:
- `connections.ts`: Saved Redis connection configurations
- `config.ts`: App configuration settings

## Services Layer

Services handle business logic and are located in `src/services/`:

| Service | Purpose |
|---------|---------|
| `RedisConnection.ts` | ioredis wrapper with connection lifecycle |
| `connection/CreateConnectionService.ts` | Create new connection |
| `connection/UpdateConnectionService.ts` | Update existing connection |
| `connection/DeleteConnectionService.ts` | Delete connection |
| `connection/TestConnectionService.ts` | Test connection validity |
| `connection/LoadConnectionDatabases.ts` | Load databases from Redis |
| `database/LoadKeysFromDatabase.ts` | Load keys from selected database |
| `key/LoadKeyContent.ts` | Load content for selected key |

## Styling

### Theme Structure

Defined in `src/styles/theme.ts`:

```typescript
defaultTheme = {
  colors: {
    white, grey, opaque, purple, purpleDark,
    green, orange, pink, cyan, red, yellow
  },
  backgrounds: {
    lightest, lighter, dark, darker, darkest
  }
}
```

### Styled Components

- Use theme values via `${props => props.theme.colors.pink}`
- Component-scoped styles in `styles.ts` files
- Global styles in `src/styles/GlobalStyle.ts`

## Testing

- Framework: Jest with ts-jest preset
- Library: @testing-library/react
- Run: `yarn test`
- Tests co-located with source or in `__tests__` directories

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `lint.yml` | Pull requests | ESLint validation |
| `test.yml` | Pull requests | Jest test suite |
| `tsc.yml` | Pull requests | TypeScript type check |
| `build.yml` | All pushes | Build for macOS, Linux, Windows |

## Commit Conventions

Uses Conventional Commits enforced by commitlint:

```
type(scope): description

feat: new feature
fix: bug fix
chore: maintenance
docs: documentation
style: formatting
refactor: code restructuring
test: adding tests
```

Commitizen is configured for interactive commit message creation.

## Key Interfaces

```typescript
// Connection to a Redis server
interface IConnection {
  name: string
  host: string
  port: number
  password: string
}

// Redis database info
interface IDatabase {
  name: string
  index: number
  keys: number
}
```

## Guidelines for AI Assistants

### When Making Changes

1. Follow the existing component structure (index.tsx + styles.ts)
2. Use Recoil for global state, Context for feature-specific state
3. Place business logic in services, not components
4. Use electron-store for data that should persist across sessions
5. Maintain strict TypeScript types

### Code Style Checklist

- [ ] No semicolons
- [ ] Single quotes for strings
- [ ] Interface names prefixed with `I`
- [ ] Components wrapped with `memo()` when appropriate
- [ ] Imports ordered: React, external, internal
- [ ] Styled components in separate `styles.ts` file

### Before Submitting

1. Run `yarn lint` - fix any ESLint errors
2. Run `yarn tsc` - ensure no TypeScript errors
3. Run `yarn test` - ensure tests pass
4. Use conventional commit format

### Common Patterns

**Creating a new component:**
```bash
src/components/NewComponent/
├── index.tsx
└── styles.ts
```

**Adding a new service:**
```typescript
// src/services/feature/NewService.ts
import { IConnection } from '../../atoms/connections'

export function newService(connection: IConnection): ReturnType {
  // Implementation
}
```

**Adding state:**
```typescript
// Add to src/atoms/connections.ts or create new atom file
export const newState = atom<Type>({
  key: 'uniqueKey',
  default: initialValue
})
```

## Resources

- **Design**: [Figma Design File](https://www.figma.com/file/YRor24p0TmTxcjl5L86jGb/Rocket-Redis)
- **Redis Client**: [ioredis Documentation](https://github.com/luin/ioredis)
- **State Management**: [Recoil Documentation](https://recoiljs.org/)
