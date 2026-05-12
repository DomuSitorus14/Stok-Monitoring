<template>
  <div class="min-h-screen flex bg-[#f5f6fa] font-sans text-slate-800 selection:bg-brand/20 selection:text-brand">
    <!-- Mobile overlay -->
    <div 
      v-if="sidebarOpen" 
      class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-40 lg:hidden transition-opacity"
      aria-hidden="true"
      @click="sidebarOpen = false"
    />

    <!-- Sidebar: Sleek & Breathable -->
    <aside 
      :class="[
        'bg-[#1e293b] text-white flex flex-col fixed inset-y-0 z-50 transition-all duration-300 ease-out border-r border-slate-800',
        sidebarCollapsed ? 'w-20 lg:w-24' : 'w-72 lg:w-80',
        sidebarOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'
      ]"
    >
      <!-- Logo Section -->
      <div class="p-5 lg:p-8 pb-6 lg:pb-10 flex items-center justify-center lg:justify-start overflow-hidden shrink-0">
        <div :class="sidebarCollapsed ? 'opacity-0 w-0 hidden' : 'opacity-100 block'" class="transition-all duration-300 whitespace-nowrap">
          <h1 class="font-bold text-lg lg:text-xl text-white tracking-wide">Sistem <span class="text-brand font-black">Monitoring</span></h1>
        </div>
        <div v-if="sidebarCollapsed" class="font-black text-xl text-brand mx-auto tracking-tighter">
          SM
        </div>
      </div>
      
      <!-- Navigation - sesuai referensi: Dashboard, Data Produk, Log Sensor, EOQ & ROP, Notifikasi, Aktivitas, Pengaturan -->
      <div class="flex-1 px-4 lg:px-6 space-y-1 overflow-y-auto no-scrollbar py-4">
        <nav class="space-y-0.5">
          <router-link v-for="item in menuItems" :key="item.path" :to="item.path" class="nav-item group" active-class="active" @click="sidebarOpen = false">
            <component :is="item.icon" class="w-5 h-5 shrink-0 transition-transform duration-200 group-hover:scale-110" />
            <span v-if="!sidebarCollapsed" class="whitespace-nowrap">{{ item.name }}</span>
            <div v-if="sidebarCollapsed" class="absolute left-full ml-4 px-3 py-1.5 bg-slate-700 text-white text-[10px] font-bold rounded-lg opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap pointer-events-none z-[100] shadow-xl">
              {{ item.name }}
            </div>
          </router-link>
        </nav>
      </div>
      
      <!-- Footer: User Context -->
      <div class="p-4 border-t border-slate-800 shrink-0">
        <div class="relative group">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-full bg-slate-800 flex items-center justify-center shrink-0">
              <User class="w-5 h-5 text-slate-400" />
            </div>
            <div v-if="!sidebarCollapsed" class="overflow-hidden min-w-0">
              <p class="text-sm font-semibold truncate text-white">Admin</p>
              <p class="text-xs text-slate-400 truncate">Administrator</p>
            </div>
          </div>
          
          <button 
            @click="handleLogout" 
            class="w-full flex items-center justify-center gap-2 px-3 py-2 text-sm text-slate-400 hover:text-white hover:bg-slate-800 rounded-lg transition-colors duration-200"
            aria-label="Keluar dari akun"
          >
            <LogOut class="w-4 h-4 shrink-0" />
            <span v-if="!sidebarCollapsed">Logout</span>
          </button>
        </div>
        
        <!-- Sidebar Toggle (desktop only) -->
        <button 
          v-if="!sidebarOpen"
          @click="sidebarCollapsed = !sidebarCollapsed"
          class="hidden lg:flex absolute -right-3 top-1/2 -translate-y-1/2 w-6 h-12 bg-[#0b0f19] border border-white/10 rounded-full items-center justify-center text-slate-500 hover:text-white transition-colors z-[60] shadow-xl"
          aria-label="Toggle sidebar"
        >
          <ChevronLeft v-if="!sidebarCollapsed" class="w-4 h-4" />
          <ChevronRight v-else class="w-4 h-4" />
        </button>
      </div>
    </aside>

    <!-- Main Content Area -->
    <main 
      :class="[
        'flex-1 min-h-screen transition-all duration-300',
        sidebarCollapsed ? 'lg:ml-24' : 'lg:ml-80'
      ]"
    >
      <!-- Topbar: dark theme - judul kiri, tanggal kanan -->
      <header class="h-16 bg-white border-b border-slate-200 px-4 sm:px-6 lg:px-8 flex items-center justify-between gap-4 sticky top-0 z-40">
        <div class="flex items-center gap-3 min-w-0">
          <button 
            @click="sidebarOpen = !sidebarOpen" 
            class="lg:hidden p-2 rounded-lg text-slate-500 hover:bg-slate-100 transition-colors shrink-0"
            aria-label="Buka menu navigasi"
          >
            <Menu class="w-5 h-5" />
          </button>
          <div class="flex flex-col min-w-0">
            <h2 class="text-lg font-bold text-slate-800 truncate">{{ routeName }}</h2>
          </div>
        </div>

        <div class="flex items-center gap-4 shrink-0">
          <div class="hidden sm:flex items-center gap-2 text-slate-500">
            <Clock class="w-4 h-4" aria-hidden="true" />
            <span class="text-sm">{{ currentTime }}</span>
          </div>

          <div class="h-6 w-px bg-slate-200 hidden sm:block"></div>
          
          <div class="flex items-center gap-4">
             <div class="flex items-center gap-3 pl-2 cursor-pointer border-l border-slate-200">
                <div class="text-right hidden md:block">
                  <p class="text-sm font-semibold text-slate-800 leading-none mb-1">Admin</p>
                  <p class="text-xs text-slate-500 leading-none">Administrator</p>
                </div>
                <img src="https://ui-avatars.com/api/?name=Admin&background=0f172a&color=fff&rounded=true" class="w-9 h-9 rounded-full" alt="Avatar Admin" />
             </div>
          </div>
        </div>
      </header>

      <!-- View Wrapper -->
      <div class="p-4 sm:p-6 lg:p-12 min-h-[calc(100vh-4rem)] sm:min-h-[calc(100vh-5rem)] lg:min-h-[calc(100vh-6rem)]">
        <router-view v-slot="{ Component }">
          <transition name="page-fade" mode="out-in">
            <component :is="Component" />
          </transition>
        </router-view>
        
        <!-- Global Footer -->
        <footer class="mt-12 lg:mt-20 py-6 lg:py-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-[10px] font-bold uppercase tracking-[0.2em] text-center md:text-left">
          <p>&copy; 2026 Stok Monitor</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-brand transition-colors duration-200">Dokumentasi</a>
            <a href="#" class="hover:text-brand transition-colors duration-200">Support</a>
            <span class="text-slate-600 font-black">v1.2.8</span>
          </div>
        </footer>
      </div>
    </main>
  </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import { 
  Factory, LayoutDashboard, Package, Activity, 
  Zap, Settings, LogOut, User, Bell, Clock,
  ChevronLeft, ChevronRight, Menu, FileSpreadsheet, ListTodo
} from 'lucide-vue-next';
import api from '../api';

const router = useRouter();
const route = useRoute();
const currentTime = ref('');
const sidebarCollapsed = ref(false);
const sidebarOpen = ref(false);

const menuItems = [
  { name: 'Dashboard', path: '/', icon: LayoutDashboard },
  { name: 'Data Produk', path: '/products', icon: Package },
  { name: 'Log Sensor', path: '/sensor-logs', icon: Activity },
  { name: 'EOQ & ROP', path: '/eoq-rop', icon: Zap },
  { name: 'Pengaturan', path: '/settings', icon: Settings },
];

const routeName = computed(() => {
  const currentItem = menuItems.find(item => item.path === route.path);
  if (currentItem) return currentItem.name;
  return route.name || 'Dashboard';
});

const handleLogout = async () => {
  try {
    await api.post('/logout');
  } catch (error) {
    console.error(error);
  } finally {
    localStorage.removeItem('token');
    router.push('/login');
  }
};

const updateTime = () => {
  const now = new Date();
  const options = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };
  currentTime.value = now.toLocaleDateString('id-ID', options);
};

onMounted(() => {
  updateTime();
  setInterval(updateTime, 1000 * 60);
});
</script>

<style scoped>
.nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  color: #94a3b8;
  font-weight: 500;
  font-size: 14px;
  border-radius: 0.5rem;
  transition: all 0.2s;
}
.nav-item:hover {
  color: white;
  background: #1e293b;
}
.nav-item.active {
  background: var(--color-brand);
  color: white;
  font-weight: 600;
}

.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
