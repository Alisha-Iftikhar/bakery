<template>
  <section
    id="home"
    class="min-h-screen flex items-center justify-center relative overflow-hidden pt-20"
  >
    <div class="absolute inset-0 hero-pattern opacity-10 z-0"></div>
    <div
      class="absolute top-10 right-10 w-72 h-72 bg-[#fecdd3] rounded-full mix-blend-multiply filter blur-3xl opacity-30 floating"
    ></div>
    <div
      class="absolute bottom-10 left-10 w-72 h-72 bg-[#fda4af] rounded-full mix-blend-multiply filter blur-3xl opacity-30 floating"
      style="animation-delay: 2s"
    ></div>

    <div class="container mx-auto px-6 z-10">
      <div class="flex flex-col lg:flex-row items-center gap-12">
        <div class="lg:w-1/2">
          <h1
            class="text-5xl md:text-7xl font-display font-bold mb-6 leading-tight"
          >
            Fresh <span class="text-[#e11d48]">Baked</span> Goodness in Every
            Bite
          </h1>
          <p class="text-xl text-[#92400e]/80 mb-10 max-w-2xl">
            Experience the magic of our artisan bakery where traditional
            recipes meet modern creativity. From sunrise to sunset, we bake
            with passion.
          </p>
          <div class="flex flex-col sm:flex-row gap-4">
            <button
              class="bg-[#e11d48] hover:bg-[#92400e] text-white px-8 py-4 rounded-full font-medium text-lg transition-all duration-300 transform hover:scale-105 flex items-center justify-center gap-2 shadow-lg"
            >
              <span>Explore Our Menu</span>
              <i class="fas fa-arrow-right"></i>
            </button>
            <button
              class="border-2 border-[#e11d48] text-[#e11d48] hover:bg-[#e11d48] hover:text-white px-8 py-4 rounded-full font-medium text-lg transition-all duration-300 flex items-center justify-center gap-2"
            >
              <i class="fas fa-play-circle"></i>
              <span>Watch Story</span>
            </button>
          </div>

          <div class="flex items-center mt-12 space-x-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-[#e11d48]">15+</div>
              <div class="text-[#92400e]/70">Years Experience</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-[#e11d48]">50+</div>
              <div class="text-[#92400e]/70">Daily Varieties</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-[#e11d48]">5k+</div>
              <div class="text-[#92400e]/70">Happy Customers</div>
            </div>
          </div>
        </div>

       <div class="lg:w-1/2 relative">
  <!-- Clean Image Container -->
  <div class="relative z-10">
    <div class="overflow-hidden rounded-xl shadow-md border border-gray-100">
      <img
        src="https://images.pexels.com/photos/205961/pexels-photo-205961.jpeg"
        alt="Sweet Crust Bakery Interior"
        class="w-full h-72 lg:h-[28rem] object-cover"
      />
    </div>
  </div>

  <div
    class="absolute bottom-4 right-4 lg:bottom-8 lg:right-8 bg-white/95 backdrop-blur-sm rounded-xl p-5 shadow-lg max-w-[260px] lg:max-w-xs border border-gray-200/50"
  >
    <div class="flex items-start gap-3 mb-3">
      <div
        class="w-10 h-10 rounded-lg bg-[#e11d48] flex items-center justify-center flex-shrink-0"
      >
        <i class="fas fa-medal text-white text-base"></i>
      </div>
      <div>
        <div class="font-medium text-gray-900">Industry Recognized</div>
        <div class="text-xs text-gray-500 mt-1">Artisan Bakery Award 2023</div>
      </div>
    </div>
    <p class="text-xs text-gray-600">
      Excellence in traditional baking methods and premium ingredient sourcing.
    </p>
  </div>

  <!-- Quality Seal -->
  <div class="absolute top-4 left-4 bg-white/90 rounded-full p-2 shadow-sm">
    <div class="w-8 h-8 rounded-full bg-[#92400e]/10 flex items-center justify-center">
      <i class="fas fa-leaf text-[#92400e] text-sm"></i>
    </div>
  </div>
</div>
        
      </div>
    </div>
  </section>
</template>