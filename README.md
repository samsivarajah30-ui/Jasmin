<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>For Jasmin 💖</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital@0;1&family=Parisienne&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #f7d9e3, #fff6f9);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Playfair Display', serif;
      color: #5a2a3c;
      overflow: hidden;
    }

    .card {
      background: rgba(255,255,255,0.85);
      padding: 50px;
      border-radius: 20px;
      text-align: center;
      max-width: 600px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.1);
      animation: fadeIn 2s ease;
    }

    h1 {
      font-family: 'Parisienne', cursive;
      font-size: 3.5rem;
      margin-bottom: 20px;
    }

    p {
      font-size: 1.1rem;
      line-height: 1.7;
      margin: 15px 0;
    }

    .question {
      font-size: 1.6rem;
      margin-top: 30px;
      font-weight: bold;
    }

    .buttons {
      margin-top: 25px;
    }

    button {
      background: #e8a1b8;
      border: none;
      padding: 12px 25px;
      margin: 10px;
      font-size: 1rem;
      border-radius: 25px;
      cursor: pointer;
      color: white;
      transition: transform 0.2s, background 0.2s;
    }

    button:hover {
      background: #d88aa3;
      transform: scale(1.05);
    }

    .signature {
      margin-top: 30px;
      font-style: italic;
    }

    .music {
      margin-top: 30px;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .heart {
      position: absolute;
      color: #f3a6bc;
      font-size: 20px;
      animation: float 6s infinite ease-in;
      opacity: 0.6;
    }

    @keyframes float {
      0% { transform: translateY(0); opacity: 0; }
      50% { opacity: 0.8; }
      100% { transform: translateY(-100vh); opacity: 0; }
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>Jasmin</h1>

    <p>
      Loving you feels like discovering something rare —  
      something soft, enchanting, and meant to be cherished.
    </p>

    <p>
      You are deeply valued, admired, and placed exactly where you belong —  
      on a pedestal in my heart.
    </p>

    <p>
      Being in love with you feels intentional, beautiful, and timeless.
    </p>

    <p>
      So today, and every day I choose you…
    </p>

    <div class="question">Will you be my Valentine? 💖</div>

    <div class="buttons">
      <button onclick="accept()">Yes, always 💕</button>
      <button onclick="accept()">Of course 🤍</button>
    </div>

    <div class="signature">
      — your forever Valentine, Sam
    </div>

    <div class="music">
      <iframe style="border-radius:12px"
        src="https://open.spotify.com/embed/track/1XvH5nQ5XzR2v0u1yq0d9Q"
        width="100%" height="80"
        frameBorder="0"
        allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
      </iframe>
    </div>
  </div>

  <script>
    function accept() {
      alert("Happy Valentine’s Day, my love 💘");
    }

    setInterval(() => {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.innerHTML = "💗";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.fontSize = Math.random() * 20 + 10 + "px";
      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 6000);
    }, 500);
  </script>

</body>
</html>
