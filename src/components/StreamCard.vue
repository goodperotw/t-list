<script setup lang="ts">
import type { Stream } from '../types'
import { ExternalLink, Flame, Handshake } from '@lucide/vue'

const props = defineProps<{ stream: Stream }>()

function sourceLabel(source: string): string {
  if (source === 'youtube') return 'YouTube'
  if (source === 'twitch') return 'Twitch'
  return source
}

function sourceColor(source: string): string {
  if (source === 'youtube') return 'bg-red-50 text-red-700'
  if (source === 'twitch') return 'bg-purple-50 text-purple-700'
  return 'bg-gray-100 text-gray-700'
}

function typeColor(type: string): string {
  if (type === '實況存檔') return 'bg-blue-50 text-blue-700'
  if (type === '實況影片') return 'bg-green-50 text-green-700'
  if (type === '實況清單') return 'bg-amber-50 text-amber-700'
  return 'bg-gray-100 text-gray-500'
}

</script>


<template>
  <div class="rounded-xl border border-gray-200 bg-white p-5 shadow-sm transition shadow-md hover:shadow-lg focus-within:shadow-lg">
    <!-- 主要資訊層級：標題 - 手機版優先展示 -->
    <h2 class="mb-3 text-xl sm:text-2xl font-bold leading-relaxed text-gray-900 break-words">
      {{ stream.streamTitle }}
    </h2>

    <!-- 次要資訊層級：平台與時間 - 手機版優先展示 -->
    <div class="mb-3 flex flex-wrap items-center flex-wrap gap-2 text-sm sm:text-base">
      <span class="rounded-md bg-gray-100 px-2.5 py-1 font-semibold text-gray-900 shadow-sm cursor-default select-none">
        {{ stream.platform }}
      </span>
      <span class="text-gray-500 font-normal">
        {{ stream.streamedAt }}
      </span>
      <span
        v-if="stream.isPopular"
        class="rounded-full bg-rose-50 px-2.5 py-1 font-semibold text-rose-700 cursor-default select-none"
      >
        <Flame class="h-3.5 w-3.5 inline mr-0.5" /> 人氣
      </span>
      <span
        v-if="stream.isCollab"
        class="rounded-full bg-sky-50 px-2.5 py-1 font-semibold text-sky-700 cursor-default select-none"
      >
        <Handshake class="h-3.5 w-3.5 inline mr-0.5" /> 聯動
      </span>
    </div>

    <!-- 連結區域：更低的資訊密度 -->
    <div class="mt-2 border-t border-gray-100 pt-3 sm:pt-4">
      <div v-if="stream.urls.length" class="flex flex-col gap-3">
        <a
          v-if="stream.firstYouTubeURL"
          :href="stream.firstYouTubeURL"
          target="_blank"
          rel="noopener noreferrer"
          class="block"
        >
          <img :src="stream.thumbnailURL" class="h-24 sm:h-34 w-full rounded-lg object-cover shadow-sm" />
        </a>
        <a
          v-for="(u, i) in stream.urls"
          :key="i"
          :href="u.url"
          target="_blank"
          rel="noopener noreferrer"
          class="group flex items-center gap-2 rounded-lg border border-gray-200 bg-white px-3 py-2.5 text-sm transition shadow-sm hover:border-indigo-300 hover:bg-indigo-50/50 hover:shadow-md hover:shadow-indigo-100 hover:-translate-y-0.5"
        >
          <span
            v-if="u.source === 'youtube'"
            class="text-red-600"
          >
            <svg class="h-3.5 w-3.5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M19.615 3.184C19.615 3.184 19.615 3.184 19.615 3.184c-.282-.667-.997-1.184-1.776-1.184H5.161C4.382 2 3.667 2.517 3.667 3.184v17.632c0 .667.715 1.184 1.494 1.184h12.678c.779 0 1.494-.517 1.494-1.184V6.21c0-.667-.715-1.029-1.494-1.029zM8.925 17.484V10.18l6.264 3.652-6.264 3.652z"/>
            </svg>
          </span>
          <span
            v-else-if="u.source === 'twitch'"
            class="text-purple-600"
          >
            <svg class="h-3.5 w-3.5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M11.571 4.714h1.715c.293 0 .517.224.517.517V6h1.414c2.121 0 3.857 1.736 3.857 3.857v6.286c0 2.121-1.736 3.857-3.857 3.857h-1.414v1.414c0 .293-.224.517-.517.517h-1.715c-.293 0-.517-.224-.517-.517v-1.414H8.143C6.022 19.714 4.286 17.978 4.286 15.857v-6.286C4.286 7.45 6.022 4.714 8.143 4.714h3.428zm-1.714 2.857v2.857h2.286V7.571H9.857zm5.714 0v2.857h2.286V7.571h-2.286z"/>
            </svg>
          </span>
          <span
            v-else
            class="text-gray-400"
          >
            <svg class="h-3.5 w-3.5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 2C6.477 2 2 6.477 2 12s4.477 10 10 10 10-4.477 10-10S17.523 2 12 2zm0 18c-4.411 0-8-3.589-8-8s3.589-8 8-8 8 3.589 8 8-3.589 8-8 8zm-1-13h2v6h-2zm0 8h2v2h-2z"/>
            </svg>
          </span>
          <span
            :class="sourceColor(u.source)"
            class="shrink-0 rounded-full px-2 py-0.5 text-xs font-semibold truncate"
          >
            {{ sourceLabel(u.source) }}
          </span>
          <span
            :class="typeColor(u.type)"
            class="shrink-0 rounded-full px-2 py-0.5 text-xs font-medium truncate"
          >
            {{ u.type }}
          </span>
          <span class="truncate text-gray-600 group-hover:text-gray-900 flex-1">
            {{ u.title !== u.type ? u.title : '' }}
          </span>
          <ExternalLink class="ml-auto h-3.5 w-3.5 shrink-0 text-gray-400 group-hover:text-indigo-600 focus:outline-none" />
        </a>
      </div>
      <p v-else class="text-sm text-gray-400">無連結</p>
    </div>
  </div>
</template>
