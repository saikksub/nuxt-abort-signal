<template>
  <div class="h-auto flex justify-center py-6 overflow-y-none">
    <div class="w-[500px]">
      <div class="w-full space-y-6">
        <div class="bg-gray-100 w-full sticky top-3 p-3 shadow-xl border border-gray-300">
          <div class="flex items-center gap-3 h-full">
            <button @click="() => refresh()" class="bg-blue-500 hover:bg-blue-600 text-white px-3 py-2 rounded-md text-sm">
              Request
            </button>
            <button @click="() => clear()" class="bg-gray-200 hover:bg-gray-300 text-gray-600 border border-gray-300 px-3 py-2 rounded-md text-sm">
              Cancel Request
            </button>
          </div>
        </div>
        
        <div class="flex items-center justify-center h-12">
          <label v-if="status === 'success'" class="bg-green-600 text-white text-xs px-3 py-1 rounded-full">Success</label>
          <label v-else-if="status === 'error'" class="bg-red-600 text-white text-xs px-3 py-1 rounded-full">{{ error }}</label>
          <label v-else-if="status === 'idle'" class="bg-gray-600 text-white text-xs px-3 py-1 rounded-full">Idle</label>
          <label v-else-if="status === 'pending'" class="bg-yellow-600 text-white text-xs px-3 py-1 rounded-full">Pending</label>
        </div>

        <div v-if="status === 'pending'">
          <div class="flex items-center justify-center h-24">
            Loading ...
          </div>
        </div>
        <div v-else class="space-y-3">
          <div
            v-for="item in data?.posts"
            :key="`post-${item.userId}`"
            class="border border-gray-300 rounded-md p-3"
          >
            <p class="font-medium text-lg">
              {{ item.title }}
            </p>
            <p class="text-sm text-gray-600">
              {{ item.body }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const baseURL = 'https://dummyjson.com/posts?delay=3000';

type PostType = {
  userId: Number
  title: String
  body: String
}

const { data, refresh, error, clear, status } = useAsyncData<{ posts: PostType[] }>('posts', (_nuxtApp, { signal }) =>
  $fetch(baseURL, { signal })
)
</script>
