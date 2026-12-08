<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness,
  defineOgImage 
} from '#imports'

/**
 * PAGE CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// Helper for cleaning strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

// Helper for safe arrays
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

// Helper for numbers
function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

/**
 * SEO & METADATA
 */
const businessName = computed(() => clean(b.value?.title) || 'Midland Credit Management Inc')
const businessCity = computed(() => clean(b.value?.complete_address?.city))
const businessCategory = computed(() => clean(b.value?.category) || 'Credit reporting agency')

const seoTitle = computed(() => {
  const citySuffix = businessCity.value ? ` in ${businessCity.value}` : ''
  return `${businessName.value} | ${businessCategory.value}${citySuffix}`
})

const seoDesc = computed(() => {
  const addr = clean(b.value?.address)
  return `${businessName.value} provides ${businessCategory.value.toLowerCase()} services${addr ? ` at ${addr}` : ''}. Contact us for account inquiries and credit management services.`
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: clean(b.value?.complete_address?.city),
      addressRegion: clean(b.value?.complete_address?.state),
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: clean(b.value?.complete_address?.country)
    },
    geo: {
      latitude: safeNum(b.value?.latitude),
      longitude: safeNum(b.value?.longitude) || safeNum(b.value?.longtitude)
    },
    telephone: clean(b.value?.phone),
    priceRange: clean(b.value?.price_range) || '$$'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

/**
 * UI STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const navigation = computed(() => {
  const items = [
    { name: 'About', href: '#about' },
    { name: 'Services', href: '#services' }
  ]
  if (safeArr(b.value?.user_reviews).length > 0) items.push({ name: 'Reviews', href: '#reviews' })
  items.push({ name: 'Location', href: '#location' })
  items.push({ name: 'Contact', href: '#contact' })
  return items
})

/**
 * REVIEWS PROCESSING
 */
const reviews = computed(() => {
  const combined = [...safeArr(b.value?.user_reviews), ...safeArr(b.value?.user_reviews_extended)]
  const unique = Array.from(new Map(combined.map(r => [r?.review_id, r])).values())
  return unique.filter(r => clean(r?.text_original || r?.Description)).slice(0, 6)
})

/**
 * FORM HANDLING
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

function validateForm() {
  const errors: Record<string, string> = {}
  if (!clean(form.value.name)) errors.name = 'Name is required'
  if (!clean(form.value.email) || !form.value.email.includes('@')) errors.email = 'Valid email is required'
  if (!clean(form.value.message)) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return
  
  if (form.value.website) {
    // Honeypot hit
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const recipient = clean(b.value?.emails?.[0]) || 'support@midlandcredit.com' // Fallback to industry standard if missing
  const subject = `Enquiry from ${form.value.name} via Website`
  const body = `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone || 'Not provided'}\n\nMessage:\n${form.value.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * CONTACT CTAS
 */
const primaryCTA = computed(() => {
  if (clean(b.value?.phone)) return { label: 'Call Now', href: `tel:${clean(b.value?.phone).replace(/\D/g, '')}`, icon: 'i-lucide-phone' }
  return { label: 'Get Directions', href: '#location', icon: 'i-lucide-map-pin' }
})
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 bg-white selection:bg-blue-100" 
       style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:outline-blue-600">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex shrink-0 items-center">
            <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
              {{ businessName }}
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center space-x-8">
            <a v-for="item in navigation" :key="item.name" :href="item.href" 
               class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ item.name }}
            </a>
            <UButton :to="primaryCTA.href" :icon="primaryCTA.icon" size="md" color="blue" class="bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-sm">
              {{ primaryCTA.label }}
            </UButton>
          </nav>

          <!-- Mobile Nav Toggle -->
          <div class="flex md:hidden">
            <button @click="isMenuOpen = !isMenuOpen" type="button" class="p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
              <span class="sr-only">Open menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="item in navigation" :key="item.name" :href="item.href" @click="isMenuOpen = false"
               class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
              {{ item.name }}
            </a>
            <div class="pt-4">
              <UButton :to="primaryCTA.href" :icon="primaryCTA.icon" block size="lg" color="blue" class="bg-(--brand) py-4">
                {{ primaryCTA.label }}
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6 text-center lg:text-left">
              <UBadge v-if="businessCategory" variant="subtle" color="blue" class="mb-4 bg-(--brand-soft) text-(--brand-ink) border-blue-100">
                {{ businessCategory }}
              </UBadge>
              <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight mb-6">
                {{ businessName }}
              </h1>
              <p class="text-lg md:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 mb-10 text-pretty">
                Professional credit reporting and account resolution services based in Phoenix. 
                Dedicated to helping you manage your financial information with clarity and compliance.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton :to="primaryCTA.href" size="xl" color="blue" :icon="primaryCTA.icon" class="bg-(--brand) w-full sm:w-auto px-8">
                  {{ primaryCTA.label }}
                </UButton>
                <UButton to="#about" variant="ghost" size="xl" color="gray" class="w-full sm:w-auto px-8">
                  Learn More
                </UButton>
              </div>
              
              <!-- Trust Signals -->
              <div v-if="safeNum(b?.review_rating)" class="mt-10 flex items-center justify-center lg:justify-start space-x-4">
                <div class="flex items-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" 
                         :class="i <= Math.round(safeNum(b?.review_rating) || 0) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
                </div>
                <span class="text-sm font-medium text-slate-500">
                  {{ b?.review_rating }} rating based on {{ b?.review_count }} reviews
                </span>
              </div>
            </div>
            
            <!-- Abstract Hero Visual -->
            <div class="hidden lg:block lg:col-span-5 xl:col-span-6 relative">
              <div class="relative w-full aspect-square bg-slate-50 rounded-3xl overflow-hidden border border-slate-100 shadow-2xl">
                <div class="absolute inset-0 bg-linear-to-br from-blue-50/50 to-white"></div>
                <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-3/4 space-y-4">
                  <!-- Abstract credit card/document layers -->
                  <div class="h-24 bg-white rounded-xl shadow-sm border border-slate-100 p-4 flex items-center space-x-4 animate-pulse">
                    <div class="size-10 bg-blue-100 rounded-full shrink-0"></div>
                    <div class="grow space-y-2">
                      <div class="h-2 w-2/3 bg-slate-100 rounded"></div>
                      <div class="h-2 w-1/2 bg-slate-50 rounded"></div>
                    </div>
                  </div>
                  <div class="h-24 bg-white rounded-xl shadow-md border border-slate-100 p-4 flex items-center space-x-4 translate-x-8">
                    <div class="size-10 bg-(--brand-soft) rounded-full shrink-0 flex items-center justify-center">
                      <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div class="grow space-y-2">
                      <div class="h-2 w-3/4 bg-slate-200 rounded"></div>
                      <div class="h-2 w-1/4 bg-slate-100 rounded"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12 md:py-16 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <div class="text-sm font-semibold text-slate-900">{{ businessCity || 'Phoenix' }}</div>
              <div class="text-xs text-slate-500">Location</div>
            </div>
            <div class="text-center">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <div class="text-sm font-semibold text-slate-900" v-if="mounted">
                {{ b?.open_hours?.[todayDay || 'Monday']?.[0] || 'Available' }}
              </div>
              <div class="text-sm font-semibold text-slate-900" v-else>Business Hours</div>
              <div class="text-xs text-slate-500">Today</div>
            </div>
            <div class="text-center">
              <UIcon name="i-lucide-accessibility" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <div class="text-sm font-semibold text-slate-900">Accessible</div>
              <div class="text-xs text-slate-500">Facility</div>
            </div>
            <div class="text-center">
              <UIcon name="i-lucide-file-text" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <div class="text-sm font-semibold text-slate-900">Licensed</div>
              <div class="text-xs text-slate-500">Service Agency</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-start">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-6">About Our Agency</h2>
              <div class="prose prose-slate prose-lg text-slate-600">
                <p v-if="clean(b?.description)">{{ clean(b?.description) }}</p>
                <p v-else>
                  {{ businessName }} is a specialized credit reporting and financial management agency based in {{ businessCity || 'Phoenix' }}. 
                  We focus on facilitating accurate credit data reporting and helping consumers resolve account inquiries. 
                  Our office at the Cotton Business Center is equipped with accessible facilities to serve all clients effectively.
                </p>
                <p class="mt-4">
                  We are committed to maintaining professional standards in credit information management, ensuring that all communications are handled with strict adherence to industry protocols.
                </p>
              </div>
              
              <!-- Attributes -->
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="group in b?.about" :key="group.id" class="space-y-3">
                  <h3 class="text-xs font-bold uppercase tracking-widest text-slate-400">{{ group.name }}</h3>
                  <div v-for="option in group.options" :key="option.name" v-show="option.enabled" class="flex items-center text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500 mr-2 shrink-0" />
                    {{ option.name }}
                  </div>
                </div>
              </div>
            </div>
            
            <div class="mt-16 lg:mt-0 relative group">
              <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
              <div class="relative bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
                <h3 class="text-xl font-bold text-slate-900 mb-8">Our Core Focus</h3>
                <ul class="space-y-6">
                  <li class="flex items-start">
                    <div class="size-10 bg-blue-100 rounded-lg flex items-center justify-center shrink-0 mr-4">
                      <UIcon name="i-lucide-activity" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Accurate Reporting</h4>
                      <p class="text-sm text-slate-500 mt-1">Ensuring that financial data is processed correctly and timely according to agency guidelines.</p>
                    </div>
                  </li>
                  <li class="flex items-start">
                    <div class="size-10 bg-blue-100 rounded-lg flex items-center justify-center shrink-0 mr-4">
                      <UIcon name="i-lucide-message-square" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Account Communication</h4>
                      <p class="text-sm text-slate-500 mt-1">Providing direct channels for resolution and inquiry management for all account types.</p>
                    </div>
                  </li>
                  <li class="flex items-start">
                    <div class="size-10 bg-blue-100 rounded-lg flex items-center justify-center shrink-0 mr-4">
                      <UIcon name="i-lucide-gavel" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Compliance First</h4>
                      <p class="text-sm text-slate-500 mt-1">Strict adherence to national and local credit management regulations and protocols.</p>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Business Services</h2>
            <p class="mt-4 text-lg text-slate-600">
              Reliable agency services focused on credit reporting accuracy and debt management.
            </p>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100">
              <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-database" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Credit Reporting</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                As a designated credit reporting agency, we manage and verify financial data entries across multiple institutional platforms.
              </p>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100">
              <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Account Resolution</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We work with individuals to resolve outstanding account balances through structured payment arrangements and formal documentation.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100">
              <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-clipboard-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Verification Services</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Providing verified letters and documentation regarding account status, ensuring full transparency in financial reporting.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Customer Feedback</h2>
              <p class="mt-4 text-lg text-slate-600">
                Selected customer experiences shared via verified public reviews.
              </p>
            </div>
            <div class="flex items-center bg-slate-50 p-4 rounded-xl border border-slate-100">
              <div class="mr-4">
                <div class="text-2xl font-bold text-slate-900">{{ b?.review_rating }}/5</div>
                <div class="text-xs text-slate-500">{{ b?.review_count }} reviews</div>
              </div>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" 
                       :class="i > Math.round(safeNum(b?.review_rating) || 0) ? 'text-slate-200 fill-none' : ''" />
              </div>
            </div>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="p-6 bg-white border border-slate-100 rounded-2xl shadow-xs flex flex-col">
              <div class="flex items-center mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="bg-slate-100" />
                <div class="ml-3 overflow-hidden">
                  <div class="text-sm font-bold text-slate-900 truncate">{{ review.Name || 'Anonymous' }}</div>
                  <div class="text-xs text-slate-500">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <div class="flex mb-3">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3" 
                       :class="i <= (review.Rating || 1) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
              </div>
              <p class="text-sm text-slate-600 italic leading-relaxed line-clamp-6">
                "{{ clean(review.text_original || review.Description) }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden transition-all duration-200" open>
              <summary class="flex justify-between items-center p-5 cursor-pointer list-none font-semibold text-slate-900">
                How can I reach Midland Credit Management in Phoenix?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform duration-200 group-open:rotate-180" />
              </summary>
              <div class="p-5 pt-0 text-slate-600 text-sm border-t border-slate-50">
                You can reach us at {{ b?.phone || '(602) 431-1756' }} during our business hours. Our office is located at {{ b?.address || '4405 E Cotton Center Blvd Ste 130, Phoenix, AZ 85040' }}.
              </div>
            </details>
            
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden">
              <summary class="flex justify-between items-center p-5 cursor-pointer list-none font-semibold text-slate-900">
                What are your opening hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform duration-200 group-open:rotate-180" />
              </summary>
              <div class="p-5 pt-0 text-slate-600 text-sm border-t border-slate-50">
                We are open Monday through Friday. Monday, Tuesday, and Wednesday we operate from 8 AM to 6 PM. Thursday and Friday we are open from 5 AM to 5 PM. We are closed on weekends.
              </div>
            </details>

            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden">
              <summary class="flex justify-between items-center p-5 cursor-pointer list-none font-semibold text-slate-900">
                Is your Phoenix office wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform duration-200 group-open:rotate-180" />
              </summary>
              <div class="p-5 pt-0 text-slate-600 text-sm border-t border-slate-50">
                Yes, our office at the Cotton Business Center features a wheelchair accessible entrance and a wheelchair accessible parking lot.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-20">
            
            <!-- Contact Info -->
            <div id="contact" class="scroll-mt-24">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-6">Contact Us</h2>
              <p class="text-slate-600 mb-10">
                Have questions regarding an account or reporting inquiry? Use the form or contact methods below.
              </p>
              
              <div class="space-y-8 mb-12">
                <div v-if="clean(b?.phone)" class="flex items-start">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center mr-4 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600">{{ b?.phone }}</p>
                  </div>
                </div>
                <div v-if="clean(b?.address)" class="flex items-start">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center mr-4 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600">{{ b?.address }}</p>
                  </div>
                </div>
                <div class="flex items-start">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center mr-4 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Business Hours</h4>
                    <div class="grid grid-cols-2 gap-x-8 gap-y-1 mt-1 text-sm text-slate-600">
                      <template v-for="(hours, day) in b?.open_hours" :key="day">
                        <span :class="{'font-bold text-(--brand-ink)': day === todayDay}">{{ day }}</span>
                        <span :class="{'font-bold text-(--brand-ink)': day === todayDay}">{{ hours[0] || 'Closed' }}</span>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="bg-white border border-slate-200 rounded-2xl p-8 shadow-sm">
                <form @submit.prevent="handleFormSubmit" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>
                  
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="form-name" class="block text-sm font-semibold text-slate-700 mb-1">Name *</label>
                      <input id="form-name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                             class="w-full px-4 py-2 bg-slate-50 border border-slate-200 rounded-lg focus:outline-blue-600 focus:bg-white"
                             :aria-invalid="!!formErrors.name" :aria-describedby="formErrors.name ? 'error-name' : undefined">
                    </div>
                    <div>
                      <label for="form-email" class="block text-sm font-semibold text-slate-700 mb-1">Email *</label>
                      <input id="form-email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                             class="w-full px-4 py-2 bg-slate-50 border border-slate-200 rounded-lg focus:outline-blue-600 focus:bg-white"
                             :aria-invalid="!!formErrors.email" :aria-describedby="formErrors.email ? 'error-email' : undefined">
                    </div>
                  </div>
                  <div>
                    <label for="form-message" class="block text-sm font-semibold text-slate-700 mb-1">Message *</label>
                    <textarea id="form-message" v-model="form.message" required rows="4" maxlength="2000"
                              class="w-full px-4 py-2 bg-slate-50 border border-slate-200 rounded-lg focus:outline-blue-600 focus:bg-white"
                              :aria-invalid="!!formErrors.message" :aria-describedby="formErrors.message ? 'error-message' : undefined"></textarea>
                  </div>
                  
                  <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-800 rounded-lg text-sm border border-emerald-100" aria-live="polite">
                    Your email app should have opened. If it did not, please contact us directly at {{ b?.emails?.[0] || b?.phone }}.
                  </div>
                  
                  <div class="flex flex-col gap-2">
                    <UButton type="submit" size="lg" block color="blue" :loading="formStatus === 'sending'" class="bg-(--brand)">
                      Prepare Message
                    </UButton>
                    <p class="text-[11px] text-slate-400 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
            
            <!-- Map fallthrough -->
            <div class="h-full min-h-[400px] flex flex-col">
              <h3 class="text-xl font-bold text-slate-900 mb-6">Our Location</h3>
              <div class="grow bg-slate-100 rounded-3xl overflow-hidden border border-slate-200 relative group">
                <iframe 
                  v-if="safeNum(b?.latitude)"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_COORDS&q=${b?.latitude},${b?.longitude || b?.longtitude}`.replace('REPLACE_ME_OR_USE_COORDS', '')" 
                  class="absolute inset-0 w-full h-full border-0"
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  aria-label="Map showing business location"
                ></iframe>
                <!-- Fallback Iframe (Search-based if key not present) -->
                <iframe 
                  v-else-if="clean(b?.address)"
                  :src="`https://www.google.com/maps?q=${encodeURIComponent(clean(b?.address))}&output=embed`" 
                  class="absolute inset-0 w-full h-full border-0"
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                
                <div class="absolute bottom-4 right-4">
                  <UButton :to="b?.link" target="_blank" icon="i-lucide-external-link" size="sm" color="white" class="shadow-md">
                    Open in Maps
                  </UButton>
                </div>
              </div>
              <div class="mt-6 p-6 bg-(--brand-soft) rounded-2xl border border-blue-100">
                <div class="flex items-center">
                  <UIcon name="i-lucide-info" class="size-5 text-(--brand-ink) mr-3 shrink-0" />
                  <p class="text-sm text-slate-700">
                    Located in the <strong>Cotton Business Center</strong>. Ample wheelchair-accessible parking is available directly in front of Suite 130.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12">
          <div class="md:col-span-5">
            <div class="text-white text-xl font-bold mb-6">{{ businessName }}</div>
            <p class="text-sm leading-relaxed max-w-sm mb-8">
              A specialized credit reporting agency in Phoenix, AZ, facilitating financial data integrity and account resolution services for consumers.
            </p>
            <div class="flex space-x-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors" aria-label="Google Maps">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="hover:text-white transition-colors" aria-label="Call Business">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>
          
          <div class="md:col-span-2">
            <h4 class="text-white font-bold mb-6">Navigation</h4>
            <ul class="space-y-3 text-sm">
              <li v-for="item in navigation" :key="item.name">
                <a :href="item.href" class="hover:text-white transition-colors">{{ item.name }}</a>
              </li>
            </ul>
          </div>
          
          <div class="md:col-span-5">
            <h4 class="text-white font-bold mb-6">Our Location</h4>
            <div class="space-y-4 text-sm">
              <p class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="size-4 mr-2 mt-0.5 shrink-0" />
                {{ b?.address }}
              </p>
              <p class="flex items-center">
                <UIcon name="i-lucide-phone" class="size-4 mr-2 shrink-0" />
                {{ b?.phone }}
              </p>
              <div class="pt-4 border-t border-slate-800">
                <p class="text-xs text-slate-500 uppercase tracking-widest font-bold">Today's Schedule</p>
                <p class="mt-1 text-slate-300" v-if="mounted">
                  {{ b?.open_hours?.[todayDay || 'Monday']?.[0] || 'Closed' }}
                </p>
              </div>
            </div>
          </div>
        </div>
        
        <div class="mt-16 pt-8 border-t border-slate-800 text-xs text-center">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p class="mt-2 text-slate-600">This site is for information and enquiry purposes only.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 pt-3 pb-[env(safe-area-inset-bottom,12px)] shadow-2xl flex gap-3">
      <UButton v-if="clean(b?.phone)" :to="`tel:${clean(b?.phone).replace(/\D/g, '')}`" 
               icon="i-lucide-phone" size="lg" color="blue" class="grow bg-(--brand)">
        Call
      </UButton>
      <UButton v-if="b?.link" :to="b.link" target="_blank" 
               icon="i-lucide-map-pin" size="lg" color="gray" variant="solid" class="grow">
        Directions
      </UButton>
      <UButton to="#contact" icon="i-lucide-mail" size="lg" color="gray" variant="solid" class="grow">
        Enquire
      </UButton>
    </div>

  </div>
</template>

<style>
/* Custom Brand Colors for TailWind V4 variables */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

/* Ensure tap targets are accessible */
a, button, input, textarea {
  min-height: 44px;
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
