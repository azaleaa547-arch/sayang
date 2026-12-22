
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>since 15.10 ♡</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500&family=Playfair+Display:ital@0;1&display=swap" rel="stylesheet">

<style>
* {box-sizing:border-box;margin:0;padding:0}

body {
  background:#fff8f8;
  color:#806a75;
  font-family:'DM Sans',sans-serif;
}

.page {
  min-height:100vh;
  display:none;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:28px 22px;
  animation:fade .8s ease;
}

.page.active {display:flex}

@keyframes fade {
  from {opacity:0;transform:translateY(12px)}
  to {opacity:1;transform:translateY(0)}
}

.top {
  font-size:10px;
  letter-spacing:3px;
  color:#c69eac;
  margin-bottom:25px;
}

h1,h2 {
  font-family:'Playfair Display',serif;
  font-weight:400;
}

h1 {font-size:43px;margin-bottom:15px}
h2 {font-size:29px;margin-bottom:20px}

p {
  font-size:13px;
  line-height:2;
  color:#987f89;
}

button {
  margin-top:25px;
  border:0;
  padding:13px 27px;
  border-radius:30px;
  background:#e7b9c7;
  color:white;
  font-family:inherit;
  cursor:pointer;
}

input {
  margin-top:25px;
  width:200px;
  padding:14px;
  border:1px solid #e8cbd3;
  background:white;
  border-radius:12px;
  text-align:center;
  letter-spacing:5px;
  outline:none;
}

.card {
  background:#fffdfd;
  border:1px solid #f1e2e8;
  border-radius:18px;
  padding:28px 24px;
  max-width:390px;
  width:100%;
  box-shadow:0 10px 30px #d9bac322;
}

.letter {
  font-size:13px;
  line-height:2.1;
  text-align:left;
  white-space:pre-wrap;
  color:#856f79;
}

#typing {min-height:260px}

.cursor {
  display:inline-block;
  width:2px;
  height:14px;
  background:#c58da1;
  animation:blink .7s infinite;
}

@keyframes blink {
  50% {opacity:0}
}

.small {
  font-size:10px;
  color:#c49ba9;
  margin-top:18px;
}

.flower {
  width:260px;
  max-width:90%;
  margin:15px;
}
</style>
</head>

<body>

<!-- WELCOME -->
<section class="page active" id="one">
  <div class="top">a little thing for u ♡</div>
  <div style="font-size:45px;margin-bottom:20px">౨ৎ</div>

  <h1>hii, sayang.</h1>

  <p>
    ada sesuatu buat km nihh.<br>
    kecil sih, but i made it for u.
  </p>

  <button onclick="go('two')">bukaa duluu ♡</button>
</section>


<!-- PASSWORD -->
<section class="page" id="two">
  <div class="top">wait a second...</div>

  <h2>tebak duluu</h2>

  <p>
    tanggal berapa yang jadi<br>
    salah satu tanggal favorit ak?
  </p>

  <input id="pass" maxlength="4"
  inputmode="numeric" placeholder="••••">

  <p class="small">psst, km pasti tauu</p>

  <button onclick="unlock()">submit ♡</button>
  <p id="error"></p>
</section>


<!-- LETTER -->
<section class="page" id="three">
  <div class="top">a message from me to u</div>

  <div class="card">
    <div style="color:#b58c9b;font-size:11px;letter-spacing:3px;margin-bottom:20px">
      15 . 10 ♡
    </div>

    <h2>for my sayang,</h2>

    <div class="letter">
      <span id="typing"></span><span class="cursor"></span>
    </div>
  </div>

  <button id="next" style="display:none" onclick="go('four')">
    ehh, masih ada lagii
  </button>
</section>


<!-- FLOWER ENDING -->
<section class="page" id="four">
  <div class="top">one last thing ♡</div>

  <h2>inii buat km.</h2>

  <p>
    ak sebenernya mau kasih bunga<br>
    so here, a little bouquet for u.
  </p>

  <svg class="flower" viewBox="0 0 300 320"
  xmlns="http://www.w3.org/2000/svg">

    <g fill="none" stroke="#819e87" stroke-width="4"
    stroke-linecap="round">
      <path d="M150 220 Q110 130 65 65"/>
      <path d="M150 220 Q140 120 120 40"/>
      <path d="M150 220 Q170 120 185 50"/>
      <path d="M150 220 Q200 140 235 75"/>
      <path d="M150 220 Q100 160 105 95"/>
      <path d="M150 220 Q190 160 205 105"/>
    </g>

    <g fill="#92b9df" stroke="#759fc8" stroke-width="1.5">
      <path d="M50 75 Q40 40 60 30 Q70 45 80 28 Q95 60 75 85Z"/>
      <path d="M100 55 Q90 20 115 12 Q125 30 140 12 Q145 42 125 65Z"/>
      <path d="M165 65 Q155 30 180 20 Q190 38 205 25 Q210 55 185 75Z"/>
      <path d="M220 85 Q210 50 235 40 Q245 55 260 45 Q265 75 240 95Z"/>
      <path d="M85 115 Q75 80 100 70 Q110 85 125 73 Q130 105 105 125Z"/>
      <path d="M185 125 Q175 90 200 80 Q210 95 225 82 Q230 115 205 135Z"/>
    </g>

    <path d="M65 200 L235 200 L195 295 L105 295Z"
    fill="#efc1ce"/>
    <path d="M65 200 L150 235 L105 295Z"
    fill="#f7dce2"/>
    <path d="M235 200 L150 235 L195 295Z"
    fill="#e6aabd"/>

    <path d="M130 220 Q100 195 95 215 Q105 235 145 225"
    fill="#c47f98"/>
    <path d="M170 220 Q200 195 205 215 Q195 235 155 225"
    fill="#c47f98"/>
    <circle cx="150" cy="220" r="8" fill="#b87992"/>

  </svg>

  <h2 style="font-size:24px">thank u for being u.</h2>

  <p>
    semoga kita punya banyakk<br>
    tanggal 15 lainnya yaaa.
  </p>

  <div class="small">made with love, by me ♡</div>
</section>


<script>

function go(id) {
  document.querySelectorAll('.page').forEach(p=>{
    p.classList.remove('active');
  });

  document.getElementById(id).classList.add('active');

  if(id==='three') startTyping();

  window.scrollTo(0,0);
}

const message = `makasih yaa, karena udah mau sm aku sksksk.

makasii juga udah mau terbuka sama aku, jujur ak happy banget bused waktu km mau cerita cerita ke ak, kayak ak rasa, ak bakal ceritain ke satu duniaaaa 😭

ak seneng ajaa bisa jadi orang yang km percaya buat cerita. mungkin buat km itu hal biasa, tapi buat ak it means a lot banget.

semoga km ga pernah ngerasa harus nyimpen semuanya sendirian yaa. kalo ada apa apa, cerita ajaa. ak mau dengerin kokkk.

anyway, thank u for coming into my life, sayang.

i'm happy it's you. ♡`;

let started = false;

function startTyping() {
  if(started) return;
  started = true;

  const target = document.getElementById('typing');
  const next = document.getElementById('next');

  let i = 0;

  function type() {
    if(i < message.length) {
      target.textContent += message.charAt(i);
      i++;
      setTimeout(type, message.charAt(i-1)===' '?35:48);
    } else {
      document.querySelector('.cursor').style.display='none';
      next.style.display='inline-block';
    }
  }

  type();
}

function unlock() {
  const val = document.getElementById('pass').value;

  if(val === '1510') {
    go('three');
  } else {
    document.getElementById('error').textContent =
      'salahh, coba inget inget lagi hehe';
  }
}

document.getElementById('pass').addEventListener('keydown',e=>{
  if(e.key==='Enter') unlock();
});

</script>

</body>
</html>
