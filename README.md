<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Признаки равенства треугольников — 7 класс</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-700-normal.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 860px;
    margin: 0 auto;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #fff;
    padding: 30px 40px;
    text-align: center;
  }
  .header h1 { font-size: 24px; margin-bottom: 8px; }
  .header p { opacity: 0.95; font-size: 15px; }
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    background: rgba(255,255,255,0.2);
    color: #fff;
  }
  .level-base { background: #c6f6d5 !important; color: #22543d !important; }
  .level-advanced { background: #feebc8 !important; color: #744210 !important; }
  .level-high { background: #fed7d7 !important; color: #742a2a !important; }
  .progress-wrap {
    padding: 20px 40px 0;
    background: #f7fafc;
  }
  .progress-info {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #718096;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .progress-bar {
    height: 8px;
    background: #e2e8f0;
    border-radius: 4px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #667eea, #764ba2);
    width: 0%;
    transition: width 0.4s ease;
  }
  .content { padding: 30px 40px 40px; }
  .question { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 14px;
  }
  .q-level {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-block {
    display: inline-block;
    background: #edf2ff;
    color: #667eea;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-text {
    font-size: 17px;
    line-height: 1.7;
    margin-bottom: 14px;
    font-weight: 500;
    color: #2d3748;
  }
  .q-task {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 15px;
    margin: 12px 0 18px;
    color: #2d3748;
    font-weight: 600;
  }
  .sign-section {
    background: #fffaf0;
    border: 2px dashed #ed8936;
    border-radius: 12px;
    padding: 16px 20px;
    margin: 16px 0;
  }
  .sign-section-title {
    font-size: 14px;
    font-weight: 700;
    color: #744210;
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .sign-options {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .sign-option {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    padding: 10px 14px;
    background: #fff;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 14px;
    line-height: 1.5;
  }
  .sign-option:hover {
    border-color: #ed8936;
    background: #fffaf0;
  }
  .sign-option.selected {
    border-color: #ed8936;
    background: #fffaf0;
    font-weight: 600;
  }
  .sign-option input[type="radio"] {
    margin-top: 3px;
    accent-color: #ed8936;
  }
  .sign-option .sign-label {
    display: inline-block;
    background: #ed8936;
    color: #fff;
    padding: 2px 8px;
    border-radius: 12px;
    font-size: 11px;
    font-weight: 700;
    margin-right: 6px;
    flex-shrink: 0;
  }
  .options { display: flex; flex-direction: column; gap: 10px; }
  .option {
    background: #f7fafc;
    border: 2px solid #e2e8f0;
    padding: 14px 18px;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 15px;
    text-align: left;
    font-family: inherit;
    line-height: 1.5;
  }
  .option:hover {
    border-color: #667eea;
    background: #edf2ff;
    transform: translateX(4px);
  }
  .option.selected {
    border-color: #667eea;
    background: #edf2ff;
    font-weight: 600;
  }
  .input-answer {
    width: 100%;
    padding: 14px 18px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .input-answer:focus { outline: none; border-color: #667eea; }
  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 24px;
    justify-content: flex-end;
    flex-wrap: wrap;
  }
  .btn {
    padding: 12px 28px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: inherit;
  }
  .btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
  }
  .btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102,126,234,0.4);
  }
  .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-secondary { background: #edf2f7; color: #4a5568; }
  .btn-secondary:hover { background: #e2e8f0; }
  .btn-success {
    background: linear-gradient(135deg, #38a169, #2f855a);
    color: #fff;
  }
  .btn-success:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(56,161,105,0.4); }
  .feedback {
    margin-top: 20px;
    padding: 16px 20px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.6;
    animation: fadeIn 0.3s;
  }
  .feedback.correct {
    background: #c6f6d5;
    color: #22543d;
    border-left: 4px solid #38a169;
  }
  .feedback.wrong {
    background: #fed7d7;
    color: #742a2a;
    border-left: 4px solid #e53e3e;
  }
  .feedback.partial {
    background: #feebc8;
    color: #744210;
    border-left: 4px solid #ed8936;
  }
  .feedback strong { display: block; margin-bottom: 6px; font-size: 15px; }
  .feedback .formula {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 6px 12px;
    border-radius: 6px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    margin: 4px 0;
  }
  .feedback .sign-result {
    display: inline-block;
    padding: 4px 10px;
    border-radius: 6px;
    font-size: 13px;
    font-weight: 700;
    margin: 4px 0;
  }
  .feedback .sign-result.ok { background: #c6f6d5; color: #22543d; }
  .feedback .sign-result.no { background: #fed7d7; color: #742a2a; }
  .result { text-align: center; animation: fadeIn 0.5s; }
  .result-emoji { font-size: 72px; margin-bottom: 10px; }
  .result-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 10px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .result-score {
    font-size: 48px;
    font-weight: 700;
    margin: 20px 0;
    color: #2d3748;
  }
  .result-score span { color: #a0aec0; font-size: 24px; }
  .result-message {
    font-size: 16px;
    color: #4a5568;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .time-info {
    background: #edf2ff;
    padding: 14px 18px;
    border-radius: 12px;
    margin: 16px 0;
    font-size: 14px;
    color: #4a5568;
    text-align: left;
  }
  .time-info div { margin: 4px 0; }
  .time-info strong { color: #2d3748; }
  .result-details {
    background: #f7fafc;
    border-radius: 12px;
    padding: 20px;
    margin: 20px 0;
    text-align: left;
  }
  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 14px;
  }
  .result-item:last-child { border-bottom: none; }
  .result-item .status-ok { color: #38a169; font-weight: 700; }
  .result-item .status-no { color: #e53e3e; font-weight: 700; }
  .result-item .status-partial { color: #ed8936; font-weight: 700; }
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus { outline: none; border-color: #667eea; }
  .form-error {
    color: #e53e3e;
    font-size: 13px;
    margin-top: 6px;
    display: none;
  }
  .form-error.show { display: block; }
  .notice {
    background: #fef5e7;
    border-left: 4px solid #ed8936;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    color: #744210;
    margin-top: 16px;
    text-align: left;
    line-height: 1.5;
  }
  .success-notice {
    background: #c6f6d5;
    border-left: 4px solid #38a169;
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 14px;
    color: #22543d;
    margin-top: 16px;
    text-align: left;
    line-height: 1.6;
  }
  .success-notice strong { display: block; margin-bottom: 6px; }
  .timer {
    display: inline-block;
    background: rgba(255,255,255,0.2);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 8px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📐 Признаки равенства треугольников</h1>
      <p>Рабочий лист • 7 класс • Геометрия</p>
      <div class="structure-info">
        <span class="structure-badge">Теория: 4 вопроса</span>
        <span class="structure-badge">Задачи: 5</span>
      </div>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 9</span>
        <span id="scoreText">Баллы: 0</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
    <div class="content" id="content"></div>
  </div>

<script>
// ============ УТИЛИТЫ ============
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
function pick(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
function formatDate(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()}`;
}

const SIGNS = {
  I:   'I признак (по двум сторонам и углу между ними)',
  II:  'II признак (по стороне и двум прилежащим углам)',
  III: 'III признак (по трём сторонам)'
};
const SIGNS_SHORT = {
  I:   'I признак',
  II:  'II признак',
  III: 'III признак'
};

// ============ ТЕОРЕТИЧЕСКИЕ ВОПРОСЫ ============
function generateTheoryQuestions() {
  const questions = [];

  // ---------- T1: Определение равных треугольников ----------
  const correctT1 = 'Треугольники называются равными, если их можно наложением совместить так, что все соответственные вершины, стороны и углы совпадут.';
  const wrongT1 = [
    'Треугольники называются равными, если у них равны только все три стороны.',
    'Треугольники называются равными, если у них равны только все три угла.',
    'Треугольники называются равными, если у них равны площади.'
  ];
  questions.push({
    type: 'theory',
    block: 'Теория',
    level: 'base',
    topic: 'Определение',
    text: `Что значит «треугольники равны»? Выбери верное определение:`,
    options: shuffle([correctT1, ...wrongT1]),
    correct: correctT1,
    explanation: `Равные треугольники — это треугольники, которые при наложении совпадают всеми соответственными элементами: сторонами, углами и вершинами.`
  });

  // ---------- T2: Первый признак ----------
  const correctT2 = 'Если две стороны и угол между ними одного треугольника соответственно равны двум сторонам и углу между ними другого треугольника, то такие треугольники равны.';
  const wrongT2 = [
    'Если три стороны одного треугольника соответственно равны трём сторонам другого треугольника, то такие треугольники равны.',
    'Если сторона и два прилежащих к ней угла одного треугольника соответственно равны стороне и двум прилежащим к ней углам другого треугольника, то такие треугольники равны.',
    'Если две стороны одного треугольника соответственно равны двум сторонам другого треугольника, то такие треугольники равны.'
  ];
  questions.push({
    type: 'theory',
    block: 'Теория',
    level: 'base',
    topic: '1-й признак',
    text: `Сформулируй первый признак равенства треугольников:`,
    options: shuffle([correctT2, ...wrongT2]),
    correct: correctT2,
    explanation: `Первый признак (I признак): если две стороны и угол между ними одного треугольника равны двум сторонам и углу между ними другого, то треугольники равны.`
  });

  // ---------- T3: Второй или третий признак (случайно) ----------
  if (Math.random() < 0.5) {
    const correctT3 = 'Если сторона и два прилежащих к ней угла одного треугольника соответственно равны стороне и двум прилежащим к ней углам другого треугольника, то такие треугольники равны.';
    const wrongT3 = [
      'Если две стороны и угол между ними одного треугольника соответственно равны двум сторонам и углу между ними другого треугольника, то такие треугольники равны.',
      'Если три угла одного треугольника соответственно равны трём углам другого треугольника, то такие треугольники равны.',
      'Если сторона и противолежащий ей угол одного треугольника равны стороне и противолежащему ей углу другого треугольника, то такие треугольники равны.'
    ];
    questions.push({
      type: 'theory',
      block: 'Теория',
      level: 'base',
      topic: '2-й признак',
      text: `Сформулируй второй признак равенства треугольников (по стороне и двум прилежащим углам):`,
      options: shuffle([correctT3, ...wrongT3]),
      correct: correctT3,
      explanation: `Второй признак (II признак): если сторона и два прилежащих к ней угла одного треугольника равны стороне и двум прилежащим к ней углам другого, то треугольники равны.`
    });
  } else {
    const correctT3 = 'Если три стороны одного треугольника соответственно равны трём сторонам другого треугольника, то такие треугольники равны.';
    const wrongT3 = [
      'Если две стороны и угол одного треугольника соответственно равны двум сторонам и углу другого треугольника, то такие треугольники равны.',
      'Если сторона и два угла одного треугольника соответственно равны стороне и двум углам другого треугольника, то такие треугольники равны.',
      'Если три угла одного треугольника соответственно равны трём углам другого треугольника, то такие треугольники равны.'
    ];
    questions.push({
      type: 'theory',
      block: 'Теория',
      level: 'base',
      topic: '3-й признак',
      text: `Сформулируй третий признак равенства треугольников (по трём сторонам):`,
      options: shuffle([correctT3, ...wrongT3]),
      correct: correctT3,
      explanation: `Третий признак (III признак): если три стороны одного треугольника соответственно равны трём сторонам другого, то такие треугольники равны.`
    });
  }

  // ---------- T4: Свойство равных треугольников ----------
  const correctT4 = 'В равных треугольниках против равных сторон лежат равные углы, а против равных углов — равные стороны.';
  const wrongT4 = [
    'В равных треугольниках все стороны обязательно равны между собой.',
    'В равных треугольниках все углы обязательно равны между собой.',
    'В равных треугольниках периметры могут быть разными.'
  ];
  questions.push({
    type: 'theory',
    block: 'Теория',
    level: 'base',
    topic: 'Свойство равных △',
    text: `Какое свойство выполняется для равных треугольников?`,
    options: shuffle([correctT4, ...wrongT4]),
    correct: correctT4,
    explanation: `Свойство равных треугольников: против равных сторон лежат равные углы, а против равных углов — равные стороны. Также равны соответственные медианы, биссектрисы и высоты.`
  });

  return questions;
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateProblems() {
  const problems = [];

  // P1: I признак — найти сторону
  const sides1 = shuffle([5, 6, 7, 8, 9, 10, 11, 12]).slice(0, 2);
  const a1 = sides1[0], b1 = sides1[1];
  const angle1 = randInt(40, 80);
  const AC1 = randInt(6, 12);
  problems.push({
    type: 'problem',
    block: 'Задачи',
    level: 'base',
    topic: 'Нахождение стороны',
    text: `В треугольниках ABC и DEF известно: AB = DE = ${a1} см, BC = EF = ${b1} см, ∠B = ∠E = ${angle1}°. Треугольники равны. AC = ${AC1} см.`,
    task: `Укажи признак равенства и найди длину стороны DF (в см).`,
    correct: String(AC1),
    correctSign: 'I',
    formulaHTML: `△ABC = △DEF (по I признаку: AB=DE, BC=EF, ∠B=∠E)<br>AC и DF — соответственные стороны<br>DF = AC = ${AC1} см`,
    formulaText: `△ABC = △DEF (I признак); DF = AC = ${AC1}`,
    explanation: `По условию AB = DE, BC = EF, ∠B = ∠E — треугольники равны по I признаку. Соответственные стороны равны: DF = AC = ${AC1} см.`
  });

  // P2: II признак — найти угол
  const angleC2 = randInt(40, 80);
  const angleA2 = randInt(40, 70);
  const angleB2 = 180 - angleC2 - angleA2;
  let angleA2f = angleA2, angleB2f = angleB2, angleC2f = angleC2;
  if (angleB2f <= 20 || angleB2f >= 120) {
    angleA2f = 50; angleC2f = 60; angleB2f = 70;
  }
  problems.push({
    type: 'problem',
    block: 'Задачи',
    level: 'base',
    topic: 'Нахождение угла',
    text: `В треугольниках ABC и DEF известно: AB = DE, ∠A = ∠D = ${angleA2f}°, ∠B = ∠E = ${angleB2f}°. Треугольники равны.`,
    task: `Укажи признак равенства и найди величину угла F (в градусах).`,
    correct: String(angleC2f),
    correctSign: 'II',
    formulaHTML: `△ABC = △DEF (по II признаку: AB=DE, ∠A=∠D, ∠B=∠E)<br>∠F = ∠C = 180° − ${angleA2f}° − ${angleB2f}° = ${angleC2f}°`,
    formulaText: `△ABC = △DEF (II признак); ∠F = ∠C = ${angleC2f}°`,
    explanation: `По II признаку △ABC = △DEF. Соответственные углы равны: ∠F = ∠C. Сумма углов треугольника 180°: ∠C = 180° − ${angleA2f}° − ${angleB2f}° = ${angleC2f}°. Значит ∠F = ${angleC2f}°.`
  });

  // P3: III признак — найти периметр
  const a3 = randInt(5, 10);
  const b3 = randInt(6, 11);
  const c3 = randInt(7, 12);
  const P3 = a3 + b3 + c3;
  problems.push({
    type: 'problem',
    block: 'Задачи',
    level: 'advanced',
    topic: 'Периметр',
    text: `Треугольники ABC и MNK равны. Известно: AB = ${a3} см, BC = ${b3} см, AC = ${c3} см.`,
    task: `Укажи признак равенства (по которому можно утверждать, что треугольники равны при совпадении всех трёх сторон) и найди периметр треугольника MNK (в см).`,
    correct: String(P3),
    correctSign: 'III',
    formulaHTML: `△ABC = △MNK (по III признаку: три стороны равны)<br>MN = AB = ${a3}, NK = BC = ${b3}, MK = AC = ${c3}<br>P = ${a3} + ${b3} + ${c3} = ${P3} см`,
    formulaText: `△ABC = △MNK (III признак); P = ${a3}+${b3}+${c3} = ${P3}`,
    explanation: `Если все три стороны одного треугольника равны трём сторонам другого, треугольники равны по III признаку. Периметр △MNK = ${a3} + ${b3} + ${c3} = ${P3} см.`
  });

  // P4: II признак — найти сторону
  const a4 = randInt(6, 12);
  const b4 = randInt(7, 13);
  const c4 = randInt(8, 14);
  problems.push({
    type: 'problem',
    block: 'Задачи',
    level: 'advanced',
    topic: 'Равенство сторон',
    text: `Треугольники ABC и DEF равны. Известно: AB = ${a4} см, BC = ${b4} см, AC = ${c4} см, ∠A = ∠D, ∠B = ∠E.`,
    task: `Укажи признак равенства и найди длину стороны EF (в см).`,
    correct: String(b4),
    correctSign: 'II',
    formulaHTML: `△ABC = △DEF (по II признаку: AB=DE, ∠A=∠D, ∠B=∠E)<br>EF и BC — соответственные стороны<br>EF = BC = ${b4} см`,
    formulaText: `△ABC = △DEF (II признак); EF = BC = ${b4}`,
    explanation: `По II признаку △ABC = △DEF. Соответственные стороны равны: EF = BC = ${b4} см.`
  });

  // P5: Составная задача — медианы
  const BM5 = randInt(4, 10);
  const a5 = randInt(6, 12);
  const b5 = randInt(7, 13);
  problems.push({
    type: 'problem',
    block: 'Задачи',
    level: 'high',
    topic: 'Медианы в равных треугольниках',
    text: `В треугольниках ABC и DEF известно: AB = DE = ${a5} см, BC = EF = ${b5} см, ∠B = ∠E. BM — медиана треугольника ABC, EN — медиана треугольника DEF. BM = ${BM5} см.`,
    task: `Укажи признак равенства треугольников и найди длину медианы EN (в см).`,
    correct: String(BM5),
    correctSign: 'I',
    formulaHTML: `△ABC = △DEF (по I признаку: AB=DE, BC=EF, ∠B=∠E)<br>В равных треугольниках соответственные медианы равны<br>EN = BM = ${BM5} см`,
    formulaText: `△ABC = △DEF (I признак); EN = BM = ${BM5}`,
    explanation: `По I признаку △ABC = △DEF. В равных треугольниках все соответственные элементы равны, в том числе медианы. Значит EN = BM = ${BM5} см.`
  });

  return shuffle(problems);
}

function generateQuestions() {
  const theory = generateTheoryQuestions();
  const problems = generateProblems();
  return [...theory, ...problems];
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let startTime = new Date();
let endTime = null;
let timerInterval = null;
let selectedOption = null;
let selectedSign = null;

function levelName(level) {
  if (level === 'base') return 'Базовый';
  if (level === 'advanced') return 'Повышенный';
  return 'Высокий';
}
function levelClass(level) {
  if (level === 'base') return 'level-base';
  if (level === 'advanced') return 'level-advanced';
  return 'level-high';
}

const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function startGlobalTimer() {
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);
}

function showRegistration() {
  progressWrap.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Работа по геометрии</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом работы
      </p>
      <div class="form-group">
        <label for="lastName">Фамилия *</label>
        <input type="text" id="lastName" placeholder="Иванов" autocomplete="off">
        <div class="form-error" id="lastNameError">Введи фамилию</div>
      </div>
      <div class="form-group">
        <label for="firstName">Имя *</label>
        <input type="text" id="firstName" placeholder="Иван" autocomplete="off">
        <div class="form-error" id="firstNameError">Введи имя</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать работу →</button>
      </div>
      <div class="notice">
        ⚠️ Тебе предстоит выполнить <strong>9 заданий</strong> по теме «Признаки равенства треугольников»:<br>
        • <strong>Блок «Теория»</strong> — 4 вопроса (выбор формулировки)<br>
        • <strong>Блок «Задачи»</strong> — 5 задач разного уровня:<br>
        &nbsp;&nbsp;— <span class="q-level level-base" style="margin-left:0;">Базовый</span> 2 задачи<br>
        &nbsp;&nbsp;— <span class="q-level level-advanced" style="margin-left:0;">Повышенный</span> 2 задачи<br>
        &nbsp;&nbsp;— <span class="q-level level-high" style="margin-left:0;">Высокий</span> 1 задача<br><br>
        📌 В задачах нужно <strong>выбрать признак равенства</strong> и ввести числовой ответ.<br>
        📌 При каждом запуске формируются <strong>новые задания</strong>.<br>
        📌 После завершения файл со статистикой будет <strong>автоматически скачан</strong>.<br>
        ⏱ <strong>Время отсчитывается с момента открытия страницы</strong>.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
  document.getElementById('firstName').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') startTest();
  });
}

function startTest() {
  const lastName = document.getElementById('lastName').value.trim();
  const firstName = document.getElementById('firstName').value.trim();

  let valid = true;
  if (lastName.length < 2) {
    document.getElementById('lastNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('lastNameError').classList.remove('show');
  }
  if (firstName.length < 2) {
    document.getElementById('firstNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('firstNameError').classList.remove('show');
  }
  if (!valid) return;

  student = { lastName, firstName };
  // При каждом запуске — новые задания
  questions = generateQuestions();
  current = 0;
  score = 0;
  answers = [];

  progressWrap.style.display = 'block';
  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  selectedOption = null;
  selectedSign = null;
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-level ${levelClass(q.level)}">${levelName(q.level)}</span>
      <span class="q-block">${q.block}</span>
      <span class="q-level" style="background:#edf2ff; color:#667eea;">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>`;

  if (q.type === 'theory') {
    html += `<div class="options" id="options">`;
    q.options.forEach((opt, i) => {
      html += `<button class="option" data-idx="${i}">${opt}</button>`;
    });
    html += `</div>`;
  } else {
    html += `<div class="q-task">🎯 ${q.task}</div>`;
    html += `<div class="sign-section">
      <div class="sign-section-title">📌 Выбери признак равенства треугольников:</div>
      <div class="sign-options" id="signOptions">
        <label class="sign-option" data-sign="I">
          <input type="radio" name="sign" value="I">
          <span><span class="sign-label">I</span>По двум сторонам и углу между ними</span>
        </label>
        <label class="sign-option" data-sign="II">
          <input type="radio" name="sign" value="II">
          <span><span class="sign-label">II</span>По стороне и двум прилежащим углам</span>
        </label>
        <label class="sign-option" data-sign="III">
          <input type="radio" name="sign" value="III">
          <span><span class="sign-label">III</span>По трём сторонам</span>
        </label>
      </div>
    </div>`;
    html += `<input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">`;
  }

  html += `<div class="btn-row">
    <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
  </div>
  <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const checkBtn = document.getElementById('checkBtn');

  if (q.type === 'theory') {
    document.querySelectorAll('.option').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.option').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        selectedOption = btn.textContent;
        checkBtn.disabled = false;
      });
    });
  } else {
    document.querySelectorAll('.sign-option').forEach(opt => {
      opt.addEventListener('click', () => {
        document.querySelectorAll('.sign-option').forEach(o => o.classList.remove('selected'));
        opt.classList.add('selected');
        opt.querySelector('input').checked = true;
        selectedSign = opt.dataset.sign;
        updateCheckBtnState();
      });
    });

    const input = document.getElementById('userInput');
    const updateCheckBtnState = () => {
      checkBtn.disabled = !(input.value.trim() && selectedSign);
    };
    input.addEventListener('input', updateCheckBtnState);
    input.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    input.focus();
  }

  checkBtn.addEventListener('click', checkAnswer);
}

function normalizeAnswer(s) {
  return s.trim().replace(/\s+/g, '').replace(',', '.');
}

function checkAnswer() {
  const q = questions[current];
  let isCorrect = false;
  let userAnswer = '';
  let signStatus = 'n/a';

  if (q.type === 'theory') {
    userAnswer = selectedOption;
    isCorrect = userAnswer === q.correct;
    document.querySelectorAll('.option').forEach(btn => {
      btn.style.pointerEvents = 'none';
      if (btn.textContent === q.correct) {
        btn.style.background = '#c6f6d5';
        btn.style.borderColor = '#38a169';
      } else if (btn.classList.contains('selected') && !isCorrect) {
        btn.style.background = '#fed7d7';
        btn.style.borderColor = '#e53e3e';
      }
    });
  } else {
    const input = document.getElementById('userInput');
    userAnswer = normalizeAnswer(input.value);
    input.disabled = true;

    const correctNorm = normalizeAnswer(q.correct);
    const userNum = parseFloat(userAnswer);
    const correctNum = parseFloat(correctNorm);

    let numCorrect = false;
    if (userAnswer === correctNorm) {
      numCorrect = true;
    } else if (!isNaN(userNum) && !isNaN(correctNum) && Math.abs(userNum - correctNum) < 1e-6) {
      numCorrect = true;
    }

    const signCorrect = (selectedSign === q.correctSign);
    signStatus = signCorrect ? 'ok' : 'no';

    input.style.borderColor = numCorrect ? '#38a169' : '#e53e3e';
    input.style.background = numCorrect ? '#c6f6d5' : '#fed7d7';

    document.querySelectorAll('.sign-option').forEach(opt => {
      opt.style.pointerEvents = 'none';
      if (opt.dataset.sign === q.correctSign) {
        opt.style.background = '#c6f6d5';
        opt.style.borderColor = '#38a169';
      } else if (opt.classList.contains('selected') && !signCorrect) {
        opt.style.background = '#fed7d7';
        opt.style.borderColor = '#e53e3e';
      }
    });

    isCorrect = numCorrect && signCorrect;

    q._numCorrect = numCorrect;
    q._signCorrect = signCorrect;
    q._userSign = selectedSign;
  }

  if (isCorrect) score++;

  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    block: q.block,
    level: q.level,
    topic: q.topic,
    sign: q.correctSign || '—',
    userSign: q._userSign || '—',
    signStatus: signStatus,
    numCorrect: q._numCorrect !== undefined ? q._numCorrect : isCorrect,
    question: q.text + (q.task ? ' ' + q.task : ''),
    formula: q.formulaText,
    explanation: q.explanation
  });

  const feedback = document.getElementById('feedback');

  if (q.type === 'theory') {
    feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
    feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
      ${!isCorrect ? `Правильная формулировка: <strong>${q.correct}</strong><br>` : ''}
      ${q.explanation}`;
  } else {
    let feedbackClass = 'wrong';
    let statusLine = '';
    if (q._numCorrect && q._signCorrect) {
      feedbackClass = 'correct';
      statusLine = `<strong>✅ Полностью верно! И ответ, и признак выбраны правильно.</strong>`;
    } else if (q._numCorrect && !q._signCorrect) {
      feedbackClass = 'partial';
      statusLine = `<strong>⚠️ Частично верно.</strong> Числовой ответ правильный, но признак выбран неверно.`;
    } else if (!q._numCorrect && q._signCorrect) {
      feedbackClass = 'partial';
      statusLine = `<strong>⚠️ Частично верно.</strong> Признак выбран правильно, но числовой ответ неверен.`;
    } else {
      feedbackClass = 'wrong';
      statusLine = `<strong>❌ Неверно.</strong> И признак, и ответ выбраны неправильно.`;
    }

    feedback.className = 'feedback ' + feedbackClass;
    feedback.innerHTML = `${statusLine}
      <div>
        <span class="sign-result ${q._signCorrect ? 'ok' : 'no'}">
          Признак: ${q._signCorrect ? '✓ верно' : '✗ неверно'}
        </span>
        ${!q._signCorrect ? ` (ты выбрал: ${SIGNS_SHORT[q._userSign] || '—'}, правильно: ${SIGNS_SHORT[q.correctSign]})` : ''}
      </div>
      ${!q._numCorrect ? `<div>Числовой ответ: <strong>${q.correct}</strong> (твой: ${userAnswer})</div>` : ''}
      <div class="formula">${q.formulaHTML}</div><br>
      ${q.explanation}`;
  }

  const btnRow = document.querySelector('.btn-row');
  const isLast = current === questions.length - 1;
  btnRow.innerHTML = `<button class="btn btn-primary" id="nextBtn">${isLast ? 'Показать результат' : 'Далее →'}</button>`;
  document.getElementById('nextBtn').addEventListener('click', () => {
    current++;
    if (current < questions.length) renderQuestion();
    else showResult();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function buildFileContent() {
  const elapsedSec = Math.floor((endTime - startTime) / 1000);
  const percent = (score / questions.length) * 100;

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const signStats = { I: { total: 0, correct: 0 }, II: { total: 0, correct: 0 }, III: { total: 0, correct: 0 } };
  answers.forEach(a => {
    if (a.sign !== '—') {
      signStats[a.sign].total++;
      if (a.signStatus === 'ok') signStats[a.sign].correct++;
    }
  });

  let c = `====================================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Предмет: Геометрия\n`;
  c += `  Тема: Признаки равенства треугольников\n`;
  c += `  Класс: 7\n`;
  c += `====================================================\n\n`;
  c += `УЧЕНИК(ЦА)\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `  Дата:    ${formatDate(endTime)}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Страница открыта: ${formatDateTime(startTime)}\n`;
  c += `  Работа завершена: ${formatDateTime(endTime)}\n`;
  c += `  Общее время:      ${formatTime(elapsedSec)}\n`;
  c += `  (включая время регистрации)\n`;
  c += `\n`;
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Полностью верных заданий: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО УРОВНЯМ\n`;
  c += `  Базовый (6 заданий):        ${byLevel.base.correct} / ${byLevel.base.total}\n`;
  c += `  Повышенный (2 задания):     ${byLevel.advanced.correct} / ${byLevel.advanced.total}\n`;
  c += `  Высокий (1 задание):        ${byLevel.high.correct} / ${byLevel.high.total}\n`;
  c += `\n`;
  c += `ВЫБОР ПРИЗНАКА РАВЕНСТВА (по задачам)\n`;
  c += `  I признак:   ${signStats.I.correct} из ${signStats.I.total} верно\n`;
  c += `  II признак:  ${signStats.II.correct} из ${signStats.II.total} верно\n`;
  c += `  III признак: ${signStats.III.correct} из ${signStats.III.total} верно\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${a.block} / ${levelName(a.level)} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    if (a.sign !== '—') {
      c += `  Правильный признак: ${SIGNS[a.sign]}\n`;
      c += `  Выбранный признак:  ${a.userSign !== '—' ? SIGNS[a.userSign] : '(не выбран)'}\n`;
      c += `  Признак: ${a.signStatus === 'ok' ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
    }
    c += `  Решение: ${a.formula}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Итог: ${a.correct ? 'ПОЛНОСТЬЮ ВЕРНО' : (a.numCorrect || a.signStatus === 'ok' ? 'ЧАСТИЧНО ВЕРНО' : 'НЕВЕРНО')}\n`;
  });
  c += `\n====================================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `====================================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_7класс_геометрия_треугольники.txt`;
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  return fileName;
}

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const signStats = { I: { total: 0, correct: 0 }, II: { total: 0, correct: 0 }, III: { total: 0, correct: 0 } };
  answers.forEach(a => {
    if (a.sign !== '—') {
      signStats[a.sign].total++;
      if (a.signStatus === 'ok') signStats[a.sign].correct++;
    }
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задания выполнены верно! Ты отлично знаешь признаки равенства треугольников.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо владеешь темой. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори признаки равенства треугольников и их применение в задачах.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить формулировки признаков равенства треугольников и научиться их распознавать.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о признаках равенства треугольников и попробуй ещё раз.'; }

  let details = answers.map((a, i) => {
    let statusClass = a.correct ? 'status-ok' : 'status-no';
    let statusText = a.correct ? '✓ Верно' : '✗ Неверно';
    if (!a.correct && (a.numCorrect || a.signStatus === 'ok')) {
      statusClass = 'status-partial';
      statusText = '◐ Частично';
    }
    return `
    <div class="result-item">
      <span>№ ${i + 1} <span style="color:#718096; font-size:12px;">(${a.block} / ${a.topic})</span></span>
      <span class="${statusClass}">${statusText}</span>
    </div>`;
  }).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик(ца):</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Дата:</strong> ${formatDate(endTime)}</div>
        <div><strong>Страница открыта:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Работа завершена:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Общее время:</strong> ${formatTime(elapsedSec)} <span style="font-size:12px; color:#718096;">(включая регистрацию)</span></div>
        <div><strong>Полностью верных заданий:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По уровням:</strong><br>
          <span class="q-level level-base">Базовый</span> ${byLevel.base.correct} / ${byLevel.base.total} &nbsp;
          <span class="q-level level-advanced">Повышенный</span> ${byLevel.advanced.correct} / ${byLevel.advanced.total} &nbsp;
          <span class="q-level level-high">Высокий</span> ${byLevel.high.correct} / ${byLevel.high.total}
        </div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>Выбор признака (по задачам):</strong><br>
          <span style="background:#ed8936; color:#fff; padding:2px 8px; border-radius:10px; font-size:11px; font-weight:700;">I</span> ${signStats.I.correct} / ${signStats.I.total} &nbsp;
          <span style="background:#ed8936; color:#fff; padding:2px 8px; border-radius:10px; font-size:11px; font-weight:700;">II</span> ${signStats.II.correct} / ${signStats.II.total} &nbsp;
          <span style="background:#ed8936; color:#fff; padding:2px 8px; border-radius:10px; font-size:11px; font-weight:700;">III</span> ${signStats.III.correct} / ${signStats.III.total}
        </div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br>
        Файл сохранён в папку «Загрузки» на твоём устройстве.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз (с новыми заданиями)</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    startTime = new Date();
    startGlobalTimer();
    showRegistration();
  });
}

// ============ СТАРТ ============
startGlobalTimer();
showRegistration();
</script>
</body>
</html>
