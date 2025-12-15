<template>
  <div class="gallery">
    <div class="intro">
      <p class="eyebrow">The Lookbook</p>
      <h1>Pink lit moments, glossy hair stories.</h1>
      <p>
        A peek at the textures, tones, and vibes captured daily inside Lady T.
        Tap any look to screenshot inspiration for your consult.
      </p>
    </div>

    <div class="grid">
      <figure v-for="image in images" :key="image.src" class="tile">
        <img :src="image.src" :alt="image.alt" />
        <figcaption>
          <strong>{{ image.title }}</strong>
          <small>{{ image.tag }}</small>
        </figcaption>
      </figure>
    </div>
  </div>
</template>

<script setup>
const base = (name) => new URL(`../assets/${name}`, import.meta.url).href

const images = [
  { src: base('hair1.webp'), alt: 'Balayage', title: 'Rose quartz melt', tag: 'Dimensional color' },
  { src: base('hair2.webp'), alt: 'Silk press', title: 'Liquid silk', tag: 'Texture love' },
  { src: base('hair3.webp'), alt: 'Updo', title: 'Sculpted knot', tag: 'Editorial glam' },
  { src: base('hair4.webp'), alt: 'Salon interior', title: 'Rosette suite', tag: 'The space' },
  { src: base('hair5.webp'), alt: 'Curls', title: 'Gilded coils', tag: 'Curl defining' },
  { src: base('hair6.webp'), alt: 'Silk press', title: 'Glass press', tag: 'Protective care' },
  { src: base('hair7.webp'), alt: 'Color', title: 'Champagne pop', tag: 'Balayage' },
  { src: base('hair8.webp'), alt: 'Cut', title: 'French bob', tag: 'Cutting studio' },
  { src: base('hair9.webp'), alt: 'Blonde waves', title: 'Pearl wave', tag: 'Bridal suite' },
  { src: base('hair10.webp'), alt: 'Color', title: 'Pastel crush', tag: 'Creative color' },
  { src: base('hair11.webp'), alt: 'Updo', title: 'Velvet pony', tag: 'Event glam' },
  { src: base('hair12.webp'), alt: 'Braids', title: 'Rosy braids', tag: 'Protective styling' }
]
</script>

<style scoped>
.gallery {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.eyebrow {
  color: #f06292;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-weight: 600;
}

.intro h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.3rem, 4vw, 3.2rem);
  color: #3c1025;
  margin: 0.8rem 0;
}

.grid {
  column-count: 3;
  column-gap: 1.5rem;
}

.tile {
  break-inside: avoid;
  margin-bottom: 1.5rem;
  position: relative;
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(223, 104, 156, 0.2);
}

.tile img {
  width: 100%;
  display: block;
}

figcaption {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1rem;
  background: linear-gradient(180deg, transparent, rgba(0, 0, 0, 0.6));
  color: #fff;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  font-size: 0.9rem;
}

@media (max-width: 900px) {
  .grid {
    column-count: 2;
  }
}

@media (max-width: 600px) {
  .grid {
    column-count: 1;
  }
}
</style>

