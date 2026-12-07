<template>
    <div class="about-section py-5">
        <h2 class="title-name" data-aos="fade-up">
            TENTANG SAYA
        </h2>

        <div class="row mt-4" data-aos="zoom-in">
            <div class="col-lg-8">
                <p class="pengantar-about">
                    Saya merupakan Web Developer yang berfokus pada pengembangan sisi Frontend menggunakan Vue.js dan JavaScript, dengan pengalaman merancang aplikasi internal guna menunjang efektivitas operasional perusahaan.
                    
                    <span v-if="isExpanded || !isMobileView">
                        Saya terbiasa menyederhanakan alur bisnis yang kompleks ke dalam antarmuka pengguna yang rapi dan fungsional, mencakup pengembangan fitur <em>real-time chat</em>, sistem manajemen inventaris, serta integrasi WhatsApp dan Telegram API. Dalam alur kerja pengembangan modern, saya juga memanfaatkan AI tools secara strategis untuk mempercepat proses <em>prototyping</em>, <em>debugging</em>, dan optimasi kode. Pemahaman saya juga didukung oleh latar belakang Teknik Komputer & Jaringan (TKJ), sehingga saya mampu menangani pengelolaan server Linux hingga proses <em>deployment</em> secara mandiri.
                    </span>
                </p>

                <button 
                    v-if="isMobileView" 
                    @click="toggleExpand" 
                    class="read-more-btn"
                >
                    {{ isExpanded ? 'Sembunyikan' : 'Baca Selengkapnya...' }}
                </button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isExpanded = ref(false)
const isMobileView = ref(false)

const checkScreenSize = () => {
    isMobileView.value = window.innerWidth < 992
}

onMounted(() => {
    checkScreenSize()
    window.addEventListener('resize', checkScreenSize)
})

onUnmounted(() => {
    window.removeEventListener('resize', checkScreenSize)
})

const toggleExpand = () => {
    isExpanded.value = !isExpanded.value
}
</script>

<style scoped>
.about-section {
    color: white !important;
}

.title-name {
    font-family: 'Six Caps', sans-serif;
    font-weight: 400;
    font-size: 4rem;
    line-height: 90%;
    margin-bottom: 2.5rem;
}

.pengantar-about {
    font-family: "Plus Jakarta Sans", sans-serif;
    font-size: 1.1rem;
    line-height: 1.7;
}

.read-more-btn {
    background: transparent;
    border: none;
    /* color: #38bdf8; */
    color: white;
    font-weight: 900;
    padding: 0;
    margin-top: 8px;
    cursor: pointer;
    font-size: 0.95rem;
    text-decoration: underline;
}

.read-more-btn:hover {
    color: #7dd3fc;
}
</style>