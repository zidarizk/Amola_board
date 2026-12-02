<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>دار أهل القرآن - السبورة الذكية</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Cairo', sans-serif; }
        body { background: #0f2c59; color: #fff; min-height: 100vh; display: flex; flex-direction: column; }
        header { background: #081b3a; padding: 12px; display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid #c59b27; flex-wrap: wrap; gap: 8px; }
        h1 { font-size: 18px; color: #c59b27; }
        .btn { background: #c59b27; color: #081b3a; border: none; padding: 8px 12px; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 13px; }
        .btn:hover { background: #e6b333; }
        .container { flex: 1; display: flex; flex-direction: column; padding: 10px; gap: 10px; max-width: 1200px; margin: 0 auto; width: 100%; }
        @media(min-width: 768px) { .container { flex-direction: row; } }
        .sidebar { background: #13386e; padding: 12px; border-radius: 10px; display: flex; flex-direction: column; gap: 10px; width: 100%; }
        @media(min-width: 768px) { .sidebar { width: 280px; } }
        .board-box { flex: 1; background: #fff; border-radius: 10px; display: flex; flex-direction: column; min-height: 400px; overflow: hidden; box-shadow: 0 5px 15px rgba(0,0,0,0.3); }
        .board-header { background: #fcf9f2; color: #0f2c59; padding: 10px; text-align: center; font-weight: bold; font-size: 20px; border-bottom: 2px dashed #c59b27; outline: none; }
        canvas { flex: 1; background: #fff; cursor: crosshair; width: 100%; height: 100%; touch-action: none; }
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 999; justify-content: center; align-items: center; padding: 15px; }
        .modal-content { background: #13386e; padding: 20px; border-radius: 12px; width: 100%; max-width: 500px; border: 2px solid #c59b27; text-align: center; }
        .opt-btn { background: #1e3a8a; color: #fff; border: 2px solid #c59b27; padding: 12px; border-radius: 8px; width: 100%; margin-top: 8px; font-weight: bold; cursor: pointer; }
        .opt-btn:hover { background: #c59b27; color: #081b3a; }
    </style>
</head>
<body>
    <header>
        <h1>دار أهل القرآن - السبورة التفاعلية</h1>
        <div>
            <button class="btn" onclick="playBell()">🔔 جرس</button>
            <button class="btn" onclick="playApplause()">👏 تصفيق</button>
            <button class="btn" style="background:#1e3a8a; color:#fff;" onclick="openGame()">🎮 المسابقات</button>
        </div>
    </header>

    <div class="container">
        <div class="sidebar">
            <h3 style="color:#c59b27; font-size:14px;">أدوات سريعة</h3>
            <button class="btn" onclick="setText('بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ')">البسملة</button>
            <button class="btn" onclick="setText('أَبَ تَثَ جَحَ خَدَرَ زَشَ')">حروف الهجاء</button>
            <button class="btn" onclick="setText('بَا بُو بِى - تَ تُو تِي')">حروف المد</button>
            <button class="btn" style="background:#991b1b; color:#fff; margin-top:auto;" onclick="clearBoard()">مسح السبورة</button>
        </div>

        <div class="board-box">
            <div class="board-header" contenteditable="true">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
            <canvas id="board"></canvas>
        </div>
    </div>

    <!-- نافذة المسابقات -->
    <div class="modal" id="gameModal">
        <div class="modal-content">
            <h2 style="color:#c59b27; margin-bottom:12px;" id="qTitle">مسابقة القرآن الكريم</h2>
            <div id="qBody">
                <p style="margin-bottom:15px; font-size:16px;" id="questionText">ما هي السورة التي تبدأ باسم فكهاني؟</p>
                <div id="optionsArea">
                    <button class="opt-btn" onclick="answer(0)">سورة التين</button>
                    <button class="opt-btn" onclick="answer(1)">سورة العصر</button>
                </div>
            </div>
            <button class="btn" style="background:#991b1b; color:#fff; width:100%; margin-top:15px;" onclick="closeGame()">إغلاق</button>
        </div>
    </div>

    <script>
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        function beep(freq, time) {
            if(audioCtx.state === 'suspended') audioCtx.resume();
            let osc = audioCtx.createOscillator();
            let g = audioCtx.createGain();
            osc.frequency.value = freq;
            osc.connect(g); g.connect(audioCtx.destination);
            osc.start(); osc.stop(audioCtx.currentTime + time);
        }
        function playBell() { beep(880, 0.5); setTimeout(() => beep(1320, 0.6), 200); }
        function playApplause() { for(let i=0; i<10; i++) setTimeout(() => beep(200 + i*50, 0.1), i*40); }

        const canvas = document.getElementById('board');
        const ctx = canvas.getContext('2d');
        let drawing = false;

        function resize() {
            canvas.width = canvas.parentElement.clientWidth;
            canvas.height = canvas.parentElement.clientHeight - 50;
        }
        window.addEventListener('resize', resize);
        window.onload = resize;

        canvas.addEventListener('mousedown', () => drawing = true);
        canvas.addEventListener('mouseup', () => { drawing = false; ctx.beginPath(); });
        canvas.addEventListener('mousemove', draw);
        canvas.addEventListener('touchstart', (e) => { drawing = true; draw(e.touches[0]); e.preventDefault(); }, {passive:false});
        canvas.addEventListener('touchend', () => { drawing = false; ctx.beginPath(); });
        canvas.addEventListener('touchmove', (e) => { draw(e.touches[0]); e.preventDefault(); }, {passive:false});

        function draw(e) {
            if(!drawing) return;
            const r = canvas.getBoundingClientRect();
            ctx.lineWidth = 4;
            ctx.lineCap = 'round';
            ctx.strokeStyle = '#0f2c59';
            ctx.lineTo(e.clientX - r.left, e.clientY - r.top);
            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(e.clientX - r.left, e.clientY - r.top);
        }

        function clearBoard() { ctx.clearRect(0, 0, canvas.width, canvas.height); }
        function setText(t) { document.querySelector('.board-header').innerText = t; }

        let qIndex = 0;
        const questions = [
            { q: "ما هي السورة التي تبدأ باسم فكهاني (التين والزيتون)؟", opts: ["سورة التين", "سورة العصر"], ans: 0 },
            { q: "كم عدد سور القرآن الكريم؟", opts: ["114 سورة", "100 سورة"], ans: 0 },
            { q: "بأي يد نبدأ طعامنا وشرابنا؟", opts: ["اليد اليمنى", "اليد اليسرى"], ans: 0 }
        ];

        function openGame() {
            qIndex = 0;
            loadQ();
            document.getElementById('gameModal').style.display = 'flex';
        }
        function closeGame() { document.getElementById('gameModal').style.display = 'none'; }

        function loadQ() {
            if(qIndex >= questions.length) {
                document.getElementById('qBody').innerHTML = `<h3 style="color:#4ade80; margin:15px;">🎉 أحسنت يا بطل أنهيت المسابقة!</h3><button class="opt-btn" onclick="openGame()">إعادة المسابقة</button>`;
                playApplause();
                return;
            }
            let cur = questions[qIndex];
            document.getElementById('questionText').innerText = cur.q;
            let html = '';
            cur.opts.forEach((o, i) => {
                html += `<button class="opt-btn" onclick="answer(${i}, ${cur.ans})">${o}</button>`;
            });
            document.getElementById('optionsArea').innerHTML = html;
        }

        function answer(selected, correct) {
            if(selected === correct) {
                playApplause();
                alert("إجابة صحيحة يا بطل! 🌟");
                qIndex++;
                loadQ();
            } else {
                beep(200, 0.3);
                alert("حاول مرة أخرى يا بطل! 💪");
            }
        }
    </script>
</body>
</html>
