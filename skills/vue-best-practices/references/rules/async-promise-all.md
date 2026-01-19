# Promise.all() for Independent Operations

**Category:** Eliminating Waterfalls  
**Impact:** CRITICAL

When async operations have no interdependencies, execute them concurrently using `Promise.all()`.

## Problem

Sequential awaits that don't depend on each other waste time.

## Solution

Use `Promise.all()` to run independent operations in parallel.

## Examples

### Incorrect: sequential execution, 3 round trips

```typescript
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();
```

### Correct: parallel execution, 1 round trip

```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments(),
]);
```

### Vue Component Example

```vue
<script setup>
const user = ref(null);
const posts = ref([]);

// Incorrect: sequential
onMounted(async () => {
  user.value = await fetchUser();
  posts.value = await fetchPosts();
});

// Correct: parallel
onMounted(async () => {
  const [userData, postsData] = await Promise.all([fetchUser(), fetchPosts()]);
  user.value = userData;
  posts.value = postsData;
});
</script>
```

### Nuxt useAsyncData Example

```vue
<script setup>
// Incorrect: sequential
const { data: user } = await useAsyncData("user", () => fetchUser());
const { data: posts } = await useAsyncData("posts", () => fetchPosts());

// Correct: parallel
const [{ data: user }, { data: posts }] = await Promise.all([
  useAsyncData("user", () => fetchUser()),
  useAsyncData("posts", () => fetchPosts()),
]);
</script>
```

## References

- [MDN Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
- [Nuxt useAsyncData](https://nuxt.com/docs/api/composables/use-async-data)
