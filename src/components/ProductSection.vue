<template>
  <section class="product-container my-12">
    <div class="container mx-auto px-4">
      <div class="flex flex-col md:flex-row gap-8">
        <!-- Sidebar -->
        <div class="w-full md:w-1/4">
          <div class="bg-white border border-gray-200 rounded-lg p-5 mb-6">
            <div class="flex justify-between items-center mb-5 pb-3 border-b border-gray-200">
              <h2 class="font-semibold text-gray-800">Category</h2>
              <button class="md:hidden text-gray-500" @click="sidebarOpen = !sidebarOpen">
                <ion-icon name="close-outline"></ion-icon>
              </button>
            </div>

            <div :class="['accordion-container', { 'hidden md:block': !sidebarOpen }]">
              <div v-for="(category, index) in sidebarCategories" :key="index" class="mb-4 last:mb-0">
                <button class="w-full flex justify-between items-center text-gray-700 font-medium py-2" @click="toggleSidebarAccordion(index)">
                  <div class="flex items-center gap-2">
                    <img :src="category.icon" :alt="category.name" class="w-5 h-5">
                    <span>{{ category.name }}</span>
                  </div>
                  <ion-icon :name="sidebarAccordionOpen[index] ? 'remove-outline' : 'add-outline'"></ion-icon>
                </button>

                <div class="mt-2 pl-7 overflow-hidden transition-all duration-300" :class="sidebarAccordionOpen[index] ? 'max-h-96' : 'max-h-0'">
                  <a v-for="(item, itemIndex) in category.items" :key="itemIndex" href="#" class="flex justify-between items-center py-2 text-sm text-gray-600 border-b border-gray-100 last:border-0">
                    <span>{{ item.name }}</span>
                    <span class="text-xs bg-gray-100 px-2 py-1 rounded">{{ item.stock }}</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Best Sellers -->
          <div class="bg-white border border-gray-200 rounded-lg p-5">
            <h3 class="font-semibold text-gray-800 mb-4">Best Sellers</h3>

            <div class="space-y-4">
              <div v-for="product in bestSellers" :key="product.name" class="flex gap-3">
                <div class="w-16 h-16 flex-shrink-0 border border-gray-200 rounded overflow-hidden">
                  <img :src="product.image" :alt="product.name" class="w-full h-full object-cover">
                </div>

                <div>
                  <a href="#" class="font-medium text-gray-800 text-sm hover:text-pink-500">{{ product.name }}</a>
                  <div class="flex text-yellow-400 text-xs my-1">
                    <ion-icon v-for="star in 5" :key="star" name="star"></ion-icon>
                  </div>
                  <div class="flex items-center gap-2">
                    <span class="text-pink-500 font-semibold">${{ product.price }}</span>
                    <span class="text-gray-500 text-sm line-through">${{ product.originalPrice }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Main Product Area -->
        <div class="w-full md:w-3/4">
          <!-- New Arrivals -->
          <div class="mb-10">
            <h2 class="text-xl font-semibold text-gray-800 mb-6 border-b border-gray-200 pb-2">New Arrivals</h2>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
              <div v-for="product in newArrivals" :key="product.name" class="border border-gray-200 rounded-lg overflow-hidden group hover:shadow-md transition-shadow">
                <div class="relative overflow-hidden">
                  <img :src="product.image" :alt="product.name" class="w-full h-48 object-cover group-hover:scale-105 transition-transform duration-300">
                  <span class="absolute top-3 left-3 bg-green-500 text-white text-xs px-2 py-1 rounded">New</span>

                  <div class="absolute top-3 right-3 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                    <button class="bg-white text-gray-700 p-2 rounded-full shadow-md hover:text-pink-500 mb-2">
                      <ion-icon name="heart-outline"></ion-icon>
                    </button>
                    <button class="bg-white text-gray-700 p-2 rounded-full shadow-md hover:text-pink-500">
                      <ion-icon name="eye-outline"></ion-icon>
                    </button>
                  </div>
                </div>

                <div class="p-4">
                  <a href="#" class="text-xs text-pink-500 font-medium uppercase">{{ product.category }}</a>
                  <a href="#" class="block font-medium text-gray-800 mt-1 mb-2 hover:text-pink-500">{{ product.name }}</a>

                  <div class="flex items-center gap-2">
                    <span class="text-pink-500 font-semibold">${{ product.price }}</span>
                    <span class="text-gray-500 text-sm line-through">${{ product.originalPrice }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

defineProps({
  sidebarCategories: {
    type: Array,
    required: true
  },
  bestSellers: {
    type: Array,
    required: true
  },
  newArrivals: {
    type: Array,
    required: true
  }
});

const sidebarOpen = ref(true);
const sidebarAccordionOpen = ref({});

const toggleSidebarAccordion = (index) => {
  sidebarAccordionOpen.value[index] = !sidebarAccordionOpen.value[index];
};
</script>