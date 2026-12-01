
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DEYBS BARBECUE | Texas Style BBQ</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #0e0c0b;
      --bg-card: #161311;
      --bg-card-hover: #1e1a17;
      --gold: #d49a49;
      --gold-light: #e8b872;
      --ember: #b83b2b;
      --cream: #f4efe6;
      --muted: #a39a8e;
      --border: rgba(212, 154, 73, 0.22);
      --whatsapp: #25d366;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--cream);
      font-family: 'Plus Jakarta Sans', sans-serif;
      line-height: 1.6;
      overflow-x: hidden;
    }

    h1, h2, h3, .brand-font {
      font-family: 'Cinzel', serif;
      letter-spacing: 0.06em;
    }

    /* NAVBAR */
    header {
      position: fixed;
      top: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(14, 12, 11, 0.9);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }

    .nav-container {
      max-width: 1240px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      display: flex;
      flex-direction: column;
      text-decoration: none;
    }

    .logo-main {
      font-family: 'Cinzel', serif;
      font-size: 1.6rem;
      font-weight: 800;
      color: var(--cream);
      line-height: 1;
      letter-spacing: 0.12em;
    }

    .logo-sub {
      font-size: 0.68rem;
      color: var(--gold);
      letter-spacing: 0.28em;
      text-transform: uppercase;
      margin-top: 3px;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 1.8rem;
    }

    nav a {
      color: var(--cream);
      text-decoration: none;
      font-size: 0.85rem;
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      transition: color 0.3s ease;
    }

    nav a:hover {
      color: var(--gold);
    }

    .btn-wa-nav {
      background: linear-gradient(135deg, var(--gold), #b0782d);
      color: #0e0c0b;
      padding: 0.6rem 1.2rem;
      border-radius: 4px;
      font-weight: 700;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      text-decoration: none;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .btn-wa-nav:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(212, 154, 73, 0.3);
    }

    /* HERO */
    .hero {
      min-height: 92vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 8rem 1.5rem 5rem;
      position: relative;
      background: 
        radial-gradient(circle at 50% 35%, rgba(184, 59, 43, 0.16), transparent 60%),
        radial-gradient(circle at 50% 80%, rgba(212, 154, 73, 0.1), transparent 55%),
        linear-gradient(180deg, #090807 0%, #0e0c0b 100%);
      border-bottom: 1px solid var(--border);
    }

    .hero-content {
      max-width: 820px;
    }

    .badge-texas {
      display: inline-block;
      border: 1px solid var(--gold);
      color: var(--gold);
      padding: 0.4rem 1.2rem;
      font-size: 0.75rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      margin-bottom: 1.5rem;
      background: rgba(212, 154, 73, 0.06);
    }

    .hero h1 {
      font-size: clamp(2.8rem, 7vw, 5.2rem);
      font-weight: 800;
      line-height: 1.05;
      color: var(--cream);
      margin-bottom: 0.5rem;
    }

    .hero-subtitle {
      font-family: 'Cinzel', serif;
      font-size: clamp(1.1rem, 2.5vw, 1.5rem);
      color: var(--gold);
      letter-spacing: 0.22em;
      margin-bottom: 1.5rem;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.05rem;
      max-width: 600px;
      margin: 0 auto 2.5rem;
    }

    .hero-actions {
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn-primary {
      background: var(--gold);
      color: #0e0c0b;
      padding: 1rem 2rem;
      border-radius: 4px;
      font-weight: 700;
      text-decoration: none;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      font-size: 0.88rem;
      transition: all 0.3s ease;
    }

    .btn-primary:hover {
      background: var(--gold-light);
      transform: translateY(-2px);
    }

    .btn-secondary {
      border: 1px solid var(--gold);
      color: var(--cream);
      padding: 1rem 2rem;
      border-radius: 4px;
      font-weight: 600;
      text-decoration: none;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      font-size: 0.88rem;
      transition: all 0.3s ease;
    }

    .btn-secondary:hover {
      background: rgba(212, 154, 73, 0.12);
    }

    /* SECTIONS GENERAL */
    section {
      max-width: 1240px;
      margin: 0 auto;
      padding: 5.5rem 1.5rem;
    }

    .section-header {
      text-align: center;
      margin-bottom: 3.5rem;
    }

    .section-tag {
      color: var(--gold);
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.25em;
      display: block;
      margin-bottom: 0.6rem;
    }

    .section-title {
      font-size: clamp(2rem, 4vw, 2.8rem);
      color: var(--cream);
    }

    .section-note {
      color: var(--muted);
      font-size: 0.92rem;
      margin-top: 0.5rem;
    }

    /* GRID & CARDS */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1.8rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.6rem;
    }

    .menu-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.8rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.3s ease, border-color 0.3s ease, background 0.3s ease;
      position: relative;
    }

    .menu-card:hover {
      transform: translateY(-4px);
      border-color: var(--gold);
      background: var(--bg-card-hover);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 1rem;
      margin-bottom: 0.75rem;
      border-bottom: 1px dashed rgba(212, 154, 73, 0.25);
      padding-bottom: 0.75rem;
    }

    .item-title {
      font-family: 'Cinzel', serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--cream);
    }

    .item-badge {
      display: inline-block;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.72rem;
      font-weight: 600;
      color: var(--gold);
      background: rgba(212, 154, 73, 0.12);
      padding: 0.2rem 0.6rem;
      border-radius: 3px;
      margin-top: 0.3rem;
      letter-spacing: 0.05em;
    }

    .item-price {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--gold);
      white-space: nowrap;
    }

    .item-desc {
      color: var(--muted);
      font-size: 0.92rem;
      margin-bottom: 1.4rem;
    }

    .btn-order-sm {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      width: 100%;
      padding: 0.65rem 1rem;
      background: transparent;
      border: 1px solid rgba(212, 154, 73, 0.4);
      color: var(--gold-light);
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      border-radius: 4px;
      transition: all 0.25s ease;
    }

    .btn-order-sm:hover {
      background: var(--gold);
      color: #0e0c0b;
      border-color: var(--gold);
    }

    /* HUMO Y MAIZ FEATURE BOX */
    .humo-maiz-box {
      background: linear-gradient(145deg, #1b1613, #110e0c);
      border: 2px solid var(--gold);
      border-radius: 10px;
      padding: 3rem 2rem;
      position: relative;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
    }

    .humo-maiz-header {
      text-align: center;
      margin-bottom: 2.5rem;
    }

    .humo-maiz-header h2 {
      font-size: clamp(2rem, 4vw, 3rem);
      color: var(--gold);
    }

    .humo-maiz-header p {
      font-style: italic;
      color: var(--cream);
      letter-spacing: 0.1em;
    }

    /* COMPLEMENTOS & BEBIDAS */
    .info-panel {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 2.2rem;
    }

    .info-panel h3 {
      color: var(--gold);
      font-size: 1.4rem;
      margin-bottom: 1.2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.8rem;
    }

    .simple-list {
      list-style: none;
    }

    .simple-list li {
      padding: 0.65rem 0;
      border-bottom: 1px dashed rgba(255, 255, 255, 0.07);
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 1rem;
      font-size: 0.95rem;
    }

    .simple-list li:last-child {
      border-bottom: none;
    }

    .sub-detail {
      display: block;
      font-size: 0.82rem;
      color: var(--muted);
    }

    /* GALERIA CARTA IMPRESA (IMAGENES ORIGINALES) */
    .printed-menu-section {
      background: #13100e;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      max-width: 100%;
    }

    .printed-inner {
      max-width: 1240px;
      margin: 0 auto;
      padding: 5.5rem 1.5rem;
    }

    .menu-images-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 2.5rem;
      align-items: start;
    }

    .menu-img-frame {
      background: #1b1714;
      padding: 1rem;
      border: 1px solid var(--gold);
      border-radius: 8px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.65);
      transition: transform 0.35s ease;
    }

    .menu-img-frame:hover {
      transform: scale(1.015);
    }

    .menu-img-frame img {
      width: 100%;
      height: auto;
      display: block;
      border-radius: 4px;
    }

    .menu-img-caption {
      text-align: center;
      color: var(--gold);
      font-size: 0.82rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      margin-top: 0.9rem;
    }

    /* FOOTER & HORARIOS */
    footer {
      background: #090807;
      border-top: 1px solid var(--border);
      padding: 4.5rem 1.5rem 2.5rem;
      text-align: center;
    }

    .footer-grid {
      max-width: 1000px;
      margin: 0 auto 3rem;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 2rem;
    }

    .footer-box h4 {
      font-family: 'Cinzel', serif;
      color: var(--gold);
      font-size: 1.1rem;
      margin-bottom: 0.8rem;
    }

    .footer-box p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .whatsapp-cta-big {
      display: inline-flex;
      align-items: center;
      gap: 0.7rem;
      background: var(--whatsapp);
      color: #081c0f;
      font-weight: 700;
      padding: 1rem 2.2rem;
      border-radius: 50px;
      text-decoration: none;
      font-size: 1rem;
      margin-top: 1rem;
      box-shadow: 0 10px 25px rgba(37, 211, 102, 0.25);
      transition: transform 0.25s ease;
    }

    .whatsapp-cta-big:hover {
      transform: translateY(-3px);
    }

    .copyright {
      color: #6b635b;
      font-size: 0.82rem;
      border-top: 1px solid rgba(255, 255, 255, 0.06);
      padding-top: 1.5rem;
    }

    /* FLOATING WHATSAPP */
    .float-wa {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: var(--whatsapp);
      color: #081c0f;
      padding: 0.85rem 1.3rem;
      border-radius: 50px;
      font-weight: 700;
      font-size: 0.88rem;
      text-decoration: none;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
      z-index: 999;
      display: flex;
      align-items: center;
      gap: 0.5rem;
      transition: transform 0.25s ease;
    }

    .float-wa:hover {
      transform: scale(1.05);
    }

    @media (max-width: 820px) {
      nav ul {
        display: none;
      }
    }
  </style>
</head>
<body>

  <!-- NAVEGACIÓN -->
  <header>
    <div class="nav-container">
      <a href="#" class="logo">
        <span class="logo-main">DEYBS</span>
        <span class="logo-sub">Texas Style BBQ</span>
      </a>
      <nav>
        <ul>
          <li><a href="#paquetes">Paquetes</a></li>
          <li><a href="#carnes">Por Gramaje</a></li>
          <li><a href="#platillos">Platillos & Entradas</a></li>
          <li><a href="#humo-maiz">Humo y Maíz</a></li>
          <li><a href="#burgers">Burgers</a></li>
          <li><a href="#carta-oficial">Carta</a></li>
        </ul>
      </nav>
      <a href="https://wa.me/528443805733?text=Hola%20DEYBS%20Barbecue,%20me%20gustar%C3%ADa%20hacer%20un%20pedido." target="_blank" class="btn-wa-nav">
        Pedir WhatsApp
      </a>
    </div>
  </header>

  <!-- HERO -->
  <div class="hero">
    <div class="hero-content">
      <span class="badge-texas">Auténtico Ahumado Texano</span>
      <h1>DEYBS BARBECUE</h1>
      <div class="hero-subtitle">HUMO LENTO. SABOR REAL.</div>
      <p>Cortes ahumados lentamente con madera seleccionada, pan brioche artesanal y el balance perfecto entre la tradición texana y el sabor mexicano.</p>
      <div class="hero-actions">
        <a href="#paquetes" class="btn-primary">Explorar Menú</a>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS%20Barbecue,%20quiero%20realizar%20un%20pedido." target="_blank" class="btn-secondary">WhatsApp: 844-380-5733</a>
      </div>
    </div>
  </div>

  <!-- PAQUETES -->
  <section id="paquetes">
    <div class="section-header">
      <span class="section-tag">Para Compartir o Disfrutar Solo</span>
      <h2 class="section-title">PAQUETES BBQ</h2>
    </div>

    <div class="grid-3">
      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">LONE STAR</div>
              <span class="item-badge">1 Persona</span>
            </div>
            <div class="item-price">$410</div>
          </div>
          <p class="item-desc">100g de brisket + 100g pulled pork + ½ salchicha + 1 side + pan brioche.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20paquete%20LONE%20STAR%20($410)" target="_blank" class="btn-order-sm">Ordenar Paquete</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">SAMPLER</div>
              <span class="item-badge">2 Personas</span>
            </div>
            <div class="item-price">$790</div>
          </div>
          <p class="item-desc">200g brisket + 200g pulled pork + 1 salchicha + 2 sides + pan brioche.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20paquete%20SAMPLER%20($790)" target="_blank" class="btn-order-sm">Ordenar Paquete</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">BBQ PLT</div>
              <span class="item-badge">2 Personas</span>
            </div>
            <div class="item-price">$820</div>
          </div>
          <p class="item-desc">200g brisket + 200g costilla de cerdo + 1 salchicha + 2 sides + pan brioche.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20paquete%20BBQ%20PLT%20($820)" target="_blank" class="btn-order-sm">Ordenar Paquete</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">TEXANO</div>
              <span class="item-badge">3 Personas</span>
            </div>
            <div class="item-price">$1,300</div>
          </div>
          <p class="item-desc">250g brisket + 250g costilla + 200g pulled pork + 3 sides + 1 salchicha + pan brioche.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20paquete%20TEXANO%20($1,300)" target="_blank" class="btn-order-sm">Ordenar Paquete</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">TEXAS FIVE</div>
              <span class="item-badge">5 Personas</span>
            </div>
            <div class="item-price">$1,950</div>
          </div>
          <p class="item-desc">400g de Brisket + 400g de Costillas de cerdo + 200g de Pulled Pork + 2 salchichas + 4 sides + pan brioche.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20paquete%20TEXAS%20FIVE%20($1,950)" target="_blank" class="btn-order-sm">Ordenar Paquete</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">TEXAS TEN</div>
              <span class="item-badge">10 Personas</span>
            </div>
            <div class="item-price">$3,950</div>
          </div>
          <p class="item-desc">750g de Brisket + 750g de Costilla de cerdo + 500g de Pulled Pork + 4 salchichas + 5 sides familiares + pan brioche.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20paquete%20TEXAS%20TEN%20($3,950)" target="_blank" class="btn-order-sm">Ordenar Paquete</a>
      </div>
    </div>
  </section>

  <!-- CARNES AHUMADAS POR GRAMAJE -->
  <section id="carnes">
    <div class="section-header">
      <span class="section-tag">Por Gramaje (1 kg / 500 g)</span>
      <h2 class="section-title">CARNES AHUMADAS</h2>
      <p class="section-note">*Incluye pan y salsa BBQ.</p>
    </div>

    <div class="grid-2">
      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">BRISKET</div>
            <div class="item-price">$1,590 / $815</div>
          </div>
          <p class="item-desc">1 kg ($1,590) o 500 g ($815). Corte estrella ahumado a baja temperatura.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Brisket%20por%20gramaje." target="_blank" class="btn-order-sm">Pedir Brisket</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">PULLED PORK</div>
            <div class="item-price">$1,090 / $590</div>
          </div>
          <p class="item-desc">1 kg ($1,090) o 500 g ($590). Cerdo deshebrado jugoso con nuestro rub de la casa.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Pulled%20Pork%20por%20gramaje." target="_blank" class="btn-order-sm">Pedir Pulled Pork</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">COSTILLA DE CERDO</div>
            <div class="item-price">$1,250 / $690</div>
          </div>
          <p class="item-desc">1 kg ($1,250) o 500 g ($690). Costillar tierno glaseado y ahumado lentamente.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Costilla%20de%20Cerdo%20por%20gramaje." target="_blank" class="btn-order-sm">Pedir Costilla</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div>
              <div class="item-title">PICAÑA AHUMADA</div>
              <span class="item-badge">Viernes a Domingo</span>
            </div>
            <div class="item-price">$1,590 / $815</div>
          </div>
          <p class="item-desc">1 kg ($1,590) o 500 g ($815). Edición especial de fin de semana.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Pica%C3%B1a%20Ahumada%20por%20gramaje." target="_blank" class="btn-order-sm">Pedir Picaña</a>
      </div>
    </div>
  </section>

  <!-- ENTRADAS Y PLATILLOS BBQ -->
  <section id="platillos">
    <div class="grid-2">
      <!-- ENTRADAS -->
      <div class="info-panel">
        <h3><span>ENTRADAS</span></h3>
        <ul class="simple-list">
          <li><span>Nachos Brisket</span> <strong class="item-price">$240</strong></li>
          <li><span>Baked Potato</span> <strong class="item-price">$250</strong></li>
          <li><span>Loaded Fries</span> <strong class="item-price">$150</strong></li>
          <li><span>Nachos P. Pork</span> <strong class="item-price">$220</strong></li>
        </ul>
      </div>

      <!-- PLATILLOS INDIVIDUALES -->
      <div class="info-panel">
        <h3><span>PLATILLOS BBQ</span> <small style="font-size:0.75rem; color:var(--muted); font-family:'Plus Jakarta Sans';">200g + elote, salsa bbq y pan</small></h3>
        <ul class="simple-list">
          <li><span>Brisket</span> <strong class="item-price">$330</strong></li>
          <li><span>Costilla de Cerdo</span> <strong class="item-price">$280</strong></li>
          <li><span>Picaña</span> <strong class="item-price">$330</strong></li>
          <li><span>Salchicha Ahumada</span> <strong class="item-price">$120</strong></li>
          <li><span>Pulled Pork</span> <strong class="item-price">$240</strong></li>
        </ul>
      </div>
    </div>
  </section>

  <!-- HUMO Y MAIZ -->
  <section id="humo-maiz">
    <div class="humo-maiz-box">
      <div class="humo-maiz-header">
        <span class="section-tag">Especialidades by DEYBS</span>
        <h2>HUMO Y MAÍZ</h2>
        <p>Humo texano, sabor mexicano.</p>
      </div>

      <div class="grid-2">
        <div class="menu-card">
          <div>
            <div class="card-top">
              <div class="item-title">Trío Deybs</div>
              <div class="item-price">$239</div>
            </div>
            <p class="item-desc">Tres (3) tacos, brisket, picaña y pulled pork, en tortilla de maíz azul con nuestro trío de salsas: la verde (jalapeño), la blanca (piquín) y la roja (morita).</p>
          </div>
          <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Tr%C3%ADo%20Deybs%20($239)" target="_blank" class="btn-order-sm">Ordenar Trío Deybs</a>
        </div>

        <div class="menu-card">
          <div>
            <div class="card-top">
              <div class="item-title">Trío de Brisket</div>
              <div class="item-price">$249</div>
            </div>
            <p class="item-desc">Tres (3) tacos de brisket ahumado, en tortilla de maíz azul con nuestro trío de salsas: la verde (jalapeño), la blanca (piquín) y la roja (morita).</p>
          </div>
          <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Tr%C3%ADo%20de%20Brisket%20($249)" target="_blank" class="btn-order-sm">Ordenar Trío Brisket</a>
        </div>

        <div class="menu-card">
          <div>
            <div class="card-top">
              <div class="item-title">Esquites Tejanos</div>
              <div class="item-price">$190</div>
            </div>
            <p class="item-desc">Elote desgranado blanco, chile poblano tatemado, queso cotija y crema de chile jalapeño, con un toque texano y tortilla crujiente. <strong style="color:var(--gold);">Agrega brisket +$60</strong></p>
          </div>
          <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Esquites%20Tejanos%20($190)" target="_blank" class="btn-order-sm">Ordenar Esquites</a>
        </div>

        <div class="menu-card">
          <div>
            <div class="card-top">
              <div class="item-title">Charro Beans</div>
              <div class="item-price">$95 / $180</div>
            </div>
            <p class="item-desc">Frijoles charros cocidos a fuego lento con tocino, salchicha artesanal (deybs), al estilo LAFRAGUA. (8 oz / 16 oz).</p>
          </div>
          <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20Charro%20Beans" target="_blank" class="btn-order-sm">Ordenar Charro Beans</a>
        </div>
      </div>
    </div>
  </section>

  <!-- HAMBURGUESAS & MAS -->
  <section id="burgers">
    <div class="section-header">
      <span class="section-tag">En Pan Brioche Artesanal</span>
      <h2 class="section-title">HAMBURGUESAS & MÁS</h2>
      <p class="section-note">*Agrega papas en tu burger por $45 extras</p>
    </div>

    <div class="grid-2">
      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">MEAT LOVERS</div>
            <div class="item-price">$350</div>
          </div>
          <p class="item-desc">En pan brioche, brisket y pulled pork ahumado, queso americano gratinado y coronado con salchicha ahumada. ¡Todo un reto!</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20la%20Burger%20MEAT%20LOVERS%20($350)" target="_blank" class="btn-order-sm">Ordenar Meat Lovers</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">BRISKET BURGER</div>
            <div class="item-price">$240</div>
          </div>
          <p class="item-desc">En pan brioche, brisket ahumado, aderezo de la casa, queso, ensalada de col y cebollas crispy.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20la%20BRISKET%20BURGER%20($240)" target="_blank" class="btn-order-sm">Ordenar Brisket Burger</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">PULLED PORK BURGER</div>
            <div class="item-price">$200</div>
          </div>
          <p class="item-desc">En pan brioche, pulled pork ahumado, aderezo de la casa, queso, ensalada de col y cebollas crispy.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20la%20PULLED%20PORK%20BURGER%20($200)" target="_blank" class="btn-order-sm">Ordenar Pulled Pork Burger</a>
      </div>

      <div class="menu-card">
        <div>
          <div class="card-top">
            <div class="item-title">MENÚ INFANTIL</div>
            <div class="item-price">$95</div>
          </div>
          <p class="item-desc">Nuggets de pollo acompañados con una porción infantil de papas o mac n' cheese.</p>
        </div>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS,%20quiero%20pedir%20el%20MEN%C3%9A%20INFANTIL%20($95)" target="_blank" class="btn-order-sm">Ordenar Menú Infantil</a>
      </div>
    </div>
  </section>

  <!-- COMPLEMENTOS Y BEBIDAS -->
  <section id="extras">
    <div class="grid-2">
      <div class="info-panel">
        <h3><span>COMPLEMENTOS</span> <span class="item-price">$95 c/u</span></h3>
        <ul class="simple-list">
          <li><span>Mac N' Cheese</span></li>
          <li><span>Creamed Corn</span></li>
          <li><span>Ensalada de Col</span></li>
          <li><span>Papas Fritas (250g)</span></li>
          <li><span>Elote Amarillo (1 pieza)</span></li>
          <li><span>Charro Beans</span></li>
        </ul>
      </div>

      <div class="info-panel">
        <h3><span>BEBIDAS</span></h3>
        <ul class="simple-list">
          <li>
            <div>
              Refresco de Vidrio (350ml)
              <span class="sub-detail">Coca Cola, Coca Light, Coca Zero, Sprite y Joya de Manzana.</span>
            </div>
            <strong class="item-price">$55</strong>
          </li>
          <li>
            <div>
              Aguas Frescas (560ml)
              <span class="sub-detail">Guayaba-Jamaica, Horchata, Pepino-Limón, Tamarindo, Mango.</span>
            </div>
            <strong class="item-price">$55</strong>
          </li>
          <li><span>Agua Mineral</span> <strong class="item-price">$55</strong></li>
          <li><span>Agua Natural</span> <strong class="item-price">$40</strong></li>
        </ul>
      </div>
    </div>
  </section>

  <!-- SECCIÓN CON LAS IMÁGENES ORIGINALES DEL MENÚ -->
  <div id="carta-oficial" class="printed-menu-section">
    <div class="printed-inner">
      <div class="section-header">
        <span class="section-tag">Carta Oficial</span>
        <h2 class="section-title">MENÚ IMPRESO DEYBS</h2>
        <p class="section-note">Consulta o descarga nuestra carta completa en formato visual.</p>
      </div>

      <div class="menu-images-grid">
        <div class="menu-img-frame">
          <img src="img/19607.jgp.jpeg" alt="Menú DEYBS Barbecue - Entradas, Platillos BBQ, Humo y Maíz y Hamburguesas" />
          <div class="menu-img-caption">Carta Principal & Especialidades</div>
        </div>
        <div class="menu-img-frame">
          <img src="img/19604.jgp.jpeg" alt="Menú DEYBS Barbecue - Paquetes, Carnes Ahumadas, Complementos y Bebidas" />
          <div class="menu-img-caption">Paquetes & Carnes por Gramaje</div>
        </div>
      </div>
    </div>
  </div>

  <!-- FOOTER & HORARIOS -->
  <footer>
    <div class="footer-grid">
      <div class="footer-box">
        <h4>HORARIOS DE SERVICIO</h4>
        <p>
          <strong>Miércoles y Jueves:</strong> 2:00 – 9:00 p.m.<br>
          <strong>Viernes y Sábados:</strong> 2:00 – 10:00 p.m.<br>
          <strong>Domingos:</strong> 1:00 – 8:00 p.m.
        </p>
      </div>

      <div class="footer-box">
        <h4>PEDIDOS DIRECTOS</h4>
        <p>Ordena directo por WhatsApp y recoge o recibe tu pedido caliente.</p>
        <a href="https://wa.me/528443805733?text=Hola%20DEYBS%20Barbecue,%20me%20gustar%C3%ADa%20hacer%20un%20pedido." target="_blank" class="whatsapp-cta-big">
          WhatsApp: 844-380-5733
        </a>
      </div>
    </div>

    <div class="copyright">
      © 2026 DEYBS BARBECUE — TEXAS STYLE BBQ. HUMO LENTO. SABOR REAL.
    </div>
  </footer>

  <!-- BOTÓN FLOTANTE WHATSAPP -->
  <a href="https://www.google.com/maps/place/Deybs+BBQ/@25.4444854,-100.9783669,17z/data=!3m1!4b1!4m6!3m5!1s0x8688133a164683cb:0x9a29d316ba0a5455!8m2!3d25.4444854!4d-100.975792!16s%2Fg%2F11q2qvsc69?entry=ttu&g_ep=EgoyMDI2MTEyMy4wIKXMDSoASAFQAw%3D%3D" target="_blank" class="float-wa">
    📍 Nos encontramos en José María LaFragua #776, Col. Cumbres, Saltillo, COAH.

  </a>
  </a>

</body>
</html>
