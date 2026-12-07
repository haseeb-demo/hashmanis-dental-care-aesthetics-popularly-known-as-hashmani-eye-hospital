<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Hashmanis Dental Care & Aesthetics',
  category: 'Hospital & Dental Care',
  address: 'Plot No. JM-75, Jacob Lines, Muhammad Ali Jinnah Rd, Saddar Karachi, Pakistan',
  phone: '+92 21 111 142 273',
  review_rating: 4.8,
  review_count: 73,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLctbahaltkhaFlruiPkwQBg-61gtkaRnPiYruhltOOBafGsd-NrUDY7ftTyY824ei4LMEGhQSsKQ5FRHYiJeDhrP2onWjrcRHgWzkkY0fJJ4Alft8jz8Fe5z635_mbs0hhaC_N5=w408-h307-k-no',
  images: [
    { title: 'Reception', image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QCgbHKJLU7iGj2YNiBgWPF1IVNFWWfl670xVZEwDYieohweZNR_aoZuKgaA7vUAQYnXCQuo8UdPYw0DT4Rbrrh2Nhs0KT2iPD5abnFJG_PbcVPj9PHUCHnFKEpFcizZeoOsUt7=w397-h298-k-no' },
    { title: 'Clinic Interior', image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SdPUPe7IWd45TiRvYz5fqt04w1MKjVSmBfQhJFgEeRK9g5DIHsue7yqr3TxnqdjrF_2FnDVP2kUOKz0XPUoZ-CaSKO89fChGZSBBlVByZ5HWc8uqesm8CbrO9-zzWz646LOjDveg=w397-h298-k-no' }
  ],
  open_hours: {
    Monday: ['9 AM–7 PM'],
    Tuesday: ['9 AM–7 PM'],
    Wednesday: ['9 AM–7 PM'],
    Thursday: ['9 AM–7 PM'],
    Friday: ['9 AM–7 PM'],
    Saturday: ['9 AM–7 PM'],
    Sunday: ['Closed']
  },
  user_reviews: [],
  complete_address: {
    borough: 'Saddar',
    street: 'Plot No. JM-75, Jacob Lines, Muhammad Ali Jinnah Rd',
    city: 'Karachi',
    country: 'PK'
  },
  latitude: 24.86992,
  longitude: 67.0342538
})

const businessTitle = computed(() => b.value?.title || 'Hashmanis Dental Care & Aesthetics')
const businessCategory = computed(() => b.value?.category || 'Dental Care & Aesthetics')
const businessPhone = computed(() => b.value?.phone || '+92 21 111 142 273')
const businessAddress = computed(() => b.value?.address || 'Muhammad Ali Jinnah Rd, Saddar Karachi, Pakistan')
const reviewRating = computed(() => b.value?.review_rating || 4.8)
const reviewCount = computed(() => b.value?.review_count || 73)
const thumbnailImg = computed(() => b.value?.thumbnail || 'https://lh3.googleusercontent.com/grass-cs/AABkmLctbahaltkhaFlruiPkwQBg-61gtkaRnPiYruhltOOBafGsd-NrUDY7ftTyY824ei4LMEGhQSsKQ5FRHYiJeDhrP2onWjrcRHgWzkkY0fJJ4Alft8jz8Fe5z635_mbs0hhaC_N5=w408-h307-k-no')

const imagesList = computed(() => {
  const imgs = Array.isArray(b.value?.images) ? b.value.images : []
  return imgs.map((img: any) => img?.image).filter(Boolean)
})

const reviewsList = computed(() => {
  const revs = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return revs.filter((r: any) => r && typeof r.Description === 'string' && r.Description.trim().length > 0)
})

const openHoursMap = computed(() => {
  return b.value?.open_hours || {
    Monday: ['9 AM–7 PM'],
    Tuesday: ['9 AM–7 PM'],
    Wednesday: ['9 AM–7 PM'],
    Thursday: ['9 AM–7 PM'],
    Friday: ['9 AM–7 PM'],
    Saturday: ['9 AM–7 PM'],
    Sunday: ['Closed']
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Premier Dental & Aesthetic Care in Karachi`,
  description: `Experience professional dental scaling, polishing, crowns, teeth whitening, and aesthetic treatments at ${businessTitle.value} located in Saddar, Karachi. Rated 4.8/5 by patients.`,
  ogTitle: `${businessTitle.value}`,
  ogDescription: `Professional dental care and aesthetic treatments in Saddar, Karachi. Book your appointment today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional dental care and aesthetic treatments in Saddar, Karachi.`
})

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

// Navigation State
const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayDayName.value = days[d.getDay()] || 'Monday'
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been processed successfully.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields (Name, Email, and Message).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  const recipientEmail = 'info@hashmanis.com.pk'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened with your message ready to send.'
  } catch (err) {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email client automatically. Please contact us directly at ' + recipientEmail
  }
}

// FAQ Accordion active state
const activeFaq = ref<number | null>(null)
function toggleFaq(index: number) {
  activeFaq.value = activeFaq.value === index ? null : index
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900 shadow-md">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl shadow-xs">
            H
          </div>
          <div>
            <span class="font-bold text-base sm:text-lg tracking-tight block leading-tight line-clamp-1">{{ businessTitle }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ businessCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2.5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg">
        <nav class="flex flex-col space-y-2">
          <a href="#about" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">Services</a>
          <a href="#gallery" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">Gallery</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">Hours</a>
          <a href="#location" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">Location</a>
          <a href="#faq" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">FAQ</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand) font-medium">Contact Us</a>
        </nav>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-3">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 py-2.5 rounded-xl border border-slate-200 text-slate-800 font-semibold">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>Call {{ businessPhone }}</span>
          </a>
          <UButton to="#contact" @click="mobileMenuOpen = false" block class="bg-(--brand) text-white font-medium py-3 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative bg-gradient-to-b from-cyan-50/50 to-white py-16 lg:py-24 overflow-hidden border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Verified Hospital & Healthcare Facility</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                {{ businessTitle }}
              </h1>
              
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl text-pretty leading-relaxed">
                Dedicated clinical care and specialized dental treatments delivered by experienced professionals in Saddar, Karachi. Maintaining exceptional standards of cleanliness and patient comfort.
              </p>

              <!-- Rating badge -->
              <div class="flex items-center gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-bold text-slate-900">{{ reviewRating }} / 5.0</span>
                <span class="text-slate-400">•</span>
                <a href="#reviews" class="text-sm font-medium text-(--brand) hover:underline">
                  Based on {{ reviewCount }} verified Google patient reviews
                </a>
              </div>

              <!-- CTA Actions -->
              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm transition-all text-base">
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Request Appointment</span>
                </a>
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-800 font-semibold border border-slate-300 shadow-2xs transition-all text-base">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>

              <!-- Highlights bar -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-6 border-t border-slate-200/80 text-sm text-slate-600 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0" />
                  <span class="line-clamp-1">Saddar, Karachi</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand) shrink-0" />
                  <span>Open Mon–Sat</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-award" class="size-4 text-(--brand) shrink-0" />
                  <span>Expert Specialists</span>
                </div>
              </div>

            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-cyan-600/20 to-teal-500/20 blur-xl opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-200 bg-white aspect-[4/3]">
                  <img 
                    :src="thumbnailImg" 
                    alt="Hashmanis Dental Care & Aesthetics facility" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="text-xs font-semibold uppercase tracking-wider text-cyan-300">Modern Facility</p>
                      <p class="text-sm font-medium">State-of-the-art equipment & hygiene standards</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight text-balance">
                Commitment to clinical excellence and compassionate patient care.
              </h2>
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                {{ businessTitle }} is widely recognized for offering top-tier healthcare, specialized dental care, and aesthetic treatments. Popularly known for its trusted medical heritage, our facility provides comprehensive procedures ranging from routine dental scaling and polishing to advanced treatments like wisdom tooth extraction and teeth whitening.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Patients consistently highlight our clean environment, skilled practitioners like Dr. Maria Hashmani and Dr. Sapna, and cooperative staff who ensure every procedure is smooth, comfortable, and managed with precision.
              </p>

              <div class="grid grid-cols-2 gap-6 pt-4">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="text-3xl font-extrabold text-(--brand)">4.8 / 5</div>
                  <div class="text-xs text-slate-500 font-medium mt-1">Patient Satisfaction Rating</div>
                </div>
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="text-3xl font-extrabold text-(--brand)">70+</div>
                  <div class="text-xs text-slate-500 font-medium mt-1">Verified Reviews & Testimonials</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div v-for="(imgObj, idx) in imagesList.slice(0, 2)" :key="idx" class="rounded-2xl overflow-hidden shadow-md aspect-square bg-slate-100">
                <img 
                  :src="imgObj" 
                  alt="Clinic interior view" 
                  class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Our Specialties</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Comprehensive Dental & Aesthetic Care</h2>
            <p class="text-slate-600 text-base sm:text-lg">Professional treatments performed with advanced medical technology and expert clinical supervision.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Dental Scaling & Polishing</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional deep cleaning to remove plaque, tartar, and surface stains, ensuring optimal gum health and a radiant smile.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500">Expert Care</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">Book Consultation &rarr;</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Teeth Whitening</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Advanced aesthetic whitening treatments designed to brighten your smile safely with clear pre-treatment guidance.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500">Aesthetic Care</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">Book Consultation &rarr;</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Wisdom Tooth Extraction</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Pain-managed surgical extractions and minor dental procedures handled with meticulous care and experienced oversight.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500">Surgical Service</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">Book Consultation &rarr;</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">General Dental Checkups</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Comprehensive routine dental diagnostics and preventive care plans customized for individuals and families.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500">Preventive Care</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">Book Consultation &rarr;</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-eye" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Specialized Hospital Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Renowned medical infrastructure and specialist consultations carrying forward the trusted legacy of Hashmani healthcare group.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500">Specialized Wing</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">Book Consultation &rarr;</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-shield-plus" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Aesthetic Treatments</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Advanced cosmetic and aesthetic procedures performed in a clean, modern, and welcoming clinical environment.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500">Aesthetics</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">Book Consultation &rarr;</a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 bg-white border-t border-slate-200" v-if="imagesList.length > 0">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Modern Facility</h2>
            <p class="text-slate-600 text-base">Explore our clean reception area and well-equipped treatment rooms.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(imgUrl, idx) in imagesList" :key="idx" class="rounded-2xl overflow-hidden shadow-sm border border-slate-200 aspect-[4/3] bg-slate-100">
              <img 
                :src="imgUrl" 
                alt="Clinic photo" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-cyan-400 bg-cyan-950/80 px-3 py-1 rounded-full border border-cyan-800">Why Patients Trust Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Exceptional dental standards with patient comfort at heart.
              </h2>
              <p class="text-slate-300 leading-relaxed text-base">
                Patients consistently recommend our dental and aesthetic clinic for our professionalism, transparent explanations, and scrupulous cleanliness.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white font-semibold shadow-sm transition-all">
                  <span>Schedule Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-3">
                <div class="size-10 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Expert Specialists</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Care delivered by highly skilled dental practitioners like Dr. Maria Hashmani and Dr. Sapna.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-3">
                <div class="size-10 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Pristine Cleanliness</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Hospital-grade sterilization protocols and immaculate clinic hygiene maintained at all times.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-3">
                <div class="size-10 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Transparent Process</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Procedures and expectations explained thoroughly in advance to ensure complete patient peace of mind.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-3">
                <div class="size-10 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Reliable Schedule</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Structured appointment timing designed to respect your schedule with cooperative administrative support.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Selected Patient Reviews</h2>
            <p class="text-slate-600 text-base">Read genuine experiences shared by patients who visited our practice.</p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in reviewsList.slice(0, 6)" :key="idx" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs font-medium text-slate-400">{{ review.When || 'Recently' }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm shrink-0">
                  {{ review.Name ? review.Name.charAt(0).toUpperCase() : 'P' }}
                </div>
                <div>
                  <div class="font-semibold text-slate-900 text-sm">{{ review.Name || 'Patient' }}</div>
                  <div class="text-xs text-slate-500 font-medium">Verified Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-slate-500">
            No patient reviews available at this moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Timing</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Opening Hours</h2>
            <p class="text-slate-600 text-base">We are available six days a week to accommodate your dental and healthcare needs.</p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="(times, day) in openHoursMap" 
                :key="day" 
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': todayDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-slate-900 font-medium">{{ day }}</span>
                  <span v-if="todayDayName === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-normal">Today</span>
                </div>
                <div class="text-slate-600 font-medium">
                  <span v-if="Array.isArray(times) && times.length > 0">{{ times.join(', ') }}</span>
                  <span v-else class="text-slate-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Visit Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Location</h2>
            <p class="text-slate-600 text-base">{{ businessAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-slate-900">Hashmanis Dental Care & Aesthetics</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ businessAddress }}</p>
              </div>

              <div class="space-y-4 pt-4 border-t border-slate-100">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) mt-0.5 shrink-0" />
                  <div>
                    <div class="text-xs text-slate-400 font-medium uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${businessPhone}`" class="text-slate-800 font-semibold hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) mt-0.5 shrink-0" />
                  <div>
                    <div class="text-xs text-slate-400 font-medium uppercase tracking-wider">Area</div>
                    <span class="text-slate-800 font-semibold">Saddar, Karachi, Pakistan</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs transition-all"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden shadow-sm border border-slate-200 bg-slate-200">
              <iframe
                title="Location Map"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b?.latitude || 24.86992},${b?.longitude || 67.0342538}&z=15&output=embed`"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Support</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-base">Find answers regarding appointments, timings, and procedures.</p>
          </div>

          <div class="space-y-4">
            
            <div class="border border-slate-200 rounded-2xl overflow-hidden bg-slate-50/50">
              <button 
                @click="toggleFaq(1)" 
                class="w-full px-6 py-4 text-left font-semibold text-slate-900 flex items-center justify-between focus:outline-hidden"
                aria-expanded="activeFaq === 1"
              >
                <span>How can I book an appointment?</span>
                <UIcon :name="activeFaq === 1 ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 text-slate-500" />
              </button>
              <div v-if="activeFaq === 1" class="px-6 pb-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-3">
                You can book an appointment by calling us directly at {{ businessPhone }} or by filling out the enquiry form on our website.
              </div>
            </div>

            <div class="border border-slate-200 rounded-2xl overflow-hidden bg-slate-50/50">
              <button 
                @click="toggleFaq(2)" 
                class="w-full px-6 py-4 text-left font-semibold text-slate-900 flex items-center justify-between focus:outline-hidden"
                aria-expanded="activeFaq === 2"
              >
                <span>What are your operating hours?</span>
                <UIcon :name="activeFaq === 2 ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 text-slate-500" />
              </button>
              <div v-if="activeFaq === 2" class="px-6 pb-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-3">
                We are open Monday through Saturday from 9 AM to 7 PM. We are closed on Sundays.
              </div>
            </div>

            <div class="border border-slate-200 rounded-2xl overflow-hidden bg-slate-50/50">
              <button 
                @click="toggleFaq(3)" 
                class="w-full px-6 py-4 text-left font-semibold text-slate-900 flex items-center justify-between focus:outline-hidden"
                aria-expanded="activeFaq === 3"
              >
                <span>Where is the clinic located?</span>
                <UIcon :name="activeFaq === 3 ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 text-slate-500" />
              </button>
              <div v-if="activeFaq === 3" class="px-6 pb-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-3">
                We are located at {{ businessAddress }}.
              </div>
            </div>

            <div class="border border-slate-200 rounded-2xl overflow-hidden bg-slate-50/50">
              <button 
                @click="toggleFaq(4)" 
                class="w-full px-6 py-4 text-left font-semibold text-slate-900 flex items-center justify-between focus:outline-hidden"
                aria-expanded="activeFaq === 4"
              >
                <span>What dental services do you provide?</span>
                <UIcon :name="activeFaq === 4 ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 text-slate-500" />
              </button>
              <div v-if="activeFaq === 4" class="px-6 pb-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-3">
                We provide dental scaling, polishing, teeth whitening, wisdom tooth extraction, general checkups, and specialized aesthetic treatments.
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Contact Our Practice</h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Have questions or want to request an appointment? Reach out to our team through phone or send us a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 font-medium uppercase">Call Us</div>
                    <a :href="`tel:${businessPhone}`" class="text-slate-900 font-bold hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 font-medium uppercase">Address</div>
                    <div class="text-slate-900 font-semibold text-sm">{{ businessAddress }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-sm">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
              <p class="text-slate-600 text-sm mb-6">Fill out the form below and your email app will open ready to send your enquiry.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input type="text" id="website-hp" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-slate-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="you@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-slate-900 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-slate-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we assist you with your dental or healthcare needs?" 
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-slate-900 text-sm"
                  ></textarea>
                </div>

                <div v-if="formMessage" :class="formStatus === 'error' ? 'text-red-600 bg-red-50 border-red-200' : 'text-emerald-700 bg-emerald-50 border-emerald-200'" class="p-4 rounded-xl text-sm border font-medium" aria-live="polite">
                  {{ formMessage }}
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs transition-all text-base min-h-[44px]"
                  >
                    Send Enquiry
                  </button>
                  <p class="text-xs text-slate-400 mt-2">This form opens your email app with your message ready to send.</p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold">H</div>
              <span class="font-bold text-base tracking-tight line-clamp-1">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Committed to professional healthcare, dental excellence, and aesthetic care in Saddar, Karachi.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Support & Hours</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-cyan-400 shrink-0" />
                <a :href="`tel:${businessPhone}`" class="hover:text-white">{{ businessPhone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-400 shrink-0 mt-0.5" />
                <span>{{ businessAddress }}</span>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500">
          &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        :href="`tel:${businessPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-900 font-semibold text-sm min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm min-h-[44px]"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
