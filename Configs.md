# Configs

## Vite Config

- added `vanillaExtractPlugin()` plugin vite for using vanilla-extract
- added `base: "/GitHub-repositories-explorer/"` for github pages or subdirectory server, delete it or change to your repo name after for or subdirectory server
- add config for alias import
```typescript
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
```
- config test for vitetest
> - setup for global vitest, can use describe, it , etc without importing vitest
> - set test environtement to jsdom, required for test element and for react-testing-library
> - enable css procesinng
> - set coverage check to instanbul
```typescript
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: "./src/test/setup.ts",
    // you might want to disable it, if you don't have tests that rely on CSS
    // since parsing CSS is slow
    css: true,
    coverage: {
      provider: "istanbul", // or 'v8'
    },
  },
```
***


## Typescript Config
- add config for alias import
```json
"compilerOptions": {
   "baseUrl": "./src",
   "paths": {
     "@/*": [
       "./*"
     ]
   }
 }

```
- add type declaration global for vitest
```json
    "types": [
      "vitest/globals"
    ]
```

## env

```data
GITHUB_AUTH_URL=YOUR-TOKEN
GITHUB_OAUTH_TOKEN=YOUR-GITHUB-OAUTH-TOKEN
```