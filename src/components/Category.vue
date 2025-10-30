<template>
  <section class="category my-12">
    <div class="container mx-auto px-4">
      <div class="flex overflow-x-auto scrollbar-hide space-x-4 pb-4">
        <div v-for="category in categories" :key="category.name" class="min-w-[180px] flex items-center gap-3 p-4 border border-gray-200 rounded-lg">
          <div class="w-10 h-10 flex items-center justify-center bg-gray-100 rounded-lg">
            <img :src="category.icon" :alt="category.name" class="w-6 h-6">
          </div>
          <div>
            <div class="flex items-center gap-2 mb-1">
              <h3 class="font-semibold text-gray-800 text-sm">{{ category.name }}</h3>
              <span class="text-xs text-gray-500">({{ category.count }})</span>
            </div>
            <a href="#" class="text-xs text-pink-500 font-medium">Show All</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Category',
  props: {
    categories: {
      type: Array,
      required: true
    }
  }
}
</script>