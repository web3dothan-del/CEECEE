<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For CEECEE 🥹💖</title>

<style>
*{
  box-sizing:border-box;
  margin:0;
  padding:0;
  font-family:'Georgia', serif;
}
body{
  height:100vh;
  background:radial-gradient(circle at top,#1a1f3c,#050510);
  display:flex;
  justify-content:center;
  align-items:center;
  overflow:hidden;
  color:white;
}

.card{
  width:90%;
  max-width:420px;
  padding:32px 26px;
  border-radius:24px;
  background:rgba(255,255,255,0.08);
  backdrop-filter:blur(14px);
  box-shadow:0 20px 50px rgba(0,0,0,0.6);
  text-align:center;
  animation:fadeIn 0.7s ease;
}

.hidden{ display:none; }

h1{
  font-size:26px;
  margin-bottom:14px;
  color:#ffd6ff;
}
p{
  font-size:15px;
  line-height:1.8;
  opacity:0.95;
}

input{
  width:85%;
  margin-top:18px;
  padding:14px;
  border-radius:18px;
  border:none;
  outline:none;
  font-size:15px;
}

button{
  margin-top:20px;
  padding:14px 26px;
  border-radius:30px;
  border:none;
  font-size:15px;
  cursor:pointer;
  transition:0.3s;
}

.primary{
  background:linear-gradient(135deg,#ff9de2,#c77dff);
  color:#1a0b1f;
  font-weight:bold;
}
.primary:hover{ transform:scale(1.05); }

.no{
  background:#ffffff30;
  color:white;
  position:absolute;
}

.loader{
  margin-top:12px;
  opacity:0.8;
  animation:pulse 1.4s infinite;
}

.love p{
  opacity:0;
  transform:translateY(10px);
  transition:1s;
  margin-bottom:14px;
}
.love p.show{
  opacity:1;
  transform:translateY(0);
}

.star{
  position:absolute;
  bottom:-20px;
  color:rgba(255,255,255,0.6);
  animation:floatUp 8s linear infinite;
  pointer-events:none;
}

@keyframes fadeIn{
  from{opacity:0; transform:scale(0.95);}
  to{opacity:1; transform:scale(1);}
}
@keyframes pulse{
  0%{opacity:.3;}
  50%{opacity:1;}
  100%{opacity:.3;}
}
@keyframes floatUp{
  0%{transform:translateY(0); opacity:0;}
  10%{opacity:1;}
  100%{transform:translateY(-120vh); opacity:0;}
}
</style>
</head>

<body>

<!-- LOGIN -->
<div class="card" id="login">
  <h1>Hey… 🥹</h1>
  <p>Before you enter, what nickname did you give me?</p>
  <input id="nick" placeholder="Type it softly…">
  <button class="primary" onclick="enter()">Enter ✨</button>
  <p id="error" style="color:#ffb3c6;margin-top:10px;"></p>
</div>

<!-- LOADING -->
<div class="card hidden" id="loading">
  <h1>Just a moment, CEECEE 🌙</h1>
  <p class="loader">Something gentle is loading…</p>
</div>

<!-- QUESTION -->
<div class="card hidden" id="question">
  <h1>CEECEE 🥹</h1>
  <p>Will you be my Valentine? 💕</p>
  <button class="primary" onclick="yes()">YES 💖</button>
  <button class="no" id="noBtn">NO 😏</button>
</div>

<!-- SUCCESS -->
<div class="card hidden" id="success">
  <h1>You chose me… 🥹💞</h1>
  <p>I don’t need a special day to choose you,  
  but I’m grateful this one led me to you.</p>

  <button class="primary" onclick="showLove()">
    LOVE MESSAGE FOR YOU 💌
  </button>

  <div class="love hidden" id="loveText">
    <p>“Can I ask you something?” he said softly.  
    “Yes,” she replied, curious.</p>

    <p>“Can I be your safe place?” he asked, his eyes gentle.  
    “What does that mean?” she asked.</p>

    <p>“It means whenever your heart feels heavy, you can come to me.  
    When the world exhausts you, you can run to me.”</p>

    <p>“But why do you want to be my safe place?” she asked softly.</p>

    <p>“Because I never want CEECEE to feel alone.  
    I want you to share everything with me—without fear, without hesitation.”</p>
  </div>
</div>

<script>
const validNames=["chuchu","chu chu","chuu"];
const login=document.getElementById("login");
const loading=document.getElementById("loading");
const question=document.getElementById("question");
const success=document.getElementById("success");

function enter(){
  const v=nick.value.trim().toLowerCase();
  if(validNames.includes(v)){
    login.classList.add("hidden");
    loading.classList.remove("hidden");
    setTimeout(()=>{
      loading.classList.add("hidden");
      question.classList.remove("hidden");
    },2200);
  }else{
    error.innerText="Hmm… that doesn’t sound like what you call me 🥹";
  }
}

const noBtn=document.getElementById("noBtn");
noBtn.addEventListener("mouseover",moveNo);
noBtn.addEventListener("touchstart",moveNo);
function moveNo(){
  noBtn.style.left=Math.random()*200+"px";
  noBtn.style.top=Math.random()*120+"px";
}

function yes(){
  question.classList.add("hidden");
  success.classList.remove("hidden");
}

function showLove(){
  loveText.classList.remove("hidden");
  const lines=document.querySelectorAll(".love p");
  lines.forEach((p,i)=>{
    setTimeout(()=>p.classList.add("show"),i*1200);
  });
}

// stars
setInterval(()=>{
  const s=document.createElement("div");
  s.className="star";
  s.innerText="✨";
  s.style.left=Math.random()*100+"vw";
  document.body.appendChild(s);
  setTimeout(()=>s.remove(),8000);
},700);
</script>

</body>
</html>
