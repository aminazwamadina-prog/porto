<template>
    <div class="row align-items-center">
        <div class="col-sm-8" data-aos="fade-in">
            <span class="d-flex justify-content-end">[image]</span>
            <!-- <span class="d-flex justify-content-end">LEFT</span>
            <span class="d-flex justify-content-end">LEFT</span>
            <span class="d-flex justify-content-end">LEFT</span> -->
        </div>
        <div class="col-sm-4">
           <h2 class="title-name" data-aos="fade-up"> 
            <span>AMINAZWA</span>
             <span>MADINA</span>
            </h2>
            <p class="sub-title" data-aos="fade-down">Front-end & Application Developer</p>

            <div class="button-action">
                <button class="btn-icon btn-proyek" data-aos="fade-right">
                    <span class="text">Lihat Proyek</span>
                    <span class="icon"><i class="bi bi-arrow-right-short"></i></span>
                </button>
                <button class="btn-icon btn-hubungi" data-aos="fade-left">
                    <span class="text">Hubungi Saya</span>
                    <span class="icon"><i class="bi bi-telephone"></i></span>
                </button>
            </div>
        </div>
    </div>
</template>

<style scoped>
.title-name{
  font-family: "Six Caps", sans-serif;
  font-weight: 400;
  font-style: normal;
  font-size: 6rem;
  line-height: 90%;
  
}

.title-name span{
    display: block;
}

.sub-title{
  font-family: "Plus Jakarta Sans", sans-serif;
  font-optical-sizing: auto;
  font-weight: normal;
  font-style: normal;
  font-size: 1rem;
  word-spacing: 0.5rem;
}

.buttons {
  margin-top: 50px;
  text-align: center;
  border-radius:30px;
}

.button-action {
  display: flex;
  flex-wrap: wrap;
  align-items: stretch;      /* tinggi sama */
  gap: 10px;
}

.btn-icon {
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0;
  min-width: 180px;          /* lebar sama untuk kedua tombol */
  height: 44px;              /* tinggi pasti */
  padding: 0 20px;
  overflow: hidden;
  cursor: pointer;
  background: transparent;
  border: 1px solid #18181b;
  border-radius: 999px;
  font-family: inherit;
  font-size: 1rem;
  line-height: 1;
  color: #18181b;
  transition: gap 0.3s ease, transform 0.15s ease;
}

.btn-icon .text {
  white-space: nowrap;
}

.btn-icon .icon {
  display: inline-flex;
  align-items: center;
  max-width: 0;              /* tersembunyi, tidak memakan ruang */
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

/* .btn-hubungi{
    border: 1px solid black;
} */
</style>