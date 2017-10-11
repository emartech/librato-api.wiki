## Updating the version of the package
- `npm version major` (**1**.2.3)
- `npm version minor` (1.**2**.3)
- `npm version patch` (1.2.**3**)

## Publishing
**ONLY FILES FROM `.npmignore` ARE EXCLUDED FROM THE PACKAGE WHEN PUBLISHING**

- Use Node.js and npm versions from `package.json`
- `rm -rf node_modules`
- **Remove any unnecessary files (unless already covered by `.npmignore`)**
- `npm install`
- `npm pack` _(creates a tarball)_
- Unzip and check the contents of the tarball

- `npm login`
- `npm publish`