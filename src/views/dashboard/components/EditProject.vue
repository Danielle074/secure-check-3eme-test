<template>
  <div class="min-h-screen bg-gray-50 p-6">
    <div class="max-w-4xl mx-auto">
      <!-- En-tête -->
      <div class="mb-8">
        <h1 class="text-3xl font-bold text-gray-900 mb-2">Editer un Projet</h1>
        <div class="flex justify-between items-center">
          <p class="text-gray-600">Modifier les informations du projet</p>
          <div class="space-x-2">
            <button class="px-4 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-50 transition-colors">
              Annuler
            </button>
            <button class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors">
              Sauvegarder
            </button>
          </div>
        </div>
      </div>

      <!-- Formulaire -->
      <div class="bg-white rounded-lg shadow-lg p-6">
        <div class="grid grid-cols-2 gap-6 mb-6">
          <!-- Colonne gauche -->
          <div class="space-y-6">
            <!-- Entreprise -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Entreprise
              </label>
              <input
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                value="SCB"
              >
            </div>

            <!-- Titre -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Titre <span class="text-red-500">*</span>
              </label>
              <input
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                value="TANARES"
              >
            </div>

            <!-- Date début -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Date début <span class="text-red-500">*</span>
              </label>
              <input
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                value="27/10/2025"
              >
            </div>

            <!-- Statut -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Statut <span class="text-red-500">*</span>
              </label>
              <select class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
                <option value="planifié" selected>Planifié</option>
                <option value="en-cours">En cours</option>
                <option value="terminé">Terminé</option>
              </select>
            </div>

            <!-- Document -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Document
              </label>
              <div class="flex items-center gap-3">
                <input
                  type="file"
                  class="hidden"
                  id="document-upload"
                  @change="handleFileUpload"
                >
                <label for="document-upload" class="px-4 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-50 transition-colors cursor-pointer">
                  Parcourir...
                </label>
                <span class="text-gray-500 text-sm">{{ selectedFile || 'Aucun fichier sélectionné' }}</span>
              </div>
            </div>
          </div>

          <!-- Colonne droite -->
          <div class="space-y-6">
            <!-- TANARES -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                TANARES
              </label>
              <input
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent bg-gray-50"
                value="TANARES"
                readonly
              >
            </div>

            <!-- Date fin -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Date fin <span class="text-red-500">*</span>
              </label>
              <input
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                value="31/12/2025"
              >
            </div>

            <!-- Progression -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">
                Progression
              </label>
              <div class="flex items-center gap-3">
                <input
                  type="range"
                  min="0"
                  max="100"
                  v-model="progress"
                  class="w-full"
                >
                <span class="text-sm text-gray-700 min-w-12">{{ progress }}%</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Description -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Description :
          </label>
          <textarea
            rows="4"
            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
          >Le TANARES est le Tableau National de Répartition des Spectres et Fréquences de l'Agence Ivoirienne de Gestion des Fréquences</textarea>
        </div>

        <!-- Séparateur -->
        <div class="border-t border-gray-200 my-6"></div>

        <!-- Actions -->
        <div class="flex justify-end space-x-3">
          <button class="px-6 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-50 transition-colors">
            Supprimer
          </button>
          <button class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors">
            Mettre à jour
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const progress = ref(0)
const selectedFile = ref('')

const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    selectedFile.value = file.name
  }
}
</script>

<style scoped>
input[type="range"] {
  -webkit-appearance: none;
  height: 6px;
  background: #e5e7eb;
  border-radius: 3px;
  outline: none;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 18px;
  height: 18px;
  background: #2563eb;
  border-radius: 50%;
  cursor: pointer;
}
</style>
