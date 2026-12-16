# Async/await in the editor

On Start, On Message and On Stop are executed inside asynchronous functions by the TypeScript node. Code in these sections can therefore use `await` without explicitly declaring an enclosing async function.

For example, in On Message:

```typescript
await new Promise<void>(resolve => setTimeout(resolve, 1000));
msg.payload = { status: "SUCCESS" };
return msg;
```

Monaco analyzes each section as a source file rather than the runtime's async function body. With NodeNext/CommonJS interpretation it may report TS1309 ("The current file is a CommonJS module and cannot use 'await' at the top level"), even though that usage is valid in the runtime wrapper.

The editor change adds TS1309 to the existing list of context-specific ignored diagnostics (including TS1375, TS1378 and TS1108). Syntax and semantic validation remain enabled. The filter is applied to shared Monaco TypeScript defaults, not only to one model; it does not change module execution or make arbitrary top-level await valid in CommonJS files. A future improvement could model the actual function wrapper instead of filtering diagnostics.

## Verification

With the cumulative test package on Node-RED 5.0.9, direct await executed successfully in On Start, On Message and On Stop. A deliberate type mismatch still produced a type error:

```typescript
const value: number = "incorrect"; // TS2322
msg.payload = value;
return msg;
```

Use the second example only as an editor diagnostic test; do not deploy it. The isolated branch and older versions have not been independently tested. Editor diagnostics are not equivalent to full runtime type checking.
