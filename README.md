<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AeroDesk — Flight Management Dashboard</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Cormorant+Garamond:wght@500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0e17;
    --panel: #141a29;
    --panel-2: #1a2235;
    --border: #232d44;
    --text: #e6eaf2;
    --muted: #9aa5ba;
    --blue: #1565c0;
    --blue-light: #4a7fd0;
    --green: #22a35a;
    --amber: #f5b82e;
    --red: #c9343a;
    --purple: #8a3a8f;
    --teal: #1a8580;
    --brown: #8a5a2b;
    --olive: #5c7a2b;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: "Inter", system-ui, sans-serif;
    line-height: 1.65;
    font-size: 16px;
  }
  a { color: var(--blue-light); text-decoration: none; }
  a:hover { text-decoration: underline; }
  code {
    font-family: "JetBrains Mono", monospace;
    font-size: 0.88em;
    background: var(--panel-2);
    border: 1px solid var(--border);
    padding: 1px 6px;
    border-radius: 4px;
    color: #ffd27a;
  }
  pre {
    background: #070a11;
    border: 1px solid var(--border);
    border-left: 3px solid var(--blue);
    border-radius: 8px;
    padding: 18px 20px;
    overflow-x: auto;
    margin: 16px 0;
  }
  pre code {
    background: none; border: none; padding: 0;
    color: #cfe0ff; font-size: 0.88rem; line-height: 1.6;
  }
  .kw { color: #c792ea; } .fn { color: #82aaff; } .cm { color: #6b7a96; font-style: italic; } .num { color: #f78c6c; }

  /* ---------- Layout ---------- */
  .layout { display: flex; min-height: 100vh; }
  aside {
    width: 260px;
    background: var(--panel);
    border-right: 1px solid var(--border);
    position: sticky; top: 0; height: 100vh;
    padding: 24px 18px;
    overflow-y: auto;
    flex-shrink: 0;
  }
  aside .menu-title {
    color: var(--muted); font-size: 0.85rem; letter-spacing: 0.12em;
    margin-bottom: 14px; padding-left: 4px;
  }
  aside nav a {
    display: block;
    color: #fff;
    text-align: center;
    padding: 11px 10px;
    margin-bottom: 8px;
    border-radius: 3px;
    font-weight: 500;
    font-size: 0.86rem;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    transition: filter .15s, transform .15s;
  }
  aside nav a:hover { filter: brightness(1.25); text-decoration: none; transform: translateX(3px); }
  .b-blue { background: #164a96; } .b-olive { background: var(--olive); }
  .b-purple { background: var(--purple); } .b-teal { background: var(--teal); }
  .b-brown { background: var(--brown); } .b-slate { background: #2e6370; }
  .b-red { background: var(--red); }

  main { flex: 1; min-width: 0; }
  header.hero {
    background: linear-gradient(180deg, #06080f 0%, var(--bg) 100%);
    border-bottom: 1px solid var(--border);
    padding: 48px 56px 40px;
  }
  .hero .eyebrow { color: var(--muted); font-size: 1rem; margin-bottom: 6px; }
  .hero h1 {
    font-family: "Cormorant Garamond", serif;
    font-weight: 600;
    font-size: clamp(2rem, 4vw, 3rem);
    letter-spacing: 0.04em;
    text-transform: uppercase;
    line-height: 1.15;
  }
  .hero p.lead { color: var(--muted); max-width: 820px; margin-top: 14px; font-size: 1.05rem; }
  .badges { margin-top: 20px; display: flex; gap: 10px; flex-wrap: wrap; }
  .badge {
    font-size: 0.78rem; font-weight: 600; padding: 5px 12px;
    border-radius: 999px; border: 1px solid var(--border); background: var(--panel-2);
  }
  .badge.cpp { color: #7ab8ff; } .badge.gl { color: #5ad48a; } .badge.os { color: #c8cfdd; }

  .content { padding: 20px 56px 80px; max-width: 1180px; }
  section { padding-top: 44px; }
  h2 {
    font-family: "Cormorant Garamond", serif;
    font-size: 2rem; font-weight: 600;
    letter-spacing: 0.04em; text-transform: uppercase;
    margin-bottom: 18px;
    padding-bottom: 10px;
    border-bottom: 1px solid var(--border);
  }
  h3 { font-size: 1.2rem; margin: 30px 0 12px; color: #fff; }
  h4 { font-size: 1.05rem; margin: 24px 0 10px; color: var(--amber); }
  p { margin-bottom: 12px; }
  ul.list { padding-left: 22px; margin: 10px 0 14px; }
  ul.list li { margin-bottom: 6px; }
  .muted { color: var(--muted); }

  /* ---------- Cards ---------- */
  .grid { display: grid; gap: 16px; }
  .g3 { grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); }
  .g2 { grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); }
  .card {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 20px;
    transition: border-color .2s, transform .2s;
  }
  .card:hover { border-color: var(--blue-light); transform: translateY(-2px); }
  .card .icon { font-size: 1.6rem; margin-bottom: 8px; }
  .card h5 { font-size: 1rem; margin-bottom: 6px; }
  .card p { color: var(--muted); font-size: 0.93rem; margin: 0; }

  .module {
    background: var(--panel);
    border: 1px solid var(--border);
    border-left: 4px solid var(--blue);
    border-radius: 8px;
    padding: 20px 24px;
    margin-bottom: 16px;
  }
  .module h3 { margin-top: 0; display: flex; align-items: center; gap: 10px; }
  .module .num {
    display: inline-grid; place-items: center;
    width: 30px; height: 30px; border-radius: 50%;
    background: var(--blue); color: #fff; font-size: 0.9rem; font-weight: 700;
  }
  .module.m-olive { border-left-color: var(--olive); } .module.m-olive .num { background: var(--olive); }
  .module.m-purple { border-left-color: var(--purple); } .module.m-purple .num { background: var(--purple); }
  .module.m-teal { border-left-color: var(--teal); } .module.m-teal .num { background: var(--teal); }
  .module.m-brown { border-left-color: var(--brown); } .module.m-brown .num { background: var(--brown); }
  .module.m-slate { border-left-color: #2e6370; } .module.m-slate .num { background: #2e6370; }

  /* ---------- Tables ---------- */
  .table-wrap { overflow-x: auto; margin: 14px 0 18px; border-radius: 8px; border: 1px solid var(--border); }
  table { width: 100%; border-collapse: collapse; font-size: 0.93rem; }
  thead th {
    background: var(--blue); color: #fff; text-align: left;
    padding: 12px 16px; font-weight: 600; letter-spacing: 0.03em; white-space: nowrap;
  }
  tbody td { padding: 12px 16px; border-top: 1px solid var(--border); vertical-align: top; }
  tbody tr:nth-child(odd) { background: var(--panel); }
  tbody tr:nth-child(even) { background: #10162300; background: #121827; }
  tbody tr:hover { background: #1b3560; }

  kbd {
    font-family: "JetBrains Mono", monospace;
    font-size: 0.82rem;
    background: #232d44; color: #fff;
    border: 1px solid #36425e; border-bottom-width: 3px;
    padding: 2px 8px; border-radius: 5px;
  }

  /* ---------- Buttons row ---------- */
  .btn-row { display: flex; flex-wrap: wrap; gap: 8px; margin: 14px 0; }
  .btn {
    padding: 9px 16px; color: #fff; font-size: 0.82rem; font-weight: 600;
    letter-spacing: 0.04em; text-transform: uppercase; border-radius: 3px;
  }
  .btn.blue { background: var(--blue); } .btn.green { background: var(--green); }
  .btn.red { background: #c94a35; } .btn.amber { background: #c08414; }
  .btn.brown { background: #93561f; } .btn.violet { background: #7a63c0; }
  .btn.slate { background: #2a3b55; }

  /* ---------- Flags ---------- */
  .flags { display: flex; flex-wrap: wrap; gap: 8px; margin: 12px 0; }
  .flag {
    padding: 6px 14px; font-size: 0.83rem; border-radius: 3px;
    background: #222b3d; color: var(--muted);
  }
  .flag.on { background: #f2c623; color: #1a1300; font-weight: 600; }

  /* ---------- Hierarchy diagram ---------- */
  .tree { text-align: center; margin: 20px 0; }
  .tree .node {
    display: inline-block; padding: 10px 22px; color: #fff; border-radius: 3px; font-size: 0.92rem;
  }
  .tree .root { background: #7a2f8a; }
  .tree .lines { width: 70%; margin: 0 auto; height: 28px; border: 2px solid #8d97ab; border-bottom: none; position: relative; margin-top: 14px; }
  .tree .lines::before { content: ""; position: absolute; left: 50%; top: -16px; height: 44px; border-left: 2px solid #8d97ab; }
  .tree .children { display: flex; justify-content: space-between; gap: 10px; width: 84%; margin: 0 auto; flex-wrap: wrap; }
  .tree .child { flex: 1; min-width: 150px; }
  .tree .child .node { display: block; }
  .tree .child small { display: block; color: var(--muted); margin-top: 6px; }
  .c-pass { background: #164a96; } .c-cargo { background: #93561f; } .c-jet { background: var(--teal); }

  /* ---------- Callout ---------- */
  .callout {
    background: #1b2333; border: 1px solid #2c3a57; border-left: 4px solid var(--amber);
    border-radius: 8px; padding: 14px 18px; margin: 16px 0; color: var(--muted);
  }
  .callout strong { color: var(--amber); }

  /* ---------- Legend swatches ---------- */
  .sw { display: inline-block; width: 14px; height: 14px; border-radius: 3px; vertical-align: -2px; margin-right: 6px; }

  footer {
    border-top: 1px solid var(--border); padding: 28px 56px; color: var(--muted); font-size: 0.9rem;
  }

  /* ---------- Plane animation (decorative) ---------- */
  .runway {
    position: relative; height: 70px; margin-top: 28px; border-radius: 6px; overflow: hidden;
    background: repeating-linear-gradient(90deg, #2a2a2e 0 40px, #1c1c20 40px 80px);
    border-top: 3px solid #f5c518; border-bottom: 3px solid #f5c518; max-width: 820px;
  }
  .runway .plane {
    position: absolute; bottom: 12px; left: -60px; font-size: 2rem;
    animation: takeoff 7s ease-in infinite;
  }
  @keyframes takeoff {
    0%   { left: -60px; bottom: 12px; transform: rotate(0); }
    55%  { bottom: 12px; transform: rotate(0); }
    100% { left: 105%; bottom: 60px; transform: rotate(-14deg); }
  }

  @media (max-width: 900px) {
    .layout { flex-direction: column; }
    aside { position: static; width: 100%; height: auto; }
    aside nav { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 6px; }
    aside nav a { margin: 0; }
    header.hero, .content, footer { padding-left: 16px; padding-right: 16px; }
  }
  @media (prefers-reduced-motion: reduce) {
    .runway .plane { animation: none; left: 20px; }
  }
</style>
</head>
<body>
<div class="layout">

  <!-- ================= SIDEBAR ================= -->
  <aside>
    <div class="menu-title">MENU</div>
    <nav>
      <a href="#features" class="b-blue">Features</a>
      <a href="#main" class="b-blue">Main Dashboard</a>
      <a href="#animations" class="b-olive">Animations</a>
      <a href="#modules" class="b-blue">Modules</a>
      <a href="#search-sort" class="b-blue">Search &amp; Sort</a>
      <a href="#hash" class="b-teal">Hash Table</a>
      <a href="#oop" class="b-brown">OOP Concepts</a>
      <a href="#pipeline" class="b-purple">Control / Pipeline</a>
      <a href="#tech" class="b-slate">Tech Stack</a>
      <a href="#build" class="b-blue">Build &amp; Run</a>
      <a href="#quick" class="b-blue">Quick Start</a>
      <a href="#author" class="b-red">Author</a>
    </nav>
  </aside>

  <main>
    <!-- ================= HERO ================= -->
    <header class="hero">
      <div class="eyebrow">Flight Operations &nbsp;|&nbsp; Passenger Management</div>
      <h1>✈️ AeroDesk Flight Management Dashboard</h1>
      <p class="lead">An interactive <strong>OpenGL flight management system</strong> built with <strong>C++</strong> and <strong>FreeGLUT</strong>. AeroDesk combines an animated airport scene with a multi-module management dashboard. Every module runs on the same live flight and passenger data, so data structures, algorithms and OOP concepts can be seen working step by step.</p>
      <div class="badges">
        <span class="badge cpp">C++17</span>
        <span class="badge gl">OpenGL · FreeGLUT</span>
        <span class="badge os">Windows | Linux</span>
      </div>
      <div class="runway" aria-hidden="true"><span class="plane">✈️</span></div>
    </header>

    <div class="content">

      <!-- ================= FEATURES ================= -->
      <section id="features">
        <h2>🌟 Features at a Glance</h2>
        <div class="grid g3">
          <div class="card"><div class="icon">🎬</div><h5>Animated Airport Scene</h5><p>Terminal, control tower with a rotating beacon, moon, drifting clouds, birds and a plane that taxis, takes off and lands.</p></div>
          <div class="card"><div class="icon">📊</div><h5>Management Dashboard</h5><p>12 modules with a side menu.</p></div>
          <div class="card"><div class="icon">🧑‍✈️</div><h5>5 Flights, 560 Passengers</h5><p>Full details, pagination and selection.</p></div>
          <div class="card"><div class="icon">🔍</div><h5>Algorithm Visualizations</h5><p>Step-by-step binary search, bubble sort, and hashing with linear probing.</p></div>
          <div class="card"><div class="icon">🚦</div><h5>Circular FIFO Queue</h5><p>Waiting queue for departures.</p></div>
          <div class="card"><div class="icon">🧠</div><h5>Control Word / Pipeline</h5><p>Each operation shown as an opcode plus 8-bit control flags.</p></div>
          <div class="card"><div class="icon">🧬</div><h5>OOP Showcase</h5><p>Inheritance, polymorphism, abstraction and encapsulation, all run on real flight objects.</p></div>
          <div class="card"><div class="icon">📦</div><h5>STL Containers Demo</h5><p><code>priority_queue</code>, <code>set</code>, <code>map</code> vs <code>unordered_map</code> with timing.</p></div>
          <div class="card"><div class="icon">⚠️</div><h5>Exception Handling</h5><p>For invalid flight data.</p></div>
        </div>
      </section>

      <!-- ================= MAIN DASHBOARD ================= -->
      <section id="main">
        <h2>🖥️ Main Dashboard (Airport Simulation)</h2>
        <p>The opening window shows the airport with the current flight on the runway. A status bar displays <strong>Flight, Speed, Altitude, Fuel, Passengers</strong> and the current <strong>Node (1–5)</strong> in the flight list. The bottom bar shows the latest operation and the queue state.</p>

        <h3>Controls</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Key</th><th>Action</th><th>Key</th><th>Action</th></tr></thead>
            <tbody>
              <tr><td><kbd>SPACE</kbd></td><td>Takeoff</td><td><kbd>D</kbd></td><td>Open Management Dashboard</td></tr>
              <tr><td><kbd>L</kbd></td><td>Land</td><td><kbd>O</kbd></td><td>OOP view</td></tr>
              <tr><td><kbd>W</kbd></td><td>Wait (add to queue)</td><td><kbd>C</kbd></td><td>Control Word</td></tr>
              <tr><td><kbd>P</kbd></td><td>Pause</td><td><kbd>E</kbd></td><td>Exceptions demo</td></tr>
              <tr><td><kbd>R</kbd></td><td>Reset</td><td><kbd>↑</kbd> / <kbd>↓</kbd></td><td>Increase / decrease speed</td></tr>
              <tr><td><kbd>N</kbd> / <kbd>B</kbd></td><td>Next / previous flight</td><td><kbd>ESC</kbd></td><td>Exit</td></tr>
            </tbody>
          </table>
        </div>
        <p>The same actions are available as on-screen buttons:</p>
        <div class="btn-row">
          <span class="btn blue">Open Management Dashboard</span>
          <span class="btn green">Takeoff</span>
          <span class="btn red">Land</span>
          <span class="btn amber">Pause</span>
          <span class="btn brown">Wait</span>
          <span class="btn violet">Reset</span>
          <span class="btn slate">Prev</span>
          <span class="btn slate">Next</span>
        </div>
      </section>

      <!-- ================= ANIMATIONS ================= -->
      <section id="animations">
        <h2>🎬 Animations</h2>
        <p>AeroDesk is not a static UI. The airport scene and the algorithm visualizers are animated frame by frame using OpenGL primitives (<code>GL_POLYGON</code>, <code>GL_QUADS</code>, <code>GL_LINES</code>, <code>GL_TRIANGLE_FAN</code> for circles). A GLUT timer callback updates the positions and redraws the screen around 60 times per second.</p>

        <h3>⏱️ Animation Loop</h3>
<pre><code><span class="kw">void</span> <span class="fn">update</span>(<span class="kw">int</span> value) {
    <span class="kw">if</span> (!paused) {
        <span class="fn">updatePlane</span>();      <span class="cm">// move aircraft according to its state</span>
        <span class="fn">updateClouds</span>();     <span class="cm">// drift clouds, wrap at screen edge</span>
        <span class="fn">updateBirds</span>();      <span class="cm">// move birds + flap wings</span>
        beaconAngle += <span class="num">3</span>;   <span class="cm">// rotate tower beacon</span>
    }
    <span class="fn">glutPostRedisplay</span>();             <span class="cm">// ask GLUT to redraw</span>
    <span class="fn">glutTimerFunc</span>(<span class="num">16</span>, update, <span class="num">0</span>);    <span class="cm">// ~60 FPS</span>
}</code></pre>
        <ul class="list">
          <li><strong>Double buffering</strong> (<code>GLUT_DOUBLE</code> + <code>glutSwapBuffers()</code>) draws each frame off-screen first, so there is no flicker</li>
          <li><code>glPushMatrix()</code> / <code>glPopMatrix()</code> keep each object's transformation separate</li>
        </ul>

        <h3>✈️ Aircraft Animation (Flight States)</h3>
        <p>The aircraft moves through these states, and the <strong>STATUS</strong> label in the top bar changes with it:</p>
<pre><code> READY ──SPACE──► TAXI ──► TAKEOFF ──► CLIMB ──► CRUISE
   ▲                                                │
   │                                                L
   R (Reset)                                        ▼
   └──────────── LANDED ◄── TOUCHDOWN ◄── DESCEND ◄─┘

 W → WAITING (holds position, flight added to queue)
 P → PAUSED  (all motion freezes, P again resumes)</code></pre>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Phase</th><th>What happens on screen</th></tr></thead>
            <tbody>
              <tr><td><strong>Ready</strong></td><td>Plane parked at the left end of the runway, speed 0 km/h, altitude 0 m</td></tr>
              <tr><td><strong>Taxi / Takeoff roll</strong></td><td>Plane moves right along the runway, speed increases every frame</td></tr>
              <tr><td><strong>Climb</strong></td><td>Nose pitches up (rotation), plane rises diagonally, altitude increases in the HUD</td></tr>
              <tr><td><strong>Cruise</strong></td><td>Plane flies level across the sky at the set speed</td></tr>
              <tr><td><strong>Descend / Land</strong></td><td>Nose pitches down, plane glides back, touches the runway and slows to a stop</td></tr>
              <tr><td><strong>Wait</strong></td><td>Plane holds position, flight goes into the waiting queue</td></tr>
              <tr><td><strong>Reset</strong></td><td>Plane, speed and altitude return to the start position</td></tr>
              <tr><td><strong>Next / Prev</strong></td><td>Aircraft is replaced with the next/previous flight and its data loads into the HUD</td></tr>
            </tbody>
          </table>
        </div>
        <p><strong>Extra details:</strong></p>
        <ul class="list">
          <li>The <strong>flight label</strong> (e.g. <code>AI101</code>) moves with the plane</li>
          <li><kbd>↑</kbd> / <kbd>↓</kbd> change the speed live, so the plane visibly moves faster or slower</li>
          <li>The <strong>HUD</strong> (Speed, Altitude, Fuel) updates every frame</li>
        </ul>

        <h3>🌆 Background Scene Animations</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Element</th><th>Animation</th><th>Transformation</th></tr></thead>
            <tbody>
              <tr><td>☁️ Clouds</td><td>Drift slowly across the sky, re-enter from the other side</td><td>Translation</td></tr>
              <tr><td>🐦 Birds</td><td>Fly across the sky with flapping V-shaped wings</td><td>Translation + wing angle change</td></tr>
              <tr><td>🗼 Tower beacon</td><td>Red light on the control tower with a rotating sweep</td><td>Rotation</td></tr>
              <tr><td>🌕 Moon</td><td>Glowing halo from layered semi-transparent circles</td><td>Alpha blending</td></tr>
              <tr><td>✨ Stars</td><td>Small points in the dusk sky</td><td>Point rendering</td></tr>
              <tr><td>🌇 Sky</td><td>Layered dusk gradient bands from purple to orange</td><td>Colour interpolation</td></tr>
              <tr><td>🛬 Runway</td><td>Dashed centre line + checkered apron in front of the terminal</td><td>Static</td></tr>
            </tbody>
          </table>
        </div>

        <h3>🖥️ Dashboard Animations</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Module</th><th>Animation</th></tr></thead>
            <tbody>
              <tr><td><strong>Binary Search</strong></td><td>100 bars, one per passenger. On every STEP (or automatically in AUTO mode) the <code>lo</code>, <code>hi</code> and <code>mid</code> arrows move, bars outside the search range dim, and each step is added to the Step Log</td></tr>
              <tr><td><strong>Bubble Sort</strong></td><td>Flight bars compare and swap pass by pass. <span style="color:#f5d23a">Yellow</span> = being compared, <span style="color:#ff6b6b">red</span> = just swapped, <span style="color:#3ecf7a">green</span> = sorted</td></tr>
              <tr><td><strong>Hash Table</strong></td><td>Probe path lights up slot by slot with amber borders (<code>#1 → #2 → #3</code>). Slots are colour-coded: grey = Empty, green = Occupied, red = Deleted (tombstone)</td></tr>
              <tr><td><strong>Waiting Queue</strong></td><td>Slots fill on ADD and empty on DEPART, with the FRONT and REAR labels moving to new slots</td></tr>
              <tr><td><strong>Control Word</strong></td><td>The active control flags (e.g. Hold Position, Queue Op) light up yellow for each operation</td></tr>
              <tr><td><strong>Polymorphism</strong></td><td>Bar chart of <code>calculateFuel()</code> values; the selected flight row and bar are highlighted</td></tr>
              <tr><td><strong>Menu</strong></td><td>The active page's button is highlighted in a lighter shade</td></tr>
            </tbody>
          </table>
        </div>

        <h3>🎨 Graphics Concepts Used</h3>
        <ul class="list">
          <li><strong>2D transformations:</strong> translation, rotation, scaling</li>
          <li><strong>Primitives:</strong> points, lines, polygons, triangle fans (circles)</li>
          <li><strong>Alpha blending</strong> (<code>glEnable(GL_BLEND)</code>) for the moon glow</li>
          <li><strong>Timer-based animation</strong> with <code>glutTimerFunc()</code></li>
          <li><strong>Event handling:</strong> <code>glutKeyboardFunc</code>, <code>glutSpecialFunc</code> (arrow keys), <code>glutMouseFunc</code> (buttons)</li>
          <li><strong>Multiple windows:</strong> Main Dashboard and Management Dashboard</li>
          <li><strong>Clipping</strong> (dedicated module)</li>
        </ul>
      </section>

      <!-- ================= MODULES ================= -->
      <section id="modules">
        <h2>📋 Management Dashboard Modules</h2>

        <div class="module">
          <h3><span class="num">1</span> Home</h3>
          <p>System overview cards: total flights, total passengers, current flight, selected passenger, business-class count, flights with fuel below 80%, first low-fuel flight, and STL container sizes (<code>vector</code> / <code>map</code>). Also shows the latest operation and queue occupancy.</p>
        </div>

        <div class="module">
          <h3><span class="num">2</span> Flight List</h3>
          <p>A table of all flights with speed, altitude, fuel, passengers, destination and type. Click a row to select it. The <strong>SORT</strong> button cycles through <em>Speed → Fuel → Passengers → Original order</em>.</p>
          <div class="table-wrap">
            <table>
              <thead><tr><th>Flight</th><th>Speed</th><th>Altitude</th><th>Fuel</th><th>Passengers</th><th>Destination</th><th>Type</th></tr></thead>
              <tbody>
                <tr><td>AI101</td><td>220 km/h</td><td>1000 m</td><td>85%</td><td>100</td><td>Delhi</td><td>Passenger</td></tr>
                <tr><td>AI202</td><td>250 km/h</td><td>2000 m</td><td>100%</td><td>120</td><td>Mumbai</td><td>Passenger</td></tr>
                <tr><td>AI303</td><td>280 km/h</td><td>3000 m</td><td>72%</td><td>150</td><td>Bangalore</td><td>Cargo</td></tr>
                <tr><td>AI404</td><td>200 km/h</td><td>1500 m</td><td>92%</td><td>80</td><td>Chennai</td><td>Private Jet</td></tr>
                <tr><td>AI505</td><td>260 km/h</td><td>2500 m</td><td>90%</td><td>110</td><td>Kolkata</td><td>Passenger</td></tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="module">
          <h3><span class="num">3</span> Passenger List</h3>
          <p>Paginated list (10 per page) of passengers on the selected flight: ID, name, flight, seat, class, destination and ticket status (<em>Confirmed, Boarded, Checked-In, Waitlisted</em>).</p>
        </div>

        <div class="module">
          <h3><span class="num">4</span> Passenger Search</h3>
          <p>Search any passenger by ID. Shows the result (name, flight, seat, destination), the ID's home slot in the hash table (<code>ID % 10</code>), and an <strong>Add to Hash Table</strong> button.</p>
        </div>

        <div class="module">
          <h3><span class="num">5</span> Flight Details</h3>
          <p>Full information for the selected flight, including status, list position, flight type, the type-specific extra field (e.g. seat capacity) and the <strong>calculated fuel required</strong>. Prev/Next buttons move through the list.</p>
        </div>

        <div class="module">
          <h3><span class="num">6</span> Passenger Details</h3>
          <p>Complete record of the selected passenger.</p>
        </div>

        <div class="module">
          <h3><span class="num">7</span> Waiting Queue</h3>
          <p>A <strong>circular FIFO queue with 5 slots</strong>. Add the current flight to the queue or depart the next one. FRONT and REAR pointers are shown on the slots.</p>
        </div>

        <div class="module m-purple" id="pipeline">
          <h3><span class="num">8</span> Control / Pipeline</h3>
          <p>Each operation is encoded as an instruction with an <strong>opcode</strong> and an <strong>8-bit control word</strong>. The active flags are highlighted:</p>
          <div class="flags">
            <span class="flag">Runway Clear</span><span class="flag">Engines Full</span><span class="flag">Gear Retract</span>
            <span class="flag">Gear Extend</span><span class="flag">Brake / Flaps</span><span class="flag on">Hold Position</span>
            <span class="flag on">Queue Op</span><span class="flag">Clear State</span>
          </div>
          <p>Example: <code>WAIT – AI404</code> → opcode <code>WAIT</code>, word <code>0000 0110</code> (Hold Position + Queue Op).</p>
        </div>

        <div class="module m-olive" id="search-sort">
          <h3><span class="num">9</span> Search &amp; Sort</h3>
          <p><strong>Binary Search</strong>: runs over the 100 passengers of a flight (sorted by ID). Use <strong>Step</strong> or <strong>Auto</strong>, pick a <strong>Random ID</strong>, or switch flights. Live <code>lo / hi / mid</code> markers, comparison count and a step log, plus a comparison with linear search:</p>
          <ul class="list">
            <li>Linear search: up to <em>n</em> comparisons, <strong>O(n)</strong></li>
            <li>Binary search worst case: ⌈log₂(n+1)⌉ comparisons, <strong>O(log n)</strong></li>
          </ul>
          <p><strong>Bubble Sort</strong>: sorts a <em>copy</em> of the flights (the real list is untouched) by a chosen key such as speed. Shows animated bars (yellow = compared, red = swapped) and counts comparisons, swaps and passes. Includes an early exit when a pass makes no swap: <strong>O(n²)</strong> worst, <strong>O(n)</strong> best.</p>
        </div>

        <div class="module m-teal" id="hash">
          <h3><span class="num">10</span> Hash Table</h3>
          <ul class="list">
            <li>Hash function: <code>hash(ID) = ID % 10</code></li>
            <li>Collision handling: <strong>linear probing</strong></li>
            <li>Deletion uses <strong>tombstones</strong> (Deleted ≠ Empty, so probe chains stay intact)</li>
            <li>Operations: <strong>Insert (Enter), Search (S), Delete (X), Load Demo, Clear</strong></li>
            <li>Shows the probe path, probe count, collisions, load factor and number of deleted slots</li>
          </ul>
          <p class="muted">
            <span class="sw" style="background:#2a3142"></span>Empty &nbsp;&nbsp;
            <span class="sw" style="background:#18703f"></span>Occupied &nbsp;&nbsp;
            <span class="sw" style="background:#8a2a2e"></span>Deleted (tombstone) &nbsp;&nbsp;
            <span class="sw" style="background:transparent;border:2px solid var(--amber)"></span>Probe order
          </p>
        </div>

        <div class="module m-brown" id="oop">
          <h3><span class="num">11</span> OOP Concepts</h3>
          <p>Built on the <code>FlightBase</code> class hierarchy:</p>
          <div class="tree">
            <span class="node root">FlightBase (abstract)</span>
            <div class="lines"></div>
            <div class="children">
              <div class="child"><span class="node c-pass">PassengerFlight</span><small>+ Seat Capacity</small></div>
              <div class="child"><span class="node c-cargo">CargoFlight</span><small>+ Cargo Weight</small></div>
              <div class="child"><span class="node c-jet">PrivateJet</span><small>+ Owner / VIP Seats</small></div>
            </div>
          </div>
          <ul class="list">
            <li><strong>Inheritance</strong>: derived classes reuse base data (ID, speed, altitude, fuel)</li>
            <li><strong>Polymorphism</strong>: one virtual call <code>obj-&gt;calculateFuel()</code> gives a different formula per class:</li>
          </ul>
          <div class="table-wrap">
            <table>
              <thead><tr><th>Class</th><th>Formula</th></tr></thead>
              <tbody>
                <tr><td><code>PassengerFlight</code></td><td><code>fuel * (0.7 + 0.3 * passengers / capacity)</code></td></tr>
                <tr><td><code>CargoFlight</code></td><td><code>fuel + cargoWeight * 0.002</code></td></tr>
                <tr><td><code>PrivateJet</code></td><td><code>fuel * 0.6</code></td></tr>
              </tbody>
            </table>
          </div>
          <ul class="list">
            <li><strong>Abstraction</strong>: pure virtual functions (<code>getType()</code>, <code>getClassName()</code>, <code>getExtraLabel()</code>, <code>getExtraValue()</code>) make <code>FlightBase</code> impossible to instantiate. The demo shows a failing <code>new FlightBase()</code> beside a working <code>FlightBase* p = new CargoFlight(...)</code></li>
            <li><strong>Encapsulation</strong>: private data with validated setters. <code>setFuel()</code> clamps to 0–100, and the constructor throws <code>std::invalid_argument</code> for speed &lt; 0 or fuel &gt; 100</li>
            <li><strong>Live Object</strong> panel shows the real object behind the current flight</li>
          </ul>

          <h4>STL Containers</h4>
          <ul class="list">
            <li><code>priority_queue&lt;EmergencyEntry&gt;</code>: lowest fuel departs first (emergency handling), compared against FIFO order</li>
            <li><code>set&lt;string&gt;</code>: 560 passenger records → 5 unique destinations</li>
            <li><code>map</code> vs <code>unordered_map</code>: passenger ID lookup timing, sorted vs hash iteration order, <strong>O(log n)</strong> red-black tree vs <strong>O(1)</strong> average hash table</li>
          </ul>
        </div>

        <div class="module m-slate">
          <h3><span class="num">12</span> Clipping</h3>
          <p>A computer graphics clipping demonstration inside the dashboard.</p>
        </div>
      </section>

      <!-- ================= TECH ================= -->
      <section id="tech">
        <h2>🛠️ Tech Stack</h2>
        <div class="grid g3">
          <div class="card"><div class="icon">💻</div><h5>Language</h5><p>C++ (C++11 or newer)</p></div>
          <div class="card"><div class="icon">🎨</div><h5>Graphics</h5><p>OpenGL + FreeGLUT</p></div>
          <div class="card"><div class="icon">📚</div><h5>Concepts</h5><p>Data structures, searching and sorting, hashing, queues, OOP, STL, exception handling, computer graphics</p></div>
        </div>
      </section>

      <!-- ================= BUILD ================= -->
      <section id="build">
        <h2>⚙️ Build &amp; Run</h2>
        <h3>Prerequisites</h3>
        <ul class="list">
          <li>A C++ compiler (g++ / MinGW / MSVC)</li>
          <li>OpenGL and <strong>FreeGLUT</strong> installed</li>
        </ul>
        <div class="grid g2">
          <div>
            <h3>Windows (MinGW)</h3>
<pre><code>g++ *.cpp -o AeroDesk.exe -lfreeglut -lopengl32 -lglu32
AeroDesk.exe</code></pre>
          </div>
          <div>
            <h3>Linux</h3>
<pre><code>sudo apt install freeglut3-dev
g++ *.cpp -o AeroDesk -lglut -lGL -lGLU
./AeroDesk</code></pre>
          </div>
        </div>
        <h3>Code::Blocks / Visual Studio</h3>
        <p>Create a new project, add the source files, and link <code>freeglut</code>, <code>opengl32</code> and <code>glu32</code>.</p>
      </section>

      <!-- ================= QUICK START ================= -->
      <section id="quick">
        <h2>🚀 Quick Start</h2>
        <ol class="list">
          <li>Run the app. The airport scene opens with <strong>AI101</strong> on the runway.</li>
          <li>Press <kbd>SPACE</kbd> to take off, <kbd>L</kbd> to land, <kbd>N</kbd> / <kbd>B</kbd> to switch flights.</li>
          <li>Press <kbd>D</kbd> (or click <strong>Open Management Dashboard</strong>) to open the dashboard.</li>
          <li>Explore the modules from the left menu.</li>
        </ol>
      </section>

      <!-- ================= STRUCTURE ================= -->
      <section id="structure">
        <h2>📁 Project Structure</h2>
<pre><code>Aerodesk_Project/
├── src/            # C++ source files
└── README.md</code></pre>
      </section>

      <!-- ================= AUTHOR ================= -->
      <section id="author">
        <h2>👤 Author</h2>
        <div class="card" style="max-width:420px">
          <h5>Your Name</h5>
          <p>GitHub: <a href="https://github.com/your-username">@your-username</a></p>
        </div>
      </section>

      <section id="license">
        <h2>📄 License</h2>
        <p class="muted">This project is for educational purposes. Add a license (e.g. MIT) if you plan to share it publicly.</p>
      </section>
    </div>

    <footer>AeroDesk Management Dashboard · Built with C++ &amp; OpenGL (FreeGLUT)</footer>
  </main>
</div>
</body>
</html>

