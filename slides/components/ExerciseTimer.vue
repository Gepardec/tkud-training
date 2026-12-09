<script lang="ts">
import { createSharedComposable, useLocalStorage } from '@vueuse/core'

const timerStorageKey = `arc42-training:${import.meta.env.BASE_URL}:exercise-timer`
const useActiveOverlayPage = createSharedComposable(() =>
  useLocalStorage(`${timerStorageKey}:active-page`, 0, { writeDefaults: false, flush: 'sync' }),
)
</script>

<script setup lang="ts">
import { useNav, useSlideContext } from '@slidev/client'
import { computed, ref, watch } from 'vue'

const props = defineProps<{
  phases: { label: string; minutes: number }[]
  showOverlay?: boolean
}>()

type TimerState = {
  phaseIndex: number
  durationMs: number
  pausedMs: number | null
  deadline: number | null
  overlayHidden: boolean
  overlayPosition: { x: number; y: number }
}

const { $page, $renderContext } = useSlideContext()
const { currentSlideNo, isPrintMode } = useNav()
const isPresentation = computed(() => !isPrintMode.value && ['slide', 'presenter'].includes($renderContext.value))
const initialState: TimerState = {
  phaseIndex: 0,
  durationMs: props.phases[0].minutes * 60_000,
  pausedMs: null,
  deadline: null,
  overlayHidden: false,
  overlayPosition: { x: 0, y: 0 },
}
const state = isPresentation.value
  ? useLocalStorage<TimerState>(`${timerStorageKey}:${$page.value}`, initialState, {
      writeDefaults: false,
      flush: 'sync',
      mergeDefaults: true,
    })
  : ref(initialState)
const activeOverlayPage = isPresentation.value ? useActiveOverlayPage() : ref(0)
const useGlobalOverlay = computed(() => isPresentation.value && props.showOverlay)
const ownsOverlay = computed(() => !useGlobalOverlay.value || activeOverlayPage.value === $page.value)

const phasePicker = ref<HTMLDetailsElement>()
const phaseSummary = ref<HTMLElement>()
const durationField = ref<HTMLInputElement>()
const durationInput = ref(formatTime(state.value.durationMs))
const now = ref(Date.now())
const overlayToggle = ref<HTMLButtonElement>()
const overlayHidden = computed(() => state.value.overlayHidden ?? initialState.overlayHidden)
const overlayPosition = computed(() => state.value.overlayPosition ?? initialState.overlayPosition)
const expiryDurationMs = 5000
const phaseIndex = computed(() => state.value.phaseIndex)
const deadline = computed(() => state.value.deadline)
const running = computed(() => deadline.value !== null && now.value < deadline.value)
const expiryVisible = computed(() => deadline.value !== null && now.value >= deadline.value && now.value < deadline.value + expiryDurationMs)
const countdownVisible = computed(() => props.showOverlay && running.value && ownsOverlay.value && !overlayHidden.value)
const started = computed(() => running.value || expiryVisible.value || state.value.pausedMs !== null)
const remainingMs = computed(() => {
  if (deadline.value !== null && started.value)
    return Math.max(0, deadline.value - now.value)
  return state.value.pausedMs ?? state.value.durationMs
})
const displayTime = computed(() => formatTime(remainingMs.value))

let dragStart: { pointerId: number; clientX: number; clientY: number; x: number; y: number } | undefined

watch(deadline, (end, _, onCleanup) => {
  now.value = Date.now()
  if (end === null || now.value >= end + expiryDurationMs) return

  const interval = setInterval(() => {
    now.value = Date.now()
    if (now.value >= end + expiryDurationMs) clearInterval(interval)
  }, 100)
  onCleanup(() => clearInterval(interval))
}, { immediate: true, flush: 'sync' })

// Restore running timers saved before the overlay owner was stored.
watch([currentSlideNo, started], () => {
  if (useGlobalOverlay.value && activeOverlayPage.value === 0 && currentSlideNo.value === $page.value && started.value)
    activeOverlayPage.value = $page.value
}, { immediate: true })

watch(countdownVisible, () => { dragStart = undefined })
watch([started, phaseIndex, () => state.value.durationMs], () => {
  if (!started.value) resetLocalDisplay()
})

function formatTime(milliseconds: number) {
  const seconds = Math.ceil(milliseconds / 1000)
  const minutes = Math.floor(seconds / 60)
  return `${minutes}:${String(seconds % 60).padStart(2, '0')}`
}

function resetLocalDisplay() {
  dragStart = undefined
  durationInput.value = formatTime(state.value.durationMs)
  clearDurationError()
}

function reset(index = phaseIndex.value, durationMs = state.value.durationMs) {
  state.value = {
    ...state.value,
    phaseIndex: index,
    durationMs,
    pausedMs: null,
    deadline: null,
    overlayHidden: false,
  }
  resetLocalDisplay()
}

function clearDurationError() {
  durationField.value?.setCustomValidity('')
}

function readDurationInput() {
  const input = durationInput.value.trim()
  const minutesAndSeconds = /^(\d*):([0-5]?\d)$/.exec(input)
  const secondsOnly = /^(\d+)$/.exec(input)
  const seconds = minutesAndSeconds
    ? Number(minutesAndSeconds[1]) * 60 + Number(minutesAndSeconds[2])
    : Number(secondsOnly?.[1])
  const milliseconds = seconds * 1000
  if (!Number.isSafeInteger(milliseconds) || milliseconds <= 0) {
    durationField.value?.setCustomValidity('Gib Sekunden oder Minuten:Sekunden ein, zum Beispiel 45 oder 21:30.')
    durationField.value?.reportValidity()
    return
  }

  return milliseconds
}

function closePhasePicker() {
  if (!phasePicker.value?.open) return
  phaseSummary.value?.focus()
  phasePicker.value.open = false
}

function choosePhase(index: number) {
  reset(index, props.phases[index].minutes * 60_000)
  closePhasePicker()
}

function closeWhenFocusLeaves(event: FocusEvent) {
  const picker = phasePicker.value
  if (picker?.open && !picker.contains(event.relatedTarget as Node | null)) {
    picker.open = false
  }
}

function positionOverlay(display: HTMLElement, x: number, y: number) {
  const canvas = display.parentElement!
  const maxX = Math.max(0, (canvas.clientWidth - display.offsetWidth) / 2)
  const maxY = Math.max(0, (canvas.clientHeight - display.offsetHeight) / 2)
  const position = {
    x: Math.max(-maxX, Math.min(x, maxX)),
    y: Math.max(-maxY, Math.min(y, maxY)),
  }
  if (position.x === overlayPosition.value.x && position.y === overlayPosition.value.y) return
  state.value = { ...state.value, overlayPosition: position }
}

function startDrag(event: PointerEvent) {
  if (!event.isPrimary || event.button !== 0) return
  const display = event.currentTarget as HTMLElement
  display.setPointerCapture(event.pointerId)
  dragStart = {
    pointerId: event.pointerId,
    clientX: event.clientX,
    clientY: event.clientY,
    ...overlayPosition.value,
  }
}

function dragOverlay(event: PointerEvent) {
  if (dragStart?.pointerId !== event.pointerId) return
  const display = event.currentTarget as HTMLElement
  const canvas = display.parentElement!
  const scale = canvas.getBoundingClientRect().width / canvas.clientWidth
  positionOverlay(
    display,
    dragStart.x + (event.clientX - dragStart.clientX) / scale,
    dragStart.y + (event.clientY - dragStart.clientY) / scale,
  )
}

const arrowOffsets: Record<string, [number, number]> = {
  ArrowLeft: [-12, 0],
  ArrowRight: [12, 0],
  ArrowUp: [0, -12],
  ArrowDown: [0, 12],
}

function nudgeOverlay(event: KeyboardEvent) {
  const offset = arrowOffsets[event.key]
  if (!offset) return
  event.preventDefault()
  event.stopPropagation()
  positionOverlay(
    event.currentTarget as HTMLElement,
    overlayPosition.value.x + offset[0],
    overlayPosition.value.y + offset[1],
  )
}

function toggleOverlay() {
  dragStart = undefined
  state.value = { ...state.value, overlayHidden: countdownVisible.value }
  if (useGlobalOverlay.value)
    activeOverlayPage.value = $page.value
}

function dismissOverlay() {
  toggleOverlay()
  if (currentSlideNo.value === $page.value)
    overlayToggle.value?.focus()
}

function toggle() {
  now.value = Date.now()
  if (running.value) {
    state.value = { ...state.value, pausedMs: remainingMs.value, deadline: null }
    return
  }

  const durationMs = started.value ? state.value.durationMs : readDurationInput()
  if (durationMs === undefined) return
  state.value = {
    ...state.value,
    durationMs,
    pausedMs: null,
    deadline: now.value + (state.value.pausedMs ?? durationMs),
    overlayHidden: state.value.pausedMs !== null && overlayHidden.value,
  }
  if (useGlobalOverlay.value)
    activeOverlayPage.value = $page.value
}
</script>

<template>
  <div class="exercise-timer" @keydown.space.stop @keydown.enter.stop>
    <details
      v-if="phases.length > 1"
      ref="phasePicker"
      class="phase-picker"
      @focusout="closeWhenFocusLeaves"
      @keydown.esc.stop="closePhasePicker"
    >
      <summary ref="phaseSummary" :aria-label="`Übungsphase: ${phases[phaseIndex].label}`">
        {{ phases[phaseIndex].label }}
      </summary>
      <div class="phase-options">
        <button
          v-for="(phase, index) in phases"
          :key="phase.label"
          type="button"
          :aria-pressed="index === phaseIndex"
          @click="choosePhase(index)"
        >
          {{ phase.label }}
        </button>
      </div>
    </details>
    <input
      v-if="!started"
      ref="durationField"
      v-model="durationInput"
      class="duration-input time"
      type="text"
      aria-label="Timerdauer in Sekunden oder Minuten und Sekunden, zum Beispiel 45 oder 21:30"
      title="Sekunden oder Minuten:Sekunden, zum Beispiel 45 oder 21:30"
      autocomplete="off"
      spellcheck="false"
      @click.stop
      @input="clearDurationError"
      @keydown.stop
      @keydown.enter.prevent="toggle"
    />
    <button
      v-else-if="showOverlay && running"
      ref="overlayToggle"
      type="button"
      class="time"
      :aria-label="`Große Zeitanzeige, verbleibende Zeit ${displayTime}`"
      :aria-pressed="countdownVisible"
      :title="countdownVisible ? 'Große Zeitanzeige ausblenden' : 'Große Zeitanzeige einblenden'"
      @click.stop="toggleOverlay"
    >
      {{ displayTime }}
    </button>
    <span v-else class="time" role="timer" aria-label="Verbleibende Zeit">{{ displayTime }}</span>
    <button type="button" @click="toggle">{{ running ? 'Pause' : 'Start' }}</button>
    <button type="button" @click="reset()">Zurücksetzen</button>
    <Teleport
      v-if="ownsOverlay && (expiryVisible || countdownVisible)"
      to="#exercise-timer-overlay"
      :disabled="!useGlobalOverlay"
      defer
    >
      <div class="time-overlay" @keydown.space.stop @keydown.enter.stop>
        <div v-if="expiryVisible" class="time-display time-up">
          <span role="alert" lang="en">Time's up!</span>
          <button
            type="button"
            class="time-display-close"
            aria-label="Ablaufmeldung schließen"
            @click.stop="reset()"
            @keydown.esc.stop.prevent="reset()"
          >×</button>
        </div>
        <div
          v-else
          class="time-display"
          :class="{ 'time-display-warning': remainingMs <= 10_000 }"
          :style="{ transform: `translate(${overlayPosition.x}px, ${overlayPosition.y}px)` }"
          tabindex="0"
          role="group"
          aria-label="Timeranzeige mit den Pfeiltasten verschieben"
          @click.stop
          @keydown.self="nudgeOverlay"
          @keydown.esc.stop.prevent="dismissOverlay"
          @pointerdown.stop.prevent="startDrag"
          @pointermove="dragOverlay"
          @lostpointercapture="dragStart = undefined"
        >
          <span aria-hidden="true">{{ displayTime }}</span>
          <button
            type="button"
            class="time-display-close"
            aria-label="Große Zeitanzeige ausblenden"
            @pointerdown.stop
            @click.stop="dismissOverlay"
          >×</button>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
.exercise-timer {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.55rem;
  margin-top: 1rem;
  font-size: var(--gepardec-text-sm);
  font-style: normal;
}

summary,
button {
  padding: 0.2rem 0.55rem;
  border: 1px solid var(--gepardec-yellow);
  border-radius: 0.25rem;
  background: var(--gepardec-black);
  color: var(--gepardec-white);
  font: inherit;
  font-size: var(--gepardec-text-xs);
  cursor: pointer;
}

summary:focus-visible,
button:focus-visible,
.duration-input:focus-visible {
  outline: 2px solid var(--gepardec-yellow);
  outline-offset: 2px;
}

.phase-picker {
  position: relative;
}

.phase-options {
  position: absolute;
  z-index: 1;
  bottom: calc(100% + 0.2rem);
  left: 0;
  min-width: 100%;
  padding: 0.2rem;
  border: 1px solid var(--gepardec-yellow);
  border-radius: 0.25rem;
  background: var(--gepardec-black);
}

.phase-options button {
  display: block;
  width: 100%;
  border: 0;
  font-size: 0.8rem;
  text-align: left;
  white-space: nowrap;
}

.phase-options button:hover,
.phase-options button[aria-pressed='true'] {
  color: var(--gepardec-yellow);
}

.time {
  min-width: 3ch;
  color: var(--gepardec-yellow);
  font-variant-numeric: tabular-nums;
  font-weight: 600;
}

.duration-input {
  width: 6ch;
  padding: 0 0.3rem;
  border: 1px solid var(--gepardec-yellow);
  border-radius: 0.25rem;
  background: var(--gepardec-black);
  text-align: center;
}

.time-overlay {
  /* Slidev transforms the slide canvas, which anchors fixed positioning. */
  position: fixed;
  inset: 0;
  z-index: 2;
  display: grid;
  place-items: center;
  font-family: var(--gepardec-font-body);
  font-style: normal;
  pointer-events: none;
}

.exercise-timer > :is(details, button) {
  position: relative;
  z-index: 3;
}

.time-display {
  min-width: 6ch;
  padding: 0.15em 0.28em;
  border-radius: 0.15em;
  background: rgb(0 0 0 / 55%);
  color: rgb(255 255 255 / 85%);
  font-size: 8rem;
  font-variant-numeric: tabular-nums;
  font-weight: 600;
  line-height: 1;
  text-align: center;
  cursor: grab;
  pointer-events: auto;
  touch-action: none;
  user-select: none;
}

.time-display:active {
  cursor: grabbing;
}

.time-display:focus-visible {
  outline: 2px solid var(--gepardec-yellow);
  outline-offset: 2px;
}

.time-display-warning {
  background-color: rgb(110 26 38 / 65%);
  animation: countdown-pulse 1.2s ease-in-out infinite alternate;
}

@keyframes countdown-pulse {
  from { background-color: rgb(35 9 14 / 55%); }
  to { background-color: rgb(155 40 53 / 72%); }
}

.time-display-close {
  position: absolute;
  top: 0.4rem;
  right: 0.4rem;
  display: grid;
  width: 1.6rem;
  height: 1.6rem;
  padding: 0;
  place-items: center;
  background: transparent;
  line-height: 1;
}

.time-up {
  position: relative;
  font-size: 5.5rem;
  color: var(--gepardec-yellow);
  pointer-events: none;
  animation: time-up-shake 0.65s ease-in-out;
}

.time-up .time-display-close {
  pointer-events: auto;
}

@keyframes time-up-shake {
  0%, 100% { transform: translateX(0); }
  15%, 45%, 75% { transform: translateX(-0.15em); }
  30%, 60%, 90% { transform: translateX(0.15em); }
}

@media (prefers-reduced-motion: reduce) {
  .time-up,
  .time-display-warning { animation: none; }
}
</style>
