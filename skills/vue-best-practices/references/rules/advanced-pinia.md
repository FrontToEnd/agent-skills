# Pinia Store Optimization

**Category:** Advanced Patterns  
**Impact:** LOW

Optimize Pinia stores for performance.

## Problem

Large monolithic stores can cause unnecessary reactivity.

## Solution

Split stores by domain and use proper patterns.

## Examples

### Split Stores by Domain

```typescript
// stores/user.ts
export const useUserStore = defineStore("user", () => {
  const user = ref(null);
  const isLoggedIn = computed(() => !!user.value);

  async function login(credentials) {
    user.value = await api.login(credentials);
  }

  return { user, isLoggedIn, login };
});

// stores/cart.ts
export const useCartStore = defineStore("cart", () => {
  const items = ref([]);
  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price, 0)
  );

  function addItem(item) {
    items.value.push(item);
  }

  return { items, total, addItem };
});
```

### Use storeToRefs for Reactive Destructuring

```typescript
import { storeToRefs } from "pinia";

const store = useUserStore();

// Incorrect: loses reactivity
const { user, isLoggedIn } = store;

// Correct: maintains reactivity
const { user, isLoggedIn } = storeToRefs(store);

// Actions don't need storeToRefs
const { login, logout } = store;
```

### Getters for Derived State

```typescript
export const useCartStore = defineStore("cart", () => {
  const items = ref([]);

  // Cached, only recomputes when items change
  const itemCount = computed(() => items.value.length);
  const isEmpty = computed(() => items.value.length === 0);

  return { items, itemCount, isEmpty };
});
```

### SSR Safety

```typescript
// Nuxt - automatic
// For manual SSR, create fresh store per request
export function createApp() {
  const pinia = createPinia();
  const app = createSSRApp(App);
  app.use(pinia);
  return { app, pinia };
}
```

## References

- [Pinia Documentation](https://pinia.vuejs.org/)
- [Pinia SSR](https://pinia.vuejs.org/ssr/)
