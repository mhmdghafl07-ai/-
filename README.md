<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>روبن الحقيقي 3D</title>
<style>
body{margin:0;background:#111;font-family:Arial;overflow:hidden}
#hud{position:fixed;top:8px;left:8px;right:8px;display:flex;justify-content:space-between;color:#fff;font-weight:bold;z-index:10;background:rgba(0,0,0,.6);padding:10px;border-radius:10px}
#menu{position:fixed;inset:0;background:#0b1020;color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:20;text-align:center;padding:15px}
button{background:#ffcc00;border:0;padding:14px 25px;border-radius:12px;font-weight:bold;font-size:18px}
#ctrl{position:fixed;bottom:10px;left:0;right:0;display:none;justify-content:center;gap:8px;z-index:10}
#ctrl button{padding:15px 18px;font-size:20px;background:#fff}
#load{color:#ffcc00;margin-top:10px}
</style></head>
<body>
<div id="hud"><span>⭐ <span id="score">0</span></span><span>🪙 <span id="coins">0</span></span><span>❤️ <span id="lives">3</span></span></div>
<div id="menu"><h1>🦸 روبن الحقيقي 3D</h1><p>جاي يحمل روبن الحقيقي مالك...</p><button onclick="start()">▶️ العب</button><div id="load">اضغط العب وانتظر 10 ثواني لان الملف 22 ميجا</div></div>
<div id="ctrl"><button onclick="move(-1)">⬅️</button><button onclick="jump()">⬆️ قفز</button><button onclick="roll()">⬇️ نزل</button><button onclick="move(1)">➡️</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
<script>
let scene,camera,renderer,robin,clock,playing=false,score=0,coinsN=0,lives=3,coins=[],obs=[],lane=0,jumping=false,vy=0,rolling=false,rollTime=0;
let ROBIN_URL="https://files.catbox.moe/706b5q.glb";
function start(){
  document.getElementById('menu').style.display='none'; document.getElementById('ctrl').style.display='flex';
  scene=new THREE.Scene(); scene.background=new THREE.Color(0x87ceeb);
  camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,0.1,100);
  renderer=new THREE.WebGLRenderer({antialias:true}); renderer.setSize(innerWidth,innerHeight); document.body.appendChild(renderer.domElement);
  scene.add(new THREE.AmbientLight(0xffffff,0.9)); let l=new THREE.DirectionalLight(0xffffff,1); l.position.set(2,5,5); scene.add(l);
  for(let i=0;i<3;i++){ let r=new THREE.Mesh(new THREE.BoxGeometry(2,0.2,100),new THREE.MeshStandardMaterial({color:0x333333})); r.position.set((i-1)*2.2,-0.1,-30); scene.add(r); }
  for(let i=0;i<12;i++){ let h=3+Math.random()*4; let b=new THREE.Mesh(new THREE.BoxGeometry(2.5,h,2),new THREE.MeshStandardMaterial({color:i%2?0x2e2e5e:0x5e2e2e})); b.position.set(-5.5,h/2,-i*6); scene.add(b); let b2=b.clone(); b2.position.x=5.5; scene.add(b2); }
  let loader=new THREE.GLTFLoader();
  loader.load(ROBIN_URL, function(gltf){
    robin=gltf.scene; 
    // نضبط حجم روبن - لان الملف مال Sketchfab حجمه جبير
    let box=new THREE.Box3().setFromObject(robin); let size=box.getSize(new THREE.Vector3()); let s=2.2/size.y; robin.scale.setScalar(s);
    robin.position.set(0,0,0); robin.rotation.y=Math.PI; scene.add(robin);
  }, undefined, function(e){ console.log(e); });
  for(let i=0;i<7;i++){ let c=new THREE.Mesh(new THREE.CylinderGeometry(0.3,0.3,0.1,20),new THREE.MeshStandardMaterial({color:0xffcc00})); c.rotation.x=Math.PI/2; c.position.set((Math.floor(Math.random()*3)-1)*2.2,1.2,-15-Math.random()*25); scene.add(c); coins.push(c); }
  for(let i=0;i<5;i++){ let o=new THREE.Mesh(new THREE.BoxGeometry(1.5,1,1),new THREE.MeshStandardMaterial({color:0xff2222})); o.position.set((Math.floor(Math.random()*3)-1)*2.2,0.5,-20-Math.random()*25); scene.add(o); obs.push(o); }
  clock=new THREE.Clock(); playing=true; animate();
}
function move(d){ lane=Math.max(-1,Math.min(1,lane+d)); }
function jump(){ if(!jumping){ jumping=true; vy=0.35; } }
function roll(){ rolling=true; rollTime=25; if(robin) robin.scale.y*=0.6; }
function animate(){
  requestAnimationFrame(animate); if(!playing) return;
  let t=clock.getElapsedTime();
  if(robin){
    robin.position.x += (lane*2.2 - robin.position.x)*0.2;
    if(!jumping && !rolling){ robin.position.y=Math.abs(Math.sin(t*10))*0.08; robin.rotation.z=Math.sin(t*10)*0.03; }
    if(jumping){ robin.position.y+=vy; vy-=0.02; if(robin.position.y<=0){ robin.position.y=0; jumping=false; } }
    if(rolling){ rollTime--; if(rollTime<=0){ rolling=false; if(robin) robin.scale.y/=0.6; } }
  }
  score+=0.1; document.getElementById('score').innerText=Math.floor(score);
  coins.forEach(c=>{ c.position.z+=0.22; c.rotation.y+=0.08; if(c.position.z>6){ c.position.z=-35-Math.random()*15; c.position.x=(Math.floor(Math.random()*3)-1)*2.2; } if(robin && Math.abs(c.position.z)<0.7 && Math.abs(c.position.x-robin.position.x)<1 && robin.position.y<2){ coinsN++; document.getElementById('coins').innerText=coinsN; c.position.z=-35; } });
  obs.forEach(o=>{ o.position.z+=0.22; if(o.position.z>6){ o.position.z=-35-Math.random()*15; o.position.x=(Math.floor(Math.random()*3)-1)*2.2; } if(robin && Math.abs(o.position.z)<0.7 && Math.abs(o.position.x-robin.position.x)<1 && robin.position.y<0.6 && !rolling){ lives--; document.getElementById('lives').innerText=lives; o.position.z=-35; if(lives<=0){ alert('انتهت! '+Math.floor(score)); location.reload(); } } });
  if(robin){ camera.position.set(robin.position.x,3+robin.position.y*0.3,robin.position.z+5.5); camera.lookAt(robin.position.x,1.5,robin.position.z-5); }
  renderer.render(scene,camera);
}
document.addEventListener('touchstart',e=>{ window._sx=e.touches[0].clientX; window._sy=e.touches[0].clientY; });
document.addEventListener('touchend',e=>{ let dx=e.changedTouches[0].clientX-window._sx; let dy=e.changedTouches[0].clientY-window._sy; if(Math.abs(dx)>Math.abs(dy)){ if(dx>30) move(1); if(dx<-30) move(-1); } else { if(dy<-30) jump(); if(dy>30) roll(); } });
</script></body></html>
