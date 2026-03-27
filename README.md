<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ST Clean Services — Nettoyage Professionnel</title>
<meta name="description" content="ST Clean Services — Nettoyage professionnel haut de gamme pour Airbnb, restaurants, villas, vitrines et entreprises. Devis gratuit.">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
/* ── RESET & BASE ── */
*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior:smooth; font-size:16px; }
body {
  font-family: 'Outfit', sans-serif;
  background: #fafaf8;
  color: #1a1a2e;
  overflow-x: hidden;
}
::-webkit-scrollbar { width:4px; }
::-webkit-scrollbar-track { background:#f0f0ec; }
::-webkit-scrollbar-thumb { background:#2563eb; border-radius:2px; }

/* ── CSS VARIABLES ── */
:root {
  --blue:    #2563eb;
  --blue-lt: #dbeafe;
  --blue-dk: #1e40af;
  --ink:     #1a1a2e;
  --ink2:    #4b5563;
  --ink3:    #9ca3af;
  --bg:      #fafaf8;
  --bg2:     #f4f4f0;
  --white:   #ffffff;
  --gold:    #f59e0b;
  --radius:  12px;
  --shadow:  0 4px 24px rgba(37,99,235,0.10);
  --shadow-hover: 0 12px 40px rgba(37,99,235,0.18);
}

/* ── NAV ── */
nav {
  position: fixed;
  inset: 0 0 auto 0;
  z-index: 200;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 64px;
  background: rgba(250,250,248,0.88);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  border-bottom: 1px solid rgba(26,26,46,0.07);
  transition: padding .4s, box-shadow .4s;
}
nav.scrolled { padding: 12px 64px; box-shadow: 0 2px 20px rgba(0,0,0,0.06); }

.nav-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}
.nav-mark {
  width: 36px; height: 36px;
  background: var(--blue);
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1rem;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(37,99,235,0.35);
}
.nav-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.15rem;
  color: var(--ink);
  font-weight: 700;
  letter-spacing: -0.01em;
}
.nav-name span { color: var(--blue); }

.nav-links {
  display: flex;
  gap: 36px;
  list-style: none;
}
.nav-links a {
  color: var(--ink2);
  text-decoration: none;
  font-size: 0.88rem;
  font-weight: 500;
  letter-spacing: 0.01em;
  transition: color .25s;
  position: relative;
}
.nav-links a::after {
  content:'';
  position:absolute;
  bottom:-3px; left:0;
  width:0; height:2px;
  background: var(--blue);
  border-radius:1px;
  transition: width .3s;
}
.nav-links a:hover { color: var(--blue); }
.nav-links a:hover::after { width:100%; }

.nav-btn {
  background: var(--blue);
  color: #fff;
  padding: 11px 24px;
  border-radius: 8px;
  font-size: 0.86rem;
  font-weight: 600;
  border: none;
  cursor: pointer;
  font-family: 'Outfit', sans-serif;
  transition: background .25s, transform .2s, box-shadow .25s;
  box-shadow: 0 4px 14px rgba(37,99,235,0.3);
}
.nav-btn:hover {
  background: var(--blue-dk);
  transform: translateY(-1px);
  box-shadow: 0 6px 20px rgba(37,99,235,0.4);
}

/* ── HERO ── */
.hero {
  min-height: 100vh;
  padding: 120px 64px 80px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
  max-width: 1280px;
  margin: 0 auto;
  position: relative;
}

.hero-left { z-index: 2; }

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: var(--blue-lt);
  color: var(--blue);
  border-radius: 100px;
  padding: 7px 16px;
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  margin-bottom: 28px;
  animation: slideIn .7s both;
}
.hero-badge .dot {
  width: 7px; height: 7px;
  background: var(--blue);
  border-radius: 50%;
  animation: blink 2s ease-in-out infinite;
}
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.6rem, 4.5vw, 3.8rem);
  font-weight: 700;
  line-height: 1.12;
  letter-spacing: -0.02em;
  color: var(--ink);
  margin-bottom: 22px;
  animation: slideIn .7s .1s both;
}
.hero h1 em {
  font-style: italic;
  color: var(--blue);
}

.hero-desc {
  font-size: 1.05rem;
  color: var(--ink2);
  line-height: 1.75;
  font-weight: 300;
  max-width: 480px;
  margin-bottom: 40px;
  animation: slideIn .7s .2s both;
}

.hero-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  animation: slideIn .7s .3s both;
}

.btn-main {
  background: var(--blue);
  color: #fff;
  padding: 16px 32px;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 600;
  border: none;
  cursor: pointer;
  font-family: 'Outfit', sans-serif;
  transition: background .25s, transform .2s, box-shadow .25s;
  box-shadow: 0 6px 20px rgba(37,99,235,0.32);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}
.btn-main:hover {
  background: var(--blue-dk);
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(37,99,235,0.4);
}
.btn-main .arrow { transition: transform .25s; }
.btn-main:hover .arrow { transform: translateX(4px); }

.btn-sec {
  background: transparent;
  color: var(--ink);
  padding: 16px 28px;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 500;
  border: 1.5px solid rgba(26,26,46,0.15);
  cursor: pointer;
  font-family: 'Outfit', sans-serif;
  transition: border-color .25s, background .25s;
  text-decoration: none;
  display: inline-block;
}
.btn-sec:hover {
  border-color: var(--blue);
  color: var(--blue);
  background: var(--blue-lt);
}

/* Hero right - visual card stack */
.hero-right {
  position: relative;
  height: 480px;
  animation: slideIn .7s .15s both;
}

.hero-card-main {
  position: absolute;
  top: 0; right: 0;
  width: 85%;
  background: var(--white);
  border-radius: 20px;
  padding: 32px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.08);
  border: 1px solid rgba(0,0,0,0.05);
}
.hcm-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 28px;
}
.hcm-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 4px;
}
.hcm-sub { font-size: 0.8rem; color: var(--ink3); }
.hcm-badge {
  background: #dcfce7;
  color: #16a34a;
  font-size: 0.72rem;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 100px;
  letter-spacing: 0.04em;
}

.hcm-services {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.hcm-service-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: var(--bg2);
  border-radius: 8px;
  font-size: 0.85rem;
}
.hcm-service-row .svc-name {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--ink);
  font-weight: 500;
}
.svc-icon { font-size: 1rem; }
.svc-price {
  font-weight: 600;
  color: var(--blue);
  font-size: 0.85rem;
}

.hero-card-stat {
  position: absolute;
  bottom: 60px; left: 0;
  background: var(--blue);
  color: #fff;
  border-radius: 16px;
  padding: 20px 24px;
  width: 180px;
  box-shadow: 0 12px 35px rgba(37,99,235,0.4);
}
.hcs-num {
  font-family: 'Playfair Display', serif;
  font-size: 2.2rem;
  font-weight: 700;
  line-height: 1;
  margin-bottom: 4px;
}
.hcs-label { font-size: 0.78rem; opacity: 0.8; font-weight: 300; }

.hero-card-rating {
  position: absolute;
  bottom: 0; right: 40px;
  background: var(--white);
  border-radius: 14px;
  padding: 16px 20px;
  box-shadow: 0 8px 30px rgba(0,0,0,0.1);
  display: flex;
  align-items: center;
  gap: 10px;
  border: 1px solid rgba(0,0,0,0.05);
}
.stars { color: var(--gold); font-size: 0.9rem; letter-spacing: 1px; }
.rating-info .r-num {
  font-weight: 700; font-size: 0.9rem; color: var(--ink);
}
.rating-info .r-label { font-size: 0.72rem; color: var(--ink3); }

@keyframes slideIn {
  from { opacity:0; transform: translateY(24px); }
  to   { opacity:1; transform: translateY(0); }
}

/* ── TRUST BAR ── */
.trust-bar {
  background: var(--ink);
  padding: 20px 64px;
  display: flex;
  align-items: center;
  gap: 0;
  overflow: hidden;
}
.trust-items {
  display: flex;
  gap: 48px;
  align-items: center;
  flex-wrap: wrap;
  justify-content: center;
  width: 100%;
}
.trust-item {
  display: flex;
  align-items: center;
  gap: 10px;
  color: rgba(255,255,255,0.65);
  font-size: 0.82rem;
  font-weight: 400;
  white-space: nowrap;
}
.trust-item .ti-icon { font-size: 1rem; }
.trust-divider { width: 1px; height: 24px; background: rgba(255,255,255,0.12); }

/* ── SECTION BASE ── */
.section {
  padding: 100px 64px;
  max-width: 1280px;
  margin: 0 auto;
}
.full-width { max-width: none; }
.bg-tinted { background: var(--bg2); }

.section-tag {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: var(--blue);
  font-size: 0.76rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  margin-bottom: 14px;
}
.section-tag::before {
  content:'';
  display:block;
  width:20px; height:2px;
  background:var(--blue);
  border-radius:1px;
}
.section-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.9rem, 3.5vw, 2.8rem);
  font-weight: 700;
  line-height: 1.15;
  color: var(--ink);
  letter-spacing: -0.01em;
}
.section-sub {
  font-size: 1rem;
  color: var(--ink2);
  line-height: 1.8;
  font-weight: 300;
  max-width: 560px;
}

/* ── SERVICES ── */
.services-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 52px;
  flex-wrap: wrap;
  gap: 24px;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 20px;
}

.svc-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 32px 28px;
  border: 1.5px solid rgba(26,26,46,0.07);
  transition: transform .3s, box-shadow .3s, border-color .3s;
  position: relative;
  overflow: hidden;
  cursor: default;
}
.svc-card::before {
  content:'';
  position:absolute;
  top:0; left:0; right:0;
  height:3px;
  background: var(--blue);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform .4s ease;
  border-radius: 3px 3px 0 0;
}
.svc-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-hover);
  border-color: rgba(37,99,235,0.15);
}
.svc-card:hover::before { transform: scaleX(1); }

.svc-card-icon {
  width: 50px; height: 50px;
  background: var(--blue-lt);
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.3rem;
  margin-bottom: 20px;
  transition: background .3s, transform .3s;
}
.svc-card:hover .svc-card-icon {
  background: var(--blue);
  transform: scale(1.05);
}

.svc-card h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 10px;
}
.svc-card p {
  font-size: 0.85rem;
  color: var(--ink2);
  line-height: 1.7;
  font-weight: 300;
  margin-bottom: 18px;
}
.svc-price-tag {
  display: inline-block;
  background: var(--blue-lt);
  color: var(--blue);
  font-size: 0.82rem;
  font-weight: 600;
  padding: 5px 12px;
  border-radius: 100px;
}

/* ── WHY US ── */
.why-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.why-points {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
.why-point {
  background: var(--white);
  border: 1.5px solid rgba(26,26,46,0.07);
  border-radius: var(--radius);
  padding: 28px 24px;
  transition: border-color .3s, box-shadow .3s, transform .3s;
}
.why-point:hover {
  border-color: var(--blue);
  box-shadow: 0 6px 24px rgba(37,99,235,0.1);
  transform: translateY(-3px);
}
.why-point-icon {
  font-size: 1.5rem;
  margin-bottom: 14px;
  display: block;
}
.why-point h4 {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--ink);
  margin-bottom: 8px;
}
.why-point p {
  font-size: 0.82rem;
  color: var(--ink2);
  line-height: 1.65;
  font-weight: 300;
}

.why-visual-side { position: relative; }
.why-big-card {
  background: var(--blue);
  border-radius: 20px;
  padding: 48px 40px;
  color: #fff;
  position: relative;
  overflow: hidden;
}
.why-big-card::after {
  content: '✦';
  position: absolute;
  bottom: -20px; right: -10px;
  font-size: 140px;
  color: rgba(255,255,255,0.06);
  font-family: serif;
  line-height: 1;
}
.wbc-label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  opacity: 0.7;
  margin-bottom: 10px;
}
.wbc-main {
  font-family: 'Playfair Display', serif;
  font-size: 4rem;
  font-weight: 700;
  line-height: 1;
  margin-bottom: 8px;
}
.wbc-sub { font-size: 0.88rem; opacity: 0.75; font-weight: 300; line-height: 1.6; }
.wbc-divider { width: 40px; height: 2px; background: rgba(255,255,255,0.3); margin: 24px 0; border-radius:1px; }
.wbc-items { display: flex; flex-direction: column; gap: 12px; }
.wbc-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.85rem;
  font-weight: 400;
  opacity: 0.9;
}
.wbc-check {
  width: 22px; height: 22px;
  border-radius: 50%;
  background: rgba(255,255,255,0.2);
  display: flex; align-items: center; justify-content: center;
  font-size: 0.65rem;
  flex-shrink: 0;
}

.why-float-card {
  position: absolute;
  bottom: -20px; right: -20px;
  background: var(--white);
  border-radius: 16px;
  padding: 20px 24px;
  box-shadow: 0 12px 40px rgba(0,0,0,0.12);
  display: flex;
  gap: 14px;
  align-items: center;
  border: 1px solid rgba(0,0,0,0.05);
}
.wfc-icon {
  width: 44px; height: 44px;
  background: #dcfce7;
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
}
.wfc-text .wfc-title { font-weight: 600; font-size: 0.88rem; color: var(--ink); }
.wfc-text .wfc-sub { font-size: 0.75rem; color: var(--ink3); }

/* ── TEMOIGNAGES ── */
.temoignages-bg { background: var(--bg2); padding: 100px 0; }
.temoignages-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 64px;
}
.temoignages-head { text-align: center; margin-bottom: 56px; }
.temoignages-head .section-sub { margin: 16px auto 0; }

.temoignages-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 22px;
}

.temoignage-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 32px 28px;
  border: 1.5px solid rgba(26,26,46,0.07);
  transition: transform .3s, box-shadow .3s;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.temoignage-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-hover);
}
.tc-stars { color: var(--gold); font-size: 0.85rem; letter-spacing: 2px; }
.tc-text {
  font-size: 0.9rem;
  color: var(--ink2);
  line-height: 1.75;
  font-weight: 300;
  font-style: italic;
  flex: 1;
}
.tc-text::before { content: '"'; }
.tc-text::after  { content: '"'; }
.tc-author {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-top: 16px;
  border-top: 1px solid rgba(26,26,46,0.07);
}
.tc-avatar {
  width: 42px; height: 42px;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 1rem;
  font-weight: 600;
  color: #fff;
  flex-shrink: 0;
}
.tc-name { font-weight: 600; font-size: 0.88rem; color: var(--ink); }
.tc-role { font-size: 0.76rem; color: var(--ink3); }
.tc-service {
  margin-left: auto;
  background: var(--blue-lt);
  color: var(--blue);
  font-size: 0.7rem;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 100px;
  white-space: nowrap;
}

/* ── CONTACT ── */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1.4fr;
  gap: 70px;
  align-items: start;
}

.contact-left {}
.contact-right {
  background: var(--white);
  border-radius: 20px;
  padding: 44px 40px;
  box-shadow: 0 8px 40px rgba(0,0,0,0.06);
  border: 1.5px solid rgba(26,26,46,0.07);
}

.contact-info-items {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 32px;
}
.ci-item {
  display: flex;
  gap: 16px;
  align-items: center;
}
.ci-icon {
  width: 48px; height: 48px;
  background: var(--blue-lt);
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem;
  flex-shrink: 0;
  transition: background .3s;
}
.ci-item:hover .ci-icon { background: var(--blue); }
.ci-label {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--ink3);
  margin-bottom: 4px;
}
.ci-value {
  font-size: 0.92rem;
  color: var(--ink);
  font-weight: 500;
  word-break: break-all;
}

.form-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 6px;
}
.form-sub { font-size: 0.85rem; color: var(--ink3); margin-bottom: 28px; }

.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.fg {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 14px;
}
.fg label {
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--ink2);
  letter-spacing: 0.04em;
}
.fg input,
.fg select,
.fg textarea {
  padding: 13px 16px;
  border: 1.5px solid rgba(26,26,46,0.12);
  border-radius: 8px;
  font-size: 0.9rem;
  font-family: 'Outfit', sans-serif;
  color: var(--ink);
  background: var(--bg);
  outline: none;
  transition: border-color .25s, background .25s, box-shadow .25s;
  resize: none;
}
.fg input::placeholder,
.fg textarea::placeholder { color: var(--ink3); }
.fg input:focus,
.fg select:focus,
.fg textarea:focus {
  border-color: var(--blue);
  background: var(--white);
  box-shadow: 0 0 0 3px rgba(37,99,235,0.1);
}
.fg select { cursor: pointer; }
.fg textarea { height: 96px; }

.btn-form {
  width: 100%;
  background: var(--blue);
  color: #fff;
  padding: 16px;
  border: none;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  font-family: 'Outfit', sans-serif;
  transition: background .25s, transform .2s, box-shadow .25s;
  box-shadow: 0 6px 20px rgba(37,99,235,0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 6px;
}
.btn-form:hover {
  background: var(--blue-dk);
  transform: translateY(-1px);
  box-shadow: 0 10px 30px rgba(37,99,235,0.4);
}

/* ── FOOTER ── */
footer {
  background: var(--ink);
  color: rgba(255,255,255,0.65);
  padding: 48px 64px 32px;
}
.footer-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 32px;
  margin-bottom: 40px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255,255,255,0.08);
}
.footer-brand .fb-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.2rem;
  color: #fff;
  font-weight: 700;
  margin-bottom: 8px;
}
.footer-brand p {
  font-size: 0.82rem;
  line-height: 1.7;
  max-width: 240px;
}
.footer-links h5 {
  font-size: 0.76rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.4);
  margin-bottom: 16px;
}
.footer-links ul { list-style: none; display: flex; flex-direction: column; gap: 10px; }
.footer-links a {
  color: rgba(255,255,255,0.6);
  text-decoration: none;
  font-size: 0.85rem;
  transition: color .25s;
}
.footer-links a:hover { color: #fff; }
.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  font-size: 0.78rem;
}
.footer-bottom span { color: rgba(255,255,255,0.35); }

/* ── REVEAL ── */
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity .6s ease, transform .6s ease;
}
.reveal.on { opacity:1; transform:translateY(0); }

/* ── TOAST ── */
.toast {
  position: fixed;
  bottom: 28px; right: 28px;
  background: #fff;
  color: var(--ink);
  border-left: 4px solid #16a34a;
  padding: 14px 22px;
  border-radius: 10px;
  font-size: 0.88rem;
  font-weight: 500;
  box-shadow: 0 8px 30px rgba(0,0,0,0.12);
  z-index: 999;
  display: flex;
  align-items: center;
  gap: 10px;
  transform: translateX(120%);
  transition: transform .45s cubic-bezier(.34,1.56,.64,1);
}
.toast.show { transform: translateX(0); }
.toast-icon { font-size: 1.1rem; }

/* ── RESPONSIVE ── */
@media (max-width: 1024px) {
  nav { padding: 18px 32px; }
  nav.scrolled { padding: 12px 32px; }
  .hero { grid-template-columns: 1fr; padding: 110px 32px 60px; }
  .hero-right { display: none; }
  .section { padding: 70px 32px; }
  .trust-bar { padding: 18px 32px; }
  .why-grid { grid-template-columns: 1fr; }
  .why-visual-side { display: none; }
  .contact-grid { grid-template-columns: 1fr; }
  .temoignages-inner { padding: 0 32px; }
  footer { padding: 40px 32px 24px; }
  .footer-top { flex-direction: column; }
}
@media (max-width: 640px) {
  .nav-links { display: none; }
  .why-points { grid-template-columns: 1fr; }
  .form-row { grid-template-columns: 1fr; }
  .hero h1 { font-size: 2.2rem; }
  .trust-items { gap: 20px; }
  .trust-divider { display: none; }
  .contact-right { padding: 28px 22px; }
}
</style>
</head>
<body>

<!-- ── NAV ── -->
<nav id="nav">
  <a href="#" class="nav-brand">
    <div class="nav-mark">✦</div>
    <span class="nav-name">ST Clean <span>Services</span></span>
  </a>
  <ul class="nav-links">
    <li><a href="#">Accueil</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#pourquoi">À propos</a></li>
    <li><a href="#temoignages">Avis</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <button class="nav-btn" onclick="scrollTo('#contact')">Devis gratuit →</button>
</nav>

<!-- ── HERO ── -->
<div class="hero">
  <div class="hero-left">
    <div class="hero-badge">
      <span class="dot"></span>
      Service disponible · Devis gratuit sous 24h
    </div>
    <h1>Le nettoyage <em>parfait</em>,<br>à chaque fois.</h1>
    <p class="hero-desc">ST Clean Services intervient pour les Airbnb, restaurants, villas, vitrines et entreprises. Un résultat impeccable garanti, à chaque passage.</p>
    <div class="hero-actions">
      <a href="#contact" class="btn-main">Demander un devis <span class="arrow">→</span></a>
      <a href="#services" class="btn-sec">Voir nos services</a>
    </div>
  </div>

  <div class="hero-right">
    <div class="hero-card-main">
      <div class="hcm-header">
        <div>
          <div class="hcm-title">Nos tarifs</div>
          <div class="hcm-sub">À partir de</div>
        </div>
        <div class="hcm-badge">● Disponible</div>
      </div>
      <div class="hcm-services">
        <div class="hcm-service-row">
          <span class="svc-name"><span class="svc-icon">🏡</span>Airbnb</span>
          <span class="svc-price">dès 50€</span>
        </div>
        <div class="hcm-service-row">
          <span class="svc-name"><span class="svc-icon">🍽️</span>Restaurant</span>
          <span class="svc-price">dès 20€/h</span>
        </div>
        <div class="hcm-service-row">
          <span class="svc-name"><span class="svc-icon">🏛️</span>Villa</span>
          <span class="svc-price">dès 150€</span>
        </div>
        <div class="hcm-service-row">
          <span class="svc-name"><span class="svc-icon">🏢</span>Entreprise</span>
          <span class="svc-price">dès 18€/h</span>
        </div>
      </div>
    </div>
    <div class="hero-card-stat">
      <div class="hcs-num">100%</div>
      <div class="hcs-label">Satisfaction client garantie</div>
    </div>
    <div class="hero-card-rating">
      <div>
        <div class="stars">★★★★★</div>
      </div>
      <div class="rating-info">
        <div class="r-num">5.0 / 5</div>
        <div class="r-label">Avis clients</div>
      </div>
    </div>
  </div>
</div>

<!-- ── TRUST BAR ── -->
<div class="trust-bar">
  <div class="trust-items">
    <div class="trust-item"><span class="ti-icon">✓</span> Ponctualité garantie</div>
    <div class="trust-divider"></div>
    <div class="trust-item"><span class="ti-icon">✓</span> Produits professionnels</div>
    <div class="trust-divider"></div>
    <div class="trust-item"><span class="ti-icon">✓</span> Devis gratuit sous 24h</div>
    <div class="trust-divider"></div>
    <div class="trust-item"><span class="ti-icon">✓</span> Satisfaction 100% garantie</div>
    <div class="trust-divider"></div>
    <div class="trust-item"><span class="ti-icon">✓</span> Intervention flexible</div>
  </div>
</div>

<!-- ── SERVICES ── -->
<section class="section" id="services">
  <div class="services-head reveal">
    <div>
      <div class="section-tag">Nos prestations</div>
      <h2 class="section-title">Services de nettoyage<br>sur mesure</h2>
    </div>
    <p class="section-sub" style="text-align:right; max-width:320px">Chaque espace mérite un traitement adapté. Nous intervenons dans tous les secteurs avec le même niveau d'exigence.</p>
  </div>

  <div class="services-grid">
    <div class="svc-card reveal">
      <div class="svc-card-icon">🏡</div>
      <h3>Airbnb & Locations</h3>
      <p>Nettoyage express entre deux séjours avec qualité hôtelière. Literie changée, cuisine désinfectée, salle de bain irréprochable.</p>
      <span class="svc-price-tag">50€ – 120€ / logement</span>
    </div>
    <div class="svc-card reveal">
      <div class="svc-card-icon">🍽️</div>
      <h3>Restaurants</h3>
      <p>Nettoyage complet cuisine et salle selon les normes sanitaires. Hotte, équipements, sol, surfaces — rien n'échappe à notre équipe.</p>
      <span class="svc-price-tag">20€ – 35€ / heure</span>
    </div>
    <div class="svc-card reveal">
      <div class="svc-card-icon">🏛️</div>
      <h3>Villas & Propriétés</h3>
      <p>Service premium pour grandes surfaces et propriétés de standing. Discrétion, minutie et respect de votre espace.</p>
      <span class="svc-price-tag">150€ – 400€</span>
    </div>
    <div class="svc-card reveal">
      <div class="svc-card-icon">🪟</div>
      <h3>Vitrines & Façades</h3>
      <p>Des vitrines brillantes qui valorisent votre image de marque. Première impression soignée, commerce attractif.</p>
      <span class="svc-price-tag">30€ – 80€</span>
    </div>
    <div class="svc-card reveal">
      <div class="svc-card-icon">🏢</div>
      <h3>Bureaux & Entreprises</h3>
      <p>Entretien régulier de vos locaux professionnels. Un environnement sain et motivant pour toute votre équipe.</p>
      <span class="svc-price-tag">18€ – 30€ / heure</span>
    </div>
  </div>
</section>

<!-- ── POURQUOI ── -->
<section class="section full-width bg-tinted" id="pourquoi">
  <div style="max-width:1280px; margin:0 auto; padding:0 64px" class="why-grid">
    <div class="reveal">
      <div class="section-tag">Pourquoi nous</div>
      <h2 class="section-title" style="margin-bottom:16px">Ce qui nous distingue<br>vraiment</h2>
      <p class="section-sub" style="margin-bottom:36px">Nous ne faisons pas que nettoyer. Nous prenons soin de vos espaces comme des nôtres.</p>
      <div class="why-points">
        <div class="why-point">
          <span class="why-point-icon">⏱️</span>
          <h4>Ponctualité</h4>
          <p>Toujours à l'heure, jamais de mauvaise surprise. Votre planning est respecté.</p>
        </div>
        <div class="why-point">
          <span class="why-point-icon">✨</span>
          <h4>Qualité pro</h4>
          <p>Produits certifiés et techniques éprouvées pour des résultats visibles.</p>
        </div>
        <div class="why-point">
          <span class="why-point-icon">💬</span>
          <h4>Devis gratuit</h4>
          <p>Réponse sous 24h, tarif transparent, sans frais cachés.</p>
        </div>
        <div class="why-point">
          <span class="why-point-icon">🔄</span>
          <h4>Flexibilité</h4>
          <p>Intervention unique ou contrat régulier, on s'adapte à vos besoins.</p>
        </div>
      </div>
    </div>

    <div class="why-visual-side reveal">
      <div class="why-big-card">
        <div class="wbc-label">Notre engagement</div>
        <div class="wbc-main">100%</div>
        <div class="wbc-sub">Satisfaction client<br>garantie à chaque intervention</div>
        <div class="wbc-divider"></div>
        <div class="wbc-items">
          <div class="wbc-item"><div class="wbc-check">✓</div> Fiabilité et rigueur</div>
          <div class="wbc-item"><div class="wbc-check">✓</div> Respect de vos espaces</div>
          <div class="wbc-item"><div class="wbc-check">✓</div> Expérience multi-secteurs</div>
          <div class="wbc-item"><div class="wbc-check">✓</div> Disponible 7j/7</div>
        </div>
      </div>
      <div class="why-float-card">
        <div class="wfc-icon">🌿</div>
        <div class="wfc-text">
          <div class="wfc-title">Produits éco-responsables</div>
          <div class="wfc-sub">Respectueux de votre santé</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── TÉMOIGNAGES ── -->
<div class="temoignages-bg" id="temoignages">
  <div class="temoignages-inner">
    <div class="temoignages-head reveal">
      <div class="section-tag" style="justify-content:center; margin:0 auto 14px">Témoignages</div>
      <h2 class="section-title">Ce que disent nos clients</h2>
      <p class="section-sub">Des particuliers et professionnels qui nous font confiance au quotidien.</p>
    </div>
    <div class="temoignages-grid">
      <div class="temoignage-card reveal">
        <div class="tc-stars">★★★★★</div>
        <p class="tc-text">Service impeccable pour mon Airbnb. L'équipe est rapide, sérieuse et le logement est toujours nickel pour les voyageurs. Je recommande vivement !</p>
        <div class="tc-author">
          <div class="tc-avatar" style="background:#2563eb">S</div>
          <div>
            <div class="tc-name">Sarah M.</div>
            <div class="tc-role">Propriétaire Airbnb</div>
          </div>
          <span class="tc-service">Airbnb</span>
        </div>
      </div>
      <div class="temoignage-card reveal">
        <div class="tc-stars">★★★★★</div>
        <p class="tc-text">ST Clean intervient chaque semaine dans mon restaurant. Cuisine parfaitement désinfectée, équipes ponctuelles. Un vrai professionnalisme.</p>
        <div class="tc-author">
          <div class="tc-avatar" style="background:#16a34a">K</div>
          <div>
            <div class="tc-name">Karim B.</div>
            <div class="tc-role">Gérant de restaurant</div>
          </div>
          <span class="tc-service">Restaurant</span>
        </div>
      </div>
      <div class="temoignage-card reveal">
        <div class="tc-stars">★★★★★</div>
        <p class="tc-text">Nettoyage de notre villa avant une réception. Résultat bluffant, la propriété était comme neuve. Prix raisonnable pour une qualité premium.</p>
        <div class="tc-author">
          <div class="tc-avatar" style="background:#9333ea">L</div>
          <div>
            <div class="tc-name">Lucie V.</div>
            <div class="tc-role">Propriétaire de villa</div>
          </div>
          <span class="tc-service">Villa</span>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ── CONTACT ── -->
<section class="section" id="contact">
  <div class="contact-grid">
    <div class="reveal">
      <div class="section-tag">Nous contacter</div>
      <h2 class="section-title" style="margin-bottom:16px">Obtenez votre devis<br>gratuit</h2>
      <p class="section-sub" style="margin-bottom:0">Réponse garantie sous 24h. Nos tarifs sont clairs, sans surprise. Décrivez votre besoin et nous revenons vers vous rapidement.</p>
      <div class="contact-info-items">
        <div class="ci-item">
          <div class="ci-icon">📞</div>
          <div>
            <div class="ci-label">Téléphone</div>
            <div class="ci-value">07 81 72 93 74</div>
          </div>
        </div>
        <div class="ci-item">
          <div class="ci-icon">✉️</div>
          <div>
            <div class="ci-label">Email</div>
            <div class="ci-value">stcleanservicestcleanservice@gmail.com</div>
          </div>
        </div>
        <div class="ci-item">
          <div class="ci-icon">🕐</div>
          <div>
            <div class="ci-label">Horaires</div>
            <div class="ci-value">Lun – Sam · 7h00 – 20h00</div>
          </div>
        </div>
      </div>
    </div>

    <div class="contact-right reveal">
      <div class="form-title">Votre demande</div>
      <div class="form-sub">Tous les champs sont optionnels sauf le contact.</div>
      <div class="form-row">
        <div class="fg"><label>Prénom & nom</label><input type="text" placeholder="Marie Dupont"></div>
        <div class="fg"><label>Téléphone</label><input type="tel" placeholder="06 00 00 00 00"></div>
      </div>
      <div class="fg"><label>Email</label><input type="email" placeholder="votre@email.com"></div>
      <div class="fg">
        <label>Type de service</label>
        <select>
          <option value="">— Sélectionner —</option>
          <option>Airbnb / Location courte durée</option>
          <option>Restaurant / Hôtel</option>
          <option>Villa / Grande propriété</option>
          <option>Vitrines / Façades</option>
          <option>Bureaux / Entreprise</option>
          <option>Autre</option>
        </select>
      </div>
      <div class="fg"><label>Votre message</label><textarea placeholder="Décrivez votre besoin : surface, fréquence, contraintes..."></textarea></div>
      <button class="btn-form" onclick="sendForm()">
        Envoyer ma demande <span>→</span>
      </button>
    </div>
  </div>
</section>

<!-- ── FOOTER ── -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <div class="fb-name">ST Clean Services</div>
      <p>Nettoyage professionnel haut de gamme pour particuliers et professionnels. Votre satisfaction, notre engagement.</p>
    </div>
    <div class="footer-links">
      <h5>Navigation</h5>
      <ul>
        <li><a href="#">Accueil</a></li>
        <li><a href="#services">Services & Tarifs</a></li>
        <li><a href="#pourquoi">À propos</a></li>
        <li><a href="#temoignages">Avis clients</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
    <div class="footer-links">
      <h5>Services</h5>
      <ul>
        <li><a href="#services">Airbnb</a></li>
        <li><a href="#services">Restaurants</a></li>
        <li><a href="#services">Villas</a></li>
        <li><a href="#services">Vitrines</a></li>
        <li><a href="#services">Entreprises</a></li>
      </ul>
    </div>
    <div class="footer-links">
      <h5>Contact</h5>
      <ul>
        <li><a href="tel:0781729374">07 81 72 93 74</a></li>
        <li><a href="mailto:stcleanservicestcleanservice@gmail.com">Email</a></li>
        <li><a href="#contact">Devis gratuit</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 ST Clean Services — Tous droits réservés</span>
    <span>Nettoyage professionnel haut de gamme</span>
  </div>
</footer>

<!-- TOAST -->
<div class="toast" id="toast">
  <span class="toast-icon">✅</span>
  Demande envoyée ! Nous vous répondons sous 24h.
</div>

<script>
  // Nav scroll
  const nav = document.getElementById('nav');
  window.addEventListener('scroll', () => {
    nav.classList.toggle('scrolled', window.scrollY > 50);
  });

  // Reveal on scroll
  const reveals = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if (e.isIntersecting) {
        setTimeout(() => e.target.classList.add('on'), i * 70);
        io.unobserve(e.target);
      }
    });
  }, { threshold: 0.1 });
  reveals.forEach(el => io.observe(el));

  // Smooth scroll helper
  function scrollTo(sel) {
    document.querySelector(sel)?.scrollIntoView({ behavior: 'smooth' });
  }

  // Smooth scroll for all anchors
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      const t = document.querySelector(a.getAttribute('href'));
      if (t) { e.preventDefault(); t.scrollIntoView({ behavior:'smooth' }); }
    });
  });

  // Toast on form submit
  function sendForm() {
    const toast = document.getElementById('toast');
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), 4500);
  }

  // Animate stats on scroll (counter)
  const counters = document.querySelectorAll('[data-count]');
  const cObs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        const el = e.target;
        const end = parseInt(el.dataset.count);
        let cur = 0;
        const step = Math.ceil(end / 60);
        const t = setInterval(() => {
          cur = Math.min(cur + step, end);
          el.textContent = cur + (el.dataset.suffix || '');
          if (cur >= end) clearInterval(t);
        }, 20);
        cObs.unobserve(el);
      }
    });
  }, { threshold: 0.5 });
  counters.forEach(el => cObs.observe(el));
</script>
</body>
</html>
