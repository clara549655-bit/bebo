<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ديموتي 💕</title>
<link href="https://fonts.googleapis.com/css2?family=Scheherazade+New:wght@400;700&family=Amiri:ital,wght@0,400;1,400&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--rose:#e0508a;--blush:#f7b8d3;--deep:#8b1a4a;--cream:#fff0f7}
body{background:var(--cream);font-family:'Amiri',serif;min-height:100vh;overflow-x:hidden}
body::before{content:'';position:fixed;inset:0;background:radial-gradient(ellipse at 20% 20%,#ffd6ea99,transparent 50%),radial-gradient(ellipse at 80% 80%,#ffb3d188,transparent 50%);z-index:0;pointer-events:none}
#lock{position:fixed;inset:0;z-index:100;display:flex;align-items:center;justify-content:center;background:linear-gradient(145deg,#ffe0f0,#ffc8e0,#fff0f7);padding:20px}
.box{background:rgba(255,255,255,.92);border:2px solid #f2a7bb66;border-radius:32px;padding:44px 36px;text-align:center;max-width:400px;width:100%;box-shadow:0 20px 60px #c0395a18;animation:fd .8s ease both}
.li{font-size:3.5rem;display:block;margin-bottom:12px;animation:fl 3s ease-in-out infinite}
.box h2{font-family:'Scheherazade New',serif;font-size:2rem;color:var(--deep);margin-bottom:6px}
.hint{font-size:.95rem;color:var(--rose);font-style:italic;margin-bottom:24px}
.inp{width:100%;padding:14px 18px;border:2px solid #f2a7bb;border-radius:50px;font-family:'Amiri',serif;font-size:1.15rem;color:var(--deep);background:#fff9fb;text-align:center;outline:none;transition:.3s;margin-bottom:14px;letter-spacing:3px;direction:ltr}
.inp:focus{border-color:var(--rose);box-shadow:0 0 0 4px #c0395a18}
.inp.shake{animation:sk .45s ease;border-color:#e53935}
.lbtn{background:linear-gradient(135deg,var(--rose),var(--deep));color:#fff;border:none;padding:14px 40px;font-family:'Scheherazade New',serif;font-size:1.25rem;border-radius:50px;cursor:pointer;box-shadow:0 8px 24px #c0395a33;transition:.2s;width:100%}
.lbtn:hover{transform:translateY(-3px)}
.err{color:#e53935;font-size:.95rem;margin-top:12px;font-style:italic;min-height:22px;opacity:0;transition:.3s}
.err.show{opacity:1}
#app{display:none;position:relative;z-index:1}
#app.on{display:block}
.petals{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:0;overflow:hidden}
.pt{position:absolute;top:-60px;opacity:0;animation:fall linear infinite}
main{position:relative;z-index:1;max-width:700px;margin:0 auto;padding:40px 20px 80px;text-align:center}
.photo-wrap{margin:0 auto 32px;width:200px;height:200px;position:relative;animation:fd 1s ease both}
.photo-circle{width:200px;height:200px;border-radius:50%;object-fit:cover;border:4px solid var(--blush);box-shadow:0 8px 30px #c0395a33;display:block}
.photo-placeholder{width:200px;height:200px;border-radius:50%;border:3px dashed var(--blush);background:rgba(255,255,255,.8);display:flex;flex-direction:column;align-items:center;justify-content:center;cursor:pointer;gap:6px;transition:.3s}
.photo-placeholder:hover{border-color:var(--rose);background:#fff0f7}
.photo-placeholder span{font-size:2.5rem}
.photo-placeholder p{font-size:.85rem;color:var(--rose);font-style:italic}
#photoInput{display:none}
.photo-heart{position:absolute;bottom:6px;right:6px;background:var(--rose);width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1rem;box-shadow:0 4px 12px #c0395a55;border:2px solid #fff}
.change-btn{font-size:.8rem;color:var(--rose);cursor:pointer;text-decoration:underline;font-style:italic;margin-top:8px;display:block;text-align:center}
.music-card{background:rgba(255,255,255,.82);backdrop-filter:blur(10px);border:1.5px solid #f2a7bb77;border-radius:24px;padding:22px 24px;margin-bottom:36px;box-shadow:0 8px 30px #c0395a11;animation:fd 1.1s ease both}
.music-card h3{font-family:'Scheherazade New',serif;color:var(--deep);font-size:1.2rem;margin-bottom:14px}
.player{display:flex;align-items:center;gap:14px;width:100%}
.play-btn{background:linear-gradient(135deg,var(--rose),var(--deep));color:#fff;border:none;width:50px;height:50px;border-radius:50%;font-size:1.3rem;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 6px 20px #c0395a44;transition:.2s;flex-shrink:0}
.play-btn:hover{transform:scale(1.1)}
.player-right{flex:1;display:flex;flex-direction:column;gap:6px}
.song-name{font-size:.9rem;color:var(--deep);font-style:italic;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;text-align:right}
.prog{width:100%;height:5px;background:#f2a7bb44;border-radius:10px;cursor:pointer;position:relative}
.prog-fill{height:100%;background:linear-gradient(to left,var(--deep),var(--rose));border-radius:10px;width:0%;transition:width .5s linear;pointer-events:none}
.times{display:flex;justify-content:space-between;font-size:.75rem;color:var(--rose)}
.wave{display:flex;gap:3px;align-items:center;height:18px;margin-top:2px}
.wave span{display:block;width:3px;background:var(--rose);border-radius:3px;animation:wv .7s ease-in-out infinite;height:5px}
.wave span:nth-child(1){animation-delay:0s}
.wave span:nth-child(2){animation-delay:.1s}
.wave span:nth-child(3){animation-delay:.2s}
.wave span:nth-child(4){animation-delay:.3s}
.wave span:nth-child(5){animation-delay:.4s}
.wave.paused span{animation-play-state:paused}
.hdr{margin-bottom:40px;animation:fd 1.2s ease both}
.crown{font-size:2.3rem;animation:fl 3s ease-in-out infinite;display:block;margin-bottom:8px}
h1{font-family:'Scheherazade New',serif;font-size:clamp(2.8rem,10vw,5rem);color:var(--deep);line-height:1.1}
h1 span{color:var(--rose);display:block}
.sub{font-style:italic;font-size:1.15rem;color:var(--rose);margin-top:12px}
.divider{display:flex;align-items:center;justify-content:center;gap:12px;margin:30px auto}
.dl{height:1px;width:70px;background:linear-gradient(to right,transparent,var(--blush))}
.dl.f{background:linear-gradient(to left,transparent,var(--blush))}
.dh{font-size:1.5rem;animation:hb 1.5s ease-in-out infinite}
.card{background:rgba(255,255,255,.75);backdrop-filter:blur(10px);border:1.5px solid #f2a7bb55;border-radius:26px;padding:36px 30px;margin:24px 0;box-shadow:0 8px 40px #c0395a11;animation:fu 1s ease both}
.ci{font-size:2.6rem;display:block;margin-bottom:14px;animation:fl 4s ease-in-out infinite}
.card h2{font-family:'Scheherazade New',serif;font-size:1.9rem;color:var(--deep);margin-bottom:14px}
.card p{font-size:1.15rem;color:#5a3040;line-height:2;font-style:italic}
.poem{background:linear-gradient(135deg,#fff0f5,#fff8f0);border:2px solid #f2a7bb77}
.pl{display:block;font-size:1.25rem;color:var(--deep);line-height:2.5;font-style:italic}
.pl:nth-child(odd){color:var(--rose)}
.abtn{background:linear-gradient(135deg,var(--rose),var(--deep));color:#fff;border:none;padding:16px 48px;font-family:'Scheherazade New',serif;font-size:1.4rem;border-radius:50px;cursor:pointer;box-shadow:0 8px 30px #c0395a44;transition:.2s;margin-top:44px}
.abtn:hover{transform:translateY(-4px) scale(1.04)}
.resp{display:none;margin-top:30px;padding:30px;background:linear-gradient(135deg,#fce4ec,#fff0f5);border-radius:22px;border:2px solid var(--blush)}
.resp.show{display:block;animation:pop .5s cubic-bezier(.175,.885,.32,1.275) both}
.resp p{font-size:1.4rem;color:var(--deep);font-family:'Scheherazade New',serif;line-height:2}
footer{margin-top:50px;font-size:.95rem;color:var(--blush);font-style:italic}
.bh{position:fixed;pointer-events:none;animation:bu 1.4s ease forwards;z-index:999}
@keyframes fd{from{opacity:0;transform:translateY(-30px)}to{opacity:1;transform:translateY(0)}}
@keyframes fu{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:translateY(0)}}
@keyframes fl{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
@keyframes hb{0%,100%{transform:scale(1)}50%{transform:scale(1.25)}}
@keyframes fall{0%{transform:translateY(0) rotate(0);opacity:0}10%{opacity:.8}90%{opacity:.5}100%{transform:translateY(110vh) rotate(720deg);opacity:0}}
@keyframes sk{0%,100%{transform:translateX(0)}20%{transform:translateX(-10px)}40%{transform:translateX(10px)}60%{transform:translateX(-8px)}80%{transform:translateX(8px)}}
@keyframes pop{from{transform:scale(.7);opacity:0}to{transform:scale(1);opacity:1}}
@keyframes bu{0%{opacity:1;transform:translateY(0) scale(.5)}100%{opacity:0;transform:translateY(-200px) scale(1.5)}}
@keyframes wv{0%,100%{height:5px}50%{height:16px}}
</style>
</head>
<body>

<div id="lock">
  <div class="box">
    <span class="li">🔒</span>
    <h2>ديموتي فقط 💕</h2>
    <p class="hint">في رسالة خاصة ليكِ.. ادخلي الباسورد عشان تفتحيها 🌹</p>
    <input class="inp" id="pi" type="password" placeholder="••••••••" maxlength="12" autocomplete="off"/>
    <button class="lbtn" onclick="chk()">افتحي 🌹</button>
    <p class="err" id="er">مش صح.. جربي تاني يا حبيبتي ❌</p>
  </div>
</div>

<div id="app">
  <audio id="audio"></audio>
  <div class="petals" id="petals"></div>
  <main>

    <!-- PHOTO -->
    <div class="photo-wrap" id="photoWrap">
      <div class="photo-placeholder" id="photoPlaceholder" onclick="document.getElementById('photoInput').click()">
        <span>📷</span>
        <p>اضغط وحط صورتها 💕</p>
      </div>
      <img class="photo-circle" id="photoImg" style="display:none" src="" alt="ديموتي"/>
      <div class="photo-heart" style="display:none" id="photoHeart">💕</div>
      <input type="file" id="photoInput" accept="image/*" onchange="loadPhoto(this)"/>
    </div>
    <span class="change-btn" id="changePhotoBtn" style="display:none" onclick="document.getElementById('photoInput').click()">✏️ غير الصورة</span>

    <!-- MUSIC PLAYER -->
    <div class="music-card">
      <h3>🎵 موسيقى رومانسية 🎵</h3>
      <div class="player" id="player">
        <button class="play-btn" id="playBtn" onclick="togglePlay()">▶</button>
        <div class="player-right">
          <div class="song-name" id="songName">Perfect - Ed Sheeran 💕</div>
          <div class="wave paused" id="wave">
            <span></span><span></span><span></span><span></span><span></span>
          </div>
          <div class="prog" onclick="seek(event)"><div class="prog-fill" id="progFill"></div></div>
          <div class="times"><span id="cur">0:00</span><span id="dur">0:00</span></div>
        </div>
      </div>
    </div>

    <!-- HEADER -->
    <div class="hdr">
      <span class="crown">👑</span>
      <h1>ديموتي<span>💕</span></h1>
      <p class="sub">كلامي جالك من قلبي مباشرةً</p>
    </div>
    <div class="divider"><div class="dl"></div><span class="dh">🌹</span><div class="dl f"></div></div>

    <div class="card" style="background:linear-gradient(135deg,#ffe0f0,#ffc8e0);border:2px solid #f7b8d3">
      <span class="ci">💌</span>
      <h2>لي بنوتي</h2>
      <p>يا أحلى بنت في الدنيا.. أنا عارف إني غلطت وإنك زعلتِ مني، وده وجعني أكتر من أي حاجة تانية. بس خليني أقولك حاجة واحدة بس.. أنا بحبك بجد. إنتِ اللي بتخليني أحسن نسخة من نفسي. ارجعيلي يا ديموتي.. لأن من غيرك مفيش معنى لأي حاجة. 🌹</p>
    </div>
    <div class="card"><span class="ci">🥺</span><h2>أنا آسف</h2><p>مش هقدر أبرر اللي حصل، بس أقدر أقولك إن قلبي وجع من إني حسستك بأي حاجة وحشة. أنتِ آخر حاجة في الدنيا أنا عايز أأذيكِ.</p></div>
    <div class="card"><span class="ci">💗</span><h2>بحبك أوي يا ديموتي</h2><p>بحبك بطريقة مش قادر أشرحها.. بحبك لما بتضحكي وبحبك لما بتزعلي. بحبك في كل لحظة وفي كل يوم. إنتِ مش بس حبيبتي، إنتِ أحلى حاجة حصلت ليا.</p></div>
    <div class="card poem"><span class="ci">✍️</span><h2>من قلبي</h2>
      <div>
        <span class="pl">يا ديموتي يا نور عيني</span>
        <span class="pl">من غيرك ما كملتش يومي</span>
        <span class="pl">غلطت.. وقلبي بيتمنى</span>
        <span class="pl">ترجعيلي زي ما كنتِ</span>
        <span class="pl">مش طايق بعدك يوم واحد</span>
        <span class="pl">إنتِ دنيتي وأمانتي</span>
      </div>
    </div>
    <div class="card"><span class="ci">🤲</span><h2>وعدي ليكِ</h2><p>مش هسيبك تحسي بنفس الإحساس ده تاني. هكون جنبك وهفهمك وهحافظ عليكِ. لأن إنتِ مستاهلة كل حاجة حلوة في الدنيا.</p></div>

    <button class="abtn" onclick="accept()">🌹 قبلت اعتذاره 🌹</button>
    <div class="resp" id="resp"><p>💕 يا ديموتي.. شكراً إنك قبلتِ 💕<br>أنا بحبك وهفضل بحبك 🌹</p></div>
    <footer><p>🌹 صُنع بكل الحب ليكِ يا ديموتي 🌹</p></footer>
  </main>
</div>

<script>
const VALID=["1/10/2007","01/10/2007","1/10","01102007","1102007","01/10/07","1/10/07"];
function chk(){
  const v=document.getElementById('pi').value.trim();
  if(VALID.includes(v)){
    const l=document.getElementById('lock');
    l.style.transition='opacity .8s,transform .8s';l.style.opacity='0';l.style.transform='scale(1.05)';
    setTimeout(()=>{l.style.display='none';document.getElementById('app').classList.add('on');startPetals();burst();},800);
  } else {
    document.getElementById('er').classList.add('show');
    const i=document.getElementById('pi');i.classList.remove('shake');void i.offsetWidth;i.classList.add('shake');
    setTimeout(()=>document.getElementById('er').classList.remove('show'),3000);
  }
}
document.getElementById('pi').addEventListener('keydown',e=>{if(e.key==='Enter')chk()});

function loadPhoto(inp){
  if(!inp.files[0])return;
  const r=new FileReader();
  r.onload=e=>{
    document.getElementById('photoPlaceholder').style.display='none';
    const img=document.getElementById('photoImg');img.src=e.target.result;img.style.display='block';
    document.getElementById('photoHeart').style.display='flex';
    document.getElementById('changePhotoBtn').style.display='block';
  };
  r.readAsDataURL(inp.files[0]);
}

const audio=document.getElementById('audio');
let playing=false;
audio.src='https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3';
audio.addEventListener('timeupdate',updateProg);
audio.addEventListener('loadedmetadata',()=>{document.getElementById('dur').textContent=fmt(audio.duration)});
audio.addEventListener('ended',()=>{playing=false;document.getElementById('playBtn').textContent='▶';document.getElementById('wave').classList.add('paused')});

function togglePlay(){
  if(playing){audio.pause();playing=false;document.getElementById('playBtn').textContent='▶';document.getElementById('wave').classList.add('paused');}
  else{audio.play();playing=true;document.getElementById('playBtn').textContent='⏸';document.getElementById('wave').classList.remove('paused');}
}
function updateProg(){
  if(!audio.duration)return;
  document.getElementById('progFill').style.width=(audio.currentTime/audio.duration)*100+'%';
  document.getElementById('cur').textContent=fmt(audio.currentTime);
}
function seek(e){
  if(!audio.duration)return;
  const r=e.currentTarget.getBoundingClientRect();
  audio.currentTime=((e.clientX-r.left)/r.width)*audio.duration;
}
function fmt(s){return Math.floor(s/60)+':'+(Math.floor(s%60)+'').padStart(2,'0')}

function accept(){
  document.getElementById('resp').classList.add('show');burst();
  const b=document.querySelector('.abtn');b.textContent='💕 شكراً يا ديموتي 💕';b.disabled=true;
}

function startPetals(){
  const c=document.getElementById('petals'),em=['🌸','🌹','❤️','💕','🌺','💗','✨'];
  for(let i=0;i<18;i++){
    const p=document.createElement('div');p.className='pt';
    p.textContent=em[Math.floor(Math.random()*em.length)];
    p.style.left=Math.random()*100+'%';p.style.fontSize=(Math.random()*1.2+.8)+'rem';
    p.style.animationDuration=(Math.random()*7+6)+'s';p.style.animationDelay=(Math.random()*8)+'s';
    c.appendChild(p);
  }
}
function burst(){
  const em=['💕','❤️','🌹','💗','💖','✨'];
  for(let i=0;i<12;i++) setTimeout(()=>{
    const h=document.createElement('div');h.className='bh';
    h.textContent=em[Math.floor(Math.random()*em.length)];
    h.style.cssText=`left:${Math.random()*90+5}%;top:${Math.random()*60+20}%;font-size:${Math.random()*1.5+1.5}rem`;
    document.body.appendChild(h);setTimeout(()=>h.remove(),1500);
  },i*100);
}
</script>
</body>
</html>
