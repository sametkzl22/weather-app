<script setup>
import { ref } from 'vue'
import SearchInput from './components/SearchInput.vue'
import WeatherCard from './components/WeatherCard.vue'

const places = ref([]) // her eleman: { place: {...}, wx: {...} }

const addPlace = (data) => {
  // data => { place: {name,region,country,lat,lon}, wx: {...} }
  // Aynı şehri tekrar eklemeyi önle (ad+ülke ile)
  const key = `${data.place.name}|${data.place.country}`
  const exists = places.value.some(p => `${p.place.name}|${p.place.country}` === key)
  if (!exists) places.value.push(data)
}

const deletePlace = (name) => {
  if (confirm('Are you sure')) {
    // Open-Meteo: p.place.name
    places.value = places.value.filter(p => p.place.name !== name)
  }
}
</script>

<template>
  <main class="p-4 max-w-5xl mx-auto">
    <!-- Date -->
    <div class="text-center mb-6">
      {{
        new Date().toLocaleDateString('en-us', {
          weekday: 'long',
          year: 'numeric',
          month: 'long',
          day: 'numeric'
        })
      }}
    </div>

    <!-- Search -->
    <div class="mb-6">
      <SearchInput @place-data="addPlace" />
    </div>

    <!-- Weather cards -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div v-for="(item, idx) in places" :key="idx">
        <!-- Kartı iki prop ile besliyoruz -->
        <WeatherCard
          :place="item.place"
          :wx="item.wx"
          @delete-place="deletePlace"
        />
      </div>
    </div>

    <!-- Debug (görünmüyorsa geçici aç) -->
    <!-- <pre class="text-xs mt-6">{{ JSON.stringify(places, null, 2) }}</pre> -->
  </main>
</template>
