<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>دار أهل القرآن - السبورة الذكية وبنك الأسئلة العصري</title>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Cairo', sans-serif; }
        body { background: #0f2c59; color: #fff; min-height: 100vh; display: flex; flex-direction: column; overflow-x: hidden; }
        
        header { background: #081b3a; padding: 12px 20px; display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid #c59b27; box-shadow: 0 4px 15px rgba(0,0,0,0.3); flex-wrap: wrap; gap: 10px; }
        .logo-area { display: flex; align-items: center; gap: 12px; }
        .logo-icon { font-size: 26px; background: #c59b27; color: #081b3a; width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        .logo-text h1 { font-size: 19px; color: #c59b27; font-weight: 900; }
        .logo-text p { font-size: 12px; color: #e2e8f0; }
        
        .top-controls { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
        .btn { background: #c59b27; color: #081b3a; border: none; padding: 8px 14px; border-radius: 8px; font-weight: 700; cursor: pointer; transition: 0.2s; display: flex; align-items: center; gap: 6px; font-size: 13px; }
        .btn:hover { background: #e6b333; transform: translateY(-2px); }
        .btn-blue { background: #1e3a8a; color: #fff; }
        .btn-blue:hover { background: #2563eb; }
        .btn-danger { background: #991b1b; color: #fff; }
        .btn-danger:hover { background: #b91c1c; }
        .btn-green { background: #16a34a; color: #fff; }
        .btn-green:hover { background: #15803d; }
        
        .main-container { display: flex; flex: 1; padding: 12px; gap: 12px; max-width: 1600px; margin: 0 auto; width: 100%; flex-direction: column; }
        @media(min-width: 900px) { .main-container { flex-direction: row; padding: 15px; gap: 15px; } }
        
        .sidebar { width: 100%; background: #13386e; border-radius: 12px; padding: 15px; display: flex; flex-direction: column; gap: 12px; border: 2px solid rgba(197, 155, 39, 0.3); }
        @media(min-width: 900px) { .sidebar { width: 320px; } }
        .sidebar h3 { font-size: 15px; color: #c59b27; border-bottom: 2px solid rgba(197, 155, 39, 0.3); padding-bottom: 6px; margin-bottom: 5px; }
        
        .stars-box { display: flex; justify-content: space-between; gap: 6px; background: rgba(8, 27, 58, 0.5); padding: 10px; border-radius: 8px; }
        .star-badge { text-align: center; flex: 1; background: #081b3a; padding: 8px 4px; border-radius: 6px; border: 1px solid #c59b27; cursor: pointer; transition: 0.2s; }
        .star-badge:hover { transform: scale(1.05); background: #1e3a8a; }
        .star-badge span { display: block; font-size: 18px; }
        .star-badge b { font-size: 13px; color: #c59b27; }

        .board-section { flex: 1; display: flex; flex-direction: column; gap: 10px; }
        .board-toolbar { background: #13386e; padding: 10px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; border: 2px solid rgba(197, 155, 39, 0.3); }
        .tool-group { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
        
        .canvas-container { position: relative; flex: 1; background: #fff; border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.4); overflow: hidden; min-height: 480px; display: flex; flex-direction: column; }
        .quran-header-bar { background: #fcf9f2; color: #0f2c59; padding: 14px; text-align: center; border-bottom: 2px dashed #c59b27; font-family: 'Amiri', serif; font-size: 24px; font-weight: bold; outline: none; }
        canvas { flex: 1; cursor: crosshair; background: #fff; display: block; width: 100%; height: 100%; touch-action: none; }
        
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.85); z-index: 1000; justify-content: center; align-items: center; padding: 15px; }
        .modal-content { background: #13386e; padding: 25px; border-radius: 16px; width: 100%; max-width: 700px; border: 3px solid #c59b27; text-align: center; position: relative; box-shadow: 0 10px 40px rgba(0,0,0,0.5); max-height: 90vh; overflow-y: auto; }
        .modal-content h2 { color: #c59b27; margin-bottom: 15px; font-size: 22px; }
        
        .question-category-grid { display: grid; grid-template-columns: 1fr; gap: 12px; margin-top: 15px; }
        @media(min-width: 600px) { .question-category-grid { grid-template-columns: 1fr 1fr; } }
        
        .cat-btn { background: #1e3a8a; color: #fff; border: 2px solid #c59b27; padding: 15px; border-radius: 10px; font-size: 16px; font-weight: bold; cursor: pointer; transition: 0.2s; text-align: center; display: flex; flex-direction: column; gap: 5px; align-items: center; }
        .cat-btn:hover { background: #c59b27; color: #081b3a; transform: translateY(-3px); }
        
        .question-box { font-family: 'Amiri', serif; font-size: 23px; margin: 15px 0; background: #081b3a; padding: 20px; border-radius: 12px; color: #fff; line-height: 1.6; border: 1px solid rgba(197, 155, 39, 0.4); }
        .options-grid { display: grid; grid-template-columns: 1fr; gap: 10px; margin-top: 15px; }
        @media(min-width: 600px) { .options-grid { grid-template-columns: 1fr 1fr; } }
        .option-btn { background: #1e3a8a; color: #fff; border: 2px solid #c59b27; padding: 14px; border-radius: 10px; font-size: 16px; font-weight: bold; cursor: pointer; transition: 0.2s; text-align: center; }
        .option-btn:hover { background: #c59b27; color: #081b3a; transform: scale(1.02); }
        
        .timer-display { font-size: 16px; font-weight: bold; background: #081b3a; padding: 6px 14px; border-radius: 8px; border: 1px solid #c59b27; color: #c59b27; }
    </style>
</head>
<body>

    <header>
        <div class="logo-area">
            <div class="logo-icon">اقرأ</div>
            <div class="logo-text">
                <h1>دار أهل القرآن</h1>
                <p>السبورة التفاعلية الذكية وبنك الأسئلة الشامل</p>
            </div>
        </div>
        <div class="top-controls">
            <div class="timer-display" id="timerDisplay">10:00</div>
            <button class="btn btn-blue" onclick="startTimer()">بدء المؤقت</button>
            <button class="btn btn-danger" onclick="resetTimer()">إيقاف</button>
            <button class="btn" onclick="playBell()">🔔 جرس التنبيه</button>
            <button class="btn" onclick="playCelebration()">🌟 تشجيع</button>
            <button class="btn btn-green" onclick="openGameModal()">🎮 بنك الأسئلة الشامل</button>
        </div>
    </header>

    <div class="main-container">
        <div class="sidebar">
            <h3>⭐ نجوم تحفيز التلاميذ</h3>
            <div class="stars-box">
                <div class="star-badge" onclick="awardStar('الحفظ')">
                    <span>🌟</span><b id="starHifz">0</b><p style="font-size:10px;">الحفظ</p>
                </div>
                <div class="star-badge" onclick="awardStar('التجويد')">
                    <span>🎖️</span><b id="starTajweed">0</b><p style="font-size:10px;">التجويد</p>
                </div>
                <div class="star-badge" onclick="awardStar('الأدب')">
                    <span>🏆</span><b id="starAdab">0</b><p style="font-size:10px;">الأدب</p>
                </div>
            </div>

            <h3>📖 دروس نور البيان والقرآن</h3>
            <div style="display:flex; flex-direction:column; gap:8px;">
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ')">البسملة الكريمة</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('أَبَ تَثَ جَحَ خَدَرَ زَشَ صَضَ طَظَ')">حروف الهجاء بالحركات</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('بَا بُو بِى - تَ تُو تِي - ثَا ثُو ثِي')">حروف المد الثلاثة</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('بً بٍ بٌ - أَبْ - رَبَّ - لِمَنْ')">التنوين والسكون والشدة</button>
                <button class="btn btn-blue" style="justify-content:center;" onclick="setBoardText('قَالَ اللَّهُ تَعَالَى: (اقْرَأْ وَرَبُّكَ الْأَكْرَمُ)')">آية للتطبيق العملي</button>
            </div>

            <h3>🎨 خلفيات السبورة</h3>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
                <button class="btn" style="justify-content:center; background:#fff; color:#333;" onclick="setBoardBg('#fff')">بيضاء صافية</button>
                <button class="btn" style="justify-content:center; background:#f0fdf4; color:#166534;" onclick="setBoardBg('#f0fdf4')">تخطيط تعليمي</button>
            </div>
            
            <button class="btn btn-danger" style="margin-top:auto; justify-content:center;" onclick="clearCanvas()">مسح السبورة بالكامل</button>
        </div>

        <div class="board-section">
            <div class="board-toolbar">
                <div class="tool-group">
                    <label style="font-size:13px; font-weight:bold;">اللون:</label>
                    <input type="color" id="colorPicker" value="#0f2c59" style="width:32px; height:32px; border:none; border-radius:50%; cursor:pointer; background:none;">
                    <label style="font-size:13px; font-weight:bold; margin-right:8px;">السُمك:</label>
                    <input type="range" id="brushSize" min="2" max="25" value="4" style="cursor:pointer; width:90px;">
                </div>
                <div class="tool-group">
                    <button class="btn btn-blue" id="penBtn" onclick="setTool('pen')">قلم الكتابة</button>
                    <button class="btn" id="eraserBtn" onclick="setTool('eraser')">الممحاة</button>
                </div>
            </div>

            <div class="canvas-container" id="canvasContainer">
                <div class="quran-header-bar" contenteditable="true" spellcheck="false">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ - اكتب الآيات أو الكلمات هنا للشرح</div>
                <canvas id="whiteboard"></canvas>
            </div>
        </div>
    </div>

    <!-- نافذة بنك الأسئلة الشامل -->
    <div class="modal" id="gameModal">
        <div class="modal-content">
            <h2 id="gameTitle">🎮 بنك الأسئلة الاحترافي (لعمر حتى 12 عاماً)</h2>
            <div id="gameBody">
                <p style="margin-bottom:15px; font-size:16px;">اختر فرع المسابقة لبدء التفاعل مع الطلاب في الحلقة:</p>
                <div class="question-category-grid">
                    <button class="cat-btn" onclick="startQuiz('quran')">
                        <span style="font-size:24px;">📖</span>
                        <span>تحدي القرآن الكريم وجزء عمّ</span>
                    </button>
                    <button class="cat-btn" onclick="startQuiz('noor')">
                        <span style="font-size:24px;">✍️</span>
                        <span>تحدي نور البيان والحركات</span>
                    </button>
                    <button class="cat-btn" onclick="startQuiz('tajweed')">
                        <span style="font-size:24px;">🎯</span>
                        <span>أحكام التجويد المبسطة</span>
                    </button>
                    <button class="cat-btn" onclick="startQuiz('sunnah')">
                        <span style="font-size:24px;">⭐</span>
                        <span>السنة النبوية والآداب
