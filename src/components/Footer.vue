<template>
  <div class="footer-card">
    <h2 class="footer-name" aria-label="Aminazwa Madina">
      <span>AMINAZWA</span> <span>MADINA</span>
    </h2>

    <div class="footer-main">
      <div class="footer-left">
        <p class="footer-lead">
          Lifelong learner & developer. Selalu antusias mempelajari hal baru dan terbuka untuk peluang kerja maupun kolaborasi.
        </p>

        <div class="footer-actions">
          <a :href="`mailto:${contact.email}`" class="btn-footer btn-light">
            <i class="bi bi-envelope"></i> Kirim Email
          </a>
          <a :href="waLink" target="_blank" rel="noopener" class="btn-footer btn-outline">
            <i class="bi bi-whatsapp"></i> WhatsApp
          </a>
        </div>
      </div>

      <nav class="footer-cols" aria-label="Footer">
        <div class="footer-col">
          <h3>Navigasi</h3>
          <a v-for="l in navLinks" :key="l.label" :href="l.href">{{ l.label }}</a>
        </div>

        <div class="footer-col">
          <h3>Kontak</h3>
          <a :href="`mailto:${contact.email}`">{{ contact.email }}</a>
          <a :href="waLink" target="_blank" rel="noopener">{{ contact.phoneLabel }}</a>
          <span class="muted">{{ contact.location }}</span>
        </div>

        <div class="footer-col">
          <h3>Sosial</h3>
          <a v-for="s in socials" :key="s.label" :href="s.href" target="_blank" rel="noopener">
            <i :class="s.icon"></i> {{ s.label }}
          </a>
        </div>
      </nav>
    </div>

    <div class="footer-bottom">
      <span>© {{ year }} Aminazwa Madina. All rights reserved.</span>
      <a href="#first" class="to-top" @click.prevent="toTop">
        Kembali ke atas <i class="bi bi-arrow-up"></i>
      </a>
    </div>
  </div>
</template>

<script setup>
const year = new Date().getFullYear()

const contact = {
  email: 'aminazwamadina@gmail.com',
  phone: '6285863714376',         
  phoneLabel: '+62 858-6371-4376',
  location: 'Bandung, Indonesia',
}

const waLink = `https://wa.me/${contact.phone}?text=${encodeURIComponent('Halo Aminazwa, saya melihat portofolio Anda.')}`

const navLinks = [
  { label: 'Tentang', href: '#second' },
  { label: 'Keahlian', href: '#third' },
  { label: 'Proyek', href: '#fourth' },
]

const socials = [
  { label: 'GitHub', href: 'https://github.com/aminazwamadina-prog', icon: 'bi bi-github' },
  { label: 'LinkedIn', href: 'https://www.linkedin.com/in/aminazwa-madina', icon: 'bi bi-linkedin' },
  { label: 'Instagram', href: 'https://instagram.com/_staywithmi', icon: 'bi bi-instagram' },
]

const toTop = () => window.scrollTo({ top: 0, behavior: 'smooth' })
</script>

<style scoped>
.footer-card {
  background: #f6f1ee;
  color: #18181b;
  border: 1px solid #e7dcd8;
  border-radius: 28px;
  padding: 48px 48px 24px;
  overflow: hidden;
  font-family: 'Plus Jakarta Sans', sans-serif;
}

.footer-name {
  margin: 0 0 40px;
  font-family: 'Six Caps', sans-serif;
  font-weight: 400;
  font-size: clamp(5rem, 17vw, 15rem);
  line-height: 0.85;
  letter-spacing: 0.01em;
  text-align: center;
  white-space: nowrap;
  background: linear-gradient(180deg, #890303 20%, rgba(137, 3, 3, 0.1) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  user-select: none;
}

.footer-main {
  display: flex;
  justify-content: space-between;
  gap: 48px;
  padding-bottom: 40px;
}

.footer-left {
  max-width: 360px;
}

.footer-lead {
  margin: 0 0 20px;
  font-size: 0.95rem;
  line-height: 1.6;
  color: #3f3f46;
}

.footer-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.btn-footer {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  height: 42px;
  padding: 0 18px;
  border-radius: 999px;
  font-size: 0.88rem;
  font-weight: 600;
  text-decoration: none;
  transition: transform 0.15s ease, background 0.2s, border-color 0.2s;
}

.btn-footer:hover { transform: translateY(-2px); }
.btn-footer:active { transform: scale(0.97); }

.btn-light { background: #890303; color: #fff; }
.btn-light:hover { background: #6e0202; }

.btn-outline {
  border: 1px solid #18181b;
  color: #18181b;
}
.btn-outline:hover { border-color: #890303; color: #890303; }

.footer-cols {
  display: grid;
  grid-template-columns: repeat(3, minmax(120px, auto));
  gap: 56px;
}

.footer-col {
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-size: 0.85rem;
}

.footer-col h3 {
  margin: 0 0 4px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #8a7a76;
}

.footer-col a {
  color: #3f3f46;
  text-decoration: none;
  width: fit-content;
  transition: color 0.2s, transform 0.2s;
}

.footer-col a:hover { color: #890303; transform: translateX(3px); }
.footer-col a i { margin-right: 6px; }
.muted { color: #8a7a76; }

.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding-top: 20px;
  border-top: 1px solid #e0d3cf;
  font-size: 0.78rem;
  color: #8a7a76;
}

.to-top {
  color: #3f3f46;
  text-decoration: none;
  transition: color 0.2s;
}
.to-top:hover { color: #890303; }

@media (max-width: 991px) {
  .footer-main { flex-direction: column; }
  .footer-cols { gap: 32px; }
}

@media (max-width: 767px) {
  .footer-card { padding: 32px 20px 20px; border-radius: 20px; }
  .footer-name { white-space: normal; text-align: left; font-size: 5.5rem; }
  .footer-name span { display: block; }
  .footer-cols { grid-template-columns: 1fr 1fr; }
  .footer-bottom { flex-direction: column; align-items: flex-start; }
}
</style>