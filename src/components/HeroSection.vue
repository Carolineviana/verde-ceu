<template>
  <section id="home" class="hero-section">
    <div class="container">
      <div class="hero-content">
        <div class="hero-text">
          <h2 class="hero-title fade-in">Healing starts here</h2>
          <p class="hero-subtitle fade-in">
            Transforme sua vida através de terapias holísticas personalizadas. 
            Descubra o equilíbrio entre mente, corpo e espírito.
          </p>
          <div class="hero-buttons fade-in">
            <a href="#servicos" class="btn btn-primary">Conheça nossos serviços</a>
            <a href="#sobre" class="btn btn-secondary">Saiba mais</a>
          </div>
        </div>
        <div class="hero-visual">
          <div class="mockup-container">
            <div class="mockup-screen">
              <div class="mockup-content">
                <div class="mockup-header">
                  <h3>Healing starts here</h3>
                  <p>Sua jornada de bem-estar começa aqui. Descubra terapias holísticas que transformam vidas.</p>
                  <button class="mockup-btn">Começar agora</button>
                </div>
                <div class="mockup-image">
                  <div class="circular-image"></div>
                </div>
              </div>
            </div>
            <div class="decorative-elements">
              <div class="art-frame"></div>
              <div class="plant-decoration"></div>
              <div class="ceramic-vase"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.hero-section {
  min-height: 100vh;
  background: linear-gradient(135deg, #f8fffe 0%, #e8f5f0 100%);
  display: flex;
  align-items: center;
  padding-top: 100px;
  position: relative;
  overflow: hidden;
}

.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.hero-text {
  max-width: 500px;
}

.hero-title {
  font-size: 48px;
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 20px;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 18px;
  color: var(--text-light);
  margin-bottom: 40px;
  line-height: 1.6;
}

.hero-buttons {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.btn-secondary {
  background: transparent;
  color: var(--text-dark);
  border: 2px solid var(--text-dark);
}

.btn-secondary:hover {
  background: var(--text-dark);
  color: white;
}

.hero-visual {
  position: relative;
  height: 600px;
}

.mockup-container {
  position: relative;
  width: 100%;
  height: 100%;
}

.mockup-screen {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 400px;
  height: 280px;
  background: linear-gradient(135deg, #a8e6a3 0%, #f4d03f 100%);
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  z-index: 10;
}

.mockup-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 100%;
}

.mockup-header h3 {
  font-size: 24px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 10px;
}

.mockup-header p {
  font-size: 14px;
  color: var(--text-light);
  margin-bottom: 20px;
  line-height: 1.4;
}

.mockup-btn {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 15px;
  font-size: 12px;
  cursor: pointer;
}

.circular-image {
  width: 120px;
  height: 120px;
  background: linear-gradient(135deg, #f8c471 0%, #e8daef 100%);
  border-radius: 50%;
  position: relative;
}

.circular-image::after {
  content: '';
  position: absolute;
  top: 20px;
  right: 20px;
  width: 30px;
  height: 30px;
  background: #e74c3c;
  border-radius: 50%;
}

.decorative-elements {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.art-frame {
  position: absolute;
  top: 80px;
  right: 50px;
  width: 120px;
  height: 80px;
  background: linear-gradient(45deg, #e74c3c, #f39c12);
  border-radius: 10px;
  transform: rotate(15deg);
  z-index: 5;
}

.plant-decoration {
  position: absolute;
  left: 30px;
  bottom: 100px;
  width: 60px;
  height: 150px;
  background: linear-gradient(to top, #8b4513 0%, #8b4513 20%, #228b22 20%);
  border-radius: 30px 30px 5px 5px;
  z-index: 15;
}

.plant-decoration::before {
  content: '';
  position: absolute;
  top: -20px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 60px;
  background: #228b22;
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
}

.ceramic-vase {
  position: absolute;
  right: 80px;
  bottom: 50px;
  width: 80px;
  height: 80px;
  background: #f4f4f4;
  border-radius: 50%;
  box-shadow: inset 0 10px 20px rgba(0, 0, 0, 0.1);
  z-index: 8;
}

.ceramic-vase::before {
  content: '';
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 20px;
  background: #f4f4f4;
  border-radius: 50%;
}

@media (max-width: 768px) {
  .hero-content {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .hero-title {
    font-size: 36px;
  }
  
  .mockup-screen {
    width: 300px;
    height: 200px;
    padding: 20px;
  }
}
</style>
