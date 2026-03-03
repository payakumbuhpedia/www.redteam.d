<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kenzodistaananta | Elite Cyber</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>

:root{
--bg:#05070d;
--card:#0f141c;
--neon:#00ffcc;
--neon2:#00c3ff;
--text:#ffffff;
--muted:#8b949e;
}

*{margin:0;padding:0;box-sizing:border-box;}

body{
font-family:'Inter',sans-serif;
background:var(--bg);
color:var(--text);
overflow-x:hidden;
}

/* MATRIX CANVAS */
canvas{
position:fixed;
top:0;
left:0;
z-index:-1;
}

/* NAVBAR */

header{
position:fixed;
width:100%;
backdrop-filter:blur(10px);
background:rgba(5,7,13,0.6);
border-bottom:1px solid rgba(0,255,204,0.1);
z-index:999;
}

.nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 20px;
max-width:1200px;
margin:auto;
}

.logo{
font-family:'Orbitron',sans-serif;
color:var(--neon);
font-size:1.1rem;
letter-spacing:2px;
}

.menu{
display:flex;
gap:25px;
}

.menu a{
color:var(--muted);
font-size:.9rem;
transition:.3s;
}

.menu a:hover{
color:var(--neon);
text-shadow:0 0 10px var(--neon);
}

.hamburger{
display:none;
font-size:1.4rem;
cursor:pointer;
}

@media(max-width:768px){
.menu{
position:absolute;
top:65px;
left:0;
width:100%;
background:var(--card);
flex-direction:column;
text-align:center;
padding:20px 0;
display:none;
}
.menu.active{display:flex;}
.hamburger{display:block;}
}

/* HERO */

.hero{
padding-top:130px;
text-align:center;
padding-bottom:100px;
}

.hero h1{
font-family:'Orbitron',sans-serif;
font-size:2.7rem;
background:linear-gradient(90deg,var(--neon),var(--neon2));
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
animation:glow 3s infinite alternate;
}

@keyframes glow{
from{text-shadow:0 0 10px var(--neon);}
to{text-shadow:0 0 25px var(--neon2);}
}

.hero p{
margin-top:15px;
color:var(--muted);
}

/* CARDS */

.container{
max-width:1200px;
margin:auto;
padding:0 20px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:30px;
margin-top:40px;
}

.card{
background:rgba(255,255,255,0.03);
border:1px solid rgba(0,255,204,0.1);
padding:25px;
border-radius:15px;
backdrop-filter:blur(8px);
transition:.4s;
}

.card:hover{
transform:translateY(-12px);
box-shadow:0 0 40px rgba(0,255,204,0.2);
}

.card h3{
color:var(--neon);
margin-bottom:10px;
}

.card p{
font-size:.9rem;
color:var(--muted);
}

/* TERMINAL SECTION */

.terminal{
margin-top:70px;
background:#000;
padding:20px;
border-radius:10px;
font-family:monospace;
color:var(--neon);
font-size:.85rem;
box-shadow:0 0 20px rgba(0,255,204,0.3);
}

footer{
margin-top:100px;
padding:30px;
text-align:center;
font-size:.8rem;
color:var(--muted);
border-top:1px solid rgba(0,255,204,0.1);
}

/* MOBILE TEXT */

@media(max-width:480px){
.hero h1{font-size:1.8rem;}
.hero p{font-size:.85rem;}
}

</style>
</head>

<body>

<canvas id="matrix"></canvas>

<header>
<div class="nav">
<div class="logo">KENZODISTAA</div>

<div class="hamburger" onclick="toggleMenu()">
<i class="fas fa-bars"></i>
</div>

<div class="menu" id="menu">
<a href="#">Home</a>
<a href="#">Articles</a>
<a href="#">Labs</a>
<a href="#">Tools</a>
</div>
</div>
</header>

<section class="hero">
<h1>ELITE CYBER DEFENSE</h1>
<p>Ethical Hacking • Red Team • Digital Security</p>
</section>

<section class="container">

<div class="grid">

<div class="card">
<h3>Web Exploitation</h3>
<p>Analisa celah keamanan & bangun pertahanan web modern.</p>
</div>

<div class="card">
<h3>Red Teaming</h3>
<p>Simulasi serangan untuk meningkatkan keamanan sistem.</p>
</div>

<div class="card">
<h3>Reverse Engineering</h3>
<p>Analisis malware & threat intelligence secara etis.</p>
</div>

</div>

<div class="terminal">
$ whoami <br>
kenzodistaananta <br><br>
$ status <br>
Active • Learning • Securing Systems
</div>

</section>

<footer>
© 2026 kenzodistaananta — Authorized Testing Only
</footer>

<script>

/* MOBILE MENU */
function toggleMenu(){
document.getElementById("menu").classList.toggle("active");
}

/* MATRIX EFFECT */
const canvas = document.getElementById("matrix");
const ctx = canvas.getContext("2d");

canvas.height = window.innerHeight;
canvas.width = window.innerWidth;

const letters = "01";
const fontSize = 14;
const columns = canvas.width/fontSize;

const drops = [];

for(let x=0;x<columns;x++)
drops[x]=1;

function draw(){
ctx.fillStyle="rgba(5,7,13,0.05)";
ctx.fillRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="#00ffcc";
ctx.font=fontSize+"px monospace";

for(let i=0;i<drops.length;i++){
const text=letters[Math.floor(Math.random()*letters.length)];
ctx.fillText(text,i*fontSize,drops[i]*fontSize);

if(drops[i]*fontSize>canvas.height && Math.random()>0.975)
drops[i]=0;

drops[i]++;
}
}

setInterval(draw,33);

</script>

</body>
</html>
