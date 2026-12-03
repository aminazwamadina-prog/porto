<template>
    <div class="d-flex justify-content-between align-items-center w-100">
        <div class="logo">
            <img src="/logo.png" alt="Aminazwa Madina" style="width: 50px; height: 50px;">
        </div>

        <div class="menu-navigation">
            <ul>
                <li v-for="(item, index) in menu" :key="item.nama" :class="{ active: activeSection === item.section }" data-aos="fade-down" :data-aos-delay="index * 100">
                    <a :href="`#${item.section}`" class="router-link">
                    {{ item.nama }}
                    </a>
                </li>
                <li class="download-item" data-aos="fade-down" :data-aos-delay="menu.length * 100"><a href="/cv_aminazwa.pdf" download="CV_Aminazwa_Madina.pdf" ><i class="bi bi-download icon-download"></i> Unduh CV</a></li>
            </ul>
            
        </div>
    </div>
</template>

<script setup>

const props = defineProps(['activeSection'])

const menu = [
    { nama: 'Tentang', route: '/tentang', section: 'second' },
    { nama: 'Keahlian', route: '/keahlian', section: 'third' },
    { nama: 'Proyek', route: '/proyek', section: 'fourth' },
    { nama: 'Kontak', route: '/kontak', section: 'fifth' }
]

</script>

<style scoped>
ul{
    list-style: none;
    display: flex;
    align-items: center;
    gap: 20px;
    margin: 0;
}

ul li{
    position: relative;
    cursor: pointer;
  transition: all 0.15s ease;
}

ul li a{
    text-decoration: none;
    color: black;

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

ul li:hover, li.active{
    transform: translateY(-2px);
}

ul li:hover::after, li.active::after{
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
</style>