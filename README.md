<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulação: Média Móvel Longa & Sinais</title>
    <style>
        body { background-color: #121212; color: #ffffff; font-family: sans-serif; display: flex; flex-direction: column; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }
        .container { text-align: center; padding: 10px; width: 100%; max-width: 400px; }
        h1 { color: #fbc02d; margin-bottom: 5px; font-size: 18px; }
        p { color: #bdbdbd; margin: 0 auto 15px auto; font-size: 12px; }
        #sim-canvas { background-color: #1e1e1e; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.5); width: 100%; height: auto; }
        .controls { margin-top: 15px; display: flex; gap: 10px; justify-content: center; }
        button { padding: 10px 16px; cursor: pointer; background-color: #fbc02d; border: none; border-radius: 5px; font-weight: bold; font-size: 13px; }
        button:active { background-color: #f57f17; }
        .legend { display: flex; justify-content: center; gap: 15px; margin-top: 10px; font-size: 11px; }
        .dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 4px; }
    </style>
</head>
<body>
<div class="container">
    <h1>Simulação Real: Média Longa & Sinais</h1>
    <p>Preço (Branco) vs Média Móvel Longa (Amarela) com gatilhos de Compra e Venda.</p>
    <canvas id="sim-canvas" width="350" height="260"></canvas>
    <div class="legend">
        <span><span class="dot" style="background:#fff;"></span>Preço</span>
        <span><span class="dot" style="background:#fbc02d;"></span>Média Longa</span>
        <span style="color:#4caf50;">▲ Compra</span>
        <span style="color:#f44336;">▼ Venda</span>
    </div>
    <div class="controls">
        <button onclick="iniciarSimulacao()">Pausar / Retomar</button>
        <button onclick="reiniciarSimulacao()" style="background-color: #ef5350; color: #fff;">Reiniciar</button>
    </div>
</div><script>
    const canvas = document.getElementById('sim-canvas');
    const ctx = canvas.getContext('2d');
    let historicoPrecos = [];
    let sinais = [];
    let rodando = true;
    let animId;
    const periodoLongo = 40;

    function inicializar() {
        historicoPrecos = [];
        sinais = [];
        let preco = 130;
        for(let i = 0; i < 100; i++) {
            preco += (Math.random() - 0.49) * 4;
            historicoPrecos.push(preco);
        }
    }

    function desenharGrafico() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        if (rodando) {
            let ultimoPreco = historicoPrecos[historicoPrecos.length - 1];
            let novoPreco = ultimoPreco + (Math.random() - 0.49) * 5;
            if(novoPreco < 50) novoPreco = 50;
            if(novoPreco > 210) novoPreco = 210;
            historicoPrecos.push(novoPreco);
            if (historicoPrecos.length > 100) {
                historicoPrecos.shift();
                sinais.forEach(s => s.xIndex--);
                sinais = sinais.filter(s => s.xIndex >= 0);
            }
            let soma = 0;
            let len = historicoPrecos.length;
            if (len >= periodoLongo) {
                for (let j = 0; j < periodoLongo; j++) {
                    soma += historicoPrecos[len - 1 - j];
                }
                let mediaAtual = soma / periodoLongo;
                let somaAnt = 0;
                for (let j = 0; j < periodoLongo; j++) {
                    somaAnt += historicoPrecos[len - 2 - j];
                }
                let mediaAnterior = somaAnt / periodoLongo;
                let xPos = (len - 1) * 3.5;
                let yPos = 240 - novoPreco;

                if (historicoPrecos[len-2] <= mediaAnterior && novoPreco > mediaAtual) {
                    sinais.push({ type: 'COMPRA', xIndex: len - 1, y: yPos - 12 });
                } else if (historicoPrecos[len-2] >= mediaAnterior && novoPreco < mediaAtual) {
                    sinais.push({ type: 'VENDA', xIndex: len - 1, y: yPos + 18 });
                }
            }
        }

        ctx.beginPath();
        ctx.lineWidth = 1.5;
        ctx.strokeStyle = '#ffffff';
        for (let i = 0; i < historicoPrecos.length; i++) {
            let x = i * 3.5;
            let y = 240 - historicoPrecos[i];
            if (i === 0) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
        }
        ctx.stroke();

        ctx.beginPath();
        ctx.lineWidth = 3;
        ctx.strokeStyle = '#fbc02d';
        for (let i = periodoLongo; i < historicoPrecos.length; i++) {
            let soma = 0;
            for (let j = 0; j < periodoLongo; j++) {
                soma += historicoPrecos[i - j];
            }
            let media = soma / periodoLongo;
            let x = i * 3.5;
            let y = 240 - media;
            if (i === periodoLongo) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
        }
        ctx.stroke();

        sinais.forEach(s => {
            let xCoord = s.xIndex * 3.5;
            ctx.font = 'bold 11px sans-serif';
            if (s.type === 'COMPRA') {
                ctx.fillStyle = '#4caf50';
                ctx.fillText('▲ C', xCoord - 10, s.y);
            } else {
                ctx.fillStyle = '#f44336';
                ctx.fillText('▼ V', xCoord - 10, s.y);
            }
        });
        animId = requestAnimationFrame(desenharGrafico);
    }

    function iniciarSimulacao() { rodando = !rodando; }
    function reiniciarSimulacao() { inicializar(); }

    inicializar();
    desenharGrafico();
</script>
</body>
</html>

