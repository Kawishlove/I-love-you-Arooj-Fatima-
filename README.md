<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love ❤️</title>
<style>
body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    text-align: center;
    background: linear-gradient(to right, #ff99cc, #ff66b3);
    height: 100vh;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

h1 {
    font-size: 40px;
    color: white;
}

button {
    padding: 15px 30px;
    margin: 10px;
    font-size: 22px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
    transition: 0.3s;
}

#yes { background-color: red; color: white; }
#no { background-color: white; color: red; }

#yes:hover { transform: scale(1.1); }
#no:hover { transform: scale(1.1); }

.heart {
    position: absolute;
    font-size: 24px;
    animation: float 3s linear infinite;
}

@keyframes float {
    0% { transform: translateY(0) rotate(0deg); opacity: 1; }
    100% { transform: translateY(-600px) rotate(360deg); opacity: 0; }
}
</style>
</head>
<body>

<h1>Will you be my Valentine? ❤️</h1>
<button id="yes">Yes ❤️</button>
<button id="no">No 💔</button>

<script>
// Yes button reaction
document.getElementById('yes').onclick = () => {
    document.body.innerHTML = `
        <h1>I Love You So Much! 🥰💖</h1>
        <h2>You Make My Life Beautiful 🌸</h2>
    `;
    startHearts();
}

// No button reaction
document.getElementById('no').onclick = () => {
    const btn = document.getElementById('no');
    btn.style.position = "absolute";
    btn.style.left = Math.random() * (window.innerWidth - 100) + "px";
    btn.style.top = Math.random() * (window.innerHeight - 50) + "px";
}

// Heart animation
function startHearts() {
    setInterval(() => {
        const heart = document.createElement('div');
        heart.className = 'heart';
        heart.innerText = '❤️';
        heart.style.left = Math.random() * window.innerWidth + 'px';
        heart.style.fontSize = (10 + Math.random() * 40) + 'px';
        document.body.appendChild
