<template>
  <div class="p-6 bg-gray-100 min-h-screen">
    <div class="flex flex-col md:flex-row items-center justify-between mb-6 gap-4">
      <!-- boutons -->
      <div class="flex gap-4">
        <button @click="activeTab='scannerQRCode'" :class="btnClass('scannerQRCode')">Scanner un code</button>
        <button @click="activeTab='qrManuel'" :class="btnClass('qrManuel')">QR Code manuel</button>
        <button @click="activeTab='listeQRCode'" :class="btnClass('listeQRCode')">Liste QR code</button>
        <button @click="activeTab='creerQRCode'" :class="btnClass('creerQRCode')">Créer QR code</button>
      </div>
    </div>

    <!-- Contenu conditionnel -->
    <ScannerQRCode v-if="activeTab==='scannerQRCode'" />
    <QRManuel v-if="activeTab==='qrManuel'" />
    <ListeQRCode v-if="activeTab==='listeQRCode'" />
    <CreerQRCode v-if="activeTab==='creerQRCode'" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ScannerQRCode from "@/views/dashboard/components/ScannerQRCode.vue";
import QRManuel from "@/views/dashboard/components/QRManuel.vue";
import ListeQRCode from "@/views/dashboard/components/ListeQRCode.vue";
import CreerQRCode from "@/views/dashboard/components/CreerQRCode.vue";


const activeTab = ref('listeQRCode')

function btnClass(tab: string) {
  return activeTab.value === tab
    ? 'bg-[#0297B8] text-white px-3 py-2 rounded-lg font-semibold hover:bg-[#0297B8] hover:text-white transition'
    : 'border-2 border-[#0297B8] text-[#0297B8] px-3 py-2 rounded-lg font-semibold hover:bg-[#0297B8] hover:text-white transition'
}
</script>
