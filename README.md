<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>قوانين الأحماض والقواعد - كيمياء المحاليل</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --primary: #0a1628;
    --accent: #00c9a7;
    --accent2: #f7c948;
    --acid: #e74c3c;
    --base: #2980b9;
    --neutral: #8e44ad;
    --card-bg: #111e33;
    --card-border: #1e3a5f;
    --text: #e8f0fe;
    --muted: #8899bb;
    --formula-bg: #0d1f3c;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--primary);
    color: var(--text);
    min-height: 100vh;
    background-image:
      radial-gradient(ellipse at 20% 20%, rgba(0,201,167,0.08) 0%, transparent 50%),
      radial-gradient(ellipse at 80% 80%, rgba(41,128,185,0.08) 0%, transparent 50%);
  }

  header {
    background: linear-gradient(135deg, #0d1f3c 0%, #1a3a6e 100%);
    border-bottom: 3px solid var(--accent);
    padding: 2.5rem 2rem 2rem;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  header::before {
    content: '';
    position: absolute;
    top: -50%; left: -50%;
    width: 200%; height: 200%;
    background: repeating-linear-gradient(
      45deg, transparent, transparent 40px,
      rgba(0,201,167,0.03) 40px, rgba(0,201,167,0.03) 80px
    );
  }

  header h1 {
    font-family: 'Amiri', serif;
    font-size: 2.4rem;
    color: var(--accent);
    text-shadow: 0 0 30px rgba(0,201,167,0.4);
    position: relative;
    margin-bottom: 0.5rem;
  }

  header p {
    color: var(--muted);
    font-size: 1rem;
    position: relative;
  }

  .badge {
    display: inline-block;
    background: var(--accent2);
    color: #111;
    font-size: 0.75rem;
    font-weight: 700;
    padding: 0.2rem 0.8rem;
    border-radius: 20px;
    margin-top: 0.5rem;
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 2rem 1.5rem;
  }

  /* TOC */
  .toc {
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 16px;
    padding: 1.5rem 2rem;
    margin-bottom: 2.5rem;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 0.5rem;
  }

  .toc-title {
    grid-column: 1/-1;
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--accent);
    margin-bottom: 0.5rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--card-border);
  }

  .toc a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.9rem;
    padding: 0.3rem 0.5rem;
    border-radius: 6px;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .toc a:hover { background: rgba(0,201,167,0.1); color: var(--accent); }
  .toc a::before { content: '◆'; font-size: 0.5rem; color: var(--accent); }

  /* Sections */
  .section {
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 16px;
    margin-bottom: 2rem;
    overflow: hidden;
    animation: fadeUp 0.4s ease both;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .section-header {
    padding: 1.2rem 1.8rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    border-bottom: 1px solid var(--card-border);
    cursor: pointer;
    user-select: none;
  }

  .section-header .icon {
    width: 42px; height: 42px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem;
    flex-shrink: 0;
  }

  .section-header h2 {
    font-size: 1.15rem;
    font-weight: 700;
    flex: 1;
  }

  .section-header .num {
    font-size: 0.75rem;
    color: var(--muted);
    border: 1px solid var(--card-border);
    border-radius: 20px;
    padding: 0.1rem 0.6rem;
  }

  .s1 .icon { background: rgba(231,76,60,0.15); color: var(--acid); }
  .s2 .icon { background: rgba(41,128,185,0.15); color: var(--base); }
  .s3 .icon { background: rgba(0,201,167,0.15); color: var(--accent); }
  .s4 .icon { background: rgba(247,201,72,0.15); color: var(--accent2); }
  .s5 .icon { background: rgba(142,68,173,0.15); color: var(--neutral); }
  .s6 .icon { background: rgba(39,174,96,0.15); color: #2ecc71; }

  .section-body { padding: 1.5rem 1.8rem; }

  /* Formula box */
  .formula-box {
    background: var(--formula-bg);
    border: 1px solid var(--accent);
    border-radius: 10px;
    padding: 1rem 1.5rem;
    margin: 1rem 0;
    text-align: center;
    font-family: 'Amiri', serif;
    font-size: 1.2rem;
    color: var(--accent);
    box-shadow: 0 0 20px rgba(0,201,167,0.1);
    letter-spacing: 0.03em;
    position: relative;
  }

  .formula-box .label {
    position: absolute;
    top: -10px; right: 12px;
    background: var(--accent);
    color: #000;
    font-size: 0.65rem;
    font-family: 'Cairo', sans-serif;
    font-weight: 700;
    padding: 0.1rem 0.6rem;
    border-radius: 10px;
  }

  .formula-yellow {
    border-color: var(--accent2);
    color: var(--accent2);
    box-shadow: 0 0 20px rgba(247,201,72,0.1);
  }

  .formula-yellow .label { background: var(--accent2); }

  .formula-red {
    border-color: var(--acid);
    color: var(--acid);
    box-shadow: 0 0 20px rgba(231,76,60,0.1);
  }

  .formula-blue {
    border-color: var(--base);
    color: #6ab4f5;
    box-shadow: 0 0 20px rgba(41,128,185,0.1);
  }

  /* Info grid */
  .info-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
    margin: 1rem 0;
  }

  .info-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid var(--card-border);
    border-radius: 10px;
    padding: 1rem;
  }

  .info-card h4 {
    font-size: 0.85rem;
    color: var(--muted);
    margin-bottom: 0.5rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .info-card p, .info-card li {
    font-size: 0.9rem;
    line-height: 1.8;
    color: var(--text);
  }

  .info-card ul { padding-right: 1rem; }

  /* Condition box */
  .condition {
    background: rgba(247,201,72,0.07);
    border-right: 3px solid var(--accent2);
    border-radius: 6px;
    padding: 0.7rem 1rem;
    margin: 0.8rem 0;
    font-size: 0.88rem;
    color: #f0d060;
  }

  .condition strong { color: var(--accent2); }

  .tip {
    background: rgba(0,201,167,0.07);
    border-right: 3px solid var(--accent);
    border-radius: 6px;
    padding: 0.7rem 1rem;
    margin: 0.8rem 0;
    font-size: 0.88rem;
    color: #80ffe8;
  }

  /* Table */
  table {
    width: 100%;
    border-collapse: collapse;
    margin: 1rem 0;
    font-size: 0.88rem;
  }

  th {
    background: rgba(0,201,167,0.15);
    color: var(--accent);
    padding: 0.7rem 0.8rem;
    text-align: center;
    border-bottom: 2px solid var(--accent);
  }

  td {
    padding: 0.6rem 0.8rem;
    text-align: center;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }

  tr:hover td { background: rgba(255,255,255,0.03); }

  /* pH scale */
  .ph-scale {
    display: flex;
    border-radius: 10px;
    overflow: hidden;
    margin: 1rem 0;
    height: 40px;
  }

  .ph-acid {
    flex: 7;
    background: linear-gradient(to right, #c0392b, #e74c3c, #f39c12);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; font-weight: 700; color: white;
  }

  .ph-neutral {
    flex: 1;
    background: #8e44ad;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; font-weight: 700; color: white;
  }

  .ph-base {
    flex: 7;
    background: linear-gradient(to right, #3498db, #2980b9, #1a5276);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; font-weight: 700; color: white;
  }

  .ph-labels {
    display: flex;
    justify-content: space-between;
    font-size: 0.75rem;
    color: var(--muted);
    padding: 0.3rem 0.2rem;
  }

  /* Steps */
  .steps {
    counter-reset: step;
    list-style: none;
    padding: 0;
  }

  .steps li {
    position: relative;
    padding: 0.7rem 0.8rem 0.7rem 3rem;
    margin-bottom: 0.5rem;
    background: rgba(255,255,255,0.02);
    border-radius: 8px;
    font-size: 0.9rem;
    line-height: 1.7;
    counter-increment: step;
  }

  .steps li::before {
    content: counter(step);
    position: absolute;
    right: 0.8rem;
    top: 50%; transform: translateY(-50%);
    width: 26px; height: 26px;
    background: var(--accent);
    color: #000;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.75rem;
    font-weight: 700;
  }

  /* Reaction arrow */
  .reaction {
    font-family: 'Amiri', serif;
    font-size: 1.05rem;
    text-align: center;
    padding: 0.8rem;
    background: rgba(255,255,255,0.03);
    border-radius: 8px;
    margin: 0.6rem 0;
    color: #cde;
    direction: ltr;
  }

  /* Dominance diagram */
  .dominance {
    display: flex;
    border-radius: 8px;
    overflow: hidden;
    margin: 0.8rem 0;
    height: 36px;
  }

  .dom-acid {
    flex: 1;
    background: rgba(231,76,60,0.3);
    border: 1px solid rgba(231,76,60,0.5);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; color: #ff8080;
  }

  .dom-base {
    flex: 1;
    background: rgba(41,128,185,0.3);
    border: 1px solid rgba(41,128,185,0.5);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; color: #80c0ff;
  }

  .dom-sep {
    background: rgba(142,68,173,0.5);
    width: 60px;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.75rem; color: #d980ff;
  }

  p { line-height: 1.8; font-size: 0.92rem; margin-bottom: 0.5rem; }

  .tag {
    display: inline-block;
    padding: 0.1rem 0.5rem;
    border-radius: 4px;
    font-size: 0.75rem;
    font-weight: 700;
    margin-left: 0.3rem;
  }

  .tag-acid { background: rgba(231,76,60,0.2); color: #ff8080; border: 1px solid rgba(231,76,60,0.4); }
  .tag-base { background: rgba(41,128,185,0.2); color: #80c0ff; border: 1px solid rgba(41,128,185,0.4); }

  footer {
    text-align: center;
    padding: 2rem;
    color: var(--muted);
    font-size: 0.8rem;
    border-top: 1px solid var(--card-border);
    margin-top: 1rem;
  }

  @media (max-width: 600px) {
    header h1 { font-size: 1.6rem; }
    .section-body { padding: 1rem; }
    .formula-box { font-size: 1rem; }
  }
</style>
</head>
<body>

<header>
  <h1>⚗️ كيمياء الأحماض والقواعد</h1>
  <p>جميع القوانين والمفاهيم مع شرح كامل وطريقة الاستخدام</p>
  <div class="badge">Chimie 3 — EPST Annaba 2014/2015 — د. مالم</div>
</header>

<div class="container">

  <!-- TOC -->
  <div class="toc">
    <div class="toc-title">📋 فهرس المحتويات</div>
    <a href="#s1">١. التعريفات الأساسية</a>
    <a href="#s2">٢. ثوابت التوازن</a>
    <a href="#s3">٣. قوة الأحماض والقواعد - pKa</a>
    <a href="#s4">٤. معامل التفكك - قانون أوستوالد</a>
    <a href="#s5">٥. مفهوم pH والمخططات</a>
    <a href="#s6">٦. حسابات pH</a>
  </div>

  <!-- ===== SECTION 1 ===== -->
  <div class="section s1" id="s1">
    <div class="section-header">
      <div class="icon">🧪</div>
      <h2>١. التعريفات الأساسية</h2>
      <span class="num">برونستد 1923</span>
    </div>
    <div class="section-body">

      <div class="info-grid">
        <div class="info-card">
          <h4>الحمض <span class="tag-acid tag">Acide</span></h4>
          <p>نوع كيميائي قادر على <strong>إطلاق بروتون H⁺</strong> وإعطائه لنوع آخر</p>
          <div class="reaction">AH ⇄ A⁻ + H⁺</div>
        </div>
        <div class="info-card">
          <h4>القاعدة <span class="tag-base tag">Base</span></h4>
          <p>نوع كيميائي قادر على <strong>امتصاص بروتون H⁺</strong> من نوع آخر</p>
          <div class="reaction">A⁻ + H⁺ ⇄ AH</div>
        </div>
        <div class="info-card">
          <h4>الأمفولي <span class="tag tag" style="background:rgba(142,68,173,0.2);color:#d080ff;border:1px solid rgba(142,68,173,0.4)">Ampholyte</span></h4>
          <p>نوع يتصرف <strong>كحمض أو كقاعدة</strong> حسب الوسط. مثال: HS⁻ هو حمض في الثنائية HS⁻/S²⁻ وقاعدة في H₂S/HS⁻</p>
        </div>
        <div class="info-card">
          <h4>الثنائية الحمضية-القاعدية</h4>
          <p>الحمض والقاعدة المرتبطان يسميان <strong>ثنائية مترافقة</strong> وتُكتب:</p>
          <div class="reaction">Acide / Base</div>
        </div>
      </div>

      <div class="info-grid">
        <div class="info-card">
          <h4>أحادي الحمض (Monoacide)</h4>
          <p>يطلق بروتوناً واحداً فقط. مثال: CH₃COOH، HCN</p>
        </div>
        <div class="info-card">
          <h4>متعدد الحمض (Polyacide)</h4>
          <p>يطلق بروتونين أو أكثر. مثال: H₂S ⇄ 2H⁺ + S²⁻</p>
        </div>
      </div>

      <p style="margin-top:1rem"><strong>التفاعل الحمضي-القاعدي:</strong> بين ثنائيتين مترافقتين تتبادلان البروتونات:</p>
      <div class="reaction">
        Acide(1) + Base(2) ⇄ Base(1) + Acide(2)
      </div>
      <p>🔵 <strong>الماء أمفولي:</strong> ينتمي لثنائيتين: H₃O⁺/H₂O وH₂O/OH⁻</p>
      <div class="reaction">H₂O + H₂O ⇄ OH⁻ + H₃O⁺ &nbsp;&nbsp; (autoprotolyse)</div>

    </div>
  </div>

  <!-- ===== SECTION 2 ===== -->
  <div class="section s2" id="s2">
    <div class="section-header">
      <div class="icon">⚖️</div>
      <h2>٢. ثوابت التوازن</h2>
      <span class="num">Ka, Kb, Ke</span>
    </div>
    <div class="section-body">

      <h3 style="color:var(--accent);margin-bottom:0.8rem;font-size:1rem">أ) الجداء الأيوني للماء Ke</h3>
      <div class="formula-box formula-blue">
        <div class="label">قانون</div>
        Ke = [H₃O⁺] · [OH⁻] = 10⁻¹⁴ &nbsp; (عند 25°C)
      </div>
      <div class="formula-box formula-blue">
        pKe = −log Ke = 14
      </div>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">ب) ثابت الحموضة Ka</h3>
      <p>لحمض ضعيف HA يتفكك في الماء: <span dir="ltr" style="font-family:monospace">HA + H₂O ⇄ A⁻ + H₃O⁺</span></p>
      <div class="formula-box">
        <div class="label">قانون Ka</div>
        Ka = [H₃O⁺][A⁻] / [HA] &nbsp;&nbsp;&nbsp; pKa = −log Ka
      </div>
      <div class="tip">💡 <strong>طريقة الاستخدام:</strong> استخدم Ka لحساب تركيز H₃O⁺ أو لمعرفة درجة تفكك الحمض. كلما كان Ka كبيراً كان الحمض أقوى.</div>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">ج) العلاقة بين Ka وKb</h3>
      <div class="formula-box formula-yellow">
        <div class="label">علاقة أساسية</div>
        Ka × Kb = Ke &nbsp;&nbsp;&nbsp; أو: &nbsp;&nbsp;&nbsp; pKa + pKb = pKe = 14
      </div>
      <div class="tip">💡 تُستخدم لإيجاد ثابت القاعدة Kb إذا عُرف Ka أو العكس.</div>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">د) ثابت التوازن للتفاعل الحمضي-القاعدي</h3>
      <div class="formula-box">
        <div class="label">قانون K</div>
        K = Ka₁ / Ka₂ = 10^(pKa₂ − pKa₁) = 10^Δ(pKa)
      </div>
      <div class="condition">
        <strong>شرط التفاعل الكمي (التام):</strong> K > 10⁴ أي Δ(pKa) = pKa₂ − pKa₁ > 4
      </div>

    </div>
  </div>

  <!-- ===== SECTION 3 ===== -->
  <div class="section s3" id="s3">
    <div class="section-header">
      <div class="icon">📊</div>
      <h2>٣. قوة الأحماض والقواعد — مفهوم pKa</h2>
      <span class="num">سلم pKa</span>
    </div>
    <div class="section-body">

      <div class="info-grid">
        <div class="info-card">
          <h4>🔴 قوة الحمض</h4>
          <p>كلما زادت سهولة إطلاق H⁺ كان الحمض أقوى</p>
          <div style="margin-top:0.5rem;padding:0.5rem;background:rgba(231,76,60,0.1);border-radius:6px;text-align:center;font-size:0.85rem">
            حموضة متزايدة ⟺ Ka↑ ؛ pKa↓
          </div>
        </div>
        <div class="info-card">
          <h4>🔵 قوة القاعدة</h4>
          <p>كلما زادت سهولة امتصاص H⁺ كانت القاعدة أقوى</p>
          <div style="margin-top:0.5rem;padding:0.5rem;background:rgba(41,128,185,0.1);border-radius:6px;text-align:center;font-size:0.85rem">
            قاعدية متزايدة ⟺ Ka↓ ؛ pKa↑
          </div>
        </div>
      </div>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">سلم pKa وتصنيف الأحماض</h3>
      <table>
        <tr>
          <th>النوع</th>
          <th>pKa</th>
          <th>مثال</th>
          <th>الخاصية</th>
        </tr>
        <tr>
          <td style="color:#ff8080">حمض قوي</td>
          <td>0 &lt; pKa</td>
          <td>HCl، H₂SO₄</td>
          <td>تفكك كامل — قاعدة مهملة</td>
        </tr>
        <tr>
          <td style="color:#ffcc80">حمض ضعيف</td>
          <td>0 — 14</td>
          <td>CH₃COOH (pKa=4.8)</td>
          <td>تفكك جزئي</td>
        </tr>
        <tr>
          <td style="color:#80c0ff">حمض لامبالٍ</td>
          <td>pKa &gt; 14</td>
          <td>H₂ ، CH₄</td>
          <td>قاعدة قوية</td>
        </tr>
      </table>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">قاعدة التفاعل التلقائي</h3>
      <p>التفاعل يحدث تلقائياً بين:</p>
      <div class="formula-box formula-yellow">
        <div class="label">قاعدة</div>
        الحمض الأقوى (pKa أصغر) + القاعدة الأقوى (pKa أكبر) → تفاعل تلقائي
      </div>
      <div class="condition">
        <strong>مثال تطبيقي:</strong> NH₄⁺/NH₃ (pKa=9.2) مع CH₃COOH/CH₃COO⁻ (pKa=4.8)<br>
        K = 10^(9.2−4.8) = 10^4.4 > 10⁴ → التفاعل كمي (تام) في الاتجاه ١
      </div>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">تأثير التسوية (Nivellement)</h3>
      <div class="info-grid">
        <div class="info-card">
          <h4>أقوى حمض في الماء</h4>
          <p style="text-align:center;font-size:1.1rem;color:#ff8080;margin-top:0.5rem">H₃O⁺</p>
          <p>الأحماض الأقوى تُسوَّى لقوة H₃O⁺</p>
        </div>
        <div class="info-card">
          <h4>أقوى قاعدة في الماء</h4>
          <p style="text-align:center;font-size:1.1rem;color:#80c0ff;margin-top:0.5rem">OH⁻</p>
          <p>القواعد الأقوى تُسوَّى لقوة OH⁻</p>
        </div>
      </div>

    </div>
  </div>

  <!-- ===== SECTION 4 ===== -->
  <div class="section s4" id="s4">
    <div class="section-header">
      <div class="icon">🔬</div>
      <h2>٤. معامل التفكك — قانون أوستوالد</h2>
      <span class="num">Ostwald</span>
    </div>
    <div class="section-body">

      <h3 style="color:var(--accent);margin-bottom:0.8rem;font-size:1rem">تعريف معامل التفكك α</h3>
      <div class="formula-box">
        <div class="label">تعريف</div>
        α = كمية الحمض المتفكك / الكمية الابتدائية = [A⁻] / C₀
      </div>
      <p>حيث <strong>0 ≤ α ≤ 1</strong> : إذا كان α قريباً من 1 فالحمض قوي، وإذا كان قريباً من 0 فهو ضعيف جداً</p>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">قانون التخفيف لأوستوالد</h3>
      <div class="formula-box formula-yellow">
        <div class="label">قانون أوستوالد</div>
        Ka = C₀ · α² / (1 − α) &nbsp;&nbsp; أي &nbsp;&nbsp; α² / (1−α) = Ka / C₀
      </div>
      <div class="tip">💡 <strong>التخفيف يزيد التفكك:</strong> كلما قلّت C₀ زاد α. إذا C₀ ↓ ⟹ α ↑</div>

      <h3 style="color:var(--accent);margin:1.2rem 0 0.8rem;font-size:1rem">مثال: حمض الإيثانويك (pKa = 4.8)</h3>
      <table>
        <tr>
          <th>C₀ (mol/L)</th>
          <th>10⁻¹</th>
          <th>10⁻²</th>
          <th>10⁻³</th>
          <th>10⁻⁴</th>
        </tr>
        <tr>
          <td>α (%)</td>
          <td>1.3</td>
          <td>4.0</td>
          <td>11.8</td>
          <td>32.7</td>
        </tr>
      </table>

    </div>
  </div>

  <!-- ===== SECTION 5 ===== -->
  <div class="section s5" id="s5">
    <div class="section-header">
      <div class="icon">🎯</div>
      <h2>٥. مفهوم pH والمخططات</h2>
      <span class="num">Henderson-Hasselbalch</span>
    </div>
    <div class="section-body">

      <h3 style="color:var(--accent);margin-bottom:0.8rem;font-size:1rem">تعريف pH</h3>
      <div class="formula-box">
        <div class="label">تعريف</div>
 
