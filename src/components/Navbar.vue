<!-- eslint-disable vue/valid-template-root -->

<template>
  <nav
    ref="navbar"
    class="fixed top-6 left-1/2 -translate-x-1/2 bg-white/20 backdrop-blur-lg rounded-full  shadow-lg flex items-center justify-center transition-all duration-300 z-50"
    :class="isScrolled ? 'w-[80%] py-6' : 'w-[50%] py-6'"
  >
    <ul class="flex gap-6 text-white hover:text-pink-600 font-semibold">
      <li><a href="#">Home</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Services</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'

const isScrolled = ref(false)
const navbar = ref(null)

const handleScroll = () => {
  if (window.scrollY > 50 && !isScrolled.value) {
    isScrolled.value = true
    gsap.to(navbar.value, { width: '30%', duration: 0.5, ease: 'power2.out' })
  }
  else if (window.scrollY <= 50 && isScrolled.value) {
    isScrolled.value = false
    gsap.to(navbar.value, { width: '50%', duration: 0.5, ease: 'power2.out' })
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<script>
export default {
  name: "AppHeader"
}
</script>
