<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Bridgerton - The Crowned Season</title>

<style>
body {
    margin: 0;
    font-family: Georgia, serif;
    background: black;
    color: white;
    text-align: center;
}

#titleScreen {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    background: url("https://images.unsplash.com/photo-1526045612212-70caf35c14df") center/cover;
}

#titleScreen h1 {
    font-size: 50px;
    color: #d4af7a;
    text-shadow: 0 0 20px black;
}

#startBtn {
    padding: 15px;
    width: 200px;
    margin: 20px auto;
    border: none;
    background: #b38b59;
    color: white;
    border-radius: 12px;
    cursor: pointer;
}

#game {
    display: none;
    max-width: 900px;
    margin: auto;
}

img {
    width: 100%;
    border-radius: 20px;
    box-shadow: 0 0 40px rgba(212,175,122,0.4);
}

#text {
    padding: 20px;
    font-size: 18px;
}

button {
    width: 100%;
    padding: 14px;
    margin: 8px 0;
    border-radius: 12px;
    border: none;
    background: #b38b59;
    color: white;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background: #d4af7a;
}

.fade {
    animation: fade 0.8s ease-in;
}

@keyframes fade {
    from {opacity: 0;}
    to {opacity: 1;}
}
</style>
</head>

<body>

<!-- MUSIQUE -->
<audio autoplay loop>
<source src="https://cdn.pixabay.com/audio/2022/03/15/audio_9c3f7c3d6c.mp3">
</audio>

<!-- TITLE -->
<div id="titleScreen">
    <h1>🌹 The Crowned Season 🌹</h1>
    <button id="startBtn" onclick="startGame()">Commencer</button>
</div>

<!-- GAME -->
<div id="game">

<img id="img">
<div id="text"></div>
<div id="choices"></div>

</div>

<script>

let state = {
    romance: 0,
    aura: 0,
    salvador: 0
};

const scenes = {

start: {
img: "https://images.unsplash.com/photo-1526045612212-70caf35c14df",
text: "Anna entre dans son premier bal. Les chandeliers illuminent son destin.",
choices: [
{ text: "Entrer dans le bal", next: "bal" }
]
},

bal: {
img: "https://images.unsplash.com/photo-1529634892437-497a1b87b1e2",
text: "Trois hommes marquent immédiatement la soirée : le Prince Alexandre… et Salvador dans l’ombre.",
choices: [
{ text: "Aller vers le Prince", next: "prince" },
{ text: "Observer Salvador", next: "salvador" }
]
},

prince: {
img: "https://images.unsplash.com/photo-1520975922203-b9a7b7a1c6b4",
text: "Le Prince Alexandre (1m93, yeux verts, tache de naissance sur la joue) te regarde comme si tu étais déjà la sienne.",
choices: [
{ text: "Danser avec lui", next: "romance1" }
],
effect: () => state.romance++
},

salvador: {
img: "https://images.unsplash.com/photo-1524503033411-c9566986fc8f",
text: "Salvador tente de t’impressionner… mais échoue face à la présence du Prince.",
choices: [
{ text: "Le provoquer", next: "duel" },
{ text: "Retourner au Prince", next: "prince" }
],
effect: () => state.salvador++
},

romance1: {
img: "https://images.unsplash.com/photo-1523413651479-597eb2da0ad6",
text: "La danse avec le Prince fait disparaître le monde autour de vous.",
choices: [
{ text: "Continuer", next: "whistle" }
]
},

whistle: {
img: "https://images.unsplash.com/photo-1504196606672-aef5c9cefc92",
text: "Lady Whistledown : 'Une nouvelle passion enflamme la cour...'",
choices: [
{ text: "Continuer", next: "finalCheck" }
]
},

duel: {
img: "https://images.unsplash.com/photo-1520975682031-a3d2a2f3a3b3",
text: "Salvador défie le Prince Alexandre dans un duel d’honneur.",
choices: [
{ text: "Assister au duel", next: "fight" }
]
},

fight: {
img: "https://images.unsplash.com/photo-1520975869018-3f1b3b6f3c5c",
text: "Le Prince reste immobile, calme. Puis frappe. Un seul mouvement suffit.",
choices: [
{ text: "Victoire du Prince", next: "aura" }
]
},

aura: {
img: "https://images.unsplash.com/photo-1519681393784-d120267933ba",
text: "Salvador est humilié. Le Prince gagne avec une aura totale.",
choices: [
{ text: "Retour", next: "finalCheck" }
],
effect: () => state.aura++
},

finalCheck: {
img: "https://images.unsplash.com/photo-1504196606672-aef5c9cefc92",
text: "La saison touche à sa fin...",
choices: [
{ text: "Voir la fin", next: "end" }
]
},

end: {
img: "",
text: "",
choices: []
}

};

function getEnding() {

if (state.romance >= 2) {
return {
img: "https://images.unsplash.com/photo-1529634892437-497a1b87b1e2",
text: "💍 FIN ROMANCE : Anna et le Prince Alexandre vivent une histoire éternelle à Londres. Salvador disparaît de leur destin."
};
}

if (state.aura >= 1) {
return {
img: "https://images.unsplash.com/photo-1520975922203-b9a7b7a1c6b4",
text: "👑 FIN AURA : Le Prince domine la cour. Anna est fascinée par sa présence royale."
};
}

if (state.salvador >= 2) {
return {
img: "https://images.unsplash.com/photo-1524503033411-c9566986fc8f",
text: "⚔️ FIN DRAME : Salvador tente tout mais échoue. La saison devient chaotique."
};
}

return {
img: "https://images.unsplash.com/photo-1526045612212-70caf35c14df",
text: "📜 FIN NEUTRE : Anna quitte la saison sans choix clair."
};

}

function startGame() {
document.getElementById("titleScreen").style.display = "none";
document.getElementById("game").style.display = "block";
load("start");
}

function load(sceneName) {

if (sceneName === "end") {
let ending = getEnding();
document.getElementById("img").src = ending.img;
document.getElementById("text").innerText = ending.text;
document.getElementById("choices").innerHTML = "";
return;
}

let scene = scenes[sceneName];

if (scene.effect) scene.effect();

document.getElementById("img").src = scene.img;
document.getElementById("text").innerText = scene.text;

let choicesDiv = document.getElementById("choices");
choicesDiv.innerHTML = "";

scene.choices.forEach(c => {
let btn = document.createElement("button");
btn.innerText = c.text;
btn.onclick = () => load(c.next);
choicesDiv.appendChild(btn);
});

}

</script>

</body>
</html>
