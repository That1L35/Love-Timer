
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>นับวันรักของเรา</title>
<meta name="claude:search" content="Couple anniversary counter in pink with floating hearts. Shows how many days a couple has been together since 10 December 2026 at 14:00 and a live countdown to the next milestone such as 1 month or 100 days, with Korean words. Similar to a love day counter or D-day app.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Gaegu:wght@400;700&family=Mali:wght@400;600&family=Playfair+Display:ital,wght@1,600&display=swap" rel="stylesheet">
<style>
:root{
  --bg1:#ffe3ee; --bg2:#ffc6dc; --ink:#7a1f4a; --soft:#b04c7c; --heart:#ff4f93; --heart2:#ff8cb8; --card:rgba(255,255,255,.72); --line:#ffb3d1;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){ --bg1:#3a1228; --bg2:#5a1c3f; --ink:#ffe3ee; --soft:#ffb3d1; --card:rgba(255,255,255,.09); --line:#8a3a64; }
}
:root[data-theme="dark"]{ --bg1:#3a1228; --bg2:#5a1c3f; --ink:#ffe3ee; --soft:#ffb3d1; --card:rgba(255,255,255,.09); --line:#8a3a64; }
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:linear-gradient(170deg,var(--bg1),var(--bg2));color:var(--ink);font-family:"Mali","Noto Sans Thai",system-ui,sans-serif;overflow-x:hidden;position:relative}
.hearts{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0}
.hearts i{position:absolute;bottom:-40px;font-style:normal;color:var(--heart2);opacity:.55;animation:rise linear infinite}
@keyframes rise{to{transform:translateY(-115vh) rotate(25deg);opacity:0}}
main{position:relative;z-index:1;max-width:560px;margin:0 auto;padding:28px 18px 40px;text-align:center}
.ko{font-family:"Gaegu","Malgun Gothic","Apple SD Gothic Neo",sans-serif}
h1{margin:0;font-size:1.5rem;font-weight:600}
h1 .ko{display:block;font-size:2.1rem;color:var(--heart);font-weight:700;margin-bottom:2px}
.big{position:relative;width:min(78vw,300px);aspect-ratio:1;margin:26px auto 8px;display:grid;place-items:center}
.big svg{position:absolute;inset:0;width:100%;height:100%;filter:drop-shadow(0 10px 18px rgba(255,79,147,.35));animation:beat 1.6s ease-in-out infinite}
.big div{position:relative;margin-top:-6%;color:#fff;line-height:1}
.big b{display:block;font-size:clamp(3.4rem,17vw,5rem);font-weight:600}
.big span{font-size:1.05rem}
  @keyframes beat{0%,100%{transform:scale(1)}14%{transform:scale(1.06)}28%{transform:scale(1)}42%{transform:scale(1.04)}}
.sub{margin:4px 0 0;color:var(--soft);font-size:.95rem}
.sub .ko{font-size:1.25rem}
.clock{display:flex;justify-content:center;gap:8px;margin:14px 0 4px;font-variant-numeric:tabular-nums}
.clock div{background:var(--card);border:1.5px solid var(--line);border-radius:16px;padding:8px 0;min-width:62px}
.clock b{display:block;font-size:1.7rem;font-weight:600}
.clock small{color:var(--soft);font-size:.75rem}
.next{background:var(--card);border:2px dashed var(--heart2);border-radius:26px;padding:20px 14px;margin-top:24px}
.next h2{margin:0 0 4px;font-size:1.25rem;font-weight:600}
.next h2 em{font-style:normal;color:var(--heart)}
.next p{margin:0;color:var(--soft)}
.bar{height:12px;border-radius:99px;background:rgba(255,79,147,.18);margin:14px 6px 6px;overflow:hidden}
.bar span{display:block;height:100%;width:0;border-radius:99px;background:linear-gradient(90deg,var(--heart2),var(--heart));transition:width .8s}
ul{list-style:none;margin:22px 0 0;padding:0;text-align:left}
li{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:11px 4px;border-bottom:1px dotted var(--line)}
li .ko{font-size:1.25rem;color:var(--heart);margin-right:6px}
li small{color:var(--soft);white-space:nowrap}
.since{margin-top:26px;color:var(--soft);font-size:.9rem}
.since .ko{font-size:1.2rem}
.names{--gold:#d4a02a;--n1:#a31e5f;--n2:#c98a12;--n3:#ff4f93;position:relative;margin:34px auto 0;max-width:420px;padding:30px 14px 18px;border-radius:30px;background:var(--card);border:1.5px solid var(--gold);box-shadow:0 0 0 6px var(--card),0 0 0 7.5px var(--gold),0 16px 36px rgba(255,79,147,.28)}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]) .names{--gold:#f2c75c;--n1:#ffb3d1;--n2:#ffd97a;--n3:#fff}}
:root[data-theme="dark"] .names{--gold:#f2c75c;--n1:#ffb3d1;--n2:#ffd97a;--n3:#fff}
.crown{position:absolute;left:50%;top:-26px;transform:translateX(-50%);font-size:2.3rem;line-height:1;filter:drop-shadow(0 4px 6px rgba(212,160,42,.55));animation:bob 3.2s ease-in-out infinite}
@keyframes bob{0%,100%{transform:translateX(-50%) translateY(0)}50%{transform:translateX(-50%) translateY(-4px)}}
.names .vow{font-size:1.25rem;color:var(--soft);margin:0 0 6px}
.handle{display:block;font-family:"Playfair Display",Georgia,"Times New Roman",serif;font-style:italic;font-weight:600;font-size:clamp(1.4rem,7.2vw,1.95rem);line-height:1.35;background:linear-gradient(100deg,var(--n1),var(--n2),var(--n3),var(--n2),var(--n1));background-size:200% 100%;background-repeat:repeat-x;-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;color:var(--n1);animation:shine 6s linear infinite;overflow-wrap:anywhere}
@keyframes shine{to{background-position:200% 0}}
.between{display:block;margin:2px 0;font-size:1.7rem;line-height:1.3;animation:beat 1.6s ease-in-out infinite}
.flourish{display:flex;align-items:center;gap:10px;margin:14px 18px 0;color:var(--gold);font-size:1rem}
.flourish span{flex:1;height:1.5px;background:linear-gradient(90deg,transparent,var(--gold))}
.flourish span:last-child{background:linear-gradient(270deg,transparent,var(--gold))}
.sp{position:absolute;color:var(--gold);font-size:.95rem;animation:twinkle 2.6s ease-in-out infinite}
.sp:nth-of-type(1){left:14px;top:16px}.sp:nth-of-type(2){right:14px;top:16px;animation-delay:.9s}.sp:nth-of-type(3){left:18px;bottom:44px;animation-delay:1.7s}.sp:nth-of-type(4){right:18px;bottom:44px;animation-delay:.4s}
@keyframes twinkle{0%,100%{opacity:.25;transform:scale(.7)}50%{opacity:1;transform:scale(1.25)}}
@media (prefers-reduced-motion:reduce){.big svg,.hearts i,.crown,.handle,.between,.sp{animation:none}.hearts{display:none}.crown{transform:translateX(-50%)}}
  </style>
</head>
<body>
<div class="hearts" id="hearts" aria-hidden="true"></div>
<main>
  <h1><span class="ko">우리 사랑해 ♡</span>นับวันรักของเรา</h1>

  <section class="names" aria-label="Our names">
    <div class="crown" aria-hidden="true">😘</div>
    <span class="sp" aria-hidden="true">✦</span><span class="sp" aria-hidden="true">✦</span><span class="sp" aria-hidden="true">✦</span><span class="sp" aria-hidden="true">✦</span>
    <p class="vow ko"> 영원히 함께 </p>
    <span class="handle">@w._anansith.z</span>
    <span class="between" aria-hidden="true">💖</span>
    <span class="handle">@laila_wangwan</span>
    <div class="flourish" aria-hidden="true"><span></span>❖ ✦ ❖<span></span></div>
  </section>

  <div class="big">
    <svg viewBox="0 0 100 90" aria-hidden="true"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#ff8cb8"/><stop offset="1" stop-color="#ff3d86"/></linearGradient></defs><path fill="url(#g)" d="M50 86C20 62 3 46 3 27 3 14 13 5 25 5c9 0 19 5 25 15C56 10 66 5 75 5c12 0 22 9 22 22 0 19-17 35-47 59z"/></svg>
    <div><span>คบกันมาแล้ว</span><b id="days">0</b><span>วัน</span></div>
  </div>
  <p class="sub" id="elapsed">…</p>
  <p class="sub"><span class="ko">자기야, 오늘도 사랑해 💕</span></p>

    <section class="next" aria-live="off">
    <h2 id="nextTitle">อีก … วัน จะครบ …</h2>
    <p><span class="ko" id="nextKo"></span> <span id="nextDate"></span></p>
    <div class="clock">
      <div><b id="cd">0</b><small>วัน</small></div>
      <div><b id="ch">0</b><small>ชั่วโมง</small></div>
      <div><b id="cm">0</b><small>นาที</small></div>
      <div><b id="cs">0</b><small>วินาที</small></div>
    </div>
    <div class="bar" role="progressbar" aria-label="ความคืบหน้าสู่วันครบรอบ"><span id="fill"></span></div>
  </section>

  <ul id="list" aria-label="วันสำคัญที่กำลังจะมาถึง"></ul>

  <p class="since">เริ่มคบกันวันที่ 10 ธันวาคม 2569<br><span class="ko">처음 만난 그날부터 ♥ 영원히</span></p>
</main>

<script>
(function(){
  
  var START = Date.UTC(2026, 11, 10, 7, 0, 0);
  var DAY = 86400000;
  var $ = function(id){ return document.getElementById(id); };
  var thMonths = ["ม.ค.","ก.พ.","มี.ค.","เม.ย.","พ.ค.","มิ.ย.","ก.ค.","ส.ค.","ก.ย.","ต.ค.","พ.ย.","ธ.ค."];

  function fmtDate(t){
    var d = new Date(t + 7*3600000);
    return d.getUTCDate() + " " + thMonths[d.getUTCMonth()] + " " + (d.getUTCFullYear() + 543);
  }

  
  var ms = [], i;
  for (i = 1; i <= 36; i++) {
    var yr = i % 12 === 0;
    ms.push({ t: Date.UTC(2026, 11 + i, 10, 7, 0, 0),
      th: yr ? "ครบ " + (i/12) + " ปี" : "ครบ " + i + " เดือน",
      ko: yr ? (i/12) + "주년" : i + "개월", kind: "m" });
  }
  for (i = 100; i <= 1000; i += 100) {
    ms.push({ t: START + i*DAY, th: "ครบ " + i + " วัน", ko: i + "일", kind: "d" });
  }
  ms.sort(function(a,b){ return a.t - b.t; });

  function pad(n){ return n < 10 ? "0" + n : "" + n; }

  function tick(){
    var now = Date.now();
    var el = now - START;
    if (el < 0) {
      $("days").textContent = "0";
      $("elapsed").textContent = "อีกไม่นานเราจะเริ่มนับกันนะ";
    } else {
      var d = Math.floor(el / DAY);
      var h = Math.floor(el % DAY / 3600000);
      var m = Math.floor(el % 3600000 / 60000);
      var s = Math.floor(el % 60000 / 1000);
      $("days").textContent = d;
      $("elapsed").textContent = d + " วัน " + h + " ชั่วโมง " + m + " นาที " + s + " วินาที";
    }

    var upcoming = ms.filter(function(x){ return x.t > now; });
    var nx = upcoming[0];
    var prev = START;
    for (var k = ms.length - 1; k >= 0; k--) { if (ms[k].t <= now) { prev = ms[k].t; break; } }
    var left = nx.t - now;
    var dd = Math.floor(left / DAY);
    $("nextTitle").innerHTML = "อีก <em>" + dd + " วัน</em> จะ" + nx.th;
    $("nextKo").textContent = nx.ko;
    $("nextDate").textContent = "· " + fmtDate(nx.t);
    $("cd").textContent = dd;
    $("ch").textContent = pad(Math.floor(left % DAY / 3600000));
    $("cm").textContent = pad(Math.floor(left % 3600000 / 60000));
    $("cs").textContent = pad(Math.floor(left % 60000 / 1000));
    var pct = Math.max(0, Math.min(100, (now - prev) / (nx.t - prev) * 100));
    $("fill").style.width = pct.toFixed(1) + "%";

    var html = "";
    upcoming.slice(1, 5).forEach(function(x){
      html += '<li><span><span class="ko">' + x.ko + '</span>' + x.th + '</span><small>อีก ' +
        Math.ceil((x.t - now) / DAY) + ' วัน · ' + fmtDate(x.t) + '</small></li>';
    });
    if ($("list").getAttribute("data-k") !== html) { $("list").innerHTML = html; $("list").setAttribute("data-k", html); }
  }
  tick();
  setInterval(tick, 1000);

  
  var box = $("hearts"), glyphs = ["♥","♡","💗","💕"];
  for (i = 0; i < 16; i++) {
    var e = document.createElement("i");
    e.textContent = glyphs[i % glyphs.length];
    e.style.left = (Math.random() * 100) + "%";
    e.style.fontSize = (14 + Math.random() * 26) + "px";
    e.style.animationDuration = (9 + Math.random() * 12) + "s";
    e.style.animationDelay = (-Math.random() * 20) + "s";
    box.appendChild(e);
  }
})();
</script>
</body>
</html>
