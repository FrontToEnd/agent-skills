# Props Stability

**Category:** Re-render Optimization  
**Impact:** MEDIUM

Keep props passed to child components as stable as possible.

## Problem

When props change, child components re-render even if they don't need the new value.

## Solution

Compute derived values in the parent and pass stable props.

## Examples

### Incorrect: every parent update re-renders all items

```vue
<template>
  <ListItem
    v-for="item in list"
    :key="item.id"
    :id="item.id"
    :active-id="activeId"
  />
</template>
```

When `activeId` changes, every `ListItem` receives a new prop value.

### Correct: compute affected state in parent

```vue
<template>
  <ListItem
    v-for="item in list"
    :key="item.id"
    :id="item.id"
    :active="item.id === activeId"
  />
</template>
```

Now only items whose `active` status changed need to update.

### Object Props

```vue
<!-- Incorrect: new object each render -->
<ChildComponent :style="{ color: 'red', fontSize: '16px' }" />

<!-- Correct: stable object reference -->
<script setup>
const itemStyle = { color: "red", fontSize: "16px" };
</script>

<template>
  <ChildComponent :style="itemStyle" />
</template>
```

### Callback Props

```vue
<!-- Incorrect: new function each render -->
<ChildComponent @click="() => handleClick(item.id)" />

<!-- Correct: pass id, let child call handler -->
<ChildComponent :item-id="item.id" @click="handleClick" />
```

## References

- [Vue Performance - Props Stability](https://vuejs.org/guide/best-practices/performance.html#props-stability)
