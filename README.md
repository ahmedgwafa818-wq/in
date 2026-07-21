<!DOCTYPE html>
<html lang="ar" dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>For Sandy ❤️</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial}
body{overflow:hidden;background:linear-gradient(135deg,#ff8fb1,#ffd1dc)}
.page{display:none;position:absolute;inset:0;justify-content:center;align-items:center;flex-direction:column;text-align:center}
.active{display:flex}
#hearts{position:fixed;inset:0;overflow:hidden;z-index:-1}
.heart{position:absolute;animation:float linear infinite}
@keyframes float{from{transform:translateY(110vh)}to{transform:translateY(-20vh)}}
h1,h2,.txt,#loveValue{color:#000}
.gift{font-size:110px;cursor:pointer}
button{padding:12px 28px;border-radius:30px;border:none;cursor:pointer}
input{width:320px}
</style></head><body>
<div id="hearts"></div>
<div class="page active" id="p1">
<div class="gift" onclick="openGift()">🎁</div><h2>اضغط للفتح</h2>
<div id="msg" style="display:none"><h1>I LOVE YOU SANDY ❤️</h1><button onclick="go(2)">التالي</button></div>
</div>
<div class="page" id="p2">
<h1>بتحبيني قد إيه؟ ❤️</h1>
<input type="range" min="0" max="100" value="50" oninput="loveValue.innerText=this.value+'%'">
<div id="loveValue">50%</div><br><button onclick="go(3)">التالي</button>
</div>
<div class="page" id="p3">
<h1>❤️ I LOVE YOU SANDY ❤️</h1>
<div class="txt">Forever & Always 💖</div>
</div>
<script>
function go(n){document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));document.getElementById('p'+n).classList.add('active')}
function openGift(){document.querySelector('.gift').style.display='none';document.querySelector('h2').style.display='none';msg.style.display='block'}
for(let i=0;i<120;i++){let h=document.createElement('div');h.className='heart';h.innerHTML=['❤️','💕','💖','😍','🥰'][Math.floor(Math.random()*5)];h.style.left=Math.random()*100+'%';h.style.fontSize=(20+Math.random()*25)+'px';h.style.animationDuration=(4+Math.random()*6)+'s';h.style.animationDelay=(Math.random()*5)+'s';hearts.appendChild(h);}
</script></body></html>
