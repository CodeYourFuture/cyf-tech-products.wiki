> :construction: **Work in progress** :construction:

As explained in [ADR-0002], we are migrating our [Create React App] (CRA)-based client applications over to [Vite] (and [Vitest]).

### Install Vite and Vitest

```bash
# npm
npm install --save-dev vite vitest

# yarn
yarn add --dev vite vitest
```

### JSX

Unlike CRA, which would transpile [JSX] in any file with the extension `.js` _or_ `.jsx`, Vite **requires** any file containing JSX to be explicitly `.jsx`.

### Environment variables

Unlike CRA's convention of `process.env.REACT_APP_{whatever}`\*, Vite [injects relevant environment variables][vite env] based on the `VITE_` prefix into `import.meta.env`.
Different configuration for different environments can be handled with `.env.[mode]` files - **note** that anything secret should be placed in a `.env.local`/`.env.[mode].local` file.

### Tests

Vitest is _API compatible_ with Jest, 
Add the following to the `vitest.config.js` configuration file:

```javascript
	test: {
		environment: "jsdom",
		globals: true,
		setupFiles: [
			"@testing-library/jest-dom",
		],
	},
```

Most of the globals (e.g. `describe`, `expect`, `it`) have the same names, but any references to properties of the [Jest object](https://jestjs.io/docs/jest-object), e.g. `jest.fn()`, need to be replaced with the equivalent from [the `vi` helper][vi helper], e.g. `vi.fn()`.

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

### Remove CRA and Jest

Finally, remove the old tooling with:
 
```bash
# npm
npm uninstall react-scripts

# yarn
yarn remove react-scripts
```

### References

- https://blog.jonrshar.pe/2023/Dec/17/js-tdd-vite.html
- [#33 Migrate client tooling to Vite/Vitest](https://github.com/CodeYourFuture/tech-products-demo/pull/33) in `CodeYourFuture/tech-products-demo`


\* _this is achieved by literal text replacement, as `process.env` doesn't exist in the browser - see e.g. https://stackoverflow.com/a/76440819/3001761 for details_

[adr-0002]: https://github.com/CodeYourFuture/cyf-tech-products/blob/main/docs/decisions/0002-migrate-from-cra-to-vite.md
[create react app]: https://create-react-app.dev/
[css pre-processors]: https://vitejs.dev/guide/features.html#css-pre-processors
[jest]: https://jestjs.io/
[jest object]: https://jestjs.io/docs/jest-object
[jsx]: https://react.dev/learn/writing-markup-with-jsx
[node-sass]: https://www.npmjs.com/package/node-sass
[sass]: https://www.npmjs.com/package/sass
[vi helper]: https://vitest.dev/api/vi.html
[vite]: https://vitejs.dev/
[vite cli]: https://vitejs.dev/guide/cli.html
[vite env]: https://vitejs.dev/guide/env-and-mode.html
[vite preview port]: https://vitejs.dev/config/preview-options.html#preview-port
[vite server port]: https://vitejs.dev/config/server-options.html#server-port
[vite sourcemap]: https://vitejs.dev/config/build-options.html#build-sourcemap
[vitest]: https://vitest.dev/
