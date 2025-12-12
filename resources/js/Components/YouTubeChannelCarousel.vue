<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

// YouTube Success Channels - You can replace these with real channel data
const youtubeChannels = [
    {
        id: 1,
        name: 'Chill Vibes Lofi',
        subscribers: '1.2M',
        earnings: '₱850k/mo',
        image: 'https://images.unsplash.com/photo-1516280440614-6697288d5d38?q=80&w=800&auto=format&fit=crop',
        channelUrl: 'https://youtube.com/@chillvibeslofi',
        category: 'Music'
    },
    {
        id: 2,
        name: 'Tech Daily',
        subscribers: '450k',
        earnings: '₱320k/mo',
        image: 'https://images.unsplash.com/photo-1550751827-4bd374c3f58b?q=80&w=800&auto=format&fit=crop',
        channelUrl: 'https://youtube.com/@techdaily',
        category: 'Technology'
    },
    {
        id: 3,
        name: 'History Facts',
        subscribers: '890k',
        earnings: '₱550k/mo',
        image: 'https://images.unsplash.com/photo-1461360370896-922624d12aa1?q=80&w=800&auto=format&fit=crop',
        channelUrl: 'https://youtube.com/@historyfacts',
        category: 'Education'
    },
    {
        id: 4,
        name: 'Nature Documentaries',
        subscribers: '2.1M',
        earnings: '₱1.2M/mo',
        image: 'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?q=80&w=800&auto=format&fit=crop',
        channelUrl: 'https://youtube.com/@naturedocs',
        category: 'Documentary'
    },
    {
        id: 5,
        name: 'Motivation Hub',
        subscribers: '680k',
        earnings: '₱420k/mo',
        image: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?q=80&w=800&auto=format&fit=crop',
        channelUrl: 'https://youtube.com/@motivationhub',
        category: 'Motivation'
    },
    {
        id: 6,
        name: 'Science Explained',
        subscribers: '950k',
        earnings: '₱610k/mo',
        image: 'https://images.unsplash.com/photo-1532094349884-543bc11b234d?q=80&w=800&auto=format&fit=crop',
        channelUrl: 'https://youtube.com/@scienceexplained',
        category: 'Science'
    }
];

const currentChannelIndex = ref(0);
let autoSlideInterval = null;

const nextChannel = () => {
    currentChannelIndex.value = (currentChannelIndex.value + 1) % youtubeChannels.length;
};

const prevChannel = () => {
    currentChannelIndex.value = (currentChannelIndex.value - 1 + youtubeChannels.length) % youtubeChannels.length;
};

const goToChannel = (index) => {
    currentChannelIndex.value = index;
};

onMounted(() => {
    autoSlideInterval = setInterval(nextChannel, 5000);
});

onUnmounted(() => {
    if (autoSlideInterval) clearInterval(autoSlideInterval);
});
</script>

<template>
    <div class="relative">
        <!-- Carousel Container -->
        <div class="relative overflow-hidden rounded-2xl">
            <!-- Channel Cards -->
            <div class="overflow-hidden">
                <div 
                    class="flex transition-transform duration-700 ease-in-out"
                    :style="{ transform: `translateX(-${currentChannelIndex * 100}%)` }"
                >
                    <div 
                        v-for="(channel, index) in youtubeChannels" 
                        :key="channel.id"
                        class="min-w-full px-2 md:px-4"
                    >
                        <div class="bg-gradient-to-br from-[#0f172a] to-[#1e293b] rounded-2xl border border-white/10 p-6 md:p-10 shadow-2xl hover:border-[rgb(59,130,246)]/50 transition-all duration-500 group">
                            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
                                <!-- Channel Image -->
                                <div class="relative overflow-hidden rounded-xl group-hover:scale-105 transition-transform duration-500">
                                    <img 
                                        :src="channel.image" 
                                        :alt="channel.name"
                                        class="w-full h-64 md:h-80 object-cover"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-[#0f172a] to-transparent opacity-60"></div>
                                    <div class="absolute bottom-4 left-4 right-4">
                                                <span class="inline-block px-3 py-1 bg-[rgb(59,130,246)]/90 backdrop-blur-sm rounded-full text-white text-xs font-bold">
                                            {{ channel.category }}
                                        </span>
                                    </div>
                                    <a 
                                        :href="channel.channelUrl" 
                                        target="_blank" 
                                        rel="noopener noreferrer"
                                        class="absolute inset-0 flex items-center justify-center bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity duration-300"
                                    >
                                        <div class="bg-red-600 hover:bg-red-700 text-white px-6 py-3 rounded-full font-bold flex items-center gap-2 transform scale-90 group-hover:scale-100 transition-transform">
                                            <i class="fa-brands fa-youtube text-xl"></i>
                                            View Channel
                                        </div>
                                    </a>
                                </div>

                                <!-- Channel Info -->
                                <div class="space-y-6">
                                    <div>
                                                <h3 class="text-2xl md:text-3xl font-extrabold text-white mb-2 group-hover:text-[rgb(59,130,246)] transition-colors">
                                            {{ channel.name }}
                                        </h3>
                                        <p class="text-gray-400">Built with HunnidCodes automation system</p>
                                    </div>

                                    <div class="grid grid-cols-2 gap-4">
                                        <div class="bg-white/5 rounded-xl p-4 border border-white/10">
                                            <div class="text-gray-400 text-sm mb-1">Subscribers</div>
                                                    <div class="text-2xl font-bold text-[rgb(59,130,246)]">{{ channel.subscribers }}</div>
                                        </div>
                                        <div class="bg-white/5 rounded-xl p-4 border border-white/10">
                                            <div class="text-gray-400 text-sm mb-1">Est. Revenue</div>
                                            <div class="text-2xl font-bold text-green-400">{{ channel.earnings }}</div>
                                        </div>
                                    </div>

                                    <a 
                                        :href="channel.channelUrl" 
                                        target="_blank" 
                                        rel="noopener noreferrer"
                                                class="inline-flex items-center gap-2 text-[rgb(59,130,246)] hover:text-white font-bold group/link"
                                    >
                                        Visit YouTube Channel
                                        <i class="fa-solid fa-arrow-right group-hover/link:translate-x-1 transition-transform"></i>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Navigation Arrows -->
            <button 
                @click="prevChannel"
                class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 w-12 h-12 rounded-full bg-[rgb(59,130,246)] hover:bg-[rgb(37,99,235)] text-white flex items-center justify-center shadow-lg transition-all hover:scale-110 z-20"
            >
                <i class="fa-solid fa-chevron-left"></i>
            </button>
            <button 
                @click="nextChannel"
                class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 w-12 h-12 rounded-full bg-[rgb(59,130,246)] hover:bg-[rgb(37,99,235)] text-white flex items-center justify-center shadow-lg transition-all hover:scale-110 z-20"
            >
                <i class="fa-solid fa-chevron-right"></i>
            </button>

            <!-- Carousel Dots -->
            <div class="flex justify-center gap-2 mt-8">
                <button 
                    v-for="(channel, index) in youtubeChannels" 
                    :key="'dot-' + channel.id"
                    @click="goToChannel(index)"
                    class="transition-all duration-300 rounded-full"
                    :class="currentChannelIndex === index ? 'w-8 h-3 bg-[rgb(59,130,246)]' : 'w-3 h-3 bg-white/30 hover:bg-white/50'"
                ></button>
            </div>
        </div>
    </div>
</template>
