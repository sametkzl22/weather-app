<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['place-data'])

const searchTerm = reactive({
  query: '',
  timeout: null,
  results: null,
  loading: false,
  error: ''
})

// Open-Meteo uçları (anahtar gerekmez)
const GEO_URL = 'https://geocoding-api.open-meteo.com/v1/search'
const GEO_GET_URL = 'https://geocoding-api.open-meteo.com/v1/get'
const WX_URL = 'https://api.open-meteo.com/v1/forecast'

// Debounce + şehir arama
const handleSearch = () => {
  clearTimeout(searchTerm.timeout)
  searchTerm.timeout = setTimeout(async () => {
    const q = searchTerm.query.trim()
    if (!q) { searchTerm.results = null; return }

    try {
      searchTerm.loading = true
      const url = `${GEO_URL}?name=${encodeURIComponent(q)}&count=5&language=tr`
      const res = await fetch(url)
      if (!res.ok) throw new Error('Geocoding hata')

      const data = await res.json()
      // Open-Meteo sonuçlarını mevcut şablona uydur
      searchTerm.results = (data.results || []).map(r => ({
        id: r.id,                     // GeoNames id
        name: r.name,                 // Şehir adı
        region: r.admin1 || '',       // Bölge/il (WeatherAPI'deki region muadili)
        country: r.country,           // Ülke
        lat: r.latitude,
        lon: r.longitude
      }))
    } catch (e) {
      console.error(e)
      searchTerm.results = []
    } finally {
      searchTerm.loading = false
    }
  }, 500)
}

// Seçilen yer için hava durumu
const getWeather = async (id) => {
  try {
    // Listede varsa oradan al; yoksa tekil sorgu ile getir
    let picked = searchTerm.results?.find(p => p.id === id)
    if (!picked) {
      const res = await fetch(`${GEO_GET_URL}?id=${id}&language=tr`)
      if (!res.ok) throw new Error('Yer detay sorgusu başarısız')
      const d = await res.json()
      const r = d?.results?.[0]
      if (!r) throw new Error('Yer bulunamadı')
      picked = {
        id: r.id, name: r.name, region: r.admin1 || '', country: r.country,
        lat: r.latitude, lon: r.longitude
      }
    }

    const params = new URLSearchParams({
      latitude: picked.lat,
      longitude: picked.lon,
      current: [
        'temperature_2m',
        'relative_humidity_2m',
        'weather_code',
        'wind_speed_10m',
        'wind_direction_10m'
      ].join(','),
      hourly: ['temperature_2m','relative_humidity_2m'].join(','),
      daily: ['temperature_2m_max','temperature_2m_min'].join(','),
      forecast_days: '3',        // Önceki API'de days=3 idi
      timezone: 'auto'           // Yerel saat dönüşümü
    })

    const res = await fetch(`${WX_URL}?${params}`)
    if (!res.ok) throw new Error('Forecast sorgusu başarısız')
    const wx = await res.json()

    // Parent bileşene hem yeri hem forecast'i gönder
    emit('place-data', { place: picked, wx })

    // Temizle
    searchTerm.query = ''
    searchTerm.results = null
  } catch (e) {
    console.error(e)
  }
}
</script>

<template>
  <div>
    <!-- search field -->
    <form>
      <div class="bg-white border border-indigo-600/30 rounded-lg shadow-lg flex items-center">
        <i class="fa-solid fa-magnifying-glass p-2 text-indigo-600"></i>
        <input
          type="text"
          placeholder="Search for a place"
          class="rounded-r-lg p-2 border-0 outline-0 focus:ring-2 focus:ring-indigo-600 ring-inset w-full"
          v-model="searchTerm.query"
          @input="handleSearch"
        />
      </div>
    </form>

    <!-- search suggestions -->
    <div class="bg-white my-2 rounded-lg shadow-lg">
      <div v-if="searchTerm.results !== null">
        <div v-for="place in searchTerm.results" :key="place.id">
          <button
            @click="getWeather(place.id)"
            class="px-3 my-2 hover:text-indigo-600 hover:font-bold w-full text-left"
          >
            {{ place.name }}, {{ place.region }}, {{ place.country }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>