# Cross-Request State Pollution Prevention

**Category:** Server-Side Performance  
**Impact:** HIGH

In SSR, singleton state can leak between requests. Create new instances per request.

## Problem

Shared state modules are singletons that persist across server requests, potentially leaking data between users.

## Solution

Create fresh app and store instances for each request.

## Examples

### Incorrect: shared state across requests

```typescript
// store.ts - WRONG for SSR
import { reactive } from "vue";

export const globalState = reactive({
  user: null,
});

// This state is shared across ALL requests
```

### Correct: fresh state per request

```typescript
// app.ts
import { createSSRApp } from "vue";
import { createPinia } from "pinia";
import App from "./App.vue";

export function createApp() {
  const app = createSSRApp(App);
  const pinia = createPinia();
  app.use(pinia);
  return { app, pinia };
}

// server.ts
export default async function handler(req, res) {
  const { app, pinia } = createApp(); // Fresh per request
  // render...
}
```

### Nuxt (Automatic Handling)

Nuxt handles this automatically. Just use Pinia normally:

```typescript
// stores/user.ts
export const useUserStore = defineStore("user", () => {
  const user = ref(null);
  return { user };
});
```

### Provide/Inject Pattern

```typescript
// app.ts
export function createApp() {
  const app = createSSRApp(App);
  const store = createStore(); // Fresh instance
  app.provide("store", store);
  return { app, store };
}
```

## References

- [Vue SSR Cross-Request State](https://vuejs.org/guide/scaling-up/ssr.html#cross-request-state-pollution)
- [Pinia SSR Guide](https://pinia.vuejs.org/ssr/)
