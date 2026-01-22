<template>
  <header
    class="sticky top-0 z-50 w-full px-4 py-3 bg-[#1a4ea3] border-b-4 border-[#0a2a5a] shadow-lg"
  >
    <div class="max-w-7xl mx-auto flex justify-between items-center">
      <div
        class="text-2xl md:text-3xl font-black tracking-wider"
        style="font-family: 'Courier New', monospace"
      >
        <span class="text-[#FFD700] drop-shadow-[2px_2px_0_#0a2a5a]">Vcore</span>
        <span class="text-white">Portfolio</span>
      </div>

      <div class="md:hidden">
        <button
          type="button"
          class="w-10 h-10 flex items-center justify-center bg-[#f7941d] border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#8a4c0a] active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all"
          @click="isMenuOpen = !isMenuOpen"
        >
          <div class="relative w-6 h-6">
            <span
              :class="[
                'absolute left-0 w-6 h-[3px] bg-white transition-all',
                isMenuOpen ? 'rotate-45 top-3' : 'top-1',
              ]"
            ></span>
            <span
              :class="[
                'absolute left-0 w-6 h-[3px] bg-white transition-all',
                isMenuOpen ? 'opacity-0' : 'top-3',
              ]"
            ></span>
            <span
              :class="[
                'absolute left-0 w-6 h-[3px] bg-white transition-all',
                isMenuOpen ? '-rotate-45 top-3' : 'top-5',
              ]"
            ></span>
          </div>
        </button>
      </div>

      <nav class="hidden md:flex items-center space-x-2">
        <div
          class="flex items-center bg-white/10 backdrop-blur-sm border-2 border-white/20 px-1 py-1 rounded-lg"
        >
          <a
            v-for="item in Menu"
            :key="item.name"
            :href="item.href"
            @click.prevent="scrollToSection(item.href)"
            :class="[
              'relative px-4 py-2 text-sm font-bold tracking-wide transition-all duration-200 cursor-pointer',
              activeSection === item.href
                ? 'text-[#FFD700] bg-[#0a2a5a]'
                : 'text-white hover:text-[#4ade80] hover:bg-white/10',
            ]"
            style="font-family: 'Courier New', monospace"
          >
            {{ item.name }}
            <span
              v-if="activeSection === item.href"
              class="absolute -bottom-2 left-1/2 transform -translate-x-1/2 w-4 h-1 bg-[#4ade80]"
            ></span>
          </a>
        </div>

        <a
          href="https://wa.me/6281360681103"
          target="_blank"
          class="ml-3 px-5 py-2 bg-[#f7941d] text-white text-sm font-bold tracking-wide border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[2px] active:translate-y-[2px] transition-all text-center"
          style="font-family: 'Courier New', monospace"
        >
          CONTACT ME
        </a>
      </nav>
    </div>

    <div
      :class="[
        'fixed inset-x-0 top-[68px] md:hidden transition-all duration-300 z-[60]',
        isMenuOpen
          ? 'opacity-100 translate-y-0 pointer-events-auto'
          : 'opacity-0 -translate-y-4 pointer-events-none',
      ]"
    >
      <div
        class="mx-4 bg-[#1a4ea3] border-4 border-[#0a2a5a] shadow-[4px_4px_0_0_#0a2a5a]"
      >
        <div class="p-3 space-y-1">
          <a
            v-for="item in Menu"
            :key="item.name"
            :href="item.href"
            @click.prevent="scrollToSection(item.href)"
            :class="[
              'block px-4 py-3 text-sm font-bold tracking-wide border-l-4 transition-all cursor-pointer',
              activeSection === item.href
                ? 'text-[#FFD700] bg-[#0a2a5a] border-[#4ade80]'
                : 'text-white hover:text-[#4ade80] hover:bg-white/10 border-transparent',
            ]"
            style="font-family: 'Courier New', monospace"
          >
            {{ item.name }}
          </a>

          <a
            href="https://wa.me/6281360681103"
            target="_blank"
            rel="noopener noreferrer"
            @click="isMenuOpen = false"
            class="block w-full mt-2 px-4 py-3 bg-[#f7941d] text-white text-center font-bold tracking-wide border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all cursor-pointer"
            style="font-family: 'Courier New', monospace; position: relative; z-index: 70;"
          >
            CONTACT ME (WA)
          </a>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const Menu = ref([
  { name: "HOME", href: "#home" },
  { name: "ABOUT", href: "#about" },
  { name: "SKILLS", href: "#services" },
  { name: "EXPERIENCE", href: "#experience" },
  { name: "PROJECTS", href: "#projects" },
  { name: "CERTIFICATION", href: "#certificates" }, // Diubah dari #certificates ke #certificate
]);

const isMenuOpen = ref(false);
const activeSection = ref("#home");

const scrollToSection = (href) => {
  isMenuOpen.value = false;
  activeSection.value = href;
  const section = document.querySelector(href);
  if (section) {
    section.scrollIntoView({ behavior: "smooth" });
  }
};

const handleScroll = () => {
  const sections = Menu.value.map((item) => item.href);
  const scrollPosition = window.scrollY + 100;

  for (const sectionId of sections) {
    const section = document.querySelector(sectionId);
    if (section) {
      const sectionTop = section.offsetTop;
      const sectionBottom = sectionTop + section.offsetHeight;

      if (scrollPosition >= sectionTop && scrollPosition < sectionBottom) {
        activeSection.value = sectionId;
        break;
      }
    }
  }
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
  handleScroll();
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<style scoped>
@keyframes pixelPulse {
  0%, 100% { box-shadow: 3px 3px 0 0 #8a4c0a; }
  50% { box-shadow: 3px 3px 0 0 #f7941d; }
}

/* Memperbaiki selektor hover agar berfungsi pada tag <a> dan <button> */
a:hover, button:hover {
  animation: pixelPulse 1.5s infinite;
}

.pixel-text {
  image-rendering: pixelated;
  text-rendering: optimizeSpeed;
}
</style>