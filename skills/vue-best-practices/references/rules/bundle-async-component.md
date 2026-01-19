# Use defineAsyncComponent for Heavy Components

**Category:** Bundle Size Optimization  
**Impact:** CRITICAL

Use `defineAsyncComponent` to lazy-load large components not needed on initial render.

## Problem

Importing heavy components statically includes them in the main bundle.

## Solution

Use `defineAsyncComponent` to load components on demand.

## Examples

### Incorrect: Monaco bundles with main chunk ~300KB

```vue
<script setup>
import MonacoEditor from "./MonacoEditor.vue";
</script>

<template>
  <MonacoEditor :value="code" />
</template>
```

### Correct: Monaco loads on demand

```vue
<script setup>
import { defineAsyncComponent } from "vue";

const MonacoEditor = defineAsyncComponent(() => import("./MonacoEditor.vue"));
</script>

<template>
  <Suspense>
    <template #default>
      <MonacoEditor :value="code" />
    </template>
    <template #fallback>
      <div>Loading editor...</div>
    </template>
  </Suspense>
</template>
```

### With Loading and Error States

```typescript
const AsyncComponent = defineAsyncComponent({
  loader: () => import("./HeavyComponent.vue"),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200, // Show loading after 200ms
  timeout: 3000, // Timeout after 3s
});
```

### Conditional Loading

```vue
<script setup>
import { defineAsyncComponent, shallowRef } from "vue";

const EditorComponent = shallowRef(null);

async function loadEditor() {
  if (!EditorComponent.value) {
    EditorComponent.value = defineAsyncComponent(() =>
      import("./HeavyEditor.vue")
    );
  }
}
</script>

<template>
  <button @click="loadEditor">Open Editor</button>
  <component :is="EditorComponent" v-if="EditorComponent" />
</template>
```

## References

- [Vue Async Components](https://vuejs.org/guide/components/async.html)
