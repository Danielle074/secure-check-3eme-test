<template>
  <!-- ✅ On vérifie que "company" existe avant d'afficher -->
  <div
    v-if="company"
    class="fixed inset-0 bg-black bg-opacity-50 flex justify-center items-center z-50 overflow-auto"
  >
    <div class="bg-white rounded-2xl shadow-lg p-6 w-4/5 max-w-3xl relative">
      <!-- Bouton de fermeture -->
      <button
        @click="$emit('close')"
        class="absolute top-2 right-2 text-gray-700 hover:text-black text-xl"
      >
        &times;
      </button>

      <h2 class="text-xl font-bold text-[#0297B8] mb-4">
        Éditer {{ editedCompany.nom || company.nom }}
      </h2>

      <form @submit.prevent="submitForm" class="grid grid-cols-2 gap-4">
        <div>
          <label class="block mb-2">Logo</label>
          <input type="file" @change="onFileChange" />
        </div>

        <div>
          <label class="block mb-2">Nom</label>
          <input
            v-model="editedCompany.nom"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Identification Number</label>
          <input
            v-model="editedCompany.idNumber"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Number of Employees</label>
          <select v-model="editedCompany.numEmployees" class="w-full border p-2 rounded">
            <option v-for="n in 100" :key="n" :value="n">{{ n }}</option>
          </select>
        </div>

        <div>
          <label class="block mb-2">Adresse</label>
          <input
            v-model="editedCompany.address"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">City</label>
          <input
            v-model="editedCompany.city"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Region/State</label>
          <input
            v-model="editedCompany.region"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Country</label>
          <select v-model="editedCompany.country" class="w-full border p-2 rounded">
            <option>USA</option>
            <option>France</option>
            <option>Côte d'Ivoire</option>
          </select>
        </div>

        <div>
          <label class="block mb-2">Zip Code</label>
          <input
            v-model="editedCompany.zip"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Company Field / Industry</label>
          <input
            v-model="editedCompany.industry"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Point of Contact</label>
          <input
            v-model="editedCompany.contact"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Titre</label>
          <input
            v-model="editedCompany.title"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Email</label>
          <input
            v-model="editedCompany.email"
            type="email"
            class="w-full border p-2 rounded"
          />
        </div>

        <div>
          <label class="block mb-2">Phone Number</label>
          <input
            v-model="editedCompany.phone"
            type="text"
            class="w-full border p-2 rounded"
          />
        </div>

        <div class="col-span-2 flex justify-center mt-4">
          <button
            type="submit"
            class="bg-[#02739A] text-white px-6 py-2 rounded hover:bg-[#025d7a]"
          >
            Soumettre
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive, watch } from "vue";

const props = defineProps<{ company: any }>();
const emit = defineEmits(["submit", "close"]);

const editedCompany = reactive({ ...props.company });

// 🟢 Synchroniser à chaque fois qu’on change d’entreprise
watch(
  () => props.company,
  (newCompany) => {
    if (newCompany) Object.assign(editedCompany, newCompany);
  },
  { immediate: true }
);

function onFileChange(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0];
  if (file) editedCompany.logo = URL.createObjectURL(file);
}

// ✅ Quand on soumet le formulaire
function submitForm() {
  emit("submit", { ...editedCompany });
}
</script>

<style scoped>
@import url("https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css");
</style>
