<template>
    <div class="row align-items-center">
        <div class="col-sm-8 ">
            <span class="d-flex justify-content-end">LEFT</span>
            <span class="d-flex justify-content-end">LEFT</span>
            <span class="d-flex justify-content-end">LEFT</span>
            <span class="d-flex justify-content-end">LEFT</span>
        </div>
        <div class="col-sm-4">
           <h2 class="title-name"> AMINAZWA MADINA</h2>
            <p class="sub-title">Front-end & Application Developer</p>

            <div class="button-action">
                <button class="btn-icon btn-proyek">
                    <span class="icon"><i class="bi bi-arrow-right-short"></i></span>
                    <span class="text">Lihat Proyek</span>
                </button>
                <button class="btn-icon btn-hubungi">
                    <span class="icon"><i class="bi bi-telephone"></i></span>
                    <span class="text">Hubungi Saya</span>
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

.button-action{
    display: flex;
    gap: 10px;
}

.btn-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center; /* Memastikan teks pas di tengah saat normal */
    position: relative;
    overflow: hidden;
    cursor: pointer;
    background: transparent;
    border: 1px solid #18181B; /* Sesuaikan border tombol Anda */
    border-radius: 6px;       /* Sesuaikan lengkungan sudut */
    padding: 10px 20px;       /* Padding seimbang */
    font-family: inherit;
    font-size: 1rem;
    color: #18181B;
    transition: all 0.3s ease;
}

.btn-icon .icon {
    position: absolute;
    left: 14px;                 /* Posisi akhir ikon saat muncul di dalam tombol */
    opacity: 0;                 /* Disembunyikan total saat tidak hover */
    transform: translateX(-10px); /* Efek meluncur dari kiri */
    transition: opacity 0.3s ease, transform 0.3s cubic-bezier(0.25, 1, 0.5, 1);
}

.btn-icon .text {
    display: inline-block;
    transition: transform 0.3s cubic-bezier(0.25, 1, 0.5, 1);
}

/* Saat di-hover */
.btn-icon:hover .icon {
    opacity: 1;                 
    transform: translateX(0);    
}

.btn-icon:hover .text {
    transform: translateX(15px); 
}

.btn-icon:active {
    transform: scale(0.97);
}

.btn-proyek{
    background-color: black;
    color: white;
}

.btn-hubungi{
    border: 1px solid black;
}
</style>