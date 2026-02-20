<script setup>
import { ref } from 'vue'

//  ESTADO (Datos) 
const progress = ref([1]) // El nodo 1 empieza completado
const selectedNode = ref(null)
const showLearningModal = ref(false)
const showQuizModal = ref(false)
const quizAnswers = ref({})

//DATOS DEL GRAFO
const subjects = ref([
  {
    id: 'calculo',
    name: 'Cálculo Integral',
    nodes: [
      {
        id: 1,
        title: 'Derivadas Básicas',
        description: 'Conceptos fundamentales de derivación',
        video: '#',
        prerequisites: [],
        quiz: [
          { question: 'La derivada de x² es:', options: ['2x', 'x', '2x²'], correct: 0 },
          {
            question: 'La derivada representa:',
            options: ['La pendiente', 'El área', 'El volumen'],
            correct: 0,
          },
        ],
      },
      {
        id: 2,
        title: 'Integrales Indefinidas',
        description: 'Métodos de integración básica',
        video: '#',
        prerequisites: [1],
        quiz: [{ question: '∫x dx =', options: ['x²/2 + C', 'x²', '2x + C'], correct: 0 }],
      },
      {
        id: 3,
        title: 'Integrales Definidas',
        description: 'Teorema fundamental del cálculo',
        video: '#',
        prerequisites: [2],
        quiz: [],
      },
    ],
  },
])

// LÓGICA
const getNodeStatus = (node) => {
  if (progress.value.includes(node.id)) return 'completed'
  if (node.prerequisites && node.prerequisites.some((req) => !progress.value.includes(req))) {
    return 'locked'
  }
  return 'pending'
}

const openNode = (node) => {
  if (getNodeStatus(node) === 'locked') return
  selectedNode.value = node
  showLearningModal.value = true
}

const startQuiz = () => {
  showLearningModal.value = false
  showQuizModal.value = true
  quizAnswers.value = {}
}

const submitQuiz = () => {
  let score = 0
  const quiz = selectedNode.value.quiz

  quiz.forEach((q, index) => {
    if (parseInt(quizAnswers.value[index]) === q.correct) score++
  })

  const percentage = (score / quiz.length) * 100

  if (percentage >= 80) {
    if (!progress.value.includes(selectedNode.value.id)) {
      progress.value.push(selectedNode.value.id)
    }
    alert(`¡Aprobado! ${percentage}% - Nodo completado`)
  } else {
    alert(`Necesitas repasar. Puntuación: ${percentage}%`)
  }
  showQuizModal.value = false
}
</script>

<template>
  <div class="min-h-screen bg-gray-50 p-6 font-sans">
    <header class="text-center mb-10">
      <h1 class="text-4xl font-bold text-blue-900 mb-2">Plataforma NRI</h1>
      <p class="text-gray-600">Recuperación Académica Inteligente</p>
    </header>

    <div class="max-w-5xl mx-auto grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      <div
        v-for="node in subjects[0].nodes"
        :key="node.id"
        @click="openNode(node)"
        class="p-6 rounded-xl shadow-lg transition-transform hover:scale-105 cursor-pointer text-white relative overflow-hidden"
        :class="{
          'bg-emerald-500': getNodeStatus(node) === 'completed',
          'bg-rose-500': getNodeStatus(node) === 'pending',
          'bg-slate-400 cursor-not-allowed hover:scale-100': getNodeStatus(node) === 'locked',
        }"
      >
        <h3 class="text-xl font-bold mb-2">{{ node.title }}</h3>
        <p class="text-sm opacity-90">{{ node.description }}</p>
        <div class="mt-4 text-xs font-black uppercase tracking-wider opacity-75">
          {{
            getNodeStatus(node) === 'locked'
              ? 'Bloqueado 🔒'
              : getNodeStatus(node) === 'completed'
                ? 'Completado ✅'
                : 'Pendiente ⏳'
          }}
        </div>
      </div>
    </div>

    <div
      v-if="showLearningModal"
      class="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 z-50"
    >
      <div class="bg-white rounded-2xl p-8 max-w-lg w-full shadow-2xl">
        <h2 class="text-2xl font-bold mb-4 text-gray-800">{{ selectedNode.title }}</h2>
        <div
          class="bg-gray-100 h-40 rounded-xl flex items-center justify-center mb-6 border-2 border-dashed border-gray-300"
        >
          <span class="text-gray-500 font-medium">🎥 Aquí iría el video de la clase</span>
        </div>
        <button
          @click="startQuiz"
          class="w-full bg-blue-600 text-white py-3 rounded-xl font-bold hover:bg-blue-700 transition mb-3"
        >
          Hacer Quiz
        </button>
        <button
          @click="showLearningModal = false"
          class="w-full text-gray-500 hover:text-gray-800 py-2"
        >
          Cancelar
        </button>
      </div>
    </div>

    <div
      v-if="showQuizModal"
      class="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 z-50"
    >
      <div class="bg-white rounded-2xl p-8 max-w-lg w-full shadow-2xl">
        <h3 class="text-xl font-bold mb-6 text-gray-800 border-b pb-2">
          Quiz: {{ selectedNode.title }}
        </h3>
        <div v-for="(q, index) in selectedNode.quiz" :key="index" class="mb-6">
          <p class="font-semibold text-gray-700 mb-3">{{ index + 1 }}. {{ q.question }}</p>
          <div class="space-y-2">
            <label
              v-for="(opt, optIndex) in q.options"
              :key="optIndex"
              class="flex items-center p-3 rounded-lg hover:bg-blue-50 cursor-pointer border border-transparent hover:border-blue-200 transition"
            >
              <input
                type="radio"
                :name="'q' + index"
                :value="optIndex"
                v-model="quizAnswers[index]"
                class="w-4 h-4 text-blue-600"
              />
              <span class="ml-3 text-gray-600">{{ opt }}</span>
            </label>
          </div>
        </div>
        <button
          @click="submitQuiz"
          class="w-full bg-emerald-500 text-white py-3 rounded-xl font-bold hover:bg-emerald-600 transition"
        >
          Calificar
        </button>
      </div>
    </div>
  </div>
</template>
