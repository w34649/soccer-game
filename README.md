# soccer-game<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8">
  <title>点球大战小游戏</title>
  <style>
    body {
      margin: 0;
      text-align: center;
      background: green;
      font-family: Arial, sans-serif;
    }
    #gameCanvas {
      background: url('https://i.ibb.co/M2F0hMn/football-field.jpg') no-repeat center/cover;
      display: block;
      margin: 20px auto;
      border: 3px solid white;
    }
    #score, #round, #timer, #coins {
      color: white;
      font-size: 22px;
      margin-top: 8px;
    }
    #msg {
      color: yellow;
      font-size: 20px;
      margin-top: 5px;
    }
    #restartBtn {
      display: none;
      margin-top: 15px;
      padding: 10px 20px;
      font-size: 18px;
      cursor: pointer;
    }
    #skins {
      margin-top: 15px;
      color: white;
    }
    .btn {
      padding: 6px 12px;
      margin: 4px;
      font-size: 16px;
      cursor: pointer;
    }
    .locked {
      background: gray;
      color: black;
    }
  </style>
</head>
<body>
  <h1 style="color:white;">⚽ 点球大战小游戏</h1>
  <canvas id="gameCanvas" width="400" height="600"></canvas>
  <div id="score">进球数: 0</div>
  <div id="round">剩余射门: 5</div>
  <div id="timer">倒计时: 30s</div>
  <div id="coins">金币: 0</div>
  <div id="msg">点击屏幕任意位置射门！</div>
  <button id="restartBtn">重新开始</button>

  <!-- 皮肤选择 -->
  <div id="skins">
    <h3>选择皮肤</h3>
    足球: 
    <button class="btn" onclick="unlockSkin('ball','white',0)">⚪ 白色(免费)</button>
    <button class="btn" onclick="unlockSkin('ball','red',5)">🔴 红色(5金币)</button>
    <button class="btn" onclick="unlockSkin('ball','blue',5)">🔵 蓝色(5金币)</button>
    <button class="btn" onclick="unlockSkin('ball','black',10)">⚫ 黑色(10金币)</button>
    <br>
    守门员球衣: 
    <button class="btn" onclick="unlockSkin('goalie','blue',0)">蓝色(免费)</button>
    <button class="btn" onclick="unlockSkin('goalie','orange',5)">橙色(5金币)</button>
    <button class="btn" onclick="unlockSkin('goalie','purple',5)">紫色(5金币)</button>
    <button class="btn" onclick="unlockSkin('goalie','pink',10)">粉色(10金币)</button>
  </div>

  <!-- 音效 -->
  <audio id="cheer" src="https://www.soundjay.com/human/applause-8.mp3" preload="auto"></audio>
  <audio id="boo" src="https://www.soundjay.com/human/boo-01.mp3" preload="auto"></audio>
  <audio id="whistle" src="https://www.soundjay.com/button/beep-07.mp3" preload="auto"></audio>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    // 默认皮肤（从本地存储读取）
    let ballColor = localStorage.getItem("ballColor") || "white";
    let goalieColor = localStorage.getItem("goalieColor") || "blue";

    // 金币系统
    let coins = parseInt(localStorage.getItem("coins") || 0);
    document.getElementById("coins").innerText = "金币: " + coins;

    // 已解锁皮肤
    let unlockedSkins = JSON.parse(localStorage.getItem("unlockedSkins") || '{"ball":["white"],"goalie":["blue"]}');

    let ball = { x: 200, y: 550, radius: 15, speed: 0, angle: 0, shooting: false };
    let goalie = { x: 200, y: 100, width: 100, height: 20, dir: 2, speed: 2 };
    let score = 0;
    let shotsLeft = 5;
    let timer = 30;
    let gameOver = false;

    // 音效
    const cheer = document.getElementById("cheer");
    const boo = document.getElementById("boo");
    const whistle = document.getElementById("whistle");

    function drawBall() {
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fillStyle = ballColor;
      ctx.fill();
      ctx.stroke();
    }

    function drawGoalie() {
      ctx.fillStyle = goalieColor;
      ctx.fillRect(goalie.x - goalie.width/2, goalie.y, goalie.width, goalie.height);
    }

    function drawGoal() {
      ctx.strokeStyle = "white";
      ctx.lineWidth = 5;
      ctx.strokeRect(100, 50, 200, 80);
    }

    function resetBall() {
      ball.x = 200;
      ball.y = 550;
      ball.shooting = false;
      ball.speed = 0;
    }

    function update() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      drawGoal();
      drawBall();
      drawGoalie();

      // 守门员移动
      goalie.x += goalie.dir * goalie.speed;
      if (goalie.x < 150 || goalie.x > 250) goalie.dir *= -1;

      if (ball.shooting) {
        ball.y -= ball.speed;
        if (ball.y < 130) { // 到球门区域
          if (ball.x > goalie.x - goalie.width/2 &&
              ball.x < goalie.x + goalie.width/2) {
            document.getElementById("msg").innerText = "❌ 被扑出来了！";
            boo.play();
          } else {
            score++;
            coins++;
            localStorage.setItem("coins", coins);
            document.getElementById("coins").innerText = "金币: " + coins;
            document.getElementById("score").innerText = "进球数: " + score;
            document.getElementById("msg").innerText = "✅ 进球了！ +1 金币";
            cheer.play();
          }
          shotsLeft--;
          document.getElementById("round").innerText = "剩余射门: " + shotsLeft;
          goalie.speed += 0.5; // 难度提升
          resetBall();
        }
      }

      if (!gameOver) requestAnimationFrame(update);
    }

    canvas.addEventListener("click", function(e) {
      if (!ball.shooting && !gameOver && shotsLeft > 0) {
        let clickX = e.offsetX;
        ball.angle = Math.atan2((100 - ball.y), (clickX - ball.x));
        ball.speed = 10;
        ball.shooting = true;
        document.getElementById("msg").innerText = "射门中...";
      }
    });

    // 倒计时
    let countdown = setInterval(() => {
      if (!gameOver) {
        timer--;
        document.getElementById("timer").innerText = "倒计时: " + timer + "s";
        if (timer <= 0 || shotsLeft <= 0) {
          endGame();
        }
      }
    }, 1000);

    function endGame() {
      gameOver = true;
      whistle.play();
      document.getElementById("msg").innerText = "🏁 游戏结束！你的得分是 " + score;
      document.getElementById("restartBtn").style.display = "inline-block";

      let best = localStorage.getItem("bestScore") || 0;
      if (score > best) {
        localStorage.setItem("bestScore", score);
        best = score;
      }
      alert("本次得分: " + score + " | 历史最高: " + best + " | 总金币: " + coins);
    }

    document.getElementById("restartBtn").addEventListener("click", () => {
      score = 0;
      shotsLeft = 5;
      timer = 30;
      gameOver = false;
      goalie.speed = 2;
      document.getElementById("score").innerText = "进球数: 0";
      document.getElementById("round").innerText = "剩余射门: 5";
      document.getElementById("timer").innerText = "倒计时: 30s";
      document.getElementById("msg").innerText = "点击屏幕任意位置射门！";
      resetBall();
      update();
    });

    // --- 皮肤系统 ---
    function unlockSkin(type, color, cost) {
      if (!unlockedSkins[type].includes(color)) {
        if (coins >= cost) {
          coins -= cost;
          localStorage.setItem("coins", coins);
          document.getElementById("coins").innerText = "金币: " + coins;
          unlockedSkins[type].push(color);
          localStorage.setItem("unlockedSkins", JSON.stringify(unlockedSkins));
          alert(color + " 已解锁！");
        } else {
          alert("金币不足，需要 " + cost + " 金币");
          return;
        }
      }
      if (type === "ball") {
        ballColor = color;
        localStorage.setItem("ballColor", color);
      } else {
        goalieColor = color;
        localStorage.setItem("goalieColor", color);
      }
    }

    update();
  </script>
</body>
</html>