<script setup lang="ts">
const business = {
  title: "Adan Events Management & Decorater",
  category: "Event planner",
  address: "Jhangi Sayedan, Islamabad, PK",
  phone: "+92 310 2082286",
  rating: 4.9,
  review_count: 7,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 6 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfg_gBNDQHfAxk2gO_Nd_qOzjoZ_adIN5xAMdpOtd2MrCKOHsXdhCkgoYWmSVReIPyFP3yQykIKf3HaQYVhHY2M6Z9CxCbv3cpDFhcrWaePgwmc9dHD7jnP4nS04LId6nAvSceU=w1200-k-no",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  latitude: 33.622187499999995,
  longitude: 72.94568749999999,
  reviews: [
    { name: "Ali Bukhari", rating: 5, text: "That was an amazing experience.... Highly recommend... ❣️", date: "2025-02-07" },
    { name: "Raja Bazzi", rating: 4, text: "", date: "2026-10-19" },
    { name: "Busy Ibbi", rating: 5, text: "", date: "2025-09-17" },
    { name: "Ayesha Tabassum", rating: 5, text: "", date: "2025-06-08" },
    { name: "wajahat yaqoob", rating: 5, text: "", date: "2025-01-29" }
  ]
}

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Adan Events Management & Decorater provides professional event planning services in Jhangi Sayedan, Islamabad. Rated 4.9 stars by our clients.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: { addressLocality: 'Islamabad', addressCountry: 'PK', streetAddress: 'Jhangi Sayedan' },
    telephone: business.phone,
    geo: { latitude: business.latitude, longitude: business.longitude }
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)
const accent = { '--brand': '#d97706', '--brand-dark': '#b45309', '--brand-soft': '#fffbeb', '--brand-ink': '#92400e' }
const scroll = (id: string) => {
  isMobileMenuOpen.value = false
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}

const reviewsToShow = computed(() => business.reviews.filter(r => r.text))
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900" :style="accent">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-(--brand) text-white">Skip to content</a>
    
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-zinc-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <span class="font-bold text-lg">{{ business.title }}</span>
        <div class="hidden md:flex gap-6 items-center">
          <button v-for="link in ['About', 'Reviews', 'Contact']" :key="link" @click="scroll(link.toLowerCase())" class="text-sm font-medium hover:text-(--brand-ink)">{{ link }}</button>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark) transition-colors">Call {{ business.phone }}</a>
        </div>
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-zinc-100 p-4 space-y-4 bg-white">
        <button v-for="link in ['About', 'Reviews', 'Contact']" :key="link" @click="scroll(link.toLowerCase())" class="block w-full text-left font-medium">{{ link }}</button>
      </div>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-12 md:py-20 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-4xl md:text-5xl font-bold tracking-tight mb-6">{{ business.title }}</h1>
          <p class="text-xl text-zinc-600 mb-8">Professional event planning and decoration services in Jhangi Sayedan, Islamabad.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="px-6 py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark) transition-colors">Call for Inquiry</a>
            <a href="#contact" class="px-6 py-3 border border-zinc-200 rounded-lg font-semibold hover:bg-zinc-50 transition-colors">Get Directions</a>
          </div>
          <div class="mt-8 flex items-center gap-2 text-sm text-zinc-500">
            <UIcon name="i-lucide-star" class="text-(--brand-ink)" />
            <span class="font-semibold text-zinc-900">{{ business.rating }}</span>
            <span>({{ business.review_count }} Google reviews)</span>
          </div>
        </div>
        <img :src="business.thumbnail" :alt="business.title" class="rounded-2xl shadow-xl w-full aspect-video object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
      </section>

      <section id="about" class="bg-(--brand-soft) py-16 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-lg leading-relaxed text-zinc-700">Adan Events Management & Decorater is your trusted partner for creating memorable events in Islamabad. We specialize in bespoke event planning and creative decoration services designed to reflect your unique vision.</p>
        </div>
      </section>

      <section id="reviews" class="max-w-5xl mx-auto px-4 py-16 scroll-mt-24">
        <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-6">
          <div v-for="review in reviewsToShow" :key="review.name" class="p-6 bg-white border border-zinc-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-2 mb-4">
              <div class="font-bold text-(--brand-ink)">{{ review.name }}</div>
              <div class="flex gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.rating ? 'text-(--brand-ink)' : 'text-zinc-200'" class="size-4" />
              </div>
            </div>
            <p class="text-zinc-600 whitespace-pre-line leading-relaxed">{{ review.text }}</p>
            <div class="mt-4 text-xs text-zinc-400">{{ new Date(review.date).toLocaleDateString(undefined, { month: 'long', year: 'numeric' }) }}</div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-4 py-16 border-t border-zinc-100 scroll-mt-24">
        <h2 class="text-3xl font-bold mb-10">Visit Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0" />
              <div>
                <p class="font-semibold">Address</p>
                <p class="text-zinc-600">{{ business.address }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0" />
              <div>
                <p class="font-semibold">Phone</p>
                <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink) shrink-0" />
              <div>
                <p class="font-semibold">Availability</p>
                <p class="text-zinc-600">Open 24 hours, 7 days a week</p>
              </div>
            </div>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="inline-block mt-4 px-6 py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark)">Get Directions</a>
          </div>
          <div class="h-80 w-full rounded-xl overflow-hidden shadow-sm">
            <iframe :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" width="100%" height="100%" loading="lazy" :title="`Map showing ${business.title}`" class="border-0"></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-zinc-50 border-t border-zinc-100 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center text-sm text-zinc-500">
        <p class="font-bold text-zinc-900 mb-2">{{ business.title }}</p>
        <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
