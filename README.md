<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Maya Okafor · Poster Self</title>
<meta name="description" content="Poster Self: a GitSkins portfolio where your 3D character lives inside your name.">
<style>
  @font-face { font-family: 'Anton'; src: url('/portfolio-templates/poster/assets/Anton.woff2') format('woff2'); font-weight: 400; font-display: swap; }
  @font-face { font-family: 'Inter'; src: url('/portfolio-templates/poster/assets/Inter-var.woff2') format('woff2'); font-weight: 400 800; font-display: swap; }
  :root {
    --paper: #f2eee6;
    --ink: #121212;
    --muted: #5d5a54;
    --line: rgba(18, 18, 18, .14);
    --accent: #3178c6;           /* from the top language (TypeScript) */
    --accent-2: #f2c14e;
    --name-size: clamp(150px, 31vw, 520px);
    --type-size: var(--name-size);
  }
  * { box-sizing: border-box; }
  html { -webkit-text-size-adjust: 100%; }
  body { margin: 0; background: var(--paper); color: var(--ink); font: 400 16px/1.55 Inter, system-ui, sans-serif; overflow-x: hidden; }
  a { color: inherit; }

  /* paper grain, CSS only */
  body::before { content: ''; position: fixed; inset: 0; pointer-events: none; z-index: 50; opacity: .35; mix-blend-mode: multiply;
    background-image: radial-gradient(rgba(0,0,0,.08) 1px, transparent 1px); background-size: 3px 3px; }

  header.top { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 20px clamp(16px, 4vw, 48px); position: relative; z-index: 5; }
  .brand { font-weight: 800; letter-spacing: -.02em; text-decoration: none; }
  .brand span { color: var(--accent); }
  nav.links { display: flex; gap: clamp(12px, 2.4vw, 28px); font-size: 14px; font-weight: 600; }
  nav.links a { text-decoration: none; }
  nav.links a:hover { text-decoration: underline; text-underline-offset: 4px; }
  .status { display: inline-flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 600; padding: 6px 12px; border: 1px solid var(--line); border-radius: 999px; background: rgba(255,255,255,.55); }
  .status::before { content: ''; width: 8px; height: 8px; border-radius: 50%; background: #22a35a; box-shadow: 0 0 0 3px rgba(34,163,90,.18); }

  /* ---------- hero: the character sits inside the name ---------- */
  .hero { position: relative; height: min(92vh, calc(var(--name-size) * 1.55)); min-height: 520px; overflow: hidden; }
  .name { position: absolute; left: 0; right: 0; bottom: 6%; text-align: center; font-family: Anton, Impact, sans-serif; font-size: var(--type-size);
    line-height: .78; letter-spacing: -.01em; text-transform: uppercase; color: var(--ink); white-space: nowrap; user-select: none; margin: 0; }
  /* The name sits in front, fully readable; the character peeks over the top of the letters. */
  .name--back { z-index: 3; }
  .name--front { display: none; }
  .character { position: absolute; z-index: 2; left: 50%; bottom: calc(6% + var(--type-size) * 0.3); height: calc(var(--name-size) * 1.18); max-height: 98%; aspect-ratio: 600 / 804; transform: translateX(-46%); cursor: pointer; }
  .gs-character__pose { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; object-position: bottom center; transition: opacity .12s linear; user-select: none; }
  .tag { position: absolute; z-index: 4; font-weight: 700; font-size: 13px; padding: 7px 12px; border-radius: 999px; background: var(--ink); color: var(--paper); white-space: nowrap; }
  .tag--a { left: clamp(16px, 9vw, 160px); top: 24%; transform: rotate(-6deg); }
  .tag--b { right: clamp(16px, 9vw, 160px); top: 36%; transform: rotate(5deg); background: var(--accent-2); color: var(--ink); }

  .intro { display: grid; grid-template-columns: 1.2fr 1fr; gap: clamp(24px, 5vw, 80px); padding: 28px clamp(16px, 4vw, 48px) 56px; border-top: 2px solid var(--ink); align-items: end; }
  .intro h1 { margin: 0; font-size: clamp(26px, 3.4vw, 46px); line-height: 1.08; letter-spacing: -.03em; font-weight: 750; }
  .intro h1 em { font-style: normal; color: var(--accent); }
  .stack { display: flex; flex-wrap: wrap; gap: 8px; margin: 0 0 18px; padding: 0; list-style: none; }
  .stack li { font-size: 13px; font-weight: 700; padding: 6px 11px; border: 1.5px solid var(--ink); border-radius: 999px; }
  .ctas { display: flex; gap: 10px; flex-wrap: wrap; }
  .btn { display: inline-flex; align-items: center; gap: 8px; padding: 13px 20px; border-radius: 999px; font-weight: 800; font-size: 15px; text-decoration: none; border: 2px solid var(--ink); }
  .btn--solid { background: var(--ink); color: var(--paper); }
  .btn:hover { transform: translateY(-1px); }

  .stats { display: grid; grid-template-columns: repeat(3, 1fr); border-top: 2px solid var(--ink); border-bottom: 2px solid var(--ink); }
  .stats div { padding: 22px clamp(16px, 4vw, 48px); border-right: 2px solid var(--ink); }
  .stats div:last-child { border-right: 0; }
  .stats b { display: block; font-family: Anton, Impact, sans-serif; font-size: clamp(38px, 6vw, 84px); line-height: .95; font-weight: 400; }
  .stats span { font-size: 13px; font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: .08em; }

  /* ---------- work: a series of posters ---------- */
  section.work { padding: 72px clamp(16px, 4vw, 48px) 40px; }
  .section-head { display: flex; align-items: baseline; justify-content: space-between; gap: 16px; margin-bottom: 28px; }
  .section-head h2 { margin: 0; font-family: Anton, Impact, sans-serif; font-weight: 400; font-size: clamp(54px, 9vw, 140px); line-height: .85; text-transform: uppercase; }
  .section-head p { margin: 0; max-width: 300px; color: var(--muted); font-size: 14px; }
  .posters { display: grid; grid-template-columns: repeat(3, 1fr); gap: clamp(14px, 2vw, 26px); align-items: start; }
  .poster { position: relative; display: flex; flex-direction: column; justify-content: space-between; min-height: 460px; padding: 22px; border-radius: 6px; text-decoration: none;
    color: var(--ink); box-shadow: 0 1px 0 rgba(0,0,0,.08), 0 18px 40px -22px rgba(0,0,0,.35); transition: transform .2s ease; }
  .poster:nth-child(2) { margin-top: 64px; }
  .poster:nth-child(3) { margin-top: 128px; }
  .poster:hover { transform: rotate(-1.2deg) translateY(-4px); }
  .poster .num { font-family: Anton, Impact, sans-serif; font-size: 120px; line-height: .8; opacity: .9; }
  .poster h3 { margin: 0 0 8px; font-family: Anton, Impact, sans-serif; font-weight: 400; font-size: 44px; line-height: .92; text-transform: uppercase; word-break: break-word; }
  .poster p { margin: 0 0 14px; font-size: 14px; }
  .poster .meta { display: flex; gap: 14px; font-size: 13px; font-weight: 700; }
  .p1 { background: var(--accent); color: #fff; }
  .p2 { background: var(--accent-2); }
  .p3 { background: #fff; border: 2px solid var(--ink); }

  section.about { display: grid; grid-template-columns: 1fr 1.3fr; gap: clamp(24px, 5vw, 80px); padding: 96px clamp(16px, 4vw, 48px) 72px; }
  section.about h2 { margin: 0; font-family: Anton, Impact, sans-serif; font-weight: 400; font-size: clamp(48px, 7vw, 104px); line-height: .88; text-transform: uppercase; }
  section.about p { margin: 0 0 14px; font-size: clamp(17px, 1.6vw, 21px); line-height: 1.55; }
  .now { display: inline-block; margin-top: 8px; padding: 10px 14px; border: 2px dashed var(--ink); border-radius: 10px; font-weight: 600; font-size: 15px; }

  section.contact { position: relative; padding: 64px clamp(16px, 4vw, 48px) 110px; border-top: 2px solid var(--ink); text-align: center; overflow: hidden; }
  .contact h2 { margin: 0; font-family: Anton, Impact, sans-serif; font-weight: 400; font-size: clamp(90px, 19vw, 300px); line-height: .82; text-transform: uppercase; }
  .contact h2 span { color: var(--accent); }
  .contact .btn { margin-top: 28px; font-size: 17px; padding: 16px 26px; }
  footer { display: flex; justify-content: space-between; gap: 16px; padding: 18px clamp(16px, 4vw, 48px); font-size: 13px; color: var(--muted); border-top: 1px solid var(--line); }

  /* docked companion: the same character keeps reacting after the hero scrolls away */
  .dock { position: fixed; right: 18px; bottom: 0; width: 132px; aspect-ratio: 600 / 804; z-index: 40; opacity: 0; transform: translateY(20px); pointer-events: none; transition: opacity .25s ease, transform .25s ease; }
  .dock.is-on { opacity: 1; transform: none; pointer-events: auto; }
  .dock .bubble { position: absolute; right: 70%; top: 6%; background: #fff; border: 2px solid var(--ink); border-radius: 14px; padding: 8px 12px; font-size: 13px; font-weight: 700; white-space: nowrap; opacity: 0; transition: opacity .2s; }
  .dock.has-bubble .bubble { opacity: 1; }

  @media (max-width: 860px) {
    nav.links { display: none; }
    .intro, section.about { grid-template-columns: 1fr; }
    .posters { grid-template-columns: 1fr; }
    .poster, .poster:nth-child(2), .poster:nth-child(3) { margin-top: 0; min-height: 340px; }
    .stats div { padding: 16px; }
    .hero { height: 128vw; min-height: 460px; }
    .name { bottom: auto; top: 2%; font-size: 34vw; }
    .name--front { display: none; }
    .character { bottom: 0; height: 78%; transform: translateX(-48%); }
    .tag--a { top: auto; bottom: 30%; left: 12px; } .tag--b { top: auto; bottom: 18%; right: 12px; }
    .dock { width: 96px; }
  }
  body.ink::before { mix-blend-mode: screen; opacity: .12; }
  body.ink .status { background: rgba(255,255,255,.06); }
  @media (prefers-reduced-motion: reduce) { .poster, .btn, .dock { transition: none; } }
</style>
</head>
<body>
<header class="top">
  <a class="brand" href="#">maya<span>.</span>dev</a>
  <nav class="links"><a href="#work">Work</a><a href="#about">About</a><a href="#contact">Contact</a></nav>
  <span class="status">Open to work</span>
</header>

<section class="hero" aria-label="Introduction">
  <p class="name name--back" aria-hidden="true">Maya</p>
  <div class="character" id="character"></div>
  <p class="name name--front" aria-hidden="true">Maya</p>
  <span class="tag tag--a">✦ Frontend engineer</span>
  <span class="tag tag--b">Lagos → Berlin</span>
</section>

<section class="intro">
  <h1>I build <em>calm, fast interfaces</em> for busy teams, and I ship them in TypeScript.</h1>
  <div>
    <ul class="stack"><li>TypeScript</li><li>React</li><li>Rust</li><li>Design systems</li></ul>
    <div class="ctas">
      <a class="btn btn--solid" href="#work" data-character="right">See my work ↓</a>
      <a class="btn" href="#contact" data-character="wave">Say hello</a>
    </div>
  </div>
</section>

<div class="stats" aria-label="GitHub stats">
  <div><b>1,284</b><span>Contributions this year</span></div>
  <div><b>42</b><span>Public repos</span></div>
  <div><b>318</b><span>Stars earned</span></div>
</div>

<section class="work" id="work" data-character="think">
  <div class="section-head"><h2>Work</h2><p>Three projects from GitHub, printed as a poster series.</p></div>
  <div class="posters">
    <a class="poster p1" href="#"><span class="num">01</span><div><h3>Quiet&shy;Board</h3><p>A distraction-free kanban for small teams, offline first.</p><div class="meta"><span>★ 142</span><span>TypeScript</span></div></div></a>
    <a class="poster p2" href="#"><span class="num">02</span><div><h3>tiny-sync</h3><p>CRDT sync for local-first apps in under 4 KB.</p><div class="meta"><span>★ 96</span><span>Rust</span></div></div></a>
    <a class="poster p3" href="#"><span class="num">03</span><div><h3>Shade&shy;Kit</h3><p>Accessible color tokens that pass contrast by default.</p><div class="meta"><span>★ 80</span><span>TypeScript</span></div></div></a>
  </div>
</section>

<section class="about" id="about">
  <h2>Hi, I'm Maya</h2>
  <div>
    <p>Frontend engineer for six years, the last three on design systems. I care about the boring details that make software feel calm: fast loads, clear states, keyboard paths.</p>
    <p>Before that I taught kids to code in Lagos, which is still the best user research I've done.</p>
    <span class="now">Now: building a local-first notes app in public</span>
  </div>
</section>

<section class="contact" id="contact" data-character="wave">
  <h2>Say <span>hello</span></h2>
  <a class="btn btn--solid" href="#">maya@okafor.dev</a>
</section>

<footer><span>© Maya Okafor</span><span>Made with GitSkins</span></footer>

<div class="dock" id="dock" aria-hidden="true"><span class="bubble" id="bubble">Hi there!</span></div>

<script src="/portfolio-templates/character-player.js"></script>
<script type="module">
  const { poses, profile, look } = await GitSkinsCharacter.load();
  if (profile) fill(profile);
  {
    const root = document.documentElement.style;
    if (look.accent) root.setProperty('--accent', look.accent);
    if (look.paper === 'white') root.setProperty('--paper', '#ffffff');
    if (look.paper === 'ink') {
      root.setProperty('--paper', '#111111'); root.setProperty('--ink', '#f4f1ea');
      root.setProperty('--muted', '#b9b4aa'); root.setProperty('--line', 'rgba(244,241,234,.16)');
      document.body.classList.add('ink');
    }
  }
  const first = (profile?.name || 'Maya').split(' ')[0];
  GitSkinsCharacter.mount(document.getElementById('character'), { poses, alt: `${first}, drawn as a 3D character at a laptop`, faceX: 0.47, faceY: 0.2 });

  function fill(p) {
    const { compact, escape } = GitSkinsCharacter;
    const first = p.name.split(' ')[0];
    document.title = `${p.name} · Portfolio`;
    document.querySelectorAll('.name').forEach((el) => { el.textContent = first; });
    // Long first names shrink so they still fit the poster.
    if (first.length > 5) document.documentElement.style.setProperty('--type-size', `min(var(--name-size), ${Math.round(150 / first.length)}vw)`);
    document.querySelector('.brand').innerHTML = `${escape(p.login.toLowerCase())}<span>.</span>dev`;
    document.querySelector('.brand').href = p.blog || p.url;
    document.querySelector('.tag--a').textContent = `✦ ${p.languages[0] ? `${p.languages[0]} developer` : 'Developer'}`;
    const tagB = document.querySelector('.tag--b');
    if (p.location) tagB.textContent = p.location; else tagB.remove();
    document.querySelector('.intro h1').textContent = p.bio || `I build things on GitHub, ${compact(p.repoCount)} repos and counting.`;
    if (p.languages.length) document.querySelector('.stack').innerHTML = p.languages.slice(0, 5).map((l) => `<li>${escape(l)}</li>`).join('');
    const stats = document.querySelectorAll('.stats div');
    const values = [[p.contributions != null ? p.contributions : p.followers, p.contributions != null ? 'Contributions this year' : 'Followers'], [p.repoCount, 'Public repos'], [p.stars, 'Stars earned']];
    stats.forEach((el, i) => { el.innerHTML = `<b>compact(values[i][0])</b><span>{values[i][1]}</span>`; });
    document.querySelectorAll('.poster').forEach((el, i) => {
      const r = p.repos[i];
      if (!r) { el.remove(); return; }
      el.href = r.url; el.target = '_blank'; el.rel = 'noreferrer';
      el.innerHTML = `<span class="num">0i+1</span><div><h3>{escape(r.name)}</h3><p>${escape(r.description || 'Open source on GitHub.')}</p><div class="meta"><span>★ compact(r.stars)</span><span>{escape(r.language)}</span></div></div>`;
    });
    document.querySelector('.about h2').textContent = `Hi, I'm ${first}`;
    document.querySelector('.about div').innerHTML = `<p>${escape(p.bio || `Developer${p.location ? ` in ${p.location}` : ''}.`)}</p><p>${compact(p.followers)} people follow my work on GitHub, where I keep compact(p.repoCount)publicrepos.</p><aclass="now"href="{escape(p.url)}" target="_blank" rel="noreferrer">github.com/${escape(p.login)}</a>`;
    const contact = document.querySelector('.contact .btn');
    contact.href = p.email ? `mailto:${p.email}` : p.blog || p.url;
    contact.textContent = p.email || (p.blog ? p.blog.replace(/^https?:\/\//, '') : `@${p.login}`);
    document.querySelector('footer span').textContent = `© ${p.name}`;
  }

  // Docked companion once the hero is off screen.
  const dock = document.getElementById('dock');
  const bubble = document.getElementById('bubble');
  let docked = null;
  new IntersectionObserver(([entry]) => {
    const on = !entry.isIntersecting;
    dock.classList.toggle('is-on', on);
    if (on && !docked) docked = GitSkinsCharacter.mount(dock, { poses, alt: '', faceX: 0.45, greet: false });
  }, { threshold: 0.05 }).observe(document.querySelector('.hero'));
  document.querySelectorAll('[data-character]').forEach((el) => {
    el.addEventListener('pointerenter', () => { bubble.textContent = el.dataset.character === 'wave' ? 'Say hi! 👋' : el.dataset.character === 'think' ? 'My favourites' : 'This way →'; dock.classList.add('has-bubble'); });
    el.addEventListener('pointerleave', () => dock.classList.remove('has-bubble'));
  });
</script>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"71becae157404f4993836116e8c90992","r":1,"spa":2}' crossorigin="anonymous"></script>
</body>
</html>



