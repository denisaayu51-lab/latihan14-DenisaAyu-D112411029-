<template>
  <Layout>

    <div class="bg-white rounded-xl shadow-lg p-8">

      <h1 class="text-4xl font-bold text-blue-700">
        Selamat Datang 👋
      </h1>

      <p class="mt-4 text-gray-600">
        Website ini dibuat menggunakan Vue 3,
        Vue Router, dan Tailwind CSS.
      </p>

      <div class="grid grid-cols-3 gap-6 mt-10">

        <div class="bg-blue-500 text-white p-6 rounded-lg shadow">
          <h2 class="text-2xl font-bold">Vue 3</h2>
          <p>Framework JavaScript Modern</p>
        </div>

        <div class="bg-green-500 text-white p-6 rounded-lg shadow">
          <h2 class="text-2xl font-bold">Router</h2>
          <p>Navigasi Antar Halaman</p>
        </div>

        <div class="bg-purple-500 text-white p-6 rounded-lg shadow">
          <h2 class="text-2xl font-bold">Tailwind</h2>
          <p>Utility CSS Framework</p>
        </div>

      </div>

    </div>

  </Layout>
</template>

<script setup>
import Layout from '../layouts/Layout.vue'
</script>