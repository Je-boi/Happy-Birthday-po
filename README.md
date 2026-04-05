<!DOCTYPE html>
<html>
<head>
<title>Birthday Surprise 💖</title>

<style>
html,body{
  margin:0;
  padding:0;
  width:100%;
  height:100%;
  font-family:Arial,sans-serif;
  overflow:hidden;
}

.screen{
  position:absolute;
  width:100%;
  height:100%;
  display:none;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  text-align:center;
}
.active{display:flex;}

.pink-bg{background:linear-gradient(135deg,#ffc0cb,#ffe4ec);}
.jolly-bg{background:linear-gradient(45deg,#ff9a9e,#fad0c4);}

/* centered options */
#qOptions{
  display:flex;
  flex-direction:column;
  align-items:center;
}

/* buttons */
button{
  padding:12px 25px;
  margin:10px;
  border:none;
  border-radius:25px;
  cursor:pointer;
  background:linear-gradient(45deg,#ff4d6d,#ff758c);
  color:white;
  font-size:15px;
}

/* confetti */
.confetti{
  position:absolute;
  width:10px;
  height:10px;
  border-radius:50%;
  top:-10px;
  animation:fall linear forwards;
}
@keyframes fall{
  to{transform:translateY(110vh) rotate(360deg);}
}

/* popup */
.popup{
  position:fixed;
  top:50%;left:50%;
  transform:translate(-50%,-50%);
  background:#d83c7b;
  color:white;
  padding:20px;
  border-radius:20px;
  display:none;
  width:300px;
  text-align:center;
}

/* gif center */
.reward{
  width:150px;
  display:block;
  margin:15px auto;
}

/* LETTER 💌 */
.letter-wrapper{
  display:flex;
  justify-content:center;
  align-items:center;
  height:100%;
}

.letter-content{
  width:360px;
  height:80vh;
  background:linear-gradient(180deg,#fff0f5,#ffe4ec);
  border: 2px solid #e74c3c;
  border-radius:25px;
  padding:25px;
  overflow:auto;
  box-shadow:0 8px 25px rgba(0,0,0,0.25);
  position:relative;
}

/* input */
input{
  padding:10px;
  border-radius:10px;
  border:none;
  text-align:center;
}
</style>
</head>

<body>

<!-- START -->
<div id="start" class="screen active pink-bg">
  <h2>Click this 👇</h2>
  <button id="startBtn">CLICK ME</button>
</div>

<!-- BDAY -->
<div id="bday" class="screen jolly-bg">
  <h1 style="font-size:2.2rem;">🎉 Happy Birthday Baby! 🎉</h1>
  <img src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif" style="width:300px;">
</div>

<!-- READY -->
<div id="ready" class="screen jolly-bg">
  <h2>Are you ready for your gift? 👀</h2>
  <button id="readyBtn">Yes!!</button>
</div>

<!-- INTRO -->
<div id="intro" class="screen pink-bg">
  <h2>Before that, I prepared a small quiz for you goodluck baby!! 💗</h2>
  <button id="gameBtn">Okay??</button>
</div>

<!-- QUIZ -->
<div id="game" class="screen pink-bg">
  <h2 id="qTitle"></h2>
  <div id="qOptions"></div>
</div>

<!-- WORD -->
<div id="word" class="screen pink-bg">
  <h2>Guess the Word!</h2>
  <p>Word na favorite ko ipangdescribe sa'yo that starts with M and ends in A 👀</p>
  <input id="wordInput">
  <button id="wordBtn">Guess</button>
</div>

<!-- GIFT BUTTON -->
<div id="giftBtnScreen" class="screen pink-bg">
  <h2>Congratulations baby here's your gift!! 🎁</h2>
  <button id="giftBtn">Open Gift</button>
</div>

<!-- CAT + LETTER -->
<div id="gift" class="screen pink-bg">

  <div id="catStage">
    <p style="color:black;">Typing....</p>
    <img src="https://media.giphy.com/media/JIX9t2j0ZTN9S/giphy.gif" style="width:220px; display:block; margin:auto;">
  </div>

  <div id="letter" class="letter-wrapper" style="display:none;">
    <div class="letter-content">
      <!-- cute hearts top -->
      <div style="position:absolute; top:10px; left:50%; transform:translateX(-50%); font-size:20px;">
        💌 💖 💌
      </div>

      <!-- letter text -->
      <div class="letter-text" style="margin-top:40px; line-height:1.6; font-size:16px; text-align:left;">
        <p><b>Dear Baby 💖</b></p>
        <p>
          Happy birthday love ko 😘 I hope you enjoy this little surprise I made for you. 
          You are my favorite person and you make every day brighter. 💗
          I love your smile, your laugh, and just you being you. Can't wait to celebrate more memories together.
          Hope this gift makes you smile as much as you make me smile every day.
        </p>
        <p style="margin-top:20px;"><b>Love always 💕</b></p>
      </div>

      <!-- cute hearts bottom -->
      <div style="position:absolute; bottom:10px; left:50%; transform:translateX(-50%); font-size:20px;">
        ❤️ 💕 ❤️
      </div>

      <!-- envelope flap -->
      <div style="
          position:absolute;
          top:0;
          left:50%;
          width:0; 
          height:0; 
          border-left:20px solid transparent;
          border-right:20px solid transparent;
          border-bottom:20px solid #ffe4ec;
          transform:translateX(-50%) rotate(0deg);
      "></div>

    </div>
  </div>

</div>

<!-- POPUP -->
<div id="popup" class="popup">
  <p id="popupText"></p>
  <img id="rewardGif" class="reward" style="display:none;">
  <button id="popupBtn">Next</button>
</div>

<script>

/* ELEMENTS */
const screens={
start:document.getElementById('start'),
bday:document.getElementById('bday'),
ready:document.getElementById('ready'),
intro:document.getElementById('intro'),
game:document.getElementById('game'),
word:document.getElementById('word'),
giftBtnScreen:document.getElementById('giftBtnScreen'),
gift:document.getElementById('gift')
};

const qTitle=document.getElementById('qTitle');
const qOptions=document.getElementById('qOptions');
const rewardGif=document.getElementById('rewardGif');

const popupBox=document.getElementById('popup');
const popupText=document.getElementById('popupText');
const popupBtn=document.getElementById('popupBtn');

let popupNext=null;

/* SCREEN */
function showScreen(next){
Object.values(screens).forEach(s=>s.classList.remove('active'));
next.classList.add('active');
}

/* CONFETTI */
function confetti(){
for(let i=0;i<60;i++){
setTimeout(()=>{
let c=document.createElement('div');
c.className='confetti';
c.style.left=Math.random()*100+'vw';
c.style.background=`hsl(${Math.random()*360},100%,50%)`;
c.style.animationDuration=(2+Math.random()*3)+'s';
document.body.appendChild(c);
setTimeout(()=>c.remove(),4000);
},Math.random()*1500);
}
}

/* POPUP FIX */
popupBtn.onclick=()=>{
popupBox.style.display='none';
if(popupNext){
let next=popupNext;
popupNext=null;
next();
}
};

function popup(msg,cb){
popupText.textContent=msg;
popupBox.style.display='block';
popupNext=cb;
}

/* FLOW */
startBtn.onclick=()=>{
showScreen(screens.bday);
confetti();
setTimeout(()=>showScreen(screens.ready),3000);
};

readyBtn.onclick=()=>showScreen(screens.intro);

gameBtn.onclick=()=>{
qIndex=0;
showScreen(screens.game);
loadQ();
};

/* QUIZ */
const questions=[
["Who's birthday is it today?",["Si Tita","Kapitbahay","Hannah Rian Manuel Pascua my Loves"],2,"Yeheyyy Happy Birthday baby!! 🎉"],
["Sino mas cute?",["Ikaw","Ako","Parehas (pero mas lamang ikaw)"],2,"Of course parehas pero mas lamang ka pa din 😉"],
["What am I to you?",["Friend","Classmate","Favorite Person"],2,"Yeheyyy, ofc ako na 'to e great job baby!! 😍"]
];

let qIndex=0;

function loadQ(){
const q=questions[qIndex];
qTitle.textContent=q[0];
qOptions.innerHTML='';

q[1].forEach((opt,i)=>{
const btn=document.createElement('button');
btn.textContent=opt;

btn.onclick=()=>{
if(i===q[2]){
confetti();
rewardGif.src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif";
rewardGif.style.display="block";

popup(q[3],()=>{
rewardGif.style.display="none";
qIndex++;

if(qIndex<questions.length){
loadQ();
}else{
showScreen(screens.word);
}
});

}else{
popup("❌ Try again baby u can do it 😘");
}
};

qOptions.appendChild(btn);
});
}

/* WORD */
wordBtn.onclick=()=>{
let val=wordInput.value.toLowerCase();

if(val==="maganda"){
confetti();
rewardGif.style.display="block";

popup("Congrats to the most maganda and cutest na nilalang sa balat ng lupa!!! 😍",()=>{
rewardGif.style.display="none";
showScreen(screens.giftBtnScreen);
});
}else{
popup("Try again baby!!");
}

wordInput.value='';
};

/* GIFT */
giftBtn.onclick=()=>{
showScreen(screens.gift);

setTimeout(()=>{
document.getElementById('catStage').style.display='none';
document.getElementById('letter').style.display='flex';
},2500);
};

</script>

</body>
</html>
