index.html:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background-color: black;
            color: white;
            font-family: Arial, sans-serif;
        }
        canvas {
            border: 4px solid white;
            display: none; /* Initially hidden */
        }
        .score {
            font-size: 25px;
            margin-bottom: 10px;
        }
        .controls {
            margin-bottom: 20px;
        }
        button {
            font-size: 16px;
            padding: 10px;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="score">
        <span id="left-score">0</span> - <span id="right-score">0</span>
    </div>
    
    <div class="controls">
        <label for="difficulty-select">Select Difficulty:</label>
        <select id="difficulty-select">
            <option value="Easy">Easy</option>
            <option value="Medium" selected>Medium</option>
            <option value="Hard">Hard</option>
        </select>
        <button onclick="startGame()">Start Game</button>
    </div>

    <canvas id="pong" width="800" height="500"></canvas>

    <script src="pong.js"></script>
</body>
</html>

pong.js:
const canvas = document.getElementById("pong");
const ctx = canvas.getContext("2d");
const difficultySelect = document.getElementById("difficulty-select");

const difficulties = {
    Easy: { ballSpeed: 3, aiSpeed: 3 },
    Medium: { ballSpeed: 5, aiSpeed: 5 },
    Hard: { ballSpeed: 7, aiSpeed: 7 }
};

let currentDifficulty = difficulties.Medium; // Default difficulty
let gameStarted = false;

// Paddle size and speed
const paddleWidth = 10;
const paddleHeight = 120;
const paddleSpeed = 7;

// Ball properties
const ball = {
    x: canvas.width / 2,
    y: canvas.height / 2,
    radius: 15,
    dx: 5,
    dy: 5
};

// Paddles
const leftPaddle = { x: 0, y: canvas.height / 2 - paddleHeight / 2, width: paddleWidth, height: paddleHeight, dy: 0 };
const rightPaddle = { x: canvas.width - paddleWidth, y: canvas.height / 2 - paddleHeight / 2, width: paddleWidth, height: paddleHeight, dy: 0 };

// Scores
let leftScore = 0;
let rightScore = 0;
const scoreLimit = 10;
let gameOver = false;

// Move paddles
function movePaddles() {
    leftPaddle.y += leftPaddle.dy;
    rightPaddle.y += rightPaddle.dy;

    // Prevent paddles from moving outside canvas
    leftPaddle.y = Math.max(0, Math.min(canvas.height - paddleHeight, leftPaddle.y));
    rightPaddle.y = Math.max(0, Math.min(canvas.height - paddleHeight, rightPaddle.y));
}

// Move the ball
function moveBall() {
    ball.x += ball.dx;
    ball.y += ball.dy;

    // Ball collision with top and bottom walls
    if (ball.y - ball.radius < 0 || ball.y + ball.radius > canvas.height) {
        ball.dy = -ball.dy;
    }

    // Ball collision with paddles
    if (
        (ball.x - ball.radius < leftPaddle.x + leftPaddle.width && ball.y > leftPaddle.y && ball.y < leftPaddle.y + leftPaddle.height) ||
        (ball.x + ball.radius > rightPaddle.x && ball.y > rightPaddle.y && ball.y < rightPaddle.y + rightPaddle.height)
    ) {
        ball.dx = -ball.dx;
    }

    // Ball goes out of bounds (scoring)
    if (ball.x - ball.radius < 0) {
        rightScore++;
        resetBall();
    } else if (ball.x + ball.radius > canvas.width) {
        leftScore++;
        resetBall();
    }
}

// Reset the ball after scoring
function resetBall() {
    ball.x = canvas.width / 2;
    ball.y = canvas.height / 2;
    ball.dx = currentDifficulty.ballSpeed * (Math.random() < 0.5 ? 1 : -1);
    ball.dy = currentDifficulty.ballSpeed * (Math.random() < 0.5 ? 1 : -1);
}

// Draw objects
function drawBall() {
    ctx.beginPath();
    ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
    ctx.fillStyle = "white";
    ctx.fill();
    ctx.closePath();
}

function drawPaddle(x, y, width, height) {
    ctx.fillStyle = "white";
    ctx.fillRect(x, y, width, height);
}

// Update score
function updateScore() {
    document.getElementById("left-score").textContent = leftScore;
    document.getElementById("right-score").textContent = rightScore;
}

// Game loop
function gameLoop() {
    if (gameOver) return;

    movePaddles();
    moveBall();
    updateScore();
    
    render();
    requestAnimationFrame(gameLoop);
}

// Render everything
function render() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    drawBall();
    drawPaddle(leftPaddle.x, leftPaddle.y, leftPaddle.width, leftPaddle.height);
    drawPaddle(rightPaddle.x, rightPaddle.y, rightPaddle.width, rightPaddle.height);
}

// Start game
function startGame() {
    const selectedDifficulty = difficultySelect.value;
    currentDifficulty = difficulties[selectedDifficulty];

    document.querySelector(".controls").style.display = "none"; // Hide difficulty selection
    canvas.style.display = "block"; // Show game
    gameStarted = true;
    gameLoop();
}

// Key event listeners
document.addEventListener("keydown", function(event) {
    if (!gameStarted) return;

    if (event.key === "w") leftPaddle.dy = -paddleSpeed;
    if (event.key === "s") leftPaddle.dy = paddleSpeed;
    if (event.key === "ArrowUp") rightPaddle.dy = -paddleSpeed;
    if (event.key === "ArrowDown") rightPaddle.dy = paddleSpeed;
});

document.addEventListener("keyup", function(event) {
    if (event.key === "w" || event.key === "s") leftPaddle.dy = 0;
    if (event.key === "ArrowUp" || event.key === "ArrowDown") rightPaddle.dy = 0;
});
