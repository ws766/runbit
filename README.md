# runbit
RunBit: Created for educational purposes and data analysis.<!doctype html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="ภาษาโปรแกรมรันบิต ใช้ประตูลอจิกต่อวงจรคอมพิวเตอร์ด้วยโค้ด พร้อมตัวอย่างตัวบวก 4 บิตและคำสั่งทั้งหมด">
<title>Runbit</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Thai:wght@400;500;700&family=JetBrains+Mono:wght@400;700&display=swap">
<style>
/* Layout: เอกสารยาวคอลัมน์เดียว เหมือนแผ่นกระดาษกราฟ หัวข้อมีหมายเลขตามลำดับการเรียนรู้จริง ตัวเน้นคือสีแดงเรดสโตน = สัญญาณ "จริง" */
:root {
  --bg: #eef1f4;
  --surface: #ffffff;
  --code-bg: #e2e7ec;
  --fg: #14202b;
  --muted: #55636f;
  --line: #c9d1d9;
  --accent: #c12a22;
  --accent-ink: #ffffff;
  --off: #9aa6b1;
  --font-body: "IBM Plex Sans Thai", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "JetBrains Mono", "IBM Plex Sans Thai", ui-monospace, Menlo, Consolas, monospace;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0f1419; --surface: #171e26; --code-bg: #1d2630; --fg: #e5eaef; --muted: #98a6b3;
    --line: #2b3641; --accent: #ff5a4d; --accent-ink: #1a0504; --off: #5d6b78; color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #0f1419; --surface: #171e26; --code-bg: #1d2630; --fg: #e5eaef; --muted: #98a6b3;
  --line: #2b3641; --accent: #ff5a4d; --accent-ink: #1a0504; --off: #5d6b78; color-scheme: dark;
}
* { box-sizing: border-box; }
[hidden] { display: none !important; }
body {
  margin: 0;
  background: var(--bg); color: var(--fg);
  font-family: var(--font-body); font-size: 16px; line-height: 1.7;
  padding-block: 0;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
  background-image: linear-gradient(var(--line) 1px, transparent 1px), linear-gradient(90deg, var(--line) 1px, transparent 1px);
  background-size: 32px 32px; background-position: -1px -1px;
}
.wrap { max-width: 860px; margin: 0 auto; }
header.top { padding-block: 28px 8px; display: flex; justify-content: space-between; align-items: baseline; gap: 12px; flex-wrap: wrap; }
.mark { font-family: var(--font-mono); font-weight: 700; letter-spacing: -.02em; }
.mark b { color: var(--accent); }
nav { display: flex; gap: 6px 18px; flex-wrap: wrap; font-size: 14px; }
nav a { color: var(--muted); text-decoration: none; padding: 2px 0; border-bottom: 1px solid transparent; }
nav a:hover, nav a:focus-visible { color: var(--fg); border-bottom-color: var(--accent); outline: none; }
.hero { padding-block: 56px 40px; }
.hero h1 { font-family: var(--font-mono); font-size: clamp(3rem, 12vw, 6.5rem); line-height: 1; letter-spacing: -.05em; margin: 0 0 20px; font-weight: 700; }
.hero h1 span { color: var(--accent); }
.lead { font-size: clamp(1.15rem, 3.4vw, 1.5rem); line-height: 1.5; max-width: 34em; margin: 0 0 28px; text-wrap: balance; }
.demo { max-width: 520px; }
section { padding-block: 36px; border-top: 1px solid var(--line); background: var(--bg); }
.hero { background: var(--bg); }
h2 { font-size: 1.6rem; line-height: 1.3; margin: 0 0 6px; text-wrap: balance; }
h2 small { font-family: var(--font-mono); font-size: .8rem; color: var(--accent); display: block; letter-spacing: .08em; margin-bottom: 6px; font-weight: 400; }
p { margin: 0 0 14px; max-width: 42em; }
.muted { color: var(--muted); }
code { font-family: var(--font-mono); font-size: .92em; background: var(--code-bg); padding: 1px 6px; border-radius: 4px; }
pre { margin: 0; font-family: var(--font-mono); font-size: 14px; line-height: 1.65; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; padding: 14px 16px; overflow-x: auto; }
pre code { background: none; padding: 0; font-size: inherit; }
.out { background: var(--code-bg); border-top: 0; border-radius: 0 0 6px 6px; margin-top: -1px; color: var(--muted); position: relative; padding-top: 12px; }
.out::before { content: "ผลลัพธ์"; display: block; font-family: var(--font-body); font-size: 12px; letter-spacing: .08em; color: var(--accent); margin-bottom: 4px; }
.code + .out { border-radius: 0 0 6px 6px; }
.code { border-radius: 6px 6px 0 0; }
.kw { color: var(--accent); font-weight: 700; }
.cm { color: var(--muted); }
.tblwrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 6px; background: var(--surface); }
table { border-collapse: collapse; width: 100%; font-size: 15px; }
th, td { text-align: left; padding: 9px 14px; border-bottom: 1px solid var(--line); vertical-align: top; }
tr:last-child td { border-bottom: 0; }
th { font-size: 12px; letter-spacing: .08em; color: var(--muted); font-weight: 500; background: var(--code-bg); }
td.n, th.n { text-align: center; font-family: var(--font-mono); }
.tv { display: inline-flex; align-items: center; gap: 7px; white-space: nowrap; }
.dot { width: 11px; height: 11px; border-radius: 50%; display: inline-block; flex: none; }
.dot.on { background: var(--accent); box-shadow: 0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent); }
.dot.off { border: 2px solid var(--off); }
.on-t { color: var(--accent); font-weight: 500; }
.off-t { color: var(--muted); }
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; align-items: start; }
.two > * { min-width: 0; }
@media (max-width: 680px) { .two { grid-template-columns: 1fr; } }
.cmd td:first-child { font-family: var(--font-mono); white-space: nowrap; font-weight: 700; }
.cmd td:nth-child(3) { font-family: var(--font-mono); font-size: 13.5px; color: var(--muted); }
.cmd td { min-width: 0; }
button { font: inherit; font-size: 14px; background: var(--accent); color: var(--accent-ink); border: 0; padding: 9px 16px; border-radius: 6px; cursor: pointer; font-weight: 500; }
button:hover { filter: brightness(1.08); }
button:focus-visible, summary:focus-visible { outline: 2px solid var(--fg); outline-offset: 2px; }
details { margin-top: 16px; }
summary { cursor: pointer; color: var(--muted); font-size: 14px; }
details pre { margin-top: 10px; max-height: 420px; overflow: auto; font-size: 12.5px; }
.note { border-left: 3px solid var(--accent); padding: 4px 0 4px 14px; margin-top: 18px; max-width: 42em; }
footer { padding-block: 36px 56px; border-top: 1px solid var(--line); color: var(--muted); font-size: 14px; background: var(--bg); }
.by { font-family: var(--font-mono); font-size: 13px; color: var(--muted); margin: -12px 0 24px; }
h3 { font-size: 1.1rem; margin: 0 0 10px; }
.lh { margin-top: 32px; }
.account { margin: 14px 0 20px; max-width: 42em; }
.who { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.who img { width: 28px; height: 28px; border-radius: 50%; }
.form { display: grid; gap: 8px; max-width: 640px; margin: 8px 0 0; padding: 18px; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
.form label, legend { font-size: 14px; color: var(--muted); }
input:not([type="radio"]), textarea { font: inherit; background: var(--bg); color: var(--fg); border: 1px solid var(--line); border-radius: 6px; padding: 9px 12px; width: 100%; min-width: 0; }
#pcode { font-family: var(--font-mono); font-size: 14px; }
input:focus-visible, textarea:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }
fieldset { border: 0; padding: 0; margin: 0; display: flex; gap: 18px; flex-wrap: wrap; align-items: center; }
.radio { display: inline-flex; gap: 6px; color: var(--fg) !important; font-size: 15px !important; }
.row { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; }
button:disabled { opacity: .6; cursor: default; }
button.ghost { background: transparent; color: var(--muted); border: 1px solid var(--line); padding: 3px 10px; font-size: 13px; }
.prow { padding: 14px 0; border-bottom: 1px solid var(--line); }
.prow:first-child { border-top: 1px solid var(--line); }
.ptitle { font-weight: 700; font-size: 1.05rem; color: var(--fg); text-decoration: none; border-bottom: 2px solid var(--accent); overflow-wrap: anywhere; }
.meta { font-size: 13px; color: var(--muted); margin: 6px 0 0; }
.pdesc { margin: 6px 0 0; overflow-wrap: anywhere; }
.post { padding: 14px 0; border-bottom: 1px solid var(--line); }
.post:first-child { border-top: 1px solid var(--line); }
.post .top { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; font-size: 13px; color: var(--muted); }
.post .top b { color: var(--fg); }
.post p { margin: 8px 0 0; white-space: pre-wrap; overflow-wrap: anywhere; }
.chip { font-size: 12px; padding: 1px 9px; border-radius: 99px; border: 1px solid var(--accent); color: var(--accent); }
.chip.problem { background: var(--accent); color: var(--accent-ink); }
.back { color: var(--muted); text-decoration: none; font-size: 14px; }
.back:hover, .back:focus-visible { color: var(--fg); }
#pvhead h2 { margin: 14px 0 4px; overflow-wrap: anywhere; }
#pvhead pre { margin-top: 14px; }
@media (prefers-reduced-motion: no-preference) { nav a { transition: border-color .15s, color .15s; } }
</style>
</head>
<body>

<div class="wrap">
<header class="top">
  <div class="mark">Run<b>bit</b></div>
  <nav aria-label="เมนู">
    <a href="#gates">ประตูลอจิก</a>
    <a href="#adder">ตัวบวก 4 บิต</a>
    <a href="#lists">Mr และ [X.0]</a>
    <a href="#commands">คำสั่งทั้งหมด</a>
    <a href="#run">วิธีรัน</a>
  </nav>
</header>

<div id="docview">
<div class="hero">
  <h1>Run<span>bit</span></h1>
  <p class="lead">ภาษาโปรแกรมที่ต่อวงจรด้วยโค้ด ใช้ประตูลอจิกต่อกันเป็นคอมพิวเตอร์ได้ ไม่ต้องวางบล็อกเรดสโตนทีละชิ้น</p>
  <p class="by">ออกแบบโดย ปวริศ มากระจันทร์</p>
  <div class="demo">
    <pre class="code"><code><span class="kw">Dy</span>(<span class="kw">AND</span>(1, 1), <span class="kw">AND</span>(1, 0));</code></pre>
    <pre class="out"><code>จริง เท็จ</code></pre>
  </div>
</div>

<section id="gates">
  <h2><small>01</small>ประตูลอจิก</h2>
  <p>รันบิตมีประตูพื้นฐานครบ ค่า 1 คือมีสัญญาณ แสดงผลเป็น <b class="on-t">จริง</b> ค่า 0 คือไม่มีสัญญาณ แสดงผลเป็น <b class="off-t">เท็จ</b> เหมือนไฟเรดสโตนที่ติดหรือดับ</p>
  <div class="two">
    <div class="tblwrap">
      <table>
        <thead><tr><th class="n">A</th><th class="n">B</th><th>AND</th><th>OR</th><th>XOR</th></tr></thead>
        <tbody>
          <tr><td class="n">0</td><td class="n">0</td><td><span class="tv"><i class="dot off"></i><span class="off-t">เท็จ</span></span></td><td><span class="tv"><i class="dot off"></i><span class="off-t">เท็จ</span></span></td><td><span class="tv"><i class="dot off"></i><span class="off-t">เท็จ</span></span></td></tr>
          <tr><td class="n">0</td><td class="n">1</td><td><span class="tv"><i class="dot off"></i><span class="off-t">เท็จ</span></span></td><td><span class="tv"><i class="dot on"></i><span class="on-t">จริง</span></span></td><td><span class="tv"><i class="dot on"></i><span class="on-t">จริง</span></span></td></tr>
          <tr><td class="n">1</td><td class="n">0</td><td><span class="tv"><i class="dot off"></i><span class="off-t">เท็จ</span></span></td><td><span class="tv"><i class="dot on"></i><span class="on-t">จริง</span></span></td><td><span class="tv"><i class="dot on"></i><span class="on-t">จริง</span></span></td></tr>
          <tr><td class="n">1</td><td class="n">1</td><td><span class="tv"><i class="dot on"></i><span class="on-t">จริง</span></span></td><td><span class="tv"><i class="dot on"></i><span class="on-t">จริง</span></span></td><td><span class="tv"><i class="dot off"></i><span class="off-t">เท็จ</span></span></td></tr>
        </tbody>
      </table>
    </div>
    <div>
      <p><b>AND</b> จริงเมื่อไฟมาครบทุกทาง<br><b>OR</b> จริงเมื่อมีไฟอย่างน้อยหนึ่งทาง<br><b>XOR</b> จริงเมื่อสองค่าต่างกัน<br><b>NOT</b> กลับค่า: NOT(0) ได้ <b class="on-t">จริง</b> และ NOT(1) ได้ <b class="off-t">เท็จ</b> เหมือนคบเพลิงเรดสโตน</p>
      <pre class="code"><code><span class="kw">Dy</span>(<span class="kw">OR</span>(1, 0), <span class="kw">XOR</span>(1, 1), <span class="kw">NOT</span>(0));</code></pre>
      <pre class="out"><code>จริง เท็จ จริง</code></pre>
    </div>
  </div>
</section>

<section id="adder">
  <h2><small>02</small>ตัวบวก 4 บิต</h2>
  <p>วงจรบวกหนึ่งบิตเขียนครั้งเดียวด้วย <code>Def</code> แล้วเรียกใช้สี่ครั้ง ส่งตัวทดต่อกันเหมือนต่อวงจรจริง รับเลข 0 ถึง 15 และเตือนเมื่อผลเกินสี่บิต</p>
  <pre class="code"><code><span class="cm"># เครื่องบวก 4 บิต (ใส่เลข 0 ถึง 15)</span>
<span class="kw">Def</span> FullAdder (A, B, C) {
    S = <span class="kw">XOR</span>(A, B, C);
    Co = <span class="kw">OR</span>(<span class="kw">AND</span>(A, B), <span class="kw">AND</span>(C, <span class="kw">XOR</span>(A, B)));
    <span class="kw">Ret</span> (<span class="kw">Bit</span>(S), <span class="kw">Bit</span>(Co));
}

N1 = <span class="kw">Ipt</span>("เลขตัวแรก (0-15): ");
N2 = <span class="kw">Ipt</span>("เลขตัวที่สอง (0-15): ");

X3, X2, X1, X0 = <span class="kw">Bits</span>(<span class="kw">Dty</span>(N1), 4);
Y3, Y2, Y1, Y0 = <span class="kw">Bits</span>(<span class="kw">Dty</span>(N2), 4);

S0, C0 = FullAdder(X0, Y0, 0);
S1, C1 = FullAdder(X1, Y1, C0);
S2, C2 = FullAdder(X2, Y2, C1);
S3, C3 = FullAdder(X3, Y3, C2);

<span class="kw">Dy</span>(N1, "+", N2, "=", <span class="kw">BtD</span>(C3 + "" + S3 + S2 + S1 + S0));
<span class="kw">Dy</span>("ฐานสอง:", C3, S3, S2, S1, S0);
<span class="kw">If</span> (C3 = 1) { <span class="kw">Dy</span>("ตัวทดล้น! ผลเกิน 4 บิต"); }</code></pre>
  <pre class="out"><code>เลขตัวแรก (0-15): 9
เลขตัวที่สอง (0-15): 6
9 + 6 = 15
ฐานสอง: 0 1 1 1 1</code></pre>
  <p class="muted" style="margin-top:14px">อยากได้แปดบิต เพิ่ม FullAdder อีกสี่ตัว และเปลี่ยน <code>Bits(..., 4)</code> เป็น <code>Bits(..., 8)</code></p>
</section>

<section id="lists">
  <h2><small>03</small>Mr และ [X.0]</h2>
  <p><code>Mr</code> รวบรวมตัวเลขและตัวอักษรเป็นชุด เขียนช่วงด้วย <code>1-10</code> ได้ ส่วน <code>[X.0]</code> ดึงค่าตามตำแหน่ง นับจาก 0 จุดต้องติดกับชื่อตัวแปร</p>
  <pre class="code"><code>L = <span class="kw">Mr</span>(1-10);
<span class="kw">Dy</span>([L.0], [L.9]);

M = <span class="kw">Mr</span>(7, "ก", "hi");
<span class="kw">Dy</span>([M.1]);</code></pre>
  <pre class="out"><code>1 10
ก</code></pre>
  <div class="note"><p class="muted" style="margin:0">เลขตรงๆ สองตัวคั่นด้วย <code>-</code> ถือเป็นช่วง เช่น <code>Mr(5-1)</code> ได้ 5 4 3 2 1 แต่ถ้าเขียนด้วยตัวแปร เช่น <code>Mr(A-B)</code> จะลบกันตามปกติ</p></div>
</section>

<section id="commands">
  <h2><small>04</small>คำสั่งทั้งหมด</h2>
  <p>ทุกคำสั่งปิดท้ายด้วย <code>;</code> ตัวพิมพ์เล็กหรือใหญ่ใช้ได้เหมือนกัน ข้อความอยู่ในเครื่องหมายคำพูด และ <code>#</code> ใช้เขียนคอมเมนต์</p>
  <div class="tblwrap">
    <table class="cmd">
      <thead><tr><th>คำสั่ง</th><th>ทำอะไร</th><th>ตัวอย่าง</th></tr></thead>
      <tbody>
        <tr><td>Dy</td><td>แสดงผล</td><td>Dy("A คือ", A);</td></tr>
        <tr><td>Ipt</td><td>รับค่าจากผู้ใช้</td><td>A = Ipt("ชื่อ: ");</td></tr>
        <tr><td>Dty</td><td>เลขฐานสิบเป็นฐานสอง</td><td>Dty(10) → 1010</td></tr>
        <tr><td>BtD</td><td>เลขฐานสองเป็นฐานสิบ</td><td>BtD("1010") → 10</td></tr>
        <tr><td>Bits</td><td>แยกเป็นชุดบิต</td><td>Bits("0101") → 0 1 0 1</td></tr>
        <tr><td>Bit</td><td>ดึงบิตที่ i นับจากขวา เริ่มที่ 0</td><td>Bit("0101", 0) → 1</td></tr>
        <tr><td>Cr</td><td>เช็กว่าเป็นข้อความหรือไม่</td><td>Cr("a") → จริง</td></tr>
        <tr><td>AND OR XOR</td><td>ประตูลอจิกสองทางขึ้นไป</td><td>AND(A, B)</td></tr>
        <tr><td>NOT</td><td>กลับค่า</td><td>NOT(0) → จริง</td></tr>
        <tr><td>If Else</td><td>เลือกทำตามเงื่อนไข</td><td>If (A = 1) { ... } Else { ... }</td></tr>
        <tr><td>Loop</td><td>ทำซ้ำ n รอบ ตัว _ คือเลขรอบ เริ่มที่ 1</td><td>Loop (3) { Dy(_); }</td></tr>
        <tr><td>Def Ret</td><td>สร้างชุดคำสั่งของตัวเอง ส่งค่ากลับได้หลายค่า</td><td>Def Double (N) { Ret (N * 2); }</td></tr>
        <tr><td>Mr</td><td>รวบรวมเป็นชุด</td><td>Mr(1-10), Mr(7, "ก")</td></tr>
        <tr><td>[X.0]</td><td>ดึงค่าตามตำแหน่งจากชุด</td><td>[L.0]</td></tr>
        <tr><td>= ≠</td><td>เท่ากับ และไม่เท่ากับ (เขียน =X ก็ได้)</td><td>If (A ≠ B) { ... }</td></tr>
        <tr><td>จริง เท็จ</td><td>ค่าตรรกะ เป็นคำสงวน</td><td>Dy(จริง);</td></tr>
      </tbody>
    </table>
  </div>
  <p class="muted" style="margin-top:14px">ข้อความเตือนข้อผิดพลาดเป็นภาษาไทย และชี้ตำแหน่งที่พลาดให้ เช่น ลืม <code>;</code> ท้ายบรรทัด</p>
</section>

<section id="run">
  <h2><small>05</small>วิธีรัน</h2>
  <p>รันบิตเป็นไฟล์ Python ไฟล์เดียว ไม่ต้องติดตั้งอะไรเพิ่ม มี Python 3 ก็ใช้ได้เลย คัดลอกตัวแปลภาษาไปบันทึกเป็น <code>runbit.py</code> แล้วรันได้สามแบบ</p>
  <pre class="code"><code>python3 runbit.py                       <span class="cm"># โหมดพิมพ์ทีละบรรทัด</span>
python3 runbit.py โปรแกรม.rbt            <span class="cm"># รันจากไฟล์</span>
python3 runbit.py -c "Dy(1+1);"          <span class="cm"># รันโค้ดตรงๆ</span></code></pre>
  <p style="margin-top:18px"><button type="button" id="copy">คัดลอกตัวแปลภาษา</button> <span id="copymsg" class="muted" role="status"></span></p>
  <details>
    <summary>ดูโค้ดตัวแปลภาษาทั้งหมด</summary>
    <pre id="src"><code>#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Runbit - ภาษาโปรแกรมมิ่งที่เน้นความกระชับ (Interpreter ไฟล์เดียว)

วิธีใช้:
    python3 runbit.py                 เข้าโหมด REPL (พิมพ์ทีละบรรทัด)
    python3 runbit.py โปรแกรม.rbt     รันจากไฟล์
    python3 runbit.py -c "Dy(1+1);"   รันโค้ดที่ให้มาตรง ๆ
"""
import sys
import unicodedata


# ----------------------------------------------------------------------------
# ข้อผิดพลาด
# ----------------------------------------------------------------------------
class RunbitError(Exception):
    def __init__(self, msg, line=None, col=None):
        super().__init__(msg)
        self.msg, self.line, self.col = msg, line, col


class ReturnSignal(Exception):
    """ใช้ส่งค่ากลับจาก Ret ออกจากชุดคำสั่ง Def"""
    def __init__(self, value):
        super().__init__()
        self.value = value


KEYWORDS = {'ipt', 'dy', 'btd', 'dty', 'cr', 'not', 'bit', 'bits',
            'and', 'or', 'xor', 'if', 'else', 'loop', 'def', 'ret', 'mr'}
GATES = ('and', 'or', 'xor')
FUNCS = ('ipt', 'dy', 'btd', 'dty', 'cr', 'not', 'bit', 'bits', 'mr')
TRUE_W, FALSE_W = 'จริง', 'เท็จ'
MAX_LOOP = 1_000_000


def fmt(v):
    """แปลงค่าเป็นข้อความสำหรับแสดงผล"""
    if v is None:
        return ''
    if isinstance(v, (tuple, list)):         # ชุดค่าหลายค่า (จาก Ret / Bits / Mr)
        return ' '.join(fmt(x) for x in v)
    if isinstance(v, bool):
        return TRUE_W if v else FALSE_W
    if isinstance(v, float):
        if v.is_integer() and abs(v) &lt; 1e15:
            return str(int(v))
        return format(v, '.12g')
    return str(v)


def truthy(v):
    if v is None:
        return False
    if isinstance(v, str):
        return len(v) &gt; 0
    return bool(v)


def equal(a, b):
    if isinstance(a, str) != isinstance(b, str):
        return False
    return a == b


# ----------------------------------------------------------------------------
# Tokenizer
# ----------------------------------------------------------------------------
class Tok:
    __slots__ = ('kind', 'value', 'line', 'col', 'ecol')

    def __init__(self, kind, value, line, col, ecol):
        self.kind, self.value, self.line, self.col, self.ecol = kind, value, line, col, ecol


def _is_mark(ch):
    return unicodedata.category(ch).startswith('M')   # สระ/วรรณยุกต์ไทย


def tokenize(src):
    toks, i, n, line, ls = [], 0, len(src), 1, 0
    while i &lt; n:
        c = src[i]
        if c == '\n':
            line += 1
            i += 1
            ls = i
            continue
        if c in ' \t\r':
            i += 1
            continue
        if c == '#':                       # คอมเมนต์
            while i &lt; n and src[i] != '\n':
                i += 1
            continue
        col = i - ls + 1

        # จุดคั่นตำแหน่งในกล่อง  [X.0]  (จุดต้องติดหลังชื่อตัวแปร)
        if (c == '.' and toks and toks[-1].kind == 'ID' and i &gt; 0 and src[i - 1] not in ' \t\r\n'
                and i + 1 &lt; n and (src[i + 1].isalnum() or src[i + 1] == '_')):
            toks.append(Tok('OP', '.', line, col, col + 1))
            i += 1
            continue

        # ตัวเลข
        if c.isdigit() or (c == '.' and i + 1 &lt; n and src[i + 1].isdigit()):
            if c == '0' and i + 1 &lt; n and src[i + 1] in 'bBxXoO':
                base = {'b': 2, 'x': 16, 'o': 8}[src[i + 1].lower()]
                k = i + 2
                while k &lt; n and src[k].isalnum():
                    k += 1
                try:
                    val = int(src[i + 2:k], base)
                except ValueError:
                    raise RunbitError(f"เลขฐานไม่ถูกต้อง '{src[i:k]}'", line, col)
                toks.append(Tok('NUM', val, line, col, k - ls + 1))
                i = k
                continue
            j = i
            while j &lt; n and (src[j].isdigit() or src[j] == '.'):
                j += 1
            text = src[i:j]
            try:
                val = float(text) if '.' in text else int(text)
            except ValueError:
                raise RunbitError(f"รูปแบบตัวเลขไม่ถูกต้อง '{text}'", line, col)
            if j &lt; n and (src[j].isalpha() or src[j] == '_'):
                raise RunbitError("ตัวเลขติดกับตัวอักษร (ลืมเว้นวรรคหรือใส่เครื่องหมายหรือเปล่า?)", line, col)
            toks.append(Tok('NUM', val, line, col, j - ls + 1))
            i = j
            continue

        # ข้อความ "..."
        if c in '"“”':
            j, buf = i + 1, []
            while True:
                if j &gt;= n or src[j] == '\n':
                    raise RunbitError('ข้อความไม่ได้ปิดด้วยเครื่องหมายคำพูด "', line, col)
                d = src[j]
                if d == '\\' and j + 1 &lt; n:
                    e = src[j + 1]
                    buf.append({'n': '\n', 't': '\t', '"': '"', '\\': '\\'}.get(e, e))
                    j += 2
                    continue
                if d in '"“”':
                    break
                buf.append(d)
                j += 1
            toks.append(Tok('STR', ''.join(buf), line, col, j - ls + 2))
            i = j + 1
            continue

        # ชื่อ / คีย์เวิร์ด (รองรับภาษาไทย)
        if c.isalpha() or c == '_':
            j = i + 1
            while j &lt; n and (src[j].isalnum() or src[j] == '_' or _is_mark(src[j])):
                j += 1
            toks.append(Tok('ID', src[i:j], line, col, j - ls + 1))
            i = j
            continue

        # เครื่องหมายเปรียบเทียบ
        if c == '=':
            if i + 1 &lt; n and src[i + 1] == 'X':
                k = i + 2
                if not (k &lt; n and (src[k].isalnum() or src[k] == '_' or _is_mark(src[k]))):
                    while k &lt; n and src[k] in ' \t':
                        k += 1
                    # =X เป็น "ไม่เท่ากับ" เมื่อด้านหลังมีค่าต่อท้าย
                    if k &lt; n and (src[k].isalnum() or src[k] in '_"“”(.'):
                        toks.append(Tok('NE', '=X', line, col, col + 2))
                        i += 2
                        continue
            toks.append(Tok('EQ', '=', line, col, col + 1))
            i += 1
            continue
        if c == '≠':
            toks.append(Tok('NE', '≠', line, col, col + 1))
            i += 1
            continue
        if c in '+-*/(){}[];,':
            toks.append(Tok('OP', c, line, col, col + 1))
            i += 1
            continue
        raise RunbitError(f"ไม่รู้จักอักขระ '{c}'", line, col)

    toks.append(Tok('EOF', None, line, i - ls + 1, i - ls + 1))
    return toks


# ----------------------------------------------------------------------------
# Parser  (สร้างต้นไม้คำสั่งจาก token)
# ----------------------------------------------------------------------------
def _desc(t):
    return 'จบโปรแกรม' if t.kind == 'EOF' else f"'{t.value}'"


class Parser:
    def __init__(self, toks):
        self.t, self.p = toks, 0

    def cur(self):
        return self.t[self.p]

    def peek(self, k=1):
        return self.t[min(self.p + k, len(self.t) - 1)]

    def nxt(self):
        tok = self.t[self.p]
        if tok.kind != 'EOF':
            self.p += 1
        return tok

    def kw(self, tok=None):
        tok = tok or self.cur()
        if tok.kind == 'ID' and tok.value.lower() in KEYWORDS:
            return tok.value.lower()
        return None

    def is_op(self, v):
        c = self.cur()
        return c.kind == 'OP' and c.value == v

    def err(self, msg, tok=None):
        tok = tok or self.cur()
        raise RunbitError(msg, tok.line, tok.col)

    def expect_op(self, v, msg, tok=None):
        if not self.is_op(v):
            self.err(msg, tok)
        return self.nxt()

    # --- โปรแกรม / บล็อก / คำสั่ง ---
    def parse_program(self):
        stmts = []
        while self.cur().kind != 'EOF':
            if self.is_op(';'):
                self.nxt()
                continue
            if self.is_op('}'):
                self.err("มี } เกินมา โดยไม่มี { คู่กัน")
            stmts.append(self.parse_stmt())
        return stmts

    def parse_block(self):
        o = self.cur()
        if not self.is_op('{'):
            self.err(f"ต้องมีบล็อก {{ ... }} ต่อจากตรงนี้ แต่เจอ {_desc(o)}")
        self.nxt()
        stmts = []
        while not self.is_op('}'):
            if self.cur().kind == 'EOF':
                self.err("ขาด } สำหรับปิดบล็อกที่เปิดไว้ตรงนี้", o)
            if self.is_op(';'):
                self.nxt()
                continue
            stmts.append(self.parse_stmt())
        self.nxt()
        return stmts

    def parse_stmt(self):
        c, k = self.cur(), self.kw()
        if k == 'if':
            return self.parse_if()
        if k == 'loop':
            return self.parse_loop()
        if k == 'def':
            return self.parse_def()
        if k == 'else':
            self.err("Else ต้องอยู่ต่อจากบล็อกของ If เท่านั้น")
        multi = None
        if c.kind == 'ID' and k is None and self.peek().kind == 'OP' and self.peek().value == ',':
            multi = self.try_multi_names()
        if k == 'ret':
            self.nxt()
            if not self.is_op('('):
                self.err("หลัง Ret ต้องมีวงเล็บ เช่น Ret (S, C);")
            node = ('ret', self.parse_args(False), c)
        elif multi:
            names, eq_i = multi
            self.p = eq_i + 1
            node = ('massign', names, self.parse_expr(), c)
        elif c.kind == 'ID' and k is None and self.peek().kind == 'EQ':
            if c.value in (TRUE_W, FALSE_W):
                self.err(f"'{c.value}' เป็นคำสงวน ใช้เป็นชื่อตัวแปรไม่ได้")
            self.nxt()
            self.nxt()
            node = ('assign', c.value, self.parse_expr(), c)
        else:
            node = ('expr', self.parse_expr(), c)
        if self.is_op(';'):
            self.nxt()
        else:
            prev = self.t[self.p - 1] if self.p else c
            raise RunbitError("ขาดเครื่องหมาย ; ท้ายคำสั่ง", prev.line, prev.ecol)
        return node

    def _plain_name(self, t):
        return t.kind == 'ID' and self.kw(t) is None and t.value not in (TRUE_W, FALSE_W)

    def try_multi_names(self):
        """ตรวจรูปแบบ  A, B, C = ...  คืน (รายชื่อ, ตำแหน่ง token ของ =) หรือ None"""
        j, names = self.p, []
        while True:
            t = self.t[min(j, len(self.t) - 1)]
            if not self._plain_name(t):
                return None
            names.append(t.value)
            nx = self.t[min(j + 1, len(self.t) - 1)]
            if nx.kind == 'OP' and nx.value == ',':
                j += 2
                continue
            if nx.kind == 'EQ' and len(names) &gt;= 2:
                return names, j + 1
            return None

    def parse_def(self):
        tok = self.nxt()
        name = self.cur()
        if not self._plain_name(name):
            self.err("หลัง Def ต้องตามด้วยชื่อชุดคำสั่ง เช่น Def FullAdder (A, B, C) { ... }")
        self.nxt()
        self.expect_op('(', f"หลังชื่อ {name.value} ต้องมีวงเล็บรายชื่อค่าที่รับ เช่น Def {name.value} (A, B) {{ ... }}")
        params = []
        if self.is_op(')'):
            self.nxt()
        else:
            while True:
                p = self.cur()
                if not self._plain_name(p):
                    self.err("ชื่อค่าที่รับในวงเล็บของ Def ต้องเป็นชื่อตัวแปร")
                if p.value in params:
                    self.err(f"ชื่อ '{p.value}' ซ้ำในรายการค่าที่รับ", p)
                params.append(self.nxt().value)
                if self.is_op(','):
                    self.nxt()
                    continue
                if self.is_op(')'):
                    self.nxt()
                    break
                self.err(f"ในวงเล็บของ Def ต้องคั่นด้วย , หรือปิดด้วย ) แต่เจอ {_desc(self.cur())}")
        body = self.parse_block()
        if self.is_op(';'):
            self.nxt()
        return ('def', name.value, params, body, tok)

    def parse_if(self):
        tok = self.nxt()
        self.expect_op('(', "หลัง If ต้องมี ( เงื่อนไข ) เช่น If (A = B) { ... }")
        cond = self.parse_expr()
        self.expect_op(')', "ลืมปิดวงเล็บ ) ของเงื่อนไข If")
        then, els = self.parse_block(), None
        if self.kw() == 'else':
            self.nxt()
            els = [self.parse_if()] if self.kw() == 'if' else self.parse_block()
        if self.is_op(';'):
            self.nxt()
        return ('if', cond, then, els, tok)

    def parse_loop(self):
        tok = self.nxt()
        self.expect_op('(', "หลัง Loop ต้องมี ( จำนวนรอบ ) เช่น Loop (3) { ... }")
        cnt = self.parse_expr()
        self.expect_op(')', "ลืมปิดวงเล็บ ) ของจำนวนรอบ Loop")
        body = self.parse_block()
        if self.is_op(';'):
            self.nxt()
        return ('loop', cnt, body, tok)

    # --- นิพจน์ ---
    def parse_expr(self):
        k = self.kw()
        if k in GATES:
            tok = self.nxt()
            if self.cur().kind == 'EQ':
                self.nxt()
                return ('gate', k, self.parse_chain(), tok)
            if self.is_op('('):
                return ('gatefn', k, self.parse_args(False), tok)
            self.err(f"หลัง {tok.value} ต้องตามด้วย = (เช่น {tok.value} = (A = B)) หรือ ( ) (เช่น {tok.value}(A, B))")
        return self.parse_chain()

    def parse_chain(self):
        first = self.cur()
        items, ops = [self.parse_arith()], []
        while self.cur().kind in ('EQ', 'NE'):
            ops.append(self.nxt().kind)
            items.append(self.parse_arith())
        return items[0] if not ops else ('chain', items, ops, first)

    def parse_arith(self):
        left = self.parse_term()
        while self.cur().kind == 'OP' and self.cur().value in '+-':
            op = self.nxt()
            left = ('bin', op.value, left, self.parse_term(), op)
        return left

    def parse_term(self):
        left = self.parse_unary()
        while self.cur().kind == 'OP' and self.cur().value in '*/':
            op = self.nxt()
            left = ('bin', op.value, left, self.parse_unary(), op)
        return left

    def parse_unary(self):
        if self.cur().kind == 'OP' and self.cur().value in '+-':
            op = self.nxt()
            e = self.parse_unary()
            return ('neg', e, op) if op.value == '-' else e
        return self.parse_primary()

    def parse_primary(self):
        c = self.cur()
        if c.kind in ('NUM', 'STR'):
            self.nxt()
            return ('lit', c.value)
        if c.kind == 'ID':
            k = self.kw()
            if k in FUNCS:
                self.nxt()
                if not self.is_op('('):
                    self.err(f"หลัง {c.value} ต้องมีวงเล็บ ( ) เช่น {c.value}(...)")
                return ('call', k, self.parse_args(k in ('btd', 'dty')), c)
            if k in GATES:
                self.err(f"{c.value} ต้องเขียนเป็นนิพจน์เต็ม เช่น {c.value} = (A = B) หรือ {c.value}(A, B) "
                         "(ใส่ในวงเล็บถ้าจะรวมกับการคำนวณ)")
            if k in ('if', 'else', 'loop', 'def', 'ret'):
                self.err(f"ใช้ {c.value} ภายในนิพจน์ไม่ได้")
            if (k is None and c.value not in (TRUE_W, FALSE_W)
                    and self.peek().kind == 'OP' and self.peek().value == '('):
                self.nxt()                  # เรียกชุดคำสั่งที่ตั้งชื่อด้วย Def
                return ('ucall', c.value, self.parse_args(False), c)
            self.nxt()
            if c.value == TRUE_W:
                return ('lit', True)
            if c.value == FALSE_W:
                return ('lit', False)
            return ('var', c.value, c)
        if c.kind == 'OP' and c.value == '[':
            self.nxt()
            name = self.cur()
            if not self._plain_name(name):
                self.err("ในกล่อง [ ] ต้องขึ้นต้นด้วยชื่อตัวแปร เช่น [X.0]")
            self.nxt()
            if not self.is_op('.'):
                self.err(f"หลังชื่อ {name.value} ต้องมีจุดแล้วตามด้วยเลขตำแหน่ง เช่น [{name.value}.0] (จุดต้องติดกับชื่อตัวแปร)")
            self.nxt()
            ix = self.cur()
            if ix.kind == 'NUM' and isinstance(ix.value, int):
                self.nxt()
                inode = ('lit', ix.value)
            elif self._plain_name(ix):
                self.nxt()
                inode = ('var', ix.value, ix)
            else:
                self.err(f"หลังจุดต้องเป็นเลขตำแหน่งจำนวนเต็ม หรือชื่อตัวแปร เช่น [{name.value}.0]")
            self.expect_op(']', "ลืมปิดกล่อง ] ให้ครบคู่", c)
            return ('index', name.value, inode, c)
        if c.kind == 'OP' and c.value == '(':
            self.nxt()
            e = self.parse_expr()
            self.expect_op(')', "ลืมปิดวงเล็บ ) ให้ครบคู่", c)
            return e
        self.err(f"ไวยากรณ์ผิด: ตรงนี้ควรเป็นตัวเลข ข้อความ ตัวแปร หรือนิพจน์ แต่เจอ {_desc(c)}")

    def parse_args(self, assign_ok):
        o = self.expect_op('(', "ต้องมีวงเล็บ (")
        args = []
        if self.is_op(')'):
            self.nxt()
            return args
        while True:
            c = self.cur()
            if (assign_ok and not args and c.kind == 'ID' and self.kw() is None
                    and self.peek().kind == 'EQ' and c.value not in (TRUE_W, FALSE_W)):
                self.nxt()
                self.nxt()
                args.append(('assign', c.value, self.parse_expr(), c))
            else:
                args.append(self.parse_expr())
            if self.is_op(','):
                self.nxt()
                continue
            if self.is_op(')'):
                self.nxt()
                return args
            self.err(f"ในวงเล็บต้องคั่นด้วย , หรือปิดด้วย ) แต่เจอ {_desc(self.cur())}", o if self.cur().kind == 'EOF' else None)


# ----------------------------------------------------------------------------
# Interpreter
# ----------------------------------------------------------------------------
class Interp:
    def __init__(self, repl=False):
        self.vars, self.repl = {}, repl
        self.funcs = {}          # ชุดคำสั่งที่ประกาศด้วย Def
        self.locals = None       # ตัวแปรภายในชุดคำสั่งที่กำลังทำงาน (None = ระดับบนสุด)
        self.depth = 0

    def lookup(self, name):
        if self.locals is not None and name in self.locals:
            return self.locals[name]
        return self.vars[name]

    def known(self, name):
        return (self.locals is not None and name in self.locals) or name in self.vars

    def put(self, name, value):
        (self.locals if self.locals is not None else self.vars)[name] = value

    def run(self, src):
        try:
            prog = Parser(tokenize(src)).parse_program()
            for st in prog:                     # ประกาศ Def ระดับบนสุดไว้ล่วงหน้า เรียกก่อนประกาศได้
                if st[0] == 'def':
                    self.funcs[st[1]] = (st[2], st[3])
            self.exec_block(prog)
        except RecursionError:
            raise RunbitError("นิพจน์หรือบล็อกซ้อนกันลึกเกินไป")

    def err(self, msg, tok=None):
        return RunbitError(msg, tok.line, tok.col) if tok else RunbitError(msg)

    def exec_block(self, stmts):
        for st in stmts:
            self.exec(st)

    def exec(self, st):
        k = st[0]
        if k == 'assign':
            self.ev(st)
        elif k == 'def':
            self.funcs[st[1]] = (st[2], st[3])
        elif k == 'massign':
            names, v, tok = st[1], self.ev(st[2]), st[3]
            if not isinstance(v, tuple):
                raise self.err(f"ฝั่งขวามี 1 ค่า แต่ตัวแปรมี {len(names)} ตัว "
                               "(ฝั่งขวาต้องเป็นชุดคำสั่งที่ Ret หลายค่า หรือ Bits(...))", tok)
            if len(v) != len(names):
                hint = " (ถ้าใช้ Bits ลองใส่ความกว้าง เช่น Bits(x, 4))" if st[2][0] == 'call' and st[2][1] == 'bits' else ''
                raise self.err(f"ฝั่งขวาให้ {len(v)} ค่า แต่ตัวแปรมี {len(names)} ตัว{hint}", tok)
            for nm, val in zip(names, v):
                self.put(nm, val)
        elif k == 'ret':
            if self.locals is None:
                raise self.err("Ret ใช้ได้เฉพาะภายในบล็อก Def", st[2])
            vals = [self.ev(a) for a in st[1]]
            raise ReturnSignal('' if not vals else vals[0] if len(vals) == 1 else tuple(vals))
        elif k == 'expr':
            e = st[1]
            v = self.ev(e)
            is_dy = e[0] == 'call' and e[1] == 'dy'
            if e[0] in ('gate', 'gatefn') or (self.repl and not is_dy):
                print(fmt(v))
        elif k == 'if':
            if truthy(self.ev(st[1])):
                self.exec_block(st[2])
            elif st[3] is not None:
                self.exec_block(st[3])
        elif k == 'loop':
            n = self.ev(st[1])
            if isinstance(n, bool) or isinstance(n, str) or (isinstance(n, float) and not n.is_integer()):
                raise self.err("จำนวนรอบของ Loop ต้องเป็นจำนวนเต็ม", st[3])
            n = int(n)
            if n &lt; 0:
                raise self.err("จำนวนรอบของ Loop ต้องไม่ติดลบ", st[3])
            if n &gt; MAX_LOOP:
                raise self.err(f"จำนวนรอบมากเกินไป (สูงสุด {MAX_LOOP:,} รอบ)", st[3])
            for i in range(1, n + 1):
                self.put('_', i)            # ตัวแปร _ = เลขรอบปัจจุบัน (เริ่มที่ 1)
                self.exec_block(st[2])

    # --- คำนวณนิพจน์ ---
    def ev(self, n):
        k = n[0]
        if k == 'lit':
            return n[1]
        if k == 'var':
            if not self.known(n[1]):
                raise self.err(f"ตัวแปร '{n[1]}' ยังไม่ได้กำหนดค่า (ต้องเขียน {n[1]} = ...; ก่อนใช้)", n[2])
            return self.lookup(n[1])
        if k == 'assign':
            v = self.ev(n[2])
            self.put(n[1], v)
            return v
        if k == 'neg':
            v = self.ev(n[1])
            if isinstance(v, (str, tuple, list)):
                raise self.err("ใส่เครื่องหมายลบหน้าข้อความหรือชุดค่าไม่ได้", n[2])
            return -int(v) if isinstance(v, bool) else -v
        if k == 'bin':
            return self.arith(n[1], self.ev(n[2]), self.ev(n[3]), n[4])
        if k == 'chain':
            return all(self.pieces(n))
        if k == 'gate':
            ps = self.pieces(n[2])
            return {'and': all(ps), 'or': any(ps), 'xor': sum(ps) % 2 == 1}[n[1]]
        if k == 'gatefn':
            if not n[2]:
                raise self.err(f"{n[1].upper()}( ) ต้องมีอย่างน้อย 1 ค่า", n[3])
            vs = [truthy(self.ev(a)) for a in n[2]]
            return {'and': all(vs), 'or': any(vs), 'xor': sum(vs) % 2 == 1}[n[1]]
        if k == 'index':
            name, tok = n[1], n[3]
            if not self.known(name):
                raise self.err(f"ตัวแปร '{name}' ยังไม่ได้กำหนดค่า (ต้องเขียน {name} = Mr(...); ก่อนใช้)", tok)
            lst = self.lookup(name)
            if not isinstance(lst, list):
                raise self.err(f"'{name}' ไม่ใช่ชุดที่สร้างด้วย Mr จึงใช้ [{name}.ตำแหน่ง] ไม่ได้", tok)
            i = self.ev(n[2])
            if isinstance(i, bool) or not isinstance(i, int):
                raise self.err("ตำแหน่งต้องเป็นจำนวนเต็ม (เริ่มนับที่ 0)", tok)
            if not 0 &lt;= i &lt; len(lst):
                rng = f"ใช้ได้ตั้งแต่ 0 ถึง {len(lst) - 1}" if lst else "ชุดนี้ว่างเปล่า"
                raise self.err(f"ตำแหน่ง {i} เกินช่วง ชุด '{name}' มี {len(lst)} ตัว {rng}", tok)
            return lst[i]
        if k == 'call':
            return self.call(n)
        if k == 'ucall':
            return self.ucall(n)
        raise self.err("นิพจน์ที่ไม่รู้จัก")

    def ucall(self, n):
        name, args, tok = n[1], n[2], n[3]
        if name not in self.funcs:
            raise self.err(f"ไม่พบชุดคำสั่ง '{name}' (ต้องประกาศด้วย Def {name} (...) {{ ... }} ก่อน)", tok)
        params, body = self.funcs[name]
        if len(args) != len(params):
            raise self.err(f"ชุดคำสั่ง {name} รับ {len(params)} ค่า แต่ใส่มา {len(args)} ค่า", tok)
        vals = [self.ev(a) for a in args]
        if self.depth &gt;= 100:
            raise self.err("เรียกชุดคำสั่งซ้อนกันลึกเกิน 100 ชั้น (ชุดคำสั่งเรียกตัวเองไม่จบหรือเปล่า?)", tok)
        saved, self.locals = self.locals, dict(zip(params, vals))
        self.depth += 1
        try:
            self.exec_block(body)
            return ''                           # ไม่มี Ret = ไม่ส่งค่ากลับ
        except ReturnSignal as r:
            return r.value
        finally:
            self.locals, self.depth = saved, self.depth - 1

    def pieces(self, n):
        """ผลการเปรียบเทียบแต่ละคู่ติดกันในสายเปรียบเทียบ"""
        if n[0] != 'chain':
            return [truthy(self.ev(n))]
        vals = [self.ev(i) for i in n[1]]
        out = []
        for j, op in enumerate(n[2]):
            r = equal(vals[j], vals[j + 1])
            out.append(r if op == 'EQ' else not r)
        return out

    def arith(self, op, a, b, tok):
        if isinstance(a, (tuple, list)) or isinstance(b, (tuple, list)):
            raise self.err("คำนวณกับชุดค่าหลายค่าโดยตรงไม่ได้ ให้แยกก่อนด้วย A, B = ...;", tok)
        if op == '+' and (isinstance(a, str) or isinstance(b, str)):
            return fmt(a) + fmt(b)
        if isinstance(a, str) or isinstance(b, str):
            raise self.err(f"ใช้ '{op}' กับข้อความไม่ได้ (ข้อความใช้ได้เฉพาะ + เพื่อต่อกัน)", tok)
        a = int(a) if isinstance(a, bool) else a
        b = int(b) if isinstance(b, bool) else b
        if op == '+':
            return a + b
        if op == '-':
            return a - b
        if op == '*':
            return a * b
        if b == 0:
            raise self.err("หารด้วยศูนย์ไม่ได้", tok)
        if isinstance(a, int) and isinstance(b, int) and a % b == 0:
            return a // b
        return a / b

    def bin_text(self, v, tok, label):
        """แปลงค่าเป็นข้อความเลขฐานสอง (ต้องมีแต่ 0 กับ 1)"""
        if isinstance(v, bool):
            return str(int(v))
        if isinstance(v, int) and v &gt;= 0:
            s = str(v)
        elif isinstance(v, str):
            s = v.strip()
        else:
            s = fmt(v)
        if not s or any(ch not in '01' for ch in s):
            raise self.err(f"{label}: '{fmt(v)}' ไม่ใช่เลขฐานสอง (ต้องมีแต่ 0 กับ 1) "
                           "— ถ้าเป็นเลขฐาน 10 ให้แปลงก่อนด้วย Dty() เช่น Bits(Dty(5), 4)", tok)
        return s

    def bitfn(self, name, args, tok):
        label = 'Bit' if name == 'bit' else 'Bits'
        vals = [self.ev(a) for a in args]
        if name == 'bit' and len(vals) == 1:            # Bit(x) = แปลงค่าเป็น 0 หรือ 1
            v = vals[0]
            if isinstance(v, str):
                if v.strip() in ('0', '1'):
                    return int(v)
                raise self.err(f"Bit: '{v}' แปลงเป็นบิตไม่ได้ (ต้องเป็น 0 หรือ 1)", tok)
            if isinstance(v, tuple):
                raise self.err("Bit ใช้กับชุดค่าหลายค่าไม่ได้", tok)
            return 1 if truthy(v) else 0
        if name == 'bit' and len(vals) == 2:            # Bit(x, i) = บิตที่ i นับจากขวา เริ่มที่ 0
            s, i = self.bin_text(vals[0], tok, label), vals[1]
            if isinstance(i, bool) or not isinstance(i, int) or i &lt; 0:
                raise self.err("Bit: ตำแหน่งบิตต้องเป็นจำนวนเต็มตั้งแต่ 0 ขึ้นไป (0 = บิตขวาสุด)", tok)
            return int(s[-1 - i]) if i &lt; len(s) else 0
        if name == 'bits' and len(vals) in (1, 2):      # Bits(x) / Bits(x, n) = แยกเป็นชุดบิต
            s = self.bin_text(vals[0], tok, label)
            if len(vals) == 2:
                w = vals[1]
                if isinstance(w, bool) or not isinstance(w, int) or not 1 &lt;= w &lt;= 64:
                    raise self.err("Bits: ความกว้างต้องเป็นจำนวนเต็ม 1 ถึง 64", tok)
                s = s.zfill(w)
            return tuple(int(ch) for ch in s)
        raise self.err("Bit ใช้ได้แบบ Bit(x) หรือ Bit(x, ตำแหน่ง)" if name == 'bit'
                       else "Bits ใช้ได้แบบ Bits(x) หรือ Bits(x, ความกว้าง)", tok)

    def mrfn(self, args, tok):
        """Mr(...) รวบรวมตัวเลขและข้อความเป็นชุด  เช่น Mr(1, 5, "ก")  หรือ Mr(1-10) = 1 ถึง 10"""
        out = []
        for a in args:
            # เลขตรงๆ สองตัวคั่นด้วย - เช่น 1-10 ถือเป็น "ช่วง" (10-1 นับถอยหลัง)
            if (a[0] == 'bin' and a[1] == '-' and a[2][0] == 'lit' and a[3][0] == 'lit'
                    and all(isinstance(x, int) and not isinstance(x, bool) for x in (a[2][1], a[3][1]))):
                lo, hi = a[2][1], a[3][1]
                step = 1 if lo &lt;= hi else -1
                if abs(hi - lo) + 1 &gt; MAX_LOOP:
                    raise self.err(f"ช่วงใหญ่เกินไป (สูงสุด {MAX_LOOP:,} ตัว)", tok)
                out.extend(range(lo, hi + step, step))
                continue
            v = self.ev(a)
            if isinstance(v, (tuple, list)):
                raise self.err("Mr ใส่ชุดซ้อนชุดไม่ได้ (รับได้เฉพาะตัวเลขกับข้อความ)", tok)
            if isinstance(v, bool):
                raise self.err("Mr รับเฉพาะตัวเลขกับข้อความ ถ้าเป็นจริง/เท็จ ให้แปลงด้วย Bit() ก่อน", tok)
            out.append(v)
        return out

    def call(self, n):
        name, args, tok = n[1], n[2], n[3]
        label = {'ipt': 'Ipt', 'dy': 'Dy', 'btd': 'BtD', 'dty': 'Dty', 'cr': 'Cr', 'not': 'NOT',
                 'bit': 'Bit', 'bits': 'Bits', 'mr': 'Mr'}[name]
        if name in ('bit', 'bits'):
            return self.bitfn(name, args, tok)
        if name == 'mr':
            return self.mrfn(args, tok)
        if name == 'dy':
            vals = [self.ev(a) for a in args]
            print(' '.join(fmt(v) for v in vals))
            return vals[-1] if vals else ''
        if name == 'ipt':
            if len(args) &gt; 1:
                raise self.err("Ipt รับข้อความถามได้อย่างมาก 1 ค่า เช่น Ipt(\"ชื่อ: \")", tok)
            prompt = fmt(self.ev(args[0])) if args else ('? ' if sys.stdin.isatty() else '')
            try:
                text = input(prompt).strip()
            except EOFError:
                raise self.err("ไม่มีข้อมูลให้ Ipt รับแล้ว (ข้อมูลนำเข้าหมด)", tok)
            if len(text) &gt; 1 and text.isdigit() and text[0] == '0':
                return text                 # เช่น 0101 เก็บเป็นข้อความ เพื่อไม่ให้ 0 นำหน้าหาย
            for conv in (int, float):
                try:
                    return conv(text)
                except ValueError:
                    pass
            return text
        if len(args) != 1:
            raise self.err(f"{label} ต้องมีค่าในวงเล็บ 1 ค่า เช่น {label}(5)", tok)
        v = self.ev(args[0])
        if isinstance(v, (tuple, list)):
            raise self.err(f"{label} ใช้กับชุดค่าหลายค่าไม่ได้ ให้แยกก่อนด้วย A, B = ...;", tok)
        if name == 'not':
            return not truthy(v)
        if name == 'cr':
            return isinstance(v, str)
        if name == 'btd':
            if isinstance(v, bool):
                return int(v)
            if isinstance(v, (int, float)):
                return v                    # เป็นเลขฐาน 10 อยู่แล้ว
            t = v.strip()
            try:
                if t.lower().lstrip('-').startswith(('0x', '0o', '0b')):
                    return int(t, 0)
                return int(t, 2)
            except ValueError:
                raise self.err(f"'{v}' ไม่ใช่เลขฐานสองที่ถูกต้อง (ต้องมีแต่ 0 กับ 1 เช่น BtD(\"1010\"))", tok)
        if name == 'dty':
            if isinstance(v, str):
                try:
                    v = int(v.strip())
                except ValueError:
                    raise self.err(f"Dty แปลงข้อความ '{v}' ไม่ได้ (ต้องเป็นจำนวนเต็มฐาน 10)", tok)
            if isinstance(v, float):
                if not v.is_integer():
                    raise self.err("Dty แปลงได้เฉพาะจำนวนเต็ม ไม่รองรับทศนิยม", tok)
                v = int(v)
            return format(int(v), 'b')


# ----------------------------------------------------------------------------
# แสดงข้อผิดพลาด / โหมดรัน
# ----------------------------------------------------------------------------
def show_error(e, src):
    where = f" (บรรทัด {e.line}, ตำแหน่งที่ {e.col})" if e.line else ''
    print(f"✖ ข้อผิดพลาด{where}: {e.msg}", file=sys.stderr)
    if e.line:
        lines = src.split('\n')
        if 0 &lt; e.line &lt;= len(lines):
            print('    ' + lines[e.line - 1], file=sys.stderr)
            print('    ' + ' ' * (e.col - 1) + '^', file=sys.stderr)


def brace_depth(src):
    depth, in_str, i = 0, False, 0
    while i &lt; len(src):
        c = src[i]
        if in_str:
            if c == '\\':
                i += 1
            elif c in '"“”' or c == '\n':
                in_str = False
        elif c == '#':
            while i &lt; len(src) and src[i] != '\n':
                i += 1
            continue
        elif c in '"“”':
            in_str = True
        elif c == '{':
            depth += 1
        elif c == '}':
            depth -= 1
        i += 1
    return depth


HELP = """\
Runbit - คำสั่งเบื้องต้น
  A = 5;                 กำหนดค่าตัวแปร        A = Dy (1+1);   แสดงผลและเก็บค่า
  A = Ipt();             รับค่าจากผู้ใช้        Dy ("ข้อความ", A);
  Dty(10)  -&gt;  "1010"    แปลงเป็นเลขฐาน 2      BtD("1010") -&gt; 10   แปลงเป็นเลขฐาน 10
  Cr(A)                  เป็นข้อความ/ตัวอักขระหรือไม่
  =  ≠  (หรือ =X)        เท่ากับ / ไม่เท่ากับ   จริง  เท็จ
  NOT(x)   AND = (A = B)   OR = ...   XOR = ...   (หรือ AND(A, B))
  If (เงื่อนไข) { ... } Else { ... }     Loop (n) { ... }   (ตัวแปร _ = เลขรอบ)
  ชุดคำสั่งตั้งชื่อ:   Def FullAdder (A, B, C) { ...; Ret (S, Cout); }
                       S, Co = FullAdder (1, 0, 1);      (ตัวแปรในชุดคำสั่งเป็นของชุดนั้น)
  แยกบิต:             Bits ("0101")  -&gt;  0 1 0 1       A3, A2, A1, A0 = Bits (x, 4);
                       Bit (x, 0) = บิตขวาสุด           Bit (จริง) = 1
  รวบรวมเป็นชุด:     L = Mr (1, 5, "ก");   L = Mr (1-10);   (เลขสองตัวคั่นด้วย - = ช่วง 1 ถึง 10)
  ดึงตามตำแหน่ง:     [L.0] = ตัวแรก   [L.1] = ตัวที่สอง ...   (นับจาก 0, จุดต้องติดชื่อตัวแปร)
  คำสั่งพิเศษใน REPL:  help | vars | exit
"""


def repl():
    it = Interp(repl=True)
    print("Runbit REPL  (พิมพ์ help เพื่อดูคำสั่ง, exit เพื่อออก)")
    buf = ''
    while True:
        try:
            line = input('Runbit&gt; ' if not buf else '     ...&gt; ')
        except EOFError:
            print()
            break
        except KeyboardInterrupt:
            print()
            buf = ''
            continue
        s = line.strip()
        if not buf:
            if s.lower() in ('exit', 'quit', 'ออก'):
                break
            if s.lower() in ('help', 'ช่วยเหลือ'):
                print(HELP)
                continue
            if s.lower() == 'vars':
                for k, v in it.vars.items():
                    print(f"  {k} = {fmt(v)}")
                continue
        buf += line + '\n'
        if brace_depth(buf) &gt; 0:
            continue
        src, buf = buf, ''
        if not src.strip():
            continue
        if src.rstrip()[-1] not in ';}':    # ใน REPL เติม ; ให้อัตโนมัติ
            src = src.rstrip() + ';\n'
        try:
            it.run(src)
        except RunbitError as e:
            show_error(e, src)
        except KeyboardInterrupt:
            print("\n(หยุดการทำงาน)")


def run_source(src):
    try:
        Interp().run(src)
        return 0
    except RunbitError as e:
        show_error(e, src)
        return 1
    except KeyboardInterrupt:
        print("\n(หยุดการทำงาน)", file=sys.stderr)
        return 130


def main(argv):
    sys.setrecursionlimit(6000)          # ให้เรียกชุดคำสั่งซ้อนได้ลึกพอ (จำกัดที่ 100 ชั้น)
    for stream in (sys.stdout, sys.stderr):
        try:
            stream.reconfigure(encoding='utf-8')
        except Exception:
            pass
    if len(argv) &gt;= 2 and argv[1] in ('-h', '--help'):
        print(__doc__)
        print(HELP)
        return 0
    if len(argv) &gt;= 3 and argv[1] == '-c':
        return run_source(argv[2])
    if len(argv) &gt;= 2:
        try:
            with open(argv[1], encoding='utf-8') as f:
                src = f.read()
        except OSError as e:
            print(f"✖ เปิดไฟล์ไม่ได้: {argv[1]} ({e.strerror})", file=sys.stderr)
            return 1
        return run_source(src)
    repl()
    return 0


if __name__ == '__main__':
    sys.exit(main(sys.argv))
</code></pre>
  </details>
</section>

</div>

<footer>
  <p>แนวคิดและการออกแบบภาษาโดย ปวริศ มากระจันทร์ ตัวแปลภาษาเขียนขึ้นด้วยความช่วยเหลือของ AI</p>
</footer>
</div>

<script>
(function () {
  var btn = document.getElementById('copy');
  var msg = document.getElementById('copymsg');
  var pre = document.getElementById('src');
  function fallback() {
    var d = pre.closest('details'); d.open = true;
    var r = document.createRange(); r.selectNodeContents(pre);
    var s = window.getSelection(); s.removeAllRanges(); s.addRange(r);
    msg.textContent = 'เลือกโค้ดไว้ให้แล้ว กดคัดลอกที่เครื่องได้เลย';
  }
  btn.addEventListener('click', function () {
    var text = pre.textContent;
    try {
      navigator.clipboard.writeText(text).then(function () {
        msg.textContent = 'คัดลอกแล้ว';
      }, fallback);
    } catch (e) { fallback(); }
  });
})();
</script>

</body>
</html>
