# Auto-grow
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Auto Grow - Smart Plant Watering Machine</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins', sans-serif;
}

body{
background:linear-gradient(135deg,#e8f5e9,#ffffff);
color:#333;
overflow-x:hidden;
}

/* ===== Header ===== */
header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 80px;
background:rgba(255,255,255,0.7);
backdrop-filter:blur(10px);
position:sticky;
top:0;
z-index:100;
}

header h1{
color:#2e7d32;
font-weight:700;
}

nav a{
margin:0 15px;
text-decoration:none;
color:#333;
font-weight:500;
transition:0.3s;
}

nav a:hover{
color:#2e7d32;
}

.btn{
padding:10px 25px;
background:#2e7d32;
color:white;
border:none;
border-radius:30px;
cursor:pointer;
transition:0.3s;
}

.btn:hover{
transform:scale(1.05);
background:#1b5e20;
}

/* ===== Hero ===== */
.hero{
display:flex;
align-items:center;
justify-content:space-between;
padding:100px 80px;
}

.hero-text{
max-width:550px;
animation:fadeIn 1.5s ease;
}

.hero-text h2{
font-size:48px;
margin-bottom:20px;
}

.hero-text p{
margin-bottom:25px;
color:#555;
font-size:18px;
}

.hero img{
width:500px;
border-radius:25px;
box-shadow:0 30px 60px rgba(0,0,0,0.2);
animation:float 4s ease-in-out infinite;
}

/* ===== Dashboard ===== */
.dashboard{
margin:80px auto;
width:85%;
padding:50px;
border-radius:25px;
background:rgba(255,255,255,0.8);
backdrop-filter:blur(15px);
box-shadow:0 20px 40px rgba(0,0,0,0.1);
text-align:center;
}

.dashboard h2{
font-size:32px;
margin-bottom:30px;
}

.cards{
display:flex;
justify-content:space-around;
flex-wrap:wrap;
gap:20px;
}

.card{
flex:1;
min-width:220px;
padding:30px;
border-radius:20px;
background:#f1f8e9;
transition:0.3s;
}

.card:hover{
transform:translateY(-10px);
}

.value{
font-size:32px;
font-weight:700;
margin-top:10px;
}

.controls{
margin-top:40px;
}

.controls button{
margin:10px;
padding:12px 30px;
border:none;
border-radius:30px;
cursor:pointer;
color:white;
font-weight:600;
transition:0.3s;
}

.on{ background:#2e7d32; }
.off{ background:#c62828; }
.auto{ background:#1565c0; }

.controls button:hover{
transform:scale(1.1);
}

.status{
margin-top:20px;
font-weight:600;
color:#2e7d32;
}

/* ===== Footer ===== */
footer{
text-align:center;
padding:30px;
color:#666;
}

/* Animations */
@keyframes fadeIn{
from{opacity:0; transform:translateY(30px);}
to{opacity:1; transform:translateY(0);}
}

@keyframes float{
0%{transform:translateY(0);}
50%{transform:translateY(-15px);}
100%{transform:translateY(0);}
}

/* Responsive */
@media(max-width:900px){
.hero{
flex-direction:column;
text-align:center;
}
.hero img{
margin-top:40px;
width:90%;
}
header{
padding:20px;
}
}
</style>
</head>

<body>

<header>
<h1>🌿 Auto Grow</h1>
<nav>
<a href="#">Home</a>
<a href="#">Features</a>
<a href="#">About</a>
<a href="#">Contact</a>
<button class="btn">Get Started</button>
</nav>
</header>

<section class="hero">
<div class="hero-text">
<h2>Smart Plant Watering Machine</h2>
<p>Automated irrigation with real-time temperature & soil moisture monitoring for smarter plant care.</p>
<button class="btn">Explore Now</button>
</div>
<img src="plant.png" alt="Auto Grow System">
</section>

<section class="dashboard">
<h2>🌡 Live Smart Dashboard</h2>

<div class="cards">
<div class="card">
<h3>Temperature</h3>
<div class="value" id="temp">-- °C</div>
</div>

<div class="card">
<h3>Moisture</h3>
<div class="value" id="moisture">-- %</div>
</div>

<div class="card">
<h3>Pump Status</h3>
<div class="value" id="pumpStatus">OFF</div>
</div>
</div>

<div class="controls">
<button class="on" onclick="turnOn()">ON</button>
<button class="off" onclick="turnOff()">OFF</button>
<button class="auto" onclick="autoMode()">AUTO</button>
</div>

<div class="status" id="systemStatus">System Ready</div>
</section>

<footer>
© 2026 Auto Grow | Smart Plant Care Made Easy 🌱
</footer>

<script>
let pump=false;
let auto=false;

function randomData(){
let temp=(22+Math.random()*12).toFixed(1);
let moisture=(30+Math.random()*60).toFixed(0);

document.getElementById("temp").innerText=temp+" °C";
document.getElementById("moisture").innerText=moisture+" %";

if(auto){
pump = moisture < 40;
updatePump();
}
}

function updatePump(){
document.getElementById("pumpStatus").innerText=pump?"ON":"OFF";
}

function turnOn(){
auto=false;
pump=true;
updatePump();
document.getElementById("systemStatus").innerText="Pump Manually ON";
}

function turnOff(){
auto=false;
pump=false;
updatePump();
document.getElementById("systemStatus").innerText="Pump Manually OFF";
}

function autoMode(){
auto=true;
document.getElementById("systemStatus").innerText="AUTO Mode Activated";
}

setInterval(randomData,2000);
</script>

</body>
</html>
