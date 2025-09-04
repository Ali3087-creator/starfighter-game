<!doctype html>

<html lang="fa">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,viewport-fit=cover" />
  <title>Starfighter — بازی شبیه جنگ ستارگان (Mobile)</title>
  <style>
    :root{--ui-bg:rgba(0,0,0,0.35);--accent:#ffd166}
    html,body{height:100%;margin:0;background:#000;color:#fff;font-family:system-ui,-apple-system,Segoe UI,Roboto,'Noto Sans',sans-serif}
    #game{position:fixed;inset:0;touch-action:none}
    .hud{position:fixed;left:12px;top:12px;background:var(--ui-bg);backdrop-filter:blur(6px);padding:8px 12px;border-radius:10px}
    .center-hud{position:fixed;left:50%;transform:translateX(-50%);top:12px;background:var(--ui-bg);padding:6px 10px;border-radius:10px}
    .btn{display:inline-block;padding:8px 10px;border-radius:8px;background:rgba(255,255,255,0.06);font-weight:600}
    .joystick{position:fixed;bottom:12px;left:12px;width:130px;height:130px;border-radius:50%;background:rgba(255,255,255,0.02);touch-action:none}
    .thumb{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:46px;height:46px;border-radius:50%;background:linear-gradient(180deg, rgba(255,255,255,0.1), rgba(0,0,0,0.2));box-shadow:0 6px 18px rgba(0,0,0,0.6)}
    .fire-btn{position:fixed;right:18px;bottom:24px;width:86px;height:86px;border-radius:50%;background:linear-gradient(180deg,#ff4d4d,#aa0011);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:18px;box-shadow:0 10px 30px rgba(255,77,77,0.18)}
    .controls-hint{font-size:12px;opacity:0.8}
    .overlay{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;pointer-events:none}
    .label{font-size:13px}
    footer.hint{position:fixed;right:12px;top:12px;background:var(--ui-bg);padding:6px 10px;border-radius:8px}
  </style>
</head>
<body>
  <div id="game"></div>
  <div class="hud">
    <div>جان: <span id="hp">100</span></div>
    <div>امتیاز: <span id="score">0</span></div>
  </div>
  <div class="center-hud"> <span class="label">Starfighter — لمس برای کنترل / شیب تلفن پشتیبانی می‌شود</span></div>
  <div class="joystick" id="joystick" aria-hidden="true"><div class="thumb" id="thumb"></div></div>
  <div class="fire-btn" id="fire">شلیک</div>
  <div class="overlay"></div>
  <footer class="hint">برای بهترین عملکرد: خاموش بودن دیگر اپ‌ها، و استفاده از آخرین مرورگر اندروید (Chrome/Firefox)</footer><script type="module">
import * as THREE from 'https://unpkg.com/three@0.156.0/build/three.module.js';
import { EffectComposer } from 'https://unpkg.com/three@0.156.0/examples/jsm/postprocessing/EffectComposer.js';
import { RenderPass } from 'https://unpkg.com/three@0.156.0/examples/jsm/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'https://unpkg.com/three@0.156.0/examples/jsm/postprocessing/UnrealBloomPass.js';

// ---------- Basic setup ----------
const container = document.getElementById('game');
const renderer = new THREE.WebGLRenderer({ antialias:true, powerPreference:'high-performance', alpha:false });
renderer.setPixelRatio(window.devicePixelRatio > 1 ? 1.5 : 1);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.outputEncoding = THREE.sRGBEncoding;
container.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.fog = new THREE.FogExp2(0x000000, 0.0008);

const camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 10000);
camera.position.set(0, 6, 18);

// composer + bloom
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new UnrealBloomPass(new THREE.Vector2(window.innerWidth, window.innerHeight), 0.9, 0.6, 0.2));

// resize
window.addEventListener('resize', onWindowResize);
function onWindowResize(){
  camera.aspect = window.innerWidth/window.innerHeight; camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight); composer.setSize(window.innerWidth, window.innerHeight);
}

// ---------- Lights ----------
const hemi = new THREE.HemisphereLight(0x555577, 0x111122, 0.6); scene.add(hemi);
const dir = new THREE.DirectionalLight(0xffffff, 1.0); dir.position.set(5,10,7); scene.add(dir);

// ---------- Player ship (procedural) ----------
const player = new THREE.Group();
{
  const bodyMat = new THREE.MeshStandardMaterial({color:0x2233ff, metalness:0.7, roughness:0.3, emissive:0x001133, emissiveIntensity:0.8});
  const body = new THREE.CylinderGeometry(0.6, 1.2, 6, 12);
  const bodyMesh = new THREE.Mesh(body, bodyMat); bodyMesh.rotation.z = Math.PI/2; player.add(bodyMesh);
  const cockpit = new THREE.SphereGeometry(0.8,16,12);
  const cockpitMat = new THREE.MeshPhysicalMaterial({color:0x001122, roughness:0.05, transmission:0.9, thickness:0.6, reflectivity:0.5});
  const cockpitMesh = new THREE.Mesh(cockpit, cockpitMat); cockpitMesh.position.set(2.1,0,0); player.add(cockpitMesh);
  const wingGeo = new THREE.BoxGeometry(6,0.12,2.6);
  const wingMat = new THREE.MeshStandardMaterial({color:0x4455ff, metalness:0.6, roughness:0.25});
  const wing = new THREE.Mesh(wingGeo, wingMat); wing.position.set(0,-0.8,0); wing.rotation.y = Math.PI/8; player.add(wing);
}
player.position.set(0,0,-6);
scene.add(player);

// engine glow (simple sprite)
const engineGeom = new THREE.SphereGeometry(0.8,12,8);
const engineMat = new THREE.MeshBasicMaterial({color:0xff6a00, transparent:true, opacity:0.85});
const engine = new THREE.Mesh(engineGeom, engineMat); engine.position.set(-3.1,0,0); engine.scale.set(0.6,0.6,1.6); player.add(engine);

// ---------- Starfield ----------
const starsGeo = new THREE.BufferGeometry();
const count = 8000;
const positions = new Float32Array(count*3);
for(let i=0;i<count;i++){
  positions[i*3] = (Math.random()-0.5)*2000;
  positions[i*3+1] = (Math.random()-0.5)*1200;
  positions[i*3+2] = -Math.random()*4000;
}
starsGeo.setAttribute('position', new THREE.BufferAttribute(positions,3));
const starsMat = new THREE.PointsMaterial({size:1.1, sizeAttenuation:true, color:0xffffff});
const starPoints = new THREE.Points(starsGeo, starsMat); scene.add(starPoints);

// ---------- Enemies (simple bots) ----------
const enemies = [];
const enemyGeo = new THREE.ConeGeometry(0.9,2.6,10);
const enemyMat = new THREE.MeshStandardMaterial({color:0xff5544, metalness:0.5, roughness:0.4});
function spawnEnemy(x,y,z){
  const m = new THREE.Mesh(enemyGeo, enemyMat);
  m.position.set(x,y,z); m.rotation.x = Math.PI; scene.add(m);
  enemies.push({mesh:m,vel: new THREE.Vector3((Math.random()-0.5)*0.5, (Math.random()-0.5)*0.2, 0.6 + Math.random()*0.8)});
}
for(let i=0;i<6;i++) spawnEnemy((i-3)*5, (Math.random()-0.5)*4, -60 - i*20);

// ---------- Laser pool ----------
const lasers = [];
const laserGeo = new THREE.CylinderGeometry(0.05,0.05,1.6,6);
const laserMat = new THREE.MeshBasicMaterial({color:0x66ffff});
function fireLaser(fromPos, dirVec){
  const l = new THREE.Mesh(laserGeo, laserMat);
  l.rotation.x = Math.PI/2;
  l.position.copy(fromPos);
  l.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0), dirVec.clone().normalize());
  scene.add(l);
  lasers.push({mesh:l,vel:dirVec.clone().multiplyScalar(60),life:1.4});
  playLaserSound();
}

// ---------- Explosion particles ----------
const particleGeom = new THREE.BufferGeometry();
const particleMat = new THREE.PointsMaterial({size:0.18});
const particlePool = [];
function explodeAt(pos, color=0xffaa33){
  const num = 30;
  const positions = new Float32Array(num*3);
  const velocities = [];
  for(let i=0;i<num;i++){
    positions[i*3] = pos.x; positions[i*3+1]=pos.y; positions[i*3+2]=pos.z;
    const v = new THREE.Vector3((Math.random()-0.5)*6, (Math.random()-0.5)*6, (Math.random()-0.5)*6);
    velocities.push(v);
  }
  const geom = new THREE.BufferGeometry(); geom.setAttribute('position', new THREE.BufferAttribute(positions,3));
  const mat = new THREE.PointsMaterial({size:0.18, color:color});
  const points = new THREE.Points(geom, mat);
  points.userData = {vel:velocities, life:1.6};
  scene.add(points);
  particlePool.push(points);
  playExplosionSound();
}

// ---------- Simple UI state ----------
let hp = 100; let score=0;
const hpEl = document.getElementById('hp'); const scoreEl = document.getElementById('score');
function updateHUD(){ hpEl.textContent = Math.max(0, Math.floor(hp)); scoreEl.textContent = Math.floor(score); }
updateHUD();

// ---------- Input (joystick + touch + tilt) ----------
const joystick = document.getElementById('joystick'); const thumb = document.getElementById('thumb');
let joyActive=false, joyId=null; let joyX=0, joyY=0;
const maxRadius = 46;
joystick.addEventListener('pointerdown', (e)=>{ joystick.setPointerCapture(e.pointerId); joyActive=true; joyId=e.pointerId; onJoyMove(e); });
joystick.addEventListener('pointermove', (e)=>{ if(!joyActive || e.pointerId!==joyId) return; onJoyMove(e); });
joystick.addEventListener('pointerup', (e)=>{ if(e.pointerId!==joyId) return; joystick.releasePointerCapture(e.pointerId); joyActive=false; joyId=null; joyX=joyY=0; thumb.style.transform='translate(-50%,-50%)'; });
function onJoyMove(e){ const rect = joystick.getBoundingClientRect(); const cx = rect.left + rect.width/2; const cy = rect.top + rect.height/2; let dx = e.clientX - cx; let dy = e.clientY - cy; const dist = Math.hypot(dx,dy); if(dist>maxRadius){ dx *= maxRadius/dist; dy *= maxRadius/dist; } thumb.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`; joyX = dx/maxRadius; joyY = -dy/maxRadius; }

// fire button
const fireBtn = document.getElementById('fire'); let firing=false; fireBtn.addEventListener('touchstart',(e)=>{e.preventDefault(); firing=true;}); fireBtn.addEventListener('touchend',(e)=>{e.preventDefault(); firing=false;}); fireBtn.addEventListener('mousedown',(e)=>{firing=true}); fireBtn.addEventListener('mouseup',(e)=>{firing=false});

// device tilt
let tiltX=0,tiltY=0; window.addEventListener('deviceorientation',(ev)=>{ if(ev.gamma!==null){ tiltX = ev.gamma/30; tiltY = ev.beta/60 - 0.35; } });

// ---------- Audio (procedural using WebAudio) ----------
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
// engine hum
const engineGain = audioCtx.createGain(); engineGain.gain.value = 0.02; engineGain.connect(audioCtx.destination);
const engineOsc = audioCtx.createOscillator(); engineOsc.type='sawtooth'; engineOsc.frequency.value=110; engineOsc.connect(engineGain); engineOsc.start();
function setEnginePitch(p){ engineOsc.frequency.setTargetAtTime(110 + p*120, audioCtx.currentTime, 0.02); engineGain.gain.setTargetAtTime(0.02 + p*0.04, audioCtx.currentTime, 0.1); }

function playLaserSound(){ const o = audioCtx.createOscillator(); const g = audioCtx.createGain(); o.type='square'; o.frequency.setValueAtTime(1200, audioCtx.currentTime); g.gain.setValueAtTime(0.002, audioCtx.currentTime);
  o.connect(g); g.connect(audioCtx.destination);
  o.frequency.exponentialRampToValueAtTime(300, audioCtx.currentTime + 0.08);
  g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.12);
  o.start(); o.stop(audioCtx.currentTime + 0.14);
}
function playExplosionSound(){ const b = audioCtx.createBufferSource(); const len = audioCtx.sampleRate*0.35; const buffer = audioCtx.createBuffer(1,len,audioCtx.sampleRate); const data = buffer.getChannelData(0);
  for(let i=0;i<len;i++){ data[i] = (Math.random()*2-1) * Math.exp(-3*i/len) * (1 - i/len); }
  b.buffer = buffer; const g = audioCtx.createGain(); g.gain.value = 0.5; b.connect(g); g.connect(audioCtx.destination); b.start();
}

// resume audio on first touch (mobile autoplay policy)
function resumeAudio(){ if(audioCtx.state!=='running'){ audioCtx.resume(); } window.removeEventListener('touchstart', resumeAudio); }
window.addEventListener('touchstart', resumeAudio);

// ---------- Game loop ----------
let last = performance.now(); let accSpawn = 0; let shootCooldown = 0;
function animate(t){
  const dt = Math.min(0.05, (t - last)/1000); last = t;

  // Player movement from joystick + tilt
  const moveX = joyX*8 + tiltX*6; const moveY = joyY*4 + tiltY*3;
  player.position.x += (moveX - player.position.x)*dt*4;
  player.position.y += (moveY - player.position.y)*dt*4;
  player.rotation.z = - (moveY)*0.25;
  player.rotation.y = - (moveX)*0.25;
  setEnginePitch(Math.abs(moveX)+Math.abs(moveY));

  // firing
  shootCooldown -= dt;
  if((firing || Math.abs(joyX)+Math.abs(joyY)===0) && shootCooldown <= 0){
    const worldPos = new THREE.Vector3().setFromMatrixPosition(player.matrixWorld);
    const dir = new THREE.Vector3(1,0,0).applyQuaternion(player.quaternion);
    fireLaser(worldPos.clone().add(dir.clone().multiplyScalar(3)), dir);
    shootCooldown = 0.20; // 5 shots/sec
  }

  // update lasers
  for(let i=lasers.length-1;i>=0;i--){ const L = lasers[i]; L.mesh.position.addScaledVector(L.vel, dt); L.life -= dt; if(L.life<=0 || L.mesh.position.z>50){ scene.remove(L.mesh); lasers.splice(i,1);} }

  // update enemies
  for(let i=enemies.length-1;i>=0;i--){ const e = enemies[i]; e.mesh.position.addScaledVector(e.vel, dt); // head toward player
    // simple AI: aim at player x,y slowly
    const toP = player.position.clone().sub(e.mesh.position);
    e.vel.x += (toP.x*0.1 - e.vel.x)*dt*0.5; e.vel.y += (toP.y*0.05 - e.vel.y)*dt*0.5;
    // collision with lasers
    for(let j=lasers.length-1;j>=0;j--){ const L = lasers[j]; if(L.mesh.position.distanceTo(e.mesh.position) < 1.2){ // hit
        scene.remove(L.mesh); lasers.splice(j,1);
        explodeAt(e.mesh.position, 0xffaa22);
        scene.remove(e.mesh); enemies.splice(i,1); score += 250; break;
    }}
    // reach near player -> damage
    if(e && e.mesh && e.mesh.position.distanceTo(player.position) < 2.4){ hp -= 18*dt; explodeAt(e.mesh.position, 0xff3366); scene.remove(e.mesh); enemies.splice(i,1); }
  }

  // particle updates
  for(let i=particlePool.length-1;i>=0;i--){ const p = particlePool[i]; p.userData.life -= dt; const posArr = p.geometry.attributes.position.array; const vel = p.userData.vel; for(let k=0;k<vel.length;k++){ posArr[k*3] += vel[k].x*dt; posArr[k*3+1] += vel[k].y*dt; posArr[k*3+2] += vel[k].z*dt; vel[k].x *= (1-0.9*dt); vel[k].y -= 6*dt; vel[k].z *= (1-0.9*dt); } p.geometry.attributes.position.needsUpdate = true; if(p.userData.life<=0){ scene.remove(p); particlePool.splice(i,1); }
  }

  // spawn new enemies gradually
  accSpawn += dt;
  if(accSpawn > 1.2){ accSpawn = 0; spawnEnemy((Math.random()-0.5)*18, (Math.random()-0.5)*6, -140 - Math.random()*60); }

  // move starfield slowly
  starPoints.rotation.y += dt*0.01;

  // camera follows slightly
  camera.position.x += (player.position.x*0.25 - camera.position.x)*dt*2.2;
  camera.position.y += (player.position.y*0.12 - camera.position.y)*dt*2.2;
  camera.lookAt(player.position.x+6, player.position.y, player.position.z);

  // update audio volume/pitch based on speed
  setEnginePitch((Math.abs(joyX)+Math.abs(joyY))*1.1);

  // HUD
  if(hp<=0){ hp=0; updateHUD(); endGame(); return; }
  updateHUD();

  // render
  composer.render();
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);

let gameOver=false;
function endGame(){ if(gameOver) return; gameOver=true; // show overlay
  const ov = document.querySelector('.overlay'); const div = document.createElement('div'); div.style.pointerEvents='auto'; div.style.background='rgba(0,0,0,0.6)'; div.style.padding='18px'; div.style.borderRadius='12px'; div.innerHTML = `<h2 style="margin:0 0 6px 0">بازی تمام شد</h2><div>امتیاز: ${Math.floor(score)}</div><div style="margin-top:8px"><button id="restart" class="btn">دوباره</button></div>`;
  ov.appendChild(div);
  document.getElementById('restart').addEventListener('click', ()=> location.reload());
}

// ---------- Helpful tips for replacing assets ----------
// - To use custom 3D models, add GLTFLoader and load small optimized glTF files (draco compressed if needed).
// - For high quality textures / music, host them on a fast CDN and swap into materials / Audio buffer.

// ---------- Small optimizations for mobile ----------
renderer.domElement.addEventListener('contextmenu', e=>e.preventDefault());
renderer.domElement.addEventListener('touchstart', e=>e.preventDefault(), {passive:false});

</script></body>
</html>
