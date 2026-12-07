<template>
    <div class="navbar-wrapper d-flex justify-content-between align-items-center w-100">
        <div class="logo">
            <img src="/logo.png" alt="Aminazwa Madina" style="width: 50px; height: 50px;">
        </div>

        <button 
            class="hamburger-btn" 
            :class="{ 'is-open': isMenuOpen }" 
            @click="toggleMenu" 
            aria-label="Toggle Menu"
        >
            <span></span>
            <span></span>
            <span></span>
        </button>

        <div class="menu-navigation" :class="{ 'mobile-open': isMenuOpen }">
        <ul>
            <li 
                v-for="(item, index) in menu" 
                :key="item.nama" 
                :class="{ active: activeSection === item.section }" 
                :data-aos="isDesktop ? 'fade-down' : null" 
                :data-aos-delay="isDesktop ? index * 100 : 0"
                @click="closeMenu"
            >
                <a :href="`#${item.section}`" class="router-link">
                    {{ item.nama }}
                </a>
            </li>
            <li 
                class="download-item" 
                :data-aos="isDesktop ? 'fade-down' : null" 
                :data-aos-delay="isDesktop ? menu.length * 100 : 0"
                @click="closeMenu"
            >
                <a href="/cv_aminazwa.pdf" download="CV_Aminazwa_Madina.pdf">
                    <i class="bi bi-download icon-download"></i> Unduh CV
                </a>
            </li>
        </ul>
    </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps(['activeSection'])
const isMenuOpen = ref(false)

const toggleMenu = () => {
    isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
    isMenuOpen.value = false
}

const menu = [
    { nama: 'Tentang', route: '/tentang', section: 'second' },
    { nama: 'Keahlian', route: '/keahlian', section: 'third' },
    { nama: 'Proyek', route: '/proyek', section: 'fourth' },
    // { nama: 'Kontak', route: '/kontak', section: 'fifth' }
]
</script>

<style scoped>
.navbar-wrapper {
    position: relative;
}

ul {
    list-style: none;
    display: flex;
    align-items: center;
    gap: 20px;
    margin: 0;
    padding: 0;
}

ul li {
    position: relative;
    cursor: pointer;
    transition: all 0.15s ease;
}

ul li a {
    text-decoration: none;
    color: #18181B;
    font-weight: 500;
}

ul li::after {
    content: '';
    position: absolute;
    left: 0;
    bottom: -4px;
    width: 100%;
    height: 1.5px;
    background-color: #18181B;
    transform: scaleX(0);
    transform-origin: center; 
    transition: transform 0.3s cubic-bezier(0.25, 1, 0.5, 1);
}

ul li:hover, li.active {
    transform: translateY(-2px);
}

ul li:hover::after, li.active::after {
    transform: scaleX(1);
}

.icon-download {
    display: inline-block;
    animation: bounce-down 2s ease-in-out infinite;
}

@keyframes bounce-down {
    0%, 40%, 100% { transform: translateY(0); }
    15%           { transform: translateY(4px); }
    28%           { transform: translateY(-2px); }
}

.hamburger-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 28px;
    height: 20px;
    background: transparent;
    border: none;
    cursor: pointer;
    padding: 0;
    z-index: 1001;
}

.hamburger-btn span {
    display: block;
    width: 100%;
    height: 2px;
    background-color: #18181B;
    border-radius: 2px;
    transition: all 0.3s cubic-bezier(0.25, 1, 0.5, 1);
}

.hamburger-btn.is-open span:nth-child(1) {
    transform: translateY(9px) rotate(45deg);
}

.hamburger-btn.is-open span:nth-child(2) {
    opacity: 0;
}

.hamburger-btn.is-open span:nth-child(3) {
    transform: translateY(-9px) rotate(-45deg);
}

@media (max-width: 768px) {
    .hamburger-btn {
        display: flex;
    }

    .menu-navigation {
        position: absolute;
        top: calc(100% + 12px);
        left: 0;
        right: 0;
        background-color: #FFFFFF;
        border: 1px solid #E4E4E7;
        border-radius: 12px;
        box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08);
        padding: 20px;
        z-index: 1000;
        
        opacity: 0;
        visibility: hidden;
        transform: translateY(-10px);
        transition: all 0.25s cubic-bezier(0.25, 1, 0.5, 1);
    }

    .menu-navigation.mobile-open {
        opacity: 1;
        visibility: visible;
        transform: translateY(0);
    }

    .menu-navigation ul {
        flex-direction: column;
        align-items: flex-start;
        gap: 16px;
        width: 100%;
    }

    .menu-navigation ul li {
        width: 100%;
    }

    .menu-navigation ul li a {
        display: block;
        width: 100%;
        padding: 4px 0;
        font-size: 1rem;
    }

    .download-item {
        margin-top: 4px;
        padding-top: 12px;
        border-top: 1px solid #F4F4F5;
    }
}
</style>