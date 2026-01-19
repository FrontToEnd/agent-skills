# Avoid Barrel File Imports

**Category:** Bundle Size Optimization  
**Impact:** CRITICAL

Import directly from source files instead of barrel files to avoid loading thousands of unused modules.

## Problem

Barrel files (index.js that re-exports) can load entire libraries even when you need one function.

## Solution

Import directly from the specific module or use auto-import plugins.

## Examples

### Incorrect: imports entire library

```typescript
import { Check, X, Menu } from "lucide-vue-next";
// Loads all icons

import { ElButton, ElInput } from "element-plus";
// Loads entire component library
```

### Correct: direct imports

```typescript
import Check from "lucide-vue-next/dist/esm/icons/check";
import X from "lucide-vue-next/dist/esm/icons/x";
import Menu from "lucide-vue-next/dist/esm/icons/menu";
```

### Use Auto-Import Plugin

```typescript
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

// Components auto-imported, only what you use
```

### Vite Optimization

```typescript
// vite.config.ts
export default defineConfig({
  optimizeDeps: {
    include: ["vue", "vue-router", "pinia"],
  },
});
```

## Commonly Affected Libraries

- lucide-vue-next
- element-plus
- ant-design-vue
- naive-ui
- @vueuse/core
- lodash-es
- date-fns

## References

- [unplugin-vue-components](https://github.com/antfu/unplugin-vue-components)
- [Vite Dep Optimization](https://vitejs.dev/guide/dep-pre-bundling.html)
