# aetheris-3dv1
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#142b3d" />
  <title>Aetheris Mobile 3D RPG (Three.js)</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-tap-highlight-color: transparent;
    }
    html, body {
      margin: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #86c8e7;
      color: #fff;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      touch-action: none;
    }
    #world { position: fixed; inset: 0; }
    canvas { display: block; width: 100%; height: 100%; touch-action: none; }
    .panel {
      background: rgba(16, 40, 59, 0.82);
      border: 1px solid rgba(214, 244, 231, 0.65);
      border-radius: 14px;
      padding: 8px 12px;
      box-shadow: 0 5px 18px rgba(7, 21, 34, 0.4);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
    }
    #minimap {
      position: fixed;
      top: max(10px, env(safe-area-inset-top));
      left: max(10px, env(safe-area-inset-left));
      width: 96px;
      height: 96px;
      border-radius: 50%;
      border: 3px solid rgba(231, 246, 237, 0.85);
      background: radial-gradient(circle at 52% 48%, #d5d8a5 0 8%, transparent 9%),
                  linear-gradient(135deg, #638e64 0 25%, #b5c88b 25% 43%, #789d6b 43% 60%, #c4b98b 60% 72%, #678b68 72%);
      box-shadow: 0 3px 16px rgba(0, 0, 0, 0.4);
      z-index: 3;
      display: grid;
      place-items: center;
      font-weight: 900;
      text-shadow: 0 1px 3px #000;
      overflow: hidden;
    }
    #minimap::before {
      content: "";
      position: absolute;
      inset: 10px;
      border: 1px solid rgba(255, 255, 255, 0.45);
      border-radius: 50%;
      background: linear-gradient(35deg, transparent 45%, #d7d2a4 46% 51%, transparent 52%),
                  linear-gradient(120deg, transparent 43%, #d7d2a4 44% 49%, transparent 50%);
    }
    #minimap-dot {
      position: absolute;
      width: 8px;
      height: 8px;
      background: #ffe6a3;
      border: 1.5px solid #10283b;
      border-radius: 50%;
      z-index: 2;
      transform: translate(-50%, -50%);
      left: 50%;
      top: 50%;
    }
    #minimap span {
      z-index: 1;
      background: rgba(27, 83, 104, 0.88);
      border: 1.5px solid #fff;
      border-radius: 50%;
      padding: 2px 5px;
      font-size: 10px;
      position: absolute;
      bottom: 4px;
    }
    #hud {
      position: fixed;
      top: max(10px, env(safe-area-inset-top));
      left: calc(max(10px, env(safe-area-inset-left)) + 108px);
      right: max(10px, env(safe-area-inset-right));
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      gap: 8px;
      z-index: 2;
    }
    #hud > div { min-width: 145px; }
    #brand { font-weight: 900; color: #ffe6a3; letter-spacing: 0.8px; font-size: 13px; }
    .bar-wrap {
      width: 120px;
      height: 8px;
      background: rgba(0, 0, 0, 0.45);
      border-radius: 99px;
      overflow: hidden;
      margin-top: 4px;
      border: 1px solid rgba(255,255,255,0.25);
    }
    .bar-fill {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, #52e5a3, #a8f0c6);
      transition: width 0.2s ease;
    }
    .bar-fill.stamina { background: linear-gradient(90deg, #f4c95d, #ffe6a3); }
    small { color: #d7e8ed; font-size: 11px; }
    #quest {
      position: fixed;
      top: calc(max(10px, env(safe-area-inset-top)) + 106px);
      left: max(10px, env(safe-area-inset-left));
      max-width: min(230px, 58vw);
      font-size: 12px;
      z-index: 2;
      line-height: 1.35;
    }
    #quest b { color: #ffe6a3; }
    #topActions {
      position: fixed;
      right: max(10px, env(safe-area-inset-right));
      top: calc(max(10px, env(safe-area-inset-top)) + 52px);
      display: flex;
      gap: 6px;
      z-index: 3;
    }
    #topActions button {
      min-width: 46px;
      min-height: 44px;
      padding: 4px 6px;
      border-radius: 12px;
      background: rgba(23, 59, 85, 0.88);
      font-size: 10px;
    }
    #topActions button b { display: block; font-size: 16px; line-height: 18px; }
    #party {
      position: fixed;
      right: max(10px, env(safe-area-inset-right));
      top: calc(max(10px, env(safe-area-inset-top)) + 106px);
      display: flex;
      flex-direction: column;
      gap: 8px;
      z-index: 3;
    }
    #party button {
      width: 44px;
      height: 44px;
      min-width: 44px;
      min-height: 44px;
      border-radius: 50%;
      font-size: 18px;
      background: linear-gradient(145deg, #dcecff, #6489a9);
      color: #17334a;
      border: 2px solid #fff;
    }
    #party button.active { outline: 3px solid #f4d98a; transform: scale(1.05); }
    #controls {
      position: fixed;
      left: 0;
      right: 0;
      bottom: max(14px, env(safe-area-inset-bottom));
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      padding: 0 max(16px, env(safe-area-inset-left));
      pointer-events: none;
      z-index: 3;
    }
    #stick {
      width: 128px;
      height: 128px;
      border-radius: 50%;
      background: rgba(16, 40, 59, 0.42);
      border: 2px solid rgba(216, 242, 229, 0.55);
      position: relative;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.25);
    }
    #knob {
      position: absolute;
      width: 54px;
      height: 54px;
      left: 35px;
      top: 35px;
      border-radius: 50%;
      background: linear-gradient(rgba(232, 244, 239, 0.92), rgba(110, 158, 157, 0.92));
      border: 2px solid #fff;
      box-shadow: 0 3px 12px rgba(0, 0, 0, 0.4);
      pointer-events: none;
    }
    #acts {
      display: grid;
      grid-template-columns: repeat(2, 62px);
      gap: 10px;
      pointer-events: auto;
    }
    button {
      color: #fff;
      background: rgba(23, 59, 85, 0.92);
      border: 1px solid #ccefe5;
      border-radius: 16px;
      font-weight: 700;
      min-width: 48px;
      min-height: 48px;
      font-size: 11px;
      box-shadow: 0 3px 12px rgba(0, 0, 0, 0.3);
      touch-action: manipulation;
      transition: transform 0.08s ease, background 0.12s ease;
      cursor: pointer;
    }
    #acts button {
      width: 62px;
      height: 58px;
      border-radius: 50%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 1px;
    }
    #acts button span { font-size: 16px; }
    button:active { background: #397b78; transform: scale(0.92); }
    button.cooldown { opacity: 0.55; }
    #tip {
      position: fixed;
      bottom: max(12px, env(safe-area-inset-bottom));
      left: 50%;
      transform: translateX(-50%);
      font-size: 11px;
      white-space: nowrap;
      pointer-events: none;
      z-index: 2;
      opacity: 0.85;
    }
    #menu {
      position: fixed;
      inset: 0;
      background: rgba(7, 17, 27, 0.84);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 5;
    }
    #menu.open { display: flex; }
    #box {
      width: min(440px, 100%);
      max-height: 86vh;
      overflow: auto;
      background: #172b40;
      border: 1px solid #b5e8dc;
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 12px 36px rgba(0, 0, 0, 0.55);
    }
    h2 { margin: 0 0 8px; color: #ffe5a3; font-size: 18px; }
    #box button { margin: 4px 4px 4px 0; padding: 8px 12px; min-height: 40px; }
    #tab { line-height: 1.55; margin-top: 12px; font-size: 13px; color: #e6f2f5; }
    #toast {
      position: fixed;
      top: 38%;
      left: 50%;
      transform: translate(-50%, -50%);
      display: none;
      text-align: center;
      max-width: 85%;
      z-index: 4;
      pointer-events: none;
      font-size: 13px;
      font-weight: 700;
      color: #ffe6a3;
    }
    #toast.show { display: block; }
    #loading {
      position: fixed;
      inset: 0;
      background: #142b3d;
      display: grid;
      place-items: center;
      text-align: center;
      padding: 24px;
      z-index: 6;
      transition: opacity 0.35s ease;
    }
    #loading.hide { opacity: 0; pointer-events: none; }
    #loading p { color: #d4e7e9; margin: 8px 0 14px; font-size: 14px; }
    .load-bar {
      width: min(260px, 75vw);
      height: 10px;
      background: rgba(255, 255, 255, 0.15);
      border-radius: 99px;
      overflow: hidden;
      margin: 0 auto;
    }
    #loadFill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #ffe6a3, #52e5a3);
      transition: width 0.2s ease;
    }
    @media (max-width: 600px) { #tip { display: none; } }
    @media (orientation: landscape) {
      #minimap { width: 80px; height: 80px; }
      #hud { left: calc(max(10px, env(safe-area-inset-left)) + 92px); }
      #quest { top: calc(max(10px, env(safe-area-inset-top)) + 90px); }
      #stick { width: 108px; height: 108px; }
      #knob { width: 46px; height: 46px; left: 29px; top: 29px; }
      #acts { grid-template-columns: repeat(2, 56px); gap: 8px; }
      #acts button { width: 56px; height: 52px; }
      #topActions { top: max(8px, env(safe-area-inset-top)); right: max(8px, env(safe-area-inset-right)); }
      #party { top: calc(max(10px, env(safe-area-inset-top)) + 60px); }
    }
  </style>
</head>
<body>
  <div id="world"></div>
  <div id="minimap"><div id="minimap-dot"></div><span>U</span></div>
  <div id="hud">
    <div class="panel">
      <div id="brand">AETHERIS • <span id="heroName">Sora</span></div>
      <div class="bar-wrap"><div id="hpBar" class="bar-fill"></div></div>
      <div class="bar-wrap"><div id="stBar" class="bar-fill stamina"></div></div>
      <small>HP: <span id="hpText">100/100</span> • Kristal: <span id="scoreText">0/5</span></small>
    </div>
  </div>
  <div id="quest" class="panel">
    <b>Quest Utama:</b><br />
    <span id="questText">Kumpulkan 5 Kristal Aether di sekitar lembah &amp; bicara dengan Penjaga.</span>
  </div>
  <div id="topActions">
    <button id="btnQuality" title="Kualitas Grafis"><b>⚙️</b>Grafis</button>
    <button id="btnMenu" title="Menu"><b>☰</b>Menu</button>
  </div>
  <div id="party">
    <button class="active" data-hero="0" title="Sora (Pedang)">⚔️</button>
    <button data-hero="1" title="Lira (Angin)">🌪️</button>
    <button data-hero="2" title="Bram (Perisai)">🛡️</button>
  </div>
  <div id="controls">
    <div id="stick"><div id="knob"></div></div>
    <div id="acts">
      <button id="btnAttack"><span>⚔️</span>Serang</button>
      <button id="btnSkill"><span>✨</span>Skill</button>
      <button id="btnJump"><span>⬆️</span>Lompat</button>
      <button id="btnTalk"><span>💬</span>Aksi</button>
    </div>
  </div>
  <div id="tip" class="panel">PC: WASD gerak • Spasi lompat • J serang • K skill • E aksi • Geser layar putar kamera</div>
  <div id="toast" class="panel"></div>
  <div id="menu">
    <div id="box">
      <h2>Menu Game</h2>
      <div>
        <button id="tabStatus">Status</button>
        <button id="tabGuide">Panduan</button>
        <button id="btnReset">Reset Progres</button>
        <button id="btnClose">Tutup</button>
      </div>
      <div id="tab"></div>
    </div>
  </div>
  <div id="loading">
    <div>
      <h2>Memuat Dunia 3D...</h2>
      <p id="loadText">Menyiapkan WebGL &amp; aset ringan</p>
      <div class="load-bar"><div id="loadFill"></div></div>
    </div>
  </div>
  <script type="module">
    import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

    const $ = (id) => document.getElementById(id);
    const loadFill = $('loadFill');
    const loadText = $('loadText');
    const loadingEl = $('loading');
    const toastEl = $('toast');

    let toastTimer = null;
    function showToast(msg, ms = 2200) {
      toastEl.textContent = msg;
      toastEl.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove('show'), ms);
    }
    function setProgress(pct, label) {
      loadFill.style.width = `${pct}%`;
      if (label) loadText.textContent = label;
    }

    const SAVE_KEY = 'aetheris_mobile_save_v1';
    const defaultState = { hp: 100, maxHp: 100, stamina: 100, score: 0, heroIndex: 0, collected: [], npcTalked: false, lowQuality: false };
    let state = { ...defaultState };
    try {
      const saved = JSON.parse(localStorage.getItem(SAVE_KEY) || 'null');
      if (saved && typeof saved === 'object') state = { ...defaultState, ...saved };
    } catch (_) {}
    function saveState() {
      try { localStorage.setItem(SAVE_KEY, JSON.stringify(state)); } catch (_) {}
    }

    const HEROES = [
      { name: 'Sora', color: 0x3b82f6, accent: 0xffe6a3, speed: 7.5, dmg: 1.0 },
      { name: 'Lira', color: 0x10b981, accent: 0xd1fae5, speed: 9.0, dmg: 0.85 },
      { name: 'Bram', color: 0xf59e0b, accent: 0xfef3c7, speed: 6.4, dmg: 1.3 }
    ];

    let renderer, scene, camera;
    try {
      setProgress(25, 'Menginisialisasi renderer 3D...');
      scene = new THREE.Scene();
      scene.background = new THREE.Color(0x86c8e7);
      scene.fog = new THREE.Fog(0x86c8e7, 28, 75);
      camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 140);
      renderer = new THREE.WebGLRenderer({ antialias: !state.lowQuality, powerPreference: 'high-performance' });
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.setPixelRatio(state.lowQuality ? 1 : Math.min(window.devicePixelRatio || 1, 2));
      renderer.shadowMap.enabled = !state.lowQuality;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      $('world').appendChild(renderer.domElement);
    } catch (err) {
      loadingEl.innerHTML = '<div><h2>WebGL Tidak Didukung</h2><p>Browser/perangkat ini tidak dapat menjalankan grafis 3D.</p></div>';
      throw err;
    }

    setProgress(50, 'Membangun dunia & pencahayaan...');
    scene.add(new THREE.HemisphereLight(0xffffff, 0x4f7a56, 0.9));
    const sunLight = new THREE.DirectionalLight(0xfff4d6, 1.15);
    sunLight.position.set(18, 28, 12);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.set(1024, 1024);
    sunLight.shadow.camera.near = 2;
    sunLight.shadow.camera.far = 70;
    const d = 26;
    sunLight.shadow.camera.left = -d; sunLight.shadow.camera.right = d;
    sunLight.shadow.camera.top = d; sunLight.shadow.camera.bottom = -d;
    scene.add(sunLight);

    const ground = new THREE.Mesh(new THREE.CircleGeometry(42, 48), new THREE.MeshStandardMaterial({ color: 0x679e65, roughness: 0.9 }));
    ground.rotation.x = -Math.PI / 2; ground.receiveShadow = true;
    scene.add(ground);

    const pathMesh = new THREE.Mesh(new THREE.RingGeometry(6, 8.2, 32), new THREE.MeshStandardMaterial({ color: 0xc9be8f, roughness: 0.95 }));
    pathMesh.rotation.x = -Math.PI / 2; pathMesh.position.y = 0.02; pathMesh.receiveShadow = true;
    scene.add(pathMesh);

    const colliders = [];
    const trunkGeo = new THREE.CylinderGeometry(0.3, 0.45, 2.2, 7);
    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x6e4b32 });
    const leafGeo = new THREE.ConeGeometry(1.8, 3.6, 8);
    const leafMat = new THREE.MeshStandardMaterial({ color: 0x3b7a4a });
    [[-12, -10], [12, -12], [-16, 6], [15, 8], [-8, 16], [10, 15], [-20, -4], [20, -6], [0, -20], [-22, 12], [22, 14]].forEach(([x, z]) => {
      const tree = new THREE.Group();
      const trunk = new THREE.Mesh(trunkGeo, trunkMat); trunk.position.y = 1.1; trunk.castShadow = true;
      const leaves = new THREE.Mesh(leafGeo, leafMat); leaves.position.y = 3.5; leaves.castShadow = true;
      tree.add(trunk, leaves); tree.position.set(x, 0, z);
      scene.add(tree); colliders.push({ x, z, r: 0.9 });
    });

    const npc = new THREE.Group();
    const npcBody = new THREE.Mesh(new THREE.CapsuleGeometry(0.45, 1.0, 6, 12), new THREE.MeshStandardMaterial({ color: 0x8b5cf6 }));
    npcBody.position.y = 0.95; npcBody.castShadow = true;
    const npcHead = new THREE.Mesh(new THREE.SphereGeometry(0.32, 12, 12), new THREE.MeshStandardMaterial({ color: 0xfde68a }));
    npcHead.position.y = 1.85;
    const npcMark = new THREE.Mesh(new THREE.OctahedronGeometry(0.22), new THREE.MeshBasicMaterial({ color: 0xffe6a3 }));
    npcMark.position.y = 2.65;
    npc.add(npcBody, npcHead, npcMark); npc.position.set(0, 0, -5);
    scene.add(npc); colliders.push({ x: 0, z: -5, r: 0.8 });

    const crystalCoords = [[8, -6], [-9, -5], [10, 9], [-11, 10], [0, 14]];
    const crystals = [];
    const crystalGeo = new THREE.OctahedronGeometry(0.55);
    const crystalMat = new THREE.MeshStandardMaterial({ color: 0x38bdf8, emissive: 0x0284c7, emissiveIntensity: 0.65, roughness: 0.2 });
    crystalCoords.forEach(([x, z], idx) => {
      const mesh = new THREE.Mesh(crystalGeo, crystalMat);
      mesh.position.set(x, 1.1, z); mesh.castShadow = true;
      const isCollected = state.collected.includes(idx);
      mesh.visible = !isCollected; scene.add(mesh);
      crystals.push({ id: idx, mesh, x, z, collected: isCollected });
    });

    const player = new THREE.Group();
    const bodyMat = new THREE.MeshStandardMaterial({ color: HEROES[state.heroIndex].color });
    const bodyMesh = new THREE.Mesh(new THREE.CapsuleGeometry(0.42, 0.9, 6, 12), bodyMat);
    bodyMesh.position.y = 0.9; bodyMesh.castShadow = true;
    const headMesh = new THREE.Mesh(new THREE.SphereGeometry(0.3, 12, 12), new THREE.MeshStandardMaterial({ color: 0xffedd5 }));
    headMesh.position.y = 1.75; headMesh.castShadow = true;
    const swordMat = new THREE.MeshStandardMaterial({ color: HEROES[state.heroIndex].accent });
    const swordMesh = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.95, 0.12), swordMat);
    swordMesh.position.set(0.58, 1.1, 0.25); swordMesh.rotation.x = 0.4;
    player.add(bodyMesh, headMesh, swordMesh); player.position.set(0, 0, 2);
    scene.add(player);

    const skillRing = new THREE.Mesh(new THREE.RingGeometry(0.8, 1.4, 24), new THREE.MeshBasicMaterial({ color: 0xffe6a3, side: THREE.DoubleSide, transparent: true, opacity: 0 }));
    skillRing.rotation.x = -Math.PI / 2; skillRing.position.y = 0.1; player.add(skillRing);

    setProgress(85, 'Menyiapkan kontrol sentuh...');
    let camYaw = 0, camPitch = 0.35, vy = 0, grounded = true, attackAnim = 0, skillAnim = 0, skillCooldown = 0;

    const stick = $('stick'), knob = $('knob');
    let stickActive = false, stickPointerId = null, moveVec = { x: 0, y: 0 };
    function updateKnob(clientX, clientY) {
      const rect = stick.getBoundingClientRect();
      const cx = rect.left + rect.width / 2, cy = rect.top + rect.height / 2, maxR = rect.width * 0.35;
      let dx = clientX - cx, dy = clientY - cy, dist = Math.hypot(dx, dy);
      if (dist > maxR) { dx = (dx / dist) * maxR; dy = (dy / dist) * maxR; }
      knob.style.transform = `translate(${dx}px, ${dy}px)`;
      moveVec.x = dx / maxR; moveVec.y = dy / maxR;
    }
    stick.addEventListener('pointerdown', (e) => { stickActive = true; stickPointerId = e.pointerId; stick.setPointerCapture(e.pointerId); updateKnob(e.clientX, e.clientY); });
    stick.addEventListener('pointermove', (e) => { if (stickActive && e.pointerId === stickPointerId) updateKnob(e.clientX, e.clientY); });
    function resetStick(e) { if (e.pointerId !== stickPointerId) return; stickActive = false; stickPointerId = null; knob.style.transform = 'translate(0px, 0px)'; moveVec.x = 0; moveVec.y = 0; }
    stick.addEventListener('pointerup', resetStick); stick.addEventListener('pointercancel', resetStick);

    let camDrag = false, lastCamX = 0, lastCamY = 0;
    renderer.domElement.addEventListener('pointerdown', (e) => { camDrag = true