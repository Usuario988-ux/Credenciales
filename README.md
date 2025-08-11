<!DOCTYPE html>
 <html lang="es">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tarjeta de Presentación - NewPath</title>
  <style>
   :root {
    --azul-oscuro: #1E3A8A;      /* Color principal */
    --verde-elegante: #2E8B57;     /* Toques verdes */
    --blanco: #FFFFFF;
    --gris-claro: #F5F5F5;
    --texto-oscuro: #333333;
   }
   body {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #f5f7fa 0%, #e4e8eb 100%);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
   }
   .tarjeta {
    background: var(--blanco);
    color: var(--texto-oscuro);
    border-radius: 12px;
    width: 340px;
    padding: 20px;
    text-align: center;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
    position: relative;
    overflow: hidden;
    display: grid;
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto 1fr auto;
    grid-template-areas:
     "logo"
     "foto"
     "info"
     "botones"
     "iso";
    gap: 10px;
   }
   /* Toques verdes en esquinas */
   .tarjeta::before {
    content: "";
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    background: linear-gradient(45deg, transparent 70%, rgba(46, 139, 87, 0.1) 100%);
    z-index: -1;
    border-radius: 16px;
   }
   /* Logo NewPath (izquierda) */
   .logo-newpath {
    grid-area: logo;
    width: 60px;
    height: 60px;
    object-fit: contain;
    text-align: left;
    margin: 0;
   }
   /* Foto cuadrada con marco */
   .foto-contenedor {
    grid-area: foto;
    display: flex;
    justify-content: center;
   }
   .foto {
    width: 90px;
    height: 90px;
    border: 4px solid var(--blanco);
    outline: 2px solid var(--verde-elegante);
    object-fit: cover;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    border-radius: 50%; /* Para hacerlo circular */
   }
   /* Texto principal */
   .info-texto {
    grid-area: info;
   }
   h1 {
    color: var(--azul-oscuro);
    margin: 5px 0;
    font-size: 22px;
    font-weight: 600;
   }
   p.subtitulo {
    color: #555;
    font-weight: 500;
    margin-bottom: 5px;
   }
   p.certificado {
    font-size: 12px;
    color: #666;
    margin-bottom: 5px;
   }
   /* Separador */
   .separador {
    border: 0;
    height: 1px;
    background: linear-gradient(to right, transparent, #CCC, transparent);
    margin: 10px 0;
   }
   /* Certificación ISO (esquina inferior derecha) */
   .iso-contenedor {
    grid-area: iso;
    justify-self: end;
    align-self: end;
   }
   .iso-img {
    width: 70px;
    opacity: 0.9;
   }
   /* Botones desplegables */
   .contenedor-botones {
    grid-area: botones;
    display: flex;
    flex-direction: column;
    gap: 5px;
   }
   .btn-contacto {
    background: var(--azul-oscuro);
    color: white;
    border: none;
    padding: 10px 12px;
    border-radius: 6px;
    cursor: pointer;
    width: 100%;
    text-align: left;
    font-size: 13px;
    transition: all 0.3s;
   }
   .btn-contacto:hover {
    background: #15397A;
   }
   .contenido-desplegable {
    display: none;
    padding: 8px;
    background: rgba(245, 245, 245, 0.7);
    border-radius: 4px;
    margin-top: 3px;
    text-align: left;
    font-size: 12px;
    backdrop-filter: blur(2px);
   }
  </style>
 </head>
 <body>
  <div class="tarjeta">
   <img src="LogoNP.png" alt="NewPath" class="logo-newpath">

   <div class="foto-contenedor">
    <img src="Vicente.JPG" alt="Vicente Espinoza" class="foto">
   </div>

   <div class="info-texto">
    <h1>Vicente Espinoza</h1>
    <p class="subtitulo">Ingeniero en servicio Técnico</p>
    <p class="certificado">Empresa certificada bajo la norma</p>
    <hr class="separador">
   </div>

   <div class="contenedor-botones">
    <button class="btn-contacto" onclick="toggleDesplegable('personal')">Contacto Personal ▼</button>
    <div id="personal" class="contenido-desplegable">
     <p>📞 +56 9 8765 4321</p>
     <p>✉️ vicente.espinoza@newpath.cl</p>
    </div>

    <button class="btn-contacto" onclick="toggleDesplegable('empresa')">Contacto Empresa ▼</button>
    <div id="empresa" class="contenido-desplegable">
     <p>📞 +56 2 2345 6789</p>
     <p>✉️ Contacto@newpath.cl</p>
    </div>

    <button class="btn-contacto" onclick="toggleDesplegable('jefatura')">Jefatura Directa ▼</button>
    <div id="jefatura" class="contenido-desplegable">
     <p>María González</p>
     <p>📞 +56 9 1234 5678</p>
     <p>✉️ benjamin.acuna@newpath.cl</p>
    </div>
   </div>

   <div class="iso-contenedor">
    <img src="LogoISO.png" alt="ISO 9001" class="iso-img">
   </div>
  </div>

  <script>
   function toggleDesplegable(id) {
    const contenido = document.getElementById(id);
    contenido.style.display = contenido.style.display === 'block' ? 'none' : 'block';
   }
  </script>
 </body>
 </html>
