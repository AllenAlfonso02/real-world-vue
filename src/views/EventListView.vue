<script setup>
import EventCard from '@/components/EventCard.vue'
import axios from 'axios'
import { ref, onMounted } from 'vue'

const events = ref(null)

onMounted(() => {
  axios
    .get('https://my-json-server.typicode.com/AllenAlfonso02/real-world-vue/events')
    .then((response) => {
      console.log('events:', response.data)
    })
    .catch((error) => {
      console.log(error)
    })
})
</script>

<template>
  <h1>Events For Good</h1>
  <div class="events">
    <EventCard v-for="event in events" :key="event.id" :event="event" />
  </div>
</template>

<style scoped>
.events {
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>
