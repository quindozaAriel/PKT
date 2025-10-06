<script setup lang="ts">
import { dashboard, login, register } from '@/routes';
import { Link } from '@inertiajs/vue3';

import { onMounted, onUnmounted, ref } from 'vue';
const scrolled = ref(false);
const handleScroll = () => {
    scrolled.value = window.scrollY > 50;
};
onMounted(() => window.addEventListener('scroll', handleScroll));
onUnmounted(() => window.removeEventListener('scroll', handleScroll));
</script>
<template>
    <!-- Navigation -->
    <nav
        class="fixed top-0 left-0 z-50 flex w-full items-center justify-between px-6 py-4 transition-all duration-300"
        :class="{
            'bg-white text-gray-800 shadow-md': scrolled,
            'bg-transparent text-white': !scrolled,
        }"
    >
        <div class="text-xl font-bold">PKT.ORG</div>
        <div class="flex gap-4">
            <Link
                v-if="$page.props.auth.user"
                :href="dashboard()"
                class="rounded-sm border border-current px-5 py-1.5 text-sm transition hover:bg-current/10"
                >Dashboard</Link
            >
            <template v-else>
                <Link
                    :href="login()"
                    class="rounded-sm border border-transparent px-5 py-1.5 text-sm transition hover:bg-current/10"
                    >Log in</Link
                >
                <Link
                    :href="register()"
                    class="rounded-sm border border-current px-5 py-1.5 text-sm transition hover:bg-current/10"
                    >Register</Link
                >
            </template>
        </div>
    </nav>

    <!-- Hero Section -->
    <section
        class="relative flex min-h-screen flex-col items-center justify-center overflow-hidden bg-gray-600 px-6 text-center"
    >
        <div
            class="absolute inset-0 bg-[url('/images/hotel-riu-palace-cabo.jpg')] bg-cover bg-center opacity-30"
        ></div>
        <div class="absolute inset-0 bg-black/50"></div>

        <div class="relative z-10 max-w-3xl">
            <h1 class="mb-4 text-4xl font-bold text-white md:text-6xl">
                Phi Tau X Trip 2026
            </h1>
            <p class="mb-2 text-lg text-gray-200 md:text-2xl">
                April 30th – May 3rd, 2026
            </p>
            <p class="text-md mb-8 text-gray-200 md:text-lg">
                RIU Palace Cabo San Lucas, Los Cabos, Mexico
            </p>
            <a
                href="https://www.riu.com/en/hotel/mexico/los-cabos/hotel-riu-palace-cabo-san-lucas"
                target="_blank"
                class="inline-block rounded-lg bg-blue-600 px-8 py-3 text-white shadow transition hover:bg-blue-700"
                >View Resort Details</a
            >
        </div>
    </section>

    <!-- Main Content -->
    <main class="font-sans">
<!-- Accommodation / Rates -->
<section class="relative bg-white py-32">
  <div class="absolute inset-0">
    <!-- Optional subtle pattern or gradient -->
    <div class="bg-gradient-to-b from-white via-white/90 to-white/80"></div>
  </div>

  <div class="relative max-w-7xl mx-auto px-6">
    <h2 class="text-4xl font-semibold text-[#1b1b18] text-center mb-20">
      Accommodation & Rates
    </h2>

    <div class="grid gap-12 md:grid-cols-2">
      <!-- Modern Glass Card -->
      <div
        class="relative rounded-3xl bg-white/80 backdrop-blur-md p-10 shadow-2xl hover:shadow-3xl transition transform hover:-translate-y-3"
      >
        <h3 class="text-3xl font-bold mb-4 text-[#1b1b18]">April 30 – May 1, 2026</h3>
        <p class="text-gray-600 mb-6">Junior Suite (SJSB) – 15 Rooms</p>
        <ul class="space-y-2 text-gray-700 text-left">
          <li><strong>Single:</strong> $321.67 USD - 1 Adult</li>
          <li><strong>Double:</strong> $443.68 USD - 2 Adults</li>
          <li><strong>Triple:</strong> $632.24 USD - 3 Adults</li>
          <li><strong>Children (2–12):</strong> $110.92 USD/night</li>
          <li><strong>Infant (0–1):</strong> Free</li>
        </ul>
      </div>

      <div
        class="relative rounded-3xl bg-white/80 backdrop-blur-md p-10 shadow-2xl hover:shadow-3xl transition transform hover:-translate-y-3"
      >
        <h3 class="text-3xl font-bold mb-4 text-[#1b1b18]">May 1 – May 3, 2026</h3>
        <p class="text-gray-600 mb-6">Junior Suite (SJSB) – 15 Rooms</p>
        <ul class="space-y-2 text-gray-700 text-left">
          <li><strong>Single:</strong> $280.04 USD - 1 Adult</li>
          <li><strong>Double:</strong> $386.26 USD - 2 Adults</li>
          <li><strong>Triple:</strong> $550.42 USD - 3 Adults</li>
          <li><strong>Children (2–12):</strong> $96.57 USD/night</li>
          <li><strong>Infant (0–1):</strong> Free</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- Gratuities / Extras -->
<section class="relative bg-gray-50 py-32">
  <div class="relative max-w-7xl mx-auto px-6">
    <h2 class="text-4xl font-semibold text-[#1b1b18] text-center mb-20">
      Gratuities & Extras
    </h2>

    <div class="grid gap-10 md:grid-cols-3">
      <div class="rounded-3xl bg-white/80 backdrop-blur-md p-8 shadow-2xl hover:shadow-3xl transform hover:-translate-y-3 transition">
        <h3 class="font-semibold mb-3 text-[#1b1b18]">Complimentary Guests</h3>
        <p class="text-gray-700 text-sm">
          1 guest free for every 10 paying guests. Children don’t count as paying passengers.
        </p>
      </div>

      <div class="rounded-3xl bg-white/80 backdrop-blur-md p-8 shadow-2xl hover:shadow-3xl transform hover:-translate-y-3 transition">
        <h3 class="font-semibold mb-3 text-[#1b1b18]">Room Upgrades</h3>
        <p class="text-gray-700 text-sm">
          1 complimentary room upgrade for every 10 rooms booked. Max 6 upgrades per group.
        </p>
      </div>

      <div class="rounded-3xl bg-white/80 backdrop-blur-md p-8 shadow-2xl hover:shadow-3xl transform hover:-translate-y-3 transition">
        <h3 class="font-semibold mb-3 text-[#1b1b18]">VIP Amenities</h3>
        <p class="text-gray-700 text-sm">
          Welcome sign, fruits & wine, private check-in for 20+ rooms arriving together.
        </p>
      </div>

      <div class="rounded-3xl bg-white/80 backdrop-blur-md p-8 shadow-2xl hover:shadow-3xl transform hover:-translate-y-3 transition">
        <h3 class="font-semibold mb-3 text-[#1b1b18]">Cocktail Hour</h3>
        <p class="text-gray-700 text-sm">
          1 hour semi-private cocktail with cold canapés for 5+ rooms. Schedule coordinated with MICE Manager.
        </p>
      </div>

      <div class="rounded-3xl bg-white/80 backdrop-blur-md p-8 shadow-2xl hover:shadow-3xl transform hover:-translate-y-3 transition">
        <h3 class="font-semibold mb-3 text-[#1b1b18]">Renova Spa</h3>
        <p class="text-gray-700 text-sm">
          Complimentary 25-min massage for group leader. $35 USD spa credit per person for combination massage.
        </p>
      </div>

      <div class="rounded-3xl bg-white/80 backdrop-blur-md p-8 shadow-2xl hover:shadow-3xl transform hover:-translate-y-3 transition">
        <h3 class="font-semibold mb-3 text-[#1b1b18]">WiFi & Connectivity</h3>
        <p class="text-gray-700 text-sm">
          Free WiFi in common areas, up to 2 devices per room.
        </p>
      </div>
    </div>
  </div>
</section>



        <!-- Footer -->
        <footer class="bg-white py-12">
            <div
                class="mx-auto max-w-6xl px-6 text-center text-sm text-gray-500"
            >
                Organized by <strong> <a href="/" class="text-blue-600 hover:underline">PKT.ORG</a> </strong>
            </div>
        </footer>
    </main>
</template>
