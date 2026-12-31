HOK 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>H.O.K.sop - Oficial</title>

<style>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  background: #0b0912;
  color: white;
  font-family: Arial, sans-serif;
}
header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px;
  border-bottom: 1px solid #292235;
}
.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 22px;
  font-weight: bold;
}
.brand img {
  width: 48px;
  height: 48px;
  object-fit: contain;
}
.menu {
  background: #211a30;
  color: white;
  border: 1px solid #49365f;
  border-radius: 14px;
  padding: 12px 17px;
  font-size: 20px;
}
main {
  text-align: center;
  padding: 45px 22px;
}
.status {
  display: inline-block;
  background: #211b2b;
  border: 1px solid #40334e;
  padding: 12px 20px;
  border-radius: 30px;
  color: #c5a5ff;
}
h1 {
  font-size: 43px;
  line-height: 1.12;
  margin-top: 45px;
}
h1 span {
  color: #b995ff;
}
.description {
  color: #c6bfd0;
  font-size: 19px;
  line-height: 1.6;
  margin: 25px 0 35px;
}
.primary, .secondary {
  display: block;
  width: 100%;
  padding: 21px;
  margin-top: 15px;
  border-radius: 18px;
  font-size: 18px;
  font-weight: bold;
  text-decoration: none;
}
.primary {
  background: linear-gradient(110deg,#b99aff,#9870e9);
  color: #160e25;
}
.secondary {
  background: #1d1827;
  color: white;
  border: 1px solid #393047;
}
.info {
  margin-top: 50px;
  padding: 25px;
  background: #171221;
  border: 1px solid #332740;
  border-radius: 20px;
  text-align: left;
}
.info h2 {
  color: #c5a5ff;
}
footer {
  text-align: center;
  padding: 30px;
  color: #81788c;
}
#menuContent {
  display: none;
  padding: 15px;
  background: #171221;
  text-align: center;
}
#menuContent a {
  display: block;
  color: white;
  padding: 13px;
  text-decoration: none;
}
</style>
</head>

<body>

<header>
  <div class="brand">
    <img src="logo.png" alt="Logo H.O.K">
    H.O.K.sop
  </div>
  <button class="menu" onclick="toggleMenu()">☰</button>
</header>

<div id="menuContent">
  <a href="#inicio">Inicio</a>
  <a href="#informacion">Información</a>
  <a href="#contacto">Contacto</a>
</div>

<main id="inicio">

  <div class="status">● H.O.K.sop · Página oficial</div>

  <h1>
    Bienvenido a<br>
    <span>H.O.K.sop</span>
  </h1>

  <p class="description">
    Este es el espacio oficial de H.O.K.sop.
    Una identidad propia, un proyecto propio
    y un nuevo comienzo.
  </p>

  <a href="#informacion" class="primary">
    Entrar a H.O.K.sop →
  </a>

  <a href="#contacto" class="secondary">
    Conocer más
  </a>

  <section class="info" id="informacion">
    <h2>Sobre H.O.K.sop</h2>
    <p>
      Bienvenido a nuestra página oficial.
      Aquí encontrarás novedades e información
      sobre nuestro proyecto.
    </p>
  </section>

  <section class="info" id="contacto">
    <h2>Contacto</h2>
    <p>Próximamente más información.</p>
  </section>

</main>

<footer>
  © 2026 H.O.K.sop · Todos los derechos reservados.
</footer>

<script>
function toggleMenu() {
  const menu = document.getElementById("menuContent");
  menu.style.display =
    menu.style.display === "block" ? "none" : "block";
}
</script>

</body>
</html>


