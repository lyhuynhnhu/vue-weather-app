<template></template>

<script setup>
import axios from 'axios';
import { useRoute } from 'vue-router';

const route = useRoute();
const getWeatherData = async () => {
  try {
    const res = await axios.get(
      `https://api.openweathermap.org/data/3.0/onecall?lat=${route.query.lat}&lon=${route.query.lng}&appid=6bcf0beb8e4b51ffe9a44453e149d75a&units=imperial`,
    );

    // calc current date & time
    const localOffset = new Date().getTimezoneOffset() * 60000;
    const utc = res.data.current.dt * 1000 + localOffset;
    res.data.currentTime = utc + res.data.timezone_offset * 1000;

    // calc hourly weather offset
    res.data.hourly.forEach((hour) => {
      const utc = hour.dt * 1000 + localOffset;
      hour.currentTime = utc + res.data.timezone_offset * 1000;
    });

    return res.data;
  } catch (error) {}
};

const weatherData = await getWeatherData();

console.log(weatherData);
</script>
