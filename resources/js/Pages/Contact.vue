<script setup>
import AppLayout from '@/Layouts/AppLayout.vue';
import { Head } from '@inertiajs/vue3';
import { reactive, ref } from 'vue';

const isSubmitting = ref(false);
const successMessage = ref('');

const form = reactive({ firstName: '', lastName: '', email: '', message: '' });

const submitForm = () => {
    isSubmitting.value = true;
    setTimeout(() => {
        isSubmitting.value = false;
        successMessage.value = "Message sent successfully!";
        form.firstName = ''; form.lastName = ''; form.email = ''; form.message = '';
        setTimeout(() => successMessage.value = '', 5000);
    }, 1500);
};
</script>

<template>
    <Head title="Contact" />
    <AppLayout>
        <div class="py-24 bg-gradient-to-br from-[#0a0e1a] via-[#0f172a] to-[#020617] min-h-screen relative overflow-hidden">
            <!-- Background Pattern -->
            <div class="absolute inset-0 opacity-10">
                <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem]"></div>
            </div>
            <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="text-center mb-16">
                    <span class="text-[rgb(59,130,246)] font-bold tracking-wider uppercase text-sm">Support</span>
                    <h2 class="text-4xl font-bold text-white mt-2">Get In Touch</h2>
                    <p class="mt-4 text-gray-400">Questions about the courses? Our team is here to help 24/7.</p>
                </div>

                <div class="bg-[#020617]/80 backdrop-blur-sm rounded-3xl p-8 md:p-10 border border-white/10 shadow-2xl">
                    <form @submit.prevent="submitForm" class="space-y-6">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <div>
                                <label class="block text-sm font-bold text-gray-400 mb-2">First Name</label>
                                <input type="text" v-model="form.firstName" required class="w-full bg-[#0f172a] border border-white/10 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-[rgb(59,130,246)] focus:ring-1 focus:ring-[rgb(59,130,246)] transition-all">
                            </div>
                            <div>
                                <label class="block text-sm font-bold text-gray-400 mb-2">Last Name</label>
                                <input type="text" v-model="form.lastName" required class="w-full bg-[#0f172a] border border-white/10 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-[rgb(59,130,246)] focus:ring-1 focus:ring-[rgb(59,130,246)] transition-all">
                            </div>
                        </div>
                        <div>
                            <label class="block text-sm font-bold text-gray-400 mb-2">Email Address</label>
                            <input type="email" v-model="form.email" required class="w-full bg-[#0f172a] border border-white/10 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-[rgb(59,130,246)] focus:ring-1 focus:ring-[rgb(59,130,246)] transition-all">
                        </div>
                        <div>
                            <label class="block text-sm font-bold text-gray-400 mb-2">Message</label>
                            <textarea v-model="form.message" rows="4" required class="w-full bg-[#0f172a] border border-white/10 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-[rgb(59,130,246)] focus:ring-1 focus:ring-[rgb(59,130,246)] transition-all"></textarea>
                        </div>
                        <div class="pt-4">
                            <button type="submit" :disabled="isSubmitting" class="w-full bg-gradient-to-r from-[rgb(59,130,246)] to-blue-600 hover:from-[rgb(37,99,235)] hover:to-blue-700 text-white font-bold py-4 px-6 rounded-xl shadow-lg shadow-[rgb(59,130,246)]/30 transition-all flex items-center justify-center transform hover:-translate-y-1">
                                <span v-if="!isSubmitting">Send Message</span>
                                <span v-else><i class="fa-solid fa-circle-notch fa-spin mr-2"></i> Sending...</span>
                            </button>
                        </div>
                        <div v-if="successMessage" class="mt-4 p-4 bg-green-500/10 border border-green-500/20 rounded-xl text-green-400 text-center font-bold animate-pulse">
                            {{ successMessage }}
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </AppLayout>
</template>
