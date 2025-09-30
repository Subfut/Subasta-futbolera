# Subasta-futbolera
Disfruta pa
<!DOCTYPE html><html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Subasta Futbolera</title>
<style>
body { margin:0; font-family:Arial,sans-serif; background-color:#f2f2f2; }
header { background-color:#28a745; color:white; padding:20px; text-align:center; }
main { padding:20px; display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:15px; }
.item { background:white; padding:10px; border-radius:10px; text-align:center; box-shadow:0 2px 5px rgba(0,0,0,0.1); }
.item img { width:100%; border-radius:5px; }
button { background:#28a745; color:white; border:none; padding:5px 10px; border-radius:5px; cursor:pointer; margin-top:5px; }
.cronometro { background:#e0e0e0; padding:3px 5px; border-radius:5px; display:inline-block; margin-top:5px; font-size:0.9em; }
</style>
</head>
<body><header>
<h1>Subasta Futbolera</h1>
<p>Ejemplo con jugadores y streamers argentinos</p>
</header><main>
<div class="item">
  <img src="https://via.placeholder.com/200x200.png?text=Messi" alt="Lionel Messi">
  <h3>Lionel Messi</h3>
  <p>Valor: $<span id="valor1">500</span></p>
  <div class="cronometro" id="timer1">00:30</div><br>
  <button onclick="pujar(1)">Pujar</button>
</div><div class="item">
  <img src="https://via.placeholder.com/200x200.png?text=AgusRapi" alt="AgusRapi">
  <h3>AgusRapi (Streamer)</h3>
  <p>Valor: $<span id="valor2">300</span></p>
  <div class="cronometro" id="timer2">00:30</div><br>
  <button onclick="pujar(2)">Pujar</button>
</div><div class="item">
  <img src="https://via.placeholder.com/200x200.png?text=Martinez" alt="Emiliano Martínez">
  <h3>Emiliano Martínez</h3>
  <p>Valor: $<span id="valor3">400</span></p>
  <div class="cronometro" id="timer3">00:30</div><br>
  <button onclick="pujar(3)">Pujar</button>
</div>
</main><script>
function pujar(i){
  let valor=document.getElementById('valor'+i);
  let current=parseInt(valor.textContent);
  valor.textContent=current+50;
  alert('¡Has pujado! Nuevo valor: $'+(current+50));
}

function startTimer(id,duration){
  let timer=duration, display=document.getElementById(id);
  const interval=setInterval(()=>{
    let minutes=Math.floor(timer/60);
    let seconds=timer%60;
    display.textContent=(minutes<10?'0':'')+minutes+':'+(seconds<10?'0':'')+seconds;
    if(--timer<0){clearInterval(interval); display.textContent='¡Subasta cerrada!';}
  },1000);
}

startTimer('timer1',30);
startTimer('timer2',30);
startTimer('timer3',30
