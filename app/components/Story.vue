<template>
  <section id="story" class="py-20 bg-[#fef7ed] relative">
    <div class="section-divider absolute top-0 left-0 w-full">
      <svg
        viewBox="0 0 1200 120"
        preserveAspectRatio="none"
        class="wave-divider"
      >
        <path
          d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19-17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V0H0V27.35A600.21,600.21,0,0,0,321.39,56.44Z"
        ></path>
      </svg>
    </div>

    <div class="container mx-auto px-6 pt-20">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-4xl font-display font-bold mb-4">
          Our <span class="text-[#e11d48]">Sweet</span> Journey
        </h2>
        <p class="text-[#92400e]/80 text-lg">
          From a small home kitchen to a beloved neighborhood bakery, our
          story is baked with love, tradition, and innovation.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
        <div class="relative">
          <div class="grid grid-cols-2 gap-4">
            <div class="space-y-4">
              <div class="rounded-2xl overflow-hidden h-48">
                <img
                  src="https://images.unsplash.com/photo-1608198093002-ad4e005484ec?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=8"
                  alt="Bakery Interior"
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="rounded-2xl overflow-hidden h-32">
                <img
                  src="https://images.unsplash.com/photo-1568254183919-78a4f43a2877?ixlib=rb-4.0.3&auto=format&fit=crop&w=1469&q=80"
                  alt="Baking Process"
                  class="w-full h-full object-cover"
                />
              </div>
            </div>
            <div class="space-y-4 mt-8">
              <div class="rounded-2xl overflow-hidden h-32">
                <img
                  src="https://images.unsplash.com/photo-1483695028939-5bb13f8648b0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1470&q=80"
                  alt="Fresh Bread"
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="rounded-2xl overflow-hidden h-48">
                <img
                  src="https://images.unsplash.com/photo-1509440159596-0249088772ff?ixlib=rb-4.0.3&auto=format&fit=crop&w=1472&q=80"
                  alt="Baker at Work"
                  class="w-full h-full object-cover"
                />
              </div>
            </div>
          </div>

          <div
            class="absolute -bottom-6 -left-6 w-40 h-40 bg-[#fda4af] rounded-full -z-10 opacity-30"
          ></div>
        </div>

        <div class="space-y-6">
          <div
            v-for="item in storyItems"
            :key="item.title"
            class="bg-white rounded-2xl p-6 shadow-lg border border-[#fecdd3]"
          >
            <div class="flex items-start gap-4">
              <div
                class="w-14 h-14 rounded-full bg-[#e11d48]/10 flex items-center justify-center flex-shrink-0"
              >
                <i :class="item.icon" class="text-[#e11d48] text-xl"></i>
              </div>
              <div>
                <h3 class="text-xl font-bold mb-2">{{ item.title }}</h3>
                <p class="text-[#92400e]/70">{{ item.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const storyItems = [
  {
    icon: 'fas fa-seedling',
    title: 'From Humble Beginnings',
    description: 'What started as a passion project in our home kitchen has blossomed into a community hub where people gather to enjoy quality baked goods made with locally sourced ingredients.'
  },
  {
    icon: 'fas fa-heart',
    title: 'Baked with Love',
    description: 'Every item in our bakery is crafted with attention to detail and a commitment to quality. We believe that the best ingredients and traditional techniques create unforgettable flavors.'
  },
  {
    icon: 'fas fa-users',
    title: 'Community Focused',
    description: 'We\'re proud to be part of the local community, supporting neighborhood events and sourcing from nearby farms. Our doors are always open for a friendly chat and a warm treat.'
  }
]
</script>