# Computed Stability (Vue 3.4+)

**Category:** Re-render Optimization  
**Impact:** MEDIUM

In Vue 3.4+, computed properties only trigger effects when their value actually changes.

## Problem

Before Vue 3.4, computed properties triggered effects on every dependency change, even if the result was the same.

## Solution

Vue 3.4+ automatically compares old and new values. For objects, manually return old value when equal.

## Examples

### Automatic Stability for Primitives

```typescript
const count = ref(0);

// Only triggers when result changes (true → false or vice versa)
const isEven = computed(() => count.value % 2 === 0);

watchEffect(() => console.log(isEven.value));

count.value = 2; // No log - still true
count.value = 4; // No log - still true
count.value = 5; // Logs - changed to false
```

### Manual Stability for Objects

```typescript
// New object each time - always "different"
const computedObj = computed(() => {
  return {
    isEven: count.value % 2 === 0,
  };
});

// Optimized: return old value when equal
const computedObj = computed((oldValue) => {
  const newValue = {
    isEven: count.value % 2 === 0,
  };
  if (oldValue && oldValue.isEven === newValue.isEven) {
    return oldValue; // Same reference, no trigger
  }
  return newValue;
});
```

### Important Note

Always perform the full computation before comparing:

```typescript
const computed = computed((oldValue) => {
  // ALWAYS compute first to track dependencies
  const newValue = expensiveComputation(dep.value);

  // Then compare
  if (oldValue && isEqual(oldValue, newValue)) {
    return oldValue;
  }
  return newValue;
});
```

## References

- [Vue 3.4 Computed Stability](https://blog.vuejs.org/posts/vue-3-4)
- [Vue Performance](https://vuejs.org/guide/best-practices/performance.html#computed-stability)
