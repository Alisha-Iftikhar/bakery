<template>
  <footer class="bg-[#92400e] text-white py-12">
    <div class="container mx-auto px-6">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div>
          <div class="flex items-center space-x-3 mb-4">
            <div
              class="w-10 h-10 rounded-full bg-[#e11d48] flex items-center justify-center"
            >
              <i class="fas fa-cookie-bite text-white text-lg"></i>
            </div>
            <span class="text-2xl font-display font-bold">Sweet Crust</span>
          </div>
          <p class="text-[#fecdd3] mb-6">
            Artisan bakery crafting exceptional breads, pastries, and cakes
            with love since 2008.
          </p>
          <div class="flex space-x-4">
            <SocialIcon platform="facebook" variant="footer" />
            <SocialIcon platform="instagram" variant="footer" />
            <SocialIcon platform="twitter" variant="footer" />
            <SocialIcon platform="pinterest" variant="footer" />
          </div>
        </div>

        <FooterSection title="Quick Links" :links="quickLinks" />
        <FooterSection title="Products" :links="products" />
        
        <div>
          <h3 class="text-xl font-semibold mb-6">Newsletter</h3>
          <p class="text-[#fecdd3] mb-4">
            Subscribe to our newsletter for the latest updates and special
            offers.
          </p>
          <form class="flex" @submit.prevent="subscribeNewsletter">
            <input
              type="email"
              v-model="newsletterEmail"
              placeholder="Your email"
              class="bg-[#92400e]/50 border border-[#fecdd3]/30 rounded-l-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-[#e11d48] focus:border-transparent w-full text-white placeholder-[#fecdd3]"
              required
            />
            <button
              type="submit"
              class="bg-[#e11d48] hover:bg-white text-white hover:text-[#e11d48] px-4 rounded-r-lg transition-all duration-300"
            >
              <i class="fas fa-paper-plane"></i>
            </button>
          </form>
        </div>
      </div>

      <div
        class="border-t border-[#fecdd3]/30 mt-12 pt-8 text-center text-[#fecdd3]"
      >
        <p>&copy; 2023 Sweet Crust Bakery. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
  
import FooterSection from './FooterSection.vue';
import SocialIcon from './SocialIcon.vue';
const quickLinks = [
  { text: 'Home', href: '#home' },
  { text: 'Our Story', href: '#story' },
  { text: 'Process', href: '#process' },
  { text: 'Bestsellers', href: '#bestsellers' },
  { text: 'Contact', href: '#contact' }
]

const products = [
  { text: 'Breads', href: '#' },
  { text: 'Pastries', href: '#' },
  { text: 'Cakes', href: '#' },
  { text: 'Cookies', href: '#' },
  { text: 'Seasonal Specials', href: '#' }
]

const newsletterEmail = ref('')

const subscribeNewsletter = () => {
  console.log('Newsletter subscription:', newsletterEmail.value)
  newsletterEmail.value = ''
}
</script>