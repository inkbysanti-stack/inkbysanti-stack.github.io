<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>💕 Una pregunta especial 💕</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            position: relative;
        }

        .hearts-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 0;
        }

        .floating-heart {
            position: absolute;
            font-size: 20px;
            animation: floatUp 4s ease-in infinite;
            opacity: 0.6;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.6;
            }
            90% {
                opacity: 0.6;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            padding: 50px 60px;
            border-radius: 30px;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.3);
            text-align: center;
            z-index: 10;
            position: relative;
            max-width: 90%;
        }

        .emoji-top {
            font-size: 60px;
            margin-bottom: 20px;
            animation: pulse 1.5s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        h1 {
            color: #764ba2;
            font-size: 1.8rem;
            margin-bottom: 15px;
            line-height: 1.4;
        }

        .question {
            color: #333;
            font-size: 1.5rem;
            margin-bottom: 40px;
            font-weight: 500;
        }

        .highlight {
            color: #e91e63;
            font-weight: bold;
        }

        .buttons-container {
            display: flex;
            gap: 30px;
            justify-content: center;
            align-items: center;
            min-height: 80px;
            position: relative;
        }

        .btn {
            padding: 18px 50px;
            font-size: 1.3rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .btn-yes {
            background: linear-gradient(135deg, #11998e, #38ef7d);
            color: white;
            box-shadow: 0 8px 25px rgba(17, 153, 142, 0.4);
        }

        .btn-yes:hover {
            transform: scale(1.1);
            box-shadow: 0 12px 35px rgba(17, 153, 142, 0.6);
        }

        .btn-no {
            background: linear-gradient(135deg, #eb3349, #f45c43);
            color: white;
            box-shadow: 0 8px 25px rgba(235, 51, 73, 0.4);
            position: absolute;
            transition: none;
        }

        .success-message {
            display: none;
            flex-direction: column;
            align-items: center;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }

        .success-message h2 {
            color: #11998e;
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .success-message .big-heart {
            font-size: 100px;
            animation: heartBeat 0.8s ease-in-out infinite;
        }

        @keyframes heartBeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.1); }
            50% { transform: scale(1); }
            75% { transform: scale(1.2); }
        }

        .success-message p {
            color: #666;
            font-size: 1.2rem;
            margin-top: 20px;
        }

        .escape-count {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: rgba(255,255,255,0.9);
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 0.9rem;
            color: #764ba2;
            z-index: 100;
        }

        @media (max-width: 600px) {
            .card {
                padding: 30px 25px;
            }
            h1 {
                font-size: 1.4rem;
            }
            .question {
                font-size: 1.2rem;
            }
            .btn {
                padding: 15px 35px;
                font-size: 1.1rem;
            }
        }
    </style>
</head>
<body>
    <div class="hearts-container" id="heartsContainer"></div>

    <div class="card">
        <div class="emoji-top">💝</div>
        <h1>Amormío, tengo una pregunta muy importante...</h1>
        <p class="question">¿Quieres pasar junto a mí este <span class="highlight">14 de febrero</span>? 💕</p>
        
        <div class="buttons-container" id="buttonsContainer">
            <button class="btn btn-no" id="noBtn">No 😅</button>
            <button class="btn btn-yes" onclick="sayYes()">Sí 💖</button>
        </div>

        <div class="success-message" id="successMessage">
            <div class="big-heart">💕</div>
            <h2>Te amo mucho, mi amor 💕</h2>
            <p>Nos vemos el sábado para ir a Santa Fé 🥰</p>
        </div>
    </div>

    <div class="escape-count" id="escapeCount" style="display: none;">
        Intentos de huir: <span id="count">0</span> 😂
    </div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const buttonsContainer = document.getElementById('buttonsContainer');
        const successMessage = document.getElementById('successMessage');
        const escapeCountDiv = document.getElementById('escapeCount');
        const countSpan = document.getElementById('count');
        let escapeCount = 0;

        // Create floating hearts
        function createHeart() {
            const heartsContainer = document.getElementById('heartsContainer');
            const heart = document.createElement('div');
            heart.className = 'floating-heart';
            heart.innerHTML = ['💕', '💖', '💗', '💓', '💝', '❤️', '🩷'][Math.floor(Math.random() * 7)];
            heart.style.left = Math.random() * 100 + '%';
            heart.style.animationDuration = (3 + Math.random() * 3) + 's';
            heart.style.fontSize = (15 + Math.random() * 20) + 'px';
            heartsContainer.appendChild(heart);
            
            setTimeout(() => heart.remove(), 6000);
        }

        setInterval(createHeart, 300);

        // Escape logic for the "No" button
        function getDistance(x1, y1, x2, y2) {
            return Math.sqrt(Math.pow(x2 - x1, 2) + Math.pow(y2 - y1, 2));
        }

        function moveButton(mouseX, mouseY) {
            const rect = noBtn.getBoundingClientRect();
            const btnCenterX = rect.left + rect.width / 2;
            const btnCenterY = rect.top + rect.height / 2;
            
            const distance = getDistance(mouseX, mouseY, btnCenterX, btnCenterY);
            const escapeRadius = 150;

            if (distance < escapeRadius) {
                escapeCount++;
                countSpan.textContent = escapeCount;
                escapeCountDiv.style.display = 'block';

                // Calculate escape direction (away from mouse)
                const angle = Math.atan2(btnCenterY - mouseY, btnCenterX - mouseX);
                const escapeDistance = 100 + Math.random() * 100;
                
                let newX = btnCenterX + Math.cos(angle) * escapeDistance;
                let newY = btnCenterY + Math.sin(angle) * escapeDistance;

                // Keep button within viewport
                const padding = 20;
                const maxX = window.innerWidth - rect.width - padding;
                const maxY = window.innerHeight - rect.height - padding;

                newX = Math.max(padding, Math.min(newX - rect.width / 2, maxX));
                newY = Math.max(padding, Math.min(newY - rect.height / 2, maxY));

                // If cornered, jump to opposite side
                if (newX <= padding || newX >= maxX || newY <= padding || newY >= maxY) {
                    newX = Math.random() * (maxX - 100) + 50;
                    newY = Math.random() * (maxY - 100) + 50;
                }

                noBtn.style.position = 'fixed';
                noBtn.style.left = newX + 'px';
                noBtn.style.top = newY + 'px';
            }
        }

        // Mouse events
        document.addEventListener('mousemove', (e) => {
            moveButton(e.clientX, e.clientY);
        });

        // Touch events for mobile
        document.addEventListener('touchmove', (e) => {
            const touch = e.touches[0];
            moveButton(touch.clientX, touch.clientY);
        });

        noBtn.addEventListener('touchstart', (e) => {
            e.preventDefault();
            const touch = e.touches[0];
            moveButton(touch.clientX + 50, touch.clientY + 50);
        });

        function sayYes() {
            buttonsContainer.style.display = 'none';
            noBtn.style.display = 'none';
            successMessage.style.display = 'flex';
            escapeCountDiv.style.display = 'none';

            // Explosion of hearts
            for (let i = 0; i < 30; i++) {
                setTimeout(createHeart, i * 50);
            }
        }
    </script>
</body>
</html>
