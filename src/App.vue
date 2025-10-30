
<template>
  <div class="font-sans bg-white">
    <!-- Overlay -->
    <div
        class="fixed inset-0 bg-black bg-opacity-50 z-40 transition-opacity duration-300"
        :class="overlayActive ? 'opacity-100 pointer-events-auto' : 'opacity-0 pointer-events-none'"
        @click="closeAllModals">
    </div>

    <!-- Newsletter Modal -->
    <div
        class="fixed inset-0 flex items-center justify-center z-50 transition-all duration-300"
        :class="newsletterModal ? 'opacity-100 visible' : 'opacity-0 invisible'">
      <div class="absolute inset-0 bg-black bg-opacity-50" @click="newsletterModal = false"></div>
      <div class="bg-white rounded-lg overflow-hidden max-w-md w-full mx-4 z-10 scale-up">
        <button class="absolute top-3 right-3 bg-pink-500 text-white p-1 rounded" @click="newsletterModal = false">
          <ion-icon name="close-outline" class="text-lg"></ion-icon>
        </button>

        <div class="p-8 text-center">
          <img src="https://i.postimg.cc/mrLjrxtC/newsletter.png" alt="Newsletter" class="w-40 h-40 mx-auto mb-6">

          <h3 class="text-xl font-semibold text-gray-800 mb-2">Subscribe Newsletter</h3>
          <p class="text-gray-600 mb-6">Subscribe to the <b>Scorp-Zone</b> to get latest products and discount update</p>

          <form @submit.prevent="subscribeNewsletter">
            <input
                type="email"
                v-model="email"
                placeholder="Email Address"
                class="w-full px-4 py-2 border border-gray-300 rounded mb-4"
                required>
            <button type="submit" class="bg-gray-900 text-white px-6 py-2 rounded uppercase text-sm font-semibold hover:bg-pink-500 transition-colors">
              Subscribe
            </button>
          </form>
        </div>
      </div>
    </div>

    <!-- Notification Toast -->
    <div
        class="fixed left-5 bottom-5 bg-white max-w-xs w-full flex items-start gap-4 p-4 rounded-lg shadow-lg z-50 transition-transform duration-500"
        :class="notificationVisible ? 'translate-x-0' : '-translate-x-full'">
      <button class="absolute top-2 right-2 text-gray-500" @click="notificationVisible = false">
        <ion-icon name="close-outline"></ion-icon>
      </button>

      <div class="w-16 h-14 border border-gray-200 rounded overflow-hidden flex-shrink-0">
        <img src="https://i.postimg.cc/6qd3mpCv/jewellery-1.jpg" alt="Ocean Golden Tear Earrings" class="w-full h-full object-cover">
      </div>

      <div>
        <p class="text-xs text-gray-500">Someone just bought this item</p>
        <p class="text-sm font-medium text-gray-800">Ocean Golden Drop Earrings</p>
        <p class="text-xs text-gray-500">2 Minutes ago</p>
      </div>
    </div>

    <!-- Header -->
    <header class="sticky top-0 z-30 bg-white shadow-sm">
      <!-- Top Header -->
      <div class="bg-gray-100 py-2 border-b border-gray-200 hidden md:block">
        <div class="container mx-auto px-4 flex justify-between items-center">
          <ul class="flex space-x-4">
            <li v-for="social in socialLinks" :key="social.name">
              <a :href="social.link" class="text-gray-600 hover:text-pink-500">
                <ion-icon :name="social.icon"></ion-icon>
              </a>
            </li>
          </ul>

          <div class="text-sm text-gray-600">
            <p><b>Free Shipping</b> This week Order Over - $55</p>
          </div>

          <div class="flex space-x-4">
            <select class="text-sm bg-transparent border-none focus:ring-0">
              <option value="usd">USD $</option>
              <option value="eur">EUR €</option>
            </select>

            <select class="text-sm bg-transparent border-none focus:ring-0">
              <option value="en-US">English</option>
              <option value="es-ES">Español</option>
              <option value="fr">Français</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Main Header -->
      <div class="container mx-auto px-4 py-4">
        <div class="flex items-center justify-between">
          <a href="#" class="flex items-center">
            <img src="" alt="Logo" class="h-9">
          </a>

          <div class="hidden md:flex flex-1 max-w-xl mx-10 relative">
            <input
                type="text"
                placeholder="Enter your product name"
                class="w-full px-4 py-2 border border-gray-300 rounded-l focus:outline-none focus:ring-1 focus:ring-pink-500">
            <button class="bg-gray-900 text-white px-4 rounded-r hover:bg-pink-500 transition-colors">
              <ion-icon name="search-outline"></ion-icon>
            </button>
          </div>

          <div class="flex items-center space-x-4">
            <button class="text-2xl text-gray-700 hover:text-pink-500">
              <ion-icon name="person-outline"></ion-icon>
            </button>

            <button class="text-2xl text-gray-700 hover:text-pink-500 relative">
              <ion-icon name="heart-outline"></ion-icon>
              <span class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">0</span>
            </button>

            <button class="text-2xl text-gray-700 hover:text-pink-500 relative">
              <ion-icon name="bag-handle-outline"></ion-icon>
              <span class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">0</span>
            </button>
          </div>
        </div>
      </div>

      <!-- Desktop Navigation -->

      <nav class="hidden md:block border-t border-gray-200">
        <div class="container mx-auto px-4">
          <ul class="flex justify-center space-x-8">
            <li v-for="(item, index) in navItems" :key="index" class="relative group py-4">
              <a :href="item.link" class="text-sm font-semibold text-gray-700 uppercase hover:text-pink-500 transition-colors">
                {{ item.title }}
              </a>

              <!-- Dropdowns -->
              <div
                  v-if="item.dropdown"
                  class="dropdown-container absolute left-1/2 top-full -translate-x-1/2 w-full max-w-6xl bg-white shadow-xl rounded-md p-5 z-50 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-300 transform group-hover:-translate-y-0 translate-y-2"
              >
                <div class="grid grid-cols-4 gap-4 w-full bg-white">
                  <div v-for="(panel, panelIndex) in item.dropdown" :key="panelIndex" class="dropdown-panel bg-white">
                    <h3 class="font-semibold text-gray-800 border-b border-gray-200 pb-2 mb-3">
                      <a :href="panel.link">{{ panel.title }}</a>
                    </h3>
                    <ul class="space-y-2 mb-4">
                      <li v-for="(link, linkIndex) in panel.links" :key="linkIndex">
                        <a :href="link.link" class="text-sm text-gray-600 hover:text-pink-500">{{ link.text }}</a>
                      </li>
                    </ul>
                    <div class="mt-auto bg-gray-200 p-4 rounded-lg text-center">
                      <img :src="panel.image" :alt="panel.title" class="w-full h-32 object-cover mb-2 rounded">
                      <p class="text-sm font-medium text-gray-800">{{ panel.title }} Collection</p>
                      <p class="text-xs text-gray-500">Flat {{ panel.discount || '30' }}% off</p>
                      <a href="#" class="inline-block bg-blue-500 text-white px-3 py-1 rounded text-sm mt-2 hover:bg-blue-600">Shop Now</a>
                    </div>
                  </div>
                </div>
              </div>
            </li>
          </ul>
        </div>
      </nav>

      <!-- Mobile Bottom Navigation -->
      <div class="fixed bottom-0 left-0 right-0 bg-white shadow-lg md:hidden flex justify-around items-center p-3 z-30">
        <button @click="toggleMobileMenu" class="text-2xl text-gray-700">
          <ion-icon name="menu-outline"></ion-icon>
        </button>

        <button class="text-2xl text-gray-700 relative">
          <ion-icon name="bag-handle-outline"></ion-icon>
          <span class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">0</span>
        </button>

        <button class="text-2xl text-gray-700">
          <ion-icon name="home-outline"></ion-icon>
        </button>

        <button class="text-2xl text-gray-700 relative">
          <ion-icon name="heart-outline"></ion-icon>
          <span class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">0</span>
        </button>

        <button @click="toggleMobileMenu" class="text-2xl text-gray-700">
          <ion-icon name="grid-outline"></ion-icon>
        </button>
      </div>

      <!-- Mobile Navigation Menu -->
      <div
          class="fixed top-0 left-0 h-full w-80 bg-white shadow-xl z-40 transform transition-transform duration-300 overflow-y-auto"
          :class="mobileMenuOpen ? 'translate-x-0' : '-translate-x-full'">
        <div class="p-4 border-b border-gray-200 flex justify-between items-center">
          <h2 class="text-lg font-semibold text-pink-500">Menu</h2>
          <button @click="mobileMenuOpen = false" class="text-2xl text-gray-700">
            <ion-icon name="close-outline"></ion-icon>
          </button>
        </div>

        <ul class="p-4">
          <li v-for="(item, index) in mobileNavItems" :key="index" class="border-b border-gray-200 py-3">
            <div v-if="item.children" class="accordion-item">
              <button class="w-full flex justify-between items-center text-gray-700 font-medium" @click="toggleAccordion(index)">
                <span>{{ item.title }}</span>
                <ion-icon :name="accordionOpen[index] ? 'remove-outline' : 'add-outline'"></ion-icon>
              </button>

              <div class="mt-2 pl-4 overflow-hidden transition-all duration-300" :class="accordionOpen[index] ? 'max-h-96' : 'max-h-0'">
                <a v-for="(child, childIndex) in item.children" :key="childIndex" :href="child.link" class="block py-2 text-gray-600 text-sm">
                  {{ child.text }}
                </a>
              </div>
            </div>

            <a v-else :href="item.link" class="block text-gray-700 font-medium">{{ item.title }}</a>
          </li>
        </ul>

        <div class="p-4 border-t border-gray-200">
          <div class="mb-6">
            <button class="w-full flex justify-between items-center text-gray-700 font-medium" @click="toggleAccordion('language')">
              <span>Language</span>
              <ion-icon name="caret-back-outline" :class="accordionOpen['language'] ? 'rotate-90' : '-rotate-90'"></ion-icon>
            </button>

            <div class="mt-2 pl-4 overflow-hidden transition-all duration-300" :class="accordionOpen['language'] ? 'max-h-96' : 'max-h-0'">
              <a href="#" class="block py-2 text-gray-600 text-sm">English</a>
              <a href="#" class="block py-2 text-gray-600 text-sm">Español</a>
              <a href="#" class="block py-2 text-gray-600 text-sm">French</a>
            </div>
          </div>

          <div class="mb-6">
            <button class="w-full flex justify-between items-center text-gray-700 font-medium" @click="toggleAccordion('currency')">
              <span>Currency</span>
              <ion-icon name="caret-back-outline" :class="accordionOpen['currency'] ? 'rotate-90' : '-rotate-90'"></ion-icon>
            </button>

            <div class="mt-2 pl-4 overflow-hidden transition-all duration-300" :class="accordionOpen['currency'] ? 'max-h-96' : 'max-h-0'">
              <a href="#" class="block py-2 text-gray-600 text-sm">USD $</a>
              <a href="#" class="block py-2 text-gray-600 text-sm">EUR €</a>
            </div>
          </div>

          <div class="flex justify-center space-x-4 mt-6">
            <a v-for="social in socialLinks" :key="social.name" :href="social.link" class="bg-gray-100 text-gray-700 p-2 rounded-lg">
              <ion-icon :name="social.icon"></ion-icon>
            </a>
          </div>
        </div>
      </div>
    </header>

    <main class="pb-20 md:pb-0">
      <!-- Banner Slider -->
      <section class="banner relative mt-4 md:mt-8">
        <div class="container mx-auto px-4">
          <div class="relative overflow-hidden rounded-xl h-64 md:h-96">
            <div class="absolute inset-0 flex transition-transform duration-500" :style="`transform: translateX(-${currentSlide * 100}%)`">
              <div v-for="(slideItem, index) in slides" :key="index" class="min-w-full h-full relative">
                <img :src="slideItem.image" :alt="slideItem.title" class="w-full h-full object-cover">
                <div class="absolute inset-0 bg-black bg-opacity-40 flex items-center">
                  <div class="text-white p-8 max-w-md">
                    <p class="text-sm md:text-base uppercase tracking-wider mb-2">{{ slideItem.subtitle }}</p>
                    <h2 class="text-2xl md:text-4xl font-bold mb-4">{{ slideItem.title }}</h2>
                    <p class="mb-4">Starting at <b class="text-xl">${{ slideItem.price }}</b></p>
                    <a href="#" class="inline-block bg-pink-500 text-white px-6 py-2 rounded-md text-sm font-semibold hover:bg-pink-600 transition-colors">
                      Shop Now
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Navigation Arrows -->
            <button @click="prevSlide" class="absolute left-2 top-1/2 transform -translate-y-1/2 bg-white bg-opacity-80 rounded-full p-2">
              <ion-icon name="chevron-back-outline" class="text-xl"></ion-icon>
            </button>
            <button @click="nextSlide" class="absolute right-2 top-1/2 transform -translate-y-1/2 bg-white bg-opacity-80 rounded-full p-2">
              <ion-icon name="chevron-forward-outline" class="text-xl"></ion-icon>
            </button>

            <!-- Dots Indicator -->
            <div class="absolute bottom-4 left-1/2 transform -translate-x-1/2 flex space-x-2">
              <button
                  v-for="(slideItem, index) in slides"
                  :key="index"
                  @click="setSlide(index)"
                  class="w-3 h-3 rounded-full transition-colors"
                  :class="currentSlide === index ? 'bg-white' : 'bg-white bg-opacity-50'">
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- Categories -->
      <Category :categories="categories" />


      <!-- Product Section -->
    <ProductSection :sidebar-categories="sidebarCategories" :best-sellers="bestSellers" :new-arrivals="newArrivals" />

    </main>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import Category from './components/Category.vue';
import ProductSection from './components/ProductSection.vue';

/* State */
const overlayActive = ref(false);
const newsletterModal = ref(true);
const notificationVisible = ref(true);
const mobileMenuOpen = ref(false);
const currentSlide = ref(0);

/* Accordions */
const accordionOpen = ref({});
const sidebarAccordionOpen = ref({});

/* Data */
const email = ref('');
const socialLinks = [
  { name: 'facebook', icon: 'logo-facebook', link: '#' },
  { name: 'twitter', icon: 'logo-twitter', link: '#' },
  { name: 'instagram', icon: 'logo-instagram', link: '#' },
  { name: 'linkedin', icon: 'logo-linkedin', link: '#' }
];

const navItems = [
  { title: 'Home', link: '#' },
  {
    title: 'Categories',
    link: '#',
    dropdown: [
      {
        title: "Men's",
        link: '#',
        links: [
          { text: 'Formal', link: '#' },
          { text: 'Casual', link: '#' },
          { text: 'Sports', link: '#' },
          { text: 'Jacket', link: '#' },
          { text: 'Sunglasses', link: '#' },
          { text: 'Perfume', link: '#' }
        ],
        image: 'https://i.postimg.cc/nVs954kx/mens-banner.jpg',
        discount: '19'
      },
      {
        title: "Women's",
        link: '#',
        links: [
          { text: 'Formal', link: '#' },
          { text: 'Casual', link: '#' },
          { text: 'Perfume', link: '#' },
          { text: 'Cosmetics', link: '#' },
          { text: 'Bags', link: '#' },
          { text: 'Jewellery', link: '#' }
        ],
        image: 'https://i.postimg.cc/vT9Bmvq6/womens-banner.jpg',
        discount: '35'
      },
      {
        title: 'Electronics',
        link: '#',
        links: [
          { text: 'Desktop', link: '#' },
          { text: 'Laptop', link: '#' },
          { text: 'Camera', link: '#' },
          { text: 'Smart Watch', link: '#' },
          { text: 'Smart TV', link: '#' },
          { text: 'Keyboard', link: '#' },
          { text: 'Mouse', link: '#' },
          { text: 'Headphone', link: '#' },
          { text: 'Microphone', link: '#' }
        ],
        image: 'https://i.postimg.cc/MT2mT9ty/electronics-banner-1.jpg',
        discount: '30'
      },
      {
        title: 'Hot Offers',
        link: '#',
        links: [
          { text: 'Flat 30% off', link: '#' },
          { text: 'Flat 19% off', link: '#' },
          { text: 'Flat 35% off', link: '#' },
          { text: 'Flat 50% off', link: '#' }
        ],
        image: 'https://i.postimg.cc/MT2mT9ty/electronics-banner-1.jpg',
        discount: '50'
      }
    ]
  },

];

const mobileNavItems = [
  { title: 'Home', link: '#' },
  {
    title: "Men's",
    link: '#',
    children: [
      { text: 'Shirt', link: '#' },
      { text: 'Shorts & Jeans', link: '#' },
      { text: 'Safety Shoes', link: '#' },
      { text: 'Wallet', link: '#' }
    ]
  }
];

const slides = [
  {
    image: 'https://i.postimg.cc/V6Rrdsk1/banner-1.jpg',
    subtitle: 'Trending Item',
    title: "Women's latest fashion sale",
    price: '20.00'
  },
  {
    image: 'https://i.postimg.cc/RFXhvPgZ/banner-2.jpg',
    subtitle: 'Trending Accessories',
    title: 'Modern Sunglasses',
    price: '15.00'
  },
  {
    image: 'https://i.postimg.cc/MTKZ37z2/banner-3.jpg',
    subtitle: 'Sale Offer',
    title: 'New Fashion Summer Sale',
    price: '29.99'
  }
];

const categories = [
  { name: 'Dress & Frock', icon: 'https://i.postimg.cc/Xv9x15Q8/dress.png', count: 53 },
  { name: 'Winter Wear', icon: 'https://i.postimg.cc/bNKxXJGF/coat.png', count: 58 },
  { name: 'Glasses & Lens', icon: 'https://i.postimg.cc/zBthxXZ7/glasses.png', count: 68 },
  { name: 'Shorts & Jeans', icon: 'https://i.postimg.cc/g04L0kJp/shorts.png', count: 84 },
  { name: 'T-Shirts', icon: 'https://i.postimg.cc/yddg34gZ/tee.png', count: 35 },
  { name: 'Jacket', icon: 'https://i.postimg.cc/W49mH700/jacket.png', count: 16 },
  { name: 'Watch', icon: 'https://i.postimg.cc/zBVwZRk6/watch.png', count: 27 },
  { name: 'Hats & Caps', icon: 'https://i.postimg.cc/y8j0DTQ2/hat.png', count: 39 }
];

const sidebarCategories = [
  {
    name: 'Clothes',
    icon: 'https://i.postimg.cc/Xv9x15Q8/dress.png',
    items: [
      { name: 'Shirt', stock: 300 },
      { name: 'Shorts & Jeans', stock: 60 },
      { name: 'Jacket', stock: 50 },
      { name: 'Dress & Frock', stock: 87 }
    ]
  }
];

const bestSellers = [
  {
    name: 'Baby fabric shoes',
    image: 'https://i.postimg.cc/kGZn4GL2/1.jpg',
    price: '4.00',
    originalPrice: '5.00'
  }
];

const newArrivals = [
  {
    name: 'Relaxed Short full sleeve t-shirt',
    image: 'https://i.postimg.cc/fyLNm09z/clothes-1.jpg',
    category: 'Clothes',
    price: '45.00',
    originalPrice: '12.00'
  }
];

/* Methods */
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
  overlayActive.value = mobileMenuOpen.value;
};

const closeAllModals = () => {
  mobileMenuOpen.value = false;
  overlayActive.value = false;
};

const toggleAccordion = (index) => {
  accordionOpen.value[index] = !accordionOpen.value[index];
};

const toggleSidebarAccordion = (index) => {
  sidebarAccordionOpen.value[index] = !sidebarAccordionOpen.value[index];
};

const subscribeNewsletter = () => {
  console.log('Subscribed with email:', email.value);
  newsletterModal.value = false;
  email.value = '';
};

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.length;
};

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length;
};

const setSlide = (index) => {
  currentSlide.value = index;
};

/* lifecycle */
onMounted(() => {
  setInterval(nextSlide, 5000);

  // Auto-hide notification after 10 seconds
  setTimeout(() => {
    notificationVisible.value = false;
  }, 10000);
});
</script>
<style scoped>
/* Dropdown container */
/* Dropdown container */
.dropdown-container {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  max-width: 1200px; /* Matches max-w-6xl to align with banner slides */
  background-color: #ffffff; /* Solid white background */
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
  border-radius: 8px;
  padding: 1.5rem;
  z-index: 50; /* Ensure it appears above other elements */
  opacity: 0;
  visibility: hidden;
  transform: translateX(-50%) translateY(10px); /* Initial offset */
  transition: opacity 0.3s ease, visibility 0.3s ease, transform 0.3s ease;
}

/* Show dropdown on group hover */
.group:hover .dropdown-container {
  opacity: 1;
  visibility: visible;
  transform: translateX(-50%) translateY(0);
}

/* Grid layout for four columns */
.grid.grid-cols-4 {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
  background-color: #ffffff; /* Reinforce white background */
}

/* Style each panel */
.dropdown-panel {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  background-color: #ffffff; /* Ensure white background for panels */
  border-right: 1px solid #e5e7eb;
  min-height: 400px; /* Increased to accommodate larger images */
}

.dropdown-panel:last-child {
  border-right: none;
}

/* Style the category titles */
.dropdown-panel h3 {
  font-size: 1rem;
  font-weight: 600;
  color: #2d3748;
  border-bottom: 2px solid #e53e3e;
  padding-bottom: 0.5rem;
  margin-bottom: 1rem;
}

/* Style the links container */
.dropdown-panel ul {
  flex-grow: 1;
  padding: 0;
  margin: 0;
}

/* Style the list items */
.dropdown-panel ul li {
  margin: 0;
}

/* Style the links */
.dropdown-panel ul li a {
  font-size: 0.9rem;
  color: #4a5568;
  transition: color 0.2s ease;
  display: block;
  padding: 0.25rem 0;
}

.dropdown-panel ul li a:hover {
  color: #e53e3e;
}

/* Style the image and shop section */
.dropdown-panel .bg-gray-200 {
  text-align: center;
  border-radius: 6px;
  overflow: hidden;
  background-color: #e5e7eb;
  padding: 1rem;
}

.dropdown-panel img {
  width: 100%;
  height: 180px; /* Adjusted height to balance stretching and aspect ratio */
  object-fit: cover; /* Stretch horizontally to cover panel width */
  display: block;
  margin-bottom: 0.5rem;
}

.dropdown-panel .bg-gray-200 a {
  text-decoration: none;
  transition: background-color 0.2s ease;
}

/* Responsive adjustments */
@media (max-width: 1024px) {
  .dropdown-container {
    width: 90%;
    left: 50%;
    transform: translateX(-50%);
    padding: 1rem;
  }

  .grid.grid-cols-4 {
    grid-template-columns: repeat(2, 1fr);
  }

  .dropdown-panel {
    min-height: 350px; /* Adjusted for medium screens */
  }

  .dropdown-panel img {
    height: 140px; /* Slightly smaller images for medium screens */
  }
}

@media (max-width: 640px) {
  .grid.grid-cols-4 {
    grid-template-columns: 1fr;
  }

  .dropdown-panel {
    min-height: 300px; /* Adjusted for small screens */
  }

  .dropdown-panel img {
    height: 100px; /* Smaller images for mobile */
  }
}
</style>


