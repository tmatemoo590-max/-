<!DOCTYPE html><html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>لعبة تلبيس</title>
<style>
body{margin:0;font-family:sans-serif;background:#222;color:#fff;text-align:center}
.topbar{display:flex;justify-content:space-around;padding:10px;background:#333}
.game{position:relative;width:300px;height:500px;margin:20px auto;background:#111;border-radius:20px;overflow:hidden}
.layer{position:absolute;width:100%;height:100%;background-size:contain;background-repeat:no-repeat;background-position:center}
.controls button{margin:5px;padding:10px 15px;border:none;border-radius:10px;cursor:pointer}
#msg{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#000;padding:10px 20px;border-radius:10px;opacity:0;transition:0.3s}
</style>
</head>
<body><div class="topbar">
 <span>💰 <span id="coins"></span></span>
 <span>⭐ <span id="level"></span></span>
 <span id="energy"></span>
</div><div class="game" id="game">
 <div id="bg" class="layer"></div>
 <div id="body" class="layer"></div>
 <div id="hair" class="layer"></div>
 <div id="dress" class="layer"></div>
 <div id="shoes" class="layer"></div>
</div><div class="controls">
 <button onclick="changeItem('hair')">تغيير الشعر</button>
 <button onclick="changeItem('dress')">تغيير اللبس</button>
 <button onclick="changeItem('shoes')">تغيير الحذاء</button>
 <button onclick="randomAll()">عشوائي</button>
 <button onclick="buy()">شراء عنصر</button>
 <button onclick="saveOutfit()">حفظ</button>
 <button onclick="loadOutfit()">تحميل</button>
</div><div id="msg"></div>
<audio id="click" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio><script>
let save = JSON.parse(localStorage.getItem("game")) || {};
let coins = save.coins || 100;
let level = save.level || 1;
let unlocked = save.unlocked || 3;
let energy = save.energy ?? 10;
let lastEnergy = save.lastEnergy || Date.now();
let missions = save.missions || { change: 0 };
let index = {hair:1,dress:1,shoes:1,bg:1};

const coinsEl = document.getElementById("coins");
const levelEl = document.getElementById("level");
const energyEl = document.getElementById("energy");

const bodyEl = document.getElementById("body");
const hair = document.getElementById("hair");
const dress = document.getElementById("dress");
const shoes = document.getElementById("shoes");
const bg = document.getElementById("bg");

function img(folder,n){return `url('assets/${folder}/${n}.png')`;}

function regenEnergy(){
 let now = Date.now();
 let diff = Math.floor((now - lastEnergy)/10000);
 if(diff>0){
  energy = Math.min(10, energy + diff);
  lastEnergy += diff*10000;
 }
}

function update(){
 regenEnergy();
 bodyEl.style.backgroundImage = "url('https://i.imgur.com/8QfZ5.png')";
 hair.style.backgroundImage = img("hair",index.hair);
 dress.style.backgroundImage = img("dress",index.dress);
 shoes.style.backgroundImage = img("shoes",index.shoes);
 bg.style.backgroundImage = `url('https://picsum.photos/300/500?random='+${index.bg})`;

 coinsEl.innerText = coins;
 levelEl.innerText = level;
 energyEl.innerText = energy + "❤️";

 localStorage.setItem("game", JSON.stringify({coins,level,unlocked,energy,lastEnergy,missions}));
}

function showMsg(t){let m=document.getElementById("msg");m.innerText=t;m.style.opacity=1;setTimeout(()=>m.style.opacity=0,1500)}
function sound(){let s=document.getElementById("click");if(s){s.currentTime=0;s.play();}}
function rand(){return Math.ceil(Math.random()*unlocked)}

function useEnergy(){if(energy<=0){showMsg("💔 الطاقة خلصت");return false;}energy--;return true}

function changeItem(type){
 if(!useEnergy())return;
 index[type]=rand();
 coins+=5;
 missions.change++;
 if(missions.change>=5){coins+=30;missions.change=0;showMsg("🎯 +30");}
 sound();levelUpCheck();update();
}

function randomAll(){
 if(!useEnergy())return;
 index.hair=rand();index.dress=rand();index.shoes=rand();index.bg=rand();
 coins+=10;
 sound();levelUpCheck();update();
}

function buy(){
 if(coins<50){showMsg("❌ فلوس قليلة");return;}
 coins-=50;unlocked++;showMsg("🛍️ عنصر جديد");update();
}

function levelUpCheck(){
 while(coins>=level*100){level++;unlocked++;showMsg("🔥 Level Up");}
}

function saveOutfit(){localStorage.setItem("outfit",JSON.stringify(index));showMsg("💾 تم الحفظ")}
function loadOutfit(){let d=JSON.parse(localStorage.getItem("outfit"));if(d){index=d;update();showMsg("📂 تم التحميل")}}

setInterval(update,1000);
update();
</script></body>
</html>
