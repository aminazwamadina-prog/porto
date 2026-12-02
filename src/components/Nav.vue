<template>
    <div class="d-flex justify-content-between align-items-center w-100">
        <div class="logo">
            A
        </div>

        <div class="menu-navigation">
            <ul>
                <li v-for="item in menu" :key="item.nama">
                    <router-link :to="item.route" class="router-link">
                    {{ item.nama }}
                    </router-link>
                </li>
            </ul>
        </div>
    </div>
</template>

<script setup>
import { useRouter } from 'vue-router';

const menu = [
    { nama: 'Tentang', route: '/tentang' },
    { nama: 'Keahlian', route: '/keahlian' },
    { nama: 'Proyek', route: '/proyek' },
    { nama: 'Kontak', route: '/kontak' }
]

const router = useRouter()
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

ul li:hover{
    transform: translateY(-2px);
}

ul li:hover::after{
    transform: scaleX(1);
}
</style>