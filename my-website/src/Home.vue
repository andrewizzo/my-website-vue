<template>
    <section>
        <div>
            <Navbar/>
        </div>
        <div class="image-background-home flex flex-col items-center justify-center">
            <div>
                <span class="text-red">HELLO WORLD</span>
            </div>
            <div>
                <span>JUNIOR <span class="text-red">FRONT-END</span> DEVELOPER</span>
            </div>
        </div>
    </section>
</template>

<script setup lang="ts">
import Navbar from './components/Navbar.vue';


</script>

<style>
.text-red{
    color: #ff0000;
}
</style>