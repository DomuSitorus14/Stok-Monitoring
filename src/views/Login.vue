<template>
  <div class="min-h-screen flex flex-col lg:flex-row bg-[#0b0f19] overflow-x-hidden font-sans selection:bg-brand/20 selection:text-brand">
    <!-- Left Side: Aesthetic Brand Info with Generated Asset -->
    <div class="hidden lg:flex lg:w-1/2 relative flex-col justify-between p-10 xl:p-16 overflow-hidden">
      <!-- Background gradient -->
      <div class="absolute inset-0 bg-gradient-to-br from-brand/20 via-[#0b0f19] to-accent-premium/10"></div>
      <div class="absolute inset-0 bg-[#0b0f19]/90"></div>
      
      <!-- Content Overlay -->
      <div class="relative z-10 animate-fly-in">
        <div class="flex items-center gap-4 mb-16">
          <div class="w-14 h-14 bg-white/10 backdrop-blur-xl rounded-2xl flex items-center justify-center border border-white/10 shadow-2xl">
            <Factory class="w-8 h-8 text-brand" />
          </div>
          <span class="text-2xl font-display font-black text-white tracking-tighter">STOK<span class="text-brand">MONITOR</span></span>
        </div>

        <div class="space-y-6">
          <h2 class="text-6xl font-display font-black text-white leading-[1.1] tracking-tight">
            Advanced <br/>
            <span class="text-brand-gradient">Stock Intelligence.</span>
          </h2>
          <p class="text-slate-400 text-xl max-w-md leading-relaxed font-medium">
            Monitor, analyze, and optimize your inventory with real-time precision and enterprise-grade security.
          </p>
        </div>
      </div>

      <div class="relative z-10 flex gap-12 border-t border-white/5 pt-12 animate-fly-in animate-delay-200">
        <div>
          <p class="text-3xl font-black text-white">99.9%</p>
          <p class="text-[10px] font-bold text-slate-500 uppercase tracking-[0.2em] mt-1">Uptime SLA</p>
        </div>
        <div>
          <p class="text-3xl font-black text-white">4.0ms</p>
          <p class="text-[10px] font-bold text-slate-500 uppercase tracking-[0.2em] mt-1">Latency Peak</p>
        </div>
      </div>
    </div>

    <!-- Right Side: Premium Login Form -->
    <div class="flex-1 relative flex items-center justify-center p-5 sm:p-8 lg:p-16 xl:p-24 bg-[#0b0f19] min-h-[100dvh] lg:min-h-0">
      <!-- Decor Bulbs -->
      <div class="absolute top-1/4 right-0 w-64 h-64 bg-brand/10 rounded-full blur-[120px] pointer-events-none"></div>
      <div class="absolute bottom-1/4 left-0 w-64 h-64 bg-accent-premium/10 rounded-full blur-[120px] pointer-events-none"></div>

      <div class="max-w-md w-full relative z-10 animate-fly-in animate-delay-100 flex flex-col justify-center">
        <div class="mb-8 lg:hidden flex items-center gap-3">
           <Factory class="w-9 h-9 sm:w-10 sm:h-10 text-brand shrink-0" aria-hidden="true" />
           <span class="text-xl sm:text-2xl font-display font-black text-white tracking-tighter uppercase">StokMonitor</span>
        </div>

        <div class="mb-8 lg:mb-10">
          <p class="text-xs font-black text-brand uppercase tracking-[0.3em] mb-2 sm:mb-3">Secure Portal</p>
          <h1 class="text-3xl sm:text-4xl font-display font-black text-white mb-2 sm:mb-3">Welcome Back</h1>
          <p class="text-slate-500 font-medium text-sm sm:text-base">Access your enterprise dashboard</p>
        </div>

        <form @submit.prevent="handleLogin" class="space-y-6">
          <div v-if="error" class="p-5 bg-red-500/10 border border-red-500/20 rounded-[1.5rem] text-red-400 text-sm flex items-center gap-4 animate-shake">
            <AlertCircle class="w-5 h-5 flex-shrink-0" />
            <span class="font-bold">{{ error }}</span>
          </div>

          <div class="space-y-3">
            <label class="text-[10px] font-black text-slate-500 uppercase tracking-[0.2em] ml-1">Email Destination</label>
            <div class="relative group">
              <div class="absolute left-5 top-1/2 -translate-y-1/2 text-slate-500 group-focus-within:text-brand transition-colors">
                <Mail class="w-5 h-5" />
              </div>
              <input 
                v-model="form.email"
                type="email" 
                class="w-full bg-white/[0.03] border border-white/5 rounded-2xl py-5 pl-14 pr-6 text-white focus:ring-4 focus:ring-brand/10 focus:border-brand/40 focus:bg-white/[0.05] transition-all outline-none placeholder:text-slate-600 font-bold text-sm"
                placeholder="admin@enterprise.com"
                required
              />
            </div>
          </div>

          <div class="space-y-3">
             <div class="flex justify-between items-center px-1">
               <label class="text-[10px] font-black text-slate-500 uppercase tracking-[0.2em]">Secret Key</label>
               <a href="#" class="text-[10px] font-black text-brand hover:underline tracking-widest uppercase">Forgotten?</a>
             </div>
            <div class="relative group">
              <div class="absolute left-5 top-1/2 -translate-y-1/2 text-slate-500 group-focus-within:text-brand transition-colors">
                <Lock class="w-5 h-5" />
              </div>
              <input 
                v-model="form.password"
                type="password" 
                class="w-full bg-white/[0.03] border border-white/5 rounded-2xl py-5 pl-14 pr-6 text-white focus:ring-4 focus:ring-brand/10 focus:border-brand/40 focus:bg-white/[0.05] transition-all outline-none placeholder:text-slate-600 font-bold text-sm"
                placeholder="••••••••••••"
                required
              />
            </div>
          </div>

          <div class="flex items-center justify-between px-1">
            <label class="flex items-center gap-3 cursor-pointer group">
              <div class="relative">
                <input type="checkbox" class="sr-only peer">
                <div class="w-5 h-5 bg-white/5 border border-white/10 rounded-lg peer-checked:bg-brand peer-checked:border-brand transition-all flex items-center justify-center">
                  <Check class="w-3.5 h-3.5 text-white opacity-0 peer-checked:opacity-100 transition-opacity" />
                </div>
              </div>
              <span class="text-xs font-bold text-slate-500 group-hover:text-slate-400 transition-colors">Maintain authentication</span>
            </label>
          </div>

          <button 
            type="submit" 
            :disabled="loading"
            class="w-full relative group overflow-hidden bg-brand hover:bg-brand/90 disabled:opacity-50 text-white font-black py-3.5 sm:py-4 rounded-xl sm:rounded-2xl shadow-[0_20px_40px_-15px_rgba(37,99,235,0.4)] transition-all transform active:scale-[0.98] min-h-[52px] sm:h-16"
            aria-busy="loading"
          >
            <div class="absolute inset-0 bg-gradient-to-r from-transparent via-white/10 to-transparent -translate-x-full group-hover:translate-x-full transition-transform duration-1000"></div>
            <div class="flex items-center justify-center gap-4 relative z-10">
              <span v-if="loading" class="w-6 h-6 border-3 border-white/20 border-t-white rounded-full animate-spin"></span>
              <template v-else>
                <span class="uppercase tracking-widest text-[11px]">Establish Session</span>
                <ArrowRight class="w-5 h-5 group-hover:translate-x-1 transition-transform" />
              </template>
            </div>
          </button>
        </form>

        <p class="text-center mt-8 sm:mt-12 text-slate-600 text-[10px] font-black uppercase tracking-[0.2em] sm:tracking-[0.3em]">
          &copy; 2026 Enterprise Industrial Solution &middot; v1.2.8
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';
import { useRouter } from 'vue-router';
import { Factory, AlertCircle, ArrowRight, Mail, Lock, Check } from 'lucide-vue-next';
import api from '../api';

const router = useRouter();
const loading = ref(false);
const error = ref('');
const form = reactive({
  email: 'admin@admin.com',
  password: ''
});

const handleLogin = async () => {
  loading.value = true;
  error.value = '';
  
  try {
    const response = await api.post('/login', form);
    if (response.data.status === 'success') {
      localStorage.setItem('token', response.data.token);
      router.push('/');
    }
  } catch (err) {
    error.value = err.response?.data?.message || 'Connection established but authentication failed.';
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.animate-shake {
  animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both;
}

@keyframes shake {
  10%, 90% { transform: translate3d(-1px, 0, 0); }
  20%, 80% { transform: translate3d(2px, 0, 0); }
  30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
  40%, 60% { transform: translate3d(4px, 0, 0); }
}
</style>
