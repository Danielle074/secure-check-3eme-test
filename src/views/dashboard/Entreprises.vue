<template>
  <div class="p-6">
    <!-- Bouton retour (tout en haut quand on crée une entreprise) -->
    <div v-if="activeTab === 'create'" class="mb-4">
      <button
        @click="activeTab = 'list'"
        class="flex items-center text-[#02739A] hover:text-[#015f7d] font-medium"
      >
        <i class="bx bx-arrow-back text-xl"></i>
        <span class="ml-1">Retour</span>
      </button>
    </div>

    <!-- En-tête -->
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold text-gray-800">
        {{ activeTab === 'create' ? 'Créer une Entreprise' : 'Gestion des Entreprises' }}
      </h2>

      <!-- Bouton créer -->
      <button
        v-if="activeTab === 'list'"
        @click="activeTab = 'create'"
        class="px-4 py-2 rounded-lg font-semibold bg-[#02739A] text-white hover:bg-[#015f7d]"
      >
        Créer une Entreprise
      </button>
    </div>

    <!-- Section Création -->
    <AddCompany v-if="activeTab === 'create'" @add-company="addCompany" />

    <!-- Section Liste -->
    <CompanyList
      v-else
      :companies="companies"
      @open-badge="openBadge"
      @open-members="openMembers"
      @open-edit="openEdit"
      @delete-company="deleteCompany"
      @copy-link="copyToClipboard"
    />

    <!-- Modals -->
    <BadgeModal v-if="showBadge" :company="selectedCompany" @close="showBadge = false" />
    <MembersModal v-if="showMembersModal" :company="selectedCompany" @close="showMembersModal = false" />
    <EditCompanyForm
      v-if="showEditForm"
      :company="selectedCompany"
      @close="showEditForm = false"
      @submit="updateCompany"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import AddCompany from "./components/AddCompany.vue";
import CompanyList from "./components/CompanyList.vue";
import BadgeModal from "./BadgeModal.vue";
import MembersModal from "./MembersModal.vue";
import EditCompanyForm from "./EditCompanyForm.vue";

const activeTab = ref("list");
const showBadge = ref(false);
const showMembersModal = ref(false);
const showEditForm = ref(false);
const selectedCompany = ref<any>(null);

interface Company {
  id: number;
  nom: string;
  logo: string;
  qrCode: string;
  lien: string;
  phone?: string;
  email?: string;
  members?: string[];
}

const companies = ref<Company[]>([]);
for (let i = 1; i <= 5; i++) {
  companies.value.push({
    id: i,
    nom: `Entreprise ${i}`,
    logo: `https://via.placeholder.com/80?text=Logo+${i}`,
    qrCode: `https://api.qrserver.com/v1/create-qr-code/?size=80x80&data=Entreprise+${i}`,
    lien: "#",
    phone: "0123456789",
    email: `entreprise${i}@mail.com`,
    members: [`Membre ${i}-A`, `Membre ${i}-B`],
  });
}

// Fonctions modales
function openBadge(company: any) {
  selectedCompany.value = company;
  showBadge.value = true;
}

function openMembers(company: any) {
  selectedCompany.value = company;
  showMembersModal.value = true;
}

// 🔹 Fonction pour ouvrir le formulaire d'édition
function openEdit(company: any) {
  selectedCompany.value = { ...company }; // Clonage pour éviter mutation directe
  showEditForm.value = true;
}

function deleteCompany(index: number) {
  if (confirm("Voulez-vous supprimer cette entreprise ?")) {
    companies.value.splice(index, 1);
  }
}

function updateCompany(updated: any) {
  const idx = companies.value.findIndex((c) => c.id === updated.id);
  if (idx !== -1) companies.value[idx] = updated;
  showEditForm.value = false;
}

function copyToClipboard(text: string) {
  navigator.clipboard.writeText(text);
  alert("Lien copié !");
}

function addCompany(company: Company) {
  const nextId = companies.value.length + 1;
  companies.value.push({ ...company, id: nextId });
  activeTab.value = "list";
}
</script>

<style scoped>
@import url("https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css");
</style>
