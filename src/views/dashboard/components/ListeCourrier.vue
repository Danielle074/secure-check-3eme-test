<template>
  <div>
    <!-- ===== LISTE ===== -->
    <div v-if="!courrierSelectionne" class="bg-white rounded-lg shadow p-4">
      <table class="min-w-full text-left border border-gray-200">
        <thead class="bg-[#02739A] text-white">
          <tr>
            <th class="px-4 py-2">ID</th>
            <th class="px-4 py-2">Objet</th>
            <th class="px-4 py-2">Destinateur</th>
            <th class="px-4 py-2">Contact</th>
            <th class="px-4 py-2">Date</th>
            <th class="px-4 py-2">Destinataire</th>
            <th class="px-4 py-2">Statut</th>
            <th class="px-4 py-2">Aperçu</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="courrier in courriers"
            :key="courrier.id"
            class="border-b hover:bg-gray-50"
          >
            <td class="px-4 py-2">{{ courrier.id }}</td>
            <td class="px-4 py-2">{{ courrier.objet }}</td>
            <td class="px-4 py-2">{{ courrier.destinateur }}</td>
            <td class="px-4 py-2">{{ courrier.contact }}</td>
            <td class="px-4 py-2">{{ courrier.date }}</td>
            <td class="px-4 py-2">{{ courrier.destinataire }}</td>
            <td class="px-4 py-2">
              <span
                :class="courrier.statut === 'En attente' ? 'text-yellow-500' : 'text-green-600'"
              >
                {{ courrier.statut }}
              </span>
            </td>
            <td
              class="px-4 py-2 text-[#02739A] cursor-pointer hover:underline"
              @click="voirCourrier(courrier)"
            >
              Voir
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- ===== APERÇU ===== -->
    <div v-else class="bg-white rounded-lg shadow p-10 relative">
      <button
        @click="retourListe"
        class="absolute top-4 left-4 flex items-center gap-2 text-[#02739A] hover:text-[#015d7a] text-lg font-semibold"
      >
        ← <span>Retour</span>
      </button>

      <div class="text-gray-700 leading-relaxed mt-10">
        <p class="text-right mb-4">{{ courrierSelectionne.date }}</p>
        <div>
          <p><strong>{{ courrierSelectionne.destinateur }}</strong></p>
          <p>{{ courrierSelectionne.contact }}</p>
          <p>{{ courrierSelectionne.adresse || 'Abidjan, Côte d’Ivoire' }}</p>
        </div>

        <p class="mt-8"><strong>À :</strong><br />{{ courrierSelectionne.destinataire }}</p>

        <h3 class="text-lg font-semibold mt-8 mb-4 underline text-[#02739A]">
          Objet : {{ courrierSelectionne.objet }}
        </h3>

        <p class="text-justify">
          Cher(e) {{ courrierSelectionne.destinataire }},<br /><br />
          Je me permets de vous adresser ce courrier afin d’attirer votre attention sur l’objet mentionné ci-dessus.
          Nous espérons pouvoir bénéficier de votre considération à ce sujet et restons à votre disposition pour tout complément d’information.
          <br /><br />
          Dans l’attente de votre retour, je vous prie d’agréer,
          {{ courrierSelectionne.destinataire }}, l’expression de mes salutations distinguées.
        </p>

        <p class="mt-10 font-semibold">
          Cordialement,<br />
          {{ courrierSelectionne.destinateur }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Courrier {
  id: number
  objet: string
  destinateur: string
  contact: string
  date: string
  destinataire: string
  statut: string
}

const courrierSelectionne = ref<Courrier | null>(null)
const courriers = ref(
  Array.from({ length: 10 }, (_, i) => ({
    id: i + 1,
    objet: 'Demande de rendez-vous',
    destinateur: 'Entreprise ' + (i + 1),
    contact: '07 00 00 0' + (i + 1),
    date: '2025-10-' + (10 + i),
    destinataire: 'Monsieur Dupont',
    statut: i % 2 === 0 ? 'En attente' : 'Validé',
  }))
)

const voirCourrier = (courrier: any) => {
  courrierSelectionne.value = courrier
}
const retourListe = () => {
  courrierSelectionne.value = null
}
</script>
