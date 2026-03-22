<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anime Suggestion Hub</title>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Poppins:wght@300;500&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: radial-gradient(circle at top, #0f172a, #020617);
      color: #e5e7eb;
    }header {
  display: flex;
  justify-content: space-between;
  padding: 20px 40px;
  background: rgba(2,6,23,0.7);
  border-bottom: 1px solid rgba(56,189,248,0.2);
}

.logo {
  font-family: 'Orbitron';
  color: #38bdf8;
  font-size: 22px;
}

.hero {
  text-align: center;
  padding: 80px 20px;
  background: linear-gradient(rgba(2,6,23,0.7), rgba(2,6,23,0.9)), url('https://wallpaperaccess.com/full/19602.jpg') center/cover;
}

.hero h1 {
  font-size: 42px;
  color: #38bdf8;
  text-shadow: 0 0 20px rgba(56,189,248,0.7);
}

.search-box {
  margin-top: 20px;
}

input {
  padding: 10px;
  width: 250px;
  border-radius: 8px;
  border: none;
}

button {
  padding: 10px 15px;
  border-radius: 8px;
  border: none;
  background: #38bdf8;
  cursor: pointer;
  margin-left: 10px;
}

section {
  padding: 40px;
  text-align: center;
}

.grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}

.card {
  width: 200px;
  background: rgba(30,41,59,0.6);
  padding: 15px;
  border-radius: 15px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 0 20px rgba(56,189,248,0.3);
}

img {
  width: 100%;
  border-radius: 10px;
}

footer {
  text-align: center;
  padding: 20px;
  border-top: 1px solid rgba(56,189,248,0.2);
}

  </style>
</head>
<body><header>
  <div class="logo">ANIME.HUB</div>
</header><div class="hero">
  <h1>Find Your Next Anime ⚡</h1>
  <div class="search-box">
    <input type="text" id="search" placeholder="Search anime...">
    <button onclick="searchAnime()">Search</button>
  </div>
</div><section>
  <h2>Top Picks</h2>
  <div class="grid" id="animeList"><div class="card">
  <img src="https://cdn.myanimelist.net/images/anime/1208/94745.jpg">
  <h3>Attack on Titan</h3>
</div>

<div class="card">
  <img src="https://cdn.myanimelist.net/images/anime/1171/109222.jpg">
  <h3>Jujutsu Kaisen</h3>
</div>

<div class="card">
  <img src="https://cdn.myanimelist.net/images/anime/1337/99013.jpg">
  <h3>Solo Leveling</h3>
</div>

  </div>
</section><footer>
  © 2026 | Anime Hub by Ahaan 😈
</footer><script>
function searchAnime() {
  let input = document.getElementById('search').value.toLowerCase();
  let cards = document.querySelectorAll('.card');

  cards.forEach(card => {
    let title = card.innerText.toLowerCase();
    card.style.display = title.includes(input) ? 'block' : 'none';
  });
}
</script></body>
</html>
