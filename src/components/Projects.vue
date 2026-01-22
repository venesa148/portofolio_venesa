<template>
  <section
    class="relative py-16 md:py-20 overflow-hidden bg-gradient-to-br from-[#1a4ea3] via-[#0f3460] to-[#0a2a5a]"
    id="projects"
  >
    <!-- Pixel Pattern -->
    <div
      class="absolute inset-0 opacity-10"
      style="
        background-image:
          linear-gradient(
            90deg,
            rgba(255, 255, 255, 0.05) 1px,
            transparent 1px
          ),
          linear-gradient(rgba(255, 255, 255, 0.05) 1px, transparent 1px);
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
          <span class="text-[#FFD700]" style="text-shadow: 3px 3px 0 #8a4c0a">
            PROJECTS
          </span>
        </h2>
        <div class="w-24 h-1 bg-[#FFD700] mx-auto mb-4"></div>
        <p
          class="text-blue-50 text-base md:text-lg max-w-2xl mx-auto tracking-wide px-4"
          style="font-family: 'Courier New', monospace"
        >
          A Collection of my recent work and creative solutions
        </p>
      </div>

      <!-- Projects Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="(project, index) in projects"
          :key="project.id"
          class="group relative bg-[#0a2a5a] rounded-xl border-2 border-[#8a4c0a] shadow-[4px_4px_0_0_#000] hover:shadow-[6px_6px_0_0_#FFD700] hover:border-[#FFD700] transition-all duration-300 hover:-translate-y-1 cursor-pointer"
          style="font-family: 'Courier New', monospace"
          data-aos="fade-up"
          :data-aos-delay="(index + 1) * 100"
          @click="openProjectModal(project)"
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

          <!-- Project Image -->
          <div class="relative overflow-hidden border-b-2 border-[#8a4c0a]">
            <img
              :src="project.image"
              :alt="project.title"
              class="w-full h-48 object-cover transform group-hover:scale-105 transition-transform duration-500"
            />
            <div
              class="absolute inset-0 bg-gradient-to-t from-[#0a2a5a] via-transparent to-transparent"
            ></div>
            <div class="absolute top-3 right-3">
              <span
                class="px-3 py-1 text-white text-xs font-bold rounded border border-[#FFD700] tracking-wide"
                :class="project.badgeColor"
                style="font-family: 'Courier New', monospace"
              >
                {{ project.category }}
              </span>
            </div>
          </div>

          <!-- Project Content -->
          <div class="p-5">
            <h3
              class="text-lg md:text-xl font-bold text-white mb-2 group-hover:text-[#FFD700] transition-colors duration-300 tracking-wide"
            >
              {{ project.title }}
            </h3>
            <p
              class="text-blue-100/80 text-sm leading-relaxed mb-4 tracking-wide"
            >
              {{ project.desc }}
            </p>
            
            <!-- Position in card -->
            <div class="mb-3" v-if="project.position">
              <span class="text-[#FFD700] text-xs font-bold tracking-wide">Position: </span>
              <span class="text-blue-100/80 text-xs tracking-wide">{{ project.position }}</span>
            </div>
            
            <div class="flex flex-wrap gap-1.5 mb-4">
              <span
                v-for="tech in project.technologies"
                :key="tech.name"
                class="px-2.5 py-1 border rounded text-xs font-bold tracking-wide"
                :class="tech.class"
                style="font-family: 'Courier New', monospace"
              >
                {{ tech.name }}
              </span>
            </div>
            <div class="flex gap-2">
              <a
                v-for="link in project.links"
                :key="link.name"
                :href="link.url"
                :class="link.class"
                class="flex items-center gap-1.5 px-3 py-1.5 rounded text-xs font-bold tracking-wide transition-all duration-200 hover:scale-105 border-2"
                style="font-family: 'Courier New', monospace"
                @click.stop
                target="_blank"
                :aria-label="`${link.name} for ${project.title}`"
              >
                <component :is="link.icon" class="w-3 h-3"></component>
                {{ link.name }}
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- Action Buttons -->
      <div class="text-center mt-12" data-aos="fade-up">
        <div class="inline-flex flex-col sm:flex-row gap-3 items-center">
          <button
            class="px-6 py-2.5 bg-[#f7941d] text-white text-sm font-bold tracking-wide border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200 flex items-center"
            style="font-family: 'Courier New', monospace"
            @click="viewAllProjects"
          >
            VIEW ALL PROJECTS
            <ArrowRightIcon class="w-3.5 h-3.5 ml-1.5" />
          </button>
        </div>
      </div>
    </div>

    <!-- Project Modal -->
    <Teleport to="body">
      <div
        v-if="selectedProject"
        class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/90 backdrop-blur-sm"
        @click.self="closeModal"
      >
        <div
          class="relative bg-[#0a2a5a] rounded-xl border-4 border-[#FFD700] shadow-[8px_8px_0_0_#8a4c0a] max-w-4xl w-full max-h-[90vh] overflow-y-auto"
          style="font-family: 'Courier New', monospace"
          role="dialog"
          aria-modal="true"
          :aria-labelledby="`modal-title-${selectedProject.id}`"
          @keydown.esc="closeModal"
        >
          <!-- Pixel Corners for Modal -->
          <div class="absolute -top-2 -left-2 w-4 h-4 bg-[#4ade80]"></div>
          <div class="absolute -top-2 -right-2 w-4 h-4 bg-[#4ade80]"></div>
          <div class="absolute -bottom-2 -left-2 w-4 h-4 bg-[#4ade80]"></div>
          <div class="absolute -bottom-2 -right-2 w-4 h-4 bg-[#4ade80]"></div>

          <!-- Close Button -->
          <button
            @click="closeModal"
            class="absolute top-3 right-3 z-10 p-1.5 bg-[#f7941d] border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#000] hover:bg-[#ffad42] active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200"
            aria-label="Close modal"
          >
            <XMarkIcon class="w-5 h-5 text-white" />
          </button>

          <!-- Carousel -->
          <div
            class="relative h-48 md:h-64 bg-[#1a4ea3] border-b-2 border-[#8a4c0a] overflow-hidden"
          >
            <div class="absolute inset-0 flex items-center justify-center p-4">
              <img
                :src="selectedProject.images?.[activeImage] || selectedProject.image"
                :alt="selectedProject.title"
                class="max-h-full max-w-full object-contain"
              />
            </div>

            <!-- Pixel Dots -->
            <div
              v-if="(selectedProject.images || [selectedProject.image]).length > 1"
              class="absolute bottom-3 left-1/2 transform -translate-x-1/2 flex gap-1.5"
            >
              <div
                v-for="(img, index) in (selectedProject.images || [selectedProject.image])"
                :key="index"
                class="w-2.5 h-2.5 border border-[#8a4c0a] cursor-pointer transition-all duration-200"
                :class="activeImage === index ? 'bg-[#FFD700] scale-110' : 'bg-[#4ade80]/30'"
                @click="activeImage = index"
                :aria-label="`Go to image ${index + 1}`"
              ></div>
            </div>
          </div>

          <!-- Modal Content -->
          <div class="p-5 md:p-6">
            <div class="flex flex-wrap items-center gap-3 mb-4">
              <h3 
                class="text-xl md:text-2xl font-bold text-white tracking-wide"
                :id="`modal-title-${selectedProject.id}`"
              >
                {{ selectedProject.title }}
              </h3>
              <span
                class="px-3 py-1 text-white text-xs font-bold rounded border border-[#FFD700] tracking-wide"
                :class="selectedProject.badgeColor"
              >
                {{ selectedProject.category }}
              </span>
            </div>

            <p class="text-blue-100/80 mb-5 tracking-wide leading-relaxed">
              {{ selectedProject.fullDesc || selectedProject.desc }}
            </p>

            <!-- POSITION IN GROUP PROJECT - SIMPLE VERSION -->
            <div class="mb-6" v-if="selectedProject.position">
              <h4 class="text-base md:text-lg font-bold text-white mb-2 tracking-wide">
                POSITION IN GROUP PROJECT
              </h4>
              <p class="text-blue-100/80 tracking-wide">
                {{ selectedProject.position }}
              </p>
            </div>

            <div class="mb-6">
              <h4
                class="text-base md:text-lg font-bold text-white mb-3 tracking-wide"
              >
                TECHNOLOGIES USED
              </h4>
              <div class="flex flex-wrap gap-1.5">
                <span
                  v-for="tech in selectedProject.technologies"
                  :key="tech.name"
                  class="px-3 py-1.5 border rounded text-xs font-bold tracking-wide"
                  :class="tech.class"
                >
                  {{ tech.name }}
                </span>
              </div>
            </div>

            <div class="mb-6">
              <h4
                class="text-base md:text-lg font-bold text-white mb-3 tracking-wide"
              >
                FEATURES
              </h4>
              <ul class="space-y-1.5 text-blue-100/80">
                <li
                  v-for="feature in selectedProject.features"
                  :key="feature"
                  class="flex items-start gap-2 text-sm tracking-wide"
                >
                  <CheckCircleIcon
                    class="w-4 h-4 text-[#4ade80] flex-shrink-0 mt-0.5"
                  />
                  <span>{{ feature }}</span>
                </li>
              </ul>
            </div>

            <div class="flex flex-wrap gap-3">
              <a
                v-for="link in selectedProject.links"
                :key="link.name"
                :href="link.url"
                :class="link.class"
                class="flex items-center gap-1.5 px-4 py-2 rounded text-xs font-bold tracking-wide border-2 hover:scale-105 transition-all duration-200"
                target="_blank"
                :aria-label="`${link.name} for ${selectedProject.title}`"
                rel="noopener noreferrer"
              >
                <component :is="link.icon" class="w-3.5 h-3.5"></component>
                {{ link.name }}
              </a>
            </div>
          </div>
        </div>
      </div>
    </Teleport>
  </section>
</template>

<script setup>
import {
  DocumentIcon,
  CodeBracketIcon,
  EyeIcon,
  ArrowRightIcon,
  ChatBubbleLeftRightIcon,
  XMarkIcon,
  CheckCircleIcon,
} from "@heroicons/vue/24/outline";
import { ref, onMounted, onUnmounted } from "vue";

const selectedProject = ref(null);
const activeImage = ref(0);

const openProjectModal = (project) => {
  if (!project) return;
  
  selectedProject.value = {
    ...project,
    fullDesc: project.fullDesc || 
      `${project.desc} This is a detailed description of the project including challenges faced and solutions implemented.`,
    features: project.features || [
      "Responsive design",
      "Modern UI/UX",
      "Performance optimized",
      "Cross-browser compatible",
    ],
    images: project.images || [project.image],
  };
  activeImage.value = 0;
  
  // Lock body scroll when modal is open
  document.body.style.overflow = 'hidden';
};

const closeModal = () => {
  selectedProject.value = null;
  activeImage.value = 0;
  
  // Restore body scroll
  document.body.style.overflow = '';
};

const scrollToSection = (sectionId) => {
  const section = document.querySelector(sectionId);
  if (section) {
    section.scrollIntoView({ 
      behavior: "smooth",
      block: "start"
    });
  }
};

const viewAllProjects = () => {
  // You can implement this function to show all projects
  // For now, we'll just scroll to the top of the projects section
  const projectsSection = document.querySelector('#projects');
  if (projectsSection) {
    projectsSection.scrollIntoView({ behavior: "smooth" });
  }
};

// Handle keyboard events for modal
const handleKeydown = (event) => {
  if (selectedProject.value) {
    if (event.key === 'Escape') {
      closeModal();
    }
    if (event.key === 'ArrowRight') {
      const images = selectedProject.value.images || [selectedProject.value.image];
      activeImage.value = (activeImage.value + 1) % images.length;
    }
    if (event.key === 'ArrowLeft') {
      const images = selectedProject.value.images || [selectedProject.value.image];
      activeImage.value = (activeImage.value - 1 + images.length) % images.length;
    }
  }
};

// Add event listener for keyboard navigation
onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});

const projects = ref([
  {
    id: 1,
    title: "Final Project 1",
    desc: "Website Development for SMP Negeri 1 Laguboti The main objective is to provide a structured information platform for the school",
    fullDesc:
      "Website Development for SMP Negeri 1 Laguboti. The main objective is to provide a structured information platform for the school to publish news, activities (OSIS league, scouts, extracurricular activities), and make it easier for the public to get information about the school's facilities and profile.",
    image: "/project/pa1.png",
    category: "Group Project - 2024",
    position: "System Analyst and UI/UX Designer",
    borderColor: "border-blue-500/20",
    badgeColor: "bg-[#f7941d]",
    technologies: [
      {
        name: "Laravel",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "JavaScript dan PHP",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "MySQL",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
            {
        name: "Figma",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
    ],
    links: [
      {
        name: "DEMO",
        url: "#",
        icon: EyeIcon,
        class: "bg-[#f7941d] border-[#8a4c0a] text-white hover:bg-[#ffad42]",
      },
      {
        name: "VIEW CODE",
        url: "#",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
      {
        name: "DOCUMENT",
        url: "https://drive.google.com/drive/folders/16WBZARwIeG6dg6_L3V8lKXN4ZhE7L9hK?usp=sharing",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
    ],
    features: [
      "Public pages contain school profiles, administrators, programs, galleries, news, and contacts integrated with Google Maps.",
      "Admin authentication (register with special code and login)",
      "Admin page for managing news, galleries, and teacher/employee data, equipped with a logout feature",
    ],
  },
  {
    id: 2,
    title: "Final Project 2",
    desc: "The development of a Violence Reporting Application for Women and Children named SIGAP (Sistem Informasi Gerak Anti-Pelecehan) aims to assist DPMDPPA in handling violence cases more effectively.",
    fullDesc:
      "The development of a Violence Reporting Application for Women and Children named SIGAP (Sistem Informasi Gerak Anti-Pelecehan) aims to assist the Dinas Pemberdayaan Masyarakat Desa, Perempuan dan Perlindungan Anak (DPMDPPA) in handling violence cases more effectively.This project is designed to provide a digital platform for victims or witnesses of violence to report incidents safely and quickly through two main platforms: a mobile application (Android) and a website.",
    image: "/project/pa2.png",
    category: "Group Project - 2025",
    position: "System Analyst and UI/UX Designer",
    borderColor: "border-blue-500/20",
    badgeColor: "bg-[#f7941d]",
    technologies: [
      {
        name: "Laravel (PHP)",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "Golang",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "Flutter (Dart)",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "MySQL",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
            {
        name: "Figma",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
    ],
    links: [
      {
        name: "DEMO",
        url: "https://pelitapena.d4trpl-itdel.id/",
        icon: EyeIcon,
        class: "bg-[#f7941d] border-[#8a4c0a] text-white hover:bg-[#ffad42]",
      },
      {
        name: "VIEW CODE",
        url: "#",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
            {
        name: "DOCUMENT",
        url: "https://drive.google.com/drive/folders/1WQeGLOP2AMoliZAz9RnhpzKCy0_KwLui?usp=sharing",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
    ],
    features: [
      "Fast and secure reporting with digital reports",
      "Automatic report status tracking monitoring and notification.",
      "Communication and appointments via live chat with officers and consultation schedule submission.",
      "Admin Dashboard management, report verification, data management, content, and emergency contacts.",
    ],
  },
  // id = 3
    {
    id: 3,
    title: "SPORT FOR LIFE – SPORTS FIELD INFORMATION SYSTEM & BOOKING SYSTEM",
    desc: "A role-based web platform for managing sports fields, products, and user access.",
    fullDesc:
      "Developed a role-based sports platform called 'Sport For Life' that allows users to explore sports fields and related information. The system supports three roles: Admin, Player/User, and Pengelola. Admin manages system access and data, Players can register and explore available sports facilities, while Pengelola accounts are added and managed by the Admin. The interface is designed to be simple, clear, and easy to use.",
    image: "/project/lapangan.png",
    category: "Personal Project - 2023",
    position: "Full Stack Developer",
    borderColor: "border-emerald-500/20",
    badgeColor: "bg-emerald-400 text-white",
    technologies: [
      {
        name: "Laravel",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "Figma",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "PHP",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "MySQL",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
    ],
    links: [
      {
        name: "DEMO",
        url: "https://pelitapena.d4trpl-itdel.id/",
        icon: EyeIcon,
        class: "bg-[#f7941d] border-[#8a4c0a] text-white hover:bg-[#ffad42]",
      },
      {
        name: "VIEW CODE",
        url: "#",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
            {
        name: "DOCUMENT",
        url: "https://drive.google.com/drive/folders/1w87WMyHwGTddZmp5q-XU8BKM0eApHf5j?usp=sharing",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
    ],
    features: [
      "View available sports fields",
      "Submit field booking requests ",
      "Manage booking data based on user roles",
      "Simple booking status information.",
    ],
  },
  // id = 4
  {
    id: 4,
    title: "VVEN SWEET & YOU – DESSERT WEBSITE",
    desc: "A modern dessert shop website showcasing products and brand identity",
    fullDesc:
      "Designed and developed a responsive dessert shop website for 'Vven Sweet & You' with a clean, sweet-themed visual identity. The website features a landing page, product showcase, navigation menu, call-to-action buttons, and user-friendly layout. Focused on enhancing brand presence, visual storytelling, and intuitive user experience for customers browsing desserts online.",
    image: "/project/vvensweet.png",
    category: "Personal Project - 2023",
    position: "UI/UX Designer and Front-End Developer",
    borderColor: "border-emerald-500/20",
    badgeColor: "bg-emerald-400 text-white",
    technologies: [
      {
        name: "HTML",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "CSS",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
      {
        name: "JavaScript",
        class: "bg-[#1a4ea3] border-[#FFD700] text-white",
      },
    ],
    links: [
      {
        name: "DEMO",
        url: "#",
        icon: EyeIcon,
        class: "bg-[#f7941d] border-[#8a4c0a] text-white hover:bg-[#ffad42]",
      },
      {
        name: "VIEW CODE",
        url: "#",
        class:
          "bg-[#0a2a5a] border-[#4ade80] text-[#4ade80] hover:bg-[#1a4ea3]",
      },
    ],
    features: [
      "Responsive layout for desktop and mobile screens",
      "Static navigation bar with section links",
      "Simple and clean UI design focused on readability",
    ],
  },
  // Add more projects as needed
]);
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

/* Smooth transitions */
img {
  transition: all 0.3s ease;
}

/* Modal animations */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: transform 0.3s ease;
}

.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  transform: scale(0.95);
}

/* Hide scrollbar for modal */
::-webkit-scrollbar {
  display: none;
}

.modal-content {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Focus styles for accessibility */
button:focus-visible,
a:focus-visible {
  outline: 2px solid #FFD700;
  outline-offset: 2px;
}

/* Responsive image handling */
@media (max-width: 640px) {
  .modal-content {
    max-height: 85vh;
  }
}
</style>