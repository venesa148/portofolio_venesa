<template>
  <section class="relative py-16 md:py-20 overflow-hidden" id="certificates">
    <!-- Background Image -->
    <div class="absolute inset-0">
      <img src="/sea.jpg" alt="Background" class="w-full h-full object-cover" />
      <div
        class="absolute inset-0 bg-gradient-to-br from-[#1a4ea3]/70 via-[#0f3460]/60 to-[#0a2a5a]/50"
      ></div>
    </div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-12" data-aos="fade-up">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">
          My
          <span class="text-[#FFD700]" style="text-shadow: 2px 2px 0 #8a4c0a">
            Certifications
          </span>
        </h2>
        <p class="text-blue-100 text-lg max-w-2xl mx-auto">
          Professional certifications and achievements that validate my
          expertise
        </p>
      </div>

      <!-- Certificates Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-8">
        <!-- Certificate Card -->
        <div
          v-for="cert in paginatedCertificates"
          :key="cert.id"
          data-aos="fade-up"
          :data-aos-delay="cert.id * 100"
          class="group relative bg-[#0a2a5a]/80 backdrop-blur-sm rounded-lg border border-[#8a4c0a] overflow-hidden hover:border-[#FFD700] transition-all duration-300 font-mono hover:shadow-lg hover:shadow-[#FFD700]/20"
        >
          <!-- Certificate Image -->
          <div class="relative h-48 overflow-hidden border-b border-[#8a4c0a]">
            <img
              :src="cert.image"
              :alt="cert.title"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              loading="lazy"
            />
            <!-- Gradient Overlay -->
            <div
              class="absolute inset-0 bg-gradient-to-t from-[#0a2a5a]/80 via-transparent to-transparent"
            ></div>

            <!-- Issuer Badge -->
            <div class="absolute top-3 left-3 z-10">
              <div
                class="flex items-center gap-2 px-3 py-1.5 bg-[#0a2a5a]/90 backdrop-blur-sm rounded-full border border-[#FFD700]"
              >
                <component
                  :is="cert.icon"
                  class="w-4 h-4"
                  :class="cert.iconColor"
                />
                <span class="text-white text-xs font-bold">
                  {{ cert.issuerShort }}</span
                >
              </div>
            </div>

            <!-- View Button Overlay -->
            <div
              class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity duration-300 bg-black/40"
            >
              <button
                @click="viewCertificate(cert)"
                class="flex items-center gap-2 px-4 py-2 bg-[#f7941d] text-white font-semibold rounded border border-[#8a4c0a] hover:bg-[#ffad42] transition-all duration-200"
              >
                <EyeIcon class="w-4 h-4" />
                View Certificate
              </button>
            </div>
          </div>

          <!-- Certificate Content -->
          <div class="p-5">
            <!-- Title and Date -->
            <div class="mb-4">
              <h3
                class="text-lg font-bold text-white mb-2 group-hover:text-[#FFD700] transition-colors duration-300 line-clamp-2"
              >
                {{ cert.title }}
              </h3>
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-2 text-[#4ade80] text-sm">
                  <CalendarIcon class="w-4 h-4" />
                  {{ cert.date }}
                </div>
                <span class="text-xs text-blue-300/70 font-mono">{{
                  cert.credentialId
                }}</span>
              </div>
            </div>

            <!-- Description -->
            <p
              class="text-blue-100/80 text-sm leading-relaxed mb-4 line-clamp-3"
            >
              {{ cert.description }}
            </p>

            <!-- Skills/Tags -->
            <div class="flex flex-wrap gap-2 mb-4">
              <span
                v-for="skill in cert.skills.slice(0, 3)"
                :key="skill"
                class="px-2 py-1 bg-[#1a4ea3] border border-[#4ade80]/30 rounded text-blue-100 text-xs hover:bg-[#0f3460] transition-colors duration-200"
              >
                {{ skill }}
              </span>
              <span
                v-if="cert.skills.length > 3"
                class="px-2 py-1 bg-[#0a2a5a] border border-[#8a4c0a] rounded text-blue-300 text-xs"
              >
                +{{ cert.skills.length - 3 }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Pagination -->
      <div
        v-if="totalPages > 1"
        class="flex items-center justify-center gap-2 mb-8"
        data-aos="fade-up"
      >
        <!-- Previous Button -->
        <button
          @click="prevPage"
          :disabled="currentPage === 1"
          :class="[
            'px-4 py-2 rounded-lg border transition-all duration-200 flex items-center gap-2 text-sm',
            currentPage === 1
              ? 'border-gray-700 text-gray-500 cursor-not-allowed'
              : 'border-[#4ade80] text-blue-100 hover:bg-[#1a4ea3] hover:scale-105',
          ]"
        >
          <ChevronLeftIcon class="w-4 h-4" />
          Prev
        </button>

        <!-- Page Numbers -->
        <div class="flex items-center gap-1">
          <button
            v-for="page in visiblePages"
            :key="page"
            @click="currentPage = page"
            :class="[
              'w-8 h-8 rounded border transition-all duration-200 text-sm font-medium',
              currentPage === page
                ? 'bg-[#f7941d] border-[#8a4c0a] text-white scale-110'
                : 'border-[#4ade80]/50 text-blue-100 hover:bg-[#1a4ea3] hover:scale-105',
            ]"
          >
            {{ page }}
          </button>

          <!-- Ellipsis for many pages -->
          <span v-if="showStartEllipsis" class="px-2 text-blue-300">...</span>
          <span v-if="showEndEllipsis" class="px-2 text-blue-300">...</span>
        </div>

        <!-- Next Button -->
        <button
          @click="nextPage"
          :disabled="currentPage === totalPages"
          :class="[
            'px-4 py-2 rounded-lg border transition-all duration-200 flex items-center gap-2 text-sm',
            currentPage === totalPages
              ? 'border-gray-700 text-gray-500 cursor-not-allowed'
              : 'border-[#4ade80] text-blue-100 hover:bg-[#1a4ea3] hover:scale-105',
          ]"
        >
          Next
          <ChevronRightIcon class="w-4 h-4" />
        </button>
      </div>

      <!-- Page Info -->
      <div
        v-if="filteredCertificates.length > itemsPerPage"
        class="text-center mb-6 text-blue-300/70 text-sm"
        data-aos="fade-up"
      >
        Showing {{ startIndex + 1 }}-{{
          Math.min(endIndex, filteredCertificates.length)
        }}
        of {{ filteredCertificates.length }} certificates
      </div>
    </div>

    <!-- Certificate Modal -->
    <div
      v-if="selectedCertificate"
      class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm animate-fadeIn"
      @click.self="closeModal"
    >
      <div
        class="relative bg-[#0a2a5a] rounded-xl border border-[#FFD700] max-w-6xl w-full max-h-[90vh] overflow-y-auto font-mono animate-slideUp"
      >
        <!-- Close Button -->
        <button
          @click="closeModal"
          class="absolute top-4 right-4 z-10 p-2 rounded-full bg-[#1a4ea3] hover:bg-[#f7941d] transition-all duration-200 border border-[#FFD700] hover:rotate-90 hover:scale-110"
        >
          <XMarkIcon class="w-5 h-5 text-white" />
        </button>

        <!-- Modal Content -->
        <div class="p-6 md:p-8">
          <!-- Certificate Preview -->
          <div class="mb-8">
            <div
              class="relative rounded-lg border-2 border-[#FFD700] overflow-hidden bg-gradient-to-br from-[#1a4ea3] to-[#0a2a5a]"
            >
              <img
                :src="selectedCertificate.image"
                :alt="selectedCertificate.title"
                class="w-full h-auto max-h-[500px] object-contain"
                loading="eager"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-[#0a2a5a]/30 to-transparent pointer-events-none"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from "vue";
import {
  AcademicCapIcon,
  CodeBracketIcon,
  ServerIcon,
  CloudIcon,
  PaintBrushIcon,
  ShieldCheckIcon,
  CalendarIcon,
  EyeIcon,
  ArrowRightIcon,
  XMarkIcon,
  BeakerIcon,
  ChevronLeftIcon,
  ChevronRightIcon,
} from "@heroicons/vue/24/outline";

// Categories for filtering
const categories = ref([
  "All",
  "Development",
  "Cloud",
  "Security",
  "Design",
  "Data Science",
]);
const activeCategory = ref("All");

// Pagination
const currentPage = ref(1);
const itemsPerPage = ref(6);

// Certificates data with images
const certificates = ref([
  {
    id: 1,
    title: "Semifinalist of SFT 2025",
    issuerShort: "SAMSUNG",
    date: "Oktober 2025",
    skills: ["Competition"],
    image: "public/certificates/satu_SFT_semifinal.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 2,
    title: " SIT x IT Del (OSIP/CLASIC)",
    issuerShort: "ITDel X SIT",
    date: "Desember 2025",
    skills: ["Social Inovation Project"],
    image: "public/certificates/dua_OSIP.jpeg", // Ganti dengan path gambar Anda
  },
  {
    id: 3,
    title: "Competition Programing",
    issuerShort: "FIND IT UGM",
    date: "Mei 2024",
    skills: ["Competition"],
    image: "public/certificates/tiga_fint_it_ugm.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 4,
    title: "English 1 Teaching Assistant",
    issuerShort: "ITDel",
    date: "September 2023",
    skills: ["Teaching Assistant"],
    image: "public/certificates/empat_asdos_english.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 5,
    title: "Completion Taks AI Application",
    issuerShort: "SAMSUNG",
    date: "July 2023",
    skills: ["Completion Taks"],
    image: "/certificates/lima_completion_ai_amplication_taks.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 6,
    title: "Completion Taks Desain Thingking",
    issuerShort: "SAMSUNG",
    date: "May 2023",
    skills: ["Completion Taks"],
    image: "/certificates/enam_desain thingking.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 7,
    title: "Assistant Matriculation",
    issuerShort: "ITDel",
    date: "May 2023",
    skills: ["Matriculation"],
    image: "/certificates/tujuh_matrikulasi.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 8,
    title: "Comitte DMSC",
    issuerShort: "ITDEl",
    date: "May 2023",
    skills: ["Committe"],
    image: "/certificates/lapan_dmsc.jpg", // Ganti dengan path gambar Anda
  },

  {
    id: 9,
    title: "Workshop Media Cloud",
    issuerShort: "Media Cloud",
    date: "May 2023",
    platform: "Coursera",
    skills: ["Workshop"],
    image: "/certificates/sembilan_mesia_cloud.jpg", // Ganti dengan path gambar Anda
  },

  {
    id: 10,
    title: "Completion Taks AI",
    issuerShort: "HUAWEI",
    date: "May 2023",
    platform: "Coursera",
    skills: ["Completion Taks"],
    image: "/certificates/sepuluh_huawe_ai.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 11,
    title: "Completion Taks Datacom",
    issuerShort: "HUAWEI",
    date: "May 2023",
    skills: ["Completion Taks"],
    image: "/certificates/seblesai_huawe_datakom.jpg", // Ganti dengan path gambar Anda
  },

  {
    id: 12,
    title: "Completion Taks Huawei",
    issuerShort: "Meta",
    date: "May 2023",
    skills: ["Completion Taks"],
    image: "/certificates/duabelas_huawe_security.jpg", // Ganti dengan path gambar Anda
  },
  {
    id: 13,
    title: "Completion Taks Management Project",
    issuerShort: "Dicoding",
    date: "May 2023",
    skills: ["Completion Taks"],
    image: "/certificates/tigabelas_dicoding.jpg", // Ganti dengan path gambar Anda
  },

  {
    id: 14,
    title: "Completion Taks JavaScript Advance",
    issuerShort: "HackerRAnk",
    date: "May 2023",
    skills: ["Completion Taks"],
    image: "/certificates/empatbelas_hackerank.jpg", // Ganti dengan path gambar Anda
  },

  {
    id: 15,
    title: "Completion Taks Intro Data Science",
    issuerShort: "Komdigi",
    date: "May 2023",
    skills: ["Completion Taks"],
    image: "/certificates/limabelas_komdigi.jpg", // Ganti dengan path gambar Anda
  },
]);

// Filter certificates based on active category
const filteredCertificates = computed(() => {
  if (activeCategory.value === "All") {
    return certificates.value;
  }
  return certificates.value.filter(
    (cert) => cert.category === activeCategory.value,
  );
});

// Pagination calculations
const totalPages = computed(() => {
  return Math.ceil(filteredCertificates.value.length / itemsPerPage.value);
});

const startIndex = computed(() => {
  return (currentPage.value - 1) * itemsPerPage.value;
});

const endIndex = computed(() => {
  return startIndex.value + itemsPerPage.value;
});

const paginatedCertificates = computed(() => {
  return filteredCertificates.value.slice(startIndex.value, endIndex.value);
});

// Pagination navigation
const prevPage = () => {
  if (currentPage.value > 1) {
    currentPage.value--;
  }
};

const nextPage = () => {
  if (currentPage.value < totalPages.value) {
    currentPage.value++;
  }
};

// Pagination UI helpers
const maxVisiblePages = 5;
const visiblePages = computed(() => {
  const pages = [];
  let start = Math.max(1, currentPage.value - Math.floor(maxVisiblePages / 2));
  let end = Math.min(totalPages.value, start + maxVisiblePages - 1);

  // Adjust start if we're near the end
  if (end - start + 1 < maxVisiblePages) {
    start = Math.max(1, end - maxVisiblePages + 1);
  }

  for (let i = start; i <= end; i++) {
    pages.push(i);
  }

  return pages;
});

const showStartEllipsis = computed(() => {
  return visiblePages.value[0] > 2;
});

const showEndEllipsis = computed(() => {
  return (
    visiblePages.value[visiblePages.value.length - 1] < totalPages.value - 1
  );
});

// Modal state
const selectedCertificate = ref(null);

// View certificate in modal
const viewCertificate = (cert) => {
  selectedCertificate.value = cert;
};

// Close modal
const closeModal = () => {
  selectedCertificate.value = null;
};

// View all certificates (reset filters and pagination)
const viewAllCertificates = () => {
  activeCategory.value = "All";
  currentPage.value = 1;
  // Scroll to top of section
  document
    .getElementById("certificates")
    ?.scrollIntoView({ behavior: "smooth" });
};
</script>

<style scoped>
/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #0a2a5a;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb {
  background: #f7941d;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #ffad42;
}

/* Line clamp utilities */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Animations */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fadeIn {
  animation: fadeIn 0.3s ease-out;
}

.animate-slideUp {
  animation: slideUp 0.4s ease-out;
}
</style>
