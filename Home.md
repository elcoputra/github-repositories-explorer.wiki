# Configs

## Vite Config

- added `vanillaExtractPlugin()` plugin vite for using vanilla-extract
- added `base: "/GitHub-repositories-explorer/"` for github pages or subdirectory server, delete it or change to your repo name after for or subdirectory server

## env

```data
GITHUB_AUTH_URL=YOUR-TOKEN
GITHUB_OAUTH_TOKEN=YOUR-GITHUB-OAUTH-TOKEN
```

# Nice to know

- User must be login with oauth github, i dont want to expose my personal token to other, so you must use own auth token for requesting github api, this app dont have backend, so i will not save your personal token auth, and api transaction only to github.
- this app will not have future development, only use for submission task.
