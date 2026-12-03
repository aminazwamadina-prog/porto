<template>
  <div class="skills">
    <h2 class="title-name" data-aos="fade-down">TEKNOLOGI & KEAHLIAN</h2>

    <div class="skill-groups">
      <article v-for="g in groups" :key="g.title" class="skill-group">
        <h3 class="group-title" data-aos="flip-up">{{ g.title }}</h3>

        <ul class="tile-grid">
          <li v-for="s in g.items" :key="s.name" class="tile" :title="s.name" data-aos="zoom-in">
            <i :class="s.icon" class="tile-icon"></i>
            <span class="tile-name">{{ s.name }}</span>
            <span v-if="s.basic" class="tile-badge">Dasar</span>
          </li>
        </ul>
      </article>
    </div>
  </div>
</template>

<script setup>
const groups = [
  {
    title: 'Frontend Development',
    items: [
      { name: 'Vue.js 3', icon: 'devicon-vuejs-plain colored' },
      { name: 'JavaScript', icon: 'devicon-javascript-plain colored' },
      { name: 'TypeScript', icon: 'devicon-typescript-plain colored', basic: true },
      { name: 'React.js', icon: 'devicon-react-original colored', basic: true },
      { name: 'HTML5', icon: 'devicon-html5-plain colored' },
      { name: 'CSS3', icon: 'devicon-css3-plain colored' },
      { name: 'Bootstrap 5', icon: 'devicon-bootstrap-plain colored' },
    ],
  },
  {
    title: 'Backend, API & Automasi',
    items: [
      { name: 'REST API (Axios)', icon: 'devicon-axios-plain colored' },
      { name: 'WebSocket', icon: 'bi bi-arrow-left-right' },
      { name: 'Python', icon: 'devicon-python-plain colored', basic: true },
      { name: 'FastAPI', icon: 'devicon-fastapi-plain colored', basic: true },
      { name: 'PHP', icon: 'devicon-php-plain colored' },
      { name: 'Node.js', icon: 'devicon-nodejs-plain-wordmark colored' },
      { name: 'Apps Script', icon: 'devicon-googleappscript-plain colored' },
    ],
  },
  {
    title: 'Tools, Server & Deployment',
    items: [
      { name: 'Git', icon: 'devicon-git-plain colored' },
      { name: 'GitHub', icon: 'devicon-github-original' },
      { name: 'Vite', icon: 'devicon-vitejs-plain colored' },
      { name: 'Postman', icon: 'devicon-postman-plain colored' },
      { name: 'Ubuntu', icon: 'devicon-ubuntu-plain colored' },
      { name: 'Debian', icon: 'devicon-debian-plain colored' },
      { name: 'Apache2', icon: 'devicon-apache-plain colored' },
      { name: 'Vercel', icon: 'devicon-vercel-original' },
      { name: 'Netlify', icon: 'devicon-netlify-plain colored' },
    ],
  },
  {
    title: 'Databases & Storage',
    items: [
      { name: 'MongoDB', icon: 'devicon-mongodb-plain colored', basic: true },
      { name: 'MySQL', icon: 'devicon-mysql-original colored', basic: true },
      { name: 'PostgreSQL', icon: 'devicon-postgresql-plain colored', basic: true },
    ],
  },
]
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

.skill-groups {
  display: grid;
  grid-template-columns: repeat(3, 1fr);   /* tiga kategori berjajar */
  gap: 24px;
}

.skill-group {
  padding: 20px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.18);
}

.group-title {
  margin: 0 0 16px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  opacity: 0.8;
}

.tile-grid {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(92px, 1fr));
  gap: 10px;
}

.tile {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 14px 8px 10px;
  border-radius: 12px;
  background: #fff;
  color: #18181b;
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.tile:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 18px rgba(0, 0, 0, 0.25);
}

.tile-icon {
  font-size: 2rem;
  line-height: 1;
}

.tile-name {
  font-size: 0.75rem;
  font-weight: 600;
  line-height: 1.2;
}

.tile-badge {
  position: absolute;
  top: 6px;
  right: 6px;
  padding: 1px 6px;
  border-radius: 999px;
  background: #18181b;
  color: #fff;
  font-size: 0.6rem;
}

@media (max-width: 991px) {
  .skill-groups { grid-template-columns: 1fr; }
  .title-name { font-size: 3rem; }
}
</style>