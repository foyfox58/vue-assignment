<template>
  <div class="course-list">
    <div class="course-card">
      <img :src="course.image" alt="Course image" class="course-image" />
      <div class="course-info">
        <h3>{{ course.title }}</h3>
        <p>ราคา: {{ course.price }} บาท</p>
      </div>
      <button :disabled="!favoriteStore.username || isFavorite" @click="addToFavorite">
        {{ isFavorite ? 'เพิ่มแล้ว' : 'เพิ่มในรายการโปรด' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useFavoriteStore } from '../stores/favorite';

const props = defineProps({ course: { type: Object, required: true } });
const favoriteStore = useFavoriteStore();

const isFavorite = computed(() => {
  return favoriteStore.favorites.some(fav => fav.id === props.course.id);
});

const addToFavorite = () => {
  if (favoriteStore.username && !isFavorite.value) {
    favoriteStore.addFavorite(props.course);
  }
};
</script>

<style scoped>
.course-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  max-width: 600px;
  margin: auto;
  padding: 16px;
}

.course-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: #fafafa;
  padding: 12px 16px;
}

.course-image {
  width: 50px;
  height: 50px;
  object-fit: contain;
}

.course-info {
  flex-grow: 1;
  text-align: left;
  margin-left: 16px;
}

h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
}

p {
  margin: 0;
  color: #555;
  margin-top: 4px;
}

button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 6px;
  cursor: pointer;
  white-space: nowrap;
}

button:hover:not(:disabled) {
  background-color: #2c9c6d;
}

button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
</style>