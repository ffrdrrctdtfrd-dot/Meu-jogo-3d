<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover" />
  <title>Meu Mundo 3D</title>
  <style>
    html, body { margin:0; height:100%; background:#0e0e10; color:#fff; font-family:system-ui; }
    #app { position:fixed; inset:0; }
    /* UI básica mobile */
    .hud { position:fixed; left:1rem; right:1rem; bottom:1rem; display:flex; gap:.75rem; justify-content:space-between; }
    .btn { background:#1f1f24; border:1px solid #323238; color:#fff; padding:.75rem 1rem; border-radius:.75rem; font-weight:600; }
    .stick { width:88px; height:88px; border-radius:50%; background:#1f1f24; border:1px solid #323238; position:relative; touch-action:none; }
    .knob { width:42px; height:42px; border-radius:50%; background:#3b3b43; position:absolute; left:23px; top:23px; }
  </style>
</head>
<body>
  <canvas id="app"></canvas>
  <div class="hud">
    <div id="joystick" class="stick"><div class="knob"></div></div>
    <button id="jump" class="btn">Pular</button>
  </div>

  <script type="module">
    import * as THREE from "https://unpkg.com/three@0.165.0/build/three.module.js";
    import { OrbitControls } from "https://unpkg.com/three@0.165.0/examples/jsm/controls/OrbitControls.js";

    // Renderer responsivo
    const canvas = document.getElementById("app");
    const renderer = new THREE.WebGLRenderer({ canvas, antialias:true });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(window.innerWidth, window.innerHeight);

    // Cena e câmera
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0e0e10);
    const camera = new THREE.PerspectiveCamera(70, window.innerWidth/window.innerHeight, 0.1, 500);
    camera.position.set(6, 4, 6);

    // Controles (desligue no mobile se usar joystick)
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;

    // Luzes
    const hemi = new THREE.HemisphereLight(0xffffff, 0x444466, 1.0);
    scene.add(hemi);
    const dir = new THREE.DirectionalLight(0xffffff, 0.8);
    dir.position.set(5, 10, 5);
    scene.add(dir);

    // Chão estilo “placas”
    const planeGeo = new THREE.PlaneGeometry(50, 50, 20, 20);
    const planeMat = new THREE.MeshStandardMaterial({ color:0x2a2a33, wireframe:false });
    const ground = new THREE.Mesh(planeGeo, planeMat);
    ground.rotation.x = -Math.PI/2;
    ground.receiveShadow = true;
    scene.add(ground);

    // “Player” simples (capsule)
    const capsuleGeo = new THREE.CapsuleGeometry(0.35, 1.0, 8, 16);
    const capsuleMat = new THREE.MeshStandardMaterial({ color:0x4cc3ff, roughness:0.6, metalness:0.1 });
    const player = new THREE.Mesh(capsuleGeo, capsuleMat);
    player.position.set(0, 1, 0);
    player.castShadow = true;
    scene.add(player);

    // Obstáculos estilo blocos
    const boxMat = new THREE.MeshStandardMaterial({ color:0x8a8aff });
    for (let i=0; i<10; i++) {
      const b = new THREE.Mesh(new THREE.BoxGeometry(1,1,1), boxMat);
      b.position.set((Math.random()-0.5)*20, 0.5, (Math.random()-0.5)*20);
      scene.add(b);
    }

    // Joystick mobile
    const stick = document.getElementById("joystick");
    const knob = stick.querySelector(".knob");
    let velX = 0, velZ = 0;
    let dragging = false, origin = { x:0, y:0 };
    const maxR = 30;

    const getPos = e => {
      const t = e.touches ? e.touches[0] : e;
      const rect = stick.getBoundingClientRect();
      return { x: t.clientX - rect.left, y: t.clientY - rect.top };
    };
    const setKnob = (dx, dy) => {
      const r = Math.hypot(dx, dy);
      const k = r>maxR ? maxR/r : 1;
      knob.style.left = `${23 + dx*k}px`;
      knob.style.top  = `${23 + dy*k}px`;
      velX = (dx/maxR) * 0.08; // velocidade lateral
      velZ = (dy/maxR) * 0.08; // velocidade frente/atrás
    };
    stick.addEventListener("pointerdown", e => { dragging = true; origin = getPos(e); stick.setPointerCapture(e.pointerId); });
    stick.addEventListener("pointermove", e => { if(!dragging) return; const p = getPos(e); setKnob(p.x-origin.x, p.y-origin.y); });
    stick.addEventListener("pointerup", e => { dragging=false; knob.style.left="23px"; knob.style.top="23px"; velX=0; velZ=0; });

    // Pulo simples
    const jumpBtn = document.getElementById("jump");
    let vy = 0, onGround = true;
    jumpBtn.addEventListener("click", () => { if (onGround) { vy = 0.15; onGround = false; } });

    // Loop
    let last = performance.now();
    function tick(now) {
      const dt = Math.min((now-last)/16.67, 2); last = now;

      // Movimento
      player.position.x += velX * dt * 60;
      player.position.z -= velZ * dt * 60;

      // Gravidade/pulo
      vy -= 0.009 * dt * 60;
      player.position.y += vy * dt * 60;
      if (player.position.y <= 1) { player.position.y = 1; vy = 0; onGround = true; }

      controls.update();
      renderer.render(scene, camera);
      requestAnimationFrame(tick);
    }
    requestAnimationFrame(tick);

    // Resize
    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer
