<template>
  <section
    id="home"
    class="relative w-full overflow-hidden min-h-screen flex items-center pt-1 bg-cover bg-center"
    style="background-image: url('/baground.jpg')"
  >
    <!-- Overlay untuk meningkatkan readability -->
    <div
      class="absolute inset-0 bg-gradient-to-br from-[#1a4ea3]/70 via-[#0f3460]/60 to-[#0a2a5a]/50"
    ></div>

    <div
      class="w-full px-5 sm:px-8 md:px-12 lg:px-8 max-w-5xl lg:max-w-7xl mx-auto relative z-10"
    >
      <div class="grid lg:grid-cols-2 gap-10 xl:gap-14 items-center">
        <div class="flex flex-col md:mt-0 mt-20 justify-center">
          <div class="text-white lg:text-left" data-aos="fade-right">
            <h3
              class="text-white font-bold text-3xl md:text-4xl lg:text-5xl leading-tight"
              style="
                font-family: 'Courier New', monospace;
                text-shadow: 2px 2px 0 #0a2a5a;
              "
            >
              HI, I'M
              <span
                class="text-[#FFD700] block mt-1"
                style="
                  text-shadow: 2px 2px 0 #8a4c0a;
                  font-size: 2.5rem;
                  line-height: 1.2;
                "
              >
                Venesa Herawaty Hutajulu
              </span>
            </h3>
            <p
              class="text-[#4ade80] font-bold text-base md:text-lg mt-3 tracking-wide"
              style="font-family: 'Courier New', monospace"
              data-aos="fade-right"
              data-aos-delay="100"
            >
              System Analyst, Data Analyst,<br />
              Data Science & Software Engineering
            </p>
          </div>
          <p
            class="text-blue-50 pt-4 text-center lg:text-left mx-auto max-w-xl text-base leading-relaxed"
            style="font-family: 'Courier New', monospace"
            data-aos="fade-right"
            data-aos-delay="100"
          >
            I’m a Software Engineering student passionate about software
            development, system analysis, software enginering, and data. I enjoy
            working at the intersection of analysis, design, and development to
            create meaningful and memorable digital experiences.
          </p>

          <!-- Social Media Icons -->
          <div
            class="flex items-center justify-center lg:justify-start gap-4 pt-6"
            data-aos="fade-up"
            data-aos-delay="200"
          >
            <!-- Github -->
            <a
              href="https://github.com/venesa148"
              target="_blank"
              class="w-10 h-10 flex items-center justify-center bg-[#0a2a5a] border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#8a4c0a] hover:border-[#FFD700] hover:scale-110 active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200"
              title="GitHub"
            >
              <svg
                class="w-5 h-5 text-white"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  fill-rule="evenodd"
                  d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"
                  clip-rule="evenodd"
                />
              </svg>
            </a>
            <!-- Instagram -->
            <a
              href="https://www.instagram.com/vvencore?utm_source=qr&igsh=MXdqcGV1aHkzZzEwNg=="
              target="_blank"
              class="w-10 h-10 flex items-center justify-center bg-[#0a2a5a] border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#8a4c0a] hover:border-[#FFD700] hover:scale-110 active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200"
              title="Instagram"
            >
              <svg
                class="w-5 h-5 text-white"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  fill-rule="evenodd"
                  d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.416 1.363.465 2.427.048 1.067.06 1.407.06 4.123v.08c0 2.643-.012 2.987-.06 4.043-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.416-2.427.465-1.067.048-1.407.06-4.123.06h-.08c-2.643 0-2.987-.012-4.043-.06-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.416-1.363-.465-2.427-.048-1.067-.06-1.407-.06-4.123v-.08c0-2.643.012-2.987.06-4.043.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363-.416 2.427-.465C8.901 2.013 9.256 2 11.685 2h.63zm-.081 1.802h-.468c-2.456 0-2.784.011-3.807.058-.975.045-1.504.207-1.857.344-.467.182-.8.398-1.15.748-.35.35-.566.683-.748 1.15-.137.353-.3.882-.344 1.857-.047 1.023-.058 1.351-.058 3.807v.468c0 2.456.011 2.784.058 3.807.045.975.207 1.504.344 1.857.182.466.399.8.748 1.15.35.35.683.566 1.15.748.353.137.882.3 1.857.344 1.054.048 1.37.058 4.041.058h.08c2.597 0 2.917-.01 3.96-.058.976-.045 1.505-.207 1.858-.344.466-.182.8-.398 1.15-.748.35-.35.566-.683.748-1.15.137-.353.3-.882.344-1.857.048-1.055.058-1.37.058-4.041v-.08c0-2.597-.01-2.917-.058-3.96-.045-.976-.207-1.505-.344-1.858a3.097 3.097 0 00-.748-1.15 3.098 3.098 0 00-1.15-.748c-.353-.137-.882-.3-1.857-.344-1.023-.047-1.351-.058-3.807-.058zM12 6.865a5.135 5.135 0 110 10.27 5.135 5.135 0 010-10.27zm0 1.802a3.333 3.333 0 100 6.666 3.333 3.333 0 000-6.666zm5.338-3.205a1.2 1.2 0 110 2.4 1.2 1.2 0 010-2.4z"
                  clip-rule="evenodd"
                />
              </svg>
            </a>
            <!-- linked in -->
            <a
              href="https://www.linkedin.com/in/venesa-herawaty-hutajulu-b84a67260/"
              target="_blank"
              class="w-10 h-10 flex items-center justify-center bg-[#0a2a5a] border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#8a4c0a] hover:border-[#FFD700] hover:scale-110 active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200"
              title="LinkedIn"
            >
              <svg
                class="w-5 h-5 text-white"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"
                />
              </svg>
            </a>
            <!-- youtube -->
            <a
              href="https://www.youtube.com/@venesa_v1n"
              target="_blank"
              class="w-10 h-10 flex items-center justify-center bg-[#0a2a5a] border-2 border-[#8a4c0a] shadow-[2px_2px_0_0_#8a4c0a] hover:border-[#FFD700] hover:scale-110 active:shadow-none active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200"
              title="YouTube"
            >
              <svg
                class="w-5 h-5 text-white"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  fill-rule="evenodd"
                  d="M19.812 5.418c.861.23 1.538.907 1.768 1.768C21.998 8.746 22 12 22 12s0 3.255-.418 4.814a2.504 2.504 0 0 1-1.768 1.768c-1.56.418-7.814.418-7.814.418s-6.255 0-7.814-.418a2.505 2.505 0 0 1-1.768-1.768C2 15.255 2 12 2 12s0-3.255.417-4.814a2.507 2.507 0 0 1 1.768-1.768C5.744 5 11.998 5 11.998 5s6.255 0 7.814.418ZM15.194 12 10 15V9l5.194 3Z"
                  clip-rule="evenodd"
                />
              </svg>
            </a>
          </div>

          <!-- Action Buttons -->
          <div
            class="flex flex-col sm:flex-row items-center gap-4 pt-6"
            data-aos="fade-up"
            data-aos-delay="300"
          >
            <!-- Contact Button -->
            <!-- <button
              @click="scrollToSection('#contact')"
              class="px-6 py-2.5 bg-[#f7941d] text-white text-sm font-bold tracking-wide border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200 w-full sm:w-auto"
              style="font-family: 'Courier New', monospace;"
            >
              <span class="flex items-center justify-center gap-1">
                CONTACT ME
                <ArrowRightIcon class="w-3.5 h-3.5" />
              </span>
            </button> -->

            <!-- Download CV Button -->
            <button
              class="px-6 py-2.5 bg-[#f7941d] text-white text-sm font-bold tracking-wide border-2 border-[#8a4c0a] shadow-[3px_3px_0_0_#8a4c0a] hover:bg-[#ffad42] active:shadow-[1px_1px_0_0_#8a4c0a] active:translate-x-[1px] active:translate-y-[1px] transition-all duration-200 w-full sm:w-auto"
              style="font-family: 'Courier New', monospace"
            >
              <span class="flex items-center justify-center gap-1">
                <ArrowRightIcon class="w-3.5 h-3.5" />
                Curriculum Vitae (CV)
              </span>
            </button>
          </div>
        </div>

        <!-- Video Section - Lingkaran biru normal dengan efek biru di sekeliling video -->
        <div class="lg:h-full flex justify-center lg:justify-end">
          <div class="relative w-full max-w-md lg:max-w-lg">
            <!-- Frame biru normal -->
            <div
              class="relative z-10 bg-gradient-to-r from-blue-600 to-cyan-600 rounded-[50%_40%_30%_60%/60%_30%_70%_30%] p-6 backdrop-blur-sm border border-blue-500/30 -translate-y-6"
              data-aos="zoom-in"
              data-aos-delay="500"
            >
              <!-- Container video dengan efek biru di sekeliling -->
              <div
                class="relative rounded-xl overflow-hidden flex items-center justify-center h-full"
              >
                <!-- Video dengan frame biru di sekelilingnya -->
                <div
                  class="relative rounded-lg overflow-hidden border-4 border-blue-400/60 shadow-lg shadow-blue-500/40 bg-gradient-to-br from-blue-500/20 to-cyan-500/10 p-2"
                >
                  <video
                    ref="profileVideo"
                    autoplay
                    muted
                    loop
                    playsinline
                    preload="auto"
                    class="w-[380px] h-[380px] object-contain"
                  >
                    <source src="/video/profile-video.mp4" type="video/mp4" />
                  </video>
                </div>
              </div>
            </div>
            <div
              class="absolute -top-2 -right-4 w-10 h-10 bg-blue-400 rounded-full blur-sm opacity-6 animate-pulse"
            ></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { ArrowRightIcon, ArrowDownTrayIcon } from "@heroicons/vue/16/solid";

// Refs untuk kontrol video
const profileVideo = ref(null);

// Fungsi scroll
const scrollToSection = (href) => {
  const section = document.querySelector(href);
  if (section) {
    section.scrollIntoView({ behavior: "smooth" });
  }
};

// Pastikan video dimainkan saat komponen dimount
onMounted(() => {
  if (profileVideo.value) {
    // Coba play video, handle jika autoplay diblokir
    profileVideo.value.play().catch((error) => {
      console.log("Autoplay prevented, user interaction required:", error);
    });
  }
});
</script>

<style>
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

.pixel-text {
  image-rendering: pixelated;
  text-rendering: optimizeSpeed;
}

/* Style untuk video */
video {
  filter: brightness(1.05) contrast(1.1);
  transition: filter 0.3s ease;
}

video:hover {
  filter: brightness(1.1) contrast(1.15);
}
</style>
