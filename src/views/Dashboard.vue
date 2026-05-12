<template>
  <div class="space-y-6 animate-fade-in pb-12">
    <!-- Header: Dashboard Monitoring -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-800">
          Dashboard Monitoring
        </h1>
        <p class="text-slate-500 font-medium mt-1 text-sm">
          Pemantauan real-time berat stok, suhu, kelembapan, dan kontrol dehumidifier.
        </p>
      </div>
      
      <button 
        @click="fetchData" 
        :disabled="loading"
        class="flex items-center gap-2 px-4 py-2 bg-brand text-white rounded-lg text-sm font-medium hover:bg-brand/90 transition-colors shrink-0 disabled:opacity-50 shadow-sm"
        aria-busy="loading"
      >
        <RefreshCw :class="{'animate-spin': loading}" class="w-4 h-4 shrink-0" />
        <span>Resync</span>
      </button>
    </div>


    <!-- Status indicators removed based on user request -->


    <!-- Grafik: Riwayat Berat + Suhu & Kelembapan (light) -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-4 sm:gap-6 mt-4">
      <div class="lg:col-span-2 glass-card-premium p-5 lg:p-6 flex flex-col">
        <h2 class="font-bold text-slate-800 text-lg mb-1">Riwayat Berat Stok (kg)</h2>
        <p class="text-xs text-slate-500 mb-6">Pembaruan data (hanya jika ada perubahan / batas interval minimum) realtime</p>
        
        <div class="flex-1 flex flex-col sm:flex-row gap-6">
          <div class="flex-1 flex flex-col gap-4 relative">
            <Weight class="w-24 h-24 text-cyan-600/5 absolute -right-4 -bottom-4 z-0 pointer-events-none" />
            
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 relative z-10">
              <!-- Loadcell 1 -->
              <div class="bg-cyan-50 border border-cyan-100 rounded-xl p-4 flex flex-col items-center justify-center text-center shadow-sm">
                <span class="text-xs font-bold text-cyan-800 tracking-widest uppercase mb-1">Timbangan 1</span>
                <div class="flex items-baseline justify-center gap-2">
                  <span class="text-5xl lg:text-6xl font-black text-cyan-600 tracking-tighter">{{ stats.weight || '0.0' }}</span>
                  <span class="text-lg font-bold text-cyan-700">kg</span>
                </div>
              </div>

              <!-- Loadcell 2 -->
              <div class="bg-emerald-50 border border-emerald-100 rounded-xl p-4 flex flex-col items-center justify-center text-center shadow-sm">
                <span class="text-xs font-bold text-emerald-800 tracking-widest uppercase mb-1">Timbangan 2</span>
                <div class="flex items-baseline justify-center gap-2">
                  <span class="text-5xl lg:text-6xl font-black text-emerald-600 tracking-tighter">{{ stats.weight2 || '0.0' }}</span>
                  <span class="text-lg font-bold text-emerald-700">kg</span>
                </div>
              </div>
            </div>

            <div class="mt-auto flex items-center justify-center pt-2">
               <div class="flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-white text-slate-600 border border-slate-100 shadow-sm text-xs font-semibold">
                  <Clock class="w-3.5 h-3.5 text-slate-400" />
                  <span>Update: {{ logs.length > 0 ? formatTime(logs[0].created_at) : '-' }}</span>
               </div>
            </div>
          </div>

          <div class="flex-1 flex flex-col justify-center space-y-2 lg:pl-2">
             <h3 class="text-[10px] font-bold text-slate-500 uppercase tracking-widest mb-1">5 Riwayat Terakhir</h3>
             <div v-for="(log, idx) in logs.slice(0, 5)" :key="log.id" class="flex flex-col p-3 rounded-lg bg-slate-50 border border-slate-200 hover:bg-slate-100 transition-colors">
               <div class="flex items-center justify-between mb-1">
                 <div class="flex items-center gap-2.5">
                   <span class="w-1.5 h-1.5 rounded-full" :class="idx === 0 ? 'bg-emerald-500 animate-pulse' : 'bg-slate-400'"></span>
                   <span class="text-sm font-semibold text-slate-600">{{ formatTime(log.created_at) }}</span>
                 </div>
               </div>
               <div class="flex items-center justify-between text-xs mt-1 px-4">
                 <span class="text-cyan-700 font-bold">T1: {{ log.weight }} kg</span>
                 <span class="text-emerald-700 font-bold">T2: {{ log.weight2 ?? 0 }} kg</span>
               </div>
             </div>
             <div v-if="logs.length === 0" class="text-sm text-slate-400 p-3 italic text-center bg-slate-50 rounded-lg border border-slate-100">Belum ada riwayat data.</div>
          </div>
        </div>
      </div>

      <div class="glass-card-premium p-5 lg:p-6 flex flex-col">
        <h2 class="font-bold text-slate-800 text-lg mb-1">Suhu & Kelembapan</h2>
        <p class="text-xs text-slate-500 mb-6">Berdasarkan DHT22</p>
        
        <div class="flex-1 flex flex-col justify-center gap-4 mb-6">
          <div class="flex items-center justify-between p-4 sm:p-5 rounded-xl bg-rose-50 border border-rose-100">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-lg bg-white flex items-center justify-center text-rose-500 shadow-sm shrink-0">
                <Thermometer class="w-5 h-5" />
              </div>
              <span class="font-bold text-slate-700 text-sm">Suhu Ruangan</span>
            </div>
            <div class="text-right">
              <span class="text-2xl sm:text-3xl font-bold text-slate-800">{{ stats.temperature || '0.0' }}</span>
              <span class="font-medium text-slate-500 ml-1 text-sm">°C</span>
            </div>
          </div>

          <div class="flex items-center justify-between p-4 sm:p-5 rounded-xl bg-blue-50 border border-blue-100">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-lg bg-white flex items-center justify-center text-blue-500 shadow-sm shrink-0">
                <Droplets class="w-5 h-5" />
              </div>
              <span class="font-bold text-slate-700 text-sm">Kelembapan</span>
            </div>
            <div class="text-right">
              <span class="text-2xl sm:text-3xl font-bold text-slate-800">{{ stats.humidity || '0.0' }}</span>
              <span class="font-medium text-slate-500 ml-1 text-sm">%</span>
            </div>
          </div>
        </div>

        <div class="mt-auto p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between">
          <span class="text-xs font-semibold text-slate-600 uppercase tracking-wide">Status Dehumidifier</span>
          <span :class="stats.dehumidifier === 'AKTIF' ? 'text-emerald-600 bg-emerald-100' : 'text-slate-500 bg-slate-200'" class="text-[11px] px-2 py-1 rounded-md font-bold flex items-center gap-1.5 uppercase">
            <span v-if="stats.dehumidifier === 'AKTIF'" class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
            {{ stats.dehumidifier === 'AKTIF' ? 'AKTIF' : 'MATI' }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, onUnmounted } from 'vue';
import { 
  Weight, Thermometer, Droplets, Zap, 
  RefreshCw, PackageSearch, Activity,
  Clock, ArrowUpRight
} from 'lucide-vue-next';
import api from '../api';

const logs = ref([]);
const stats = ref({});
const loading = ref(false);
const chartReady = ref(false); /* Kept for compatibility if used elsewhere */
let pollInterval = null;

const summaryCards = computed(() => [
  {
    title: 'Berat Stok',
    value: stats.value.weight ?? '0.0',
    unit: 'kg',
    meta: 'Min: 1 kg',
    progress: Math.min(Math.round(((parseFloat(stats.value.weight) || 0) / 40) * 100), 100),
    icon: Weight,
    borderColor: 'border-l-emerald-500',
    bgColor: 'bg-amber-500/20',
    iconColor: 'text-amber-400',
    barColor: 'bg-emerald-500'
  },
  {
    title: 'Suhu',
    value: stats.value.temperature ?? '0.0',
    unit: '°C',
    meta: 'Ruang Penyimpanan',
    progress: Math.min(Math.round(((parseFloat(stats.value.temperature) || 0) / 50) * 100), 100),
    icon: Thermometer,
    borderColor: 'border-l-amber-500',
    bgColor: 'bg-rose-500/20',
    iconColor: 'text-rose-400',
    barColor: 'bg-amber-500'
  },
  {
    title: 'Kelembapan',
    value: stats.value.humidity ?? '0.0',
    unit: '%',
    meta: 'Batas: 35%',
    progress: stats.value.humidity || 0,
    icon: Droplets,
    borderColor: 'border-l-blue-500',
    bgColor: 'bg-blue-500/20',
    iconColor: 'text-blue-400',
    barColor: 'bg-blue-500'
  },
  {
    title: 'Dehumidifier',
    value: stats.value.dehumidifier === 'AKTIF' ? 'AKTIF' : 'MATI',
    unit: '',
    meta: 'Kontrol Otomatis',
    progress: stats.value.dehumidifier === 'AKTIF' ? 100 : 0,
    icon: Zap,
    borderColor: 'border-l-violet-500',
    bgColor: 'bg-violet-500/20',
    iconColor: 'text-violet-400',
    barColor: 'bg-violet-500'
  }
]);


const fetchData = async () => {
  loading.value = true;
  try {
    const [statsRes, chartRes] = await Promise.all([
      api.get('/dashboard'),
      api.get('/dashboard/charts')
    ]);
    stats.value = statsRes.data.summary;
    logs.value = chartRes.data.data;
    chartReady.value = true;
  } catch (error) {
    console.error('Data ingestion failure:', error);
  } finally {
    loading.value = false;
  }
};

const formatTime = (dateStr) => {
  if (!dateStr) return '-';
  const d = new Date(dateStr);
  return d.toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false });
};

const getStatusText = (log) => {
  if (log.weight <= 0.5) return 'Depleted Critical';
  if (log.weight < 5) return 'Stock Low';
  return 'Nominal State';
};

const getStatusColor = (log) => {
  if (log.weight <= 0.5) return 'bg-red-500';
  if (log.weight < 5) return 'bg-amber-500';
  return 'bg-emerald-500';
};

onMounted(() => {
  fetchData();
  pollInterval = setInterval(fetchData, 10000); // Diubah menjadi 10 detik karena Arduino akan hit saat ada perubahan saja
});

onUnmounted(() => {
  if (pollInterval) clearInterval(pollInterval);
});
</script>

<style scoped>
.animate-fade-in {
  animation: fadeIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-delay-100 { animation-delay: 100ms; }
.animate-delay-200 { animation-delay: 200ms; }
.animate-delay-300 { animation-delay: 300ms; }
.animate-delay-400 { animation-delay: 400ms; }
.animate-delay-500 { animation-delay: 500ms; }
.animate-delay-600 { animation-delay: 600ms; }
</style>
