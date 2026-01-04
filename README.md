# Vue 2.7 + TypeScript Template

A minimal Vue 2.7 project template with TypeScript support using Webpack.

## Features

- ✅ Vue 2.7
- ✅ TypeScript
- ✅ Webpack 5
- ✅ Hot Module Replacement (HMR)
- ✅ Basic TypeScript configuration

## Project Setup

### Install dependencies
```bash
npm install
```

### Development server
```bash
npm run dev
```

The application will be available at `http://localhost:8080`

### Build for production
```bash
npm run build
```

## Project Structure

```
.
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── components/
│   │   └── HelloWorld.vue  # Example component
│   ├── App.vue             # Root component
│   └── main.ts             # Application entry point
├── package.json
├── tsconfig.json           # TypeScript configuration
├── vue-shim.d.ts           # Vue TypeScript declarations
└── webpack.config.js       # Webpack configuration
```

## TypeScript Configuration

The project includes a basic TypeScript configuration with:
- Strict mode enabled
- ES2015 target
- ESNext modules
- Path alias support (`@/` points to `src/`)

## Notes

- This template uses Vue 2.7, which includes built-in Composition API support
- Webpack is configured with hot module replacement for development
- TypeScript strict mode is enabled for better type safety

