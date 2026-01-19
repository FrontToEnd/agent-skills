# Composables for Reusable Logic

**Category:** Advanced Patterns  
**Impact:** LOW

Extract reusable stateful logic into composables.

## Problem

Duplicated logic across components is hard to maintain.

## Solution

Create composables (functions using Composition API) for reusable logic.

## Examples

### Basic Composable

```typescript
// composables/useMouse.ts
import { ref, onMounted, onUnmounted } from "vue";

export function useMouse() {
  const x = ref(0);
  const y = ref(0);

  function update(event: MouseEvent) {
    x.value = event.pageX;
    y.value = event.pageY;
  }

  onMounted(() => window.addEventListener("mousemove", update));
  onUnmounted(() => window.removeEventListener("mousemove", update));

  return { x, y };
}

// Usage
const { x, y } = useMouse();
```

### Accept Refs as Input

```typescript
import { toRef, watch, type MaybeRef } from "vue";

export function useFetch(url: MaybeRef<string>) {
  const data = ref(null);
  const error = ref(null);
  const loading = ref(false);

  const urlRef = toRef(url);

  watch(
    urlRef,
    async (newUrl) => {
      loading.value = true;
      try {
        data.value = await fetch(newUrl).then((r) => r.json());
      } catch (e) {
        error.value = e;
      } finally {
        loading.value = false;
      }
    },
    { immediate: true }
  );

  return { data, error, loading };
}

// Works with both ref and string
useFetch("/api/data");
useFetch(urlRef);
```

### Conventions

1. Name with `use` prefix
2. Return refs/reactive objects for reactivity
3. Handle lifecycle (setup/cleanup) internally
4. Accept refs as input for flexibility
5. Return an object (not array) for named destructuring

## References

- [Vue Composables](https://vuejs.org/guide/reusability/composables.html)
- [VueUse](https://vueuse.org/)
