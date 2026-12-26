
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Another Year With You ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  background: radial-gradient(circle at top, #512044, #1c1028 65%, #100817);
  color: #fff5fa;
  font-family: 'Poppins', sans-serif;
  overflow-x: hidden;
}

/* PAGE 1 */

.container {
  width: 100%;
  max-width: 850px;
  margin: auto;
  padding: 25px 20px;
  text-align: center;
}

.hero {
  min-height: 90vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.heart-scene {
  width: 250px;
  height: 250px;
  display: grid;
  place-items: center;
  position: relative;
  margin-bottom: 25px;
}

.heart {
  position: relative;
  width: 95px;
  height: 95px;
  background: linear-gradient(135deg, #ffb0d0, #f23883);
  transform: rotate(-45deg);
  border-radius: 12px;
  animation: beat 1.4s infinite;
  box-shadow: 0 0 35px #ff4e9d, 0 0 80px #ff4e9d66;
  z-index: 2;
}

.heart::before,
.heart::after {
  content: "";
  position: absolute;
  width: 95px;
  height: 95px;
  background: inherit;
  border-radius: 50%;
}

.heart::before {
  top: -48px;
  left: 0;
}

.heart::after {
  left: 48px;
  top: 0;
}

.heart span {
  position: absolute;
  transform: rotate(45deg);
  top: 27px;
  left: 34px;
  z-index: 3;
  font-size: 35px;
  color: white;
}

.orbit {
  position: absolute;
  width: 220px;
  height: 220px;
  border: 1px solid #ff9fc466;
  border-radius: 50%;
  animation: rotate 10s linear infinite;
}

.orbit.two {
  width: 180px;
  height: 180px;
  border-style: dashed;
  animation-direction: reverse;
  animation-duration: 14s;
}

.float {
  position: absolute;
  color: #ff9ac4;
  font-size: 25px;
  animation: float 3s ease-in-out infinite;
}

.f1 { top: 15px; left: 15px; }
.f2 { right: 5px; top: 70px; animation-delay: 1s; }
.f3 { bottom: 10px; left: 35px; animation-delay: 1.5s; }

.sparkle {
  position: absolute;
  color: white;
  font-size: 24px;
  animation: twinkle 2s infinite;
}

.s1 { right: 35px; bottom: 25px; }
.s2 { left: 35px; top: 55px; animation-delay: 1s; }

.tag {
  color: #ffacd0;
  letter-spacing: 4px;
  font-size: 11px;
  margin-bottom: 15px;
}

h1 {
  font-size: clamp(38px, 8vw, 65px);
  line-height: 1.2;
}

h1 span {
  display: block;
  color: #ff9dc5;
  font-family: 'Dancing Script', cursive;
  font-size: 1.25em;
}

.year {
  margin-top: 20px;
  letter-spacing: 4px;
  color: #ffd5e6;
}

.message {
  margin: 30px auto 80px;
  padding: 35px 25px;
  max-width: 680px;
  background: #ffffff0c;
  border: 1px solid #ff9fc444;
  border-radius: 25px;
  box-shadow: 0 15px 50px #00000030;
}

.message .symbol {
  font-size: 42px;
  color: #ff8fba;
}

h2 {
  font-family: 'Dancing Script', cursive;
  font-size: 38px;
  color: #ffafd0;
  margin: 12px 0 20px;
}

.message p {
  font-size: 14px;
  line-height: 2;
  color: #f7dce8;
  font-weight: 300;
}

.poetry {
  margin: 70px auto;
}

.poetry-card {
  max-width: 600px;
  margin: auto;
  padding: 30px 20px;
  background: linear-gradient(145deg, #48203e, #29142f);
  border: 1px solid #ff9fc455;
  border-radius: 22px;
  box-shadow: 0 15px 45px #00000040;
}

.poetry-card p {
  font-family: 'Dancing Script', cursive;
  font-size: clamp(20px, 4vw, 27px);
  line-height: 1.8;
  color: #ffe2ee;
}

.next {
  padding: 40px 0 55px;
}

.next p {
  font-size: 13px;
  color: #e9c8d8;
  margin-bottom: 25px;
}

.next a {
  display: inline-block;
  padding: 15px 28px;
  background: linear-gradient(100deg, #ff6fa8, #e83e86);
  border-radius: 50px;
  color: white;
  text-decoration: none;
  font-size: 14px;
  font-weight: 600;
  box-shadow: 0 8px 30px #ff4b9560;
  transition: .3s;
}

.next a:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px #ff4b9590;
}

footer {
  padding: 20px;
  color: #cba7ba;
  font-size: 11px;
}

/* PAGE 2 */

#page2 {
  display: none;
  min-height: 100vh;
  padding: 35px 16px 60px;
  text-align: center;
  background: radial-gradient(circle at top, #68234e, #21102f 65%, #100817);
  position: relative;
  overflow: hidden;
}

#page2.active {
  display: block;
  animation: pageReveal 1s ease both;
}

@keyframes pageReveal {
  from { opacity: 0; transform: scale(.92); filter: blur(12px); }
  to { opacity: 1; transform: scale(1); filter: blur(0); }
}

/* PAGE 2 OPENING ANIMATION */

#loveIntro {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: radial-gradient(circle, #76234f, #17091f 75%);
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

#loveIntro.show {
  display: flex;
  animation: introAppear .6s ease both;
}

#loveIntro.hide {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
  transition: opacity 1s, visibility 1s;
}

@keyframes introAppear {
  from { opacity: 0; }
  to { opacity: 1; }
}

.intro-heart {
  font-size: 100px;
  filter: drop-shadow(0 0 25px #ff70ad);
  animation: introHeart 1.5s ease-in-out infinite;
  z-index: 2;
}

.intro-ring {
  position: absolute;
  width: 170px;
  height: 170px;
  border: 2px solid #ffacd0;
  border-radius: 50%;
  animation: ringExpand 2s ease-out infinite;
}

.intro-ring:nth-child(2) {
  animation-delay: .7s;
}

.intro-text {
  color: #ffd6e9;
  font-family: 'Dancing Script', cursive;
  font-size: 32px;
  margin-top: 35px;
  animation: textGlow 2s infinite;
}

.intro-small {
  color: #ffb8d5;
  font-size: 10px;
  letter-spacing: 4px;
  margin-top: 12px;
}

@keyframes introHeart {
  0%, 100% { transform: scale(.8) rotate(-10deg); }
  50% { transform: scale(1.2) rotate(10deg); }
}

@keyframes ringExpand {
  from { transform: scale(.5); opacity: 1; }
  to { transform: scale(2.3); opacity: 0; }
}

@keyframes textGlow {
  50% { text-shadow: 0 0 25px #ff72ae; }
}

/* GAME */

#page2 .p2-label {
  color: #ffb4d2;
  font-size: 10px;
  letter-spacing: 4px;
}

#page2 h1 {
  font-family: 'Dancing Script', cursive;
  font-size: clamp(40px, 8vw, 60px);
  color: #ffacd0;
  margin: 12px 0;
  text-shadow: 0 0 25px #ff62a766;
}

#page2 .p2-subtitle {
  color: #f4d5e5;
  font-size: 13px;
  line-height: 1.9;
  margin-bottom: 25px;
}

.p2-stats {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin: 25px 0;
  flex-wrap: wrap;
}

.p2-stat {
  min-width: 115px;
  padding: 12px 20px;
  border: 1px solid #ff9fc455;
  border-radius: 15px;
  background: #ffffff0d;
}

.p2-stat span {
  display: block;
  color: #eabbd4;
  font-size: 10px;
  letter-spacing: 2px;
}

.p2-stat strong {
  display: block;
  font-size: 21px;
  color: white;
  margin-top: 5px;
}

.p2-board {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  width: 100%;
  max-width: 460px;
  margin: 25px auto;
  perspective: 1000px;
}

.p2-card {
  aspect-ratio: 1 / 1.1;
  cursor: pointer;
  perspective: 900px;
  -webkit-tap-highlight-color: transparent;
}

.p2-inner {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform .65s cubic-bezier(.2,.8,.2,1);
}

.p2-card.flipped .p2-inner,
.p2-card.matched .p2-inner {
  transform: rotateY(180deg);
}

.p2-face {
  position: absolute;
  inset: 0;
  border-radius: 16px;
  display: grid;
  place-items: center;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}

.p2-front {
  background: linear-gradient(145deg, #71325e, #32183f);
  border: 1px solid #ffacd0;
  color: #ffb7d4;
  font-size: 34px;
  box-shadow: 0 5px 22px #0005, inset 0 0 18px #ff9bc422;
}

.p2-back {
  transform: rotateY(180deg);
  background: linear-gradient(145deg, #ffc3dc, #ed5798);
  border: 2px solid #ffe6f0;
  font-size: clamp(25px, 7vw, 40px);
  box-shadow: 0 0 25px #ff72ae66;
}

.p2-card.matched .p2-back {
  background: linear-gradient(145deg, #fff0f7, #ff8cbe);
}

.p2-instruction {
  color: #eac9dc;
  font-size: 12px;
  margin: 25px 0;
}

.p2-reset {
  padding: 12px 27px;
  border-radius: 40px;
  border: 1px solid #ffacd0;
  background: #ffffff10;
  color: #ffacd0;
  font-family: inherit;
  cursor: pointer;
  font-size: 12px;
}

/* MATCH POPUP */

#p2Popup {
  position: fixed;
  inset: 0;
  z-index: 10001;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background: #100817cc;
  backdrop-filter: blur(10px);
  opacity: 0;
  visibility: hidden;
  transition: .4s;
}

#p2Popup.show {
  opacity: 1;
  visibility: visible;
}

.p2-popup-card {
  max-width: 340px;
  width: 100%;
  padding: 35px 22px;
  border-radius: 25px;
  border: 1px solid #ffacd0;
  background: linear-gradient(145deg, #68234f, #29133b);
  box-shadow: 0 0 60px #ff4b9d66;
  transform: scale(.5) rotate(-8deg);
  transition: .5s cubic-bezier(.2,.8,.2,1);
}

#p2Popup.show .p2-popup-card {
  transform: scale(1) rotate(0);
}

.p2-popup-heart {
  font-size: 55px;
  animation: introHeart 1s infinite;
}

.p2-popup-card h2 {
  color: #ffafd0;
  font-family: 'Dancing Script', cursive;
  font-size: 40px;
  margin: 12px 0;
}

.p2-popup-card p {
  color: #ffe1ed;
  font-size: 13px;
  line-height: 1.9;
}

.p2-close {
  margin-top: 22px;
  padding: 11px 25px;
  border: 0;
  border-radius: 30px;
  background: linear-gradient(100deg, #ff70aa, #e83c86);
  color: white;
  cursor: pointer;
}

/* FINAL CELEBRATION */

#p2Celebration {
  position: fixed;
  inset: 0;
  z-index: 10002;
  background: radial-gradient(circle, #622048, #16091f 75%);
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 20px;
  opacity: 0;
  visibility: hidden;
  transition: .7s;
  overflow: hidden;
}

#p2Celebration.show {
  opacity: 1;
  visibility: visible;
}

.p2-final-content {
  position: relative;
  z-index: 3;
  max-width: 420px;
  transform: scale(.5);
  transition: .8s;
}

#p2Celebration.show .p2-final-content {
  transform: scale(1);
}

.p2-final-heart {
  font-size: 85px;
  animation: introHeart 1s infinite;
  filter: drop-shadow(0 0 25px #ff58a1);
}

.p2-final-content h2 {
  color: #ffafd0;
  font-family: 'Dancing Script', cursive;
  font-size: 48px;
  margin: 15px 0;
}

.p2-final-content p {
  color: #ffe0ed;
  font-size: 13px;
  line-height: 2;
}

.p2-next {
  display: inline-block;
  margin-top: 25px;
  padding: 14px 25px;
  background: linear-gradient(100deg, #ff70aa, #e83c86);
  color: white;
  border-radius: 40px;
  text-decoration: none;
  font-size: 13px;
}

.p2-confetti {
  position: absolute;
  top: -20px;
  width: 9px;
  height: 15px;
  animation: p2Fall 3s linear infinite;
}

@keyframes p2Fall {
  to { transform: translateY(110vh) rotate(720deg); }
}

@keyframes beat {
  0%, 100% { transform: rotate(-45deg) scale(1); }
  50% { transform: rotate(-45deg) scale(1.13); }
}

@keyframes rotate {
  to { transform: rotate(360deg); }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-18px); }
}

@keyframes twinkle {
  0%, 100% { opacity: .3; transform: scale(.7); }
  50% { opacity: 1; transform: scale(1.3); }
}

@media(max-width: 600px) {
  .hero { min-height: 80vh; }
  .heart-scene { transform: scale(.85); margin-bottom: 5px; }
  .message { padding: 28px 18px; }
  .message p { font-size: 13px; }
}

@media(max-width: 420px) {
  .p2-board { gap: 8px; }
  .p2-face { border-radius: 12px; }
  .p2-stat { min-width: 100px; }
}
</style>
</head>

<body>

<!-- PAGE 1 -->

<main class="container" id="page1">

  <section class="hero">

    <div class="heart-scene">
      <div class="orbit"></div>
      <div class="orbit two"></div>
      <div class="heart"><span>♥</span></div>
      <div class="float f1">♥</div>
      <div class="float f2">♥</div>
      <div class="float f3">♥</div>
      <div class="sparkle s1">✦</div>
      <div class="sparkle s2">✧</div>
    </div>

    <p class="tag">A LITTLE NEW YEAR SURPRISE</p>

    <h1>
      Another Year,
      <span>With You ❤️</span>
    </h1>

    <p class="year">WELCOME, 2027 ✨</p>

  </section>

  <section class="message">
    <div class="symbol">♡</div>
    <h2>My Favourite Person</h2>

    <p>
      Ek aur naya saal aa raha hai, aur meri sabse pyari
      khwahish bas itni si hai ke is saal bhi tum mere saath raho.
      Naye din hon, naye sapne hon, naye challenges hon,
      lekin har kahani mein tumhara saath ho.

      <br><br>

      Mujhe nahi pata aane wala saal hamare liye kya lekar aayega,
      lekin itna zaroor pata hai ke main har khushi, har mushkil
      aur har chhoti si baat tumhare saath share karna chahta hoon.

      <br><br>

      Here's to another year of us. ❤️
    </p>
  </section>

  <section class="poetry">
    <p class="tag">JUST FOR YOU</p>
    <h2>Ek Chhoti Si Shayari 🌙</h2>

    <div class="poetry-card">
      <p>
        Naya saal aaye toh bas itni si dua hai,<br>
        Har subah meri, aapke naam se shuru ho.

        <br><br>

        Na chaand ki zid hai, na sitaaron ki khwahish,<br>
        Bas har safar mein tera mera saath ho.

        <br><br>

        Kabhi hans ke ladna, kabhi rooth ke manana,<br>
        Har saal yunhi ek doosre ka ho jaana. ❤️
      </p>
    </div>
  </section>

  <section class="next">
    <p>Our little journey has just begun...</p>

    <a href="#page2" onclick="openPage2(); return false;">
      Let's Begin Our Story ♡ →
    </a>
  </section>

  <footer>Made with love, just for you ❤️</footer>

</main>

<!-- PAGE 2 OPENING ANIMATION -->

<div id="loveIntro">
  <div class="intro-ring"></div>
  <div class="intro-ring"></div>
  <div class="intro-heart">💗</div>
  <div class="intro-text">A Little Game of Love</div>
  <div class="intro-small">MADE WITH ALL MY HEART</div>
</div>

<!-- PAGE 2 MEMORY GAME -->

<section id="page2">

  <p class="p2-label">OUR LITTLE WORLD • LEVEL 02</p>

  <h1>Find Our Love 💗</h1>

  <p class="p2-subtitle">
    Har card ke peeche chhupa hai ek pyaara surprise...
    <br>Let's find our little moments together! 🥹
  </p>

  <div class="p2-stats">
    <div class="p2-stat">
      <span>MOVES</span>
      <strong id="p2Moves">0</strong>
    </div>

    <div class="p2-stat">
      <span>LOVE PAIRS</span>
      <strong id="p2Pairs">0 / 6</strong>
    </div>
  </div>

  <div class="p2-board" id="p2Board"></div>

  <p class="p2-instruction">
    Tap two cards and find their matching pair. ♡
  </p>

  <button class="p2-reset" onclick="p2StartGame()">
    ↻ Play Again
  </button>

</section>

<!-- MATCH POPUP -->

<div id="p2Popup">
  <div class="p2-popup-card">
    <div class="p2-popup-heart">💖</div>
    <h2 id="p2PopupTitle">My Jaan</h2>
    <p id="p2PopupText">You make my world beautiful.</p>

    <button class="p2-close" onclick="p2ClosePopup()">
      Awww, My Love ❤️
    </button>
  </div>
</div>

<!-- FINAL CELEBRATION -->

<div id="p2Celebration">
  <div class="p2-final-content">
    <div class="p2-final-heart">💖</div>
    <h2>You Found Every Love!</h2>

    <p>
      Dekha meri jaan? Har chhoti si cheez mein
      hamari apni ek kahani chhupi hai.

      <br><br>

      Game khatam ho gaya, lekin hamari story
      abhi bohat baaki hai. ❤️
    </p>

    <a href="#page3" class="p2-next" onclick="openPage3(); return false;">
      Next Surprise Coming Soon 💗
    </a>
  </div>
</div>

<script>
/* OPEN PAGE 2 */

function openPage2() {
  document.getElementById("page1").style.display = "none";

  const page = document.getElementById("page2");
  page.classList.add("active");

  window.scrollTo(0, 0);

  p2StartGame();

  const intro = document.getElementById("loveIntro");
  intro.classList.remove("hide");
  intro.classList.add("show");

  setTimeout(() => {
    intro.classList.add("hide");
  }, 3000);
}

/* MEMORY GAME */

const p2Symbols = ["💌", "🌹", "🧸", "💍", "🌙", "💖"];

const p2Messages = [
  ["My Jaan", "Tum meri life ka sabse pyaara hissa ho. ❤️"],
  ["My Bubu", "Tumhari smile meri favourite feeling hai. 🥹"],
  ["My Love", "Tum ho toh har din special lagta hai. 💗"],
  ["My Princess", "Meri har dua mein tumhari khushi hai. 👑"],
  ["My Moon", "Tum meri andheri raaton ka chaand ho. 🌙"],
  ["My Forever", "Har naye saal mein bas tumhara saath chahiye. 💍"]
];

let firstCard = null;
let secondCard = null;
let locked = false;
let moves = 0;
let pairs = 0;

const board = document.getElementById("p2Board");

function p2StartGame() {
  board.innerHTML = "";

  firstCard = null;
  secondCard = null;
  locked = false;
  moves = 0;
  pairs = 0;

  document.getElementById("p2Moves").textContent = "0";
  document.getElementById("p2Pairs").textContent = "0 / 6";

  document.getElementById("p2Popup").classList.remove("show");
  document.getElementById("p2Celebration").classList.remove("show");

  let cards = [...p2Symbols, ...p2Symbols];

  for (let i = cards.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [cards[i], cards[j]] = [cards[j], cards[i]];
  }

  cards.forEach(symbol => {
    const card = document.createElement("div");
    card.className = "p2-card";
    card.dataset.symbol = symbol;

    card.innerHTML = `
      <div class="p2-inner">
        <div class="p2-face p2-front">♡</div>
        <div class="p2-face p2-back">${symbol}</div>
      </div>
    `;

    card.addEventListener("click", () => p2Flip(card));
    board.appendChild(card);
  });
}

function p2Flip(card) {
  if (
    locked ||
    card === firstCard ||
    card.classList.contains("matched") ||
    card.classList.contains("flipped")
  ) return;

  card.classList.add("flipped");

  if (!firstCard) {
    firstCard = card;
    return;
  }

  secondCard = card;
  moves++;

  document.getElementById("p2Moves").textContent = moves;

  if (firstCard.dataset.symbol === secondCard.dataset.symbol) {
    p2Match();
  } else {
    locked = true;

    setTimeout(() => {
      firstCard.classList.remove("flipped");
      secondCard.classList.remove("flipped");
      p2ResetTurn();
    }, 950);
  }
}

function p2Match() {
  const index = p2Symbols.indexOf(firstCard.dataset.symbol);

  firstCard.classList.add("matched");
  secondCard.classList.add("matched");

  pairs++;

  document.getElementById("p2Pairs").textContent = pairs + " / 6";

  locked = true;

  document.getElementById("p2PopupTitle").textContent =
    p2Messages[index][0];

  document.getElementById("p2PopupText").textContent =
    p2Messages[index][1];

  document.getElementById("p2Popup").classList.add("show");

  p2ResetTurn();

  if (pairs === 6) {
    setTimeout(() => {
      document.getElementById("p2Popup").classList.remove("show");
      p2ShowCelebration();
    }, 1600);
  }
}

function p2ResetTurn() {
  firstCard = null;
  secondCard = null;
  locked = false;
}

function p2ClosePopup() {
  document.getElementById("p2Popup").classList.remove("show");
}

function p2ShowCelebration() {
  const area = document.getElementById("p2Celebration");
  area.classList.add("show");

  if (area.querySelectorAll(".p2-confetti").length > 0) return;

  for (let i = 0; i < 70; i++) {
    const piece = document.createElement("div");
    piece.className = "p2-confetti";

    piece.style.left = Math.random() * 100 + "%";

    piece.style.background = [
      "#ff79ae", "#ffd3e7", "#ffffff", "#d99bff", "#ffda82"
    ][i % 5];

    piece.style.animationDelay = Math.random() * 2 + "s";
    piece.style.animationDuration = (2 + Math.random() * 3) + "s";

    area.appendChild(piece);
  }
}
</script>


<!-- =============== PAGE 3 COMPLETE CODE =============== -->

<style>
#page3 {
    display: none;
    min-height: 100vh;
    box-sizing: border-box;
    padding: 35px 16px 60px;
    text-align: center;
    color: white;
    background: radial-gradient(ellipse at top, #642451, #21102f 60%, #100b1b);
    overflow: hidden;
}

#page3.active {
    display: block;
    animation: p3Enter 1s ease both;
}

@keyframes p3Enter {
    from { opacity: 0; transform: scale(.9); }
    to { opacity: 1; transform: scale(1); }
}

#p3Intro {
    position: fixed;
    inset: 0;
    z-index: 999999;
    background: radial-gradient(circle, #70285f, #160d24 75%);
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
}

#p3Intro.show { display: flex; }

#p3Intro.hide {
    animation: p3Fade 1s forwards;
}

@keyframes p3Fade {
    to { opacity: 0; visibility: hidden; }
}

.p3Heart {
    font-size: 100px;
    filter: drop-shadow(0 0 25px #ff4d9d);
    animation: p3Beat 1.2s infinite;
}

@keyframes p3Beat {
    0%,100% { transform: scale(1); }
    25% { transform: scale(1.25); }
    50% { transform: scale(1); }
    75% { transform: scale(1.15); }
}

.p3IntroText {
    color: #ffd1e8;
    font-family: Georgia, serif;
    font-size: 23px;
    margin-top: 25px;
    letter-spacing: 2px;
    text-shadow: 0 0 20px #ff3e9d;
}

.p3Heading {
    font-family: Georgia, serif;
    font-size: 34px;
    color: #ffd1e8;
    margin: 20px 0 10px;
    text-shadow: 0 0 15px #ff4d9d;
}

.p3Sub {
    color: #e9c5df;
    font-size: 15px;
    line-height: 1.8;
    margin-bottom: 30px;
}

.p3Card {
    max-width: 430px;
    margin: 18px auto;
    padding: 22px 18px;
    border: 1px solid rgba(255,182,218,.4);
    border-radius: 20px;
    background: linear-gradient(145deg, rgba(255,255,255,.13), rgba(255,105,180,.08));
    box-shadow: 0 8px 30px rgba(0,0,0,.25);
    cursor: pointer;
    transition: .35s;
    perspective: 1000px;
}

.p3Card:active { transform: scale(.97); }

.p3CardTitle {
    color: #ffd1e8;
    font-size: 19px;
    font-weight: bold;
}

.p3Hint {
    margin-top: 9px;
    color: #d9b4d1;
    font-size: 13px;
}

.p3Poem {
    max-height: 0;
    opacity: 0;
    overflow: hidden;
    transform: rotateX(-90deg);
    transform-origin: top;
    transition: max-height .8s ease, opacity .6s ease, transform .8s ease, margin .6s ease;
    color: #fff0f7;
    line-height: 1.9;
    font-size: 15px;
    white-space: pre-line;
}

.p3Card.open .p3Poem {
    max-height: 280px;
    opacity: 1;
    transform: rotateX(0);
    margin-top: 18px;
}

.p3Card.open {
    border-color: #ff9ccc;
    box-shadow: 0 0 25px rgba(255,87,165,.3);
}

.p3Next {
    margin-top: 30px;
    padding: 15px 30px;
    border: none;
    border-radius: 30px;
    background: linear-gradient(90deg, #ff4d9d, #b84dff);
    color: white;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 0 20px rgba(255,77,157,.4);
}

.p3Floating {
    position: fixed;
    bottom: -30px;
    pointer-events: none;
    z-index: 3;
    animation: p3Float 6s linear forwards;
}

@keyframes p3Float {
    to { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
}

@media(max-width:480px) {
    .p3Heading { font-size: 29px; }
    .p3Heart { font-size: 85px; }
}
</style>

<div id="page3">

    <div id="p3Intro">
        <div class="p3Heart">💗</div>
        <div class="p3IntroText">A Little Poetry For My Begam</div>
    </div>

    <h1 class="p3Heading">Tap to Reveal 💌</h1>
    <p class="p3Sub">
        Kuch alfaaz sirf tumhare liye...
        <br>Har box mein chhupa hai mera dil ❤️
    </p>

    <div class="p3Card" onclick="p3Toggle(this)">
        <div class="p3CardTitle">🌹 Mere Dil Ki Baat</div>
        <div class="p3Hint">Tap to open your surprise ✨</div>
        <div class="p3Poem">
Tum paas ho to har lamha khaas lagta hai,
Tumhari muskurahat se din roshan lagta hai.

Na chaand ki khwahish, na sitaron ki talab,
Mujhe bas tumhara saath chahiye har pal. ❤️
        </div>
    </div>

    <div class="p3Card" onclick="p3Toggle(this)">
        <div class="p3CardTitle">🌙 Meri Chandni</div>
        <div class="p3Hint">Tap to reveal 💕</div>
        <div class="p3Poem">
Tumhari baaton mein ek alag si mithaas hai,
Tumhari hansi mere dil ke bohat paas hai.

Kabhi naraz ho, kabhi mujhse rooth jao,
Bas mujhse door jaane ka khayal bhi na lao. 🥹
        </div>
    </div>

    <div class="p3Card" onclick="p3Toggle(this)">
        <div class="p3CardTitle">🧸 Meri Bubu Dudu</div>
        <div class="p3Hint">Open this little memory 💗</div>
        <div class="p3Poem">
Kabhi nok jhok, kabhi pyaar ki baatein,
Kabhi choti choti si meethi mulaqatein.

Har din perfect ho zaroori to nahi,
Par tum saath ho to kami kuch bhi nahi. ❤️
        </div>
    </div>

    <div class="p3Card" onclick="p3Toggle(this)">
        <div class="p3CardTitle">💍 Hamesha Tum</div>
        <div class="p3Hint">One more surprise for you 💌</div>
        <div class="p3Poem">
Waqt badle, mausam badlein,
Humare din aur saal badlein.

Meri ek hi dua rahe har baar,
Tumhara haath rahe mere haath mein yaar. ♾️
        </div>
    </div>

    <div class="p3Card" onclick="p3Toggle(this)">
        <div class="p3CardTitle">💖 Sirf Tumhare Liye</div>
        <div class="p3Hint">Last poetry... open me 🥺</div>
        <div class="p3Poem">
Tum meri kahani ka woh haseen hissa ho,
Jise main kabhi khatam nahi hone dena chahta.

Aaj bhi tum, kal bhi tum,
Aur meri har aane wali dua mein bhi tum. ❤️
        </div>
    </div>

    <button class="p3Next" onclick="p3NextPage()">
        Continue Our Story 💞
    </button>

</div>

<script>
/* PAGE 3 NAVIGATION */

function openPage3() {
    const page2 = document.getElementById("page2");
    const page3 = document.getElementById("page3");
    const celebration = document.getElementById("p2Celebration");

    if (!page2 || !page3) {
        alert("Page 3 load nahi ho saka. HTML placement check karo.");
        return;
    }

    if (celebration) celebration.classList.remove("show");

    page2.style.display = "none";
    page2.classList.remove("active");

    page3.style.display = "block";
    page3.classList.remove("active");

    void page3.offsetWidth;
    page3.classList.add("active");

    window.scrollTo(0, 0);

    const intro = document.getElementById("p3Intro");
    intro.classList.remove("hide");
    intro.classList.add("show");

    setTimeout(function() {
        intro.classList.add("hide");

        setTimeout(function() {
            intro.classList.remove("show", "hide");
        }, 1000);
    }, 3000);
}

function p3Toggle(card) {
    card.classList.toggle("open");
}

function p3CreateHeart() {
    if (document.getElementById("page3").style.display === "none") return;

    const heart = document.createElement("div");
    heart.className = "p3Floating";
    heart.textContent = ["💗", "💕", "💖", "❤️"][
        Math.floor(Math.random() * 4)
    ];
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (15 + Math.random() * 20) + "px";

    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 6000);
}

if (!window.p3HeartTimer) {
    window.p3HeartTimer = setInterval(p3CreateHeart, 1200);
}

function p3NextPage() {
    alert("Page 4 will be connected here next! ❤️");
}

</script>

<!-- =============== END PAGE 3 =============== -->

</body>
</html>

<!-- =============== PAGE 4 START =============== -->

<style>
#page4 {
    display: none;
    min-height: 100vh;
    box-sizing: border-box;
    padding: 35px 16px 55px;
    text-align: center;
    color: #fff;
    font-family: 'Poppins', sans-serif;
    background:
        radial-gradient(circle at top, #64264e 0%, transparent 45%),
        linear-gradient(145deg, #170b20, #35132e, #160d25);
    overflow: hidden;
    position: relative;
}

#page4 .p4Title {
    font-family: 'Georgia', serif;
    font-size: 30px;
    color: #ffd5e8;
    margin: 12px 0;
    text-shadow: 0 0 18px #ff6ca8;
}

#page4 .p4Sub {
    color: #f5c4dc;
    font-size: 14px;
    margin-bottom: 25px;
}

#page4 .p4Lock {
    max-width: 340px;
    margin: 25px auto;
    padding: 25px 20px;
    border: 1px solid #e99ac2;
    border-radius: 25px;
    background: rgba(255,255,255,.09);
    box-shadow: 0 0 35px rgba(255,90,160,.2);
    backdrop-filter: blur(10px);
}

#page4 .p4Display {
    background: rgba(0,0,0,.3);
    border: 1px solid #e99ac2;
    border-radius: 12px;
    padding: 15px;
    margin: 15px 0 20px;
    font-size: 27px;
    letter-spacing: 13px;
    color: #ffd5e8;
    min-height: 32px;
}

#page4 .p4Keypad {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
}

#page4 .p4Key {
    border: 1px solid rgba(255,210,230,.5);
    border-radius: 15px;
    padding: 15px 5px;
    background: linear-gradient(145deg,#873d6b,#502345);
    color: white;
    font-size: 22px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 5px 12px #160b1b;
    transition: .2s;
}

#page4 .p4Key:active {
    transform: scale(.9);
}

#page4 .p4Message {
    min-height: 42px;
    margin-top: 18px;
    color: #ffd1e5;
    font-size: 14px;
    line-height: 1.6;
}

#page4 .p4Letter {
    display: none;
    max-width: 650px;
    margin: 30px auto;
    padding: 28px 22px;
    border: 1px solid #f4b6d4;
    border-radius: 22px;
    background: linear-gradient(145deg,#fff0f6,#ffe0ed);
    color: #54223e;
    box-shadow: 0 0 35px rgba(255,130,190,.25);
    text-align: left;
    animation: p4LetterIn 1s ease both;
}

#page4 .p4Letter h2 {
    text-align: center;
    color: #a52e69;
    font-family: Georgia,serif;
}

#page4 .p4Letter p {
    line-height: 1.9;
    font-size: 15px;
}

#page4 .p4Letter .p4Sign {
    text-align: right;
    color: #a52e69;
    font-weight: bold;
    font-size: 18px;
}

#page4 .p4Action {
    display: block;
    width: 100%;
    max-width: 300px;
    margin: 16px auto 0;
    padding: 14px;
    border: none;
    border-radius: 30px;
    background: linear-gradient(90deg,#ff75ad,#d83c82);
    color: white;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 5px 18px rgba(255,80,160,.3);
}

#page4 .p4Back {
    background: transparent;
    border: 1px solid #f5b4d3;
    box-shadow: none;
}

#page4 .p4Heart {
    font-size: 42px;
    animation: p4Beat 1.2s infinite;
}

@keyframes p4Beat {
    50% { transform: scale(1.2); }
}

@keyframes p4LetterIn {
    from { opacity: 0; transform: translateY(35px) scale(.95); }
    to { opacity: 1; transform: translateY(0) scale(1); }
}

@media(max-width:400px) {
    #page4 .p4Title { font-size: 25px; }
    #page4 .p4Lock { padding: 20px 15px; }
}
</style>

<section id="page4">

    <div class="p4Heart">🔐</div>

    <h1 class="p4Title">A Secret Just For You</h1>
    <p class="p4Sub">
        Some feelings are too special to be opened by everyone... 💗
        <br>Enter our secret password, Bubu Dudu.
    </p>

    <div class="p4Lock" id="p4Lock">

        <div style="font-size:35px;">💌</div>
        <h3 style="color:#ffd5e8;">Our Little Secret</h3>
        <p style="font-size:13px;color:#f5c4dc;">
            Enter the 4-digit password
        </p>

        <div class="p4Display" id="p4Display">••••</div>

        <div class="p4Keypad">
            <button class="p4Key" onclick="p4Press('1')">1</button>
            <button class="p4Key" onclick="p4Press('2')">2</button>
            <button class="p4Key" onclick="p4Press('3')">3</button>
            <button class="p4Key" onclick="p4Press('4')">4</button>
            <button class="p4Key" onclick="p4Press('5')">5</button>
            <button class="p4Key" onclick="p4Press('6')">6</button>
            <button class="p4Key" onclick="p4Press('7')">7</button>
            <button class="p4Key" onclick="p4Press('8')">8</button>
            <button class="p4Key" onclick="p4Press('9')">9</button>
            <button class="p4Key" onclick="p4Clear()">⌫</button>
            <button class="p4Key" onclick="p4Press('0')">0</button>
            <button class="p4Key" onclick="p4Check()">✓</button>
        </div>

        <div class="p4Message" id="p4Message">
            Only my favourite person knows this password. 🥺
        </div>
    </div>

    <div class="p4Letter" id="p4Letter">

        <h2>❤️ Meri Pyari Begam ❤️</h2>

        <p>
            Finally! Meri favourite person ne apna secret unlock kar liya. 🥹
        </p>

        <p>
            Meri jaan, main shayad har baar apni feelings perfect words mein
            express nahi kar pata. Kabhi late reply, kabhi choti si baat par
            narazgi, kabhi meri zid aur kabhi tumhari narazgi...
            Lekin in sab ke bawajood ek baat kabhi nahi badli:
            <b>tum mere liye bohat special ho.</b>
        </p>

        <p>
            Main nahi chahta ke hum sirf achay dinon mein ek doosre ka saath
            dein. Main chahta hoon ke jab mushkil waqt aaye, jab hum dono
            gusse mein hon, tab bhi hum ek doosre ko samajhne ki koshish karein.
        </p>

        <p>
            Main promise karta hoon ke apni mistakes ko samajhne ki koshish
            karunga, tumhari baat sununga aur tumhare saath apne rishte ko
            har din behtar banane ki koshish karunga.
        </p>

        <p>
            Mujhe tumhare saath aur memories banani hain, aur hansna hai,
            thori si nok-jhok karni hai, aur har naye saal mein tumhara
            haath pakar kar aage barhna hai. 💗
        </p>

        <p>
            Tum meri life ka bohat khoobsurat hissa ho.
            Aur meri wish hai ke hum dono ek doosre ke liye hamesha
            safe place banein.
        </p>

        <p class="p4Sign">
            Always yours,<br>
            Your Hanan ❤️
        </p>

        <button class="p4Action" onclick="p4NextPage()">
            Unlock Our Memories — Page 5 💞
        </button>

    </div>

    <button class="p4Action p4Back" onclick="openPage3()">
        ← Back to Page 3
    </button>

</section>

<script>
/* PAGE 3 TO PAGE 4 CONNECTION */
function p3NextPage() {
    openPage4();
}

/* PAGE 4 PASSWORD SYSTEM */
let p4Password = "";
let p4WrongAttempts = 0;
const p4CorrectPassword = "2008";

function openPage4() {
    const page3 = document.getElementById("page3");
    const page4 = document.getElementById("page4");

    if (!page3 || !page4) {
        alert("Page 3 ya Page 4 nahi mil raha. HTML placement check karo.");
        return;
    }

    page3.style.display = "none";
    page4.style.display = "block";

    window.scrollTo(0, 0);
}

function p4UpdateDisplay() {
    const display = document.getElementById("p4Display");
    display.textContent = p4Password.padEnd(4, "•");
}

function p4Press(number) {
    if (p4Password.length >= 4) return;

    p4Password += number;
    p4UpdateDisplay();

    if (p4Password.length === 4) {
        setTimeout(p4Check, 250);
    }
}

function p4Clear() {
    p4Password = p4Password.slice(0, -1);
    p4UpdateDisplay();
}

function p4Check() {
    const message = document.getElementById("p4Message");

    if (p4Password.length !== 4) {
        message.textContent = "Please enter all 4 digits. 💗";
        return;
    }

    if (p4Password === p4CorrectPassword) {
        message.textContent = "Correct! Welcome, my favourite person. ❤️";

        document.getElementById("p4Lock").style.display = "none";
        document.getElementById("p4Letter").style.display = "block";

        return;
    }

    p4WrongAttempts++;

    if (p4WrongAttempts >= 3) {
        message.textContent =
            "Hint: Password ka connection Hanan se hai. 😉 Try again!";
    } else {
        const wrongMessages = [
            "Oops! Meri jaan, dobara try karo. 😝",
            "Itna mushkil bhi nahi hai, Bubu Dudu! 🥺",
            "Almost? Nahi? Chalo phir se try karo. 💗"
        ];

        message.textContent =
            wrongMessages[(p4WrongAttempts - 1) % wrongMessages.length];
    }

    p4Password = "";
    p4UpdateDisplay();
}

function p4NextPage() {
    alert("Page 5 abhi connect nahi hua. Agla surprise jald! ❤️");
}
</script>

<!-- =============== PAGE 4 END =============== -->

<!-- =============== PAGE 5 START =============== -->

<style>
#page5 {
    display:none;
    min-height:100vh;
    box-sizing:border-box;
    padding:35px 16px 55px;
    text-align:center;
    color:white;
    font-family:'Poppins',sans-serif;
    background:radial-gradient(ellipse at top,#71345f,transparent 45%),
    linear-gradient(145deg,#100b25,#301333,#100b20);
    overflow:hidden;
    perspective:1200px;
}
#page5 .p5Heading {
    font-family:Georgia,serif;
    font-size:29px;
    color:#ffd6ec;
    text-shadow:0 0 20px #ff62b2;
}
#page5 .p5Subtitle {
    font-size:14px;
    color:#f4c3df;
    line-height:1.7;
}
#page5 .p5Heart {
    font-size:85px;
    margin:25px auto;
    filter:drop-shadow(0 0 25px #ff5ca9);
    animation:p5Float 3s ease-in-out infinite;
}
@keyframes p5Float {
    0%,100% {transform:translateY(0) rotateY(0deg);}
    50% {transform:translateY(-15px) rotateY(25deg);}
}
#page5 .p5Lock {
    max-width:340px;
    margin:25px auto;
    padding:24px 18px;
    border:1px solid #e99ac2;
    border-radius:25px;
    background:rgba(255,255,255,.09);
    box-shadow:0 0 35px #ff5ca933;
}
#page5 .p5Display {
    background:#160c20;
    border:1px solid #e99ac2;
    border-radius:12px;
    padding:15px;
    margin:15px 0 20px;
    font-size:27px;
    letter-spacing:12px;
    color:#ffd5e8;
    min-height:32px;
}
#page5 .p5Keypad {
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:12px;
}
#page5 .p5Key {
    border:1px solid #e9a6c9;
    border-radius:15px;
    padding:15px 5px;
    background:linear-gradient(145deg,#873d6b,#502345);
    color:white;
    font-size:22px;
    font-weight:bold;
    cursor:pointer;
}
#page5 .p5Message {
    min-height:42px;
    margin-top:17px;
    color:#ffd1e5;
    font-size:14px;
    line-height:1.6;
}
#page5 .p5Action {
    display:block;
    width:100%;
    max-width:300px;
    margin:20px auto 0;
    padding:14px;
    border:0;
    border-radius:30px;
    background:linear-gradient(90deg,#ff75b4,#d63d87);
    color:white;
    font-size:15px;
    font-weight:bold;
    cursor:pointer;
}
#page5 .p5BackButton {
    background:transparent;
    border:1px solid #f5b4d3;
}
#page5 .p5Memories {
    display:none;
    max-width:440px;
    margin:25px auto;
    gap:22px;
}
#page5 .p5Progress {
    color:#ffd6ec;
    font-size:13px;
    margin:20px auto;
}
#page5 .p5ProgressTrack {
    height:8px;
    border-radius:20px;
    background:#ffffff20;
    margin-top:10px;
    overflow:hidden;
}
#page5 .p5ProgressFill {
    width:0;
    height:100%;
    background:linear-gradient(90deg,#ff68ad,#ffd0e7);
    box-shadow:0 0 15px #ff68ad;
    transition:width .7s;
}
#page5 .p5Memory {
    perspective:1000px;
    min-height:180px;
}
#page5 .p5CardButton {
    width:100%;
    min-height:180px;
    padding:0;
    border:0;
    background:transparent;
    color:white;
    cursor:pointer;
}
#page5 .p5CardInner {
    position:relative;
    min-height:180px;
    transform-style:preserve-3d;
    transition:transform .9s cubic-bezier(.2,.8,.2,1);
}
#page5 .p5CardButton.p5Flipped .p5CardInner {
    transform:rotateY(180deg);
}
#page5 .p5Face {
    position:absolute;
    inset:0;
    min-height:180px;
    box-sizing:border-box;
    border-radius:22px;
    padding:22px 18px;
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    backface-visibility:hidden;
    -webkit-backface-visibility:hidden;
    border:1px solid #ffbde0;
    box-shadow:0 12px 28px #0005;
}
#page5 .p5Front {
    background:linear-gradient(135deg,#71365f,#321b48);
}
#page5 .p5Back {
    background:linear-gradient(135deg,#ffe4f0,#f5b9d8);
    color:#562441;
    transform:rotateY(180deg);
}
#page5 .p5FrontIcon {
    font-size:42px;
    animation:p5Float 2.5s infinite;
}
#page5 .p5Front h3,
#page5 .p5Back h3 {
    font-family:Georgia,serif;
    margin:8px 0;
}
#page5 .p5Back h3 {color:#a52e69;}
#page5 .p5Back p {
    font-size:14px;
    line-height:1.7;
    margin:0;
}
#page5 .p5Locked {
    opacity:.4;
    filter:grayscale(.7);
}
#page5 .p5Complete {
    display:none;
    margin:35px auto 10px;
    max-width:420px;
    padding:25px 18px;
    border:1px solid #ffb4d8;
    border-radius:22px;
    background:#ffffff15;
}
#page5 .p5Complete h2 {
    color:#ffd6ec;
    font-family:Georgia,serif;
}
#page5 .p5Complete p {
    color:#f8d3e7;
    line-height:1.8;
    font-size:14px;
}
</style>

<section id="page5">

    <div style="letter-spacing:3px;color:#ffb8dc;font-size:13px;">
        CHAPTER FIVE
    </div>

    <h1 class="p5Heading">Our Little Memories 💗</h1>

    <p class="p5Subtitle">
        Hamari kuch khaas yaadein ek secret box mein chhupi hain.
        <br>Unlock karo aur phir har memory ko relive karo. 🥹
    </p>

    <div class="p5Heart">💝</div>

    <!-- PASSWORD LOCK -->
    <div class="p5Lock" id="p5Lock">
        <div style="font-size:35px;">🔐</div>
        <h3 style="color:#ffd5e8;">Memory Vault</h3>
        <p style="font-size:13px;color:#f5c4dc;">
            Enter our 4-digit secret password
        </p>

        <div class="p5Display" id="p5Display">••••</div>

        <div class="p5Keypad">
            <button class="p5Key" onclick="p5Press('1')">1</button>
            <button class="p5Key" onclick="p5Press('2')">2</button>
            <button class="p5Key" onclick="p5Press('3')">3</button>
            <button class="p5Key" onclick="p5Press('4')">4</button>
            <button class="p5Key" onclick="p5Press('5')">5</button>
            <button class="p5Key" onclick="p5Press('6')">6</button>
            <button class="p5Key" onclick="p5Press('7')">7</button>
            <button class="p5Key" onclick="p5Press('8')">8</button>
            <button class="p5Key" onclick="p5Press('9')">9</button>
            <button class="p5Key" onclick="p5Clear()">⌫</button>
            <button class="p5Key" onclick="p5Press('0')">0</button>
            <button class="p5Key" onclick="p5Check()">✓</button>
        </div>

        <div class="p5Message" id="p5Message">
            Only we know the key to these memories. ❤️
        </div>
    </div>

    <!-- MEMORIES -->
    <div id="p5MemoryArea" style="display:none;">

        <div class="p5Progress">
            <span id="p5ProgressText">0 / 5 Memories Unlocked</span>
            <div class="p5ProgressTrack">
                <div class="p5ProgressFill" id="p5ProgressFill"></div>
            </div>
        </div>

        <div class="p5Memories" id="p5Memories">

            <div class="p5Memory" id="p5Memory1">
                <button class="p5CardButton" onclick="p5Reveal(1)">
                    <div class="p5CardInner">
                        <div class="p5Face p5Front">
                            <div class="p5FrontIcon">🌧️</div>
                            <h3>Our First Meeting</h3>
                            <p>Tap to reveal ✨</p>
                        </div>
                        <div class="p5Face p5Back">
                            <h3>That Rainy Moment 🌧️</h3>
                            <p>
                                Thursday, 14 May... around 1:15.
                                Baarish do baar hui, aur us din
                                humne pehli baar ek doosre ka haath pakra.
                                Woh moment mere dil mein hamesha rahega. ❤️
                            </p>
                        </div>
                    </div>
                </button>
            </div>

            <div class="p5Memory p5Locked" id="p5Memory2">
                <button class="p5CardButton" onclick="p5Reveal(2)" disabled>
                    <div class="p5CardInner">
                        <div class="p5Face p5Front">
                            <div class="p5FrontIcon">🚉</div>
                            <h3>Our Second Meeting</h3>
                            <p>🔒 Complete memory 1 first</p>
                        </div>
                        <div class="p5Face p5Back">
                            <h3>Another Day Together 🚉</h3>
                            <p>
                                Wednesday, 15 July 2026... 11:45.
                                Station par tumse milna bhi hamari story
                                ka ek special chapter ban gaya. 💗
                            </p>
                        </div>
                    </div>
                </button>
            </div>

            <div class="p5Memory p5Locked" id="p5Memory3">
                <button class="p5CardButton" onclick="p5Reveal(3)" disabled>
                    <div class="p5CardInner">
                        <div class="p5Face p5Front">
                            <div class="p5FrontIcon">🏡</div>
                            <h3>Huzaifa's House</h3>
                            <p>🔒 Complete memory 2 first</p>
                        </div>
                        <div class="p5Face p5Back">
                            <h3>A Special Call 🥹</h3>
                            <p>
                                Huzaifa ke ghar wali meeting...
                                5:45 ka woh moment, jab tumne mujhe call ki thi.
                                Ek aur special memory, sirf hum dono ki. ❤️
                            </p>
                        </div>
                    </div>
                </button>
            </div>

            <div class="p5Memory p5Locked" id="p5Memory4">
                <button class="p5CardButton" onclick="p5Reveal(4)" disabled>
                    <div class="p5CardInner">
                        <div class="p5Face p5Front">
                            <div class="p5FrontIcon">😘</div>
                            <h3>A Sweet Surprise</h3>
                            <p>🔒 Complete memory 3 first</p>
                        </div>
                        <div class="p5Face p5Back">
                            <h3>That Little Kiss 😘</h3>
                            <p>
                                Jab main tumhare ghar aaya aur tumhe kiss kiya.
                                Kuch moments ko explain karne ke liye
                                words nahi chahiye hote. 💞
                            </p>
                        </div>
                    </div>
                </button>
            </div>

            <div class="p5Memory p5Locked" id="p5Memory5">
                <button class="p5CardButton" onclick="p5Reveal(5)" disabled>
                    <div class="p5CardInner">
                        <div class="p5Face p5Front">
                            <div class="p5FrontIcon">💸</div>
                            <h3>The 500 Rupees Story</h3>
                            <p>🔒 Complete memory 4 first</p>
                        </div>
                        <div class="p5Face p5Back">
                            <h3>Our Rs. 500 Memory 😂</h3>
                            <p>
                                Aur woh din jab maine tumse Rs. 500 udhaar liye thay!
                                Hamari story mein romance bhi hai aur funny
                                memories bhi. Yeh bhi kabhi nahi bhoolunga. 😂❤️
                            </p>
                        </div>
                    </div>
                </button>
            </div>

        </div>
    </div>

    <div class="p5Complete" id="p5Complete">
        <div style="font-size:48px;">💖</div>
        <h2>Every Memory Has You</h2>
        <p>
            Hamari story abhi khatam nahi hui, Begam.
            Abhi bohat si memories banana baaki hain.
            Aur main chahta hoon ke un sab mein tum mere saath ho. 🥹
        </p>
        <button class="p5Action" onclick="p5NextPage()">
            Continue to Our Final Surprise 🎁
        </button>
    </div>

    <button class="p5Action p5BackButton" onclick="p5GoBack()">
        ← Back to Page 4
    </button>

</section>

<script>
/* PAGE 4 TO PAGE 5 */
function p4NextPage() {
    openPage5();
}

/* PASSWORD */
let p5Password = "";
let p5WrongAttempts = 0;
const p5CorrectPassword = "2188";
let p5Opened = 0;

function openPage5() {
    const p4 = document.getElementById("page4");
    const p5 = document.getElementById("page5");

    if (!p4 || !p5) {
        alert("Page 4 ya Page 5 ka code check karo.");
        return;
    }

    p4.style.display = "none";
    p5.style.display = "block";
    window.scrollTo(0,0);
}

function p5UpdateDisplay() {
    document.getElementById("p5Display").textContent =
        p5Password.padEnd(4,"•");
}

function p5Press(number) {
    if (p5Password.length >= 4) return;
    p5Password += number;
    p5UpdateDisplay();

    if (p5Password.length === 4) {
        setTimeout(p5Check,250);
    }
}

function p5Clear() {
    p5Password = p5Password.slice(0,-1);
    p5UpdateDisplay();
}

function p5Check() {
    const message = document.getElementById("p5Message");

    if (p5Password.length !== 4) {
        message.textContent = "Enter all 4 digits first. 💗";
        return;
    }

    if (p5Password === p5CorrectPassword) {
        message.textContent = "Unlocked! Our memories are waiting. ❤️";

        document.getElementById("p5Lock").style.display = "none";
        document.getElementById("p5MemoryArea").style.display = "block";
        document.getElementById("p5Memories").style.display = "grid";
        return;
    }

    p5WrongAttempts++;

    if (p5WrongAttempts >= 3) {
        message.textContent =
            "Hint: 2 - 1 - 8 - 8 😉 Try again, Bubu Dudu!";
    } else {
        message.textContent = [
            "Wrong password! Try again, jaan. 😝",
            "Almost! Think carefully, Bubu Dudu. 🥺"
        ][(p5WrongAttempts-1)%2];
    }

    p5Password = "";
    p5UpdateDisplay();
}

/* SEQUENTIAL 3D MEMORY CARDS */
function p5Reveal(number) {
    if (number !== p5Opened + 1) return;

    const memory = document.getElementById("p5Memory"+number);
    const card = memory.querySelector(".p5CardButton");

    if (!card || card.disabled) return;

    card.classList.add("p5Flipped");
    card.disabled = true;
    p5Opened++;

    document.getElementById("p5ProgressText").textContent =
        p5Opened + " / 5 Memories Unlocked";

    document.getElementById("p5ProgressFill").style.width =
        (p5Opened*20)+"%";

    if (p5Opened < 5) {
        const next = document.getElementById("p5Memory"+(p5Opened+1));
        const nextButton = next.querySelector(".p5CardButton");

        next.classList.remove("p5Locked");
        nextButton.disabled = false;
        next.querySelector(".p5Front p").textContent =
            "Tap to unlock next memory ✨";

        setTimeout(function() {
            next.scrollIntoView({behavior:"smooth",block:"center"});
        },700);
    } else {
        setTimeout(function() {
            document.getElementById("p5Complete").style.display = "block";
            document.getElementById("p5Complete").scrollIntoView({
                behavior:"smooth",block:"center"
            });
        },900);
    }
}

function p5GoBack() {
    document.getElementById("page5").style.display = "none";
    document.getElementById("page4").style.display = "block";
    window.scrollTo(0,0);
}

function p5NextPage() {
    alert("Page 6 — Our New Year Love Letter is coming next! ❤️");
}
</script>

<!-- =============== PAGE 5 END =============== -->

<!-- =============== PAGE 6 START =============== -->

<style>
#page6 {
    display:none;
    min-height:100vh;
    padding:35px 16px 60px;
    box-sizing:border-box;
    overflow:hidden;
    position:relative;
    text-align:center;
    color:white;
    font-family:'Poppins',sans-serif;
    background:
      radial-gradient(ellipse at 50% 0%,#87365f,transparent 50%),
      linear-gradient(145deg,#10091e,#36132e,#10091e);
    perspective:1200px;
}
#page6 * {box-sizing:border-box;}

#page6 .p6Top {
    color:#ffb9d9;
    letter-spacing:4px;
    font-size:12px;
}
#page6 .p6Title {
    font-family:Georgia,serif;
    font-size:32px;
    color:#ffe0ef;
    text-shadow:0 0 20px #ff70b6;
    margin:15px 0;
}
#page6 .p6Subtitle {
    color:#f6c8df;
    font-size:14px;
    line-height:1.8;
}
#page6 .p6Scene {
    width:220px;
    height:180px;
    margin:40px auto 20px;
    position:relative;
    perspective:1000px;
}
#page6 .p6Envelope {
    width:190px;
    height:125px;
    position:absolute;
    left:15px;
    bottom:5px;
    background:linear-gradient(145deg,#ff9bc8,#d94d91);
    border-radius:8px;
    box-shadow:0 15px 35px #0007,0 0 30px #ff7bb4aa;
    transform-style:preserve-3d;
}
#page6 .p6Envelope:before {
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(145deg,transparent 49%,#f9a4ca 50%);
    clip-path:polygon(0 0,50% 60%,100% 0);
    z-index:3;
}
#page6 .p6Envelope:after {
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(35deg,#d94d91,#ffb0d3);
    clip-path:polygon(0 100%,50% 45%,100% 100%);
    z-index:4;
}
#page6 .p6Flap {
    position:absolute;
    left:0;
    top:0;
    width:100%;
    height:80px;
    background:linear-gradient(145deg,#ffcee3,#ed76ae);
    clip-path:polygon(0 0,100% 0,50% 100%);
    transform-origin:top;
    z-index:5;
    transition:transform 1s ease;
}
#page6 .p6Seal {
    position:absolute;
    left:50%;
    top:52px;
    transform:translateX(-50%);
    z-index:6;
    font-size:30px;
    filter:drop-shadow(0 0 8px #fff);
}
#page6 .p6Paper {
    position:absolute;
    width:160px;
    height:125px;
    left:30px;
    bottom:12px;
    border-radius:7px;
    background:#fff0f6;
    transition:transform 1.2s ease;
    z-index:2;
}
#page6 .p6Scene.opened .p6Flap {
    transform:rotateX(180deg);
    z-index:1;
}
#page6 .p6Scene.opened .p6Paper {
    transform:translateY(-100px);
}
#page6 .p6OpenBtn {
    display:block;
    max-width:280px;
    width:100%;
    margin:20px auto;
    border:0;
    border-radius:30px;
    padding:15px;
    color:white;
    font-weight:bold;
    font-size:15px;
    background:linear-gradient(90deg,#ff70ad,#c9367d);
    box-shadow:0 5px 22px #ff5ca955;
    cursor:pointer;
}
#page6 .p6Letter {
    display:none;
    max-width:650px;
    margin:35px auto;
    padding:28px 23px;
    border-radius:20px;
    text-align:left;
    color:#56243f;
    background:linear-gradient(145deg,#fff7fa,#ffe0ec);
    box-shadow:0 15px 50px #0006,0 0 35px #ff9bc855;
    transform-origin:top center;
    animation:p6LetterAppear 1.2s ease both;
}
@keyframes p6LetterAppear {
    from {opacity:0;transform:rotateX(-25deg) translateY(50px);}
    to {opacity:1;transform:rotateX(0) translateY(0);}
}
#page6 .p6Letter h2 {
    font-family:Georgia,serif;
    text-align:center;
    color:#b33170;
    font-size:25px;
}
#page6 .p6Letter p {
    font-size:14px;
    line-height:2;
    margin:16px 0;
}
#page6 .p6Letter .p6Center {
    text-align:center;
    color:#b33170;
    font-family:Georgia,serif;
    font-size:20px;
}
#page6 .p6Signature {
    text-align:right;
    color:#a52e69;
    font-family:Georgia,serif;
    font-weight:bold;
    font-size:19px;
}
#page6 .p6Promise {
    margin:22px 0;
    padding:17px;
    border-radius:15px;
    background:#fbd5e6;
    text-align:center;
    color:#862e5b;
}
#page6 .p6Promise p {
    margin:7px 0;
    font-size:14px;
}
#page6 .p6Final {
    display:none;
    margin:35px auto 10px;
    animation:p6LetterAppear 1s ease both;
}
#page6 .p6FinalHeart {
    font-size:75px;
    filter:drop-shadow(0 0 20px #ff6da9);
    animation:p6Heartbeat 1.2s infinite;
}
@keyframes p6Heartbeat {
    0%,100% {transform:scale(1);}
    15% {transform:scale(1.2);}
    30% {transform:scale(1);}
    45% {transform:scale(1.15);}
}
#page6 .p6Final h2 {
    color:#ffe0ef;
    font-family:Georgia,serif;
    font-size:29px;
    text-shadow:0 0 15px #ff70b6;
}
#page6 .p6Final p {
    color:#f7c9df;
    font-size:15px;
    line-height:1.9;
}
#page6 .p6Particle {
    position:absolute;
    pointer-events:none;
    bottom:-30px;
    opacity:0;
    animation:p6Rise linear infinite;
}
@keyframes p6Rise {
    0% {transform:translateY(0) rotate(0);opacity:0;}
    15% {opacity:.8;}
    100% {transform:translateY(-110vh) rotate(360deg);opacity:0;}
}
#page6 .p6Back {
    background:transparent;
    border:1px solid #f5b4d3;
    box-shadow:none;
}
@media(max-width:400px) {
    #page6 .p6Title {font-size:27px;}
    #page6 .p6Letter {padding:23px 17px;}
}
</style>

<section id="page6">

    <div class="p6Top">THE FINAL CHAPTER • 2027</div>

    <h1 class="p6Title">A Letter For My Begam 💌</h1>

    <p class="p6Subtitle">
        Saal badal raha hai...
        <br>Lekin meri favourite person nahi. ❤️
    </p>

    <div class="p6Scene" id="p6Scene">
        <div class="p6Paper"></div>
        <div class="p6Envelope">
            <div class="p6Flap"></div>
            <div class="p6Seal">❤️</div>
        </div>
    </div>

    <button class="p6OpenBtn" id="p6OpenBtn" onclick="p6OpenLetter()">
        Open Your New Year Letter 💗
    </button>

    <div class="p6Letter" id="p6Letter">

        <h2>To My Bubu Dudu ❤️</h2>

        <p>
            Meri pyari Begam,
        </p>

        <p>
            Happy New Year 2027, meri jaan! 🥹❤️
        </p>

        <p>
            Pata nahi waqt itni jaldi kaise guzar gaya.
            Ek din hum Ludo mein mile, phir group chat,
            phir DMs... aur dheere dheere tum meri life ka
            itna important hissa ban gayi.
        </p>

        <p>
            25 August ka confession, 29 August 2025 ka proposal,
            aur 5 September se shuru hone wali hamari baatein...
            Kitni ajeeb aur khoobsurat tarah se hamari story
            aage barhi. 💗
        </p>

        <p>
            Kabhi Thumak Thumak, kabhi Dodi Dum,
            kabhi hasi, kabhi nok-jhok.
            Kabhi late replies par narazgi,
            kabhi choti choti baaton par arguments.
            Lekin in sab ke beech humne apni bohat si
            pyari memories banayi hain.
        </p>

        <p>
            Mujhe woh baarish wala din yaad rahega,
            woh pehli baar haath pakarna,
            station wali meeting,
            Huzaifa ke ghar ka moment,
            tumhare ghar aana,
            aur woh Rs. 500 wali funny story. 😂
        </p>

        <p>
            Har memory perfect nahi thi,
            lekin har memory hamari thi.
            Aur mere liye yahi sabse special baat hai.
        </p>

        <div class="p6Promise">
            <h3>My Promises For 2027 💍</h3>
            <p>❤️ Main tumhari baat zyada dhyan se sununga.</p>
            <p>❤️ Gusse mein bhi tumhari respect karunga.</p>
            <p>❤️ Late replies aur misunderstandings ko behtar handle karunga.</p>
            <p>❤️ Tumhare saath aur khoobsurat memories banaunga.</p>
            <p>❤️ Har mushkil mein hum dono ek team banne ki koshish karenge.</p>
        </div>

        <p>
            Main yeh promise nahi karunga ke hum kabhi nahi larain ge.
            Hum dono kabhi kabhi short-tempered ho jate hain.
            Lekin main yeh promise karna chahta hoon ke
            hum apni mistakes se seekhein ge,
            ek doosre ko samjhein ge,
            aur apne rishte ko behtar banate rahenge.
        </p>

        <p>
            2027 mein meri wish hai ke hum zyada hansein,
            zyada milen, zyada samjhein,
            aur ek doosre ke liye sukoon ka sabab banein.
        </p>

        <p class="p6Center">
            New year, new memories...
            <br>Same us, stronger love. 💞
        </p>

        <p>
            Thank you meri life mein aane ke liye.
            Thank you meri silly baatein sunne ke liye.
            Aur thank you meri favourite person hone ke liye.
        </p>

        <p class="p6Signature">
            Forever yours,<br>
            Your Hanan ❤️
        </p>

        <div style="text-align:center;font-size:28px;">
            💗 💌 💗
        </div>

    </div>

    <div class="p6Final" id="p6Final">

        <div class="p6FinalHeart">❤️</div>

        <h2>One Last Thing...</h2>

        <p>
            Agar mujhe dobara se apni story start karne ka chance mile,
            toh main phir tumhein hi choose karunga.
        </p>

        <p style="font-family:Georgia,serif;font-size:23px;color:#ffd6ec;">
            Will you stay my favourite person in 2027 too? 🥺
        </p>

        <button class="p6OpenBtn" onclick="p6FinalYes()">
            Always Your Bubu Dudu ❤️
        </button>

        <p id="p6FinalMessage" style="display:none;font-size:19px;">
            YAYYYY! 🥹💗
            <br>Happy New Year, my forever favourite!
            <br>Here's to us. 🥂
        </p>

        <div style="font-size:30px;margin-top:25px;">
            🎆 💖 🎆
        </div>

    </div>

    <button class="p6OpenBtn p6Back" onclick="p6GoBack()">
        ← Back to Page 5
    </button>

</section>

<script>
/* PAGE 5 TO PAGE 6 CONNECTION */
function p5NextPage() {
    openPage6();
}

function openPage6() {
    const p5 = document.getElementById("page5");
    const p6 = document.getElementById("page6");

    if (!p5 || !p6) {
        alert("Page 5 ya Page 6 ka code check karo.");
        return;
    }

    p5.style.display = "none";
    p6.style.display = "block";
    window.scrollTo(0,0);
    p6StartParticles();
}

let p6Opened = false;

function p6OpenLetter() {
    if (p6Opened) return;
    p6Opened = true;

    document.getElementById("p6Scene").classList.add("opened");

    document.getElementById("p6OpenBtn").style.display = "none";

    setTimeout(function() {
        document.getElementById("p6Letter").style.display = "block";

        document.getElementById("p6Letter").scrollIntoView({
            behavior:"smooth",
            block:"start"
        });

        setTimeout(function() {
            document.getElementById("p6Final").style.display = "block";
            document.getElementById("p6Final").scrollIntoView({
                behavior:"smooth",
                block:"center"
            });
        },1800);

    },1100);
}

function p6FinalYes() {
    document.getElementById("p6FinalMessage").style.display = "block";
    p6Celebrate();
}

function p6GoBack() {
    document.getElementById("page6").style.display = "none";
    document.getElementById("page5").style.display = "block";
    window.scrollTo(0,0);
}

let p6ParticlesStarted = false;

function p6StartParticles() {
    if (p6ParticlesStarted) return;
    p6ParticlesStarted = true;

    const page = document.getElementById("page6");
    const symbols = ["❤️","💗","💕","✨","🌸","💖"];

    for (let i=0; i<22; i++) {
        const particle = document.createElement("span");
        particle.className = "p6Particle";
        particle.textContent = symbols[i % symbols.length];

        particle.style.left = (Math.random()*100)+"%";
        particle.style.animationDuration = (7+Math.random()*8)+"s";
        particle.style.animationDelay = (Math.random()*8)+"s";
        particle.style.fontSize = (13+Math.random()*15)+"px";

        page.appendChild(particle);
    }
}

function p6Celebrate() {
    const page = document.getElementById("page6");

    for (let i=0; i<45; i++) {
        const particle = document.createElement("span");
        particle.className = "p6Particle";
        particle.textContent = ["💖","🎉","✨","❤️","🎊"][i%5];

        particle.style.left = (Math.random()*100)+"%";
        particle.style.animationDuration = (3+Math.random()*4)+"s";
        particle.style.animationDelay = (Math.random()*2)+"s";
        particle.style.fontSize = (18+Math.random()*20)+"px";

        page.appendChild(particle);
    }
}
</script>

<!-- =============== PAGE 6 END =============== -->
