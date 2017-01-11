First you must have gh-release installed globally: `npm i -g gh-release`

Then each time you want to release:

## GitHub/Bower

1. Update CHANGELOG
1. Update version in package.json
1. Commit the above changes
1. `scripts/release.sh` and answer the prompts

## npm

Once the above is successful and you are back on the main branch, run:
1. `npm run build`
1. `npm publish`

Yay!
