<template>
  <aside class="left-sidebar">
    <div class="profile-card">
      <div class="profile-image">
        <div class="avatar"></div>
      </div>
      <div class="profile-name">
        <h2>Felipe Salazar</h2>
      </div>
      <div class="profile-info">
        <div class="info-item">Información</div>
        <div class="info-item">Analista de datos</div>
        <div class="friends-section">
          <h3>X Amigos</h3>
          <div class="friends-grid">
            <div class="friend-avatar" v-for="i in 3" :key="i"></div>
          </div>
          <div class="friends-actions">
            <span>Ver todos</span>
          </div>
        </div>
      </div>
    </div>
  </aside>
</template>

<script setup>
// Component logic here if needed
</script>

<style scoped>
.left-sidebar {
  background-color: white;
  border-radius: 12px;
  overflow: hidden;
  height: fit-content;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.left-sidebar:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.profile-card {
  display: flex;
  flex-direction: column;
}

.profile-image {
  background: linear-gradient(135deg, #1877f2, #42a5f5);
  padding: 25px;
  display: flex;
  justify-content: center;
}

.avatar {
  width: 100px;
  height: 100px;
  background-color: white;
  border-radius: 50%;
  position: relative;
  border: 4px solid white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.avatar:hover {
  transform: scale(1.05);
}

.profile-name {
  background: linear-gradient(135deg, #1877f2, #42a5f5);
  color: white;
  padding: 15px 20px;
  text-align: center;
}

.profile-name h2 {
  font-size: 1.2rem;
  font-weight: 600;
  margin: 0;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.profile-info {
  padding: 20px;
  background-color: white;
}

.info-item {
  padding: 12px 15px;
  margin-bottom: 8px;
  color: #1877f2;
  font-size: 0.9rem;
  font-weight: 500;
  background-color: #f0f2f5;
  border-radius: 8px;
  transition: all 0.2s ease;
  cursor: pointer;
}

.info-item:hover {
  background-color: #e4e6eb;
  transform: translateX(5px);
}

.friends-section {
  margin-top: 20px;
  padding-top: 15px;
  border-top: 1px solid #e4e6eb;
}

.friends-section h3 {
  color: #1c1e21;
  font-size: 1rem;
  margin-bottom: 15px;
  font-weight: 600;
}

.friends-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-bottom: 15px;
}

.friend-avatar {
  width: 100%;
  height: 0;
  padding-bottom: 100%;
  background-color: #f0f2f5;
  border-radius: 8px;
  position: relative;
  overflow: hidden;
  transition: transform 0.2s ease;
}

.friend-avatar:hover {
  transform: scale(1.05);
}

.friends-actions {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  color: #1877f2;
  margin-top: 10px;
}

.friends-actions span {
  cursor: pointer;
  padding: 5px 10px;
  border-radius: 6px;
  transition: background-color 0.2s ease;
}

.friends-actions span:hover {
  background-color: #f0f2f5;
}
</style>

