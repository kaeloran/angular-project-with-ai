# Project Description

This repository contains an Angular 18+ Progressive Web Application (PWA) built with standalone components architecture. The application uses TypeScript, Angular Material for UI components, Jest for testing, and follows a layer-based folder structure. This is a frontend-only project designed to be a modern, performant PWA.

## Tech Stack
- **Framework**: Angular 18+ (standalone components, no NgModules)
- **Language**: TypeScript with strict mode
- **UI Library**: Angular Material
- **Package Manager**: npm
- **Testing**: Jest (replacing Karma/Jasmine)
- **Linting**: ESLint
- **Formatting**: Prettier
- **PWA**: Service Worker with offline capabilities

# Project Structure

## Root Directory
```
/
├── src/app/              # Application source code
├── src/assets/           # Static assets (images, icons, fonts)
├── src/environments/     # Environment configuration files
├── angular.json          # Angular workspace configuration
├── package.json          # npm dependencies and scripts
├── tsconfig.json         # TypeScript configuration (strict mode enabled)
├── tsconfig.app.json     # App-specific TypeScript config
├── jest.config.js        # Jest testing configuration
├── .eslintrc.json        # ESLint rules
├── .prettierrc           # Prettier formatting rules
├── ngsw-config.json      # Service Worker configuration for PWA
└── .gitignore
```

## Application Structure (Layer-Based)
The `src/app/` directory follows a layer-based structure:
```
src/app/
├── components/           # All UI components (both page and reusable)
├── services/             # Business logic, API services, data management
├── models/               # TypeScript interfaces, types, and enums
├── guards/               # Route guards (use functional guards when possible)
├── interceptors/         # HTTP interceptors
├── pipes/                # Custom pipes
├── directives/           # Custom directives
├── app.component.ts      # Root component (standalone)
├── app.config.ts         # Application configuration (providers, routes)
└── app.routes.ts         # Routing configuration
```

## Key Configuration Files
- **angular.json**: Build, serve, test, and lint configurations
- **tsconfig.json**: Strict TypeScript settings, path aliases
- **jest.config.js**: Jest test runner and coverage configuration
- **.eslintrc.json**: Linting rules (must pass with zero errors)
- **ngsw-config.json**: PWA service worker caching strategies

# Build & Development Instructions

## Prerequisites
- **Node.js**: Version 18.x or higher required
- **npm**: Version 9.x or higher required
- Run `node --version` and `npm --version` to verify

## Bootstrap
**Always run after cloning or pulling changes**:
```bash
npm install
```
This installs all dependencies. If you encounter issues, try `npm ci` for a clean install.

## Development Server
```bash
ng serve
```
or
```bash
npm start
```
- Runs on `http://localhost:4200` by default
- Hot reload enabled for development
- Open browser to see changes automatically

## Build
**Development build**:
```bash
ng build --configuration development
```

**Production build** (optimized, minified):
```bash
ng build
```
or
```bash
npm run build
```
- Output directory: `dist/` (configured in angular.json)
- Production builds are optimized and include service worker

## Testing
**Run all tests**:
```bash
npm test
```
or
```bash
ng test
```
- Uses Jest (not Karma)
- Watch mode by default during development
- Each component and service must have a corresponding `.spec.ts` file
- Maintain test coverage for new code

**Run tests in CI mode** (single run, no watch):
```bash
npm test -- --ci
```

## Linting
**Check for lint errors**:
```bash
npm run lint
```
or
```bash
ng lint
```
- Uses ESLint
- **All code must pass linting with zero errors before committing**
- Fix auto-fixable issues with: `ng lint --fix`

## Formatting
**Check formatting**:
```bash
npm run format:check
```

**Auto-format code**:
```bash
npm run format
```
or
```bash
npx prettier --write .
```
- Uses Prettier
- Always format code before committing

## Running the PWA
After building for production, test PWA features:
```bash
npm install -g http-server
cd dist/[project-name]
http-server -p 8080
```
Access at `http://localhost:8080` to test service worker and offline capabilities.

# Code Style & Conventions

## Components
- **Always use standalone components**: Set `standalone: true` in `@Component` decorator
- **Import dependencies directly**: Import `CommonModule`, Angular Material modules, and other dependencies in the component's `imports` array (not in NgModule)
- **Naming**: Use kebab-case for file names (e.g., `user-profile.component.ts`)
- **Selectors**: Use `app-` prefix (e.g., `selector: 'app-user-profile'`)
- **Structure**: Each component should have its own folder with `.ts`, `.html`, `.scss`, and `.spec.ts` files

Example standalone component:
```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { MatButtonModule } from '@angular/material/button';

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [CommonModule, MatButtonModule],
  templateUrl: './example.component.html',
  styleUrls: ['./example.component.scss']
})
export class ExampleComponent { }
```

## Services
- **Naming**: Use `.service.ts` suffix
- **Dependency Injection**: Use `providedIn: 'root'` for singleton services
- **API calls**: Use Angular's `HttpClient` and return Observables
- **Error handling**: Implement proper error handling with RxJS operators

## Models
- **Interfaces**: Define TypeScript interfaces for all data structures
- **Naming**: Use PascalCase (e.g., `User`, `Product`)
- **Location**: Store in `src/app/models/` directory
- **Export**: Export from index file for clean imports

## TypeScript
- **Strict mode**: Enabled by default, never disable
- **Type everything**: Avoid `any` type, use explicit types or generics
- **Access modifiers**: Use `private`, `protected`, `public` appropriately
- **Naming conventions**: 
  - Classes/Interfaces: PascalCase
  - Variables/Functions: camelCase
  - Constants: UPPER_SNAKE_CASE
  - File names: kebab-case

## Routing
- **Use functional guards**: Prefer functional guards over class-based guards (Angular 15+ feature)
- **Lazy loading**: Use lazy loading for feature routes when appropriate
- **Route configuration**: Define routes in `app.routes.ts`

## Angular Material
- **Theming**: Use predefined Material themes or custom theme in `styles.scss`
- **Import modules**: Import specific Material modules (e.g., `MatButtonModule`) in components that use them
- **Accessibility**: Follow Material Design accessibility guidelines

## Testing with Jest
- **Test files**: Every `.ts` file should have a `.spec.ts` test file
- **Naming**: Use descriptive test names with `describe` and `it` blocks
- **Coverage**: Aim for high test coverage, especially for services and business logic
- **Mocking**: Use Jest mocking features for dependencies

## PWA
- **Service Worker**: Configured in `ngsw-config.json`
- **Manifest**: PWA manifest in `src/manifest.webmanifest`
- **Icons**: Provide all required PWA icon sizes in `src/assets/icons/`
- **Offline support**: Design components to handle offline scenarios gracefully

## File Organization
- Group related files together (component, template, styles, tests)
- Use index files (`index.ts`) for cleaner imports when appropriate
- Keep components small and focused (single responsibility)

# Validation & Best Practices

## Pre-Commit Checklist
1. Run `npm run lint` - ensure zero errors
2. Run `npm run format` - ensure code is properly formatted
3. Run `npm test` - ensure all tests pass
4. Build the project - ensure no build errors

## Continuous Integration
- All PRs must pass linting (ESLint with zero errors)
- All PRs must pass tests (Jest with no failing tests)
- Production build must succeed without errors
- Maintain or improve test coverage

## Common Issues & Solutions
- **Build errors after git pull**: Run `npm install` to update dependencies
- **Port 4200 in use**: Kill the process or use `ng serve --port 4201`
- **Service worker caching**: Use DevTools > Application > Clear storage during development
- **Test failures**: Ensure all dependencies are properly mocked in `.spec.ts` files

## Additional Guidelines
- Trust these instructions and refer to them before searching for build or project information
- When in doubt about project structure or conventions, consult this file first
- If information is incomplete or incorrect, perform additional searches as needed
- Always test PWA features in production build mode, not development mode

# Output
- At the end of the chat: It's done.