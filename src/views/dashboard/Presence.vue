<template>
  <div class="p-6 bg-gray-100 min-h-screen">
    <h2 class="text-2xl font-bold text-[#02739A] mb-6">Liste de Présence</h2>

    <!-- Tableau utilisateur -->
    <div class="overflow-x-auto bg-white shadow-lg rounded-xl">
      <table class="min-w-full border border-gray-200">
        <thead class="bg-[#02739A] text-white">
          <tr>
            <th class="p-3 text-left">Nom</th>
            <th class="p-3 text-left">Email</th>
            <th class="p-3 text-left">Contact</th>
            <th class="p-3 text-left">Image</th>
            <th class="p-3 text-left">Date</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(user, index) in attendanceList" :key="user.id"
              :class="index % 2 === 0 ? 'bg-white' : 'bg-gray-50'"
              class="hover:bg-gray-200 transition-colors">
            <td class="p-3 font-medium">{{ user.name }}</td>
            <td class="p-3">{{ user.email }}</td>
            <td class="p-3">{{ user.contact }}</td>
            <td class="p-3">
              <img :src="user.image" class="h-10 w-10 rounded-full object-cover shadow-sm" />
            </td>
            <td class="p-3">{{ formatDate(user.date) }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

// Liste de présence avec 10 utilisateurs
const attendanceList = ref([
  { id: 'U001', name: 'John Doe', email: 'john@example.com', contact: '+225 0700000001', image: 'https://randomuser.me/api/portraits/men/1.jpg', date: '2025-10-15' },
  { id: 'U002', name: 'Marie Claire', email: 'marie@example.com', contact: '+225 0700000002', image: 'https://randomuser.me/api/portraits/women/2.jpg', date: '2025-10-14' },
  { id: 'U003', name: 'Paul Etienne', email: 'paul@example.com', contact: '+225 0700000003', image: 'https://randomuser.me/api/portraits/men/3.jpg', date: '2025-10-13' },
  { id: 'U004', name: 'Sophie M.', email: 'sophie@example.com', contact: '+225 0700000004', image: 'https://randomuser.me/api/portraits/women/4.jpg', date: '2025-10-12' },
  { id: 'U005', name: 'David K.', email: 'david@example.com', contact: '+225 0700000005', image: 'https://randomuser.me/api/portraits/men/5.jpg', date: '2025-10-11' },
  { id: 'U006', name: 'Linda A.', email: 'linda@example.com', contact: '+225 0700000006', image: 'https://randomuser.me/api/portraits/women/6.jpg', date: '2025-10-10' },
  { id: 'U007', name: 'Thomas R.', email: 'thomas@example.com', contact: '+225 0700000007', image: 'https://randomuser.me/api/portraits/men/7.jpg', date: '2025-10-09' },
  { id: 'U008', name: 'Camille B.', email: 'camille@example.com', contact: '+225 0700000008', image: 'https://randomuser.me/api/portraits/women/8.jpg', date: '2025-10-08' },
  { id: 'U009', name: 'Alex M.', email: 'alex@example.com', contact: '+225 0700000009', image: 'https://randomuser.me/api/portraits/men/9.jpg', date: '2025-10-07' },
  { id: 'U010', name: 'Chloe T.', email: 'chloe@example.com', contact: '+225 0700000010', image: 'https://randomuser.me/api/portraits/women/10.jpg', date: '2025-10-06' },
]);

// Formater la date en jj/mm/aaaa
function formatDate(dateStr: string) {
  const d = new Date(dateStr);
  const day = String(d.getDate()).padStart(2,'0');
  const month = String(d.getMonth()+1).padStart(2,'0');
  const year = d.getFullYear();
  return `${day}/${month}/${year}`;
}
</script>
