## Development Workflow

...

## Upstreaming Changes

...

## Updating Minor Versions

Here the repository is configured so that
- origin: https://github.com/msys2-contrib/cpython-mingw
- upstream: https://github.com/python/cpython
- fork: https://github.com/naveen521kk/cpython

1. Fetch the tag from the upstream and create a new branch from it and push.
```sh
git fetch upstream v<version-number>
git checkout -b wip-mingw-v<version-number> <version-number>
git checkout -b mingw-v<version-number> <version-number>
git push origin wip-mingw-v<version-number>
git push origin mingw-v<version-number>
```
2. Switch to wip branch and cherry-pick all the previous commits from old branch
```sh
git cherry-pick v<old-version-number>..mingw-v<old-version-number>
```