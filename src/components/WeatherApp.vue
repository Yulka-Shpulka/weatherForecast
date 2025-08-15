<template>
<div class="weather-app">
  <h1>Прогноз погоды</h1>
  
  <div class="search-container">
    <input
      v-model="query"
      @keyup.enter="searchLocations"
      placeholder="Введите город..."
      class="search-input"
    />
    <button @click="searchLocations" class="search-button">Поиск</button>
  </div>

  <div v-if="locations.length" class="locations-container">
    <h2>Выберите местоположение:</h2>
    <LocationList :locations="locations" @select="getWeather" />
  </div>

  <div v-if="weather" class="weather-container">
    <div class="current-weather">
      <h2>Погода в {{ selectedLocation.name }}</h2>
      <div class="current-temp">{{ currentTemp }}°C</div>
      <div class="weather-meta">
        <span>Обновлено: {{ formatTime(weather.current_weather.time) }}</span>
      </div>
    </div>

    <h3>Прогноз на 24 часа</h3>
    <div class="chart-container">
      <canvas ref="weatherChart"></canvas>
    </div>
    
    <div class="hourly-forecast">
      <div 
        v-for="(t, idx) in filteredHours"
        :key="t"
        class="hour-item"
        :style="{ backgroundColor: getTempColor(weather.hourly.temperature_2m[idx]) }"
      >
        <div class="hour-time">{{ formatHour(t) }}</div>
        <div class="hour-temp">{{ weather.hourly.temperature_2m[idx] }}°C</div>
      </div>
    </div>
  </div>
</div>
</template>

<script>
import { Chart, registerables } from 'chart.js';
import LocationList from './LocationList.vue';
Chart.register(...registerables);

export default {
components: { LocationList },
data() {
  return {
    query: "",
    locations: [],
    weather: null,
    selectedLocation: null,
    currentTemp: null,
    weatherChart: null
  };
},
computed: {
  filteredHours() {
    if (!this.weather) return [];
    return this.weather.hourly.time.slice(0, 24);
  }
},
methods: {
  async searchLocations() {
    if (!this.query) return;

    try {
      const res = await fetch(
        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(
          this.query
        )}&count=10&language=ru&format=json`
      );
      const data = await res.json();

      const results = data.results || [];
      this.locations = this.filterLocations(results);
    } catch (error) {
      console.error("Ошибка поиска:", error);
    }
  },

  filterLocations(results) {
    const exactMatches = results.filter(
      loc => loc.name.toLowerCase() === this.query.trim().toLowerCase()
    );

    let filtered = exactMatches.length ? exactMatches : results.slice(0, 5);

    const unique = [];
    const seen = new Set();
    filtered.forEach(loc => {
      const key = `${loc.name}_${loc.country}`;
      if (!seen.has(key)) {
        seen.add(key);
        unique.push(loc);
      }
    });

    return unique;
  },

  async getWeather(location) {
    try {
      this.selectedLocation = location;

      const today = new Date();
      const startDate = today.toISOString().split("T")[0];
      const endDate = startDate;

      const res = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${location.latitude}&longitude=${location.longitude}&hourly=temperature_2m&current_weather=true&start_date=${startDate}&end_date=${endDate}&timezone=auto`
      );
      const data = await res.json();

      this.weather = data;
      this.currentTemp = data.current_weather.temperature;

      this.$nextTick(() => {
        this.renderChart();
      });
    } catch (error) {
      console.error("Ошибка получения погоды:", error);
    }
  },

  formatTime(timeString) {
    const date = new Date(timeString);
    return date.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", timeZoneName: 'short' });
  },

  formatHour(timeString) {
    const date = new Date(timeString);
    return date.toLocaleTimeString([], { hour: "2-digit" });
  },

  getTempColor(temp) {
    const minTemp = Math.min(...this.weather.hourly.temperature_2m.slice(0, 24));
    const maxTemp = Math.max(...this.weather.hourly.temperature_2m.slice(0, 24));
    const range = maxTemp - minTemp;

    if (range === 0) return 'hsl(200, 80%, 50%)';

    const ratio = (temp - minTemp) / range;
    const hue = 200 - (ratio * 140);
    return `hsl(${hue}, 80%, 70%)`;
  },

  renderChart() {
    if (this.weatherChart) this.weatherChart.destroy();

    const ctx = this.$refs.weatherChart.getContext('2d');
    const hours = this.filteredHours.map(t => this.formatHour(t));
    const temps = this.weather.hourly.temperature_2m.slice(0, 24);

    this.weatherChart = new Chart(ctx, {
      type: 'line',
      data: {
        labels: hours,
        datasets: [{
          label: 'Температура (°C)',
          data: temps,
          borderColor: 'rgba(75, 192, 192, 1)',
          backgroundColor: 'rgba(75, 192, 192, 0.2)',
          tension: 0.4,
          fill: true
        }]
      },
      options: {
        responsive: true,
        plugins: {
          legend: { position: 'top' },
          tooltip: { callbacks: { label: ctx => `${ctx.parsed.y}°C` } }
        },
        scales: {
          y: { title: { display: true, text: 'Температура (°C)' } },
          x: { title: { display: true, text: 'Время' } }
        }
      }
    });
  }
},
beforeUnmount() {
  if (this.weatherChart) this.weatherChart.destroy();
}
};
</script>

<style scoped>
.weather-app { max-width: 800px; margin: 0 auto; padding: 20px; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; color: #333; }

.search-container { display: flex; gap: 10px; margin-bottom: 20px; }

.search-input { flex: 1; padding: 10px 15px; border: 1px solid #ddd; border-radius: 4px; font-size: 16px; }

.search-button { padding: 10px 20px; border: none; background: #007BFF; color: white; border-radius: 4px; cursor: pointer; }

.search-button:hover { background: #0056b3; }

.locations-container { margin-bottom: 30px; }

.current-weather { text-align: center; margin-bottom: 20px; }

.current-temp { font-size: 48px; font-weight: bold; }

.weather-meta { font-size: 14px; color: #666; }

.hourly-forecast { display: flex; overflow-x: auto; padding: 10px 0; gap: 10px; }

.hour-item { padding: 10px; border-radius: 6px; min-width: 60px; text-align: center; color: #000; font-weight: bold; }
</style>
