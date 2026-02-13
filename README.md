<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Proposal for My Sohi</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #9b59b6, #e8daef, #fff5ee);
            color: #2c3e50;
            overflow-x: hidden;
            text-align: center;
            min-height: 100vh;
        }
        
        .hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 1;
        }
        
        .heart {
            position: absolute;
            color: #9b59b6;
            font-size: 2em;
            animation: float 6s infinite linear;
        }
        
        .heart.red {
            color: #e74c3c;
        }
        
        @keyframes float {
            0% { 
                transform: translateY(100vh) rotate(0deg); 
                opacity: 1;
            }
            100% { 
                transform: translateY(-100vh) rotate(360deg); 
                opacity: 0;
            }
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
            position: relative;
            z-index: 10;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        h1, h2 {
            font-size: 2.8em;
            margin-bottom: 20px;
            color: #8e44ad;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
            font-weight: bold;
        }
        
        p {
            font-size: 1.2em;
            line-height: 1.8;
            margin-bottom: 15px;
            color: #34495e;
        }
        
        .bts-ref {
            color: #e74c3c;
            font-weight: bold;
        }
        
        .note {
            background: rgba(255, 255, 255, 0.95);
            padding: 40px;
            border-radius: 15px;
            margin: 20px 0;
            box-shadow: 0 8px 20px rgba(155, 89, 182, 0.3);
            border-left: 5px solid #9b59b6;
            border-right: 5px solid #e74c3c;
        }
        
        .note p {
            text-align: left;
            margin-bottom: 20px;
        }
        
        .buttons {
            margin-top: 40px;
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }
        
        button {
            font-size: 1.5em;
            padding: 18px 40px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
            letter-spacing: 1px;
        }
        
        .yes {
            background: linear-gradient(135deg, #9b59b6, #8e44ad);
            color: white;
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.4);
        }
        
        .yes:hover {
            background: linear-gradient(135deg, #8e44ad, #7d3c98);
            transform: scale(1.12);
            box-shadow: 0 6px 20px rgba(155, 89, 182, 0.6);
        }
        
        .no {
            background: linear-gradient(135deg, #bdc3c7, #95a5a6);
            color: white;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }
        
        .no:hover {
            background: linear-gradient(135deg, #95a5a6, #7f8c8d);
            transform: scale(1.05);
        }
        
        .hidden {
            display: none !important;
        }
        
        .celebration {
            font-size: 2.5em;
            color: #9b59b6;
            animation: bounce 1s infinite;
            margin-top: 30px;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-20px); }
            60% { transform: translateY(-10px); }
        }
        
        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            pointer-events: none;
            z-index: 999;
        }
        
        @keyframes confetti-fall {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(720deg);
                opacity: 0;
            }
        }
        
        .response-section {
            margin-top: 40px;
        }
        
        .love-message {
            font-size: 1.8em;
            color: #e74c3c;
            font-weight: bold;
            animation: fadeInUp 0.8s ease;
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .transition-button {
            background: linear-gradient(135deg, #9b59b6, #e74c3c);
            color: white;
            margin-top: 30px;
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.4);
        }
        
        .transition-button:hover {
            transform: scale(1.08);
            box-shadow: 0 6px 20px rgba(155, 89, 182, 0.6);
        }

        .music-player {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 100;
            background: rgba(155, 89, 182, 0.9);
            padding: 15px 20px;
            border-radius: 50px;
            backdrop-filter: blur(10px);
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
        }

        .music-player button {
            background: white;
            color: #9b59b6;
            padding: 10px 20px;
            font-size: 1em;
            margin: 0;
        }

        .music-player button:hover {
            transform: scale(1.1);
        }

        .music-info {
            color: white;
            font-size: 0.9em;
            margin-top: 10px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="hearts" id="hearts"></div>
    
    <!-- Music Player -->
    <div class="music-player">
        <button onclick="toggleMusic()">🎵 Play Music</button>
        <div class="music-info">
            Lie - Suga 💜
        </div>
    </div>

    <!-- Hidden Audio Element -->
    <iframe id="spotify-player" src="https://open.spotify.com/embed/track/2vRoAkwc3UBEPW2udvN0u9?utm_source=generator" width="0" height="0" frameborder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"></iframe>
    
    <!-- Intro Section -->
    <div class="container" id="intro">
        <h1>Happy Valentine's Day, My Oldie! 💜</h1>
        <p>To my <span class="bts-ref">Dal ui cheonsa</span>, my Moon Angel, my everything...</p>
        <p>You've made every moment magical, and I can't imagine a world without you.</p>
        <p>Let's continue this journey together...</p>
        <button class="transition-button" onclick="showNote()">Read My Letter</button>
    </div>
    
    <!-- Letter Section -->
    <div class="container hidden" id="note-section">
        <h2>💌 My Heartfelt Letter to You 💌</h2>
        <div class="note">
            <p>Dear Sohi,</p>
            <p>From the moment I first met you, I remember calling you "oldie" just to annoy you – and honestly, it made me fall even harder for you every time you'd give me that look.</p>
            <p>But what really amazed me was how, despite being younger, you have this incredible gift of comforting people around you. You have the kindest heart, Sohi. If love finds a place, it will always be in your heart. That's who you are.</p>
            <p>I love how we blend together like <span class="bts-ref">Yoonmin</span> – You with Suga and me with Jimin. It's like we were meant to find each other in this universe. Every time BTS plays, I think of us, of how perfectly we fit into each other's lives.</p>
            <p>You're my purple sky, my safe haven, my reason to smile every single day. Thank you for being you – the most beautiful soul I know.</p>
            <p>With all my love and forever,<br>Payal</p>
        </div>
        <button class="transition-button" onclick="showProposal()">Now, the Big Question... 💍</button>
    </div>
    
    <!-- Proposal Section -->
    <div class="container hidden" id="proposal">
        <h2>Sohi, Will You Marry Me? 💜</h2>
        <p>I want to spend the rest of my life calling you oldie, comforting you like you comfort everyone else, and loving you endlessly.</p>
        <p>Will you be my <span class="bts-ref">biwi no. 1</span> forever? 💍</p>
        <div class="buttons">
            <button class="yes" onclick="sayYes()">YES! 💜</button>
            <button class="no" onclick="sayNo()">No</button>
        </div>
        <div class="response-section hidden" id="response">
            <p class="love-message" id="response-text"></p>
        </div>
    </div>

    <script>
        let isPlaying = false;
        
        // Create floating hearts
        function createHearts() {
            const heartsContainer = document.getElementById('hearts');
            const heartTypes = ['❤️', '💜', '💖'];
            
            for (let i = 0; i < 25; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart' + (Math.random() > 0.7 ? ' red' : '');
                heart.innerHTML = heartTypes[Math.floor(Math.random() * heartTypes.length)];
                heart.style.left = Math.random() * 100 + '%';
                heart.style.animationDelay = Math.random() * 6 + 's';
                heart.style.fontSize = (1.5 + Math.random() * 1.5) + 'em';
                heartsContainer.appendChild(heart);
            }
        }
        createHearts();
        
        // Toggle Music
        function toggleMusic() {
            const button = document.querySelector('.music-player button');
            if (isPlaying) {
                button.textContent = '🎵 Play Music';
                isPlaying = false;
            } else {
                button.textContent = '⏸️ Pause Music';
                isPlaying = true;
                // Open Spotify in a new window/tab for the user
                window.open('https://open.spotify.com/track/2vRoAkwc3UBEPW2udvN0u9', '_blank');
            }
        }
        
        // Create confetti
        function createConfetti() {
            const colors = ['#9b59b6', '#e74c3c', '#ffffff', '#8e44ad'];
            for (let i = 0; i < 50; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.left = Math.random() * 100 + '%';
                confetti.style.top = '-10px';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.animation = `confetti-fall ${2 + Math.random() * 1}s linear`;
                document.body.appendChild(confetti);
                
                setTimeout(() => confetti.remove(), 3000);
            }
        }
        
        // Navigation functions
        function showNote() {
            document.getElementById('intro').classList.add('hidden');
            document.getElementById('note-section').classList.remove('hidden');
        }
        
        function showProposal() {
            document.getElementById('note-section').classList.add('hidden');
            document.getElementById('proposal').classList.remove('hidden');
        }
        
        // Response functions
        function sayYes() {
            document.getElementById('response-text').innerText = "YES! I LOVE YOU FOREVER! 💜💍💕";
            document.getElementById('response').classList.remove('hidden');
            createConfetti();
            
            // Add extra hearts
            const heartsContainer = document.getElementById('hearts');
            for (let i = 0; i < 20; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.innerHTML = '💜';
                heart.style.left = Math.random() * 100 + '%';
                heart.style.animationDelay = '0s';
                heart.style.fontSize = (2 + Math.random() * 1) + 'em';
                heartsContainer.appendChild(heart);
            }
        }
        
        function sayNo() {
            document.getElementById('response-text').innerText = "Aww, I'll keep trying! But you already said yes in my heart 😘💜";
            document.getElementById('response').classList.remove('hidden');
        }
    </script>
</body>
</html>
