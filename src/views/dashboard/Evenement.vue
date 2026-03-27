<template>
  <div class="p-6 bg-gray-100 min-h-screen">
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold text-gray-800">Gestion des Événements</h2>
      <div class="space-x-4">
        <button @click="activeTab = 'create'" :class="btnClass('create')">
          Créer un Événement
        </button>
        <button @click="activeTab = 'list'" :class="btnClass('list')">Liste des Événements</button>
      </div>
    </div>

    <!-- Onglets -->
    <AjouterEvenement v-if="activeTab === 'create'" :events="events" @add-event="handleAddEvent" />
    <ListeEvenement
      v-if="activeTab === 'list'"
      :events="events"
      :perPage="perPage"
      :currentPage="currentPage"
      @edit-event="modifierEvent"
      @delete-event="supprimerEvent"
      @view-participants="voirParticipants"
    />

    <!-- Page des participants -->
    <ParticipantsPage
      v-if="showParticipants"
      :eventName="selectedEvent?.nom || ''"
      @close="showParticipants = false"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import AjouterEvenement from "./components/AjouterEvenement.vue";
import ListeEvenement from "./components/ListeEvenement.vue";

const activeTab = ref("create");
const perPage = ref(5);
const currentPage = ref(1);
const events = ref([{ nom: "Forum Digital" }, { nom: "Conférence Élite" }]);

const selectedEvent = ref<any>(null);
const showParticipants = ref(false);

function btnClass(tab: string) {
  return [
    "px-4 py-2 rounded-lg font-semibold",
    activeTab.value === tab
      ? "bg-[#0297B8] text-white"
      : "bg-gray-200 text-gray-700 hover:bg-gray-300",
  ];
}

function handleAddEvent(event: any) {
  events.value.push(event);
  activeTab.value = "list";
  alert("✅ Événement ajouté !");
}

function modifierEvent(event: any) {
  alert(`Modifier ${event.nom}`);
}
function supprimerEvent(index: number) {
  if (confirm("Supprimer cet événement ?")) events.value.splice(index, 1);
}

// Quand on clique sur "Voir participants"
function voirParticipants(event: any) {
  selectedEvent.value = event;
  showParticipants.value = true;
}
</script>
