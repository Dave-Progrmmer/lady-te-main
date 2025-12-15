<template>
  <footer class="footer">
    <div class="footer-grid">
      <section>
        <h3>Lady T Salon</h3>
        <p>
          A self care sanctuary where elegance meets edge. Step into lush pink
          vibes, leave with unmatched confidence.
        </p>
      </section>
      <section>
        <h4>Visit</h4>
        <p>6 Akin Ogunlewe Street<br />Igbogbo, Ikorodu</p>
      </section>
      <section>
        <h4>Hours</h4>
        <p>Tue - Fri · 9am - 8pm<br />Sat · 8am - 6pm</p>
      </section>
      <section>
        <h4>Contact us via</h4>
        <p>
          <a href="tel:+13235551234">+234 808 764 0013</a><br />
          <a href="mailto:hello@ladyt.com">opabunmidavid@gmail.com</a>
        </p>
      </section>
    </div>
    <div class="footer-bottom">
      <span>© {{ new Date().getFullYear() }} Lady T Salon</span>
      <span class="socials">
        <a href="#" aria-label="Instagram">✿ IG</a>
        <a href="#" aria-label="TikTok">♬ TT</a>
        <a href="#" aria-label="Pinterest">♥︎ Pin</a>
      </span>
    </div>
  </footer>
</template>

<script setup>
// purely presentational footer
</script>

<style scoped>
.footer {
  background: #fff0f6;
  padding: 3rem 2rem;
  margin-top: 4rem;
  border-top: 1px solid rgba(255, 133, 171, 0.2);
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1.5rem;
  max-width: 1100px;
  margin: 0 auto;
}

h3,
h4 {
  color: #c3266d;
  margin-bottom: 0.75rem;
  font-weight: 700;
}

p,
a {
  color: #7d3c58;
  text-decoration: none;
  line-height: 1.5;
}

.footer-bottom {
  border-top: 1px solid rgba(255, 133, 171, 0.3);
  margin-top: 2rem;
  padding-top: 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #a45673;
  flex-wrap: wrap;
  gap: 1rem;
}

.socials {
  display: flex;
  gap: 1rem;
  font-weight: 700;
}

.socials a {
  color: #c3266d;
}
</style>

