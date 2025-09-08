## `fire(event, payload, options?)`

Fires an event and executes all registered handlers.

```ts
flare.fire("login", { user: "Alice" }, { strategy: "serial", haltOnError: true });
````

* **event**: `K` – the event name
* **payload**: `E[K]` – event data
* **options**: `FlareFireOptions`

**Returns:** `Promise<string | void>`

* Returns a string if the event was cancelled or no handlers exist
* Returns `void` otherwise

---

## `catch(event, handler, options?)`

Registers a handler for an event.

```ts
const release = flare.catch("login", (payload) => console.log(payload.user), { once: true });
```

* **event**: `K` – event name
* **handler**: `FlareHandler<E[K]>`
* **options.once**: `boolean` – if true, handler runs only once

**Returns:** function to release/unregister the handler.

---

## `release(event, handler)`

Removes a specific handler.

```ts
flare.release("login", handler);
```

---

## `releaseAll()`

Removes **all handlers for all events**.

```ts
flare.releaseAll();
```

---

## `use(middleware)`

Registers a middleware.

```ts
flare.use(async ({ event, payload, stop, set }, next) => {
  await next();
});
```

---

## `in(interceptor)`

Registers an interceptor.

```ts
flare.in({
  id: "logger",
  before(event, payload) { console.log("Before", event); },
  after(event, payload) { console.log("After", event); }
});
```