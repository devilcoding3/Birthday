<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Happy Birthday v7</title>
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --accent:#ff6b6b;
      --muted:#9aa4b2;
      --glass: rgba(255,255,255,0.04);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      background: linear-gradient(180deg,#071021 0%,#0f1724 100%);
      color:#e6eef8;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
      min-height:100vh;
      -webkit-font-smoothing:antialiased;
    }
    .wrap{max-width:900px;width:100%;}
    h1{
      text-align:center;
      font-size:2rem;
      margin:0 0 1rem;
      text-shadow:0 2px 12px rgba(0,0,0,.6);
    }
    .gift-row{
      display:flex;
      flex-wrap:wrap;
      gap:12px;
      justify-content:center;
      margin-bottom:20px;
    }
    .gift{
      width:80px;
      height:80px;
      background:var(--glass);
      border:1px solid rgba(255,255,255,0.05);
      border-radius:12px;
      display:flex;
      align-items:center;
      justify-content:center;
      font-size:40px;
      cursor:pointer;
      transition:transform .2s ease,box-shadow .2s ease;
    }
    .gift:hover{transform:translateY(-6px) scale(1.05);box-shadow:0 8px 30px rgba(0,0,0,0.5);}
    .card{
      background:rgba(255,255,255,0.03);
      border:1px solid rgba(255,255,255,0.05);
      border-radius:16px;
      padding:20px;
      box-shadow:0 8px 30px rgba(2,6,23,0.6);
      text-align:center;
    }
    .btn{
      background:linear-gradient(90deg,rgba(255,255,255,0.05),rgba(255,255,255,0.02));
      border:1px solid rgba(255,255,255,0.08);
      padding:10px 16px;
      border-radius:12px;
      color:inherit;
      cursor:pointer;
      font-weight:600;
      margin:6px;
      transition:transform .12s ease;
    }
    .btn:hover{transform:translateY(-2px);}
    .after-text{color:var(--muted);margin-top:12px;}
  </style>
</head>
<body>
  <div class="wrap">
    <h1>🎁 Click the Gift!</h1>
    <div class="gift-row" id="giftRow">
      <div class="gift">🎁</div>
      <div class="gift">🎈</div>
      <div class="gift">🍰</div>
      <div class="gift">🎉</div>
      <div class="gift">❤️</div>
    </div>

    <div class="card">
      <p>I have something for you ❤️</p>
      <p>Click 4 LOVE below! ❤️</p>
      <div id="message">
        <p>Someone's having a birthday ❤️</p>
        <h2>Happy Birthday!</h2>
        <p>Hope you live long and stay healthy!</p>
        <p>Wish you lots of happiness today ❤️</p>
      </div>
      <button id="continueBtn" class="btn">💌 Continue</button>
      <button id="nahBtn" class="btn">Never mind 😝</button>
      <div id="afterText" class="after-text"></div>
    </div>
  </div>

  <script>
    const gifts = document.querySelectorAll('.gift');
    const cont = document.getElementById('continueBtn');
    const nah = document.getElementById('nahBtn');
    const after = document.getElementById('afterText');
    let clicks = 0;

    gifts.forEach(g=>{
      g.addEventListener('click',()=>{
        clicks++;
        heartBurst(g);
        if(clicks>=4) surprise();
      });
    });

    cont.addEventListener('click',surprise);
    nah.addEventListener('click',()=>after.textContent="Alright then 😅 maybe next time!");

    function surprise(){
      after.innerHTML="<b>🎂 Surprise!</b><br>Wishing you a day full of smiles and cake!";
      clicks=0;
    }

    function heartBurst(target){
      const r=target.getBoundingClientRect();
      const h=document.createElement('div');
      h.textContent='❤️';
      h.style.position='fixed';
      h.style.left=r.left+r.width/2+'px';
      h.style.top=r.top+r.height/2+'px';
      h.style.transform='translate(-50%,-50%) scale(.6)';
      h.style.fontSize='20px';
      h.style.opacity='0';
      h.style.zIndex='999';
      h.style.pointerEvents='none';
      document.body.appendChild(h);
      h.animate([
        {transform:'translate(-50%,-50%) scale(.6)',opacity:0},
        {transform:'translate(-50%,-120%) scale(1.2)',opacity:1},
        {transform:'translate(-50%,-200%) scale(.8)',opacity:0}
      ],{duration:900,easing:'ease-out'}).onfinish=()=>h.remove();
    }
  </script>
</body>
</html>
