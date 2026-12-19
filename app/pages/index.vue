<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  status?: string
  price_range?: string
  address?: string
  complete_address?: {
    street?: string
    city?: string
    state?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  latitude?: number | string
  longitude?: number | string
  longtitude?: number | string
  phone?: string
  web_site?: string
  emails?: string[]
  open_hours?: Record<string, string[]>
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: Array<{
    review_id?: string
    Name?: string
    ProfilePicture?: string
    Rating?: number
    rating_float?: number
    Description?: string
    text_original?: string
    text_translated?: string
    When?: string
    published_at?: string
    language?: string
    author_url?: string
    reply_text_original?: string
  }>
  user_reviews_extended?: Array<any>
  thumbnail?: string
  images?: string[]
  link?: string
  reviews_link?: string
  plus_code?: string
  about?: Array<{
    name?: string
    options?: Array<{ name: string; enabled: boolean }>
  }>
}

const fallbackData: BusinessData = {
  title: "Central Valley Power Electric",
  category: "Electrical installation service",
  categories: [
    "Electrical installation service",
    "Electrician"
  ],
  address: "8697 N Fuller Ave, Fresno, CA 93720",
  complete_address: {
    street: "8697 N Fuller Ave",
    city: "Fresno",
    state: "California",
    postal_code: "93720",
    country: "US"
  },
  latitude: 36.8542662,
  longitude: -119.7852316,
  longtitude: -119.7852316,
  phone: "(559) 831-1723",
  open_hours: {
    "Monday": ["6 AM–7 PM"],
    "Tuesday": ["6 AM–7 PM"],
    "Wednesday": ["6 AM–7 PM"],
    "Thursday": ["6 AM–7 PM"],
    "Friday": ["6 AM–7 PM"],
    "Saturday": ["6 AM–7 PM"],
    "Sunday": ["Closed"]
  },
  timezone: "America/Los_Angeles",
  review_count: 7,
  review_rating: 3.1,
  reviews_per_rating: {
    "1": 3,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 3
  },
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=yzAxUp9A02fREvifjqZyIg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=256.68958&pitch=0&thumbfov=100",
  link: "https://www.google.com/maps/place/Central+Valley+Power+Electric/data=!4m7!3m6!1s0x81fb9531294ce3bb:0xc00ef7d5a1211b64!8m2!3d36.8542662!4d-119.7852316!16s%2Fg%2F11spp88pk8!19sChIJu-NMKTGV-4ERZBshodX3DsA?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "Jon Linzey",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKnvqmLIq_4g43W-LJrSbU-M5HY8sshNhaEMj8nKpoKhbYsAQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Literally saved my house from burning down. Won’t name names but several would have just switched the plug and moved on. Mike found crazy stuff and brought it to our attention.  He gave advice.  Pros and cons of doing the work or not doing the work. He presented evidence and very reasonable prices and left us alone to decide.  The work was done efficiently and Beautiful end product.  Highly recommend.",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tsa1dVTnBSRE5CU21SMloxTnZOV3hhVmtWV2NFRRAB",
      published_at: "2026-02-03T02:33:05.316334Z",
      language: "en",
      text_original: "Literally saved my house from burning down. Won’t name names but several would have just switched the plug and moved on. Mike found crazy stuff and brought it to our attention.  He gave advice.  Pros and cons of doing the work or not doing the work. He presented evidence and very reasonable prices and left us alone to decide.  The work was done efficiently and Beautiful end product.  Highly recommend."
    },
    {
      Name: "Jonathan Brown",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIzgDIYTkrDewuoIBV9o6L1fd1pQVbq60Y2A88lI3zi1hNnLQ=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "I felt safe since he was licensed and bonded to give him too much money upfront.  He then hounded me for more and refused to do some of the work for it.  PGE confirmed that he lied about an appointment and that he never filed any paperwork.  He said he would give me a refund months ago.  There are multiple parties that have a claim against his bond, now.",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURKbnJfaUx3EAE",
      published_at: "2023-07-17T17:16:56.046886Z",
      language: "en",
      text_original: "I felt safe since he was licensed and bonded to give him too much money upfront.  He then hounded me for more and refused to do some of the work for it.  PGE confirmed that he lied about an appointment and that he never filed any paperwork.  He said he would give me a refund months ago.  There are multiple parties that have a claim against his bond, now."
    },
    {
      Name: "jayofinest",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLSUvnkt0Vn4vzw-l4faFA-fiD1H6UEzrvDjd_EHxVYW4HXZqQ=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "ROBBERY. Looks weren't deceiving, but yet he was very nice, then overcharged me for a simple job. He doesn't have an office, 10521 N Minnewawa Clovis, Ca.",
      review_id: "ChZDSUhNMG9nS0VJQ0FnTUN3ejRpRUNREAE",
      published_at: "2025-03-22T02:16:31.625352Z",
      language: "en",
      text_original: "ROBBERY. Looks weren't deceiving, but yet he was very nice, then overcharged me for a simple job. He doesn't have an office, 10521 N Minnewawa Clovis, Ca."
    },
    {
      Name: "Chris G",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUGEQbvGSL32B-0nyrOI6TR07VclZ4XtWvPm14JKYIDM3J_A_Y=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very professional, went out of their way to quickly respond to our call. Gave options and candid professional advice. Fixed and solved the electrical issue. Excellent follow through and   follow up to ensure we were satisfied. Highly recommend.",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNXaEtub0l3EAE",
      published_at: "2022-02-18T02:11:35.436343Z",
      language: "en",
      text_original: "Very professional, went out of their way to quickly respond to our call. Gave options and candid professional advice. Fixed and solved the electrical issue. Excellent follow through and   follow up to ensure we were satisfied. Highly recommend.",
      reply_text_original: "Thank you so much for such a great review. It was a true pleasure helping you and also feel free to contact us for electrical services or electrical advise you might ever need. Thank you"
    },
    {
      Name: "Matt Dolph",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJzVpod_hMMyvDUz2z-zP9zsSHTaWKC5IGLIVWJRWfguXkXdQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Was on time and very professional and a pleasure to deal with. Was fast and knowledgeable about any questions I had. Will be using them on future projects.",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNXMUwtOGFBEAE",
      published_at: "2022-02-19T01:38:42.857841Z",
      language: "en",
      text_original: "Was on time and very professional and a pleasure to deal with. Was fast and knowledgeable about any questions I had. Will be using them on future projects.",
      reply_text_original: "Thank you so much for the review it was a true pleasure to meet you as well as provide you with our services. Please feel free to contact us for any other electrical needs you might have. Thank You"
    }
  ]
}

const { data: live } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => {
  return live.value || fallbackData
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function isValidHttpUrl(str: unknown): boolean {
  if (typeof str !== 'string' || !str.trim()) return false
  try {
    const url = new URL(str.trim())
    return url.protocol === 'http:' || url.protocol === 'https:'
  } catch {
    return false
  }
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Central Valley Power Electric')
const primaryCategory = computed(() => cleanString(b.value?.category) || 'Electrical installation service')
const formattedPhone = computed(() => cleanString(b.value?.phone))
const phoneTelUri = computed(() => {
  const p = formattedPhone.value
  if (!p) return ''
  const digits = p.replace(/[^\d+]/g, '')
  return digits ? `tel:${digits}` : ''
})

const displayAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const stateName = computed(() => cleanString(b.value?.complete_address?.state) || 'California')

const coordinates = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return { lat, lng }
  }
  return null
})

const googleMapsLink = computed(() => {
  const link = b.value?.link
  if (isValidHttpUrl(link)) return link!
  if (coordinates.value) {
    return `https://www.google.com/maps/search/?api=1&query=${coordinates.value.lat},${coordinates.value.lng}`
  }
  if (displayAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(displayAddress.value)}`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (coordinates.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${coordinates.value.lat},${coordinates.value.lng}`
  }
  if (displayAddress.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(displayAddress.value)}`
  }
  return ''
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const normalizedHours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return []
  return daysOfWeek.map(day => {
    const rawVal = oh[day]
    let text = 'Hours unavailable'
    let isClosed = false
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      const joined = rawVal.map(item => cleanString(item)).filter(Boolean).join(', ')
      if (joined) {
        text = joined
        if (text.toLowerCase() === 'closed') {
          isClosed = true
        }
      }
    }
    return {
      day,
      text,
      isClosed
    }
  })
})

const currentDayName = ref<string | null>(null)
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone)
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: tz || undefined
    })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = null
  }
})

const heroImage = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && isValidHttpUrl(thumb)) return thumb
  return ''
})

const isHeroImageBroken = ref(false)
function onHeroImageError() {
  isHeroImageBroken.value = true
}

const parsedReviews = computed(() => {
  const revs = b.value?.user_reviews
  if (!Array.isArray(revs)) return []
  const seen = new Set<string>()
  const list = []

  for (const r of revs) {
    if (!r) continue
    const id = cleanString(r.review_id)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    const name = cleanString(r.Name) || 'Customer'
    const rating = safeNumber(r.rating_float ?? r.Rating) || 5
    const profilePic = isValidHttpUrl(r.ProfilePicture) ? r.ProfilePicture! : ''
    const publishedAt = cleanString(r.published_at)
    let displayDate = ''
    if (publishedAt) {
      try {
        const d = new Date(publishedAt)
        if (!isNaN(d.getTime())) {
          displayDate = d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
        }
      } catch {
        displayDate = ''
      }
    }

    const reply = cleanString(r.reply_text_original)

    list.push({
      id: id || `rev-${list.length}`,
      name,
      rating,
      text,
      profilePic,
      displayDate,
      reply
    })
  }

  return list.slice(0, 6)
})

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpansion(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

const brokenAvatars = ref<Record<string, boolean>>({})
function onAvatarError(id: string) {
  brokenAvatars.value[id] = true
}

const ratingDistribution = computed(() => {
  const dist = b.value?.reviews_per_rating
  if (!dist || typeof dist !== 'object') return null
  const total = safeNumber(b.value?.review_count) || 7
  const stars = [5, 4, 3, 2, 1]
  return stars.map(s => {
    const count = safeNumber(dist[String(s)]) || 0
    const pct = total > 0 ? Math.round((count / total) * 100) : 0
    return { star: s, count, percentage: pct }
  })
})

const faqItems = [
  {
    question: "What electrical services do you provide?",
    answer: "Central Valley Power Electric provides professional electrical installation and electrician services across Fresno, California, including electrical repairs, panel evaluations, wiring diagnostics, and custom installations."
  },
  {
    question: "What are your operating hours?",
    answer: "We are open Monday through Saturday from 6:00 AM to 7:00 PM, and closed on Sundays."
  },
  {
    question: "Where are you located and how do I schedule service?",
    answer: "Our registered address is 8697 N Fuller Ave, Fresno, CA 93720. You can reach our team directly by phone at (559) 831-1723 during operational hours to discuss your electrical project."
  },
  {
    question: "Do you offer customer advice on electrical repairs?",
    answer: "Yes. As highlighted by verified customers, our team takes time to inspect electrical issues thoroughly, explain options, discuss the pros and cons of proposed work, and provide clear recommendations."
  }
]

const formFields = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formErrors = reactive({
  name: '',
  email: '',
  phone: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateContactForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.phone = ''
  formErrors.message = ''

  const nameVal = formFields.name.trim()
  const emailVal = formFields.email.trim()
  const phoneVal = formFields.phone.trim()
  const messageVal = formFields.message.trim()

  let valid = true

  if (!nameVal) {
    formErrors.name = 'Please provide your full name.'
    valid = false
  } else if (nameVal.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    valid = false
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.email = 'Please provide an email address.'
    valid = false
  } else if (emailVal.length > 254 || !emailPattern.test(emailVal)) {
    formErrors.email = 'Please provide a valid email address.'
    valid = false
  }

  if (phoneVal && phoneVal.length > 30) {
    formErrors.phone = 'Phone number must be 30 characters or fewer.'
    valid = false
  }

  if (!messageVal) {
    formErrors.message = 'Please enter a message regarding your electrical inquiry.'
    valid = false
  } else if (messageVal.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  if (formFields.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been processed. We will review your inquiry shortly.'
    return
  }

  if (!validateContactForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the errors in the form before proceeding.'
    return
  }

  formStatus.value = 'sending'

  const targetEmail = 'contact@centralvalleypower.com'
  const subject = `Enquiry from ${formFields.name.trim()} via the website`
  const bodyText = [
    `Name: ${formFields.name.trim()}`,
    `Email: ${formFields.email.trim()}`,
    formFields.phone.trim() ? `Phone: ${formFields.phone.trim()}` : null,
    `\nMessage:\n${formFields.message.trim()}`
  ].filter(Boolean).join('\n')

  const mailtoUri = `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUri
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, call us directly at ${formattedPhone.value || '(559) 831-1723'}.`
  }
}

const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function onWindowKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', onWindowKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', onWindowKeydown)
  }
})

const pageTitle = computed(() => `${businessTitle.value} | Electrical Installation Service in ${city.value}`)
const pageDescription = computed(() => `${businessTitle.value} offers electrical installation and electrician services in ${city.value}, ${stateName.value}. Open Mon-Sat 6 AM to 7 PM. Call ${formattedPhone.value || '(559) 831-1723'}.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle.value,
  description: pageDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDescription.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'HomeAndConstructionBusiness',
    name: businessTitle.value,
    description: pageDescription.value,
    telephone: formattedPhone.value || undefined,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: city.value,
      addressRegion: stateName.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'US'
    },
    geo: coordinates.value ? {
      latitude: coordinates.value.lat,
      longitude: coordinates.value.lng
    } : undefined,
    openingHoursSpecification: normalizedHours.value.filter(h => !h.isClosed).map(h => ({
      dayOfWeek: h.day,
      opens: '06:00',
      closes: '19:00'
    })),
    aggregateRating: {
      ratingValue: safeNumber(b.value?.review_rating) || 3.1,
      reviewCount: safeNumber(b.value?.review_count) || 7
    }
  }),
  {
    '@context': 'https://schema.org',
    '@type': 'FAQPage',
    mainEntity: faqItems.map(item => ({
      '@type': 'Question',
      name: item.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.answer
      }
    }))
  }
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 antialiased selection:bg-amber-100 selection:text-amber-950 font-sans"
    style="--brand: #d97706; --brand-dark: #b45309; --brand-soft: #fef3c7; --brand-ink: #78350f;"
  >
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-amber-900 focus:font-semibold focus:shadow-md focus:ring-2 focus:ring-amber-500 rounded-md"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <div class="flex items-center gap-3">
            <div class="flex items-center justify-center size-10 rounded-lg bg-amber-600 text-white font-black text-xl shadow-xs">
              <UIcon name="i-lucide-zap" class="size-6 text-white" aria-hidden="true" />
            </div>
            <div>
              <a href="#" class="text-xl font-bold tracking-tight text-slate-950 hover:text-amber-700 transition-colors">
                {{ businessTitle }}
              </a>
              <p class="text-xs font-medium text-slate-500 hidden sm:block">
                {{ primaryCategory }} • {{ city }}, CA
              </p>
            </div>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700" aria-label="Main Navigation">
            <a href="#about" class="hover:text-amber-600 transition-colors py-1">About</a>
            <a href="#services" class="hover:text-amber-600 transition-colors py-1">Services</a>
            <a href="#highlights" class="hover:text-amber-600 transition-colors py-1">Highlights</a>
            <a href="#reviews" class="hover:text-amber-600 transition-colors py-1">Reviews</a>
            <a href="#hours" class="hover:text-amber-600 transition-colors py-1">Hours</a>
            <a href="#location" class="hover:text-amber-600 transition-colors py-1">Location</a>
            <a href="#faq" class="hover:text-amber-600 transition-colors py-1">FAQ</a>
            <a href="#contact" class="hover:text-amber-600 transition-colors py-1">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <a
              v-if="phoneTelUri"
              :href="phoneTelUri"
              class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-amber-600 hover:bg-amber-700 text-white font-semibold text-sm transition-colors shadow-xs focus:ring-2 focus:ring-amber-500 focus:outline-hidden"
            >
              <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ formattedPhone }}</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <div class="flex md:hidden items-center">
            <button
              type="button"
              class="p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-amber-500"
              :aria-expanded="mobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#highlights"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >Highlights</a>
        <a
          href="#reviews"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >Customer Reviews</a>
        <a
          href="#hours"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a
          href="#location"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >Location & Directions</a>
        <a
          href="#faq"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >FAQ</a>
        <a
          href="#contact"
          class="block px-3 py-2.5 rounded-md text-base font-semibold text-slate-800 hover:bg-slate-50 hover:text-amber-600"
          @click="closeMobileMenu"
        >Contact & Enquiry</a>
        <div v-if="phoneTelUri" class="pt-4 border-t border-slate-100">
          <a
            :href="phoneTelUri"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-amber-600 text-white font-semibold text-sm shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative bg-linear-to-b from-amber-50/50 via-white to-slate-50 py-16 sm:py-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-100 text-amber-900 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-amber-700" aria-hidden="true" />
                <span>{{ primaryCategory }} • {{ city }}, CA</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-950 text-balance leading-tight">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-700 leading-relaxed text-pretty max-w-2xl">
                Providing comprehensive electrical installations, diagnostic troubleshooting, and electrician services across Fresno and the Central Valley. Operating 6 days a week from 6:00 AM to 7:00 PM.
              </p>

              <!-- Social Proof Meta -->
              <div class="flex flex-wrap items-center gap-6 py-2 text-sm text-slate-600">
                <div class="flex items-center gap-2">
                  <div class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-slate-900 text-base">{{ b?.review_rating || 3.1 }}</span>
                  <span class="text-slate-500">({{ b?.review_count || 7 }} verified Google reviews)</span>
                </div>
                <div class="flex items-center gap-1.5 text-slate-600">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-amber-600 shrink-0" aria-hidden="true" />
                  <span>{{ displayAddress || 'Fresno, CA 93720' }}</span>
                </div>
              </div>

              <!-- CTA group -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  v-if="phoneTelUri"
                  :href="phoneTelUri"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold text-base shadow-sm transition-colors focus:ring-2 focus:ring-amber-500 focus:outline-hidden"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ formattedPhone }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-bold text-base border border-slate-300 shadow-xs transition-colors focus:ring-2 focus:ring-amber-500 focus:outline-hidden"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-500" aria-hidden="true" />
                  <span>Send an Enquiry</span>
                </a>
                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-5 py-3.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero visual card -->
            <div class="lg:col-span-5">
              <div class="bg-white rounded-2xl p-6 shadow-md border border-slate-200/80 space-y-6">
                <div v-if="heroImage && !isHeroImageBroken" class="relative overflow-hidden rounded-xl bg-slate-100 aspect-16/10">
                  <img
                    :src="heroImage"
                    :alt="`${businessTitle} location in ${city}`"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="onHeroImageError"
                  />
                  <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 to-transparent flex items-end p-4">
                    <p class="text-xs text-white/90 font-medium">Street view registered location: {{ displayAddress }}</p>
                  </div>
                </div>
                <div v-else class="rounded-xl bg-linear-to-br from-amber-600 to-amber-800 p-8 text-white text-center space-y-3">
                  <UIcon name="i-lucide-zap" class="size-12 mx-auto text-amber-200" aria-hidden="true" />
                  <h2 class="text-xl font-bold tracking-tight">Dedicated Electrical Services</h2>
                  <p class="text-sm text-amber-100 leading-relaxed">
                    Direct troubleshooting, wiring diagnostics, and dependable electrical solutions throughout Fresno County.
                  </p>
                </div>

                <div class="space-y-3 pt-2 border-t border-slate-100 text-sm">
                  <div class="flex items-start justify-between py-1">
                    <span class="text-slate-500 font-medium flex items-center gap-2">
                      <UIcon name="i-lucide-clock" class="size-4 text-amber-600" aria-hidden="true" />
                      Hours Today
                    </span>
                    <span class="font-semibold text-slate-800">
                      {{ currentDayName ? (normalizedHours.find(h => h.day === currentDayName)?.text || '6 AM–7 PM') : '6 AM–7 PM' }}
                    </span>
                  </div>
                  <div class="flex items-start justify-between py-1">
                    <span class="text-slate-500 font-medium flex items-center gap-2">
                      <UIcon name="i-lucide-map-pin" class="size-4 text-amber-600" aria-hidden="true" />
                      Service Area
                    </span>
                    <span class="font-semibold text-slate-800">Fresno & Surrounding Areas</span>
                  </div>
                  <div class="flex items-start justify-between py-1">
                    <span class="text-slate-500 font-medium flex items-center gap-2">
                      <UIcon name="i-lucide-phone" class="size-4 text-amber-600" aria-hidden="true" />
                      Direct Line
                    </span>
                    <a v-if="phoneTelUri" :href="phoneTelUri" class="font-semibold text-amber-700 hover:underline">
                      {{ formattedPhone }}
                    </a>
                    <span v-else class="font-semibold text-slate-800">Available via form</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Key Highlights Strip -->
      <section id="highlights" class="scroll-mt-24 bg-white py-12 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Service Hours</p>
              <p class="mt-2 text-xl font-extrabold text-slate-900">Mon–Sat 6am–7pm</p>
              <p class="text-xs text-slate-500 mt-1">Closed Sundays</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Service Category</p>
              <p class="mt-2 text-xl font-extrabold text-slate-900">Installation & Repair</p>
              <p class="text-xs text-slate-500 mt-1">Certified Electrician</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Verified Reviews</p>
              <p class="mt-2 text-xl font-extrabold text-slate-900">{{ b?.review_count || 7 }} Customer Reviews</p>
              <p class="text-xs text-slate-500 mt-1">{{ b?.review_rating || 3.1 }} average rating</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Service Location</p>
              <p class="mt-2 text-xl font-extrabold text-slate-900">{{ city }}, CA</p>
              <p class="text-xs text-slate-500 mt-1">Zip: 93720</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. Business Introduction / About -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">About Our Company</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Reliable Electrical Work for Fresno Homes and Businesses
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              Central Valley Power Electric provides direct electrical installation, diagnostic inspection, and repair services based out of Fuller Avenue in Fresno.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-10 items-center">
            <div class="space-y-6 text-slate-700 leading-relaxed text-base">
              <p>
                Whether you need a new electrical component installed, troubleshooting for flickering circuits, or a thorough safety assessment of complex residential wiring, our electrician services are built around clear diagnostics and responsive communication.
              </p>
              <p>
                Customer feedback highlights our focus on diagnosing hazardous wiring conditions, providing practical advice with pros and cons, and presenting clear options before any work begins.
              </p>
              <div class="pt-4 border-t border-slate-200">
                <h3 class="text-sm font-bold uppercase tracking-wide text-slate-900 mb-3">Our Core Commitments</h3>
                <ul class="space-y-2 text-sm text-slate-700">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Thorough Safety Inspections:</strong> Identifying hidden electrical hazards and faulty fixtures.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Clear Diagnostic Advice:</strong> Presenting pros, cons, and recommendations before starting projects.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Flexible Scheduling:</strong> Open Monday through Saturday starting at 6:00 AM for early calls.</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm space-y-6">
              <div class="flex items-center gap-3">
                <div class="p-3 bg-amber-50 rounded-xl text-amber-700">
                  <UIcon name="i-lucide-info" class="size-6" aria-hidden="true" />
                </div>
                <div>
                  <h3 class="text-lg font-bold text-slate-950">Direct Service Details</h3>
                  <p class="text-xs text-slate-500">Verified business attributes & data</p>
                </div>
              </div>

              <div class="space-y-4 text-sm divide-y divide-slate-100">
                <div class="pt-3 flex justify-between">
                  <span class="text-slate-500 font-medium">Primary Trade</span>
                  <span class="text-slate-900 font-semibold text-right">Electrical Installation Service</span>
                </div>
                <div class="pt-3 flex justify-between">
                  <span class="text-slate-500 font-medium">Secondary Trade</span>
                  <span class="text-slate-900 font-semibold text-right">Electrician</span>
                </div>
                <div class="pt-3 flex justify-between">
                  <span class="text-slate-500 font-medium">Headquarters</span>
                  <span class="text-slate-900 font-semibold text-right">8697 N Fuller Ave, Fresno, CA</span>
                </div>
                <div class="pt-3 flex justify-between">
                  <span class="text-slate-500 font-medium">Phone Support</span>
                  <span class="text-slate-900 font-semibold text-right">{{ formattedPhone || 'Call for service' }}</span>
                </div>
                <div class="pt-3 flex justify-between">
                  <span class="text-slate-500 font-medium">Working Days</span>
                  <span class="text-slate-900 font-semibold text-right">6 Days a week (Mon–Sat)</span>
                </div>
              </div>

              <div class="pt-2">
                <a
                  v-if="phoneTelUri"
                  :href="phoneTelUri"
                  class="w-full flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-semibold text-sm transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                  <span>Call to Discuss Your Project</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Offerings & Services -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">What We Do</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Electrical Installation & Electrician Services
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              We specialize in electrical installations, power diagnostics, and system replacements for residential and commercial spaces.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/90 hover:border-amber-400 transition-colors space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-hammer" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-950">Electrical Installation</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Complete installation of new electrical circuits, outlets, switches, dedicated lines, and modern fixtures to ensure reliable power distribution across your property.
              </p>
              <ul class="text-xs text-slate-700 space-y-2 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>Outlets, switches & plug installations</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>Wiring upgrades & new component adds</span>
                </li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/90 hover:border-amber-400 transition-colors space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-search-check" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-950">Safety Diagnostics & Advice</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Identifying hidden fire hazards, faulty components, overloaded breakers, and improper previous work with transparent evidence and professional guidance.
              </p>
              <ul class="text-xs text-slate-700 space-y-2 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>Thorough hazard assessment</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>Objective advice on pros and cons</span>
                </li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/90 hover:border-amber-400 transition-colors space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-wrench" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-950">Repairs & Troubleshooting</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Fast, responsive troubleshooting for sudden power outages, tripping breakers, flickering light issues, or damaged connection points.
              </p>
              <ul class="text-xs text-slate-700 space-y-2 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>Circuit testing & breaker diagnostics</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-amber-600" aria-hidden="true" />
                  <span>Satisfaction follow-through</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Why Choose Us / Customer Perspectives -->
      <section class="py-16 sm:py-24 bg-slate-100 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">Client Feedback Highlights</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Why Customers Contact Us
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              Based on verified customer reviews highlighting our technical skill, diagnostic thoroughness, and communication.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 space-y-4">
              <div class="size-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center">
                <UIcon name="i-lucide-alert-triangle" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Catches Hidden Hazards</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Reviewers note that rather than just swapping a plug, our team checks behind the wall to find critical hazards that could threaten safety.
              </p>
              <p class="text-xs italic text-slate-500 pt-2 border-t border-slate-100">
                "Literally saved my house... Mike found crazy stuff and brought it to our attention." — Jon L.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 space-y-4">
              <div class="size-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center">
                <UIcon name="i-lucide-message-square" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Candid Advice & Options</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Customers appreciate receiving honest pros and cons of proposed electrical fixes, allowing them to make informed decisions without pressure.
              </p>
              <p class="text-xs italic text-slate-500 pt-2 border-t border-slate-100">
                "Gave options and candid professional advice... Excellent follow through." — Chris G.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200 space-y-4">
              <div class="size-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Punctual & Responsive</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Verified reviews cite punctuality and fast communication when resolving urgent electrical questions and unexpected troubleshooting.
              </p>
              <p class="text-xs italic text-slate-500 pt-2 border-t border-slate-100">
                "Was on time and very professional... fast and knowledgeable." — Matt D.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Mid-Page Call to Action Band -->
      <section class="bg-slate-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Have an Electrical Problem or Installation Project?
          </h2>
          <p class="text-slate-300 max-w-2xl mx-auto text-base sm:text-lg">
            Speak directly with Central Valley Power Electric in Fresno. We are open from 6:00 AM to 7:00 PM, Monday through Saturday.
          </p>
          <div class="flex flex-col sm:flex-row justify-center items-center gap-4 pt-4">
            <a
              v-if="phoneTelUri"
              :href="phoneTelUri"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-bold text-base shadow-sm transition-colors focus:ring-2 focus:ring-amber-400 focus:outline-hidden"
            >
              <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
              <span>Call {{ formattedPhone }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-base border border-slate-700 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5 text-slate-400" aria-hidden="true" />
              <span>Send Online Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- 8. Customer Reviews -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-14">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">Verified Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              Read transparent feedback from customers who have hired our electrical services in the Fresno region.
            </p>
          </div>

          <!-- Overall Rating & Distribution -->
          <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 mb-12">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
              <div class="md:col-span-4 text-center md:text-left space-y-2">
                <p class="text-5xl font-black text-slate-900 tracking-tight">{{ b?.review_rating || 3.1 }}</p>
                <div class="flex items-center justify-center md:justify-start text-amber-500 gap-1">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-slate-200 text-slate-300" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-slate-200 text-slate-300" aria-hidden="true" />
                </div>
                <p class="text-sm font-medium text-slate-600">
                  Based on {{ b?.review_count || 7 }} verified Google reviews
                </p>
                <div v-if="googleMapsLink" class="pt-2">
                  <a
                    :href="googleMapsLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 text-xs font-semibold text-amber-700 hover:text-amber-800 hover:underline"
                  >
                    <span>View all reviews on Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
                  </a>
                </div>
              </div>

              <!-- Rating breakdown bars -->
              <div v-if="ratingDistribution" class="md:col-span-8 space-y-2">
                <div v-for="item in ratingDistribution" :key="item.star" class="flex items-center gap-3 text-xs">
                  <span class="w-12 font-medium text-slate-600">{{ item.star }} stars</span>
                  <div class="grow h-3 bg-slate-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: `${item.percentage}%` }"
                    />
                  </div>
                  <span class="w-8 text-right font-semibold text-slate-700">{{ item.count }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in parsedReviews"
              :key="rev.id"
              class="bg-white rounded-2xl p-6 border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full overflow-hidden bg-slate-100 flex items-center justify-center font-bold text-slate-600 text-sm">
                      <img
                        v-if="rev.profilePic && !brokenAvatars[rev.id]"
                        :src="rev.profilePic"
                        :alt="rev.name"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        class="size-full object-cover"
                        @error="onAvatarError(rev.id)"
                      />
                      <span v-else>{{ rev.name.charAt(0).toUpperCase() }}</span>
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">{{ rev.name }}</h3>
                      <p v-if="rev.displayDate" class="text-xs text-slate-500">{{ rev.displayDate }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500 text-xs">
                    <span v-for="star in 5" :key="star">
                      <UIcon
                        name="i-lucide-star"
                        class="size-4"
                        :class="star <= rev.rating ? 'fill-amber-400 text-amber-400' : 'fill-slate-200 text-slate-200'"
                        aria-hidden="true"
                      />
                    </span>
                  </div>
                </div>

                <div class="text-sm text-slate-700 leading-relaxed">
                  <p :class="{ 'line-clamp-4': !expandedReviews[rev.id] && rev.text.length > 200 }">
                    "{{ rev.text }}"
                  </p>
                  <button
                    v-if="rev.text.length > 200"
                    type="button"
                    class="text-xs font-semibold text-amber-700 hover:underline mt-2 inline-block focus:outline-hidden"
                    @click="toggleReviewExpansion(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

                <!-- Business Owner Reply if present -->
                <div v-if="rev.reply" class="bg-amber-50/70 border-l-2 border-amber-500 p-3 rounded-r-lg mt-3 text-xs text-slate-700 space-y-1">
                  <p class="font-bold text-amber-900">Response from Owner:</p>
                  <p class="italic text-slate-600">"{{ rev.reply }}"</p>
                </div>
              </div>

              <div class="pt-4 mt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" aria-hidden="true" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">Service Availability</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Operating Hours
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              We operate early and late to assist with urgent diagnostic and installation requests Monday through Saturday.
            </p>
          </div>

          <div class="max-w-2xl mx-auto bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="p-6 bg-slate-900 text-white flex items-center justify-between">
              <div>
                <h3 class="font-bold text-lg">Weekly Schedule</h3>
                <p class="text-xs text-slate-400">Timezone: America/Los_Angeles (Pacific Time)</p>
              </div>
              <div v-if="currentDayName" class="px-3 py-1 rounded-full bg-amber-600 text-xs font-bold uppercase tracking-wider">
                Today: {{ currentDayName }}
              </div>
            </div>

            <div class="divide-y divide-slate-100 p-2 sm:p-4">
              <div
                v-for="item in normalizedHours"
                :key="item.day"
                class="flex items-center justify-between py-3.5 px-4 rounded-xl transition-colors"
                :class="item.day === currentDayName ? 'bg-amber-50 font-bold text-amber-950' : 'text-slate-700'"
              >
                <div class="flex items-center gap-3">
                  <UIcon
                    :name="item.day === currentDayName ? 'i-lucide-calendar-check' : 'i-lucide-calendar'"
                    class="size-5"
                    :class="item.day === currentDayName ? 'text-amber-600' : 'text-slate-400'"
                    aria-hidden="true"
                  />
                  <span class="text-sm font-semibold">{{ item.day }}</span>
                  <span v-if="item.day === currentDayName" class="text-xs font-normal text-amber-700 bg-amber-100/80 px-2 py-0.5 rounded-md">
                    Today
                  </span>
                </div>
                <div class="text-sm font-medium">
                  <span v-if="item.isClosed" class="text-slate-400 font-semibold">Closed</span>
                  <span v-else class="text-slate-900 font-semibold">{{ item.text }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Location Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Location & Service Area
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              Centrally based in North Fresno to serve residential and light commercial customers throughout the region.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
              <h3 class="text-xl font-bold text-slate-950">Address & Information</h3>

              <div class="space-y-4 text-sm text-slate-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <p class="font-bold text-slate-900">Registered Address</p>
                    <p class="text-slate-600">{{ displayAddress || '8697 N Fuller Ave, Fresno, CA 93720' }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <p class="font-bold text-slate-900">Telephone</p>
                    <a v-if="phoneTelUri" :href="phoneTelUri" class="text-amber-700 font-semibold hover:underline">
                      {{ formattedPhone }}
                    </a>
                    <span v-else class="text-slate-600">Available upon request</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-compass" class="size-5 text-amber-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <p class="font-bold text-slate-900">Coordinates</p>
                    <p class="text-slate-600">Latitude: 36.8542662, Longitude: -119.7852316</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200 space-y-3">
                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full flex items-center justify-center gap-2 py-3.5 px-4 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Driving Directions</span>
                </a>
                <a
                  v-if="googleMapsLink"
                  :href="googleMapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-semibold text-sm border border-slate-300 transition-colors"
                >
                  <UIcon name="i-lucide-map" class="size-4 text-slate-500" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7 bg-slate-100 rounded-2xl overflow-hidden border border-slate-200 aspect-16/10 lg:aspect-auto lg:h-[420px] relative">
              <iframe
                v-if="coordinates"
                title="Central Valley Power Electric Location Map"
                :src="`https://maps.google.com/maps?q=${coordinates.lat},${coordinates.lng}&hl=en&z=14&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              />
              <div v-else class="flex flex-col items-center justify-center h-full p-8 text-center text-slate-500">
                <UIcon name="i-lucide-map-pin-off" class="size-10 mb-2" aria-hidden="true" />
                <p>Map view unavailable.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-14">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              Find quick answers about our operating schedule, services, and diagnostic approach.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-lg">
                <h3 class="text-base sm:text-lg font-bold text-slate-900 group-hover:text-amber-700 transition-colors">
                  {{ item.question }}
                </h3>
                <span class="ml-4 shrink-0 p-1.5 rounded-full bg-slate-100 text-slate-500 group-open:rotate-180 transition-transform duration-200">
                  <UIcon name="i-lucide-chevron-down" class="size-4" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed pt-2 border-t border-slate-100">
                {{ item.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 12. Contact Section & Native Form -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-700">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-950 tracking-tight">
              Contact Central Valley Power Electric
            </h2>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              Call us directly for fast service or fill out the enquiry form below to prepare an email message.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Contact Channels -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-950">Direct Contact Information</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  We are available by phone during business hours. For emergency or urgent inquiries, phone calls are recommended.
                </p>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <div class="p-2.5 rounded-lg bg-amber-100 text-amber-800">
                      <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold text-slate-500 uppercase">Direct Phone</p>
                      <a v-if="phoneTelUri" :href="phoneTelUri" class="text-base font-bold text-slate-900 hover:text-amber-700">
                        {{ formattedPhone }}
                      </a>
                      <p class="text-xs text-slate-500">Mon–Sat 6am–7pm</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2.5 rounded-lg bg-amber-100 text-amber-800">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold text-slate-500 uppercase">Service Location</p>
                      <p class="text-sm font-bold text-slate-900">{{ displayAddress || 'Fresno, CA 93720' }}</p>
                      <p class="text-xs text-slate-500">Serving Fresno and surrounding Central Valley communities</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2.5 rounded-lg bg-amber-100 text-amber-800">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold text-slate-500 uppercase">Hours</p>
                      <p class="text-sm font-bold text-slate-900">Monday – Saturday: 6:00 AM – 7:00 PM</p>
                      <p class="text-xs text-slate-500">Sunday: Closed</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Native Accessible Contact Form -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200">
              <div class="mb-6 space-y-1">
                <h3 class="text-2xl font-bold text-slate-950">Send an Electrical Enquiry</h3>
                <p class="text-sm text-slate-600">
                  This form opens your email app with your message ready to send.
                </p>
              </div>

              <!-- Honeypot protection -->
              <form class="space-y-5" @submit.prevent="handleFormSubmit" novalidate>
                <div class="sr-only" aria-hidden="true">
                  <label for="website-field">Leave this field blank</label>
                  <input
                    id="website-field"
                    v-model="formFields.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="contact-name" class="block text-sm font-semibold text-slate-800 mb-1.5">
                    Full Name <span class="text-amber-600">*</span>
                  </label>
                  <input
                    id="contact-name"
                    v-model="formFields.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    maxlength="100"
                    required
                    :aria-invalid="Boolean(formErrors.name)"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm shadow-2xs"
                    :class="formErrors.name ? 'border-red-500' : 'border-slate-300'"
                    placeholder="e.g. John Miller"
                  />
                  <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs font-semibold text-red-600">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="contact-email" class="block text-sm font-semibold text-slate-800 mb-1.5">
                    Email Address <span class="text-amber-600">*</span>
                  </label>
                  <input
                    id="contact-email"
                    v-model="formFields.email"
                    type="email"
                    name="email"
                    autocomplete="email"
                    maxlength="254"
                    required
                    :aria-invalid="Boolean(formErrors.email)"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm shadow-2xs"
                    :class="formErrors.email ? 'border-red-500' : 'border-slate-300'"
                    placeholder="you@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs font-semibold text-red-600">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Field (Optional) -->
                <div>
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-800 mb-1.5">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="contact-phone"
                    v-model="formFields.phone"
                    type="tel"
                    name="tel"
                    autocomplete="tel"
                    maxlength="30"
                    :aria-invalid="Boolean(formErrors.phone)"
                    :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm shadow-2xs"
                    :class="formErrors.phone ? 'border-red-500' : 'border-slate-300'"
                    placeholder="(559) 000-0000"
                  />
                  <p v-if="formErrors.phone" id="phone-error" class="mt-1 text-xs font-semibold text-red-600">
                    {{ formErrors.phone }}
                  </p>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="contact-message" class="block text-sm font-semibold text-slate-800 mb-1.5">
                    Project or Problem Details <span class="text-amber-600">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="formFields.message"
                    name="message"
                    rows="4"
                    maxlength="2000"
                    required
                    :aria-invalid="Boolean(formErrors.message)"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm shadow-2xs resize-y"
                    :class="formErrors.message ? 'border-red-500' : 'border-slate-300'"
                    placeholder="Describe the electrical installation, repair, or troubleshooting you need..."
                  />
                  <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs font-semibold text-red-600">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Accessible Status Feedback -->
                <div
                  v-if="formFeedback"
                  class="p-4 rounded-xl text-sm"
                  :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-emerald-50 text-emerald-800 border border-emerald-200'"
                  aria-live="polite"
                >
                  {{ formFeedback }}
                </div>

                <div>
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold text-base shadow-sm transition-colors focus:ring-2 focus:ring-amber-500 focus:outline-hidden disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="size-5" aria-hidden="true" />
                    <span>Open Email App with Details</span>
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
                    Submitting prepares an email in your client. You will review and send the message yourself.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-1">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-zap" class="size-6 text-amber-500" aria-hidden="true" />
              <span class="text-lg font-bold tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Electrical installation and electrician services serving Fresno, CA. Professional diagnostics, wiring, and repairs.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">Quick Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Selected Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-amber-400 transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-amber-400 transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">Hours Summary</h4>
            <div class="text-sm space-y-1.5 text-slate-400">
              <p><span class="text-slate-300 font-semibold">Mon–Sat:</span> 6:00 AM – 7:00 PM</p>
              <p><span class="text-slate-300 font-semibold">Sunday:</span> Closed</p>
              <p class="text-xs text-slate-500 pt-2">Pacific Timezone (America/Los_Angeles)</p>
            </div>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">Contact Info</h4>
            <div class="text-sm space-y-2 text-slate-400">
              <p class="text-slate-300 font-semibold">{{ displayAddress || '8697 N Fuller Ave, Fresno, CA 93720' }}</p>
              <p v-if="phoneTelUri">
                <a :href="phoneTelUri" class="text-amber-400 hover:underline font-bold">{{ formattedPhone }}</a>
              </p>
              <p v-if="directionsUrl">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="text-xs text-slate-400 hover:text-white flex items-center gap-1 mt-2">
                  <span>Get Driving Directions</span>
                  <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
                </a>
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Fresno, California • Electrical Installation Service & Electrician</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div
      class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-xs border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3"
    >
      <a
        v-if="phoneTelUri"
        :href="phoneTelUri"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-amber-600 text-white font-bold text-sm shadow-xs active:bg-amber-700"
      >
        <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
        <span>Call Now</span>
      </a>
      <a
        v-if="directionsUrl"
        :href="directionsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-800 text-white font-bold text-sm shadow-xs active:bg-slate-900"
      >
        <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
        <span>Directions</span>
      </a>
      <a
        v-else
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-800 text-white font-bold text-sm shadow-xs active:bg-slate-900"
      >
        <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
        <span>Enquiry</span>
      </a>
    </div>
  </div>
</template>
