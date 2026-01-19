# Use v-once for Static Content

**Category:** Re-render Optimization  
**Impact:** MEDIUM

`v-once` renders an element once and skips all future updates.

## Problem

Static content still gets diffed on every update.

## Solution

Use `v-once` to skip updates for truly static content.

## Examples

### Correct: static content never re-renders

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

### Static Lists

```vue
<template>
  <!-- Static navigation links -->
  <nav v-once>
    <a v-for="link in navLinks" :key="link.href" :href="link.href">
      {{ link.label }}
    </a>
  </nav>
</template>
```

### Terms of Service / Legal Pages

```vue
<template>
  <article v-once>
    <h1>Terms of Service</h1>
    <!-- Long static content -->
    <p v-for="paragraph in terms" :key="paragraph.id">
      {{ paragraph.text }}
    </p>
  </article>
</template>
```

## When NOT to Use

```vue
<!-- Don't use v-once if content needs to update -->
<div v-once>
  <!-- This will never update even if count changes! -->
  <span>Count: {{ count }}</span>
</div>
```

## References

- [Vue v-once](https://vuejs.org/api/built-in-directives.html#v-once)
