As explained in [ADR-0002], we are migrating our [Create React App] (CRA)-based client applications over to [Vite] (and [Vitest] to replace CRA-managed [Jest]).

> ⚠️ If you have any problems migrating your app to Vite while following this guide, report them in [#cyf-tech-products][slack-tech-products].
### Prerequisites

Since [Vite 5](https://vitejs.dev/blog/announcing-vite5#node-js-support):

> Vite no longer supports Node.js 14 / 16 / 17 / 19, which reached its EOL. Node.js 18 / 20+ is now required.


Given [ADR-0001] we should be moving all Tech Products repos to Node ^20.9; ensure this is done _before_ starting the Vite migration.

### Dependencies

#### Uninstallation

Remove the old tooling with:
 
```bash
# npm
npm uninstall react-scripts

# yarn
yarn remove react-scripts
```

Review the dependency list - if you have anything referring to `jest` (except `@testing-library/jest-dom`, which is still compatible) it will need to be removed and/or updated.

#### Installation

```bash
# npm
npm install --save-dev vite @vitejs/plugin-react-swc

# yarn
yarn add --dev vite @vitejs/plugin-react-swc
```

Note that Vite goes in `devDependencies`, unlike `react-scripts` which encouraged putting everything in `dependencies`. Take this opportunity to review what's in each dependency group, and move (i.e. `npm uninstall`/`yarn remove` then re-`npm install`/`yarn add`) anything that's in the wrong place (e.g. linting- or testing-related dependencies should be `--save-dev`'d).

### Basic configuration

- Vite uses [ESM] by default, so set `"type": "module"` in your `package.json`.

- Create a new file `vite.config.js` and add the following:

    ```javascript
    import react from '@vitejs/plugin-react-swc'
    import { defineConfig } from 'vite'
    
    export default defineConfig({
      build: {
        outDir: 'build'
      },
      plugins: [react()]
    })
    ```

- Move `index.html` out of `public/` to the root of the package (i.e. as a sibling of `package.json` and `src/`) and add a new line `<script type="module" src="/src/main.jsx"></script>` in the body (just after `<div id="root"></div>`).

- Delete `src/serviceWorker.js` and remove any reference to it in `src/index.js`

- Rename `src/index.js` to `src/main.jsx` (note this file extension is now required, see [JSX](#jsx))

### Scripts

The [Vite CLI] supports many of the same commands as `react-scripts`, but with a few minor changes:

- **Build** (compile to static JS/HTML/CSS/etc.):

    ```diff
    -    "build": "react-scripts build",
    +    "build": "vite build",
    ```

    Some of our apps have various steps to remove source maps; Vite defaults to not generating source maps at all, this can be configured using the [`build.sourcemap`][vite sourcemap] property in `vite.config.js`.

- **Eject** (stop using CRA and emit Webpack/Babel/etc. code) has no equivalent, just remove it:

    ```diff
    -    "eject": "react-scripts eject",
    ```

- **Preview**/**serve** (statically serve the build outputs):

    ```diff
    -    "serve": "serve --single build",
    +    "serve": "vite preview",
    ```
    This defaults to port 4173, but we can set [`preview.port`][vite preview port] in `vite.config.js` as needed.
 
- **Start** (dev mode):

    ```diff
    -    "start": "react-scripts start",
    +    "start": "vite",
    ```

    This defaults to port 5173 rather than 3000, but we can set [`server.port`][vite server port] in `vite.config.js` to e.g. `parseInt(process.env.PORT ?? "3000", 10)` to restore the behaviour we're used to.

- **Test** (run low-level tests):

    ```diff
    -    "test": "react-scripts test",
    +    "test": "vitest",
    ```

### JSX

Unlike CRA, which would transpile [JSX] in any file with the extension `.js` _or_ `.jsx`, Vite **requires** any file containing JSX to be explicitly `.jsx`.

### Environment variables

Unlike CRA's convention of `process.env.REACT_APP_{whatever}`\*, Vite [injects relevant environment variables][vite env] based on the `VITE_` prefix into `import.meta.env`.
Different configuration for different environments can be handled with `.env.[mode]` files - **note** that anything secret should be placed in a `.env.local`/`.env.[mode].local` file.

### Tests

Vitest is _API compatible_ with Jest, which means it's largely a drop-in replacement.
Install the following test-specific dependencies:

```bash
# npm
npm install --save-dev vitest jsdom

# yarn
yarn add --dev vitest jsdom
```

Add the following section to the `vite.config.js` configuration file:
```diff
- import { defineConfig } from 'vite'
+ import { defineConfig } from 'vitest/config'
```
```javascript
  test: {
    environment: "jsdom",
    globals: true,
  },
```

If the `src/setupTests.js` file is in use, add that too:

```diff
    test: {
      environment: "jsdom",
      globals: true,
+     setupFiles: [
+       "./src/setupTests.js",
+     ],
    },
```

Most of the globals (e.g. `describe`, `expect`, `it`) have the same names, but any references to properties of the [Jest object](https://jestjs.io/docs/jest-object), e.g. `jest.fn()`, need to be replaced with the equivalent from [the `vi` helper][vi helper], e.g. `vi.fn()`.

Any [additional configuration][cra jest] under the `"jest"` property in `package.json` will also have to be reviewed and possibly migrated.

### SASS

Vite does support [CSS pre-processors], however several of our repos are using the now-deprecated [`node-sass`][node-sass].
Instead, to continue using `.sass`/`.scss` styles, we need to switch to [`sass`][sass]:

```bash
# npm
npm uninstall node-sass
npm install --save-dev sass

# yarn
yarn remove node-sass
yarn add --dev sass
```

No further configuration is needed, Vite picks this up automatically if you import any relevant style files (as CRA did).

### Linting

CRA bundled [an ESLint configuration][cra eslint], which was likely in use.
You may also have had other configs or plugins installed, and/or rules enabled - make note of these.
ESLint configuration will definitely be in the `eslintConfig` field in `package.json`, but you may also have `.eslintrc` files.

Instead of the CRA config we can use the configuration provided by the [Vite React template] by removing `eslintConfig` from `package.json` and creating a `.eslintrc.cjs` in the root of the package containing:

```javascript
module.exports = {
  root: true,
  env: { browser: true, es2020: true },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:react/jsx-runtime',
    'plugin:react-hooks/recommended',
  ],
  ignorePatterns: ['build', '.eslintrc.cjs'],
  parserOptions: { ecmaVersion: 'latest', sourceType: 'module' },
  settings: { react: { version: '18.2' } },
  plugins: ['react-refresh'],
  rules: {
    'react-refresh/only-export-components': [
      'warn',
      { allowConstantExport: true },
    ],
  },
}
```

This requires the following dependencies:

```bash
# npm
npm install --save-dev eslint@8 eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-react-refresh

# yarn
yarn add --dev eslint@^8.57.0 eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-react-refresh
```

Update your linting script in `package.json` to explicitly [include][eslint ext] both `.js` and `.jsx` files, for example:

```diff
-     "lint": "eslint src",
+     "lint": "eslint --ext js,jsx src",
```

Once all of the linting has been set up (including the optional steps below, if relevant), run `npm run lint`/`yarn lint` and fix any issues so we don't break the pipeline (you can apply some fixes automatically with `npm run lint -- --fix`/`yarn lint --fix`, others may require a bit more work).

#### Optional - additional CRA rules

To restore the best of what CRA included, you can then also add:

```bash
# npm
npm install --save-dev eslint-plugin-import eslint-plugin-jsx-a11y

# yarn
yarn add --dev eslint-plugin-import eslint-plugin-jsx-a11y
```

and add the following presets and rules:

```diff
    extends: [
      'eslint:recommended',
      'plugin:react/recommended',
      'plugin:react/jsx-runtime',
      'plugin:react-hooks/recommended',
+     'plugin:jsx-a11y/recommended',
    ],
```
```diff
-   plugins: ['react-refresh'],
+   plugins: ['import', 'react-refresh'],
    rules: {
+     'import/first': 'error',
+     'import/no-amd': 'error',
+     'import/no-anonymous-default-export': 'warn',
+     'import/no-webpack-loader-syntax': 'error',
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],
    },
```

#### Optional - additional CYF rules

CYF also has [its own ESLint configuration][cyf eslint] you could adopt at this point, by installing:

```bash
# npm
npm install --save-dev @codeyourfuture/eslint-config-standard

# yarn
yarn add --dev @codeyourfuture/eslint-config-standard
```

and switching out the first preset:

```diff
    extends: [
-     'eslint:recommended',
+     '@codeyourfuture/standard',
      'plugin:react/recommended',
      'plugin:react/jsx-runtime',
      'plugin:react-hooks/recommended',
      'plugin:jsx-a11y/recommended',
    ],
```

### Proxy

Migrate from CRA's [proxy setup][cra proxy] (`src/setupProxy.js`/`proxy` in `package.json`) to Vite's [proxy setup][vite proxy].
Uninstall `http-proxy-middleware` if present:

```bash
# npm
npm uninstall http-proxy-middleware

# yarn
yarn remove http-proxy-middleware
```

### Miscellaneous

- Remove `browserslist` from `package.json` (Vite manages its own supported browsers).
- Update any documentation (README, wiki, etc.) referring to CRA or Jest

### References

- [#33 Migrate client tooling to Vite/Vitest](https://github.com/CodeYourFuture/tech-products-demo/pull/33) in `CodeYourFuture/tech-products-demo`
- [JS TTD Vite](https://blog.jonrshar.pe/2023/Dec/17/js-tdd-vite.html) shows how to set up a simple Vite React app for testing
- [`ac5356e` "Migrate from CRA to Vite"](https://github.com/textbook/abv/commit/ac5356e5825268cd6d13b1254b98a7f31103afc2) in `textbook/abv` (**note**: also includes TypeScript)
- [`c036603` "Migrate client build and dev server to Vite"](https://github.com/textbook/impasse/commit/c0366031fb7a43f1b466be24150ae900235c3867) (in a full-stack app, from Babel and Webpack)


\* _this is achieved by literal text replacement, as `process.env` doesn't exist in the browser - see e.g. https://stackoverflow.com/a/76440819/3001761 for details_

[adr-0001]: https://github.com/CodeYourFuture/cyf-tech-products/blob/main/docs/decisions/0001-supported-node-versions.md
[adr-0002]: https://github.com/CodeYourFuture/cyf-tech-products/blob/main/docs/decisions/0002-migrate-from-cra-to-vite.md
[cra eslint]: https://github.com/facebook/create-react-app/tree/main/packages/eslint-config-react-app
[cra jest]: https://create-react-app.dev/docs/running-tests/#configuration
[cra proxy]: https://create-react-app.dev/docs/proxying-api-requests-in-development/
[create react app]: https://create-react-app.dev/
[css pre-processors]: https://vitejs.dev/guide/features.html#css-pre-processors
[cyf eslint]: https://www.npmjs.com/package/@codeyourfuture/eslint-config-standard
[eslint ext]: https://eslint.org/docs/latest/use/command-line-interface#--ext
[esm]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules
[jest]: https://jestjs.io/
[jest object]: https://jestjs.io/docs/jest-object
[jsx]: https://react.dev/learn/writing-markup-with-jsx
[node-sass]: https://www.npmjs.com/package/node-sass
[sass]: https://www.npmjs.com/package/sass
[slack-tech-products]: https://codeyourfuture.slack.com/archives/C04LXPM69B6
[vi helper]: https://vitest.dev/api/vi.html
[vite]: https://vitejs.dev/
[vite cli]: https://vitejs.dev/guide/cli.html
[vite env]: https://vitejs.dev/guide/env-and-mode.html
[vite preview port]: https://vitejs.dev/config/preview-options.html#preview-port
[vite proxy]: https://vitejs.dev/config/server-options.html#server-proxy
[vite react template]: https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react
[vite scaffolding]: https://vitejs.dev/guide/#scaffolding-your-first-vite-project
[vite server port]: https://vitejs.dev/config/server-options.html#server-port
[vite sourcemap]: https://vitejs.dev/config/build-options.html#build-sourcemap
[vitest]: https://vitest.dev/
