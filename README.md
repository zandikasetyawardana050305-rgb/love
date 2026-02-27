# love
[index.html](https://github.com/user-attachments/files/25607386/index.html)
<!DOCTYPE html>
<html>
<head>
    <title>I Love You Sayang</title>
    <style>
        body {
            margin: 0;
            height: 100vh;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #1e1e2f, #302b63, #24243e);
            font-family: Arial, sans-serif;
            color: white;
        }

        h1 {
            position: absolute;
            top: 40%;
            text-align: center;
            font-size: 45px;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { text-shadow: 0 0 10px pink, 0 0 20px purple; }
            to { text-shadow: 0 0 20px hotpink, 0 0 40px violet; }
        }

        .flower {
            position: absolute;
            top: -50px;
            font-size: 30px;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to {
                transform: translateY(110vh) rotate(360deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

<h1>I Love You Sayang 💕</h1>

<script>
    function createFlower() {
        const flower = document.createElement("div");
        flower.classList.add("flower");
        flower.innerHTML = "🌸";
        flower.style.left = Math.random() * 100 + "vw";
        flower.style.animationDuration = (3 + Math.random() * 3) + "s";
        document.body.appendChild(flower);

        setTimeout(() => {
            flower.remove();
        }, 6000);
    }

    setInterval(createFlower, 400);
</script>

</body>
</html>
