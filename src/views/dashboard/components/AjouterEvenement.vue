<template>
  <div>
    <h3 class="text-xl font-semibold text-[#0297B8] mb-4">Créer un Événement</h3>
    <form @submit.prevent="ajouterEvenement" class="grid grid-cols-2 gap-4">
      <div>
        <label class="block mb-2 text-gray-700">Entreprise <span class="text-red-500">*</span></label>
        <input v-model="newEvent.entreprise" type="text" required class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Nom de l'Événement <span class="text-red-500">*</span></label>
        <input v-model="newEvent.nom" type="text" required class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Lieu de l'Événement <span class="text-red-500">*</span></label>
        <input v-model="newEvent.lieu" type="text" required class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Adresse</label>
        <input v-model="newEvent.adresse" type="text" class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Ville</label>
        <select v-model="newEvent.ville" class="w-full border rounded-lg p-2 bg-gray-200">
          <option value="">Sélectionner une ville</option>
          <option>Abidjan</option>
          <option>Paris</option>
          <option>New York</option>
          <option>Tokyo</option>
          <option>Autre...</option>
        </select>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Pays</label>
        <select v-model="newEvent.pays" class="w-full border rounded-lg p-2 bg-gray-200">
          <option value="">Sélectionner un pays</option>
          <option>Côte d'Ivoire</option>
          <option>France</option>
          <option>USA</option>
          <option>Japon</option>
          <option>Autre...</option>
        </select>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Région / État</label>
        <input v-model="newEvent.region" type="text" class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Code Postal</label>
        <input v-model="newEvent.codePostal" type="text" class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Date de l'Événement <span class="text-red-500">*</span></label>
        <input v-model="newEvent.date" type="date" required class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Heure de l'Événement <span class="text-red-500">*</span></label>
        <input v-model="newEvent.heure" type="time" required class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div>
        <label class="block mb-2 text-gray-700">Lien <span class="text-red-500">*</span></label>
        <input v-model="newEvent.lien" type="text" required class="w-full border rounded-lg p-2 bg-gray-200"/>
      </div>
      <div class="col-span-2 flex justify-center mt-4">
        <button type="submit" class="bg-[#0297B8] text-white px-6 py-2 rounded-lg hover:bg-[#02739A] text-center">Soumettre</button>
      </div>
    </form>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const props = defineProps({
  events: Array,
  perPage: Number
})
const emit = defineEmits(['add-event'])

const newEvent = ref({
  entreprise: '', nom: '', lieu: '', adresse: '', ville: '', pays: '', region: '', codePostal: '', date: '', heure: '', lien: ''
})

function ajouterEvenement() {
  const event = {
    ...newEvent.value,
    createdAt: new Date().toISOString().split('T')[0],
    participation: 0,
    qrCode: `https://api.qrserver.com/v1/create-qr-code/?size=80x80&data=${newEvent.value.nom}`,
    selected: false,
    dropdown: false,
  }
  emit('add-event', event)
  Object.keys(newEvent.value).forEach(key => newEvent.value[key] = '')
  alert('✅ Événement créé avec succès !')
}
</script>
