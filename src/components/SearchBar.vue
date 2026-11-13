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
    <div class="flex rounded-xl border border-gray-200 bg-white shadow-sm overflow-hidden transition focus-within:ring-2 focus-within:ring-indigo-100"
      :class="isOpen ? 'border-indigo-400' : ''">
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
          placeholder="搜尋直播标题..."
          class="w-full rounded-xl py-2.5 pl-10 pr-4 text-sm text-gray-900 outline-none transition placeholder:text-gray-400 focus:outline-none"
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
        class="cursor-pointer border-l border-l-gray-200 px-3 text-gray-500 hover:text-gray-700 transition"
        @click="localQuery = ''; props.selectedTitle && emit('selectedTitle', null)"
      >
        清除
      </button>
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
        class="absolute top-full left-0 right-0 mt-1 max-h-72 overflow-auto rounded-b-xl border-x border-b border-gray-200 bg-white shadow-lg z-10"
      >
        <div
          v-for="title in filteredTitles"
          :key="title"
          class="flex cursor-pointer items-center gap-2 px-3 py-1.5 text-sm text-gray-700 transition hover:bg-indigo-50 hover:text-indigo-900"
          @click="selectTitle(title)"
        >
          <svg class="h-4 w-4 shrink-0 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 7L15 17L5 17ZM15 7L21 13L15 13Z" />
          </svg>
          <span class="truncate">{{ title }}</span>
        </div>
      </div>
    </Transition>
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
