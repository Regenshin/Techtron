<script setup lang="ts">
import { z } from 'zod'
import type { FormSubmitEvent } from '@nuxt/ui'

useSeoMeta({
  title: 'Contact Us - Techtron Live Limited',
  description: 'Get in touch with Techtron Live Limited. Contact us for phone repairs, laptop services, solar installation, security systems, and more.'
})

const schema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Please enter a valid email address'),
  phone: z.string().optional(),
  service: z.string().min(1, 'Please select a service'),
  message: z.string().min(10, 'Message must be at least 10 characters')
})

type Schema = z.output<typeof schema>

const state = reactive({
  name: '',
  email: '',
  phone: '',
  service: '',
  message: ''
})

const serviceOptions = [
  { label: 'Phone Repair', value: 'phone-repair' },
  { label: 'Laptop Repair', value: 'laptop-repair' },
  { label: 'Solar Installation', value: 'solar' },
  { label: 'Security Cameras', value: 'security' },
  { label: 'iPhone Trading', value: 'iphone-trade' },
  { label: 'Product Inquiry', value: 'product' },
  { label: 'General Inquiry', value: 'general' },
  { label: 'Other', value: 'other' }
]

const isSubmitting = ref(false)
const isSubmitted = ref(false)
const config = useRuntimeConfig()

async function onSubmit(event: FormSubmitEvent<Schema>) {
  isSubmitting.value = true
  try {
    const parsed = schema.safeParse(state)
    if (!parsed.success) {
      isSubmitting.value = false
      return
    }

    const payload = {
      access_key: config.public?.web3formsAccessKey || '',
      subject: `New contact form submission from ${state.name}`,
      name: state.name,
      email: state.email,
      phone: state.phone,
      service: state.service,
      message: state.message
    }

    if (!payload.access_key) {
      console.warn('WEB3FORMS_ACCESS_KEY is not set. Set it in your .env or runtime config.')
    }

    const res = await fetch('https://api.web3forms.com/submit', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })

    const data = await res.json().catch(() => ({}))

    if (!res.ok || data.success === false) {
      console.error('Web3Forms submission error', data)
      isSubmitting.value = false
      return
    }

    isSubmitted.value = true

    // Reset form
    state.name = ''
    state.email = ''
    state.phone = ''
    state.service = ''
    state.message = ''
  } catch (err) {
    console.error(err)
  } finally {
    isSubmitting.value = false
  }
}

const contactInfo = [
  {
    icon: 'i-lucide-map-pin',
    title: 'Visit Us',
    details: [
      {
        name: 'Sovereign Center',
        address: 'Shop #F1 Sovereign Center, Mandeville, Manchester, Jamaica',
        phone: '+1 (876) 208-1629',
        phoneHref: '+18762081629'
      },
      {
        name: 'Reliance Center (Bankhouse Mall)',
        address: 'Shop #13 Reliance Center, Mandeville, Manchester, Jamaica',
        phone: '+1 (876) 253-1007',
        phoneHref: '+18762531007'
      }
    ]
  },

  {
    icon: 'i-lucide-mail',
    title: 'Email Us',
    details: ['techtronlive@gmail.com', 'techtronliverepairs@gmail.com']
  }
]

const businessHours = [
  {
    name: 'Sovereign Center',
    weekdays: { label: 'Monday - Saturday', time: '8:30 AM - 7:00 PM' },
    sunday: { label: 'Sunday', time: '10:00 AM - 5:30 PM' }
  },
  {
    name: 'Reliance Center (Bankhouse Mall)',
    weekdays: { label: 'Monday - Saturday', time: '8:30 AM - 7:00 PM' },
    sunday: { label: 'Sunday', time: 'Closed' }
  }
]

const branchLocations = [
  {
    name: 'Sovereign Center',
    label: 'Sovereign Center',
    href: 'https://maps.app.goo.gl/mLfZ2LyuwHgkVYmt7', // add actual Google Maps link
    bg: 'data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 400 240%22%3E%3Cdefs%3E%3ClinearGradient id=%22g%22 x1=%220%22 y1=%220%22 x2=%221%22 y2=%221%22%3E%3Cstop offset=%220%22 stop-color=%22%233b82f6%22/%3E%3Cstop offset=%221%22 stop-color=%22%232d6eea%22/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width=%22400%22 height=%22240%22 rx=%2232%22 fill=%22url(%23g)%22/%3E%3Cpath d=%22M96 96c16-48 72-72 120-56 42 14 70 58 56 100-10 32-38 52-68 58-38 8-76-6-100-38-8-10-12-20-8-28z%22 fill=%22%23fff%22 fill-opacity=%22.08%22/%3E%3Cpath d=%22M132 96a28 28 0 1 1 56 0c0 16-12 32-28 44-16-12-28-28-28-44Z%22 fill=%22%23fff%22 fill-opacity=%22.18%22/%3E%3Cpath d=%22M140 96a20 20 0 1 1 40 0c0 12-9 23-20 32-11-9-20-20-20-32Z%22 fill=%22%23fff%22/%3E%3C/svg%3E'
  },
  {
    name: 'Reliance Center',
    label: 'Reliance Center (Bankhouse Mall)',
    href: 'https://maps.app.goo.gl/jJ8QJ6oGnhsiWPf6A', // add actual Google Maps link
    bg: 'data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 400 240%22%3E%3Cdefs%3E%3ClinearGradient id=%22g%22 x1=%220%22 y1=%220%22 x2=%221%22 y2=%221%22%3E%3Cstop offset=%220%22 stop-color=%22%233b82f6%22/%3E%3Cstop offset=%221%22 stop-color=%22%232d6eea%22/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width=%22400%22 height=%22240%22 rx=%2232%22 fill=%22url(%23g)%22/%3E%3Cpath d=%22M96 96c16-48 72-72 120-56 42 14 70 58 56 100-10 32-38 52-68 58-38 8-76-6-100-38-8-10-12-20-8-28z%22 fill=%22%23fff%22 fill-opacity=%22.08%22/%3E%3Cpath d=%22M132 96a28 28 0 1 1 56 0c0 16-12 32-28 44-16-12-28-28-28-44Z%22 fill=%22%23fff%22 fill-opacity=%22.18%22/%3E%3Cpath d=%22M140 96a20 20 0 1 1 40 0c0 12-9 23-20 32-11-9-20-20-20-32Z%22 fill=%22%23fff%22/%3E%3C/svg%3E'
  }
]

const faqs = [
  {
    question: 'How long does a typical phone repair take?',
    answer: 'Most phone repairs can be completed within 1-2 hours. Complex repairs may take 24-48 hours. We will provide an accurate estimate when you bring in your device.'
  },
  {
    question: 'Do you offer warranties on repairs?',
    answer: 'Yes! All our repairs come with a minimum 90-day warranty. Specific warranty periods vary by service type.'
  },
  {
    question: 'What areas do you service for solar installation?',
    answer: 'We currently serve the greater metropolitan area and surrounding regions. Contact us to confirm if we service your location.'
  },
  {
    question: 'How do I get a quote for my project?',
    answer: 'Simply fill out the contact form above or call us directly. We offer free consultations and quotes for all services.'
  }
]

const openFaq = ref<number | null>(null)

function toggleFaq(index: number) {
  openFaq.value = openFaq.value === index ? null : index
}
</script>

<template>
  <div class="min-h-screen">
    <!-- Hero Section -->
    <section class="relative py-20 overflow-hidden">
      <div class="absolute inset-0 bg-gradient-to-b from-red-950/20 via-transparent to-transparent" />
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
        <div class="text-center max-w-3xl mx-auto">
          <span class="text-red-500 font-semibold text-sm uppercase tracking-wider">Contact Us</span>
          <h1 class="text-4xl md:text-5xl font-bold text-neutral-800 mt-4 mb-6">
            Let's Connect
          </h1>
          <p class="text-neutral-400 text-lg">
            Have a question or need a quote? We are here to help. Reach out to us and our team will get back to you promptly.
          </p>
        </div>
      </div>
    </section>
    
    <!-- Contact Section -->
    <section class="py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-3 gap-12">
          <!-- Contact Info -->
          <div class="lg:col-span-1">
            <h2 class="text-2xl font-bold text-neutral-800 mb-6">Get in Touch</h2>
            
            <div class="space-y-6">
              <div 
                v-for="info in contactInfo" 
                :key="info.title"
                class="flex gap-4"
              >
                <div class="w-12 h-12 bg-red-600/10 rounded-lg flex items-center justify-center shrink-0">
                  <UIcon :name="info.icon" class="size-6 text-red-500" />
                </div>
                <div>
                  <h3 class="text-neutral-800 font-semibold mb-1">{{ info.title }}</h3>
                  <!-- Visit Us: render structured address + phone -->
                  <template v-if="info.title === 'Visit Us'">
                    <div v-for="place in info.details" :key="place.name" class="mb-4">
                      <div class="text-neutral-800 font-medium">{{ place.name }}</div>
                      <div class="text-neutral-600 text-sm">{{ place.address }}</div>
                      <div class="text-neutral-600 text-sm">
                        <a :href="`tel:${place.phoneHref}`" class="text-white">{{ place.phone }}</a>
                      </div>
                    </div>
                  </template>

                  <!-- Other contact types (email etc.) -->
                  <template v-else>
                    <p 
                      v-for="detail in info.details" 
                      :key="detail"
                      class="text-neutral-600 text-sm"
                    >
                      {{ detail }}
                    </p>
                  </template>
                </div>
              </div>
            </div>
            
            <!-- Social Links -->
            <div class="mt-8">
              <h3 class="text-white font-semibold mb-4">Follow Us</h3>
              <div class="flex gap-3">
                <UButton icon="i-simple-icons-tiktok" color="neutral" variant="outline" disabled />
                <UButton to="https://www.instagram.com/techtron_live?igsh=MWE4emsxOTl3dHk3aA==" icon="i-simple-icons-instagram" color="neutral" variant="outline" />
                
              </div>
            </div>
            
            <!-- Business Hours -->
            <div class="mt-8 bg-neutral-900 border border-neutral-800 rounded-xl p-6">
              <h3 class="text-white font-semibold mb-4 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-red-500" />
                Business Hours
              </h3>
              <div class="space-y-3 text-sm">
                <div v-for="loc in businessHours" :key="loc.name" class="grid grid-cols-1 sm:grid-cols-2 gap-2 items-start py-3 border-b border-neutral-800 last:border-b-0">
                  <div class="text-neutral-400 font-medium">{{ loc.name }}</div>
                  <div class="space-y-1 text-sm">
                    <div class="flex justify-between sm:justify-end gap-4">
                      <span class="text-neutral-400">{{ loc.weekdays.label }}</span>
                      <span class="text-white font-medium">{{ loc.weekdays.time }}</span>
                    </div>
                    <div class="flex justify-between sm:justify-end gap-4">
                      <span class="text-neutral-400">{{ loc.sunday.label }}</span>
                      <span class="text-white font-medium">{{ loc.sunday.time }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Contact Form -->
          <div class="lg:col-span-2">
            <div class="bg-neutral-900 border border-neutral-800 rounded-2xl p-6 lg:p-8">
              <h2 class="text-2xl font-bold text-white mb-2">Send Us a Message</h2>
              <p class="text-neutral-400 mb-6">Fill out the form below and we will get back to you within 24 hours.</p>
              
              <!-- Success Message -->
              <div 
                v-if="isSubmitted"
                class="bg-green-600/10 border border-green-600/20 rounded-xl p-6 mb-6"
              >
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 bg-green-600/20 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-500" />
                  </div>
                  <div>
                    <h3 class="text-white font-semibold">Message Sent Successfully!</h3>
                    <p class="text-neutral-400 text-sm">We will get back to you within 24 hours.</p>
                  </div>
                </div>
                <UButton 
                  label="Send Another Message" 
                  color="neutral" 
                  variant="ghost"
                  class="mt-4"
                  @click="isSubmitted = false"
                />
              </div>
              
              <UForm 
                v-else
                :schema="schema" 
                :state="state" 
                class="space-y-6" 
                @submit="onSubmit"
              >
                <div class="grid sm:grid-cols-2 gap-6">
                  <UFormField name="name" label="Full Name" required>
                    <UInput 
                      v-model="state.name" 
                      placeholder="John Doe"
                      icon="i-lucide-user"
                      size="lg"
                    />
                  </UFormField>
                  
                  <UFormField name="email" label="Email Address" required>
                    <UInput 
                      v-model="state.email" 
                      type="email"
                      placeholder="john@example.com"
                      icon="i-lucide-mail"
                      size="lg"
                    />
                  </UFormField>
                </div>
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <UFormField name="phone" label="Phone Number">
                    <UInput 
                      v-model="state.phone" 
                      placeholder="+1 (555) 000-0000"
                      icon="i-lucide-phone"
                      size="lg"
                    />
                  </UFormField>
                  
                  <UFormField name="service" label="Service Interested In" required>
                    <USelect
                      v-model="state.service"
                      :items="serviceOptions"
                      placeholder="Select a service"
                      size="lg"
                    />
                  </UFormField>
                </div>
                
                <UFormField name="message" label="Your Message" required>
                  <UTextarea 
                    v-model="state.message" 
                    placeholder="Tell us about your project or inquiry..."
                    :rows="5"
                    autoresize
                    size="lg"
                  />
                </UFormField>
                
                <UButton 
                  type="submit" 
                  label="Send Message" 
                  color="primary"
                  size="lg"
                  :loading="isSubmitting"
                  icon="i-lucide-send"
                  trailing
                />
              </UForm>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Branch Location Links -->
    <section class="py-16 bg-neutral-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-8">
          <h2 class="text-2xl font-bold text-white mb-2">Visit a Branch</h2>
          <p class="text-neutral-400">Select a location to open the branch in Google Maps.</p>
        </div>

        <div class="grid gap-4 md:grid-cols-2">
          <div v-for="branch in branchLocations" :key="branch.name">
            <UButton
              :to="branch.href"
              variant="secondary"
              color="neutral"
              size="lg"
              icon="i-lucide-map-pin"
              class="w-full justify-start rounded-4xl px-8 py-10 text-left text-xl font-semibold overflow-hidden text-white"
              :style="{
                backgroundImage: `linear-gradient(rgba(15, 23, 42, 0.7), rgba(15, 23, 42, 0.7)), url('${branch.bg}')`,
                backgroundSize: 'cover',
                backgroundPosition: 'center',
                backgroundRepeat: 'no-repeat',
                backgroundBlendMode: 'overlay',
                textShadow: '0 2px 14px rgba(0, 0, 0, 0.45)'
              }"
            >
              {{ branch.label }}
            </UButton>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQs -->
    <section class="py-16">
      <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
          <span class="text-red-500 font-semibold text-sm uppercase tracking-wider">FAQs</span>
          <h2 class="text-3xl font-bold text-neutral-800 mt-4 mb-4">Frequently Asked Questions</h2>
        </div>
        
        <div class="space-y-4">
          <div 
            v-for="(faq, index) in faqs" 
            :key="index"
            class="bg-neutral-900 border border-neutral-800 rounded-xl overflow-hidden"
          >
            <button 
              class="w-full flex items-center justify-between p-6 text-left"
              @click="toggleFaq(index)"
            >
              <span class="text-white font-semibold pr-4">{{ faq.question }}</span>
              <UIcon 
                :name="openFaq === index ? 'i-lucide-minus' : 'i-lucide-plus'" 
                class="size-5 text-red-500 shrink-0" 
              />
            </button>
            <div 
              v-if="openFaq === index"
              class="px-6 pb-6"
            >
              <p class="text-neutral-400">{{ faq.answer }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- CTA -->
    <section class="py-16 from-red-950/50 via-red-900/30 to-red-950/50">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-3xl font-bold text-neutral-800 mb-4">
          Prefer to Talk Directly?
        </h2>
        <p class="text-neutral-400 mb-8">
          Give us a call and speak with one of our friendly team members right away.
        </p>
        <UButton 
          label="Call +1 (876) 208-1629" 
          color="primary" 
          size="lg"
          icon="i-lucide-phone"
          to="tel:+18762081629"
        />
      </div>
    </section>
  </div>
</template>
