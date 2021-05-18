Lucia is written in [TypeScript](https://www.typescriptlang.org) and should be run in a browser environment. We highly recommend you use [VSCode](https://code.visualstudio.com/) as your IDE when developing.

### Yarn Scripts

- `dev` - This script creates a `index.html` file at root and creates a development server using [Vite](https://vitejs.dev/)
- `build` - This script builds the codebase into a `iife`, `cjs`, and `esm` format distribution bundles using [Rollup](https://rollupjs.org/)
- `lint` - This script uses [ESLint](https://eslint.org/) to lint the codebase
- `lint:fix` - This script uses [ESLint](https://eslint.org/) to lint the codebase and attempts to fix any errors
- `cleanup` - This script uses [Prettier](https://prettier.io/) to format the codebase
- `test` - This script runs unit tests (specified under `__test__` folders) using [Jest](https://jestjs.io/)
- `release` - This script runs the aforementioned scripts and publishes the project on NPM

_Note: other scripts are NPM lifecycle hooks and should not be run manually_

### Iterating

Running `yarn dev` generates a `index.html` at root and runs a development server at `localhost:3000` with the following content:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <script type="module">
      import { init, component } from './src/index.ts';
      init();
    </script>
  </head>
  <body>
    <!-- Your code here -->
  </body>
</html>
```

### Testing

Ensure that you write jest unit tests so that the end coverage is `>95%`. Use `/* istanbul ignore next */` when areas are unreasonable to test **and** have proven to work at a fundamental level.