<template>
  <div class="home">
    <div class="hero">
      <h1 class="hero-title">
        <i class="fas fa-book-open"></i>
        Добро пожаловать в онлайн-библиотеку
      </h1>
      <p class="hero-subtitle">
        Откройте для себя мир знаний и приключений с нашей коллекцией книг
      </p>
      <router-link to="/books" class="cta-button">
        Начать чтение
        <i class="fas fa-arrow-right"></i>
      </router-link>
    </div>

    <div class="features">
      <div class="feature-card">
        <i class="fas fa-search feature-icon"></i>
        <h3>Удобный поиск</h3>
        <p>Находите книги по категориям и авторам</p>
      </div>
      <div class="feature-card">
        <i class="fas fa-plus-circle feature-icon"></i>
        <h3>Добавляйте книги</h3>
        <p>Пополняйте библиотеку новыми изданиями</p>
      </div>
      <div class="feature-card">
        <i class="fas fa-info-circle feature-icon"></i>
        <h3>Подробная информация</h3>
        <p>Узнавайте детали о каждой книге</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.home {
  animation: fadeIn 0.5s ease;
}

.hero {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 20px;
  margin-bottom: 3rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
}

.hero-title {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 1rem;
}

.hero-title i {
  color: #667eea;
  margin-right: 1rem;
}

.hero-subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 2rem;
}

.cta-button {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  padding: 1rem 2rem;
  border-radius: 50px;
  text-decoration: none;
  font-weight: 600;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.feature-card {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  text-align: center;
  transition: transform 0.3s ease;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
}

.feature-icon {
  font-size: 3rem;
  color: #667eea;
  margin-bottom: 1rem;
}

.feature-card h3 {
  color: #333;
  margin-bottom: 0.5rem;
}

.feature-card p {
  color: #666;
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
</style>