<template>
  <div class="space-y-6 sm:space-y-8 animate-fade-in pb-12 sm:pb-16">
    <header class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-800">Log Aktivitas</h1>
        <p class="text-slate-500 font-medium mt-1 text-sm">Riwayat aktivitas sistem dan pengguna.</p>
      </div>
    </header>

    <!-- Filter -->
    <div class="glass-card-premium p-5 sm:p-6">
      <div class="flex flex-col sm:flex-row flex-wrap items-stretch sm:items-center gap-4">
        <div class="flex items-center gap-3">
          <span class="text-xs font-semibold text-slate-600 uppercase">Tipe</span>
          <div class="flex rounded-lg overflow-hidden border border-slate-200">
            <button 
              type="button"
              class="px-4 py-2 text-sm font-medium bg-brand text-white transition-colors"
              aria-pressed="true"
            >
              Semua
            </button>
          </div>
        </div>
        <div class="flex flex-wrap items-center gap-3">
          <label class="text-xs font-semibold text-slate-600 uppercase">Dari</label>
          <input 
            type="text" 
            placeholder="dd/mm/yyyy" 
            class="px-3 py-2 rounded-lg bg-slate-50 border border-slate-200 text-slate-800 text-sm font-medium placeholder:text-slate-400 focus:ring-2 focus:ring-brand/50 outline-none w-32"
          />
          <label class="text-xs font-semibold text-slate-600 uppercase">Sampai</label>
          <input 
            type="text" 
            placeholder="dd/mm/yyyy" 
            class="px-3 py-2 rounded-lg bg-slate-50 border border-slate-200 text-slate-800 text-sm font-medium placeholder:text-slate-400 focus:ring-2 focus:ring-brand/50 outline-none w-32"
          />
          <button 
            type="button"
            class="flex items-center gap-2 px-4 py-2 bg-brand text-white rounded-lg text-sm font-medium hover:bg-brand/90 transition-colors"
          >
            <Filter class="w-4 h-4" />
            Filter
          </button>
        </div>
      </div>
    </div>

    <div class="glass-card-premium overflow-hidden">
      <div class="p-8 sm:p-12 text-center">
        <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <ListTodo class="w-8 h-8 text-slate-400" />
        </div>
        <p class="text-slate-500 font-medium text-sm">Tidak ada aktivitas.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Filter, ListTodo } from 'lucide-vue-next';
</script>

<style scoped>
.animate-fade-in { animation: fadeIn 0.5s ease-out forwards; }
.animate-fly-in { animation: flyIn 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
.animate-delay-100 { animation-delay: 100ms; }
.animate-delay-200 { animation-delay: 200ms; }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes flyIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
</style>
