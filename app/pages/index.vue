<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value ? rawData.value : {}))

useSeoMeta({
  title: 'Dr Fahad Ahmed dental & maxillofacial surgery clinic | Dental clinic in Karachi',
  description: 'Professional dental and maxillofacial surgery clinic in Block 8 Clifton, Karachi. Offering expert care with a focus on integrity and patient comfort.',
  ogTitle: 'Dr Fahad Ahmed dental & maxillofacial surgery clinic',
  ogDescription: 'Professional dental and maxillofacial surgery clinic in Block 8 Clifton, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Dr Fahad Ahmed dental & maxillofacial surgery clinic',
  twitterDescription: 'Professional dental and maxillofacial surgery clinic in Block 8 Clifton, Karachi.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

useSchemaOrg([
  defineWebPage({
    name: 'Dr Fahad Ahmed dental & maxillofacial surgery clinic'
  }),
  defineWebSite({
    name: 'Dr Fahad Ahmed dental & maxillofacial surgery clinic'
  }),
  defineLocalBusiness({
    '@type': 'MedicalBusiness',
    name: 'Dr Fahad Ahmed dental & maxillofacial surgery clinic',
    image: b.value?.thumbnail || '',
    telephone: b.value?.phone || '',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8351368,
      longitude: b.value?.longitude || 67.0355229
    },
    priceRange: '$$'
  })
])

const mobileMenuOpen = ref(false)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

const clinicTitle = computed(() => cleanString(b.value?.title) || 'Dr Fahad Ahmed Dental & Maxillofacial Surgery Clinic')
const clinicCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const clinicPhone = computed(() => cleanString(b.value?.phone) || '+92 313 2040936')
const clinicThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')

const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Shop no. G10 Clifton view apartment')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Block 8 Clifton')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code) || '75600')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'Pakistan')

const fullAddressString = computed(() => {
  const parts = [street.value, borough.value, city.value, postalCode.value, country.value]
  return parts.filter(Boolean).join(', ')
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude || 24.8351368
  const lon = b.value?.longitude || b.value?.longtitude || 67.0355229
  return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude || 24.8351368
  const lon = b.value?.longitude || b.value?.longtitude || 67.0355229
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
})

const hours = computed(() => {
  if (b.value?.open_hours && typeof b.value.open_hours === 'object') {
    return b.value.open_hours as Record<string, string[]>
  }
  return {
    Monday: ['6–9 PM'],
    Tuesday: ['6–9 PM'],
    Wednesday: ['6–9 PM'],
    Thursday: ['6–9 PM'],
    Friday: ['6–9 PM'],
    Saturday: ['6–9 PM'],
    Sunday: ['Closed']
  }
})

const currentDayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  } catch {
    currentDayName.value = ''
  }
})

const allReviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter((r) => cleanString(r?.Description || r?.text_original))
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been noted.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = cleanString(b.value?.emails?.[0]) || 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = `Unable to open email app. Please contact us directly at ${recipient}.`
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-left group">
          <span class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg border border-teal-200">
            FA
          </span>
          <div>
            <span class="block font-semibold text-zinc-900 text-sm sm:text-base leading-tight group-hover:text-(--brand) transition-colors">
              {{ clinicTitle }}
            </span>
            <span class="text-xs text-zinc-500 font-medium">
              {{ clinicCategory }} • {{ borough }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a :href="`tel:${clinicPhone}`">
            <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="md">
              {{ clinicPhone }}
            </UButton>
          </a>
          <a href="#contact">
            <UButton icon="i-lucide-calendar" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
              Book Consultation
            </UButton>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-zinc-200 px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#contact"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-4 flex flex-col gap-2">
          <a :href="`tel:${clinicPhone}`" class="w-full">
            <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="lg" block>
              {{ clinicPhone }}
            </UButton>
          </a>
          <a href="#contact" class="w-full" @click="mobileMenuOpen = false">
            <UButton icon="i-lucide-calendar" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
              Book Consultation
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-16 pb-20 lg:pt-24 lg:pb-32 overflow-hidden bg-(--brand-soft)/30 border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase border border-teal-200">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Specialized Dental & Maxillofacial Care
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ clinicTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty leading-relaxed">
                Dedicated professional dental services and expert maxillofacial surgery rooted in integrity, patient comfort, and uncompromised clinical standards in {{ borough }}, {{ city }}.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact">
                  <UButton icon="i-lucide-calendar" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs px-6">
                    Book Appointment
                  </UButton>
                </a>
                <a :href="`tel:${clinicPhone}`">
                  <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="xl">
                    Call Clinic
                  </UButton>
                </a>
              </div>

              <!-- Quick rating badge if available -->
              <div v-if="b?.review_rating" class="flex items-center gap-3 pt-4 border-t border-zinc-200/60 max-w-md">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-zinc-700">
                  <span class="font-bold text-zinc-900">{{ b.review_rating }}.0</span> rating from <span class="font-bold text-zinc-900">{{ b.review_count }}</span> verified patient reviews
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 sm:aspect-square rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-zinc-100">
                  <img
                    v-if="clinicThumbnail"
                    :src="clinicThumbnail"
                    :alt="clinicTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-zinc-400 bg-zinc-50">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-600 mb-3" />
                    <span class="font-medium text-zinc-700 text-lg">{{ clinicTitle }}</span>
                    <span class="text-xs text-zinc-500 mt-1">{{ borough }}, {{ city }}</span>
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-lg border border-zinc-100 hidden sm:flex items-center gap-3 max-w-xs">
                  <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-heart-handshake" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-zinc-900">Patient-First Integrity</p>
                    <p class="text-[11px] text-zinc-500">Honest care focused purely on your well-being.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-zinc-100">
            <div class="px-2">
              <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Primary Focus</p>
              <p class="mt-1 text-base font-bold text-zinc-900">{{ clinicCategory }}</p>
            </div>
            <div class="px-2">
              <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Location</p>
              <p class="mt-1 text-base font-bold text-zinc-900">{{ borough }}, {{ city }}</p>
            </div>
            <div class="px-2">
              <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Patient Satisfaction</p>
              <p class="mt-1 text-base font-bold text-teal-700 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                {{ b?.review_rating ? `${b.review_rating}.0 / 5.0` : '5.0 / 5.0' }}
              </p>
            </div>
            <div class="px-2">
              <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Direct Contact</p>
              <p class="mt-1 text-base font-bold text-zinc-900 truncate">{{ clinicPhone }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
                About The Practice
              </UBadge>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
                Committed to clinical excellence & honest patient care.
              </h2>

              <p class="text-zinc-600 leading-relaxed">
                Located conveniently in {{ borough }}, {{ city }}, <span class="font-semibold text-zinc-900">{{ clinicTitle }}</span> provides comprehensive dental care and maxillofacial surgery services. Led with professional integrity, our practice prioritizes transparent treatment plans tailored specifically to your needs without unnecessary procedures.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Patient-Centric Integrity</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Honest diagnostics and transparent guidance for every visitor.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Specialized Expertise</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Experienced professional care covering advanced dental and maxillofacial requirements.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Welcoming Environment</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Calm, reassuring bedside manner designed to alleviate dental anxiety.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-200 space-y-6">
              <h3 class="text-xl font-bold text-zinc-900">Clinic Information at a Glance</h3>
              
              <div class="divide-y divide-zinc-200">
                <div class="py-3 flex justify-between text-sm">
                  <span class="text-zinc-500 font-medium">Practice Type</span>
                  <span class="font-semibold text-zinc-900">{{ clinicCategory }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="text-zinc-500 font-medium">Neighborhood</span>
                  <span class="font-semibold text-zinc-900">{{ borough }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="text-zinc-500 font-medium">City</span>
                  <span class="font-semibold text-zinc-900">{{ city }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="text-zinc-500 font-medium">Postal Code</span>
                  <span class="font-semibold text-zinc-900">{{ postalCode }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="text-zinc-500 font-medium">Phone</span>
                  <span class="font-semibold text-zinc-900">{{ clinicPhone }}</span>
                </div>
              </div>

              <div class="pt-2">
                <a href="#contact" class="block w-full">
                  <UButton block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Schedule Your Visit
                  </UButton>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
              Clinical Services
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Expert dental & maxillofacial care
            </h2>
            <p class="text-zinc-600 text-base">
              Dedicated professional treatment focused on oral health restoration, precision surgery, and patient comfort.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4 hover:border-teal-300 transition-colors">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Comprehensive Dental Consultations</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Thorough clinical examination, precise diagnostic evaluation, and transparent advice regarding your dental health without pressure for unnecessary treatments.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4 hover:border-teal-300 transition-colors">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Maxillofacial Surgery</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Specialized surgical procedures executed with meticulous precision, prioritizing patient safety, post-operative care, and comfort.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4 hover:border-teal-300 transition-colors">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Preventive & Restorative Care</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Focused treatments designed to preserve natural teeth, restore dental function, and maintain long-term oral hygiene standards.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
                Patient Trust
              </UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
                Why patients recommend our clinic
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Based on verified patient reviews and professional dedication, our practice stands out through genuine integrity and attentive bedside manner.
              </p>
              <div>
                <a href="#contact">
                  <UButton class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" size="lg">
                    Book Your Appointment
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  01
                </div>
                <h3 class="font-bold text-zinc-900">Absolute Integrity</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Reviewers frequently highlight honest guidance and an absence of pressure for unnecessary treatments.
                </p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  02
                </div>
                <h3 class="font-bold text-zinc-900">Exceptional Bedside Manner</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  A welcoming, smiling approach that helps patients feel relaxed throughout their visit.
                </p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  03
                </div>
                <h3 class="font-bold text-zinc-900">Professional Excellence</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Highly professional surgical and dental care backed by specialized training and experience.
                </p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  04
                </div>
                <h3 class="font-bold text-zinc-900">Convenient Location</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Easily accessible clinic location situated in {{ borough }}, {{ city }}.
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to experience professional & honest dental care?
          </h2>
          <p class="text-teal-100 max-w-xl mx-auto text-base">
            Schedule a consultation with Dr Fahad Ahmed today and take the first step towards optimal oral health.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact">
              <UButton size="xl" class="bg-white text-teal-900 hover:bg-teal-50 font-semibold px-8">
                Book Consultation
              </UButton>
            </a>
            <a :href="`tel:${clinicPhone}`">
              <UButton size="xl" color="neutral" variant="outline" class="border-white text-white hover:bg-teal-800">
                Call {{ clinicPhone }}
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
              Patient Feedback
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected reviews
            </h2>
            <p class="text-zinc-600 text-base">
              Read what our patients have to say about their experience at our clinic.
            </p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div
              v-for="(review, index) in allReviews"
              :key="review.review_id || index"
              class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">
                    {{ review.When || 'Verified patient' }}
                  </span>
                </div>

                <p class="text-zinc-700 text-sm sm:text-base leading-relaxed italic">
                  "{{ cleanString(review.Description || review.text_original) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <UAvatar
                  v-if="cleanString(review.ProfilePicture)"
                  :src="review.ProfilePicture"
                  :alt="review.Name || 'Patient'"
                  size="md"
                />
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-sm">
                  {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                </div>
                <div>
                  <p class="font-semibold text-zinc-900 text-sm">{{ cleanString(review.Name) || 'Verified Patient' }}</p>
                  <p class="text-xs text-zinc-500">Google Review</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-8">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
              Clinic Timings
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening hours
            </h2>
            <p class="text-zinc-600 text-base">
              Plan your visit according to our standard weekly consultation schedule.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-200">
              <div
                v-for="(times, day) in hours"
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'bg-teal-50/60 font-semibold text-teal-900': currentDayName === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-zinc-900 font-medium">{{ day }}</span>
                  <UBadge v-if="currentDayName === day" variant="subtle" color="success" class="text-[10px]">Today</UBadge>
                </div>
                <div class="text-zinc-600 font-medium">
                  <span v-for="(slot, idx) in safeArray<string>(times)" :key="idx" class="inline-block">
                    {{ slot }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
              Find Us
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our location & directions
            </h2>
            <p class="text-zinc-600 text-base">
              Conveniently located in {{ borough }}, {{ city }}. Visit our clinic or get directions directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-2xl border border-zinc-200">
              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-zinc-900">Clinic Address</h3>
                  <p class="text-sm text-zinc-600 mt-1 leading-relaxed">
                    {{ street }}<br />
                    {{ borough }}, {{ city }} {{ postalCode }}<br />
                    {{ country }}
                  </p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-zinc-900">Phone Contact</h3>
                  <p class="text-sm text-zinc-600 mt-1">
                    <a :href="`tel:${clinicPhone}`" class="hover:text-(--brand) underline underline-offset-4">
                      {{ clinicPhone }}
                    </a>
                  </p>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="block w-full">
                  <UButton block icon="i-lucide-navigation" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Get Directions on Google Maps
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-zinc-200 shadow-xs">
              <iframe
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Map Location"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
              FAQ
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently asked questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find quick answers regarding our appointments, timings, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="bg-white p-6 rounded-2xl border border-zinc-200 group">
              <summary class="font-semibold text-zinc-900 cursor-pointer list-none flex items-center justify-between">
                <span>What are the clinic opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-zinc-600 leading-relaxed">
                The clinic operates Monday through Saturday from 6:00 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-zinc-200 group">
              <summary class="font-semibold text-zinc-900 cursor-pointer list-none flex items-center justify-between">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-zinc-600 leading-relaxed">
                We are located at {{ fullAddressString }}.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-zinc-200 group">
              <summary class="font-semibold text-zinc-900 cursor-pointer list-none flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-zinc-600 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ clinicPhone }} or by using our online contact form below.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-zinc-200 group">
              <summary class="font-semibold text-zinc-900 cursor-pointer list-none flex items-center justify-between">
                <span>What services are offered?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-zinc-600 leading-relaxed">
                We offer professional dental care and specialized maxillofacial surgery services with a strong focus on transparent diagnostics and patient comfort.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="neutral" class="rounded-full px-3 py-1 text-xs font-semibold">
              Get in Touch
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact & Bookings
            </h2>
            <p class="text-zinc-600 text-base">
              Reach out to schedule your consultation or ask any questions about our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-200">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
                <p class="text-sm text-zinc-600">
                  Feel free to contact us via phone or visit our clinic during consultation hours.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">Phone</p>
                    <a :href="`tel:${clinicPhone}`" class="text-base font-bold text-zinc-900 hover:text-(--brand)">
                      {{ clinicPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">Address</p>
                    <p class="text-sm font-semibold text-zinc-900 mt-0.5">
                      {{ fullAddressString }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">Timings</p>
                    <p class="text-sm font-semibold text-zinc-900 mt-0.5">
                      Mon – Sat: 6:00 PM – 9:00 PM<br />Sun: Closed
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-zinc-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-zinc-900">Send an Enquiry</h3>
                  <p class="text-sm text-zinc-600">
                    Fill out the form below to prepare an email message directly to our clinic.
                  </p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-700">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="name"
                      type="text"
                      required
                      maxlength="100"
                      v-model="contactForm.name"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-lg border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-700">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="email"
                      type="email"
                      required
                      maxlength="254"
                      v-model="contactForm.email"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-lg border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-zinc-700">
                    Phone Number (Optional)
                  </label>
                  <input
                    id="phone"
                    type="tel"
                    maxlength="30"
                    v-model="contactForm.phone"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-lg border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-700">
                    Message <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="message"
                    required
                    rows="4"
                    maxlength="2000"
                    v-model="contactForm.message"
                    class="w-full px-4 py-3 rounded-lg border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    placeholder="Please describe your query or preferred appointment time..."
                  ></textarea>
                </div>

                <div aria-live="polite" class="space-y-3">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full h-12 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-lg shadow-xs transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Send Message via Email App</span>
                  </button>

                  <p v-if="formMessage" class="text-xs font-medium text-zinc-600 bg-teal-50 p-3 rounded-lg border border-teal-100">
                    {{ formMessage }}
                  </p>

                  <p class="text-[11px] text-zinc-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <span class="text-white font-bold text-lg block">
              {{ clinicTitle }}
            </span>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Professional dental and maxillofacial surgery clinic dedicated to integrity, patient comfort, and clinical excellence in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Location</h4>
            <p class="text-sm leading-relaxed">
              {{ fullAddressString }}
            </p>
            <p class="text-sm pt-2">
              <a :href="`tel:${clinicPhone}`" class="text-white font-medium hover:underline">
                {{ clinicPhone }}
              </a>
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Consultation Hours</h4>
            <p class="text-sm leading-relaxed">
              Monday – Saturday<br />
              6:00 PM – 9:00 PM<br /><br />
              Sunday: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ clinicTitle }}. All rights reserved.</p>
          <p class="text-zinc-400">Professional healthcare website</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a :href="`tel:${clinicPhone}`" class="flex-1">
        <UButton block icon="i-lucide-phone" color="neutral" variant="outline" size="md">
          Call Clinic
        </UButton>
      </a>
      <a href="#contact" class="flex-1">
        <UButton block icon="i-lucide-calendar" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
          Book Visit
        </UButton>
      </a>
    </div>

  </div>
</template>
