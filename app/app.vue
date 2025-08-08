<script setup lang="ts">
import { Icon } from "@iconify/vue";
</script>
<template>
  <div>
    <NuxtRouteAnnouncer />
    <Icon icon="mdi:home" :ssr="true" />
    <NuxtWelcome />
  </div>
</template>
