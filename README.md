# Gym-timer-
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>GYM TIMER — DOMINANCE PROTOCOL</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,700;1,300&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #080808;
    --surface: #111;
    --card: #161616;
    --border: #222;
    --red: #e63946;
    --red-dim: rgba(230,57,70,0.15);
    --green: #2ecc71;
    --green-dim: rgba(46,204,113,0.15);
    --white: #f0f0f0;
    --dim: #666;
    --muted: #333;
  }
  * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  html, body { height:100%; }
  body {
    background: var(--bg);
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
  }
  .nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 20px;
    border-bottom: 1px solid var(--border);
    position: sticky; top:0; z-index:100;
    background: rgba(8,8,8,0.95);
    backdrop-filter: blur(10px);
  }
  .nav-logo { font-family: 'Bebas Neue', sans-serif; font-size: 20px; letter-spacing: 3px; }
  .nav-logo span { color: var(--red); }
  .day-selector { display: flex; gap: 6px; }
  .day-btn {
    font-family: 'DM Mono', monospace; font-size: 11px; padding: 6px 10px;
    background: none; border: 1px solid var(--border); color: var(--dim);
    cursor: pointer; letter-spacing: 1px; transition: all 0.15s;
  }
  .day-btn:hover { border-color: var(--red); color: var(--white); }
  .day-btn.active { background: var(--red); border-color: var(--red); color: var(--white); }
  .layout { display: grid; grid-template-columns: 340px 1fr; height: calc(100vh - 57px); }
  .exercise-list { border-right: 1px solid var(--border); overflow-y: auto; scrollbar-width: thin; scrollbar-color: var(--muted) transparent; }
  .exercise-list::-webkit-scrollbar { width: 4px; }
  .exercise-list::-webkit-scrollbar-thumb { background: var(--muted); }
  .list-header { padding: 16px 20px; border-bottom: 1px solid var(--border); display: flex; align-items: baseline; justify-content: space-between; }
  .list-header h2 { font-family: 'Bebas Neue', sans-serif; font-size: 20px; letter-spacing: 2px; }
  .list-header span { font-family: 'DM Mono', monospace; font-size: 10px; color: var(--dim); letter-spacing: 1px; }
  .ex-item { padding: 14px 20px; border-bottom: 1px solid var(--border); cursor: pointer; transition: background 0.15s; position: relative; }
  .ex-item:hover { background: rgba(255,255,255,0.02); }
  .ex-item.active { background: var(--red-dim); border-left: 3px solid var(--red); }
  .ex-item.done { opacity: 0.4; }
  .ex-item.done::after { content: '✓'; position: absolute; right: 16px; top: 50%; transform: translateY(-50%); color: var(--green); font-family: 'DM Mono', monospace; font-size: 14px; }
  .ex-num { font-family: 'DM Mono', monospace; font-size: 10px; color: var(--dim); margin-bottom: 4px; letter-spacing: 1px; }
  .ex-name-list { font-size: 13px; font-weight: 700; margin-bottom: 4px; line-height: 1.3; }
  .ex-meta-list { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--red); letter-spacing: 1px; }
  .timer-panel { display: flex; flex-direction: column; padding: 32px 40px; overflow-y: auto; }
  .current-ex { margin-bottom: 32px; }
  .current-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 3px; color: var(--dim); text-transform: uppercase; margin-bottom: 8px; }
  .current-name { font-family: 'Bebas Neue', sans-serif; font-size: clamp(32px, 4vw, 52px); letter-spacing: 2px; line-height: 1; margin-bottom: 8px; }
  .current-note { font-size: 13px; color: var(--dim); font-style: italic; margin-bottom: 16px; }
  .current-specs { display: flex; gap: 24px; flex-wrap: wrap; }
  .spec { background: var(--card); border: 1px solid var(--border); padding: 10px 16px; text-align: center; }
  .spec-label { font-family: 'DM Mono', monospace; font-size: 9px; letter-spacing: 2px; color: var(--dim); text-transform: uppercase; margin-bottom: 4px; }
  .spec-val { font-family: 'Bebas Neue', sans-serif; font-size: 22px; color: var(--red); letter-spacing: 1px; }
  .series-section { margin-bottom: 28px; }
  .series-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 2px; color: var(--dim); text-transform: uppercase; margin-bottom: 12px; }
  .series-dots { display: flex; gap: 10px; flex-wrap: wrap; }
  .serie-dot { width: 44px; height: 44px; border: 2px solid var(--border); border-radius: 0; display: flex; align-items: center; justify-content: center; font-family: 'Bebas Neue', sans-serif; font-size: 18px; color: var(--dim); cursor: pointer; transition: all 0.15s; }
  .serie-dot:hover { border-color: var(--red); color: var(--white); }
  .serie-dot.current { border-color: var(--red); color: var(--red); }
  .serie-dot.done { background: var(--green); border-color: var(--green); color: var(--bg); }
  .timer-section { display: flex; flex-direction: column; align-items: center; margin-bottom: 28px; }
  .timer-ring-wrap { position: relative; width: 200px; height: 200px; margin-bottom: 20px; }
  .timer-svg { width: 200px; height: 200px; transform: rotate(-90deg); }
  .ring-bg { fill: none; stroke: var(--muted); stroke-width: 6; }
  .ring-progress { fill: none; stroke: var(--red); stroke-width: 6; stroke-linecap: butt; transition: stroke-dashoffset 1s linear, stroke 0.3s; }
  .timer-center { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; }
  .timer-display { font-family: 'Bebas Neue', sans-serif; font-size: 56px; line-height: 1; letter-spacing: 2px; }
  .timer-sublabel { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 3px; color: var(--dim); text-transform: uppercase; margin-top: 4px; }
  .timer-state-label { font-family: 'DM Mono', monospace; font-size: 12px; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 8px; }
  .timer-state-label.rest { color: var(--green); }
  .timer-state-label.work { color: var(--red); }
  .timer-state-label.idle { color: var(--dim); }
  .controls { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 24px; }
  .btn { font-family: 'Bebas Neue', sans-serif; font-size: 16px; letter-spacing: 2px; padding: 14px 28px; border: none; cursor: pointer; transition: all 0.15s; flex: 1; min-width: 120px; }
  .btn-primary { background: var(--red); color: var(--white); }
  .btn-primary:hover { background: #ff3a4a; }
  .btn-primary:active { transform: scale(0.97); }
  .btn-secondary { background: none; border: 1px solid var(--border); color: var(--dim); }
  .btn-secondary:hover { border-color: var(--white); color: var(--white); }
  .btn-green { background: var(--green); color: var(--bg); }
  .btn-green:hover { background: #27ae60; }
  .rest-adjust { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; padding: 14px 16px; background: var(--card); border: 1px solid var(--border); }
  .rest-adjust span { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--dim); letter-spacing: 1px; flex: 1; }
  .rest-val { font-family: 'Bebas Neue', sans-serif; font-size: 22px; color: var(--white); min-width: 60px; text-align: center; }
  .adj-btn { width: 32px; height: 32px; background: none; border: 1px solid var(--border); color: var(--white); font-size: 18px; cursor: pointer; display: flex; align-items: center; justify-content: center; font-family: 'DM Mono', monospace; transition: all 0.1s; }
  .adj-btn:hover { border-color: var(--red); color: var(--red); }
  .technique-box { background: var(--card); border: 1px solid var(--border); border-left: 3px solid var(--red); padding: 16px; margin-bottom: 20px; }
  .technique-label { font-family: 'DM Mono', monospace; font-size: 9px; letter-spacing: 3px; color: var(--red); text-transform: uppercase; margin-bottom: 6px; }
  .technique-text { font-size: 13px; color: var(--dim); line-height: 1.6; }
  .empty-state { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100%; text-align: center; color: var(--dim); }
  .empty-state h3 { font-family: 'Bebas Neue', sans-serif; font-size: 28px; letter-spacing: 3px; margin-bottom: 8px; }
  .empty-state p { font-size: 13px; max-width: 280px; line-height: 1.6; }
  .flash { position: fixed; inset: 0; pointer-events: none; z-index: 999; opacity: 0; transition: opacity 0.1s; }
  .flash.green { background: rgba(46,204,113,0.2); }
  .flash.red-f { background: rgba(230,57,70,0.2); }
  .flash.show { opacity: 1; }
  @media (max-width: 700px) {
    .layout { grid-template-columns: 1fr; grid-template-rows: auto 1fr; height: auto; }
    .exercise-list { max-height: 280px; border-right: none; border-bottom: 1px solid var(--border); }
    .timer-panel { padding: 20px; }
    .day-selector { flex-wrap: wrap; }
    .nav { flex-wrap: wrap; gap: 10px; }
  }
</style>
</head>
<body>
<div class="flash" id="flash"></div>
<nav class="nav">
  <div class="nav-logo">DOMINANCE <span>TIMER</span></div>
  <div class="day-selector" id="daySelector"></div>
</nav>
<div class="layout">
  <div class="exercise-list">
    <div class="list-header">
      <h2 id="dayTitle">SELECCIONA UN DÍA</h2>
      <span id="daySubtitle">—</span>
    </div>
    <div id="exList"></div>
  </div>
  <div class="timer-panel" id="timerPanel">
    <div class="empty-state">
      <h3>ELIGE UN DÍA</h3>
      <p>Selecciona el día de entrenamiento arriba, luego toca cualquier ejercicio para comenzar.</p>
    </div>
  </div>
</div>
<script>
const DAYS = [
  { id:'lun', label:'LUN', title:'PECHO + TRÍCEPS', subtitle:'PUSH DAY · 60–70 MIN', exercises:[
    { name:'Press de banca plano (barra)', note:'Ejercicio principal de fuerza', sets:4, reps:'5–6', rest:180, technique:'Baja controlado 2 seg, explota arriba. Retracción escapular completa. Pies firmes en el suelo.' },
    { name:'Press inclinado mancuernas 30°', note:'Pecho superior = anchura visual', sets:4, reps:'8–10', rest:120, technique:'Codos a 45° del cuerpo. Baja hasta estiramiento real en el pecho. No rebotar abajo.' },
    { name:'Aperturas en polea alta', note:'Congestión + definición pecho', sets:3, reps:'12–15', rest:90, technique:'Movimiento de arco. Siente el estiramiento en la parte baja del pecho. Peso ligero.' },
    { name:'Fondos en paralelas', note:'Fuerza funcional + tríceps', sets:3, reps:'8–10', rest:120, technique:'Torso vertical = más tríceps. Inclinado = pecho. Baja controlado, explota arriba.' },
    { name:'Extensión tríceps polea alta', note:'Aislamiento y definición del tríceps', sets:3, reps:'12–15', rest:60, technique:'Codos pegados al cuerpo. Extensión completa. Squeeze abajo. Sin balanceo.' },
    { name:'Patada de tríceps con mancuerna', note:'Definición del tríceps largo', sets:3, reps:'15', rest:60, technique:'Codo fijo. Extiende completamente. Peso ligero — la técnica importa más que la carga.' },
  ]},
  { id:'mar', label:'MAR', title:'ESPALDA + BÍCEPS', subtitle:'PULL DAY · 60–70 MIN', exercises:[
    { name:'Peso muerto convencional', note:'Rey de fuerza y masa total', sets:4, reps:'4–5', rest:240, technique:'Barra sobre mediopié. Espalda neutra. Empuja el suelo, no jales la barra. Baja controlado.' },
    { name:'Dominadas agarre prono', note:'Anchura dorsal + fuerza real', sets:4, reps:'6–8', rest:180, technique:'Si no llegas a 6, usa asistencia. Baja controlado 2 seg. Pecho hacia la barra, no la barbilla.' },
    { name:'Remo con barra (Barbell Row)', note:'Grosor dorsal medio y bajo', sets:4, reps:'8', rest:120, technique:'Torso a 45°. Codos hacia atrás, no a los lados. Aprieta la espalda al final del movimiento.' },
    { name:'Jalón polea agarre neutro', note:'Activación completa del dorsal', sets:3, reps:'10–12', rest:90, technique:'Baja hasta el pecho. Sin inercia. Piensa en llevar los codos al suelo. Espalda erguida.' },
    { name:'Curl barra recta (bíceps)', note:'Masa del pico del bíceps', sets:3, reps:'8–10', rest:90, technique:'Sin balanceo del torso. Rango completo. Aprieta en la parte alta. Baja en 3 seg.' },
    { name:'Curl martillo alternado', note:'Braquial + braquiorradial = grosor', sets:3, reps:'12', rest:60, technique:'Pulgar arriba. Movimiento lento y controlado. Da grosor al brazo en visión lateral.' },
  ]},
  { id:'mie', label:'MIÉ', title:'PIERNAS', subtitle:'LEG POWER · 70 MIN', exercises:[
    { name:'Sentadilla con barra (back squat)', note:'Base de fuerza y masa total', sets:4, reps:'5–6', rest:180, technique:'Profundidad mínima paralela. Rodillas siguen la dirección de los pies. Core activado todo el tiempo.' },
    { name:'Prensa de piernas 45°', note:'Volumen sin carga espinal', sets:4, reps:'10–12', rest:120, technique:'Pies altos = más glúteo. Pies bajos = más cuádriceps. No bloquees las rodillas arriba.' },
    { name:'Peso muerto rumano (RDL)', note:'Isquiotibiales + glúteos profundos', sets:4, reps:'8–10', rest:120, technique:'Caderas hacia atrás. Baja la barra pegada a las piernas. Estiramiento máximo en isquiotibiales.' },
    { name:'Extensión de cuádriceps', note:'Aislamiento y definición', sets:3, reps:'12–15', rest:90, technique:'Extensión completa. Sostén 1 seg arriba. Baja lento en 3 seg. No uses impulso.' },
    { name:'Curl femoral acostado', note:'Isquiotibiales completos', sets:3, reps:'12', rest:90, technique:'Rango completo. No dejes que las caderas suban del pad. Contracción fuerte en la cima.' },
    { name:'Gemelos de pie (máquina o barra)', note:'Pantorrillas densas y definidas', sets:4, reps:'15–20', rest:60, technique:'Rango completo: talón abajo → punta arriba. Sin rebote. 2 seg arriba, 2 seg abajo.' },
  ]},
  { id:'jue', label:'JUE', title:'HOMBROS + TRAPECIOS', subtitle:'SHOULDER DAY · 60 MIN', exercises:[
    { name:'Press militar con barra (OHP)', note:'Fuerza hombro completo', sets:4, reps:'5–6', rest:180, technique:'Barra al frente del cuello. Core apretado. Empuja recto, no en arco. Codos ligeramente adelante.' },
    { name:'Press Arnold con mancuernas', note:'Deltoides anterior + medial completo', sets:3, reps:'10', rest:120, technique:'Rota las manos durante el movimiento (hacia adentro al bajar). Rango completo de rotación.' },
    { name:'Elevaciones laterales (mancuernas)', note:'El ejercicio que da anchura real', sets:4, reps:'15–20', rest:90, technique:'Codo ligeramente doblado. Pulgares levemente abajo. Sin trampa de hombro. Sin balanceo.' },
    { name:'Elevaciones laterales polea baja', note:'Tensión constante en deltoides medial', sets:3, reps:'15', rest:60, technique:'Mejor tensión que mancuerna al inicio del rango. Alterna brazo. Movimiento limpio.' },
    { name:'Face pull en polea', note:'Deltoides posterior + salud del hombro', sets:3, reps:'15', rest:90, technique:'Jala hacia la cara. Codos altos. Esencial para salud del manguito rotador. No negocies esto.' },
    { name:'Encogimientos con barra', note:'Trapecios superiores dominantes', sets:4, reps:'12', rest:90, technique:'Sube directo, sin rotar. Aguanta 1 seg arriba. Baja controlado. No gires los hombros.' },
  ]},
  { id:'vie', label:'VIE', title:'FULL BODY + CORE', subtitle:'COMPOUND DAY · 70 MIN', exercises:[
    { name:'Trap bar deadlift / Power clean', note:'Potencia explosiva total', sets:4, reps:'4', rest:180, technique:'Movimiento explosivo. Recluta todo el cuerpo. Si no tienes coach para power clean, usa trap bar.' },
    { name:'Sentadilla frontal o goblet squat', note:'Cuádriceps + core integrado', sets:3, reps:'8', rest:120, technique:'Torso vertical. Más exigente al core que back squat. Elbows altos en frontal. Profundidad máxima.' },
    { name:'Remo mancuerna unilateral', note:'Espalda + estabilidad lumbar', sets:3, reps:'10 c/lado', rest:90, technique:'Codo hacia el techo. Rango completo. No rotes el torso. Pausa en la cima del movimiento.' },
    { name:'Plancha con variaciones', note:'Core antirrotación y estabilidad', sets:3, reps:'45–60 seg', rest:60, technique:'Cadera neutral. No dejes caer la pelvis ni subirla. Respira. Alterna con plancha lateral.' },
    { name:'Ab wheel (rueda abdominal)', note:'Core profundo y fuerza funcional', sets:3, reps:'8–12', rest:90, technique:'Extiende lento, regresa controlado. No arquees la espalda. Empieza desde rodillas si es nuevo.' },
    { name:'Elevación de piernas colgado', note:'Abdominal bajo + flexores de cadera', sets:3, reps:'12–15', rest:60, technique:'Pelvis en retroversión (curva la espalda baja hacia atrás). Sube controlado, baja lento.' },
  ]},
];
let currentDay=null,currentExIdx=null,currentSet=0,doneSets=[],timerInterval=null,timerSeconds=0,timerMax=0,timerMode='idle',customRest=null;
const AudioCtx=window.AudioContext||window.webkitAudioContext;let audioCtx=null;
function ensureAudio(){if(!audioCtx)audioCtx=new AudioCtx();}
function beep(freq,dur,type='square',vol=0.3){ensureAudio();const o=audioCtx.createOscillator(),g=audioCtx.createGain();o.connect(g);g.connect(audioCtx.destination);o.frequency.value=freq;o.type=type;g.gain.setValueAtTime(vol,audioCtx.currentTime);g.gain.exponentialRampToValueAtTime(0.001,audioCtx.currentTime+dur);o.start();o.stop(audioCtx.currentTime+dur);}
function beepTickDown(){beep(440,0.12,'square',0.2);}
function beepRestDone(){beep(880,0.12,'sine',0.4);setTimeout(()=>beep(1100,0.2,'sine',0.5),140);setTimeout(()=>beep(1320,0.35,'sine',0.6),290);}
function renderNav(){const sel=document.getElementById('daySelector');sel.innerHTML=DAYS.map(d=>`<button class="day-btn ${currentDay?.id===d.id?'active':''}" onclick="selectDay('${d.id}')">${d.label}</button>`).join('');}
function selectDay(id){ensureAudio();stopTimer();currentDay=DAYS.find(d=>d.id===id);currentExIdx=null;currentSet=0;doneSets=currentDay.exercises.map(()=>0);customRest=null;renderNav();renderList();renderEmptyTimer();}
function renderList(){if(!currentDay)return;document.getElementById('dayTitle').textContent=currentDay.title;document.getElementById('daySubtitle').textContent=currentDay.subtitle;const list=document.getElementById('exList');list.innerHTML=currentDay.exercises.map((ex,i)=>{const done=doneSets[i]>=ex.sets,active=currentExIdx===i;return`<div class="ex-item ${active?'active':''} ${done?'done':''}" onclick="selectExercise(${i})"><div class="ex-num">EJ ${String(i+1).padStart(2,'0')} · ${ex.sets} SERIES</div><div class="ex-name-list">${ex.name}</div><div class="ex-meta-list">${ex.sets}×${ex.reps} · DESC ${formatTime(ex.rest)}</div></div>`;}).join('');}
function selectExercise(idx){stopTimer();currentExIdx=idx;currentSet=doneSets[idx];customRest=null;renderList();renderTimer();}
function renderEmptyTimer(){document.getElementById('timerPanel').innerHTML=`<div class="empty-state"><h3>SELECCIONA UN EJERCICIO</h3><p>Toca cualquier ejercicio de la lista para ver los detalles y comenzar el cronómetro de descanso.</p></div>`;}
function renderTimer(){if(currentExIdx===null||!currentDay)return;const ex=currentDay.exercises[currentExIdx],restSecs=customRest!==null?customRest:ex.rest,setsCompleted=doneSets[currentExIdx],totalSets=ex.sets;let dotsHTML='';for(let i=0;i<totalSets;i++){let cls='';if(i<setsCompleted)cls='done';else if(i===setsCompleted)cls='current';dotsHTML+=`<div class="serie-dot ${cls}" onclick="markSet(${i})">${i+1}</div>`;}const circumference=2*Math.PI*88,progress=timerMode==='rest'?(timerSeconds/timerMax):1,offset=circumference*(1-progress),displayTime=timerMode==='rest'?timerSeconds:restSecs,stateLabel=timerMode==='rest'?`<span class="timer-state-label rest">DESCANSANDO</span>`:`<span class="timer-state-label idle">LISTO PARA DESCANSAR</span>`,allDone=setsCompleted>=totalSets;document.getElementById('timerPanel').innerHTML=`<div class="current-ex"><div class="current-label">EJERCICIO ${currentExIdx+1} / ${currentDay.exercises.length}</div><div class="current-name">${ex.name}</div><div class="current-note">${ex.note}</div><div class="current-specs"><div class="spec"><div class="spec-label">Series</div><div class="spec-val">${ex.sets}</div></div><div class="spec"><div class="spec-label">Reps</div><div class="spec-val">${ex.reps}</div></div><div class="spec"><div class="spec-label">Descanso</div><div class="spec-val">${formatTime(restSecs)}</div></div><div class="spec"><div class="spec-label">Completadas</div><div class="spec-val" style="color:var(--green)">${setsCompleted}/${totalSets}</div></div></div></div><div class="series-section"><div class="series-label">SERIES — toca para marcar completada</div><div class="series-dots">${dotsHTML}</div></div><div class="timer-section">${stateLabel}<div class="timer-ring-wrap"><svg class="timer-svg" viewBox="0 0 200 200"><circle class="ring-bg" cx="100" cy="100" r="88"/><circle class="ring-progress" cx="100" cy="100" r="88" stroke-dasharray="${circumference}" stroke-dashoffset="${offset}" style="stroke:${timerMode==='rest'?(timerSeconds<=5?'var(--red)':'var(--green)'):'var(--muted)'}"/></svg><div class="timer-center"><div class="timer-display" style="color:${timerMode==='rest'?(timerSeconds<=5?'var(--red)':'var(--green)'):'var(--dim)'}">${formatTime(displayTime)}</div><div class="timer-sublabel">${timerMode==='rest'?'segundos':'descanso'}</div></div></div><div class="controls">${timerMode==='rest'?`<button class="btn btn-secondary" onclick="stopTimer()">CANCELAR</button><button class="btn btn-primary" onclick="skipRest()">SALTAR</button>`:allDone?`<button class="btn btn-green" onclick="nextExercise()">SIGUIENTE EJERCICIO →</button>`:`<button class="btn btn-primary" onclick="startRest()">▶ INICIAR DESCANSO</button>`}</div></div><div class="rest-adjust"><span>AJUSTAR DESCANSO</span><button class="adj-btn" onclick="adjustRest(-15)">−</button><div class="rest-val">${formatTime(restSecs)}</div><button class="adj-btn" onclick="adjustRest(15)">+</button></div><div class="technique-box"><div class="technique-label">⚡ TÉCNICA CLAVE</div><div class="technique-text">${ex.technique}</div></div>`;}
function markSet(idx){if(!currentDay||currentExIdx===null)return;const ex=currentDay.exercises[currentExIdx];if(idx===doneSets[currentExIdx]){doneSets[currentExIdx]++;flash('green');if(doneSets[currentExIdx]<ex.sets){startRest();}else{stopTimer();renderList();renderTimer();}}}
function startRest(){if(!currentDay||currentExIdx===null)return;ensureAudio();const ex=currentDay.exercises[currentExIdx],restSecs=customRest!==null?customRest:ex.rest;stopTimer();timerSeconds=restSecs;timerMax=restSecs;timerMode='rest';renderTimer();timerInterval=setInterval(()=>{timerSeconds--;if(timerSeconds<=3&&timerSeconds>0)beepTickDown();if(timerSeconds<=0){timerSeconds=0;clearInterval(timerInterval);timerMode='idle';beepRestDone();flash('red-f');renderTimer();renderList();}else{updateRingOnly();}},1000);}
function updateRingOnly(){const circumference=2*Math.PI*88,progress=timerSeconds/timerMax,offset=circumference*(1-progress),ringEl=document.querySelector('.ring-progress'),displayEl=document.querySelector('.timer-display'),stateEl=document.querySelector('.timer-state-label');if(ringEl){ringEl.style.strokeDashoffset=offset;const color=timerSeconds<=5?'var(--red)':'var(--green)';ringEl.style.stroke=color;if(displayEl){displayEl.textContent=formatTime(timerSeconds);displayEl.style.color=color;}}if(timerSeconds<=3&&stateEl)stateEl.style.color='var(--red)';}
function stopTimer(){clearInterval(timerInterval);timerMode='idle';timerSeconds=0;}
function skipRest(){stopTimer();renderTimer();renderList();}
function adjustRest(delta){if(!currentDay||currentExIdx===null)return;const ex=currentDay.exercises[currentExIdx],base=customRest!==null?customRest:ex.rest;customRest=Math.max(15,base+delta);if(timerMode==='rest'){timerSeconds=Math.max(1,timerSeconds+delta);timerMax=customRest;}renderTimer();}
function nextExercise(){if(!currentDay)return;const next=currentExIdx+1;if(next<currentDay.exercises.length){selectExercise(next);const items=document.querySelectorAll('.ex-item');if(items[next])items[next].scrollIntoView({behavior:'smooth',block:'nearest'});}}
function flash(type){const el=document.getElementById('flash');el.className=`flash ${type} show`;setTimeout(()=>el.className=`flash ${type}`,200);}
function formatTime(s){const m=Math.floor(s/60),sec=s%60;if(m>0)return`${m}:${String(sec).padStart(2,'0')}`;return String(s);}
renderNav();
</script>
</body>
</html>
