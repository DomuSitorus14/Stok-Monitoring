<template>
  <div class="space-y-6 sm:space-y-8 animate-fade-in pb-12 sm:pb-16">
    <!-- Header with Breadcrumbs & Action -->
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-800">Data Produk</h1>
        <p class="text-slate-500 font-medium mt-1 text-sm">
          Daftar produk dan parameter stok sistem.
        </p>
      </div>
      
      <div class="flex flex-col xs:flex-row items-stretch xs:items-center gap-3">
        <div class="relative hidden xl:block flex-1 xl:flex-initial">
          <Search class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-slate-400" aria-hidden="true" />
          <input type="search" placeholder="Cari nama atau UID..." class="pl-9 pr-4 py-2 bg-white border border-slate-200 rounded-lg text-sm text-slate-800 placeholder:text-slate-400 focus:ring-2 focus:ring-brand/50 outline-none w-full xl:w-64" aria-label="Cari produk" />
        </div>
        <button @click="openModal()" class="flex items-center justify-center gap-2 px-4 py-2 bg-brand text-white rounded-lg text-sm font-medium hover:bg-brand/90 transition-colors" aria-label="Tambah produk">
          <Plus class="w-4 h-4 shrink-0" />
          Tambah Produk
        </button>
      </div>
    </div>

    <div class="glass-card-premium overflow-hidden">
      <div class="overflow-x-auto -mx-4 sm:mx-0">
        <table class="w-full text-left border-collapse min-w-[720px]" role="table" aria-label="Tabel data produk">
          <thead>
            <tr class="text-[10px] sm:text-xs font-bold text-slate-500 uppercase tracking-wider bg-slate-50 border-b border-slate-200">
              <th class="px-4 sm:px-6 py-4">NO</th>
              <th class="px-4 sm:px-6 py-4">NAMA PRODUK</th>
              <th class="px-4 sm:px-6 py-4 hidden md:table-cell">JUMLAH</th>
              <th class="px-4 sm:px-6 py-4 hidden lg:table-cell">STOK MIN (KG)</th>
              <th class="px-4 sm:px-6 py-4 hidden xl:table-cell">LOKASI</th>
              <th class="px-4 sm:px-6 py-4">STATUS</th>
              <th class="px-4 sm:px-6 py-4 text-right">AKSI</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="(product, idx) in products" :key="product.id" class="hover:bg-slate-50 transition-colors group">
              <td class="px-4 sm:px-6 py-4 text-slate-500 text-sm font-medium">{{ idx + 1 }}</td>
              <td class="px-4 sm:px-6 py-4">
                <div class="flex items-center gap-3">
                  <div class="min-w-0">
                    <p class="font-bold text-slate-800 text-sm truncate max-w-[200px]">{{ product.name }}</p>
                  </div>
                </div>
              </td>
              <td class="px-4 sm:px-6 py-4 hidden md:table-cell">
                <span class="text-xs font-medium text-slate-600 bg-slate-100 px-2.5 py-1 rounded-md border border-slate-200">
                  {{ Math.floor(getCurrentWeight(product)) }}
                </span>
              </td>
              <td class="px-4 sm:px-6 py-4 hidden lg:table-cell">
                <span class="text-sm font-medium text-slate-800">{{ getMinStock(product) }}</span>
                <span class="text-[11px] text-slate-500 ml-1">kg</span>
              </td>
              <td class="px-4 sm:px-6 py-4 hidden xl:table-cell">
                <span class="text-sm font-medium text-slate-600 truncate max-w-[100px] block">{{ product.location || 'Gudang Utama' }}</span>
              </td>
              <td class="px-4 sm:px-6 py-4">
                <span :class="getCurrentWeight(product) <= getMinStock(product) ? 'bg-red-50 text-red-600 border-red-200' : 'bg-emerald-50 text-emerald-600 border-emerald-200'" 
                     class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md border text-xs font-semibold uppercase">
                  <span :class="getCurrentWeight(product) <= getMinStock(product) ? 'bg-red-500' : 'bg-emerald-500'" class="w-1.5 h-1.5 rounded-full shrink-0"></span>
                  {{ getCurrentWeight(product) <= getMinStock(product) ? 'Stok Rendah' : 'Optimal' }}
                </span>
              </td>
              <td class="px-4 sm:px-6 py-4">
                <div class="flex items-center justify-end gap-2 opacity-100 sm:opacity-0 sm:group-hover:opacity-100 transition-opacity">
                  <button @click="openModal(product)" class="p-2 text-slate-500 hover:text-brand hover:bg-brand/10 rounded-lg transition-colors" aria-label="Edit"><Edit3 class="w-4 h-4" /></button>
                  <button @click="handleDelete(product.id)" class="p-2 text-slate-500 hover:text-red-500 hover:bg-red-50 rounded-lg transition-colors" aria-label="Hapus"><Trash2 class="w-4 h-4" /></button>
                </div>
              </td>
            </tr>
            <tr v-if="products.length === 0">
              <td colspan="7" class="px-4 py-16 text-center">
                <div class="flex flex-col items-center gap-4 max-w-xs mx-auto">
                  <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center">
                    <PackageSearch class="w-8 h-8 text-slate-400" />
                  </div>
                  <p class="text-slate-500 font-medium text-sm">Belum ada data produk.</p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Provisioning Modal -->
    <Teleport to="body">
      <div v-if="showModal" class="fixed inset-0 z-[100] flex items-end sm:items-center justify-center p-0 sm:p-6 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white border border-slate-200 rounded-t-2xl sm:rounded-xl w-full max-h-[90vh] overflow-y-auto max-w-xl p-5 sm:p-6 shadow-xl animate-fade-in" @click.stop role="dialog" aria-modal="true">
          <div class="mb-5 flex items-start justify-between gap-4">
             <div class="min-w-0">
               <h2 class="text-xl font-bold text-slate-800">{{ isEdit ? 'Edit Produk' : 'Tambah Produk' }}</h2>
               <p class="text-xs text-slate-500 mt-1">Lengkapi form data produk di bawah.</p>
             </div>
             <button @click="showModal = false" class="p-2 bg-slate-100 hover:bg-slate-200 text-slate-500 rounded-lg transition-colors shrink-0" aria-label="Tutup">
               <X class="w-5 h-5" />
             </button>
          </div>

          <form @submit.prevent="handleSubmit" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="sm:col-span-2 space-y-1">
                <label class="block text-xs font-semibold text-slate-600 uppercase">Nama Produk</label>
                <input v-model="form.name" type="text" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2 focus:ring-2 focus:ring-brand/50 focus:border-brand/50 outline-none font-medium text-slate-800 text-sm" required />
              </div>

              <div class="space-y-1">
                <label class="block text-xs font-semibold text-slate-600 uppercase">Lokasi</label>
                <input v-model="form.location" type="text" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2 focus:ring-2 focus:ring-brand/50 outline-none font-medium text-slate-800 text-sm" />
              </div>


            </div>
            
            <div class="flex gap-3 pt-5 border-t border-slate-100">
              <button type="button" @click="showModal = false" class="flex-1 py-2.5 border border-slate-200 rounded-lg font-semibold text-sm text-slate-500 hover:bg-slate-50 transition-colors">Batal</button>
              <button type="submit" class="flex-1 sm:flex-[2] py-2.5 bg-brand text-white rounded-lg font-semibold text-sm hover:bg-brand/90 transition-colors">
                 Simpan
              </button>
            </div>
          </form>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue';
import { Plus, Edit3, Trash2, Search, Package, PackageSearch, X } from 'lucide-vue-next';
import api from '../api';

const products = ref([]);
const showModal = ref(false);
const isEdit = ref(false);
const currentId = ref(null);
const globalMinStock1 = ref(1);
const globalMinStock2 = ref(1);

const stats = ref({});
let pollInterval = null;

const fetchRealtimeWeight = async () => {
  try {
    const res = await api.get('/dashboard');
    stats.value = res.data.summary;
  } catch (error) {
    console.error('Data ingestion failure:', error);
  }
};

const getCurrentWeight = (product) => {
  if (product.id === 1 || (product.location && product.location.toLowerCase().includes('1'))) {
    if (stats.value.weight !== undefined) return parseFloat(stats.value.weight) || 0;
  }
  if (product.id === 2 || (product.location && product.location.toLowerCase().includes('2'))) {
    if (stats.value.weight2 !== undefined) return parseFloat(stats.value.weight2) || 0;
  }
  return parseFloat(product.actual_stock || 0);
};

const getMinStock = (product) => {
  if (product.id === 1 || (product.location && product.location.toLowerCase().includes('1'))) {
    return globalMinStock1.value;
  }
  if (product.id === 2 || (product.location && product.location.toLowerCase().includes('2'))) {
    return globalMinStock2.value;
  }
  return product.min_stock || 1;
};

const form = reactive({
  name: '',
  category: '',
  actual_stock: 0,
  min_stock: 5,
  location: ''
});

const fetchData = async () => {
  try {
    const res = await api.get('/products');
    products.value = res.data.data;
  } catch (error) {
    console.error('Data ingestion failure:', error);
  }
};

const fetchSettings = async () => {
  try {
    const res = await api.get('/settings');
    globalMinStock1.value = res.data.data.default_min_stock_1 || 1;
    globalMinStock2.value = res.data.data.default_min_stock_2 || 1;
  } catch (error) {
    console.error('Settings fetch failed:', error);
  }
};

const openModal = (product = null) => {
  if (product) {
    isEdit.value = true;
    currentId.value = product.id;
    Object.assign(form, product);
  } else {
    isEdit.value = false;
    currentId.value = null;
    Object.assign(form, { name: '', category: '', actual_stock: 0, min_stock: 5, location: '' });
  }
  showModal.value = true;
};

const handleSubmit = async () => {
  try {
    if (isEdit.value) {
      await api.put(`/products/${currentId.value}`, form);
    } else {
      await api.post('/products', form);
    }
    showModal.value = false;
    fetchData();
  } catch (error) {
    alert('Logic error: Database synchronization failed.');
  }
};

const handleDelete = async (id) => {
  if (confirm('Permanently purge this asset nomenclature from core registry?')) {
    try {
      await api.delete(`/products/${id}`);
      fetchData();
    } catch (error) {
      alert('Security violation or system error during deletion.');
    }
  }
};

onMounted(() => {
  fetchData();
  fetchRealtimeWeight();
  fetchSettings();
  pollInterval = setInterval(fetchRealtimeWeight, 5000);
});

onUnmounted(() => {
  if (pollInterval) clearInterval(pollInterval);
});
</script>
