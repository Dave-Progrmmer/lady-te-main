<template>
  <div class="services-page">
    <header>
      <p class="eyebrow">Service menu</p>
      <h1>Curated rituals for every texture, tone, and occasion.</h1>
      <p>
        Each experience includes an aromatherapy welcome, scalp detox, and
        tailored finish. Pricing shown is a base; final rate depends on hair
        length, density, and goals identified during consultation.
      </p>
    </header>

    <section class="list">
      <article v-for="service in services" :key="service.title">
        <div>
          <h2>{{ service.title }}</h2>
          <p>{{ service.description }}</p>
          <ul>
            <li v-for="detail in service.details" :key="detail">{{ detail }}</li>
          </ul>
        </div>
        <div class="price">
          <span>&#8358;{{ service.price }}</span>
          <small>{{ service.duration }}</small>
        </div>
      </article>
    </section>

    <section class="add-ons">
      <h3>Enhancements</h3>
      <div class="chips">
        <span v-for="addOn in addOns" :key="addOn">
          <!-- Convert add-on price to Naira -->
          <template v-if="addOn.match(/\+\$([0-9]+)/)">
            {{ addOn.replace(/\+\$(\d+)/, '+₦' + (parseInt(addOn.match(/\+\$(\d+)/)[1]) * 1500)) }}
          </template>
          <template v-else>
            {{ addOn }}
          </template>
        </span>
      </div>
    </section>
  </div>
</template>

<script setup>
const services = [
  {
    title: 'Signature Silk Press',
    description: 'Hydrating cleanse, tensile strengthening mask, precision press.',
    price: '14,500',
    duration: '90 min',
    details: ['Thermal protectant cocktail', 'Velvet wrap finish', 'Humidity shield']
  },
  {
    title: 'Dimensional Balayage',
    description: 'Soft-focus lightening placement for custom ribbons of glow.',
    price: '32,000',
    duration: '3 hr',
    details: ['Fibreplex bond builder', 'Gloss + tone', 'Luxury blowout']
  },
  {
    title: 'Luxury Sew In',
    description: 'Leave-out or closure install with seamless blending.',
    price: '38,000',
    duration: '3.5 hr',
    details: ['Braid prep + oil treatment', 'Cut + style', 'Aftercare plan']
  },
  {
    title: 'Bridal Suite',
    description: 'On location glam or in salon bridal take over for you + party.',
    price: 'from 45,000',
    duration: '2 hr',
    details: ['Full preview trial', 'Skin prep + glam', 'Touch up kit']
  }
]

// Conversion rate: $1 = ₦1500
const addOns = [
  'Glass hair treatment +$35',
  'Hydra steam therapy +$28',
  'Custom clip-in tint +$40',
  'SOS scalp relief +$22',
  'Brow + lash tint +$48'
]
</script>

<style scoped>
.services-page {
  max-width: 960px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.eyebrow {
  text-transform: uppercase;
  color: #f06292;
  letter-spacing: 0.2em;
  font-weight: 600;
}

header h1 {
  font-family: 'Playfair Display', serif;
  color: #3c0f23;
  font-size: clamp(2.4rem, 4vw, 3.2rem);
  margin: 0.75rem 0;
}

.list article {
  background: #fff;
  border-radius: 24px;
  padding: 1.8rem;
  margin-bottom: 1rem;
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  border: 1px solid rgba(255, 165, 201, 0.4);
  box-shadow: 0 20px 45px rgba(224, 90, 146, 0.15);
}

ul {
  list-style: none;
  margin: 1rem 0 0;
  padding: 0;
  color: #743653;
}

li::before {
  content: '✦';
  color: #ff4f9a;
  margin-right: 0.5rem;
}

.price {
  text-align: right;
  margin-left: auto;
}

.price span {
  font-size: 1.8rem;
  color: #d13f85;
  font-weight: 700;
}

.add-ons {
  background: #fff0f6;
  border-radius: 24px;
  padding: 1.5rem;
  border: 1px solid rgba(255, 165, 201, 0.5);
}

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 1rem;
}

.chips span {
  background: #fff;
  border-radius: 999px;
  padding: 0.5rem 1.1rem;
  border: 1px solid rgba(255, 165, 201, 0.5);
  font-size: 0.9rem;
  color: #a03968;
}
</style>
