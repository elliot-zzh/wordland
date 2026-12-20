<template>
  <br />
  <p
    v-for="(sentence, index) in sentences"
    :key="index"
    class="cursor-pointer"
    @dblclick="typer"
  >
    <i>{{ sentence }}</i><span
      v-if="activeLineIndex === index"
      class="typer-cursor"
      aria-hidden="true"
    ></span>
  </p>
  <br />
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { sleep } from '../logics/showUp'

const props = defineProps<{
  sentences: string
}>()

const TYPE_DELAY = 90
const TYPE_LINE_PAUSE = 140
const READ_PAUSE = 5500
const DELETE_DELAY = 45
const DELETE_LINE_PAUSE = 100
const RESTART_PAUSE = 600

const processedSentences = props.sentences
  .split(' ')
  .map((line) => Array.from(line))

const sentences = ref<string[]>(Array(processedSentences.length).fill(''))
const activeLineIndex = ref<number | null>(null)
let runId = 0

const typer = async () => {
  const currentRun = ++runId
  sentences.value = Array(processedSentences.length).fill('')
  activeLineIndex.value = null

  while (currentRun === runId) {
    // Type phase
    for (let i = 0; i < processedSentences.length; i++) {
      if (currentRun !== runId) return
      activeLineIndex.value = i
      const chars = processedSentences[i]

      for (let j = 0; j < chars.length; j++) {
        if (currentRun !== runId) return
        sentences.value[i] += chars[j]
        await sleep(TYPE_DELAY)
      }

      if (currentRun !== runId) return
      if (i < processedSentences.length - 1) {
        await sleep(TYPE_LINE_PAUSE)
      }
    }

    if (currentRun !== runId) return
    // Reading pause with cursor hidden
    activeLineIndex.value = null
    await sleep(READ_PAUSE)

    if (currentRun !== runId) return
    // Backspace / delete phase from last line to first
    for (let i = processedSentences.length - 1; i >= 0; i--) {
      if (currentRun !== runId) return
      activeLineIndex.value = i
      const chars = processedSentences[i]

      for (let j = chars.length - 1; j >= 0; j--) {
        await sleep(DELETE_DELAY)
        if (currentRun !== runId) return
        sentences.value[i] = chars.slice(0, j).join('')
      }

      if (i > 0) {
        await sleep(DELETE_LINE_PAUSE)
        if (currentRun !== runId) return
      }
    }

    if (currentRun !== runId) return
    // Brief pause before starting over
    activeLineIndex.value = null
    await sleep(RESTART_PAUSE)
  }
}

onMounted(typer)
onBeforeUnmount(() => {
  runId++
})
</script>

<style scoped>
p {
  min-height: 1.5em;
  min-height: 1lh;
  user-select: none;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
}

.typer-cursor {
  display: inline-block;
  width: 1.5px;
  height: 1em;
  vertical-align: -0.12em;
  background-color: currentColor;
  animation: typer-blink 0.9s steps(1, end) infinite;
}

i:not(:empty) + .typer-cursor {
  margin-left: 0.35em;
}

@keyframes typer-blink {
  0%,
  49% {
    opacity: 1;
  }
  50%,
  100% {
    opacity: 0;
  }
}
</style>
