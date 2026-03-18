<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>METALES EL SEGRE</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    *{margin:0;padding:0;box-sizing:border-box}
    body{font-family:'Poppins',sans-serif;color:#222;background:#fff}

    header{background:#0f172a;color:#fff;padding:20px 40px;display:flex;justify-content:space-between;align-items:center}
    header h1{font-size:22px}

    nav a{color:#fff;margin-left:20px;text-decoration:none;font-weight:500}

    .hero{height:90vh;background:url('https://images.unsplash.com/photo-1581091215367-59ab6b1f4c8f') center/cover no-repeat;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;color:#fff;padding:20px}
    .hero h2{font-size:48px;margin-bottom:15px}
    .hero p{font-size:20px;margin-bottom:25px}
    .hero a{background:#22c55e;color:#fff;padding:14px 30px;border-radius:30px;text-decoration:none;font-weight:600}

    section{padding:80px 20px;max-width:1100px;margin:auto}

    .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
    .card{background:#f1f5f9;padding:25px;border-radius:15px;box-shadow:0 5px 15px rgba(0,0,0,0.05)}

    .about{text-align:center}
    .about p{margin:10px 0}

    .contact{background:#0f172a;color:#fff;border-radius:20px}
    .contact p{margin:10px 0}

    form{display:flex;flex-direction:column;margin-top:20px}
    input,textarea{padding:12px;margin:10px 0;border-radius:8px;border:none}
    button{padding:14px;background:#22c55e;color:#fff;border:none;border-radius:8px;font-size:16px;cursor:pointer}

    iframe{width:100%;height:300px;border:0;margin-top:20px;border-radius:10px}

    .whatsapp{position:fixed;bottom:20px;right:20px;background:#25D366;color:white;padding:15px 20px;border-radius:50px;text-decoration:none;font-weight:bold;box-shadow:0 5px 15px rgba(0,0,0,0.2)}

    footer{background:#020617;color:#fff;text-align:center;padding:20px;margin-top:40px}
  </style>
</head>
<body>

<header>
  <h1>METALES EL SEGRE</h1>
  <nav>
    <a href="#">Inicio</a>
    <a href="#servicios">Servicios</a>
    <a href="#sobre">Sobre nosotros</a>
    <a href="#contacto">Contacto</a>
  </nav>
</header>

<section class="hero">
  <h2>Los mejores servicios de chatarra en Lleida</h2>
  <p>Compra y venta de metales con servicio rápido y profesional</p>
  <a href="#contacto">Contactar ahora</a>
</section>

<section id="servicios">
  <h2 style="text-align:center;margin-bottom:40px">Servicios</h2>
  <div class="services">
    <div class="card">✔ Compra y venta de chatarra y metales</div>
    <div class="card">✔ Servicio de contenedores</div>
    <div class="card">✔ Recogidas a domicilio</div>
  </div>
</section>

<section id="sobre" class="about">
  <h2>Sobre nosotros</h2>
  <p>Soy Alejandro y llevo 5 años con esta empresa ofreciendo servicios profesionales en el sector del metal.</p>
  <p>También disponemos de máquinas de refrescos y máquinas de café.</p>
  <p><strong>No solo ofrecemos un servicio, ofrecemos una solución adaptada a lo que realmente necesitas.</strong></p>
</section>

<section id="contacto" class="contact">
  <h2>Contacto</h2>
  <p>📞 643 23 38 32</p>
  <p>📍 Carrer la Fornal, 86, 25191 Lleida</p>

  <form>
    <input type="text" placeholder="Tu nombre" required>
    <input type="email" placeholder="Tu email" required>
    <textarea placeholder="Tu mensaje" rows="5" required></textarea>
    <button type="submit">Enviar mensaje</button>
  </form>

  <iframe src="https://maps.google.com/maps?q=Carrer%20la%20Fornal%2086%20Lleida&t=&z=13&ie=UTF8&iwloc=&output=embed"></iframe>
</section>

<a class="whatsapp" href="https://wa.me/34643233832" target="_blank">WhatsApp</a>

<footer>
  <p>© 2026 METALES EL SEGRE - Todos los derechos reservados</p>
</footer>

</body>
</html>

