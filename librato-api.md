## Updating the version of the package
- `npm version major` # X.x.x
- `npm version minor` # x.X.x
- `npm version patch` # x.x.X

## Publishing
**ONLY FILES FROM `.npmignore` ARE EXCLUDED FROM THE PACKAGE WHEN PUBLISHING**

- Use Node.js and npm versions from `package.json`
- `rm -rf node_modules`
- **Remove any unnecessary files (unless already covered by `.npmignore`)**
- `npm install`
- `npm pack` # creates a tarball
- Unzip and check the contents

- npm login # if not already logged in
- npm publish