# GM7
Education
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <title>Math Smash Arena – Mode Lomba</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    *{box-sizing:border-box}
    body{
      margin:0;font-family:Poppins,sans-serif;
      background:radial-gradient(circle at top,#0f2027,#203a43,#2c5364);
      min-height:100vh;display:flex;align-items:center;justify-content:center;color:#fff
    }
    .arena{width:95%;max-width:1000px;background:#020617;border-radius:28px;padding:20px;box-shadow:0 30px 80px rgba(0,0,0,.7)}
    .top{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
    .title{font-size:1.6rem;font-weight:800}
    .timer{font-size:1.2rem;font-weight:700;background:#111827;padding:8px 16px;border-radius:14px}

    .teams{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-bottom:16px}
    .team{background:#020617aa;border-radius:20px;padding:14px;box-shadow:inset 0 0 15px rgba(255,255,255,.08)}
    .team h3{text-align:center;margin:6px 0}
    .hp-bar{width:100%;height:16px;background:#111827;border-radius:10px;overflow:hidden}
    .hp{height:100%;background:linear-gradient(90deg,#22c55e,#16a34a);width:100%;transition:width .3s}

    .battle{display:grid;grid-template-columns:1fr 2fr 1fr;align-items:center;gap:16px}
    .char{text-align:center;font-size:4rem}
    .panel{background:#020617aa;border-radius:22px;padding:18px;text-align:center}
    .question{font-size:2rem;font-weight:700;margin-bottom:10px}
    input{width:70%;padding:14px;border-radius:14px;border:none;outline:none;font-size:1.2rem;text-align:center;background:#020617;color:#fff}
    button{margin-top:12px;padding:14px 28px;border-radius:18px;border:none;background:linear-gradient(135deg,#22c55e,#16a34a);font-weight:800;cursor:pointer}
    .feedback{margin-top:10px;font-weight:700;min-height:24px}
    .fx{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;font-size:5rem;pointer-events:none;opacity:0}
    .fx.show{animation:fx .8s}
    @keyframes fx{0%{opacity:0;transform:scale(.3)}40%{opacity:1;transform:scale(1.2)}100%{opacity:0;transform:scale(2)}}
  </style>
</head>
<body>
<div class="arena">
  <div class="top">
    <div class="title">🏆 MATH SMASH ARENA – LOMBA KELOMPOK</div>
    <div class="timer" id="timer">⏱️ 30</div>
  </div>

  <div class="teams">
    <div class="team">
      <h3>Kelompok A</h3>
      <div class="hp-bar"><div class="hp" id="hpA"></div></div>
    </div>
    <div class="team">
      <h3>Kelompok B</h3>
      <div class="hp-bar"><div class="hp" id="hpB"></div></div>
    </div>
  </div>

  <div class="battle">
    <div class="char">🧠</div>
    <div class="panel">
      <div class="question" id="question">Soal</div>
      <input type="number" id="answer" placeholder="Jawaban" />
      <br>
      <button onclick="jawab()">JAWAB!</button>
      <div class="feedback" id="feedback"></div>
    </div>
    <div class="char">🤖</div>
  </div>
</div>
<div class="fx" id="fx"></div>

<script>
let hpA=100,hpB=100;
let current='A';
let benar=0,jawaban=0;
let time=30,interval;

function rand(min,max){return Math.floor(Math.random()*(max-min+1))+min}

function soal(){
  let a,b,t=rand(1,4);
  if(t==1){a=rand(20,100);b=rand(10,100);jawaban=a+b;question.innerText=`${a}+${b}`}
  else if(t==2){a=rand(30,120);b=rand(1,a);jawaban=a-b;question.innerText=`${a}-${b}`}
  else if(t==3){a=rand(3,12);b=rand(3,12);jawaban=a*b;question.innerText=`${a}×${b}`}
  else{b=rand(2,12);jawaban=rand(2,12);a=b*jawaban;question.innerText=`${a}÷${b}`}
  answer.value='';answer.focus();
}

function jawab(){
  const fx=document.getElementById('fx');
  if(Number(answer.value)==jawaban){
    fx.innerText='👏👏';
    if(current=='A'){hpB-=10}else{hpA-=10}
    benar++;
  }else{
    fx.innerText='👊💥';
    if(current=='A'){hpA-=10}else{hpB-=10}
  }
  fx.classList.add('show');
  updateHP();
  switchTeam();
  setTimeout(()=>{fx.classList.remove('show');soal()},700)
}

function updateHP(){
  hpA=Math.max(0,hpA);hpB=Math.max(0,hpB);
  hpAEl.style.width=hpA+'%';hpBEl.style.width=hpB+'%';
  if(hpA==0||hpB==0)endGame();
}

function switchTeam(){current=current=='A'?'B':'A';feedback.innerText=`Giliran Kelompok ${current}`}

function startTimer(){
  interval=setInterval(()=>{
    time--;timer.innerText='⏱️ '+time;
    if(time==0)endGame();
  },1000)
}

function endGame(){
  clearInterval(interval);
  let msg=hpA>hpB?'🏆 Kelompok A MENANG!':'🏆 Kelompok B MENANG!';
  alert(msg);
  location.reload();
}

const question=document.getElementById('question');
const answer=document.getElementById('answer');
const feedback=document.getElementById('feedback');
const timer=document.getElementById('timer');
const hpAEl=document.getElementById('hpA');
const hpBEl=document.getElementById('hpB');

updateHP();soal();startTimer();
// SOUND EFFECT
const soundBenar = new Audio('https://actions.google.com/sounds/v1/human_voices/applause.ogg');
const soundSalah = new Audio('https://actions.google.com/sounds/v1/cartoon/wood_plank_flicks.ogg');

// LEADERBOARD
let leaderboard = JSON.parse(localStorage.getItem('leaderboardMath')) || [];

function saveLeaderboard(pemenang){
  leaderboard.push({tim:pemenang, skor: Math.max(hpA, hpB), waktu: new Date().toLocaleString()});
  leaderboard = leaderboard.slice(-5);
  localStorage.setItem('leaderboardMath', JSON.stringify(leaderboard));
}

function showLeaderboard(){
  let text = '🏆 LEADERBOARD TOP 5

';
  leaderboard.slice().reverse().forEach((l,i)=>{
    text += `${i+1}. ${l.tim} | HP: ${l.skor} | ${l.waktu}
`;
  });
  alert(text);
}

// OVERRIDE JAWAB FUNCTION
const oldJawab = jawab;
jawab = function(){
  const fx=document.getElementById('fx');
  if(Number(answer.value)==jawaban){
    soundBenar.play();
    fx.innerText='👏👏';
    if(current=='A'){hpB-=10}else{hpA-=10}
  }else{
    soundSalah.play();
    fx.innerText='👊💥';
    if(current=='A'){hpA-=10}else{hpB-=10}
  }
  fx.classList.add('show');
  updateHP();
  switchTeam();
  setTimeout(()=>{fx.classList.remove('show');soal()},700)
}

// OVERRIDE ENDGAME
const oldEnd = endGame;
endGame = function(){
  clearInterval(interval);
  let pemenang = hpA>hpB ? 'Kelompok A' : 'Kelompok B';
  saveLeaderboard(pemenang);
  showLeaderboard();
  location.reload();
}

</script>
</body>
</html>
