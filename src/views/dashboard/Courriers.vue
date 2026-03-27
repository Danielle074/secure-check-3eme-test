<template>
  <div class="relative min-h-screen bg-[#f5f9fa] p-6">
    <h2 class="text-2xl font-bold text-[#02739A] mb-6">Gestion des courriers</h2>

    <!-- Boutons -->
    <div class="flex gap-4 mb-6">
      <button
        @click="currentView = 'liste'"
        :class="[
          'px-4 py-2 rounded-lg font-medium transition',
          currentView === 'liste'
            ? 'bg-[#02739A] text-white'
            : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
        ]"
      >
        Liste des courriers
      </button>

      <button
        @click="currentView = 'ajouter'"
        :class="[
          'px-4 py-2 rounded-lg font-medium transition',
          currentView === 'ajouter'
            ? 'bg-[#02739A] text-white'
            : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
        ]"
      >
        Ajouter un courrier
      </button>
    </div>

    <!-- Composants -->
    <ListeCourriers v-if="currentView === 'liste'" />
    <AjouterCourrier v-if="currentView === 'ajouter'" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ListeCourriers from '@/views/dashboard/components/ListeCourrier.vue'
import AjouterCourrier from '@/views/dashboard/components/AjouterCourrier.vue'

const currentView = ref('liste')
</script>
