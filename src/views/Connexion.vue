<template>
  <div class="min-h-screen flex flex-col md:flex-row">
    <!-- 🟦 Formulaire à gauche (fond blanc) -->
    <div class="flex w-full md:w-1/2 items-center justify-center bg-white order-2 md:order-1">
      <div class="p-8 w-full max-w-md">
        <!-- Logo -->
        <div class="flex flex-col items-center mb-6">
          <img :src="formLogo" alt="Logo Secure Check" class="w-32 h-auto mb-2" />
          <h2 class="text-2xl font-bold text-[#0297B8]">Bienvenue</h2>
        </div>

        <!-- Formulaire -->
        <form class="space-y-5">
          <div>
            <input
              type="email"
              placeholder="securecheck@scb.org"
              class="w-full px-4 py-2 border border-[#0297B8] rounded-lg focus:ring-2 focus:ring-[#0297B8] focus:outline-none"
            />
          </div>

          <div>
            <input
              type="password"
              placeholder="* * * * * * * *"
              class="w-full px-4 py-2 border border-[#0297B8]/50 rounded-lg focus:ring-2 focus:ring-[#0297B8] focus:outline-none"
            />
          </div>

          <div class="flex items-center justify-between text-sm text-gray-600">
            <label class="flex items-center space-x-2">
              <input type="checkbox" class="rounded text-[#0297B8] focus:ring-[#0297B8]" />
              <span>Rester connecté</span>
            </label>
            <a href="#" class="text-[#0297B8] hover:underline">Mot de passe oublié ?</a>
          </div>

          <router-link
            to="/dashboard"
            class="w-full inline-block text-center bg-[#0297B8] hover:bg-[#0297B8] text-white py-2 rounded-full font-semibold transition duration-200"
          >
            Se connecter
          </router-link>
        </form>

        <p class="text-center text-gray-500 text-sm mt-8 leading-tight">
          L’application de gestion et de suivi des projets<br />
          de <span class="font-semibold text-[#0297B8]">Secure Check</span>
        </p>
      </div>
    </div>

    <!-- 🖼️ Image à droite -->
    <div class="hidden md:flex md:w-1/2 relative overflow-hidden order-1 md:order-2 bg-[#0297B8]">
      <img
        :src="loginImage"
        alt="Secure Check"
        class="w-full h-full object-cover opacity-90"
      />

      <!-- Overlay bleu foncé léger -->
      <div class="absolute inset-0 bg-black/20 z-10"></div>


    </div>
  </div>
</template>

<script setup lang="ts">
import formLogo from "@/assets/images/logo.png";
import loginImage from "@/assets/images/Photo de login.jpg";
</script>

<style scoped>
body {
  font-family: "Poppins", sans-serif;
}
</style>
