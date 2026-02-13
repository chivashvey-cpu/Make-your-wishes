<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Lavender Wish Night ✨</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&family=Playfair+Display:wght@600&display=swap" rel="stylesheet">  
  
<style>  
*{margin:0;padding:0;box-sizing:border-box;}  
body{  
  height:100vh;  
  overflow:hidden;  
  font-family:'Poppins',sans-serif;  
  background:linear-gradient(to top,#140628 0%,#2d0f4f 40%,#5e35b1 75%,#c8a2ff 100%);  
  display:flex;  
  justify-content:center;  
  align-items:center;  
  color:white;  
  animation:fadeIn 2s ease forwards;  
}  
  
/* PARALLAX WRAPPER */  
.parallax{  
  position:absolute;  
  width:120%;  
  height:120%;  
  top:-10%;  
  left:-10%;  
  pointer-events:none;  
  transition:transform .2s ease-out;  
}  
  
/* STARS */  
.star{  
  position:absolute;  
  width:2px;  
  height:2px;  
  background:white;  
  border-radius:50%;  
  opacity:.8;  
  animation:twinkle 3s infinite ease-in-out;  
}  
  
@keyframes twinkle{  
  0%,100%{opacity:.2}  
  50%{opacity:1}  
}  
  
/* SHOOTING STAR */  
.shooting-star{  
  position:absolute;  
  width:2px;  
  height:80px;  
  background:linear-gradient(to bottom,white,transparent);  
  opacity:.8;  
  transform:rotate(45deg);  
  animation:shoot 1.2s linear forwards;  
}  
  
@keyframes shoot{  
  from{transform:translate(0,0) rotate(45deg);opacity:1}  
  to{transform:translate(-400px,400px) rotate(45deg);opacity:0}  
}  
  
/* LANTERN */  
.lantern{  
  position:absolute;  
  bottom:-100px;  
  width:60px;  
  height:auto;  
  text-align:center;  
  animation:rise linear forwards;  
}  
  
.lantern-body{  
  width:22px;  
  height:30px;  
  margin:auto;  
  background:radial-gradient(circle at 50% 30%,#fff5cc,#f6c96b 60%,#d89a1e);  
  border-radius:8px;  
  box-shadow:0 0 25px rgba(255,215,120,.9);  
}  
  
.lantern-text{  
  font-size:10px;  
  margin-bottom:5px;  
  opacity:.9;  
}  
  
/* GLASS BOX */  
.box{  
  backdrop-filter:blur(25px);  
  background:rgba(255,255,255,0.08);  
  border:1px solid rgba(255,255,255,0.2);  
  border-radius:28px;  
  padding:45px 35px;  
  text-align:center;  
  width:90%;  
  max-width:420px;  
  box-shadow:0 15px 40px rgba(0,0,0,.4);  
  animation:floatBox 6s ease-in-out infinite;  
  z-index:10;  
}  
  
h1{  
  font-family:'Playfair Display',serif;  
  font-size:36px;  
  margin-bottom:10px;  
}  
  
.subtitle{  
  font-size:14px;  
  opacity:.85;  
  margin-bottom:30px;  
}  
  
input{  
  width:100%;  
  padding:14px 18px;  
  border-radius:40px;  
  border:none;  
  outline:none;  
  margin-bottom:20px;  
  background:rgba(255,255,255,0.15);  
  color:white;  
}  
  
button{  
  width:100%;  
  padding:14px;  
  border:none;  
  border-radius:40px;  
  cursor:pointer;  
  background:linear-gradient(90deg,#c8a2ff,#f6c96b);  
  color:white;  
  box-shadow:0 10px 25px rgba(0,0,0,.4);  
  transition:.3s ease;  
}  
  
button:hover{transform:translateY(-3px) scale(1.03);}  
button:active{transform:scale(.96);}  
  
/* GOLD PULSE */  
.pulse{  
  animation:pulseGlow .8s ease;  
}  
  
@keyframes pulseGlow{  
  0%{box-shadow:0 0 0 rgba(255,215,120,0)}  
  50%{box-shadow:0 0 40px rgba(255,215,120,.8)}  
  100%{box-shadow:0 0 0 rgba(255,215,120,0)}  
}  
  
@keyframes rise{  
  from{transform:translateY(0);opacity:1}  
  to{transform:translateY(-120vh);opacity:0}  
}  
  
@keyframes floatBox{  
  0%,100%{transform:translateY(0)}  
  50%{transform:translateY(-8px)}  
}  
  
@keyframes fadeIn{  
  from{opacity:0}  
  to{opacity:1}  
}  
  
</style>  
</head>  
<body>  
  
<div class="parallax" id="parallaxLayer"></div>  
  
<div class="box" id="wishBox">  
  <h1>Make a Wish ✨</h1>  
  <p class="subtitle">Let the lavender night carry your dream 💜</p>  
  <input type="text" id="wishInput" placeholder="Type your wish here...">  
  <button onclick="sendWish()">Release Lantern 🏮</button>  
</div>  
  
<!-- Ambient sound -->  
<audio autoplay loop>  
  <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_115b9b3c13.mp3" type="audio/mpeg">  
</audio>  
  
<script>  
  
/* STORAGE */  
let wishes = JSON.parse(localStorage.getItem("lavenderWishes")) || [];  
function save(){localStorage.setItem("lavenderWishes",JSON.stringify(wishes));}  
  
/* STARS */  
for(let i=0;i<150;i++){  
  let star=document.createElement("div");  
  star.className="star";  
  star.style.left=Math.random()*window.innerWidth+"px";  
  star.style.top=Math.random()*window.innerHeight+"px";  
  star.style.animationDuration=2+Math.random()*4+"s";  
  document.getElementById("parallaxLayer").appendChild(star);  
}  
  
/* SHOOTING STAR */  
function shootingStar(){  
  let s=document.createElement("div");  
  s.className="shooting-star";  
  s.style.left=Math.random()*window.innerWidth+"px";  
  s.style.top=Math.random()*window.innerHeight/2+"px";  
  document.body.appendChild(s);  
  setTimeout(()=>s.remove(),1200);  
}  
setInterval(()=>{if(Math.random()<.3)shootingStar();},4000);  
  
/* PARALLAX */  
document.addEventListener("mousemove",(e)=>{  
  let x=(e.clientX/window.innerWidth-.5)*20;  
  let y=(e.clientY/window.innerHeight-.5)*20;  
  document.getElementById("parallaxLayer").style.transform=`translate(${x}px,${y}px)`;  
});  
  
/* CREATE LANTERN WITH TEXT */  
function createLantern(text){  
  let lantern=document.createElement("div");  
  lantern.className="lantern";  
  lantern.style.left=Math.random()*window.innerWidth+"px";  
  lantern.style.animationDuration=(6+Math.random()*6)+"s";  
  
  let txt=document.createElement("div");  
  txt.className="lantern-text";  
  txt.textContent=text;  
  
  let body=document.createElement("div");  
  body.className="lantern-body";  
  
  lantern.appendChild(txt);  
  lantern.appendChild(body);  
  document.body.appendChild(lantern);  
  
  setTimeout(()=>lantern.remove(),12000);  
}  
  
/* SEND WISH */  
function sendWish(){  
  let input=document.getElementById("wishInput");  
  let val=input.value.trim();  
  if(val!==""){  
    wishes.push(val);  
    save();  
    createLantern(val);  
    input.value="";  
    document.getElementById("wishBox").classList.add("pulse");  
    setTimeout(()=>document.getElementById("wishBox").classList.remove("pulse"),800);  
  }  
}  
  
document.getElementById("wishInput")  
.addEventListener("keypress",e=>{if(e.key==="Enter")sendWish();});  
  
/* AUTO LANTERN */  
setInterval(()=>createLantern("✨"),3000);  
  
</script>  
</body>  
</html>  
