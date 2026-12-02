<template>
    <div class="container">
        <nav class="w-100 navbar">
            <Nav />
        </nav>

        <main>
            CONTENT
            <section class="first">
                <FirstSection/>
            </section>
        </main>
    </div>
</template>

<script setup>
import FirstSection from './FirstSection.vue';
import Nav from './Nav.vue';
</script>

<style scoped>
.navbar{
    min-height: 80px;
    display: flex;
    align-items: center;
}
</style>