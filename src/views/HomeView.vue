<template>
  <main class="container text-white">
    <div class="pt-4 mb-8 relative">
      <input
        type="text"
        v-model="searchQuery"
        @input="getSearchResults"
        placeholder="Search for a city or state"
        class="py-2 px-1 w-full bg-transparent border-b focus:border-secondary focus:outline-none focus:shadow-[0px_1px_0_0_#004E71]"
      />

      <ul v-if="searchResults" class="absolute bg-secondary text-white w-full shadow-md top-[66px]">
        <p v-if="searchError">Sorry, something went wrong</p>
        <p v-if="!searchError && searchResults.length === 0">
          No results match your query, try checking for typos or using complete words.
        </p>
        <template v-else>
          <li
            v-for="result in searchResults"
            :key="result.id"
            @click="previewCity(result)"
            class="p-2 cursor-pointer hover:bg-black/30"
          >
            {{ result.properties.full_address }}
          </li>
        </template>
      </ul>
    </div>

    <div class="flex flex-col gap-4">
      <Suspense>
        <CityList />
        <template #fallback>
          <p>Loading...</p>
        </template>
      </Suspense>
    </div>
  </main>
</template>

<script setup>
import axios from 'axios';
import { ref, Suspense } from 'vue';
import { useRouter } from 'vue-router';
import CityList from '@/components/CityList.vue';

const mapboxAPIKey =
  'pk.eyJ1Ijoiam9obmtvbWFybmlja2kiLCJhIjoiY2t5NjFzODZvMHJkaDJ1bWx6OGVieGxreSJ9.IpojdT3U3NENknF6_WhR2Q';
const router = useRouter();
const searchQuery = ref('');
const queryTimeout = ref(null);
const searchResults = ref(null);
const searchError = ref(null);

const getSearchResults = () => {
  clearTimeout(queryTimeout.value);
  queryTimeout.value = setTimeout(async () => {
    if (searchQuery.value !== '') {
      try {
        const res = await axios.get(
          `https://api.mapbox.com/search/geocode/v6/forward?q=${searchQuery.value}&access_token=${mapboxAPIKey}&type=place&limit=5`,
        );
        searchResults.value = res.data.features;
      } catch (error) {
        searchError.value = error;
      }
      return;
    }
    searchResults.value = null;
  }, 300);
};

const previewCity = (result) => {
  const [city, state] = result.properties.full_address.split(', ');
  router.push({
    name: 'city',
    params: { state: state, city: city },
    query: {
      lat: result.geometry.coordinates[1],
      lng: result.geometry.coordinates[0],
      preview: true,
    },
  });
};
</script>
