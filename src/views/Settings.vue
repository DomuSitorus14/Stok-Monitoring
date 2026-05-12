<template>
  <div class="max-w-5xl space-y-6 sm:space-y-8 animate-fade-in pb-12 sm:pb-16">
    <header>
      <h1 class="text-2xl font-bold text-slate-800">Pengaturan Sistem</h1>
      <p class="text-slate-500 font-medium mt-1 text-sm">
        Konfigurasi bot Telegram, batas sensor, dan parameter sistem.
      </p>
    </header>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-5 sm:gap-6">
      <!-- Pengaturan Telegram Bot -->
      <div class="glass-card-premium p-5 sm:p-6 flex flex-col">
        <div class="flex items-center gap-3 mb-5">
          <div class="w-10 h-10 rounded-lg bg-sky-50 flex items-center justify-center border border-sky-100 shrink-0">
            <Send class="w-5 h-5 text-sky-500" />
          </div>
          <div class="min-w-0">
            <h2 class="font-bold text-slate-800 text-lg">Telegram Bot</h2>
            <p class="text-xs font-medium text-slate-500 mt-0.5">Notifikasi & alert</p>
          </div>
        </div>
        <form @submit.prevent="saveSettings" class="space-y-4 flex-1">
          <div class="space-y-1">
            <label class="block text-xs font-semibold text-slate-600 uppercase">Token Bot Telegram</label>
            <input v-model="settings.telegram_bot_token" type="password" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 focus:ring-2 focus:ring-brand/50 outline-none font-medium text-slate-800 text-sm" placeholder="Token Bot Telegram" aria-label="Token Bot Telegram" />
            <p class="text-[11px] text-slate-500 mt-1">Dapatkan dari @BotFather di Telegram</p>
          </div>
          <div class="space-y-1">
            <label class="block text-xs font-semibold text-slate-600 uppercase">Chat ID Telegram</label>
            <input v-model="settings.telegram_chat_id" type="text" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 focus:ring-2 focus:ring-brand/50 outline-none font-medium text-slate-800 text-sm" placeholder="Chat ID Telegram" aria-label="Chat ID Telegram" />
            <p class="text-[11px] text-slate-500 mt-1">Gunakan @userinfobot untuk mendapatkan Chat ID</p>
          </div>
        </form>
      </div>

      <!-- Pengaturan Sensor & Batas -->
      <div class="glass-card-premium p-5 sm:p-6 flex flex-col">
        <div class="flex items-center gap-3 mb-5">
          <div class="w-10 h-10 rounded-lg bg-amber-50 flex items-center justify-center border border-amber-100 shrink-0">
            <Sliders class="w-5 h-5 text-amber-500" />
          </div>
          <div class="min-w-0">
            <h2 class="font-bold text-slate-800 text-lg">Sensor & Batas</h2>
            <p class="text-xs font-medium text-slate-500 mt-0.5">Batas kelembapan & stok</p>
          </div>
        </div>
        <form @submit.prevent="saveSettings" class="space-y-4 flex-1">
          <div class="space-y-1 pt-2">
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-2">Kelembapan Maks (%)</label>
            <input v-model="settings.humidity_threshold" type="number" step="0.1" min="0" max="100" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 focus:ring-2 focus:ring-brand/50 outline-none font-medium text-slate-800 text-sm" aria-label="Batas kelembapan maksimal" placeholder="Contoh: 84" />
            <p class="text-[11px] text-slate-500 mt-1">Relay akan ON jika di atas atau sama dengan angka ini (contoh: 84)</p>
          </div>
          <div class="space-y-1 mt-4">
            <label class="block text-xs font-semibold text-slate-600 uppercase">Batas Minimal Stok Telegram Timbangan 1 (kg)</label>
            <input v-model="settings.default_min_stock_1" type="number" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 focus:ring-2 focus:ring-brand/50 outline-none font-medium text-slate-800 text-sm" aria-label="Batas stok untuk peringatan telegram timbangan 1" />
            <p class="text-[11px] text-slate-500 mt-1">Jika stok Timbangan 1 mencapai ini, notifikasi otomatis dikirim ke Telegram tanpa butuh ubah kode.</p>
          </div>
          <div class="space-y-1 mt-4">
            <label class="block text-xs font-semibold text-slate-600 uppercase">Batas Minimal Stok Telegram Timbangan 2 (kg)</label>
            <input v-model="settings.default_min_stock_2" type="number" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 focus:ring-2 focus:ring-brand/50 outline-none font-medium text-slate-800 text-sm" aria-label="Batas stok untuk peringatan telegram timbangan 2" />
            <p class="text-[11px] text-slate-500 mt-1">Jika stok Timbangan 2 mencapai ini, notifikasi otomatis dikirim ke Telegram.</p>
          </div>
        </form>
      </div>
    </div>

    <div class="flex justify-end">
      <button type="button" @click="saveSettings" :disabled="loading" class="flex items-center gap-2 px-6 py-2.5 bg-brand text-white rounded-lg text-sm font-semibold hover:bg-brand/90 transition-colors disabled:opacity-50" aria-label="Simpan semua pengaturan">
        <Save class="w-4 h-4 shrink-0" />
        Simpan Pengaturan
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive } from 'vue';
import { Sliders, Send, Save } from 'lucide-vue-next';
import api from '../api';

const loading = ref(false);
const settings = reactive({
  humidity_threshold: 35,
  default_min_stock_1: 5,
  default_min_stock_2: 5,
  telegram_bot_token: '',
  telegram_chat_id: ''
});

const fetchSettings = async () => {
  try {
    const res = await api.get('/settings');
    Object.assign(settings, res.data.data);
  } catch (error) {
    console.error('Core configuration pull failed:', error);
  }
};

const saveSettings = async () => {
  loading.value = true;
  try {
    await api.post('/settings', settings);
    alert('Core protocols successfully synchronized.');
  } catch (error) {
    alert('Security error: Failed to commit protocols to central core.');
  } finally {
    loading.value = false;
  }
};

onMounted(fetchSettings);
</script>
