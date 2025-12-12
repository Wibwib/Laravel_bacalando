<script setup>
import { ref } from 'vue';
import { Link } from '@inertiajs/vue3';

const newsletterEmail = ref('');
const isSubscribed = ref(false);

const handleSubscribe = (e) => {
    e.preventDefault();
    if (newsletterEmail.value) {
        isSubscribed.value = true;
        setTimeout(() => {
            newsletterEmail.value = '';
            isSubscribed.value = false;
        }, 3000);
    }
};
</script>

<template>
    <footer class="bg-gradient-to-b from-[#0b0f19] via-[#0f172a] to-[#020617] border-t border-white/10 relative overflow-hidden">
        <!-- Background Decoration -->
        <div class="absolute inset-0 opacity-10">
            <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem]"></div>
            <div class="absolute top-0 left-0 w-96 h-96 bg-[rgb(59,130,246)] rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>
            <div class="absolute bottom-0 right-0 w-96 h-96 bg-blue-600 rounded-full blur-3xl translate-x-1/2 translate-y-1/2"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <!-- Main Footer Content -->
            <div class="py-16">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
                    <!-- Brand Section -->
                    <div class="space-y-6 lg:col-span-1">
                        <Link href="/" class="group">
                            <span class="font-extrabold text-2xl text-white">
                                Hunnid<span class="text-[rgb(59,130,246)]">Codes</span>
                            </span>
                        </Link>
                        <p class="text-gray-400 text-sm leading-relaxed">
                            Helping ambitious creators build 6-figure automated YouTube empires without showing their face.
                        </p>
                        
                        <!-- Social Icons -->
                        <div class="flex gap-3">
                            <a 
                                href="https://facebook.com" 
                                target="_blank" 
                                rel="noopener noreferrer" 
                                class="w-12 h-12 rounded-full bg-white/5 flex items-center justify-center text-gray-400 hover:bg-[#1877F2] hover:text-white transition-all hover:scale-110 hover:rotate-6 group"
                            >
                                <i class="fa-brands fa-facebook-f text-base"></i>
                            </a>
                            <a 
                                href="https://tiktok.com" 
                                target="_blank" 
                                rel="noopener noreferrer" 
                                class="w-12 h-12 rounded-full bg-white/5 flex items-center justify-center text-gray-400 hover:bg-[#000000] hover:text-white hover:border hover:border-white/20 transition-all hover:scale-110 hover:rotate-6 group"
                            >
                                <i class="fa-brands fa-tiktok text-base"></i>
                            </a>
                            <a 
                                href="https://instagram.com" 
                                target="_blank" 
                                rel="noopener noreferrer" 
                                class="w-12 h-12 rounded-full bg-white/5 flex items-center justify-center text-gray-400 hover:bg-gradient-to-tr hover:from-[#f09433] hover:to-[#bc1888] hover:text-white transition-all hover:scale-110 hover:rotate-6 group"
                            >
                                <i class="fa-brands fa-instagram text-base"></i>
                            </a>
                            <a 
                                href="https://youtube.com" 
                                target="_blank" 
                                rel="noopener noreferrer" 
                                class="w-12 h-12 rounded-full bg-white/5 flex items-center justify-center text-gray-400 hover:bg-red-600 hover:text-white transition-all hover:scale-110 hover:rotate-6 group"
                            >
                                <i class="fa-brands fa-youtube text-base"></i>
                            </a>
                        </div>
                    </div>

                    <!-- Platform Links -->
                    <div>
                        <h3 class="text-white font-bold text-lg mb-6 relative inline-block">
                            Platform
                            <span class="absolute bottom-0 left-0 w-full h-0.5 bg-[rgb(59,130,246)]"></span>
                        </h3>
                        <ul class="space-y-4">
                            <li>
                                <Link href="/" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Home
                                </Link>
                            </li>
                            <li>
                                <Link href="/products" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    All Courses
                                </Link>
                            </li>
                            <li>
                                <Link href="/about" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Success Stories
                                </Link>
                            </li>
                            <li>
                                <Link href="/contact" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Support
                                </Link>
                            </li>
                        </ul>
                    </div>

                    <!-- Legal Links -->
                    <div>
                        <h3 class="text-white font-bold text-lg mb-6 relative inline-block">
                            Legal
                            <span class="absolute bottom-0 left-0 w-full h-0.5 bg-[rgb(59,130,246)]"></span>
                        </h3>
                        <ul class="space-y-4">
                            <li>
                                <a href="#" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Privacy Policy
                                </a>
                            </li>
                            <li>
                                <a href="#" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Terms of Service
                                </a>
                            </li>
                            <li>
                                <a href="#" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Cookie Policy
                                </a>
                            </li>
                            <li>
                                <a href="#" class="text-gray-400 hover:text-[rgb(59,130,246)] transition-colors">
                                    Refund Policy
                                </a>
                            </li>
                        </ul>
                    </div>

                    <!-- Newsletter -->
                    <div>
                        <h3 class="text-white font-bold text-lg mb-6 relative inline-block">
                            Newsletter
                            <span class="absolute bottom-0 left-0 w-full h-0.5 bg-[rgb(59,130,246)]"></span>
                        </h3>
                        <p class="text-gray-400 text-sm mb-6">
                            Get the latest algorithm updates, strategies, and success stories delivered to your inbox.
                        </p>
                        <form @submit="handleSubscribe" class="space-y-3">
                            <div class="relative">
                                <input 
                                    type="email" 
                                    v-model="newsletterEmail"
                                    placeholder="Enter your email" 
                                    required
                                    class="w-full bg-white/5 border border-white/10 rounded-lg px-4 py-3 text-white placeholder-gray-500 focus:outline-none focus:border-[rgb(59,130,246)] text-sm transition-all"
                                >
                                <i class="fa-solid fa-envelope absolute right-4 top-1/2 -translate-y-1/2 text-gray-500"></i>
                            </div>
                            <button 
                                type="submit"
                                :disabled="isSubscribed"
                                class="w-full bg-gradient-to-r from-[rgb(59,130,246)] to-blue-600 hover:from-[rgb(37,99,235)] hover:to-blue-700 disabled:bg-green-500 disabled:hover:bg-green-500 text-white font-bold py-3 rounded-lg transition-all text-sm shadow-lg shadow-[rgb(59,130,246)]/30 hover:shadow-[rgb(59,130,246)]/50 hover:scale-105 active:scale-95"
                            >
                                <span v-if="!isSubscribed">
                                    Subscribe Now
                                </span>
                                <span v-else class="flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-check"></i>
                                    Subscribed!
                                </span>
                            </button>
                        </form>
                    </div>
                </div>
            </div>

            <!-- Bottom Bar -->
            <div class="border-t border-white/10 pt-8 pb-8">
                <div class="flex flex-col md:flex-row justify-between items-center gap-6">
                    <p class="text-gray-500 text-sm text-center md:text-left">
                        &copy; {{ new Date().getFullYear() }} HunnidCodes. All rights reserved.
                    </p>
                    <div class="flex items-center gap-6">
                        <div class="flex items-center gap-2 text-sm text-gray-500">
                            <span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span>
                            <span>All Systems Operational</span>
                        </div>
                        <div class="hidden md:flex items-center gap-4 text-gray-500 text-sm">
                            <span>Made with</span>
                            <i class="fa-solid fa-heart text-red-500 animate-pulse"></i>
                            <span>for creators</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </footer>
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
    animation: fadeIn 0.6s ease-out;
}
</style>
