<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>ООО «Элисагро» — ремонт двигателей и КПП</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href="style.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>
  <header class="hero">
    <div class="container">
      <div class="brand">
        <div class="logo">Э</div>
        <div>
          <h1>ООО «Элисагро»</h1>
          <p class="tagline">Вторая жизнь вашей техники</p>
        </div>
      </div>
      <nav class="nav">
        <a href="#about">О компании</a>
        <a href="#services">Услуги</a>
        <a href="#portfolio">Наши работы</a>
        <a href="#contacts" class="cta">Оставить заявку</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="about" class="section">
      <div class="container">
        <h2>О компании</h2>
        <p>Мы специализируемся на ремонте тракторных и грузовых двигателей, КПП и полном восстановлении техники. Работаем по Витебской области, даём гарантию на выполненные работы и используем проверенные комплектующие.</p>
      </div>
    </section>

    <section id="services" class="section alt">
      <div class="container">
        <h2>Услуги</h2>
        <div class="grid">
          <div class="card">
            <h3>Ремонт двигателей</h3>
            <p>Диагностика, капремонт, замена ГБЦ, поршневой группы, топливной системы.</p>
          </div>
          <div class="card">
            <h3>Ремонт КПП</h3>
            <p>Разборка, дефектовка, замена шестерён, подшипников, регулировка и испытания.</p>
          </div>
          <div class="card">
            <h3>Восстановление техники</h3>
            <p>Комплексное восстановление узлов и агрегатов, сварочные работы, гидравлика, электрика.</p>
          </div>
          <div class="card">
            <h3>Диагностика и профилактика</h3>
            <p>Выездная диагностика, измерения компрессии, компьютерные проверки.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="portfolio" class="section">
      <div class="container">
        <h2>Наши работы</h2>
        <div class="portfolio-grid">
          <div class="work">
            <img src="URL_ФОТО1" alt="Ремонт двигателя" class="work-img">
            <p>Капремонт дизельного двигателя МТЗ.</p>
          </div>
          <div class="work">
            <img src="URL_ФОТО2" alt="Ремонт КПП" class="work-img">
            <p>Ремонт КПП грузовика.</p>
          </div>
          <div class="work">
            <img src="URL_ФОТО3" alt="Восстановление трактора" class="work-img">
            <p>Полное восстановление трактора к сезону.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="contacts" class="section alt">
      <div class="container">
        <h2>Контакты</h2>
        <div class="contacts">
          <div>
            <p><strong>Телефон:</strong> +375 ХХ ХХХ ХХ ХХ</p>
            <p><strong>Адрес:</strong> Витебская область, Беларусь</p>
            <p><strong>График:</strong> Пн–Сб, 9:00–19:00</p>
          </div>
          <form class="contact-form" action="https://formspree.io/f/ВАШ_КОД" method="POST">
            <label>
              Имя
              <input type="text" name="name" placeholder="Ваше имя" required>
            </label>
            <label>
              Телефон
              <input type="tel" name="phone" placeholder="+375…" required>
            </label>
            <label>
              Сообщение
              <textarea name="message" placeholder="Кратко опишите проблему" rows="4" required></textarea>
            </label>
            <button type="submit">Отправить заявку</button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <p>© 2025 ООО «Элисагро». Ремонт двигателей и КПП.</p>
    </div>
  </footer>
</body>
</html>
