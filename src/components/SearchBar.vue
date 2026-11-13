<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps<{
  query: string
  titles: string[]
  selectedTitle: string | null
}>()

const emit = defineEmits<{
  'update:query': [value: string]
  'selectedTitle': [value: string | null]
}>()

const localQuery = ref('')
const isOpen = ref(false)

const rootEl = ref<HTMLDivElement | null>(null)
const inputRef = ref<HTMLInputElement | null>(null)

const filteredTitles = computed(() => {
  const q = localQuery.value.toLowerCase().trim()
  if (!q) return props.titles
  return props.titles.filter((title) => title.toLowerCase().includes(q))
})

onMounted(() => document.addEventListener('click', onDocumentClick))
onUnmounted(() => document.removeEventListener('click', onDocumentClick))

watch(() => props.selectedTitle, (val) => {
  console.log('[SearchBar] selectedTitle changed to:', val)
  localQuery.value = val || ''
}, { immediate: false })

function onDocumentClick(e: MouseEvent) {
  if (rootEl.value && !rootEl.value.contains(e.target as Node)) {
    closeDropdown()
  }
}

function closeDropdown() {
  isOpen.value = false
  localQuery.value = ''
  emit('selectedTitle', null)
}

function selectTitle(title: string) {
  console.log('[SearchBar] selectTitle called with:', title)
  emit('selectedTitle', title)
  isOpen.value = false
  localQuery.value = title
}

watch(localQuery, (val) => {
  if (!props.selectedTitle) {
    emit('update:query', val)
  }
})
</script>

<template>
  <div ref="rootEl" class="relative">
    <div class="flex rounded-xl border border-gray-200 bg-white shadow-sm overflow-hidden transition focus-within:ring-2 focus-within:ring-indigo-300"
      :class="isOpen ? 'border-indigo-500 ring-2 ring-indigo-100' : ''">
      <!-- Search icon + input -->
      <div class="relative flex items-center flex-1">
        <svg
          class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-400"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
          />
        </svg>
        <input
          ref="inputRef"
          type="text"
          :value="localQuery"
          placeholder="搜尋標題或直接選取"
          class="w-full rounded-xl py-3 pl-10 pr-4 text-base text-gray-900 placeholder:text-gray-400 outline-none transition placeholder:italic focus:outline-none focus:ring-2 focus:ring-indigo-300 focus-within:border-indigo-300"
          @input="localQuery = ($event.target as HTMLInputElement).value"
          @focus="isOpen = true"
          @keydown.esc="closeDropdown"
        />
        <button
          v-if="localQuery"
          class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600"
          @click="localQuery = ''; inputRef?.focus()"
        >
          <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Clear button -->
      <button
        v-if="localQuery || props.selectedTitle"
        class="cursor-pointer border-l border-l-gray-200 px-3 py-1.5 text-sm font-medium transition hover:text-red-600"
        :class="localQuery ? 'text-red-600' : 'text-gray-400'"
        @click="localQuery = ''; props.selectedTitle && emit('selectedTitle', null)"
      >
        清除
      </button>
    </div>

    <!-- No results hint -->
    <div v-if="isOpen && filteredTitles.length === 0 && localQuery" class="p-4 text-center text-sm text-gray-500">
      找不到匹配的直播標題，請嘗試其他關鍵字
    </div>

    <!-- Result count hint (below search box) -->
    <div v-if="filteredTitles.length > 0" class="px-3 py-1.5 text-xs text-gray-500 flex items-center gap-1">
      <svg class="h-3 w-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 5v10m3-3h6M6 7h12m-6 10h6m-6-2h6m-6-2h6m-6-2h6" />
      </svg>
      顯示 {{ filteredTitles.length }} 條可選取結果
    </div>

    <!-- Dropdown -->
    <Transition
      v-if="filteredTitles.length > 0"
      name="dropdown"
      appear
    >
      <div
        v-show="isOpen"
        ref="listRef"
        class="absolute top-full left-0 right-0 mt-1.5 max-h-72 overflow-auto rounded-b-lg border-x border-b border-gray-200 bg-white shadow-lg z-10"
      >
        <div
          v-for="title in filteredTitles"
          :key="title"
          class="flex cursor-pointer items-center gap-1.5 px-2.5 py-1.5 text-sm text-gray-700 transition hover:bg-indigo-50 hover:text-indigo-900 hover:border-indigo-200"
          @click="selectTitle(title)"
        >
          <svg class="h-4 w-4 shrink-0 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 7L15 17L5 17ZM15 7L21 13L15 13Z" />
          </svg>
          <span class="truncate font-medium text-gray-900 hover:text-indigo-700">{{ title }}</span>
        </div>
      </div>
    </Transition>

    <!-- Selected title hint (above search box) -->
    <div v-if="selectedTitle" class="px-3 py-1 text-xs text-gray-600 flex items-center gap-1">
      <svg class="h-3 w-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
      已選取：{{ selectedTitle }}
    </div>
  </div>
</template>

<style>
.dropdown-enter-active {
  opacity: 0;
  transform: translateY(-8px);
}
.dropdown-enter-to {
  opacity: 1;
  transform: translateY(0);
}
.dropdown-leave-active {
  opacity: 0;
  transform: translateY(-8px);
}
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
