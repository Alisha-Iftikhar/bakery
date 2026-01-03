<template>
  <section id="contact" class="py-20 bg-[#fef7ed]">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-4xl font-display font-bold mb-4">
          Visit <span class="text-[#e11d48]">Our Bakery</span>
        </h2>
        <p class="text-[#92400e]/80 text-lg">
          We'd love to see you at our bakery or hear from you online
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
        <div>
          <h3 class="text-2xl font-display font-bold mb-6">Get In Touch</h3>

          <div class="space-y-6 mb-8">
            <div
              v-for="info in contactInfo"
              :key="info.title"
              class="flex items-start gap-4"
            >
              <div
                class="w-12 h-12 rounded-full bg-[#e11d48]/10 flex items-center justify-center flex-shrink-0"
              >
                <i :class="info.icon" class="text-[#e11d48] text-xl"></i>
              </div>
              <div>
                <h4 class="text-xl font-semibold mb-1">{{ info.title }}</h4>
                <p class="text-[#92400e]/70" v-html="info.details"></p>
              </div>
            </div>
          </div>

          <div>
            <h4 class="text-xl font-semibold mb-4">Follow Us</h4>
            <div class="flex space-x-4">
              <a
                v-for="social in socialLinks"
                :key="social.name"
                :href="social.url"
                class="w-12 h-12 rounded-full bg-[#e11d48]/10 hover:bg-[#e11d48] text-[#e11d48] hover:text-white flex items-center justify-center transition-all duration-300"
              >
                <i :class="social.icon"></i>
              </a>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-8 shadow-lg border border-[#fecdd3]">
          <h3 class="text-2xl font-display font-bold mb-6">
            Send Us a Message
          </h3>
          <form class="space-y-6" @submit.prevent="handleSubmit">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label for="name" class="block text-[#92400e] mb-2"
                  >Your Name</label
                >
                <input
                  type="text"
                  id="name"
                  v-model="form.name"
                  class="w-full bg-[#fffbeb] border border-[#fecdd3] rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-[#e11d48] focus:border-transparent transition-all duration-300"
                  placeholder="John Doe"
                />
              </div>
              <div>
                <label for="email" class="block text-[#92400e] mb-2"
                  >Your Email</label
                >
                <input
                  type="email"
                  id="email"
                  v-model="form.email"
                  class="w-full bg-[#fffbeb] border border-[#fecdd3] rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-[#e11d48] focus:border-transparent transition-all duration-300"
                  placeholder="john@example.com"
                />
              </div>
            </div>
            <div>
              <label for="subject" class="block text-[#92400e] mb-2"
                >Subject</label
              >
              <input
                type="text"
                id="subject"
                v-model="form.subject"
                class="w-full bg-[#fffbeb] border border-[#fecdd3] rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-[#e11d48] focus:border-transparent transition-all duration-300"
                placeholder="How can we help you?"
              />
            </div>
            <div>
              <label for="message" class="block text-[#92400e] mb-2"
                >Your Message</label
              >
              <textarea
                id="message"
                rows="5"
                v-model="form.message"
                class="w-full bg-[#fffbeb] border border-[#fecdd3] rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-[#e11d48] focus:border-transparent transition-all duration-300"
                placeholder="Tell us about your inquiry..."
              ></textarea>
            </div>
            <button
              type="submit"
              class="bg-[#e11d48] hover:bg-[#92400e] text-white px-8 py-3 rounded-full font-medium transition-all duration-300 transform hover:scale-105 w-full"
            >
              Send Message
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// Reactive form data
const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

// Contact information
const contactInfo = [
  {
    icon: 'fas fa-map-marker-alt',
    title: 'Our Location',
    details: '123 Sweet Street, Downtown<br />City, State 12345'
  },
  {
    icon: 'fas fa-clock',
    title: 'Opening Hours',
    details: 'Monday - Friday: 7am - 7pm<br />Saturday - Sunday: 8am - 5pm'
  },
  {
    icon: 'fas fa-phone',
    title: 'Contact Info',
    details: 'Phone: (123) 456-7890<br />Email: hello@sweetcrust.com'
  }
]

// Social media links
const socialLinks = [
  {
    name: 'Facebook',
    icon: 'fab fa-facebook-f',
    url: '#'
  },
  {
    name: 'Instagram',
    icon: 'fab fa-instagram',
    url: '#'
  },
  {
    name: 'Twitter',
    icon: 'fab fa-twitter',
    url: '#'
  },
  {
    name: 'TikTok',
    icon: 'fab fa-tiktok',
    url: '#'
  }
]

// Form submission handler
const handleSubmit = () => {
  // Here you would typically send the form data to your backend
  console.log('Form submitted:', form.value)
  
  // Reset form after submission
  form.value = {
    name: '',
    email: '',
    subject: '',
    message: ''
  }
  
  // Show success message (you can replace this with a toast notification)
  alert('Thank you for your message! We will get back to you soon.')
}
</script>