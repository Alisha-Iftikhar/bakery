<!-- components/SocialIcon.vue -->
<template>
  <a
    :href="getSocialUrl(platform)"
    class="w-12 h-12 rounded-full bg-white/20 hover:bg-white text-white hover:text-[#92400e] flex items-center justify-center transition-all duration-300"
    target="_blank"
  >
    <i :class="getIconClass(platform)" class="text-xl"></i>
  </a>
</template>

<script setup>
const props = defineProps({
  platform: {
    type: String,
    required: true,
    validator: (value) => ['facebook', 'instagram', 'twitter', 'pinterest', 'tiktok'].includes(value)
  },
  variant: {
    type: String,
    default: 'default',
    validator: (value) => ['default', 'footer'].includes(value)
  }
})

const getIconClass = (platform) => {
  const iconMap = {
    facebook: 'fab fa-facebook-f',
    instagram: 'fab fa-instagram',
    twitter: 'fab fa-twitter',
    pinterest: 'fab fa-pinterest',
    tiktok: 'fab fa-tiktok'
  }
  return iconMap[platform] || 'fab fa-question'
}

const getSocialUrl = (platform) => {
  const urlMap = {
    facebook: 'https://facebook.com/sweetcrustbakery',
    instagram: 'https://instagram.com/sweetcrustbakery',
    twitter: 'https://twitter.com/sweetcrustbakery',
    pinterest: 'https://pinterest.com/sweetcrustbakery',
    tiktok: 'https://tiktok.com/@sweetcrustbakery'
  }
  return urlMap[platform] || '#'
}
</script>