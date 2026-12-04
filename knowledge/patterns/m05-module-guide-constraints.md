# Pattern — M05 module guide constraints

Discovered during M05 VALIDATE. Reuse when a module restructures an app built in earlier modules.

## Inherited `.gitkeep` files break `rmdir`

An earlier module may create a placeholder such as `touch src/storage/.gitkeep`. A later module that
moves the only real file out and removes the directory must delete the placeholder too:

```bash
rm -f src/storage/.DS_Store src/storage/.gitkeep
rmdir src/storage
```

Check the upstream setup commands for hidden files before teaching an `rmdir`; `bash -n` will not
catch the runtime failure. M04 creates `.gitkeep` files in `src/storage`, `src/navigation`,
`src/screens`, `src/types` and `docs/evidence`; M05 removes `src/storage` entirely.

## ESLint flat config needs `globalIgnores`

An `ignores` key inside a config object that also sets `rules` is not a global ignore. Use
`globalIgnores` from `eslint/config`, placed before the Expo config:

```js
const { defineConfig, globalIgnores } = require('eslint/config');
const expoConfig = require('eslint-config-expo/flat');

module.exports = defineConfig([
  globalIgnores(['dist/*', '.expo/*', 'android/*', 'ios/*']),
  expoConfig,
  { rules: { 'no-console': ['warn', { allow: ['warn', 'error'] }] } },
]);
```

Otherwise `eslint .` can still traverse generated native output that the guide says is ignored.

## URLs inside single-quoted snippets

The VALIDATE URL extractor (``grep -oE 'https?://[^ )>"`]+'``) includes a trailing `'` when a URL sits
inside a single-quoted JavaScript string, which produces a false 404. Use double quotes in console
snippets, or strip a trailing quote in the checker before calling `curl`.
