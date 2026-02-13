<template>
  <section class="mission-section section">
    <div class="container">
      <div class="mission-content">
        <div class="mission-left">
          <div class="laptop-mockup">
            <div class="laptop-screen">
              <div class="screen-content">
                <h3>You deserve the complete TLC package.</h3>
                <p>
                  Our mission is to bring plans A to Z for your 
                  well-being so you can live the way you've 
                  always imagined: lightly and confidently.
                </p>
              </div>
            </div>
            <div class="laptop-base"></div>
          </div>
        </div>
        <div class="mission-right">
          <div class="mission-logo">
            <div class="logo-diamond"></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.mission-section {
  background: white;
  padding: 120px 0;
}

.mission-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 80px;
  align-items: center;
}

.laptop-mockup {
  position: relative;
  max-width: 500px;
}

.laptop-screen {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px 15px 5px 5px;
  padding: 60px 40px;
  position: relative;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.laptop-screen::before {
  content: '';
  position: absolute;
  top: 15px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 4px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 2px;
}

.screen-content h3 {
  font-size: 28px;
  font-weight: 600;
  color: white;
  margin-bottom: 20px;
  line-height: 1.3;
}

.screen-content p {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.6;
}

.laptop-base {
  height: 20px;
  background: linear-gradient(135deg, #e0e0e0 0%, #bdbdbd 100%);
  border-radius: 0 0 20px 20px;
  position: relative;
}

.laptop-base::before {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 120px;
  height: 10px;
  background: linear-gradient(135deg, #e0e0e0 0%, #bdbdbd 100%);
  border-radius: 0 0 15px 15px;
}

.mission-right {
  display: flex;
  justify-content: center;
  align-items: center;
}

.mission-logo {
  display: flex;
  justify-content: center;
  align-items: center;
}

.logo-diamond {
  width: 120px;
  height: 120px;
  background: linear-gradient(45deg, var(--primary-green), var(--light-green));
  transform: rotate(45deg);
  border-radius: 20px;
  position: relative;
  box-shadow: 0 15px 30px rgba(45, 90, 61, 0.3);
}

.logo-diamond::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(-45deg);
  width: 60px;
  height: 2px;
  background: white;
}

.logo-diamond::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(45deg);
  width: 60px;
  height: 2px;
  background: white;
}

@media (max-width: 768px) {
  .mission-content {
    grid-template-columns: 1fr;
    gap: 60px;
    text-align: center;
  }
  
  .laptop-mockup {
    margin: 0 auto;
  }
  
  .screen-content h3 {
    font-size: 24px;
  }
  
  .screen-content p {
    font-size: 14px;
  }
}
</style>
