<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Link } from '@inertiajs/vue3';

// 4K Quality Images from Unsplash
const slides = [
    {
        id: 1,
        image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=100&w=3840&h=2160&auto=format&fit=crop',
        title: 'Dominate YouTube Without a Camera',
        subtitle: 'The #1 Blueprint for Faceless Automation in 2025.'
    },
    {
        id: 2,
        image: 'https://images.unsplash.com/photo-1552664730-d307ca884978?q=100&w=3840&h=2160&auto=format&fit=crop', 
        title: 'Scale to 6-Figures Monthly',
        subtitle: 'Join 5,000+ students earning passive income.'
    },
    {
        id: 3,
        image: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?q=100&w=3840&h=2160&auto=format&fit=crop', 
        title: 'Automate Your Workflow',
        subtitle: 'Work less, earn more with our AI-driven strategies.'
    }
];

const currentSlide = ref(0);
let intervalId = null;

const nextSlide = () => {
    currentSlide.value = (currentSlide.value + 1) % slides.length;
};

const prevSlide = () => {
    currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length;
};

onMounted(() => {
    intervalId = setInterval(nextSlide, 5000);
});

onUnmounted(() => {
    if (intervalId) clearInterval(intervalId);
});
</script>

<template>
    <div class="relative w-full h-[600px] md:h-[700px] overflow-hidden group">
        <!-- Slides -->
        <div 
            v-for="(slide, index) in slides" 
            :key="slide.id"
            class="absolute inset-0 transition-opacity duration-1000 ease-in-out"
            :class="index === currentSlide ? 'opacity-100 z-10' : 'opacity-0 z-0'"
        >
            <div class="absolute inset-0 bg-black/60 z-10"></div>
            <img :src="slide.image" class="w-full h-full object-cover transform scale-105" alt="Hero Image">
            
            <div class="absolute inset-0 z-20 flex flex-col items-center justify-center text-center px-4">
                <span class="inline-block py-1 px-3 rounded-full bg-[rgb(59,130,246)]/20 border border-[rgb(59,130,246)]/50 text-[rgb(59,130,246)] text-sm font-bold tracking-wider uppercase mb-4 animate-fade-in-up">
                    HunnidCodes Official
                </span>
                <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white mb-6 drop-shadow-2xl max-w-4xl leading-tight">
                    {{ slide.title }}
                </h1>
                <p class="text-lg md:text-2xl text-gray-200 mb-8 max-w-2xl drop-shadow-md">
                    {{ slide.subtitle }}
                </p>
                <div class="flex flex-col sm:flex-row gap-4">
                    <Link href="/products" class="bg-gradient-to-r from-[rgb(59,130,246)] to-blue-600 hover:from-[rgb(37,99,235)] hover:to-blue-700 text-white text-lg font-bold py-4 px-10 rounded-full shadow-[0_0_20px_rgba(59,130,246,0.5)] transition-all transform hover:-translate-y-1">
                        Start Now
                    </Link>
                    <Link href="/about" class="bg-white/10 hover:bg-white/20 backdrop-blur-md text-white text-lg font-bold py-4 px-10 rounded-full border border-white/20 transition-all">
                        Learn More
                    </Link>
                </div>
            </div>
        </div>

        <!-- Navigation Arrows -->
        <button @click="prevSlide" class="absolute left-4 top-1/2 -translate-y-1/2 z-30 w-12 h-12 rounded-full bg-black/50 hover:bg-[rgb(59,130,246)] text-white flex items-center justify-center backdrop-blur-sm transition-all opacity-0 group-hover:opacity-100">
            <i class="fa-solid fa-chevron-left"></i>
        </button>
        <button @click="nextSlide" class="absolute right-4 top-1/2 -translate-y-1/2 z-30 w-12 h-12 rounded-full bg-black/50 hover:bg-[rgb(59,130,246)] text-white flex items-center justify-center backdrop-blur-sm transition-all opacity-0 group-hover:opacity-100">
            <i class="fa-solid fa-chevron-right"></i>
        </button>

        <!-- Dots -->
        <div class="absolute bottom-8 left-1/2 -translate-x-1/2 z-30 flex gap-3">
            <button 
                v-for="(slide, index) in slides" 
                :key="'dot-'+index"
                @click="currentSlide = index"
                class="w-3 h-3 rounded-full transition-all duration-300"
                :class="currentSlide === index ? 'bg-[rgb(59,130,246)] w-8' : 'bg-white/50 hover:bg-white'"
            ></button>
        </div>
    </div>
</template>

<style scoped>
.animate-fade-in-up { animation: fadeInUp 0.8s ease-out forwards; }
@keyframes fadeInUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
</style>

