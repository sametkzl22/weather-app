<script setup>
import { ref } from 'vue'
import SearchInput from './components/SearchInput.vue'
import WeatherCard from './components/WeatherCard.vue'

const places = ref([])

const addPlace = (data) => {
  const id = `${data?.location?.name ?? ''}-${data?.location?.country ?? ''}`
  const exists = places.value.some(
    (p) => `${p?.location?.name ?? ''}-${p?.location?.country ?? ''}` === id
  )
  if (!exists) places.value.push(data)
}

const deletePlaceByIndex = (i) => {
  if (confirm('Are you sure?')) places.value.splice(i, 1)
}
</script>

<template>
  <!-- Gradient body'de; burada sadece layout -->
  <main class="min-h-dvh p-6">
    <!-- Tarih -->
    <div class="text-center mb-8 text-xl font-semibold tracking-wide">
      {{
        new Date().toLocaleDateString('en-US', {
          weekday: 'long',
          year: 'numeric',
          month: 'long',
          day: 'numeric'
        })
      }}
    </div>

    <!-- Search (üstte dursun) -->
    <div class="max-w-md mx-auto mb-10 relative z-50 isolate">
      <SearchInput @place-data="addPlace" />
    </div>

    <!-- Weather cards -->
    <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3 relative z-0">
      <WeatherCard
        v-for="(place, i) in places"
        :key="place?.location?.name ?? i"
        :data="place"
        @delete="deletePlaceByIndex(i)"
      />
    </div>
  </main>
</template>
