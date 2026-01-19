# Use v-memo for Conditional Updates

**Category:** Re-render Optimization  
**Impact:** MEDIUM

`v-memo` conditionally skips updates based on dependency array.

## Problem

List items re-render even when only unrelated data changes.

## Solution

Use `v-memo` with a dependency array to control when elements update.

## Examples

### Correct: only update when relevant props change

```vue
<template>
  <div v-for="item in list" :key="item.id" v-memo="[item.id === selectedId]">
    <span>{{ item.name }}</span>
    <span :class="{ active: item.id === selectedId }">
      {{ item.description }}
    </span>
  </div>
</template>
```

Each item only re-renders when its selected status changes.

### Performance optimization for large lists

```vue
<template>
  <div
    v-for="item in largeList"
    :key="item.id"
    v-memo="[item.id, item.lastUpdated]"
  >
    <ExpensiveComponent :data="item" />
  </div>
</template>
```

### Complex Dependency Example

```vue
<template>
  <tr
    v-for="row in tableData"
    :key="row.id"
    v-memo="[row.id === selectedRow, row.id === hoveredRow, row.data]"
  >
    <td>{{ row.name }}</td>
    <td>{{ row.value }}</td>
  </tr>
</template>
```

## With v-for

`v-memo` works best inside `v-for` where it can skip specific items:

```vue
<template>
  <ul>
    <li
      v-for="user in users"
      :key="user.id"
      v-memo="[user === currentUser, user.online]"
    >
      {{ user.name }} {{ user.online ? "🟢" : "⚪" }}
    </li>
  </ul>
</template>
```

## References

- [Vue v-memo](https://vuejs.org/api/built-in-directives.html#v-memo)
