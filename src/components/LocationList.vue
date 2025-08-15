<template>
<ul class="locations-list">
  <li 
    v-for="loc in locations" 
    :key="loc.id" 
    @click="$emit('select', loc)" 
    class="location-item"
  >
    {{ loc.name }}, {{ loc.country }}
  </li>
</ul>
</template>

<script>
export default {
props: {
  locations: {
    type: Array,
    required: true
  }
}
}
</script>

<style scoped>
.locations-list {
list-style: none;
padding: 0;
margin: 0;
}

.location-item {
padding: 10px 15px;
border-bottom: 1px solid #eee;
cursor: pointer;
transition: background-color 0.2s;
}

.location-item:hover {
background-color: #f5f5f5;
}
</style>
