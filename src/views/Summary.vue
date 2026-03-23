<template>
  <div class="page-container">
    <h2>📋 Summary</h2>
    <div v-if="favoriteStore.username || favoriteStore.favorites.length > 0">
      <p>ชื่อผู้ใช้: {{ favoriteStore.username || '-' }}</p>
      <p>จำนวนคอร์สที่ถูกใจ: {{ favoriteStore.favorites.length }}</p>
    </div>
    <div v-else>
      <p>ยังไม่มีข้อมูลการเลือกคอร์ส</p>
    </div>
    <div style="margin-top: 20px;">
      <RouterLink to="/" class="back-link">กลับไปหน้า Course</RouterLink>
    </div>
  </div>
</template>

<script setup>
import { useFavoriteStore } from '../stores/favorite';
import { RouterLink } from 'vue-router';
const favoriteStore = useFavoriteStore();
</script>

<style scoped>
.page-container {
  text-align: center;
  padding: 40px;
}
.back-link {
  color: #42b883;
  text-decoration: none;
  font-weight: bold;
}
.back-link:hover {
  text-decoration: underline;
}
</style>