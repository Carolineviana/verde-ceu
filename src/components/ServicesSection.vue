<template>
  <section id="servicos" class="services-section section">
    <div class="container">
      <div class="services-header">
        <h2 class="services-title">Nossos Serviços</h2>
        <p class="services-subtitle">Make each day count by putting your health first</p>
      </div>
      
      <div class="services-grid">
        <div class="service-card" v-for="(service, index) in services" :key="index">
          <div class="service-icon" :style="{ background: service.color }">
            <div class="service-image" :style="{ backgroundImage: `url(${service.image})` }"></div>
          </div>
          <h3 class="service-name">{{ service.name }}</h3>
          <p class="service-description">{{ service.description }}</p>
        </div>
      </div>
      
      <div class="services-bottom">
        <h3 class="bottom-title">Healing starts here</h3>
        <div class="bottom-content">
          <div class="bottom-left">
            <div class="feature-image"></div>
          </div>
          <div class="bottom-right">
            <p class="bottom-description">
              Nosso compromisso é oferecer apenas os melhores cuidados e 
              produtos para nossos clientes, garantindo uma experiência 
              transformadora e duradoura.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const services = ref([
  {
    name: 'Nutrition Plans',
    description: 'Planos nutricionais personalizados para seu bem-estar',
    color: 'linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%)',
    image: '/api/placeholder/80/80'
  },
  {
    name: 'Fitness',
    description: 'Exercícios e atividades físicas adaptadas ao seu ritmo',
    color: 'linear-gradient(135deg, #a8edea 0%, #fed6e3 100%)',
    image: '/api/placeholder/80/80'
  },
  {
    name: 'Meditation',
    description: 'Técnicas de meditação para equilíbrio mental',
    color: 'linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%)',
    image: '/api/placeholder/80/80'
  },
  {
    name: 'Therapy',
    description: 'Terapias holísticas para corpo, mente e espírito',
    color: 'linear-gradient(135deg, #a8e6cf 0%, #dcedc8 100%)',
    image: '/api/placeholder/80/80'
  }
])
</script>

<style scoped>
.services-section {
  background: linear-gradient(135deg, #f8f9ff 0%, #e8f4f8 100%);
  padding: 120px 0;
}

.services-header {
  text-align: center;
  margin-bottom: 80px;
}

.services-title {
  font-size: 42px;
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 20px;
}

.services-subtitle {
  font-size: 18px;
  color: var(--text-light);
  max-width: 600px;
  margin: 0 auto;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  margin-bottom: 100px;
}

.service-card {
  background: white;
  padding: 40px 30px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.service-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.12);
}

.service-icon {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  margin: 0 auto 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.service-image {
  width: 60px;
  height: 60px;
  background-size: cover;
  background-position: center;
  border-radius: 50%;
  background-color: rgba(255, 255, 255, 0.3);
}

.service-name {
  font-size: 24px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 15px;
}

.service-description {
  font-size: 16px;
  color: var(--text-light);
  line-height: 1.6;
}

.services-bottom {
  background: linear-gradient(135deg, #a8e6a3 0%, #f4d03f 100%);
  border-radius: 30px;
  padding: 60px;
  position: relative;
  overflow: hidden;
}

.bottom-title {
  font-size: 32px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 40px;
  text-align: center;
}

.bottom-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 60px;
  align-items: center;
}

.feature-image {
  width: 200px;
  height: 150px;
  background: linear-gradient(135deg, #ff6b6b 0%, #4ecdc4 100%);
  border-radius: 20px;
  position: relative;
  overflow: hidden;
}

.feature-image::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80px;
  height: 80px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 50%;
}

.bottom-description {
  font-size: 18px;
  color: var(--text-dark);
  line-height: 1.8;
}

@media (max-width: 768px) {
  .services-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .services-bottom {
    padding: 40px 30px;
  }
  
  .bottom-content {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .services-title {
    font-size: 32px;
  }
}
</style>
