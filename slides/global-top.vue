<script setup lang="ts">
import { useNav } from '@slidev/client'

const { isPrintMode } = useNav()
</script>

<template>
  <div v-if="!isPrintMode" id="exercise-timer-overlay" />
</template>
