<script setup>
import AppLayout from '@/Layouts/AppLayout.vue';
import { Head } from '@inertiajs/vue3';

const products = [
    { 
        id: 1, 
        name: 'The Starter Kit', 
        price: '₱200', 
        originalPrice: '₱499',
        description: 'Everything you need to launch your first channel correctly.',
        features: ['Channel Setup Checklist', '10 Niche Ideas', 'Editing Templates'],
        bestseller: false,
        icon: 'fa-solid fa-rocket',
        image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=800&auto=format&fit=crop'
    },
    { 
        id: 2, 
        name: 'Shorts Domination', 
        price: '₱400', 
        originalPrice: '₱999',
        description: 'Exploit the YouTube Shorts algorithm for massive viral growth.',
        features: ['Viral Hook Templates', '30-Day Content Calendar', 'Music Copyright Guide'],
        bestseller: false,
        icon: 'fa-solid fa-bolt',
        image: 'https://images.unsplash.com/photo-1552664730-d307ca884978?q=80&w=800&auto=format&fit=crop'
    },
    { 
        id: 3, 
        name: 'All-In Masterclass', 
        price: '₱699', 
        originalPrice: '₱1,999',
        description: 'The complete system to scaling to $10k/month.',
        features: ['Advanced Algorithm Theory', 'Hiring Automation Teams', 'Monetization Secrets'],
        bestseller: true,
        icon: 'fa-solid fa-crown',
        image: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?q=80&w=800&auto=format&fit=crop'
    },
];
</script>

<template>
    <Head title="Courses" />
    <AppLayout>
        <div class="py-24 bg-gradient-to-br from-[#0a0e1a] via-[#0f172a] to-[#020617] relative overflow-hidden">
            <!-- Professional Background Pattern -->
            <div class="absolute inset-0 pointer-events-none">
                <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem] opacity-10"></div>
                <div class="absolute top-1/4 right-1/4 w-96 h-96 bg-[rgb(59,130,246)] rounded-full blur-[128px] opacity-5"></div>
            </div>
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="text-center max-w-3xl mx-auto mb-20">
                    <span class="text-[rgb(59,130,246)] font-bold tracking-wider uppercase text-sm">Pricing</span>
                    <h2 class="text-4xl md:text-5xl font-extrabold text-white mt-2 mb-4">Invest in Your Future</h2>
                    <p class="text-xl text-gray-400">Choose the blueprint that fits your goals. Instant access upon purchase.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div v-for="product in products" :key="product.id" class="group bg-[#020617]/80 backdrop-blur-sm rounded-2xl border border-white/10 overflow-hidden flex flex-col hover:border-[rgb(59,130,246)]/50 hover:shadow-[0_0_30px_rgba(59,130,246,0.2)] transition-all duration-300 relative transform hover:-translate-y-2">
                        <div v-if="product.bestseller" class="absolute top-4 right-4 bg-[#fbbf24] text-black text-xs font-bold px-3 py-1 rounded-full z-20 shadow-lg">BESTSELLER</div>
                        
                        <div class="h-48 bg-gray-800 relative overflow-hidden">
                            <img 
                                :src="product.image" 
                                :alt="product.name"
                                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
                            >
                            <div class="absolute inset-0 bg-gradient-to-br from-[#0c4a6e]/80 to-black/60 flex items-center justify-center group-hover:from-[#0c4a6e]/60 group-hover:to-black/40 transition-all duration-500">
                                <i :class="product.icon" class="text-6xl text-white/30 group-hover:text-[rgb(59,130,246)]/60 transition-colors"></i>
                            </div>
                        </div>
                        
                        <div class="p-8 flex-1 flex flex-col">
                            <h3 class="text-2xl font-bold text-white mb-2">{{ product.name }}</h3>
                            <p class="text-gray-400 text-sm mb-6 flex-1">{{ product.description }}</p>
                            <ul class="space-y-4 mb-8">
                                <li v-for="feature in product.features" :key="feature" class="flex items-center text-gray-300 text-sm">
                                    <div class="w-6 h-6 rounded-full bg-[rgb(59,130,246)]/20 flex items-center justify-center mr-3 text-[rgb(59,130,246)]"><i class="fa-solid fa-check text-xs"></i></div>
                                    {{ feature }}
                                </li>
                            </ul>
                            <div class="flex items-end justify-between mt-auto pt-6 border-t border-white/5">
                                <div>
                                    <span class="text-sm text-gray-500 line-through block">{{ product.originalPrice }}</span>
                                    <span class="text-3xl font-bold text-white">{{ product.price }}</span>
                                </div>
                                <button class="bg-gradient-to-r from-white to-gray-100 text-[#0f172a] hover:from-[rgb(59,130,246)] hover:to-blue-600 hover:text-white font-bold py-3 px-6 rounded-lg transition-all shadow-lg hover:shadow-[rgb(59,130,246)]/30">Buy Now</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AppLayout>
</template>