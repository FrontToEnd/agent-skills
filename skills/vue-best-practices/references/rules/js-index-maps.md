# Build Index Maps for Repeated Lookups

**Category:** JavaScript Performance  
**Impact:** LOW-MEDIUM

Pre-compute lookup maps for repeated searches.

## Problem

Using `find()` or `includes()` in loops creates O(n²) complexity.

## Solution

Build an index Map for O(1) lookups.

## Examples

### Incorrect: O(n) lookup in loop

```typescript
const items = [
  /* many items */
];

function findItem(id: string) {
  return items.find((item) => item.id === id);
}

// O(n) for each lookup = O(n²) total
ids.forEach((id) => {
  const item = findItem(id);
});
```

### Correct: O(1) lookup with map

```typescript
const items = [
  /* many items */
];
const itemMap = new Map(items.map((item) => [item.id, item]));

// O(1) for each lookup = O(n) total
ids.forEach((id) => {
  const item = itemMap.get(id);
});
```

### Vue Computed Example

```vue
<script setup>
const users = ref([
  /* many users */
]);

// Build index once, updates when users change
const userById = computed(
  () => new Map(users.value.map((user) => [user.id, user]))
);

function getUser(id: string) {
  return userById.value.get(id);
}
</script>
```

### Multiple Keys

```typescript
// Index by multiple fields
const byId = new Map();
const byEmail = new Map();

users.forEach((user) => {
  byId.set(user.id, user);
  byEmail.set(user.email, user);
});
```

## References

- [MDN Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
