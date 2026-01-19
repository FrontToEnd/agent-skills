# markRaw for Non-Reactive Data

**Category:** Reactivity Optimization  
**Impact:** MEDIUM-HIGH

Use `markRaw()` for data that should never be reactive.

## Problem

Third-party library instances and large static data shouldn't be made reactive.

## Solution

Use `markRaw()` to prevent Vue from making an object reactive.

## Examples

### Incorrect: third-party objects become reactive

```typescript
import { Map } from "mapbox-gl";

const state = reactive({
  // Mapbox instance becomes a proxy - can break!
  map: new Map(),
});
```

### Correct: mark as raw

```typescript
import { Map } from "mapbox-gl";
import { markRaw, reactive } from "vue";

const state = reactive({
  // Never made reactive
  map: markRaw(new Map()),
});
```

### Common Use Cases

```typescript
// Third-party class instances
const chart = markRaw(new Chart());

// Large immutable data
const geoJson = markRaw(hugeGeoJsonData);

// Web APIs
const worker = markRaw(new Worker("worker.js"));

// External libraries
const socket = markRaw(io());
```

### In Composables

```typescript
export function useMap(container: Ref<HTMLElement>) {
  const map = shallowRef(null);

  onMounted(() => {
    map.value = markRaw(
      new Map({
        container: container.value,
      })
    );
  });

  return { map };
}
```

## References

- [Vue markRaw](https://vuejs.org/api/reactivity-advanced.html#markraw)
