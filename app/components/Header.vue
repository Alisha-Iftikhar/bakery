<template>
  <header
    class="fixed w-full z-50 transition-all duration-500 bg-[#fffbeb]/90 backdrop-blur-sm"
    :class="{ 'shadow-lg': isScrolled }"
  >
    <div class="container mx-auto px-6 py-4">
      <div class="flex justify-between items-center">
        <div class="flex items-center space-x-3">
          <div
            class="w-12 h-12 rounded-full bg-[#e11d48] flex items-center justify-center"
          >
            <svg 
              width="24" 
              height="24" 
              viewBox="0 0 512 512" 
              fill="currentColor"
              class="text-white"
            >
              <path d="M257.5 27.6c-.8-5.4-4.9-9.8-10.3-10.6c-22.1-3.1-44.6 .9-64.4 11.4l-74 39.5C89.1 78.4 73.2 94.9 63.4 115L26.7 190.6c-9.8 20.1-13 42.9-9.1 64.9l14.5 82.8c3.9 22.1 14.6 42.3 30.7 57.9l60.3 58.4c16.1 15.6 36.6 25.6 58.7 28.7l83 11.7c22.1 3.1 44.6-.9 64.4-11.4l74-39.5c19.7-10.5 35.6-27 45.4-47.2l36.7-75.5c9.8-20.1 13-42.9 9.1-64.9c-.9-5.3-5.3-9.3-10.6-10.1c-51.5-8.2-92-48.7-92-101.3c0-52.6 40.5-95.1 92-101.3c5.3-.8 9.8-4.9 10.6-10.3c3.1-22.1-.9-44.6-11.4-64.4l-39.5-74C430.9 89.1 414.4 73.2 394.3 63.4L318.6 26.7c-20.1-9.8-42.9-13-64.9-9.1zM208 208c-17.7 0-32-14.3-32-32s14.3-32 32-32s32 14.3 32 32s-14.3 32-32 32zm0 128c0 17.7-14.3 32-32 32s-32-14.3-32-32s14.3-32 32-32s32 14.3 32 32zm160 0c-17.7 0-32-14.3-32-32s14.3-32 32-32s32 14.3 32 32s-14.3 32-32 32z"/>
            </svg>
          </div>
          <span class="text-2xl font-['DM_Serif_Display'] text-[#92400e] font-bold">Sweet Crust</span>
        </div>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex space-x-8">
          <a
            v-for="link in navLinks"
            :key="link.name"
            :href="link.href"
            class="font-medium hover:text-[#e11d48] transition-colors duration-300 relative group"
            @click.prevent="scrollToSection(link.href)"
          >
            {{ link.name }}
            <span
              class="absolute bottom-0 left-0 w-0 h-0.5 bg-[#e11d48] group-hover:w-full transition-all duration-300"
            ></span>
          </a>
        </nav>

        <div class="flex items-center space-x-4">
          <button
            @click="scrollToSection('#bestsellers')"
            class="bg-[#e11d48] hover:bg-[#92400e] text-white px-6 py-2 rounded-full font-medium transition-all duration-300 transform hover:scale-105 shadow-lg hover:shadow-xl"
          >
            Order Now
          </button>
          <button @click="toggleMobileMenu" class="md:hidden text-2xl text-[#92400e]">
            <i class="fas fa-bars"></i>
          </button>
        </div>
      </div>

      <!-- Mobile Navigation -->
      <div
        v-if="mobileMenuOpen"
        class="md:hidden mt-4 bg-white rounded-2xl shadow-xl p-6 border border-[#fecdd3]"
      >
        <div class="space-y-4">
          <a
            v-for="link in navLinks"
            :key="link.name"
            :href="link.href"
            class="block py-3 px-4 hover:bg-[#fef7ed] rounded-lg font-medium hover:text-[#e11d48] transition-colors duration-300"
            @click.prevent="scrollToSection(link.href); mobileMenuOpen = false"
          >
            {{ link.name }}
          </a>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
const isScrolled = ref(false)
const mobileMenuOpen = ref(false)

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Our Story', href: '#story' },
  { name: 'Process', href: '#process' },
  { name: 'Bestsellers', href: '#bestsellers' },
  { name: 'Gallery', href: '#gallery' },
  { name: 'Contact', href: '#contact' }
]

const scrollToSection = (sectionId) => {
  const element = document.querySelector(sectionId)
  if (element) {
    window.scrollTo({
      top: element.offsetTop - 80,
      behavior: 'smooth'
    })
  }
}

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

onMounted(() => {
  window.addEventListener('scroll', () => {
    isScrolled.value = window.scrollY > 100
  })
  
  // Close mobile menu when clicking outside
  document.addEventListener('click', (event) => {
    const header = document.querySelector('header')
    if (!header.contains(event.target)) {
      mobileMenuOpen.value = false
    }
  })
})
</script>