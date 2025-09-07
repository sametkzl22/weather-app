<script setup>
const emit = defineEmits(['delete-place'])
const props = defineProps({
  place: { type: Object, required: true }, // {name, region, country, lat, lon}
  wx:    { type: Object, required: true }  // Open-Meteo response
})
const current = props.wx.current || {}
const daily   = props.wx.daily || {}
</script>

<template>
  <div class="rounded-xl border shadow p-4 bg-white">
    <div class="flex items-start justify-between">
      <div>
        <h2 class="text-lg font-semibold">
          {{ place.name }}
          <span v-if="place.region">— {{ place.region }}</span>
          <span class="text-gray-500">({{ place.country }})</span>
        </h2>
        <p class="text-xs text-gray-500 mt-1">
          {{ new Date(current.time).toLocaleString() }}
        </p>
      </div>

      <button
        class="text-red-600 text-sm hover:underline"
        @click="emit('delete-place', place.name)"
      >
        Delete
      </button>
    </div>

    <div class="mt-3 flex items-center justify-between">
      <div class="text-4xl font-bold">
        {{ Math.round(current.temperature_2m) }}°C
      </div>
      <ul class="text-sm text-gray-700 space-y-1 text-right">
        <li>Nem: {{ current.relative_humidity_2m }}%</li>
        <li>Rüzgâr: {{ Math.round(current.wind_speed_10m) }} km/s</li>
        <li>Kod: {{ current.weather_code }}</li>
      </ul>
    </div>

    <div v-if="daily?.time?.length" class="mt-4">
      <table class="w-full">
        <tbody>
          <tr v-for="(d, i) in daily.time.slice(0,3)" :key="d">
            <td class="py-2">
              {{ new Date(d).toLocaleDateString('tr-TR', { weekday: 'long' }) }}
            </td>
            <td class="py-2 text-right">
              {{ Math.round(daily.temperature_2m_max[i]) }} /
              {{ Math.round(daily.temperature_2m_min[i]) }} °C
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
