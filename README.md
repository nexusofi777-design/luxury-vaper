<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luxury Vapers | Premium Vape Store</title>
<meta name="description" content="Luxury Vapers tienda de vapers premium. Mejores precios, variedad de sabores y domicilios rápidos.">
<meta name="keywords" content="vapers, vape, vape Colombia, vapers desechables">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}

body{
background:#040404;
color:white;
overflow-x:hidden;
}

/* humo más intenso */
.smoke{
position:fixed;
width:100%;
height:100%;
pointer-events:none;
z-index:0;
}

.smoke span{
position:absolute;
bottom:-150px;
width:200px;
height:200px;
background:radial-gradient(circle,rgba(255,255,255,0.25),transparent 70%);
animation:smoke 14s linear infinite;
filter:blur(30px);
}

@keyframes smoke{
0%{transform:translateY(0) scale(.7);opacity:.4}
50%{opacity:.2}
100%{transform:translateY(-1400px) scale(1.6);opacity:0}
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:22px 8%;
background:#000;
position:sticky;
top:0;
z-index:10;
border-bottom:1px solid #1a1a1a
}

.logo{
font-size:28px;
font-weight:700;
letter-spacing:3px;
background:linear-gradient(90deg,#00ffd5,#00a2ff);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent
}

nav a{
margin-left:25px;
text-decoration:none;
color:#ccc;
transition:.3s;
font-size:14px;
letter-spacing:1px
}

nav a:hover{
color:#00ffd5;
text-shadow:0 0 10px #00ffd5
}

.hero{
height:90vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:0 20px;
background:radial-gradient(circle at center,#111,#000);
position:relative;
z-index:1
}

.hero h1{
font-size:70px;
letter-spacing:4px;
margin-bottom:10px;
text-shadow:0 0 20px rgba(0,255,213,.5)
}

.hero p{
max-width:700px;
color:#aaa;
margin-bottom:35px
}

.btn{
background:#00ffd5;
color:#000;
padding:16px 36px;
border-radius:40px;
text-decoration:none;
font-weight:600;
transition:.3s;
box-shadow:0 0 15px rgba(0,255,213,.5)
}

.btn:hover{
transform:scale(1.15);
box-shadow:0 0 40px #00ffd5
}

.section{
padding:100px 10%;
text-align:center;
position:relative;
z-index:1
}

.section h2{
font-size:42px;
margin-bottom:10px;
text-shadow:0 0 15px rgba(0,255,213,.4)
}

.catalog{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
gap:45px;
margin-top:60px
}

.product{
background:#0a0a0a;
padding:25px;
border-radius:20px;
border:1px solid #1c1c1c;
transition:.35s
}

.product:hover{
transform:translateY(-15px) scale(1.05);
box-shadow:0 25px 80px rgba(0,255,213,.4);
border-color:#00ffd5
}

.product img{
width:100%;
border-radius:14px;
margin-bottom:15px;
transition:.4s
}

.product:hover img{transform:scale(1.08)}

.product h3{
font-size:20px;
margin-bottom:5px
}

.price{
color:#00ffd5;
font-size:19px;
font-weight:600;
margin:12px 0
}

.badge{
font-size:13px;
color:#888;
margin-bottom:10px
}

footer{
padding:40px;
text-align:center;
background:#000;
color:#777;
margin-top:80px
}

/* botones flotantes */
.whatsapp-float{
position:fixed;
bottom:25px;
right:25px;
background:#25D366;
color:white;
padding:16px 22px;
border-radius:50px;
text-decoration:none;
font-weight:600;
box-shadow:0 0 20px rgba(0,0,0,.4);
transition:.3s;
z-index:50
}

.whatsapp-float:hover{transform:scale(1.2)}

.facebook-float{
position:fixed;
bottom:90px;
right:25px;
background:#1877F2;
color:white;
padding:16px 22px;
border-radius:50px;
text-decoration:none;
font-weight:600;
box-shadow:0 0 20px rgba(0,0,0,.4);
transition:.3s;
z-index:50
}

.facebook-float:hover{transform:scale(1.2)}

</style>
</head>

<body>

<div class="smoke">
<span style="left:10%;animation-delay:0s"></span>
<span style="left:25%;animation-delay:3s"></span>
<span style="left:40%;animation-delay:6s"></span>
<span style="left:55%;animation-delay:2s"></span>
<span style="left:70%;animation-delay:5s"></span>
<span style="left:85%;animation-delay:1s"></span>
</div>

<header>
<div class="logo">LUXURY VAPERS</div>
<nav>
<a href="#inicio">Inicio</a>
<a href="#productos">Catálogo</a>
</nav>
</header>

<section class="hero" id="inicio">
<h1>PREMIUM VAPE STORE</h1>
<p>Vapers originales con los mejores precios del mercado. Variedad de sabores y entregas rápidas.</p>
<a class="btn" href="https://wa.me/573171127661?text=Hola%20quiero%20comprar%20un%20vaper">Comprar por WhatsApp</a>
</section>

<section class="section" id="productos">
<h2>Catálogo de Vapers</h2>

<div class="catalog">

<div class="product">
<img src="imagenes/frio-bar.jpg">
<h3>Frio Bar</h3>
<div class="badge">5.000 Puffs</div>
<div class="price">$18.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Frio%20Bar">Comprar</a>
</div>

<div class="product">
<img src="imagenes/lostmary.jpg">
<h3>Lost Mary</h3>
<div class="badge">5.000 Puffs</div>
<div class="price">$17.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Lost%20Mary">Comprar</a>
</div>

<div class="product">
<img src="imagenes/blue-razz.jpg">
<h3>Blue Razz</h3>
<div class="badge">5.000 Puffs</div>
<div class="price">$16.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Blue%20Razz">Comprar</a>
</div>

<div class="product">
<img src="imagenes/snoopy-smoke.jpg">
<h3>Snoopy Smoke</h3>
<div class="badge">15.000 Puffs</div>
<div class="price">$26.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Snoopy%20Smoke">Comprar</a>
</div>

<div class="product">
<img src="imagenes/elfvpr.jpg">
<h3>ELFVPR</h3>
<div class="badge">12.000 Puffs</div>
<div class="price">$26.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20ELFVPR">Comprar</a>
</div>

<div class="product">
<img src="imagenes/kilyambar.jpg">
<h3>Kilyambar</h3>
<div class="badge">30.000 Puffs</div>
<div class="price">$38.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Kilyambar">Comprar</a>
</div>

<div class="product">
<img src="imagenes/hookalits.jpg">
<h3>Hookalits</h3>
<div class="badge">35.000 Puffs</div>
<div class="price">$40.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Hookalits">Comprar</a>
</div>

<div class="product">
<img src="imagenes/airfurze.jpg">
<h3>Airfurze</h3>
<div class="badge">30.000 Puffs</div>
<div class="price">$42.000</div>
<a class="btn" href="https://wa.me/573171127661?text=Quiero%20Airfurze">Comprar</a>
</div>

</div>
</section>

<footer>
<p>© 2026 Luxury Vapers | Premium Vape Store</p>
</footer>

<a class="facebook-float" href="https://www.facebook.com/share/1AqBRa3rmv/?mibextid=wwXIfr" target="_blank">Facebook</a>
<a class="whatsapp-float" href="https://wa.me/573171127661" target="_blank">WhatsApp</a>

</body>
</html>

