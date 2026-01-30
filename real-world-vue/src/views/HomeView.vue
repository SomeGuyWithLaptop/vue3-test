<script setup>
import { ref } from 'vue'
import EventCard from '@/components/EventCard.vue';
const events = ref([
  {
    id: 2981739,
    category: 'animal welfare',
    title: 'Cat Adoption Day',
    description: 'Find your new feline furriend at this event',
    location: 'Meow Town',
    date: 'January 30, 2026',
    time: '12:00',
    petsAllowed: true,
    organizer: 'Matt Jacob De Torres'
  },
  {
    id: 127834,
    category: 'food',
    title: 'Community Gardening',
    description: 'Join us as we tend to the community edible plants',
    location: 'Flora City',
    date: 'February 22, 2026',
    time: '10:00',
    petsAllowed: true,
    organizer: 'Fern'
  },
  {
    id: 340892,
    category: 'sustainability',
    title: 'Beach Cleanup',
    description: 'Help pick up trash along the shore',
    location: 'Playa Del Carmen',
    date: 'July 12, 2026',
    time: '11:00',
    petsAllowed: false,
    organizer: 'Ilja Dragunov'
  }
])
</script>

<template>
  <h1>Events for Good</h1>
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
