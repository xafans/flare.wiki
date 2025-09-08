## Multiple Handlers

```ts
flare.catch("login", (payload) => console.log("Handler 1", payload.user));
flare.catch("login", (payload) => console.log("Handler 2", payload.user));
flare.fire("login", { user: "Bob" });
````

## Middleware to Modify Payload

```ts
flare.use(({ payload, set }, next) => {
  set({ ...payload, user: payload.user.toUpperCase() });
  return next();
});
flare.fire("login", { user: "bob" }); // handler receives "BOB"
```

## Interceptors to Cancel Event

```ts
flare.in({
  before(event, payload) {
    if (!payload.user) return false; // cancel if user is missing
  }
});
```

## Serial vs Parallel Execution

```ts
flare.fire("login", { user: "Alice" }, { strategy: "serial" });
flare.fire("login", { user: "Alice" }, { strategy: "parallel" });
```

## Timeout Handling

```ts
flare.fire("login", { user: "Alice" }, { timeout: 1000 });
```