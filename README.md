# ready-

<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Journey of Us ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Great+Vibes&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #fceef0;
            --main-pink: #ff6b81;
            --text-dark: #333;
            --card-bg: rgba(255, 255, 255, 0.9);
        }

        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: var(--bg-color);
            font-family: 'Poppins', sans-serif;
            overflow: hidden;
            color: var(--text-dark);
        }

        .memory-bg {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: 0;
        }

        .floating-item {
            position: absolute;
            opacity: 0.2;
            animation: float linear infinite;
        }

        @keyframes float {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 0.2; }
            90% { opacity: 0.2; }
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
        }

        .card {
            background: var(--card-bg);
            padding: 3rem 2rem;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 400px;
            width: 85%;
            z-index: 10;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255,255,255,0.5);
        }

        .photo-frame {
            width: 150px;
            height: 150px;
            margin: 0 auto 2rem auto;
            border-radius: 50%;
            padding: 6px;
            background: linear-gradient(45deg, #ff6b81, #fceef0);
            box-shadow: 0 8px 20px rgba(255, 107, 129, 0.3);
        }

        .profile-img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid white;
        }

        h1 {
            font-family: 'Great Vibes', cursive;
            font-size: 2.8rem;
            margin: 0 0 1rem 0;
            color: var(--main-pink);
        }

        .message-container {
            min-height: 120px;
            margin-bottom: 2rem;
        }

        .message-text {
            font-size: 1rem;
            line-height: 1.8;
            font-weight: 300;
            color: #555;
        }

        .btn-premium {
            background: var(--main-pink);
            color: white;
            border: none;
            padding: 14px 30px;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn-premium:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255, 107, 129, 0.5);
        }

        .footer-heart {
            margin-top: 2rem;
            font-size: 1.2rem;
            color: var(--main-pink);
            opacity: 0.8;
        }
    </style>
</head>
<body>

    <div class="memory-bg" id="memoryBg"></div>

    <div class="card">
        <div class="photo-frame">
            <img src="https://cdn.phototourl.com/free/2026-05-04-c0e6ec02-dcac-4823-85e6-a9fd23f6c9ff.jpg" alt="Selamat Ulang Tahun" class="profile-img">
        </div>
        
        <h1 id="headline">Hai Kamu... 💖</h1>
        
        <div class="message-container">
            <p class="message-text" id="typingMessage"></p>
        </div>
        
        <button class="btn-premium" id="actionBtn" onclick="perjalananCinta()">Mulai Perjalanan ✨</button>
        
        <div class="footer-heart">Forever & Always</div>
    </div>

    <script>
        const userPhoto = "https://cdn.phototourl.com/free/2026-05-04-c0e6ec02-dcac-4823-85e6-a9fd23f6c9ff.jpg";

        const steps = [
            {
                headline: "Bilzie Sayang... ✨",
                message: "Hari ini bukan cuma tentang bertambahnya usia kamu, tapi tentang betapa berartinya kamu di hidup aku. Terima kasih sudah hadir, membawa warna, dan membuat hari-hariku jadi lebih indah..",
                btn: "Lanjut... ❤️"
            },
            {
                headline: "Happy Birthday! 🎂",
                message: "Selamat ulang tahun ya! Makasih sudah jadi orang yang paling sabar dan selalu ada buat aku dan semoga semua doa dan harapan kamu satu per satu jadi nyata, dan semoga aku selalu ada di setiap cerita bahagiamu...",
                btn: "Ada lagi... 👇"
            },
            {
                headline: "Pesanku... 💖",
                message: "Semoga panjang umur dan sehat selalu. Aku janji bakal terus nemenin kamu di setiap ulang tahun berikutnya. I love you!",
                btn: "mau baca lagi?"
            }
        ];

        let currentStep = -1;
        let typingTimer;
        const typingElement = document.getElementById('typingMessage');
        const headlineElement = document.getElementById('headline');
        const buttonElement = document.getElementById('actionBtn');

        function perjalananCinta() {
            currentStep++;
            if (currentStep >= steps.length) currentStep = 0;

            const data = steps[currentStep];
            headlineElement.innerHTML = data.headline;
            buttonElement.innerHTML = data.btn;

            if (currentStep === 1) createConfetti();

            clearTimeout(typingTimer);
            typingElement.innerHTML = "";
            typeWriter(data.message, 0);
        }

        function typeWriter(text, index) {
            if (index < text.length) {
                typingElement.innerHTML += text.charAt(index);
                index++;
                typingTimer = setTimeout(() => typeWriter(text, index), 60);
            }
        }

        function createFloatingItems() {
            const container = document.getElementById('memoryBg');
            const emojis = ['❤️', '💖', '✨', '🌸'];
            
            for (let i = 0; i < 15; i++) {
                const item = document.createElement('div');
                item.classList.add('floating-item');
                
                if (Math.random() > 0.5) {
                    item.innerHTML = emojis[Math.floor(Math.random() * emojis.length)];
                    item.style.fontSize = Math.random() * 20 + 15 + 'px';
                } else {
                    const img = document.createElement('img');
                    img.src = img.src="https://cdn.phototourl.com/free/2026-05-04-c0e6ec02-dcac-4823-85e6-a9fd23f6c9ff.jpg";
                    img.style.width = '40px';
                    img.style.height = '40px';
                    img.style.borderRadius = '50%';
                    img.style.border = '2px solid white';
                    item.appendChild(img);
                }

                item.style.left = Math.random() * 100 + 'vw';
                item.style.animationDuration = Math.random() * 5 + 7 + 's';
                item.style.animationDelay = Math.random() * 5 + 's';
                container.appendChild(item);
            }
        }

        function createConfetti() {
            for (let i = 0; i < 40; i++) {
                const confetti = document.createElement('div');
                confetti.innerHTML = ['🎉', '✨', '💖'][Math.floor(Math.random() * 3)];
                confetti.style.position = 'fixed';
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.top = '-20px';
                confetti.style.zIndex = '100';
                document.body.appendChild(confetti);

                const duration = Math.random() * 2 + 1.5;
                confetti.animate([
                    { transform: 'translateY(0)', opacity: 1 },
                    { transform: 'translateY(100vh)', opacity: 0 }
                ], { duration: duration * 1000 });

                setTimeout(() => confetti.remove(), duration * 1000);
            }
        }

        window.onload = () => {
            createFloatingItems();
            perjalananCinta();
        }
        

    </script>
</body>
</html>
