<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Office Quiz Game</title>
<style>
body {
  margin:0;
  font-family:Arial, sans-serif;
  background:#fff8e7;
  color:#333;
  text-align:center;
}
.screen { display:none; padding:20px; }
.active { display:block; }
button {
  background:#0078d4;
  color:white;
  border:none;
  padding:12px 20px;
  margin:10px;
  font-size:16px;
  border-radius:10px;
  cursor:pointer;
}
button:hover { background:#005ea6; }
#timerBarContainer {
  width:80%; height:20px; background:#ddd; margin:10px auto; border-radius:10px; overflow:hidden;
}
#timerBar { width:100%; height:100%; background:#d62828; transition:width 1s linear;}
.correct {background:#28a745 !important;}
.wrong {background:#dc3545 !important;}
h1 { margin-bottom:15px; }
.confetti {position:fixed;width:8px;height:14px;top:-20px;}
@keyframes fall {to {transform: translateY(110vh) rotate(360deg);}}
</style>
</head>
<body>

<!-- QUIZ SCREEN -->
<div id="quizScreen" class="screen active">
  <h1>The Office Quiz</h1>
  <div id="timerBarContainer"><div id="timerBar"></div></div>
  <div id="questionText"></div>
  <div id="answerButtons"></div>
</div>

<!-- END SCREEN -->
<div id="endScreen" class="screen">
  <h1>🎉 Congratulations! 🎉</h1>
  <p>You finished the quiz!</p>
  <p id="scoreText"></p>
</div>

<script>
// ---------- QUIZ DATA ----------
const quizData = [
  { question: "Who is the Regional Manager of Dunder Mifflin Scranton?", answers: ["Michael Scott","Jim Halpert","Dwight Schrute","Pam Beesly"], correct:0 },
  { question: "What is Dwight Schrute's job title?", answers:["Assistant to the Regional Manager","Salesman","Receptionist","Accountant"], correct:0 },
  { question: "Who is Pam's husband?", answers:["Jim Halpert","Michael Scott","Ryan Howard","Kevin Malone"], correct:0 },
  { question: "Which office prank is Jim famous for?", answers:["Putting Dwight's stapler in Jello","Swapping his chair","Filling his desk with balloons","Putting his phone in water"], correct:0 },
  { question: "Who started the fire drill that led to chaos?", answers:["Ryan","Michael","Creed","Kelly"], correct:0 },
  { question: "What is Michael Scott's favorite catchphrase?", answers:["That's what she said","Boom roasted","Bears. Beets. Battlestar Galactica","I declare bankruptcy"], correct:0 },
  { question: "Which character becomes the Scranton branch manager after Michael leaves?", answers:["Andy Bernard","Dwight Schrute","Jim Halpert","Ryan Howard"], correct:1 },
  { question: "Who is the receptionist at Dunder Mifflin?", answers:["Pam Beesly","Kelly Kapoor","Angela Martin","Jan Levinson"], correct:0 },
  { question: "What is the name of Michael's movie?", answers:["Threat Level Midnight","Die Hard 2","Michael's Office","Scranton Diaries"], correct:0 },
  { question: "Which character has a beet farm?", answers:["Dwight Schrute","Jim Halpert","Andy Bernard","Stanley Hudson"], correct:0 }
];

let currentQuestion = 0;
let score = 0;
let countdown;
const timeLimit = 5;
let timeLeft;

// ---------- ELEMENTS ----------
const questionText = document.getElementById("questionText");
const answerButtons = document.getElementById("answerButtons");
const timerBar = document.getElementById("timerBar");

// ---------- FUNCTIONS ----------
function startQuiz(){
  currentQuestion = 0;
  score = 0;
  showQuestion();
}

function showQuestion(){
  if(currentQuestion >= quizData.length){
    endQuiz();
    return;
  }

  const q = quizData[currentQuestion];
  questionText.innerText = q.question;
  answerButtons.innerHTML = "";

  q.answers.forEach((ans, idx)=>{
    const btn = document.createElement("button");
    btn.innerText = ans;
    btn.onclick = ()=>selectAnswer(idx, btn);
    answerButtons.appendChild(btn);
  });

  timeLeft = timeLimit;
  updateTimerBar();
  clearInterval(countdown);
  countdown = setInterval(()=>{
    timeLeft--;
    updateTimerBar();
    if(timeLeft <= 0){
      clearInterval(countdown);
      selectAnswer(null);
    }
  },1000);
}

function updateTimerBar(){
  timerBar.style.width = `${(timeLeft/timeLimit)*100}%`;
}

function selectAnswer(selected, btn){
  clearInterval(countdown);
  const q = quizData[currentQuestion];
  const correct = q.correct;

  // Highlight answers
  Array.from(answerButtons.children).forEach((b,i)=>{
    if(i===correct) b.classList.add("correct");
    else if(i===selected) b.classList.add("wrong");
    b.disabled = true;
  });

  if(selected === correct) score++;

  currentQuestion++;
  setTimeout(showQuestion, 1000); // delay to show feedback
}

function endQuiz(){
  document.getElementById("quizScreen").classList.remove("active");
  const endScreen = document.getElementById("endScreen");
  endScreen.classList.add("active");
  document.getElementById("scoreText").innerText = `Your score: ${score}/${quizData.length}`;

  // Show confetti if perfect score
  if(score===quizData.length) startConfetti();
}

// ---------- CONFETTI ----------
function startConfetti(){
  for(let i=0;i<100;i++){
    const c=document.createElement("div"); c.className="confetti";
    c.style.left=Math.random()*100+"vw";
    c.style.backgroundColor=["#0078d4","#ffd166","#28a745","#dc3545"][Math.floor(Math.random()*4)];
    c.style.animationDuration=(2+Math.random()*2)+"s";
    document.body.appendChild(c);
    setTimeout(()=>c.remove(),4000);
  }
}

// ---------- START QUIZ ----------
startQuiz();
</script>
</body>
</html>

