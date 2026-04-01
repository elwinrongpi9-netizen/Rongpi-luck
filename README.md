
<!DOCTYPE html>
<html>
<head>
    <title>RONGPI GAMER</title>

    <style>
        body {
            margin:0;
            text-align:center;
            background:black;
            color:white;
            font-family:Arial;
        }

        .loader {
            border: 8px solid #333;
            border-top: 8px solid #00ffcc;
            border-radius: 50%;
            width: 80px;
            height: 80px;
            animation: spin 1s linear infinite;
            margin: auto;
            margin-top: 50px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        canvas {
            background: skyblue;
            display: none;
        }
    </style>
</head>

<body>

<!-- START SCREEN -->
<div id="startScreen" style="margin-top:100px;">
    <h1>🎮 WELCOME TO RONGPI GAMER 🎮</h1>
    <button onclick="startGame()" style="padding:20px; font-size:25px;">
        ▶️ PRESS TO START
    </button>
</div>

<!-- LOADING -->
<div id="loading" style="display:none;">
    <h1>⏳ Loading...</h1>
    <div class="loader"></div>
</div>

<!-- GAME -->
<canvas id="gameCanvas" width="300" height="400"></canvas>

<!-- SOUND -->
<audio id="jumpSound" src="https://www.soundjay.com/button/beep-07.wav"></audio>
<audio id="bgMusic" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" loop></audio>

<script>
let canvas = document.getElementById("gameCanvas");
let ctx = canvas.getContext("2d");

// 🐦 Bird Image
let birdImg = new Image();
birdImg.src = "https://i.imgur.com/QZ6K9bM.png";

let birdY = 150;
let velocity = 0;
let gravity = 0.5;

let pipes = [];
let score = 0;
let wallet = 0;
let gameRunning = false;

// START
function startGame() {
    document.getElementById("startScreen").style.display = "none";
    document.getElementById("loading").style.display = "block";

    setTimeout(() => {
        document.getElementById("loading").style.display = "none";
        canvas.style.display = "block";
        gameRunning = true;

        document.getElementById("bgMusic").play(); // 🎵 start music

        update();
    }, 2000);
}

// PIPES
function createPipe() {
    let gap = 100;
    let top = Math.random() * 200;

    pipes.push({
        x: 300,
        top: top,
        bottom: top + gap
    });
}
setInterval(createPipe, 2000);

// DRAW
function drawBird() {
    ctx.drawImage(birdImg, 50, birdY, 35, 35);
}

function drawPipes() {
    ctx.fillStyle = "green";
    pipes.forEach(pipe => {
        ctx.fillRect(pipe.x, 0, 40, pipe.top);
        ctx.fillRect(pipe.x, pipe.bottom, 40, 400);
    });
}

// GAME LOOP
function update() {
    if (!gameRunning) return;

    velocity += gravity;
    birdY += velocity;

    ctx.clearRect(0, 0, 300, 400);

    drawBird();

    pipes.forEach(pipe => {
        pipe.x -= 2;

        if (50 < pipe.x + 40 && 85 > pipe.x) {
            if (birdY < pipe.top || birdY + 35 > pipe.bottom) {
                gameOver();
            }
        }

        if (pipe.x == 50) {
            score++;
            wallet += 1;
        }
    });

    drawPipes();

    ctx.fillStyle = "black";
    ctx.font = "18px Arial";
    ctx.fillText("Score: " + score, 10, 20);
    ctx.fillText("Wallet: ₹" + wallet, 10, 40);

    requestAnimationFrame(update);
}

// GAME OVER
function gameOver() {
    document.getElementById("bgMusic").pause();

    let withdraw = confirm("💰 Wallet: ₹" + wallet + "\nWithdraw karna hai?");
    
    if (withdraw) {
        alert("Withdraw request sent 😎 (Demo only)");
    }

    location.reload();
}

// TAP = JUMP + SOUND
document.body.onclick = function() {
    if (gameRunning) {
        velocity = -7;
        document.getElementById("jumpSound").play();
    }
};
</script>

</body>
</html>
