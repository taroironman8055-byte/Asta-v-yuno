<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Black Clover: Asta vs Yuno — Mini Arena</title>
<style>
:root{color-scheme:dark;--panel:rgba(5,12,27,.78)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#07101e;font-family:system-ui,Arial,sans-serif;touch-action:none}
canvas{display:block;width:100%;height:100%}
#hud{position:fixed;inset:0;pointer-events:none;color:white}
.top{position:absolute;top:max(12px,env(safe-area-inset-top));left:12px;right:12px;display:flex;gap:12px;justify-content:space-between}
.fighter{width:min(42vw,360px);padding:9px 11px;border:1px solid #ffffff30;border-radius:12px;background:var(--panel);backdrop-filter:blur(8px)}
.name{font-size:13px;font-weight:900;letter-spacing:1px;display:flex;justify-content:space-between;gap:8px}
.bar{height:10px;margin-top:7px;border-radius:99px;overflow:hidden;background:#ffffff20}
.fill{height:100%;width:100%;transition:width .12s}
#astaHP{background:linear-gradient(90deg,#e54848,#ff9d55)}
#yunoHP{background:linear-gradient(90deg,#1e9bff,#70f0ff)}
.subbar{height:5px;margin-top:5px;background:#ffffff18;border-radius:99px;overflow:hidden}
#manaFill{height:100%;width:100%;background:#4bd8ff}
#status{position:absolute;top:105px;left:50%;transform:translateX(-50%);text-align:center;font-weight:800;font-size:12px;letter-spacing:1.5px;text-shadow:0 2px 8px #000;white-space:nowrap}
#message{position:absolute;left:50%;top:43%;transform:translate(-50%,-50%);font-size:clamp(22px,5vw,42px);font-weight:1000;letter-spacing:2px;text-shadow:0 4px 16px #000;text-align:center;opacity:0;transition:opacity .2s}
#help{position:absolute;top:145px;left:50%;transform:translateX(-50%);color:#d8e8ff;font-size:11px;text-align:center;opacity:.85;width:90%}
#controls{position:fixed;inset:0;pointer-events:none}
#stickBase{position:absolute;left:max(20px,env(safe-area-inset-left));bottom:max(22px,env(safe-area-inset-bottom));width:140px;height:140px;border-radius:50%;background:#b8d9ff20;border:2px solid #d7edff55;pointer-events:auto;touch-action:none}
#stick{position:absolute;left:50%;top:50%;width:58px;height:58px;margin:-29px;border-radius:50%;background:#d9f0ff65;border:2px solid #fff9;box-shadow:0 3px 14px #0008;pointer-events:none}
#buttons{position:absolute;right:max(18px,env(safe-area-inset-right));bottom:max(20px,env(safe-area-inset-bottom));display:grid;grid-template-columns:repeat(2,76px);grid-template-rows:repeat(2,68px);gap:10px;pointer-events:auto}
.btn{border:1px solid #ffffff88;border-radius:18px;color:white;background:linear-gradient(145deg,#263e63dd,#101b32ee);font-weight:900;font-size:11px;letter-spacing:.4px;box-shadow:0 5px 15px #0008;touch-action:none}
.btn:active,.btn.down{transform:scale(.94);background:linear-gradient(145deg,#3979a9,#1b3150)}
#dash{grid-column:2;grid-row:1}#slash{grid-column:1;grid-row:2}
#deflect{grid-column:2;grid-row:2;border-color:#64eaff;color:#9ff3ff}
#restart{position:absolute;top:max(12px,env(safe-area-inset-top));left:50%;transform:translateX(-50%);pointer-events:auto;border:1px solid #ffffff66;border-radius:99px;padding:7px 12px;color:white;background:#101b32cc;font-size:11px;font-weight:800}
#rotateHint{position:absolute;bottom:8px;left:50%;transform:translateX(-50%);font-size:10px;color:#d8e8ff99;white-space:nowrap}
@media(max-height:500px){#stickBase{width:112px;height:112px}#stick{width:48px;height:48px;margin:-24px}#buttons{grid-template-columns:repeat(2,68px);grid-template-rows:repeat(2,58px)}.btn{border-radius:14px}#help{display:none}}
</style>
</head>
<body>
<div id="hud">
  <div class="top">
    <div class="fighter"><div class="name"><span>ASTA</span><span id="astaHPText">100 HP</span></div><div class="bar"><div class="fill" id="astaHP"></div></div><div class="subbar"><div id="manaFill"></div></div><div style="font-size:9px;color:#a8eaff;margin-top:3px">ANTI-MAGIC RESERVE</div></div>
    <div class="fighter"><div class="name"><span>YUNO · AI</span><span id="yunoHPText">100 HP</span></div><div class="bar"><div class="fill" id="yunoHP"></div></div></div>
  </div>
  <div id="status">DUEL IN THE FORBIDDEN ARENA</div>
  <div id="help">Move with the left stick · Dash to evade · Slash at close range · Deflect wind blasts</div>
  <div id="message"></div><div id="rotateHint">Landscape mode recommended</div>
</div>
<div id="controls">
  <div id="stickBase"><div id="stick"></div></div>
  <div id="buttons"><button class="btn" id="dash">DASH</button><button class="btn" id="slash">SWORD<br>SLASH</button><button class="btn" id="deflect">ANTI-MAGIC<br>DEFLECT</button></div>
  <button id="restart">↻ RESTART DUEL</button>
</div>
<script type="importmap">
{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}
</script>
<script type="module">
import * as THREE from 'three';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x91b8d1);
scene.fog = new THREE.Fog(0x91b8d1, 24, 65);
const camera = new THREE.PerspectiveCamera(58, innerWidth/innerHeight, .1, 120);
const renderer = new THREE.WebGLRenderer({antialias:true, powerPreference:"high-performance"});
renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
renderer.setSize(innerWidth, innerHeight);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.prepend(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xdff3ff,0x34435a,2));
const sun = new THREE.DirectionalLight(0xfff1d6,2.2);
sun.position.set(-8,15,9); sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);
sun.shadow.camera.left=-22; sun.shadow.camera.right=22;
sun.shadow.camera.top=22; sun.shadow.camera.bottom=-22;
scene.add(sun);

const mat=(color,roughness=.65,metalness=0)=>new THREE.MeshStandardMaterial({color,roughness,metalness});
const floorMat=mat(0x536b70), stone=mat(0x71818a), gold=mat(0xd7b65d,.4,.5);
const ground=new THREE.Mesh(new THREE.PlaneGeometry(90,90),floorMat);
ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);
const arena=new THREE.Mesh(new THREE.CylinderGeometry(13,13,.25,48),mat(0x7d8d91));
arena.position.y=.12; arena.receiveShadow=true; arena.castShadow=true; scene.add(arena);
const ring=new THREE.Mesh(new THREE.TorusGeometry(11.8,.12,8,64),gold);
ring.rotation.x=Math.PI/2; ring.position.y=.27; scene.add(ring);
for(let i=0;i<16;i++){
 const a=i/16*Math.PI*2;
 const pillar=new THREE.Mesh(new THREE.CylinderGeometry(.35,.48,3.2,8),stone);
 pillar.position.set(Math.cos(a)*15,1.6,Math.sin(a)*15); pillar.castShadow=true; scene.add(pillar);
 const cap=new THREE.Mesh(new THREE.CylinderGeometry(.65,.65,.25,8),gold);
 cap.position.set(Math.cos(a)*15,3.25,Math.sin(a)*15); scene.add(cap);
}
for(let i=0;i<24;i++){
 const mote=new THREE.Mesh(new THREE.IcosahedronGeometry(.12+Math.random()*.15,1),new THREE.MeshBasicMaterial({color:i%2?0x8ceaff:0xf6d78c}));
 mote.position.set((Math.random()-.5)*55,1+Math.random()*12,(Math.random()-.5)*55); scene.add(mote);
}

function makeFighter(kind){
 const g=new THREE.Group(); scene.add(g);
 const isA=kind==='asta';
 const bodyMat=mat(isA?0x202633:0x263f73), skin=mat(0xe2ad85), cloth=mat(isA?0x151923:0x18315e), hair=mat(isA?0x252a32:0x8dd9ee);
 const torso=new THREE.Mesh(new THREE.CapsuleGeometry(.48,.85,5,10),bodyMat); torso.position.y=1.55; torso.castShadow=true; g.add(torso);
 const head=new THREE.Mesh(new THREE.SphereGeometry(.38,16,12),skin); head.position.y=2.45; head.castShadow=true; g.add(head);
 const hairMesh=new THREE.Mesh(new THREE.SphereGeometry(.4,12,8,0,Math.PI*2,0,Math.PI*.58),hair); hairMesh.position.set(0,2.58,0); hairMesh.scale.set(1.1,.9,1); g.add(hairMesh);
 const cape=new THREE.Mesh(new THREE.ConeGeometry(.65,1.25,8),cloth); cape.position.set(0,1.35,-.48); cape.rotation.x=-.18; cape.castShadow=true; g.add(cape);
 const legMat=mat(0x20232b);
 for(const x of [-.22,.22]){const leg=new THREE.Mesh(new THREE.CapsuleGeometry(.17,.72,4,8),legMat);leg.position.set(x,.55,0);leg.castShadow=true;g.add(leg);}
 for(const x of [-.57,.57]){const arm=new THREE.Mesh(new THREE.CapsuleGeometry(.14,.62,4,8),skin);arm.position.set(x,1.65,0);arm.rotation.z=x<0?.15:-.15;arm.castShadow=true;g.add(arm);}
 if(isA){
  const sword=new THREE.Group();
  const blade=new THREE.Mesh(new THREE.BoxGeometry(.13,1.65,.22),mat(0x3b4651,.3,.75));blade.position.y=.85;sword.add(blade);
  const edge=new THREE.Mesh(new THREE.BoxGeometry(.025,1.5,.235),mat(0x9cecff,.2,.8));edge.position.set(.07,.85,0);sword.add(edge);
  const guard=new THREE.Mesh(new THREE.BoxGeometry(.55,.12,.3),gold);guard.position.y=.12;sword.add(guard);
  sword.position.set(.72,1.05,.15);sword.rotation.z=-.35;g.add(sword);g.userData.sword=sword;
 }else{
  const orb=new THREE.Mesh(new THREE.IcosahedronGeometry(.22,1),new THREE.MeshBasicMaterial({color:0x74e8ff}));orb.position.set(.62,1.85,.1);g.add(orb);
 }
 g.userData.kind=kind;return g;
}
const asta=makeFighter('asta'), yuno=makeFighter('yuno');
const initialAsta=new THREE.Vector3(0,0,4), initialYuno=new THREE.Vector3(0,0,-5);
const state={astaHP:100,yunoHP:100,mana:100,deflect:0,dash:0,slash:0,aiShot:1.6,projectiles:[],effects:[],gameOver:false};
asta.position.copy(initialAsta);yuno.position.copy(initialYuno);yuno.rotation.y=Math.PI;

function burst(pos,color=0x70eaff){
 const mesh=new THREE.Mesh(new THREE.SphereGeometry(.2,10,8),new THREE.MeshBasicMaterial({color,transparent:true,opacity:.8}));
 mesh.position.copy(pos);scene.add(mesh);state.effects.push({mesh,life:.35,max:.35});
}
function makeProjectile(pos,dir,owner='yuno'){
 const mesh=new THREE.Mesh(new THREE.SphereGeometry(.34,14,10),new THREE.MeshBasicMaterial({color:owner==='asta'?0x9efaff:0x55cfff}));
 const halo=new THREE.Mesh(new THREE.TorusGeometry(.48,.045,6,20),new THREE.MeshBasicMaterial({color:0xb8f7ff}));
 mesh.add(halo);mesh.position.copy(pos);scene.add(mesh);
 state.projectiles.push({mesh,dir:dir.clone().normalize(),owner,life:4});
}
function knock(target,from,power){
 const dir=target.position.clone().sub(from).setY(0).normalize();
 target.position.addScaledVector(dir,power);
}
function showMessage(t,ms=600){
 const el=document.getElementById('message');el.textContent=t;el.style.opacity=1;
 clearTimeout(showMessage.timer);showMessage.timer=setTimeout(()=>el.style.opacity=0,ms);
}
let moveDir=new THREE.Vector3(), joystick={x:0,y:0};
function slash(){
 if(state.gameOver||state.slash>0)return;
 state.slash=.48;
 if(asta.position.distanceTo(yuno.position)<3){
  state.yunoHP=Math.max(0,state.yunoHP-17);
  burst(yuno.position.clone().add(new THREE.Vector3(0,1.5,0)),0xffe1a0);
  knock(yuno,asta.position,.7);showMessage('SWORD IMPACT',350);
 }
}
function dash(){
 if(state.gameOver||state.dash>0)return;
 state.dash=.55;
 const dir=moveDir.lengthSq()>.05?moveDir.clone():new THREE.Vector3().subVectors(yuno.position,asta.position).setY(0).normalize();
 asta.position.addScaledVector(dir,2.3);
 burst(asta.position.clone().add(new THREE.Vector3(0,1,0)),0x9cecff);
}
function deflect(){
 if(state.gameOver||state.deflect>0)return;
 state.deflect=1.15;
 let caught=false;
 for(const p of state.projectiles){
  if(p.owner==='yuno'&&p.mesh.position.distanceTo(asta.position.clone().add(new THREE.Vector3(0,1,0)))<3.5){
   p.owner='asta';p.dir.copy(new THREE.Vector3().subVectors(yuno.position, p.mesh.position).normalize());
   p.mesh.material.color.setHex(0xbaffff);p.life=3;caught=true;
  }
 }
 burst(asta.position.clone().add(new THREE.Vector3(0,1.4,0)),0x9df5ff);
 showMessage(caught?'ANTI-MAGIC REFLECT!':'ANTI-MAGIC GUARD',500);
}

const base=document.getElementById('stickBase'),knob=document.getElementById('stick');
let stickPointer=null;
function setStick(e){
 const r=base.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;
 let dx=e.clientX-cx,dy=e.clientY-cy,max=Math.min(r.width,r.height)*.34,len=Math.hypot(dx,dy);
 if(len>max){dx=dx/len*max;dy=dy/len*max;}
 joystick.x=dx/max;joystick.y=dy/max;knob.style.transform=`translate(${dx}px,${dy}px)`;
}
base.addEventListener('pointerdown',e=>{e.preventDefault();stickPointer=e.pointerId;base.setPointerCapture(e.pointerId);setStick(e);});
base.addEventListener('pointermove',e=>{if(e.pointerId===stickPointer)setStick(e);});
function resetStick(){stickPointer=null;joystick.x=joystick.y=0;knob.style.transform='translate(0px,0px)';}
base.addEventListener('pointerup',resetStick);base.addEventListener('pointercancel',resetStick);base.addEventListener('lostpointercapture',resetStick);
function bindButton(id,fn){
 const el=document.getElementById(id);
 el.addEventListener('pointerdown',e=>{e.preventDefault();el.classList.add('down');fn();});
 ['pointerup','pointercancel','pointerleave'].forEach(ev=>el.addEventListener(ev,()=>el.classList.remove('down')));
}
bindButton('dash',dash);bindButton('slash',slash);bindButton('deflect',deflect);
document.getElementById('restart').addEventListener('click',resetGame);

function clearObjects(list){for(const item of list)scene.remove(item.mesh);list.length=0;}
function resetGame(){
 state.astaHP=100;state.yunoHP=100;state.mana=100;state.deflect=0;state.dash=0;state.slash=0;state.aiShot=1.4;state.gameOver=false;
 clearObjects(state.projectiles);clearObjects(state.effects);
 asta.position.copy(initialAsta);yuno.position.copy(initialYuno);asta.rotation.set(0,0,0);yuno.rotation.set(0,Math.PI,0);
 if(asta.userData.sword)asta.userData.sword.rotation.z=-.35;
 resetStick();showMessage('DUEL START!',700);updateUI();
}
function updateUI(){
 document.getElementById('astaHP').style.width=state.astaHP+'%';
 document.getElementById('yunoHP').style.width=state.yunoHP+'%';
 document.getElementById('manaFill').style.width=state.mana+'%';
 document.getElementById('astaHPText').textContent=Math.ceil(state.astaHP)+' HP';
 document.getElementById('yunoHPText').textContent=Math.ceil(state.yunoHP)+' HP';
}
const clock=new THREE.Clock(),cameraOffset=new THREE.Vector3(0,5.2,9.5);
const cameraLook=new THREE.Vector3();
function update(dt){
 if(state.gameOver)return;
 state.mana=Math.min(100,state.mana+12*dt);
 state.deflect=Math.max(0,state.deflect-dt);state.dash=Math.max(0,state.dash-dt);state.slash=Math.max(0,state.slash-dt);
 // Animate the sword from the slash timer; no delayed callbacks are needed.
 if(asta.userData.sword){
  const t=state.slash>0?1-state.slash/.48:0;
  const swing=state.slash>0?Math.sin(Math.min(1,t*2.2)*Math.PI)*.85:0;
  asta.userData.sword.rotation.z=-.35-swing;
 }
 // Movement is aligned with the fixed third-person camera.
 moveDir.set(joystick.x,0,-joystick.y);
 if(moveDir.lengthSq()>.02){
  moveDir.normalize();asta.position.addScaledVector(moveDir,5.5*dt);
  asta.rotation.y=Math.atan2(moveDir.x,moveDir.z);
 }
 asta.position.x=THREE.MathUtils.clamp(asta.position.x,-10.5,10.5);
 asta.position.z=THREE.MathUtils.clamp(asta.position.z,-10.5,10.5);

 const toAsta=new THREE.Vector3().subVectors(asta.position,yuno.position);toAsta.y=0;
 const dist=toAsta.length();
 yuno.rotation.y=Math.atan2(toAsta.x,toAsta.z);
 if(dist>6.3)yuno.position.addScaledVector(toAsta.clone().normalize(),2.1*dt);
 else if(dist<4.5)yuno.position.addScaledVector(toAsta.clone().normalize(),-1.6*dt);
 state.aiShot-=dt;
 if(state.aiShot<=0&&dist<17){
  const aim=asta.position.clone().add(new THREE.Vector3(0,1.25,0)).sub(yuno.position.clone().add(new THREE.Vector3(0,1.55,0))).normalize();
  makeProjectile(yuno.position.clone().add(new THREE.Vector3(0,1.55,0)).addScaledVector(aim,.8),aim,'yuno');
  state.aiShot=2.1+Math.random()*.8;
 }
 for(let i=state.projectiles.length-1;i>=0;i--){
  const p=state.projectiles[i];p.life-=dt;p.mesh.position.addScaledVector(p.dir,13*dt);
  const astaTarget=asta.position.clone().add(new THREE.Vector3(0,1.1,0));
  const yunoTarget=yuno.position.clone().add(new THREE.Vector3(0,1.2,0));
  if(p.owner==='asta'&&p.mesh.position.distanceTo(yunoTarget)<.9){
   state.yunoHP=Math.max(0,state.yunoHP-22);burst(p.mesh.position,0xbaffff);scene.remove(p.mesh);state.projectiles.splice(i,1);continue;
  }
  if(p.owner==='yuno'&&p.mesh.position.distanceTo(astaTarget)<.85){
   if(state.deflect>0){
    // Keep the projectile alive and reverse it toward Yuno.
    p.owner='asta';p.dir.copy(new THREE.Vector3().subVectors(yunoTarget,p.mesh.position).normalize());
    p.mesh.position.copy(astaTarget).addScaledVector(p.dir,.9);p.mesh.material.color.setHex(0xbaffff);p.life=3;
   }else{
    state.astaHP=Math.max(0,state.astaHP-12);burst(p.mesh.position,0x55cfff);scene.remove(p.mesh);state.projectiles.splice(i,1);
   }
   continue;
  }
  if(p.life<=0){scene.remove(p.mesh);state.projectiles.splice(i,1);}
 }
 for(let i=state.effects.length-1;i>=0;i--){
  const e=state.effects[i];e.life-=dt;const s=1+(1-e.life/e.max)*3;
  e.mesh.scale.setScalar(s);e.mesh.material.opacity=Math.max(0,e.life/e.max);
  if(e.life<=0){scene.remove(e.mesh);state.effects.splice(i,1);}
 }
 if(state.astaHP<=0||state.yunoHP<=0){
  state.gameOver=true;showMessage(state.yunoHP<=0?'ASTA WINS!':'YUNO WINS!',5000);
 }
 const desired=asta.position.clone().add(cameraOffset);
 camera.position.lerp(desired,1-Math.pow(.001,dt));
 cameraLook.copy(asta.position).add(new THREE.Vector3(0,1.4,0)).lerp(yuno.position.clone().add(new THREE.Vector3(0,1.3,0)),.28);
 camera.lookAt(cameraLook);
 updateUI();
}
function animate(){requestAnimationFrame(animate);const dt=Math.min(clock.getDelta(),.04);update(dt);renderer.render(scene,camera);}
animate();
addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();
 renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));renderer.setSize(innerWidth,innerHeight);
});
showMessage('DUEL START!',1000);
</script>
</body>
</html>
