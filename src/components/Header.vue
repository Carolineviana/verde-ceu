<template>
  <header class="header">
    <div class="container">
      <nav class="nav">
        <div class="logo">
          <h1>Verde<br>& Céu</h1>
        </div>
        <div class="nav-menu">
          <a href="#home" class="nav-link">Home</a>
          <a href="#sobre" class="nav-link">Sobre</a>
          <a href="#servicos" class="nav-link">Serviços</a>
          <a href="#contato" class="nav-link">Contato</a>
          <a href="#site" class="btn btn-site">Site</a>
        </div>
      </nav>
    </div>
  </header>
</template>

<script setup lang="ts">
</script>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  z-index: 1000;
  padding: 20px 0;
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo h1 {
  font-size: 28px;
  font-weight: 600;
  color: var(--primary-green);
  line-height: 1.2;
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: 30px;
}

.nav-link {
  text-decoration: none;
  color: var(--text-dark);
  font-weight: 500;
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: var(--accent-blue);
}

.btn-site {
  background: var(--text-dark);
  color: white;
  padding: 10px 20px;
  border-radius: 20px;
  text-decoration: none;
  font-weight: 500;
  transition: all 0.3s ease;
}

.btn-site:hover {
  background: var(--primary-green);
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }
}
</style>
