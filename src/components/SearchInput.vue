<template>
    <div class="relative" ref="rootEl">
      <!-- Arama kutusu -->
      <div class="flex items-center gap-2 rounded-2xl bg-white shadow-lg ring-1 ring-black/10 px-3 py-2">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 opacity-60" viewBox="0 0 24 24" fill="none" stroke="currentColor">
          <circle cx="11" cy="11" r="8" stroke-width="2"></circle>
          <path d="M21 21l-4.3-4.3" stroke-width="2" stroke-linecap="round"></path>
        </svg>
  
        <input
          type="text"
          placeholder="Şehir ara… "
          class="w-full bg-transparent px-2 py-2 text-gray-900 placeholder:text-gray-500 focus:outline-none"
          v-model="query"
          @input="onType"
          @keydown.down.prevent="move(1)"
          @keydown.up.prevent="move(-1)"
          @keydown.enter.prevent="onEnter"
          @keydown.esc.prevent="closeDropdown"
        />
  
        <button
          class="shrink-0 rounded-xl bg-indigo-600 px-4 py-2 text-white text-sm font-medium hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 disabled:opacity-60"
          :disabled="loading || !query.trim()"
          @click="submitByText"
        >
          <span v-if="!loading">Search</span>
          <span v-else>Loading…</span>
        </button>
      </div>
  
      <!-- Autocomplete panel -->
      <div
        v-if="open && results.length"
        class="absolute left-0 right-0 mt-2 z-50 rounded-xl bg-white shadow-2xl ring-1 ring-black/10 overflow-hidden"
      >
        <ul class="max-h-64 overflow-auto divide-y divide-black/5">
          <li v-for="(r, idx) in results" :key="r.id || r.latitude + ',' + r.longitude">
            <button
              class="w-full text-left px-4 py-3 focus:outline-none"
              :class="idx === activeIndex ? 'bg-indigo-50' : 'bg-white hover:bg-slate-50'"
              @click="selectResult(r)"
              @mousemove="activeIndex = idx"
            >
              <div class="text-sm font-medium text-gray-900">
                {{ r.name }}
                <span v-if="r.admin1" class="font-normal text-gray-600">— {{ r.admin1 }}</span>
              </div>
              <div class="text-xs text-gray-500">
                {{ r.country }} <span v-if="r.admin2">• {{ r.admin2 }}</span>
              </div>
            </button>
          </li>
        </ul>
      </div>
  
      <!-- Öneri bar (dropdown kapalıyken göster) -->
      <div v-if="!open" class="mt-3 rounded-xl bg-black/20 backdrop-blur-sm ring-1 ring-white/20 px-3 py-2 relative z-40">
        <div class="flex flex-wrap items-center justify-center gap-2">
          <span class="text-xs text-white/90">Örnekler:</span>
          <button v-for="s in samples" :key="s"
            class="text-xs rounded-full px-3 py-1 bg-indigo-600 hover:bg-indigo-700 text-white ring-1 ring-white/10"
            @click="query=s; submitByText()">
            {{ s }}
          </button>
        </div>
      </div>
  
      <!-- Hata mesajı -->
      <p v-if="error" class="mt-2 text-xs text-red-200 text-center">
        {{ error }}
      </p>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted, onBeforeUnmount } from 'vue'
  
  const emit = defineEmits(['place-data'])
  
  const rootEl = ref(null)
  const query = ref('')
  const loading = ref(false)
  const error = ref('')
  const results = ref([])
  const open = ref(false)
  const activeIndex = ref(-1)
  
  const samples = ['İstanbul', 'London', 'Paris', 'Ankara', 'New York', 'Tokyo', 'Berlin', 'Sydney']
  
  let debounceTimer
  
  const onType = () => {
    clearTimeout(debounceTimer)
    const q = query.value.trim()
    if (!q) {
      results.value = []
      open.value = false
      activeIndex.value = -1
      return
    }
    debounceTimer = setTimeout(() => searchGeo(q), 300)
  }
  
  async function searchGeo(q) {
    error.value = ''
    try {
      const res = await fetch(
        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(q)}&count=8&language=tr&format=json`
      )
      const data = await res.json()
      results.value = data?.results || []
      open.value = results.value.length > 0
      activeIndex.value = results.value.length ? 0 : -1
    } catch (e) {
      error.value = 'Konumlar alınamadı'
      results.value = []
      open.value = false
      activeIndex.value = -1
    }
  }
  
  function move(step) {
    if (!open.value || !results.value.length) return
    const n = results.value.length
    activeIndex.value = (activeIndex.value + step + n) % n
  }
  
  function onEnter() {
    if (open.value && results.value.length && activeIndex.value >= 0) {
      selectResult(results.value[activeIndex.value])
    } else {
      submitByText()
    }
  }
  
  function closeDropdown() {
    open.value = false
    activeIndex.value = -1
  }
  
  function handleClickOutside(e) {
    if (rootEl.value && !rootEl.value.contains(e.target)) {
      closeDropdown()
    }
  }
  
  onMounted(() => {
    document.addEventListener('click', handleClickOutside, true)
  })
  onBeforeUnmount(() => {
    document.removeEventListener('click', handleClickOutside, true)
  })
  
  async function selectResult(r) {
    closeDropdown()
    await fetchAndEmit(r)
    query.value = ''
  }
  
  async function submitByText() {
    // Kullanıcı Enter’a bastı veya butona tıkladı → eğer listede aktif seçim varsa onu kullan
    if (open.value && results.value.length && activeIndex.value >= 0) {
      return selectResult(results.value[activeIndex.value])
    }
    const q = query.value.trim()
    if (!q) return
    // Yazıyı doğrudan ara: ilk sonucu al
    try {
      const res = await fetch(
        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(q)}&count=1&language=tr&format=json`
      )
      const data = await res.json()
      if (!data?.results?.length) {
        error.value = 'Şehir bulunamadı'
        return
      }
      await selectResult(data.results[0])
    } catch {
      error.value = 'Arama başarısız'
    }
  }
  
  async function fetchAndEmit(g) {
    loading.value = true
    error.value = ''
    try {
      const meteoRes = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${g.latitude}&longitude=${g.longitude}&current=temperature_2m,relative_humidity_2m,pressure_msl,wind_speed_10m,weather_code`
      )
      const meteo = await meteoRes.json()
      const cur = meteo?.current ?? {}
      const placeObj = {
        location: {
          name: g.name,
          country: g.country
        },
        current: {
          temperature_2m: cur.temperature_2m,
          relative_humidity_2m: cur.relative_humidity_2m,
          pressure_mb: Math.round(cur.pressure_msl ?? 0),
          wind_speed_10m: cur.wind_speed_10m,
          wind_kph: Math.round((cur.wind_speed_10m ?? 0) * 3.6),
          weather_code: cur.weather_code,
          feelslike_c: cur.temperature_2m
        }
      }
      emit('place-data', placeObj)
    } catch (e) {
      error.value = 'Hava verisi alınamadı'
    } finally {
      loading.value = false
    }
  }
  </script>
  