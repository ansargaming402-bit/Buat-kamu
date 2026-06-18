<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Untuk Kamu ❤️</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(to bottom, #ffe4e1, #ffb6c1);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            text-align: center;
        }

        .container {
            background: rgba(255, 255, 255, 0.85);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            max-width: 400px;
            width: 90%;
            z-index: 10;
            animation: float 3s ease-in-out infinite;
        }

        h1 {
            color: #d63384;
            font-size: 24px;
            margin-bottom: 10px;
        }

        p {
            color: #4a4a4a;
            font-size: 16px;
            line-height: 1.5;
        }

        .btn-container {
            margin-top: 25px;
            display: flex;
            justify-content: space-around;
            position: relative;
        }

        button {
            padding: 12px 25px;
            font-size: 16px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
        }

        #btn-mau {
            background-color: #d63384;
            color: white;
        }

        #btn-mau:hover {
            transform: scale(1.1);
            background-color: #c2185b;
        }

        #btn-ga {
            background-color: #6c757d;
            color: white;
            position: relative;
        }

        /* Animasi Hati Jatuh */
        .heart {
            position: absolute;
            color: #ff4d6d;
            font-size: 20px;
            animation: fall linear infinite;
            top: -20px;
            z-index: 1;
        }

        @keyframes fall {
            to {
                transform: translateY(105vh) rotate(360deg);
            }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1 id="judul">Hai Kamu... ✨</h1>
        <p id="pesan">Aku cuma mau bilang, makasih ya udah hadir di hidupku. Kamu mau gak terus nemenin aku sampai nanti?</p>
        
        <div class="btn-container">
            <button id="btn-mau" onclick="terima()">Mau! ❤️</button>
            <button id="btn-ga" onmouseover="pindah()" onclick="pindah()">Nggak</button>
        </div>
    </div>

    <script>
        // Membuat efek hati berjatuhan
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 3 + 2 + 's';
            heart.style.opacity = Math.random();
            heart.style.fontSize = Math.random() * 20 + 10 + 'px';
            
            document.body.appendChild(heart);
            
            setTimeout(() => {
                heart.remove();
            }, 5000);
        }
        setInterval(createHeart, 300);

        // Fungsi ketika tombol "Nggak" didekati/diklik (dia bakal kabur)
        function pindah() {
            const btnGa = document.getElementById('btn-ga');
            // Menghitung posisi acak agar tombol pindah tempat
            const x = Math.random() * (window.innerWidth - btnGa.offsetWidth - 50);
            const y = Math.random() * (window.innerHeight - btnGa.offsetHeight - 50);
            
            btnGa.style.position = 'absolute';
            btnGa.style.left = x + 'px';
            btnGa.style.top = y + 'px';
        }

        // Fungsi ketika tombol "Mau!" diklik
        function terima() {
            document.getElementById('judul').innerHTML = 'Yeeeay! 🥰';
            document.getElementById('pesan').innerHTML = 'I love you! Janji ya jangan bosan sama aku. Segera kabari aku lewat WhatsApp sekarang! 😘';
            document.querySelector('.btn-container').style.display = 'none';
            
            // Opsional: Bisa diarahkan langsung ke WA setelah 3 detik
            /* setTimeout(() => {
                window.location.href = "https://wa.me/628xxxxxxxxxx?text=Aku+mau+kok+❤️";
            }, 3000); 
            */
        }
    </script>
</body>
</html>
