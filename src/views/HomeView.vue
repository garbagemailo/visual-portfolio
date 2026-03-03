<template>
  <div class="container">
    <div class="row align-items-center my-5">
      <div class="col-md-6">
        <h1 class="display-5">Visual Portfolio</h1>
        <p class="lead">Публикуйте иллюстрации, находите вдохновение и делитесь работами.</p>
        <router-link class="btn btn-primary me-2" to="/gallery">Открыть галерею</router-link>
        <router-link class="btn btn-outline-secondary" to="/profile">Мой профиль</router-link>
      </div>
      <div class="col-md-6 text-center">
        <img src="../assets/banner-david-revoy.jpeg" alt="portfolio" class="img-fluid rounded shadow"/>
      </div>
    </div>

    <section class="my-5">
      <h3>Особенности</h3>
      <div class="row mt-3">
        <div class="col-md-4">
          <div class="card p-3">
            <h5>Загрузка работ</h5>
            <p class="small text-muted">Добавляйте изображения и описание.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card p-3">
            <h5>Фильтры и сортировка</h5>
            <p class="small text-muted">Поиск, фильтр по тегам, сортировка.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card p-3">
            <h5>Публикация</h5>
            <p class="small text-muted">Поделитесь ссылкой на своё портфолио.</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
