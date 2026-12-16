# Monaco compatibility

The TypeScript node uses the Monaco editor supplied by Node-RED. Its editor integration must work with both the legacy `monaco.languages.typescript` namespace and the newer `monaco.typescript` namespace.

## Compatibility changes

- Resolve the TypeScript API from the newer namespace first, with the legacy namespace as a fallback. Use this resolution for configuration and extra-library removal.
- Fall back to the TypeScript enum values for ES2022 (`9`), NodeNext module kind (`199`) and NodeNext module resolution (`99`) when Monaco does not expose those enum members.
- Set `allowNonTsExtensions: true` so the TypeScript worker can handle the extensionless `inmemory://model/...` models initially created by Node-RED. The node still replaces those models with TypeScript models using unique `.ts` URIs.
- Reuse the built-in Function node's exported `functionExternalModules` and `functionTimeout` settings instead of registering duplicate settings. This does not add new runtime enforcement of module policies or timeouts.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| TypeScript API or compiler enum is undefined | Confirm the loaded editor is Monaco and that either TypeScript namespace exists. |
| Worker reports "Could not find source file" | Check the model URI and the `allowNonTsExtensions` setting. |
| Duplicate runtime setting registration | Check that the built-in Function node owns the shared settings. |
| Missing npm IntelliSense | A working Monaco integration does not guarantee that the package's declaration files or transitive types are available. |

With a TypeScript node open, a browser console check is:

```javascript
const tsDefaults = (monaco.typescript ?? monaco.languages?.typescript)
    ?.typescriptDefaults;
console.log(tsDefaults?.getCompilerOptions());
console.log(monaco.editor.getModels().map(m => ({
    uri: m.uri.toString(),
    language: m.getLanguageId()
})));
```

These are read-only checks. Do not modify the global compiler defaults when troubleshooting unless you intend to change the active editor session.

## Verification

Manually verified in a Home Assistant installation running Node-RED 5.0.9 using cumulative test packages: editor initialization, code editing and deployment, Node.js crypto IntelliSense, and absence of the previously reproduced configuration errors. Older Node-RED/Monaco versions and the isolated compatibility branch have not been independently regression-tested. No automated test suite is included in this change.
