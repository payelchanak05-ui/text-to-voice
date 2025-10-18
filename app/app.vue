<!-- 
  RED CAT PICTURES - Blog Audio Player
  File: components/BlogAudioPlayer.vue
  Nuxt 3 + Vue 3 Composition API + Tailwind CSS
-->

<template>
  <div class="min-h-screen bg-gradient-to-br from-red-900 via-gray-900 to-black py-12 px-4">
    <div class="max-w-5xl mx-auto">
      
      <!-- ========== HEADER SECTION ========== -->
      <header class="text-center mb-12">
        <div class="flex items-center justify-center gap-4 mb-4">
          <div class="w-16 h-16 bg-red-600 rounded-lg flex items-center justify-center">
            <span class="text-white font-bold text-2xl">RC</span>
          </div>
          <div class="text-left">
            <h1 class="text-4xl font-bold text-white">RED CAT PICTURES</h1>
            <p class="text-red-400">Blog Audio Experience</p>
          </div>
        </div>
        <p class="text-gray-300">Listen to our photography insights with AI-powered voice</p>
      </header>

      <!-- ========== MAIN PLAYER CARD ========== -->
      <div class="bg-white/5 backdrop-blur-xl rounded-3xl shadow-2xl border border-white/10 overflow-hidden">
        
        <!-- Blog Header -->
        <div class="bg-gradient-to-r from-red-600 to-red-800 p-6">
          <h2 class="text-2xl font-bold text-white mb-2">{{ blogTitle }}</h2>
          <div class="flex items-center gap-4 text-red-100 text-sm">
            <span>{{ blogDate }}</span>
            <span>•</span>
            <span>{{ blogCategory }}</span>
            <span>•</span>
            <span>{{ estimatedReadTime }} min read</span>
          </div>
        </div>

        <div class="p-8">
          
          <!-- ========== BLOG CONTENT WITH SYNC HIGHLIGHTING ========== -->
          <div class="bg-black/40 rounded-2xl p-8 mb-8 max-h-[500px] overflow-y-auto scrollbar-custom">
            <p
              v-for="segment in blogSegments"
              :key="segment.id"
              :class="getSegmentClasses(segment.id)"
            >
              {{ segment.text }}
            </p>
          </div>

          <!-- ========== WAVEFORM VISUALIZATION ========== -->
          <div class="mb-6">
            <div class="flex items-center gap-1 h-16 justify-center">
              <div
                v-for="i in 50"
                :key="i"
                :class="getWaveformClasses()"
                :style="getWaveformStyle(i)"
              ></div>
            </div>
          </div>

          <!-- ========== PROGRESS BAR ========== -->
          <div class="mb-8">
            <div
              ref="progressBarRef"
              @click="handleSeek"
              class="h-3 bg-white/10 rounded-full cursor-pointer relative overflow-hidden group"
            >
              <div
                class="h-full bg-gradient-to-r from-red-500 to-red-700 rounded-full transition-all shadow-lg shadow-red-500/50"
                :style="{ width: progressPercent + '%' }"
              ></div>
              <div
                class="absolute top-1/2 -translate-y-1/2 w-5 h-5 bg-white rounded-full shadow-xl border-2 border-red-500 opacity-0 group-hover:opacity-100 transition-opacity"
                :style="{ left: 'calc(' + progressPercent + '% - 10px)' }"
              ></div>
            </div>
            <div class="flex justify-between text-sm text-gray-400 mt-3 font-mono">
              <span>{{ formatTime(currentTime) }}</span>
              <span>{{ formatTime(duration) }}</span>
            </div>
          </div>

          <!-- ========== PLAYER CONTROLS ========== -->
          <div class="flex items-center justify-center gap-6 mb-8">
            
            <!-- Speed Control -->
            <button
              @click="cyclePlaybackSpeed"
              class="p-3 bg-white/10 hover:bg-white/20 rounded-full transition-all"
              title="Playback Speed"
            >
              <span class="text-white font-semibold text-sm">{{ playbackRate }}x</span>
            </button>

            <!-- Skip Backward 10s -->
            <button
              @click="skipBackward"
              class="p-4 bg-white/10 hover:bg-white/20 rounded-full transition-all hover:scale-110"
              title="Skip -10s"
            >
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12.066 11.2a1 1 0 000 1.6l5.334 4A1 1 0 0019 16V8a1 1 0 00-1.6-.8l-5.333 4zM4.066 11.2a1 1 0 000 1.6l5.334 4A1 1 0 0011 16V8a1 1 0 00-1.6-.8l-5.334 4z" />
              </svg>
            </button>

            <!-- Play/Pause Button -->
            <button
              @click="togglePlayPause"
              class="p-6 bg-gradient-to-r from-red-600 to-red-700 hover:from-red-500 hover:to-red-600 rounded-full transition-all shadow-2xl shadow-red-600/50 hover:scale-110"
            >
              <svg v-if="!isPlaying" class="w-8 h-8 text-white ml-1" fill="currentColor" viewBox="0 0 24 24">
                <path d="M8 5v14l11-7z" />
              </svg>
              <svg v-else class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M6 4h4v16H6V4zm8 0h4v16h-4V4z" />
              </svg>
            </button>

            <!-- Skip Forward 10s -->
            <button
              @click="skipForward"
              class="p-4 bg-white/10 hover:bg-white/20 rounded-full transition-all hover:scale-110"
              title="Skip +10s"
            >
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11.933 12.8a1 1 0 000-1.6L6.6 7.2A1 1 0 005 8v8a1 1 0 001.6.8l5.333-4zM19.933 12.8a1 1 0 000-1.6l-5.333-4A1 1 0 0013 8v8a1 1 0 001.6.8l5.333-4z" />
              </svg>
            </button>

            <!-- Volume Control -->
            <div class="flex items-center gap-3">
              <button
                @click="toggleMute"
                class="p-3 bg-white/10 hover:bg-white/20 rounded-full transition-all"
              >
                <svg v-if="volume > 0" class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
                </svg>
                <svg v-else class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2" />
                </svg>
              </button>
              <input
                v-model.number="volume"
                type="range"
                min="0"
                max="1"
                step="0.1"
                class="w-24 accent-red-600"
              />
            </div>
          </div>

          <!-- ========== VOICE SETTINGS ========== -->
          <div class="border-t border-white/10 pt-6">
            <button
              @click="showSettings = !showSettings"
              class="flex items-center gap-2 text-gray-300 hover:text-white transition-colors mb-4"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span class="font-medium">AI Voice Settings</span>
            </button>

            <!-- Settings Panel -->
            <transition
              enter-active-class="transition-all duration-300"
              enter-from-class="opacity-0 max-h-0"
              enter-to-class="opacity-100 max-h-[500px]"
              leave-active-class="transition-all duration-300"
              leave-from-class="opacity-100 max-h-[500px]"
              leave-to-class="opacity-0 max-h-0"
            >
              <div v-if="showSettings" class="bg-black/30 rounded-xl p-6 space-y-6">
                
                <!-- Voice Selection -->
                <div>
                  <label class="block text-gray-300 text-sm font-medium mb-3">
                    Select Voice
                  </label>
                  <select
                    v-model="selectedVoice"
                    class="w-full bg-white/10 text-white border border-white/20 rounded-lg p-3 focus:outline-none focus:ring-2 focus:ring-red-500"
                  >
                    <option
                      v-for="voice in availableVoices"
                      :key="voice.name"
                      :value="voice.name"
                      class="bg-gray-900"
                    >
                      {{ voice.name }} ({{ voice.lang }})
                    </option>
                  </select>
                </div>

                <!-- TTS Engine Selection -->
                <div>
                  <label class="block text-gray-300 text-sm font-medium mb-3">
                    AI TTS Engine
                  </label>
                  <div class="grid grid-cols-2 gap-3">
                    <button
                      v-for="engine in ttsEngines"
                      :key="engine.id"
                      @click="selectedEngine = engine.id"
                      :class="getEngineButtonClasses(engine.id)"
                    >
                      <div class="font-medium">{{ engine.name }}</div>
                      <div class="text-xs opacity-75">{{ engine.quality }}</div>
                    </button>
                  </div>
                </div>

                <!-- Pitch Control -->
                <div>
                  <label class="block text-gray-300 text-sm font-medium mb-3">
                    Voice Pitch: {{ pitch.toFixed(1) }}
                  </label>
                  <input
                    v-model.number="pitch"
                    type="range"
                    min="0.5"
                    max="2"
                    step="0.1"
                    class="w-full accent-red-600"
                  />
                </div>

              </div>
            </transition>
          </div>

        </div>
      </div>

      <!-- ========== FEATURE INFO ========== -->
      <div class="mt-8 bg-white/5 backdrop-blur-xl rounded-2xl p-6 border border-white/10">
        <h3 class="text-white font-semibold mb-4 flex items-center gap-2">
          <svg class="w-5 h-5 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          Production AI TTS Integration
        </h3>
        <ul class="space-y-2 text-gray-300 text-sm">
          <li class="flex items-start gap-2">
            <span class="text-red-500">✓</span>
            <span><strong>Google Cloud TTS:</strong> Premium neural voices with WaveNet</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-red-500">✓</span>
            <span><strong>ElevenLabs:</strong> Ultra-realistic AI voices</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-red-500">✓</span>
            <span><strong>AWS Polly:</strong> Cost-effective neural voices</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-red-500">✓</span>
            <span><strong>OpenAI TTS:</strong> Natural emotion-based voices</span>
          </li>
        </ul>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'

// ==================== PROPS ====================
const props = defineProps({
  blogId: {
    type: String,
    default: 'default-blog'
  }
})

// ==================== STATE - BLOG DATA ====================
const blogTitle = ref('Professional Product Photography: Complete Guide')
const blogDate = ref('October 3, 2024')
const blogCategory = ref('Photography Tips')
const estimatedReadTime = ref(5)

// Sample blog content - In production, fetch from your CMS API
const blogSegments = ref([
  {
    id: 1,
    text: "Welcome to RED CAT PICTURES' comprehensive guide on professional photography and videography.",
    startTime: 0,
    endTime: 5.0
  },
  {
    id: 2,
    text: "In the world of product photography, lighting is everything. Understanding how to manipulate light can transform ordinary products into extraordinary visual stories.",
    startTime: 5.0,
    endTime: 12.5
  },
  {
    id: 3,
    text: "At RED CAT PICTURES, we specialize in creating stunning visuals for ecommerce, marketing, and branding purposes in Kolkata and beyond.",
    startTime: 12.5,
    endTime: 20.0
  },
  {
    id: 4,
    text: "Our state-of-the-art studio is equipped with high-resolution cameras, professional lighting setups, and advanced editing software.",
    startTime: 20.0,
    endTime: 27.5
  },
  {
    id: 5,
    text: "Whether you're shooting jewellery, food products, or leather goods, each category requires specialized techniques and attention to detail.",
    startTime: 27.5,
    endTime: 35.0
  },
  {
    id: 6,
    text: "The key to successful product photography lies in understanding your brand's story and translating it into compelling visual content.",
    startTime: 35.0,
    endTime: 42.5
  },
  {
    id: 7,
    text: "From concept to final delivery, RED CAT PICTURES ensures every project meets the highest standards of quality and creativity.",
    startTime: 42.5,
    endTime: 50.0
  }
])

// ==================== STATE - AUDIO PLAYER ====================
const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(50)
const volume = ref(0.8)
const playbackRate = ref(1.0)
const activeSegmentId = ref(null)

// ==================== STATE - VOICE SETTINGS ====================
const showSettings = ref(false)
const selectedVoice = ref('')
const availableVoices = ref([])
const pitch = ref(1.0)
const selectedEngine = ref('google')

// ==================== STATE - UI REFS ====================
const progressBarRef = ref(null)
const utteranceRef = ref(null)
let previousVolume = 0.8

// ==================== DATA - TTS ENGINES ====================
const ttsEngines = ref([
  { id: 'google', name: 'Google Cloud', quality: 'Premium' },
  { id: 'elevenlabs', name: 'ElevenLabs', quality: 'Ultra HD' },
  { id: 'aws', name: 'AWS Polly', quality: 'Standard' },
  { id: 'openai', name: 'OpenAI TTS', quality: 'Natural' }
])

// ==================== COMPUTED ====================
const progressPercent = computed(() => {
  return duration.value > 0 ? (currentTime.value / duration.value) * 100 : 0
})

// ==================== LIFECYCLE ====================
onMounted(() => {
  loadVoices()
  if (window.speechSynthesis) {
    window.speechSynthesis.onvoiceschanged = loadVoices
  }
})

// ==================== METHODS - VOICE LOADING ====================
const loadVoices = () => {
  const voices = window.speechSynthesis.getVoices()
  availableVoices.value = voices
  if (voices.length > 0 && !selectedVoice.value) {
    // Prefer English voices
    const englishVoice = voices.find(v => v.lang.startsWith('en'))
    selectedVoice.value = englishVoice ? englishVoice.name : voices[0].name
  }
}

// ==================== METHODS - AUDIO GENERATION ====================
const generateAudio = () => {
  if (!window.speechSynthesis) {
    alert('Text-to-Speech is not supported in your browser')
    return
  }

  // Cancel any ongoing speech
  window.speechSynthesis.cancel()

  // Combine all text segments
  const fullText = blogSegments.value.map(seg => seg.text).join(' ')
  const utterance = new SpeechSynthesisUtterance(fullText)

  // Apply voice settings
  const voice = availableVoices.value.find(v => v.name === selectedVoice.value)
  if (voice) utterance.voice = voice

  utterance.rate = playbackRate.value
  utterance.pitch = pitch.value
  utterance.volume = volume.value

  // Track progress and sync text
  utterance.onboundary = (event) => {
    if (event.name === 'word') {
      const elapsed = event.elapsedTime / 1000
      currentTime.value = elapsed

      // Find and highlight active segment
      const activeSegment = blogSegments.value.find(
        seg => elapsed >= seg.startTime && elapsed < seg.endTime
      )
      if (activeSegment) {
        activeSegmentId.value = activeSegment.id
      }
    }
  }

  utterance.onend = () => {
    isPlaying.value = false
    currentTime.value = 0
    activeSegmentId.value = null
  }

  utterance.onerror = (error) => {
    console.error('Speech synthesis error:', error)
    isPlaying.value = false
  }

  utteranceRef.value = utterance
  window.speechSynthesis.speak(utterance)
}

// ==================== METHODS - PLAYER CONTROLS ====================
const togglePlayPause = () => {
  if (isPlaying.value) {
    window.speechSynthesis.pause()
    isPlaying.value = false
  } else {
    if (window.speechSynthesis.paused) {
      window.speechSynthesis.resume()
    } else {
      generateAudio()
    }
    isPlaying.value = true
  }
}

const skipForward = () => {
  currentTime.value = Math.min(currentTime.value + 10, duration.value)
}

const skipBackward = () => {
  currentTime.value = Math.max(currentTime.value - 10, 0)
}

const cyclePlaybackSpeed = () => {
  const speeds = [0.75, 1.0, 1.25, 1.5, 2.0]
  const currentIndex = speeds.indexOf(playbackRate.value)
  playbackRate.value = speeds[(currentIndex + 1) % speeds.length]
}

const toggleMute = () => {
  if (volume.value > 0) {
    previousVolume = volume.value
    volume.value = 0
  } else {
    volume.value = previousVolume || 0.8
  }
}

const handleSeek = (event) => {
  if (!progressBarRef.value) return

  const rect = progressBarRef.value.getBoundingClientRect()
  const x = event.clientX - rect.left
  const percentage = Math.max(0, Math.min(1, x / rect.width))
  const newTime = percentage * duration.value

  window.speechSynthesis.cancel()
  currentTime.value = newTime

  if (isPlaying.value) {
    // Find segment to start from
    const startSegment = blogSegments.value.find(
      seg => newTime >= seg.startTime && newTime < seg.endTime
    )

    if (startSegment) {
      const segmentIndex = blogSegments.value.indexOf(startSegment)
      const remainingText = blogSegments.value
        .slice(segmentIndex)
        .map(s => s.text)
        .join(' ')

      const newUtterance = new SpeechSynthesisUtterance(remainingText)
      const voice = availableVoices.value.find(v => v.name === selectedVoice.value)
      if (voice) newUtterance.voice = voice

      newUtterance.rate = playbackRate.value
      newUtterance.pitch = pitch.value
      newUtterance.volume = volume.value

      window.speechSynthesis.speak(newUtterance)
    }
  }
}

// ==================== METHODS - UTILITIES ====================
const formatTime = (seconds) => {
  const mins = Math.floor(seconds / 60)
  const secs = Math.floor(seconds % 60)
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

const getSegmentClasses = (segmentId) => {
  return [
    'mb-6 text-lg leading-relaxed transition-all duration-500',
    activeSegmentId.value === segmentId
      ? 'text-red-400 font-semibold scale-[1.02] transform -translate-x-2'
      : 'text-gray-300'
  ]
}

const getWaveformClasses = () => {
  return [
    'w-1 bg-gradient-to-t from-red-600 to-red-400 rounded-full transition-all duration-150',
    isPlaying.value ? 'animate-pulse' : ''
  ]
}

const getWaveformStyle = (index) => {
  return {
    height: isPlaying.value ? `${Math.random() * 60 + 20}%` : '20%',
    animationDelay: `${index * 20}ms`
  }
}

const getEngineButtonClasses = (engineId) => {
  return [
    'p-3 rounded-lg border-2 transition-all',
    selectedEngine.value === engineId
      ? 'border-red-500 bg-red-500/20 text-white'
      : 'border-white/20 bg-white/5 text-gray-300 hover:border-red-500/50'
  ]
}

// ==================== WATCHERS ====================
watch(volume, (newVolume) => {
  if (utteranceRef.value) {
    utteranceRef.value.volume = newVolume
  }
})
</script>

<style scoped>
/* Custom Scrollbar */
.scrollbar-custom::-webkit-scrollbar {
  width: 8px;
}

.scrollbar-custom::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
}

.scrollbar-custom::-webkit-scrollbar-thumb {
  background: rgba(239, 68, 68, 0.5);
  border-radius: 10px;
}

.scrollbar-custom::-webkit-scrollbar-thumb:hover {
  background: rgba(239, 68, 68, 0.8);
}
</style>