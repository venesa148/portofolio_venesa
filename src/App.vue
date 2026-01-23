<template>
  <div
    class="min-h-screen bg-linear-to-br from-gray-900 via-blue-900 to-gray-900"
  >
    <Navbar />
    <Hero />
    <About />
    <Services />
    <Experience />
    <Projects />
    <Certificate />
    <Footer />

    <audio ref="audioRef" autoplay loop>
      <source src="/music.mp3" type="audio/mpeg" />
    </audio>
  </div>
</template>

<script>
import AOS from "aos";
import "aos/dist/aos.css";
import Navbar from "./components/Navbar.vue";
import Hero from "./components/Hero.vue";
import About from "./components/About.vue";
import Services from "./components/Services.vue";
import { ref, nextTick, onMounted } from "vue";
import Experience from "./components/Experience.vue";
import Projects from "./components/Projects.vue";
import Certificate from "./components/Certificate.vue";
import Footer from "./components/Footer.vue";

export default {
  components: {
    Navbar,
    Hero,
    About,
    Services,
    Experience,
    Projects,
    Certificate,
    Footer,
  },
  setup() {
    const loading = ref(true);
    const audioRef = ref(null); // Inisialisasi referensi audio

    onMounted(async () => {
      await nextTick();

      // Inisialisasi AOS
      AOS.init({
        duration: 800,
        once: false,
        offset: 100,
        easing: "ease-in-out",
      });

      // Fungsi untuk memutar musik
      const playAudio = () => {
        if (audioRef.value) {
          audioRef.value.play().catch(() => {
            // Browser memblokir autoplay, tidak apa-apa,
            // nanti akan terpicu oleh window listener di bawah
          });
        }
      };

      // Jalankan musik saat pertama kali halaman dimuat (jika diizinkan browser)
      playAudio();

      // Tambahkan listener: Musik akan menyala begitu user melakukan klik pertama di website
      window.addEventListener("click", playAudio, { once: true });

      setTimeout(() => {
        loading.value = false;
      }, 800);
    });

    return {
      loading,
      audioRef, // Kembalikan agar bisa diakses di <template>
    };
  },
};
</script>
