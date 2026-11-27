[index.html](https://github.com/user-attachments/files/35519613/index.html)[Uploading inde<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aurora Café — Onde cada xícara conta uma história</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<meta name="description" content="Aurora Café em Goiânia: cafés especiais, torra artesanal, doces e salgados feitos na hora. Veja o cardápio, faça seu pedido e reserve sua mesa.">
<meta name="theme-color" content="#1C0F08">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%231C0F08'/%3E%3Ctext x='32' y='44' font-size='34' text-anchor='middle' fill='%23C07A38' font-family='serif'%3EA%3C/text%3E%3C/svg%3E">
<meta property="og:type" content="website">
<meta property="og:locale" content="pt_BR">
<meta property="og:title" content="Aurora Café — Onde cada xícara conta uma história">
<meta property="og:description" content="Cafés especiais, torra artesanal e um espaço aconchegante em Goiânia.">
<meta property="og:image" content="https://images.unsplash.com/photo-1770739538932-433941c1267e?auto=format&fit=crop&w=1200&h=630&q=70">
<meta name="twitter:card" content="summary_large_image">
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CafeOrCoffeeShop",
  "name": "Aurora Café",
  "servesCuisine": "Café, doces e salgados",
  "telephone": "+55 62 3322-4455",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Rua das Flores, 142 — Setor Bueno",
    "addressLocality": "Goiânia",
    "addressRegion": "GO",
    "postalCode": "74215-100",
    "addressCountry": "BR"
  },
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "07:00", "closes": "20:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Saturday","Sunday"], "opens": "08:00", "closes": "18:00" }
  ]
}
</script>
<noscript><style>.reveal{opacity:1!important;transform:none!important}</style></noscript>
<style>
  :root {
    --espresso:    #1C0F08;
    --mocha:       #3B1F0E;
    --caramel:     #C07A38;
    --crema:       #F0D9B5;
    --latte:       #E8C99A;
    --foam:        #FDF6EE;
    --sage:        #7A8C6E;
    --dust:        #B8A89A;
    --white:       #FFFFFF;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--foam);
    color: var(--espresso);
    overflow-x: hidden;
  }

  /* ── FLOATING ILLUSTRATIONS ── */
  .float-layer {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }

  .bean {
    position: absolute;
    opacity: 0.07;
    animation: floatBean linear infinite;
  }

  @keyframes floatBean {
    0%   { transform: translateY(110vh) rotate(0deg); opacity: 0; }
    10%  { opacity: 0.07; }
    90%  { opacity: 0.07; }
    100% { transform: translateY(-15vh) rotate(720deg); opacity: 0; }
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    padding: 0 5%;
    height: 70px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: transparent;
    transition: background 0.4s, box-shadow 0.4s;
  }

  nav.scrolled {
    background: rgba(28,15,8,0.95);
    backdrop-filter: blur(10px);
    box-shadow: 0 2px 30px rgba(0,0,0,0.3);
  }

  .nav-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.7rem;
    font-weight: 600;
    color: var(--crema);
    letter-spacing: 0.05em;
    text-decoration: none;
  }

  .nav-logo span { color: var(--caramel); }

  .nav-links {
    display: flex;
    gap: 2.2rem;
    list-style: none;
  }

  .nav-links a {
    color: var(--crema);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    opacity: 0.8;
    transition: opacity 0.2s, color 0.2s;
    position: relative;
  }

  .nav-links a::after {
    content: '';
    position: absolute;
    bottom: -3px; left: 0; right: 100%;
    height: 1px;
    background: var(--caramel);
    transition: right 0.3s;
  }

  .nav-links a:hover { opacity: 1; color: var(--caramel); }
  .nav-links a:hover::after { right: 0; }

  .nav-cta {
    background: var(--caramel);
    color: var(--espresso) !important;
    padding: 0.5rem 1.3rem;
    border-radius: 50px;
    opacity: 1 !important;
    transition: transform 0.2s, box-shadow 0.2s !important;
  }

  .nav-cta:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(192,122,56,0.4);
  }

  .hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
    padding: 5px;
  }

  .hamburger span {
    width: 24px; height: 2px;
    background: var(--crema);
    border-radius: 2px;
    transition: transform 0.3s, opacity 0.3s;
  }

  /* ── HERO ── */
  #hero {
    height: 100vh;
    min-height: 600px;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    background: var(--espresso);
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 30% 60%, #3B1F0E 0%, #1C0F08 60%, #0D0604 100%);
  }

  .hero-smoke {
    position: absolute;
    inset: 0;
    background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='800' height='800'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.006' numOctaves='4' seed='2'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='800' height='800' filter='url(%23n)' opacity='0.08'/%3E%3C/svg%3E") repeat;
    opacity: 0.5;
    animation: smokeDrift 30s linear infinite;
  }

  @keyframes smokeDrift { to { background-position: 800px 400px; } }

  .hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    padding: 0 5%;
    max-width: 800px;
  }

  .hero-eyebrow {
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.3s forwards;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3.5rem, 9vw, 7.5rem);
    font-weight: 300;
    line-height: 0.95;
    color: var(--crema);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.5s forwards;
  }

  .hero-title em {
    font-style: italic;
    color: var(--caramel);
    font-weight: 400;
  }

  .hero-sub {
    font-size: 1rem;
    font-weight: 300;
    color: var(--dust);
    line-height: 1.8;
    max-width: 480px;
    margin: 0 auto 2.5rem;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.7s forwards;
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.9s forwards;
  }

  .btn-primary {
    background: var(--caramel);
    color: var(--espresso);
    border: none;
    padding: 0.9rem 2.2rem;
    border-radius: 50px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.9rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    cursor: pointer;
    transition: transform 0.25s, box-shadow 0.25s;
  }

  .btn-primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 30px rgba(192,122,56,0.45);
  }

  .btn-outline {
    background: transparent;
    color: var(--crema);
    border: 1px solid rgba(240,217,181,0.4);
    padding: 0.9rem 2.2rem;
    border-radius: 50px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.9rem;
    font-weight: 400;
    cursor: pointer;
    transition: border-color 0.2s, color 0.2s, transform 0.25s;
  }

  .btn-outline:hover {
    border-color: var(--caramel);
    color: var(--caramel);
    transform: translateY(-3px);
  }

  .hero-scroll {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    opacity: 0;
    animation: fadeIn 1s ease 1.4s forwards;
    cursor: pointer;
  }

  .hero-scroll span {
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--dust);
  }

  .scroll-line {
    width: 1px;
    height: 50px;
    background: linear-gradient(to bottom, var(--caramel), transparent);
    animation: scrollPulse 1.8s ease infinite;
  }

  @keyframes scrollPulse {
    0%, 100% { opacity: 0.4; transform: scaleY(1); }
    50% { opacity: 1; transform: scaleY(1.3); transform-origin: top; }
  }

  /* ── ABOUT ── */
  #sobre {
    padding: 8rem 5%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
    position: relative;
  }

  .about-visual {
    position: relative;
  }

  .about-img-frame {
    width: 100%;
    aspect-ratio: 4/5;
    border-radius: 12px;
    overflow: hidden;
    background: linear-gradient(135deg, #3B1F0E, #C07A38 60%, #1C0F08);
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  .coffee-illustration {
    width: 70%;
    opacity: 0.9;
  }

  .about-badge {
    position: absolute;
    bottom: -1.5rem;
    right: -1.5rem;
    width: 130px;
    height: 130px;
    background: var(--caramel);
    border-radius: 50%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    box-shadow: 0 8px 30px rgba(192,122,56,0.4);
    animation: rotateBadge 20s linear infinite;
  }

  @keyframes rotateBadge {
    to { transform: rotate(360deg); }
  }

  .about-badge .num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.2rem;
    font-weight: 600;
    color: var(--espresso);
    line-height: 1;
    animation: rotateBadge 20s linear infinite reverse;
  }

  .about-badge .label {
    font-size: 0.62rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--espresso);
    opacity: 0.8;
    animation: rotateBadge 20s linear infinite reverse;
  }

  .about-tag {
    font-size: 0.7rem;
    font-weight: 500;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 1rem;
  }

  .about-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 400;
    line-height: 1.2;
    color: var(--espresso);
    margin-bottom: 1.5rem;
  }

  .about-title em { font-style: italic; color: var(--caramel); }

  .about-text {
    font-size: 0.95rem;
    font-weight: 300;
    line-height: 1.9;
    color: #5a3e30;
    margin-bottom: 1.5rem;
  }

  .about-stats {
    display: flex;
    gap: 2rem;
    margin-top: 2.5rem;
  }

  .stat-item {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
  }

  .stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.5rem;
    font-weight: 600;
    color: var(--caramel);
    line-height: 1;
  }

  .stat-label {
    font-size: 0.75rem;
    font-weight: 400;
    color: var(--dust);
    letter-spacing: 0.05em;
  }

  /* ── MENU ── */
  #cardapio {
    background: var(--espresso);
    padding: 7rem 5%;
    position: relative;
    overflow: hidden;
  }

  .section-header {
    text-align: center;
    margin-bottom: 4rem;
  }

  .section-tag {
    font-size: 0.7rem;
    font-weight: 500;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 0.8rem;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 5vw, 3.8rem);
    font-weight: 300;
    color: var(--crema);
    line-height: 1.15;
  }

  .section-title em { font-style: italic; color: var(--caramel); }

  .menu-tabs {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    flex-wrap: wrap;
    margin-bottom: 3rem;
  }

  .tab-btn {
    background: transparent;
    border: 1px solid rgba(240,217,181,0.2);
    color: var(--dust);
    padding: 0.55rem 1.4rem;
    border-radius: 50px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.82rem;
    font-weight: 400;
    letter-spacing: 0.05em;
    cursor: pointer;
    transition: all 0.25s;
  }

  .tab-btn:hover, .tab-btn.active {
    background: var(--caramel);
    border-color: var(--caramel);
    color: var(--espresso);
    font-weight: 500;
  }

  .menu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.5rem;
    max-width: 1200px;
    margin: 0 auto;
  }

  .menu-card {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(240,217,181,0.08);
    border-radius: 16px;
    overflow: hidden;
    cursor: pointer;
    transition: transform 0.25s, box-shadow 0.25s, border-color 0.25s;
    position: relative;
    will-change: transform;
  }

  @media (hover: hover) {
    .menu-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 16px 40px rgba(0,0,0,0.35);
      border-color: rgba(192,122,56,0.3);
    }
  }

  .menu-grid.animating {
    animation: gridFadeIn 0.25s ease forwards;
  }

  @keyframes gridFadeIn {
    from { opacity: 0; transform: translateY(8px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .ver-mais-wrap {
    text-align: center;
    margin-top: 2.5rem;
  }

  .menu-card-img {
    width: 100%;
    aspect-ratio: 16/10;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 4rem;
    position: relative;
    overflow: hidden;
  }

  .menu-card-img::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, transparent 40%, rgba(28,15,8,0.8));
  }

  .menu-card-body {
    padding: 1.2rem 1.4rem 1.4rem;
  }

  .menu-card-tag {
    font-size: 0.65rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 0.4rem;
  }

  .menu-card-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.35rem;
    font-weight: 400;
    color: var(--crema);
    margin-bottom: 0.4rem;
  }

  .menu-card-desc {
    font-size: 0.8rem;
    font-weight: 300;
    color: var(--dust);
    line-height: 1.6;
    margin-bottom: 1rem;
  }

  .menu-card-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .menu-price {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    color: var(--caramel);
  }

  .add-btn {
    width: 36px; height: 36px;
    border-radius: 50%;
    background: var(--caramel);
    border: none;
    color: var(--espresso);
    font-size: 1.3rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 300;
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .add-btn:hover {
    transform: scale(1.15);
    box-shadow: 0 4px 15px rgba(192,122,56,0.5);
  }

  .menu-badge {
    position: absolute;
    top: 0.8rem;
    left: 0.8rem;
    background: var(--caramel);
    color: var(--espresso);
    font-size: 0.62rem;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 0.2rem 0.7rem;
    border-radius: 50px;
    z-index: 2;
  }

  /* ── EXPERIENCE ── */
  #experiencia {
    padding: 8rem 5%;
    max-width: 1200px;
    margin: 0 auto;
  }

  .exp-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    margin-top: 4rem;
  }

  .exp-card {
    background: var(--white);
    border-radius: 20px;
    padding: 2.5rem 2rem;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s, box-shadow 0.3s;
    cursor: default;
  }

  .exp-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--caramel);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.4s;
  }

  .exp-card:hover { transform: translateY(-5px); box-shadow: 0 20px 50px rgba(28,15,8,0.1); }
  .exp-card:hover::before { transform: scaleX(1); }

  .exp-icon {
    font-size: 2.5rem;
    margin-bottom: 1.5rem;
    display: block;
  }

  .exp-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    color: var(--espresso);
    margin-bottom: 0.7rem;
  }

  .exp-text {
    font-size: 0.88rem;
    font-weight: 300;
    color: #7a6055;
    line-height: 1.8;
  }

  /* ── DESTAQUES ── */
  #destaques {
    background: linear-gradient(160deg, var(--mocha) 0%, var(--espresso) 100%);
    padding: 7rem 5%;
    position: relative;
    overflow: hidden;
  }

  .featured-grid {
    display: grid;
    grid-template-columns: 1.4fr 1fr;
    gap: 3rem;
    align-items: center;
    max-width: 1100px;
    margin: 4rem auto 0;
  }

  .featured-main {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(240,217,181,0.12);
    border-radius: 24px;
    padding: 3rem;
    position: relative;
    overflow: hidden;
  }

  .featured-main::before {
    content: '';
    position: absolute;
    top: -50px; right: -50px;
    width: 200px; height: 200px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(192,122,56,0.2), transparent 70%);
  }

  .featured-emoji {
    font-size: 4rem;
    display: block;
    margin-bottom: 1rem;
  }

  .featured-tag {
    font-size: 0.68rem;
    font-weight: 500;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 0.5rem;
  }

  .featured-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.4rem;
    font-weight: 400;
    color: var(--crema);
    line-height: 1.2;
    margin-bottom: 1rem;
  }

  .featured-desc {
    font-size: 0.9rem;
    font-weight: 300;
    color: var(--dust);
    line-height: 1.8;
    margin-bottom: 2rem;
  }

  .featured-price {
    font-family: 'Cormorant Garamond', serif;
    font-size: 3rem;
    font-weight: 600;
    color: var(--caramel);
    line-height: 1;
    margin-bottom: 1.5rem;
  }

  .featured-price small {
    font-size: 1rem;
    font-weight: 300;
    color: var(--dust);
  }

  .featured-side {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }

  .side-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(240,217,181,0.1);
    border-radius: 16px;
    padding: 1.4rem 1.6rem;
    display: flex;
    align-items: center;
    gap: 1.2rem;
    cursor: pointer;
    transition: all 0.25s;
  }

  .side-card:hover {
    background: rgba(192,122,56,0.15);
    border-color: rgba(192,122,56,0.3);
    transform: translateX(5px);
  }

  .side-card-emoji { font-size: 2rem; }

  .side-card-info { flex: 1; }

  .side-card-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.1rem;
    font-weight: 400;
    color: var(--crema);
    margin-bottom: 0.2rem;
  }

  .side-card-desc {
    font-size: 0.75rem;
    font-weight: 300;
    color: var(--dust);
  }

  .side-card-price {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 600;
    color: var(--caramel);
  }

  /* ── TESTIMONIALS ── */
  #avaliacoes {
    padding: 8rem 5%;
    background: var(--foam);
  }

  .testimonials-track {
    display: flex;
    gap: 1.5rem;
    max-width: 1100px;
    margin: 4rem auto 0;
    overflow: hidden;
    position: relative;
  }

  .testimonial-slide {
    display: flex;
    gap: 1.5rem;
    transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
    width: 100%;
  }

  .testimonial-card {
    background: var(--white);
    border-radius: 20px;
    padding: 2rem 2.2rem;
    flex: 0 0 calc(33.33% - 1rem);
    border: 1px solid rgba(28,15,8,0.06);
    transition: transform 0.3s, box-shadow 0.3s;
    position: relative;
  }

  .testimonial-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 15px 40px rgba(28,15,8,0.08);
  }

  .stars {
    color: var(--caramel);
    font-size: 1rem;
    letter-spacing: 0.1em;
    margin-bottom: 1rem;
  }

  .testimonial-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.1rem;
    font-weight: 400;
    font-style: italic;
    color: var(--espresso);
    line-height: 1.7;
    margin-bottom: 1.5rem;
  }

  .testimonial-author {
    display: flex;
    align-items: center;
    gap: 0.8rem;
  }

  .author-avatar {
    width: 42px; height: 42px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    background: var(--latte);
  }

  .author-name {
    font-size: 0.85rem;
    font-weight: 500;
    color: var(--espresso);
  }

  .author-date {
    font-size: 0.72rem;
    font-weight: 300;
    color: var(--dust);
  }

  .testimonials-nav {
    display: flex;
    justify-content: center;
    gap: 0.8rem;
    margin-top: 2.5rem;
  }

  .nav-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--dust);
    cursor: pointer;
    transition: background 0.3s, transform 0.3s;
    border: none;
  }

  .nav-dot.active {
    background: var(--caramel);
    transform: scale(1.4);
  }

  /* ── VISIT ── */
  #visita {
    background: var(--espresso);
    padding: 7rem 5%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
  }

  .visit-info { }

  .visit-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 300;
    color: var(--crema);
    line-height: 1.2;
    margin-bottom: 2rem;
  }

  .visit-title em { font-style: italic; color: var(--caramel); }

  .visit-detail {
    display: flex;
    align-items: flex-start;
    gap: 1.2rem;
    margin-bottom: 1.5rem;
  }

  .visit-icon {
    width: 44px; height: 44px;
    border-radius: 50%;
    background: rgba(192,122,56,0.15);
    border: 1px solid rgba(192,122,56,0.3);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
    flex-shrink: 0;
  }

  .visit-detail-text h4 {
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 0.3rem;
  }

  .visit-detail-text p {
    font-size: 0.9rem;
    font-weight: 300;
    color: var(--dust);
    line-height: 1.6;
  }

  .visit-map {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(240,217,181,0.1);
    border-radius: 20px;
    overflow: hidden;
    aspect-ratio: 4/3;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .map-placeholder {
    text-align: center;
    color: var(--dust);
  }

  .map-placeholder .map-pin {
    font-size: 3rem;
    display: block;
    margin-bottom: 1rem;
    animation: pin-bounce 2s ease-in-out infinite;
  }

  @keyframes pin-bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
  }

  .map-placeholder p {
    font-size: 0.85rem;
    font-weight: 300;
  }

  .map-grid {
    position: absolute;
    inset: 0;
    opacity: 0.06;
    background-image:
      linear-gradient(var(--caramel) 1px, transparent 1px),
      linear-gradient(90deg, var(--caramel) 1px, transparent 1px);
    background-size: 40px 40px;
  }

  /* ── NEWSLETTER ── */
  #newsletter {
    background: var(--caramel);
    padding: 6rem 5%;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  #newsletter::before {
    content: '☕';
    position: absolute;
    font-size: 18rem;
    opacity: 0.07;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
  }

  .newsletter-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 400;
    color: var(--espresso);
    margin-bottom: 1rem;
    position: relative;
  }

  .newsletter-sub {
    font-size: 0.95rem;
    font-weight: 300;
    color: rgba(28,15,8,0.7);
    margin-bottom: 2.5rem;
    position: relative;
  }

  .newsletter-form {
    display: flex;
    gap: 0.7rem;
    max-width: 480px;
    margin: 0 auto;
    position: relative;
  }

  .newsletter-input {
    flex: 1;
    background: rgba(255,255,255,0.35);
    border: 1px solid rgba(28,15,8,0.2);
    border-radius: 50px;
    padding: 0.85rem 1.5rem;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.9rem;
    color: var(--espresso);
    outline: none;
    transition: background 0.2s, border-color 0.2s;
  }

  .newsletter-input::placeholder { color: rgba(28,15,8,0.5); }
  .newsletter-input:focus { background: rgba(255,255,255,0.55); border-color: var(--espresso); }

  .newsletter-btn {
    background: var(--espresso);
    color: var(--crema);
    border: none;
    padding: 0.85rem 1.8rem;
    border-radius: 50px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.9rem;
    font-weight: 500;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    white-space: nowrap;
  }

  .newsletter-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(28,15,8,0.3);
  }

  /* ── FOOTER ── */
  footer {
    background: var(--espresso);
    padding: 5rem 5% 2rem;
    border-top: 1px solid rgba(240,217,181,0.08);
  }

  .footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 3rem;
    max-width: 1200px;
    margin: 0 auto;
    padding-bottom: 3rem;
    border-bottom: 1px solid rgba(240,217,181,0.08);
  }

  .footer-brand-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2rem;
    font-weight: 600;
    color: var(--crema);
    margin-bottom: 1rem;
  }

  .footer-brand-name span { color: var(--caramel); }

  .footer-brand-desc {
    font-size: 0.85rem;
    font-weight: 300;
    color: var(--dust);
    line-height: 1.8;
    margin-bottom: 1.5rem;
  }

  .social-links {
    display: flex;
    gap: 0.8rem;
  }

  .social-btn {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(240,217,181,0.12);
    color: var(--dust);
    font-size: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.2s;
    text-decoration: none;
  }

  .social-btn:hover {
    background: var(--caramel);
    border-color: var(--caramel);
    color: var(--espresso);
    transform: translateY(-3px);
  }

  .footer-col-title {
    font-size: 0.7rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 1.3rem;
  }

  .footer-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.7rem;
  }

  .footer-links a {
    font-size: 0.85rem;
    font-weight: 300;
    color: var(--dust);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-links a:hover { color: var(--crema); }

  .footer-bottom {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-top: 2rem;
    max-width: 1200px;
    margin: 0 auto;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .footer-copy {
    font-size: 0.78rem;
    font-weight: 300;
    color: rgba(184,168,154,0.5);
  }

  /* ── CART TOAST ── */
  .cart-toast {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    background: var(--espresso);
    border: 1px solid rgba(192,122,56,0.3);
    border-radius: 16px;
    padding: 1rem 1.5rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    z-index: 200;
    transform: translateY(150%);
    transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
    box-shadow: 0 10px 40px rgba(0,0,0,0.4);
    max-width: 300px;
  }

  .cart-toast.show { transform: translateY(0); }

  .cart-toast-icon { font-size: 1.5rem; }

  .cart-toast-text { font-size: 0.85rem; font-weight: 300; color: var(--crema); }
  .cart-toast-text strong { font-weight: 500; color: var(--caramel); }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to   { opacity: 1; }
  }

  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ── MOBILE NAV ── */
  .mobile-nav {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(28,15,8,0.98);
    z-index: 99;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 2rem;
  }

  .mobile-nav.open { display: flex; }

  .mobile-nav a {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.2rem;
    font-weight: 300;
    color: var(--crema);
    text-decoration: none;
    transition: color 0.2s;
  }

  .mobile-nav a:hover { color: var(--caramel); }

  .mobile-close {
    position: absolute;
    top: 1.5rem; right: 1.5rem;
    background: none;
    border: none;
    font-size: 2rem;
    color: var(--crema);
    cursor: pointer;
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    #sobre { grid-template-columns: 1fr; }
    .about-visual { order: -1; max-width: 400px; margin: 0 auto; }
    .about-badge { bottom: -1rem; right: 0; }
    .exp-grid { grid-template-columns: 1fr 1fr; }
    .featured-grid { grid-template-columns: 1fr; }
    #visita { grid-template-columns: 1fr; padding: 5rem 5%; }
    .footer-grid { grid-template-columns: 1fr 1fr; }
    .nav-links { display: none; }
    .hamburger { display: flex; }
    .testimonial-card { flex: 0 0 calc(50% - 0.75rem); }
  }

  @media (max-width: 600px) {
    .exp-grid { grid-template-columns: 1fr; }
    .testimonial-card { flex: 0 0 100%; }
    .footer-grid { grid-template-columns: 1fr; }
    #newsletter { padding: 4rem 5%; }
    .newsletter-form { flex-direction: column; }
    .newsletter-input, .newsletter-btn { border-radius: 12px; }
    .about-stats { gap: 1.2rem; }
    .menu-grid { grid-template-columns: 1fr 1fr; gap: 1rem; }
  }

  @media (max-width: 420px) {
    .menu-grid { grid-template-columns: 1fr; }
  }

  #cardapio-wrapper { background: var(--espresso); }
  #destaques-wrapper { background: linear-gradient(160deg, var(--mocha) 0%, var(--espresso) 100%); }
  #visita-wrapper { background: var(--espresso); }

  /* ═══ REVISÃO: acessibilidade, performance, UX ═══ */
  :root { --ink-soft: #6b4f42; --caramel-ink: #8F5316; }

  section[id], footer[id] { scroll-margin-top: 70px; }
  .sr-only { position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(0 0 0 0); white-space:nowrap; }

  :focus-visible { outline: 2px solid var(--caramel); outline-offset: 3px; border-radius: 6px; }
  button, .side-card { font-family: inherit; }
  a, button { -webkit-tap-highlight-color: transparent; }

  /* contraste em fundos claros */
  #sobre .about-tag, #experiencia .section-tag, #avaliacoes .section-tag { color: var(--caramel-ink); }
  #sobre .about-title em, #experiencia .section-title em, #avaliacoes .section-title em { color: var(--caramel-ink); }
  .stat-label, .author-date { color: var(--ink-soft); }
  .stars { color: var(--caramel-ink); }

  /* performance: fumaça via transform, badge estático */
  .hero-smoke { inset: -800px 0 0 -800px; animation: smokeMove 40s linear infinite; will-change: transform; }
  @keyframes smokeMove { to { transform: translate3d(800px, 800px, 0); } }
  .about-badge, .about-badge .num, .about-badge .label { animation: none; }

  /* botões que antes eram div */
  .hamburger { background: none; border: 0; }
  .side-card { width: 100%; text-align: left; color: inherit; }

  /* nav: ações + carrinho */
  .nav-actions { display: flex; align-items: center; gap: 1rem; }
  .cart-btn {
    position: relative; background: transparent; border: 1px solid rgba(240,217,181,0.35);
    color: var(--crema); width: 42px; height: 42px; border-radius: 50%; cursor: pointer; font-size: 1.1rem;
    display: flex; align-items: center; justify-content: center; transition: border-color .2s, transform .2s;
  }
  .cart-btn:hover { border-color: var(--caramel); transform: translateY(-2px); }
  .cart-count {
    position: absolute; top: -6px; right: -6px; min-width: 20px; height: 20px; padding: 0 5px;
    background: var(--caramel); color: var(--espresso); border-radius: 50px; font-size: .7rem; font-weight: 600;
    display: none; align-items: center; justify-content: center;
  }
  .cart-count.has { display: flex; }

  /* gaveta do carrinho */
  .cart-overlay { position: fixed; inset: 0; background: rgba(0,0,0,.55); z-index: 210; opacity: 0; pointer-events: none; transition: opacity .3s; }
  .cart-overlay.open { opacity: 1; pointer-events: auto; }
  .cart-drawer {
    position: fixed; top: 0; right: 0; bottom: 0; width: min(420px, 100%); background: var(--espresso);
    border-left: 1px solid rgba(192,122,56,.3); z-index: 220; transform: translateX(100%); transition: transform .35s ease;
    display: flex; flex-direction: column; color: var(--crema);
  }
  .cart-drawer.open { transform: none; }
  .cart-head { display:flex; justify-content:space-between; align-items:center; padding:1.4rem 1.5rem; border-bottom:1px solid rgba(240,217,181,.1); }
  .cart-head h2 { font-family:'Cormorant Garamond',serif; font-size:1.7rem; font-weight:400; }
  .cart-close { background:none; border:0; color:var(--crema); font-size:1.8rem; cursor:pointer; }
  .cart-items { flex:1; overflow:auto; padding:1rem 1.5rem; list-style:none; }
  .cart-empty { color:var(--dust); font-weight:300; padding:2rem 0; text-align:center; }
  .cart-row { display:grid; grid-template-columns:1fr auto; gap:.4rem 1rem; padding:.9rem 0; border-bottom:1px solid rgba(240,217,181,.08); }
  .cart-row-name { font-family:'Cormorant Garamond',serif; font-size:1.15rem; }
  .cart-row-price { color:var(--caramel); font-family:'Cormorant Garamond',serif; font-size:1.15rem; font-weight:600; }
  .qty { display:flex; align-items:center; gap:.6rem; }
  .qty button { width:28px; height:28px; border-radius:50%; border:1px solid rgba(240,217,181,.3); background:none; color:var(--crema); cursor:pointer; }
  .qty button:hover { border-color:var(--caramel); color:var(--caramel); }
  .cart-remove { background:none; border:0; color:var(--dust); font-size:.75rem; cursor:pointer; text-decoration:underline; justify-self:end; }
  .cart-foot { padding:1.3rem 1.5rem 1.6rem; border-top:1px solid rgba(240,217,181,.1); display:grid; gap:.8rem; }
  .cart-total { display:flex; justify-content:space-between; font-family:'Cormorant Garamond',serif; font-size:1.5rem; }
  .cart-total strong { color:var(--caramel); }
  .cart-note { width:100%; background:rgba(255,255,255,.05); border:1px solid rgba(240,217,181,.15); border-radius:12px; color:var(--crema); padding:.7rem .9rem; font-family:inherit; font-size:.85rem; resize:vertical; min-height:56px; }
  .cart-clear { background:none; border:0; color:var(--dust); font-size:.8rem; cursor:pointer; text-decoration:underline; }
  .btn-primary:disabled { opacity:.5; cursor:not-allowed; transform:none; box-shadow:none; }

  /* WhatsApp flutuante */
  .wa-float {
    position: fixed; left: 1.5rem; bottom: 1.5rem; z-index: 150; background: #25D366; color: #073b1a;
    padding: .75rem 1.2rem; border-radius: 50px; font-size: .85rem; font-weight: 500; text-decoration: none;
    box-shadow: 0 8px 24px rgba(0,0,0,.3); display: flex; align-items: center; gap: .5rem; transition: transform .2s;
  }
  .wa-float:hover { transform: translateY(-3px); }

  /* aberto agora */
  .open-now { display:inline-flex; align-items:center; gap:.45rem; font-size:.75rem; padding:.25rem .8rem; border-radius:50px; margin-top:.5rem; background:rgba(255,255,255,.06); color:var(--dust); }
  .open-now::before { content:''; width:8px; height:8px; border-radius:50%; background:#c0504a; }
  .open-now.is-open { color:#b9e2b0; }
  .open-now.is-open::before { background:#4caf50; box-shadow:0 0 0 4px rgba(76,175,80,.2); }

  /* faixa de marquee entre hero e sobre */
  .marquee { background: var(--caramel); color: var(--espresso); overflow: hidden; padding: .9rem 0; position: relative; z-index: 1; }
  .marquee-track { display: flex; width: max-content; animation: marquee 38s linear infinite; }
  .marquee span { font-family:'Cormorant Garamond',serif; font-size:1.35rem; font-style:italic; padding: 0 1.6rem; white-space: nowrap; }
  .marquee span::after { content:'✦'; margin-left:3.2rem; font-style:normal; font-size:.9rem; }
  @keyframes marquee { to { transform: translateX(-50%); } }

  /* sobre: números maiores, composição mais editorial */
  .about-stats { padding-top: 1.5rem; border-top: 1px solid rgba(28,15,8,.1); }
  .stat-num { font-size: 3.2rem; }

  /* imagem real nos cards (quando houver) */
  .menu-card-img img { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; }
  .menu-card-meta { font-size:.68rem; color:var(--dust); margin: -.5rem 0 1rem; letter-spacing:.03em; }
  .details-btn { background:none; border:0; color:var(--caramel); font-size:.75rem; cursor:pointer; text-decoration:underline; padding:0; margin-bottom:.9rem; }

  /* destaque principal maior */
  .featured-main { padding: 3.5rem; }
  .featured-title { font-size: clamp(2.4rem, 4vw, 3.4rem); }

  /* avaliações: resumo + carrossel com scroll-snap */
  .rating-summary { display:flex; justify-content:center; align-items:center; gap:1rem; margin: -2rem auto 2.5rem; color: var(--ink-soft); font-size:.9rem; flex-wrap:wrap; }
  .rating-summary strong { font-family:'Cormorant Garamond',serif; font-size:2.6rem; color: var(--espresso); line-height:1; }
  .testimonials-track { overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; padding: 8px 0 14px; margin-top: 3rem; -webkit-overflow-scrolling: touch; }
  .testimonials-track::-webkit-scrollbar { display: none; }
  .testimonial-slide { transform: none !important; transition: none; }
  .testimonial-card { scroll-snap-align: start; }
  .testimonials-nav { align-items: center; }
  .car-arrow { width:40px; height:40px; border-radius:50%; border:1px solid rgba(28,15,8,.2); background:var(--white); cursor:pointer; font-size:1.1rem; color:var(--espresso); transition:all .2s; }
  .car-arrow:hover { background:var(--caramel); border-color:var(--caramel); }
  .nav-dot { width:10px; height:10px; padding:0; }

  /* mapa */
  .visit-map iframe { position:absolute; inset:0; width:100%; height:100%; border:0; filter: sepia(.35) saturate(.9) brightness(.9); }
  .map-cta { position:absolute; left:1rem; bottom:1rem; z-index:2; }
  .map-cta .btn-primary { font-size:.8rem; padding:.6rem 1.3rem; }

  /* newsletter + LGPD */
  .consent { display:flex; gap:.6rem; align-items:flex-start; text-align:left; max-width:480px; margin:1rem auto 0; font-size:.78rem; color:rgba(28,15,8,.8); position:relative; }
  .consent input { margin-top:.2rem; accent-color: var(--espresso); }
  .consent a { color: var(--espresso); }
  .form-msg { min-height:1.2rem; margin-top:.8rem; font-size:.85rem; position:relative; color:var(--espresso); }
  .newsletter-input[aria-invalid="true"] { border-color:#a02020; }

  /* política de privacidade */
  dialog.privacy { margin:auto; max-width:560px; width:calc(100% - 2rem); border:1px solid rgba(192,122,56,.4); background:var(--espresso); color:var(--crema); border-radius:20px; padding:2rem; }
  dialog.privacy::backdrop { background: rgba(0,0,0,.65); }
  dialog.privacy h2 { font-family:'Cormorant Garamond',serif; font-weight:400; margin-bottom:1rem; }
  dialog.privacy p { font-size:.88rem; font-weight:300; line-height:1.7; color:var(--dust); margin-bottom:.8rem; }
  .toast-live { position:absolute; width:1px; height:1px; overflow:hidden; }

  /* mobile: cardápio em linha, toast/WA não colidem */
  @media (max-width: 600px) {
    .menu-grid { grid-template-columns: 1fr; gap: .9rem; }
    .menu-card { display: grid; grid-template-columns: 104px 1fr; }
    .menu-card-img { aspect-ratio: auto; height: 100%; min-height: 130px; }
    .menu-card-img span { font-size: 2.4rem !important; }
    .menu-card-body { padding: .9rem 1rem; }
    .menu-card-desc { margin-bottom: .6rem; }
    .wa-float span.wa-label { display:none; }
    .wa-float { padding: .8rem; }
    .cart-toast { right: 1rem; left: 1rem; max-width: none; bottom: 5rem; }
    .map-cta { left:.6rem; bottom:.6rem; }
  }
  @media (max-width: 420px) { .menu-grid { grid-template-columns: 1fr; } }

  /* movimento reduzido */
  @media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    *, *::before, *::after { animation-duration: .001ms !important; animation-iteration-count: 1 !important; transition-duration: .001ms !important; }
    .reveal { opacity: 1; transform: none; }
    .float-layer { display: none; }
    .marquee-track { animation: none; }
  }

  /* ═══ ÍCONES SVG + FOTOS ═══ */
  .ico { width: 1.15em; height: 1.15em; flex: none; fill: none; stroke: currentColor; stroke-width: 1.75; stroke-linecap: round; stroke-linejoin: round; vertical-align: -0.2em; }
  .ico.ico-brand { fill: currentColor; stroke: none; }
  .hero-eyebrow .ico { margin-right: .35rem; }
  .cart-btn .ico { width: 20px; height: 20px; }
  .cart-toast-icon .ico { width: 26px; height: 26px; }
  .social-btn .ico { width: 18px; height: 18px; }
  .wa-float .ico { width: 20px; height: 20px; }
  .btn-wa { display: inline-flex; align-items: center; gap: .6rem; text-decoration: none; }
  .btn-wa .ico { width: 18px; height: 18px; }
  .visit-icon .ico { width: 20px; height: 20px; color: var(--caramel); }
  .exp-icon { width: 56px; height: 56px; border-radius: 16px; background: rgba(192,122,56,.12); color: var(--caramel-ink); display: flex; align-items: center; justify-content: center; margin-bottom: 1.5rem; transition: background .3s, color .3s; }
  .exp-icon .ico { width: 28px; height: 28px; }
  .exp-card:hover .exp-icon { background: var(--caramel); color: var(--espresso); }

  /* hero com foto */
  .hero-photo { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
  .hero-bg { background:
      linear-gradient(180deg, rgba(13,6,4,.72) 0%, rgba(28,15,8,.62) 45%, rgba(13,6,4,.92) 100%),
      radial-gradient(ellipse at 30% 60%, rgba(59,31,14,.5) 0%, rgba(13,6,4,.4) 70%); }
  .hero-smoke { opacity: .25; }

  /* sobre com foto */
  .about-img-frame img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
  .about-img-frame::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 55%, rgba(28,15,8,.45)); }

  /* cardápio: foto preenchendo o card (sem emoji) */
  .menu-card-img { background-color: var(--mocha); }
  .menu-card-img img { transition: transform .6s ease; }
  @media (hover: hover) { .menu-card:hover .menu-card-img img { transform: scale(1.06); } }

  /* destaques */
  .featured-img { width: 100%; height: 240px; object-fit: cover; border-radius: 16px; display: block; margin-bottom: 1.5rem; position: relative; }
  .side-card-img { width: 64px; height: 64px; border-radius: 12px; object-fit: cover; flex: none; }

  /* visita */
  .visit-photo { width: 100%; height: 170px; object-fit: cover; border-radius: 16px; margin-bottom: 1.8rem; display: block; }

  /* faixa "Do grão à xícara" */
  .band { background: var(--espresso); padding: 6rem 5%; }
  .band-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1rem; max-width: 1200px; margin: 0 auto; }
  .band figure { position: relative; overflow: hidden; border-radius: 18px; aspect-ratio: 3/4; }
  .band figure img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform .7s ease; }
  .band figure:hover img { transform: scale(1.05); }
  .band figure::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 45%, rgba(13,6,4,.9)); pointer-events: none; }
  .band figcaption { position: absolute; left: 1.2rem; right: 1.2rem; bottom: 1.1rem; z-index: 1; color: var(--dust); font-size: .8rem; font-weight: 300; }
  .band figcaption strong { display: block; font-family: 'Cormorant Garamond', serif; font-size: 1.5rem; font-weight: 400; color: var(--crema); }
  @media (max-width: 900px) { .band-grid { grid-template-columns: 1fr 1fr; } }
  @media (max-width: 420px) { .band figure { aspect-ratio: 4/3; } .band-grid { grid-template-columns: 1fr; } }

  /* newsletter sem emoji gigante */
  #newsletter::before { content: none; }
  @media (max-width: 600px) { .menu-card-img img { position: absolute; } }
</style>
</head>
<body>

<!-- Sprite de ícones: marcas = Simple Icons (CC0), interface = Lucide (ISC) -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true" focusable="false">
  <symbol id="si-instagram" viewBox="0 0 24 24"><path d="M7.0301.084c-1.2768.0602-2.1487.264-2.911.5634-.7888.3075-1.4575.72-2.1228 1.3877-.6652.6677-1.075 1.3368-1.3802 2.127-.2954.7638-.4956 1.6365-.552 2.914-.0564 1.2775-.0689 1.6882-.0626 4.947.0062 3.2586.0206 3.6671.0825 4.9473.061 1.2765.264 2.1482.5635 2.9107.308.7889.72 1.4573 1.388 2.1228.6679.6655 1.3365 1.0743 2.1285 1.38.7632.295 1.6361.4961 2.9134.552 1.2773.056 1.6884.069 4.9462.0627 3.2578-.0062 3.668-.0207 4.9478-.0814 1.28-.0607 2.147-.2652 2.9098-.5633.7889-.3086 1.4578-.72 2.1228-1.3881.665-.6682 1.0745-1.3378 1.3795-2.1284.2957-.7632.4966-1.636.552-2.9124.056-1.2809.0692-1.6898.063-4.948-.0063-3.2583-.021-3.6668-.0817-4.9465-.0607-1.2797-.264-2.1487-.5633-2.9117-.3084-.7889-.72-1.4568-1.3876-2.1228C21.2982 1.33 20.628.9208 19.8378.6165 19.074.321 18.2017.1197 16.9244.0645 15.6471.0093 15.236-.005 11.977.0014 8.718.0076 8.31.0215 7.0301.0839m.1402 21.6932c-1.17-.0509-1.8053-.2453-2.2287-.408-.5606-.216-.96-.4771-1.3819-.895-.422-.4178-.6811-.8186-.9-1.378-.1644-.4234-.3624-1.058-.4171-2.228-.0595-1.2645-.072-1.6442-.079-4.848-.007-3.2037.0053-3.583.0607-4.848.05-1.169.2456-1.805.408-2.2282.216-.5613.4762-.96.895-1.3816.4188-.4217.8184-.6814 1.3783-.9003.423-.1651 1.0575-.3614 2.227-.4171 1.2655-.06 1.6447-.072 4.848-.079 3.2033-.007 3.5835.005 4.8495.0608 1.169.0508 1.8053.2445 2.228.408.5608.216.96.4754 1.3816.895.4217.4194.6816.8176.9005 1.3787.1653.4217.3617 1.056.4169 2.2263.0602 1.2655.0739 1.645.0796 4.848.0058 3.203-.0055 3.5834-.061 4.848-.051 1.17-.245 1.8055-.408 2.2294-.216.5604-.4763.96-.8954 1.3814-.419.4215-.8181.6811-1.3783.9-.4224.1649-1.0577.3617-2.2262.4174-1.2656.0595-1.6448.072-4.8493.079-3.2045.007-3.5825-.006-4.848-.0608M16.953 5.5864A1.44 1.44 0 1 0 18.39 4.144a1.44 1.44 0 0 0-1.437 1.4424M5.8385 12.012c.0067 3.4032 2.7706 6.1557 6.173 6.1493 3.4026-.0065 6.157-2.7701 6.1506-6.1733-.0065-3.4032-2.771-6.1565-6.174-6.1498-3.403.0067-6.156 2.771-6.1496 6.1738M8 12.0077a4 4 0 1 1 4.008 3.9921A3.9996 3.9996 0 0 1 8 12.0077"/></symbol>
  <symbol id="si-facebook" viewBox="0 0 24 24"><path d="M9.101 23.691v-7.98H6.627v-3.667h2.474v-1.58c0-4.085 1.848-5.978 5.858-5.978.401 0 .955.042 1.468.103a8.68 8.68 0 0 1 1.141.195v3.325a8.623 8.623 0 0 0-.653-.036 26.805 26.805 0 0 0-.733-.009c-.707 0-1.259.096-1.675.309a1.686 1.686 0 0 0-.679.622c-.258.42-.374.995-.374 1.752v1.297h3.919l-.386 2.103-.287 1.564h-3.246v8.245C19.396 23.238 24 18.179 24 12.044c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.628 3.874 10.35 9.101 11.647Z"/></symbol>
  <symbol id="si-whatsapp" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></symbol>
  <symbol id="si-tiktok" viewBox="0 0 24 24"><path d="M12.525.02c1.31-.02 2.61-.01 3.91-.02.08 1.53.63 3.09 1.75 4.17 1.12 1.11 2.7 1.62 4.24 1.79v4.03c-1.44-.05-2.89-.35-4.2-.97-.57-.26-1.1-.59-1.62-.93-.01 2.92.01 5.84-.02 8.75-.08 1.4-.54 2.79-1.35 3.94-1.31 1.92-3.58 3.17-5.91 3.21-1.43.08-2.86-.31-4.08-1.03-2.02-1.19-3.44-3.37-3.65-5.71-.02-.5-.03-1-.01-1.49.18-1.9 1.12-3.72 2.58-4.96 1.66-1.44 3.98-2.13 6.15-1.72.02 1.48-.04 2.96-.04 4.44-.99-.32-2.15-.23-3.02.37-.63.41-1.11 1.04-1.36 1.75-.21.51-.15 1.07-.14 1.61.24 1.64 1.82 3.02 3.5 2.87 1.12-.01 2.19-.66 2.77-1.61.19-.33.4-.67.41-1.06.1-1.79.06-3.57.07-5.36.01-4.03-.01-8.05.02-12.07z"/></symbol>
  <symbol id="lu-map-pin" viewBox="0 0 24 24"><path d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0"/><circle cx="12" cy="10" r="3"/></symbol>
  <symbol id="lu-clock" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></symbol>
  <symbol id="lu-phone" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></symbol>
  <symbol id="lu-car" viewBox="0 0 24 24"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9C18.7 10.6 16 10 16 10s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.4 2.9A3.7 3.7 0 0 0 2 12v4c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><path d="M9 17h6"/><circle cx="17" cy="17" r="2"/></symbol>
  <symbol id="lu-sprout" viewBox="0 0 24 24"><path d="M7 20h10"/><path d="M10 20c5.5-2.5.8-6.4 3-10"/><path d="M9.5 9.4c1.1.8 1.8 2.2 2.3 3.7-2 .4-3.5.4-4.8-.3-1.2-.6-2.3-1.9-3-4.2 2.8-.5 4.4 0 5.5.8z"/><path d="M14.1 6a7 7 0 0 0-1.1 4c1.9-.1 3.3-.6 4.3-1.4 1-1 1.6-2.3 1.7-4.6-2.7.1-4 1-4.9 2z"/></symbol>
  <symbol id="lu-flame" viewBox="0 0 24 24"><path d="M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.072-2.143-.224-4.054 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.153.433-2.294 1-3a2.5 2.5 0 0 0 2.5 2.5z"/></symbol>
  <symbol id="lu-palette" viewBox="0 0 24 24"><circle cx="13.5" cy="6.5" r=".5" fill="currentColor"/><circle cx="17.5" cy="10.5" r=".5" fill="currentColor"/><circle cx="8.5" cy="7.5" r=".5" fill="currentColor"/><circle cx="6.5" cy="12.5" r=".5" fill="currentColor"/><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.926 0 1.648-.746 1.648-1.688 0-.437-.18-.835-.437-1.125-.29-.289-.438-.652-.438-1.125a1.64 1.64 0 0 1 1.668-1.668h1.996c3.051 0 5.555-2.503 5.555-5.554C21.965 6.012 17.461 2 12 2z"/></symbol>
  <symbol id="lu-armchair" viewBox="0 0 24 24"><path d="M19 9V6a2 2 0 0 0-2-2H7a2 2 0 0 0-2 2v3"/><path d="M3 16a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-5a2 2 0 0 0-4 0v1.5a.5.5 0 0 1-.5.5h-9a.5.5 0 0 1-.5-.5V11a2 2 0 0 0-4 0z"/><path d="M5 18v2"/><path d="M19 18v2"/></symbol>
  <symbol id="lu-shopping-bag" viewBox="0 0 24 24"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4Z"/><path d="M3 6h18"/><path d="M16 10a4 4 0 0 1-8 0"/></symbol>
  <symbol id="lu-graduation-cap" viewBox="0 0 24 24"><path d="M21.42 10.922a1 1 0 0 0-.019-1.838L12.83 5.18a2 2 0 0 0-1.66 0L2.6 9.08a1 1 0 0 0 0 1.832l8.57 3.908a2 2 0 0 0 1.66 0z"/><path d="M22 10v6"/><path d="M6 12.5V16a6 3 0 0 0 12 0v-3.5"/></symbol>
  <symbol id="lu-coffee" viewBox="0 0 24 24"><path d="M10 2v2"/><path d="M14 2v2"/><path d="M16 8a1 1 0 0 1 1 1v8a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4V9a1 1 0 0 1 1-1h14a4 4 0 1 1 0 8h-1"/><path d="M6 2v2"/></symbol>
  <symbol id="lu-circle-check" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="m9 12 2 2 4-4"/></symbol>
  <symbol id="lu-bean" viewBox="0 0 24 24"><path d="M12 2.5c4.7 0 8 4 8 9.5s-3.3 9.5-8 9.5S4 17.5 4 12 7.3 2.5 12 2.5z"/><path d="M12 2.8c-2.4 3-2.4 5.8 0 8.6s2.4 5.8 0 9.3"/></symbol>
</svg>

<div class="float-layer" id="floatLayer" aria-hidden="true"></div>

<nav id="navbar" aria-label="Navegação principal">
  <a href="#hero" class="nav-logo">Aurora<span>.</span></a>
  <ul class="nav-links">
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#cardapio">Cardápio</a></li>
    <li><a href="#destaques">Destaques</a></li>
    <li><a href="#avaliacoes">Avaliações</a></li>
    <li><a href="#visita">Visita</a></li>
    <li><a href="https://wa.me/5562999887766?text=Ol%C3%A1!%20Gostaria%20de%20reservar%20uma%20mesa%20no%20Aurora%20Caf%C3%A9." target="_blank" rel="noopener" class="nav-cta">Reservar</a></li>
  </ul>
  <div class="nav-actions">
    <button type="button" class="cart-btn" id="cartBtn" aria-label="Abrir pedido" aria-haspopup="dialog"><svg class="ico" aria-hidden="true"><use href="#lu-shopping-bag"/></svg><span class="cart-count" id="cartCount" aria-hidden="true">0</span></button>
    <button type="button" class="hamburger" id="hamburger" aria-label="Abrir menu" aria-expanded="false" aria-controls="mobileNav">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<div class="mobile-nav" id="mobileNav" role="dialog" aria-modal="true" aria-label="Menu">
  <button type="button" class="mobile-close" id="mobileClose" aria-label="Fechar menu">×</button>
  <a href="#sobre">Sobre</a>
  <a href="#cardapio">Cardápio</a>
  <a href="#destaques">Destaques</a>
  <a href="#avaliacoes">Avaliações</a>
  <a href="#visita">Visita</a>
  <a href="https://wa.me/5562999887766?text=Ol%C3%A1!%20Gostaria%20de%20reservar%20uma%20mesa%20no%20Aurora%20Caf%C3%A9." target="_blank" rel="noopener" style="color:var(--caramel)">Reservar</a>
</div>

<main id="conteudo">
<section id="hero">
  <img class="hero-photo" src="https://images.unsplash.com/photo-1770739538932-433941c1267e?auto=format&fit=crop&w=1920&q=70" alt="" fetchpriority="high">
  <div class="hero-bg"></div>
  <div class="hero-smoke"></div>

  <svg style="position:absolute;bottom:0;left:0;right:0;width:100%;opacity:0.08;pointer-events:none" viewBox="0 0 1440 200" xmlns="http://www.w3.org/2000/svg">
    <path d="M0,100 C360,40 720,160 1080,80 C1260,40 1350,120 1440,100 L1440,200 L0,200 Z" fill="#C07A38" opacity="0.5">
      <animateTransform attributeName="transform" type="translate" values="0 0;20 -10;0 0" dur="8s" repeatCount="indefinite"/>
    </path>
    <path d="M0,140 C240,100 600,180 900,120 C1100,80 1300,150 1440,130 L1440,200 L0,200 Z" fill="#C07A38" opacity="0.3">
      <animateTransform attributeName="transform" type="translate" values="0 0;-15 5;0 0" dur="6s" repeatCount="indefinite"/>
    </path>
  </svg>


  <div class="hero-content">
    <p class="hero-eyebrow"><svg class="ico" aria-hidden="true"><use href="#lu-coffee"/></svg> Aurora Café — Desde 2015</p>
    <h1 class="hero-title">Onde cada<br><em>xícara</em><br>desperta</h1>
    <p class="hero-sub">Grãos selecionados, torrados com cuidado e preparados com paixão. Uma experiência sensorial que começa pelo aroma.</p>
    <div class="hero-actions">
      <button class="btn-primary" onclick="document.getElementById('cardapio').scrollIntoView({behavior:'smooth'})">Ver Cardápio</button>
      <button class="btn-outline" onclick="document.getElementById('sobre').scrollIntoView({behavior:'smooth'})">Nossa História</button>
    </div>
  </div>

  <div class="hero-scroll" onclick="document.getElementById('sobre').scrollIntoView({behavior:'smooth'})">
    <span>Explore</span>
    <div class="scroll-line"></div>
  </div>
</section>

<div class="marquee" aria-hidden="true">
  <div class="marquee-track">
    <span>Sul de Minas</span><span>Chapada Diamantina</span><span>Torra semanal</span><span>Latte art</span><span>Cold brew 24h</span><span>V60 · Chemex · Aeropress</span>
    <span>Sul de Minas</span><span>Chapada Diamantina</span><span>Torra semanal</span><span>Latte art</span><span>Cold brew 24h</span><span>V60 · Chemex · Aeropress</span>
  </div>
</div>

<section id="sobre">
  <div class="about-visual reveal">
    <div class="about-img-frame">
      <img src="https://images.unsplash.com/photo-1545936055-22b27770efca?auto=format&fit=crop&w=800&h=1000&q=70" alt="Máquina de espresso profissional extraindo café" loading="lazy" width="800" height="1000">
    </div>
    <div class="about-badge">
      <span class="num">9+</span>
      <span class="label">Anos de<br>Sabor</span>
    </div>
  </div>

  <div class="reveal" style="transition-delay:0.15s">
    <p class="about-tag">Nossa história</p>
    <h2 class="about-title">Nascemos do<br><em>amor por café</em><br>de verdade</h2>
    <p class="about-text">Em 2015, Ana e Bruno decidiram transformar uma paixão compartilhada em algo real. Viajaram por Minas Gerais, Bahia e Espírito Santo em busca dos melhores produtores de grãos especiais — e trouxeram essas histórias para cada xícara servida no Aurora.</p>
    <p class="about-text">Hoje somos mais de 20 pessoas apaixonadas por café, comprometidas com um único propósito: fazer você parar, respirar fundo e desfrutar cada gole.</p>
    <button class="btn-primary" onclick="document.getElementById('cardapio').scrollIntoView({behavior:'smooth'})">Explorar o Cardápio</button>
    <div class="about-stats">
      <div class="stat-item">
        <span class="stat-num" data-count="48">0</span>
        <span class="stat-label">Grãos em estoque</span>
      </div>
      <div class="stat-item">
        <span class="stat-num" data-count="200">0</span>
        <span class="stat-label">Xícaras por dia</span>
      </div>
      <div class="stat-item">
        <span class="stat-num" data-count="4.9">0</span>
        <span class="stat-label">Avaliação média</span>
      </div>
    </div>
  </div>
</section>

<div id="cardapio-wrapper">
<section id="cardapio">
  <div class="section-header reveal">
    <p class="section-tag">O que preparamos para você</p>
    <h2 class="section-title">Nosso <em>Cardápio</em></h2>
  </div>

  <div class="menu-tabs reveal">
    <button type="button" class="tab-btn active" data-filter="todos" aria-pressed="true">Todos</button>
    <button type="button" class="tab-btn" data-filter="cafes" aria-pressed="false">Cafés</button>
    <button type="button" class="tab-btn" data-filter="especiais" aria-pressed="false">Especiais</button>
    <button type="button" class="tab-btn" data-filter="gelados" aria-pressed="false">Gelados</button>
    <button type="button" class="tab-btn" data-filter="cha" aria-pressed="false">Chás</button>
    <button type="button" class="tab-btn" data-filter="doces" aria-pressed="false">Doces</button>
    <button type="button" class="tab-btn" data-filter="salgados" aria-pressed="false">Salgados</button>
  </div>

  <div class="menu-grid" id="menuGrid" aria-live="polite"></div>
  <div class="ver-mais-wrap" id="verMaisWrap" style="display:none">
    <button type="button" class="btn-outline" id="verMaisBtn" style="border-color:rgba(240,217,181,0.3);color:var(--crema);margin-top:0.5rem">Ver todos os itens ↓</button>
  </div>
</section>
</div>

<section id="experiencia">
  <div class="section-header reveal">
    <p class="section-tag">Por que Aurora?</p>
    <h2 class="section-title" style="color:var(--espresso)">Uma <em>experiência</em><br>completa</h2>
  </div>

  <div class="exp-grid">
    <div class="exp-card reveal">
      <span class="exp-icon"><svg class="ico" aria-hidden="true"><use href="#lu-sprout"/></svg></span>
      <h3 class="exp-title">Grãos de Origem</h3>
      <p class="exp-text">Trabalhamos diretamente com pequenos produtores do Sul de Minas e da Chapada Diamantina. Cada grão tem nome, endereço e altitude.</p>
    </div>
    <div class="exp-card reveal" style="transition-delay:0.1s">
      <span class="exp-icon"><svg class="ico" aria-hidden="true"><use href="#lu-flame"/></svg></span>
      <h3 class="exp-title">Torra Artesanal</h3>
      <p class="exp-text">Nossa torra semanal preserva os aromas únicos de cada lote. Do perfil light ao dark, garantimos o ponto ideal para cada método.</p>
    </div>
    <div class="exp-card reveal" style="transition-delay:0.2s">
      <span class="exp-icon"><svg class="ico" aria-hidden="true"><use href="#lu-palette"/></svg></span>
      <h3 class="exp-title">Latte Art</h3>
      <p class="exp-text">Nossos baristas são campeões regionais de latte art. Cada drink é uma tela em branco que começa com leite e termina com afeto.</p>
    </div>
    <div class="exp-card reveal" style="transition-delay:0.3s">
      <span class="exp-icon"><svg class="ico" aria-hidden="true"><use href="#lu-armchair"/></svg></span>
      <h3 class="exp-title">Espaço Aconchegante</h3>
      <p class="exp-text">Wi-fi rápido, tomadas em todas as mesas, luz natural e trilha sonora cuidadosamente curada. Seu refúgio para trabalho ou lazer.</p>
    </div>
    <div class="exp-card reveal" style="transition-delay:0.4s">
      <span class="exp-icon"><svg class="ico" aria-hidden="true"><use href="#lu-shopping-bag"/></svg></span>
      <h3 class="exp-title">Grãos para Viagem</h3>
      <p class="exp-text">Leve o Aurora para casa. Vendemos grãos inteiros, em pó ou em cápsulas compatíveis. Embalagem compostável incluída.</p>
    </div>
    <div class="exp-card reveal" style="transition-delay:0.5s">
      <span class="exp-icon"><svg class="ico" aria-hidden="true"><use href="#lu-graduation-cap"/></svg></span>
      <h3 class="exp-title">Workshops</h3>
      <p class="exp-text">Toda segunda-feira às 10h, nosso head barista ensina métodos alternativos — V60, Chemex, Aeropress — com direito a degustação.</p>
    </div>
  </div>
</section>

<div id="destaques-wrapper">
<section id="destaques">
  <div class="section-header reveal">
    <p class="section-tag">Imperdíveis</p>
    <h2 class="section-title">Feitos com <em>carinho extra</em></h2>
  </div>

  <div class="featured-grid reveal">
    <div class="featured-main">
      <img class="featured-img" src="https://images.unsplash.com/photo-1579992357154-faf4bde95b3d?auto=format&fit=crop&w=900&h=520&q=70" alt="Xícara de café espresso Aurora Blend Signature sobre pires" loading="lazy" width="900" height="520">
      <p class="featured-tag">★ Favorito da Casa</p>
      <h3 class="featured-title">Aurora Blend<br>Signature</h3>
      <p class="featured-desc">Nosso espresso exclusivo com notas de chocolate amargo, frutas vermelhas e um final de caramelo que fica na memória. Preparado com blend secreto de três origens.</p>
      <div class="featured-price">R$ 12<small>,90</small></div>
      <button type="button" class="btn-primary" data-add="Aurora Blend Signature" data-price="12.9">Adicionar ao Pedido</button>
    </div>
    <div class="featured-side">
      <button type="button" class="side-card" data-add="Flat White Especial" data-price="14" aria-label="Adicionar Flat White Especial ao pedido">
        <img class="side-card-img" src="https://images.unsplash.com/photo-1506372023823-741c83b836fe?auto=format&fit=crop&w=160&h=160&q=70" alt="" loading="lazy" width="80" height="80">
        <div class="side-card-info">
          <div class="side-card-name">Flat White Especial</div>
          <div class="side-card-desc">Duplo espresso com leite texturizado sedoso</div>
        </div>
        <div class="side-card-price">R$ 14</div>
      </button>
      <button type="button" class="side-card" data-add="Cold Brew 24h" data-price="16" aria-label="Adicionar Cold Brew 24h ao pedido">
        <img class="side-card-img" src="https://images.unsplash.com/photo-1759259639356-6eee63241869?auto=format&fit=crop&w=160&h=160&q=70" alt="" loading="lazy" width="80" height="80">
        <div class="side-card-info">
          <div class="side-card-name">Cold Brew 24h</div>
          <div class="side-card-desc">Extração lenta a frio, suave e encorpado</div>
        </div>
        <div class="side-card-price">R$ 16</div>
      </button>
      <button type="button" class="side-card" data-add="Bolo de Café" data-price="18" aria-label="Adicionar Bolo de Café ao pedido">
        <img class="side-card-img" src="https://images.unsplash.com/photo-1615200961449-0d6d5a818f8e?auto=format&fit=crop&w=160&h=160&q=70" alt="" loading="lazy" width="80" height="80">
        <div class="side-card-info">
          <div class="side-card-name">Bolo de Café</div>
          <div class="side-card-desc">Com ganache de espresso e nozes caramelizadas</div>
        </div>
        <div class="side-card-price">R$ 18</div>
      </button>
      <button type="button" class="side-card" data-add="Croissant de Manteiga" data-price="12" aria-label="Adicionar Croissant de Manteiga ao pedido">
        <img class="side-card-img" src="https://images.unsplash.com/photo-1681218079567-35aef7c8e7e4?auto=format&fit=crop&w=160&h=160&q=70" alt="" loading="lazy" width="80" height="80">
        <div class="side-card-info">
          <div class="side-card-name">Croissant de Manteiga</div>
          <div class="side-card-desc">Folhado artesanal, assado na hora</div>
        </div>
        <div class="side-card-price">R$ 12</div>
      </button>
    </div>
  </div>
</section>
</div>

<section id="avaliacoes">
  <div class="section-header reveal">
    <p class="section-tag">O que dizem nossos clientes</p>
    <h2 class="section-title" style="color:var(--espresso)">Histórias que <em>aquecem</em></h2>
  </div>

  <div class="rating-summary reveal"><strong>4,9</strong><span aria-label="4,9 de 5 estrelas" style="color:var(--caramel-ink);letter-spacing:.1em">★★★★★</span><span>média das avaliações dos clientes</span></div>

  <div class="testimonials-track" id="testimonialsTrack" tabindex="0" role="region" aria-label="Avaliações de clientes">
    <div class="testimonial-slide" id="testimonialSlide"></div>
  </div>

  <div class="testimonials-nav" id="testimonialsNav">
    <button type="button" class="car-arrow" id="carPrev" aria-label="Avaliação anterior">←</button>
    <div id="carDots" style="display:flex;gap:.8rem;align-items:center"></div>
    <button type="button" class="car-arrow" id="carNext" aria-label="Próxima avaliação">→</button>
  </div>
</section>

<div id="visita-wrapper">
<section id="visita">
  <div class="reveal">
    <p class="about-tag">Onde estamos</p>
    <h2 class="visit-title">Venha nos <em>visitar</em></h2>
    <img class="visit-photo" src="https://images.unsplash.com/photo-1778142375628-73010ebde16a?auto=format&fit=crop&w=900&h=420&q=70" alt="Salão iluminado do Aurora Café com mesas e balcão" loading="lazy" width="900" height="420">

    <div class="visit-detail">
      <div class="visit-icon"><svg class="ico" aria-hidden="true"><use href="#lu-map-pin"/></svg></div>
      <div class="visit-detail-text">
        <h4>Endereço</h4>
        <p>Rua das Flores, 142 — Setor Bueno<br>Goiânia, GO — CEP 74.215-100</p>
      </div>
    </div>

    <div class="visit-detail">
      <div class="visit-icon"><svg class="ico" aria-hidden="true"><use href="#lu-clock"/></svg></div>
      <div class="visit-detail-text">
        <h4>Horários</h4>
        <p>Segunda a Sexta: 7h às 20h<br>Sábados e Domingos: 8h às 18h</p>
        <span class="open-now" id="openNow" role="status"></span>
      </div>
    </div>

    <div class="visit-detail">
      <div class="visit-icon"><svg class="ico" aria-hidden="true"><use href="#lu-phone"/></svg></div>
      <div class="visit-detail-text">
        <h4>Contato</h4>
        <p><a href="tel:+556233224455" style="color:inherit">(62) 3322-4455</a> | WhatsApp: <a href="https://wa.me/5562999887766" target="_blank" rel="noopener" style="color:inherit">(62) 99988-7766</a></p>
      </div>
    </div>

    <div class="visit-detail">
      <div class="visit-icon"><svg class="ico" aria-hidden="true"><use href="#lu-car"/></svg></div>
      <div class="visit-detail-text">
        <h4>Estacionamento</h4>
        <p>Convênio com estacionamento ao lado.<br>Bike rack disponível na entrada.</p>
      </div>
    </div>

    <div style="margin-top:2rem">
      <a class="btn-primary btn-wa" href="https://wa.me/5562999887766?text=Ol%C3%A1!%20Gostaria%20de%20reservar%20uma%20mesa%20no%20Aurora%20Caf%C3%A9." target="_blank" rel="noopener"><svg class="ico ico-brand" aria-hidden="true"><use href="#si-whatsapp"/></svg> Reservar mesa no WhatsApp</a>
    </div>
  </div>

  <div class="visit-map reveal" style="transition-delay:0.2s">
    <iframe title="Mapa do Aurora Café" loading="lazy" referrerpolicy="no-referrer-when-downgrade"
      src="https://www.google.com/maps?q=Rua+das+Flores,+142,+Setor+Bueno,+Goi%C3%A2nia,+GO&output=embed"></iframe>
    <div class="map-cta">
      <a class="btn-primary" style="display:inline-block;text-decoration:none" href="https://www.google.com/maps/dir/?api=1&destination=Rua+das+Flores,+142,+Setor+Bueno,+Goi%C3%A2nia,+GO" target="_blank" rel="noopener">Como chegar →</a>
    </div>
  </div>
</section>
</div>

<section class="band" aria-labelledby="bandTitle">
  <div class="section-header reveal" style="margin-bottom:2.5rem">
    <p class="section-tag">Do grão à xícara</p>
    <h2 class="section-title" id="bandTitle">Cada etapa, <em>com cuidado</em></h2>
  </div>
  <div class="band-grid">
    <figure class="reveal"><img src="https://images.unsplash.com/photo-1746623691157-c4c7a3bad0c4?auto=format&fit=crop&w=700&h=800&q=70" alt="Colheita manual de cerejas de café" loading="lazy" width="700" height="800"><figcaption><strong>Colheita</strong>Frutos maduros, colhidos à mão.</figcaption></figure>
    <figure class="reveal" style="transition-delay:.1s"><img src="https://images.unsplash.com/photo-1607681034540-2c46cc71896d?auto=format&fit=crop&w=700&h=800&q=70" alt="Grãos de café sendo mexidos durante a torra" loading="lazy" width="700" height="800"><figcaption><strong>Torra</strong>Pequenos lotes, toda semana.</figcaption></figure>
    <figure class="reveal" style="transition-delay:.2s"><img src="https://images.unsplash.com/photo-1759259639356-7c6e74eed1ec?auto=format&fit=crop&w=700&h=800&q=70" alt="Água sendo coada sobre o pó de café em um V60" loading="lazy" width="700" height="800"><figcaption><strong>Extração</strong>V60, Chemex ou espresso.</figcaption></figure>
    <figure class="reveal" style="transition-delay:.3s"><img src="https://images.unsplash.com/photo-1541167760496-1628856ab772?auto=format&fit=crop&w=700&h=800&q=70" alt="Barista finalizando um latte art" loading="lazy" width="700" height="800"><figcaption><strong>Xícara</strong>Latte art feito na hora.</figcaption></figure>
  </div>
</section>

<section id="newsletter">
  <h2 class="newsletter-title reveal">Fique por dentro das<br>novidades Aurora</h2>
  <p class="newsletter-sub reveal">Ofertas especiais, lançamentos de grãos e convites para workshops exclusivos.</p>
  <form class="reveal" id="newsletterForm" novalidate>
    <div class="newsletter-form">
      <label for="emailInput" class="sr-only">Seu e-mail</label>
      <input class="newsletter-input" type="email" placeholder="seu@email.com" id="emailInput" autocomplete="email" required>
      <button class="newsletter-btn" type="submit">Assinar →</button>
    </div>
    <label class="consent"><input type="checkbox" id="consent" required> <span>Concordo em receber e-mails do Aurora Café e com a <a href="#privacidade" data-open-privacy>política de privacidade</a>. Posso cancelar quando quiser.</span></label>
    <p class="form-msg" id="formMsg" role="status" aria-live="polite"></p>
  </form>
</section>
</main>

<footer>
  <div class="footer-grid">
    <div>
      <div class="footer-brand-name">Aurora<span>.</span></div>
      <p class="footer-brand-desc">Café especial servido com cuidado, desde 2015. Cada xícara carrega a história dos grãos e das mãos que os cultivaram.</p>
      <div class="social-links">
        <!-- TODO: trocar pelos perfis reais -->
        <a class="social-btn" href="https://www.instagram.com/" target="_blank" rel="noopener" aria-label="Instagram" title="Instagram"><svg class="ico ico-brand" aria-hidden="true"><use href="#si-instagram"/></svg></a>
        <a class="social-btn" href="https://www.facebook.com/" target="_blank" rel="noopener" aria-label="Facebook" title="Facebook"><svg class="ico ico-brand" aria-hidden="true"><use href="#si-facebook"/></svg></a>
        <a class="social-btn" href="https://wa.me/5562999887766" target="_blank" rel="noopener" aria-label="WhatsApp" title="WhatsApp"><svg class="ico ico-brand" aria-hidden="true"><use href="#si-whatsapp"/></svg></a>
        <a class="social-btn" href="https://www.tiktok.com/" target="_blank" rel="noopener" aria-label="TikTok" title="TikTok"><svg class="ico ico-brand" aria-hidden="true"><use href="#si-tiktok"/></svg></a>
      </div>
    </div>
    <div>
      <p class="footer-col-title">Cardápio</p>
      <ul class="footer-links">
        <li><a href="#cardapio" data-cat="cafes">Cafés</a></li>
        <li><a href="#cardapio" data-cat="especiais">Especiais</a></li>
        <li><a href="#cardapio" data-cat="gelados">Gelados</a></li>
        <li><a href="#cardapio" data-cat="doces">Doces</a></li>
        <li><a href="#cardapio" data-cat="salgados">Salgados</a></li>
      </ul>
    </div>
    <div>
      <p class="footer-col-title">Aurora</p>
      <ul class="footer-links">
        <li><a href="#sobre">Nossa história</a></li>
        <li><a href="#experiencia">Experiência</a></li>
        <li><a href="#destaques">Destaques</a></li>
        <li><a href="#avaliacoes">Avaliações</a></li>
      </ul>
    </div>
    <div>
      <p class="footer-col-title">Contato</p>
      <ul class="footer-links">
        <li><a href="https://wa.me/5562999887766?text=Ol%C3%A1!%20Gostaria%20de%20reservar%20uma%20mesa." target="_blank" rel="noopener">Reservas</a></li>
        <li><a href="https://wa.me/5562999887766?text=Ol%C3%A1!%20Quero%20saber%20sobre%20eventos." target="_blank" rel="noopener">Eventos</a></li>
        <li><a href="#visita">Como chegar</a></li>
        <li><a href="tel:+556233224455">Ligar agora</a></li>
        <li><a href="#privacidade" data-open-privacy>Privacidade</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span class="footer-copy">© 2025 Aurora Café. Todos os direitos reservados.</span>
    <span class="footer-copy">Feito com <svg class="ico" style="width:1em;height:1em;color:var(--caramel)" aria-label="café"><use href="#lu-coffee"/></svg> em Goiânia, GO.</span>
  </div>
</footer>

<div class="cart-toast" id="cartToast" role="status" aria-live="polite">
  <span class="cart-toast-icon" aria-hidden="true"><svg class="ico" style="color:var(--caramel)"><use href="#lu-circle-check"/></svg></span>
  <div class="cart-toast-text"><strong id="cartToastName"></strong> adicionado ao pedido!</div>
</div>

<a class="wa-float" href="https://wa.me/5562999887766" target="_blank" rel="noopener" aria-label="Falar no WhatsApp"><svg class="ico ico-brand" aria-hidden="true"><use href="#si-whatsapp"/></svg><span class="wa-label">Chamar no WhatsApp</span></a>

<div class="cart-overlay" id="cartOverlay"></div>
<aside class="cart-drawer" id="cartDrawer" role="dialog" aria-modal="true" aria-labelledby="cartTitle" aria-hidden="true">
  <div class="cart-head">
    <h2 id="cartTitle">Seu pedido</h2>
    <button type="button" class="cart-close" id="cartClose" aria-label="Fechar pedido">×</button>
  </div>
  <ul class="cart-items" id="cartItems"></ul>
  <div class="cart-foot">
    <label for="cartNote" class="sr-only">Observações do pedido</label>
    <textarea class="cart-note" id="cartNote" placeholder="Seu nome, mesa ou observações (ex.: sem açúcar)"></textarea>
    <div class="cart-total"><span>Total</span><strong id="cartTotal">R$ 0,00</strong></div>
    <button type="button" class="btn-primary" id="cartSend" disabled>Enviar pedido pelo WhatsApp</button>
    <button type="button" class="cart-clear" id="cartClear">Limpar pedido</button>
  </div>
</aside>

<dialog class="privacy" id="privacidade" aria-labelledby="privTitle">
  <h2 id="privTitle">Política de privacidade</h2>
  <!-- TODO: revisar com responsável jurídico; texto-base apenas -->
  <p>Usamos seu e-mail apenas para enviar novidades, ofertas e convites do Aurora Café, mediante seu consentimento.</p>
  <p>Seus dados não são vendidos nem compartilhados com terceiros para publicidade. Você pode pedir a exclusão ou cancelar o recebimento a qualquer momento pelo WhatsApp (62) 99988-7766.</p>
  <p>Pedidos enviados por WhatsApp seguem as regras de privacidade do próprio aplicativo.</p>
  <form method="dialog"><button class="btn-primary">Entendi</button></form>
</dialog>

<script>
(() => {
'use strict';
const $ = (s, r = document) => r.querySelector(s);
const $$ = (s, r = document) => [...r.querySelectorAll(s)];
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const money = n => n.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
const WA = '5562999887766';
const REDUCED = matchMedia('(prefers-reduced-motion: reduce)').matches;
const store = {
  get(k, d) { try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : d; } catch { return d; } },
  set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} }
};

const PH = id => `https://images.unsplash.com/photo-${id}?auto=format&fit=crop&w=640&h=420&q=70`;
const menuItems = [
  // cafés
  { cat: 'cafes', name: 'Espresso Simples', desc: 'Dose única em xícara pré-aquecida, com crema encorpada. A base de tudo.', price: 7, tag: null, bg: '#3B1F0E', note: 'Vegano · 30 ml', img: PH('1572286258217-40142c1c6a70') },
  { cat: 'cafes', name: 'Espresso Duplo', desc: 'Dupla dose, intenso e aveludado, para quem precisa de mais energia.', price: 10, tag: null, bg: '#4A2810', note: 'Vegano · 60 ml', img: PH('1769970630324-64c66587e525') },
  { cat: 'cafes', name: 'Cappuccino Clássico', desc: 'Espresso, leite cremoso e espuma fina com desenho. Equilíbrio perfeito.', price: 13, tag: 'Popular', bg: '#6B3C1E', note: 'Contém leite · 180 ml', img: PH('1761783768352-e7f42bfa9988') },
  { cat: 'cafes', name: 'Latte', desc: 'Espresso suave com bastante leite texturizado e latte art feito na hora.', price: 14, tag: null, bg: '#7A4522', note: 'Contém leite · 300 ml', img: PH('1760163178873-7644a924519e') },
  { cat: 'cafes', name: 'Latte Macchiato', desc: 'Leite vaporizado com espresso por cima, em camadas, servido em copo alto.', price: 15, tag: null, bg: '#3B1F0E', note: 'Contém leite · 250 ml', img: PH('1778008464542-725096a8ca56') },
  { cat: 'cafes', name: 'Americano', desc: 'Espresso alongado com água quente, servido em copo de parede dupla.', price: 8, tag: null, bg: '#2E1608', note: 'Vegano · 200 ml', img: PH('1612183515105-8c737ba7585d') },

  // especiais
  { cat: 'especiais', name: 'Aurora Signature', desc: 'Nosso blend exclusivo de três origens, com notas de chocolate e frutas vermelhas.', price: 16, tag: '★ Chef', bg: '#8B4513', note: 'Blend da casa · 90 ml', img: PH('1579992357154-faf4bde95b3d') },
  { cat: 'especiais', name: 'Rose Latte', desc: 'Latte rosado com leite vegetal e xarope de rosas, finalizado com arte em coração.', price: 18, tag: 'Novo', bg: '#7A2E3E', note: 'Contém leite · 300 ml', img: PH('1770947257992-04c3cde0328c') },
  { cat: 'especiais', name: 'Cappuccino de Canela', desc: 'Cappuccino cremoso perfumado com canela do Ceilão, para o fim de tarde.', price: 17, tag: null, bg: '#8B5E1A', note: 'Contém leite · 200 ml', img: PH('1724198217375-f298dc745f55') },
  { cat: 'especiais', name: 'Cortado', desc: 'Espresso cortado com um toque de leite vaporizado, servido em copo pequeno.', price: 12, tag: null, bg: '#3A2E6E', note: 'Contém leite · 90 ml', img: PH('1610889556528-9a770e32642f') },

  // gelados
  { cat: 'gelados', name: 'Cold Brew 24h', desc: 'Extração lenta a frio por 24 horas, servido no pote com gelo. Suave e naturalmente doce.', price: 16, tag: 'Popular', bg: '#1C3A4A', note: 'Vegano · 300 ml', img: PH('1759259639356-6eee63241869') },
  { cat: 'gelados', name: 'Iced Latte', desc: 'Espresso gelado com leite e gelo em camadas. Refrescante e encorpado.', price: 15, tag: null, bg: '#2A3A4A', note: 'Contém leite · 400 ml', img: PH('1764298490445-6add12301888') },
  { cat: 'gelados', name: 'Matcha Latte Gelado', desc: 'Matcha japonês premium batido com leite e muito gelo.', price: 18, tag: null, bg: '#2A4A2E', note: 'Contém leite · 400 ml', img: PH('1775846933630-3c1531299e5a') },
  { cat: 'gelados', name: 'Frappé de Chantilly', desc: 'Café gelado batido, coberto com chantilly artesanal e grãos de café.', price: 19, tag: null, bg: '#4A3218', note: 'Contém leite · 400 ml', img: PH('1730190977823-f4b5975b7538') },

  // chás
  { cat: 'cha', name: 'Chá Verde Sencha', desc: 'Folhas de chá verde japonês de primeira colheita, delicado e herbáceo.', price: 11, tag: null, bg: '#2D4A2A', note: 'Vegano · 250 ml', img: PH('1546852199-2d8e8c4aaada') },
  { cat: 'cha', name: 'Chá de Hibisco', desc: 'Infusão vermelha de hibisco, levemente ácida e perfumada, com flor ao lado.', price: 12, tag: null, bg: '#6B1E2A', note: 'Vegano · 250 ml', img: PH('1757399905602-2ba223fffdba') },
  { cat: 'cha', name: 'Chá Preto com Leite e Anis', desc: 'Chá preto encorpado com leite e anis-estrelado, na pegada dos chás especiados.', price: 14, tag: 'Favorito', bg: '#5A3A18', note: 'Contém leite · 250 ml', img: PH('1555251415-4716d9d0b8af') },
  { cat: 'cha', name: 'Chá de Camomila', desc: 'Flores de camomila em infusão dourada. Para relaxar em qualquer hora do dia.', price: 10, tag: null, bg: '#4A4A1A', note: 'Vegano · 250 ml', img: PH('1719004322362-d230dc138bee') },

  // doces
  { cat: 'doces', name: 'Bolo em Camadas de Café', desc: 'Fatia generosa de bolo úmido em camadas com creme de café.', price: 18, tag: '★ Chef', bg: '#3B1F0E', note: 'Contém glúten, ovos e leite', img: PH('1615200961449-0d6d5a818f8e') },
  { cat: 'doces', name: 'Tiramisu', desc: 'Receita italiana clássica com biscoito embebido em espresso, mascarpone e cacau.', price: 22, tag: null, bg: '#4A2E18', note: 'Contém glúten, ovos e leite', img: PH('1766232333746-b0a2697d6d0d') },
  { cat: 'doces', name: 'Cupcake de Baunilha', desc: 'Massa fofinha de baunilha com cobertura cremosa e confeitos coloridos.', price: 14, tag: null, bg: '#7A4A18', note: 'Contém glúten, ovos e leite', img: PH('1597991772523-8bde7eed9f73') },
  { cat: 'doces', name: 'Brownie Intenso', desc: 'Chocolate meio amargo, casquinha crocante e centro macio. Empilhado e servido morno.', price: 16, tag: 'Popular', bg: '#2A1208', note: 'Contém glúten, ovos e nozes', img: PH('1636743715220-d8f8dd900b87') },
  { cat: 'doces', name: 'Cheesecake de Frutas Vermelhas', desc: 'Base de biscoito, creme de queijo e calda de frutas vermelhas.', price: 19, tag: null, bg: '#6E3A4A', note: 'Contém glúten e leite', img: PH('1695088957322-e253097aa640') },

  // salgados
  { cat: 'salgados', name: 'Croissant de Manteiga', desc: 'Folhado artesanal com manteiga, dourado e crocante, assado na hora.', price: 12, tag: 'Popular', bg: '#5A3A18', note: 'Contém glúten e leite', img: PH('1681218079567-35aef7c8e7e4') },
  { cat: 'salgados', name: 'Sanduíche Rústico', desc: 'Pão de grãos tostado com tomate, alface e queijo derretido.', price: 24, tag: null, bg: '#3A5A2A', note: 'Contém glúten e leite', img: PH('1539252554453-80ab65ce3586') },
  { cat: 'salgados', name: 'Tostada com Ovo', desc: 'Pão de fermentação natural tostado com ovo frito de gema mole.', price: 20, tag: null, bg: '#5A4A18', note: 'Contém glúten e ovos', img: PH('1525351484163-7529414344d8') },
  { cat: 'salgados', name: 'Avocado Toast', desc: 'Pão tostado, abacate amassado, tomate fresco e um fio de azeite.', price: 22, tag: 'Novo', bg: '#2A4A2A', note: 'Vegano · contém glúten', img: PH('1783307525039-b92506474dc8') },
  { cat: 'salgados', name: 'Quiche com Salada', desc: 'Massa crocante e recheio cremoso de ovos, servida com salada verde.', price: 21, tag: null, bg: '#4A3418', note: 'Contém glúten, ovos e leite', img: PH('1767065584177-9ceb902eec7a') },
];
const CAT_LABEL = { cafes:'Café', especiais:'Especial', gelados:'Gelado', cha:'Chá', doces:'Doce', salgados:'Salgado' };
const INITIAL_LIMIT = 8;
let activeFilter = 'todos';
let showAll = false;

function cardHTML(item) {
  const media = `<img src="${esc(item.img)}" alt="${esc(item.name)}" loading="lazy" width="640" height="420" onerror="this.remove()">`;
  return `<article class="menu-card">
      ${item.tag ? `<div class="menu-badge">${esc(item.tag)}</div>` : ''}
      <div class="menu-card-img" style="background:${item.bg}">${media}</div>
      <div class="menu-card-body">
        <div class="menu-card-tag">${CAT_LABEL[item.cat] || esc(item.cat)}</div>
        <h3 class="menu-card-name">${esc(item.name)}</h3>
        <p class="menu-card-desc">${esc(item.desc)}</p>
        <p class="menu-card-meta">${esc(item.note)}</p>
        <div class="menu-card-footer">
          <span class="menu-price">${money(item.price).replace(',00', '')}</span>
          <button type="button" class="add-btn" data-add="${esc(item.name)}" data-price="${item.price}" aria-label="Adicionar ${esc(item.name)} ao pedido">+</button>
        </div>
      </div>
    </article>`;
}

function renderMenu(filter, reset) {
  if (reset) showAll = false;
  const grid = $('#menuGrid'), wrap = $('#verMaisWrap');
  const filtered = filter === 'todos' ? menuItems : menuItems.filter(i => i.cat === filter);
  const limit = (filter === 'todos' && !showAll) ? INITIAL_LIMIT : filtered.length;
  grid.classList.remove('animating'); void grid.offsetWidth; grid.classList.add('animating');
  grid.innerHTML = filtered.slice(0, limit).map(cardHTML).join('');
  const more = filter === 'todos' && filtered.length > INITIAL_LIMIT && !showAll;
  wrap.style.display = more ? 'block' : 'none';
  if (more) $('#verMaisBtn').textContent = `Ver todos os ${filtered.length} itens ↓`;
}

function setFilter(cat) {
  activeFilter = cat;
  $$('.tab-btn').forEach(b => {
    const on = b.dataset.filter === cat;
    b.classList.toggle('active', on);
    b.setAttribute('aria-pressed', on);
  });
  renderMenu(cat, true);
}

$$('.tab-btn').forEach(b => b.addEventListener('click', () => setFilter(b.dataset.filter)));
$('#verMaisBtn').addEventListener('click', () => { showAll = true; renderMenu(activeFilter, false); });
$$('[data-cat]').forEach(a => a.addEventListener('click', () => setFilter(a.dataset.cat)));

// ── CARRINHO ──
let cart = store.get('aurora-cart', []);
const drawer = $('#cartDrawer'), overlay = $('#cartOverlay');
let lastFocus = null;

function saveCart() { store.set('aurora-cart', cart); }
function cartTotal() { return cart.reduce((s, i) => s + i.price * i.qty, 0); }

function renderCart() {
  const count = cart.reduce((s, i) => s + i.qty, 0);
  const badge = $('#cartCount');
  badge.textContent = count; badge.classList.toggle('has', count > 0);
  $('#cartBtn').setAttribute('aria-label', count ? `Abrir pedido (${count} itens)` : 'Abrir pedido');
  $('#cartItems').innerHTML = cart.length
    ? cart.map((i, idx) => `<li class="cart-row">
        <span class="cart-row-name">${esc(i.name)}</span>
        <span class="cart-row-price">${money(i.price * i.qty)}</span>
        <div class="qty">
          <button type="button" data-qty="${idx}" data-d="-1" aria-label="Diminuir ${esc(i.name)}">−</button>
          <span aria-live="polite">${i.qty}</span>
          <button type="button" data-qty="${idx}" data-d="1" aria-label="Aumentar ${esc(i.name)}">+</button>
        </div>
        <button type="button" class="cart-remove" data-rm="${idx}">remover</button>
      </li>`).join('')
    : '<li class="cart-empty">Seu pedido está vazio. Escolha algo no cardápio.</li>';
  $('#cartTotal').textContent = money(cartTotal());
  $('#cartSend').disabled = !cart.length;
}

let toastTimer = null;
function toast(name) {
  $('#cartToastName').textContent = name;
  const t = $('#cartToast');
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 2200);
}

function addToCart(name, price) {
  const found = cart.find(i => i.name === name);
  if (found) found.qty++; else cart.push({ name, price, qty: 1 });
  saveCart(); renderCart(); toast(name);
}

function openCart() {
  lastFocus = document.activeElement;
  drawer.classList.add('open'); overlay.classList.add('open');
  drawer.setAttribute('aria-hidden', 'false');
  $('#cartClose').focus();
}
function closeCart() {
  drawer.classList.remove('open'); overlay.classList.remove('open');
  drawer.setAttribute('aria-hidden', 'true');
  if (lastFocus) lastFocus.focus();
}

document.addEventListener('click', e => {
  const add = e.target.closest('[data-add]');
  if (add) { addToCart(add.dataset.add, parseFloat(add.dataset.price)); return; }
  const q = e.target.closest('[data-qty]');
  if (q) {
    const it = cart[+q.dataset.qty]; it.qty += +q.dataset.d;
    if (it.qty < 1) cart.splice(+q.dataset.qty, 1);
    saveCart(); renderCart(); return;
  }
  const rm = e.target.closest('[data-rm]');
  if (rm) { cart.splice(+rm.dataset.rm, 1); saveCart(); renderCart(); }
});
$('#cartBtn').addEventListener('click', openCart);
$('#cartClose').addEventListener('click', closeCart);
overlay.addEventListener('click', closeCart);
$('#cartClear').addEventListener('click', () => { cart = []; saveCart(); renderCart(); });
$('#cartSend').addEventListener('click', () => {
  if (!cart.length) return;
  const lines = cart.map(i => `• ${i.qty}x ${i.name} — ${money(i.price * i.qty)}`);
  const note = $('#cartNote').value.trim();
  const msg = `Olá, Aurora Café! Gostaria de fazer um pedido:\n\n${lines.join('\n')}\n\nTotal: ${money(cartTotal())}` + (note ? `\n\nObs.: ${note}` : '');
  window.open(`https://wa.me/${WA}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener');
});

// ── MENU MOBILE ──
const mnav = $('#mobileNav'), ham = $('#hamburger');
function setMobileNav(open) {
  mnav.classList.toggle('open', open);
  ham.setAttribute('aria-expanded', open);
  document.body.style.overflow = open ? 'hidden' : '';
  if (open) $('#mobileClose').focus(); else ham.focus({ preventScroll: true });
}
ham.addEventListener('click', () => setMobileNav(true));
$('#mobileClose').addEventListener('click', () => setMobileNav(false));
$$('#mobileNav a').forEach(a => a.addEventListener('click', () => setMobileNav(false)));

// Esc fecha overlays; Tab fica preso dentro do que estiver aberto
document.addEventListener('keydown', e => {
  const trap = drawer.classList.contains('open') ? drawer : mnav.classList.contains('open') ? mnav : null;
  if (e.key === 'Escape') {
    if (drawer.classList.contains('open')) closeCart();
    else if (mnav.classList.contains('open')) setMobileNav(false);
  }
  if (e.key === 'Tab' && trap) {
    const f = $$('button:not([disabled]), a[href], textarea, input', trap);
    if (!f.length) return;
    const first = f[0], last = f[f.length - 1];
    if (e.shiftKey && document.activeElement === first) { e.preventDefault(); last.focus(); }
    else if (!e.shiftKey && document.activeElement === last) { e.preventDefault(); first.focus(); }
  }
});

// ── AVALIAÇÕES (scroll-snap + setas + autoplay) ──
const testimonials = [
  { text: 'O melhor café que já tomei em Goiânia, sem exagero. O cappuccino é puro aconchego numa xícara.', name: 'Mariana S.', date: 'Março 2025', emoji: '👩' },
  { text: 'O espaço é lindo, o atendimento é atencioso e o cold brew é absolutamente viciante. Venho toda semana!', name: 'Rafael M.', date: 'Fevereiro 2025', emoji: '👨' },
  { text: 'Participei do workshop de V60 e aprendi demais. A equipe é apaixonada e transmite isso pra todo mundo.', name: 'Camila R.', date: 'Janeiro 2025', emoji: '👩' },
  { text: 'O tiramisu deles é de outro planeta. E a playlist do lugar é perfeita para trabalhar. Meu escritório favorito.', name: 'Diego T.', date: 'Dezembro 2024', emoji: '👨' },
  { text: 'O Aurora Blend Signature é único. Aquelas notas de frutas vermelhas no espresso me surpreenderam muito.', name: 'Ana P.', date: 'Novembro 2024', emoji: '👩' },
  { text: 'Comprei os grãos para casa e fez a diferença na minha manhã. A embalagem é linda e o café é incrível.', name: 'Bruno L.', date: 'Outubro 2024', emoji: '👨' },
];
const track = $('#testimonialsTrack'), slide = $('#testimonialSlide'), dotsBox = $('#carDots');
slide.innerHTML = testimonials.map(t => `
  <figure class="testimonial-card">
    <div class="stars" role="img" aria-label="5 de 5 estrelas">★★★★★</div>
    <blockquote class="testimonial-text">“${esc(t.text)}”</blockquote>
    <figcaption class="testimonial-author">
      <div class="author-avatar" aria-hidden="true">${t.emoji}</div>
      <div><div class="author-name">${esc(t.name)}</div><div class="author-date">${esc(t.date)}</div></div>
    </figcaption>
  </figure>`).join('');

let carPaused = false;
const cards = () => $$('.testimonial-card', slide);
function step() { const c = cards()[0]; return c ? c.offsetWidth + 24 : 1; }
function positions() {
  const perView = Math.max(1, Math.round((track.clientWidth + 24) / step()));
  return Math.max(1, cards().length - perView + 1);
}
function curIndex() { return Math.round(track.scrollLeft / step()); }
function buildDots() {
  dotsBox.innerHTML = Array.from({ length: positions() }, (_, i) =>
    `<button type="button" class="nav-dot" data-slide="${i}" aria-label="Ir para avaliação ${i + 1}"></button>`).join('');
  markDot();
}
function markDot() {
  const i = Math.min(curIndex(), positions() - 1);
  $$('.nav-dot', dotsBox).forEach((d, k) => d.classList.toggle('active', k === i));
}
function goTo(i) {
  const n = positions();
  const idx = ((i % n) + n) % n;
  track.scrollTo({ left: idx * step(), behavior: REDUCED ? 'auto' : 'smooth' });
}
dotsBox.addEventListener('click', e => { const d = e.target.closest('[data-slide]'); if (d) goTo(+d.dataset.slide); });
$('#carPrev').addEventListener('click', () => goTo(curIndex() - 1));
$('#carNext').addEventListener('click', () => goTo(curIndex() + 1));
track.addEventListener('scroll', () => requestAnimationFrame(markDot), { passive: true });
track.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight') { e.preventDefault(); goTo(curIndex() + 1); }
  if (e.key === 'ArrowLeft') { e.preventDefault(); goTo(curIndex() - 1); }
});
['mouseenter', 'focusin', 'touchstart'].forEach(ev => track.addEventListener(ev, () => carPaused = true, { passive: true }));
['mouseleave', 'focusout'].forEach(ev => track.addEventListener(ev, () => carPaused = false));
$('#testimonialsNav').addEventListener('focusin', () => carPaused = true);
$('#testimonialsNav').addEventListener('focusout', () => carPaused = false);
if (!REDUCED) setInterval(() => { if (!carPaused && !document.hidden) goTo(curIndex() + 1); }, 6500);
let rz; addEventListener('resize', () => { clearTimeout(rz); rz = setTimeout(() => { buildDots(); goTo(curIndex()); }, 150); });
buildDots();

// ── NAV, REVEAL, CONTADORES ──
const navbar = $('#navbar');
addEventListener('scroll', () => navbar.classList.toggle('scrolled', scrollY > 60), { passive: true });
navbar.classList.toggle('scrolled', scrollY > 60);

const revealIO = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); revealIO.unobserve(e.target); } });
}, { threshold: 0.12 });
$$('.reveal').forEach(el => revealIO.observe(el));

function animateCounters() {
  $$('[data-count]').forEach(el => {
    const target = parseFloat(el.dataset.count), isFloat = target % 1 !== 0;
    if (REDUCED) { el.textContent = isFloat ? target.toFixed(1).replace('.', ',') : target; return; }
    const t0 = performance.now(), dur = 1100;
    (function tick(now) {
      const p = Math.min(1, (now - t0) / dur), v = target * (1 - Math.pow(1 - p, 3));
      el.textContent = isFloat ? v.toFixed(1).replace('.', ',') : Math.round(v);
      if (p < 1) requestAnimationFrame(tick);
    })(t0);
  });
}
const stats = $('.about-stats');
if (stats) {
  const cIO = new IntersectionObserver(es => { if (es.some(e => e.isIntersecting)) { animateCounters(); cIO.disconnect(); } }, { threshold: 0.5 });
  cIO.observe(stats);
}

// ── ABERTO AGORA (fuso de Goiânia) ──
function updateOpenNow() {
  const el = $('#openNow'); if (!el) return;
  const parts = new Intl.DateTimeFormat('en-US', { timeZone: 'America/Sao_Paulo', weekday: 'short', hour: 'numeric', minute: 'numeric', hour12: false }).formatToParts(new Date());
  const get = t => parts.find(p => p.type === t).value;
  const wd = get('weekday'), mins = (+get('hour') % 24) * 60 + +get('minute');
  const weekend = wd === 'Sat' || wd === 'Sun';
  const open = (weekend ? 8 : 7) * 60, close = (weekend ? 18 : 20) * 60;
  const isOpen = mins >= open && mins < close;
  el.classList.toggle('is-open', isOpen);
  el.textContent = isOpen
    ? `Aberto agora · fecha às ${weekend ? 18 : 20}h`
    : (mins < open ? `Fechado · abre às ${weekend ? 8 : 7}h` : 'Fechado · abre amanhã');
}
updateOpenNow(); setInterval(updateOpenNow, 60000);

// ── NEWSLETTER ──
// Para gravar de verdade, aponte para seu endpoint (ex.: Mailchimp, Brevo, n8n webhook).
const NEWSLETTER_ENDPOINT = '';
const form = $('#newsletterForm'), email = $('#emailInput'), msg = $('#formMsg');
const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/;
form.addEventListener('submit', async e => {
  e.preventDefault();
  const val = email.value.trim();
  email.setAttribute('aria-invalid', 'false');
  if (!EMAIL_RE.test(val)) { email.setAttribute('aria-invalid', 'true'); msg.textContent = 'Digite um e-mail válido, como nome@dominio.com.'; email.focus(); return; }
  if (!$('#consent').checked) { msg.textContent = 'Marque a caixa de consentimento para continuar.'; $('#consent').focus(); return; }
  const btn = $('.newsletter-btn', form); btn.disabled = true; msg.textContent = 'Enviando…';
  try {
    if (NEWSLETTER_ENDPOINT) {
      const r = await fetch(NEWSLETTER_ENDPOINT, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ email: val, consent: true, at: new Date().toISOString() }) });
      if (!r.ok) throw new Error('http ' + r.status);
    } else {
      const list = store.get('aurora-news', []); if (!list.includes(val)) list.push(val); store.set('aurora-news', list);
    }
    msg.textContent = 'Inscrição confirmada! Até a próxima xícara.';
    form.reset();
  } catch { msg.textContent = 'Não foi possível enviar agora. Tente de novo em instantes.'; }
  finally { btn.disabled = false; }
});

// ── PRIVACIDADE ──
$$('[data-open-privacy]').forEach(a => a.addEventListener('click', e => { e.preventDefault(); const d = $('#privacidade'); if (d.showModal) d.showModal(); }));

// ── GRÃOS FLUTUANTES (poucos no mobile; nenhum com movimento reduzido) ──
if (!REDUCED) {
  const layer = $('#floatLayer');
  const count = innerWidth < 768 ? 5 : 12;
  for (let i = 0; i < count; i++) {
    const b = document.createElement('span');
    b.className = 'bean';
    b.innerHTML = '<svg class="ico" style="width:1em;height:1em;stroke-width:1.5;color:var(--caramel)"><use href="#lu-bean"/></svg>';
    b.style.cssText = `left:${Math.random() * 100}%;font-size:${20 + Math.random() * 30}px;animation-duration:${14 + Math.random() * 20}s;animation-delay:${-Math.random() * 20}s`;
    layer.appendChild(b);
  }
}

// ── INIT ──
renderMenu('todos', true);
renderCart();
})();
</script>
</body>
</html>
x.html…]()
