<template>
  <main class="container mx-auto px-4 py-8">
    <div class="flex flex-col items-center">
      <div class="w-48 h-48 rounded-full overflow-hidden mb-6">
        <img 
          src="/images/avatar.webp" 
          alt="Profile picture" 
          class="w-full h-full object-cover"
        />
      </div>
      <h1 class="text-3xl font-bold mb-4">Welcome to My Profile</h1>
    </div>
    <Timeline />
    <Education />
  </main>
</template>

<script setup lang="ts">
import Timeline from '@/components/TimelineSection.vue';
import Education from '@/components/Education.vue';
// Component logic here if needed
</script>
