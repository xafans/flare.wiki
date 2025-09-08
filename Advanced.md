# Advanced

- **haltOnError**: stops firing remaining handlers if a handler throws an error  
- **Middleware stop**: middleware can stop event propagation using `context.stop()`  
- **Async-safe**: all handlers are normalized via `Promise.resolve`  
- **Memory management**: `releaseAll()` clears handler sets to prevent memory leaks  

---

# Best Practices

- Use **`once: true`** for handlers that should run only once  
- Register **interceptors** for logging or analytics  
- Use **middlewares** to validate or transform payloads  
- Choose **fire strategy** wisely based on event frequency and handler workload
````
