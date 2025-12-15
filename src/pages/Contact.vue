<template>
  <div class="contact">
    <section class="hero">
      <div>
        <p class="eyebrow">Book the chair</p>
        <h1>Let’s plan your glow appointment.</h1>
        <p>
          Fill out the form or slide into our DMs. We respond within one business
          day with availability, prep tips, and a vibe check playlist.
        </p>
        <ul class="info">
          <li>
            <strong>Visit</strong>
            6, Akin Ogunlewe Street, Igbogbo, Ikorodu
          </li>
          <li>
            <strong>Call</strong>
            <a href="tel:+13235551234">+234 808 764 0013</a>
          </li>
          <li>
            <strong>Email</strong>
            <a href="mailto:hello@ladyt.com">opabunmidavid@gmail.com</a>
          </li>
        </ul>
      </div>
      <div class="form-card">
        <form @submit.prevent="submit">
          <label>
            Full name
            <input type="text" required placeholder="Your name" />
          </label>
          <label>
            Email
            <input type="email" required placeholder="name@email.com" />
          </label>
          <label>
            Preferred service
            <select required>
              <option disabled selected value="">Choose</option>
              <option>Silk Press Ritual</option>
              <option>Color Story</option>
              <option>Protective Styling</option>
              <option>Event / Bridal</option>
            </select>
          </label>
          <label>
            Tell us everything
            <textarea rows="4" placeholder="Hair history, inspo, must-haves"></textarea>
          </label>
          <button type="submit">Send request</button>
        </form>
      </div>
    </section>
  </div>
</template>

<script setup>
const submit = () => {
  alert('Thank you! We will confirm your appointment shortly ✨')
}
</script>

<style scoped>
.contact {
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

.hero {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 2rem;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  color: #3b0d24;
  font-size: clamp(2.3rem, 4vw, 3rem);
  margin: 0.8rem 0;
}

.info {
  list-style: none;
  padding: 0;
  margin-top: 1.5rem;
}

.info li {
  margin-bottom: 1rem;
  color: #6c3551;
}

.info strong {
  display: block;
  color: #d13f85;
}

.form-card {
  background: #fff;
  border-radius: 32px;
  padding: 2rem;
  box-shadow: 0 30px 70px rgba(224, 90, 146, 0.18);
  border: 1px solid rgba(255, 174, 209, 0.4);
}

form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

label {
  display: flex;
  flex-direction: column;
  font-weight: 600;
  color: #8c3e64;
  gap: 0.4rem;
}

input,
select,
textarea {
  border-radius: 16px;
  border: 1px solid rgba(255, 131, 182, 0.4);
  padding: 0.85rem 1rem;
  font-family: inherit;
  font-size: 1rem;
  background: #fff8fb;
  color: #4d1c2f;
}

button {
  border: none;
  border-radius: 999px;
  padding: 0.9rem;
  font-weight: 600;
  background: linear-gradient(120deg, #ff7ec4, #ff4f9a);
  color: #fff;
  cursor: pointer;
  margin-top: 0.5rem;
}

.map-card {
  background: #fff0f6;
  border-radius: 32px;
  padding: 2rem;
  border: 1px solid rgba(255, 174, 209, 0.4);
  text-align: center;
  color: #6a2c47;
}

.map-placeholder {
  margin-top: 1rem;
  border-radius: 24px;
  height: 240px;
  background: repeating-linear-gradient(
      45deg,
      rgba(255, 174, 209, 0.4),
      rgba(255, 174, 209, 0.4) 20px,
      rgba(255, 214, 235, 0.6) 20px,
      rgba(255, 214, 235, 0.6) 40px
    ),
    #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  color: #c03979;
}
</style>

