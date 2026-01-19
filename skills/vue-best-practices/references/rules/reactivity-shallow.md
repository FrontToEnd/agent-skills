# Shallow Reactivity for Large Immutable Data

**Category:** Reactivity Optimization  
**Impact:** MEDIUM-HIGH

Use `shallowRef()` for large data structures that are replaced wholesale.

## Problem

Deep reactivity on large arrays creates significant overhead.

## Solution

Use `shallowRef()` or `shallowReactive()` for large immutable data.

## Examples

### Incorrect: deep reactivity on large array

```typescript
const items = ref([
  /* 10,000 items */
]);

// Vue tracks every property of every item - expensive!
items.value.push(newItem); // Triggers (but may not work as expected)
items.value[0].name = "new"; // Also triggers (deep tracking)
```

### Correct: shallow reactivity

```typescript
const items = shallowRef([
  /* 10,000 items */
]);

// Only root-level .value changes trigger
items.value.push(newItem); // Does NOT trigger!
items.value = [...items.value, newItem]; // Triggers

// Nested changes don't trigger (intentionally)
items.value[0].name = "new"; // No trigger
items.value = [...items.value]; // Force trigger if needed
```

### shallowReactive Example

```typescript
const state = shallowReactive({
  nested: { count: 0 },
});

state.nested = { count: 1 }; // Triggers
state.nested.count = 2; // Does NOT trigger
```

### Use Cases

```typescript
// Large immutable data from API
const geoData = shallowRef(hugeGeoJsonData);

// Chart data that's replaced entirely
const chartData = shallowRef([]);

// External library instances
const mapInstance = shallowRef(null);
```

## References

- [Vue shallowRef](https://vuejs.org/api/reactivity-advanced.html#shallowref)
- [Vue Performance Guide](https://vuejs.org/guide/best-practices/performance.html#reduce-reactivity-overhead-for-large-immutable-structures)
