<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desafío Matemático Profesional</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #e0f7fa; text-align: center; padding: 20px; }
        .tablero { background: white; max-width: 600px; margin: auto; padding: 30px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); }
        .operacion { font-size: 2.5em; font-weight: bold; color: #00796b; margin: 20px 0; }
        .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin: 20px 0; }
        .btn-opcion { padding: 20px; border: none; border-radius: 12px; cursor: pointer; font-size: 1.2em; background: #00897b; color: white; transition: 0.2s; }
        .btn-opcion:hover { background: #004d40; }
        #mensaje-secreto { font-size: 1.5em; color: #d84315; font-weight: bold; margin: 20px; min-height: 50px; border-bottom: 3px solid #d84315; }
        .btn-main { padding: 15px 40px; border-radius: 10px; border: none; cursor: pointer; font-size: 1.3em; background: #ff9800; color: white; }
        .instrucciones { font-size: 1.2em; margin-bottom: 20px; color: #555; text-align: left; }
        .oculto { display: none; }
    </style>
</head>
<body>

<div class="tablero">
    <h1>🧩 Desafío Matemático</h1>
    
    <!-- Pantalla de Instrucciones -->
    <div id="pantalla-instrucciones">
        <div class="instrucciones">
            <p><strong>¡Bienvenido!</strong></p>
            <ul>
                <li>Resuelve las 15 operaciones matemáticas que aparecerán.</li>
                <li>Cada respuesta correcta revela una letra de una <strong>frase secreta</strong>.</li>
                <li>¡Trata de responder correctamente a la primera para obtener el mejor puntaje!</li>
                <li>El tiempo comienza al presionar el botón.</li>
            </ul>
        </div>
        <button class="btn-main" onclick="iniciar()">¡COMENZAR!</button>
    </div>

    <!-- Pantalla de Juego -->
    <div id="juego-area" class="oculto">
        <div id="stats">Aciertos: <span id="score">0</span>/15 | Tiempo: <span id="timer">0</span>s</div>
        <div class="operacion" id="op-txt">?</div>
        <div class="grid" id="grid-opciones"></div>
        <div id="mensaje-secreto">_ _ _ _ _ _ _ _ _ _ _ _ _ _ _</div>
    </div>
</div>

<script>
    const bancoCompleto = [
        {op: "2 x 6", r: 12}, {op: "20 + 5", r: 25}, {op: "40 - 10", r: 30}, {op: "5 x 7", r: 35}, {op: "60 ÷ 2", r: 30},
        {op: "7 + 8", r: 15}, {op: "8 x 8", r: 64}, {op: "90 - 30", r: 60}, {op: "10 x 5", r: 50}, {op: "11 + 9", r: 20},
        {op: "12 x 3", r: 36}, {op: "45 ÷ 5", r: 9}, {op: "12 + 18", r: 30}, {op: "50 - 25", r: 25}, {op: "100 ÷ 4", r: 25},
        {op: "6 x 4", r: 24}, {op: "81 ÷ 9", r: 9}, {op: "33 + 7", r: 40}, {op: "55 - 5", r: 50}, {op: "9 x 2", r: 18}
    ];

    const frases = ["EL SABER ES PODER", "APRENDER ES DIVERTIDO", "MATEMATICAS SON GENIALES"];
    let ejerciciosJuego = [], fraseActual = "", progreso = [], indice = 0, aciertos = 0, totalIntentos = 0, tiempo = 0, timer;
    const ctx = new (window.AudioContext || window.webkitAudioContext)();

    function playSnd(f) {
        const o = ctx.createOscillator(); const g = ctx.createGain();
        o.connect(g); g.connect(ctx.destination); o.frequency.value = f;
        o.start(); g.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3);
        o.stop(ctx.currentTime + 0.3);
    }

    function iniciar() {
        document.getElementById('pantalla-instrucciones').classList.add('oculto');
        document.getElementById('juego-area').classList.remove('oculto');
        fraseActual = frases[Math.floor(Math.random() * frases.length)];
        ejerciciosJuego = bancoCompleto.sort(() => Math.random() - 0.5).slice(0, 15);
        progreso = Array(15).fill("_");
        indice = 0; aciertos = 0; totalIntentos = 0; tiempo = 0;
        timer = setInterval(() => { tiempo++; document.getElementById('timer').innerText = tiempo; }, 1000);
        mostrar();
    }

    function mostrar() {
        document.getElementById('op-txt').innerText = ejerciciosJuego[indice].op;
        document.getElementById('mensaje-secreto').innerText = progreso.join(" ");
        const grid = document.getElementById('grid-opciones');
        grid.innerHTML = '';
        let r = ejerciciosJuego[indice].r;
        let opts = [r, r + (Math.floor(Math.random()*4)+2), r - (Math.floor(Math.random()*4)+2)];
        opts.sort(() => Math.random() - 0.5);
        opts.forEach(o => grid.innerHTML += `<button class="btn-opcion" onclick="verificar(${o})">${o}</button>`);
    }

    function verificar(val) {
        totalIntentos++;
        if (val === ejerciciosJuego[indice].r) {
            playSnd(600);
            aciertos++;
            progreso[indice] = fraseActual[indice] === " " ? " " : fraseActual[indice];
            document.getElementById('score').innerText = aciertos;
            indice++;
            if(indice < 15) mostrar(); else terminar();
        } else {
            playSnd(150);
        }
    }

    function terminar() {
        clearInterval(timer);
        let pts = Math.round((aciertos / totalIntentos) * 100);
        document.getElementById('juego-area').innerHTML = `
            <h2>¡DESAFÍO COMPLETADO!</h2>
            <div style="font-size: 1.5em; font-weight: bold; color: #d84315;">${fraseActual}</div>
            <div style="margin: 20px;">
                <h3>Puntaje Final: ${pts}%</h3>
                <p>Aciertos: ${aciertos} de 15 | Intentos: ${totalIntentos}</p>
                <p>Tiempo: ${tiempo}s</p>
            </div>
            <button class="btn-main" onclick="location.reload()">REINICIAR</button>
        `;
    }
</script>
</body>
</html>
