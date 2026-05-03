[almora_smp_website.html](https://github.com/user-attachments/files/27321738/almora_smp_website.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Almora SMP</title>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
    font-family:'Press Start 2P', cursive;
    background: radial-gradient(circle at top, #1e3c72, #0f2027);
    color:white;
    overflow-x:hidden;
}

/* NAVBAR */
nav{
    display:flex;
    justify-content:space-between;
    padding:20px 40px;
    background:rgba(0,0,0,0.6);
    position:sticky;
    top:0;
    backdrop-filter:blur(10px);
}
nav a{
    color:white;
    text-decoration:none;
    margin:0 10px;
    transition:0.3s;
}
nav a:hover{color:#00e676}

/* HERO */
.hero{
    text-align:center;
    padding:100px 20px;
    animation:fadeIn 2s ease;
}
.hero h1{
    font-size:42px;
    text-shadow:0 0 20px #00ff99;
    animation:glow 2s infinite alternate;
}
.ip-box{
    margin-top:20px;
    display:inline-block;
    padding:15px 25px;
    background:#111;
    border-radius:12px;
    cursor:pointer;
    transition:0.3s;
}
.ip-box:hover{transform:scale(1.05)}

.button{
    margin-top:30px;
    display:inline-block;
    padding:15px 30px;
    background:#00c853;
    border-radius:12px;
    text-decoration:none;
    color:white;
    transition:0.3s;
}
.button:hover{
    transform:scale(1.1);
    background:#00e676;
}

/* FEATURES */
section{
    padding:80px 20px;
    text-align:center;
}
.features{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:25px;
    margin-top:40px;
}
.card{
    background:rgba(0,0,0,0.6);
    padding:30px;
    border-radius:20px;
    transition:0.4s;
    position:relative;
    overflow:hidden;
}
.card::before{
    content:"";
    position:absolute;
    width:200%;
    height:200%;
    background:linear-gradient(45deg, transparent, #00ff99, transparent);
    top:-100%;left:-100%;
    transform:rotate(25deg);
    opacity:0;
    transition:0.5s;
}
.card:hover::before{opacity:0.2;top:0;left:0}
.card:hover{
    transform:translateY(-10px) scale(1.05);
}

/* FOOTER */
footer{
    padding:30px;
    background:#000;
    text-align:center;
}

/* ANIMATIONS */
@keyframes fadeIn{
    from{opacity:0;transform:translateY(20px)}
    to{opacity:1;transform:translateY(0)}
}
@keyframes glow{
    from{text-shadow:0 0 10px #00ff99}
    to{text-shadow:0 0 30px #00ff99}
}

/* PARTICLES */
.particles{
    position:fixed;
    width:100%;height:100%;
    top:0;left:0;
    z-index:-1;
}
.dot{
    position:absolute;
    width:3px;height:3px;
    background:white;
    opacity:0.5;
    animation:move 10s linear infinite;
}
@keyframes move{
    from{transform:translateY(0)}
    to{transform:translateY(-100vh)}
}
</style>
</head>
<body>

<div class="particles" id="particles"></div>

<nav>
    <div>Almora SMP</div>
    <div>
        <a href="#">Главная</a>
        <a href="#features">Особенности</a>
        <a href="#join">Как зайти</a>
    </div>
</nav>

<div class="hero">
    <h1>Almora SMP</h1>
    <div class="ip-box" onclick="copyIP()">IP: almorasmp.falix.gg</div>
    <br>
    <a href="#join" class="button">Начать играть</a>
</div>

<section id="features">
    <h2>Особенности сервера</h2>
    <div class="features">
        <div class="card">🔥 Ванильный SMP</div>
        <div class="card">👥 Активное комьюнити</div>
        <div class="card">⚔️ PvP</div>
        <div class="card">🌍 Большой мир</div>
    </div>
</section>

<section id="join">
    <h2>Как зайти</h2>
    <p style="margin-top:20px;line-height:2">
        1. Открой Minecraft<br>
        2. Сетевая игра<br>
        3. Введи IP: <b>almorasmp.falix.gg</b>
    </p>
</section>

<footer>
    © 2026 Almora SMP
</footer>

<script>
// COPY IP
function copyIP(){
    navigator.clipboard.writeText("almorasmp.falix.gg");
    alert("IP скопирован!");
}

// PARTICLES
const container = document.getElementById('particles');
for(let i=0;i<80;i++){
    const dot=document.createElement('div');
    dot.classList.add('dot');
    dot.style.left=Math.random()*100+'%';
    dot.style.top=Math.random()*100+'%';
    dot.style.animationDuration=(5+Math.random()*10)+'s';
    container.appendChild(dot);
}
</script>

</body>
</html>
