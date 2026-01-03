<template>
  <section id="process" class="py-20 bg-[#fffbeb] relative">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-4xl font-display font-bold mb-4">
          Our <span class="text-[#e11d48]">Artisan</span> Process
        </h2>
        <p class="text-[#92400e]/80 text-lg">
          Discover the careful steps we take to bring you the highest quality
          baked goods, from selecting ingredients to the final product.
        </p>
      </div>

      <div class="baking-process relative max-w-4xl mx-auto">
        <div
          v-for="(process, index) in processes"
          :key="process.title"
          class="process-card relative mb-12"
        >
          <div
            class="bg-white rounded-2xl p-8 shadow-lg border border-[#fecdd3]"
          >
            <div class="flex items-center gap-4 mb-4">
              <div
                class="w-12 h-12 rounded-full bg-[#e11d48] text-white flex items-center justify-center font-bold text-xl"
              >
                {{ index + 1 }}
              </div>
              <h3 class="text-2xl font-display font-bold">
                {{ process.title }}
              </h3>
            </div>
            <p class="text-[#92400e]/70">
              {{ process.description }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const processes = [
  {
    title: 'Ingredient Selection',
    description: 'We source only the finest organic flour, European butter, fresh eggs, and seasonal fruits. Every ingredient is carefully selected for quality and flavor.'
  },
  {
    title: 'Slow Fermentation',
    description: 'Our bread doughs undergo slow, cold fermentation for up to 72 hours. This develops complex flavors and improves digestibility.'
  },
  {
    title: 'Hand Crafting',
    description: 'Every pastry and loaf is shaped by hand. Our bakers use traditional techniques passed down through generations.'
  },
  {
    title: 'Stone Hearth Baking',
    description: 'We use traditional stone hearth ovens to create the perfect crust and crumb. The even heat distribution ensures consistent quality.'
  }
]
</script>