<template>
    <h2 class="title-name" data-aos="zoom-out">FEATURED PROJECTS</h2>

    <article v-if="featured" class="featured" data-aos="zoom-in-up">
      <div class="thumb-featured">
        <img :src="featured.image" :alt="featured.title" class="featured-img" loading="lazy" />
      </div>
      <div class="featured-body">
        <span class="eyebrow">Proyek Unggulan</span>
        <h3>{{ featured.title }}</h3>
        <p>{{ featured.summary }}</p>
        <ul class="highlights">
          <li v-for="h in featured.highlights" :key="h">{{ h }}</li>
        </ul>
        <div class="tags"><span v-for="t in featured.tags" :key="t" class="tag">{{ t }}</span></div>
        <p v-if="featured.note" class="note"><i class="bi bi-lock"></i> {{ featured.note }}</p>
      </div>
    </article>

    <div class="grid">
      <article v-for="p in others" :key="p.slug" class="card" data-aos="fade-up-right">
        <div class="thumb">
          <img :src="p.image" :alt="p.title" loading="lazy" />
          <span v-if="p.demo" class="badge-live">Live Demo</span>
        </div>
        <div class="card-body">
          <h4>{{ p.title }}</h4>
          <p>{{ p.summary }}</p>
          <div class="tags"><span v-for="t in p.tags" :key="t" class="tag">{{ t }}</span></div>
          <div class="links">
            <a v-if="p.demo" :href="p.demo" target="_blank" rel="noopener">Demo <i class="bi bi-arrow-up-right"></i></a>
            <a v-if="p.repo" :href="p.repo" target="_blank" rel="noopener">GitHub <i class="bi bi-github"></i></a>
          </div>
        </div>
      </article>
    </div>
</template>

<script setup>
import { computed } from 'vue';

const projects = [
  {
    slug: 'operasional',
    featured: true,
    title: 'Aplikasi Operasional Perusahaan',
    summary: 'Aplikasi internal multi-modul: chat real-time, kontrak, reminder, dan CRM.',
    image: '/proyek/dashboard-gk.png',
    role: 'Frontend Developer',
    tags: ['Vue 3', 'Pinia', 'WebSocket', 'Axios'],
    highlights: ['Chat real-time via WebSocket', 'Multi-platform WA/FB/IG', 'CRUD'],
    demo: null,
    repo: null,
    note: 'Aplikasi internal, kode tidak dipublikasikan',
  },
  {
    slug: 'katalog',
    title: 'Katalog Produk',
    summary: 'Katalog dengan keranjang, subtotal dinamis, struk gambar, notifikasi Telegram penjual.',
    image: '/proyek/catalog.png',
    tags: ['HTML', 'Javascript', 'CSS', 'Telegram Bot API', 'Vercel'],
    demo: 'https://project-catalogue.netlify.app/',
    repo: 'https://github.com/aminazwamadina-prog/project-web-commerce',
  },
  {
    slug: 'simpati',
    title: 'Sistem Inventaris & Mutasi Aset',
    summary: 'Aplikasi pengelolaan Inventaris dan pemantauan perpindahan Aset.',
    image: '/proyek/simpati.png',
    role: 'Frontend Developer',
    tags: ['HTML', 'Javascript', 'CSS', 'Google Apps Script', 'Google Spreadsheet'],
    highlights: ['Penggunaan platform Google Apps Script', 'CRUD'],
    demo: null,
    repo: null,
  },
  {
    slug: 'landingpage',
    title: 'Landing Page',
    summary: 'Website landing page perusahaan.',
    image: '/proyek/landing_page.png',
    role: 'Frontend Developer',
    tags: ['Astro.js', 'Directus', 'Bootstrap'],
    highlights: ['Penggunaan Headless CMS', 'Content Management'],
    demo: null,
    repo: null,
  },
  {
    slug: 'bot',
    title: 'Bot Pencatatan & To Do List WhatsApp',
    summary: 'Bot interaktif berbasis WhatsApp yang memudahkan pengguna mencatat daftar tugas (to-do list) melalui pesan teks yang otomatis tersimpan di Spreadsheet.',
    image: '/proyek/bot.png',
    tags: ['Javascript', 'Vercel', 'Fonnte (API WhatsApp Free)', 'Google Spreadsheet'],
    demo: null,
    repo: 'https://github.com/...',
  },
]

const featured = computed(() => projects.find((p) => p.featured))
const others = computed(() => projects.filter((p) => !p.featured))
</script>

<style scoped>
.title-name {
  font-family: 'Six Caps', sans-serif;
  font-weight: 400;
  font-size: 4rem;
  line-height: 90%;
  text-align: center;
  margin-bottom: 2.5rem;
}

.featured { display: grid; grid-template-columns: 1.2fr 1fr; gap: 28px; align-items: center; margin-bottom: 40px; }

.thumb-featured {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #f4f4f5; 
  border: 1px solid #e4e4e7;
  border-radius: 14px;
  padding: 12px; 
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 30px rgba(0,0,0,.12);
  overflow: hidden;
}

.featured-img {
  width: 100%;
  height: 100%;
  object-fit: contain; 
  border-radius: 8px;
}

.eyebrow { font-size: .75rem; letter-spacing: .08em; text-transform: uppercase; opacity: .7; }
.highlights { padding-left: 1.1rem; margin: 10px 0; }

.grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; }
.card { border-radius: 14px; overflow: hidden; background: #fff; color: #18181b; border: 1px solid #e5e5e5; transition: transform .2s, box-shadow .2s; }
.card:hover { transform: translateY(-4px); box-shadow: 0 10px 24px rgba(0,0,0,.15); }

.thumb {
  position: relative;
  aspect-ratio: 16 / 9;
  background: #f4f4f5;
  border-bottom: 1px solid #e4e4e7;
  padding: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.thumb img {
  width: 100%;
  height: 100%;
  object-fit: contain; 
  border-radius: 6px;
}

.badge-live { position: absolute; top: 10px; left: 10px; padding: 2px 10px; border-radius: 999px; background: #16a34a; color: #fff; font-size: .7rem; font-weight: 600; z-index: 2; }
.card-body { padding: 16px; display: flex; flex-direction: column; gap: 8px; }
.card-body h4 { margin: 0; font-size: 1rem; }
.card-body p { margin: 0; font-size: .85rem; opacity: .8; }

.tags { display: flex; flex-wrap: wrap; gap: 6px; }
.tag { font-size: .7rem; padding: 2px 9px; border-radius: 999px; background: rgba(24,24,27,.08); }
.links { display: flex; gap: 14px; margin-top: 4px; font-size: .85rem; }
.links a { color: inherit; font-weight: 600; text-decoration: none; }
.links a:hover { text-decoration: underline; }
.note { font-size: .8rem; opacity: .7; }

@media (max-width: 991px) {
  .featured, .grid { grid-template-columns: 1fr; }
}
</style>