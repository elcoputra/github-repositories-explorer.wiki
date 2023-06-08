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

## env

```data
GITHUB_AUTH_URL=YOUR-TOKEN
GITHUB_OAUTH_TOKEN=YOUR-GITHUB-OAUTH-TOKEN
```