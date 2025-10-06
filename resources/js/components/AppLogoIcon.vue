<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

defineOptions({
    inheritAttrs: false,
});

interface Props {
    className?: HTMLAttributes['class'];
}

defineProps<Props>();
</script>

<template>
  <div
    :class="['flex items-center justify-center', className]"
    v-bind="$attrs"
  >
    <span class="font-bold text-2xl text-white">PKT.ORG</span>
  </div>
</template>
