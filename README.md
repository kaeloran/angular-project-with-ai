# AI Workshop

Angular 18+ Progressive Web Application built with standalone components architecture.

## 🚀 Tech Stack

- **Framework**: Angular 18+ (Standalone Components)
- **Language**: TypeScript (Strict Mode)
- **UI Library**: Angular Material
- **Testing**: Jest
- **Linting**: ESLint
- **Formatting**: Prettier
- **PWA**: Service Worker with Offline Support
- **Package Manager**: npm

## 📋 Prerequisites

- Node.js >= 18.x
- npm >= 9.x

Verify your installation:
```bash
node --version
npm --version
```

## 🛠️ Getting Started

### Installation

Clone the repository and install dependencies:
```bash
git clone <repository-url>
cd ai-workshop
npm install
```

### Development Server

Start the development server:
```bash
npm start
# or
ng serve
```

Navigate to `http://localhost:4200/`. The application will automatically reload when you change source files.

### Build

Build the project for production:
```bash
npm run build
# or
ng build
```

Build artifacts will be stored in the `dist/` directory.

### Testing

Run unit tests with Jest:
```bash
npm test
# or
ng test
```

Run tests in CI mode (single run):
```bash
npm test -- --ci
```

### Code Quality

**Linting:**
```bash
npm run lint
ng lint --fix  # Auto-fix issues
```

**Formatting:**
```bash
npm run format        # Format all files
npm run format:check  # Check formatting
```

## 📁 Project Structure

```
src/app/
├── components/     # UI components (page & reusable)
├── services/       # Business logic & API services
├── models/         # TypeScript interfaces & types
├── guards/         # Route guards
├── interceptors/   # HTTP interceptors
├── pipes/          # Custom pipes
├── directives/     # Custom directives
├── app.component.* # Root component
├── app.config.ts   # App configuration
└── app.routes.ts   # Routing configuration
```

## 🎨 Code Style

- **Components**: Always use standalone components (`standalone: true`)
- **Naming**: kebab-case for files, PascalCase for classes, camelCase for variables
- **TypeScript**: Strict mode enabled, avoid `any` type
- **Testing**: Every `.ts` file should have a `.spec.ts` test file
- **Selectors**: Use `app-` prefix for components

## 🔧 Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start development server |
| `npm run build` | Build for production |
| `npm test` | Run tests with Jest |
| `npm run lint` | Lint code with ESLint |
| `npm run format` | Format code with Prettier |

## 📱 PWA Features

- Offline support via Service Worker
- Installable on mobile and desktop
- App manifest for native-like experience
- Caching strategies for assets and API calls

To test PWA features:
```bash
npm run build
cd dist/ai-workshop
npx http-server -p 8080
```

## 🤝 Contributing

1. Run `npm run lint` - ensure zero errors
2. Run `npm run format` - format your code
3. Run `npm test` - ensure all tests pass
4. Build successfully before committing

## 📄 License

This project is licensed under the MIT License.

## 📚 Additional Resources

- [Angular Documentation](https://angular.io/docs)
- [Angular Material](https://material.angular.io/)
- [Jest Documentation](https://jestjs.io/)
- [PWA Guide](https://web.dev/progressive-web-apps/)
