<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أهمية الخضار والفواكه</title>
    <link href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Pretendard', sans-serif;
            background: #f0fdf4;
            color: #1a1a1a;
            overflow-x: hidden;
        }

        header {
            background: linear-gradient(135deg, #16a34a, #22c55e, #4ade80);
            padding: 40px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 60%);
            animation: headerGlow 6s ease-in-out infinite;
        }

        @keyframes headerGlow {
            0%, 100% { transform: translate(0, 0); }
            50% { transform: translate(30px, 20px); }
        }

        header h1 {
            font-size: 2.8rem;
            color: white;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.2);
            position: relative;
            z-index: 1;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.2rem;
            color: rgba(255,255,255,0.9);
            position: relative;
            z-index: 1;
        }

        .hero-section {
            max-width: 900px;
            margin: -30px auto 0;
            padding: 0 20px;
            position: relative;
            z-index: 2;
        }

        .hero-img {
            width: 100%;
            max-width: 700px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.15);
            display: block;
            margin: 0 auto;
            transition: transform 0.4s ease;
        }

        .hero-img:hover {
            transform: scale(1.02);
        }

        .intro {
            max-width: 800px;
            margin: 50px auto;
            padding: 0 20px;
            text-align: center;
        }

        .intro h2 {
            font-size: 2rem;
            color: #15803d;
            margin-bottom: 15px;
        }

        .intro p {
            font-size: 1.15rem;
            line-height: 2;
            color: #444;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            color: #15803d;
            margin: 50px 0 30px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: linear-gradient(90deg, #22c55e, #4ade80);
            margin: 10px auto 0;
            border-radius: 2px;
        }

        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            max-width: 900px;
            margin: 0 auto 50px;
            padding: 0 20px;
        }

        .card {
            background: white;
            border-radius: 16px;
            padding: 30px 25px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.06);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border-top: 4px solid #22c55e;
        }

        .card:hover {
            transform: translateY(-6px);
            box-shadow: 0 12px 35px rgba(0,0,0,0.1);
        }

        .card-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            display: block;
        }

        .card h3 {
            font-size: 1.3rem;
            color: #15803d;
            margin-bottom: 10px;
        }

        .card p {
            font-size: 1rem;
            line-height: 1.9;
            color: #555;
        }

        .gallery-section {
            max-width: 900px;
            margin: 0 auto 50px;
            padding: 0 20px;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .gallery-item {
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 6px 25px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
            position: relative;
        }

        .gallery-item:hover {
            transform: scale(1.03);
        }

        .gallery-item img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            display: block;
        }

        .gallery-item .overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.7));
            padding: 20px;
            color: white;
            font-size: 1.1rem;
            font-weight: 600;
        }

        .tips-section {
            background: linear-gradient(135deg, #dcfce7, #f0fdf4);
            padding: 50px 20px;
            margin-bottom: 0;
        }

        .tips-container {
            max-width: 700px;
            margin: 0 auto;
        }

        .tip-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            margin-bottom: 25px;
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.04);
            transition: transform 0.3s ease;
        }

        .tip-item:hover {
            transform: translateX(-5px);
        }

        .tip-num {
            background: linear-gradient(135deg, #16a34a, #22c55e);
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1.1rem;
            flex-shrink: 0;
        }

        .tip-text {
            font-size: 1.05rem;
            line-height: 1.8;
            color: #444;
            padding-top: 8px;
        }

        footer {
            background: #166534;
            color: white;
            text-align: center;
            padding: 30px 20px;
            font-size: 0.95rem;
        }

        footer .emoji-row {
            font-size: 1.8rem;
            margin-bottom: 10px;
            letter-spacing: 5px;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 2rem;
            }
            .intro h2, .section-title {
                font-size: 1.5rem;
            }
            .gallery-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>🥦 أهمية الخضار والفواكه 🍎</h1>
        <p>غذاؤك هو دواؤك — اهتم بصحتك من طبقك</p>
    </header>

    <div class="hero-section">
        <img class="hero-img" src="https://image.qwenlm.ai/public_source/951e978d-fd89-4f90-9161-72fc4217d566/10069b51a-de89-4749-b512-57f99459df94.png" alt="خضار وفواكه طازجة">
    </div>

    <div class="intro">
        <h2>ليهم الخضار والفواكه مهمة؟</h2>
        <p>
            الخضار والفواكه هما أساس الأكل الصحي. مليانين فيتامينات ومعادن وألياف بتساعد جسمك يشتغل صح وبتحميك من أمراض كتير. 
            أكل ٥ حصص في اليوم بيخلّيك نشيط وصحي ومركزك أحسن.
        </p>
    </div>

    <h2 class="section-title">فوائد الأكل الصحي</h2>

    <div class="cards-grid">
        <div class="card">
            <span class="card-icon"></span>
            <h3>تقوية المناعة</h3>
            <p>الفواكه والخضار فيها فيتامين سي ومضادات أكسدة بتقوي جهاز المناعة وبتحمي جسمك من الأمراض.</p>
        </div>
        <div class="card">
            <span class="card-icon">🫀</span>
            <h3>صحة القلب</h3>
            <p>الألياف والبوتاسيوم في الخضار والفواكه بيساعدوا على تنظيم ضغط الدم وبيقللوا خطر أمراض القلب.</p>
        </div>
        <div class="card">
            <span class="card-icon"></span>
            <h3>طاقة ونشاط</h3>
            <p>السكريات الطبيعية في الفواكه بتديك طاقة فورية من غير ما تحس بتعب زي السكر الصناعي.</p>
        </div>
        <div class="card">
            <span class="card-icon">🧠</span>
            <h3>تحسين التركيز</h3>
            <p>المعادن والفيتامينات بتساعد المخ يشتغل بكفاءة وبتحسن الذاكرة والتركيز في الشغل والدراسة.</p>
        </div>
        <div class="card">
            <span class="card-icon"></span>
            <h3>عظام وأسنان قوية</h3>
            <p>الكالسيوم والمغنيسيوم في الخضار بيساعدوا على تقوية العظام والأسنان وبيمنعوا هشاشة العظام.</p>
        </div>
        <div class="card">
            <span class="card-icon">✨</span>
            <h3>بشرة صافية</h3>
            <p>فيتامين أ وفيتامين سي بيساعدوا على نضارة البشرة وبيحموها من التجاعيد وعلامات تقدم السن.</p>
        </div>
    </div>

    <div class="gallery-section">
        <h2 class="section-title">تعالى شوف الجمال الطبيعي</h2>
        <div class="gallery-grid">
            <div class="gallery-item">
                <img src="https://image.qwenlm.ai/public_source/951e978d-fd89-4f90-9161-72fc4217d566/137f5e2ca-f9d2-470c-b71c-19d668984f97.png" alt="خضار طازج">
                <div class="overlay">🥕 خضار طازج كل يوم</div>
            </div>
            <div class="gallery-item">
                <img src="https://image.qwenlm.ai/public_source/951e978d-fd89-4f90-9161-72fc4217d566/18ffc9cb6-5850-4065-9155-83b4fe858ce8.png" alt="فواكه طازجة">
                <div class="overlay">🍓 فواكه طبيعية ومليانة فيتامينات</div>
            </div>
        </div>
    </div>

    <div class="tips-section">
        <div class="tips-container">
            <h2 class="section-title">نصائح بسيطة لأكل أكتر خضار وفاكهة</h2>
            
            <div class="tip-item">
                <div class="tip-num"></div>
                <div class="tip-text">ابدأ يومك بتفاحة أو موزة بدل السكريات — فطورك هيكون أحسن بكتير!</div>
            </div>
            <div class="tip-item">
                <div class="tip-num"></div>
                <div class="tip-text">حط سلطة مع كل أكلة، حتى لو صغيرة. الخضار النيء أحسن حاجة لجسمك.</div>
            </div>
            <div class="tip-item">
                <div class="tip-num">٣</div>
                <div class="tip-text">استبدل الأكل السريع بعصير فواكه طازج أو خضار مقطعة — هيكون أسهل مما تتخيل!</div>
            </div>
            <div class="tip-item">
                <div class="tip-num">٤</div>
                <div class="tip-text">حاول تجرب خضار وفاكهة جديدة كل أسبوع — التنوع بيخلّيك مبسوط وصحتك أحسن.</div>
            </div>
            <div class="tip-item">
                <div class="tip-num">٥</div>
                <div class="tip-text">اشرب مية كتير جنب الأكل الصحي — المية بتساعد الجسم يستفيد أكتر من الفيتامينات.</div>
            </div>
        </div>
    </div>

    <footer>
        <div class="emoji-row">🥦🥕🍎🍊🍇🥒🍌</div>
        <p>كُل خضار وفاكهة — جسمك هيحبك ❤️</p>
    </footer>

</body>
</html>
