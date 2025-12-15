<template>
  <div class="home">
    <section class="hero">
      <div class="hero-text">
        <p class="eyebrow">Elevated, feminine, unforgettable</p>
        <h1>
          Luxury hair art in a dreamy
          <span>pink + white</span>
          sanctuary.
        </h1>
        <p class="lead">
          Lady T is where glowing skin, lush hair, and soft glam energy collide.
          Sip rosé, sink into velvet, and let our stylists craft your signature
          look.
        </p>
        <div class="hero-ctas">
          <router-link to="/contact" class="primary">Book your glow up</router-link>
          <router-link to="/services" class="secondary">View services</router-link>
        </div>
        <div class="hero-stats">
          <article v-for="stat in stats" :key="stat.label">
            <strong>{{ stat.value }}</strong>
            <span>{{ stat.label }}</span>
          </article>
        </div>
      </div>
      <div class="hero-carousel">
        <div class="card">
          <transition-group name="fade" tag="div" class="slide-stack">
            <img
              v-for="(slide, index) in heroSlides"
              v-show="index === currentSlide"
              :key="slide.image"
              :src="slide.image"
              :alt="slide.title"
            />
          </transition-group>
          <div class="slide-caption">
            <p>{{ heroSlides[currentSlide].title }}</p>
            <small>{{ heroSlides[currentSlide].tag }}</small>
          </div>
        </div>
        <div class="carousel-dots">
          <button
            v-for="(slide, index) in heroSlides"
            :key="slide.image + '-dot'"
            :class="{ active: index === currentSlide }"
            @click="goToSlide(index)"
            aria-label="Navigate carousel"
          ></button>
        </div>
      </div>
    </section>

    <section class="services">
      <div class="section-heading">
        <p class="eyebrow">Signature looks</p>
        <h2>Curated packages crafted for modern muses</h2>
        <p>
          From sleek blowouts to lived in color, each service is rooted in care,
          wellness, and high touch styling rituals.
        </p>
      </div>
      <div class="service-grid">
        <article v-for="service in featuredServices" :key="service.title">
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
          <ul>
            <li v-for="perk in service.perks" :key="perk">{{ perk }}</li>
          </ul>
          <span class="price">{{ service.price }}</span>
        </article>
      </div>
    </section>

    <section class="experience">
      <div class="section-heading">
        <p class="eyebrow">Salon experience</p>
        <h2>A dreamscape designed for softness + sparkle</h2>
      </div>
      <div class="experience-grid">
        <article v-for="item in experience" :key="item.title">
          <div class="icon">{{ item.icon }}</div>
          <h3>{{ item.title }}</h3>
          <p>{{ item.copy }}</p>
        </article>
      </div>
    </section>

    <section class="testimonials">
      <div class="section-heading">
        <p class="eyebrow">Love notes</p>
        <h2>Clients leave glowing  inside and out</h2>
      </div>
      <div class="testimonial-grid">
        <article v-for="quote in testimonials" :key="quote.name">
          <p class="quote">“{{ quote.text }}”</p>
          <div class="client">
            <h4>{{ quote.name }}</h4>
            <small>{{ quote.service }}</small>
          </div>
        </article>
      </div>
    </section>

    <section class="cta-panel">
      <div>
        <p class="eyebrow">Ready to indulge?</p>
        <h2>Reserve the chair that feels like home.</h2>
        <p>
          Tell us your dream look, and we’ll personalise every detail from
          treatment to playlists.
        </p>
      </div>
      <router-link to="/contact" class="primary">Plan my appointment</router-link>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const heroSlides = [
  {
    title: 'Rosy dimension balayage',
    tag: 'Color + Gloss',
    image: new URL('../assets/hair1.webp', import.meta.url).href
  },
  {
    title: 'Satin silk press',
    tag: 'Texture Love',
    image: new URL('../assets/hair6.webp', import.meta.url).href
  },
  {
    title: 'Pearl blonde waves',
    tag: 'Event Styling',
    image: new URL('../assets/hair9.webp', import.meta.url).href
  }
]

const featuredServices = [
  {
    title: 'Velvet Blowout Ritual',
    description: 'Luxurious detox wash, scalp massage, serum finish.',
    perks: ['Steam + aromatherapy', 'Glass skin shine mist', 'Tailored styling lesson'],
    price: '₦ 10,000'
  },
  {
    title: 'Lived In Color Story',
    description: 'Soft focus, multi-tonal color painting for depth + glow.',
    perks: ['Custom gloss', 'Bond building mask', 'Take home care kit'],
    price: '₦ 5,000'
  },
  {
    title: 'Glam Suite Event Styling',
    description: 'Editorial curls, sleek knots, or Hollywood waves on demand.',
    perks: ['Mini facial prep', 'Accessory styling', 'Photo-ready finish'],
    price: '₦ 4,500'
  }
]

const experience = [
  {
    icon: '✿',
    title: 'Mood-lit lounge',
    copy: 'Think velvet seating, pink neon, and personalized playlists.'
  },
  {
    icon: '♡',
    title: 'Holistic care',
    copy: 'We blend scalp wellness, aromatherapy, and pro grade science.'
  },
  {
    icon: '⌁',
    title: 'Creative artists',
    copy: 'Awarded stylists obsessed with dimensional color and texture.'
  }
]

const testimonials = [
  {
    text: 'The only salon that makes me feel like a celebrity while keeping my routine sustainable.',
    name: 'Maya L.',
    service: 'Color + Treatment Suite'
  },
  {
    text: 'Their silk press lasts for weeks with zero frizz. The care and vibe are unmatched.',
    name: 'Janelle K.',
    service: 'Texture Lab'
  },
  {
    text: 'I booked my bridal look here. The team handled everything I just floated.',
    name: 'Evelyn R.',
    service: 'Bridal Atelier'
  }
]

const stats = [
  { value: '1.2k+', label: 'Women styled' },
  { value: '4.9★', label: 'Average rating' },
  { value: '12', label: 'Elite stylists' }
]

const currentSlide = ref(0)
let slideInterval

const goToSlide = (index) => {
  currentSlide.value = index
}

onMounted(() => {
  slideInterval = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % heroSlides.length
  }, 4000)
})

onUnmounted(() => {
  clearInterval(slideInterval)
})
</script>

<style scoped>
.home {
  display: flex;
  flex-direction: column;
  gap: 4rem;
  max-width: 1200px;
  margin: 0 auto;
}

.eyebrow {
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #f06292;
  font-size: 0.85rem;
  font-weight: 600;
}

.hero {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2.5rem;
  align-items: center;
}

.hero-text h1 {
  font-size: clamp(2.5rem, 5vw, 3.6rem);
  color: #360e23;
  line-height: 1.1;
  margin: 1rem 0;
  font-family: 'Playfair Display', serif;
}

.hero-text h1 span {
  color: #ff5c9f;
}

.lead {
  color: #7b3954;
  margin-bottom: 1.5rem;
  max-width: 480px;
}

.hero-ctas {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 2rem;
}

.primary,
.secondary {
  border-radius: 999px;
  padding: 0.9rem 1.8rem;
  text-decoration: none;
  font-weight: 600;
}

.primary {
  background: linear-gradient(120deg, #ff7ec4, #ff4f9a);
  color: white;
  box-shadow: 0 15px 35px rgba(255, 111, 168, 0.35);
}

.secondary {
  border: 1px solid rgba(255, 111, 168, 0.4);
  color: #b91562;
  background: #fff;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.hero-stats article {
  background: #fff;
  border-radius: 18px;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 20px 50px rgba(247, 165, 196, 0.25);
}

.hero-stats strong {
  font-size: 1.6rem;
  color: #d13f85;
}

.hero-carousel {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.card {
  background: #fff;
  border-radius: 32px;
  padding: 1rem;
  box-shadow: 0 30px 80px rgba(225, 122, 160, 0.3);
  width: 100%;
  position: relative;
  overflow: hidden;
}

.slide-stack {
  border-radius: 24px;
  overflow: hidden;
  height: 420px;
}

.slide-stack img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 24px;
}

.slide-caption {
  margin-top: 0.75rem;
  display: flex;
  justify-content: space-between;
  color: #b91562;
  font-weight: 600;
}

.slide-caption small {
  color: #8b4a64;
}

.carousel-dots {
  display: flex;
  gap: 0.5rem;
}

.carousel-dots button {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 128, 181, 0.4);
  cursor: pointer;
}

.carousel-dots button.active {
  background: #ff4f9a;
}

.services .service-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.section-heading {
  text-align: center;
  max-width: 640px;
  margin: 0 auto 2.5rem;
}

.section-heading h2 {
  font-size: clamp(2rem, 3vw, 2.6rem);
  color: #3d0f24;
  margin: 0.6rem 0;
  font-family: 'Playfair Display', serif;
}

.service-grid article {
  background: #fff;
  border-radius: 24px;
  padding: 1.8rem;
  box-shadow: 0 25px 60px rgba(231, 89, 149, 0.15);
  border: 1px solid rgba(255, 182, 213, 0.3);
}

.service-grid ul {
  margin: 1rem 0;
  list-style: none;
  color: #7b3954;
}

.service-grid li::before {
  content: '•';
  color: #ff4f9a;
  margin-right: 0.5rem;
}

.price {
  font-size: 1.5rem;
  color: #d13f85;
  font-weight: 700;
}

.experience-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.experience-grid article {
  background: #fff0f6;
  border-radius: 22px;
  padding: 1.5rem;
  border: 1px solid rgba(255, 155, 196, 0.3);
}

.icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.testimonials {
  background: #fff;
  border-radius: 40px;
  padding: 3rem 2rem;
  box-shadow: 0 45px 80px rgba(206, 82, 135, 0.15);
}

.testimonial-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
  margin-top: 2rem;
}

.testimonial-grid article {
  background: #fff7fb;
  border-radius: 24px;
  padding: 1.5rem;
  border: 1px solid rgba(255, 182, 213, 0.6);
}

.quote {
  font-style: italic;
  color: #551633;
  margin-bottom: 1rem;
}

.cta-panel {
  background: linear-gradient(120deg, #ffe3f2, #ffc2dd);
  border-radius: 40px;
  padding: 2.5rem;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 1.5rem;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.6s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 640px) {
  .hero-stats {
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  }

  .slide-stack {
    height: 320px;
  }
}
</style>