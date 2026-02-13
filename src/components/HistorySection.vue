<template>
  <section id="sobre" class="history-section section">
    <div class="container">
      <div class="history-content">
        <div class="history-number">
          <span class="number">01</span>
        </div>
        <div class="history-text">
          <h2 class="history-title">Histórico</h2>
          <p class="history-description">
            O "Verde & Céu" nasceu da necessidade de simplificar o 
            agendamento de terapias holísticas. O principal desafio era 
            criar uma interface que transmitisse calma e confiança, enquanto 
            gerenciava um fluxo complexo de disponibilidade de profissionais em 
            tempo real para os usuários.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.history-section {
  background: white;
  padding: 120px 0;
}

.history-content {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 80px;
  align-items: flex-start;
  max-width: 900px;
}

.history-number {
  display: flex;
  align-items: center;
  justify-content: center;
}

.number {
  font-size: 120px;
  font-weight: 700;
  color: var(--primary-green);
  line-height: 1;
  opacity: 0.8;
}

.history-title {
  font-size: 36px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 30px;
  line-height: 1.2;
}

.history-description {
  font-size: 18px;
  color: var(--text-light);
  line-height: 1.8;
  max-width: 500px;
}

@media (max-width: 768px) {
  .history-content {
    grid-template-columns: 1fr;
    gap: 40px;
    text-align: center;
  }
  
  .number {
    font-size: 80px;
  }
  
  .history-title {
    font-size: 28px;
  }
  
  .history-description {
    font-size: 16px;
  }
}
</style>
