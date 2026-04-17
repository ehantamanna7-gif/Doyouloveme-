# Doyouloveme-
Do you love me or not
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Cute Surprise!</title>
    <style>
        body { background-color: #ffeef2; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; font-family: 'Comic Sans MS', cursive; }
        .container { text-align: center; cursor: pointer; }
        .envelope { font-size: 100px; transition: transform 0.3s; }
        .envelope:hover { transform: scale(1.1) rotate(5deg); }
        .message { display: none; background: white; padding: 20px; border-radius: 20px; border: 4px solid #ffb6c1; animation: pop 0.5s; }
        @keyframes pop { 0% { transform: scale(0); } 100% { transform: scale(1); } }
        .heart { position: absolute; color: #ff69b4; animation: float 4s linear infinite; }
        @keyframes float { 0% { transform: translateY(100vh); opacity: 1; } 100% { transform: translateY(-10vh); opacity: 0; } }
    </style>
</head>
<body>
    <div class="container" onclick="revealMessage()">
        <div class="envelope" id="env">💌</div>
        <div class="message" id="msg"><h2>You're Amazing! ✨</h2><p>Have a great day!</p></div>
    </div>
    <script>
        function revealMessage() {
            document.getElementById('msg').style.display = 'block';
            document.getElementById('env').innerHTML = '💖';
            for(let i=0; i<10; i++) createHeart();
        }
        function createHeart() {
            const h = document.createElement('div');
            h.className = 'heart'; h.innerHTML = '❤️';
            h.style.left = Math.random() * 100 + 'vw';
            document.body.appendChild(h);
            setTimeout(() => h.remove(), 4000);
        }
    </script>
</body>
</html>
