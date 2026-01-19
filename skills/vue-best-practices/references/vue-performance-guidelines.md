**Version 0.1.0**  
Vue.js Community  
January 2026

> **Note:**  
> This document is mainly for agents and LLMs to follow when maintaining,  
> generating, or refactoring Vue 3 and Nuxt codebases. Humans  
> may also find it useful, but guidance here is optimized for automation  
> and consistency by AI-assisted workflows.

---

## Abstract

Comprehensive performance optimization guide for Vue 3 and Nuxt applications, designed for AI agents and LLMs. Contains 40+ rules across 8 categories, prioritized by impact from critical (eliminating waterfalls, reducing bundle size) to incremental (advanced patterns). Each rule includes detailed explanations, real-world examples comparing incorrect vs. correct implementations, and specific impact metrics to guide automated refactoring and code generation.

---

## Table of Contents

1. [Eliminating Waterfalls](#1-eliminating-waterfalls) — **CRITICAL**
   - 1.1 [Defer Await Until Needed](#11-defer-await-until-needed)
   - 1.2 [Dependency-Based Parallelization](#12-dependency-based-parallelization)
   - 1.3 [Prevent Waterfall Chains in API Routes](#13-prevent-waterfall-chains-in-api-routes)
   - 1.4 [Promise.all() for Independent Operations](#14-promiseall-for-independent-operations)
   - 1.5 [Strategic Suspense Boundaries](#15-strategic-suspense-boundaries)
   - 1.6 [Parallel Data Fetching with useAsyncData](#16-parallel-data-fetching-with-useasyncdata)
2. [Bundle Size Optimization](#2-bundle-size-optimization) — **CRITICAL**
   - 2.1 [Avoid Barrel File Imports](#21-avoid-barrel-file-imports)
   - 2.2 [Use defineAsyncComponent for Heavy Components](#22-use-defineasynccomponent-for-heavy-components)
   - 2.3 [Defer Non-Critical Third-Party Libraries](#23-defer-non-critical-third-party-libraries)
   - 2.4 [Vite Dynamic Imports](#24-vite-dynamic-imports)
   - 2.5 [Preload Based on User Intent](#25-preload-based-on-user-intent)
   - 2.6 [Use petite-vue for Progressive Enhancement](#26-use-petite-vue-for-progressive-enhancement)
3. [Server-Side Performance](#3-server-side-performance) — **HIGH**
   - 3.1 [Cross-Request State Pollution Prevention](#31-cross-request-state-pollution-prevention)
   - 3.2 [Minimize Serialization at SSR Boundaries](#32-minimize-serialization-at-ssr-boundaries)
   - 3.3 [Parallel Data Fetching with Component Composition](#33-parallel-data-fetching-with-component-composition)
   - 3.4 [Use useFetch/useAsyncData Deduplication](#34-use-usefetchuseasyncdata-deduplication)
   - 3.5 [Proper Hydration Practices](#35-proper-hydration-practices)
4. [Reactivity Optimization](#4-reactivity-optimization) — **MEDIUM-HIGH**
   - 4.1 [Use ref() as Primary API](#41-use-ref-as-primary-api)
   - 4.2 [Shallow Reactivity for Large Immutable Data](#42-shallow-reactivity-for-large-immutable-data)
   - 4.3 [Computed Value Caching](#43-computed-value-caching)
   - 4.4 [Avoid Reactive Object Replacement](#44-avoid-reactive-object-replacement)
   - 4.5 [toRef/toRefs for Destructuring](#45-toreftorefs-for-destructuring)
   - 4.6 [markRaw for Non-Reactive Data](#46-markraw-for-non-reactive-data)
5. [Re-render Optimization](#5-re-render-optimization) — **MEDIUM**
   - 5.1 [Props Stability](#51-props-stability)
   - 5.2 [Use v-once for Static Content](#52-use-v-once-for-static-content)
   - 5.3 [Use v-memo for Conditional Updates](#53-use-v-memo-for-conditional-updates)
   - 5.4 [Computed Stability (Vue 3.4+)](#54-computed-stability-vue-34)
   - 5.5 [Watch vs WatchEffect Dependencies](#55-watch-vs-watcheffect-dependencies)
   - 5.6 [Avoid Unnecessary Component Abstractions](#56-avoid-unnecessary-component-abstractions)
6. [Rendering Performance](#6-rendering-performance) — **MEDIUM**
   - 6.1 [Virtualize Large Lists](#61-virtualize-large-lists)
   - 6.2 [CSS content-visibility for Long Lists](#62-css-content-visibility-for-long-lists)
   - 6.3 [Teleport for Portal Rendering](#63-teleport-for-portal-rendering)
   - 6.4 [KeepAlive for Component Caching](#64-keepalive-for-component-caching)
   - 6.5 [Explicit Conditional Rendering](#65-explicit-conditional-rendering)
   - 6.6 [Key Management for v-for](#66-key-management-for-v-for)
7. [JavaScript Performance](#7-javascript-performance) — **LOW-MEDIUM**
   - 7.1 [Batch DOM CSS Changes](#71-batch-dom-css-changes)
   - 7.2 [Build Index Maps for Repeated Lookups](#72-build-index-maps-for-repeated-lookups)
   - 7.3 [Cache Property Access in Loops](#73-cache-property-access-in-loops)
   - 7.4 [Use Set/Map for O(1) Lookups](#74-use-setmap-for-o1-lookups)
   - 7.5 [Use toSorted() for Immutability](#75-use-tosorted-for-immutability)
   - 7.6 [Early Return from Functions](#76-early-return-from-functions)
   - 7.7 [Hoist RegExp Creation](#77-hoist-regexp-creation)
8. [Advanced Patterns](#8-advanced-patterns) — **LOW**
   - 8.1 [Composables for Reusable Logic](#81-composables-for-reusable-logic)
   - 8.2 [Provide/Inject for Dependency Injection](#82-provideinject-for-dependency-injection)
   - 8.3 [Pinia Store Optimization](#83-pinia-store-optimization)
   - 8.4 [Custom Directives Best Practices](#84-custom-directives-best-practices)
   - 8.5 [Template Ref Patterns](#85-template-ref-patterns)

---

## 1. Eliminating Waterfalls

**Impact: CRITICAL**

Waterfalls are the #1 performance killer. Each sequential await adds full network latency. Eliminating them yields the largest gains.

### 1.1 Defer Await Until Needed

Move `await` operations into the branches where they're actually used to avoid blocking code paths that don't need them.

**Incorrect: blocks both branches**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId);

  if (skipProcessing) {
    // Returns immediately but still waited for userData
    return { skipped: true };
  }

  // Only this branch uses userData
  return processUserData(userData);
}
```

**Correct: only blocks when needed**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) {
    // Returns immediately without waiting
    return { skipped: true };
  }

  // Fetch only when needed
  const userData = await fetchUserData(userId);
  return processUserData(userData);
}
```

**Vue composable example:**

```typescript
// Incorrect: always fetches permissions
export function useResource(resourceId: Ref<string>, userId: Ref<string>) {
  const permissions = ref(null);
  const resource = ref(null);

  onMounted(async () => {
    permissions.value = await fetchPermissions(userId.value);
    resource.value = await getResource(resourceId.value);

    if (!resource.value) {
      // Permission was fetched unnecessarily
      return;
    }
  });

  return { permissions, resource };
}

// Correct: fetches only when needed
export function useResource(resourceId: Ref<string>, userId: Ref<string>) {
  const permissions = ref(null);
  const resource = ref(null);

  onMounted(async () => {
    resource.value = await getResource(resourceId.value);

    if (!resource.value) {
      return;
    }

    permissions.value = await fetchPermissions(userId.value);
  });

  return { permissions, resource };
}
```

### 1.2 Dependency-Based Parallelization

For operations with partial dependencies, use `better-all` to maximize parallelism. It automatically starts each task at the earliest possible moment.

**Incorrect: profile waits for config unnecessarily**

```typescript
const [user, config] = await Promise.all([fetchUser(), fetchConfig()]);
const profile = await fetchProfile(user.id);
```

**Correct: config and profile run in parallel**

```typescript
import { all } from "better-all";

const { user, config, profile } = await all({
  async user() {
    return fetchUser();
  },
  async config() {
    return fetchConfig();
  },
  async profile() {
    return fetchProfile((await this.$.user).id);
  },
});
```

Reference: [https://github.com/shuding/better-all](https://github.com/shuding/better-all)

### 1.3 Prevent Waterfall Chains in API Routes

In API routes and server middleware, start independent operations immediately, even if you don't await them yet.

**Incorrect: config waits for auth, data waits for both**

```typescript
// Nuxt server route
export default defineEventHandler(async (event) => {
  const session = await getSession(event);
  const config = await fetchConfig();
  const data = await fetchData(session.user.id);
  return { data, config };
});
```

**Correct: auth and config start immediately**

```typescript
// Nuxt server route
export default defineEventHandler(async (event) => {
  const sessionPromise = getSession(event);
  const configPromise = fetchConfig();
  const session = await sessionPromise;
  const [config, data] = await Promise.all([
    configPromise,
    fetchData(session.user.id),
  ]);
  return { data, config };
});
```

### 1.4 Promise.all() for Independent Operations

When async operations have no interdependencies, execute them concurrently using `Promise.all()`.

**Incorrect: sequential execution, 3 round trips**

```typescript
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();
```

**Correct: parallel execution, 1 round trip**

```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments(),
]);
```

**Vue composable example:**

```vue
<script setup>
// Incorrect: sequential
const user = ref(null);
const posts = ref([]);

onMounted(async () => {
  user.value = await fetchUser();
  posts.value = await fetchPosts(); // Waits for user unnecessarily
});

// Correct: parallel
onMounted(async () => {
  const [userData, postsData] = await Promise.all([fetchUser(), fetchPosts()]);
  user.value = userData;
  posts.value = postsData;
});
</script>
```

### 1.5 Strategic Suspense Boundaries

Instead of awaiting data in async setup before returning template, use Suspense boundaries to show the wrapper UI faster while data loads.

**Incorrect: wrapper blocked by data fetching**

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

The entire layout waits for data even though only the middle section needs it.

**Correct: wrapper shows immediately, data streams in**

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
// Only blocks this component
const data = await fetchData();
</script>

<template>
  <div>{{ data.content }}</div>
</template>
```

Sidebar, Header, and Footer render immediately. Only DataDisplay waits for data.

### 1.6 Parallel Data Fetching with useAsyncData

In Nuxt, use multiple `useAsyncData` calls to parallelize data fetching.

**Incorrect: sequential fetching**

```vue
<script setup>
const { data: user } = await useAsyncData("user", () => fetchUser());
const { data: posts } = await useAsyncData("posts", () =>
  fetchPosts(user.value.id)
);
const { data: comments } = await useAsyncData("comments", () =>
  fetchComments()
);
</script>
```

**Correct: parallel where possible**

```vue
<script setup>
// Start independent fetches in parallel
const [{ data: user }, { data: comments }] = await Promise.all([
  useAsyncData("user", () => fetchUser()),
  useAsyncData("comments", () => fetchComments()),
]);

// Dependent fetch after user is available
const { data: posts } = await useAsyncData(
  "posts",
  () => fetchPosts(user.value.id),
  { watch: [user] }
);
</script>
```

---

## 2. Bundle Size Optimization

**Impact: CRITICAL**

Reducing initial bundle size improves Time to Interactive and Largest Contentful Paint.

### 2.1 Avoid Barrel File Imports

Import directly from source files instead of barrel files to avoid loading thousands of unused modules.

**Incorrect: imports entire library**

```typescript
import { Check, X, Menu } from "lucide-vue-next";
// Loads all icons, takes ~2s extra in dev

import { ElButton, ElInput } from "element-plus";
// Loads entire component library
```

**Correct: imports only what you need**

```typescript
import Check from "lucide-vue-next/dist/esm/icons/check";
import X from "lucide-vue-next/dist/esm/icons/x";
import Menu from "lucide-vue-next/dist/esm/icons/menu";

// Or use unplugin-vue-components for auto-imports
// vite.config.ts
import Components from "unplugin-vue-components/vite";
import { ElementPlusResolver } from "unplugin-vue-components/resolvers";

export default defineConfig({
  plugins: [
    Components({
      resolvers: [ElementPlusResolver()],
    }),
  ],
});
```

**Vite optimization config:**

```typescript
// vite.config.ts
export default defineConfig({
  optimizeDeps: {
    include: ["vue", "vue-router", "pinia"],
  },
});
```

### 2.2 Use defineAsyncComponent for Heavy Components

Use `defineAsyncComponent` to lazy-load large components not needed on initial render.

**Incorrect: Monaco bundles with main chunk ~300KB**

```vue
<script setup>
import MonacoEditor from "./MonacoEditor.vue";
</script>

<template>
  <MonacoEditor :value="code" />
</template>
```

**Correct: Monaco loads on demand**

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

**With loading and error states:**

```typescript
const AsyncComponent = defineAsyncComponent({
  loader: () => import("./HeavyComponent.vue"),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,
  timeout: 3000,
});
```

### 2.3 Defer Non-Critical Third-Party Libraries

Analytics, logging, and error tracking don't block user interaction. Load them after hydration.

**Incorrect: blocks initial bundle**

```vue
<script setup>
import { inject } from "@vercel/analytics";
inject();
</script>
```

**Correct: loads after mount**

```vue
<script setup>
import { onMounted } from "vue";

onMounted(async () => {
  if (typeof window !== "undefined") {
    const { inject } = await import("@vercel/analytics");
    inject();
  }
});
</script>
```

**Nuxt plugin example:**

```typescript
// plugins/analytics.client.ts
export default defineNuxtPlugin(() => {
  // Only runs on client, after hydration
  import("@vercel/analytics").then(({ inject }) => inject());
});
```

### 2.4 Vite Dynamic Imports

Leverage Vite's code splitting with dynamic imports.

**Correct: route-based code splitting**

```typescript
// router/index.ts
const routes = [
  {
    path: "/dashboard",
    component: () => import("@/views/Dashboard.vue"),
  },
  {
    path: "/settings",
    component: () => import("@/views/Settings.vue"),
  },
];
```

**Feature-based code splitting:**

```typescript
// Only load when feature is needed
async function enableAdvancedMode() {
  const { AdvancedEditor } = await import("./AdvancedEditor.vue");
  // Use component
}
```

### 2.5 Preload Based on User Intent

Preload components when user intent is predicted.

**Correct: preload on hover**

```vue
<script setup>
import { defineAsyncComponent } from "vue";

const HeavyModal = defineAsyncComponent(() => import("./HeavyModal.vue"));

let preloaded = false;
function preloadModal() {
  if (!preloaded) {
    import("./HeavyModal.vue");
    preloaded = true;
  }
}
</script>

<template>
  <button @mouseenter="preloadModal" @click="showModal = true">
    Open Modal
  </button>
  <HeavyModal v-if="showModal" />
</template>
```

**Router preloading:**

```typescript
// Preload next likely route
router.beforeEach((to, from) => {
  if (to.path === "/products") {
    import("@/views/ProductDetail.vue");
  }
});
```

### 2.6 Use petite-vue for Progressive Enhancement

For simple interactive widgets, use petite-vue (~6kb) instead of full Vue.

**Correct: minimal bundle for simple interactions**

```html
<script src="https://unpkg.com/petite-vue" defer init></script>

<div v-scope="{ count: 0 }">
  <button @click="count++">{{ count }}</button>
</div>
```

Reference: [https://github.com/vuejs/petite-vue](https://github.com/vuejs/petite-vue)

---

## 3. Server-Side Performance

**Impact: HIGH**

Optimizing server-side rendering and data fetching eliminates server-side waterfalls and reduces response times.

### 3.1 Cross-Request State Pollution Prevention

In SSR, singleton state can leak between requests. Create new instances per request.

**Incorrect: shared state across requests**

```typescript
// store.ts - WRONG for SSR
export const useUserStore = defineStore("user", {
  state: () => ({
    user: null,
  }),
});

// This store instance is shared across ALL requests
```

**Correct: fresh state per request**

```typescript
// stores/user.ts
export const useUserStore = defineStore("user", {
  state: () => ({
    user: null,
  }),
});

// app.ts
export function createApp() {
  const app = createSSRApp(App);
  const pinia = createPinia();
  app.use(pinia);
  return { app, pinia };
}

// Each request gets a fresh pinia instance
```

**Nuxt handles this automatically:**

```typescript
// stores/user.ts - Nuxt auto-handles SSR
export const useUserStore = defineStore("user", () => {
  const user = ref(null);
  return { user };
});
```

### 3.2 Minimize Serialization at SSR Boundaries

Only serialize what's needed for hydration.

**Incorrect: serializes entire response**

```vue
<script setup>
// Serializes ALL data including unused fields
const { data } = await useAsyncData("user", () => $fetch("/api/user"));
</script>
```

**Correct: transform to minimal payload**

```vue
<script setup>
const { data: user } = await useAsyncData("user", async () => {
  const response = await $fetch("/api/user");
  // Only return what template needs
  return {
    id: response.id,
    name: response.name,
    avatar: response.avatar,
  };
});
</script>
```

### 3.3 Parallel Data Fetching with Component Composition

Let child components fetch their own data in parallel.

**Incorrect: parent fetches all data sequentially**

```vue
<!-- Parent.vue -->
<script setup>
const user = await fetchUser();
const posts = await fetchPosts(user.id);
const comments = await fetchComments();
</script>

<template>
  <UserProfile :user="user" />
  <PostList :posts="posts" />
  <CommentSection :comments="comments" />
</template>
```

**Correct: each component fetches its own data**

```vue
<!-- Parent.vue -->
<template>
  <Suspense>
    <template #default>
      <UserProfile />
      <PostList />
      <CommentSection />
    </template>
    <template #fallback>
      <LoadingState />
    </template>
  </Suspense>
</template>

<!-- UserProfile.vue -->
<script setup>
const user = await fetchUser();
</script>

<!-- PostList.vue -->
<script setup>
const posts = await fetchPosts();
</script>

<!-- CommentSection.vue -->
<script setup>
const comments = await fetchComments();
</script>
```

All three fetch requests run in parallel.

### 3.4 Use useFetch/useAsyncData Deduplication

Nuxt automatically deduplicates identical requests.

**Correct: leverage automatic deduplication**

```vue
<!-- Multiple components can call the same fetch -->
<script setup>
// Nuxt deduplicates by key
const { data: user } = await useAsyncData("user", fetchUser);
</script>

<!-- Another component -->
<script setup>
// Same key = same cached data, no duplicate request
const { data: user } = await useAsyncData("user", fetchUser);
</script>
```

**Manual cache control:**

```vue
<script setup>
const { data, refresh } = await useAsyncData("posts", fetchPosts, {
  getCachedData(key) {
    return nuxtApp.payload.data[key] || nuxtApp.static.data[key];
  },
});

// Force refresh when needed
await refresh();
</script>
```

### 3.5 Proper Hydration Practices

Ensure server and client render the same content to avoid hydration mismatches.

**Incorrect: client-only values in initial render**

```vue
<template>
  <!-- Different on server vs client -->
  <div>{{ new Date().toLocaleString() }}</div>
  <div>{{ window.innerWidth }}</div>
</template>
```

**Correct: use ClientOnly or consistent values**

```vue
<template>
  <!-- Server-safe time display -->
  <div>{{ formattedDate }}</div>

  <!-- Client-only content -->
  <ClientOnly>
    <div>Window: {{ windowWidth }}</div>
    <template #fallback>
      <div>Loading...</div>
    </template>
  </ClientOnly>
</template>

<script setup>
const formattedDate = computed(() => {
  // Use a stable format
  return new Date().toISOString();
});

const windowWidth = ref(0);
onMounted(() => {
  windowWidth.value = window.innerWidth;
});
</script>
```

---

## 4. Reactivity Optimization

**Impact: MEDIUM-HIGH**

Proper use of Vue's reactivity system reduces unnecessary overhead and improves responsiveness.

### 4.1 Use ref() as Primary API

Use `ref()` instead of `reactive()` for most cases due to its simpler mental model and fewer limitations.

**Incorrect: reactive loses reactivity on reassignment**

```typescript
let state = reactive({ count: 0 });

// Reassignment breaks reactivity!
state = reactive({ count: 1 });

// Destructuring breaks reactivity!
const { count } = state;
count++; // Does nothing to state.count
```

**Correct: ref maintains reactivity**

```typescript
const count = ref(0);

// Can reassign safely
count.value = 1;

// Works in callbacks
function increment() {
  count.value++;
}

// Can pass to functions and maintain reactivity
function doubleValue(val: Ref<number>) {
  return computed(() => val.value * 2);
}
```

### 4.2 Shallow Reactivity for Large Immutable Data

Use `shallowRef()` for large data structures that are replaced wholesale.

**Incorrect: deep reactivity on large array**

```typescript
const items = ref([
  /* 10,000 items */
]);

// Vue tracks every property of every item - expensive!
items.value.push(newItem); // Triggers
items.value[0].name = "new"; // Also triggers (deep)
```

**Correct: shallow reactivity**

```typescript
const items = shallowRef([
  /* 10,000 items */
]);

// Only root-level .value changes trigger
items.value.push(newItem); // Does NOT trigger!
items.value = [...items.value, newItem]; // Triggers

// Nested changes don't trigger (intentionally)
items.value[0].name = "new"; // No trigger
items.value = [...items.value]; // Force trigger if needed
```

### 4.3 Computed Value Caching

Computed properties cache their values and only recompute when dependencies change.

**Incorrect: recomputes on every access**

```vue
<script setup>
const items = ref([
  /* many items */
]);

// Called on every render
function getFilteredItems() {
  return items.value.filter((item) => item.active);
}
</script>

<template>
  <div v-for="item in getFilteredItems()" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

**Correct: cached computation**

```vue
<script setup>
const items = ref([
  /* many items */
]);

// Only recomputes when items changes
const filteredItems = computed(() => items.value.filter((item) => item.active));
</script>

<template>
  <div v-for="item in filteredItems" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

### 4.4 Avoid Reactive Object Replacement

Never replace a reactive object; mutate its properties instead.

**Incorrect: replaces reactive object**

```typescript
let state = reactive({ user: null, loading: false });

async function loadUser() {
  state.loading = true;
  const user = await fetchUser();
  // WRONG: breaks all existing references to state
  state = reactive({ user, loading: false });
}
```

**Correct: mutate properties**

```typescript
const state = reactive({ user: null, loading: false });

async function loadUser() {
  state.loading = true;
  state.user = await fetchUser();
  state.loading = false;
}

// Or use ref for the whole state
const state = ref({ user: null, loading: false });
// Can replace .value safely
state.value = { user: newUser, loading: false };
```

### 4.5 toRef/toRefs for Destructuring

When you need to destructure reactive objects, use `toRef()` or `toRefs()`.

**Incorrect: loses reactivity**

```typescript
const state = reactive({ name: "Vue", version: 3 });

// Loses reactivity!
const { name, version } = state;
```

**Correct: maintains reactivity**

```typescript
const state = reactive({ name: "Vue", version: 3 });

// Maintains reactivity
const { name, version } = toRefs(state);
console.log(name.value); // 'Vue'

// Or for a single property
const name = toRef(state, "name");
```

**For props:**

```vue
<script setup>
const props = defineProps<{ count: number }>()

// Maintains reactivity
const count = toRef(props, 'count')

// Or with useVModel for v-model like behavior
const count = useVModel(props, 'count')
</script>
```

### 4.6 markRaw for Non-Reactive Data

Use `markRaw()` for data that should never be reactive.

**Incorrect: third-party objects become reactive**

```typescript
import { Map } from "mapbox-gl";

const state = reactive({
  // Mapbox instance becomes a proxy - can break!
  map: new Map(),
});
```

**Correct: mark as raw**

```typescript
import { Map } from "mapbox-gl";
import { markRaw, reactive } from "vue";

const state = reactive({
  // Never made reactive
  map: markRaw(new Map()),
});

// Or mark before storing
const mapInstance = markRaw(new Map());
state.map = mapInstance;
```

**Common use cases for markRaw:**

```typescript
// Third-party class instances
const chart = markRaw(new Chart());

// Large immutable data
const geoJson = markRaw(hugeGeoJsonData);

// Web APIs
const worker = markRaw(new Worker());
```

---

## 5. Re-render Optimization

**Impact: MEDIUM**

Reducing unnecessary re-renders minimizes wasted computation and improves UI responsiveness.

### 5.1 Props Stability

Keep props passed to child components as stable as possible.

**Incorrect: every parent update re-renders all items**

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

**Correct: compute affected state in parent**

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

### 5.2 Use v-once for Static Content

`v-once` renders an element once and skips all future updates.

**Correct: static content never re-renders**

```vue
<template>
  <!-- Header never needs to update -->
  <header v-once>
    <Logo />
    <h1>{{ appTitle }}</h1>
  </header>

  <!-- Dynamic content updates normally -->
  <main>
    <ContentArea :items="items" />
  </main>
</template>
```

### 5.3 Use v-memo for Conditional Updates

`v-memo` conditionally skips updates based on dependency array.

**Correct: only update when relevant props change**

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

**Performance optimization for large lists:**

```vue
<template>
  <div
    v-for="item in largeList"
    :key="item.id"
    v-memo="[item.id, item.lastUpdated]"
  >
    <!-- Complex template -->
    <ExpensiveComponent :data="item" />
  </div>
</template>
```

### 5.4 Computed Stability (Vue 3.4+)

In Vue 3.4+, computed properties only trigger effects when their value actually changes.

**Correct: leverage computed stability**

```typescript
const count = ref(0);

// Only triggers when result changes from true to false or vice versa
const isEven = computed(() => count.value % 2 === 0);

watchEffect(() => console.log(isEven.value));

count.value = 2; // No log - still true
count.value = 4; // No log - still true
count.value = 5; // Logs - changed to false
```

**For objects, return old value when equal:**

```typescript
const computedObj = computed((oldValue) => {
  const newValue = {
    isEven: count.value % 2 === 0,
  };
  if (oldValue && oldValue.isEven === newValue.isEven) {
    return oldValue; // Same reference, no trigger
  }
  return newValue;
});
```

### 5.5 Watch vs WatchEffect Dependencies

Use specific dependencies to minimize effect triggers.

**Incorrect: runs on any user field change**

```typescript
const user = ref({ id: 1, name: "Vue", email: "vue@example.com" });

// Triggers on ANY user change
watch(
  user,
  (newUser) => {
    console.log(newUser.id);
  },
  { deep: true }
);
```

**Correct: watch specific property**

```typescript
// Only triggers when id changes
watch(
  () => user.value.id,
  (newId) => {
    console.log(newId);
  }
);
```

**Derived state optimization:**

```typescript
// Incorrect: runs on every width change
watch(
  () => windowWidth.value,
  (width) => {
    if (width < 768) enableMobileMode();
  }
);

// Correct: runs only on boolean transition
const isMobile = computed(() => windowWidth.value < 768);
watch(isMobile, (mobile) => {
  if (mobile) enableMobileMode();
});
```

### 5.6 Avoid Unnecessary Component Abstractions

Too many wrapper components add overhead.

**Incorrect: extra abstractions**

```vue
<!-- ButtonWrapper.vue - unnecessary abstraction -->
<template>
  <div class="button-wrapper">
    <slot />
  </div>
</template>

<!-- Usage -->
<ButtonWrapper v-for="i in 1000" :key="i">
  <Button />
</ButtonWrapper>
```

**Correct: use slots or direct rendering**

```vue
<!-- Direct rendering -->
<Button v-for="i in 1000" :key="i" />

<!-- Or use CSS for wrapper styling -->
<Button v-for="i in 1000" :key="i" class="button-wrapper" />
```

---

## 6. Rendering Performance

**Impact: MEDIUM**

Optimizing the rendering process reduces the work the browser needs to do.

### 6.1 Virtualize Large Lists

For lists with thousands of items, only render visible items.

**Incorrect: renders all items**

```vue
<template>
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

**Correct: virtualized rendering**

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

Libraries:

- [vue-virtual-scroller](https://github.com/Akryum/vue-virtual-scroller)
- [vue-virtual-scroll-grid](https://github.com/rocwang/vue-virtual-scroll-grid)

### 6.2 CSS content-visibility for Long Lists

Use CSS `content-visibility` to skip rendering off-screen content.

**Correct: browser skips off-screen rendering**

```vue
<template>
  <div v-for="section in sections" :key="section.id" class="content-section">
    <SectionContent :data="section" />
  </div>
</template>

<style>
.content-section {
  content-visibility: auto;
  contain-intrinsic-size: 0 500px; /* Estimated height */
}
</style>
```

### 6.3 Teleport for Portal Rendering

Use `<Teleport>` to render modals and tooltips outside the component tree.

**Correct: modal renders at body level**

```vue
<template>
  <button @click="showModal = true">Open</button>

  <Teleport to="body">
    <div v-if="showModal" class="modal">
      <h2>Modal Content</h2>
      <button @click="showModal = false">Close</button>
    </div>
  </Teleport>
</template>
```

Benefits:

- Avoids z-index issues
- Simplifies CSS positioning
- Reduces DOM nesting

### 6.4 KeepAlive for Component Caching

Cache inactive component instances with `<KeepAlive>`.

**Correct: preserve component state**

```vue
<template>
  <KeepAlive :max="10">
    <component :is="currentTab" />
  </KeepAlive>
</template>

<!-- With include/exclude -->
<KeepAlive :include="['TabA', 'TabB']">
  <component :is="currentTab" />
</KeepAlive>
```

**Route-level caching:**

```vue
<template>
  <router-view v-slot="{ Component }">
    <KeepAlive>
      <component :is="Component" />
    </KeepAlive>
  </router-view>
</template>
```

### 6.5 Explicit Conditional Rendering

Choose between `v-if` and `v-show` based on toggle frequency.

**v-if: for rarely toggled content**

```vue
<!-- Good: heavy component rarely shown -->
<HeavyComponent v-if="isAdmin" />
```

**v-show: for frequently toggled content**

```vue
<!-- Good: frequently toggled -->
<Tooltip v-show="isHovered" />
```

**Avoid v-if with v-for:**

```vue
<!-- Incorrect: v-if evaluated per item -->
<div v-for="item in items" v-if="item.visible">
  {{ item.name }}
</div>

<!-- Correct: filter in computed -->
<div v-for="item in visibleItems" :key="item.id">
  {{ item.name }}
</div>

<script setup>
const visibleItems = computed(() => items.value.filter((item) => item.visible));
</script>
```

### 6.6 Key Management for v-for

Always use unique, stable keys for `v-for`.

**Incorrect: index as key**

```vue
<!-- Index changes when array mutates -->
<div v-for="(item, index) in items" :key="index">
  {{ item.name }}
</div>
```

**Correct: unique ID as key**

```vue
<div v-for="item in items" :key="item.id">
  {{ item.name }}
</div>
```

**Force re-render with key change:**

```vue
<!-- Component fully recreated when userId changes -->
<UserProfile :user="user" :key="user.id" />
```

---

## 7. JavaScript Performance

**Impact: LOW-MEDIUM**

Micro-optimizations for hot paths can add up to meaningful improvements.

### 7.1 Batch DOM CSS Changes

Apply multiple style changes via classes instead of individual style properties.

**Incorrect: multiple reflows**

```typescript
element.style.width = "100px";
element.style.height = "100px";
element.style.margin = "10px";
// 3 potential reflows
```

**Correct: single reflow**

```typescript
element.classList.add('sized-box')

// CSS
.sized-box {
  width: 100px;
  height: 100px;
  margin: 10px;
}
```

### 7.2 Build Index Maps for Repeated Lookups

Pre-compute lookup maps for repeated searches.

**Incorrect: O(n) lookup in loop**

```typescript
const items = [
  /* many items */
];

function findItem(id: string) {
  return items.find((item) => item.id === id);
}

// O(n) for each lookup
ids.forEach((id) => {
  const item = findItem(id); // O(n)
});
```

**Correct: O(1) lookup with map**

```typescript
const itemMap = new Map(items.map((item) => [item.id, item]));

ids.forEach((id) => {
  const item = itemMap.get(id); // O(1)
});
```

### 7.3 Cache Property Access in Loops

Avoid repeated property access in hot loops.

**Incorrect: repeated access**

```typescript
for (let i = 0; i < arr.length; i++) {
  console.log(arr.length); // Accessed each iteration
}
```

**Correct: cached access**

```typescript
const len = arr.length;
for (let i = 0; i < len; i++) {
  console.log(len);
}
```

### 7.4 Use Set/Map for O(1) Lookups

Use Set and Map for membership testing.

**Incorrect: O(n) array includes**

```typescript
const validIds = ["a", "b", "c" /* ... */];

function isValid(id: string) {
  return validIds.includes(id); // O(n)
}
```

**Correct: O(1) Set lookup**

```typescript
const validIds = new Set(["a", "b", "c" /* ... */]);

function isValid(id: string) {
  return validIds.has(id); // O(1)
}
```

### 7.5 Use toSorted() for Immutability

Use `toSorted()` instead of `sort()` for immutable sorting.

**Incorrect: mutates original**

```typescript
const sorted = items.sort((a, b) => a.name.localeCompare(b.name));
// items is also mutated!
```

**Correct: returns new array**

```typescript
const sorted = items.toSorted((a, b) => a.name.localeCompare(b.name));
// items unchanged
```

### 7.6 Early Return from Functions

Return early to avoid unnecessary computation.

**Incorrect: nested conditions**

```typescript
function processItem(item) {
  if (item) {
    if (item.active) {
      if (item.valid) {
        // actual logic
        return doSomething(item);
      }
    }
  }
  return null;
}
```

**Correct: early returns**

```typescript
function processItem(item) {
  if (!item) return null;
  if (!item.active) return null;
  if (!item.valid) return null;

  return doSomething(item);
}
```

### 7.7 Hoist RegExp Creation

Create RegExp once, not per-call.

**Incorrect: creates regex each call**

```typescript
function validateEmail(email: string) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

**Correct: hoisted regex**

```typescript
const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

function validateEmail(email: string) {
  return EMAIL_REGEX.test(email);
}
```

---

## 8. Advanced Patterns

**Impact: LOW**

Advanced patterns for complex applications and edge cases.

### 8.1 Composables for Reusable Logic

Extract reusable stateful logic into composables.

**Correct: reusable composable**

```typescript
// composables/useMouse.ts
export function useMouse() {
  const x = ref(0);
  const y = ref(0);

  function update(event: MouseEvent) {
    x.value = event.pageX;
    y.value = event.pageY;
  }

  onMounted(() => window.addEventListener("mousemove", update));
  onUnmounted(() => window.removeEventListener("mousemove", update));

  return { x, y };
}

// Usage
const { x, y } = useMouse();
```

**Composable conventions:**

- Name with `use` prefix
- Return refs/reactive objects for reactivity
- Handle lifecycle (setup/cleanup) internally
- Accept refs as input for flexibility

```typescript
// Accept both ref and plain values
export function useFetch(url: MaybeRef<string>) {
  const urlRef = toRef(url);

  watch(
    urlRef,
    (newUrl) => {
      fetch(newUrl);
    },
    { immediate: true }
  );
}

// Can be used with ref or string
useFetch("/api/data");
useFetch(urlRef);
```

### 8.2 Provide/Inject for Dependency Injection

Use provide/inject to avoid prop drilling.

**Correct: provide at app level**

```typescript
// App.vue
const theme = ref("dark");
provide("theme", theme);

// DeepChild.vue (any level deep)
const theme = inject("theme");
```

**Type-safe injection:**

```typescript
// keys.ts
import type { InjectionKey, Ref } from "vue";

export const ThemeKey: InjectionKey<Ref<string>> = Symbol("theme");

// Provider
provide(ThemeKey, theme);

// Consumer
const theme = inject(ThemeKey); // typed as Ref<string> | undefined
```

### 8.3 Pinia Store Optimization

Optimize Pinia stores for performance.

**Correct: split stores by domain**

```typescript
// stores/user.ts
export const useUserStore = defineStore("user", () => {
  const user = ref(null);
  const isLoggedIn = computed(() => !!user.value);

  return { user, isLoggedIn };
});

// stores/cart.ts
export const useCartStore = defineStore("cart", () => {
  const items = ref([]);
  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price, 0)
  );

  return { items, total };
});
```

**Use storeToRefs for reactive destructuring:**

```typescript
const store = useUserStore();

// Incorrect: loses reactivity
const { user, isLoggedIn } = store;

// Correct: maintains reactivity
const { user, isLoggedIn } = storeToRefs(store);

// Actions don't need storeToRefs
const { login, logout } = store;
```

### 8.4 Custom Directives Best Practices

Create efficient custom directives.

**Correct: cleanup resources**

```typescript
const vClickOutside = {
  mounted(el, binding) {
    el._clickOutside = (event) => {
      if (!el.contains(event.target)) {
        binding.value(event);
      }
    };
    document.addEventListener("click", el._clickOutside);
  },
  unmounted(el) {
    document.removeEventListener("click", el._clickOutside);
    delete el._clickOutside;
  },
};
```

**SSR-safe directives:**

```typescript
const vLazyLoad = {
  mounted(el, binding) {
    // Only runs on client
    if (typeof IntersectionObserver === "undefined") return;

    const observer = new IntersectionObserver(/* ... */);
    observer.observe(el);
    el._observer = observer;
  },
  unmounted(el) {
    el._observer?.disconnect();
  },
};
```

### 8.5 Template Ref Patterns

Efficient template ref usage patterns.

**Correct: function refs for dynamic elements**

```vue
<script setup>
const itemRefs = ref([]);

// Function ref for v-for items
function setItemRef(el, index) {
  if (el) {
    itemRefs.value[index] = el;
  }
}
</script>

<template>
  <div
    v-for="(item, index) in items"
    :key="item.id"
    :ref="(el) => setItemRef(el, index)"
  >
    {{ item.name }}
  </div>
</template>
```

**Watch for ref availability:**

```typescript
const chartEl = ref<HTMLElement | null>(null);

watch(chartEl, (el) => {
  if (el) {
    // Element is now available
    initChart(el);
  }
});
```

---

## References

- [Vue 3 Official Documentation](https://vuejs.org/)
- [Vue 3 Performance Guide](https://vuejs.org/guide/best-practices/performance.html)
- [Vue 3 Style Guide](https://vuejs.org/style-guide/)
- [Nuxt 3 Documentation](https://nuxt.com/)
- [Pinia Documentation](https://pinia.vuejs.org/)
- [VueUse](https://vueuse.org/) - Collection of Vue Composition Utilities
