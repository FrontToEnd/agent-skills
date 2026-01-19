# Key Management for v-for

**Category:** Rendering Performance  
**Impact:** MEDIUM

Always use unique, stable keys for `v-for` to enable efficient DOM updates.

## Problem

Without proper keys, Vue can't efficiently track and reuse elements.

## Solution

Always use unique, stable identifiers as keys.

## Examples

### Incorrect: index as key

```vue
<!-- Index changes when array mutates -->
<div v-for="(item, index) in items" :key="index">
  {{ item.name }}
</div>
```

### Correct: unique ID as key

```vue
<div v-for="item in items" :key="item.id">
  {{ item.name }}
</div>
```

### Multiple Properties

```vue
<!-- Composite key for nested data -->
<div v-for="cell in cells" :key="`${cell.row}-${cell.col}`">
  {{ cell.value }}
</div>
```

### Force Re-render with Key Change

```vue
<!-- Component fully recreated when userId changes -->
<UserProfile :user="user" :key="user.id" />

<!-- Reset form when editing different item -->
<EditForm :item="item" :key="item.id" />
```

### When Index is Acceptable

```vue
<!-- Static list that never changes -->
<li v-for="(link, index) in staticLinks" :key="index">
  <a :href="link.url">{{ link.text }}</a>
</li>
```

## Requirements for Keys

1. **Unique** - No duplicates in the same list
2. **Stable** - Same item always has same key
3. **Primitive** - String or number, not objects

## References

- [Vue List Rendering](https://vuejs.org/guide/essentials/list.html#maintaining-state-with-key)
