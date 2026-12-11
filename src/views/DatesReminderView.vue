<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'

interface Person {
  name: string
  birthday?: string
  'name-day'?: string
  'acquaintance-anniversary'?: string
  'wedding-anniversary'?: string
  photo: string
}

interface Holiday {
  date: string
  'holiday name': string
}

interface Reminder {
  'exp-date': string
  type: 'Event' | 'Promo code' | 'Subscription'
  name: string
  place?: string
  shop?: string
}

interface DateEvent {
  displayText: string
  date: string
  type:
    | 'birthday'
    | 'name-day'
    | 'acquaintance-anniversary'
    | 'wedding-anniversary'
    | 'holiday'
    | 'reminder'
  daysUntil: number
  age?: number | null
  subtitle?: string
}

const persons = ref<Person[]>([])
const holidays = ref<Holiday[]>([])
const reminders = ref<Reminder[]>([])
const isLoading = ref(true)
const error = ref<string | null>(null)

// Filter toggles (all enabled by default)
const showBirthdays = ref(true)
const showNameDays = ref(true)
const showHolidays = ref(true)
const showReminders = ref(true)

// Get the label for each date type
const getDateTypeLabel = (type: DateEvent['type']) => {
  const labels = {
    birthday: 'Birthday',
    'name-day': 'Name Day',
    'acquaintance-anniversary': 'Acquaintance Anniversary',
    'wedding-anniversary': 'Wedding Anniversary',
    holiday: 'Holiday',
    reminder: 'Reminder',
  }
  return labels[type]
}

// Function to extract month and day for comparison
const getMonthDay = (dateStr: string) => {
  const parts = dateStr.split('-')

  if (parts[0] === '' && parts[1] === '') {
    return { month: parseInt(parts[2] ?? '0'), day: parseInt(parts[3] ?? '0') }
  } else {
    return { month: parseInt(parts[1] ?? '0'), day: parseInt(parts[2] ?? '0') }
  }
}

// Calculate days until the date (considering year wrap-around)
const getDaysUntil = (dateStr: string) => {
  const today = new Date()
  today.setHours(0, 0, 0, 0)

  const { month, day } = getMonthDay(dateStr)
  const currentYear = today.getFullYear()

  // Create date for this year
  let targetDate = new Date(currentYear, month - 1, day)

  // If the date has passed this year, use next year
  if (targetDate < today) {
    targetDate = new Date(currentYear + 1, month - 1, day)
  }

  const diffTime = targetDate.getTime() - today.getTime()
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))

  return diffDays
}

// Calculate days until for exact dates (with year)
const getDaysUntilExact = (dateStr: string) => {
  const today = new Date()
  today.setHours(0, 0, 0, 0)

  const parts = dateStr.split('-')
  const year = parseInt(parts[0] ?? '0')
  const month = parseInt(parts[1] ?? '0')
  const day = parseInt(parts[2] ?? '0')

  const targetDate = new Date(year, month - 1, day)

  const diffTime = targetDate.getTime() - today.getTime()
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))

  return diffDays
}

// Format date as "2nd January"
const formatDate = (dateStr: string) => {
  const parts = dateStr.split('-')
  let day: number
  let month: number

  if (parts[0] === '' && parts[1] === '') {
    month = parseInt(parts[2] ?? '0')
    day = parseInt(parts[3] ?? '0')
  } else {
    month = parseInt(parts[1] ?? '0')
    day = parseInt(parts[2] ?? '0')
  }

  const monthNames = [
    'January',
    'February',
    'March',
    'April',
    'May',
    'June',
    'July',
    'August',
    'September',
    'October',
    'November',
    'December',
  ]

  const getOrdinal = (n: number): string => {
    const suffixes: Record<number, string> = { 1: 'st', 2: 'nd', 3: 'rd' }
    const v = n % 100
    const suffix = suffixes[v % 10] && (v % 100) - (v % 10) !== 10 ? suffixes[v % 10] : 'th'
    return `${n}${suffix}`
  }

  return `${getOrdinal(day)} ${monthNames[month - 1]}`
}

// Calculate age (only if year is available)
const calculateAge = (dateStr: string) => {
  const parts = dateStr.split('-')

  if (parts[0] === '' || parts[0] === undefined) {
    return null
  }

  const birthYear = parseInt(parts[0])
  const currentYear = new Date().getFullYear()

  return currentYear - birthYear
}

// Format reminder text based on type
const formatReminderText = (reminder: Reminder, daysUntil: number) => {
  switch (reminder.type) {
    case 'Event':
      return `${reminder.name} at ${reminder.place ?? 'TBD'}`
    case 'Promo code':
      return `Promo code of ${reminder.name} at ${reminder.shop ?? 'Unknown'} is valid (${daysUntil} days) until ${formatDate(reminder['exp-date'])}`
    case 'Subscription':
      return `Subscription for ${reminder.name} shall be cancelled!`
    default:
      return reminder.name
  }
}

// Flatten all dates into a single array with all event types
const allEvents = computed(() => {
  const events: DateEvent[] = []

  // Add person events
  persons.value.forEach((person) => {
    if (person.birthday && showBirthdays.value) {
      events.push({
        displayText: person.name,
        date: person.birthday,
        type: 'birthday',
        daysUntil: getDaysUntil(person.birthday),
        age: calculateAge(person.birthday),
      })
    }

    if (person['name-day'] && showNameDays.value) {
      events.push({
        displayText: person.name,
        date: person['name-day'],
        type: 'name-day',
        daysUntil: getDaysUntil(person['name-day']),
      })
    }

    if (person['acquaintance-anniversary'] && showBirthdays.value) {
      events.push({
        displayText: person.name,
        date: person['acquaintance-anniversary'],
        type: 'acquaintance-anniversary',
        daysUntil: getDaysUntil(person['acquaintance-anniversary']),
      })
    }

    if (person['wedding-anniversary'] && showBirthdays.value) {
      events.push({
        displayText: person.name,
        date: person['wedding-anniversary'],
        type: 'wedding-anniversary',
        daysUntil: getDaysUntil(person['wedding-anniversary']),
      })
    }
  })

  // Add holidays
  if (showHolidays.value) {
    holidays.value.forEach((holiday) => {
      events.push({
        displayText: holiday['holiday name'],
        date: holiday.date,
        type: 'holiday',
        daysUntil: getDaysUntil(holiday.date),
      })
    })
  }

  // Add reminders
  if (showReminders.value) {
    reminders.value.forEach((reminder) => {
      const daysUntil = getDaysUntilExact(reminder['exp-date'])
      events.push({
        displayText: formatReminderText(reminder, daysUntil),
        date: reminder['exp-date'],
        type: 'reminder',
        daysUntil: daysUntil,
        subtitle: reminder.type,
      })
    })
  }

  // Sort by days until (closest first)
  return events.sort((a, b) => a.daysUntil - b.daysUntil)
})

onMounted(async () => {
  try {
    const response = await fetch('/db/dates-reminder-db.json')
    const data = await response.json()

    if (data.persons) {
      persons.value = data.persons
    } else if (Array.isArray(data)) {
      persons.value = data
    }

    if (data.holidays) {
      holidays.value = data.holidays
    }

    if (data.reminders) {
      reminders.value = data.reminders
    }
  } catch (err) {
    console.error('Error loading data:', err)
    error.value = 'Failed to load data'
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <div>
    <h1 class="text-accent pb-8 text-center text-3xl">
      Dates <span class="text-4xl">Reminder</span>
    </h1>

    <!-- Filter Checkboxes -->
    <div class="mb-6 flex flex-wrap justify-center gap-4">
      <label class="flex cursor-pointer items-center gap-2">
        <input type="checkbox" v-model="showBirthdays" class="checkbox checkbox-accent" />
        <span class="label-text">Birthdays & Anniversaries</span>
      </label>

      <label class="flex cursor-pointer items-center gap-2">
        <input type="checkbox" v-model="showNameDays" class="checkbox checkbox-accent" />
        <span class="label-text">Name Days</span>
      </label>

      <label class="flex cursor-pointer items-center gap-2">
        <input type="checkbox" v-model="showHolidays" class="checkbox checkbox-accent" />
        <span class="label-text">Holidays</span>
      </label>

      <label class="flex cursor-pointer items-center gap-2">
        <input type="checkbox" v-model="showReminders" class="checkbox checkbox-accent" />
        <span class="label-text">Reminders</span>
      </label>
    </div>

    <div v-if="isLoading"><span class="loading loading-spinner text-accent"></span></div>
    <div v-else-if="error">{{ error }}</div>
    <ul v-else class="timeline timeline-snap-icon max-md:timeline-compact timeline-vertical">
      <li
        v-for="(event, idx) in allEvents"
        :key="`${event.displayText}-${event.type}-${idx}`"
        class="min-h-32"
      >
        <!-- Even index (0, 2, 4, ...) -->
        <template v-if="idx % 2 === 0">
          <div class="timeline-start mb-10 md:text-end">
            <time class="font-mono italic">{{ formatDate(event.date) }}</time>
            <div class="text-lg font-black">
              {{ event.displayText }}
              <span v-if="event.age" class="text-md"> turns {{ event.age }} </span>
            </div>
            <div class="text-sm opacity-70">
              {{ event.subtitle || getDateTypeLabel(event.type) }}
            </div>
            <div class="text-xs opacity-50">
              <span v-if="event.daysUntil === 0">Today!</span>
              <span v-else-if="event.daysUntil === 1">Tomorrow</span>
              <span v-else-if="event.daysUntil < 0">{{ Math.abs(event.daysUntil) }} days ago</span>
              <span v-else>in {{ event.daysUntil }} days</span>
            </div>
          </div>
          <div class="timeline-middle">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 20 20"
              fill="currentColor"
              class="h-5 w-5"
            >
              <path
                fill-rule="evenodd"
                d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.857-9.809a.75.75 0 00-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 10-1.06 1.061l2.5 2.5a.75.75 0 001.137-.089l4-5.5z"
                clip-rule="evenodd"
              />
            </svg>
          </div>
          <div class="timeline-end"></div>
        </template>

        <!-- Odd index (1, 3, 5, ...) -->
        <template v-else>
          <div class="timeline-start"></div>
          <div class="timeline-middle">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 20 20"
              fill="currentColor"
              class="h-5 w-5"
            >
              <path
                fill-rule="evenodd"
                d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.857-9.809a.75.75 0 00-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 10-1.06 1.061l2.5 2.5a.75.75 0 001.137-.089l4-5.5z"
                clip-rule="evenodd"
              />
            </svg>
          </div>
          <div class="timeline-end mb-10">
            <time class="font-mono italic">{{ formatDate(event.date) }}</time>
            <div class="text-lg font-black">
              {{ event.displayText }}
              <span v-if="event.age" class="text-md"> turns {{ event.age }} </span>
            </div>
            <div class="text-sm opacity-70">
              {{ event.subtitle || getDateTypeLabel(event.type) }}
            </div>
            <div class="text-xs opacity-50">
              <span v-if="event.daysUntil === 0">Today!</span>
              <span v-else-if="event.daysUntil === 1">Tomorrow</span>
              <span v-else-if="event.daysUntil < 0">{{ Math.abs(event.daysUntil) }} days ago</span>
              <span v-else>in {{ event.daysUntil }} days</span>
            </div>
          </div>
        </template>
        <hr class="bg-[currentColor]" />
      </li>
    </ul>
  </div>
</template>
