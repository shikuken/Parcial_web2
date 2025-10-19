<script setup>
import Header from './components/Header.vue'
import ProfileSidebar from './components/ProfileSidebar.vue'
import ContentArea from './components/ContentArea.vue'
</script>

<template>
  <div>
    <Header />
    <div class="main-container">
      <ProfileSidebar />
      <ContentArea />
    </div>
  </div>
</template>

<style>
:root {
  --primary-color: #1877f2;
  --primary-hover: #166fe5;
  --secondary-color: #42a5f5;
  --text-primary: #1c1e21;
  --text-secondary: #65676b;
  --bg-main: #f0f2f5;
  --bg-secondary: #e4e6eb;
  --white: #ffffff;
}

body {
  background-color: #f0f2f5;
  color: #1c1e21;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  line-height: 1.34;
  margin: 0;
  padding: 0;
}

.main-container {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: 24px;
  max-width: 1200px;
  margin: 80px auto 0;
  padding: 24px;
  animation: fadeIn 0.3s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 1024px) {
  .main-container {
    grid-template-columns: 200px 1fr;
    gap: 16px;
    padding: 16px;
  }
}

@media (max-width: 768px) {
  .main-container {
    grid-template-columns: 1fr;
    gap: 16px;
    padding: 16px;
    margin-top: 70px;
  }

  .left-sidebar {
    order: 2;
  }

  .content-area {
    order: 1;
  }
}
</style>


