Lucia is written in [TypeScript](https://www.typescriptlang.org) and should be run in a browser environment. We highly recommend you use [VSCode](https://code.visualstudio.com/) as your IDE when developing.

### Yarn Scripts

- `dev` - This script creates a `dev` directory and creates a development server using [Vite](https://vitejs.dev/) (`--fresh` flag regenerates dev files)
- `build` - This script builds the codebase into a `iife`, `cjs`, and `esm` format distribution bundles using [Rollup](https://rollupjs.org/)
- `lint` - This script uses [ESLint](https://eslint.org/) to lint the codebase
- `cleanup` - This script uses [Prettier](https://prettier.io/) to format the codebase
- `test` - This script runs unit tests (specified under `__test__` folders) using [Jest](https://jestjs.io/)
- `release` - This script runs the aforementioned scripts and publishes the project on NPM

_Note: other scripts are NPM lifecycle hooks and should not be run manually_

### Iterating

Running `yarn dev` generates a `dev` directory with `index.html`, `style.css`, `script.js` with default `water.css` styles and runs a development server at `localhost:3000`.

### Testing

Ensure that you write jest unit tests so that the end coverage is `>95%`. Use `/* istanbul ignore next */` when areas are unreasonable to test **and** have proven to work at a fundamental level.