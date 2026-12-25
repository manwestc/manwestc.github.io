---
layout: single
title: "GeoGebra en el Aula. Aplicaciones Matemáticas aplicadas al aula con GeoGebra"
excerpt: "Practical book (in Spanish) on using GeoGebra in the classroom, with geometry, statistics, algebra and analysis modules. Includes free access to a Udemy course and downloadable materials."
collection: libros-software
category: "Books"
image: "/images/geogebra.png"
permalink: /libros-software/libro-curso-GeoGebra-Aula/
lang: es
author_profile: true
show_date: false
read_time: false
share: false
related: false
registry: "ISBN 9798379088873"
---

{% include base_path %}

<!-- ✅ SEO básico -->
<link rel="canonical" href="{{ site.url }}{{ page.permalink }}">
<meta name="robots" content="index,follow">
<meta name="description" content="Libro 'GeoGebra en el Aula' con módulos de geometría, álgebra, estadística, análisis y 3D. Incluye curso Udemy gratuito y materiales descargables.">

<!-- ✅ Open Graph / Twitter -->
<meta property="og:title" content="Libro: GeoGebra en el Aula — Aplicaciones Matemáticas">
<meta property="og:description" content="Libro práctico para aplicar GeoGebra en el aula. Incluye curso Udemy gratuito y recursos descargables.">
<meta property="og:type" content="book">
<meta property="og:url" content="{{ site.url }}{{ page.permalink }}">
<meta property="og:image" content="{{ site.url }}{{ page.image }}">
<meta property="og:image:width" content="1200"><meta property="og:image:height" content="630">

<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Libro: GeoGebra en el Aula — Aplicaciones Matemáticas">
<meta name="twitter:description" content="Módulos de geometría, álgebra, estadística, análisis y 3D. Con curso Udemy gratuito.">
<meta name="twitter:image" content="{{ site.url }}{{ page.image }}">

<!-- ✅ JSON-LD (Book + Offer) -->
<script type="application/ld+json">
{
  "@context":"https://schema.org",
  "@type":"Book",
  "name":"GeoGebra en el Aula. Aplicaciones Matemáticas aplicadas al aula con GeoGebra",
  "author":[{"@type":"Person","name":"Manuel Castillo-Cara","url":"https://www.manuelcastillo.eu/"},{"@type":"Person","name":"María Trinidad Castillo Cara"}],
  "description":"Libro educativo para el uso práctico de GeoGebra en el aula. Incluye módulos sobre geometría, álgebra, estadística, análisis y geometría 3D, además de recursos descargables y acceso a curso online.",
  "image":"{{ site.url }}{{ page.image }}",
  "url":"{{ site.url }}{{ page.permalink }}",
  "publisher":{"@type":"Organization","name":"Autoedición"},
  "inLanguage":"es",
  "offers":{
    "@type":"Offer",
    "price":"20.00",
    "priceCurrency":"EUR",
    "availability":"https://schema.org/InStock",
    "url":"{{ site.url }}{{ page.permalink }}"
  }
}
</script>

<!-- 🎨 Estilos de la página del libro -->
<style>
  .page__meta, .page__meta-title, .page__taxonomy, .page__date{ display:none !important; }
  .page__content .book-wrap{max-width:1000px;margin:0 auto;color:#1f2937}
  .page__content .gg-hero{display:flex;gap:1.4rem;align-items:center;flex-wrap:wrap;justify-content:center;background:linear-gradient(135deg,#0f3d8a,#1d4ed8 55%,#6d28d9);color:#fff;border-radius:16px;padding:1.4rem;margin:.6rem 0 1rem;box-shadow:0 10px 28px rgba(15,61,138,.22)}
  .page__content .gg-hero img{width:190px;border-radius:8px;box-shadow:0 10px 26px rgba(0,0,0,.35);background:#fff;margin:0}
  .page__content .gg-hero > div{flex:1 1 260px;text-align:center}
  .page__content .gg-hero h1{color:#fff;font-size:1.75rem;margin:.1rem 0 .2rem}
  .page__content .gg-hero p{margin:.3rem 0;font-size:.93rem}
  .page__content .gg-kicker{font-size:.76rem !important;font-weight:800;letter-spacing:.07em;text-transform:uppercase;color:#fde68a}
  .page__content .gg-authors{font-size:.82rem !important;opacity:.85}
  .page__content .gg-actions{display:flex;gap:.6rem;justify-content:center;flex-wrap:wrap;margin-top:.9rem}
  .page__content a.gg-btn{display:inline-block;padding:.65em 1.25em;border-radius:10px;font-weight:800;text-decoration:none;font-size:.95rem;background:#2563eb;color:#fff;border:2px solid #2563eb}
  .page__content a.gg-btn:hover{background:#1d4ed8;color:#fff}
  .page__content a.gg-btn--gold{background:#fbbf24;border-color:#fbbf24;color:#1f2937}
  .page__content a.gg-btn--gold:hover{background:#f59e0b;color:#1f2937}
  .page__content a.gg-btn--white{background:transparent;border-color:rgba(255,255,255,.7)}
  .page__content .gg-chips{display:flex;flex-wrap:wrap;justify-content:center;gap:.45rem;margin:0 0 1rem}
  .page__content .gg-chips span{padding:.2rem .85rem;border-radius:999px;background:#e0ecff;color:#0f3d8a;font-size:.82rem;font-weight:800}
  .page__content .gg-sec{background:#fff;border:1px solid #dbe3ee;border-radius:14px;padding:1.1rem 1.2rem;margin-bottom:1rem;box-shadow:0 2px 10px rgba(0,0,0,.04)}
  .page__content .gg-sec h2{margin:0 0 .7rem;font-size:1.2rem;color:#16294d;border-left:5px solid #1565c0;padding-left:.6rem;border-bottom:0}
  .page__content .gg-sec p, .page__content .gg-sec li{font-size:.92rem}
  .page__content .gg-free{background:linear-gradient(180deg,#fff8e1,#fff);border-color:#fcd34d;text-align:center}
  .page__content .gg-free h2{display:inline-block}
  .page__content .gg-thumbs{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.7rem;margin:.6rem 0 1rem}
  .page__content .gg-thumbs img{width:100%;border:1px solid #dbe3ee;border-radius:8px;margin:0;box-shadow:0 4px 12px rgba(0,0,0,.08)}
  .page__content .gg-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:.7rem}
  .page__content .gg-grid div{background:#f5f8ff;border:1px solid #dbe3ee;border-radius:10px;padding:.7rem .85rem;font-size:.87rem}
  .page__content .gg-grid strong{display:block;color:#0f3d8a;margin-bottom:.15rem}
  .page__content .video-wrap{aspect-ratio:16/9;background:#000;border-radius:12px;overflow:hidden}
  .page__content .video-player{width:100%;height:100%;display:block}
  .page__content .gg-buy{text-align:center;border:2px solid #2563eb;background:linear-gradient(180deg,#f5f8ff,#fff)}
  .page__content .gg-buy h2{display:inline-block}
  .page__content .gg-price{font-size:2.1rem;font-weight:900;color:#0b3e99;margin:.1rem 0 .4rem}
  .page__content .gg-buy ul{display:inline-block;text-align:left;margin:.2rem 0 1rem}
  .page__content #paypal-container-UX7UBGJ8TCPTW{max-width:360px;margin:.6rem auto}
  @media (max-width:720px){ .page__content .gg-grid{grid-template-columns:1fr} .page__content .gg-thumbs{gap:.35rem} }
</style>

<div class="book-wrap">

  <section class="gg-hero">
    <img src="/images/geogebra-portada.jpg" alt="Portada del libro GeoGebra en el Aula">
    <div>
      <p class="gg-kicker">Libro en PDF para profesorado de Matemáticas</p>
      <h1>GeoGebra en el Aula</h1>
      <p>Actividades paso a paso para crear construcciones dinámicas y llevarlas a clase, desde el tercer ciclo de Primaria hasta Bachillerato.</p>
      <p class="gg-authors">Manuel Castillo-Cara · María Trinidad Castillo Cara</p>
      <div class="gg-actions">
        <a class="gg-btn gg-btn--gold" href="/files/GeoGebra-en-el-Aula-muestra.pdf" download>⬇ Descargar capítulo gratis</a>
        <a class="gg-btn gg-btn--white" href="#comprar">Comprar por 20 €</a>
      </div>
    </div>
  </section>

  <div class="gg-chips"><span>6 módulos</span><span>330 páginas</span><span>Vídeos y archivos GeoGebra</span><span>Curso en Udemy incluido</span></div>

  <section class="gg-sec gg-free" id="muestra">
    <h2>Pruébalo antes de comprar</h2>
    <p>Descarga el <strong>capítulo 3 completo, «Movimientos en el plano»</strong>: traslaciones, giros, simetrías, frisos y mosaicos de la Alhambra. Incluye la portada y los índices del libro. Sin registro.</p>
    <div class="gg-thumbs">
      <a href="/files/GeoGebra-en-el-Aula-muestra.pdf" target="_blank" rel="noopener"><img src="/images/geogebra-muestra-1.jpg" alt="Página de muestra: simetrías y mosaicos" loading="lazy"></a>
      <a href="/files/GeoGebra-en-el-Aula-muestra.pdf" target="_blank" rel="noopener"><img src="/images/geogebra-muestra-2.jpg" alt="Página de muestra: mosaico de lagartos" loading="lazy"></a>
      <a href="/files/GeoGebra-en-el-Aula-muestra.pdf" target="_blank" rel="noopener"><img src="/images/geogebra-muestra-3.jpg" alt="Página de muestra: mosaicos de la Alhambra" loading="lazy"></a>
    </div>
    <a class="gg-btn" href="/files/GeoGebra-en-el-Aula-muestra.pdf" download>⬇ Descargar muestra gratuita (PDF, 1 MB)</a>
  </section>

  <section class="gg-sec" id="resumen">
    <h2>Qué vas a poder hacer en clase</h2>
    <div class="gg-grid">
      <div><strong>Hacer visibles las matemáticas</strong>Construcciones que el alumnado manipula en tiempo real para descubrir relaciones y propiedades.</div>
      <div><strong>Preparar actividades de todo el temario</strong>Geometría, estadística y probabilidad, álgebra, análisis y geometría 3D.</div>
      <div><strong>Crear tus propios materiales</strong>Deslizadores, herramientas propias y exportación de las construcciones a la web.</div>
      <div><strong>Planificar por curso</strong>Apéndice con recursos organizados de 1.º ESO a 2.º Bachillerato y sesiones de GeoGebra.</div>
    </div>
  </section>

  <section class="gg-sec" id="contenidos">
    <h2>Contenidos del libro</h2>
    <ol class="mods">
      <li><strong>Iniciación a GeoGebra</strong><span>Instalación, interfaz, herramientas, propiedades de los objetos, guardar y exportar.</span></li>
      <li><strong>Geometría plana</strong><span>Movimientos en el plano, frisos y mosaicos, perímetros y áreas, trigonometría.</span></li>
      <li><strong>Estadística y Probabilidad</strong><span>Hoja de cálculo, análisis de una y dos variables, probabilidad y ley de los grandes números.</span></li>
      <li><strong>Álgebra</strong><span>Cálculo simbólico (CAS), polinomios, ecuaciones y sistemas, inecuaciones, límites, derivadas e integrales.</span></li>
      <li><strong>Análisis</strong><span>Funciones con deslizadores, funciones elementales, derivadas y áreas.</span></li>
      <li><strong>Geometría espacial (3D)</strong><span>Vista 3D, poliedros, cuerpos de revolución, rectas y planos en el espacio.</span></li>
    </ol>
  </section>

  <section class="gg-sec">
    <h2>Vídeo de presentación</h2>
    <div class="video-wrap">
      <video class="video-player" controls preload="metadata" playsinline poster="{{ page.image }}">
        <source src="{{ base_path }}/video/videoPromocional-Geogebra.mp4" type="video/mp4">
        Tu navegador no soporta la reproducción de vídeo MP4.
      </video>
    </div>
  </section>

  <section class="gg-sec">
    <h2>¿Es para ti?</h2>
    <div class="gg-grid">
      <div><strong>Para quién</strong>Profesorado de Matemáticas del tercer ciclo de Primaria, Secundaria y Bachillerato, y cualquier persona interesada en aprender con GeoGebra.</div>
      <div><strong>Qué necesitas</strong>Informática a nivel usuario, conceptos fundamentales de Matemáticas y GeoGebra, que es gratuito.</div>
    </div>
  </section>

  <section class="gg-sec gg-buy" id="comprar">
    <h2>Consigue el libro completo</h2>
    <div class="gg-price">20 €</div>
    <ul>
      <li>📕 Libro en PDF</li>
      <li>🎥 Vídeos tutoriales</li>
      <li>📂 Archivos fuente de GeoGebra</li>
      <li>🎓 Acceso gratuito al <a href="https://www.udemy.com/course/matematicas-geogebra/?couponCode=DIC_2026" target="_blank" rel="noopener">curso en Udemy</a></li>
    </ul>
    <p>Puedes comprarlo con PayPal o escribirme si prefieres otra forma de pago.</p>
    <div id="paypal-container-UX7UBGJ8TCPTW"></div>
    <a class="gg-btn" href="mailto:manwest.c@gmail.com">📩 Solicitar información</a>
  </section>

  <script
  src="https://www.paypal.com/sdk/js?client-id=BAAFLtzEbhR-v2Nk6YVEdhvWJzPrGcmQm4dOmmv6DDKyXomXKpToxESEA_da2HErs94WB2HVZrH396-SUg&components=hosted-buttons&disable-funding=venmo&currency=EUR">
  </script>
  <script>
    paypal.HostedButtons({
      hostedButtonId: "UX7UBGJ8TCPTW",
    }).render("#paypal-container-UX7UBGJ8TCPTW")
  </script>
</div>
