# Ali-raza
HBD
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday TAHIRA BIBI 🎉</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    font-family: 'Poppins', sans-serif;
    text-align: center;
    overflow: hidden;
    color: white;
}

.container {
    margin-top: 100px;
    position: relative;
    z-index: 2;
}

h1 {
    font-size: 3em;
    animation: fadeIn 2s forwards;
}

@keyframes fadeIn {
    from {opacity:0;}
    to {opacity:1;}
}

/* Cake */
.cake {
    margin: 30px auto;
    width: 120px;
    height: 120px;
    position: relative;
    display: none;
}

.layer {
    width: 120px;
    height: 40px;
    background: #ff6f61;
    border-radius: 10px;
    position: absolute;
}

.layer:nth-child(1) { top: 60px; }
.layer:nth-child(2) { top: 30px; background: #ff8fa3; }
.layer:nth-child(3) { top: 0px; background: #ffc3a0; }

.candle {
    width: 10px;
    height: 30px;
    background: white;
    position: absolute;
    top: -30px;
    left: 55px;
}

.flame {
    width: 10px;
    height: 15px;
    background: gold;
    border-radius: 50%;
    position: absolute;
    top: -45px;
    left: 55px;
    animation: flicker 0.5s infinite alternate;
}

@keyframes flicker {
    from { transform: scale(1);}
    to { transform: scale(1.3);}
}

.wish {
    font-size: 1.3em;
    margin-top: 20px;
    display: none;
}

button {
    margin-top: 20px;
    padding: 10px 20px;
    font-size: 1em;
    border: none;
    border-radius: 20px;
    background: white;
    color: #ff4d6d;
    cursor: pointer;
    display: none;
}

/* Falling items */
.fall-item {
    position: fixed;
    top: -50px;
    font-size: 25px;
    animation: fall linear forwards;
    z-index: 1;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(360deg);
    }
}

/* Fireworks */
.firework {
    position: fixed;
    width: 6px;
    height: 6px;
    border-radius: 50%;
    animation: explode 1s ease-out forwards;
}

@keyframes explode {
    from { transform: scale(1); opacity: 1; }
    to { transform: scale(20); opacity: 0; }
}

</style>
</head>

<body>

<!-- 🎵 Music -->
<audio autoplay loop>
    <source src="https://www2.cs.uic.edu/~i101/SoundFiles/HappyBirthday.wav" type="audio/wav">
</audio>

<div class="container">
    <h1>🎉 Happy Birthday TAHIRA BIBI 🎉</h1>

    <div class="cake" id="cake">
        <div class="layer"></div>
        <div class="layer"></div>
        <div class="layer"></div>
        <div class="candle"></div>
        <div class="flame"></div>
    </div>

    <div class="wish" id="wish">
        💖 Wishing you endless happiness, success and smiles!  
        May your day be as wonderful as you are! 💐✨
    </div>

    <button id="surpriseBtn" onclick="launchFireworks()">Click For Surprise 🎁</button>
</div>

<script>

// Show cake & message
setTimeout(() => {
    document.getElementById("cake").style.display = "block";
}, 2000);

setTimeout(() => {
    document.getElementById("wish").style.display = "block";
    document.getElementById("surpriseBtn").style.display = "inline-block";
}, 4000);

// 🌹🌸 Rose & Flower Rain
function createRain() {
    const items = ["🌹","🌸","🌺","💐"];
    let item = document.createElement("div");
    item.classList.add("fall-item");
    item.innerHTML = items[Math.floor(Math.random()*items.length)];
    item.style.left = Math.random()*100 + "vw";
    item.style.animationDuration = (Math.random()*3 + 3) + "s";
    document.body.appendChild(item);

    setTimeout(()=>{ item.remove(); },6000);
}
setInterval(createRain, 300);

// 🎆 Fireworks
function launchFireworks() {
    for (let i = 0; i < 15; i++) {
        let firework = document.createElement("div");
        firework.classList.add("firework");
        firework.style.left = Math.random() * window.innerWidth + "px";
        firework.style.top = Math.random() * window.innerHeight + "px";
        firework.style.backgroundColor =
            "hsl(" + Math.random() * 360 + ", 100%, 50%)";
        document.body.appendChild(firework);

        setTimeout(() => firework.remove(), 1000);
    }
}

</script>

</body>
</html>
