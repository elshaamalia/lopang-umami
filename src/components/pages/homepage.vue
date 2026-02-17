<script setup>
import { RouterLink } from 'vue-router'
import { products } from '../../data/product'
import { useCartStore } from '../../stores/cartStore'

const cartStore = useCartStore()
const featuredProducts = products.slice(0, 5) // Ambil 5 produk untuk row atas
</script>

<template>
  <div class="min-h-screen bg-white">
    <div class="bg-brand-red text-white text-center py-2 text-xs font-bold uppercase tracking-widest">
      Free Shipping on Orders Over Rp 150k — Limited Time!
    </div>

    <header class="relative bg-[#fad1a5] overflow-hidden group">
      <div class="container mx-auto px-6 py-16 md:py-24 flex flex-col items-center text-center relative z-10">
        <h1 class="font-serif italic text-white text-5xl md:text-8xl mb-4 drop-shadow-md">
          Lopang <span class="not-italic font-bold text-brand-red">Umami</span>
        </h1>
        <p class="text-brand-red font-bold text-xl md:text-2xl mb-8 uppercase tracking-tighter">
          Valentine's Sushi Gift Edit
        </p>
        <button class="bg-brand-red text-white px-10 py-4 rounded-md font-bold hover:scale-105 transition shadow-xl">
          SHOP NOW
        </button>
      </div>
      <img src="https://images.unsplash.com/photo-1579871494447-9811cf80d66c?w=800" class="absolute top-0 right-0 w-64 opacity-20 -rotate-12" />
      <img src="https://images.unsplash.com/photo-1583623025817-d180a2221d0a?w=800" class="absolute bottom-0 left-0 w-64 opacity-20 rotate-12" />
    </header>

    <section class="container mx-auto px-4 -mt-10 relative z-20">
      <div class="grid grid-cols-2 md:grid-cols-5 gap-2">
        <div v-for="(p, i) in featuredProducts" :key="i" class="relative group cursor-pointer overflow-hidden rounded-sm h-64">
          <img :src="p.image" class="w-full h-full object-cover group-hover:scale-110 transition duration-700" />
          <div class="absolute inset-0 bg-black/20 group-hover:bg-black/40 transition"></div>
          <div class="absolute bottom-4 left-4 text-white">
            <p class="text-[10px] font-bold uppercase leading-none opacity-80">{{ p.category }}</p>
            <h3 class="font-serif text-lg leading-tight">{{ p.name }}</h3>
          </div>
        </div>
      </div>
    </section>

    <section class="container mx-auto px-4 py-16">
      <div class="flex justify-between items-end mb-8">
        <div>
          <h2 class="text-3xl font-bold uppercase tracking-tighter">Limited-Time Indulgences</h2>
          <p class="text-gray-500 italic">From that won't last</p>
        </div>
        <a href="#" class="text-sm font-bold border-b-2 border-brand-red pb-1">View All</a>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div v-for="p in products.slice(0, 3)" :key="p.id" class="group">
          <div class="relative overflow-hidden rounded-lg aspect-square bg-gray-100 mb-4">
            <span class="absolute top-4 left-4 bg-white px-3 py-1 text-xs font-black rounded-full z-10 shadow-sm italic">
              20% OFF
            </span>
            <img :src="p.image" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
          </div>
          <h4 class="font-bold text-center uppercase tracking-tighter text-sm">{{ p.name }}</h4>
          <p class="text-center text-gray-400 text-xs italic">{{ p.description }}</p>
        </div>
      </div>
    </section>
  </div>
</template>