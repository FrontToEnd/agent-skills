# Use Set/Map for O(1) Lookups

**Category:** JavaScript Performance  
**Impact:** LOW-MEDIUM

Use Set and Map for membership testing instead of arrays.

## Problem

Array `includes()` has O(n) complexity.

## Solution

Use Set or Map for O(1) lookups.

## Examples

### Incorrect: O(n) array includes

```typescript
const validIds = ["a", "b", "c" /* hundreds more */];

function isValid(id: string) {
  return validIds.includes(id); // O(n)
}
```

### Correct: O(1) Set lookup

```typescript
const validIds = new Set(["a", "b", "c" /* hundreds more */]);

function isValid(id: string) {
  return validIds.has(id); // O(1)
}
```

### Vue Computed Set

```vue
<script setup>
const selectedIds = ref<string[]>([])

// Convert to Set for O(1) lookups
const selectedSet = computed(() => new Set(selectedIds.value))

function isSelected(id: string) {
  return selectedSet.value.has(id)
}
</script>
```

### Map for Key-Value Lookups

```typescript
// Instead of object with many keys
const config = new Map([
  ["theme", "dark"],
  ["locale", "en"],
  ["debug", false],
]);

config.get("theme"); // O(1)
config.has("locale"); // O(1)
```

## When to Use

- **Set**: Unique values, membership testing
- **Map**: Key-value associations, frequent lookups
- **Array**: Order matters, frequent iteration

## References

- [MDN Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [MDN Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
