<template>
  <section class="min-h-screen flex items-center justify-center bg-gray-900 text-white">
    <div ref="hero" class="text-center">
      <h1 class="text-5xl font-bold mb-4 opacity-0">Welcome to Vue + GSAP</h1>
      <p class="text-lg opacity-0">Smooth animations with TailwindCSS & GSAP</p>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import gsap from 'gsap'

const hero = ref(null)

onMounted(() => {
  const tl = gsap.timeline()
  tl.to(hero.value.querySelector('h1'), {
    duration: 1,
    opacity: 1,
    y: 20,
    ease: 'power2.out'
  })
  .to(hero.value.querySelector('p'), {
    duration: 1,
    opacity: 1,
    y: 20,
    ease: 'power2.out'
  }, "-=0.5") // overlap with previous animation
})
</script>
