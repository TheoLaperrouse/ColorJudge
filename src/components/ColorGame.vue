<template>
  <div
    class="w-screen h-screen flex flex-col items-center justify-center"
    :style="{ backgroundColor: currentColor }"
  >
    <div
      class="absolute top-4 left-4 bg-white backdrop-blur-sm p-3 rounded-lg shadow-sm border border-gray-200"
    >
      <p>Réponses : {{ currentColorStats.total }}</p>
    </div>

    <div class="bg-white p-4 rounded-2xl shadow flex gap-4">
      <button @click="makeGuess('blue')" class="px-4 py-2 bg-blue-500 text-white rounded">
        Bleu
      </button>
      <button @click="makeGuess('violet')" class="px-4 py-2 bg-purple-500 text-white rounded">
        Violet
      </button>
    </div>
    <div
      v-if="showModal"
      class="fixed top-4 right-4 bg-white p-4 rounded-2xl shadow-lg text-center pointer-events-none"
    >
      <h2 class="text-lg font-bold mb-2">Stats pour cette couleur</h2>
      <p>Bleu : {{ currentColorStats.blue }}%</p>
      <p>Violet : {{ currentColorStats.violet }}%</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { supabase } from '@/lib/supabase'
import Swal from 'sweetalert2'

const currentColor = ref('rgb(0,0,255)')
const showModal = ref(false)
const currentColorStats = ref({ blue: 0, violet: 0, total: 0 })

function generatePalette(): string[] {
  const palette: string[] = []
  const stepsR = 10
  const stepsB = 10
  const rMin = 60,
    rMax = 90
  const bMin = 165,
    bMax = 190

  for (let i = 0; i < stepsR; i++) {
    for (let j = 0; j < stepsB; j++) {
      const r = Math.round(rMin + ((rMax - rMin) * i) / (stepsR - 1))
      const b = Math.round(bMin + ((bMax - bMin) * j) / (stepsB - 1))
      palette.push(`rgb(${r},0,${b})`)
    }
  }
  return palette
}

const palette = generatePalette()

function randomAmbiguousColor() {
  const index = Math.floor(Math.random() * palette.length)
  return palette[index]
}

async function fetchCurrentColorStats(updateTotal = true) {
  const { data, error } = await supabase
    .from('color_responses')
    .select('guess')
    .eq('color_hex', currentColor.value)

  if (error || !data) return

  const total = data.length
  const blueCount = data.filter((d) => d.guess === 'blue').length
  const violetCount = data.filter((d) => d.guess === 'violet').length

  currentColorStats.value = {
    total: updateTotal ? total : currentColorStats.value.total,
    blue: total ? Math.round((blueCount / total) * 100) : 0,
    violet: total ? Math.round((violetCount / total) * 100) : 0,
  }
}

async function makeGuess(guess: 'blue' | 'violet') {
  await supabase.from('color_responses').insert([
    {
      user_id: 'guest',
      color_hex: currentColor.value,
      guess,
    },
  ])
  await fetchCurrentColorStats(false)

  Swal.fire({
    html: `
        <div class="flex justify-between w-full">
            <div class="text-left font-bold">
                Bleu : ${currentColorStats.value.blue}%
            </div>
            <div class="text-right font-bold">
                Violet : ${currentColorStats.value.violet}%
            </div>
        </div>
    `,
    background: `linear-gradient(90deg, 
        rgba(0, 0, 255, 0.3) 0% ${currentColorStats.value.blue}%, 
        rgba(128, 0, 128, 0.3) ${currentColorStats.value.blue}% 100%)`,
    color: 'white',
    timer: 2500,
    timerProgressBar: true,
    showConfirmButton: false,
    toast: true,
    position: 'top-end',
  })

  newRound()
}
const newRound = async () => {
  currentColor.value = randomAmbiguousColor() || ''
  await fetchCurrentColorStats()
}

onMounted(() => newRound())
</script>
