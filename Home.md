# Structure

## Folder Structure

## Code Structure

- For component is using atomic design.
  > This is make the project overengineering for the small project, but i do this for showing my tech, you can see refrence about atomic design on this website [visit](https://atomicdesign.bradfrost.com/chapter-2/)
- All style is css in js with separated file, will make component clean.
- for api transaction is using custom hook
- no local state, all state is on state management recoil.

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
