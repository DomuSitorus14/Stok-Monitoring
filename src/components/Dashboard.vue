<template>
  <div style="font-family: Arial, sans-serif; padding: 2rem;">
    <h1>IoT Monitoring Dashboard</h1>
    <div v-if="loading">Menghubungkan ke Sensor...</div>
    <div v-else-if="error" style="color: red;">Error: {{ error }}</div>
    
    <div v-else style="display: flex; gap: 20px; margin-top: 20px;">
      <div style="border: 2px solid #ccc; border-radius: 8px; padding: 20px; width: 200px; text-align: center;">
        <h3>Berat Sisa</h3>
        <p style="font-size: 2em; margin: 10px 0; color: #2196F3;">{{ sensorData.weight }} Kg</p>
      </div>
      
      <div style="border: 2px solid #ccc; border-radius: 8px; padding: 20px; width: 200px; text-align: center;">
        <h3>Suhu Area</h3>
        <p style="font-size: 2em; margin: 10px 0; color: #FF9800;">{{ sensorData.temperature }} °C</p>
      </div>
      
      <div style="border: 2px solid #ccc; border-radius: 8px; padding: 20px; width: 200px; text-align: center;">
        <h3>Kelembapan</h3>
        <p style="font-size: 2em; margin: 10px 0; color: #4CAF50;">{{ sensorData.humidity }} %</p>
      </div>
    </div>
  </div>
</template>
<script>
// Impor Axios untuk mengambil data dari Backend API Laravel
import axios from 'axios';
export default {
  data() {
    return {
      sensorData: {
        weight: 0,
        temperature: 0,
        humidity: 0
      },
      loading: true,
      error: null
    };
  },
  mounted() {
    // Jalankan fungsi get data Laravel setiap 5 detik secara otonom
    this.fetchData();
    setInterval(this.fetchData, 5000); 
  },
  methods: {
    async fetchData() {
      try {
        // Rute untuk MENGAMBIL (GET) data Paling Baru (Latest Sensor)
        // Kita sesuaikan IP Laravel yang dijalankan lokal
        const response = await axios.get('http://127.0.0.1:8000/api/sensor/latest');
        if (response.data.status === 'success') {
           this.sensorData = response.data.data;
           this.loading = false;
           this.error = null;
        }
      } catch (err) {
        console.error("Gagal Mengambil data API", err);
        this.error = "Gagal terhubung ke Laravel API.";
        this.loading = false;
      }
    }
  }
}
</script>
