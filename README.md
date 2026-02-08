# theoffice-game
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Office Game ❤️ Dylan & Vanessa</title>
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
<style>
body {margin:0;font-family:Arial, sans-serif;background:#fff;color:#333;text-align:center;overflow-x:hidden;}
.screen {display:none;padding:20px;}
.active {display:block;}
#gameArea {position:relative;width:100%;height:50vh;overflow:hidden;background:#f0f0f0;border:2px solid #000;border-radius:10px;margin:0 auto;}
.paper {position:absolute;font-size:32px;cursor:pointer;user-select:none;}
button {background:#0078d4;color:white;border:none;padding:12px 25px;font-size:16px;border-radius:20px;margin:10px;}
input {font-size:18px;padding:10px;border-radius:10px;border:1px solid #ccc;text-align:center;}
#puzzleArea {position:relative;width:300px;height:300px;margin:0 auto;border:2px dashed #0078d4;border-radius:10px;}
.piece {position:absolute;width:100px;height:100px;cursor:pointer;}
.confetti, .prop {position:fixed;width:20px;height:20px;top:-20px;}
.confetti {animation:fall 3s linear infinite;}
@keyframes fall {to {transform: translateY(110vh) rotate(360deg);}}
</style>
</head>
<body>

<!-- LEVEL 1: Tap paper balls -->
<div id="level1" class="screen active">
<h1>Catch the flying paper balls 📄</h1>
<p>Click the paper balls flying around the office!</p>
<div id="gameArea"></div>
<p id="level1Score"></p>
</div>

<!-- LEVEL 2: Puzzle Michael Scott face -->
<div id="level2" class="screen">
<h1>Assemble Michael Scott's Face 🖼️</h1>
<p>Drag the pieces to complete the picture</p>
<div id="puzzleArea"></div>
<button onclick="checkPuzzle()">I finished!</button>
</div>

<!-- LEVEL 3: Pick adventure -->
<div id="level3" class="screen">
<h1>Choose your office adventure 💼</h1>
<button onclick="nextLevel()">Michael's Prank</button>
<button onclick="nextLevel()">Pam's Art Show</button>
<button onclick="nextLevel()">Branch Lunch 😉</button>
</div>

<!-- LEVEL 4: Name input -->
<div id="level4" class="screen">
<h1>One more step… 🖊️</h1>
<p>What's your name?</p>
<input id="nameInput" placeholder="Your name">
<br><br>
<button onclick="fakeOut()">Continue</button>
</div>

<!-- FAKE-OUT SCREEN -->
<div id="fakeout" class="screen">
<h1>Are you done yet?</h1>
<button onclick="playMichaelClip()">Yes, let's see!</button>
</div>

<!-- MICHAEL SCOTT CLIP -->
<div id="michaelClipScreen" class="screen">
<h1>Michael Scott moment 🎬</h1>
<video id="michaelVideo" width="300" controls autoplay>
  <source src="https://www.example.com/thats-what-she-said.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
</div>

<!-- LEVEL 5: Certificate -->
<div id="level5" class="screen">
<div id="certificate" style="background:#f9f9f9;padding:20px;border-radius:12px;border:4px solid #0078d4;display:inline-block;position:relative;overflow:hidden;">
<h1>🎉 Dunder Mifflin Certificate 🎉</h1>
<p id="certificateText"></p>
<p><i>Official Office Fan!</i></p>
<p><b>— Dylan</b></p>
</div>
<br>
<button onclick="saveCertificate()">Save Certificate 💾</button>
</div>

<script>
// ---------- LEVEL 1 ----------
const gameArea=document.getElementById("gameArea");
const scoreText=document.getElementById("level1Score");
let score=0;
const totalPapers=6;
let papers=[];

function createPaper(){
  const paper=document.createElement("div");
  paper.className="paper"; paper.innerText="📄";
  const padding=20;
  const maxX=gameArea.clientWidth-30-padding;
  const maxY=gameArea.clientHeight-30-padding;
  let x=padding+Math.random()*maxX;
  let y=padding+Math.random()*maxY;
  paper.style.left=x+"px"; paper.style.top=y+"px";
  let dx=(Math.random()*0.5+0.3)*(Math.random()<0.5?-1:1);
  let dy=(Math.random()*0.5+0.3)*(Math.random()<0.5?-1:1);
  paper.onclick=()=>{
    paper.remove(); score++; updateScore();
    if(score>=totalPapers) setTimeout(()=>goTo('level2'),500);
  };
  gameArea.appendChild(paper);
  papers.push({el:paper,dx,dy});
}
function movePapers(){
  const padding=20;
  const maxX=gameArea.clientWidth-30-padding;
  const maxY=gameArea.clientHeight-30-padding;
  papers.forEach(p=>{
    let x=p.el.offsetLeft+p.dx;
    let y=p.el.offsetTop+p.dy;
    if(x<padding||x>maxX) p.dx*=-1;
    if(y<padding||y>maxY) p.dy*=-1;
    p.el.style.left=x+"px"; p.el.style.top=y+"px";
  });
  requestAnimationFrame(movePapers);
}
function updateScore(){ scoreText.innerText="Score: "+score+"/"+totalPapers; }
for(let i=0;i<totalPapers;i++) createPaper();
movePapers();
updateScore();

// ---------- LEVEL 2: Michael Puzzle ----------
const puzzleArea=document.getElementById("puzzleArea");
const puzzlePieces=[];
const pieceUrls=[
  "https://www.example.com/michael-piece1.png",
  "https://www.example.com/michael-piece2.png",
  "https://www.example.com/michael-piece3.png",
  "https://www.example.com/michael-piece4.png",
  "https://www.example.com/michael-piece5.png",
  "https://www.example.com/michael-piece6.png"
];
for(let i=0;i<6;i++){
  const piece=document.createElement("img");
  piece.src=pieceUrls[i];
  piece.className="piece";
  piece.style.top=Math.random()*200+"px";
  piece.style.left=Math.random()*200+"px";
  piece.draggable=true;
  piece.addEventListener("dragstart",e=>{e.dataTransfer.setData("text/plain",i);});
  puzzleArea.appendChild(piece);
  puzzlePieces.push(piece);
}
puzzleArea.addEventListener("dragover", e=>e.preventDefault());
puzzleArea.addEventListener("drop", e=>{
  const idx=e.dataTransfer.getData("text/plain");
  const piece=puzzlePieces[idx];
  piece.style.top=(50+Math.random()*100)+"px";
  piece.style.left=(50+Math.random()*100)+"px";
});
function checkPuzzle(){ goTo("level3"); }

// ---------- LEVEL 3 ----------
function nextLevel(){ goTo("level4"); }

// ---------- LEVEL 4 ----------
function fakeOut(){ goTo("fakeout"); }

// ---------- MICHAEL CLIP ----------
function playMichaelClip(){
  goTo("michaelClipScreen");
  const video=document.getElementById("michaelVideo");
  video.onended=()=>showCertificate();
}

// ---------- LEVEL 5 CERTIFICATE ----------
function showCertificate(){
  const name=document.getElementById("nameInput").value||"The Office Fan";
  document.getElementById("certificateText").innerHTML=
    `This certifies that<br><br><b>${name}</b><br><br>is an<br><br><b>Honorary Dunder Mifflin Employee 💼</b>`;
  goTo("level5"); startConfetti(); startProps();
}

// ---------- CONFETTI ----------
function startConfetti(){
  for(let i=0;i<80;i++){
    const c=document.createElement("div"); c.className="confetti";
    c.style.left=Math.random()*100+"vw";
    c.style.backgroundColor=["#0078d4","#ffd166","#c9184a","#00b894"][Math.floor(Math.random()*4)];
    c.style.animationDuration=(2+Math.random()*2)+"s";
    document.body.appendChild(c);
    setTimeout(()=>c.remove(),4000);
  }
}

// ---------- FUN OFFICE PROPS ----------
function startProps(){
  const props=["📄","☕","📎","🖊️"];
  for(let i=0;i<40;i++){
    const p=document.createElement("div"); p.className="prop"; p.innerText=props[Math.floor(Math.random()*props.length)];
    p.style.left=Math.random()*100+"vw";
    p.style.fontSize=(12+Math.random()*18)+"px";
    const speed=2+Math.random()*2;
    document.body.appendChild(p);
    let y=-20;
    function fall(){
      y+=speed;
      if(y>window.innerHeight) {p.remove(); return;}
      p.style.top=y+"px";
      requestAnimationFrame(fall);
    }
    fall();
  }
}

// ---------- SAVE CERTIFICATE ----------
function saveCertificate(){
  html2canvas(document.getElementById("certificate")).then(canvas=>{
    const link=document.createElement("a");
    link.download="DunderMifflin_Certificate.png";
    link.href=canvas.toDataURL();
    link.click();
  });
}

// ---------- NAVIGATION ----------
function goTo(id){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}
</script>
</body>
</html>
