<template>
  <div class="space-y-6 animate-fade-in pb-12">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-800">Data Sensor</h1>
        <p class="text-slate-500 font-medium mt-1 text-sm">Log riwayat pembacaan sensor dari ESP32.</p>
      </div>
      <button @click="fetchLogs" :disabled="loading" class="flex items-center justify-center gap-2 px-4 py-2 bg-white border border-slate-200 rounded-lg hover:bg-slate-50 transition-colors text-sm font-medium text-slate-600 shrink-0 shadow-sm disabled:opacity-50" aria-label="Segarkan log">
        <RefreshCw :class="{'animate-spin': loading}" class="w-4 h-4 shrink-0" />
        Segarkan Data
      </button>
    </div>

    <div class="glass-card-premium overflow-hidden">
      <div class="overflow-x-auto -mx-4 sm:mx-0">
        <table class="w-full text-left min-w-[600px]">
          <thead>
            <tr class="text-xs font-bold text-slate-500 uppercase tracking-wider bg-slate-50 border-b border-slate-200">
              <th class="px-4 sm:px-6 py-4">Waktu</th>
              <th class="px-4 sm:px-6 py-4">Timbangan 1 (Kg)</th>
              <th class="px-4 sm:px-6 py-4">Timbangan 2 (Kg)</th>
              <th class="px-4 sm:px-6 py-4">Suhu (°C)</th>
              <th class="px-4 sm:px-6 py-4">Kelembapan (%)</th>
              <th class="px-4 sm:px-6 py-4 hidden md:table-cell">Dehumidifier</th>
              <th class="px-4 sm:px-6 py-4">Delta</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="(log, idx) in logs" :key="log.id" class="hover:bg-slate-50 transition-colors">
              <td class="px-4 sm:px-6 py-3 sm:py-4 text-sm font-medium text-slate-600 whitespace-nowrap">
                {{ formatDateTime(log.created_at) }}
              </td>
              <td class="px-4 sm:px-6 py-3 sm:py-4">
                <span class="text-sm font-bold text-slate-800">{{ log.weight }}</span>
              </td>
              <td class="px-4 sm:px-6 py-3 sm:py-4">
                <span class="text-sm font-bold text-slate-800">{{ log.weight2 ?? 0 }}</span>
              </td>
              <td class="px-4 sm:px-6 py-3 sm:py-4 text-sm font-medium text-slate-600">{{ log.temperature || '-' }}</td>
              <td class="px-4 sm:px-6 py-3 sm:py-4 text-sm font-medium text-slate-600">{{ log.humidity || '-' }}</td>
              <td class="px-4 sm:px-6 py-3 sm:py-4 hidden md:table-cell">
                 <span :class="log.dehumidifier_status ? 'text-emerald-600 bg-emerald-50 border-emerald-200' : 'text-slate-500 bg-slate-50 border-slate-200'" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-xs font-semibold uppercase border">
                  <span v-if="log.dehumidifier_status" class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                  {{ log.dehumidifier_status ? 'ON' : 'OFF' }}
                </span>
              </td>
              <td class="px-4 sm:px-6 py-3 sm:py-4">
                <div v-if="idx < logs.length - 1" class="flex flex-col gap-1 text-sm font-medium">
                  <div class="flex items-center gap-1" :class="getDeltaColor(log.weight, logs[idx+1].weight)">
                    <span class="text-[10px] text-slate-400 font-bold">T1:</span>
                    <component :is="getDeltaIcon(log.weight, logs[idx+1].weight)" class="w-3.5 h-3.5 shrink-0" />
                    {{ Math.abs(log.weight - logs[idx+1].weight).toFixed(2) }}
                  </div>
                  <div class="flex items-center gap-1" :class="getDeltaColor(log.weight2 || 0, logs[idx+1].weight2 || 0)">
                    <span class="text-[10px] text-slate-400 font-bold">T2:</span>
                    <component :is="getDeltaIcon(log.weight2 || 0, logs[idx+1].weight2 || 0)" class="w-3.5 h-3.5 shrink-0" />
                    {{ Math.abs((log.weight2 || 0) - (logs[idx+1].weight2 || 0)).toFixed(2) }}
                  </div>
                </div>
                <span v-else class="text-slate-400 text-sm">-</span>
              </td>
            </tr>
            <tr v-if="logs.length === 0">
              <td colspan="6" class="px-4 sm:px-8 py-12 text-center">
                <div class="flex flex-col items-center gap-4 max-w-xs mx-auto">
                  <div class="w-12 h-12 bg-slate-100 rounded-full flex items-center justify-center">
                    <Activity class="w-6 h-6 text-slate-400" />
                  </div>
                  <p class="text-slate-500 font-medium text-sm">Tidak ada data sensor.</p>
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
import { ref, onMounted } from 'vue';
import { RefreshCw, TrendingDown, TrendingUp, Minus, Activity } from 'lucide-vue-next';
import api from '../api';

const logs = ref([]);
const loading = ref(false);

const fetchLogs = async () => {
  loading.value = true;
  try {
    const res = await api.get('/sensor/history');
    logs.value = res.data.data;
  } catch (error) {
    console.error(error);
  } finally {
    loading.value = false;
  }
};

const formatDateTime = (str) => {
  const d = new Date(str);
  return d.toLocaleString('id-ID', { 
    day: '2-digit', month: 'short', 
    hour: '2-digit', minute: '2-digit', second: '2-digit' 
  });
};

const getDeltaColor = (curr, next) => {
  if (curr > next) return 'text-emerald-500';
  if (curr < next) return 'text-red-500';
  return 'text-slate-400';
};

const getDeltaIcon = (curr, next) => {
  if (curr > next) return TrendingUp;
  if (curr < next) return TrendingDown;
  return Minus;
};

onMounted(fetchLogs);
</script>
