<template>
  <section
    class="relative py-16 md:py-20 overflow-hidden min-h-screen flex items-center bg-gradient-to-br from-[#1a4ea3] via-[#0f3460] to-[#0a2a5a]"
    id="about"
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

    <div
      class="w-full px-4 sm:px-6 md:px-8 lg:px-12 max-w-5xl lg:max-w-7xl mx-auto relative z-10"
    >
      <!-- Section Header -->
      <div class="text-center mb-12" data-aos="fade-down">
        <h4
          class="text-3xl md:text-4xl lg:text-5xl font-black text-white mb-4 tracking-wider"
          style="
            font-family: 'Courier New', monospace;
            text-shadow: 3px 3px 0 #0a2a5a;
          "
        >
          About Me
        </h4>
        <div class="w-24 h-1 bg-[#FFD700] mx-auto"></div>
      </div>

      <div class="grid lg:grid-cols-2 gap-8 xl:gap-12 items-center">
        <!-- Bagian Gambar -->
        <div
          class="lg:h-full flex justify-center lg:justify-start order-2 lg:order-1"
        >
          <div class="relative w-full max-w-md">
            <!-- Main Pixel Frame -->
            <div
              class="relative bg-[#0a2a5a] border-4 border-[#FFD700] shadow-[8px_8px_0_0_#8a4c0a] p-3"
              style="font-family: 'Courier New', monospace"
            >
              <!-- Pixel Corners -->
              <div class="absolute -top-2 -left-2 w-4 h-4 bg-[#4ade80]"></div>
              <div class="absolute -top-2 -right-2 w-4 h-4 bg-[#4ade80]"></div>
              <div
                class="absolute -bottom-2 -left-2 w-4 h-4 bg-[#4ade80]"
              ></div>
              <div
                class="absolute -bottom-2 -right-2 w-4 h-4 bg-[#4ade80]"
              ></div>

              <!-- Inner Border -->
              <div class="border-2 border-white/20 p-2">
                <div class="grid grid-cols-2 gap-3">
                  <div
                    v-for="image in aboutImage"
                    :key="image.id"
                    class="relative overflow-hidden border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#8a4c0a] hover:shadow-[4px_4px_0_0_#FFD700] hover:border-[#FFD700] transition-all duration-200"
                    :data-aos="image.animation"
                    :data-aos-delay="image.delay"
                  >
                    <img
                      :src="image.src"
                      :alt="image.alt"
                      class="w-full h-40 md:h-48 object-cover hover:scale-105 transition-transform duration-300"
                    />
                    <!-- Pixel Badge -->
                    <span
                      v-if="image.badge"
                      :class="`${image.badgeColor} text-xs font-bold text-white px-2 py-1 border border-white absolute bottom-2 left-2 tracking-wide`"
                      style="font-family: 'Courier New', monospace"
                    >
                      {{ image.badge }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Decorative Pixel Elements -->
            <div
              class="absolute -top-4 -right-4 w-6 h-6 bg-[#f7941d] animate-bounce"
            ></div>
            <div
              class="absolute -bottom-4 -left-4 w-5 h-5 bg-[#4ade80] animate-pulse"
            ></div>
          </div>
        </div>

        <!-- Bagian Teks -->
        <div class="order-1 lg:order-2 text-center lg:text-left">
          <!-- Description -->
          <div
            class="p-4 bg-white/5 backdrop-blur-sm border-2 border-white/10 rounded-lg shadow-[4px_4px_0_0_#000] mb-6"
            data-aos="fade-left"
          >
            <p
              class="text-gray-200 text-base leading-relaxed tracking-wide"
              style="font-family: 'Courier New', monospace"
            >
              I enjoy understanding problems, designing clear solutions, and
              turning them into reliable systems. I work primarily with
              JavaScript and Python, using frameworks such as laravel and Vue. I
              also use design tools like Figma and data tools including Pandas
              and SQL. Feel free to explore my projects.
            </p>
          </div>

          <!-- Skills Section Title -->
          <h3
            class="text-xl font-bold text-white mb-4 tracking-wide"
            style="
              font-family: 'Courier New', monospace;
              text-shadow: 2px 2px 0 #0a2a5a;
            "
            data-aos="fade-left"
            data-aos-delay="100"
          >
            Education
          </h3>

          <!-- Bagian Skills -->
          <div class="grid grid-cols-2 gap-3">
            <div
              v-for="skill in skills"
              :key="skill.id"
              class="bg-[#0a2a5a] border-2 border-white/10 p-3 rounded-lg hover:border-[#4ade80] hover:shadow-[3px_3px_0_0_#4ade80] transition-all duration-200"
              :data-aos="skill.animation || 'fade-left'"
              :data-aos-delay="skill.delay"
            >
              <div class="flex items-center gap-2 mb-2">
                <component
                  :is="skill.icon"
                  :class="`w-5 h-5 ${skill.iconColor}`"
                />
                <h4
                  class="text-white font-bold tracking-wide"
                  style="font-family: 'Courier New', monospace"
                >
                  {{ skill.title }}
                </h4>
              </div>
              <p
                class="text-gray-300 text-xs md:text-sm tracking-wide"
                style="font-family: 'Courier New', monospace"
              >
                {{ skill.desc }}
              </p>
            </div>
          </div>

          <!-- Penutup Skill -->
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import {
  CodeBracketIcon,
  CubeIcon,
  ServerIcon,
  PaintBrushIcon,
  ArrowRightIcon,
  AcademicCapIcon, // Icon untuk Kuliah
  BookOpenIcon, // Icon untuk Sekolah
} from "@heroicons/vue/16/solid";

// Import Gambar
const aboutImage = [
  {
    id: 1,
    src: "/About.jpeg",
    alt: "Venesa - Professional Photo 1",
    gradient: `bg-gradient-to-r from-blue-600 to-cyan-600`,
    badge: "PROFESIONAL",
    badgeColor: "bg-[#f7941d]",
    animation: "fade-right",
    delay: 200,
  },
  {
    id: 2,
    src: "/About2.jpeg",
    alt: "Venesa - Professional Photo 2",
    gradient: `bg-gradient-to-r from-blue-500 to-cyan-500`,
    badge: "CREATIVE",
    badgeColor: "bg-[#4ade80]",
    animation: "fade-left",
    delay: 300,
  },
  {
    id: 3,
    src: "/About3.jpeg",
    alt: "Venesa - Professional Photo 3",
    gradient: `bg-gradient-to-r from-blue-600 to-cyan-500`,
    badge: "DEVELOPER",
    badgeColor: "bg-[#FFD700]",
    animation: "fade-right",
    delay: 400,
  },
  {
    id: 4,
    src: "/About4.jpeg",
    alt: "Venesa - Professional Photo 4",
    gradient: `bg-gradient-to-r from-blue-600 to-cyan-600`,
    badge: "DESIGNER",
    badgeColor: "bg-[#1a4ea3]",
    animation: "fade-left",
    delay: 500,
  },
];

const skills = [
  {
    id: 1,
    icon: AcademicCapIcon,
    iconColor: "text-[#FFD700]",
    title: "UNIVERSITY",
    desc: `Institut Teknologi Del , Bachelor of Applied Software
Engineering Technology`,
    animation: "fade-left",
    delay: 250,
  },
  {
    id: 2,
    icon: BookOpenIcon,
    iconColor: "text-[#4ade80]",
    title: "SENIOR HIGH SCHOOL",
    desc: "SMA Negeri 1 Pangururan, Major MIPA (Matematika dan Ilmu Alam)",
    animation: "fade-left",
    delay: 350,
  },
];

// Scroll function
const scrollToSection = (href) => {
  const section = document.querySelector(href);
  if (section) {
    section.scrollIntoView({ behavior: "smooth" });
  }
};
</script>

<style scoped>
/* Pixel Animation */
@keyframes pixelFloat {
  0%,
  100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-5px);
  }
}

@keyframes pixelGlow {
  0%,
  100% {
    box-shadow: 3px 3px 0 0 #8a4c0a;
  }
  50% {
    box-shadow: 3px 3px 0 0 #ffad42;
  }
}

button:hover {
  animation: pixelGlow 1.5s infinite;
}

.animate-pixel-float {
  animation: pixelFloat 2s ease-in-out infinite;
}

/* Ensure images have pixelated effect on hover */
img {
  transition: all 0.3s ease;
}

img:hover {
  image-rendering: pixelated;
}
</style>
