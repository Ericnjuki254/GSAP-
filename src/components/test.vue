<!-- eslint-disable vue/valid-template-root -->

<template>
  <div class="p-10">
    <div class="box w-20 h-20 bg-red-500"></div>
    <h1 class="title text-2xl mt-5 text-white">Original Text</h1>
  </div>

  <div class="min-h-screen bg-gray-900 text-white flex flex-col items-center justify-center space-y-96">
    <div class="h-96"></div> <!-- spacer before -->

    <div class="box w-32 h-32" style="background-color: purple;"></div>

    <div class="h-96"></div> <!-- spacer after -->
  </div>
</template>

<style>
body {
  background: #111;
}
</style>

<script setup>
import { onMounted } from "vue";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { TextPlugin } from "gsap/TextPlugin";

// Register the plugin
gsap.registerPlugin(ScrollTrigger, TextPlugin);

// Animate the .box when it enters the viewport
onMounted(() => {
  gsap.to(".box", {
    x: 300,
    backgroundColor: "blue",
    rotation: 360,
    duration: 2.5,
    scrollTrigger: ".box" // trigger animation when visible
  });
});

onMounted(() => {
  // Animate box movement
  gsap.to(".box", {
    x: 200,
    duration: 1.5,
    ease: "bounce.out"
  });

  // Animate text change
  gsap.to(".title", {
    duration: 2.5,
    text: "Hello from GSAP TextPlugin 🎉",
    delay: 1
  });
});
</script>

<script>
export default {
  name: "AppHeader"
}
</script>


