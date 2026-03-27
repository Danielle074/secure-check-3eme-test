<template>
  <div class="font-medium text-gray-800">
    <!-- Hero - Amélioré avec animations plus fluides -->
    <section class="relative text-center py-32 mt-16 overflow-hidden">
      <div class="absolute inset-0">
        <div
          v-for="(image, index) in images"
          :key="index"
          class="absolute inset-0 bg-cover bg-center transition-all duration-1000 ease-in-out transform-gpu"
          :class="[currentIndex === index ? 'opacity-100 scale-100' : 'opacity-0 scale-105']"
          :style="{ backgroundImage: `url('${image}')`, filter: 'brightness(0.6) contrast(1.2)' }"
        >
          <div class="absolute inset-0 bg-gradient-to-r from-black/40 to-black/20"></div>
        </div>
      </div>

      <div class="relative z-10 max-w-3xl mx-auto px-6">
        <h2 class="text-4xl md:text-5xl font-bold mb-6 text-white animate-fade-in-down">
          La <span class="text-[#438fab] font-extrabold drop-shadow-lg">solution</span> digitale de
          référence pour la gestion des rendez-vous et des événements en entreprise
        </h2>
        <p class="text-xl text-white mb-8 leading-relaxed animate-fade-in-up animation-delay-200">
          Secure Check simplifie l'organisation interne en automatisant les prises de rendez-vous,
          l'accueil des visiteurs et la gestion des événements professionnels.
        </p>
        <div class="space-x-4 animate-fade-in-up animation-delay-400">
          <RouterLink to="/solutions">
            <button
              class="bg-[#438fab] text-white px-8 py-4 rounded-xl font-bold hover:bg-[#3190a5] transform hover:scale-105 transition-all duration-300 shadow-lg hover:shadow-xl"
            >
              Commencer
            </button>
          </RouterLink>
          <RouterLink to="/features">
            <button
              class="border-2 border-white text-white px-8 py-4 rounded-xl font-bold hover:bg-white/20 transform hover:scale-105 transition-all duration-300 backdrop-blur-sm"
            >
              Comment ça marche ?
            </button>
          </RouterLink>
        </div>
      </div>

      <!-- Indicateurs de slide -->
      <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 z-20 flex space-x-3">
        <span
          v-for="(image, index) in images"
          :key="index"
          class="w-3 h-3 rounded-full cursor-pointer transition-all duration-300"
          :class="currentIndex === index ? 'bg-white scale-125' : 'bg-white/50'"
          @click="currentIndex = index"
        ></span>
      </div>
    </section>

    <!-- Section Plusieurs fonctions - Améliorée avec effets de hover -->
    <section class="py-20 px-6 bg-gradient-to-b from-gray-50 to-white">
      <div class="max-w-7xl mx-auto text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-black mb-4 animate-fade-in-up">
          Plusieurs fonctions, <span class="text-[#438fab]">une seule plateforme</span>
        </h2>
        <p class="text-gray-600 text-xl max-w-3xl mx-auto animate-fade-in-up animation-delay-200">
          Passez à l'action dès maintenant avec Secure Check et optimisez votre gestion
        </p>
      </div>

      <div class="max-w-7xl mx-auto grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-8 mb-16">
        <!-- Card 1: Fond coloré -->
        <div
          class="feature-card bg-gradient-to-br from-[#438fab] to-[#3190a5] text-white p-8 rounded-2xl shadow-xl flex flex-col items-start transform transition-all duration-500 group"
        >
          <div
            class="w-12 h-12 border border-white/50 bg-white/10 flex items-center justify-center mb-6 rounded-xl group-hover:bg-white/20 group-hover:scale-110 transition-all duration-300"
          >
            <i class="bx bx-bulb text-white text-2xl"></i>
          </div>
          <h3 class="font-bold text-xl mb-3">Idées innovantes</h3>
          <p class="text-white/90 text-sm leading-relaxed">
            Automatisez vos rendez-vous et simplifiez l'organisation de votre entreprise.
          </p>
        </div>

        <!-- Card 2 -->
        <div
          class="feature-card bg-white border border-gray-200 p-8 rounded-2xl shadow-lg flex flex-col items-start transform transition-all duration-500 group"
        >
          <div
            class="w-12 h-12 border border-gray-300 bg-gray-100 flex items-center justify-center mb-6 rounded-xl group-hover:bg-[#438fab] group-hover:border-[#438fab] group-hover:scale-110 transition-all duration-300"
          >
            <i class="bx bx-cog text-gray-700 text-2xl group-hover:text-white"></i>
          </div>
          <h3 class="font-bold text-xl mb-3 text-black">Paramètres avancés</h3>
          <p class="text-gray-600 text-sm leading-relaxed">
            Configurez votre plateforme selon vos besoins et votre organisation.
          </p>
        </div>

        <!-- Card 3 -->
        <div
          class="feature-card bg-white border border-gray-200 p-8 rounded-2xl shadow-lg flex flex-col items-start transform transition-all duration-500 group"
        >
          <div
            class="w-12 h-12 border border-gray-300 bg-gray-100 flex items-center justify-center mb-6 rounded-xl group-hover:bg-[#438fab] group-hover:border-[#438fab] group-hover:scale-110 transition-all duration-300"
          >
            <i class="bx bx-rocket text-gray-700 text-2xl group-hover:text-white"></i>
          </div>
          <h3 class="font-bold text-xl mb-3 text-black">Performance rapide</h3>
          <p class="text-gray-600 text-sm leading-relaxed">
            Optimisez le traitement des rendez-vous et améliorez l'expérience utilisateur.
          </p>
        </div>

        <!-- Card 4 -->
        <div
          class="feature-card bg-white border border-gray-200 p-8 rounded-2xl shadow-lg flex flex-col items-start transform transition-all duration-500 group"
        >
          <div
            class="w-12 h-12 border border-gray-300 bg-gray-100 flex items-center justify-center mb-6 rounded-xl group-hover:bg-[#438fab] group-hover:border-[#438fab] group-hover:scale-110 transition-all duration-300"
          >
            <i class="bx bx-globe text-gray-700 text-2xl group-hover:text-white"></i>
          </div>
          <h3 class="font-bold text-xl mb-3 text-black">Connectivité mondiale</h3>
          <p class="text-gray-600 text-sm leading-relaxed">
            Accédez à vos données et rendez-vous de n'importe où dans le monde.
          </p>
        </div>
      </div>

      <!-- Bouton centré en bas -->
      <div class="text-center mt-8 animate-fade-in-up">
        <button
          class="bg-[#438fab] text-white font-bold px-10 py-4 rounded-xl shadow-lg hover:bg-[#3190a5] transform hover:scale-105 transition-all duration-300"
        >
          Plus de solutions
        </button>
      </div>
    </section>

    <!-- Section fonctionnalités - Améliorée avec animation -->
    <section class="py-20 bg-gradient-to-b from-white to-gray-50 text-center px-6">
      <div class="max-w-4xl mx-auto">
        <h2 class="text-4xl md:text-5xl font-bold mb-8 text-[#438fab] animate-fade-in-up">
          L'outil le plus complet du marché
        </h2>
        <p class="text-black mb-6 text-xl leading-relaxed animate-fade-in-up animation-delay-200">
          Depuis 06 ans, notre équipe de développeurs ajoute de nouvelles fonctionnalités afin de
          répondre aux besoins de nos clients.
        </p>
        <p class="text-black text-xl leading-relaxed animate-fade-in-up animation-delay-400">
          Notre solution répond ainsi par défaut à 100% des besoins exprimés sans nécessiter de
          développements spécifiques additionnels.
        </p>
      </div>
    </section>

    <!-- Services - Icônes en blanc avec bleu transparent -->
    <section class="py-20 bg-gradient-to-b from-gray-50 to-white">
      <div class="max-w-7xl mx-auto px-6">
        <!-- Titre de la section -->
        <h2
          class="text-4xl md:text-5xl font-bold text-[#438fab] text-center mb-24 animate-fade-in-up"
        >
          Nos Services
        </h2>

        <!-- Cartes des services -->
        <div class="grid md:grid-cols-3 gap-10">
          <div
            class="service-card relative bg-white p-10 rounded-2xl overflow-hidden flex flex-col items-center text-center shadow-lg transform transition-all duration-500 group"
          >
            <img
              :src="Tache"
              alt="Tache"
              class="absolute -top-10 -left-10 w-40 h-40 opacity-30 group-hover:scale-110 transition-transform duration-700"
            />
            <div
              class="relative z-10 bg-gradient-to-br from-[#438fab]/80 to-[#3190a5]/80 p-4 rounded-2xl mb-6 group-hover:scale-110 transition-transform duration-300 backdrop-blur-sm"
            >
              <img
                :src="PlugPlayIcon"
                alt="Plug & Play"
                class="h-16 w-16 object-contain filter brightness-0 invert"
              />
            </div>
            <h3 class="text-2xl font-bold mb-4 relative z-10 text-[#438fab]">Plug & Play</h3>
            <p class="text-black text-center relative z-10 leading-relaxed">
              Une plateforme ultra performante qui répond nativement à 99% des fonctionnalités
              envisagées dans le cahier des charges de votre projet de prise de rendez-vous (<strong
                >Paiement en ligne</strong
              >, <strong>RDV visio</strong>, etc…)
            </p>
          </div>

          <div
            class="service-card relative bg-white p-10 rounded-2xl overflow-hidden flex flex-col items-center text-center shadow-lg transform transition-all duration-500 group"
          >
            <img
              :src="Tache"
              alt="Tache"
              class="absolute -top-10 -right-10 w-40 h-40 opacity-30 group-hover:scale-110 transition-transform duration-700"
            />
            <div
              class="relative z-10 bg-gradient-to-br from-[#438fab]/80 to-[#3190a5]/80 p-4 rounded-2xl mb-6 group-hover:scale-110 transition-transform duration-300 backdrop-blur-sm"
            >
              <img
                :src="CheckIcon"
                alt="Sur-mesure"
                class="h-16 w-16 object-contain filter brightness-0 invert"
              />
            </div>
            <h3 class="text-2xl font-bold mb-4 relative z-10 text-[#438fab]">Sur-mesure</h3>
            <p class="text-black text-center relative z-10 leading-relaxed">
              Une équipe dédiée vous accompagne sur la définition précise de vos besoins et la
              configuration personnalisée.
            </p>
          </div>

          <div
            class="service-card relative bg-white p-10 rounded-2xl overflow-hidden flex flex-col items-center text-center shadow-lg transform transition-all duration-500 group"
          >
            <img
              :src="Tache"
              alt="Tache"
              class="absolute -top-10 -right-10 w-40 h-40 opacity-30 group-hover:scale-110 transition-transform duration-700"
            />
            <div
              class="relative z-10 bg-gradient-to-br from-[#438fab]/80 to-[#3190a5]/80 p-4 rounded-2xl mb-6 group-hover:scale-110 transition-transform duration-300 backdrop-blur-sm"
            >
              <img
                :src="ShieldIcon"
                alt="Sécurisé"
                class="h-16 w-16 object-contain filter brightness-0 invert"
              />
            </div>
            <h3 class="text-2xl font-bold mb-4 relative z-10 text-[#438fab]">Sécurisé</h3>
            <p class="text-black text-center relative z-10 leading-relaxed">
              Niveau élevé de sécurité de l'application et de son hébergement adapté aux exigences
              RGPD.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Section Comment ça marche - Image repositionnée -->
    <section
      class="relative w-full min-h-[800px] bg-cover bg-center"
      :style="{ backgroundImage: `url(${bgImage})`, backgroundPosition: 'center 30%' }"
    >
      <!-- Titre central - Abaissé -->
      <div
        class="absolute top-28 left-1/2 transform -translate-x-1/2 text-center z-20 animate-fade-in-down"
      >
        <h2 class="text-4xl md:text-5xl font-bold text-black mb-4">Comment ça marche</h2>
        <p class="text-black text-xl md:text-2xl max-w-2xl">
          Passez à l'action dès maintenant et découvrez notre solution
        </p>
      </div>

      <!-- Contenu central - Repositionné plus bas -->
      <div class="relative z-10 max-w-7xl mx-auto h-full flex items-center px-6 pt-48">
        <!-- Vidéo à gauche -->
        <div class="w-1/2 pr-16 flex justify-end items-start">
          <div class="relative group mt-32 animate-fade-in-left">
            <video
              :src="videoSrc"
              class="w-11/12 max-w-md rounded-2xl shadow-2xl transform group-hover:scale-105 transition-transform duration-500"
              controls
            ></video>
            <div
              class="absolute inset-0 rounded-2xl bg-gradient-to-t from-black/20 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"
            ></div>
          </div>
        </div>

        <!-- Images à droite avec texte à côté - Repositionnées -->
        <div class="w-1/2 flex flex-col justify-start items-start space-y-10 mt-32">
          <!-- Ligne 1 -->
          <div
            class="flex items-center space-x-6 pl-20 group transform transition-all duration-300 animate-fade-in-right"
          >
            <div class="relative w-64 h-44 rounded-xl overflow-hidden shadow-lg">
              <img
                :src="photo1"
                alt="Photo 1"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              />
              <!-- Filtre noir léger -->
              <div
                class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-all duration-300"
              ></div>
            </div>
            <div class="max-w-xs">
              <h3 class="text-black font-bold text-xl mb-2">Titre 1</h3>
              <p class="text-black text-base leading-relaxed">
                Description courte à côté de l'image 1.
              </p>
            </div>
          </div>

          <!-- Ligne 2 -->
          <div
            class="flex items-center space-x-6 pl-20 group transform transition-all duration-300 animate-fade-in-right animation-delay-200"
          >
            <div class="relative w-64 h-44 rounded-xl overflow-hidden shadow-lg">
              <img
                :src="photo2"
                alt="Photo 2"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              />
              <!-- Filtre noir léger -->
              <div
                class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-all duration-300"
              ></div>
            </div>
            <div class="max-w-xs">
              <h3 class="text-black font-bold text-xl mb-2">Titre 2</h3>
              <p class="text-black text-base leading-relaxed">
                Description courte à côté de l'image 2.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Chat / Notifications - Amélioré avec animations plus fluides -->
    <section class="relative bg-gradient-to-b from-white to-gray-50 py-24 px-6 overflow-hidden">
      <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center relative">
        <div class="md:w-1/2 text-left relative z-10">
          <div class="flex space-x-4 mb-8 justify-start relative left-48 z-20">
            <span
              v-for="(item, index) in overlayItems"
              :key="index"
              @click="activeIndex = index"
              :class="[
                'w-4 h-4 rounded-full cursor-pointer transition-all duration-300 transform hover:scale-125',
                activeIndex === index ? 'bg-[#438fab] scale-125 shadow-lg' : 'bg-gray-300',
              ]"
            ></span>
          </div>
          <transition name="fade-slide" mode="out-in">
            <div :key="activeIndex" class="animate-fade-in-left">
              <h2 class="text-4xl md:text-5xl font-bold mb-6 text-[#438fab] ml-24">
                {{ overlayItems[activeIndex].title }}
              </h2>
              <p class="text-gray-700 text-xl leading-relaxed ml-24 max-w-lg">
                {{ overlayItems[activeIndex].description }}
              </p>
            </div>
          </transition>
        </div>

        <div class="md:w-1/2 flex justify-center md:justify-end mt-12 md:mt-0 relative z-20">
          <transition name="icon-wobble" mode="out-in">
            <div
              :key="activeIndex"
              class="relative transform transition-all duration-500 animate-fade-in-right"
            >
              <img
                v-if="activeIndex === 0"
                :src="overlayItems[0].image"
                alt="Notification"
                class="h-96 w-96 object-contain rounded-2xl shadow-2xl group-hover:scale-105"
              />
              <img
                v-else
                :src="overlayItems[activeIndex].image"
                alt="Notification"
                class="h-80 w-80 object-contain rounded-2xl shadow-2xl group-hover:scale-105"
              />
              <div
                v-if="activeIndex === 0"
                class="absolute top-12 left-12 w-40 flex flex-col space-y-2 animate-fade-in"
              >
                <div
                  class="bg-white p-2 rounded-lg text-xs text-gray-800 self-start break-words shadow-md transform transition-transform hover:scale-105"
                >
                  bonjour, votre rdv est confirmé ✅
                </div>
                <div
                  class="bg-[#438fab] text-white p-2 rounded-lg text-xs self-end break-words shadow-md transform transition-transform hover:scale-105"
                >
                  merci ! à quelle heure exactement ?
                </div>
                <div
                  class="bg-white p-2 rounded-lg text-xs text-gray-800 self-start break-words shadow-md transform transition-transform hover:scale-105"
                >
                  à 14h00 dans nos bureaux.
                </div>
                <div
                  class="bg-[#438fab] text-white p-2 rounded-lg text-xs self-end break-words shadow-md transform transition-transform hover:scale-105"
                >
                  parfait, merci !
                </div>
              </div>
            </div>
          </transition>
        </div>
      </div>
    </section>

    <!-- Section Avis - Vitesse modérée -->
    <section class="py-20 px-6 bg-gradient-to-b from-gray-50 to-white">
      <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-start gap-16">
        <!-- Titre + bouton -->
        <div class="md:w-1/3 flex flex-col items-start space-y-8 pl-32 animate-fade-in-left">
          <h2 class="text-3xl md:text-5xl font-bold text-black leading-tight">
            Les avis de nos utilisateurs
          </h2>
          <button
            class="bg-[#438fab] text-white px-8 py-4 rounded-xl font-bold hover:bg-[#3190a5] transform hover:scale-105 transition-all duration-300 shadow-lg"
          >
            Tous les avis
          </button>
        </div>

        <!-- Slider des avis - Vitesse modérée -->
        <div class="md:w-2/3 relative overflow-hidden h-[380px] flex justify-end">
          <div
            class="flex gap-6 absolute transition-transform duration-1000 ease-in-out"
            :style="{ transform: `translateY(-${currentReviewIndex * 160}px)` }"
            @mouseleave="resumeAutoScroll"
          >
            <!-- Colonne de gauche -->
            <div class="flex flex-col gap-6">
              <div
                v-for="(review, index) in leftColumnReviews"
                :key="'left-' + index"
                class="review-card border border-gray-200 bg-white rounded-xl p-6 cursor-pointer transform transition-all duration-400 w-80 backdrop-blur-sm bg-white/95 shadow-md"
              >
                <p class="text-gray-700 italic mb-4 text-base leading-relaxed">
                  "{{ review.text }}"
                </p>
                <div class="flex items-center mt-4">
                  <img
                    :src="review.photo"
                    alt="photo"
                    class="w-12 h-12 rounded-full mr-4 object-cover border-2 border-[#438fab] transition-transform duration-300 group-hover:scale-110"
                  />
                  <div>
                    <p class="font-bold text-gray-900 text-lg">{{ review.name }}</p>
                    <p class="text-gray-500 text-sm">{{ review.job }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Colonne de droite -->
            <div class="flex flex-col gap-6">
              <div
                v-for="(review, index) in rightColumnReviews"
                :key="'right-' + index"
                class="review-card border border-gray-200 bg-white rounded-xl p-6 cursor-pointer transform transition-all duration-400 w-80 backdrop-blur-sm bg-white/95 shadow-md"
              >
                <p class="text-gray-700 italic mb-4 text-base leading-relaxed">
                  "{{ review.text }}"
                </p>
                <div class="flex items-center mt-4">
                  <img
                    :src="review.photo"
                    alt="photo"
                    class="w-12 h-12 rounded-full mr-4 object-cover border-2 border-[#438fab] transition-transform duration-300 group-hover:scale-110"
                  />
                  <div>
                    <p class="font-bold text-gray-900 text-lg">{{ review.name }}</p>
                    <p class="text-gray-500 text-sm">{{ review.job }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section Statistiques - Fond intégré au conteneur -->
    <section class="py-16">
      <div class="max-w-4xl mx-auto px-6">
        <div class="relative rounded-3xl overflow-hidden shadow-2xl animate-fade-in-up">
          <!-- Fond image intégré -->
          <div class="absolute inset-0">
            <img :src="FondPhoto" alt="Fond" class="w-full h-full object-cover opacity-20" />
            <div
              class="absolute inset-0 bg-gradient-to-r from-[#438fab] to-[#3190a5] opacity-90"
            ></div>
          </div>

          <!-- Contenu -->
          <div class="relative bg-white/10 backdrop-blur-sm p-8 md:p-12 border border-white/20">
            <div class="flex flex-col md:flex-row justify-between items-center gap-8 md:gap-4">
              <!-- Stat 1 -->
              <div
                class="flex items-center gap-4 group transform transition-all duration-300 flex-1"
              >
                <div class="flex flex-col items-center text-center">
                  <h3
                    class="text-4xl md:text-5xl font-bold text-white group-hover:scale-110 transition-transform duration-300"
                  >
                    500+
                  </h3>
                  <p class="text-white text-sm md:text-base mt-1">Clients satisfaits</p>
                </div>
                <div class="hidden md:block w-1 h-16 bg-white/30 rounded-full ml-4"></div>
              </div>

              <!-- Stat 2 -->
              <div
                class="flex items-center gap-4 group transform transition-all duration-300 flex-1"
              >
                <div class="flex flex-col items-center text-center">
                  <h3
                    class="text-4xl md:text-5xl font-bold text-white group-hover:scale-110 transition-transform duration-300"
                  >
                    10X
                  </h3>
                  <p class="text-white text-sm md:text-base mt-1">+ de productivité</p>
                </div>
                <div class="hidden md:block w-1 h-16 bg-white/30 rounded-full ml-4"></div>
              </div>

              <!-- Stat 3 -->
              <div
                class="flex items-center gap-4 group transform transition-all duration-300 flex-1"
              >
                <div class="flex flex-col items-center text-center">
                  <h3
                    class="text-4xl md:text-5xl font-bold text-white group-hover:scale-110 transition-transform duration-300"
                  >
                    98%
                  </h3>
                  <p class="text-white text-sm md:text-base mt-1">Satisfaction globale</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    <!-- 🟩 Section Partenaires -->
    <section class="w-full bg-gradient-to-b from-gray-50 to-gray-100 py-24 px-6 md:px-12">
      <!-- Titre -->
      <h2 class="text-3xl md:text-4xl font-extrabold text-[#438fab] text-center mb-20">
        Nos partenaires
      </h2>

      <!-- Logos -->
      <div
        class="max-w-7xl mx-auto grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-x-36 gap-y-28 justify-items-center items-center ml-22 md:ml-10"
      >
        <div
          v-for="(cert, i) in certifications"
          :key="i"
          class="flex items-center justify-center transform transition-transform duration-500 hover:scale-110"
        >
          <img
            :src="cert.image"
            alt="Partenaire"
            class="h-14 md:h-16 w-auto object-contain transition-all duration-300 filter grayscale hover:grayscale-0 hover:rotate-3"
          />
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gradient-to-br from-gray-900 to-gray-800 text-white relative overflow-hidden">
      <!-- Effet de particules -->
      <div class="absolute inset-0 opacity-5">
        <div class="absolute top-10 left-10 w-2 h-2 bg-white rounded-full animate-pulse"></div>
        <div class="absolute top-20 right-20 w-1 h-1 bg-white rounded-full animate-pulse"></div>
        <div class="absolute bottom-20 left-1/4 w-3 h-3 bg-white rounded-full animate-pulse"></div>
        <div class="absolute bottom-10 right-1/3 w-1 h-1 bg-white rounded-full animate-pulse"></div>
      </div>

      <div class="relative max-w-7xl mx-auto px-6 py-16">
        <!-- Section principale du footer -->
        <div class="grid lg:grid-cols-4 md:grid-cols-2 gap-12 mb-12">
          <!-- Colonne 1 - Logo et description -->
          <div class="lg:col-span-1 animate-fade-in-up">
            <div
              class="flex items-center space-x-3 mb-6 transform transition-transform hover:scale-105 duration-300"
            >
              <div
                class="w-12 h-12 bg-white rounded-2xl flex items-center justify-center shadow-lg overflow-hidden"
              >
                <img :src="logo" alt="Secure Check" class="w-10 h-10 object-contain" />
              </div>
              <div>
                <h2 class="text-2xl font-bold">Secure Check</h2>
                <p class="text-[#438fab] text-sm font-semibold">Solution Professionnelle</p>
              </div>
            </div>
            <p class="text-gray-300 mb-6 leading-relaxed">
              La plateforme de référence pour la gestion intelligente de vos rendez-vous et
              événements professionnels.
            </p>
            <div class="flex space-x-4">
              <RouterLink
                to="/facebook"
                class="w-10 h-10 bg-gray-700 rounded-xl flex items-center justify-center hover:bg-[#438fab] transition-all duration-300 transform hover:scale-110"
              >
                <i class="bx bxl-facebook text-lg"></i>
              </RouterLink>
              <RouterLink
                to="/twitter"
                class="w-10 h-10 bg-gray-700 rounded-xl flex items-center justify-center hover:bg-[#438fab] transition-all duration-300 transform hover:scale-110"
              >
                <i class="bx bxl-twitter text-lg"></i>
              </RouterLink>
              <RouterLink
                to="/linkedin"
                class="w-10 h-10 bg-gray-700 rounded-xl flex items-center justify-center hover:bg-[#438fab] transition-all duration-300 transform hover:scale-110"
              >
                <i class="bx bxl-linkedin text-lg"></i>
              </RouterLink>
              <RouterLink
                to="/instagram"
                class="w-10 h-10 bg-gray-700 rounded-xl flex items-center justify-center hover:bg-[#438fab] transition-all duration-300 transform hover:scale-110"
              >
                <i class="bx bxl-instagram text-lg"></i>
              </RouterLink>
            </div>
          </div>

          <!-- Colonne 2 - Produit -->
          <div class="animate-fade-in-up" style="animation-delay: 0.1s">
            <h3 class="font-bold text-lg mb-6 text-white">Produit</h3>
            <ul class="space-y-3">
              <li v-for="link in productLinks" :key="link.to">
                <RouterLink
                  :to="link.to"
                  class="text-gray-300 hover:text-white transition-all duration-300 flex items-center group transform hover:translate-x-2"
                >
                  <i
                    class="bx bx-chevron-right text-[#438fab] mr-2 group-hover:translate-x-1 transition-transform duration-300"
                  ></i>
                  {{ link.text }}
                </RouterLink>
              </li>
            </ul>
          </div>

          <!-- Colonne 3 - Entreprise -->
          <div class="animate-fade-in-up" style="animation-delay: 0.2s">
            <h3 class="font-bold text-lg mb-6 text-white">Entreprise</h3>
            <ul class="space-y-3">
              <li v-for="link in companyLinks" :key="link.to">
                <RouterLink
                  :to="link.to"
                  class="text-gray-300 hover:text-white transition-all duration-300 flex items-center group transform hover:translate-x-2"
                >
                  <i
                    class="bx bx-chevron-right text-[#438fab] mr-2 group-hover:translate-x-1 transition-transform duration-300"
                  ></i>
                  {{ link.text }}
                </RouterLink>
              </li>
            </ul>
          </div>

          <!-- Colonne 4 - Support -->
          <div class="animate-fade-in-up" style="animation-delay: 0.3s">
            <h3 class="font-bold text-lg mb-6 text-white">Support</h3>
            <ul class="space-y-3">
              <li v-for="link in supportLinks" :key="link.to">
                <RouterLink
                  :to="link.to"
                  class="text-gray-300 hover:text-white transition-all duration-300 flex items-center group transform hover:translate-x-2"
                >
                  <i
                    class="bx bx-chevron-right text-[#438fab] mr-2 group-hover:translate-x-1 transition-transform duration-300"
                  ></i>
                  {{ link.text }}
                </RouterLink>
              </li>
            </ul>
          </div>
        </div>

        <!-- Newsletter -->
        <div
          class="bg-gradient-to-r from-[#438fab] to-[#3190a5] rounded-2xl p-8 mb-12 shadow-2xl transform transition-all duration-500 hover:scale-105 animate-fade-in-up"
        >
          <div class="flex flex-col md:flex-row items-center justify-between">
            <div class="mb-6 md:mb-0 md:mr-8">
              <h3 class="text-2xl font-bold text-white mb-2">Restez informé</h3>
              <p class="text-white/90">Recevez nos dernières actualités et conseils</p>
            </div>
            <div class="flex-1 max-w-md">
              <div class="flex space-x-4">
                <input
                  type="email"
                  placeholder="Votre email"
                  class="flex-1 px-4 py-3 rounded-xl bg-white/10 border border-white/20 text-white placeholder-white/60 focus:outline-none focus:ring-2 focus:ring-white/30 transform transition-transform hover:scale-105 duration-300"
                />
                <RouterLink to="/newsletter-subscribe">
                  <button
                    class="bg-white text-[#438fab] px-6 py-3 rounded-xl font-bold hover:bg-gray-100 transition-all duration-300 transform hover:scale-105 whitespace-nowrap"
                  >
                    S'abonner
                  </button>
                </RouterLink>
              </div>
            </div>
          </div>
        </div>

        <!-- Bottom bar -->
        <div class="border-t border-gray-700 pt-8 animate-fade-in-up">
          <div class="flex flex-col md:flex-row justify-between items-center">
            <div class="text-gray-400 text-sm mb-4 md:mb-0">
              <p>&copy; 2024 Secure Check. Tous droits réservés.</p>
            </div>
            <div class="flex space-x-6 text-sm">
              <RouterLink
                v-for="link in legalLinks"
                :key="link.to"
                :to="link.to"
                class="text-gray-400 hover:text-white transition-all duration-300 transform hover:scale-110"
              >
                {{ link.text }}
              </RouterLink>
            </div>
          </div>
        </div>
      </div>
    </footer>

    <!-- Bouton Retour en Haut -->
    <button
      v-show="showScrollTop"
      @click="scrollToTop"
      class="fixed bottom-8 right-8 w-12 h-12 bg-[#438fab] text-white rounded-full shadow-lg hover:bg-[#3190a5] transition-all duration-300 flex items-center justify-center z-50 group animate-fade-in-up"
      aria-label="Retour en haut"
    >
      <i class="bx bx-chevron-up text-2xl group-hover:-translate-y-1 transition-transform"></i>
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";
import { RouterLink } from "vue-router";

// ===== IMPORTS DES IMAGES =====

// Images pour le slider hero
import header1 from "@/assets/images/Header 1.jpg";
import header2 from "@/assets/images/Header 2.jpg";
import header3 from "@/assets/images/Header 3.jpg";

// Images pour la section Services
import Tache from "@/assets/images/Tache.png";
import PlugPlayIcon from "@/assets/images/plug-play.png";
import CheckIcon from "@/assets/images/check.png";
import ShieldIcon from "@/assets/images/shield.png";

// Images pour les certifications
import cert1 from "@/assets/images/Express 54.png";
import cert2 from "@/assets/images/scb systems.png";
import cert3 from "@/assets/images/Aigf.png";
import cert4 from "@/assets/images/arti.png";
import cert5 from "@/assets/images/Sehr.png";

// Images pour la section overlay/chat
import notif1 from "@/assets/images/modele.png";
import notif2 from "@/assets/images/calendrier 3.png";
import notif3 from "@/assets/images/calendrier 2.png";

// Vidéo et images pour la section "Comment ça marche"
import videoSrc from "@/assets/268230_tiny.mp4";
import bgImage from "@/assets/images/secureC.png";
import photo1 from "@/assets/images/marche 1.jpg";
import photo2 from "@/assets/images/Marche 2.jpg";

// Image de fond pour les statistiques
import FondPhoto from "@/assets/images/Tache.png";
// Import du logo
import logo from "@/assets/images/logo.png";

// State pour le bouton de retour en haut
const showScrollTop = ref(false);

// Navigation links
const productLinks = [
  { to: "/features", text: "Fonctionnalités" },
  { to: "/solutions", text: "Solutions" },
  { to: "/tarifs", text: "Tarifs" },
  { to: "/avis", text: "Avis Clients" },
];

const companyLinks = [
  { to: "/about", text: "À propos" },
  { to: "/careers", text: "Carrières" },
  { to: "/blog", text: "Blog" },
  { to: "/press", text: "Presse" },
];

const supportLinks = [
  { to: "/faq", text: "Centre d'aide" },
  { to: "/contact", text: "Contact" },
  { to: "/status", text: "Status" },
  { to: "/documentation", text: "Documentation" },
];

const legalLinks = [
  { to: "/privacy", text: "Confidentialité" },
  { to: "/terms", text: "Conditions" },
  { to: "/cookies", text: "Cookies" },
  { to: "/legal", text: "Mentions légales" },
];

// Données des avis utilisateurs
const reviews = [
  {
    text: "Super outil, très pratique ! Je gagne un temps considérable dans la gestion de mes rendez-vous.",
    photo: "/assets/users/user1.jpg",
    name: "Alice Martin",
    job: "Responsable Marketing",
  },
  {
    text: "J'adore la facilité d'utilisation. L'interface est intuitive et le support réactif.",
    photo: "/assets/users/user2.jpg",
    name: "Bob Dupont",
    job: "Développeur Full-Stack",
  },
  {
    text: "Gère mes rendez-vous en un clin d'œil. La productivité de mon équipe a augmenté de 30%.",
    photo: "/assets/users/user3.jpg",
    name: "Clara Leroy",
    job: "Directrice des RH",
  },
  {
    text: "Support très réactif et efficace. La plateforme répond parfaitement à nos besoins complexes.",
    photo: "/assets/users/user4.jpg",
    name: "David Moreau",
    job: "Manager Opérationnel",
  },
];

// Données pour le slider overlay (notifications)
const overlayItems = [
  {
    title: "Notifications Instantanées",
    description:
      "Recevez des alertes SMS et email pour chaque rendez-vous confirmé, rappel automatique et modifications de planning.",
    image: notif1,
  },
  {
    title: "Sécurité Renforcée",
    description:
      "Toutes les données sont stockées de manière sécurisée avec chiffrement de bout en bout. Contrôlez les accès et assurez la confidentialité.",
    image: notif2,
  },
  {
    title: "Organisation Simplifiée",
    description:
      "Un tableau de bord complet pour visualiser vos rendez-vous, événements et visiteurs. Générez des rapports détaillés et optimisez la gestion.",
    image: notif3,
  },
];

// Données des certifications avec noms
const certifications = [
  { image: cert1, name: "ISO 27001" },
  { image: cert2, name: "RGPD" },
  { image: cert3, name: "HIPAA" },
  { image: cert4, name: "SOC 2" },
  { image: cert5, name: "Sehr" },
];

// ===== RÉFÉRENCES RÉACTIVES =====

// Images pour le slider hero
const images = [header1, header2, header3];

// Index courant pour le slider hero
const currentIndex = ref(0);

// Index courant pour le slider des avis
const currentReviewIndex = ref(0);

// Index courant pour le slider overlay
const activeIndex = ref(0);

// ===== VARIABLES D'INTERVALLE =====

let sliderInterval: number;
let overlayInterval: number;
let reviewInterval: number;

// ===== COMPUTED PROPERTIES =====

// Séparation des avis en deux colonnes pour l'affichage côte à côte
const leftColumnReviews = computed(() => {
  return reviews.filter((_, index) => index % 2 === 0);
});

const rightColumnReviews = computed(() => {
  return reviews.filter((_, index) => index % 2 === 1);
});

// ===== FONCTIONS =====

/**
 * Gestion du scroll pour le bouton retour en haut
 */
const handleScroll = () => {
  showScrollTop.value = window.scrollY > 300;

  // Animation des éléments au scroll
  const elements = document.querySelectorAll(".feature-card, .service-card, .review-card");
  elements.forEach((element) => {
    const position = element.getBoundingClientRect();
    if (position.top < window.innerHeight - 100) {
      element.classList.add("animate-fade-in-up");
    }
  });
};

/**
 * Scroll vers le haut de la page
 */
const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: "smooth",
  });
};

/**
 * Reprend le défilement automatique des avis
 */
const resumeAutoScroll = () => {
  reviewInterval = setInterval(() => {
    currentReviewIndex.value = (currentReviewIndex.value + 1) % reviews.length;
  }, 8000); // 8 secondes entre chaque changement - TRÈS LENT
};

/**
 * Setup des animations au scroll
 */
const setupScrollAnimations = () => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("animate-fade-in-up");
        }
      });
    },
    { threshold: 0.1 }
  );

  // Observer les éléments
  document.querySelectorAll(".feature-card, .service-card, .review-card").forEach((item) => {
    observer.observe(item);
  });
};

// ===== LIFECYCLE HOOKS =====

// Initialisation des sliders automatiques au montage du composant
onMounted(() => {
  window.addEventListener("scroll", handleScroll);
  setTimeout(setupScrollAnimations, 100);

  // Slider hero : change d'image toutes les 5 secondes
  sliderInterval = setInterval(() => {
    currentIndex.value = (currentIndex.value + 1) % images.length;
  }, 5000);

  // Slider overlay : change d'élément toutes les 5 secondes
  overlayInterval = setInterval(() => {
    activeIndex.value = (activeIndex.value + 1) % overlayItems.length;
  }, 5000);

  // Slider des avis : change d'avis toutes les 8 secondes - TRÈS LENT
  reviewInterval = setInterval(() => {
    currentReviewIndex.value = (currentReviewIndex.value + 1) % reviews.length;
  }, 8000);
});

// Nettoyage des intervalles à la destruction du composant
onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
  clearInterval(sliderInterval);
  clearInterval(overlayInterval);
  clearInterval(reviewInterval);
});
</script>

<style scoped>
/* Animations personnalisées */
.animate-fade-in-down {
  animation: fadeInDown 0.8s ease-out;
}

.animate-fade-in-up {
  animation: fadeInUp 0.8s ease-out;
}

.animate-fade-in-left {
  animation: fadeInLeft 0.8s ease-out;
}

.animate-fade-in-right {
  animation: fadeInRight 0.8s ease-out;
}

.animate-fade-in {
  animation: fadeIn 0.5s ease-out;
}

.animation-delay-200 {
  animation-delay: 0.2s;
}

.animation-delay-400 {
  animation-delay: 0.4s;
}

@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fadeInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* Transition pour les éléments au scroll */
.feature-card,
.service-card,
.review-card {
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.6s ease-out;
}

.feature-card:hover,
.service-card:hover,
.review-card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.feature-card.animate-fade-in-up,
.service-card.animate-fade-in-up,
.review-card.animate-fade-in-up {
  opacity: 1;
  transform: translateY(0);
}

/* Animations de transition pour le slider overlay */
.fade-slide-enter-active {
  transition: all 0.5s ease;
}
.fade-slide-leave-active {
  transition: all 0.3s ease;
}
.fade-slide-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}
.fade-slide-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.icon-wobble-enter-active {
  transition: all 0.6s ease;
  animation: wobble 0.6s ease;
}
.icon-wobble-leave-active {
  transition: all 0.3s ease;
}

@keyframes wobble {
  0%,
  100% {
    transform: scale(1) rotate(0deg);
  }
  25% {
    transform: scale(1.05) rotate(1deg);
  }
  50% {
    transform: scale(1.03) rotate(-1deg);
  }
  75% {
    transform: scale(1.05) rotate(1deg);
  }
}

/* Votre CSS existant reste inchangé */
@keyframes float {
  0%,
  100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}
</style>
