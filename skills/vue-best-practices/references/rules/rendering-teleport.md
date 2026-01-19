# Teleport for Portal Rendering

**Category:** Rendering Performance  
**Impact:** MEDIUM

Use `<Teleport>` to render modals and tooltips outside the component tree.

## Problem

Deep component nesting causes z-index and overflow issues for modals.

## Solution

Use `<Teleport>` to render content to a different DOM location.

## Examples

### Modal to Body

```vue
<template>
  <button @click="showModal = true">Open</button>

  <Teleport to="body">
    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <h2>Modal Content</h2>
        <button @click="showModal = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

### Tooltip to Specific Container

```vue
<template>
  <Teleport to="#tooltip-container">
    <div v-if="showTooltip" class="tooltip">
      {{ tooltipText }}
    </div>
  </Teleport>
</template>
```

### Conditional Teleport

```vue
<template>
  <Teleport to="body" :disabled="isMobile">
    <div class="popup">Content</div>
  </Teleport>
</template>
```

### Multiple Teleports

```vue
<template>
  <Teleport to="#modals">
    <Modal v-if="showModal" />
  </Teleport>

  <Teleport to="#notifications">
    <Toast v-if="showToast" />
  </Teleport>
</template>
```

## Benefits

- Avoids z-index issues
- Simplifies CSS positioning
- Reduces DOM nesting
- Maintains component logic encapsulation

## References

- [Vue Teleport](https://vuejs.org/guide/built-ins/teleport.html)
