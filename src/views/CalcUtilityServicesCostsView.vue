<script setup lang="ts">
import { ref } from 'vue'
import UtilityMeterFieldset from '@/components/UtilityMeterFieldset.vue'

const coldWaterLastMeterValue = ref(0)
const coldWaterCurrentMeterValue = ref(0)
const hotWaterLastMeterValue = ref(0)
const hotWaterCurrentMeterValue = ref(0)
const electricityLastMeterValue = ref(0)
const electricityCurrentMeterValue = ref(0)

const LATEST_UPDATE_DATE = '2026-10-01'
const COLD_WATER_TARIFF_MSK = 73.79
const HOT_WATER_TARIFF_MSK = 377.8
const ELECTRICITY_TARIFF_MSK = 8.9

function getRussianDate(dateStr: string): string {
  const [year = 1970, month = 1, day = 1] = dateStr.split('-').map(Number)
  const date = new Date(year, month - 1, day)
  const suffix = day === 3 || day === 23 ? '-ье' : '-ое'

  const formatter = new Intl.DateTimeFormat('ru-RU', {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
  })

  return formatter
    .formatToParts(date)
    .map((part) => (part.type === 'day' ? `${part.value}${suffix}` : part.value))
    .join('')
}
</script>

<template>
  <div>
    <h1 class="relative text-accent !mb-24 pb-8 text-center text-3xl">
      Расчёт стоимости коммунальных услуг по г. Москва
      <sub class="absolute w-full left-0 bottom-3">
        ( по тарифам на {{ getRussianDate(LATEST_UPDATE_DATE) }} )
      </sub>
    </h1>

    <UtilityMeterFieldset
      v-model:last-value="coldWaterLastMeterValue"
      v-model:current-value="coldWaterCurrentMeterValue"
      resource-label="холодной воды"
      icon="🚰🔵"
      :tariff="COLD_WATER_TARIFF_MSK"
    />

    <UtilityMeterFieldset
      v-model:last-value="hotWaterLastMeterValue"
      v-model:current-value="hotWaterCurrentMeterValue"
      resource-label="горячей воды"
      icon="🚰🔴"
      :tariff="HOT_WATER_TARIFF_MSK"
    />

    <UtilityMeterFieldset
      v-model:last-value="electricityLastMeterValue"
      v-model:current-value="electricityCurrentMeterValue"
      resource-label="электричества"
      icon="⚡"
      :tariff="ELECTRICITY_TARIFF_MSK"
    />
  </div>
</template>
