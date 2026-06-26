<template>
  <aside class="w-64 bg-slate-900 text-white min-h-screen">
    <div class="p-6 text-center border-b border-slate-700">
      <img
        src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png"
        class="w-20 h-20 rounded-full mx-auto"
      >
      <h2 class="mt-3 font-bold">Denisa Ayu</h2>
      <p class="text-sm text-gray-300">Mahasiswa</p>
    </div>

    <nav class="mt-6 flex flex-col">

      <RouterLink
        to="/"
        class="px-6 py-3 hover:bg-blue-600"
      >
        🏠 Home
      </RouterLink>

      <RouterLink
        to="/about"
        class="px-6 py-3 hover:bg-blue-600"
      >
        👤 About
      </RouterLink>

      <RouterLink
        to="/contact"
        class="px-6 py-3 hover:bg-blue-600"
      >
        📞 Contact
      </RouterLink>

    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>