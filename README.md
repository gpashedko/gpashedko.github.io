<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Университет и алгоритм · ИИ в образовании · МГИМО · 22 апреля 2027</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fira+Sans:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">
<style>
  :root{
    --navy:#12284C;
    --gold:#B08D3C;
    --gold-light:#D9BF7A;
    --blue:#2F5D9B;
    --mist:#EEF2F7;
    --sand:#F6EFDD;
    --gold-dark:#8A6A1F;
    --bordeaux:#B23A48;
    --ink:#1B2430;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    font-family:'Fira Sans',system-ui,sans-serif;
    font-weight:400;
    font-size:16px;
    line-height:1.5;
    color:var(--ink);
    background:#fff;
    -webkit-font-smoothing:antialiased;
  }
  .container{max-width:1180px;margin:0 auto;padding:0 32px}
  a{color:inherit;text-decoration:none}

  /* ---------- NAV ---------- */
  .nav{
    position:sticky;top:0;z-index:50;
    background:rgba(18,40,76,.96);
    backdrop-filter:blur(8px);
    border-bottom:1px solid rgba(176,141,60,.25);
  }
  .nav-inner{
    display:flex;align-items:center;justify-content:space-between;
    padding:16px 32px;max-width:1180px;margin:0 auto;
  }
  .nav-logo{
    color:#fff;font-weight:700;font-size:15px;letter-spacing:.3px;
    display:flex;align-items:center;gap:10px;
  }
  .nav-logo .dot{width:10px;height:10px;border-radius:50%;background:var(--gold);box-shadow:0 0 0 4px rgba(176,141,60,.2)}
  .nav-links{display:flex;gap:28px}
  .nav-links a{color:#dfe6f2;font-size:14px;transition:color .2s}
  .nav-links a:hover{color:var(--gold-light)}
  .nav-cta{
    background:var(--gold);color:var(--navy);
    padding:9px 18px;border-radius:2px;font-weight:600;font-size:14px;
    transition:background .2s;
  }
  .nav-cta:hover{background:var(--gold-light)}
  @media(max-width:820px){.nav-links{display:none}}

  /* ---------- HERO ---------- */
  .hero{
    position:relative;
    background:var(--navy);
    color:#fff;
    overflow:hidden;
    padding:110px 0 130px;
  }
  .hero-svg{
    position:absolute;inset:0;width:100%;height:100%;
    pointer-events:none;opacity:.9;
  }
  .hero-inner{position:relative;z-index:2}
  .hero-eyebrow{
    display:inline-block;
    color:var(--gold-light);
    font-size:13px;letter-spacing:2px;text-transform:uppercase;
    margin-bottom:28px;
    padding-left:36px;
    position:relative;
  }
  .hero-eyebrow::before{
    content:"";position:absolute;left:0;top:50%;
    width:24px;height:1px;background:var(--gold);
  }
  .hero h1{
    font-size:clamp(40px,6vw,76px);
    font-weight:700;
    line-height:1.05;
    letter-spacing:-.5px;
    max-width:900px;
    margin-bottom:18px;
  }
  .hero h1 .accent{color:var(--gold-light)}
  .hero-sub{
    font-size:clamp(18px,2vw,22px);
    font-style:italic;
    color:#c9d3e4;
    max-width:640px;
    margin-bottom:40px;
  }
  .hero-meta{
    display:flex;flex-wrap:wrap;gap:36px;
    margin-bottom:44px;
    padding-top:32px;
    border-top:1px solid rgba(255,255,255,.12);
  }
  .meta-item .label{
    display:block;font-size:12px;letter-spacing:1.5px;
    color:var(--gold-light);text-transform:uppercase;margin-bottom:6px;
  }
  .meta-item .value{font-size:18px;font-weight:600}
  .meta-item .value.date{color:var(--gold-light)}
  .hero-actions{display:flex;flex-wrap:wrap;gap:14px}
  .btn{
    display:inline-block;
    padding:15px 32px;
    font-weight:600;font-size:15px;
    border-radius:2px;
    transition:all .2s;
    cursor:pointer;
    border:none;
  }
  .btn-primary{background:var(--gold);color:var(--navy)}
  .btn-primary:hover{background:var(--gold-light)}
  .btn-ghost{background:transparent;color:#fff;border:1px solid rgba(255,255,255,.3)}
  .btn-ghost:hover{border-color:var(--gold);color:var(--gold-light)}

  /* ---------- SECTIONS GENERAL ---------- */
  section{padding:100px 0}
  .section-head{margin-bottom:56px;max-width:780px}
  .section-tag{
    display:inline-block;
    font-size:12px;letter-spacing:2px;text-transform:uppercase;
    color:var(--gold-dark);
    margin-bottom:16px;
  }
  .section-head h2{
    font-size:clamp(30px,4vw,44px);
    font-weight:700;
    color:var(--navy);
    line-height:1.15;
    margin-bottom:18px;
  }
  .section-head p{font-size:18px;color:#4a5568;max-width:640px}

  /* ---------- ABOUT ---------- */
  .about{background:#fff}
  .about-grid{
    display:grid;grid-template-columns:1.2fr 1fr;gap:72px;align-items:start;
  }
  .about-text p{font-size:17px;color:#3a4658;margin-bottom:18px}
  .about-stats{
    display:grid;grid-template-columns:1fr 1fr;gap:1px;
    background:var(--mist);
    border:1px solid var(--mist);
  }
  .stat{
    background:#fff;padding:32px 28px;
  }
  .stat-num{
    font-size:40px;font-weight:700;color:var(--navy);
    line-height:1;margin-bottom:8px;
  }
  .stat-num .gold{color:var(--gold)}
  .stat-label{font-size:14px;color:#5a6778}
  @media(max-width:860px){.about-grid{grid-template-columns:1fr;gap:40px}}

  /* ---------- PROGRAM ---------- */
  .program{background:var(--mist)}
  .timeline{
    display:grid;gap:0;
    border-left:2px solid var(--gold);
    padding-left:32px;
    margin-left:12px;
  }
  .tl-item{
    position:relative;
    padding:22px 0;
    border-bottom:1px solid rgba(18,40,76,.08);
  }
  .tl-item:last-child{border-bottom:none}
  .tl-item::before{
    content:"";position:absolute;
    left:-41px;top:28px;
    width:14px;height:14px;border-radius:50%;
    background:var(--gold);
    box-shadow:0 0 0 4px var(--mist);
  }
  .tl-time{
    font-weight:700;color:var(--navy);font-size:15px;
    margin-bottom:4px;letter-spacing:.3px;
  }
  .tl-title{font-size:18px;font-weight:600;color:var(--ink);margin-bottom:4px}
  .tl-desc{font-size:15px;color:#5a6778}
  .tl-tag{
    display:inline-block;
    font-size:11px;letter-spacing:1px;text-transform:uppercase;
    padding:3px 10px;border-radius:2px;
    background:var(--navy);color:#fff;
    margin-right:8px;
    vertical-align:middle;
  }
  .tl-tag.online{background:var(--blue)}
  .tl-tag.offline{background:var(--gold-dark);color:#fff}

  /* ---------- SECTIONS GRID ---------- */
  .sections{background:#fff}
  .sec-grid{
    display:grid;grid-template-columns:repeat(2,1fr);gap:24px;
  }
  .sec-card{
    background:#fff;
    border:1px solid #e2e8f0;
    padding:36px 32px;
    position:relative;
    transition:all .25s;
    overflow:hidden;
  }
  .sec-card::before{
    content:"";position:absolute;top:0;left:0;
    width:100%;height:3px;background:var(--blue);
    transform:scaleX(0);transform-origin:left;
    transition:transform .3s;
  }
  .sec-card:hover{border-color:var(--blue);transform:translateY(-2px);box-shadow:0 12px 30px -12px rgba(18,40,76,.15)}
  .sec-card:hover::before{transform:scaleX(1)}
  .sec-letter{
    font-size:14px;font-weight:700;color:var(--gold-dark);
    letter-spacing:2px;margin-bottom:12px;
  }
  .sec-card h3{
    font-size:22px;font-weight:700;color:var(--navy);
    margin-bottom:10px;line-height:1.25;
  }
  .sec-card .focus{
    font-size:15px;color:var(--blue);font-weight:600;
    margin-bottom:16px;
  }
  .sec-card ul{list-style:none;padding:0}
  .sec-card li{
    font-size:14.5px;color:#4a5568;
    padding:6px 0 6px 20px;
    position:relative;
    border-top:1px solid #f0f3f7;
  }
  .sec-card li:first-child{border-top:none}
  .sec-card li::before{
    content:"";position:absolute;left:0;top:14px;
    width:8px;height:1px;background:var(--gold);
  }
  @media(max-width:760px){.sec-grid{grid-template-columns:1fr}}

  /* ---------- MASTERCLASSES ---------- */
  .mc{background:var(--sand)}
  .mc-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:24px;
  }
  .mc-card{
    background:#fff;
    padding:32px 28px;
    border-left:3px solid var(--gold);
  }
  .mc-num{
    font-size:13px;letter-spacing:2px;color:var(--gold-dark);
    font-weight:700;margin-bottom:10px;
  }
  .mc-card h3{
    font-size:19px;font-weight:700;color:var(--navy);
    margin-bottom:12px;line-height:1.3;
  }
  .mc-card p{font-size:14.5px;color:#4a5568;margin-bottom:16px}
  .mc-meta{
    display:flex;gap:16px;font-size:13px;color:#5a6778;
    padding-top:14px;border-top:1px solid #eee;
  }
  .mc-meta span{display:flex;align-items:center;gap:6px}
  .mc-meta strong{color:var(--navy);font-weight:600}
  @media(max-width:860px){.mc-grid{grid-template-columns:1fr}}

  /* ---------- AUDIENCE ---------- */
  .audience{background:var(--navy);color:#fff}
  .audience .section-head h2{color:#fff}
  .audience .section-head p{color:#b8c4d8}
  .audience .section-tag{color:var(--gold-light)}
  .aud-grid{
    display:grid;grid-template-columns:repeat(4,1fr);gap:20px;
  }
  .aud-card{
    padding:28px 24px;
    border:1px solid rgba(255,255,255,.12);
    transition:all .25s;
  }
  .aud-card:hover{border-color:var(--gold);background:rgba(176,141,60,.05)}
  .aud-pct{
    font-size:32px;font-weight:700;color:var(--gold-light);
    line-height:1;margin-bottom:10px;
  }
  .aud-card h4{
    font-size:16px;font-weight:600;margin-bottom:10px;
    color:#fff;
  }
  .aud-card p{font-size:13.5px;color:#a8b4c8;line-height:1.5}
  @media(max-width:900px){.aud-grid{grid-template-columns:repeat(2,1fr)}}
  @media(max-width:500px){.aud-grid{grid-template-columns:1fr}}

  /* ---------- VENUE ---------- */
  .venue{background:#fff}
  .venue-grid{
    display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center;
  }
  .venue-info h3{
    font-size:28px;font-weight:700;color:var(--navy);
    margin-bottom:20px;line-height:1.2;
  }
  .venue-info p{font-size:16px;color:#4a5568;margin-bottom:24px}
  .venue-details{
    display:grid;gap:14px;
    padding:24px 0;
    border-top:1px solid #e2e8f0;
    border-bottom:1px solid #e2e8f0;
    margin-bottom:28px;
  }
  .vd-row{display:flex;gap:16px;align-items:flex-start}
  .vd-row .vd-label{
    font-size:12px;letter-spacing:1.5px;text-transform:uppercase;
    color:var(--gold-dark);font-weight:600;
    min-width:90px;
  }
  .vd-row .vd-val{font-size:15px;color:var(--ink)}
  .venue-visual{
    aspect-ratio:4/5;
    background:var(--mist);
    position:relative;
    overflow:hidden;
    border:1px solid #e2e8f0;
  }
  .venue-visual svg{width:100%;height:100%;display:block}
  @media(max-width:860px){.venue-grid{grid-template-columns:1fr}}

  /* ---------- CTA ---------- */
  .cta{
    background:var(--navy);color:#fff;
    text-align:center;
    padding:90px 0;
    position:relative;
    overflow:hidden;
  }
  .cta-svg{position:absolute;inset:0;width:100%;height:100%;opacity:.5}
  .cta-inner{position:relative;z-index:2}
  .cta h2{
    font-size:clamp(28px,4vw,42px);font-weight:700;
    margin-bottom:16px;line-height:1.2;
  }
  .cta p{
    font-size:18px;color:#c9d3e4;
    max-width:560px;margin:0 auto 36px;
  }
  .cta-deadline{
    display:inline-block;
    color:var(--gold-light);
    font-size:14px;letter-spacing:1.5px;
    margin-bottom:24px;
    padding:8px 20px;
    border:1px solid rgba(217,191,122,.4);
  }

  /* ---------- FOOTER ---------- */
  footer{
    background:#0a1a36;color:#8a96ac;
    padding:48px 0 32px;
    font-size:14px;
  }
  .foot-grid{
    display:grid;grid-template-columns:2fr 1fr 1fr;gap:40px;
    margin-bottom:36px;
  }
  .foot-grid h5{
    color:#fff;font-size:14px;font-weight:600;
    margin-bottom:14px;letter-spacing:.5px;
  }
  .foot-grid a{display:block;padding:4px 0;color:#8a96ac;transition:color .2s}
  .foot-grid a:hover{color:var(--gold-light)}
  .foot-bottom{
    padding-top:24px;border-top:1px solid rgba(255,255,255,.08);
    display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;
    font-size:13px;color:#6a7688;
  }
  @media(max-width:760px){.foot-grid{grid-template-columns:1fr}}

  /* ---------- ANIMATIONS ---------- */
  .reveal{opacity:0;transform:translateY(20px);transition:all .7s ease}
  .reveal.in{opacity:1;transform:none}
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav">
  <div class="nav-inner">
    <div class="nav-logo">
      <span class="dot"></span>
      Университет и алгоритм
    </div>
    <div class="nav-links">
      <a href="#about">О конференции</a>
      <a href="#program">Программа</a>
      <a href="#sections">Секции</a>
      <a href="#mc">Мастер-классы</a>
      <a href="#venue">Место</a>
    </div>
    <a href="#register" class="nav-cta">Регистрация</a>
  </div>
</nav>

<!-- HERO -->
<header class="hero">
  <svg class="hero-svg" viewBox="0 0 1440 780" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="arc1" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#B08D3C" stop-opacity=".35"/>
        <stop offset="100%" stop-color="#B08D3C" stop-opacity="0"/>
      </linearGradient>
      <linearGradient id="arc2" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#D9BF7A" stop-opacity=".2"/>
        <stop offset="100%" stop-color="#D9BF7A" stop-opacity="0"/>
      </linearGradient>
    </defs>
    <!-- дуги из правого нижнего угла -->
    <g fill="none" stroke-linecap="round">
      <path d="M 1440 780 A 900 900 0 0 1 540 -120" stroke="url(#arc1)" stroke-width="1.2"/>
      <path d="M 1440 780 A 700 700 0 0 1 740 80" stroke="url(#arc2)" stroke-width="1"/>
      <path d="M 1440 780 A 500 500 0 0 1 940 280" stroke="url(#arc1)" stroke-width="1"/>
      <path d="M 1440 780 A 1100 1100 0 0 1 340 -320" stroke="url(#arc2)" stroke-width="1"/>
    </g>
    <!-- золотые узлы -->
    <g fill="#B08D3C">
      <circle cx="940" cy="280" r="5"/>
      <circle cx="740" cy="80" r="4" opacity=".8"/>
      <circle cx="540" cy="-120" r="3" opacity=".6"/>
      <circle cx="1100" cy="480" r="4" opacity=".7"/>
      <circle cx="1250" cy="640" r="3" opacity=".5"/>
    </g>
    <!-- тонкие связи -->
    <g stroke="#B08D3C" stroke-width=".6" opacity=".4" fill="none">
      <line x1="940" y1="280" x2="740" y2="80"/>
      <line x1="740" y1="80" x2="540" y2="-120"/>
      <line x1="1100" y1="480" x2="940" y2="280"/>
      <line x1="1250" y1="640" x2="1100" y2="480"/>
    </g>
  </svg>

  <div class="container hero-inner">
    <div class="hero-eyebrow">Научно-практическая конференция · МГИМО МИД России</div>
    <h1>Университет <span class="accent">и алгоритм</span><br>ИИ в образовании</h1>
    <p class="hero-sub">От эксперимента к практике — как мы уже работаем с искусственным интеллектом: задания, оценивание, языки, академическая честность, управление вузом.</p>

    <div class="hero-meta">
      <div class="meta-item">
        <span class="label">Дата</span>
        <span class="value date">22 апреля 2027 · четверг</span>
      </div>
      <div class="meta-item">
        <span class="label">Время</span>
        <span class="value">09:00 – 19:30</span>
      </div>
      <div class="meta-item">
        <span class="label">Формат</span>
        <span class="value">Очно + онлайн</span>
      </div>
      <div class="meta-item">
        <span class="label">Место</span>
        <span class="value">МГИМО, Москва</span>
      </div>
    </div>

    <div class="hero-actions">
      <a href="#register" class="btn btn-primary">Зарегистрироваться</a>
      <a href="#program" class="btn btn-ghost">Смотреть программу</a>
    </div>
  </div>
</header>

<!-- ABOUT -->
<section id="about" class="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-text reveal">
        <div class="section-tag">О конференции</div>
        <h2 style="font-size:clamp(28px,3.5vw,40px);color:var(--navy);font-weight:700;line-height:1.2;margin-bottom:20px">Разговор не о том, <em style="color:var(--gold-dark);font-style:italic">будет ли</em> ИИ в вузе — а о том, <em style="color:var(--gold-dark);font-style:italic">как</em> мы с ним работаем уже сейчас</h2>
        <p>Слово «университет» задаёт рамку ценностей: академическая честность, критическое мышление, ответственность. Слово «алгоритм» — технологию, с которой вузу предстоит работать каждый день.</p>
        <p>Конференция собирает преподавателей, студентов, управленцев, индустрию и государство, чтобы показать рабочие практики, выработать принципы ответственного использования ИИ и дать практические навыки — через мастер-классы, кейсы и открытый диалог.</p>
        <p>Своя специфика у МГИМО — гуманитарно-международный профиль: иностранные языки и перевод, международные отношения, право, экономика, дипломатия. Поэтому в программе — отдельная секция по языкам и межкультурной коммуникации и сквозная тема международного регулирования ИИ.</p>
      </div>
      <div class="about-stats reveal">
        <div class="stat">
          <div class="stat-num">250<span class="gold">+</span></div>
          <div class="stat-label">очных участников</div>
        </div>
        <div class="stat">
          <div class="stat-num">500<span class="gold">+</span></div>
          <div class="stat-label">онлайн-участников</div>
        </div>
        <div class="stat">
          <div class="stat-num">30–40</div>
          <div class="stat-label">докладов и кейсов</div>
        </div>
        <div class="stat">
          <div class="stat-num">4<span class="gold">·</span>3</div>
          <div class="stat-label">секции и мастер-класса</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROGRAM -->
<section id="program" class="program">
  <div class="container">
    <div class="section-head reveal">
      <div class="section-tag">Программа дня</div>
      <h2>22 апреля 2027 · один день, пять форматов</h2>
      <p>Пленарная сессия, четыре параллельные секции, три мастер-класса, лайтнинг-токи, панельная дискуссия и выставка студенческих проектов. Короткие выступления, не менее трети времени — практика и диалог.</p>
    </div>

    <div class="timeline reveal">
      <div class="tl-item">
        <div class="tl-time">09:00 – 10:00</div>
        <div class="tl-title">Регистрация и кофе</div>
        <div class="tl-desc">Бейджи, навигация, входной экспресс-опрос. В фойе работает выставка студенческих проектов.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">10:00 – 10:15</div>
        <div class="tl-title">Открытие</div>
        <div class="tl-desc">Приветствие руководства университета, задачи и правила дня.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">10:15 – 11:15</div>
        <div class="tl-title"><span class="tl-tag online">онлайн</span>Пленарная сессия «Университет в эпоху ИИ: стратегии и риски»</div>
        <div class="tl-desc">Три ключевых доклада: представитель регулятора, руководитель вуза, представитель индустрии.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">11:30 – 13:00</div>
        <div class="tl-title">Параллельные секции A – D</div>
        <div class="tl-desc">Четыре зала: преподавание и оценивание · языки и перевод · этика и право · управление вузом и EdTech.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">13:00 – 14:00</div>
        <div class="tl-title">Обед и тематический нетворкинг</div>
        <div class="tl-desc">Столы для знакомств: «преподаватель — разработчик», «студент — работодатель», «управленцы вузов».</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">14:00 – 15:30</div>
        <div class="tl-title"><span class="tl-tag offline">только очно</span>Мастер-классы (3 параллельно)</div>
        <div class="tl-desc">Задания и оценивание с ИИ · ИИ в исследовании · ИИ-помощник без кода.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">15:45 – 16:30</div>
        <div class="tl-title">Лайтнинг-токи «Мой опыт с ИИ»</div>
        <div class="tl-desc">8 выступлений по 5 минут. Приветствуются честные рассказы о неудачах.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">16:30 – 17:30</div>
        <div class="tl-title"><span class="tl-tag online">онлайн</span>Панельная дискуссия «Правила игры»</div>
        <div class="tl-desc">Студенты, преподаватели, администрация, индустрия. Вопросы из зала и онлайн через QR-код.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">17:30 – 18:00</div>
        <div class="tl-title"><span class="tl-tag online">онлайн</span>Итоги и награждение</div>
        <div class="tl-desc">Обсуждение проекта «Принципов ответственного использования ИИ», награждение лучших студенческих проектов.</div>
      </div>
      <div class="tl-item">
        <div class="tl-time">18:00 – 19:30</div>
        <div class="tl-title">Неформальная встреча</div>
        <div class="tl-desc">Фуршет, свободное общение, финальный показ студенческих проектов.</div>
      </div>
    </div>
  </div>
</section>

<!-- SECTIONS -->
<section id="sections" class="sections">
  <div class="container">
    <div class="section-head reveal">
      <div class="section-tag">Тематические секции</div>
      <h2>Четыре направления — от методики до регулирования</h2>
      <p>В каждой секции: модератор, ключевой доклад (15 мин), пять докладов по 10 минут и открытая дискуссия. Примеры тем — ниже.</p>
    </div>

    <div class="sec-grid">
      <div class="sec-card reveal">
        <div class="sec-letter">СЕКЦИЯ · A</div>
        <h3>Преподавание и оценивание</h3>
        <div class="focus">Как меняются задания, критерии и экзамены</div>
        <ul>
          <li>Переработка заданий под ИИ</li>
          <li>Устные формы проверки знаний</li>
          <li>ИИ-тьютор и персонализация</li>
          <li>Обратная связь студентам с помощью ИИ</li>
        </ul>
      </div>

      <div class="sec-card reveal">
        <div class="sec-letter">СЕКЦИЯ · B</div>
        <h3>Языки, перевод и межкультурная коммуникация</h3>
        <div class="focus">Что сохраняем в навыках, что отдаём ИИ</div>
        <ul>
          <li>ИИ на занятиях по иностранному языку</li>
          <li>Машинный и человеческий перевод</li>
          <li>Влияние ИИ на речь и культуру</li>
          <li>Языковые и культурные эффекты</li>
        </ul>
      </div>

      <div class="sec-card reveal">
        <div class="sec-letter">СЕКЦИЯ · C</div>
        <h3>Этика, право и академическая честность</h3>
        <div class="focus">Правила вуза, авторство, данные, регулирование</div>
        <ul>
          <li>Политика использования ИИ в университете</li>
          <li>Как указывать помощь ИИ в работах</li>
          <li>Персональные данные в сервисах</li>
          <li>Подходы разных стран к регулированию ИИ</li>
        </ul>
      </div>

      <div class="sec-card reveal">
        <div class="sec-letter">СЕКЦИЯ · D</div>
        <h3>ИИ в управлении вузом и EdTech</h3>
        <div class="focus">Сервисы, аналитика, безопасность, партнёрства</div>
        <ul>
          <li>Цифровые сервисы для студентов</li>
          <li>Аналитика успеваемости</li>
          <li>Отечественные и международные решения</li>
          <li>Пилоты с компаниями и индустрией</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- MASTERCLASSES -->
<section id="mc" class="mc">
  <div class="container">
    <div class="section-head reveal">
      <div class="section-tag">Практика</div>
      <h2>Три мастер-класса · только очно</h2>
      <p>Работа за столом, живая обратная связь, готовые шаблоны и инструменты, которые можно забрать с собой.</p>
    </div>

    <div class="mc-grid">
      <div class="mc-card reveal">
        <div class="mc-num">М · 01</div>
        <h3>Задания и оценивание с учётом ИИ</h3>
        <p>Для преподавателей: проектируем задание и критерии оценивания так, чтобы ИИ был союзником, а не лазейкой.</p>
        <div class="mc-meta">
          <span><strong>90 мин</strong></span>
          <span>30 мест</span>
          <span>Преподаватели</span>
        </div>
      </div>

      <div class="mc-card reveal">
        <div class="mc-num">М · 02</div>
        <h3>ИИ в исследовании: источники и факты</h3>
        <p>Для студентов и аспирантов: работа с источниками, проверка фактов, оформление ссылок и авторства.</p>
        <div class="mc-meta">
          <span><strong>90 мин</strong></span>
          <span>30 мест</span>
          <span>Студенты, аспиранты</span>
        </div>
      </div>

      <div class="mc-card reveal">
        <div class="mc-num">М · 03</div>
        <h3>Собираем ИИ-помощника без кода</h3>
        <p>Для всех: за 90 минут создаём простого ИИ-помощника для учебной задачи — без программирования.</p>
        <div class="mc-meta">
          <span><strong>90 мин</strong></span>
          <span>30 мест</span>
          <span>Все участники</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- AUDIENCE -->
<section class="audience">
  <div class="container">
    <div class="section-head reveal">
      <div class="section-tag">Для кого</div>
      <h2>Четыре аудитории — один разговор на равных</h2>
      <p>Формат конференции выстроен так, чтобы каждый участник нашёл свою траекторию: кейсы, шаблоны, нетворкинг или сцену для собственного проекта.</p>
    </div>

    <div class="aud-grid">
      <div class="aud-card reveal">
        <div class="aud-pct">35%</div>
        <h4>Преподаватели</h4>
        <p>Международные отношения, право, лингвистика, экономика. Практика, примеры из гуманитарных дисциплин, готовые шаблоны заданий.</p>
      </div>
      <div class="aud-card reveal">
        <div class="aud-pct">30%</div>
        <h4>Студенты и аспиранты</h4>
        <p>Честный разговор на равных, возможность выступить и показать собственный проект на выставке.</p>
      </div>
      <div class="aud-card reveal">
        <div class="aud-pct">15%</div>
        <h4>Руководители программ</h4>
        <p>Политики использования ИИ, защита данных, инфраструктура, модели внедрения и образцы регламентов.</p>
      </div>
      <div class="aud-card reveal">
        <div class="aud-pct">20%</div>
        <h4>Индустрия и государство</h4>
        <p>Запросы к выпускникам, пилотные проекты с вузом, качественный нетворкинг и доступ к талантам.</p>
      </div>
    </div>
  </div>
</section>

<!-- VENUE -->
<section id="venue" class="venue">
  <div class="container">
    <div class="venue-grid">
      <div class="venue-info reveal">
        <div class="section-tag">Место проведения</div>
        <h3>МГИМО МИД России · Москва</h3>
        <p>Конференция пройдёт в главном корпусе университета. Залы и аудитории уточняются после бронирования. В фойе — выставка студенческих проектов и тематические столы для нетворкинга.</p>

        <div class="venue-details">
          <div class="vd-row">
            <div class="vd-label">Адрес</div>
            <div class="vd-val">Москва, проспект Вернадского, 76</div>
          </div>
          <div class="vd-row">
            <div class="vd-label">Дата</div>
            <div class="vd-val">22 апреля 2027, четверг</div>
          </div>
          <div class="vd-row">
            <div class="vd-label">Время</div>
            <div class="vd-val">09:00 – 19:30</div>
          </div>
          <div class="vd-row">
            <div class="vd-label">Формат</div>
            <div class="vd-val">Очно + онлайн-трансляция</div>
          </div>
          <div class="vd-row">
            <div class="vd-label">Участие</div>
            <div class="vd-val">Бесплатное, по регистрации</div>
          </div>
        </div>

        <a href="#register" class="btn btn-primary">Зарегистрироваться</a>
      </div>

      <div class="venue-visual reveal">
        <svg viewBox="0 0 400 500" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
          <rect width="400" height="500" fill="#EEF2F7"/>
          <!-- строгая сетка «университета» -->
          <g stroke="#12284C" stroke-width=".5" opacity=".15">
            <line x1="0" y1="80" x2="400" y2="80"/>
            <line x1="0" y1="160" x2="400" y2="160"/>
            <line x1="0" y1="240" x2="400" y2="240"/>
            <line x1="0" y1="320" x2="400" y2="320"/>
            <line x1="0" y1="400" x2="400" y2="400"/>
            <line x1="80" y1="0" x2="80" y2="500"/>
            <line x1="160" y1="0" x2="160" y2="500"/>
            <line x1="240" y1="0" x2="240" y2="500"/>
            <line x1="320" y1="0" x2="320" y2="500"/>
          </g>
          <!-- арка портала -->
          <g fill="none" stroke="#12284C" stroke-width="2">
            <path d="M 100 420 L 100 200 A 100 100 0 0 1 300 200 L 300 420"/>
            <path d="M 130 420 L 130 220 A 70 70 0 0 1 270 220 L 270 420" opacity=".5"/>
          </g>
          <!-- орбиты и узлы «алгоритма» -->
          <g fill="none" stroke="#B08D3C" stroke-width="1.2">
            <path d="M 40 480 A 340 340 0 0 1 380 140"/>
            <path d="M 80 480 A 280 280 0 0 1 360 200" opacity=".7"/>
            <path d="M 120 480 A 220 220 0 0 1 340 260" opacity=".5"/>
          </g>
          <g fill="#B08D3C">
            <circle cx="380" cy="140" r="6"/>
            <circle cx="360" cy="200" r="5"/>
            <circle cx="340" cy="260" r="4"/>
            <circle cx="200" cy="180" r="3" opacity=".7"/>
          </g>
          <g stroke="#B08D3C" stroke-width=".6" opacity=".5" fill="none">
            <line x1="380" y1="140" x2="360" y2="200"/>
            <line x1="360" y1="200" x2="340" y2="260"/>
            <line x1="340" y1="260" x2="200" y2="180"/>
          </g>
          <!-- подпись -->
          <text x="40" y="60" font-family="Fira Sans" font-size="11" fill="#8A6A1F" letter-spacing="2">МГИМО · МОСКВА</text>
        </svg>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section id="register" class="cta">
  <svg class="cta-svg" viewBox="0 0 1440 400" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
    <g fill="none" stroke="#B08D3C" stroke-width="1" opacity=".4">
      <path d="M 0 400 A 600 600 0 0 1 600 -200"/>
      <path d="M 1440 0 A 600 600 0 0 1 840 600"/>
    </g>
    <g fill="#B08D3C" opacity=".6">
      <circle cx="600" cy="-200" r="4"/>
      <circle cx="840" cy="600" r="4"/>
    </g>
  </svg>
  <div class="container cta-inner">
    <div class="cta-deadline">Приём заявок на доклады — до 5 марта 2027</div>
    <h2>Участие бесплатное, по регистрации</h2>
    <p>Присоединяйтесь к разговору о том, как университет и алгоритм работают вместе — честно, ответственно и практично.</p>
    <a href="#" class="btn btn-primary">Зарегистрироваться на конференцию</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="foot-grid">
      <div>
        <h5>Университет и алгоритм</h5>
        <p style="color:#8a96ac;max-width:360px">Научно-практическая конференция МГИМО МИД России об ответственном использовании ИИ в образовании.</p>
      </div>
      <div>
        <h5>Навигация</h5>
        <a href="#about">О конференции</a>
        <a href="#program">Программа</a>
        <a href="#sections">Секции</a>
        <a href="#mc">Мастер-классы</a>
      </div>
      <div>
        <h5>Контакты</h5>
        <a href="mailto:ai@mgimo.ru">ai@mgimo.ru</a>
        <a href="#">Telegram-канал</a>
        <a href="#">Политика конфиденциальности</a>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© 2026–2027 МГИМО МИД России</span>
      <span>22 апреля 2027 · Москва</span>
    </div>
  </div>
</footer>

<script>
  // Плавное появление блоков при скролле
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target); }
    });
  },{threshold:.12});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));
</script>

</body>
</html># gpashedko.github.io
