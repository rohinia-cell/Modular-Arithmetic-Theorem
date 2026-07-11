# Modular-Arithmetic-Theorem
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Modular Arithmetic — a mod n = r</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    font-family: 'Segoe UI', Arial, sans-serif;
    background: linear-gradient(135deg, #0f2b46, #1b4965, #062741);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 30px 12px;
  }
  .card {
    background: #fff;
    width: 580px;
    max-width: 95vw;
    border-radius: 16px;
    padding: 30px 30px 26px;
    box-shadow: 0 25px 50px rgba(0,0,0,0.4);
  }
  h1 {
    font-size: 21px;
    margin: 0 0 6px;
    color: #062741;
    text-align: center;
  }
  p.sub {
    text-align: center;
    color: #666;
    font-size: 13px;
    margin: 0 0 18px;
  }
  .rule {
    background: #eaf4fa;
    border-left: 4px solid #1b4965;
    padding: 12px 14px;
    border-radius: 8px;
    font-size: 13.5px;
    color: #062741;
    margin-bottom: 20px;
    line-height: 1.5;
  }
  .rule b { color: #021421; }

  .inputs { display: flex; gap: 12px; }
  .inputs > div { flex: 1; }
  label {
    display: block;
    font-size: 13px;
    font-weight: 600;
    color: #333;
    margin-bottom: 6px;
  }
  input, select {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #ccc;
    border-radius: 8px;
    font-size: 14px;
    outline: none;
  }
  input:focus, select:focus { border-color: #1b4965; }

  button#calcBtn {
    width: 100%;
    margin-top: 18px;
    padding: 12px;
    border: none;
    border-radius: 8px;
    background: #1b4965;
    color: #fff;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
  }
  button#calcBtn:hover { background: #275f82; }

  .error {
    color: #c0392b;
    font-size: 13px;
    margin-top: 10px;
    text-align: center;
    display: none;
  }

  .results { margin-top: 20px; display: none; }
  .results.show { display: block; }

  .summary {
    background: #062741;
    color: #fff;
    padding: 16px;
    border-radius: 10px;
    text-align: center;
    margin-bottom: 16px;
  }
  .summary .big { font-size: 26px; font-weight: 700; }
  .summary .small { font-size: 13px; opacity: 0.85; margin-top: 4px; }

  .section-title {
    font-size: 13px;
    font-weight: 700;
    color: #062741;
    margin: 14px 0 8px;
  }

  .app-box {
    background: #f2f8fb;
    border-radius: 10px;
    padding: 14px;
    font-size: 13.5px;
    color: #333;
    line-height: 1.6;
  }
  .app-box b { color: #062741; }

  /* Clock visualization */
  .clock-wrap { display: flex; justify-content: center; margin: 16px 0; }
  #clockSvg { max-width: 220px; }
  .clock-face { fill: #f2f8fb; stroke: #1b4965; stroke-width: 3; }
  .clock-number { font-size: 11px; fill: #062741; font-weight: 600; }
  .clock-hand { stroke: #d76d77; stroke-width: 3; stroke-linecap: round; }
  .clock-marker { fill: #1b4965; }
  .clock-result { fill: #d76d77; }

  .app-select-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 14px;
  }
  .app-select-row button {
    flex: 1;
    min-width: 110px;
    padding: 8px 10px;
    font-size: 12px;
    border: 1px solid #1b4965;
    background: #fff;
    color: #1b4965;
    border-radius: 8px;
    cursor: pointer;
  }
  .app-select-row button.active {
    background: #1b4965;
    color: #fff;
  }
</style>
</head>
<body>

<div class="card">
  <h1>Modular Arithmetic</h1>
  <p class="sub">a mod n = r &nbsp;→&nbsp; the remainder r when a is divided by n</p>

  <div class="rule">
    <b>Definition:</b> For integer <b>a</b> and positive integer <b>n</b>, <b>a mod n</b> is the remainder
    <b>r</b> left over after dividing a by n, where <b>0 ≤ r &lt; n</b>.<br>
    <b>Real-world use:</b> clocks, calendars, cryptography, hashing, check digits (barcodes/ISBN), round-robin scheduling.
  </div>

  <div class="app-select-row">
    <button class="active" onclick="setPreset('clock',12)">🕐 12-hr Clock</button>
    <button onclick="setPreset('clock',24)">🕐 24-hr Clock</button>
    <button onclick="setPreset('week',7)">📅 Days of Week</button>
    <button onclick="setPreset('custom',10)">🔢 Custom</button>
  </div>

  <div class="inputs">
    <div>
      <label for="numA">a (e.g. current hour + hours ahead)</label>
      <input type="number" id="numA" value="29">
    </div>
    <div>
      <label for="numN">n (modulus)</label>
      <input type="number" id="numN" min="1" value="12">
    </div>
  </div>

  <button id="calcBtn" onclick="calculate()">Calculate a mod n</button>

  <p class="error" id="errorMsg">Please enter a valid integer for a, and a positive integer for n.</p>

  <div class="results" id="results">
    <div class="summary">
      <div class="big" id="modResult">-</div>
      <div class="small" id="modExpr">-</div>
    </div>

    <div class="section-title" id="appTitle">Real-World Application</div>
    <div class="app-box" id="appBox"></div>

    <div class="clock-wrap"><svg id="clockSvg" viewBox="0 0 220 220"></svg></div>
  </div>
</div>

<script>
let currentMode = 'clock'; // clock | week | custom

function setPreset(mode, n) {
  currentMode = mode;
  document.querySelectorAll('.app-select-row button').forEach(b => b.classList.remove('active'));
  event.target.classList.add('active');
  document.getElementById('numN').value = n;
  if (mode === 'clock' && n === 12) document.getElementById('numA').value = 29;
  if (mode === 'clock' && n === 24) document.getElementById('numA').value = 50;
  if (mode === 'week') document.getElementById('numA').value = 17;
  if (mode === 'custom') document.getElementById('numA').value = 137;
  calculate();
}

function trueMod(a, n) {
  return ((a % n) + n) % n;
}

const dayNames = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];

function calculate() {
  const a = parseInt(document.getElementById('numA').value);
  const n = parseInt(document.getElementById('numN').value);
  const errorMsg = document.getElementById('errorMsg');
  const results = document.getElementById('results');

  if (isNaN(a) || isNaN(n) || n < 1) {
    errorMsg.style.display = 'block';
    results.classList.remove('show');
    return;
  }
  errorMsg.style.display = 'none';

  const r = trueMod(a, n);
  const q = Math.floor(a / n);

  document.getElementById('modResult').textContent = `${a} mod ${n} = ${r}`;
  document.getElementById('modExpr').textContent = `since ${a} = ${n} × ${Math.floor((a - r)/n)} + ${r}`;

  const appBox = document.getElementById('appBox');
  const appTitle = document.getElementById('appTitle');

  if (currentMode === 'clock' && n === 12) {
    appTitle.textContent = 'Real-World Application: 12-Hour Clock';
    const displayHour = r === 0 ? 12 : r;
    appBox.innerHTML = `If it's currently a certain time and <b>${a} hours</b> pass on a 12-hour clock,
      the new hour position is <b>${a} mod 12 = ${r}</b>, which reads as
      <b>${displayHour} o'clock</b> on the dial.`;
  } else if (currentMode === 'clock' && n === 24) {
    appTitle.textContent = 'Real-World Application: 24-Hour Clock';
    appBox.innerHTML = `On a 24-hour clock, adding up hours and taking <b>mod 24</b> tells you what
      time it "wraps around" to. <b>${a} mod 24 = ${r}</b> means it lands at
      <b>${r}:00</b> hours.`;
  } else if (currentMode === 'week') {
    appTitle.textContent = 'Real-World Application: Days of the Week';
    appBox.innerHTML = `Starting from day 0 = Sunday, moving forward <b>${a} days</b> lands on
      <b>${a} mod 7 = ${r}</b>, which is <b>${dayNames[r]}</b>. This is how calendar and
      scheduling apps calculate what day a future date falls on.`;
  } else {
    appTitle.textContent = 'Real-World Application: Cryptography & Hashing';
    appBox.innerHTML = `Modular arithmetic underlies things like hash tables (placing item <b>${a}</b>
      into bucket <b>${a} mod ${n} = ${r}</b> out of ${n} buckets), check-digit systems (ISBN, credit
      cards), and encryption algorithms such as RSA, which rely on arithmetic "mod n" with large numbers.`;
  }

  drawClock(n, r);
  results.classList.add('show');
}

function drawClock(n, r) {
  const svg = document.getElementById('clockSvg');
  const cx = 110, cy = 110, radius = 90;
  const showN = Math.min(n, 24); // cap labels for readability
  let markers = '';
  let numbers = '';

  for (let i = 0; i < showN; i++) {
    const angle = (i / showN) * 2 * Math.PI - Math.PI / 2;
    const mx = cx + radius * Math.cos(angle);
    const my = cy + radius * Math.sin(angle);
    const isResult = i === (r % showN);
    markers += `<circle cx="${mx}" cy="${my}" r="${isResult ? 7 : 3}" class="${isResult ? 'clock-result' : 'clock-marker'}"/>`;
    const tx = cx + (radius - 20) * Math.cos(angle);
    const ty = cy + (radius - 20) * Math.sin(angle) + 4;
    numbers += `<text x="${tx}" y="${ty}" class="clock-number" text-anchor="middle">${i}</text>`;
  }

  const handAngle = (r / showN) * 2 * Math.PI - Math.PI / 2;
  const hx = cx + (radius - 30) * Math.cos(handAngle);
  const hy = cy + (radius - 30) * Math.sin(handAngle);

  svg.innerHTML = `
    <circle cx="${cx}" cy="${cy}" r="${radius + 8}" class="clock-face"/>
    ${numbers}
    ${markers}
    <line x1="${cx}" y1="${cy}" x2="${hx}" y2="${hy}" class="clock-hand"/>
    <circle cx="${cx}" cy="${cy}" r="4" fill="#062741"/>
  `;
}

calculate();
</script>

</body>
</html>
