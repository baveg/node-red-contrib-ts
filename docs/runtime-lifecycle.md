# Runtime lifecycle

The runtime wraps each user-code section in an asynchronous function. Use On Start for initialization, On Message for handling incoming messages, and On Stop for cleanup.

## Lifecycle after the asynchronous close fix

- Runtime state and tracked timer collections are initialized before precompilation.
- Incoming messages await compilation readiness before executing their On Message handler.
- When closing a node, the runtime waits for the current compilation's readiness and then awaits On Stop. It signals completion through Node-RED's close callback.
- Tracked timeouts and intervals are cleared and compilation state is released even when On Stop throws. Errors thrown as strings and Error objects retain meaningful log messages.

### Example

On Start:

```typescript
node.warn("START BEGIN");
return (async () => {
    await new Promise<void>(resolve => setTimeout(resolve, 2000));
    context.set("ready", true);
    node.warn("START END");
})();
```

On Message:

```typescript
msg.payload = { ready: context.get("ready") };
return msg;
```

On Stop:

```typescript
node.warn("STOP BEGIN");
return (async () => {
    await new Promise<void>(resolve => setTimeout(resolve, 1000));
    context.set("ready", false);
    node.warn("STOP END");
})();
```

The async IIFE in this example also avoids older Monaco top-level-await diagnostics; a separate editor change addresses TS1309. Redeploy a modified node after initialization and check that its STOP END precedes the replacement's START BEGIN.

## Timer ownership and limitations

Use the injected `setTimeout`, `setInterval`, `clearTimeout` and `clearInterval` functions for node-owned timers. Cleanup applies to their tracked handles, not arbitrary resources created by external packages. Close sockets, subscriptions and other external resources explicitly in On Stop. Keep initialization and cleanup bounded: Node-RED can impose a shutdown deadline, and forced process termination is not graceful. This change does not guarantee delivery order for concurrent inputs, cancel in-flight asynchronous handlers, or provide transactional rollback on initialization errors.

Persistent context requires an appropriate Node-RED context store; it is not provided by this package.

## Manual regression checks

The cumulative package was exercised on Node-RED 5.0.9 in Home Assistant:

| Scenario | Result |
| --- | --- |
| Synchronous lifecycle | Pass |
| Asynchronous On Stop before replacement starts | Pass |
| Incoming messages during asynchronous On Start | Pass (five messages observed after initialization) |
| Deploy during On Start | Pass |
| String exception in On Stop | Pass |
| Error exception in On Stop | Pass |
| Interval cleanup after failing On Stop | Pass |
| Timeout cleanup after failing On Stop | Pass |
| Graceful application restart with persistent context | Pass |

These are manual observations, not an automated suite or a guarantee of all shutdown paths. The isolated PR branch and older Node-RED versions have not been independently tested.
