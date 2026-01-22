<template>
  <section
    class="relative py-16 md:py-20 overflow-hidden bg-gradient-to-b from-[#1a4ea3] via-[#0f3460] to-[#0a2a5a]"
    id="services"
  >
    <!-- Pixel Pattern -->
    <div
      class="absolute inset-0 opacity-5"
      style="
        background-image: linear-gradient(
            90deg,
            rgba(255, 255, 255, 0.03) 1px,
            transparent 1px
          ),
          linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px);
        background-size: 20px 20px;
      "
    ></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-12" data-aos="fade-down">
        <h2
          class="text-3xl md:text-4xl lg:text-5xl font-black text-white mb-4 tracking-wider"
          style="
            font-family: 'Courier New', monospace;
            text-shadow: 3px 3px 0 #0a2a5a;
          "
        >
          MY
          <span
            class="text-[#FFD700] block"
            style="text-shadow: 3px 3px 0 #8a4c0a"
          >
            CAPABILITIES
          </span>
        </h2>
        <div class="w-24 h-1 bg-[#FFD700] mx-auto mb-4"></div>
        <p
          class="text-blue-50 text-base md:text-lg max-w-2xl mx-auto tracking-wide px-4"
          style="font-family: 'Courier New', monospace"
          data-aos="fade-up"
          data-aos-delay="100"
        >
          I provide specialized services in web and mobile development, ensuring
          high-quality digital solutions.
        </p>
      </div>

      <!-- Carousel Container -->
      <div class="relative">
        <!-- Scroll Buttons -->
        <button
          @click="scrollLeft"
          class="absolute left-0 top-1/2 -translate-y-1/2 -translate-x-4 md:-translate-x-6 z-20 w-10 h-10 md:w-12 md:h-12 bg-[#f7941d] border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[-1px] active:translate-y-[1px] transition-all duration-200 flex items-center justify-center"
          style="font-family: 'Courier New', monospace"
          :class="{ 'opacity-50 cursor-not-allowed': isAtStart }"
          :disabled="isAtStart"
        >
          <ChevronLeftIcon class="w-5 h-5 md:w-6 md:h-6 text-white" />
        </button>

        <button
          @click="scrollRight"
          class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-4 md:translate-x-6 z-20 w-10 h-10 md:w-12 md:h-12 bg-[#f7941d] border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200 flex items-center justify-center"
          style="font-family: 'Courier New', monospace"
          :class="{ 'opacity-50 cursor-not-allowed': isAtEnd }"
          :disabled="isAtEnd"
        >
          <ChevronRightIcon class="w-5 h-5 md:w-6 md:h-6 text-white" />
        </button>

        <!-- Carousel Track -->
        <div
          ref="carouselTrack"
          class="flex overflow-x-auto scrollbar-hide gap-4 md:gap-6 pb-4 px-1 snap-x snap-mandatory"
          @scroll="handleScroll"
        >
          <!-- Service Cards -->
          <div
            v-for="(service, index) in services"
            :key="service.id"
            data-aos="fade-up"
            :data-aos-delay="index * 100 + 200"
            class="group relative p-6 md:p-8 rounded-xl bg-[#0a2a5a] border-2 border-[#8a4c0a] shadow-[4px_4px_0_0_#000] hover:shadow-[6px_6px_0_0_#FFD700] hover:border-[#FFD700] transition-all duration-300 hover:-translate-y-1 flex-shrink-0 w-[280px] sm:w-[320px] md:w-[350px] snap-center"
            style="font-family: 'Courier New', monospace"
          >
            <!-- Pixel Corner Decorations -->
            <div
              class="absolute -top-2 -left-2 w-3 h-3 bg-[#4ade80] opacity-0 group-hover:opacity-100 transition-opacity duration-300"
            ></div>
            <div
              class="absolute -top-2 -right-2 w-3 h-3 bg-[#4ade80] opacity-0 group-hover:opacity-100 transition-opacity duration-300"
            ></div>
            <div
              class="absolute -bottom-2 -left-2 w-3 h-3 bg-[#4ade80] opacity-0 group-hover:opacity-100 transition-opacity duration-300"
            ></div>
            <div
              class="absolute -bottom-2 -right-2 w-3 h-3 bg-[#4ade80] opacity-0 group-hover:opacity-100 transition-opacity duration-300"
            ></div>

            <div class="relative z-10">
              <div
                class="flex items-center justify-center w-14 h-14 mb-4 md:mb-6 rounded-lg bg-[#1a4ea3] border-2 border-[#4ade80] group-hover:scale-110 group-hover:border-[#FFD700] transition-all duration-300 shadow-[2px_2px_0_0_#000]"
              >
                <component
                  :is="service.icon"
                  class="w-6 h-6 md:w-7 md:h-7 text-[#FFD700]"
                />
              </div>

              <h3
                class="text-lg md:text-xl font-bold text-white mb-2 md:mb-3 group-hover:text-[#FFD700] transition-colors duration-300 tracking-wide"
              >
                {{ service.name }}
              </h3>
              <p
                class="text-blue-100/80 leading-relaxed text-sm md:text-base tracking-wide"
              >
                {{ service.desc }}
              </p>
            </div>

            <!-- Pixel Arrow -->
            <div
              class="absolute bottom-4 right-4 opacity-0 group-hover:opacity-100 transform translate-x-2 group-hover:translate-x-0 transition-all duration-300"
            >
              <div
                class="w-6 h-6 bg-[#f7941d] border border-[#8a4c0a] shadow-[1px_1px_0_0_#000] flex items-center justify-center"
              >
                <ArrowRightIcon class="w-3 h-3 text-white" />
              </div>
            </div>
          </div>
        </div>

        <!-- Pixel Dots Indicator -->
        <div class="flex justify-center items-center gap-2 mt-8">
          <div
            v-for="(service, index) in services"
            :key="service.id"
            @click="scrollToIndex(index)"
            class="w-2 h-2 cursor-pointer transition-all duration-300 border border-[#8a4c0a]"
            :class="[
              activeIndex === index
                ? 'bg-[#FFD700] w-4 h-4 shadow-[1px_1px_0_0_#000]'
                : 'bg-[#4ade80]/30 hover:bg-[#4ade80]/70',
            ]"
          ></div>
        </div>
      </div>

      <!-- Action Button -->
      <div class="text-center mt-12" data-aos="fade-up" data-aos-delay="800">
        <button
          class="px-6 py-2.5 bg-[#f7941d] text-white text-sm font-bold tracking-wide border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200"
          style="font-family: 'Courier New', monospace"
          @click="scrollToSection('#contact')"
        >
          <span class="flex items-center justify-center gap-1">
            VIEW ALL SERVICES
            <ArrowRightIcon class="w-3.5 h-3.5" />
          </span>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import {
  CodeBracketIcon,
  ComputerDesktopIcon,
  DevicePhoneMobileIcon,
  DocumentTextIcon,
  EnvelopeIcon,
  PaintBrushIcon,
  ArrowRightIcon,
  ChevronLeftIcon,
  ChevronRightIcon,
} from "@heroicons/vue/24/solid";

const services = ref([
  {
    id: 1,
    icon: CodeBracketIcon,
    name: "System Analyst",
    desc: "Building responsive web applications with Vue.js, React, and Node.js.",
  },
  {
    id: 6,
    icon: ComputerDesktopIcon,
    name: "WEB DESIGN",
    desc: "Creating modern website layouts with responsive design.",
  },
  {
    id: 7,
    icon: CodeBracketIcon,
    name: "Data Analyst & Science",
    desc: "Building RESTful and GraphQL APIs with security.",
  },
  {
    id: 4,
    icon: PaintBrushIcon,
    name: "UI/UX DESIGN",
    desc: "Crafting intuitive interfaces using Figma and Adobe XD.",
  },

  {
    id: 6,
    icon: ComputerDesktopIcon,
    name: "WEB Development",
    desc: "Creating modern website layouts with responsive design.",
  },

  {
    id: 2,
    icon: DocumentTextIcon,
    name: "TECHNICAL WRITING",
    desc: "Creating clear documentation and technical articles for developers.",
  },
]);

// Carousel functionality
const carouselTrack = ref(null);
const isAtStart = ref(true);
const isAtEnd = ref(false);
const activeIndex = ref(0);

const scrollLeft = () => {
  if (carouselTrack.value) {
    const cardWidth =
      carouselTrack.value.querySelector(".snap-center").offsetWidth;
    const gap = 16;
    carouselTrack.value.scrollBy({
      left: -(cardWidth + gap),
      behavior: "smooth",
    });
  }
};

const scrollRight = () => {
  if (carouselTrack.value) {
    const cardWidth =
      carouselTrack.value.querySelector(".snap-center").offsetWidth;
    const gap = 16;
    carouselTrack.value.scrollBy({
      left: cardWidth + gap,
      behavior: "smooth",
    });
  }
};

const scrollToIndex = (index) => {
  if (carouselTrack.value) {
    const cardWidth =
      carouselTrack.value.querySelector(".snap-center").offsetWidth;
    const gap = 16;
    carouselTrack.value.scrollTo({
      left: index * (cardWidth + gap),
      behavior: "smooth",
    });
    activeIndex.value = index;
  }
};

const handleScroll = () => {
  if (!carouselTrack.value) return;

  const { scrollLeft, scrollWidth, clientWidth } = carouselTrack.value;

  isAtStart.value = scrollLeft === 0;
  isAtEnd.value = scrollLeft + clientWidth >= scrollWidth - 1;

  const cardWidth =
    carouselTrack.value.querySelector(".snap-center").offsetWidth;
  const gap = 16;
  const scrollPosition = scrollLeft;
  const newIndex = Math.round(scrollPosition / (cardWidth + gap));

  if (newIndex >= 0 && newIndex < services.value.length) {
    activeIndex.value = newIndex;
  }
};

// Scroll function
const scrollToSection = (href) => {
  const section = document.querySelector(href);
  if (section) {
    section.scrollIntoView({ behavior: "smooth" });
  }
};

onMounted(() => {
  setTimeout(handleScroll, 100);
});

window.addEventListener("resize", handleScroll);
onUnmounted(() => {
  window.removeEventListener("resize", handleScroll);
});
</script>

<style scoped>
/* CSS untuk menyembunyikan scrollbar */
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  scroll-behavior: smooth;
  cursor: grab;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.scrollbar-hide:active {
  cursor: grabbing;
}

/* Pixel Animation */
@keyframes pixelPulse {
  0%,
  100% {
    box-shadow: 3px 3px 0 0 #8a4c0a;
  }
  50% {
    box-shadow: 3px 3px 0 0 #ffad42;
  }
}

button:hover {
  animation: pixelPulse 1.5s infinite;
}

/* Card hover effect */
.group:hover {
  animation: cardFloat 0.3s ease-out;
}

@keyframes cardFloat {
  0% {
    transform: translateY(0);
  }
  100% {
    transform: translateY(-4px);
  }
}
</style>
