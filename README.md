<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>家庭小游戏 - เกมครอบครัวภาษาจีน</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: "Segoe UI", sans-serif;
    }

    body{
      background: linear-gradient(135deg,#ffe4ec,#fff5d9);
      min-height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      padding:20px;
    }

    .container{
      width:100%;
      max-width:900px;
      background:white;
      border-radius:25px;
      padding:30px;
      box-shadow:0 10px 30px rgba(0,0,0,0.15);
      text-align:center;
    }

    h1{
      color:#ff4d6d;
      margin-bottom:10px;
      font-size:42px;
    }

    .subtitle{
      color:#666;
      margin-bottom:25px;
      font-size:18px;
    }

    .score-box{
      display:flex;
      justify-content:space-between;
      margin-bottom:25px;
      flex-wrap:wrap;
      gap:10px;
    }

    .score-card{
      flex:1;
      min-width:150px;
      background:#fff0f3;
      padding:15px;
      border-radius:18px;
      font-size:20px;
      font-weight:bold;
      color:#d6336c;
    }

    .question-box{
      background:#fff8db;
      border-radius:20px;
      padding:30px;
      margin-bottom:25px;
    }

    .question-title{
      font-size:28px;
      color:#ff6b6b;
      margin-bottom:10px;
    }

    .question-pinyin{
      font-size:22px;
      color:#888;
      margin-bottom:15px;
    }

    .question-meaning{
      font-size:22px;
      color:#444;
    }

    .choices{
      display:grid;
      grid-template-columns:repeat(2,1fr);
      gap:15px;
    }

    button{
      border:none;
      padding:18px;
      border-radius:18px;
      font-size:22px;
      cursor:pointer;
      transition:0.25s;
      font-weight:bold;
    }

    .choice-btn{
      background:#74c0fc;
      color:white;
    }

    .choice-btn:hover{
      transform:scale(1.05);
      background:#4dabf7;
    }

    .correct{
      background:#51cf66 !important;
    }

    .wrong{
      background:#ff6b6b !important;
    }

    .next-btn{
      margin-top:25px;
      background:#ff922b;
      color:white;
      width:220px;
    }

    .next-btn:hover{
      background:#f76707;
    }

    .result{
      display:none;
    }

    .result h2{
      font-size:42px;
      color:#e64980;
      margin-bottom:20px;
    }

    .emoji{
      font-size:80px;
      margin-bottom:15px;
    }

    .restart-btn{
      background:#845ef7;
      color:white;
      margin-top:20px;
      width:220px;
    }

    .restart-btn:hover{
      background:#7048e8;
    }

    @media(max-width:700px){
      .choices{
        grid-template-columns:1fr;
      }

      h1{
        font-size:34px;
      }
    }
  </style>
</head>

<body>

<div class="container">

  <h1>家庭小游戏 👨‍👩‍👧</h1>
  <div class="subtitle">
    เกมทายคำศัพท์สมาชิกในครอบครัวภาษาจีน
  </div>

  <div id="gameArea">

    <div class="score-box">
      <div class="score-card">
        คะแนน: <span id="score">0</span>
      </div>

      <div class="score-card">
        ข้อที่: <span id="questionNumber">1</span>
      </div>
    </div>

    <div class="question-box">
      <div class="question-title" id="questionChinese">
        爸爸
      </div>

      <div class="question-pinyin" id="questionPinyin">
        bàba
      </div>

      <div class="question-meaning">
        คำนี้หมายถึงอะไร?
      </div>
    </div>

    <div class="choices" id="choices">
    </div>

    <button class="next-btn" id="nextBtn">
      ข้อต่อไป →
    </button>

  </div>

  <div class="result" id="resultArea">
    <div class="emoji">🎉</div>
    <h2>จบเกมแล้ว!</h2>

    <p style="font-size:28px; color:#444;">
      คุณได้คะแนน
      <span id="finalScore"></span>
      คะแนน
    </p>

    <button class="restart-btn" onclick="restartGame()">
      เล่นอีกครั้ง
    </button>
  </div>

</div>

<script>

const questions = [

  {
    chinese:"爸爸",
    pinyin:"bàba",
    correct:"พ่อ",
    choices:["พ่อ","แม่","พี่สาว","น้องชาย"]
  },

  {
    chinese:"妈妈",
    pinyin:"māma",
    correct:"แม่",
    choices:["ปู่","แม่","ลูกสาว","พี่ชาย"]
  },

  {
    chinese:"哥哥",
    pinyin:"gēge",
    correct:"พี่ชาย",
    choices:["น้องสาว","พี่ชาย","ตา","ยาย"]
  },

  {
    chinese:"姐姐",
    pinyin:"jiějie",
    correct:"พี่สาว",
    choices:["พี่สาว","ลุง","พ่อ","ลูกชาย"]
  },

  {
    chinese:"弟弟",
    pinyin:"dìdi",
    correct:"น้องชาย",
    choices:["น้องชาย","แม่","พี่สาว","อา"]
  },

  {
    chinese:"妹妹",
    pinyin:"mèimei",
    correct:"น้องสาว",
    choices:["ลูกชาย","น้องสาว","ป้า","ตา"]
  },

  {
    chinese:"爷爷",
    pinyin:"yéye",
    correct:"ปู่/ตา",
    choices:["ปู่/ตา","แม่","ลูกสาว","พี่ชาย"]
  },

  {
    chinese:"奶奶",
    pinyin:"nǎinai",
    correct:"ย่า/ยาย",
    choices:["ย่า/ยาย","น้องชาย","พ่อ","อา"]
  }

];

let currentQuestion = 0;
let score = 0;

const questionChinese = document.getElementById("questionChinese");
const questionPinyin = document.getElementById("questionPinyin");
const choicesDiv = document.getElementById("choices");
const scoreSpan = document.getElementById("score");
const questionNumber = document.getElementById("questionNumber");
const nextBtn = document.getElementById("nextBtn");

function loadQuestion(){

  const q = questions[currentQuestion];

  questionChinese.innerText = q.chinese;
  questionPinyin.innerText = q.pinyin;

  questionNumber.innerText = currentQuestion + 1;

  choicesDiv.innerHTML = "";

  q.choices.forEach(choice => {

    const btn = document.createElement("button");

    btn.innerText = choice;
    btn.classList.add("choice-btn");

    btn.onclick = () => checkAnswer(btn, choice);

    choicesDiv.appendChild(btn);

  });

}

function checkAnswer(button, selected){

  const q = questions[currentQuestion];

  const allButtons = document.querySelectorAll(".choice-btn");

  allButtons.forEach(btn => {
    btn.disabled = true;

    if(btn.innerText === q.correct){
      btn.classList.add("correct");
    }
  });

  if(selected === q.correct){

    score++;
    scoreSpan.innerText = score;

  }else{

    button.classList.add("wrong");

  }

}

nextBtn.addEventListener("click", () => {

  currentQuestion++;

  if(currentQuestion < questions.length){

    loadQuestion();

  }else{

    showResult();

  }

});

function showResult(){

  document.getElementById("gameArea").style.display = "none";

  document.getElementById("resultArea").style.display = "block";

  document.getElementById("finalScore").innerText =
    score + " / " + questions.length;

}

function restartGame(){

  currentQuestion = 0;
  score = 0;

  scoreSpan.innerText = 0;

  document.getElementById("gameArea").style.display = "block";
  document.getElementById("resultArea").style.display = "none";

  loadQuestion();

}

loadQuestion();

</script>

</body>
</html>
