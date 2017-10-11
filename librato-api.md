## Updating the dependencies
- **Use Node.js and npm versions from `package.json`**
- If updating Node.js or npm, search for all occurrences of the version and update it:
  - e.g. use `ag -Q 6.11.4`
  - e.g. need to update `.node-version`, `.nvmrc`, and `.npm-version`

## Updating the version of the package
- `npm version major` (**1**.2.3)
- `npm version minor` (1.**2**.3)
- `npm version patch` (1.2.**3**)

## Testing the package before publishing
- Use Node.js and npm versions from `package.json`
- `rm -rf node_modules`
- `npm install`
- `npm pack` _(creates a tarball, e.g. `librato-api-x.x.x.tgz`)_
- Go to a project where you want to install `librato-api`
- `npm install --save PATH_TO_TARBALL`
- Check if install is successful 

## Publishing
**ONLY FILES FROM `.npmignore` ARE EXCLUDED FROM THE PACKAGE WHEN PUBLISHING**

- Use Node.js and npm versions from `package.json`
- `rm -rf node_modules`
- `npm install`
- `npm pack` _(creates a tarball)_
- Unzip and check the contents of the tarball
- **Remove tarball and any unnecessary files (unless already covered by `.npmignore`)**
- `npm login`
- `npm publish`