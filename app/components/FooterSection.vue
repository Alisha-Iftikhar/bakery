<template>
  <div>
    <h3 class="text-xl font-semibold mb-6">{{ title }}</h3>
    <ul class="space-y-3">
      <li v-for="(link, index) in links" :key="index">
        <a
          :href="link.href"
          class="text-[#fecdd3] hover:text-white transition-colors duration-300"
          @click.prevent="scrollToSection(link.href)"
        >
          {{ link.text }}
        </a>
      </li>
    </ul>
  </div>
</template>

<script setup>
const props = defineProps({
  title: String,
  links: Array
})

const scrollToSection = (href) => {
  if (href.startsWith('#')) {
    const targetElement = document.querySelector(href)
    if (targetElement) {
      window.scrollTo({
        top: targetElement.offsetTop - 80,
        behavior: 'smooth'
      })
    }
  }
}
</script>