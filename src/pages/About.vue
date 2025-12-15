<template>
  <div class="about">
    <section class="intro">
      <div>
        <p class="eyebrow">About Lady T</p>
        <h1>Born from a love of timeless femininity + modern edge.</h1>
        <p>
          Lady T Salon began as an intimate studio for texture forward styling
          and has grown into Nigeria’s go to  sanctuary for bold women craving
          softness. We fuse editorial techniques, wellness rituals, and
          community first hospitality.
        </p>
      </div>
      <img :src="heroImage" alt="Lady T salon interior" />
    </section>

    <section class="story">
      <div v-for="item in story" :key="item.year" class="card">
        <span class="year">{{ item.year }}</span>
        <h3>{{ item.title }}</h3>
        <p>{{ item.copy }}</p>
      </div>
    </section>

    <section class="values">
      <div class="section-heading">
        <p class="eyebrow">Our pillars</p>
        <h2>Luxurious care, inclusive creativity, conscious beauty.</h2>
      </div>
      <div class="grid">
        <article v-for="value in values" :key="value.title">
          <h4>{{ value.title }}</h4>
          <p>{{ value.copy }}</p>
        </article>
      </div>
    </section>
  </div>
</template>

<script setup>
const heroImage = new URL('../assets/hair4.webp', import.meta.url).href

const story = [
  {
    year: '2017',
    title: 'The Pop Up',
    copy: 'Lady T launched as a 4 chair loft studio offering custom silk presses and protective styling.'
  },
  {
    year: '2020',
    title: 'Glow Up Era',
    copy: 'Expanded into a full concept salon with skincare suites, glam bar, and retail apothecary.'
  },
  {
    year: '2024',
    title: 'The Rosette House',
    copy: 'Opened our flagship with immersive lighting, private suites, and in salon content studio.'
  }
]

const values = [
  {
    title: 'Intentional Rituals',
    copy: 'Every service begins with a wellness consult, scalp analysis, and tailored treatment plan.'
  },
  {
    title: 'Inclusive Mastery',
    copy: 'Our team specializes across curl patterns, textures, and tones to celebrate every identity.'
  },
  {
    title: 'Eco Pink Promise',
    copy: 'Vegan color lines, refillable retail, and low waste practices keep the planet glowing too.'
  }
]
</script>

<style scoped>
.about {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: #f06292;
  font-weight: 600;
}

.intro {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 2rem;
  align-items: center;
}

.intro h1 {
  font-family: 'Playfair Display', serif;
  color: #3b0d24;
  font-size: clamp(2.2rem, 4vw, 3rem);
  margin: 1rem 0;
}

.intro p {
  color: #64324b;
}

.intro img {
  width: 100%;
  border-radius: 28px;
  box-shadow: 0 30px 70px rgba(225, 103, 156, 0.3);
}

.story {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.card {
  background: #fff;
  padding: 1.5rem;
  border-radius: 20px;
  border: 1px solid rgba(255, 164, 199, 0.4);
  box-shadow: 0 20px 50px rgba(216, 92, 142, 0.12);
}

.year {
  font-weight: 700;
  color: #d13f85;
}

.values .grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.values article {
  background: #fff7fb;
  border-radius: 20px;
  padding: 1.5rem;
  border: 1px solid rgba(255, 164, 199, 0.4);
}

.section-heading {
  text-align: center;
  margin-bottom: 1.5rem;
}
</style>