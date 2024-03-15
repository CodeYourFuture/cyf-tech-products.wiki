> :construction: **Work in progress** :construction:

As explained in [ADR-0002], we are migrating our [Create React App] (CRA)-based client applications over to [Vite].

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

### Remove CRA

Finally, remove the old entrypoint with 
```bash
# npm
npm uninstall react-scripts

# yarn
yarn remove react-scripts
```
[adr-0002]: https://github.com/CodeYourFuture/cyf-tech-products/blob/main/docs/decisions/0002-migrate-from-cra-to-vite.md
[create react app]: https://create-react-app.dev/
[css pre-processors]: https://vitejs.dev/guide/features.html#css-pre-processors
[node-sass]: https://www.npmjs.com/package/node-sass
[sass]: https://www.npmjs.com/package/sass
[vite]: https://vitejs.dev/
[vitest]: https://vitest.dev/
