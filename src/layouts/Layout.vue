<template>
  <div class="bg-gray-100 min-h-screen">

    <Header />

    <div class="flex">

      <Sidebar />

      <main class="flex-1 p-8">
        <slot />
      </main>

    </div>

  </div>
</template>

<script setup>
import Header from '../components/Header.vue'
import Sidebar from '../components/Sidebar.vue'
</script>