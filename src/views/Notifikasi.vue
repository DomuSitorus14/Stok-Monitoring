<template>
  <div class="space-y-6 sm:space-y-8 animate-fade-in pb-12 sm:pb-16">
    <header class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-800">Notifikasi</h1>
        <p class="text-slate-500 font-medium mt-1 text-sm">Kelola notifikasi dan pengujian Telegram.</p>
      </div>
      <div class="flex flex-wrap items-center gap-3">
        <select 
          v-model="filterTipe" 
          class="px-3 py-2 rounded-lg bg-white border border-slate-200 text-slate-800 text-sm font-medium focus:ring-2 focus:ring-brand/50 outline-none"
        >
          <option value="">Semua Tipe</option>
          <option value="telegram">Telegram</option>
          <option value="sistem">Sistem</option>
        </select>
        <button 
          type="button"
          class="flex items-center gap-2 px-4 py-2 bg-brand text-white rounded-lg text-sm font-medium hover:bg-brand/90 transition-colors"
        >
          <Send class="w-4 h-4 shrink-0" />
          Kirim Test Telegram
        </button>
      </div>
    </header>

    <div class="glass-card-premium overflow-hidden">
      <div class="overflow-x-auto -mx-4 sm:mx-0">
        <table class="w-full text-left min-w-[640px]" role="table" aria-label="Tabel notifikasi">
          <thead>
            <tr class="text-xs font-bold text-slate-500 uppercase tracking-wider bg-slate-50 border-b border-slate-200">
              <th class="px-4 sm:px-6 py-4">NO</th>
              <th class="px-4 sm:px-6 py-4">WAKTU</th>
              <th class="px-4 sm:px-6 py-4">TIPE</th>
              <th class="px-4 sm:px-6 py-4">PESAN</th>
              <th class="px-4 sm:px-6 py-4">STATUS</th>
              <th class="px-4 sm:px-6 py-4 text-right">AKSI</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-if="items.length === 0">
              <td colspan="6" class="px-4 py-16 text-center">
                <div class="flex flex-col items-center gap-4 max-w-xs mx-auto">
                  <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center">
                    <Bell class="w-8 h-8 text-slate-400" />
                  </div>
                  <p class="text-slate-500 font-medium text-sm">Tidak ada notifikasi.</p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { Bell, Send } from 'lucide-vue-next';

const filterTipe = ref('');
const items = ref([]);
</script>

<style scoped>
.animate-fade-in { animation: fadeIn 0.5s ease-out forwards; }
.animate-fly-in { animation: flyIn 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
.animate-delay-100 { animation-delay: 100ms; }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes flyIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
</style>
