<template>
  <section class="content-area">
    <nav class="nav-tabs">
      <button 
        v-for="tab in tabs" 
        :key="tab.id"
        :class="['nav-tab', { active: currentSection === tab.id }]"
        @click="showSection(tab.id)"
      >
        {{ tab.name }}
      </button>
    </nav>

    <div class="content-sections">
      <!-- Muro Section -->
      <div v-show="currentSection === 'muro'" id="muro-section" class="section">
        <div class="post-creator">
          <textarea v-model="postContent" placeholder="Pon algo aquí..." class="post-input"></textarea>
          <div class="post-actions">
            <button class="attach-btn">Adjuntar 📎</button>
            <button class="share-btn" @click="createPost">Compartir</button>
          </div>
        </div>
        
        <div class="feed-options">
          <button 
            v-for="option in feedOptions"
            :key="option"
            :class="['feed-option', { active: currentFeedOption === option }]"
            @click="setActiveFeedOption(option)"
          >
            {{ option }}
          </button>
        </div>

        <div class="posts-container">
          <article v-for="post in posts" :key="post.id" class="post">
            <div class="post-header">
              <div class="post-avatar"></div>
              <div class="post-info">
                <h4>{{ post.name }}</h4>
                <time>{{ post.time }}</time>
              </div>
            </div>
            <div class="post-content" v-if="post.content">
              <p>{{ post.content }}</p>
            </div>
            <div class="post-actions">
              <span class="comments-link">Ver los {{ post.comments }} comentarios</span>
            </div>
          </article>
        </div>
      </div>

      <!-- Agregando sección Info con información personal de Juan Felipe Salazar -->
      <div v-show="currentSection === 'info'" id="info-section" class="section">
        <div class="info-container">
          <div class="info-card">
            <h3 class="info-title">Información Personal</h3>
            <div class="info-grid">
              <div class="info-item">
                <span class="info-icon">👤</span>
                <div class="info-details">
                  <span class="info-label">Nombre Completo</span>
                  <span class="info-value">Juan Felipe Salazar</span>
                </div>
              </div>
              <div class="info-item">
                <span class="info-icon">💼</span>
                <div class="info-details">
                  <span class="info-label">Profesión</span>
                  <span class="info-value">Analista de Datos</span>
                </div>
              </div>
              <div class="info-item">
                <span class="info-icon">📍</span>
                <div class="info-details">
                  <span class="info-label">Ubicación</span>
                  <span class="info-value">Colombia</span>
                </div>
              </div>
              <div class="info-item">
                <span class="info-icon">🎓</span>
                <div class="info-details">
                  <span class="info-label">Educación</span>
                  <span class="info-value">Universidad Nacional</span>
                </div>
              </div>
              <div class="info-item">
                <span class="info-icon">📧</span>
                <div class="info-details">
                  <span class="info-label">Email</span>
                  <span class="info-value">juan.salazar@email.com</span>
                </div>
              </div>
              <div class="info-item">
                <span class="info-icon">📱</span>
                <div class="info-details">
                  <span class="info-label">Teléfono</span>
                  <span class="info-value">+57 300 123 4567</span>
                </div>
              </div>
            </div>
          </div>

          <div class="info-card">
            <h3 class="info-title">Sobre Mí</h3>
            <p class="about-text">
              Apasionado por el análisis de datos y la transformación digital. 
              Me especializo en convertir datos complejos en insights accionables 
              que impulsan la toma de decisiones estratégicas.
            </p>
          </div>

          <div class="info-card">
            <h3 class="info-title">Habilidades</h3>
            <div class="skills-container">
              <span class="skill-tag">Python</span>
              <span class="skill-tag">SQL</span>
              <span class="skill-tag">Power BI</span>
              <span class="skill-tag">Excel Avanzado</span>
              <span class="skill-tag">Machine Learning</span>
              <span class="skill-tag">Tableau</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Agregando sección Photos con contenedor de galería de fotos -->
      <div v-show="currentSection === 'photos'" id="photos-section" class="section">
        <div class="photos-container">
          <div class="photos-header">
            <h3 class="photos-title">Fotos</h3>
            <button class="add-photo-btn" @click="addPhoto">
              <span class="plus-icon">+</span>
              Agregar Fotos
            </button>
          </div>

          <div class="photos-grid">
            <div 
              v-for="photo in photos" 
              :key="photo.id" 
              class="photo-item"
              @click="viewPhoto(photo)"
            >
              <div class="photo-placeholder">
                <span class="photo-icon">📷</span>
                <span class="photo-number">{{ photo.id }}</span>
              </div>
            </div>
            
            <!-- Empty slots for adding new photos -->
            <div 
              v-for="i in emptySlots" 
              :key="`empty-${i}`" 
              class="photo-item empty"
              @click="addPhoto"
            >
              <div class="photo-placeholder empty-slot">
                <span class="add-icon">+</span>
                <span class="add-text">Agregar</span>
              </div>
            </div>
          </div>

          <div v-if="photos.length === 0" class="empty-state">
            <span class="empty-icon">📸</span>
            <h4>No hay fotos todavía</h4>
            <p>Haz clic en "Agregar Fotos" para comenzar tu galería</p>
          </div>
        </div>
      </div>

      <!-- Boxes Section (placeholder) -->
      <div v-show="currentSection === 'boxes'" id="boxes-section" class="section">
        <div class="placeholder-section">
          <h3>Sección Boxes</h3>
          <p>Contenido próximamente...</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const currentSection = ref('muro')
const postContent = ref('')
const currentFeedOption = ref('Muro + Otros')
const posts = ref([
  {
    id: 1,
    name: 'Nombre',
    time: 'Lunes a las 8:45pm',
    comments: 6
  },
  {
    id: 2,
    name: 'Nombre',
    time: 'Lunes a las 11:46pm',
    comments: 0
  }
])

const photos = ref([
  { id: 1, url: null },
  { id: 2, url: null },
  { id: 3, url: null }
])

const emptySlots = computed(() => {
  return Math.max(0, 6 - photos.value.length)
})

const tabs = [
  { id: 'muro', name: 'Muro' },
  { id: 'info', name: 'Info' },
  { id: 'photos', name: 'Photos' },
  { id: 'boxes', name: 'Boxes' }
]

const feedOptions = ['Muro + Otros', 'Solo Nombre']

const showSection = (sectionName) => {
  currentSection.value = sectionName
}

const setActiveFeedOption = (option) => {
  currentFeedOption.value = option
}

const createPost = () => {
  if (!postContent.value.trim()) {
    alert('Por favor escribe algo antes de compartir')
    return
  }

  const newPost = {
    id: posts.value.length + 1,
    name: 'Nombre',
    time: new Date().toLocaleString('es-ES', {
      weekday: 'long',
      hour: '2-digit',
      minute: '2-digit'
    }),
    content: postContent.value,
    comments: 0
  }

  posts.value.unshift(newPost)
  postContent.value = ''
}

const addPhoto = () => {
  const newId = photos.value.length > 0 
    ? Math.max(...photos.value.map(p => p.id)) + 1 
    : 1
  photos.value.push({ id: newId, url: null })
}

const viewPhoto = (photo) => {
  console.log('Viewing photo:', photo)
  alert(`Ver foto ${photo.id}`)
}
</script>

<style scoped>
.content-area {
  background-color: transparent;
  border-radius: 12px;
  overflow: visible;
}

.nav-tabs {
  display: flex;
  background-color: white;
  border-radius: 8px 8px 0 0;
  padding: 4px 16px;
  margin-bottom: 12px;
  border-bottom: 1px solid #e4e6eb;
  gap: 4px;
}

.nav-tab {
  padding: 16px 32px;
  background: none;
  border: none;
  color: #65676b;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  position: relative;
  min-width: 48px;
  text-align: center;
}

.nav-tab::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  right: 0;
  height: 3px;
  background-color: transparent;
  transition: background-color 0.2s ease;
}

.nav-tab:hover::after {
  background-color: #e4e6eb;
}

.nav-tab.active {
  color: #1877f2;
}

.nav-tab.active::after {
  background-color: #1877f2;
}

.nav-tab:hover {
  background-color: #f0f2f5;
  color: #1877f2;
}

.nav-tab.active {
  background-color: #1877f2;
  color: white;
}

.post-creator {
  background-color: white;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 16px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.post-input {
  width: 100%;
  min-height: 40px;
  border: none;
  background: #f0f2f5;
  font-size: 15px;
  resize: none;
  outline: none;
  padding: 8px 12px;
  border-radius: 20px;
  margin-bottom: 8px;
  transition: background-color 0.2s ease;
  color: #65676b;
}

.post-input::placeholder {
  color: #65676b;
}

.post-input:focus {
  background-color: #e4e6eb;
}

.post-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.attach-btn {
  background: none;
  border: none;
  color: #65676b;
  font-size: 14px;
  cursor: pointer;
  padding: 8px 16px;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.attach-btn:hover {
  background-color: #f0f2f5;
  color: #1877f2;
}

.share-btn {
  background: linear-gradient(135deg, #1877f2, #42a5f5);
  color: white;
  border: none;
  padding: 10px 24px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.share-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(24, 119, 242, 0.4);
}

.feed-options {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.feed-option {
  background: white;
  border: none;
  color: #65676b;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.feed-option:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.feed-option.active {
  background-color: #1877f2;
  color: white;
}

.posts-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.post {
  background-color: white;
  border-radius: 8px;
  padding: 12px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
  margin-bottom: 16px;
}

.post-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 15px;
}

.post-avatar {
  width: 40px;
  height: 40px;
  background: linear-gradient(135deg, #1877f2, #42a5f5);
  border-radius: 50%;
  flex-shrink: 0;
}

.post-info h4 {
  color: #1c1e21;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 4px;
}

.post-info time {
  color: #65676b;
  font-size: 12px;
}

.post-content {
  margin: 15px 0;
  color: #1c1e21;
  font-size: 14px;
  line-height: 1.5;
}

.post-actions {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #e4e6eb;
}

.comments-link {
  color: #65676b;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: color 0.2s ease;
}

.comments-link:hover {
  color: #1877f2;
}

/* Info Section Styles */
.info-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.info-card {
  background-color: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.info-title {
  color: #1c1e21;
  font-size: 18px;
  font-weight: 700;
  margin: 0 0 16px 0;
  padding-bottom: 12px;
  border-bottom: 2px solid #e4e6eb;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 16px;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background-color: #f0f2f5;
  border-radius: 8px;
  transition: all 0.2s ease;
}

.info-item:hover {
  background-color: #e4e6eb;
  transform: translateX(4px);
}

.info-icon {
  font-size: 24px;
  flex-shrink: 0;
}

.info-details {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.info-label {
  color: #65676b;
  font-size: 12px;
  font-weight: 500;
}

.info-value {
  color: #1c1e21;
  font-size: 14px;
  font-weight: 600;
}

.about-text {
  color: #1c1e21;
  font-size: 15px;
  line-height: 1.6;
  margin: 0;
}

.skills-container {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-tag {
  background: linear-gradient(135deg, #1877f2, #42a5f5);
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
  transition: all 0.2s ease;
  cursor: pointer;
}

.skill-tag:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(24, 119, 242, 0.3);
}

/* Photos Section Styles */
.photos-container {
  background-color: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.photos-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 2px solid #e4e6eb;
}

.photos-title {
  color: #1c1e21;
  font-size: 18px;
  font-weight: 700;
  margin: 0;
}

.add-photo-btn {
  background: linear-gradient(135deg, #1877f2, #42a5f5);
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.2s ease;
}

.add-photo-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(24, 119, 242, 0.4);
}

.plus-icon {
  font-size: 18px;
  font-weight: bold;
}

.photos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 12px;
}

.photo-item {
  aspect-ratio: 1;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.2s ease;
  background-color: #f0f2f5;
}

.photo-item:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.photo-item.empty {
  border: 2px dashed #e4e6eb;
  background-color: transparent;
}

.photo-item.empty:hover {
  border-color: #1877f2;
  background-color: rgba(24, 119, 242, 0.05);
}

.photo-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.photo-icon {
  font-size: 48px;
}

.photo-number {
  color: #65676b;
  font-size: 14px;
  font-weight: 600;
}

.empty-slot {
  background-color: transparent;
}

.add-icon {
  font-size: 36px;
  color: #65676b;
  font-weight: 300;
}

.add-text {
  color: #65676b;
  font-size: 13px;
  font-weight: 500;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

.empty-icon {
  font-size: 64px;
  margin-bottom: 16px;
}

.empty-state h4 {
  color: #1c1e21;
  font-size: 18px;
  font-weight: 600;
  margin: 0 0 8px 0;
}

.empty-state p {
  color: #65676b;
  font-size: 14px;
  margin: 0;
}

.placeholder-section {
  background-color: white;
  border-radius: 8px;
  padding: 40px;
  text-align: center;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.placeholder-section h3 {
  color: #1c1e21;
  font-size: 20px;
  margin: 0 0 12px 0;
}

.placeholder-section p {
  color: #65676b;
  font-size: 14px;
  margin: 0;
}

@media (max-width: 768px) {
  .info-grid {
    grid-template-columns: 1fr;
  }

  .photos-grid {
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  }

  .nav-tab {
    padding: 12px 16px;
    font-size: 14px;
  }
}
</style>

