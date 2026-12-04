<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PHONK ZONE 😈</title>
<style>
  :root {
    --bg: #07070a;
    --panel: #111116;
    --accent: #b026ff;
    --accent2: #ff2a6d;
    --text: #e8e8ee;
    --muted: #7a7a88;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { height: 100%; background: var(--bg); color: var(--text);
    font-family: "Segoe UI", Impact, system-ui, sans-serif; overflow: hidden; }

  /* ---------- Hintergrund: Troll Faces ---------- */
  #trolls { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
  .troll {
    position: absolute; opacity: .09; filter: drop-shadow(0 0 12px var(--accent));
    animation: drift linear infinite;
  }
  @keyframes drift {
    from { transform: translateY(110vh) rotate(0deg); }
    to   { transform: translateY(-30vh) rotate(360deg); }
  }

  /* ---------- Header ---------- */
  header {
    position: fixed; top: 0; left: 0; right: 0; z-index: 10;
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 24px; background: linear-gradient(#07070aee, #07070a00);
  }
  .logo { display: flex; align-items: center; gap: 10px;
    font-family: Impact, "Arial Black", sans-serif; font-size: 28px; letter-spacing: 3px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; background-clip: text; color: transparent; }
  .logo svg { width: 42px; height: 42px; animation: wobble 1.2s ease-in-out infinite; }
  @keyframes wobble { 0%,100% { transform: rotate(-8deg); } 50% { transform: rotate(8deg); } }
  .counter { color: var(--muted); font-size: 14px; letter-spacing: 2px; }

  /* ---------- Scroll-Container ---------- */
  #feed {
    position: relative; z-index: 1; height: 100vh; overflow-y: scroll;
    scroll-snap-type: y mandatory; scrollbar-width: none;
  }
  #feed::-webkit-scrollbar { display: none; }
  .slide {
    height: 100vh; scroll-snap-align: start; display: flex; flex-direction: column;
    align-items: center; justify-content: center; gap: 18px; padding: 80px 20px 40px;
  }
  .nr { font-family: Impact, sans-serif; font-size: 15px; letter-spacing: 6px; color: var(--accent2); }
  .title { font-family: Impact, "Arial Black", sans-serif; font-size: clamp(32px, 6vw, 64px);
    text-transform: uppercase; text-align: center; line-height: 1;
    text-shadow: 0 0 18px #b026ff88, 3px 3px 0 #000; }
  .artist { color: var(--muted); font-size: 18px; letter-spacing: 2px; margin-top: -8px; }
  .card {
    width: min(640px, 100%); background: var(--panel); border-radius: 16px; padding: 10px;
    border: 1px solid #2a2a35; box-shadow: 0 0 40px #b026ff22, 0 20px 60px #000;
    position: relative;
  }
  .card iframe { display: block; width: 100%; height: 352px; border: 0; border-radius: 12px; }
  .card .peek {
    position: absolute; width: 70px; height: 70px; right: -28px; top: -34px;
    transform: rotate(15deg); filter: drop-shadow(0 0 8px #000);
  }
  .hint { color: var(--muted); font-size: 13px; letter-spacing: 2px; animation: bounce 1.6s infinite; }
  @keyframes bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(6px); } }

  /* ---------- Eigenen Song hinzufügen ---------- */
  .add { width: min(640px, 100%); display: flex; gap: 8px; }
  .add input {
    flex: 1; padding: 14px; border-radius: 10px; border: 1px solid #2a2a35;
    background: var(--panel); color: var(--text); font-size: 15px;
  }
  .add input:focus { outline: 2px solid var(--accent); }
  .add button, .navbtn {
    padding: 14px 18px; border-radius: 10px; border: 0; cursor: pointer; font-weight: 700;
    background: linear-gradient(90deg, var(--accent), var(--accent2)); color: #fff;
  }
  .msg { color: var(--muted); font-size: 13px; min-height: 16px; }

  /* ---------- Navigation rechts ---------- */
  nav { position: fixed; right: 18px; top: 50%; transform: translateY(-50%); z-index: 10;
    display: flex; flex-direction: column; gap: 10px; }
  .navbtn { width: 48px; height: 48px; padding: 0; font-size: 20px; border-radius: 50%; }
  .navbtn:hover { filter: brightness(1.2); }
</style>
</head>
<body>

<!-- Troll-Face als wiederverwendbares SVG-Symbol (selbst gezeichnet) -->
<svg width="0" height="0" style="position:absolute">
  <symbol id="troll" viewBox="0 0 200 200">
    <path d="M30 70 Q25 20 95 15 Q170 12 178 70 Q190 120 160 160 Q120 195 70 180 Q20 160 22 115 Z"
          fill="#f4f4f4" stroke="#000" stroke-width="5"/>
    <!-- Augenbrauen -->
    <path d="M45 62 Q70 40 92 60" fill="none" stroke="#000" stroke-width="5" stroke-linecap="round"/>
    <path d="M112 58 Q140 36 165 58" fill="none" stroke="#000" stroke-width="5" stroke-linecap="round"/>
    <!-- Augen (zusammengekniffen) -->
    <path d="M50 78 Q70 66 90 78 Q70 84 50 78 Z" fill="#000"/>
    <path d="M115 76 Q138 64 160 76 Q138 82 115 76 Z" fill="#000"/>
    <!-- Falten -->
    <path d="M40 92 Q48 100 44 112" fill="none" stroke="#000" stroke-width="3"/>
    <path d="M170 90 Q162 100 168 112" fill="none" stroke="#000" stroke-width="3"/>
    <path d="M98 70 Q102 95 92 105 Q100 110 110 104" fill="none" stroke="#000" stroke-width="3"/>
    <!-- Grinsen -->
    <path d="M35 112 Q100 100 178 108 Q170 168 105 172 Q48 170 35 112 Z" fill="#fff" stroke="#000" stroke-width="5"/>
    <path d="M40 120 Q105 128 174 116" fill="none" stroke="#000" stroke-width="3"/>
    <path d="M58 116 L60 162 M78 120 L80 168 M98 122 L100 171 M118 122 L118 171 M138 120 L136 168 M156 117 L152 160"
          stroke="#000" stroke-width="3"/>
  </symbol>
</svg>

<div id="trolls"></div>

<header>
  <div class="logo"><svg><use href="#troll"/></svg>PHONK ZONE</div>
  <div class="counter" id="counter">1 / 1</div>
</header>

<main id="feed"></main>

<nav>
  <button class="navbtn" id="up" title="Vorheriger Song">▲</button>
  <button class="navbtn" id="down" title="Nächster Song">▼</button>
</nav>

<script>
  // Phonk-Songs (Spotify Track-IDs)
  const defaultSongs = [
    { id: "6qyS9qBy0mEk3qYaH8mPss", title: "Murder In My Mind", artist: "Kordhell" },
    { id: "3CLSHJv5aUROAN2vfOyCOh", title: "Close Eyes",        artist: "DVRST" },
    { id: "2ksyzVfU0WJoBpu8otr4pz", title: "Metamorphosis",     artist: "INTERWORLD" },
    { id: "6nqdgUTiWt4JbABDurkxMI", title: "Sahara",            artist: "Hensonn" },
    { id: "0iUrxveyNUBfj0cqjYEijt", title: "Neon Blade",        artist: "MoonDeity" },
    { id: "34lfu3S4fIcKZRNXzbdbo7", title: "Live Another Day",  artist: "Kordhell" },
    { id: "3D1lInDKQLZt2uodlsQrSQ", title: "Dein Song",         artist: "aus deiner alten Datei" },
    { type: "playlist", id: "37i9dQZF1DZ06evO2TeUdY", title: "This Is Phonk", artist: "Ganze Playlist" },
  ];

  // Eigene Songs bleiben im Browser gespeichert
  const saved = JSON.parse(localStorage.getItem("phonkSongs") || "[]");
  const songs = [...defaultSongs, ...saved];

  const feed = document.getElementById("feed");
  const counter = document.getElementById("counter");

  function trollSvg(cls) {
    return `<svg class="${cls}" viewBox="0 0 200 200"><use href="#troll"/></svg>`;
  }

  function render() {
    feed.innerHTML = "";
    songs.forEach((s, i) => {
      const type = s.type || "track";
      const sec = document.createElement("section");
      sec.className = "slide";
      sec.innerHTML = `
        <div class="nr">#${String(i + 1).padStart(2, "0")}</div>
        <h2 class="title"></h2>
        <div class="artist"></div>
        <div class="card">
          ${i % 2 === 0 ? trollSvg("peek") : ""}
          <iframe src="https://open.spotify.com/embed/${type}/${s.id}?theme=0"
            allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
            loading="lazy"></iframe>
        </div>
        ${i === 0 ? '<div class="hint">▼ SCROLL FÜR MEHR PHONK ▼</div>' : ""}`;
      sec.querySelector(".title").textContent = s.title;
      sec.querySelector(".artist").textContent = s.artist;
      feed.appendChild(sec);
    });

    // Letzte Seite: eigenen Song hinzufügen
    const add = document.createElement("section");
    add.className = "slide";
    add.innerHTML = `
      ${trollSvg("").replace("<svg", '<svg style="width:140px;height:140px"')}
      <h2 class="title">Problem? 😈</h2>
      <div class="artist">Füg deinen eigenen Phonk-Song hinzu</div>
      <form class="add" id="addForm">
        <input id="link" placeholder="Spotify-Link einfügen (open.spotify.com/track/...)">
        <button>ADD</button>
      </form>
      <div class="msg" id="msg"></div>`;
    feed.appendChild(add);

    document.getElementById("addForm").addEventListener("submit", e => {
      e.preventDefault();
      const val = document.getElementById("link").value.trim();
      const m = val.match(/(track|playlist|album)[\/:]([A-Za-z0-9]{22})/);
      const msg = document.getElementById("msg");
      if (!m) { msg.textContent = "Das ist kein gültiger Spotify-Link 🤡"; return; }
      const song = { type: m[1], id: m[2], title: "Eigener " + (m[1] === "track" ? "Song" : m[1]), artist: "von dir hinzugefügt" };
      saved.push(song);
      localStorage.setItem("phonkSongs", JSON.stringify(saved));
      songs.push(song);
      render();
      goTo(songs.length - 1);
    });
    updateCounter();
  }

  // ---------- Navigation ----------
  function currentIndex() { return Math.round(feed.scrollTop / feed.clientHeight); }
  function goTo(i) {
    const max = feed.children.length - 1;
    i = Math.max(0, Math.min(max, i));
    feed.scrollTo({ top: i * feed.clientHeight, behavior: "smooth" });
  }
  function updateCounter() {
    const i = Math.min(currentIndex() + 1, songs.length);
    counter.textContent = `${i} / ${songs.length}`;
  }
  feed.addEventListener("scroll", updateCounter);
  document.getElementById("up").onclick = () => goTo(currentIndex() - 1);
  document.getElementById("down").onclick = () => goTo(currentIndex() + 1);
  document.addEventListener("keydown", e => {
    if (e.target.tagName === "INPUT") return;
    if (e.key === "ArrowDown" || e.key === "j") { e.preventDefault(); goTo(currentIndex() + 1); }
    if (e.key === "ArrowUp"   || e.key === "k") { e.preventDefault(); goTo(currentIndex() - 1); }
  });

  // ---------- Fliegende Troll Faces im Hintergrund ----------
  const trolls = document.getElementById("trolls");
  for (let n = 0; n < 14; n++) {
    const size = 60 + Math.random() * 120;
    const el = document.createElement("div");
    el.className = "troll";
    el.innerHTML = trollSvg("");
    el.firstChild.setAttribute("width", size);
    el.firstChild.setAttribute("height", size);
    el.style.left = Math.random() * 100 + "vw";
    el.style.animationDuration = 14 + Math.random() * 20 + "s";
    el.style.animationDelay = -Math.random() * 30 + "s";
    trolls.appendChild(el);
  }

  render();
</script>
</body>
</html>
