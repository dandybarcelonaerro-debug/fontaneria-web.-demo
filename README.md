<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Fontanería Rápida 24H - Servicio profesional de fontanería en Madrid. Reparación de fugas, desatascos e instalaciones. Disponible 24 horas.">
<meta name="theme-color" content="#0077b6">
<title>Fontanería Rápida 24H - Servicio Profesional de Fontanería en Madrid</title>

<style>
/* Reset y estilos base */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif;
    background: #f4f7fa;
    color: #222;
    line-height: 1.6;
}

/* Skip to main content link para accesibilidad */
.skip-to-main {
    position: absolute;
    top: -40px;
    left: 0;
    background: #0077b6;
    color: white;
    padding: 8px 16px;
    text-decoration: none;
    z-index: 100;
}

.skip-to-main:focus {
    top: 0;
}

/* Header */
header {
    background: #0077b6;
    color: white;
    text-align: center;
    padding: 60px 20px;
}

header h1 {
    font-size: clamp(1.75rem, 5vw, 3rem);
    margin-bottom: 15px;
    color: white;
}

header p {
    font-size: 1.125rem;
    color: rgba(255, 255, 255, 0.95);
    margin-bottom: 25px;
}

/* Botones */
.btn {
    display: inline-block;
    padding: 14px 28px;
    background: #00b4d8;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    font-weight: 600;
    font-size: 1rem;
    border: 2px solid transparent;
    transition: all 0.3s ease;
    cursor: pointer;
}

.btn:hover,
.btn:focus {
    background: #0096c7;
    outline: 2px solid white;
    outline-offset: 2px;
}

.btn:active {
    transform: scale(0.98);
}

/* Container */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 50px 20px;
}

/* Títulos de sección */
.titulo-seccion {
    text-align: center;
    margin-bottom: 40px;
    color: #023e8a;
    font-size: clamp(1.5rem, 4vw, 2rem);
}

/* Servicios */
.servicios {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.card:hover,
.card:focus-within {
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
    transform: translateY(-2px);
}

.card h3 {
    color: #0077b6;
    margin-bottom: 10px;
    font-size: 1.25rem;
}

.card p {
    color: #555;
    font-size: 0.95rem;
}

/* Contacto */
.contacto {
    background: white;
    padding: 35px;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    text-align: center;
}

.contacto h2 {
    margin-bottom: 20px;
    color: #023e8a;
    font-size: 1.75rem;
}

.contacto-item {
    margin: 15px 0;
    font-size: 1.05rem;
}

.contacto-item a {
    color: #0077b6;
    text-decoration: none;
    font-weight: 600;
}

.contacto-item a:hover,
.contacto-item a:focus {
    text-decoration: underline;
    outline: 2px solid #0077b6;
    outline-offset: 2px;
}

/* Footer */
footer {
    background: #023e8a;
    color: white;
    text-align: center;
    padding: 25px 20px;
    margin-top: 50px;
    font-size: 0.95rem;
}

/* Responsive */
@media (max-width: 768px) {
    header {
        padding: 40px 20px;
    }
    
    .container {
        padding: 30px 15px;
    }
}

/* Reduced motion para usuarios que lo prefieren */
@media (prefers-reduced-motion: reduce) {
    * {
        animation: none !important;
        transition: none !important;
    }
    
    html {
        scroll-behavior: auto;
    }
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
    body {
        background: #1a1a1a;
        color: #e0e0e0;
    }
    
    .card,
    .contacto {
        background: #2a2a2a;
        color: #e0e0e0;
    }
    
    .card p {
        color: #b0b0b0;
    }
}
</style>

</head>
<body>

<!-- Skip to main content link -->
<a href="#main-content" class="skip-to-main">Ir al contenido principal</a>

<header role="banner">
    <h1>🚰 Fontanería Rápida 24H</h1>
    <p>Especialistas en fugas, desatascos e instalaciones.</p>
    <a href="#contacto" class="btn">Solicitar Presupuesto</a>
</header>

<main id="main-content">

    <section class="container" aria-labelledby="servicios-titulo">
        <h2 id="servicios-titulo" class="titulo-seccion">Nuestros Servicios</h2>
        <div class="servicios" role="list">
            <article class="card" role="listitem">
                <h3>🔧 Reparación de Fugas</h3>
                <p>Solucionamos fugas de agua en viviendas, oficinas y locales comerciales.</p>
            </article>

            <article class="card" role="listitem">
                <h3>🚿 Desatascos</h3>
                <p>Desatascos rápidos de fregaderos, duchas, baños y tuberías generales.</p>
            </article>

            <article class="card" role="listitem">
                <h3>🏠 Instalaciones</h3>
                <p>Instalación de grifos, sanitarios, termos eléctricos y sistemas de agua.</p>
            </article>
        </div>
    </section>

    <section id="contacto" class="container" aria-labelledby="contacto-titulo">
        <div class="contacto">
            <h2 id="contacto-titulo">Contacto</h2>

            <div class="contacto-item">
                <strong>📞 Teléfono:</strong><br>
                <a href="tel:+34600123456">600 000 000</a>
            </div>

            <div class="contacto-item">
                <strong>📧 Email:</strong><br>
                <a href="mailto:info@fontaneriarapida.com">info@fontaneriarapida.com</a>
            </div>

            <div class="contacto-item">
                <strong>📍 Ubicación:</strong><br>
                Madrid, España
            </div>

            <a href="https://wa.me/34600123456" class="btn" target="_blank" rel="noopener noreferrer">Contactar por WhatsApp</a>
        </div>
    </section>

</main>

<footer role="contentinfo">
    <p>&copy; 2026 Fontanería Rápida 24H · Servicio profesional de fontanería</p>
</footer>

</body>
</html>
