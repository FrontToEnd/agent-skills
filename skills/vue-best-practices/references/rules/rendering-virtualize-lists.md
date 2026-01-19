# Virtualize Large Lists

**Category:** Rendering Performance  
**Impact:** MEDIUM

For lists with thousands of items, only render visible items in the viewport.

## Problem

Rendering all items in a large list creates too many DOM nodes.

## Solution

Use virtual scrolling libraries to render only visible items.

## Examples

### Incorrect: renders all items

```vue
<template>
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

### Correct: virtualized rendering

```vue
<script setup>
import { RecycleScroller } from "vue-virtual-scroller";
import "vue-virtual-scroller/dist/vue-virtual-scroller.css";
</script>

<template>
  <RecycleScroller
    :items="items"
    :item-size="50"
    key-field="id"
    v-slot="{ item }"
  >
    <div class="item">{{ item.name }}</div>
  </RecycleScroller>
</template>
```

### Dynamic Size Items

```vue
<template>
  <DynamicScroller
    :items="items"
    :min-item-size="54"
    key-field="id"
    v-slot="{ item, index, active }"
  >
    <DynamicScrollerItem :item="item" :active="active" :data-index="index">
      <div class="item">{{ item.content }}</div>
    </DynamicScrollerItem>
  </DynamicScroller>
</template>
```

## Libraries

- [vue-virtual-scroller](https://github.com/Akryum/vue-virtual-scroller)
- [vue-virtual-scroll-grid](https://github.com/rocwang/vue-virtual-scroll-grid)
- [vueuc/VVirtualList](https://github.com/07akioni/vueuc)

## References

- [Vue Performance - Virtualize Lists](https://vuejs.org/guide/best-practices/performance.html#virtualize-large-lists)
