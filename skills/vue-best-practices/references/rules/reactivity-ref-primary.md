# Use ref() as Primary API

**Category:** Reactivity Optimization  
**Impact:** MEDIUM-HIGH

Use `ref()` instead of `reactive()` for most cases due to its simpler mental model and fewer limitations.

## Problem

`reactive()` has several limitations that can cause lost reactivity.

## Solution

Use `ref()` as the default reactive primitive.

## Examples

### Incorrect: reactive loses reactivity

```typescript
let state = reactive({ count: 0 });

// Reassignment breaks reactivity!
state = reactive({ count: 1 });

// Destructuring breaks reactivity!
const { count } = state;
count++; // Does nothing to state.count
```

### Correct: ref maintains reactivity

```typescript
const count = ref(0);

// Can reassign safely
count.value = 1;

// Works in callbacks
function increment() {
  count.value++;
}

// Can pass to functions maintaining reactivity
function doubleValue(val: Ref<number>) {
  return computed(() => val.value * 2);
}
```

### When reactive() is appropriate

```typescript
// Grouping related state
const mouse = reactive({
  x: 0,
  y: 0,
});

// Form state
const form = reactive({
  name: "",
  email: "",
  message: "",
});
```

## Limitations of reactive()

1. **Limited value types** - only objects, not primitives
2. **Cannot replace** - must mutate, not reassign
3. **Not destructure-friendly** - loses reactivity

## References

- [Vue Reactivity Fundamentals](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
