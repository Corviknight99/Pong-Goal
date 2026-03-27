<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Billiard Overdrive: Emerald Edition</title>
    <style>
        :root { --emerald: #1b4332; --light-green: #2d6a4f; --gold: #ffcc00; --wood: #3d2b1f; }
        body { 
            background: #050505; color: white; font-family: 'Segoe UI', sans-serif; 
            display: flex; flex-direction: column; align-items: center; justify-content: center; 
            height: 100vh; margin: 0; overflow: hidden;
        }
        .overlay {
            position: absolute; inset: 0; 
            background: radial-gradient(circle at center, var(--emerald) 0%, #050505 100%);
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            z-index: 100; border: 15px solid var(--wood); box-sizing: border-box;
        }
        #username-input {
            background: rgba(0,0,0,0.5); border: 2px solid var(--gold);
            color: var(--gold); font-size: 20px; text-align: center; padding: 10px; border-radius: 8px; margin-bottom: 20px;
        }
        button {
            padding: 15px 30px; font-size: 14px; font-weight: 900; cursor: pointer;
            background: linear-gradient(to bottom, var(--light-green), var(--emerald)); 
            color: white; border: 1px solid var(--gold); border-radius: 4px; 
            margin: 5px; text-transform: uppercase; min-width: 250px;
        }
        button:hover { filter: brightness(1.2); box-shadow: 0 0 15px var(--gold); }
        
        /* LEADERBOARD VISIBLE */
        .leaderboard {
            background: rgba(0,0,0,0.7); padding: 20px; border-radius: 12px;
            width: 300px; border: 2px solid var(--light-green); margin-top: 10px;
        }
        .lb-row { display: flex; justify-content: space-between; padding: 8px; border-bottom: 1px solid #222; font-size: 14px; }
        .lb-row.me { color: var(--gold); font-weight: bold; border-color: var(--gold); }

        .store-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; margin-top: 20px; }
        .skin-card { background: rgba(0,0,0,0.8); padding: 15px; border-radius: 15px; border: 2px solid var(--light-green); text-align: center; }
        .preview-canvas { width: 80px; height: 80px; border-radius: 50%; }

        #status-bar { 
            position: absolute; top: 20px; font-weight: bold; font-size: 22px;
            background: rgba(0,0,0,0.9); padding: 10px 40px; border-radius: 50px; 
            border: 3px solid var(--light-green); z-index: 10; color: var(--gold);
        }
        .hidden { display: none !important; }
    </style>
</head>
<body onclick="updateLB()">

<div id="main-menu" class="overlay">
    <h1 style="font-size: 3rem; color: var(--gold); margin-bottom:10px;">POOL OVERDRIVE</h1>
    <input type="text" id="username-input" maxlength="12" placeholder="TU NOMBRE">
    <div style="display:flex; gap:40px; align-items:flex-start;">
        <div style="text-align:center;">
            <button onclick="startGame('classic')">PARTIDA RÁPIDA</button><br>
            <button onclick="startGame('showdown')" style="border-color: #ff4500;">MODO SHOWDOWN 🔥</button><br>
            <button onclick="toggleStore(true)">TIENDA DE SKINS</button>
        </div>
        <div class="leaderboard">
            <div style="text-align:center; color:gold; font-weight:bold; margin-bottom:10px;">RANKING MUNDIAL</div>
            <div id="lb-content"></div>
        </div>
    </div>
</div>

<div id="store-menu" class="overlay hidden">
    <h1 style="color:var(--gold)">TIENDA DE SKINS</h1>
    <p>Victorias: <span id="wins-count" style="color:var(--gold)">0</span></p>
    <div id="store-grid" class="store-grid"></div>
    <button onclick="toggleStore(false)" style="margin-top:30px;">VOLVER</button>
</div>

<div id="status-bar" class="hidden"></div>
<canvas id="poolCanvas" width="900" height="500"></canvas>

<script>
const canvas = document.getElementById('poolCanvas');
const ctx = canvas.getContext('2d');

const SKINS = [
    { n: 'Esmeralda', c: '#2d6a4f', v: 0, t: 'normal' },
    { n: 'Neon Pro', c: '#39ff14', v: 2, t: 'glow' },
    { n: 'Lava Viva', c: '#ff4500', v: 5, t: 'lava' },
    { n: 'Diamante', c: '#b9f2ff', v: 10, t: 'diamond' },
    { n: 'Amatista', c: '#9d4edd', v: 15, t: 'glow' },
    { n: 'Oro Real', c: '#ffcc00', v: 25, t: 'diamond' }
];

let userData = JSON.parse(localStorage.getItem('pool_vCorrected')) || {
    username: "PLAYER_" + Math.floor(Math.random()*999), wins: 0, color: '#2d6a4f', owned: ['#2d6a4f']
};

function save() { 
    userData.username = document.getElementById('username-input').value || userData.username;
    localStorage.setItem('pool_vCorrected', JSON.stringify(userData)); 
}

function updateLB() {
    const lbc = document.getElementById('lb-content');
    if(!lbc) return;
    const fakeData = [
        {n: "SHARK", w: 85}, {n: "VIPER", w: 62}, {n: "ACE", w: 44}, {n: "NOVA", w: 31}
    ];
    fakeData.push({n: userData.username, w: userData.wins, me: true});
    fakeData.sort((a,b) => b.w - a.w);
    lbc.innerHTML = fakeData.map(f => `
        <div class="lb-row ${f.me?'me':''}"><span>${f.n}</span><span>${f.w} VICS</span></div>
    `).join('');
}

function drawBallInstance(context, x, y, radius, color, type, scale=1) {
    if (scale <= 0) return;
    context.save();
    context.translate(x, y);
    context.scale(scale, scale);
    let g = context.createRadialGradient(-radius/3, -radius/3, radius/10, 0, 0, radius);
    if(type === 'lava') {
        g.addColorStop(0, '#fff'); g.addColorStop(0.2, '#ffcc00'); g.addColorStop(0.5, '#ff4500'); g.addColorStop(1, '#200');
    } else if(type === 'diamond') {
        g.addColorStop(0, '#fff'); g.addColorStop(0.3, color); g.addColorStop(0.8, '#147'); g.addColorStop(1, '#000');
    } else {
        g.addColorStop(0, '#fff'); g.addColorStop(0.3, color); g.addColorStop(1, '#000');
    }
    context.fillStyle = g; context.beginPath(); context.arc(0,0,radius,0,Math.PI*2); context.fill();
    context.restore();
}

let balls = [], running = false, turn = 'red', gameMode = 'classic';
const BALL_R = 25, HOLE_R = 60;
const holes = [[40,40],[450,25],[860,40],[40,460],[450,475],[860,460]];

class Ball {
    constructor(x, y, team, color, type) {
        this.x = x; this.y = y; this.team = team; this.color = color;
        this.vx = 0; this.vy = 0; this.inHole = false; this.scale = 1; this.type = type;
    }
    update() {
        if(this.inHole) { this.scale -= 0.1; return; }

        // PRIORIDAD HOYO: Si está sobre un hoyo, ignorar paredes
        let nearHole = false;
        for(let h of holes) {
            if(Math.hypot(this.x - h[0], this.y - h[1]) < HOLE_R) {
                nearHole = true;
                if(Math.hypot(this.x - h[0], this.y - h[1]) < HOLE_R - 10) {
                    this.inHole = true; this.vx = 0; this.vy = 0; checkWin(this); return;
                }
            }
        }

        this.x += this.vx; this.y += this.vy;
        this.vx *= 0.985; this.vy *= 0.985;

        // PAREDES (Solo si no está entrando en un hoyo)
        if(!nearHole) {
            if(this.x < 45 + BALL_R || this.x > 855 - BALL_R) { this.vx *= -0.8; this.x = this.x < 450 ? 45 + BALL_R : 855 - BALL_R; }
            if(this.y < 45 + BALL_R || this.y > 455 - BALL_R) { this.vy *= -0.8; this.y = this.y < 250 ? 45 + BALL_R : 455 - BALL_R; }
        }
    }
}

function startGame(mode) {
    gameMode = mode; save();
    document.getElementById('main-menu').classList.add('hidden');
    document.getElementById('status-bar').classList.remove('hidden');
    balls = []; running = true; turn = 'red';
    const s = SKINS.find(x => x.c === userData.color);
    for(let i=0; i<4; i++) {
        balls.push(new Ball(250, 100+i*100, 'red', userData.color, s.t));
        balls.push(new Ball(650, 100+i*100, 'blue', '#4895ef', 'normal'));
    }
    loop();
}

function loop() {
    if(!running) return;
    ctx.fillStyle = "#3d2b1f"; ctx.fillRect(0,0,900,500); // Marco
    ctx.fillStyle = "#1b4332"; ctx.fillRect(40,40,820,420); // Paño
    ctx.fillStyle = "#000"; // Hoyos
    holes.forEach(h => { ctx.beginPath(); ctx.arc(h[0],h[1],HOLE_R,0,Math.PI*2); ctx.fill(); });

    let moving = false;
    balls.forEach((b, i) => {
        b.update();
        if(Math.abs(b.vx) > 0.1) moving = true;
        drawBallInstance(ctx, b.x, b.y, BALL_R, b.color, b.type, b.scale);
        for(let j=i+1; j<balls.length; j++) {
            let b2 = balls[j]; if(b2.inHole || b.inHole) continue;
            let d = Math.hypot(b2.x-b.x, b2.y-b.y);
            if(d < BALL_R*2) {
                let ang = Math.atan2(b2.y-b.y, b2.x-b.x);
                b.vx -= Math.cos(ang)*0.5; b.vy -= Math.sin(ang)*0.5;
                b2.vx += Math.cos(ang)*0.5; b2.vy += Math.sin(ang)*0.5;
            }
        }
    });

    if(!moving && turn === 'blue') {
        setTimeout(() => {
            let b = balls.find(x => x.team === 'blue' && !x.inHole);
            if(b) { b.vx = -25; b.vy = (Math.random()-0.5)*10; }
            turn = 'red';
        }, 600); turn = 'wait';
    }
    if(dragging) {
        ctx.beginPath(); ctx.moveTo(selBall.x, selBall.y); ctx.lineTo(mouse.x, mouse.y);
        ctx.strokeStyle = "white"; ctx.stroke();
    }
    document.getElementById('status-bar').innerText = turn==='red'?'TU TURNO':'ESPERA...';
    requestAnimationFrame(loop);
}

function checkWin(ballScored) {
    if(gameMode === 'showdown') { endGame(ballScored.team === 'red'); }
    else {
        const r = balls.filter(x => x.team==='red' && !x.inHole).length;
        const b = balls.filter(x => x.team==='blue' && !x.inHole).length;
        if(r === 0 || b === 0) endGame(r !== 0);
    }
}

function endGame(win) {
    running = false; if(win) userData.wins++; save();
    alert(win ? "¡VICTORIA!" : "DERROTA"); location.reload();
}

function toggleStore(show) {
    document.getElementById('store-menu').classList.toggle('hidden', !show);
    if(show) {
        document.getElementById('wins-count').innerText = userData.wins;
        const grid = document.getElementById('store-grid'); grid.innerHTML = '';
        SKINS.forEach(s => {
            const isOwned = userData.owned.includes(s.c);
            grid.innerHTML += `<div class="skin-card">
                <canvas id="prev-${s.n}" class="preview-canvas" width="80" height="80"></canvas>
                <div style="font-weight:bold; margin-bottom:5px;">${s.n}</div>
                <button onclick="buySkin('${s.c}', ${s.v})" style="min-width:120px; font-size:10px;">
                    ${isOwned ? (userData.color === s.c ? 'EQUIPADO' : 'USAR') : s.v + ' VICS'}</button>
            </div>`;
            setTimeout(() => {
                const pCtx = document.getElementById(`prev-${s.n}`).getContext('2d');
                drawBallInstance(pCtx, 40, 40, 30, s.c, s.t);
            }, 10);
        });
    }
}

function buySkin(c, v) {
    if(userData.owned.includes(c)) userData.color = c;
    else if(userData.wins >= v) { userData.wins -= v; userData.owned.push(c); userData.color = c; }
    save(); toggleStore(true);
}

let dragging = false, selBall = null, mouse = {x:0, y:0};
canvas.addEventListener('mousedown', e => {
    if(turn !== 'red') return;
    const r = canvas.getBoundingClientRect(); const x = e.clientX-r.left, y = e.clientY-r.top;
    balls.forEach(b => { if(!b.inHole && b.team === 'red' && Math.hypot(b.x-x, b.y-y) < BALL_R*2) { selBall = b; dragging = true; } });
});
window.addEventListener('mousemove', e => { const r = canvas.getBoundingClientRect(); mouse.x = e.clientX-r.left; mouse.y = e.clientY-r.top; });
window.addEventListener('mouseup', () => { if(dragging) { selBall.vx = (selBall.x-mouse.x)*0.2; selBall.vy = (selBall.y-mouse.y)*0.2; turn = 'blue'; } dragging = false; });

document.getElementById('username-input').value = userData.username;
updateLB();
</script>
</body>
</html>
