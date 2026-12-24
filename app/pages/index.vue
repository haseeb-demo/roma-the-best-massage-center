<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${b.value?.title || 'Massage Center'} | ${b.value?.category || 'Spa'} in ${b.value?.complete_address?.city || 'Islamabad'}`,
  description: `Professional massage therapy services located in ${b.value?.complete_address?.borough || 'Islamabad'}. Offering a range of spa treatments in a comfortable, accessible environment.`,
  ogTitle: `${b.value?.title || 'Massage Center'} | ${b.value?.category || 'Spa'}`,
  ogDescription: `Visit ${b.value?.title || 'our spa'} for professional massage services. ${b.value?.complete_address?.city ? `Located in ${b.value?.complete_address?.city}.` : ''}`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Massage Center',
  twitterDescription: `Professional massage therapy services in ${b.value?.complete_address?.city || 'Islamabad'}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '',
  status: 'idle' as 'idle' | 'sending' | 'success' | 'error'
})

const submitEmail = () => {
  if (contactForm.website) return
  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  contactForm.status = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone || 'N/A'}\n\nMessage:\n${contactForm.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactForm.status = 'success'
  }, 1000)
}

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r.text_original || r.Description)
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #c69c6d; --brand-dark: #a37d4f; --brand-soft: #fdfaf6; --brand-ink: #7a5c3d;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-gray-100">
      <nav class="container mx-auto px-4 h-16 flex items-center justify-between">
        <span class="font-bold text-lg tracking-tight">{{ b?.title || 'Massage Spa' }}</span>
        
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink)">Contact</a>
          <UButton :to="b?.order_online?.[0]?.link || '#contact'" target="_blank" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Book Now</UButton>
        </div>

        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden p-4 border-t bg-white absolute w-full">
        <div class="flex flex-col gap-4">
          <a href="#about" @click="isMobileMenuOpen = false">About</a>
          <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
          <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
        </div>
      </div>
    </header>

    <main id="main">
      <section class="container mx-auto px-4 py-20 text-center">
        <h1 class="text-4xl md:text-6xl font-serif mb-6 text-balance">{{ b?.title || 'Professional Massage Services' }}</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">Experience expert massage therapy in the heart of {{ b?.complete_address?.city || 'Islamabad' }}.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="b?.order_online?.[0]?.link || '#contact'" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Book an Appointment</UButton>
        </div>
        <div v-if="b?.review_rating" class="mt-8 flex items-center justify-center gap-2">
          <UIcon name="i-lucide-star" class="text-yellow-400" />
          <span class="font-bold">{{ b.review_rating }}</span>
          <span class="text-gray-500">({{ b.review_count }} reviews)</span>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-serif mb-6">Your Sanctuary in the City</h2>
            <p class="text-gray-700 leading-relaxed">
              We provide professional massage therapy services designed to promote relaxation and wellness. 
              Our facility is located in {{ b?.complete_address?.borough || 'Islamabad' }} and is fully equipped 
              to provide a comfortable experience for all our clients.
            </p>
          </div>
          <div class="space-y-4">
            <h3 class="font-bold">Accessibility Features:</h3>
            <ul class="grid grid-cols-1 gap-2">
              <li v-for="attr in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-2">
                <UIcon name="i-lucide-check" class="text-(--brand-ink)" />
                {{ attr.name }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="reviews" class="container mx-auto px-4 py-20">
        <h2 class="text-3xl font-serif mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="rev in reviews.slice(0, 6)" :key="rev.review_id" class="p-6 border border-gray-100 rounded-lg">
            <div class="flex items-center gap-2 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (rev.Rating || 0) ? 'text-yellow-400' : 'text-gray-200'" class="size-4" />
            </div>
            <p class="text-gray-600 italic mb-4 line-clamp-4">"{{ rev.text_original || rev.Description }}"</p>
            <p class="font-bold text-sm">— {{ rev.Name || 'Anonymous Client' }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="container mx-auto px-4 py-20 border-t">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-serif mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p v-if="b?.phone" class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b.phone }}</p>
              <p v-if="b?.complete_address" class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b.complete_address.street }}, {{ b.complete_address.city }}</p>
              <div class="mt-8 p-4 bg-gray-50 rounded-lg">
                <h4 class="font-bold mb-2">Hours of Operation</h4>
                <p>Open 24 hours, 7 days a week</p>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitEmail" class="space-y-4">
            <input type="hidden" name="website" v-model="contactForm.website" tabindex="-1" aria-hidden="true" />
            
            <div class="grid grid-cols-2 gap-4">
              <div>
                <label class="block text-sm font-medium mb-1" for="name">Name</label>
                <input id="name" required v-model="contactForm.name" class="w-full p-2 border rounded" autocomplete="name" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="email">Email</label>
                <input id="email" type="email" required v-model="contactForm.email" class="w-full p-2 border rounded" autocomplete="email" />
              </div>
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="phone">Phone (Optional)</label>
              <input id="phone" type="tel" v-model="contactForm.phone" class="w-full p-2 border rounded" autocomplete="tel" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="message">Message</label>
              <textarea id="message" required v-model="contactForm.message" rows="4" class="w-full p-2 border rounded"></textarea>
            </div>
            <UButton type="submit" size="lg" :disabled="contactForm.status === 'sending'" class="bg-(--brand) w-full">Send Message</UButton>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <div v-if="contactForm.status === 'success'" class="p-4 bg-green-50 text-green-800 rounded text-sm">
              Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'the provided email' }}.
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="container mx-auto px-4 text-center">
        <p class="font-bold text-white mb-4">{{ b?.title }}</p>
        <p class="text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)] z-50">
      <a :href="'tel:' + b?.phone" class="flex-1 text-center bg-gray-100 p-3 rounded font-bold">Call</a>
      <a :to="b?.order_online?.[0]?.link" target="_blank" class="flex-1 text-center bg-(--brand) text-white p-3 rounded font-bold">Book</a>
    </div>
  </div>
</template>

<style>
.font-serif { font-family: serif; }
</style>
