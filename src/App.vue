<script setup lang="ts">
import { computed, onMounted } from 'vue'
import SearchBar from './components/SearchBar.vue'
import FilterBar from './components/FilterBar.vue'
import StreamCard from './components/StreamCard.vue'
import { useStreamData } from './composables/useStreamData'
import type { URLSource } from './types'

const {
  rawData,
  filteredData,
  isLoading,
  error,
  filters,
  searchQuery,
  availablePlatforms,
  availableYears,
  availableSources,
  activeChips,
  clearAllFilters,
  fetchAndParse,
  selectedTitle,
} = useStreamData()

const streamTitles = computed(() =>
  rawData.value.map((s) => s.streamTitle).sort()
)

const selectedTitleValue = computed(() => selectedTitle.value)
const isSearchActive = computed(() => selectedTitle.value !== null)

function handleSelectedTitle(val: string | null) {
  if (selectedTitle.value !== undefined && selectedTitle.value !== null) {
    selectedTitle.value = val
  }
}

onMounted(fetchAndParse)
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <header class="z-8 border-b border-gray-200 bg-white sticky top-0 shadow-sm">
      <div class="mx-auto max-w-6xl px-4 py-5">
        <h1 class="mb-5 text-2xl font-bold text-gray-900">直播清單</h1>

        <div class="flex flex-col gap-4">
          <SearchBar
            v-model:query="searchQuery"
            :titles="streamTitles"
            :selected-title="selectedTitleValue"
            @selected-title="handleSelectedTitle"
          />
          <FilterBar
            :platforms="availablePlatforms"
            :years="availableYears"
            :sources="availableSources"
            :selected-platforms="filters.platforms"
            :selected-years="filters.years"
            :selected-sources="filters.sources"
            :is-popular="filters.isPopular"
            :is-collab="filters.isCollab"
            :chips="activeChips"
            :no-results="filteredData.length === 0"
            :disabled="isSearchActive"
            @update:selected-platforms="(v: string[]) => (filters.platforms = v)"
            @update:selected-years="(v: string[]) => (filters.years = v)"
            @update:selected-sources="(v: URLSource[]) => (filters.sources = v)"
            @update:is-popular="(v: boolean | null) => (filters.isPopular = v)"
            @update:is-collab="(v: boolean | null) => (filters.isCollab = v)"
            @remove-chip="(key: string) => {
              const chip = activeChips.find((c) => c.key === key)
              chip?.clear()
            }"
            @clear-all="clearAllFilters"
          />
        </div>
      </div>
    </header>

    <main class="mx-auto max-w-6xl px-4 py-6">
      <!-- 載入狀態：旋轉動畫 + 脈動效果 -->
      <div v-if="isLoading" class="flex flex-col items-center justify-center min-h-[400px]">
        <div class="relative">
          <!-- 旋轉的圓環 -->
          <div class="relative w-16 h-16">
            <div class="absolute inset-0 rounded-full border-4 border-gray-200"></div>
            <div class="absolute inset-0 rounded-full border-4 border-blue-500 border-t-transparent animate-[spin-slow_1s_linear_infinite]"></div>
          </div>
          <!-- 脈動的圓點 -->
          <div class="absolute -top-1 -right-1 flex gap-1.5">
            <div class="w-2 h-2 rounded-full bg-blue-500 animate-[pulse-dot_1s_ease-in-out_infinite]"></div>
            <div class="w-2 h-2 rounded-full bg-blue-500 animate-[pulse-dot_1s_ease-in-out_infinite] delay-200"></div>
            <div class="w-2 h-2 rounded-full bg-blue-500 animate-[pulse-dot_1s_ease-in-out_infinite] delay-400"></div>
          </div>
        </div>
        <p class="mt-6 text-gray-500 animate-pulse">載入中...</p>
      </div>

      <!-- 錯誤狀態：紅色閃爍背景 -->
      <div
        v-else-if="error"
        class="rounded-xl border border-red-200 bg-red-50 p-6 text-center text-red-700 flash-red"
      >
        <svg class="mx-auto h-12 w-12 text-red-500 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
        </svg>
        <p>載入失敗：{{ error }}</p>
        <p class="mt-2 text-sm text-red-600">請檢查網路連線並稍後再試</p>
      </div>

      <template v-else>
        <!-- 空狀態：脈動動畫 + 放大鏡圖標 -->
        <div v-if="!isLoading && filteredData.length === 0" class="flex flex-col items-center justify-center min-h-[300px]">
          <svg class="mx-auto h-20 w-20 text-gray-400 pulse-soft" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          <p class="mt-4 text-lg font-medium text-gray-600">沒有符合條件的直播</p>
          <p class="mt-2 text-sm text-gray-500">嘗試調整搜尋或過濾條件</p>
        </div>

        <!-- 有資料顯示 -->
        <div v-else>
          <p class="mb-4 text-sm font-medium text-gray-600">
            共 {{ filteredData.length }} 筆
          </p>

          <TransitionGroup
            v-if="filteredData.length"
            tag="div"
            name="card"
            class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4"
          >
            <StreamCard
              v-for="stream in filteredData"
              :key="stream.streamTitle + stream.streamedAt"
              :stream="stream"
            />
          </TransitionGroup>
        </div>
      </template>
    </main>
  </div>
</template>

<style>
/* 卡片依次出現的 stagger 效果 */
.card-enter-active,
.card-leave-active {
  transition: all 350ms cubic-bezier(0.32, 0, 0.23, 1);
}

.card-enter-from {
  opacity: 0;
  transform: translateY(12px) scale(0.95);
}

.card-enter-to {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.card-leave-active {
  transform: scale(0.95);
}

.card-leave-from {
  opacity: 1;
}

.card-leave-to {
  opacity: 0;
}

/* 卡片依次出現，每個比前一個慢 70ms */
.card:not(:last-child) {
  transition-delay: 70ms;
}

.card:nth-child(2) {
  transition-delay: 140ms;
}

.card:nth-child(3) {
  transition-delay: 210ms;
}

.card:nth-child(4) {
  transition-delay: 280ms;
}

.card:nth-child(5) {
  transition-delay: 350ms;
}

.card:nth-child(6) {
  transition-delay: 420ms;
}

.card:nth-child(7) {
  transition-delay: 490ms;
}

.card:nth-child(8) {
  transition-delay: 560ms;
}

.card:nth-child(9) {
  transition-delay: 630ms;
}

.card:nth-child(10) {
  transition-delay: 700ms;
}

.card:nth-child(11) {
  transition-delay: 770ms;
}

.card:nth-child(12) {
  transition-delay: 840ms;
}
</style>
