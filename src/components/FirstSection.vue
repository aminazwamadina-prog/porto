<template>
    <div class="row align-items-center hero-wrapper">
        <!-- Terminal -->
        <div class="col-lg-7 col-md-7 mb-4 mb-md-0" data-aos="fade-in">
            <div class="d-flex justify-content-center justify-content-md-end">
                <div class="code-window">
                    <div class="window-header">
                        <div class="window-dots">
                            <span class="dot red"></span>
                            <span class="dot yellow"></span>
                            <span class="dot green"></span>
                        </div>
                        <span class="window-title">developer.config.js</span>
                        <button class="copy-btn" @click="copyCode" :title="copied ? 'Tersalin!' : 'Salin kode'">
                            <i :class="copied ? 'bi bi-check2' : 'bi bi-clipboard'"></i>
                        </button>
                    </div>

                    <!-- Isi Kode -->
                    <div class="window-body">
                        <pre><code><span class="kw">const</span> <span class="var">developer</span> = {
  <span class="prop">name</span>: <span class="str">'Aminazwa Madina'</span>,
  <span class="prop">role</span>: <span class="str">'Frontend &amp; App Developer'</span>,
  <span class="prop">stack</span>: [<span class="str">'Vue 3'</span>, <span class="str">'JavaScript'</span>, <span class="str">'Python'</span>, <span class="str">'Linux'</span>],
  <span class="prop">currently</span>: <span class="str">'Building &amp; Deploying Web Solutions'</span>,
  <span class="prop">status</span>: <span class="str">'Available for work!'</span>
};

<span class="func">console</span>.<span class="method">log</span>(<span class="var">developer</span>.<span class="prop">status</span>);<span class="cursor">|</span></code></pre>
                    </div>
                </div>
            </div>
        </div>

        <div class="col-lg-5 col-md-5">
            <h2 class="title-name" data-aos="fade-up"> 
                <span>AMINAZWA</span>
                <span>MADINA</span>
            </h2>
            <p class="sub-title" data-aos="fade-down">Front-end & Application Developer</p>

            <div class="button-action">
                <a href="#fourth" class="btn-icon btn-proyek" data-aos="fade-right">
                    <span class="text">Lihat Proyek</span>
                    <span class="icon"><i class="bi bi-arrow-right-short"></i></span>
                </a>
                <a href="#fifth" class="btn-icon btn-hubungi" data-aos="fade-left">
                    <span class="text">Hubungi Saya</span>
                    <span class="icon"><i class="bi bi-telephone"></i></span>
                </a>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const copied = ref(false)

const rawCode = `const developer = {
  name: 'Aminazwa Madina',
  role: 'Frontend & App Developer',
  stack: ['Vue 3', 'JavaScript', 'Python', 'Linux'],
  focus: 'Clean UI & Operational Systems',
  status: 'Available for work!'
};`

const copyCode = async () => {
    try {
        await navigator.clipboard.writeText(rawCode)
        copied.value = true
        setTimeout(() => {
            copied.value = false
        }, 2000)
    } catch (err) {
        console.error('Gagal menyalin teks', err)
    }
}


</script>

<style scoped>
.code-window {
    width: 100%;
    max-width: 480px;
    background-color: #18181b;
    color: #e4e4e7;
    border-radius: 14px;
    border: 1px solid #27272a;
    box-shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.25);
    overflow: hidden;
    font-family: 'Fira Code', 'JetBrains Mono', monospace;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.code-window:hover {
    transform: translateY(-5px);
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.35);
}

.window-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    background-color: #09090b;
    border-bottom: 1px solid #27272a;
}

.window-dots {
    display: flex;
    gap: 7px;
}

.dot {
    width: 11px;
    height: 11px;
    border-radius: 50%;
}
.dot.red { background-color: #ef4444; }
.dot.yellow { background-color: #eab308; }
.dot.green { background-color: #22c55e; }

.window-title {
    font-size: 0.78rem;
    color: #a1a1aa;
    letter-spacing: 0.03em;
}

.copy-btn {
    background: transparent;
    border: none;
    color: #a1a1aa;
    cursor: pointer;
    font-size: 0.9rem;
    padding: 2px 6px;
    border-radius: 4px;
    transition: color 0.2s, background 0.2s;
}

.copy-btn:hover {
    color: #fff;
    background-color: #27272a;
}

.window-body {
    padding: 20px;
    font-size: 0.85rem;
    line-height: 1.65;
    overflow-x: auto;
}

.window-body pre {
    margin: 0;
}

.kw { color: #f87171; font-weight: 600; }     
.var { color: #fafafa; }                      
.prop { color: #a1a1aa; }                     
.str { color: #fca5a5; }                      
.func { color: #e4e4e7; }                     
.method { color: #f87171; }                   

.cursor {
    display: inline-block;
    color: #ef4444;
    font-weight: bold;
    animation: blink 1s step-end infinite;
}

@keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0; }
}

.title-name {
    font-family: "Six Caps", sans-serif;
    font-weight: 400;
    font-style: normal;
    font-size: 6rem;
    line-height: 90%;
    color: #18181b;
}

.title-name span {
    display: block;
}

.sub-title {
    font-family: "Plus Jakarta Sans", sans-serif;
    font-weight: normal;
    font-size: 1rem;
    word-spacing: 0.25rem;
    color: #3f3f46;
    margin-bottom: 20px;
}

.button-action {
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
    gap: 10px;
}

.btn-icon {
    box-sizing: border-box;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0;
    min-width: 170px;
    height: 44px;
    padding: 0 20px;
    overflow: hidden;
    cursor: pointer;
    background: transparent;
    border: 1px solid #18181b;
    border-radius: 999px;
    font-family: inherit;
    font-size: 0.95rem;
    line-height: 1;
    color: #18181b;
    text-decoration: none;
    transition: gap 0.3s ease, transform 0.15s ease;
}

.btn-icon .text {
    white-space: nowrap;
}

.btn-icon .icon {
    display: inline-flex;
    align-items: center;
    max-width: 0;
    opacity: 0;
    overflow: hidden;
    transform: translateX(-6px);
    transition: max-width 0.3s ease, opacity 0.3s ease, transform 0.3s ease;
}

.btn-icon .icon i {
    font-size: 1.1em;
    line-height: 1;
}

.btn-icon:hover {
    gap: 8px;
}

.btn-icon:hover .icon {
    max-width: 24px;
    opacity: 1;
    transform: translateX(0);
}

.btn-icon:active {
    transform: scale(0.97);
}

.btn-proyek {
    background-color: #18181b;
    border-color: #18181b;
    color: #fff;
}

.btn-hubungi {
    color: #18181b;
}

@media (max-width: 767px) {
    .title-name {
        font-size: 4.5rem;
    }
    .code-window {
        max-width: 100%;
    }
}
</style>