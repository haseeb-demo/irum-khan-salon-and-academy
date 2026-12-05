<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Schema
const title = computed(() => `${b.value?.title || 'Salon'} | Beauty Salon in ${b.value?.complete_address?.city || 'Islamabad'}`)
const description = computed(() => `Visit ${b.value?.title || 'our salon'} for professional beauty services. Experience top-rated treatments in a calm and professional atmosphere.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      addressLocality: b.value?.complete_address?.city,
      streetAddress: b.value?.complete_address?.street
    },
    telephone: b.value?.phone,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim() : ''
}

// Navigation
const isMenuOpen = ref(false)
const navLinks = [
  { name: 'Home', href: '#' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// Form logic
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success'>('idle')

function submitForm() {
  if (!form.value.name || !form.value.email || !form.value.message) return
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage: ${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #881337;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight">{{ b?.title }}</a>
        <div class="hidden md:flex items-center gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <UButton :to="`tel:${b?.phone}`" color="black" variant="solid">Call Now</UButton>
        </div>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden p-6 border-t flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false">{{ link.name }}</a>
      </div>
    </header>

    <main>
      <section class="max-w-7xl mx-auto px-6 py-20 lg:py-32">
        <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tighter mb-6">{{ b?.title }}</h1>
        <p class="text-xl lg:text-2xl text-gray-600 mb-10 max-w-2xl">Professional beauty services and academy in {{ b?.complete_address?.city }}.</p>
        <div class="flex gap-4">
          <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
          <UButton :href="b?.link" target="_blank" variant="outline" size="xl">Get Directions</UButton>
        </div>
      </section>

      <section id="services" class="bg-(--brand-soft) py-20">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-12">Our Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="cat in b?.categories" :key="cat" class="p-8 bg-white rounded-2xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-sparkles" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-2">{{ cat }}</h3>
              <p class="text-gray-600">Professional treatments designed to enhance your natural beauty.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews ({{ b?.review_count }})</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in b?.user_reviews?.slice(0, 6)" :key="rev.review_id" class="p-6 border rounded-xl">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <div class="font-medium">{{ rev.Name }}</div>
                  <div class="flex text-(--brand)">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-4" />
                  </div>
                </div>
              </div>
              <p class="text-sm text-gray-600 line-clamp-4">{{ rev.text_original || rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 border-t">
        <div class="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-6">
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                <span>{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</span>
              </div>
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                <a :href="`tel:${b?.phone}`" class="hover:underline">{{ b?.phone }}</a>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="p-8 bg-gray-50 rounded-2xl space-y-4">
            <div class="grid grid-cols-2 gap-4">
              <input v-model="form.name" required placeholder="Name" class="p-3 border rounded-md w-full">
              <input v-model="form.phone" type="tel" placeholder="Phone" class="p-3 border rounded-md w-full">
            </div>
            <input v-model="form.email" type="email" required placeholder="Email" class="p-3 border rounded-md w-full">
            <textarea v-model="form.message" required placeholder="Message" class="p-3 border rounded-md w-full h-32"></textarea>
            <input type="hidden" name="website" tabindex="-1" aria-hidden="true" />
            <UButton type="submit" size="lg" class="w-full bg-(--brand) hover:bg-(--brand-dark)" :disabled="status === 'sending'">
              {{ status === 'success' ? 'Email App Opened' : 'Send Enquiry' }}
            </UButton>
            <p v-if="status === 'success'" class="text-sm text-green-600 mt-2">Your email app should have opened. If not, contact us directly.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand) justify-center">Call</UButton>
      <UButton :href="b?.link" target="_blank" class="flex-1 justify-center" variant="outline">Directions</UButton>
    </div>
  </div>
</template>
