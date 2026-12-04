<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "The Vows",
  category: "Wedding venue",
  address: "Islamabad Express Highway, Marquees Complex Rd, Nawaz, Islamabad, 46000, Pakistan",
  phone: "+92 304 3052222",
  review_count: 358,
  review_rating: 4.7,
  reviews_per_rating: { "1": 8, "2": 2, "3": 11, "4": 37, "5": 300 },
  latitude: 33.6475449,
  longitude: 73.1068537,
  timezone: "Asia/Karachi",
  place_id: "ChIJESZY8Rzr3zgRzMiMwgGloF0",
  link: "https://www.google.com/maps/place/The+Vows/data=!4m7!3m6!1s0x38dfeb1cf1582611:0x5da0a501c28cc8cc!8m2!3d33.6475449!4d73.1068537!16s%2Fg%2F11ml25jv3t!19sChIJESZY8Rzr3zgRzMiMwgGloF0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    "Friday": ["9 AM–11 PM"],
    "Monday": ["9 AM–11 PM"],
    "Saturday": ["9 AM–11 PM"],
    "Sunday": ["9 AM–11 PM"],
    "Thursday": ["9 AM–11 PM"],
    "Tuesday": ["9 AM–11 PM"],
    "Wednesday": ["9 AM–11 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfv2ZFvdVeWjLQ6YITo13Yxz2NjH6YDjVO6K7LRj5Dfz9lXOOK9Z7sDVu_EoQaKoUamg7Gjj0feqgYQz_axQVWtZi5o1u6bUsuNySKHjyLyQHc4RAmEUur8CdpaWeZixUR_cDyx7dw1bHZa=w1200-k-no",
  accessibility: ["Wheelchair accessible entrance", "Wheelchair accessible parking lot", "Wheelchair accessible restroom", "Wheelchair accessible seating"],
  reviews: [
    { name: "Salman Danish", rating: 5, date: "October 2026", text: "A good venue for events like weddings and corporate gatherings. Food was nice too. The biryani was actually biryani and not just spicy coloured rice." },
    { name: "Muhammad Aamir", rating: 4, date: "October 2026", text: "I went there to attend marriage (Waleema) of one of my friends. The overall aura of the marquee was very good. Lighting was impressive. Dining tables and utensils were neat and clean. Food quality was also fine. The Vows is located in an area full of luxury marquees." },
    { name: "Arshad Qureshi", rating: 5, date: "November 2026", text: "Wel decorated, delicious food, new furniture, excellent service. Feeling well." },
    { name: "Abubaker llyas", rating: 4, date: "August 2026", text: "Elegant place for weeding\nAtmosohere is very calm\nDecoration and interior designing is excellent" },
    { name: "Daniyal", rating: 4, date: "March 2026", text: "It's a beautiful marquee, genuinely exceptional decor and ambiance, food is decent, definitely could do better, poor food and event management but regardless a extraordinary place." }
  ]
}

const brand = {
  brand: "#854d0e",
  brandDark: "#713f12",
  brandSoft: "#fefce8",
  brandInk: "#713f12"
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `The Vows is a ${business.category.toLowerCase()} in Islamabad, featuring elegant decor, professional service, and impressive lighting for weddings and corporate gatherings.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const today = ref('')

onMounted(() => {
  const day = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  today.value = day
})

const phoneLink = `tel:${business.phone.replace(/\s+/g, '')}`
const directionsLink = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-stone-900" :style="{ '--brand': brand.brand, '--brand-dark': brand.brandDark, '--brand-soft': brand.brandSoft, '--brand-ink': brand.brandInk }">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:z-50 focus:p-4 focus:bg-white">Skip to content</a>

    <header class="sticky top-0 z-40 border-b border-stone-200 bg-white/95 backdrop-blur-xs">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Main navigation">
        <span class="text-lg font-semibold">{{ business.title }}</span>
        <div class="hidden items-center gap-6 md:flex">
          <a href="#about" class="text-sm hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="text-sm hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand-ink)">Contact</a>
          <a :href="phoneLink" class="rounded-sm bg-(--brand) px-4 py-2 text-sm font-medium text-white hover:bg-(--brand-dark) motion-reduce:transition-none">Call Now</a>
        </div>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" class="border-t border-stone-200 bg-white p-4 md:hidden">
        <div class="flex flex-col gap-4">
          <a href="#about" @click="isMenuOpen = false">About</a>
          <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
          <a href="#contact" @click="isMenuOpen = false">Contact</a>
        </div>
      </div>
    </header>

    <main id="main">
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <div class="grid items-center gap-12 md:grid-cols-2">
          <div class="space-y-6">
            <h1 class="text-5xl font-extrabold tracking-tighter text-stone-950 sm:text-6xl">{{ business.title }}</h1>
            <p class="text-xl text-stone-600">Premium wedding venue in Islamabad, Nawaz. Elegant atmosphere and exceptional service for your special day.</p>
            <div class="flex items-center gap-4">
              <a :href="phoneLink" class="rounded-sm bg-(--brand) px-6 py-3 font-semibold text-white hover:bg-(--brand-dark) motion-reduce:transition-none">Call to Book</a>
              <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="rounded-sm border border-stone-300 px-6 py-3 font-semibold text-stone-700 hover:border-stone-400">Get Directions</a>
            </div>
            <div class="flex items-center gap-2 text-sm">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
              </div>
              <span class="font-bold">{{ business.review_rating }}</span>
              <span class="text-stone-500">· {{ business.review_count }} reviews</span>
            </div>
          </div>
          <img :src="business.thumbnail" alt="The Vows wedding venue exterior" width="1200" height="630" loading="eager" fetchpriority="high" class="rounded-lg bg-stone-100 shadow-xl" referrerpolicy="no-referrer" />
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="mx-auto max-w-7xl px-4">
          <h2 class="mb-8 text-3xl font-bold">About Our Venue</h2>
          <div class="grid gap-12 md:grid-cols-2">
            <p class="text-lg leading-relaxed text-stone-700">The Vows is a dedicated {{ business.category.toLowerCase() }} located in the heart of Islamabad's marquee district. We specialize in providing an elegant, calm, and well-decorated environment for weddings and significant corporate events. Our facility features modern furniture, impressive lighting installations, and is maintained to the highest standards of cleanliness and service.</p>
            <div class="space-y-4">
              <h3 class="font-semibold text-stone-950">Features</h3>
              <ul class="grid grid-cols-2 gap-3">
                <li v-for="attr in business.accessibility" :key="attr" class="flex items-center gap-2 text-sm text-stone-600">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> {{ attr }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="mb-12 text-3xl font-bold">What Guests Say</h2>
        <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
          <div v-for="review in business.reviews" :key="review.name" class="rounded-lg border border-stone-200 p-6 shadow-xs">
            <div class="mb-4 flex items-center justify-between">
              <span class="font-semibold text-stone-950">{{ review.name }}</span>
              <span class="text-xs text-stone-400">{{ review.date }}</span>
            </div>
            <div class="mb-4 flex text-amber-500">
              <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-4" />
            </div>
            <p class="text-sm leading-relaxed text-stone-600 whitespace-pre-line">{{ review.text }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="mx-auto max-w-7xl px-4 py-16">
        <div class="grid gap-12 md:grid-cols-2">
          <div class="space-y-6">
            <h2 class="text-3xl font-bold">Plan Your Visit</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ business.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ business.phone }}</p>
              <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-block text-(--brand-ink) underline hover:no-underline">Get directions on Google Maps</a>
            </div>
            
            <h3 class="text-xl font-semibold">Opening Hours</h3>
            <ul class="space-y-1">
              <li v-for="(hours, day) in business.open_hours" :key="day" :class="[today === day ? 'font-bold text-(--brand-ink)' : 'text-stone-600']">
                {{ day }}: {{ hours.join(', ') }}
              </li>
            </ul>
          </div>
          <div class="h-80 overflow-hidden rounded-lg bg-stone-100 shadow-sm">
            <iframe 
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
              width="100%" height="100%" frameborder="0" loading="lazy" title="Location map" class="border-0"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="mt-16 border-t border-stone-200 bg-stone-50 py-12">
      <div class="mx-auto max-w-7xl px-4 text-center text-sm text-stone-500">
        <p class="mb-2 font-bold text-stone-900">{{ business.title }}</p>
        <p>&copy; {{ new Date().getFullYear() }} All rights reserved. Registered venue in Islamabad.</p>
        <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-4 block hover:text-(--brand-ink)">View on Google Maps</a>
      </div>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}
</style>
