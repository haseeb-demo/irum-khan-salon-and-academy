<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  definePageMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage,
  defineWebSite
} from '#imports'

// Technical Setup
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalization Helpers
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

function getSafeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Business Data Source
const b = computed(() => {
  const d = info.value || {}
  return {
    title: clean(d.title) || 'Irum Khan Salon and Academy',
    category: clean(d.category) || 'Beauty Salon',
    description: clean(d.description),
    phone: clean(d.phone),
    address: clean(d.address),
    complete_address: d.complete_address || {},
    rating: d.review_rating || 0,
    reviewCount: d.review_count || 0,
    thumbnail: d.thumbnail || '',
    images: getSafeArray<string>(d.images),
    reviews: getSafeArray<any>(d.user_reviews),
    hours: d.open_hours || null,
    lat: d.latitude,
    lng: d.longtitude || d.longitude,
    website: clean(d.web_site),
    cid: d.cid
  }
})

// UI State
const isMenuOpen = ref(false)
const todayName = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()]
})

// SEO & Metadata
const seoTitle = computed(() => `${b.value.title} | ${b.value.category} in Islamabad`)
const seoDesc = computed(() => {
  const base = `Experience premium beauty services at ${b.value.title}. Located in ${b.value.complete_address?.city || 'Islamabad'}.`
  return b.value.description ? `${b.value.description.slice(0, 150)}...` : base
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressCountry: b.value.complete_address?.country,
    },
    geo: b.value.lat && b.value.lng ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// Form Logic
const handleContact = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'N/A'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const mailtoUrl = `mailto:info@irumkhansalon.example?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Derived Content
const services = [
  { name: 'Professional Hair Care', desc: 'Expert coloring, highlights, and specialized treatments by professional stylists.', icon: 'i-lucide-scissors' },
  { name: 'Nail Artistry', desc: 'Hygienic manicures, pedicures, and artistic nail design.', icon: 'i-lucide-sparkles' },
  { name: 'Eyebrow Shaping', desc: 'Precision threading and shaping with professional skill.', icon: 'i-lucide-eye' },
  { name: 'Beauty Academy', desc: 'Advanced training programs for aspiring beauty professionals.', icon: 'i-lucide-graduation-cap' }
]

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  return imgs.slice(0, 6)
})

const mapUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY&q=${b.value.lat},${b.value.lng}`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#9f7d61',
    '--brand-dark': '#8a6b53',
    '--brand-soft': '#fdf8f4',
    '--brand-ink': '#4a3728'
  }">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="text-xl font-bold tracking-tight text-slate-900">
            {{ b.title }}
          </a>
        </div>
        
        <div class="flex lg:hidden">
          <button @click="isMenuOpen = true" type="button" class="inline-flex items-center justify-center rounded-md p-2 text-slate-700" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
            <span class="sr-only">Open main menu</span>
            <UIcon name="i-lucide-menu" class="size-6" />
          </button>
        </div>

        <div class="hidden lg:flex lg:gap-x-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand)">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand)">Location</a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end">
          <a href="#contact" class="rounded-full bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white shadow-sm hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)">
            Book Appointment
          </a>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden" role="dialog" aria-modal="true">
        <div class="fixed inset-0 z-50 bg-black/20 backdrop-blur-sm" @click="isMenuOpen = false"></div>
        <div class="fixed inset-y-0 right-0 z-50 w-full overflow-y-auto bg-white px-6 py-6 sm:max-w-sm sm:ring-1 sm:ring-slate-900/10">
          <div class="flex items-center justify-between">
            <span class="text-lg font-bold">{{ b.title }}</span>
            <button @click="isMenuOpen = false" type="button" class="rounded-md p-2 text-slate-700">
              <UIcon name="i-lucide-x" class="size-6" />
            </button>
          </div>
          <div class="mt-6 flow-root">
            <div class="-my-6 divide-y divide-slate-500/10">
              <div class="space-y-2 py-6">
                <a href="#about" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">About</a>
                <a href="#services" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">Services</a>
                <a href="#reviews" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">Reviews</a>
                <a href="#location" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">Location</a>
              </div>
              <div class="py-6">
                <a href="#contact" @click="isMenuOpen = false" class="block rounded-lg bg-(--brand) px-3 py-2.5 text-center text-base font-semibold text-white">Book Now</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-12 lg:grid-cols-2">
            <div>
              <UBadge v-if="b.category" color="primary" variant="subtle" class="mb-4 rounded-full px-3 py-1 text-sm font-medium">
                {{ b.category }}
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                {{ b.title }}
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600 lg:max-w-md">
                Experience excellence in beauty and training at Islamabad's premier salon and academy. Professional hair, nail, and skincare treatments tailored for you.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <a href="#contact" class="rounded-full bg-(--brand) px-8 py-3.5 text-base font-semibold text-white shadow-md hover:bg-(--brand-dark) transition-all">
                  Get in Touch
                </a>
                <a v-if="b.phone" :href="`tel:${b.phone}`" class="rounded-full bg-white px-8 py-3.5 text-base font-semibold text-slate-900 ring-1 ring-slate-200 hover:bg-slate-50 transition-all">
                  Call {{ b.phone }}
                </a>
              </div>
              <div v-if="b.rating" class="mt-8 flex items-center gap-4">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-slate-600">
                  {{ b.rating }} Rating based on {{ b.reviewCount }} reviews
                </span>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-square overflow-hidden rounded-3xl bg-slate-100 shadow-2xl ring-1 ring-slate-900/10">
                <img v-if="b.thumbnail" :src="b.thumbnail" :alt="b.title" fetchpriority="high" loading="eager" referrerpolicy="no-referrer" class="size-full object-cover" @error="(e) => (e.target as HTMLImageElement).style.display = 'none'" />
                <div v-else class="flex size-full items-center justify-center bg-linear-to-br from-(--brand-soft) to-white">
                   <UIcon name="i-lucide-sparkles" class="size-24 text-(--brand)/20" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-6 shadow-xl sm:block ring-1 ring-slate-100">
                <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Location</p>
                <p class="mt-1 font-semibold text-slate-900">{{ b.complete_address?.borough || 'F-6 Markaz' }}, Islamabad</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Signature Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">
              Professional care from our skilled specialists, from precision eyebrow shaping to advanced hair artistry.
            </p>
          </div>
          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.name" class="flex flex-col rounded-2xl bg-white p-8 shadow-sm ring-1 ring-slate-200 transition-hover hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="mt-6 text-lg font-bold text-slate-900">{{ service.name }}</h3>
              <p class="mt-2 text-sm leading-relaxed text-slate-600">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Highlights -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">About Our Salon</h2>
              <div class="mt-6 space-y-6 text-lg leading-relaxed text-slate-600">
                <p>
                  Irum Khan Salon and Academy is a professional beauty destination located in the heart of Islamabad's F-6 Markaz. We combine years of expertise with a customer-centric approach to provide high-quality beauty treatments in a hygienic and peaceful environment.
                </p>
                <p>
                  Our academy serves as a training ground for the next generation of beauty professionals, ensuring that our entire team stays at the forefront of industry trends and techniques. Customers frequently praise our knowledgeable staff and specialized treatments for nails and hair.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div class="border-l-4 border-(--brand) pl-4">
                  <p class="text-2xl font-bold text-slate-900">{{ b.rating }}</p>
                  <p class="text-sm text-slate-600">Average Rating</p>
                </div>
                <div class="border-l-4 border-(--brand) pl-4">
                  <p class="text-2xl font-bold text-slate-900">{{ b.reviewCount }}+</p>
                  <p class="text-sm text-slate-600">Happy Clients</p>
                </div>
              </div>
            </div>
            <div class="order-1 grid grid-cols-2 gap-4 lg:order-2">
              <div v-for="(img, idx) in galleryImages.slice(0, 4)" :key="idx" class="aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-sm ring-1 ring-slate-900/5">
                <img :src="img" :alt="`Salon Photo ${idx + 1}`" class="size-full object-cover transition-transform duration-500 hover:scale-105" loading="lazy" referrerpolicy="no-referrer" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">What Our Clients Say</h2>
              <p class="mt-2 text-slate-600">Real feedback from visitors of Irum Khan Salon.</p>
            </div>
            <div class="flex items-center gap-3 rounded-full bg-white px-6 py-3 shadow-sm ring-1 ring-slate-200">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold">{{ b.rating }}</span>
              <span class="text-slate-400">/</span>
              <span class="text-sm text-slate-600">{{ b.reviewCount }} reviews</span>
            </div>
          </div>
          
          <div class="mt-12 grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="flex flex-col rounded-2xl bg-white p-6 shadow-sm ring-1 ring-slate-200">
              <div class="mb-4 flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="bg-slate-100" />
                <div>
                  <p class="text-sm font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="mb-3 flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <blockquote class="text-sm leading-relaxed text-slate-600 line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Info -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2">
            <!-- Details -->
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Visit Us</h2>
              <p class="mt-4 text-lg text-slate-600">
                Conveniently located in F-6 Markaz, Islamabad. Open daily to serve your beauty needs.
              </p>

              <dl class="mt-10 space-y-6">
                <div v-if="b.address" class="flex gap-4">
                  <dt class="flex-none"><UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" /></dt>
                  <dd class="text-slate-600">
                    {{ b.address }}
                  </dd>
                </div>
                <div v-if="b.phone" class="flex gap-4">
                  <dt class="flex-none"><UIcon name="i-lucide-phone" class="size-6 text-(--brand)" /></dt>
                  <dd><a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand)">{{ b.phone }}</a></dd>
                </div>
              </dl>

              <div v-if="b.hours" class="mt-12 rounded-2xl bg-(--brand-soft) p-8 ring-1 ring-(--brand)/10">
                <h3 class="flex items-center gap-2 font-bold text-(--brand-ink)">
                  <UIcon name="i-lucide-clock" class="size-5" />
                  Opening Hours
                </h3>
                <ul class="mt-4 space-y-2">
                  <li v-for="(hours, day) in b.hours" :key="day" class="flex justify-between text-sm" :class="day === todayName ? 'font-bold text-(--brand-ink)' : 'text-slate-600'">
                    <span>{{ day }}</span>
                    <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Form -->
            <div class="rounded-3xl bg-white p-8 shadow-xl ring-1 ring-slate-200">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div>
                    <label for="name" class="block text-sm font-semibold text-slate-900">Name *</label>
                    <input id="name" v-model="contactForm.name" type="text" required maxlength="100" class="mt-2 block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm" />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-900">Email *</label>
                    <input id="email" v-model="contactForm.email" type="email" required maxlength="254" class="mt-2 block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm" />
                  </div>
                </div>
                <div>
                  <label for="phone" class="block text-sm font-semibold text-slate-900">Phone (Optional)</label>
                  <input id="phone" v-model="contactForm.phone" type="tel" maxlength="30" class="mt-2 block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm" />
                </div>
                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-900">Message *</label>
                  <textarea id="message" v-model="contactForm.message" rows="4" required maxlength="2000" class="mt-2 block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm"></textarea>
                </div>

                <div v-if="formStatus === 'success'" class="rounded-xl bg-green-50 p-4 text-sm text-green-700" aria-live="polite">
                  Your email application should have opened. If it did not, please contact us directly at {{ b.phone }}.
                </div>
                <div v-if="formStatus === 'error'" class="rounded-xl bg-red-50 p-4 text-sm text-red-700" aria-live="polite">
                  Please fill in all required fields.
                </div>

                <button type="submit" :disabled="formStatus === 'sending'" class="w-full rounded-xl bg-(--brand) px-6 py-4 text-center text-sm font-bold text-white shadow-md hover:bg-(--brand-dark) focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) disabled:opacity-50 transition-all">
                  {{ formStatus === 'sending' ? 'Opening Email App...' : 'Open Email to Send Message' }}
                </button>
                <p class="text-center text-xs text-slate-500">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section id="location" class="scroll-mt-24 h-96 w-full bg-slate-100 grayscale hover:grayscale-0 transition-all duration-700">
        <iframe v-if="mapUrl" :src="mapUrl" class="size-full border-0" loading="lazy" allowfullscreen referrerpolicy="no-referrer-when-downgrade"></iframe>
        <div v-else class="flex size-full flex-col items-center justify-center p-8 text-center">
          <UIcon name="i-lucide-map-pin" class="size-12 text-slate-300" />
          <p class="mt-4 text-slate-600">{{ b.address }}</p>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 text-sm font-bold text-(--brand) underline underline-offset-4">Get Directions</a>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-8 md:grid-cols-4">
          <div class="col-span-1 md:col-span-2">
            <span class="text-lg font-bold">{{ b.title }}</span>
            <p class="mt-4 max-w-xs text-sm leading-relaxed text-slate-500">
              Islamabad's premier beauty destination and professional academy. Excellence in hair, nails, and makeup artistry.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest">Navigation</h4>
            <ul class="mt-4 space-y-2">
              <li><a href="#about" class="text-sm text-slate-500 hover:text-(--brand)">About</a></li>
              <li><a href="#services" class="text-sm text-slate-500 hover:text-(--brand)">Services</a></li>
              <li><a href="#reviews" class="text-sm text-slate-500 hover:text-(--brand)">Reviews</a></li>
              <li><a href="#contact" class="text-sm text-slate-500 hover:text-(--brand)">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest">Contact</h4>
            <ul class="mt-4 space-y-2">
              <li v-if="b.phone" class="text-sm text-slate-500">{{ b.phone }}</li>
              <li v-if="b.address" class="text-sm text-slate-500">{{ b.complete_address?.city }}, {{ b.complete_address?.country }}</li>
            </ul>
          </div>
        </div>
        <div class="mt-12 border-t border-slate-100 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex gap-4">
             <a v-if="b.cid" :href="`https://www.google.com/maps?cid=${b.cid}`" target="_blank" rel="noopener noreferrer" class="text-xs text-slate-400 hover:text-(--brand)">View on Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex bg-white/90 p-3 backdrop-blur-md shadow-[0_-4px_12px_rgba(0,0,0,0.05)] border-t border-slate-100">
        <a :href="`tel:${b.phone}`" class="flex flex-1 items-center justify-center gap-2 rounded-xl py-3 text-sm font-bold text-slate-900">
          <UIcon name="i-lucide-phone" class="size-4" />
          Call
        </a>
        <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 text-sm font-bold text-white shadow-sm">
          <UIcon name="i-lucide-map-pin" class="size-4" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth typography */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom selection */
::selection {
  background-color: #fdf8f4;
  color: #4a3728;
}

.transition-hover {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
</style>
