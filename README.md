<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MySpace Kids — Клуб друзей</title>
  <script src="https://telegram.org"></script>
  <style>
    @import url('https://googleapis.com');
    :root {
      --bg: #11152b;
      --card: #1b2242;
      --card2: #232c54;
      --accent: #ffd43b;
      --mint: #4ef0b8;
      --pink: #ff6b9d;
      --sky: #5cc8ff;
      --text: #ffffff;
      --muted: #b7c2e6;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Nunito', system-ui, sans-serif;
      background: radial-gradient(circle at top right, #262f63, var(--bg) 55%);
      color: var(--text);
      padding-bottom: 40px;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(17, 21, 43, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 2px solid #2b3566;
      padding: 14px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 20px;
      font-weight: 900;
    }
    .logo-badge {
      background: linear-gradient(135deg, var(--accent), #ff922b);
      color: #161829;
      padding: 4px 10px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 900;
    }
    .stars-pill {
      background: var(--card2);
      border: 2px solid var(--accent);
      color: var(--accent);
      padding: 6px 13px;
      border-radius: 99px;
      font-weight: 900;
      font-size: 14px;
    }
    main {
      max-width: 760px;
      margin: 0 auto;
      padding: 18px;
    }
    .hero {
      background: linear-gradient(135deg, #273269, #1c244b);
      border: 2px solid #3c4b96;
      border-radius: 26px;
      padding: 24px;
      text-align: center;
      box-shadow: 0 14px 35px rgba(0,0,0,0.3);
    }
    .hero h1 {
      margin: 10px 0;
      font-size: 30px;
      line-height: 1.15;
    }
    .hero h1 span { color: var(--accent); }
    .hero p {
      color: var(--muted);
      font-size: 15px;
      line-height: 1.5;
      margin: 0 0 18px;
    }
    .btn {
      border: none;
      border-radius: 16px;
      padding: 13px 20px;
      font-family: inherit;
      font-size: 15px;
      font-weight: 900;
      cursor: pointer;
      background: linear-gradient(135deg, var(--mint), #20c997);
      color: #0b1f1a;
      box-shadow: 0 6px 0 #138a68;
      transition: transform 0.1s;
    }
    .btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #138a68;
    }
    .btn-yellow {
      background: linear-gradient(135deg, var(--accent), #ffa94d);
      color: #1f1705;
      box-shadow: 0 6px 0 #c97a16;
    }
    .btn-yellow:active { box-shadow: 0 2px 0 #c97a16; }
    .passport {
      margin-top: 20px;
      background: var(--card);
      border: 2px dashed var(--sky);
      border-radius: 22px;
      padding: 18px;
      display: flex;
      align-items: center;
      gap: 15px;
    }
    .avatar {
      width: 60px;
      height: 60px;
      border-radius: 18px;
      background: linear-gradient(135deg, var(--pink), #9775fa);
      display: grid;
      place-items: center;
      font-size: 30px;
      flex-shrink: 0;
    }
    h2 {
      font-size: 22px;
      margin: 28px 0 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }
    @media (max-width: 600px) { .grid { grid-template-columns: 1fr; } }
    .card {
      background: var(--card);
      border: 2px solid #2c376b;
      border-radius: 20px;
      padding: 18px;
    }
    .card-icon {
      font-size: 30px;
      margin-bottom: 8px;
    }
    .card h3 {
      margin: 0 0 6px;
      font-size: 18px;
      color: var(--sky);
    }
    .card p {
      margin: 0;
      font-size: 14px;
      color: var(--muted);
      line-height: 1.5;
    }
    .quiz-box {
      background: linear-gradient(145deg, #212954, #181f42);
      border: 2px solid #4958a8;
      border-radius: 22px;
      padding: 20px;
    }
    .quiz-opt {
      display: block;
      width: 100%;
      text-align: left;
      margin-top: 10px;
      padding: 12px 15px;
      border-radius: 14px;
      border: 2px solid #39468a;
      background: #161c3b;
      color: #fff;
      font-family: inherit;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }
    .quiz-opt:hover { border-color: var(--accent); }
    .deed-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background: var(--card);
      border: 2px solid #2c376b;
      border-radius: 18px;
      padding: 14px 16px;
      margin-bottom: 10px;
    }
    .footer {
      text-align: center;
      margin-top: 32px;
      color: var(--muted);
      font-size: 13px;
    }
  </style>
</head>
<body>

<header>
  <div class="logo">🚀 MySpace <span class="logo-badge">KIDS 10+</span></div>
  <div class="stars-pill">⭐ <span id="starCount">0</span> звёзд</div>
</header>

<main>
  <section class="hero">
    <div style="font-size:42px">🛸✨</div>
    <h1>Привет! Это <span>MySpace Kids</span></h1>
    <p>Дружелюбный клуб для ребят 10–11 лет! Здесь мы играем, учимся общаться без ссор, делаем добрые дела и собираем звёздочки.</p>
    <button class="btn" onclick="document.getElementById('deeds').scrollIntoView({behavior:'smooth'})">Выполнить доброе дело 🎯</button>
  </section>

  <section class="passport">
    <div class="avatar">🦊</div>
    <div>
      <div style="font-size:11px;font-weight:900;color:var(--sky);letter-spacing:1px">ПАСПОРТ УЧАСТНИКА</div>
      <div id="kidName" style="font-size:19px;font-weight:900;margin:2px 0">Юный исследователь</div>
      <div id="kidRank" style="font-size:13px;color:var(--mint);font-weight:800">Звание: Новичок космоса 🌟</div>
    </div>
  </section>

  <h2>🛡️ 4 главных правила клуба</h2>
  <div class="grid">
    <div class="card">
      <div class="card-icon">🤝</div>
      <h3>1. Будь другом</h3>
      <p>Не обзывайся, не дразни и не смейся над другими. В нашем клубе все равны и помогают друг другу!</p>
    </div>
    <div class="card">
      <div class="card-icon">🔐</div>
      <h3>2. Храни секреты</h3>
      <p>Никому не пиши свой адрес, номер школы, телефон или пароли — даже если просят в чате.</p>
    </div>
    <div class="card">
      <div class="card-icon">💬</div>
      <h3>3. Пиши по делу</h3>
      <p>Не отправляй 20 одинаковых стикеров подряд, чтобы в чате было удобно читать сообщения.</p>
    </div>
    <div class="card">
      <div class="card-icon">🆘</div>
      <h3>4. Зови старших</h3>
      <p>Если кто-то ведёт себя грубо или пугает — сразу напиши админу или расскажи родителям.</p>
    </div>
  </div>

  <h2>🧠 Мини-игра: Проверь себя (+5 ⭐)</h2>
  <div class="quiz-box">
    <div id="quizQ" style="font-size:17px;font-weight:800">Вопрос: Незнакомец в интернете просит прислать фото твоей комнаты и адрес. Что ты сделаешь?</div>
    <button class="quiz-opt" onclick="checkQuiz(false)">А) Отправлю, мне не жалко</button>
    <button class="quiz-opt" onclick="checkQuiz(true)">Б) Не отвечу, заблокирую и расскажу взрослым 🛡️</button>
    <button class="quiz-opt" onclick="checkQuiz(false)">В) Напишу только улицу и номер школы</button>
    <div id="quizResult" style="margin-top:12px;font-weight:800;font-size:14px"></div>
  </div>

  <h2 id="deeds">🌟 Копилка добрых дел</h2>
  <div class="deed-item">
    <div>
      <strong>👋 Поздоровался в общем чате</strong>
      <div style="font-size:12px;color:var(--muted)">Награда: +3 звезды</div>
    </div>
    <button class="btn btn-yellow" id="d1" onclick="claimDeed('d1', 3)">Готово!</button>
  </div>
  <div class="deed-item">
    <div>
      <strong>📚 Сделал уроки без напоминаний</strong>
      <div style="font-size:12px;color:var(--muted)">Награда: +5 звёзд</div>
    </div>
    <button class="btn btn-yellow" id="d2" onclick="claimDeed('d2', 5)">Готово!</button>
  </div>
  <div class="deed-item">
    <div>
      <strong>❤️ Помог родителям или другу</strong>
      <div style="font-size:12px;color:var(--muted)">Награда: +5 звёзд</div>
    </div>
    <button class="btn btn-yellow" id="d3" onclick="claimDeed('d3', 5)">Готово!</button>
  </div>

  <div class="footer">
    <b>MySpace Kids</b> · Безопасное пространство для общения и дружбы 🚀
  </div>
</main>

<script>
  let stars = Number(localStorage.getItem('kids_stars') || 0);
  const starEl = document.getElementById('starCount');
  const rankEl = document.getElementById('kidRank');

  function updateStars(add = 0) {
    stars += add;
    localStorage.setItem('kids_stars', stars);
    starEl.textContent = stars;
    if (stars >= 15) rankEl.textContent = 'Звание: Супергерой MySpace 🏆';
    else if (stars >= 8) rankEl.textContent = 'Звание: Капитан дружбы 🚀';
    else rankEl.textContent = 'Звание: Новичок космоса 🌟';
  }
  updateStars(0);

  function checkQuiz(isRight) {
    const res = document.getElementById('quizResult');
    if (isRight) {
      res.style.color = '#4ef0b8';
      if (!localStorage.getItem('kids_quiz_done')) {
        localStorage.setItem('kids_quiz_done', '1');
        updateStars(5);
        res.textContent = 'Супер! Это правильный ответ — ты получил +5 звёзд! 🎉';
      } else {
        res.textContent = 'Верно! Ты уже получил награду за этот вопрос ✅';
      }
    } else {
      res.style.color = '#ff6b9d';
      res.textContent = 'Ой! Никогда не говори незнакомцам свой адрес и школу. Попробуй ещё раз!';
    }
  }

  function claimDeed(id, reward) {
    if (localStorage.getItem('kids_' + id)) return;
    localStorage.setItem('kids_' + id, '1');
    updateStars(reward);const b = document.getElementById(id);
b.textContent = 'Выполнено ✓';
b.disabled = true;
}
['d1', 'd2', 'd3'].forEach(id => {
if (localStorage.getItem('kids_' + id)) {
const b = document.getElementById(id);
if (b) { b.textContent = 'Выполнено ✓'; b.disabled = true; }
}
});
if (window.Telegram && window.Telegram.WebApp) {
const tg = window.Telegram.WebApp;
tg.ready();
tg.expand();
tg.setHeaderColor('#11152b');
const u = tg.initDataUnsafe && tg.initDataUnsafe.user;
if (u && u.first_name) {
document.getElementById('kidName').textContent = u.first_name;
}
                        }
