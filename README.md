<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AP Seminar EOC Study Guide</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0d1b2a;
    --ink: #1a2e42;
    --teal: #1a8c7e;
    --teal-light: #23b5a3;
    --gold: #e8a838;
    --gold-light: #f7c96b;
    --cream: #fdf8f0;
    --rose: #d9534f;
    --blue-soft: #e8f4f8;
    --teal-soft: #e6f7f5;
    --gold-soft: #fef8ec;
    --rose-soft: #fdf0ef;
    --text: #1a2e42;
    --muted: #5a7080;
    --border: #d4e0e8;
    --white: #ffffff;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    min-height: 100vh;
  }

  /* HEADER */
  header {
    background: var(--navy);
    color: white;
    padding: 2.5rem 2rem 2rem;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  header::before {
    content: '';
    position: absolute;
    top: -60px; right: -60px;
    width: 200px; height: 200px;
    border-radius: 50%;
    background: rgba(26,140,126,0.18);
  }
  header::after {
    content: '';
    position: absolute;
    bottom: -40px; left: -40px;
    width: 140px; height: 140px;
    border-radius: 50%;
    background: rgba(232,168,56,0.12);
  }
  header h1 {
    font-family: 'Playfair Display', serif;
    font-size: 2.2rem;
    font-weight: 900;
    letter-spacing: -0.5px;
    margin-bottom: 0.4rem;
  }
  header p {
    font-size: 0.95rem;
    color: rgba(255,255,255,0.65);
    font-weight: 300;
    letter-spacing: 0.5px;
  }

  .score-banner {
    display: flex;
    gap: 1rem;
    justify-content: center;
    margin-top: 1.4rem;
    flex-wrap: wrap;
  }
  .score-pill {
    background: rgba(255,255,255,0.12);
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 999px;
    padding: 0.35rem 1rem;
    font-size: 0.82rem;
    font-weight: 500;
    color: rgba(255,255,255,0.9);
    letter-spacing: 0.3px;
  }
  .score-pill span { color: var(--gold-light); font-weight: 700; }

  /* TABS */
  .tabs-wrapper {
    background: var(--ink);
    display: flex;
    gap: 0;
    overflow-x: auto;
    scrollbar-width: none;
    border-bottom: 3px solid var(--teal);
  }
  .tabs-wrapper::-webkit-scrollbar { display: none; }

  .tab-btn {
    flex-shrink: 0;
    background: none;
    border: none;
    color: rgba(255,255,255,0.5);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.83rem;
    font-weight: 600;
    letter-spacing: 0.4px;
    padding: 0.9rem 1.5rem;
    cursor: pointer;
    border-bottom: 3px solid transparent;
    margin-bottom: -3px;
    transition: all 0.2s;
    white-space: nowrap;
  }
  .tab-btn:hover { color: rgba(255,255,255,0.8); }
  .tab-btn.active {
    color: white;
    border-bottom-color: var(--teal-light);
    background: rgba(26,140,126,0.15);
  }

  /* CONTENT */
  .content {
    max-width: 860px;
    margin: 0 auto;
    padding: 2rem 1.5rem 4rem;
  }

  .tab-panel { display: none; }
  .tab-panel.active { display: block; }

  /* SECTION CARDS */
  .card {
    background: white;
    border-radius: 14px;
    padding: 1.6rem;
    margin-bottom: 1.4rem;
    border: 1px solid var(--border);
    box-shadow: 0 2px 8px rgba(13,27,42,0.05);
  }

  .card-header {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 1.1rem;
  }
  .card-icon {
    width: 38px; height: 38px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem;
    flex-shrink: 0;
  }
  .icon-teal { background: var(--teal-soft); }
  .icon-gold { background: var(--gold-soft); }
  .icon-rose { background: var(--rose-soft); }
  .icon-blue { background: var(--blue-soft); }

  .card-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--ink);
  }
  .card-subtitle {
    font-size: 0.78rem;
    color: var(--muted);
    font-weight: 500;
    margin-top: 0.15rem;
  }

  /* STEP LIST */
  .steps { list-style: none; }
  .steps li {
    display: flex;
    gap: 0.85rem;
    margin-bottom: 0.85rem;
    align-items: flex-start;
    font-size: 0.9rem;
    line-height: 1.55;
    color: var(--text);
  }
  .step-num {
    width: 24px; height: 24px;
    border-radius: 50%;
    background: var(--navy);
    color: white;
    font-size: 0.72rem;
    font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    margin-top: 1px;
  }
  .step-num.teal { background: var(--teal); }
  .step-num.gold { background: #c68a1a; }
  .step-num.rose { background: var(--rose); }

  /* BULLETS */
  .bullets { list-style: none; }
  .bullets li {
    padding: 0.45rem 0 0.45rem 1.4rem;
    position: relative;
    font-size: 0.9rem;
    line-height: 1.5;
    color: var(--text);
    border-bottom: 1px solid #f0f4f7;
  }
  .bullets li:last-child { border-bottom: none; }
  .bullets li::before {
    content: '→';
    position: absolute; left: 0;
    color: var(--teal);
    font-weight: 700;
    font-size: 0.85rem;
  }

  /* HIGHLIGHT BOX */
  .highlight {
    border-radius: 10px;
    padding: 1rem 1.2rem;
    margin: 1rem 0;
    font-size: 0.88rem;
    line-height: 1.6;
  }
  .highlight.teal { background: var(--teal-soft); border-left: 4px solid var(--teal); }
  .highlight.gold { background: var(--gold-soft); border-left: 4px solid var(--gold); }
  .highlight.rose { background: var(--rose-soft); border-left: 4px solid var(--rose); }
  .highlight.blue { background: var(--blue-soft); border-left: 4px solid #3a9bbf; }

  .highlight strong { color: var(--ink); display: block; margin-bottom: 0.3rem; font-size: 0.82rem; text-transform: uppercase; letter-spacing: 0.5px; }

  /* EXAMPLE BOX */
  .example-box {
    background: #f7fafc;
    border: 1px dashed var(--border);
    border-radius: 10px;
    padding: 1rem 1.2rem;
    margin: 0.8rem 0;
    font-size: 0.87rem;
    line-height: 1.6;
    color: #2d4a5e;
    font-style: italic;
  }
  .example-box .label {
    font-style: normal;
    font-weight: 700;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: var(--teal);
    display: block;
    margin-bottom: 0.4rem;
  }

  /* GRID */
  .two-col {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin: 0.8rem 0;
  }
  @media (max-width: 600px) { .two-col { grid-template-columns: 1fr; } }

  .mini-card {
    background: #f7fafc;
    border-radius: 10px;
    padding: 0.9rem 1rem;
    border: 1px solid var(--border);
  }
  .mini-card h4 {
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: var(--muted);
    margin-bottom: 0.5rem;
  }
  .mini-card p, .mini-card li {
    font-size: 0.85rem;
    line-height: 1.5;
    color: var(--text);
  }
  .mini-card ul { list-style: none; }
  .mini-card ul li { padding: 0.2rem 0 0.2rem 1rem; position: relative; }
  .mini-card ul li::before { content: '•'; position: absolute; left: 0; color: var(--teal); }

  /* TIMER SECTION */
  .timer-row {
    display: flex;
    gap: 0.8rem;
    flex-wrap: wrap;
    margin: 0.5rem 0;
  }
  .timer-chip {
    background: var(--navy);
    color: white;
    border-radius: 8px;
    padding: 0.55rem 0.9rem;
    font-size: 0.82rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.2rem;
    flex: 1;
    min-width: 120px;
    text-align: center;
  }
  .timer-chip .time { font-family: 'DM Mono', monospace; font-size: 1.15rem; font-weight: 500; color: var(--gold-light); }
  .timer-chip .label { font-size: 0.72rem; color: rgba(255,255,255,0.65); }

  /* TAG */
  .tag {
    display: inline-block;
    border-radius: 999px;
    padding: 0.2rem 0.7rem;
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.4px;
    margin-right: 0.3rem;
  }
  .tag.teal { background: var(--teal-soft); color: var(--teal); }
  .tag.gold { background: var(--gold-soft); color: #8a5e00; }
  .tag.rose { background: var(--rose-soft); color: var(--rose); }

  /* POINTS BADGE */
  .pts {
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
    background: var(--gold);
    color: var(--navy);
    border-radius: 999px;
    padding: 0.2rem 0.7rem;
    font-size: 0.75rem;
    font-weight: 800;
    margin-left: 0.5rem;
  }

  /* DIVIDER */
  .divider {
    height: 1px;
    background: var(--border);
    margin: 1.1rem 0;
  }

  h3.section-label {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--ink);
    margin-bottom: 0.7rem;
    padding-bottom: 0.4rem;
    border-bottom: 2px solid var(--teal-soft);
  }

  /* EVIDENCE TYPES TABLE */
  .ev-table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
  .ev-table th {
    background: var(--navy);
    color: white;
    padding: 0.5rem 0.8rem;
    text-align: left;
    font-size: 0.75rem;
    letter-spacing: 0.3px;
  }
  .ev-table td {
    padding: 0.55rem 0.8rem;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
    line-height: 1.45;
    color: var(--text);
  }
  .ev-table tr:last-child td { border-bottom: none; }
  .ev-table tr:nth-child(even) td { background: #f7fafc; }

  /* RUBRIC MINI */
  .rubric-row {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0.5rem;
    margin: 0.8rem 0;
  }
  @media (max-width: 560px) { .rubric-row { grid-template-columns: repeat(2, 1fr); } }
  .rubric-cell {
    border-radius: 8px;
    padding: 0.65rem 0.7rem;
    font-size: 0.78rem;
    text-align: center;
    border: 1px solid var(--border);
  }
  .rubric-cell .score { font-size: 1.1rem; font-weight: 800; font-family: 'DM Mono', monospace; margin-bottom: 0.2rem; }
  .rubric-cell .desc { font-size: 0.72rem; color: var(--muted); line-height: 1.35; }
  .rubric-cell.r0 { background: #fdf0ef; } .rubric-cell.r0 .score { color: var(--rose); }
  .rubric-cell.r1 { background: var(--gold-soft); } .rubric-cell.r1 .score { color: #c68a1a; }
  .rubric-cell.r2 { background: var(--blue-soft); } .rubric-cell.r2 .score { color: #2a7aaa; }
  .rubric-cell.r3 { background: var(--teal-soft); } .rubric-cell.r3 .score { color: var(--teal); }

  /* CHECKLIST */
  .checklist { list-style: none; }
  .checklist li {
    display: flex;
    align-items: flex-start;
    gap: 0.6rem;
    padding: 0.5rem 0;
    border-bottom: 1px solid #f0f4f7;
    font-size: 0.88rem;
    line-height: 1.5;
  }
  .checklist li:last-child { border-bottom: none; }
  .check-box {
    width: 20px; height: 20px;
    border-radius: 5px;
    border: 2px solid var(--border);
    flex-shrink: 0;
    margin-top: 1px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.15s;
    background: white;
  }
  .check-box.checked { background: var(--teal); border-color: var(--teal); }
  .check-box.checked::after { content: '✓'; color: white; font-size: 0.7rem; font-weight: 800; }
  .checklist li.done .text { text-decoration: line-through; color: var(--muted); }

  /* FORMULA */
  .formula {
    background: var(--navy);
    color: white;
    border-radius: 10px;
    padding: 1rem 1.2rem;
    font-family: 'DM Mono', monospace;
    font-size: 0.88rem;
    line-height: 1.7;
    margin: 0.8rem 0;
  }
  .formula .var { color: var(--gold-light); }
  .formula .op { color: var(--teal-light); }

  p.note {
    font-size: 0.8rem;
    color: var(--muted);
    line-height: 1.5;
    margin-top: 0.5rem;
  }
</style>
</head>
<body>

<header>
  <h1>AP Seminar EOC Study Guide</h1>
  <p>End-of-Course Exam · Parts A & B · Quick Reference</p>
  <div class="score-banner">
    <div class="score-pill">Part A: Argument Analysis <span>13.5%</span> of AP Score</div>
    <div class="score-pill">Part B: Synthesis Essay <span>31.5%</span> of AP Score</div>
    <div class="score-pill">Total Points <span>21 pts (A) + 24 pts (B)</span></div>
  </div>
</header>

<div class="tabs-wrapper">
  <button class="tab-btn active" onclick="showTab('overview')">📋 Overview</button>
  <button class="tab-btn" onclick="showTab('a1')">Part A · Q1 Argument</button>
  <button class="tab-btn" onclick="showTab('a2')">Part A · Q2 Reasoning</button>
  <button class="tab-btn" onclick="showTab('a3')">Part A · Q3 Evidence</button>
  <button class="tab-btn" onclick="showTab('b')">Part B · Essay</button>
  <button class="tab-btn" onclick="showTab('checklist')">✅ Exam Checklist</button>
</div>

<div class="content">

  <!-- OVERVIEW -->
  <div id="tab-overview" class="tab-panel active">

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-teal">⏱️</div>
        <div>
          <div class="card-title">Time Breakdown</div>
          <div class="card-subtitle">Stick to these — don't let one section eat your time</div>
        </div>
      </div>
      <div class="timer-row">
        <div class="timer-chip"><span class="time">35–40 min</span><span class="label">Part A Total</span></div>
        <div class="timer-chip"><span class="time">80–90 min</span><span class="label">Part B Total</span></div>
      </div>
      <div class="divider"></div>
      <div style="font-weight:600;font-size:0.85rem;margin-bottom:0.6rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.4px;">Part B Suggested Breakdown</div>
      <div class="timer-row">
        <div class="timer-chip"><span class="time">20 min</span><span class="label">Read & Annotate Sources</span></div>
        <div class="timer-chip"><span class="time">10 min</span><span class="label">Plan Your Essay</span></div>
        <div class="timer-chip"><span class="time">50 min</span><span class="label">Write Your Essay</span></div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-gold">🎯</div>
        <div>
          <div class="card-title">Point Totals at a Glance</div>
          <div class="card-subtitle">Know what each question is worth before you start</div>
        </div>
      </div>
      <div class="two-col">
        <div class="mini-card">
          <h4>Part A</h4>
          <ul>
            <li>Q1 – Argument/Thesis → <strong>3 pts</strong></li>
            <li>Q2 – Line of Reasoning → <strong>6 pts</strong></li>
            <li>Q3 – Evidence Evaluation → <strong>6 pts</strong></li>
          </ul>
        </div>
        <div class="mini-card">
          <h4>Part B</h4>
          <ul>
            <li>Row 1 – Establish Argument → <strong>6 pts</strong></li>
            <li>Row 2 – Line of Reasoning → <strong>6 pts</strong></li>
            <li>Row 3 – Select & Use Evidence → <strong>6 pts</strong></li>
            <li>Row 4 – Apply Conventions → <strong>6 pts</strong></li>
          </ul>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-rose">🔑</div>
        <div>
          <div class="card-title">Golden Rules (Read These First!)</div>
          <div class="card-subtitle">The most common mistakes — avoid these</div>
        </div>
      </div>
      <ul class="bullets">
        <li>Q1 should be <strong>2–3 sentences max</strong>. More is not better.</li>
        <li>Claims must be <strong>debatable</strong> — evidence is not a claim.</li>
        <li>Always name your sources by <strong>author/title</strong>, not "Source A says..."</li>
        <li>For Part B, your thesis must present a perspective <strong>not found in any source</strong>.</li>
        <li>A counterargument paragraph is <strong>required</strong> for a high score in Part B.</li>
        <li>Anecdotal evidence is <strong>always the weakest</strong> — never credible, sometimes relevant.</li>
        <li>Statistical evidence needs: <em>who gathered it, when, and sample size</em> to be credible.</li>
      </ul>
    </div>

  </div>

  <!-- Q1 -->
  <div id="tab-a1" class="tab-panel">

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-teal">1️⃣</div>
        <div>
          <div class="card-title">Question 1: Identify the Argument <span class="pts">3 pts</span></div>
          <div class="card-subtitle">Write AFTER you do Q2 — it's easier once you've read the claims</div>
        </div>
      </div>

      <div class="highlight teal">
        <strong>💡 The Secret Strategy</strong>
        Do Q2 first. List the claims as you read. Then look for 3 common "buckets" — those become your argument components. Come back and write Q1 last.
      </div>

      <div class="divider"></div>
      <h3 class="section-label">What to Include</h3>
      <ul class="steps">
        <li><span class="step-num teal">1</span><span>Find <strong>2–3 distinct components</strong> of the argument: What is the author claiming? Why? What do they want us to do?</span></li>
        <li><span class="step-num teal">2</span><span>Frame it as a <strong>"because" statement</strong> OR as an argument/counter-argument structure.</span></li>
        <li><span class="step-num teal">3</span><span>Include at least one <strong>specific detail</strong> — not vague. ("Fast fashion companies should reduce synthetic fibers" not just "companies should do better.")</span></li>
        <li><span class="step-num teal">4</span><span>Keep it to <strong>3–4 lines or 1–2 complex sentences</strong>. Do NOT write a paragraph.</span></li>
      </ul>

      <div class="divider"></div>
      <h3 class="section-label">Sentence Formulas</h3>
      <div class="formula">
        <span class="op">Option A (Because):</span><br>
        [<span class="var">Position/What</span>] because [<span class="var">Reasons/Claims</span>], resulting in [<span class="var">Outcome/So What</span>].

        <br><br>
        <span class="op">Option B (While/Others):</span><br>
        While some argue [<span class="var">opposing view</span>], [<span class="var">author</span>] asserts [<span class="var">main claim</span>] because [<span class="var">reasons</span>].

        <br><br>
        <span class="op">Option C (To/Author):</span><br>
        To [<span class="var">desired outcome</span>], the author argues [<span class="var">position</span>] because [<span class="var">claims</span>].
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Sample High-Scoring Responses</h3>
      <div class="example-box">
        <span class="label">Example ✓</span>
        Writing by hand should be taught alongside keyboarding because it activates the brain, improving memory and impulse control, enhances compositional skills, and helps students perform better academically.
      </div>
      <div class="example-box">
        <span class="label">Example ✓</span>
        While some argue that capitalism promotes economic growth through competition, others assert that capitalism generates and perpetuates economic inequality among citizens, requiring systemic reform.
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Rubric Snapshot</h3>
      <div class="rubric-row">
        <div class="rubric-cell r0"><div class="score">0</div><div class="desc">Irrelevant or just restates the title</div></div>
        <div class="rubric-cell r1"><div class="score">1</div><div class="desc">Misidentifies the argument or very vague</div></div>
        <div class="rubric-cell r2"><div class="score">2</div><div class="desc">Gets part of it right but omits or overgeneralizes</div></div>
        <div class="rubric-cell r3"><div class="score">3</div><div class="desc">All components, accurate, shows full understanding</div></div>
      </div>
    </div>

  </div>

  <!-- Q2 -->
  <div id="tab-a2" class="tab-panel">

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-blue">🧠</div>
        <div>
          <div class="card-title">Question 2: Line of Reasoning <span class="pts">6 pts</span></div>
          <div class="card-subtitle">How does the author build the argument from one idea to the next?</div>
        </div>
      </div>

      <div class="highlight gold">
        <strong>⚡ List as You Read</strong>
        Write claims down as you read the source. Don't wait until the end. Then go back and weave in "connection language" to link them.
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Minimum Requirements</h3>
      <div class="two-col">
        <div class="mini-card">
          <h4>Claims</h4>
          <p>Identify at least <strong>5–6 claims</strong>. Use sequence words to introduce each one.<br><br>Claims must be <strong>debatable</strong> — if it's a fact or statistic, it's evidence, not a claim.</p>
        </div>
        <div class="mini-card">
          <h4>Connections (LOR)</h4>
          <p>Explain <strong>how</strong> each claim connects to the next and to the thesis. What does it do? What is its function?</p>
        </div>
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Sequence Words to Use</h3>
      <div style="display:flex;flex-wrap:wrap;gap:0.4rem;margin:0.5rem 0;">
        <span class="tag teal">First</span><span class="tag teal">Second</span><span class="tag teal">Third</span>
        <span class="tag gold">Then</span><span class="tag gold">Next</span><span class="tag gold">Additionally</span>
        <span class="tag rose">However</span><span class="tag rose">Finally</span><span class="tag rose">Ultimately</span>
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Connection Language (LOR Phrases)</h3>
      <ul class="bullets">
        <li>Opens with a hypothetical or statistical anecdote <em>to establish significance</em></li>
        <li>Establishes context or criteria <em>in order to frame the problem</em></li>
        <li>Identifies a cause… then shows the effect</li>
        <li>Compares / contrasts two perspectives</li>
        <li>Presents a problem, then offers a solution</li>
        <li>Introduces a counterargument, then refutes it</li>
        <li>Acknowledges a limitation or shortcoming</li>
        <li>Builds additional reasons to prove the thesis</li>
        <li>Discusses broader implications of the topic</li>
      </ul>

      <div class="divider"></div>
      <h3 class="section-label">Example Response (Libraries article)</h3>
      <div class="example-box">
        <span class="label">Model LOR Response</span>
        <strong>First,</strong> the author establishes her overarching argument that libraries are essential democratic institutions. <strong>She then introduces the problem</strong> that there is an inequality of access to technology that libraries help bridge. <strong>Building on this,</strong> she argues that America is starving its libraries through underfunding, which prevents them from serving all communities. <strong>She then provides an example</strong> that because of poor funding, libraries are physically deteriorating and cannot fulfill their democratic function. <strong>She further expands</strong> her argument by claiming libraries provide critical services — ESL programs, internet access, literacy support — especially for marginalized communities. <strong>Finally, she refutes</strong> the counterargument that funding libraries is too expensive by arguing libraries actually generate economic value for communities.
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Rubric Snapshot</h3>
      <div class="rubric-row">
        <div class="rubric-cell r0"><div class="score">0</div><div class="desc">No claims identified accurately</div></div>
        <div class="rubric-cell r1"><div class="score">2</div><div class="desc">Only 1 claim; no connections</div></div>
        <div class="rubric-cell r2"><div class="score">4</div><div class="desc">Several claims, superficial connections</div></div>
        <div class="rubric-cell r3"><div class="score">6</div><div class="desc">Most claims + clear connections showing how they build the argument</div></div>
      </div>
    </div>

  </div>

  <!-- Q3 -->
  <div id="tab-a3" class="tab-panel">

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-rose">🔬</div>
        <div>
          <div class="card-title">Question 3: Evaluate the Evidence <span class="pts">6 pts</span></div>
          <div class="card-subtitle">Aim to fully evaluate at least 2–3 pieces. Be specific — never vague.</div>
        </div>
      </div>

      <div class="highlight rose">
        <strong>🚨 Biggest Mistake</strong>
        Don't say "This is relevant because it connects to the argument." That earns 0. You must explain <em>specifically</em> what in the evidence connects to <em>what part</em> of the argument.
      </div>

      <div class="divider"></div>
      <h3 class="section-label">For Each Piece of Evidence, Cover 3 Things:</h3>
      <ul class="steps">
        <li><span class="step-num rose">R</span><span><strong>Relevance:</strong> How does this specific piece connect to this specific claim or argument? Name both.</span></li>
        <li><span class="step-num rose">C</span><span><strong>Credibility:</strong> Who is the source? What are their credentials? Are they an expert <em>in this specific field</em>?</span></li>
        <li><span class="step-num rose">E</span><span><strong>Effectiveness:</strong> Does this evidence actually prove the author's point? Is it effective, partially effective, or ineffective?</span></li>
      </ul>

      <div class="divider"></div>
      <h3 class="section-label">Credibility by Evidence Type</h3>
      <table class="ev-table">
        <tr>
          <th>Evidence Type</th>
          <th>To Be Credible, It Needs…</th>
          <th>If Missing…</th>
        </tr>
        <tr>
          <td><strong>Authority</strong></td>
          <td>PhD, publications, or work experience in <em>this specific field</em></td>
          <td>"Expert in a different field → not credible here"</td>
        </tr>
        <tr>
          <td><strong>Statistics</strong></td>
          <td>Year of data, who gathered it, sample size</td>
          <td>"Appears credible, but cannot be verified without knowing the year, source, and sample size"</td>
        </tr>
        <tr>
          <td><strong>Experimental Data</strong></td>
          <td>Who conducted it and when</td>
          <td>"Appears credible but cannot be substantiated without knowing when/where the experiment was conducted"</td>
        </tr>
        <tr>
          <td><strong>Historical Context</strong></td>
          <td>Must be cited to be credible</td>
          <td>Uncited historical context is not credible</td>
        </tr>
        <tr>
          <td><strong>Anecdote</strong></td>
          <td>N/A — <em>always the weakest</em></td>
          <td>Can be relevant, <strong>never credible</strong> on its own</td>
        </tr>
      </table>

      <div class="divider"></div>
      <h3 class="section-label">Formula for Each Piece of Evidence</h3>
      <div class="formula">
        <span class="op">Step 1 – Introduce:</span> The author cites [<span class="var">Name</span>], a [<span class="var">credential</span>], who [<span class="var">stated/found/argued</span>] that "..."

        <br><br>
        <span class="op">Step 2 – Relevance:</span> This evidence is relevant because [<span class="var">specific connection to the specific claim</span>].

        <br><br>
        <span class="op">Step 3 – Credibility:</span> [<span class="var">Name</span>] is/is not credible because [<span class="var">specific credential or what is missing</span>].

        <br><br>
        <span class="op">Step 4 – Effectiveness:</span> Therefore, this evidence is [<span class="var">effective / partially effective / ineffective</span>] in advancing the author's argument because [<span class="var">why</span>].
      </div>

      <div class="divider"></div>
      <div class="highlight gold">
        <strong>📝 End Your Q3 Response With:</strong>
        "Overall, the author [does / does not / only partially] prove their thesis because [specific reason]."
      </div>

      <div class="divider"></div>
      <h3 class="section-label">Rubric Snapshot</h3>
      <div class="rubric-row">
        <div class="rubric-cell r0"><div class="score">0</div><div class="desc">No evaluative statements about evidence</div></div>
        <div class="rubric-cell r1"><div class="score">2</div><div class="desc">Vague reference to evidence; no explanation</div></div>
        <div class="rubric-cell r2"><div class="score">4</div><div class="desc">2+ pieces evaluated, but unevenly or superficially</div></div>
        <div class="rubric-cell r3"><div class="score">6</div><div class="desc">Specific relevance + credibility for multiple pieces; clear effectiveness statement</div></div>
      </div>
    </div>

  </div>

  <!-- PART B -->
  <div id="tab-b" class="tab-panel">

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-gold">✍️</div>
        <div>
          <div class="card-title">Part B: Synthesis Essay <span class="pts">24 pts</span></div>
          <div class="card-subtitle">31.5% of your AP Score · ~80–90 minutes</div>
        </div>
      </div>
      <div class="highlight teal">
        <strong>🔑 The Core Task</strong>
        Read 4 sources. Find the theme connecting them. Build YOUR OWN argument — not one from the sources — and support it using evidence from at least 2 of the sources.
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-teal">📄</div>
        <div><div class="card-title">Introduction</div></div>
      </div>
      <ul class="steps">
        <li><span class="step-num">1</span><span><strong>Hook sentence</strong> — an interesting opening that doesn't mention the sources</span></li>
        <li><span class="step-num">2</span><span><strong>Major Premise</strong> — the overarching theme connecting at least two sources</span></li>
        <li><span class="step-num">3</span><span><strong>Sides / Controversy</strong> — "While some argue…, others hold…"</span></li>
        <li><span class="step-num">4</span><span><strong>Thesis</strong> — your original argument, NOT found in any of the sources. This is the last sentence of your intro.</span></li>
      </ul>

      <div class="divider"></div>
      <h3 class="section-label">Thesis Formula: Scope + Focus + Value</h3>
      <div class="two-col">
        <div class="mini-card">
          <h4>Scope (Who)</h4>
          <p>Who is being impacted or doing the action?<br><em>High school students, U.S. citizens, communities…</em></p>
        </div>
        <div class="mini-card">
          <h4>Focus (What)</h4>
          <p>Your specific claim of value.<br><em>X should/should not… X is justified because…</em></p>
        </div>
      </div>
      <div class="mini-card" style="margin-top:0.7rem;">
        <h4>Value (Why It Matters)</h4>
        <p>What could happen if your argument is accepted or rejected?<br><em>…which would reduce inequality / protect privacy / ensure access to…</em></p>
      </div>

      <div class="example-box" style="margin-top:0.9rem;">
        <span class="label">Strong Thesis Example</span>
        The United States needs to develop pragmatic goals for implementing a minimum wage that allows people to live with dignity.
      </div>

      <div class="highlight gold" style="margin-top:0.8rem;">
        <strong>⚡ Go-To Original Arguments (if you're stuck)</strong>
        Crenshaw's Intersectionality · Patterson's Social Death · Foucault's Political Anatomy · "Given the social urgency of [topic], public education should invest in [topic] to teach children [x], allowing them to [y]."
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-blue">📑</div>
        <div><div class="card-title">Body Paragraphs (Claims 1 & 2)</div></div>
      </div>
      <ul class="steps">
        <li><span class="step-num teal">1</span><span><strong>Topic sentence</strong> — states the paragraph's claim. Do NOT mention a specific source.</span></li>
        <li><span class="step-num teal">2</span><span><strong>Evidence</strong> — quote or paraphrase well, with attribution. As [Author], writing on [topic], noted in Source X, "..."</span></li>
        <li><span class="step-num teal">3</span><span><strong>Analysis</strong> (1–2 sentences) — how does this evidence connect to YOUR original argument?</span></li>
        <li><span class="step-num teal">4</span><span><strong>Contextualization</strong> (1–2 sentences) — choose ONE: year of publication, intended audience, author's background, type of source, or credibility of evidence.</span></li>
      </ul>

      <div class="divider"></div>
      <h3 class="section-label">Commentary Formula (4 Steps)</h3>
      <div class="formula">
        <span class="op">1.</span> This [evidence] <span class="var">proves / supports / suggests</span> [assumption about what evidence is saying].<br>
        <span class="op">2.</span> Similarly, with [your topic], [connection to your argument].<br>
        <span class="op">3.</span> Consequently, if [assumption], then [logical outcome].<br>
        <span class="op">4.</span> Therefore, due to the fact that [outcome from step 3], [tie back to your thesis scope/value].
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-rose">⚖️</div>
        <div><div class="card-title">Counterargument Paragraph (Required for High Score)</div></div>
      </div>
      <div class="highlight rose">
        <strong>⚠️ Must Include the Word "Counterargument" or "Rebuttal"</strong>
        Start your topic sentence: "Yet, one could offer a counterclaim to my argument by noting that…"
      </div>
      <ul class="steps" style="margin-top:0.8rem;">
        <li><span class="step-num rose">1</span><span>Topic sentence using "counterclaim" or "rebuttal"</span></li>
        <li><span class="step-num rose">2</span><span>Evidence from a source that supports the counter view</span></li>
        <li><span class="step-num rose">3</span><span><strong>Analysis</strong> — explain why this evidence is <em>flawed or limited</em> compared to your argument</span></li>
        <li><span class="step-num rose">4</span><span><strong>Contextualization</strong> — use a DIFFERENT form than your body paragraphs</span></li>
        <li><span class="step-num rose">5</span><span>Add OUTSIDE EVIDENCE and analyze/contextualize it too</span></li>
      </ul>

      <div class="divider"></div>
      <h3 class="section-label">How to Cite Outside Evidence</h3>
      <ul class="bullets">
        <li>"As I learned in AP U.S. History…"</li>
        <li>"As recently reported in The New York Times…"</li>
        <li>"As I learned through secondary source research for my IRR…"</li>
        <li>"As I learned through further research for my team presentation…"</li>
        <li>"As recently debated on a panel on CNN…"</li>
      </ul>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-gold">🏁</div>
        <div><div class="card-title">Conclusion (Required for "High" Score)</div></div>
      </div>
      <ul class="steps">
        <li><span class="step-num gold">1</span><span>Topic transition sentence</span></li>
        <li><span class="step-num gold">2</span><span>Restate the theme connecting all documents</span></li>
        <li><span class="step-num gold">3</span><span>Restate your original argument AND why it matters to a broader audience</span></li>
        <li><span class="step-num gold">4</span><span>Final sentence — why this topic is relevant and important for contemporary society</span></li>
      </ul>
      <div class="highlight blue">
        <strong>⏰ Short on Time?</strong>
        At minimum, write: "Therefore / Because of these reasons, [restate your thesis]." Even a one-sentence conclusion is better than nothing.
      </div>
    </div>

  </div>

  <!-- CHECKLIST -->
  <div id="tab-checklist" class="tab-panel">

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-teal">✅</div>
        <div>
          <div class="card-title">Part A Pre-Submit Checklist</div>
          <div class="card-subtitle">Tap each item as you complete it</div>
        </div>
      </div>
      <ul class="checklist" id="checklist-a">
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q1: 2–3 sentences max with 2–3 argument components</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q1: Includes a "because" structure or argument/counter-argument</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q2: At least 5–6 claims identified with sequence words</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q2: LOR connections explain HOW each claim functions in the argument</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q2: Counterargument/rebuttal identified (if present in source)</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q3: At least 2–3 pieces of evidence evaluated</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q3: Each piece has relevance + credibility + effectiveness</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q3: Credibility is specific — not just "this person is credible"</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Q3: Final sentence states whether author proved their thesis overall</div></li>
      </ul>
    </div>

    <div class="card">
      <div class="card-header">
        <div class="card-icon icon-gold">✅</div>
        <div>
          <div class="card-title">Part B Pre-Submit Checklist</div>
          <div class="card-subtitle">Tap each item as you complete it</div>
        </div>
      </div>
      <ul class="checklist" id="checklist-b">
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Read and annotated all 4 sources (20 min)</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Theme connecting documents identified</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Introduction has hook, major premise, sides, and thesis</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Thesis is original — NOT from any of the 4 sources</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Thesis has Scope + Focus + Value</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Body ¶1: Topic sentence + Evidence + Analysis + Contextualization</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Body ¶2: Same structure, different form of contextualization</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Sources cited by name/author — NOT "Source A says..."</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">At least 2 different sources used with different analysis each time</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Counterargument paragraph includes the word "counterclaim" or "rebuttal"</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Counterargument includes outside evidence with citation</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Conclusion restates theme + original argument + contemporary significance</div></li>
        <li onclick="toggle(this)"><div class="check-box"></div><div class="text">Proofread for spelling and grammar errors</div></li>
      </ul>
    </div>

  </div>

</div>

<script>
  function showTab(id) {
    document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('tab-' + id).classList.add('active');
    event.currentTarget.classList.add('active');
  }

  function toggle(li) {
    const box = li.querySelector('.check-box');
    const text = li.querySelector('.text');
    const isChecked = box.classList.contains('checked');
    if (isChecked) {
      box.classList.remove('checked');
      li.classList.remove('done');
    } else {
      box.classList.add('checked');
      li.classList.add('done');
    }
  }
</script>

</body>
</html>
