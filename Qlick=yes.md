# Marwa-valantine-reqest
For marwa
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ValReqest - For Marwa</title>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@700&family=Modak&display=swap" rel="stylesheet">
    
    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #ffdae0;
            overflow: hidden;
            text-align: center;
            font-family: 'Fredoka', sans-serif;
        }

        #question-page h1 { 
            color: #d63384;
            font-size: 35px;
            text-shadow: 4px 4px 0px #ffffff, 6px 6px 0px rgba(214, 51, 132, 0.2);
            margin-bottom: 20px;
            padding: 0 15px;
            line-height: 1.2;
        }

        .heart {
            position: absolute;
            top: -10vh;
            user-select: none;
            z-index: 0;
            pointer-events: none;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }

        #container {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px;
            border-radius: 50px;
            box-shadow: 0 20px 0px #f8bbd0, 0 30px 50px rgba(0,0,0,0.1);
            border: 8px solid #fff;
            z-index: 10;
            max-width: 450px;
            position: relative;
        }

        h2 { color: #ff4d6d; font-size: 24px; }

        .buttons {
            margin-top: 30px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
        }

        button {
            padding: 15px 30px;
            font-size: 20px;
            font-family: 'Fredoka', sans-serif;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.2s ease-out; /* Faster transition for smoother growing */
            box-shadow: 0 8px 0px rgba(0,0,0,0.1);
        }

        #yesBtn { background-color: #ff4d6d; color: white; order: 1; }
        #noBtn { background-color: #fce4ec; color: #d63384; font-size: 18px; order: 2; }

        .hidden { display: none; }
        
        img { 
            width: 220px; 
            border-radius: 30px; 
            margin-bottom: 15px;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(-2deg); }
            50% { transform: translateY(-15px) rotate(2deg); }
        }
    </style>
</head>
<body>

    <div id="container">
        <div id="question-page">
            <img id="main-cat" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHpueGZ4eXN6eHpsbmR6eHpsbmR6eHpsbmR6eHpsbmR6eHpsJmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1z/cLS1cfxvGOPVpf9g3y/giphy.gif" alt="Asking Cat">
            <h1>Will u b my Valentine marwa? mtl3bihach 3miya absi nwdrk 👓</h1>
            <div class="buttons">
                <button id="yesBtn">Yes</button>
                <button id="noBtn">No</button>
            </div>
        </div>

        <div id="yay-page" class="hidden">
            <img src="https://media3.giphy.com/media/v1.Y2lkPTZjMDliOTUydms3NWxyNDV1aTUzbDB5bGFvcjd1bDU2cTkyOGtlY3FsZmw0YTY4diZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Ov5NiLVXT8JEc/giphy.gif" alt="Us Cat Owls"> 
            <h1 style="color: #d63384;">US? 😻</h1>
            <h2>Yayyyyyy! yupiiiii XD <br> u can't run 🙂</h2>
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const questionPage = document.getElementById('question-page');
        const yayPage = document.getElementById('yay-page');
        const mainCat = document.getElementById('main-cat');

        let yesFontSize = 20;
        let clickCount = 0;

        const sadCats = [          
            "https://media0.giphy.com/media/v1.Y2lkPTZjMDliOTUybTF1bnN1M2Nib2t5MXJ6N2xlajhmZ3o0OGFpdGIwOGJ1ZWRqdWRkbiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/M9C8PHLkh0hQxraaLG/giphy.gif",
            "https://media4.giphy.com/media/v1.Y2lkPTZjMDliOTUyb2V5MHlxbXIxZDk3aWVrYzZ1ejFjajlibWowcWpvZnA0Zm93YmljZCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/iXbnkZTxCo4t8l8mxK/giphy.gif"
        ];

        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            const symbols = ['❤️', '💖', '💝', '💌', '🌸', '💕','🫶', '✨'];
            heart.innerHTML = symbols[Math.floor(Math.random() * symbols.length)];
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 3 + 2) + 's'; 
            heart.style.fontSize = (Math.random() * 20 + 20) + 'px';
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 5000);
        }

        setInterval(createHeart, 300);

        noBtn.addEventListener('click', () => {
            clickCount++;
            mainCat.src = sadCats[clickCount % sadCats.length];

            // Reduced growth rate: grows by only 8px per click now
            yesFontSize += 8; 
            yesBtn.style.fontSize = yesFontSize + 'px';
            // Scale padding proportionally
            yesBtn.style.padding = (yesFontSize * 0.6) + 'px ' + (yesFontSize * 1.5) + 'px';

            let currentNoSize = parseInt(window.getComputedStyle(noBtn).fontSize);
            noBtn.style.fontSize = Math.max(6, currentNoSize - 1) + 'px';
            
            if(clickCount > 15) noBtn.style.display = 'none'; // She can click "No" 15 times now!
        });

        yesBtn.addEventListener('click', () => {
            questionPage.classList.add('hidden');
            yayPage.classList.remove('hidden');
            for(let i=0; i<60; i++) {
                setTimeout(createHeart, i * 40);
            }
        });
    </script>
</body>
</html>
