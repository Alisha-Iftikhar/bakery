<template>
  <section id="bestsellers" class="py-20 bg-[#fef7ed]">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-4xl font-display font-bold mb-4">
          Customer <span class="text-[#e11d48]">Favorites</span>
        </h2>
        <p class="text-[#92400e]/80 text-lg">
          These are the treats our customers keep coming back for. Try one of
          our bestsellers today!
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div
          v-for="product in products"
          :key="product.name"
          class="flip-card bg-transparent h-96"
        >
          <div
            class="flip-card-inner relative w-full h-full rounded-2xl shadow-lg"
          >
            <div
              class="flip-card-front absolute w-full h-full rounded-2xl overflow-hidden"
            >
              <img
                :src="product.image"
                :alt="product.name"
                class="w-full h-full object-cover"
              />
              <div
                class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-[#92400e]/80 to-transparent p-6 text-white"
              >
                <h3 class="text-xl font-bold mb-1">{{ product.name }}</h3>
                <p class="text-sm opacity-90">{{ product.tagline }}</p>
                <div class="flex justify-between items-center mt-2">
                  <span class="text-lg font-bold">{{ product.price }}</span>
                  <div class="flex text-[#fecdd3]">
                    <i
                      v-for="star in 5"
                      :key="star"
                      :class="getStarClass(star, product.rating)"
                    ></i>
                  </div>
                </div>
              </div>
            </div>
            <div
              class="flip-card-back absolute w-full h-full bg-[#e11d48] rounded-2xl p-6 flex flex-col justify-center items-center text-white text-center"
            >
              <h3 class="text-xl font-bold mb-4">{{ product.name }}</h3>
              <p class="mb-6">
                {{ product.description }}
              </p>
          <button
  @click="addToCart(product)"
  class="bg-white text-[#e11d48] px-6 py-2 rounded-full font-medium transition-all duration-300 transform hover:scale-105"
>
  Add to Cart
</button>

            </div>
          </div>
        </div>
      </div>

      <div class="text-center mt-12">
   <button
  @click="viewFullMenu"
  class="bg-[#e11d48] hover:bg-[#92400e] text-white px-8 py-3 rounded-full font-medium transition-all duration-300 transform hover:scale-105 flex items-center gap-2 mx-auto shadow-lg"
>
  <span>View Full Menu</span>
  <i class="fas fa-arrow-right"></i>
</button>
      </div>
    </div>
  </section>
</template>

<script setup>
const products = [
  {
    name: 'Artisan Sourdough',
    tagline: '24-hour fermented',
    price: '$5.99',
    rating: 4.5,
    image: 'https://images.unsplash.com/photo-1549931319-a545dcf3bc73?ixlib=rb-4.0.3&auto=format&fit=crop&w=1470&q=80',
    description: 'Slow-fermented for 24 hours with a crisp crust and soft, airy interior.'
  },
  {
    name: 'Butter Croissant',
    tagline: 'Flaky & buttery',
    price: '$3.50',
    rating: 5,
    image: 'https://images.pexels.com/photos/1387070/pexels-photo-1387070.jpeg?auto=compress&cs=tinysrgb&w=1470&q=80',
    description: 'Flaky, buttery layers with a delicate crisp exterior and soft interior.'
  },
  {
    name: 'Chocolate Fudge Cake',
    tagline: 'Rich & decadent',
    price: '$24.99',
    rating: 4.5,
    image: 'https://images.unsplash.com/photo-1578985545062-69928b1d9587?ixlib=rb-4.0.3&auto=format&fit=crop&w=1089&q=80',
    description: 'Rich, moist chocolate cake with layers of fudge and chocolate ganache.'
  },
  {
    name: 'Chocolate Chip Cookies',
    tagline: 'Soft & chewy',
    price: '$8.99',
    rating: 4,
    image: 'https://images.unsplash.com/photo-1499636136210-6f4ee915583e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1064&q=80',
    description: 'Soft, chewy cookies loaded with premium chocolate chips and a hint of sea salt.'
  }
]

const getStarClass = (star, rating) => {
  if (star <= Math.floor(rating)) {
    return 'fas fa-star'
  } else if (star === Math.ceil(rating) && rating % 1 !== 0) {
    return 'fas fa-star-half-alt'
  } else {
    return 'far fa-star'
  }
}
const addToCart = (product) => {
  // You can implement cart functionality here
  alert(`Added ${product.name} to cart!`)
  console.log('Added to cart:', product)
}

const viewFullMenu = () => {
  alert('Full menu would open here!')
  // You could navigate to a menu page or open a modal
}
</script>