<!-- pages/index.vue -->
<template>
  <div>
    <Hero />
    <Story />
    <Process />
    <Bestsellers />
    <Gallery />
    <Contact />
  </div>
</template>

<script setup>
import Hero from '~/components/Hero.vue'
import Story from '~/components/Story.vue'
import Process from '~/components/Process.vue'
import Bestsellers from '~/components/Bestsellers.vue'
import Gallery from '~/components/Gallery.vue'
import Contact from '~/components/Contact.vue'

useSeoMeta({
  title: 'Sweet Crust Bakery | Artisan Baked Goods',
  description: 'Experience the magic of our artisan bakery where traditional recipes meet modern creativity. From sunrise to sunset, we bake with passion.'
})

// Handle navigation
const handleNavigation = (sectionId) => {
  if (sectionId.startsWith('#')) {
    const targetElement = document.querySelector(sectionId)
    if (targetElement) {
      window.scrollTo({
        top: targetElement.offsetTop - 80,
        behavior: 'smooth'
      })
    }
  }
}
</script>