<script setup>
import { ref } from 'vue';
import { Link } from '@inertiajs/vue3';
import ProfessionalFooter from '@/Components/ProfessionalFooter.vue';

const mobileMenuOpen = ref(false);
</script>

<template>
    <div class="min-h-screen flex flex-col bg-gradient-to-br from-[#0a0e1a] via-[#0f172a] to-[#020617] text-white font-sans selection:bg-[rgb(59,130,246)]/80 selection:text-white relative overflow-hidden">
    
        <div class="fixed inset-0 z-0 pointer-events-none">
            <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem] opacity-10"></div>
            <div class="absolute top-0 left-1/4 w-96 h-96 bg-[rgb(59,130,246)] rounded-full blur-[128px] opacity-5 animate-pulse"></div>
            <div class="absolute bottom-0 right-1/4 w-96 h-96 bg-blue-600 rounded-full blur-[128px] opacity-5 animate-pulse" style="animation-delay: 1s;"></div>
        </div>
        
    
        <nav class="sticky top-0 z-50 bg-[#0f172a]/70 backdrop-blur-xl border-b border-white/10 shadow-lg shadow-black/20">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-between h-20">
                    <Link href="/" class="flex-shrink-0 cursor-pointer group relative z-10">
                        <span class="font-extrabold text-2xl tracking-tight bg-gradient-to-r from-white to-gray-300 bg-clip-text text-transparent group-hover:from-[rgb(59,130,246)] group-hover:to-blue-400 transition-all duration-300">
                            Hunnid<span class="text-[rgb(59,130,246)] group-hover:text-[rgb(96,165,250)] transition-colors">Codes</span>
                        </span>
                    </Link>
                    
                    <div class="hidden lg:flex items-center gap-8">
                        <div class="flex items-center gap-1">
                            <Link href="/" class="relative px-4 py-2.5 text-sm font-medium text-gray-300 hover:text-white transition-all duration-300 group">
                                <span>Home</span>
                                <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-[rgb(59,130,246)] transition-all duration-300 group-hover:w-full"></span>
                            </Link>
                            <Link href="/products" class="relative px-4 py-2.5 text-sm font-medium text-gray-300 hover:text-white transition-all duration-300 group">
                                <span>Products</span>
                                <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-[rgb(59,130,246)] transition-all duration-300 group-hover:w-full"></span>
                            </Link>
                            <Link href="/about" class="relative px-4 py-2.5 text-sm font-medium text-gray-300 hover:text-white transition-all duration-300 group">
                                <span>About Us</span>
                                <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-[rgb(59,130,246)] transition-all duration-300 group-hover:w-full"></span>
                            </Link>
                            <Link href="/contact" class="relative px-4 py-2.5 text-sm font-medium text-gray-300 hover:text-white transition-all duration-300 group">
                                <span>Contact</span>
                                <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-[rgb(59,130,246)] transition-all duration-300 group-hover:w-full"></span>
                            </Link>
                        </div>

                        <div class="flex items-center gap-3">
                            <Link href="/login" class="px-5 py-2.5 text-sm font-semibold text-gray-300 hover:text-white transition-colors duration-300 border border-white/10 rounded-lg hover:border-[rgb(59,130,246)]/50 hover:bg-[rgb(59,130,246)]/10">
                                Login
                            </Link>
                            <Link href="/products" class="px-6 py-2.5 text-sm font-bold text-white bg-gradient-to-r from-[rgb(59,130,246)] to-blue-600 rounded-lg transition-all duration-300 shadow-lg shadow-[rgb(59,130,246)]/30 hover:shadow-[rgb(59,130,246)]/50 hover:scale-105 hover:-translate-y-0.5">
                                Get Started
                            </Link>
                        </div>
                    </div>

                    <div class="lg:hidden flex items-center gap-3">
                        <Link href="/login" class="px-4 py-2 text-sm font-semibold text-gray-300 hover:text-white transition-colors border border-white/10 rounded-lg">
                            Login
                        </Link>
                        <button @click="mobileMenuOpen = !mobileMenuOpen" class="inline-flex items-center justify-center p-2 rounded-lg text-gray-400 hover:text-white hover:bg-white/10 focus:outline-none transition-colors">
                            <i :class="mobileMenuOpen ? 'fa-solid fa-xmark' : 'fa-solid fa-bars'" class="text-xl"></i>
                        </button>
                    </div>
                </div>
            </div>

            <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
                <div v-show="mobileMenuOpen" class="lg:hidden bg-[#0f172a]/95 backdrop-blur-xl border-b border-white/10">
                    <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                        <Link href="/" class="text-gray-300 hover:text-[rgb(59,130,246)] hover:bg-white/5 block px-3 py-3 rounded-lg text-base font-semibold transition-all">Home</Link>
                        <Link href="/products" class="text-gray-300 hover:text-[rgb(59,130,246)] hover:bg-white/5 block px-3 py-3 rounded-lg text-base font-semibold transition-all">Products</Link>
                        <Link href="/about" class="text-gray-300 hover:text-[rgb(59,130,246)] hover:bg-white/5 block px-3 py-3 rounded-lg text-base font-semibold transition-all">About</Link>
                        <Link href="/contact" class="text-gray-300 hover:text-[rgb(59,130,246)] hover:bg-white/5 block px-3 py-3 rounded-lg text-base font-semibold transition-all">Contact</Link>
                    </div>
                </div>
            </transition>
        </nav>

        <main class="flex-grow relative z-10">
            <slot />
        </main>

        <ProfessionalFooter />
    </div>
</template>
