<template>
    <div class="bg-black ">
        <div class="flex flex-col">
            <div class="w-full flex flex-row items-center justify-between p-2">
                <div>
                    <span class="text-white">Andrea Izzo</span>
                </div>
                <div class="items-center gap-2 hidden lg:flex">
                    <a href="">
                        <span class="text-white">
                            About me
                        </span>
                    </a>
                    <a href="">
                        <span class="text-white">
                            Skills
                        </span>
                    </a>
                    <a href="">
                        <span class="text-white">
                            Projects
                        </span>
                    </a>
                    <a href="">
                        <span class="text-white">
                            Contact
                        </span>
                    </a>
                </div>
                <div class="flex lg:hidden">
                    <button class="pointer" @click="toggle()">
                        <img src="../assets/img/hamburger.png" alt="" class="w-8">
                    </button>
                </div>
            </div>
            <div v-if="isOpenDiv" class="flex flex-col w-full">
                <div class="hover-border p-2 w-full flex justify-center">
                    <a href="" class="hover-underline-animation left">
                        <span class="text-white">
                            About me
                        </span>
                    </a>
                </div>
                <div class="hover-border p-2 flex justify-center">
                    <a href="" class="hover-underline-animation left">
                        <span class="text-white">
                            Skills
                        </span>
                    </a>
                </div>
                <div class="hover-border p-2 flex justify-center">
                    <a href="" class="hover-underline-animation left">
                        <span class="text-white">
                            Projects
                        </span>
                    </a>
                </div>
                <div class="hover-border p-2 flex justify-center">
                    <a href="" class="hover-underline-animation left">
                        <span class="text-white">
                            Contact
                        </span>
                    </a>
                </div>
            </div>
        </div>

    </div>

</template>

<script setup lang="ts">
import { ref } from 'vue';

const isOpenDiv = ref(true)

const toggle = () => {
    isOpenDiv.value = !isOpenDiv.value
}
</script>

<style scoped>
.hover-border:hover{
    border: 2px solid #ff0000;
}

.hover-underline-animation {
    display: inline-block;
    position: relative;
}

.hover-underline-animation::after {
  content: '';
  position: absolute;
  width: 100%;
  transform: scaleX(0);
  height: 2px;
  bottom: 0;
  left: 0;
  background-color: #ff0000;
  transition: transform 0.25s ease-out;
}

.hover-underline-animation:hover::after {
  transform: scaleX(1);
}

.hover-underline-animation.left::after {
  transform-origin: bottom right;
}

.hover-underline-animation.left:hover::after {
  transform-origin: bottom left;
}
</style>