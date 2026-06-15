<template>
  <div class="flex h-screen">
    <!-- Sidebar -->
    <div class="w-72 bg-gray-900 p-4 flex flex-col gap-3 border-r border-gray-800 overflow-y-auto">
      <h1 class="text-lg font-bold text-cyan-400">地震波形 P/S 波分析</h1>

      <div>
        <label :class="[
          'block text-center py-2 rounded text-sm font-medium transition-colors',
          store.isLoading
            ? 'bg-gray-600 text-gray-400 cursor-not-allowed'
            : 'bg-cyan-500 text-black cursor-pointer hover:bg-cyan-400'
        ]">
          <span class="inline-flex items-center gap-2">
            <svg v-if="store.isLoading" class="animate-spin h-4 w-4" viewBox="0 0 24 24" fill="none">
              <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" class="opacity-25" />
              <path fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" class="opacity-75" />
            </svg>
            {{ store.isLoading ? '处理中...' : '上传 SAC/miniSEED' }}
          </span>
          <input type="file" @change="onUpload" :disabled="store.isLoading" class="hidden" />
        </label>
      </div>
      <button
        @click="store.loadMockData()"
        :disabled="store.isLoading"
        :class="[
          'py-2 rounded text-sm transition-colors flex items-center justify-center gap-2',
          store.isLoading
            ? 'bg-gray-700 text-gray-500 cursor-not-allowed'
            : 'bg-gray-800 hover:bg-gray-700'
        ]">
        <svg v-if="store.isLoading" class="animate-spin h-4 w-4" viewBox="0 0 24 24" fill="none">
          <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" class="opacity-25" />
          <path fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" class="opacity-75" />
        </svg>
        {{ store.isLoading ? '加载中...' : '加载模拟数据' }}
      </button>

      <!-- STA/LTA Parameters -->
      <div class="bg-gray-800 rounded-xl p-3 space-y-2">
        <h3 class="text-cyan-300 font-bold text-sm">STA/LTA 参数</h3>
        <div>
          <label class="text-gray-400 text-xs">STA 窗口: {{ store.staWindow.toFixed(1) }}s</label>
          <input
            type="range"
            v-model.number="store.staWindow"
            min="0.5" max="5" step="0.1"
            class="w-full"
            :disabled="store.isLoading"
            :class="store.isLoading ? 'opacity-50 cursor-not-allowed' : ''"
          />
        </div>
        <div>
          <label class="text-gray-400 text-xs">LTA 窗口: {{ store.ltaWindow.toFixed(1) }}s</label>
          <input
            type="range"
            v-model.number="store.ltaWindow"
            min="5" max="30" step="0.5"
            class="w-full"
            :disabled="store.isLoading"
            :class="store.isLoading ? 'opacity-50 cursor-not-allowed' : ''"
          />
        </div>
        <div>
          <label class="text-gray-400 text-xs">触发阈值: {{ store.threshold.toFixed(1) }}</label>
          <input
            type="range"
            v-model.number="store.threshold"
            min="1" max="10" step="0.5"
            class="w-full"
            :disabled="store.isLoading"
            :class="store.isLoading ? 'opacity-50 cursor-not-allowed' : ''"
          />
        </div>
        <button
          @click="runPick"
          :disabled="store.isLoading || !store.waveform"
          :class="[
            'w-full py-2 rounded text-sm transition-colors flex items-center justify-center gap-2',
            store.isLoading || !store.waveform
              ? 'bg-gray-600 text-gray-400 cursor-not-allowed'
              : 'bg-cyan-600 hover:bg-cyan-500'
          ]">
          <svg v-if="store.isLoading" class="animate-spin h-4 w-4" viewBox="0 0 24 24" fill="none">
            <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" class="opacity-25" />
            <path fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" class="opacity-75" />
          </svg>
          {{ !store.waveform ? '请先加载数据' : store.isLoading ? '拾取中...' : '运行自动拾取' }}
        </button>
      </div>

      <!-- Picks -->
      <div class="bg-gray-800 rounded-xl p-3">
        <h3 class="text-cyan-300 font-bold text-sm mb-2">震相拾取结果</h3>
        <div v-for="p in store.picks" :key="p.id" class="flex justify-between bg-gray-700 rounded p-2 mb-1 text-sm">
          <span :class="p.type === 'P' ? 'text-red-400' : 'text-blue-400'">{{ p.type }} 波</span>
          <span>{{ p.time.toFixed(2) }}s</span>
          <span class="text-gray-400">{{ (p.confidence * 100).toFixed(0) }}%</span>
        </div>
        <div v-if="!store.picks.length" class="text-gray-600 text-xs">加载数据后运行拾取</div>
      </div>

      <!-- Stations -->
      <div class="bg-gray-800 rounded-xl p-3">
        <h3 class="text-cyan-300 font-bold text-sm mb-2">台站分布</h3>
        <div v-for="s in store.stations" :key="s.id"
          @click="store.selectedStation = s"
          class="bg-gray-700 rounded p-2 mb-1 text-sm cursor-pointer hover:bg-gray-600"
          :class="store.selectedStation?.id === s.id ? 'ring-1 ring-cyan-500' : ''">
          {{ s.name }} <span class="text-gray-400 text-xs">({{ s.latitude.toFixed(1) }}, {{ s.longitude.toFixed(1) }})</span>
        </div>
      </div>

      <!-- Events -->
      <div class="bg-gray-800 rounded-xl p-3">
        <h3 class="text-cyan-300 font-bold text-sm mb-2">地震事件目录</h3>
        <div v-for="e in store.events" :key="e.id" class="bg-gray-700 rounded p-2 mb-1 text-xs">
          M{{ e.magnitude }} {{ e.location }}
          <div class="text-gray-500">深度 {{ e.depth }}km | {{ e.originTime.slice(0, 16) }}</div>
        </div>
      </div>
    </div>

    <!-- Main: Waveform Charts -->
    <div class="flex-1 flex flex-col gap-2 p-4 overflow-y-auto">
      <WaveformChart v-if="store.waveform" />
      <div v-else class="flex-1 flex items-center justify-center text-gray-600">
        请上传数据或加载模拟波形
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useSeismicStore } from './store/seismic'
import WaveformChart from './components/WaveformChart.vue'

const store = useSeismicStore()

function onUpload(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0]
  if (file) store.uploadAndAnalyze(file)
}

async function runPick() {
  const result = await store.staLtaPickingAsync()
  if (result.length) store.picks = result
}
</script>
