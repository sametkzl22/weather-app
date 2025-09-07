<template>
    <div
      class="relative z-0 overflow-hidden rounded-2xl p-6 shadow-xl backdrop-blur-lg bg-white/15 ring-1 ring-white/20 hover:scale-[1.02] transition-transform duration-300"
    >
      <!-- Üst başlık -->
      <div class="flex items-start justify-between gap-4">
        <div>
          <h2 class="text-xl font-semibold leading-tight">
            {{ name }}
          </h2>
          <p class="text-sm opacity-80 -mt-0.5">
            {{ countryOrRegion }}
          </p>
        </div>
  
        <button
          @click="$emit('delete')"
          class="inline-flex items-center rounded-xl px-3 py-1.5 text-sm font-medium bg-red-500/90 hover:bg-red-600 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-red-400"
        >
          Remove
        </button>
      </div>
  
      <!-- İçerik -->
      <div class="mt-6 grid grid-cols-2 items-center gap-4">
        <div>
          <div class="text-5xl font-bold leading-none">
            <span>{{ Math.round(tempC) }}</span><span class="text-2xl align-top">°C</span>
          </div>
          <p class="mt-1 text-sm opacity-90">
            {{ description }}
          </p>
          <p class="mt-1 text-xs opacity-75">
            Feels like {{ Math.round(feelsLikeC) }}°C
          </p>
        </div>
  
        <div class="flex items-center justify-end">
          <img
            v-if="iconUrl"
            :src="iconUrl"
            class="h-16 w-16 opacity-95"
            alt="weather icon"
          />
        </div>
      </div>
  
      <!-- Alt bilgiler -->
      <div class="mt-6 grid grid-cols-3 gap-2 text-sm">
        <div class="rounded-xl bg-black/10 px-3 py-2">
          <div class="opacity-70">Wind</div>
          <div class="font-medium">{{ windKph }} km/h</div>
        </div>
        <div class="rounded-xl bg-black/10 px-3 py-2">
          <div class="opacity-70">Humidity</div>
          <div class="font-medium">{{ humidity }}%</div>
        </div>
        <div class="rounded-xl bg-black/10 px-3 py-2">
          <div class="opacity-70">Pressure</div>
          <div class="font-medium">{{ pressure }} hPa</div>
        </div>
      </div>
  
      <!-- Dekoratif gradient -->
      <div class="pointer-events-none absolute -right-16 -top-16 h-40 w-40 rounded-full bg-gradient-to-br from-yellow-300/40 to-rose-400/40 blur-2xl"></div>
    </div>
  </template>
  
  <script setup>
  import { computed } from 'vue'
  
  const props = defineProps({
    data: { type: Object, required: true }
  })
  
  const read = (obj, paths, fallback = undefined) => {
    for (const p of paths) {
      try {
        const v = p.split('.').reduce((o, k) => (o == null ? o : o[k]), obj)
        if (v !== undefined && v !== null) return v
      } catch {}
    }
    return fallback
  }
  
  // İsim/konum
  const name = computed(() =>
    read(props.data, ['location.name', 'location', 'place', 'city', 'resolvedAddress'], 'Unknown')
  )
  const countryOrRegion = computed(() =>
    read(props.data, ['location.country', 'country', 'region', 'location.region'], '')
  )
  
  // Sıcaklık °C
  const tempC = computed(() =>
    Number(read(props.data, ['current.temp_c', 'main.temp', 'current.temperature_2m'], 0))
  )
  
  // Hissedilen °C
  const feelsLikeC = computed(() =>
    Number(read(props.data, ['current.feelslike_c', 'main.feels_like', 'current.temperature_2m'], tempC.value))
  )
  
  // Açıklama
  const description = computed(() =>
    read(props.data, [
      'current.condition.text',          // WeatherAPI
      'weather[0].description',          // OpenWeather
      'current.weather_descriptions.0',  // WeatherStack
      'current.weather_code'             // Open-Meteo (kod)
    ], '—')
  )
  
  // İkon
  const iconUrl = computed(() =>
    read(props.data, ['current.condition.icon', 'weather[0].iconUrl', 'current.icon'], null)
  )
  
  // Rüzgar, nem, basınç
  const windKph = computed(() =>
    Number(
      read(
        props.data,
        ['current.wind_kph', 'wind.speed', 'current.wind_speed', 'current.wind_kph'],
        Math.round((read(props.data, ['current.wind_speed_10m'], 0)) * 3.6) // m/s → km/h fallback
      )
    )
  )
  const humidity = computed(() =>
    Number(read(props.data, ['current.humidity', 'main.humidity', 'current.relative_humidity_2m'], 0))
  )
  const pressure = computed(() =>
    Number(read(props.data, ['current.pressure_mb', 'main.pressure'], 0))
  )
  </script>
  