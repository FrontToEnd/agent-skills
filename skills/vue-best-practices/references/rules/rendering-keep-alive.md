# KeepAlive for Component Caching

**Category:** Rendering Performance  
**Impact:** MEDIUM

Cache inactive component instances with `<KeepAlive>`.

## Problem

Switching between components destroys and recreates them, losing state.

## Solution

Use `<KeepAlive>` to cache component instances.

## Examples

### Basic Usage

```vue
<template>
  <KeepAlive>
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

### With include/exclude

```vue
<template>
  <!-- Only cache specific components -->
  <KeepAlive :include="['TabA', 'TabB']">
    <component :is="currentTab" />
  </KeepAlive>

  <!-- Exclude specific components -->
  <KeepAlive :exclude="['HeavyComponent']">
    <component :is="currentView" />
  </KeepAlive>
</template>
```

### Limit Cache Size

```vue
<template>
  <!-- Keep at most 10 component instances -->
  <KeepAlive :max="10">
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

### With Vue Router

```vue
<template>
  <router-view v-slot="{ Component }">
    <KeepAlive>
      <component :is="Component" />
    </KeepAlive>
  </router-view>
</template>
```

### Lifecycle Hooks

```vue
<script setup>
import { onActivated, onDeactivated } from "vue";

onActivated(() => {
  // Called when cached component is re-activated
  console.log("Component activated");
});

onDeactivated(() => {
  // Called when component is cached
  console.log("Component deactivated");
});
</script>
```

## References

- [Vue KeepAlive](https://vuejs.org/guide/built-ins/keep-alive.html)
