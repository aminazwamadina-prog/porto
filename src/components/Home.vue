<template>
  <div class="page">
    <header class="navbar-wrap">
      <div class="container">
        <nav class="w-100 navbar">
          <Nav :active-section="activeSection" />
        </nav>
      </div>
    </header>

    <main>
      <section id="first" class="section first">
        <div class="container">
          <FirstSection />
        </div>
      </section>

      <section id="second" class="section second">
        <div class="container">
          <SecondSection />
        </div>
      </section>

      <section id="third" class="section third">
        <div class="container">
          <ThirdSection />
        </div>
      </section>  

      <section id="fourth" class="section fourth">
        <div class="container">
          <FourthSection />
        </div>
      </section>  

      <!-- <section id="fifth" class="section fifth">
        <div class="container">
          <FifthSection />
        </div>
      </section>   -->
    </main>

    <footer id="fifth" class="footer-wrap">
      <div class="container">
        <Footer />
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import FirstSection from './FirstSection.vue';
import SecondSection from './SecondSection.vue';
import ThirdSection from './ThirdSection.vue';
import FourthSection from './FourthSection.vue';
import FifthSection from './FifthSection.vue';
import Nav from './Nav.vue';
import Footer from './Footer.vue';

const activeSection = ref('first')
let observer = null

onMounted(() => {
  const sections = document.querySelectorAll('main section[id]')

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id
        }
      })
    },
    {
      rootMargin: '-80px 0px -45% 0px',
      threshold: 0.1,
    }
  )

  sections.forEach((sec) => observer.observe(sec))
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.page {
  --nav-h: 80px;
  --section-py: 96px;
}

.navbar {
  height: var(--nav-h);
  display: flex;
  align-items: center;
}

.navbar-wrap {
  position: sticky;
  top: 0;
  z-index: 1000;
  background-color: #ffffff;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.section {
  width: 100%;                              
  min-height: calc(100vh - var(--nav-h));
  padding: var(--section-py) 0;            
  display: flex;
  align-items: center;
}

.section > .container {
  width: 100%;                             
}

.first, .third, .fifth  { background-color: transparent; }
.second, .fourth { background-color: #890303; color: #fff; }

.footer-wrap {
  padding: 56px 0 24px;   
  background: #fff;   
  scroll-margin-top: var(--nav-h);
}

@media (max-width: 767px) {
  .page { --section-py: 56px; }
  .section { min-height: auto; }
}
</style>