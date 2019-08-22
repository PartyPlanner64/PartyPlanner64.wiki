For my own reference, here's the steps needed to release a new version of PP64.

1. Bump the version listed in the `package.json`.
2. Commit `package.json` change.
3. `git tag vX.X.X` for a local tag.
4. `npm run build`
6. Create draft Github release.
7. `npm run electron-publish`
8. `git tag -d vX.X.X`
9. `git push`
10. `npm run deploy`
11. Finish up release notes on Github and click publish
12. `git fetch --tags`