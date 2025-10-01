<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta name="google-site-verification" content="waip8KxqN7IZb5SBqa1caPWR20S0cX0OQYICZxlsqCY" />
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>إيوان الحكمة — خطوتك الأولى نحو التغيير</title>
  <style>
    body {
      margin: 0;
      font-family: "Cairo", sans-serif;
      background: #f9f9f9;
      color: #333;
      line-height: 1.6;
    }

    /* الهيدر */
    header {
      background: #6EC1E4;
      color: white;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    header h1 { margin:0; font-size:1.8rem; }
    header p { margin:0; font-size:0.9rem; opacity:0.9; }
    nav a { margin:0 10px; text-decoration:none; color:white; font-weight:bold; }
    nav a:hover { text-decoration: underline; }

    /* البانر */
    .banner {
      background: linear-gradient(rgba(110,193,228,0.8), rgba(126,217,87,0.8)), 
                  url('https://picsum.photos/1200/400?blur=2') center/cover;
      color: white;
      text-align: center;
      padding: 100px 20px;
    }
    .banner h2 { font-size:2.5rem; margin-bottom: 10px; }
    .banner p { font-size:1.3rem; }

    /* مقالات */
    .cards-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
      gap: 20px;
      max-width: 1200px;
      margin: 0 auto;
      padding: 50px 20px;
    }
    .card {
      background: white;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 8px 16px rgba(0,0,0,0.15);
    }
    .card .icon { font-size:2rem; margin-bottom:10px; }
    .card h3 { margin:10px 0; font-size:1.2rem; color:#333; }
    .card p { font-size:0.95rem; color:#555; line-height:1.5; }
    .card .btn {
      display:inline-block;
      margin-top:15px;
      padding:8px 16px;
      background:#6EC1E4;
      color:white;
      text-decoration:none;
      border-radius:6px;
      font-weight:bold;
    }
    .card .btn:hover { background:#57a6c4; }

    /* النصائح */
    #tips {
      padding:50px 20px;
      background:#fff;
    }
    #tips h2 {
      text-align:center;
      font-size:2rem;
      margin-bottom:30px;
    }
    .tips-container {
      display:flex;
      flex-wrap:wrap;
      justify-content:center;
      gap:15px;
      max-width:900px;
      margin:0 auto;
    }
    .tip-card {
      background:#6EC1E4;
      color:white;
      padding:20px;
      border-radius:12px;
      font-size:1.1rem;
      flex:1 1 250px;
      text-align:center;
      box-shadow:0 4px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s;
      position: relative;
    }
    .tip-card::before {
      content: "💡";
      position: absolute;
      top:10px;
      left:10px;
      font-size:1.5rem;
    }
    .tip-card:hover { transform: translateY(-5px); }

    /* روابط داخلية */
    section { scroll-margin-top: 80px; }
  </style>
</head>
<body>

  <!-- الهيدر -->
  <header>
    <div>
      <h1>إيوان الحكمة</h1>
      <p>خطوة صغيرة اليوم.. حكمة تُغيّر الغد</p>
    </div>
    <nav>
      <a href="#articles">المقالات</a>
      <a href="#tips">النصائح</a>
      <a href="#videos">الفيديوهات</a>
      <a href="#stories">القصص</a>
      <a href="#tests">الاختبارات</a>
      <a href="#about">من نحن</a>
      <a href="#contact">اتصل بنا</a>
    </nav>
  </header>

  <!-- البانر -->
  <section class="banner">
    <h2>مرحبًا بك في إيوان الحكمة</h2>
    <p>خطوة صغيرة اليوم قد تغيّر حياتك غدًا.</p>
  </section>

  <!-- مقالات -->
  <section id="articles">
    <h2 style="text-align:center; font-size:2rem; margin-bottom:30px;">📝 مقالاتنا</h2>
    <div class="cards-container">
      <!-- المقالات كما هي -->
      <div class="card">
        <div class="icon">⏰</div>
        <h3>إدارة الوقت</h3>
        <p>إدارة الوقت هو سر النجاح. خطط يومك، حدّد أولوياتك، وخصص وقتًا للراحة. خطوات بسيطة يوميًا تجعل يومك أكثر إنتاجية وتقلّل التوتر. التنظيم المستمر أهم من الكمال، والدقائق الصغيرة من التخطيط توفر ساعات من الفوضى لاحقًا.</p>
        <a href="article-time.html" class="btn">اقرأ المزيد</a>
      </div>
      <div class="card">
        <div class="icon">⭐</div>
        <h3>الثقة بالنفس</h3>
        <p>الثقة بالنفس تُبنى بالممارسة اليومية. احتفل بإنجازاتك الصغيرة، لا تقارن نفسك بالآخرين، وتعلم من أخطائك. مع الوقت ستصبح أكثر قدرة على مواجهة التحديات والثقة بخياراتك.</p>
        <a href="article-confidence.html" class="btn">اقرأ المزيد</a>
      </div>
      <div class="card">
        <div class="icon">🎯</div>
        <h3>تحديد الأهداف</h3>
        <p>حوّلي أحلامك لأهداف واضحة. اكتبيها، قسّميها لخطوات صغيرة، وحددي مواعيد نهائية. كل خطوة صغيرة اليوم تقربك من رؤيتك المستقبلية وتمنحك دافعًا للاستمرار.</p>
        <a href="article-goals.html" class="btn">اقرأ المزيد</a>
      </div>
      <div class="card">
        <div class="icon">💬</div>
        <h3>مهارات التواصل</h3>
        <p>التواصل الفعّال يشمل الكلام، الاستماع، ولغة الجسد. تدربي على الحديث أمام مجموعات صغيرة، وتعلمي التعبير عن أفكارك بوضوح. مهاراتك ستقوي علاقاتك الشخصية والدراسية.</p>
        <a href="article-communication.html" class="btn">اقرأ المزيد</a>
      </div>
    </div>
  </section>

  <!-- النصائح -->
  <section id="tips">
    <h2>💡 النصائح اليومية</h2>
    <div class="tips-container">
      <div class="tip-card">ابدأ يومك بإنجاز واحد بسيط.</div>
      <div class="tip-card">خصّص 15 دقيقة للقراءة يوميًا.</div>
      <div class="tip-card">قوّي تركيزك بفترات عمل قصيرة (25 دقيقة) ثم استراحة.</div>
      <div class="tip-card">دوّن ثلاث أشياء أنتِ ممتنة لها قبل النوم.</div>
      <div class="tip-card">فكر في خطوة صغيرة تقربك من هدفك اليومي.</div>
    </div>
  </section>

</body>
</html>

