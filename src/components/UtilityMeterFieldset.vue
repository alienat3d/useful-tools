<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  resourceLabel: string
  icon: string
  tariff: number
}>()

const lastValue = defineModel<number>('lastValue', { default: 0 })
const currentValue = defineModel<number>('currentValue', { default: 0 })

const cost = computed(() => {
  const last = Number(lastValue.value) || 0
  const current = Number(currentValue.value) || 0
  const consumption = Math.max(0, current - last)
  return (consumption * props.tariff).toFixed(2)
})

function selectOnFocus(event: FocusEvent) {
  ;(event.target as HTMLInputElement).select()
}

function resetEmptyToZero(field: 'last' | 'current', event: FocusEvent) {
  const targetModel = field === 'last' ? lastValue : currentValue

  if (
    typeof targetModel.value !== 'number' ||
    Number.isNaN(targetModel.value) ||
    targetModel.value < 0
  ) {
    targetModel.value = 0
  }

  // Ensure the DOM input reflects "0" even if Vue's reactive value was already 0
  ;(event.target as HTMLInputElement).value = String(targetModel.value)
}
</script>

<template>
  <fieldset>
    <label class="block">
      Введите показания {{ resourceLabel }} в начале месяца:
      <input
        v-model.number="lastValue"
        class="dark:bg-cyan-50 dark:text-black"
        type="number"
        min="0"
        @focus="selectOnFocus"
        @blur="resetEmptyToZero('last', $event)"
      />
    </label>
    <label class="block">
      Введите показания {{ resourceLabel }} в конце месяца:
      <input
        v-model.number="currentValue"
        class="dark:bg-cyan-50 dark:text-black"
        type="number"
        min="0"
        @focus="selectOnFocus"
        @blur="resetEmptyToZero('current', $event)"
      />
    </label>
    <div class="text-xl">Стоимость {{ icon }} за месяц: {{ cost }} ₽</div>
  </fieldset>
</template>

<style scoped>
fieldset:not(:last-child) {
  margin-bottom: 50px;
  padding-bottom: 25px;
  border-bottom: 1px solid #2c3e50;
}
input,
label {
  margin-bottom: 16px;
  font-size: 20px;
}
input {
  margin-left: 10px;
  border-radius: 4px;
  padding: 0 6px;
  width: 85px;
}
</style>
