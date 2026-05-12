<template>
  <div class="space-y-6 sm:space-y-8 animate-fade-in pb-12 sm:pb-16">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <div class="flex items-center gap-2 sm:gap-3 text-xs font-bold text-brand uppercase tracking-widest mb-1">
          <Calculator class="w-4 h-4 shrink-0" />
          <span>Strategy Engine</span>
        </div>
        <h1 class="text-2xl font-bold text-slate-800">EOQ & ROP Calculator</h1>
        <p class="text-slate-500 font-medium mt-1 text-sm">Hitung jumlah pesanan ekonomis dan titik pemesanan kembali.</p>
      </div>
      <div class="flex items-center gap-2 px-3 py-2 bg-amber-50 rounded-lg border border-amber-200 shrink-0">
        <Calculator class="w-4 h-4 text-amber-500" />
        <span class="text-xs font-semibold text-amber-700 uppercase tracking-wider">Auto Engine Aktif</span>
      </div>
    </div>

    <!-- Stats Table / Result List -->
    <div class="glass-card-premium overflow-hidden">
      <div class="overflow-x-auto -mx-4 sm:mx-0">
        <table class="w-full text-left min-w-[640px]">
          <thead>
            <tr class="text-xs font-bold text-slate-500 uppercase tracking-wider bg-slate-50 border-b border-slate-200">
              <th class="px-4 sm:px-6 py-4">Produk</th>
              <th class="px-4 sm:px-6 py-4 hidden md:table-cell">Permintaan Tahunan</th>
              <th class="px-4 sm:px-6 py-4">Biaya Pesan (S)</th>
              <th class="px-4 sm:px-6 py-4">Biaya Simpan (H)</th>
              <th class="px-4 sm:px-6 py-4 text-brand">EOQ</th>
              <th class="px-4 sm:px-6 py-4 text-amber-600">ROP</th>
              <th class="px-4 sm:px-6 py-4 text-right">Aksi</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="item in calculations" :key="item.id" class="hover:bg-slate-50 transition-colors">
              <td class="px-4 sm:px-6 py-4">
                <div class="font-bold text-slate-800 text-sm truncate max-w-[140px] sm:max-w-none">{{ item.product?.name || 'Unknown' }}</div>
              </td>
              <td class="px-4 sm:px-6 py-4 text-slate-600 text-sm font-medium hidden md:table-cell">{{ item.monthly_demand * 12 }} kg</td>
              <td class="px-4 sm:px-6 py-4 text-slate-600 text-sm font-medium">Rp{{ item.ordering_cost }}</td>
              <td class="px-4 sm:px-6 py-4 text-slate-600 text-sm font-medium">Rp{{ item.holding_cost }}</td>
              <td class="px-4 sm:px-6 py-4">
                <span class="bg-brand/10 text-brand outline outline-1 outline-brand/20 px-2.5 py-1 rounded-md font-semibold text-xs border border-transparent">
                  {{ item.eoq_result.toFixed(2) }} kg
                </span>
              </td>
              <td class="px-4 sm:px-6 py-4">
                <span class="bg-amber-50 text-amber-600 outline outline-1 outline-amber-200 px-2.5 py-1 rounded-md font-semibold text-xs border border-transparent">
                  {{ item.rop_result.toFixed(2) }} kg
                </span>
              </td>
              <td class="px-4 sm:px-6 py-4 text-right">
                 <button @click="handleDelete(item.id)" class="inline-flex p-2 text-slate-400 hover:text-red-500 hover:bg-red-50 rounded-lg transition-colors" aria-label="Hapus"><Trash2 class="w-4 h-4" /></button>
              </td>
            </tr>
            <tr v-if="calculations.length === 0">
              <td colspan="7" class="px-4 py-12 text-center">
                <div class="flex flex-col items-center gap-4 max-w-xs mx-auto">
                  <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center">
                    <Calculator class="w-8 h-8 text-slate-400" />
                  </div>
                  <p class="text-slate-500 font-medium text-sm">Belum ada kalkulasi tersimpan.</p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Calculation Form -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 sm:gap-6">
      <div class="lg:col-span-2 glass-card-premium p-5 sm:p-6">
        <h2 class="font-bold text-slate-800 text-lg mb-5 flex items-center gap-2">
          <TrendingUp class="w-5 h-5 text-brand shrink-0" />
          Parameter Input
        </h2>
        <form @submit.prevent="handleCalculate" class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="md:col-span-2">
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Pilih Produk</label>
            <select v-model="form.product_id" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 outline-none focus:ring-2 focus:ring-brand/50 font-medium text-slate-800 text-sm" required>
              <option value="" disabled>Pilih produk untuk dikalkulasi...</option>
              <option v-for="p in products" :key="p.id" :value="p.id">{{ p.name }} (Stok: {{ p.actual_stock }}kg)</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Permintaan Bulanan (kg)</label>
            <input v-model.number="form.monthly_demand" type="number" step="0.1" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 outline-none focus:ring-2 focus:ring-brand/50 font-medium text-slate-800 text-sm" required />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Biaya Pesan (Rp)</label>
            <input v-model.number="form.ordering_cost" type="number" placeholder="Rp" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 outline-none focus:ring-2 focus:ring-brand/50 font-medium text-slate-800 text-sm placeholder:text-slate-400" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Biaya Simpan (Rp)</label>
            <input v-model.number="form.holding_cost" type="number" placeholder="Rp" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 outline-none focus:ring-2 focus:ring-brand/50 font-medium text-slate-800 text-sm placeholder:text-slate-400" />
          </div>

           <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Lead Time (hari)</label>
            <input v-model.number="form.lead_time_days" type="number" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 outline-none focus:ring-2 focus:ring-brand/50 font-medium text-slate-800 text-sm" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Safety Stock (kg)</label>
            <input v-model.number="form.safety_stock" type="number" step="0.1" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2.5 outline-none focus:ring-2 focus:ring-brand/50 font-medium text-slate-800 text-sm" />
          </div>

          <div class="md:col-span-2 mt-2">
            <button type="submit" :disabled="loading" class="w-full bg-brand hover:bg-brand/90 text-white font-semibold text-sm py-2.5 rounded-lg flex items-center justify-center gap-2 transition-colors disabled:opacity-50">
              <RefreshCw v-if="loading" class="w-4 h-4 animate-spin shrink-0" />
              Hitung & Simpan Parameter
            </button>
          </div>
        </form>
      </div>

      <div class="glass-card-premium p-5 sm:p-6 bg-slate-900 text-white border-0">
        <h2 class="font-bold text-lg mb-5 text-white">Rumus</h2>
        <div class="space-y-4">
          <div class="p-4 bg-slate-800 rounded-lg border border-slate-700">
            <p class="text-xs text-slate-400 uppercase font-semibold mb-1">EOQ Formula</p>
            <p class="text-xl font-mono text-brand">√((2 × D × S) / H)</p>
            <p class="text-[10px] mt-2 text-slate-400 font-medium">D = Permintaan Tahunan, S = Biaya Pesan, H = Biaya Simpan.</p>
          </div>

          <div class="p-4 bg-slate-800 rounded-lg border border-slate-700">
            <p class="text-xs text-slate-400 uppercase font-semibold mb-1">ROP Formula</p>
            <p class="text-xl font-mono text-brand">(d × L) + SS</p>
            <p class="text-[10px] mt-2 text-slate-400 font-medium">d = Permintaan/hari, L = Lead time, SS = Safety stock.</p>
          </div>
          
          <div class="p-3 bg-slate-800/50 rounded-lg italic text-xs leading-relaxed text-slate-400 font-medium">
            Economic Order Quantity (EOQ) meminimalkan total biaya antara biaya penyimpanan dan biaya pemesanan.
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue';
import { Calculator, TrendingUp, RefreshCw, Trash2 } from 'lucide-vue-next';
import api from '../api';

const products = ref([]);
const calculations = ref([]);
const loading = ref(false);

const form = reactive({
  product_id: '',
  monthly_demand: 0,
  ordering_cost: 50000,
  holding_cost: 2000,
  lead_time_days: 7,
  safety_stock: 1
});

const fetchData = async () => {
  try {
    const [pRes, cRes] = await Promise.all([
      api.get('/products'),
      api.get('/eoq-rop')
    ]);
    products.value = pRes.data.data;
    calculations.value = cRes.data.data;
  } catch (error) {
    console.error(error);
  }
};

const handleCalculate = async () => {
  loading.value = true;
  try {
    await api.post('/eoq-rop/calculate', form);
    await fetchData();
    alert('Kalkulasi berhasil disimpan!');
  } catch (error) {
    alert('Gagal menghitung. Pastikan data input valid.');
  } finally {
    loading.value = false;
  }
};

const handleDelete = async (id) => {
  if (confirm('Yakin ingin menghapus data perhitungan ini?')) {
    try {
      await api.delete(`/eoq-rop/${id}`);
      await fetchData();
    } catch (error) {
      alert('Gagal menghapus data. Periksa sistem jaringan Anda.');
    }
  }
};

onMounted(fetchData);
</script>
