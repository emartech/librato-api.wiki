## General steps
1. **Use Node.js and npm versions from `package.json`** 
2. Develop
3. Test package without publishing
4. Pull Request merged
5. Update the version of the package and create a Git tag
6. Publish to npm repository

## Updating the dependencies
- **Use Node.js and npm versions from `package.json`**
- If updating Node.js or npm, search for all occurrences of the version and update it:
  - e.g. use `ag -Q 6.11.4`
  - e.g. need to update `.node-version`, `.nvmrc`, and `.npm-version`

## Updating the version of the package
- Bump the version
  - `npm version major` (**1**.2.3)
  - `npm version minor` (1.**2**.3)
  - `npm version patch` (1.2.**3**)
- `git push`

## Testing the package without publishing
- Use Node.js and npm versions from `package.json`
- `rm -rf node_modules`
- `npm install`
- `npm pack` _(creates a tarball, e.g. `librato-api-x.x.x.tgz`)_
- Go to a project where you want to install `librato-api`
- `npm install --save PATH_TO_TARBALL`
- Check if install is successful 

## Publishing to npm repostiory
**ONLY FILES FROM `.npmignore` ARE EXCLUDED FROM THE PACKAGE WHEN PUBLISHING**

1. Prepare:
- Use Node.js and npm versions from `package.json`
- `rm -rf node_modules`
- **Remove any unnecessary files (unless already covered by `.npmignore`)**
- `npm install`

2. Check the tarball:
- `npm pack` _(creates a tarball)_
- Check the contents of the tarball
- **Remove the tarball**

3. Publish:
- `npm login`
- `npm publish`