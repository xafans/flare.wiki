# Types

## MaybePromise<T>
`T | Promise<T>` – allows a handler to return either a promise or a synchronous value.

## FlareHandler<P>
A function `(payload: P) => MaybePromise<void>` that handles an event.

## FlareFireStrategy
- `Parallel` – fire all handlers at the same time  
- `Serial` – fire handlers one by one

## FlareFireOptions
Optional configuration when firing an event:

- `timeout?: number` – maximum time to wait for a handler  
- `haltOnError?: boolean` – stop firing if a handler throws an error  
- `strategy?: FlareFireStrategy` – choose parallel or serial

## FlareInterceptor<E>
Hooks to run code before or after events:

- `before(event, payload)` – return `false` to cancel the event  
- `after(event, payload)` – runs after all handlers execute  

## FlareMiddleware<E>
A middleware function:

```ts
(context: {
  event: K;
  payload: E[K];
  stop: () => void;
  set: (newPayload: E[K]) => void;
}, next: () => Promise<void>) => void | Promise<void>;
````

* Can stop an event: `context.stop()`
* Can modify payload: `context.set(newPayload)`
* Calls `next()` to proceed to next middleware or handler