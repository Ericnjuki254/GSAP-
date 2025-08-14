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
    scrollTrigger: {
		trigger: '.box',
		pin: true, // pin the trigger element while active
		start: 'top top', // when the top of the trigger hits the top of the viewport
		end: '+=500', // end after scrolling 500px beyond the start
		scrub: 1, // smooth scrubbing, takes 1 second to "catch up" to the scrollbar
		snap: {
			snapTo: 'labels', // snap to the closest label in the timeline
			duration: { min: 0.2, max: 3 }, // the snap animation should be at least 0.2 seconds, but no more than 3 seconds (determined by velocity)
			delay: 0.2, // wait 0.2 seconds from the last scroll event before doing the snapping
			ease: 'power1.inOut' // the ease of the snap animation ("power3" by default)
		} // trigger animation when visible
    }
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


