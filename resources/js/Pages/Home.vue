<script setup>
import AppLayout from '@/Layouts/AppLayout.vue';
import HeroCarousel from '@/Components/HeroCarousel.vue';
import YouTubeChannelCarousel from '@/Components/YouTubeChannelCarousel.vue';
import { Link, Head } from '@inertiajs/vue3';

const features = [
    { title: 'Proven Strategies', desc: 'Copy-paste systems that are currently working in 2025.', icon: 'fa-solid fa-chart-line' },
    { title: 'Niche Research', desc: 'We provide a database of high-CPM niches so you start profitable.', icon: 'fa-solid fa-magnifying-glass-dollar' },
    { title: 'Automation Tools', desc: 'Access to proprietary AI scripts and editing workflows.', icon: 'fa-solid fa-robot' },
];
</script>

<template>
    <Head title="Home" />
    <AppLayout>
        <!-- 1. HERO CAROUSEL -->
        <HeroCarousel />

        <!-- 2. FEATURES -->
        <div class="bg-gradient-to-br from-[#0a0e1a] via-[#0f172a] to-[#020617] py-24 relative overflow-hidden">
            <!-- Background Pattern -->
            <div class="absolute inset-0 opacity-10">
                <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem]"></div>
            </div>
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="text-center mb-16">
                    <span class="text-[rgb(59,130,246)] font-bold tracking-wider uppercase text-sm">Why Us?</span>
                    <h2 class="text-3xl md:text-4xl font-extrabold text-white mt-2">Built for Speed & Profit</h2>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div v-for="(feature, index) in features" :key="index" class="group bg-[#1e293b]/50 p-8 rounded-2xl border border-white/5 hover:border-[rgb(59,130,246)]/50 hover:bg-[#1e293b] transition-all duration-300 hover:-translate-y-2">
                        <div class="w-14 h-14 bg-[rgb(59,130,246)]/10 rounded-xl flex items-center justify-center mb-6 text-[rgb(59,130,246)] group-hover:bg-[rgb(59,130,246)] group-hover:text-white transition-colors duration-300">
                            <i :class="feature.icon" class="text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-3">{{ feature.title }}</h3>
                        <p class="text-gray-400 leading-relaxed">{{ feature.desc }}</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- 3. SUCCESS STORIES CAROUSEL -->
        <div class="bg-gradient-to-br from-[#020617] via-[#0f172a] to-[#0a0e1a] py-24 border-t border-white/10 relative overflow-hidden">
            <!-- Background Decoration -->
            <div class="absolute inset-0 opacity-10">
                <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem]"></div>
                <div class="absolute top-0 right-0 w-96 h-96 bg-[rgb(59,130,246)] rounded-full blur-3xl translate-x-1/2 -translate-y-1/2 opacity-20"></div>
                <div class="absolute bottom-0 left-0 w-96 h-96 bg-blue-600 rounded-full blur-3xl -translate-x-1/2 translate-y-1/2 opacity-20"></div>
            </div>
            
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="text-center mb-16">
                    <span class="inline-block py-1 px-4 rounded-full bg-[rgb(59,130,246)]/20 border border-[rgb(59,130,246)]/50 text-[rgb(59,130,246)] text-xs font-bold tracking-wider uppercase mb-4 animate-fade-in">
                        Success Stories
                    </span>
                    <h2 class="text-3xl md:text-5xl font-extrabold text-white mb-4">
                        Student YouTube Channels
                    </h2>
                    <p class="text-gray-400 max-w-2xl mx-auto text-lg">
                        Real channels built by HunnidCodes students generating passive income. Watch them auto-advance or navigate manually.
                    </p>
                    <div class="mt-6">
                        <Link href="/products" class="inline-flex items-center gap-2 text-[rgb(59,130,246)] font-bold hover:text-white transition-colors group">
                            Start Your Channel
                            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
                        </Link>
                    </div>
                </div>
                
                <!-- Animated Carousel -->
                <YouTubeChannelCarousel />
            </div>
        </div>

        <!-- 4. CTA SECTION -->
        <div class="bg-gradient-to-r from-[rgb(59,130,246)] via-blue-600 to-blue-700 py-20 relative overflow-hidden">
            <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
                <h2 class="text-3xl md:text-5xl font-extrabold text-white mb-6">Ready to Start Your Empire?</h2>
                <Link href="/products" class="bg-white text-blue-600 font-extrabold py-4 px-12 rounded-full shadow-2xl hover:bg-gray-100 transition-transform hover:scale-105 inline-block">Get Instant Access</Link>
            </div>
        </div>
    </AppLayout>
</template>

<style scoped>
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.animate-fade-in {
    animation: fadeIn 0.8s ease-out forwards;
}
</style>