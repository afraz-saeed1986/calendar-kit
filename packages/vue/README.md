# @calendrix/vue

Vue adapter for [calendrix](../../README.md): an accessible date and time picker with Persian (Jalali) and Gregorian support.

> Pre-alpha. See the [roadmap](../../docs/roadmap.md) for what is implemented.

```bash
pnpm add @calendrix/vue @calendrix/core @calendrix/persian
```

```vue
<script setup lang="ts">
import { persianPlugin } from '@calendrix/persian';
import { DatePicker } from '@calendrix/vue';
import '@calendrix/vue/styles.css';
import { ref } from 'vue';

const plugins = [persianPlugin];
const date = ref();
</script>

<template>
  <DatePicker v-model="date" system="persian" locale="fa-IR" :plugins="plugins" />
</template>
```

| Export                         | Purpose                                                  |
| ------------------------------ | -------------------------------------------------------- |
| `DatePicker`                   | Text input and popover with a calendar                   |
| `DateTimePicker`               | Text input and popover with a calendar and a time field  |
| `Calendar`                     | Month calendar with the ARIA grid pattern                |
| `TimeField`                    | Time input made of spinbutton segments                   |
| `useCalendar` / `useTimeField` | Composables for your own markup                          |
| `toVueProps`                   | Turn the output of a core prop getter into Vue props     |
| `@calendrix/vue/styles.css`    | Optional base styles driven by `--calendrix-*` variables |

Peer dependency: `vue` 3.5 or newer.

Documentation, with live demos and the API reference: https://afraz-saeed1986.github.io/calendar-kit/
