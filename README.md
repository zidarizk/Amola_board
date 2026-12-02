<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>السبورة التفاعلية الذكية - دار أهل القرآن</title>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Cairo', sans-serif; }
        body { background: #0f2c59; color: #fff; min-height: 100vh; display: flex; flex-direction: column; overflow-x: hidden; }
        header { background: #081b3a; padding: 12px 15px; display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid #c59b27; box-shadow: 0 4px 15px rgba(0,0,0,0.3); flex-wrap: wrap; gap: 10px; }
        .logo-area { display: flex; align-items: center; gap: 10px; }
        .logo-icon { font-size: 24px; background: #c59b27; color: #081b3a; width: 42px; height: 42px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        .logo-text h1 { font-size: 18px; color: #c59b27; font-weight: 900; }
        .logo-text p { font-size: 11px; color: #e2e8f0; }
        .top-controls { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
        .btn { background: #c59b27; color: #081b3a; border: none; padding: 8px 12px; border-radius: 8px; font-weight: 700; cursor: pointer; transition: 0.2s; display: flex; align-items: center; gap: 5px; font-size: 13px; }
        .btn:hover { background: #e6b333; transform: translateY(-2px); }
        .btn-blue { background: #1e3a8a; color: #fff; }
        .btn-blue:hover { background: #2563eb; }
        .btn-danger { background: #991b1b; color: #fff; }
        .btn-danger:hover { background: #b91c1c; }
        
        .main-container { display: flex; flex: 1; padding: 10px; gap: 10px; max-width: 1600px; margin: 0 auto; width: 100%; flex-direction: column; }
        @media(min-width: 900px) { .main-container { flex-direction: row; padding: 15px; gap: 15px; } }
        
        .sidebar { width: 100%; background: #13386e; border-radius: 12px; padding: 12px; display: flex; flex-direction: column; gap: 12px; border: 2px solid rgba(197, 155, 39, 0.3); box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
        @media(min-width: 900px) { .sidebar { width: 320px; } }
        .sidebar h3 { font-size: 14px; color: #c59b27; border-bottom: 2px solid rgba(197, 155, 39, 0.3); padding-bottom: 5px; margin-bottom: 5px; }
        
        .board-section { flex: 1; display: flex; flex-direction: column; gap: 10px; }
        .board-toolbar { background: #13386e; padding: 10px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; border: 2px solid rgba(197, 155, 39, 0.3); }
        .tool-group { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; }
        
        .canvas-container { position: relative; flex: 1; background: #fff; border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.4); overflow: hidden; min-height: 400px; display: flex; flex-direction: column; }
        .quran-header-bar { background: #fcf9f2; color: #0f2c59; padding: 12px; text-align: center; border-bottom: 2px dashed #c59b27; font-family: 'Amiri', serif; font-size: 22px; font-weight: bold; outline: none; }
        canvas { flex: 1; cursor: crosshair; background: #fff; display: block; width: 100%; height: 100%; touch-action: none; }
        
        .stars-box { display: flex; justify-content: space-between; gap: 5px; background: rgba(8, 27, 58, 0.5); padding: 8px; border-radius: 8px; }
        .star-badge { text-align: center; flex: 1; background: #081b3a; padding: 6px 4px; border-radius: 6px; border: 1px solid #c59b27; cursor: pointer; transition: 0.2s; }
        .star-badge:hover { transform: scale(1.05); background: #1e3a8a; }
        .star-badge span { display: block; font-size: 16px; }
        .star-badge b { font-size: 12px; color: #c59b27; }

        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.85); z-index: 1000; justify-content: center; align-items: center; padding: 15px; }
        .modal-content { background: #13386e; padding: 20px; border-radius: 15px; width: 100%; max-width: 650px; border: 3px solid #c59b27; text-align: center; position: relative; box-shadow: 0 10px 40px rgba(0,0,0,0.5); max-height: 90vh; overflow-y: auto; }
        .modal-content h2 { color: #c59b27; margin-bottom: 15px; font-size: 20px; }
        .question-box { font-family: 'Amiri', serif; font-size: 20px; margin: 15px 0; background: #081b3a; padding: 15px; border-radius: 10px; color: #fff; line-height: 1.6; }
        .options-grid { display: grid; grid-template-columns: 1fr; gap: 10px; margin-top: 15px; }
        @media(min-width: 600px) { .options-grid { grid-template-columns: 1fr 1fr; } }
        .option-btn { background: #1e3a8a; color: #fff; border: 2px solid #c59b27; padding: 12px; border-radius: 8px; font-size: 15px; font-weight: bold; cursor: pointer; transition: 0.2s; text-align: center; }
        .option-btn:hover { background: #c59b27; color: #081b3a; transform: scale(1.02); }
        
        .timer-display { font-size: 16px; font-weight: bold; background: #081b3a; padding: 5px 12px; border-radius: 8px; border: 1px solid #c59b27; color: #c59b27; }
    </style>
</head>
<body>

    <header>
        <div class="logo-area">
            <div class="logo-icon">اقرأ</div>
            <div class="logo-text">
                <h1>دار أهل القرآن</h1>
                <p>السبورة الذكية وتفاعل الأطفال</p>
            </div>
        </div>
        <div class="top-controls">
            <div class="timer-display" id="timerDisplay">10:00</div>
            <button class="btn btn-blue" onclick="startTimer()">بدء المؤقت</button>
            <button class="btn btn-danger" onclick="resetTimer()">إيقاف</button>
            <button class="btn" onclick="playBell()">🔔 جرس</button>
            <button class="btn" onclick="playApplause()">👏 تصفيق</button>
            <button class="btn btn-blue" onclick="openGameModal()">🎮 المسابقات والألعاب</button>
        </div>
    </header>

    <div class="main-container">
        <div class="sidebar">
            <h3>⭐ نجوم التحفيز</h3>
            <div class="stars-box">
                <div class="star-badge" onclick="awardStar('الحفظ')">
                    <span>🌟</span><b id="starHifz">0</b><p style="font-size:9px;">حفظ</p>
                </div>
                <div class="star-badge" onclick="awardStar('التجويد')">
                    <span>🎖️</span><b id="starTajweed">0</b><p style="font-size:9px;">تجويد</p>
                </div>
                <div class="star-badge" onclick="awardStar('الأدب')">
                    <span>🏆</span><b id="starAdab">0</b><p style="font-size:9px;">أدب</p>
                </div>
            </div>

            <h3>📖 نور البيان والقرآن</h3>
            <div style="display:flex; flex-direction:column; gap:6px;">
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ')">البسملة الكريمة</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('أَبَ تَثَ جَحَ خَدَرَ زَشَ صَضَ طَظَ')">حروف الهجاء بالحركات</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('بَا بُو بِى - تَ تُو تِي')">حروف المد الثلاثة</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('بً بٍ بٌ - أَبْ - رَبَّ')">التنوين والسكون والشدة</button>
            </div>

            <h3>🎨 خلفيات السبورة</h3>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:6px;">
                <button class="btn" style="justify-content:center; background:#fff; color:#333;" onclick="setBoardBg('#fff')">بيضاء</button>
                <button class="btn" style="justify-content:center; background:#f0fdf4; color:#166534;" onclick="setBoardBg('#f0fdf4')">تخطيط</button>
            </div>
            
            <button class="btn btn-danger" style="margin-top:5px; justify-content:center;" onclick="clearCanvas()">مسح السبورة بالكامل</button>
        </div>

        <div class="board-section">
            <div class="board-toolbar">
                <div class="tool-group">
                    <label style="font-size:12px; font-weight:bold;">اللون:</label>
                    <input type="color" id="colorPicker" value="#0f2c59" style="width:30px; height:30px; border:none; border-radius:50%; cursor:pointer; background:none;">
                    <label style="font-size:12px; font-weight:bold; margin-right:5px;">السُمك:</label>
                    <input type="range" id="brushSize" min="2" max="20" value="4" style="cursor:pointer; width:80px;">
                </div>
                <div class="tool-group">
                    <button class="btn btn-blue" id="penBtn" onclick="setTool('pen')">قلم</button>
                    <button class="btn" id="eraserBtn" onclick="setTool('eraser')">ممحاة</button>
                </div>
            </div>

            <div class="canvas-container" id="canvasContainer">
                <div class="quran-header-bar" contenteditable="true" spellcheck="false">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ - اكتب الآيات هنا للشرح</div>
                <canvas id="whiteboard"></canvas>
            </div>
        </div>
    </div>

    <!-- Modal الألعاب والتفاعلات -->
    <div class="modal" id="gameModal">
        <div class="modal-content">
            <h2 id="gameTitle">🎮 ألعاب ومسابقات دار أهل القرآن التفاعلية</h2>
            <div id="gameBody">
                <p style="margin-bottom:15px; font-size:15px;">اختر المسابقة لبدء التحدي التفاعلي مع الطلاب:</p>
                <div style="display:flex; flex-direction:column; gap:10px;">
                    <button class="option-btn" onclick="startQuiz('quran')">📖 مسابقة القرآن الكريم وجزء عمّ</button>
                    <button class="option-btn" onclick="startQuiz('noor')">✍️ مسابقة نور البيان (حركات ومدود)</button>
                    <button class="option-btn" onclick="startQuiz('sunnah')">⭐ مسابقة السنة النبوية والآداب</button>
                </div>
            </div>
            <button class="btn btn-danger" style="margin-top:15px; width:100%; justify-content:center;" onclick="closeGameModal()">إغلاق النافذة</button>
        </div>
    </div>

    <script>
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

        function playTone(freq, type, duration) {
            if (audioCtx.state === 'suspended') audioCtx.resume();
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = type;
            osc.frequency.value = freq;
            gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + duration);
        }

        function playBell() {
            playTone(880, 'sine', 0.8);
            setTimeout(() => playTone(1320, 'sine', 1.0), 200);
        }

        function playApplause() {
            for (let i = 0; i < 15; i++) {
                setTimeout(() => {
                    playTone(150 + Math.random() * 400, 'triangle', 0.1);
                }, i * 50);
            }
        }

        function playSuccess() {
            playTone(523.25, 'sine', 0.15);
            setTimeout(() => playTone(659.25, 'sine', 0.15), 150);
            setTimeout(() => playTone(783.99, 'sine', 0.3), 300);
        }

        function playWrong() {
            playTone(200, 'sawtooth', 0.3);
            setTimeout(() => playTone(150, 'sawtooth', 0.4), 150);
        }

        const canvas = document.getElementById('whiteboard');
        const ctx = canvas.getContext('2d');
        let painting = false;
        let currentTool = 'pen';

        function resizeCanvas() {
            const container = document.getElementById('canvasContainer');
            const header = document.querySelector('.quran-header-bar');
            canvas.width = container.clientWidth;
            canvas.height = container.clientHeight - header.offsetHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        window.addEventListener('load', resizeCanvas);

        canvas.addEventListener('mousedown', startPosition);
        canvas.addEventListener('mouseup', endPosition);
        canvas.addEventListener('mousemove', draw);
        canvas.addEventListener('touchstart', (e) => { startPosition(e.touches[0]); e.preventDefault(); }, {passive: false});
        canvas.addEventListener('touchend', endPosition);
        canvas.addEventListener('touchmove', (e) => { draw(e.touches[0]); e.preventDefault(); }, {passive: false});

        function startPosition(e) {
            painting = true;
            draw(e);
        }
        function endPosition() {
            painting = false;
            ctx.beginPath();
        }
        function draw(e) {
            if (!painting) return;
            const rect = canvas.getBoundingClientRect();
            ctx.lineWidth = document.getElementById('brushSize').value;
            ctx.lineCap = 'round';
            ctx.strokeStyle = currentTool === 'eraser' ? '#ffffff' : document.getElementById('colorPicker').value;

            ctx.lineTo(e.clientX - rect.left, e.clientY - rect.top);
            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(e.clientX - rect.left, e.clientY - rect.top);
        }

        function setTool(tool) {
            currentTool = tool;
            document.getElementById('penBtn').style.background = tool === 'pen' ? '#2563eb' : '#1e3a8a';
            document.getElementById('eraserBtn').style.background = tool === 'eraser' ? '#b91c1c' : '#c59b27';
        }

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }

        function setBoardText(text) {
            document.querySelector('.quran-header-bar').innerText = text;
        }

        function setBoardBg(color) {
            canvas.style.backgroundColor = color;
        }

        let stars = { الحفظ: 0, التجويد: 0, الأدب: 0 };
        function awardStar(category) {
            stars[category]++;
            document.getElementById('star' + (category === 'الحفظ' ? 'Hifz' : category === 'التجويد' ? 'Tajweed' : 'Adab')).innerText = stars[category];
            playApplause();
        }

        let timerInterval;
        function startTimer() {
            clearInterval(timerInterval);
            let time = 600;
            const display = document.getElementById('timerDisplay');
            timerInterval = setInterval(() => {
                let minutes = Math.floor(time / 60);
                let seconds = time % 60;
                display.innerText = `${minutes}:${seconds < 10 ? '0' : ''}${seconds}`;
                if (--time < 0) {
                    clearInterval(timerInterval);
                    playBell();
                    display.innerText = "انتهى الوقت!";
                }
            }, 1000);
        }
        function resetTimer() {
            clearInterval(timerInterval);
            document.getElementById('timerDisplay').innerText = "10:00";
        }

        // بنك الأسئلة المتكامل والمتعدد
        const quizData = {
            quran: [
                { q: "ما هي السورة التي تُسمى قلب القرآن؟", options: ["سورة يس", "سورة الملك", "سورة الواقعة", "سورة الرحمن"], correct: 0 },
                { q: "كم عدد سور القرآن الكريم؟", options: ["
