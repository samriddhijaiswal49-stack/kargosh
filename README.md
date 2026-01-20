<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Khargosh 🐰</title>

  <style>
    body {
      background: linear-gradient(135deg, #ffe4ec, #fff7d6);
      font-family: "Comic Sans MS", cursive;
      text-align: center;
      padding: 30px;
      overflow: hidden;
    }

    img {
      width: 240px;
      margin-bottom: 20px;
    }

    h2 {
      color: #ff4d6d;
      min-height: 80px;
      font-size: 22px;
    }

    button {
      padding: 12px 25px;
      font-size: 16px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
    }

    .yes {
      background-color: #4caf50;
      color: white;
      margin-right: 10px;
    }

    .no {
      background-color: #f44336;
      color: white;
      position: absolute;
    }
  </style>
</head>

<body>

  <audio autoplay loop>
    <source src="https://www.bensound.com/bensound-music/bensound-littleidea.mp3" type="audio/mpeg">
  </audio>

  <img id="gif" src="https://i.imgur.com/1X4h8dK.png">

  <h2 id="text">Oye Khargosh… thoda sa naraz hai kya? 🐰🥺</h2>

  <button class="yes" id="yesBtn">Yes</button>
  <button class="no" id="noBtn">No</button>

  <script>
    let messages = [
      { text: "Agar tum thik ho, I have one gossip to share. Wanna listen? 😏", img: "https://i.imgur.com/1X4h8dK.png", gossip: true },
      { text: "Arre yaar… dosti mein itna gussa? 😔", img: "https://i.imgur.com/zYxDCQT.png" },
      { text: "Khargosh sad ho raha hai ab 🐰💔", img: "https://i.imgur.com/3WbKJ6N.png" },
      { text: "Chal na… thoda smile kar de 🐇✨", img: "https://i.imgur.com/1X4h8dK.png" },
      { text: "Best buddy ko maaf nahi karega kya? 🫶", img: "https://i.imgur.com/zYxDCQT.png" }
    ];

    let count = 0;
    let noBtn = document.getElementById("noBtn");
    let yesBtn = document.getElementById("yesBtn");

    function moveNoButton() {
      let x = Math.random() * (window.innerWidth - 120);
      let y = Math.random() * (window.innerHeight - 60);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    noBtn.addEventListener("mouseover", moveNoButton);

    function reject() {
      let msg = messages[count % messages.length];
      document.getElementById("text").innerText = msg.text;
      document.getElementById("gif").src = msg.img;
      moveNoButton();
      count++;
    }

    yesBtn.addEventListener("click", function() {
      let msg = messages[(count - 1) % messages.length];
      if(msg.gossip) {
        document.getElementById("text").innerText = "Shhh… here's the gossip! 🤫: Khargosh ne aaj extra carrot khaya! 🥕😆";
        document.getElementById("gif").src = "https://i.imgur.com/1X4h8dK.png";
        noBtn.style.display = "none";
      } else {
        document.getElementById("text").innerText = "Yesss! Dosti restored 🐰💖 Best buddies forever!";
        document.getElementById("gif").src = "https://i.imgur.com/3WbKJ6N.png";
        noBtn.style.display = "none";
      }
    });

    moveNoButton();
  </script>

</body>
</html>
