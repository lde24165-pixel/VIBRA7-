
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VIBRA7 PRO</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#090817;color:white;
 font-family:Arial,sans-serif;
}
header{
 background:#17102d;padding:22px 16px;
 border-bottom:2px solid #873cff;
}
h1{color:#b77aff;margin:0}
header p{color:#aaa;font-size:13px}
main{padding:16px;max-width:650px;margin:auto}
h2{color:#c49aff}
.card{
 background:#19152d;border:1px solid #493078;
 border-radius:14px;padding:15px;margin:12px 0;
}
.games{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.game{
 background:#251b40;padding:15px 8px;
 border-radius:10px;text-align:center;
 border:1px solid #563b83;font-weight:bold;
}
button{
 background:#873cff;color:white;border:0;
 padding:12px;border-radius:9px;font-weight:bold;
 width:100%;margin-top:10px;
}
button:active{background:#6024b4}
small{color:#aaa}
nav{
 position:sticky;bottom:0;background:#17102d;
 display:flex;justify-content:space-around;
 padding:12px 3px;border-top:1px solid #493078;
}
nav a{color:#d4b5ff;text-decoration:none;font-size:12px}
.notice{color:#ffcf70;font-size:12px;line-height:1.5}
</style>
</head>
<body>
<header>
<h1>🤖 VIBRA7 PRO</h1>
<p>Plateforme de statistiques et d'estimations</p>
</header>
<main>
<div class="card">
<h2>Bienvenue sur VIBRA7 PRO</h2>
<p>Découvre nos 15 jeux et consulte leurs statistiques.</p>
<p class="notice">Les estimations ne garantissent aucun gain. Joue de manière responsable.</p>
</div>

<h2>🎮 Nos 15 jeux</h2>
<div class="games" id="games"></div>

<div class="card">
<h2>📊 Centre des statistiques</h2>
<p id="selected">Sélectionne un jeu pour continuer.</p>
<button onclick="showStats()">Consulter les statistiques</button>
<p id="result"></p>
</div>

<div class="card">
<h2>🔐 Centre d'accès</h2>
<p>Accès réservé aux membres autorisés.</p>
<button onclick="alert('Le système de vérification des dépôts sera configuré après connexion à un service officiel.')">Vérifier mon accès</button>
</div>

<div class="card">
<h2>👤 Mon profil</h2>
<p>Bienvenue dans ton espace membre.</p>
<p><small>Version 1.0 — VIBRA7 PRO</small></p>
</div>
</main>

<nav>
<a href="#">🏠 Accueil</a>
<a href="#games">🎮 Jeux</a>
<a href="#selected">📊 Stats</a>
<a href="#selected">👤 Profil</a>
</nav>

<script>
const names=[
"Lucky Jet","Aviatrix","RocketX","Speed & Cash",
"JetX","Spaceman","Aviator","Crash",
"Balloon","Rocket","Mines","Plinko",
"Dice","Keno","Wheel"
];
let chosen="";
const container=document.getElementById("games");
names.forEach(name=>{
 const item=document.createElement("div");
 item.className="game";
 item.textContent="🎯 "+name;
 item.onclick=()=>{
 chosen=name;
 document.getElementById("selected").textContent="Jeu sélectionné : "+name;
 document.getElementById("result").textContent="";
 };
 container.appendChild(item);
});
function showStats(){
 if(!chosen){
 document.getElementById("result").textContent="Sélectionne d'abord un jeu.";
 return;
 }
 document.getElementById("result").textContent=
 "Statistiques de "+chosen+" : aucune donnée réelle connectée pour le moment.";
}
</script>
</body>
</html>

