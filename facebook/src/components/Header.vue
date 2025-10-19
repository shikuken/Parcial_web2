<template>
  <header class="header">
    <div class="header-content">
      <div class="logo">
        <h1>facebook</h1>
      </div>
      <div class="search-container">
        <input type="text" class="search-input" placeholder="Buscar..." v-model="searchQuery" @input="handleSearch">
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const searchQuery = ref('')

const handleSearch = () => {
  if (searchQuery.value.length > 2) {
    console.log('Searching for:', searchQuery.value)
  }
}
</script>

<style scoped>
.header {
  background-color: #ffffff;
  color: #1877f2;
  padding: 24px 0;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  border-bottom: 1px solid #e4e6eb;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  box-sizing: border-box;
  width: 100%;
}

.logo h1 {
  font-size: 28px;
  font-weight: bold;
  letter-spacing: -1px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
  transition: transform 0.2s ease;
  cursor: pointer;
}

.logo h1:hover {
  transform: scale(1.05);
}

.search-container {
  flex: 1;
  max-width: 320px;
  margin-left: 20px;
  position: relative;
}

.search-container::before {
  content: "🔍";
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 14px;
  opacity: 0.7;
}

.search-input {
  width: 100%;
  padding: 10px 12px 10px 35px;
  border: none;
  border-radius: 20px;
  font-size: 14px;
  outline: none;
  background-color: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(5px);
  transition: all 0.2s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.search-input:focus {
  background-color: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}
</style>


