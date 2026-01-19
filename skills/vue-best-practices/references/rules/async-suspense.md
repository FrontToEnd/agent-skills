# Strategic Suspense Boundaries

**Category:** Eliminating Waterfalls  
**Impact:** CRITICAL

Use Vue's `<Suspense>` component to show wrapper UI faster while async content loads.

## Problem

Awaiting data at the top level blocks the entire component tree.

## Solution

Use `<Suspense>` to stream in async content while showing the static layout immediately.

## Examples

### Incorrect: wrapper blocked by data fetching

```vue
<!-- Parent.vue -->
<template>
  <div>
    <Sidebar />
    <Header />
    <DataDisplay :data="data" />
    <Footer />
  </div>
</template>

<script setup>
// Blocks entire component
const data = await fetchData();
</script>
```

### Correct: wrapper shows immediately

```vue
<!-- Parent.vue -->
<template>
  <div>
    <Sidebar />
    <Header />
    <Suspense>
      <template #default>
        <DataDisplay />
      </template>
      <template #fallback>
        <Skeleton />
      </template>
    </Suspense>
    <Footer />
  </div>
</template>

<!-- DataDisplay.vue -->
<script setup>
const data = await fetchData();
</script>

<template>
  <div>{{ data.content }}</div>
</template>
```

## Nested Suspense

```vue
<template>
  <Suspense>
    <template #default>
      <div>
        <UserProfile />
        <Suspense>
          <template #default>
            <UserPosts />
          </template>
          <template #fallback>
            <PostsSkeleton />
          </template>
        </Suspense>
      </div>
    </template>
    <template #fallback>
      <ProfileSkeleton />
    </template>
  </Suspense>
</template>
```

## Error Handling

```vue
<script setup>
import { onErrorCaptured, ref } from "vue";

const error = ref(null);

onErrorCaptured((e) => {
  error.value = e;
  return false;
});
</script>

<template>
  <div v-if="error">Error: {{ error.message }}</div>
  <Suspense v-else>
    <AsyncComponent />
    <template #fallback>Loading...</template>
  </Suspense>
</template>
```

## References

- [Vue Suspense](https://vuejs.org/guide/built-ins/suspense.html)
