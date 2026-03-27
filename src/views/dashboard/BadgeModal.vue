<template>
  <div class="fixed inset-0 bg-black bg-opacity-50 flex justify-center items-center z-50">
    <div class="bg-white rounded-2xl shadow-lg p-4 w-96 relative">
      <button @click="$emit('close')" class="absolute top-2 right-2 text-gray-700 hover:text-black text-xl">&times;</button>

      <!-- Cercle Logo -->
      <div class="flex justify-center">
        <div class="w-28 h-28 bg-[#0297B8] rounded-full flex items-center justify-center shadow-md -mt-14">
          <img :src="company.logo" alt="Logo" class="w-20 h-20 object-contain"/>
        </div>
      </div>

      <!-- QR Code -->
      <div class="flex justify-center mt-4">
        <div class="bg-white p-4 rounded-xl">
          <img :src="company.qrCode" alt="QR Code" class="w-40 h-40"/>
        </div>
      </div>

      <!-- Infos -->
      <div class="mt-4 grid grid-cols-2 gap-3 text-sm">
        <div class="flex items-start space-x-2">
          <i class="bx bx-calendar text-xl"></i>
          <div>
            <h3 class="font-bold">Event</h3>
            <p>Déjeuner RHDP DMV</p>
            <p class="text-xs">By Ministre ADOM KACOU LEON</p>
          </div>
        </div>
        <div class="flex items-start space-x-2">
          <i class="bx bx-map text-xl"></i>
          <div>
            <h3 class="font-bold">Location</h3>
            <p>MORTON’S THE STEAKHOUSE</p>
          </div>
        </div>
        <div class="flex items-start space-x-2">
          <i class="bx bx-current-location text-xl"></i>
          <div>
            <h3 class="font-bold">Adresse</h3>
            <p class="text-xs leading-tight">1050 Connecticut Ave NW, Washington DC</p>
          </div>
        </div>
        <div class="flex items-start space-x-2">
          <i class="bx bx-time text-xl"></i>
          <div>
            <h3 class="font-bold">Date</h3>
            <p>11 Octobre 2025</p>
            <p class="text-xs">13h00 - 14h00</p>
          </div>
        </div>
      </div>

      <!-- Boutons partager/capturer -->
      <div class="flex justify-center gap-4 mt-4">
        <button class="bg-[#0297B8] text-black px-6 py-3 rounded-lg flex items-center gap-2 shadow hover:bg-white">
          <i class="bx bx-share-alt"></i> Partager
        </button>
        <button class="bg-[#0297B8] text-black px-6 py-3 rounded-lg flex items-center gap-2 shadow hover:bg-white">
          <i class="bx bx-download"></i> Capturer
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{ company: any }>()
</script>

<style scoped>
@import url('https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css');
</style>
