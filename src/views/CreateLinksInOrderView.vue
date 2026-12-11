<script setup lang="ts">
import { computed, ref } from 'vue'

const link = ref<string>('')
const linksNum = ref<number>(15)
const outputLinks = ref<string>('')
const copied = ref<boolean>(false)

// Matches trailing digits right before the file extension (e.g., 1.jpg, 01.jpg, 001.png)
const FILE_DIGITS_REGEX = /(\d+)(?=\.[a-z0-9]+(?:[?#].*)?$)/i

const canGenerate = computed(() => {
  return linksNum.value > 0 && FILE_DIGITS_REGEX.test(link.value)
})

function generateLinks() {
  const match = link.value.match(FILE_DIGITS_REGEX)
  if (!match) return

  const rawDigits = match[0]
  const padLength = rawDigits.length
  const startNum = Number(rawDigits)

  const results: string[] = []
  for (let i = 0; i < linksNum.value; i++) {
    const nextDigits = String(startNum + i).padStart(padLength, '0')
    results.push(link.value.replace(FILE_DIGITS_REGEX, nextDigits))
  }

  outputLinks.value = results.join(' ')
}

function clearLinks() {
  link.value = ''
  outputLinks.value = ''
}

async function copyToClipboard() {
  if (!outputLinks.value) return

  try {
    await navigator.clipboard.writeText(outputLinks.value)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 3_000)
  } catch (error) {
    console.error('Failed to copy to clipboard:', error)
  }
}
</script>

<template>
  <div class="text-center">
    <h1 class="text-accent !mb-12 text-3xl">Create Links In Order</h1>
    <label for="link" class="block">
      Paste in a link
      <input
        v-model.trim="link"
        id="link"
        class="!mb-6 block w-full rounded-xl px-3 dark:bg-cyan-50 dark:text-black"
        type="text"
      />
    </label>
    <label for="linksNum" class="!mb-6 block">
      How many links need to be created in order
      <input
        v-model.number="linksNum"
        id="linksNum"
        class="block w-full rounded-xl text-center dark:bg-cyan-50 dark:text-black"
        type="number"
        min="1"
      />
    </label>
    <label for="output" class="!mb-4 block">
      <textarea
        v-model="outputLinks"
        id="output"
        class="dark:border-accent h-96 w-full rounded-xl border px-4 py-3"
      ></textarea>
    </label>
    <button
      v-if="outputLinks === ''"
      @click="generateLinks"
      class="dark:bg-accent cursor-pointer rounded-xl border px-3 py-2 text-xl text-black disabled:cursor-not-allowed disabled:opacity-75"
      :disabled="!canGenerate"
    >
      Generate Links
    </button>
    <div v-else class="flex items-center justify-center gap-x-7">
      <button
        @click="copyToClipboard"
        class="dark:bg-accent cursor-pointer rounded-xl border px-3 py-2 text-xl text-black"
      >
        {{ copied ? 'Copied!' : 'Copy' }}
      </button>
      <button
        @click="clearLinks"
        class="dark:bg-accent cursor-pointer rounded-xl border px-3 py-2 text-xl text-black"
      >
        Clear
      </button>
    </div>
  </div>
</template>

<style scoped>
input {
  font-size: 20px;
}
</style>
