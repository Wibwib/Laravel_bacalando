<script setup>
import AppLayout from '@/Layouts/AppLayout.vue';
import { Head } from '@inertiajs/vue3';
</script>

<template>
    <Head title="About Us" />
    <AppLayout>
        <div class="py-24 bg-gradient-to-br from-[#0a0e1a] via-[#0f172a] to-[#020617] relative overflow-hidden">
            <!-- Background Pattern -->
            <div class="absolute inset-0 opacity-10">
                <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem]"></div>
            </div>
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="text-center mb-16">
                    <span class="text-[rgb(59,130,246)] font-bold tracking-wider uppercase text-sm">Our Story</span>
                    <h2 class="text-4xl font-bold text-white mt-2">Redefining Creation</h2>
                </div>
                
                <div class="bg-[#020617]/80 backdrop-blur-sm rounded-3xl p-10 md:p-14 border border-white/10 shadow-2xl relative overflow-hidden">
                    <!-- Background decoration -->
                    <div class="absolute top-0 right-0 w-64 h-64 bg-[rgb(59,130,246)]/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>

                    <div class="flex flex-col md:flex-row gap-12 items-center relative z-10">
                        <div class="w-full md:w-1/3">
                            <div class="aspect-square bg-gradient-to-br from-[rgb(59,130,246)] to-blue-700 rounded-2xl flex items-center justify-center text-white text-6xl shadow-[0_0_40px_rgba(59,130,246,0.3)]">
                                <i class="fa-solid fa-code"></i>
                            </div>
                        </div>
                        <div class="w-full md:w-2/3">
                            <h3 class="text-2xl font-bold text-white mb-6">Mission: Freedom</h3>
                            <p class="text-gray-400 mb-6 leading-relaxed text-lg">HunnidCodes started with a simple idea: Financial freedom shouldn't require you to be a celebrity. We specialize in "Faceless YouTube Automation" — the art of building cash-flowing digital assets without ever turning on a camera.</p>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-16 pt-12 border-t border-white/5">
                        <div class="text-center p-6 rounded-2xl bg-white/5 border border-white/5">
                            <div class="text-[rgb(59,130,246)] text-4xl mb-3"><i class="fa-solid fa-users"></i></div>
                            <div class="text-white font-bold text-xl">5,000+</div>
                            <div class="text-gray-500 text-sm uppercase tracking-wide mt-1">Students</div>
                        </div>
                        <div class="text-center p-6 rounded-2xl bg-white/5 border border-white/5">
                            <div class="text-[rgb(59,130,246)] text-4xl mb-3"><i class="fa-brands fa-youtube"></i></div>
                            <div class="text-white font-bold text-xl">50M+</div>
                            <div class="text-gray-500 text-sm uppercase tracking-wide mt-1">Views</div>
                        </div>
                        <div class="text-center p-6 rounded-2xl bg-white/5 border border-white/5">
                            <div class="text-[rgb(59,130,246)] text-4xl mb-3"><i class="fa-solid fa-globe"></i></div>
                            <div class="text-white font-bold text-xl">Global</div>
                            <div class="text-gray-500 text-sm uppercase tracking-wide mt-1">Community</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AppLayout>
</template>
