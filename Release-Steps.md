First you must have gh-release installed globally: `npm i -g gh-release`

Then each time you want to release:

1. Update CHANGELOG
1. Update version in package.json
1. Commit the above changes
1. `scripts/release.sh` and answer the prompts
1. If successful, `npm publish`

Yay!
