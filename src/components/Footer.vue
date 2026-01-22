<template>
  <footer class="bg-[#1a4ea3] border-t-4 border-[#0a2a5a] shadow-[0_-4px_12px_rgba(0,0,0,0.3)]">
    <div class="max-w-7xl mx-auto px-4 py-12">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- Brand Section -->
        <div class="space-y-4">
          <div class="text-2xl md:text-3xl font-black tracking-wider" style="font-family: 'Courier New', monospace;">
            <span class="text-[#FFD700] drop-shadow-[2px_2px_0_#0a2a5a]">Vcore</span>
            <span class="text-white">Portfolio</span>
          </div>
          <p class="text-blue-100/90 text-sm leading-relaxed" style="font-family: 'Courier New', monospace;">
            Crafting digital experiences with passion and precision.<br>
            Let's build something amazing together.
          </p>
          

        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="text-white font-bold mb-6 pb-2 border-b-2 border-[#FFD700]" style="font-family: 'Courier New', monospace;">QUICK LINKS</h3>
          <ul class="space-y-3">
            <li v-for="link in quickLinks" :key="link.name">
              <a 
                :href="link.href"
                @click.prevent="scrollToSection(link.href)"
                class="group flex items-center text-blue-100/90 hover:text-[#FFD700] text-sm transition-all duration-200 hover:translate-x-1"
                style="font-family: 'Courier New', monospace;"
              >
                <span class="w-3 h-[2px] bg-[#FFD700] mr-3 opacity-0 group-hover:opacity-100 transition-opacity"></span>
                {{ link.name }}
              </a>
            </li>
          </ul>
        </div>

        <!-- Services -->
        <div>
          <h3 class="text-white font-bold mb-6 pb-2 border-b-2 border-[#f7941d]" style="font-family: 'Courier New', monospace;">CAPABILITIES</h3>
          <ul class="space-y-3">
            <li v-for="service in services" :key="service">
              <span class="flex items-center text-blue-100/90 text-sm" style="font-family: 'Courier New', monospace;">
                <span class="w-2 h-2 bg-[#f7941d] mr-3"></span>
                {{ service }}
              </span>
            </li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div>
          <h3 class="text-white font-bold mb-6 pb-2 border-b-2 border-[#4ade80]" style="font-family: 'Courier New', monospace;">GET IN TOUCH</h3>
          <div class="space-y-4">
            <div 
              v-for="contact in contactInfo" 
              :key="contact.type"
              class="group"
            >
              <p class="text-xs text-blue-100/70 mb-1 uppercase tracking-wider" style="font-family: 'Courier New', monospace;">
                {{ contact.label }}
              </p>
              <a 
                :href="contact.href" 
                class="inline-block text-blue-100 hover:text-white text-sm transition-all duration-200 hover:translate-x-1 hover:underline hover:underline-offset-4 hover:decoration-[#FFD700]"
                style="font-family: 'Courier New', monospace;"
                :target="contact.type === 'email' ? '_self' : '_blank'"
              >
                {{ contact.value }}
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="mt-12 pt-8 border-t-2 border-[#0a2a5a]">
        <div class="flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0">
          <p class="text-sm text-blue-100/80" style="font-family: 'Courier New', monospace;">
            © {{ new Date().getFullYear() }} VcorePortfolio. All rights reserved.
          </p>
          <div class="flex items-center space-x-2">
            <span class="w-2 h-2 bg-[#4ade80] animate-pulse"></span>
            <p class="text-xs text-blue-100/60 tracking-wide" style="font-family: 'Courier New', monospace;">
              Made with Vue.js & Tailwind CSS
            </p>
          </div>
        </div>
      </div>

      <!-- Back to Top Button -->
      <button
        @click="scrollToTop"
        class="fixed bottom-6 right-6 w-12 h-12 flex items-center justify-center bg-[#f7941d] border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[2px] active:translate-y-[2px] transition-all z-40"
        style="font-family: 'Courier New', monospace;"
      >
        <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 10l7-7m0 0l7 7m-7-7v18" />
        </svg>
      </button>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue';

// Simple SVG icons (sama dengan yang di navbar)
const GithubIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path>
    </svg>
  `
};

const LinkedinIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path>
      <rect x="2" y="9" width="4" height="12"></rect>
      <circle cx="4" cy="4" r="2"></circle>
    </svg>
  `
};

const TwitterIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M23 3a10.9 10.9 0 0 1-3.14 1.53 4.48 4.48 0 0 0-7.86 3v1A10.66 10.66 0 0 1 3 4s-4 9 5 13a11.64 11.64 0 0 1-7 2c9 5 20 0 20-11.5a4.5 4.5 0 0 0-.08-.83A7.72 7.72 0 0 0 23 3z"></path>
    </svg>
  `
};

const socialLinks = ref([
  { name: 'GitHub', icon: GithubIcon, url: 'https://github.com' },
  { name: 'LinkedIn', icon: LinkedinIcon, url: 'https://linkedin.com' },
  { name: 'Twitter', icon: TwitterIcon, url: 'https://twitter.com' },
]);

const quickLinks = ref([
  { name: 'HOME', href: '#home' },
  { name: 'ABOUT', href: '#about' },
  { name: 'CAPABILITIES', href: '#services' },
  { name: 'EXPERIENCE', href: '#experience' },
  { name: 'PROJECTS', href: '#projects' },
  { name: 'CERTIFICATION', href: '#certificates' },
]);

const services = ref([
  'SYSTEM ANALYST',
  'WEB DESIGN',
  'DATA ANALYST & SCIENCE',
  'UI/UX DESIGN',
  'WEB DEVELOPMENT',
  'TECHNICAL WRITING'
]);

const contactInfo = ref([
  { 
    type: 'email', 
    label: 'EMAIL', 
    value: 'venesahutajulu@gmail.com',
  },
  { 
    type: 'phone', 
    label: 'PHONE', 
    value: '+62 813 6068 1103',
  },

]);

const scrollToSection = (href) => {
  const section = document.querySelector(href);
  if (section) {
    section.scrollIntoView({ behavior: 'smooth' });
  }
};

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
};
</script>

<style scoped>
/* Pixel animation untuk tombol social media */
@keyframes socialGlow {
  0%, 100% { 
    border-color: #1a4ea3;
    box-shadow: 2px 2px 0 0 #000;
  }
  50% { 
    border-color: #4ade80;
    box-shadow: 2px 2px 0 0 #4ade80;
  }
}

a:hover {
  animation: socialGlow 1.5s infinite;
}

/* Animasi untuk back to top button */
@keyframes float {
  0%, 100% { 
    transform: translateY(0);
  }
  50% { 
    transform: translateY(-5px);
  }
}

button:hover {
  animation: float 2s infinite;
}

/* Border pixel effect */
.border-pixel {
  border-style: solid;
  border-width: 2px;
  image-rendering: pixelated;
}
</style>