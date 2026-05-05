<template>
  <!-- SUCCESS STATE -->
  <div v-if="formState === 'success'" class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-indigo-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl shadow-2xl p-12 max-w-md w-full text-center animate-fade-in-up">
      <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
        <svg class="w-10 h-10 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7" />
        </svg>
      </div>
      <h2 class="text-2xl font-bold text-gray-900 mb-3">Candidature envoyée !</h2>
      <p class="text-gray-500 mb-8 leading-relaxed">
        Votre dossier a bien été transmis. Nous vous contacterons prochainement par email.
      </p>
      <button
        @click="formState = 'idle'"
        class="w-full bg-blue-600 text-white font-semibold py-3 px-6 rounded-xl hover:bg-blue-700 transition-colors duration-200"
      >
        Nouvelle candidature
      </button>
    </div>
  </div>

  <!-- FORM STATE -->
  <div v-else class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-indigo-50 flex items-center justify-center p-4 py-12">
    <div class="w-full max-w-2xl">

      <!-- Header -->
      <div class="text-center mb-10 opacity-0 animate-fade-in-up" style="animation-fill-mode: forwards;">
        <div class="inline-flex items-center gap-2 bg-blue-100 text-blue-700 text-sm font-medium px-4 py-1.5 rounded-full mb-5">
          <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
            <path d="M9 6a3 3 0 11-6 0 3 3 0 016 0zM17 6a3 3 0 11-6 0 3 3 0 016 0zM12.93 17c.046-.327.07-.66.07-1a6.97 6.97 0 00-1.5-4.33A5 5 0 0119 16v1h-6.07zM6 11a5 5 0 015 5v1H1v-1a5 5 0 015-5z" />
          </svg>
          Recrutement saisonnier
        </div>
        <h1 class="text-4xl font-bold text-gray-900 mb-3 tracking-tight">
          Rejoignez notre équipe
        </h1>
        <p class="text-gray-500 text-lg max-w-md mx-auto">
          Postulez dès maintenant pour une opportunité saisonnière. Remplissez le formulaire ci-dessous.
        </p>
      </div>

      <!-- Card -->
      <div class="bg-white rounded-3xl shadow-2xl overflow-hidden opacity-0 animate-fade-in-up delay-200" style="animation-fill-mode: forwards;">
        <div class="h-2 bg-gradient-to-r from-blue-500 via-indigo-500 to-blue-600"></div>

        <div class="p-8 md:p-10">
          <form @submit.prevent="handleSubmit" enctype="multipart/form-data">
            <input type="hidden" name="_subject" value="Nouvelle candidature saisonnière" />

            <!-- Nom + Prénom -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5 mb-5">
              <div class="opacity-0 animate-fade-in-up delay-200" style="animation-fill-mode: forwards;">
                <label for="nom" class="block text-sm font-semibold text-gray-700 mb-2">
                  Nom <span class="text-blue-500">*</span>
                </label>
                <input
                  id="nom"
                  v-model="formData.nom"
                  name="nom"
                  type="text"
                  required
                  placeholder="Dupont"
                  class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all duration-200 text-gray-900 placeholder:text-gray-400 bg-gray-50 hover:bg-white"
                />
              </div>

              <div class="opacity-0 animate-fade-in-up delay-300" style="animation-fill-mode: forwards;">
                <label for="prenom" class="block text-sm font-semibold text-gray-700 mb-2">
                  Prénom(s) <span class="text-blue-500">*</span>
                </label>
                <input
                  id="prenom"
                  v-model="formData.prenom"
                  name="prenom"
                  type="text"
                  required
                  placeholder="Jean-Pierre"
                  class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all duration-200 text-gray-900 placeholder:text-gray-400 bg-gray-50 hover:bg-white"
                />
              </div>
            </div>

            <!-- Email -->
            <div class="mb-5 opacity-0 animate-fade-in-up delay-300" style="animation-fill-mode: forwards;">
              <label for="email" class="block text-sm font-semibold text-gray-700 mb-2">
                Adresse email <span class="text-blue-500">*</span>
              </label>
              <div class="relative">
                <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                  <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </div>
                <input
                  id="email"
                  v-model="formData.email"
                  name="email"
                  type="email"
                  required
                  placeholder="jean.dupont@email.com"
                  class="w-full pl-12 pr-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all duration-200 text-gray-900 placeholder:text-gray-400 bg-gray-50 hover:bg-white"
                />
              </div>
            </div>

            <!-- CV Upload -->
            <div class="mb-8 opacity-0 animate-fade-in-up delay-400" style="animation-fill-mode: forwards;">
              <label class="block text-sm font-semibold text-gray-700 mb-2">
                Curriculum Vitae (CV) <span class="text-blue-500">*</span>
              </label>
              <div
                @dragover.prevent="dragOver = true"
                @dragleave="dragOver = false"
                @drop.prevent="handleDrop"
                @click="$refs.fileInput.click()"
                :class="[
                  'relative border-2 border-dashed rounded-xl p-8 text-center cursor-pointer transition-all duration-200',
                  dragOver ? 'border-blue-500 bg-blue-50' :
                  fileName ? 'border-green-400 bg-green-50' :
                  'border-gray-200 bg-gray-50 hover:border-blue-400 hover:bg-blue-50'
                ]"
              >
                <input
                  ref="fileInput"
                  type="file"
                  name="cv"
                  accept=".pdf,.doc,.docx"
                  required
                  class="hidden"
                  @change="handleFileChange"
                />

                <!-- File selected -->
                <div v-if="fileName" class="flex items-center justify-center gap-3">
                  <div class="w-10 h-10 bg-green-100 rounded-lg flex items-center justify-center flex-shrink-0">
                    <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                  </div>
                  <div class="text-left">
                    <p class="text-sm font-semibold text-green-700">{{ fileName }}</p>
                    <p class="text-xs text-green-500">Fichier sélectionné — cliquez pour changer</p>
                  </div>
                </div>

                <!-- No file -->
                <div v-else>
                  <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center mx-auto mb-3 animate-float">
                    <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12" />
                    </svg>
                  </div>
                  <p class="text-sm font-semibold text-gray-700 mb-1">
                    Déposez votre CV ici ou <span class="text-blue-600">parcourez</span>
                  </p>
                  <p class="text-xs text-gray-400">PDF, DOC, DOCX — max 10 Mo</p>
                </div>
              </div>
            </div>

            <!-- Error message -->
            <div v-if="formState === 'error'" class="mb-5 p-4 bg-red-50 border border-red-200 rounded-xl flex items-start gap-3">
              <svg class="w-5 h-5 text-red-500 mt-0.5 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd" />
              </svg>
              <div>
                <p class="text-sm font-semibold text-red-700">Erreur lors de l'envoi</p>
                <p class="text-xs text-red-500 mt-0.5">Veuillez réessayer ou contacter directement oa.for.dev@gmail.com</p>
              </div>
            </div>

            <!-- Submit button -->
            <button
              type="submit"
              :disabled="formState === 'submitting'"
              class="w-full bg-gradient-to-r from-blue-600 to-indigo-600 text-white font-semibold py-4 px-6 rounded-xl hover:from-blue-700 hover:to-indigo-700 transition-all duration-200 shadow-lg shadow-blue-200 hover:shadow-blue-300 disabled:opacity-70 disabled:cursor-not-allowed flex items-center justify-center gap-3 text-base"
            >
              <svg v-if="formState === 'submitting'" class="w-5 h-5 animate-spin" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" />
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" />
              </svg>
              <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
              </svg>
              {{ formState === 'submitting' ? 'Envoi en cours...' : 'Envoyer ma candidature' }}
            </button>

            <p class="text-center text-xs text-gray-400 mt-4">
              Vos informations sont transmises en toute sécurité à notre équipe RH.
            </p>
          </form>
        </div>
      </div>

      <p class="text-center text-xs text-gray-400 mt-6">
        &copy; {{ new Date().getFullYear() }} — Tous droits réservés
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const formState = ref('idle')
const dragOver = ref(false)
const fileName = ref(null)
const fileInput = ref(null)

const formData = reactive({
  nom: '',
  prenom: '',
  email: '',
})

const handleFileChange = (e) => {
  const file = e.target.files?.[0]
  fileName.value = file ? file.name : null
}

const handleDrop = (e) => {
  dragOver.value = false
  const file = e.dataTransfer.files[0]
  if (file && fileInput.value) {
    const dt = new DataTransfer()
    dt.items.add(file)
    fileInput.value.files = dt.files
    fileName.value = file.name
  }
}

const handleSubmit = async (e) => {
  formState.value = 'submitting'

  const data = new FormData(e.target)

  try {
    const response = await fetch('https://formspree.io/f/xpwpygod', {
      method: 'POST',
      body: data,
      headers: { Accept: 'application/json' },
    })

    if (response.ok) {
      formState.value = 'success'
      e.target.reset()
      fileName.value = null
      formData.nom = ''
      formData.prenom = ''
      formData.email = ''
    } else {
      formState.value = 'error'
    }
  } catch {
    formState.value = 'error'
  }
}
</script>
