<template>
  <section id="gallery" class="py-20 bg-[#fffbeb]">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-4xl font-display font-bold mb-4">
          Sweet <span class="text-[#e11d48]">Moments</span>
        </h2>
        <p class="text-[#92400e]/80 text-lg">
          A visual journey through our bakery, products, and the happy moments
          we create.
        </p>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
        <div
          v-for="(image, index) in galleryImages"
          :key="index"
          class="instagram-card relative rounded-2xl overflow-hidden h-64"
        >
          <img
            :src="image.src"
            :alt="image.alt"
            class="w-full h-full object-cover"
          />
          <div
            class="instagram-overlay absolute inset-0 bg-[#e11d48]/80 flex items-center justify-center"
          >
            <div class="text-white text-center">
              <i class="fab fa-instagram text-3xl mb-2"></i>
              <p>Follow us @sweetcrust</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const galleryImages = [
  {
    src: 'https://images.unsplash.com/photo-1509440159596-0249088772ff?ixlib=rb-4.0.3&auto=format&fit=crop&w=1472&q=80',
    alt: 'Bakery'
  },
  {
    src: 'https://images.unsplash.com/photo-1568254183919-78a4f43a2877?ixlib=rb-4.0.3&auto=format&fit=crop&w=1469&q=80',
    alt: 'Baking'
  },
  {
    src: 'https://images.unsplash.com/photo-1483695028939-5bb13f8648b0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1470&q=80',
    alt: 'Bread'
  },
  {
    src: 'https://images.pexels.com/photos/205961/pexels-photo-205961.jpeg',
    alt: 'Pastries'
  },
  {
    src: 'https://images.unsplash.com/photo-1563729784474-d77dbb933a9e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1374&q=80',
    alt: 'Cakes'
  },
  {
    src: 'https://images.unsplash.com/photo-1558961363-fa8fdf82db35?ixlib=rb-4.0.3&auto=format&fit=crop&w=1065&q=80',
    alt: 'Baker'
  }
]
</script>