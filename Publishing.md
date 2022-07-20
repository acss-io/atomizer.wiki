When publishing a new version of Atomizer, the website and other packages like `atomic-css-snippets` also need to be released together. Below are the steps to follow for a new release. This assumes all packages have been linted, built and tested.

### Atomizer

```bash
cd packages/atomizer
npm version <major|minor|patch>
npm publish .
```

### Website

From repository root, run:

```bash
git checkout -b website-update
npm run build
git commit -am 'chore: update site with latest atomizer version'
```

Create PR with changes, once merged, site will be updated.

### atomic-css-snippets

This VSCode extension needs the latest version of atomizer before publishing.

> Generate an access token on https://dev.azure.com/acss-io/_usersSettings/tokens first!

```bash
cd packages/atomic-css-snippets
npm update atomizer@latest

# update snippets.json
npm run build

# Bump package.json version
npm version patch

# commit changes, push to origin

# package the extension (use --yarn to work around a [bug](https://github.com/microsoft/vscode-vsce/issues/381))
vsce package --yarn

# publish the extension
vsce publish --yarn
```

Follow the [steps](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) from the VSCode docs to publish to the marketplace.