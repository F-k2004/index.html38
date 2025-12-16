<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<title>📡 Ion Engine HUD</title>
<style>
  html,body{
    margin:0;
    overflow:hidden;
    background:#00060f;
    font-family:system-ui,sans-serif;
  }
  canvas{display:block}

  .hud{
    position:absolute;
    right:16px;
    top:16px;
    width:220px;
    padding:14px;
    border-radius:14px;
    background:rgba(255,255,255,0.06);
    backdrop-filter: blur(10px);
    color:#d9f3ff;
    box-shadow:0 0 30px rgba(120,200,255,0.2);
  }
  .hud h3{
    margin:0 0 10px;
    font-size:15px;
    color:#9fdcff;
    letter-spacing:1px;
  }
  .row{
    display:flex;
    justify-content:space-between;
    margin:6px 0;
    font-size:13px;
  }
  .bar{
    height:6px;
    border-radius:4px;
    background:rgba(255,255,255,0.1);
    overflow:hidden;
    margin-top:4px;
  }
  .fill{
    height:100%;
    width:0%;
    background:linear-gradient(90deg,#7fdcff,#ffffff);
  }
  .status{
    margin-top:10px;
    text-align:center;
    font-weight:600;
    color:#7fdcff;
  }
</style>
</head>
<body>

<canvas id="c"></canvas>

<div class="hud">
  <h3>📡 ION ENGINE HUD</h3>

  <div class="row"><span>Voltage</span><span id="voltage">0 kV</span></div>
  <div class="bar"><div class="fill" id="vBar"></div></div>

  <div class="row"><span>Thrust</span><span id="thrust">0 mN</span></div>
  <div class="bar"><div class="fill" id="tBar"></div></div>

  <div class="row"><span>Power</span><span id="power">0 kW</span></div>
  <div class="bar"><div class="fill" id="pBar"></div></div>

  <div class="status" id="status">ENGINE OFF</div>
</div>

<script>
const canvas = document.getElementById("c");
const ctx = canvas.getContext("2d");
let w,h;
function resize(){
  w = canvas.width = innerWidth;
  h = canvas.height = innerHeight;
}
resize();
addEventListener("resize", resize);

// HUD elements
const voltageEl = document.getElementById("voltage");
const thrustEl = document.getElementById("thrust");
const powerEl = document.getElementById("power");
const statusEl = document.getElementById("status");
const vBar = document.getElementById("vBar");
const tBar = document.getElementById("tBar");
const pBar = document.getElementById("pBar");

let ions = [];
let active = false;
let mouse = {x:w/2,y:h/2};

addEventListener("mousemove", e=>{
  mouse.x = e.clientX;
  mouse.y = e.clientY;
});
addEventListener("mousedown", ()=> active = true);
addEventListener("mouseup", ()=> active = false);

function emit(){
  if(!active) return;
  for(let i=0;i<6;i++){
    ions.push({
      x:mouse.x,
      y:mouse.y,
      vx:-2.5-Math.random(),
      vy:(Math.random()-0.5)*0.5,
      life:180,
      size:Math.random()*1.5+0.8
    });
  }
}

function draw(){
  ctx.fillStyle="rgba(0,6,15,0.3)";
  ctx.fillRect(0,0,w,h);

  emit();

  ions.forEach(p=>{
    p.x+=p.vx;
    p.y+=p.vy;
    p.life--;
    p.vx*=1.01;

    ctx.shadowBlur=30;
    ctx.shadowColor="rgba(150,220,255,0.9)";
    ctx.fillStyle=`rgba(190,235,255,${p.life/180})`;

    ctx.beginPath();
    ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
    ctx.fill();
  });

  ions=ions.filter(p=>p.life>0);

  updateHUD();
  requestAnimationFrame(draw);
}

function updateHUD(){
  let power = active ? Math.min(120, ions.length*0.6) : 0;
  let voltage = active ? Math.min(35, power*0.3) : 0;
  let thrust = active ? Math.min(90, power*0.75) : 0;

  voltageEl.textContent = voltage.toFixed(1)+" kV";
  thrustEl.textContent = thrust.toFixed(1)+" mN";
  powerEl.textContent = power.toFixed(1)+" kW";

  vBar.style.width = (voltage/35*100)+"%";
  tBar.style.width = (thrust/90*100)+"%";
  pBar.style.width = (power/120*100)+"%";

  statusEl.textContent = active ? "ENGINE ONLINE" : "ENGINE OFF";
  statusEl.style.color = active ? "#9ff0ff" : "#6a8fa3";
}

draw();
</script>
</body>
</html>
