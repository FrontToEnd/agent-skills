# Provide/Inject for Dependency Injection

**Category:** Advanced Patterns  
**Impact:** LOW

Use provide/inject to avoid prop drilling.

## Problem

Passing props through many levels of components is tedious.

## Solution

Use provide/inject for deep dependency injection.

## Examples

### Basic Usage

```typescript
// Parent.vue
import { provide, ref } from "vue";

const theme = ref("dark");
provide("theme", theme);

// DeepChild.vue (any level deep)
import { inject } from "vue";

const theme = inject("theme");
```

### Type-Safe Injection

```typescript
// keys.ts
import type { InjectionKey, Ref } from "vue";

export const ThemeKey: InjectionKey<Ref<string>> = Symbol("theme");

// Provider
provide(ThemeKey, theme);

// Consumer - TypeScript knows the type
const theme = inject(ThemeKey); // Ref<string> | undefined
```

### Default Values

```typescript
// With default value
const theme = inject("theme", "light");

// With factory function (lazy)
const theme = inject("theme", () => createDefaultTheme(), true);
```

### App-Level Provide

```typescript
// main.ts
const app = createApp(App);
app.provide("globalConfig", config);
```

### Readonly Injection

```typescript
// Provider
import { provide, readonly, ref } from "vue";

const count = ref(0);
provide("count", readonly(count));

// Consumer can read but not mutate
const count = inject("count");
```

## Use Cases

- Theme configuration
- User authentication state
- Locale/i18n
- Feature flags
- Shared services

## References

- [Vue Provide/Inject](https://vuejs.org/guide/components/provide-inject.html)
