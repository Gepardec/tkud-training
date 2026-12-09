<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  highInterestLowInfluence?: string
  highInterestHighInfluence?: string
  lowInterestLowInfluence?: string
  lowInterestHighInfluence?: string
}>(), {
  highInterestLowInfluence: 'Rückmeldungen einholen',
  highInterestHighInfluence: 'Eng einbinden',
  lowInterestLowInfluence: 'Bei Bedarf informieren',
  lowInterestHighInfluence: 'Bei wichtigen Entscheidungen abstimmen',
})

const description = computed(() => [
  'Vier-Felder-Matrix. Das Interesse nimmt nach oben zu, der Einfluss nach rechts.',
  `Oben links: ${props.highInterestLowInfluence || 'keine Einordnung'}.`,
  `Oben rechts: ${props.highInterestHighInfluence || 'keine Einordnung'}.`,
  `Unten links: ${props.lowInterestLowInfluence || 'keine Einordnung'}.`,
  `Unten rechts: ${props.lowInterestHighInfluence || 'keine Einordnung'}.`,
].join(' '))
</script>

<template>
  <div class="matrix" role="img" :aria-label="description">
    <div class="interest">
      <span>↑</span>
      <span class="interest-label">Interesse</span>
    </div>
    <div class="quadrants">
      <div>{{ highInterestLowInfluence || '–' }}</div>
      <div class="highlight">{{ highInterestHighInfluence || '–' }}</div>
      <div>{{ lowInterestLowInfluence || '–' }}</div>
      <div>{{ lowInterestHighInfluence || '–' }}</div>
    </div>
    <span class="influence">Einfluss →</span>
  </div>
</template>

<style scoped>
.matrix {
  position: absolute;
  top: 50%;
  left: 50%;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 0.45rem 0.65rem;
  width: min(100%, 23rem);
  transform: translate(-50%, -50%);
  font-size: var(--gepardec-text-sm);
  line-height: 1.25;
}

.interest,
.influence {
  color: var(--gepardec-yellow);
  font-weight: 600;
}

.interest {
  justify-self: end;
  align-self: center;
  display: grid;
  justify-items: center;
  gap: 0.25rem;
}

.interest-label {
  writing-mode: vertical-rl;
  transform: rotate(180deg);
}

.influence {
  grid-column: 2;
  justify-self: center;
}

.quadrants {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  grid-auto-rows: 1fr;
  min-height: 13rem;
  gap: 1px;
  border: 1px solid var(--gepardec-rule);
  background: var(--gepardec-rule);
}

.quadrants > div {
  display: grid;
  place-items: center;
  padding: 0.75rem;
  background: var(--gepardec-black);
  text-align: center;
}

.quadrants > .highlight {
  background: #2a2200;
  color: var(--gepardec-yellow);
  font-weight: 600;
}
</style>
