# Defer Await Until Needed

**Category:** Eliminating Waterfalls  
**Impact:** CRITICAL

Move `await` operations into the branches where they're actually used to avoid blocking code paths that don't need them.

## Problem

Awaiting at the top of a function blocks all code paths, even those that don't need the awaited data.

## Solution

Move the await to the point where the data is actually consumed.

## Examples

### Incorrect: blocks both branches

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId);

  if (skipProcessing) {
    return { skipped: true };
  }

  return processUserData(userData);
}
```

### Correct: only blocks when needed

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) {
    return { skipped: true };
  }

  const userData = await fetchUserData(userId);
  return processUserData(userData);
}
```

## Vue Composable Example

```typescript
// Incorrect
export function useResource(resourceId: Ref<string>, userId: Ref<string>) {
  const permissions = ref(null);
  const resource = ref(null);

  onMounted(async () => {
    permissions.value = await fetchPermissions(userId.value);
    resource.value = await getResource(resourceId.value);

    if (!resource.value) return;
  });

  return { permissions, resource };
}

// Correct
export function useResource(resourceId: Ref<string>, userId: Ref<string>) {
  const permissions = ref(null);
  const resource = ref(null);

  onMounted(async () => {
    resource.value = await getResource(resourceId.value);

    if (!resource.value) return;

    permissions.value = await fetchPermissions(userId.value);
  });

  return { permissions, resource };
}
```

## References

- [Vue 3 Composition API](https://vuejs.org/guide/reusability/composables.html)
