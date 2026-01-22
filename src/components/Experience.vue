<template>
  <section class="relative py-16 md:py-20 overflow-hidden" id="experience">
    <!-- Background Image Nature.jpg -->
    <div class="absolute inset-0">
      <img
        src="/Nature.jpg"
        alt="Nature Background"
        class="w-full h-full object-cover"
      />
      <!-- Overlay gradient untuk meningkatkan readability -->
      <div
        class="absolute inset-0 bg-gradient-to-br from-[#1a4ea3]/90 via-[#0f3460]/80 to-[#0a2a5a]/70"
      ></div>
    </div>

    <!-- Pixel Pattern -->
    <div
      class="absolute inset-0 opacity-20"
      style="
        background-image: linear-gradient(
            90deg,
            rgba(255, 255, 255, 0.05) 1px,
            transparent 1px
          ),
          linear-gradient(rgba(255, 255, 255, 0.05) 1px, transparent 1px);
        background-size: 20px 20px;
      "
    ></div>

    <div class="relative z-10 w-full mx-auto px-4 sm:px-6 lg:px-12">
      <!-- Section Header -->
      <div class="text-center mb-12 md:mb-16" data-aos="fade-down">
        <h2
          class="text-3xl md:text-4xl lg:text-5xl font-black text-white mb-4 tracking-wider"
          style="
            font-family: 'Courier New', monospace;
            text-shadow: 3px 3px 0 #0a2a5a;
          "
        >
          <span class="text-[#FFD700]" style="text-shadow: 3px 3px 0 #8a4c0a">
            -
          </span>
          EXPERIENCE
        </h2>
        <div class="w-24 h-1 bg-[#FFD700] mx-auto mb-4"></div>
        <p
          class="text-blue-50 text-base md:text-lg max-w-2xl mx-auto tracking-wide px-4"
          style="font-family: 'Courier New', monospace"
        >
          Journey
        </p>
      </div>

      <!-- Experience Timeline -->
      <div class="w-full mx-auto" data-aos="fade-up">
        <div class="space-y-6 md:space-y-8 relative">
          <!-- Timeline Line -->
          <div
            class="absolute left-0 md:left-1/2 top-0 bottom-0 w-1 md:w-2 bg-gradient-to-b from-[#FFD700] via-[#4ade80] to-[#f7941d] transform md:-translate-x-1/2"
          ></div>

          <div
            v-for="exp in experience"
            :key="exp.id"
            class="relative group"
            data-aos="fade-up"
            :data-aos-delay="exp.id * 100"
          >
            <!-- Timeline Dot -->
            <div
              class="absolute left-[-8px] md:left-1/2 top-8 w-4 h-4 bg-[#FFD700] rounded-full border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#000] transform md:-translate-x-1/2 z-10"
            ></div>

            <div
              class="relative bg-[#0a2a5a]/95 backdrop-blur-sm rounded-xl md:rounded-2xl p-4 md:p-6 border-2 border-[#8a4c0a] shadow-[4px_4px_0_0_#000] hover:shadow-[6px_6px_0_0_#FFD700] hover:border-[#FFD700] transition-all duration-300 hover:-translate-y-1 ml-6 md:ml-0"
              style="font-family: 'Courier New', monospace"
            >
              <!-- Pixel Corners -->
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

              <div class="flex flex-col md:flex-row gap-6 items-start">
                <!-- Image Container -->
                <div
                  class="w-full md:w-1/3 overflow-hidden rounded-lg border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#000]"
                >
                  <img
                    :src="exp.image"
                    :alt="exp.company"
                    class="w-full h-40 md:h-48 object-cover transform group-hover:scale-105 transition-transform duration-500"
                  />
                </div>

                <!-- Content -->
                <div class="flex-1 w-full text-left">
                  <!-- Header -->
                  <div
                    class="flex flex-col lg:flex-row lg:items-center lg:justify-between mb-4 gap-3"
                  >
                    <div>
                      <h3
                        class="text-xl md:text-2xl font-bold text-white mb-1 tracking-wide"
                      >
                        {{ exp.position }}
                      </h3>
                      <div
                        class="flex items-center gap-2 text-[#4ade80] font-bold text-sm md:text-base tracking-wide"
                      >
                        <BuildingOfficeIcon class="w-4 h-4 md:w-5 md:h-5" />
                        {{ exp.company }}
                      </div>
                    </div>
                    <div>
                      <span
                        class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs md:text-sm font-bold border-2 shadow-[2px_2px_0_0_#000] tracking-wide"
                        :class="exp.badgeClass"
                        style="font-family: 'Courier New', monospace"
                      >
                        <CalendarIcon class="w-3 h-3 md:w-4 md:h-4" />
                        {{ exp.period }}
                      </span>
                    </div>
                  </div>

                  <!-- Description -->
                  <p
                    class="text-blue-100/80 leading-relaxed mb-4 md:mb-6 text-sm md:text-base tracking-wide"
                  >
                    {{ exp.desc }}
                  </p>

                  <!-- Technologies -->
                  <div class="flex flex-wrap gap-1.5 md:gap-2">
                    <span
                      v-for="tech in exp.technologies"
                      :key="tech"
                      class="px-2.5 py-1 bg-[#1a4ea3] border border-[#4ade80]/30 rounded text-blue-100 text-xs font-bold tracking-wide"
                      style="font-family: 'Courier New', monospace"
                    >
                      {{ tech }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Year Indicator for Mobile -->
            <div class="mt-2 md:hidden text-center">
              <span
                class="inline-block px-3 py-1 bg-[#f7941d] text-white text-xs font-bold rounded border border-[#8a4c0a] tracking-wide"
                style="font-family: 'Courier New', monospace"
              >
                {{ exp.period }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import {
  BuildingOfficeIcon,
  CalendarIcon,
  ArrowDownTrayIcon,
} from "@heroicons/vue/24/outline";

const experience = [
  {
    id: 1,
    position: "Matriculation Program for New Students 2024/2025",
    company: "Matriculation Committee",
    period: "August 2024",
    image:
      "/experience/matrikulasi.jpeg",
    desc: "Assisted over 65 new students in navigating campus systems and resources (e.g., Course Information System, e-Course, Zimbra)Provided IT support for courses and taught exel and Microsoft Office.",
    borderColor: "border-blue-500/20",
    badgeClass: "bg-[#1a4ea3] text-[#FFD700] border-[#FFD700]",
  },
  {
    id: 2,
    position: "Department of Science and Technology",
    company: "Event Division Staff",
    period: "2024 - Present",
    image:
      "/experience/diptek.png",
    desc: "Contributed to the planning and execution of scientific and technological initiatives aimed at enhancing students' academic growth, including workshops, tech talks, and collaborative innovation programs.",
    borderColor: "border-blue-500/20",
    badgeClass: "bg-[#1a4ea3] text-[#FFD700] border-[#FFD700]",
  },
  {
    id: 3,
    position: "Committee Member DEL Mathematics and Sciences Competition (DMSC) 2024",
    company: "Committee Member",
    period: "October 2024",
    image:
      "/experience/dmsc.jpeg",
    desc: "Started career in web development, working on various projects to build foundational skills in full-stack development.",
    borderColor: "border-blue-500/20",
    badgeClass: "bg-[#1a4ea3] text-[#FFD700] border-[#FFD700]",
  },

  {
    id: 4,
    position: "Inauguration and Graduation Events Division",
    company: "Committee Member",
    period: "September 2025",
    image:
      "/experience/wisuda.jpeg",
    desc: "Act as a committee in planning, coordinating, and implementing inauguration and graduation ceremonies to ensure the event runs smoothly and orderly.",
    borderColor: "border-blue-500/20",
    badgeClass: "bg-[#1a4ea3] text-[#FFD700] border-[#FFD700]",
  },

    {
    id: 5,
    position: "IT Del x Singapore Institute of Technology (SIT): Social Innovation Project ",
    company: "Member",
    period: "December 2025",
    image:
      "/experience/SIT1.jpeg",
    desc: "Participate in the Social Innovation Project by conducting observations, mentoring, and simple analysis of MSMEs to support the empowerment of women's businesses and improve financial literacy and administration.",
    borderColor: "border-blue-500/20",
    badgeClass: "bg-[#1a4ea3] text-[#FFD700] border-[#FFD700]",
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

/* Timeline Responsive */
@media (min-width: 768px) {
  .group:nth-child(odd) > div {
    margin-right: 50%;
    margin-left: 0;
  }

  .group:nth-child(even) > div {
    margin-left: 50%;
    margin-right: 0;
  }

  .group:nth-child(odd) .absolute.left-1\/2 {
    left: 0;
    transform: translateX(-50%);
  }
}

/* Card hover effect */
.group:hover > div {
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

/* Smooth image transition */
img {
  transition: all 0.3s ease;
}

/* Background image optimization */
.bg-image-container {
  position: relative;
}

.bg-image-container img {
  filter: brightness(0.7);
}
</style>
