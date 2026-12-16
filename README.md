# Node-RED TypeScript Node

A TypeScript execution node for Node-RED with a Monaco editor, editor diagnostics, and multi-tab configuration.

## Installation

Install via the Node-RED palette manager by searching for `node-red-contrib-ts`.

Or run the following in your Node-RED user directory:

```bash
npm install node-red-contrib-ts
```

Restart Node-RED if required by your installation. Add a TypeScript node from the function category and connect an Inject node to its input and a Debug node to its output.

The package declares Node.js >=18.5 and Node-RED >=2.0.0 in its metadata. These are declared requirements, not a verified compatibility matrix. The editor integration is designed for Monaco; actual behavior also depends on the Monaco/TypeScript version bundled with Node-RED.

## TypeScript Node

Execute TypeScript code directly in your Node-RED flows with modern JavaScript features and a multi-tab editor interface similar to the standard Function node. Monaco supplies editor diagnostics and IntelliSense, while the runtime transpiles TypeScript to JavaScript.

### Features

- **Monaco Editor** - Same editor as VS Code with syntax highlighting and IntelliSense
- **TypeScript Support** - TypeScript syntax, editor diagnostics and runtime transpilation
- **Multi-Tab Interface** - Separate tabs for initialization, main function, and cleanup code
- **Custom Type Declarations** - Define your own TypeScript interfaces and types
- **External Module Support** - Load npm modules through Node-RED and use available type declarations in the editor
- **Async/Await Ready** - Your code runs in an async function context
- **Multiple Outputs** - Route messages to different outputs
- **Two Execution Modes** - Function constructor mode or Node.js VM context mode

![TypeScript Node](screenshots/node.png)

![Monaco Editor with IntelliSense](screenshots/intelliSense.png)

### Performance Benchmark

Reported benchmark results for 500,000 executions (from the original project benchmark; actual results depend on the environment and workload):
- **Node-RED function node**: 11,886ms
- **TypeScript node (Function mode)**: 6,177ms - **1.9x faster**
- **TypeScript node (VM mode)**: 10,222ms - **1.2x faster**

![Performance Benchmark](screenshots/benchmark.png)

### Available Context

The runtime supplies these values to user code:

| Name | Purpose |
| --- | --- |
| `msg` | Incoming message in On Message. Do not rely on an incoming message in On Start or On Stop. |
| `node` | Wrapper for node metadata, logging, status, sending messages and completion. |
| `context` | Node-local context storage. |
| `flow` | Flow context storage. |
| `global` | Global Node-RED context storage (not the JavaScript global object). |
| `env` | Access to Node-RED settings/environment values via `env.get("VAR_NAME")`. |
| `RED` | The runtime Node-RED API object. |
| `require` | Node.js module loading. Prefer configured modules when possible. |
| `setTimeout`, `clearTimeout`, `setInterval`, `clearInterval` | Node-owned timer wrappers with handle tracking. |

Node-RED controls context storage and persistence. To preserve values across restarts, configure an appropriate persistent context store. Context data is not automatically typed or validated.

`node.send(...)` routes messages and `node.done(error?)` signals completion in On Message. The runtime also completes a message automatically after the async handler resolves; prefer returning a message or awaiting asynchronous work rather than scheduling untracked work after returning. Use `node.warn`, `node.error` or `node.status` for observability.

Node.js modules such as `fs/promises`, `path`, `os` and `crypto` can be added under Setup → Modules. They are not all injected automatically. Available globals can differ between Function and VM mode; in particular, VM mode explicitly supplies console, Buffer, URL, URLSearchParams and fetch.

### Usage

**Basic message handling:**

In On Message, enter:

```typescript
const value = Number(msg.payload);
msg.payload = { value, doubled: value * 2 };
return msg;
```

Returning a message sends it to the first output. For two configured outputs, return `[firstMessage, secondMessage]`; use `null` for an unused output. An array within an output slot can send several messages through that output. Return `null` to suppress the output.

**API call with custom types:**
```typescript
// Type Declarations tab
interface ApiResponse {
    data: {
        id: number;
        name: string;
        status: 'active' | 'inactive';
    }[];
    meta: {
        total: number;
        page: number;
    };
}

interface NodeMessage {
    payload?: {
        userId: number;
        filter?: string;
    };
}
```

```typescript
// On Message tab
try {
    const apiKey = env.get('API_KEY');
    const request = msg.payload as NodeMessage["payload"];
    if (!request || typeof request.userId !== "number") {
        node.warn("Expected payload.userId to be a number");
        return null;
    }
    const { userId, filter } = request;
    
    const response = await fetch(`https://api.example.com/users/${userId}/data`, {
        headers: { 'Authorization': `Bearer ${apiKey}` }
    });
    
    if (!response.ok) {
        throw new Error(`API error: ${response.status}`);
    }
    
    // This annotation describes the expected response; it does not validate JSON.
    const apiData: ApiResponse = await response.json();
    msg.payload = apiData.data.filter(item => 
        filter ? item.name.includes(filter) : true
    );
    
    return msg;
} catch (error) {
    node.error(error.message);
    return null;
}
```

### Configuration

The TypeScript node has a Function-node-like interface, but its implementation and guarantees are not identical to the built-in Function node.

#### Editor Tabs

- **On Start** - Code executed once when the node starts (initialization)
- **On Message** - Main function code executed for each incoming message  
- **On Stop** - Code invoked when the node is stopped or redeployed (cleanup). On versions whose close listener does not use Node-RED's async completion callback (including the original 1.2.7 implementation), asynchronous cleanup is not guaranteed to finish before a replacement node starts. If your version includes a callback-based asynchronous close implementation, consult its runtime lifecycle documentation.

#### Setup Tab

- **Type Declarations** - Supply editor-only interfaces, types and ambient declarations. Reset clears the declaration text. These declarations do not create runtime values.
- **External Modules** - Configure a module name and an import-as variable. The editor attempts to expose types for these variables.
- **Outputs** - Number of outputs.
- **Timeout** - In this implementation, the configured value is forwarded to the VM timeout option without a seconds-to-milliseconds conversion. The UI uses a seconds label, while Node.js VM timeout expects milliseconds. Function mode does not enforce this timeout, and the VM timeout is not a deadline for asynchronous work.
- **Execution Mode** - Choose Function constructor mode or VM context mode. Neither is a security sandbox for untrusted code: the runtime exposes privileged APIs such as `require` and Node-RED APIs.

The Modules and Type Declarations controls are shown when the editor's external module configuration is enabled.

![Setup Configuration](screenshots/props2.png)

#### External modules

1. Open Setup → Modules and add a module.
2. Select a built-in module or enter an npm package name in the custom module option.
3. Choose a valid, unique import-as identifier, for example `crypto`.
4. Deploy the node. Ensure the module is available to Node-RED and permitted by the installation's external module configuration.

For example, configure module `crypto` as `crypto`, then use:

```typescript
msg.payload = crypto.createHash("sha256")
    .update(String(msg.payload))
    .digest("hex");
return msg;
```

The **Add Defaults** button adds the editor's preset list of modules; it is not necessary to add every preset. The runtime loads configured modules through `RED.import` and uses the module's default export when present, otherwise the loaded module object.

Editor type resolution is separate from loading the module at runtime. The editor generates an ambient declaration such as `declare const crypto: typeof import("crypto");` and uses the extra libraries available to Monaco. It does not guarantee discovery of every npm declaration file or its transitive dependencies. A package can therefore run successfully even when its editor IntelliSense is incomplete. Check Node-RED logs for runtime import errors and Monaco diagnostics for type resolution errors.

#### Type declarations

The declarations editor supplies ambient TypeScript definitions to Monaco. An interface named `NodeMessage` does not automatically replace the type of the injected `msg` variable. Use explicit annotations or assertions in the code where needed.

For example, add this interface in Type Declarations:

```typescript
interface Product {
    name: string;
    quantity: number;
}
```

Then use it in On Message:

```typescript
const product: Product = { name: "Coffee", quantity: 3 };
msg.payload = product;
return msg;
```

The declaration text is not compiled into the runtime script. Type assertions and interfaces do not validate incoming JSON or context values. Add explicit runtime validation when accepting external data.

### Editor Features

- **IntelliSense** - Auto-completion where type definitions are available
- **TypeScript Validation** - Real-time error checking with Node-RED context awareness
- **Context-specific Error Filtering** - Suppresses selected diagnostics for node bodies, including some await/return diagnostics
- **Syntax Highlighting** - Full TypeScript syntax support
- **Template Code** - Helpful starter template for new nodes

![TypeScript Validation](screenshots/typescript-validation.png)

### Editor diagnostics versus runtime execution

The editor and runtime have different responsibilities:

| Component | Responsibility |
| --- | --- |
| Monaco | Syntax highlighting, suggestions and TypeScript diagnostics using its available declarations. |
| Runtime | Wraps On Start, On Message and On Stop in async functions, transpiles them with `ts.transpileModule` and executes the emitted JavaScript. |

The editor uses permissive TypeScript defaults (including `strict: false`). Several context-specific diagnostic codes are ignored because the source shown in Monaco is not identical to the runtime wrapper. Some Node-RED values are typed as `any`; not every invalid operation can be detected.

The runtime does not perform a full semantic TypeScript program check. Do not treat successful transpilation or deployment as proof that the code is type-safe. Always validate untrusted input at runtime.

### Troubleshooting

| Symptom | Suggested check |
| --- | --- |
| TypeScript editor does not initialize | Confirm Monaco is enabled and inspect the browser console for API or worker errors. |
| Package executes but IntelliSense is missing | Check whether Monaco has the relevant declaration files, not only whether the package is installed. |
| Error loading a configured module | Check the module name, import alias, Node-RED module configuration and runtime logs. |
| Unexpected null or undefined at runtime | Check input/context values and add runtime guards. |
| On Stop finishes after a redeploy | Keep cleanup bounded and check whether your installed version includes callback-based asynchronous close support. |
| Timeout does not stop async work | The VM timeout is not an asynchronous cancellation mechanism. |

For local development, use a separate Node-RED installation or back up your flows before replacing the module. From a repository checkout:

```bash
npm ci
npm run lint
npm run build
npm pack
```

The lint script checks the extension's own TypeScript source. It is not a test suite for user flows.

## License

This project is licensed under the Apache-2.0 License - see the [LICENSE](LICENSE) file for details.

You are free to use this software in commercial environments, modify it, and distribute it without requiring to share your modifications.

## Acknowledgments

Special thanks to [@sheng-ri](https://github.com/sheng-ri) for the [fork](https://github.com/sheng-ri/node-red-contrib-ts) that contributed important fixes and improvements including:
- No declare-error check on close.
- Fixed duplicate type definition issue.
