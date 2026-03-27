<template>
  <div class="min-h-screen bg-gradient-to-b from-gray-100 to-gray-200 text-gray-800 p-6">
    <div class="max-w-7xl mx-auto">
      <!-- Titre et bouton soumission -->
      <div class="flex items-center justify-between mb-6">
        <h2 class="text-2xl md:text-3xl font-bold">
          📄 Liste des Documents
        </h2>
        <button
          @click="showAdd = true"
          class="bg-white px-4 py-2 shadow rounded-lg flex items-center gap-2 hover:bg-gray-50"
        >
          <span class="text-xl font-bold">+</span>
          Soumettre un document
        </button>
      </div>

      <!-- Barre de recherche -->
      <div class="mb-4">
        <input
          v-model="search"
          type="text"
          placeholder="🔍 Rechercher par titre, entreprise, statut"
          class="w-full md:w-1/2 px-4 py-2 border rounded-lg focus:ring focus:ring-blue-200 outline-none"
        />
      </div>

      <!-- Tableau des documents -->
      <div class="bg-white shadow-md rounded-lg overflow-x-auto">
        <table class="w-full border-collapse">
          <thead class="bg-gray-100">
            <tr>
              <th class="p-3 text-left">Date Emission</th>
              <th class="p-3 text-left">Compagnie</th>
              <th class="p-3 text-left">Emetteur</th>
              <th class="p-3 text-left">Titre</th>
              <th class="p-3 text-left">Status Superviseur</th>
              <th class="p-3 text-left">Date Approbation</th>
              <th class="p-3 text-left">Approuvé par</th>
              <th class="p-3 text-left">Status Approbation</th>
              <th class="p-3 text-center">Aperçu</th>
              <th class="p-3 text-center">Éditer</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="(doc, index) in filteredDocs"
              :key="index"
              class="border-t hover:bg-gray-50"
            >
              <td class="p-3">{{ doc.dateEmission }}</td>
              <td class="p-3">{{ doc.compagnie }}</td>
              <td class="p-3">{{ doc.emetteur }}</td>
              <td class="p-3">{{ doc.titre }}</td>
              <td class="p-3" v-html="doc.statusSuperviseur"></td>
              <td class="p-3">{{ doc.dateApprobation }}</td>
              <td class="p-3">{{ doc.approuvePar }}</td>
              <td class="p-3" v-html="doc.statusApprobation"></td>
              <td class="p-3 text-center">
                <button
                  @click="showPreview = true"
                  class="text-gray-500 hover:text-blue-600"
                >
                  📎
                </button>
              </td>
              <td class="p-3 text-center">
                <button
                  @click="showEdit = true"
                  class="text-gray-500 hover:text-yellow-600"
                >
                  ✏️
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Aperçu du document -->
    <div
      v-if="showPreview"
      class="fixed inset-0 flex items-center justify-center bg-black/40 z-50"
    >
      <div class="bg-white rounded-lg w-[90%] md:w-[70%] p-4 relative">
        <div class="flex justify-between items-center border-b pb-3 mb-4">
          <h3 class="text-lg font-bold">🧾 Aperçu du Document</h3>
          <button @click="showPreview = false" class="text-gray-500 text-xl">
            ✖
          </button>
        </div>
        <div class="flex justify-center mb-4">
          <img
            src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Orange_logo.svg"
            alt="Orange Money"
            class="h-10"
          />
        </div>
        <div class="border-2 border-orange-400 text-center py-4 text-orange-600 font-bold text-xl rounded">
          PAIEMENT DE SALAIRE
        </div>
        <div class="flex justify-center mt-6 gap-4">
          <button
            @click="showPreview = false"
            class="bg-red-500 text-white px-6 py-2 rounded-lg hover:bg-red-600"
          >
            Annuler
          </button>
          <button
            @click="showPreview = false"
            class="bg-green-600 text-white px-6 py-2 rounded-lg hover:bg-green-700"
          >
            Approuver
          </button>
        </div>
      </div>
    </div>

    <!-- Formulaire d’édition -->
    <div
      v-if="showEdit"
      class="fixed inset-0 flex items-center justify-center bg-black/40 z-50"
    >
      <div class="bg-white rounded-xl p-8 w-[90%] md:w-[60%]">
        <h3 class="text-2xl font-bold mb-6 text-center">
          ✏️ Éditer un document
        </h3>
        <form class="space-y-6">
          <div class="grid md:grid-cols-2 gap-4">
            <div>
              <label class="font-semibold">Entreprise destinataire :</label>
              <input
                type="text"
                placeholder="Ex: SCB"
                class="w-full border rounded-lg px-3 py-2 mt-1 outline-none"
              />
            </div>
            <div>
              <label class="font-semibold">Titre :</label>
              <input
                type="text"
                placeholder="Permission RE"
                class="w-full border rounded-lg px-3 py-2 mt-1 outline-none"
              />
            </div>
          </div>

          <div>
            <label class="font-semibold">Document :</label>
            <input
              type="file"
              class="w-full border rounded-lg px-3 py-2 mt-1"
            />
          </div>

          <div>
            <label class="font-semibold">Description :</label>
            <textarea
              rows="3"
              placeholder="permission"
              class="w-full border rounded-lg px-3 py-2 mt-1 outline-none"
            ></textarea>
          </div>

          <div class="flex justify-center gap-4">
            <button
              type="button"
              class="bg-black text-white font-semibold px-8 py-2 rounded-lg"
              @click="showEdit = false"
            >
              Soumettre
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Formulaire de Soumission -->
    <div
      v-if="showAdd"
      class="fixed inset-0 flex items-center justify-center bg-black/40 z-50"
    >
      <div class="bg-white rounded-xl p-8 w-[90%] md:w-[60%]">
        <h3 class="text-2xl font-bold mb-6 text-center">
          📝 Soumettre un document
        </h3>
        <form class="space-y-6" @submit.prevent="addDocument">
          <div class="grid md:grid-cols-2 gap-4">
            <div>
              <label class="font-semibold">Entreprise destinataire :</label>
              <input
                v-model="newDoc.compagnie"
                type="text"
                placeholder="Ex: SCB"
                class="w-full border rounded-lg px-3 py-2 mt-1 outline-none"
              />
            </div>
            <div>
              <label class="font-semibold">Titre :</label>
              <input
                v-model="newDoc.titre"
                type="text"
                placeholder="Permission RE"
                class="w-full border rounded-lg px-3 py-2 mt-1 outline-none"
              />
            </div>
          </div>

          <div>
            <label class="font-semibold">Document :</label>
            <input type="file" class="w-full border rounded-lg px-3 py-2 mt-1" />
          </div>

          <div>
            <label class="font-semibold">Description :</label>
            <textarea
              v-model="newDoc.description"
              rows="3"
              placeholder="Permission"
              class="w-full border rounded-lg px-3 py-2 mt-1 outline-none"
            ></textarea>
          </div>

          <div class="flex justify-center gap-4">
            <button
              type="button"
              class="bg-red-500 text-white font-semibold px-8 py-2 rounded-lg"
              @click="showAdd = false"
            >
              ✖ Annuler
            </button>
            <button
              type="submit"
              class="bg-green-600 text-white font-semibold px-8 py-2 rounded-lg hover:bg-green-700"
            >
              ✅ Soumettre
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

const showAdd = ref(false);
const showPreview = ref(false);
const showEdit = ref(false);
const search = ref("");

const documents = ref([
  {
    dateEmission: "22/10/2025",
    compagnie: "SCB",
    emetteur: "Front Desk",
    titre: "Permission RE",
    statusSuperviseur: "✅ Validé",
    dateApprobation: "22/10/2025",
    approuvePar: "DG Manager",
    statusApprobation: "✅ Validé",
  },
  {
    dateEmission: "22/10/2025",
    compagnie: "SCB",
    emetteur: "Front Desk",
    titre: "Permission",
    statusSuperviseur: "⏳ En attente",
    dateApprobation: "22/10/2025",
    approuvePar: "DG Manager",
    statusApprobation: "✅ Validé",
  },
  {
    dateEmission: "22/10/2025",
    compagnie: "SCB",
    emetteur: "Employee Admin",
    titre: "Demande de congés annuels",
    statusSuperviseur: "✅ Validé",
    dateApprobation: "22/10/2025",
    approuvePar: "Employee Admin",
    statusApprobation: "❌ Refusé",
  },
]);

const newDoc = ref({ compagnie: "", titre: "", description: "" });

const addDocument = () => {
  documents.value.push({
    dateEmission: new Date().toLocaleDateString(),
    compagnie: newDoc.value.compagnie,
    emetteur: "Utilisateur",
    titre: newDoc.value.titre,
    statusSuperviseur: "⏳ En attente",
    dateApprobation: "-",
    approuvePar: "-",
    statusApprobation: "⏳ En attente",
  });
  newDoc.value = { compagnie: "", titre: "", description: "" };
  showAdd.value = false;
};

const filteredDocs = computed(() => {
  return documents.value.filter((d) =>
    Object.values(d).some((val) =>
      val.toLowerCase().includes(search.value.toLowerCase())
    )
  );
});
</script>
