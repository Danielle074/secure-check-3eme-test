<template>
  <!-- Section : Création d'une carte -->
  <div v-if="activeTab === 'createCard'" class="pr-6 py-6 bg-gray-100 min-h-screen">
    
    <div class="p-6 max-w-4xl mx-auto">
      <h3 class="text-3xl font-semibold text-[#0297B8] mb-6">Créer une Carte</h3>
      <form @submit.prevent="creerCarte" class="grid grid-cols-2 gap-4">
        <div>
          <label class="block mb-2 text-gray-700">
            Prénoms <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.prenoms"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700"> Nom <span class="text-red-500">*</span> </label>
          <input
            v-model="newCard.nom"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700">
            Email <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.email"
            type="email"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700">
            Contact <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.contact"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700">
            Titre <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.titre"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700">
            QR Code <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.qr"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
            placeholder="Généré ou fourni"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700"> Type <span class="text-red-500">*</span> </label>
          <input
            v-model="newCard.type"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700">
            Date d'expiration <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.dateExpiration"
            type="date"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <div>
          <label class="block mb-2 text-gray-700">
            Entreprise <span class="text-red-500">*</span>
          </label>
          <input
            v-model="newCard.entreprise"
            type="text"
            required
            class="w-full border rounded-lg p-2 bg-gray-100"
          />
        </div>

        <!-- Champ fichier -->
        <div class="col-span-2">
          <label class="block mb-2 text-gray-700">Document</label>
          <input
            type="file"
            class="w-full border rounded-lg p-2 bg-gray-100"
            @change="handleFileChange"
          />
        </div>

        <!-- Bouton créer au centre -->
        <div class="col-span-2 flex justify-center mt-6">
          <button
            type="submit"
            class="bg-[#0297B8] text-white px-6 py-2 rounded-lg hover:bg-[#02739A]"
          >
            Créer
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const activeTab = ref('createCard') // Onglet actif

interface NewCard {
  prenoms: string
  nom: string
  email: string
  contact: string
  titre: string
  qr: string
  type: string
  dateExpiration: string
  entreprise: string
  document: File | null
}

const newCard = ref<NewCard>({
  prenoms: '',
  nom: '',
  email: '',
  contact: '',
  titre: '',
  qr: '',
  type: '',
  dateExpiration: '',
  entreprise: '',
  document: null,
})

// Gestion du fichier
function handleFileChange(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0] ?? null
  newCard.value.document = file
}

// Création carte
function creerCarte() {
  console.log('Carte créée :', newCard.value)
  alert('✅ Carte créée avec succès !')

  // Réinitialisation explicite (respecte le type)
  newCard.value = {
    prenoms: '',
    nom: '',
    email: '',
    contact: '',
    titre: '',
    qr: '',
    type: '',
    dateExpiration: '',
    entreprise: '',
    document: null,
  }
}
</script>
