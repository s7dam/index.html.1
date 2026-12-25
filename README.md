
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>TIRIS — MultiVit Daily</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Almarai:wght@400;700&family=Cormorant+Garamond:wght@500;600&display=swap" rel="stylesheet">
<style>
:root{--ivory:#FAF8F5;--alab:#F1ECE4;--bur:#5C1118;--org:#E86A17;--ink:#18181B;--mut:#6b625c;--line:#e6dfd5}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{background:var(--ivory);color:var(--ink);font-family:Almarai,sans-serif;line-height:1.7;overflow-x:hidden}
h1,h2,h3,.cai{font-family:Cairo,sans-serif}
.wrap{max-width:1160px;margin:0 auto;padding:0 24px}
header{position:fixed;top:12px;inset-inline:0;z-index:20;display:flex;justify-content:center;padding:0 16px}
.glass{width:100%;max-width:1120px;display:flex;align-items:center;justify-content:space-between;padding:10px 12px 10px 20px;border-radius:999px;background:rgba(250,248,245,.72);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);border:1px solid rgba(92,17,24,.1)}
.brand{display:flex;align-items:center;gap:12px;text-decoration:none;color:var(--bur)}
.emb{width:40px;height:40px;border-radius:50%;background:var(--bur);display:grid;place-items:center;flex:none}
.emb img{width:30px;height:30px;object-fit:contain}
.brand b{font-family:Cairo;font-size:20px;font-weight:800;line-height:1}
.brand i{font-style:normal;font-family:'Cormorant Garamond',serif;letter-spacing:.28em;font-size:15px;color:var(--ink);border-inline-start:1px solid var(--line);padding-inline-start:12px}
.btn{display:inline-flex;align-items:center;justify-content:center;border:0;cursor:pointer;font-family:Cairo;font-weight:700;font-size:16px;color:#fff;background:var(--bur);padding:12px 26px;border-radius:999px;text-decoration:none;transition:background .2s}
.btn:hover{background:var(--org)}
.hero{padding:120px 0 72px}
.grid{display:grid;grid-template-columns:1.1fr .9fr;gap:56px;align-items:start}
.stage{position:sticky;top:96px}
.main{position:relative;border-radius:24px;overflow:hidden;aspect-ratio:3/4;background:var(--alab)}
.main img{width:100%;height:100%;object-fit:cover;display:block;transition:opacity .3s}
.cap{position:absolute;inset-inline-start:16px;bottom:16px;background:rgba(250,248,245,.85);backdrop-filter:blur(10px);padding:6px 14px;border-radius:999px;font-size:13px;font-family:Cairo;font-weight:600}
.thumbs{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-top:14px}
.thumbs button{border:2px solid transparent;padding:0;border-radius:16px;overflow:hidden;aspect-ratio:1;cursor:pointer;background:var(--alab);opacity:.7}
.thumbs button.on{border-color:var(--bur);opacity:1}
.thumbs img{width:100%;height:100%;object-fit:cover;display:block}
.eyebrow{font-family:'Cormorant Garamond',serif;letter-spacing:.3em;color:var(--org);font-size:14px;font-weight:600}
h1{font-size:clamp(34px,4.4vw,52px);line-height:1.2;font-weight:800;color:var(--bur);margin:10px 0 14px}
h1 small{display:block;font-size:.5em;color:var(--ink);font-weight:600;margin-top:6px}
.lead{color:var(--mut);font-size:18px;max-width:46ch}
.price{display:flex;align-items:baseline;gap:14px;margin:28px 0 6px}
.price b{font-family:Cairo;font-size:48px;color:var(--ink);font-weight:800}
.price s{color:var(--mut);font-size:20px}
.price em{font-style:normal;background:var(--org);color:#fff;font-size:13px;font-family:Cairo;font-weight:700;padding:2px 12px;border-radius:999px}
.sub{font-size:14px;color:var(--mut)}
.bundles{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin:28px 0}
.bun{position:relative;text-align:start;font:inherit;background:#fff;border:1.5px solid var(--line);border-radius:24px;padding:24px 20px;cursor:pointer;color:var(--ink)}
.bun.on{border-color:var(--bur);box-shadow:0 0 0 1px var(--bur)}
.bun h3{font-size:16px;font-weight:700}
.bun p{font-family:Cairo;font-size:28px;font-weight:800;color:var(--bur)}
.bun span{font-size:13px;color:var(--mut)}
.tag{position:absolute;top:-12px;inset-inline-start:18px;background:var(--org);color:#fff;font-family:Cairo;font-weight:700;font-size:12px;padding:3px 14px;border-radius:999px}
.perks{display:flex;gap:18px;flex-wrap:wrap;font-size:14px;color:var(--mut);margin-top:18px}
.perks span::before{content:"";display:inline-block;width:7px;height:7px;background:var(--org);transform:rotate(45deg);margin-inline-end:8px}
section{padding:72px 0}
h2{font-size:clamp(28px,3.4vw,40px);color:var(--bur);font-weight:800;line-height:1.25;margin:8px 0 36px}
.weeks{display:grid;gap:14px}
.wk{display:grid;grid-template-columns:150px 1fr auto;gap:24px;align-items:center;background:var(--alab);border-radius:24px;padding:28px 32px}
.wk .n{font-family:Cairo;font-weight:800;color:var(--org);font-size:18px}
.wk h3{font-size:24px;color:var(--bur)}
.wk .bar{width:140px;height:4px;background:var(--line);border-radius:4px;overflow:hidden}
.wk .bar i{display:block;height:100%;background:var(--org)}
.checkout{background:var(--bur);color:#fff;padding:80px 0}
.co{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center}
.checkout h2{color:#fff}
.checkout .eyebrow{color:#ff9a55}
.checkout p.t{opacity:.8;max-width:38ch}
.card{background:var(--ivory);color:var(--ink);border-radius:24px;padding:36px}
.card label{display:block;font-family:Cairo;font-weight:600;font-size:14px;margin-bottom:6px}
.card input,.card textarea{width:100%;font:inherit;background:#fff;border:1.5px solid var(--line);border-radius:14px;padding:13px 16px;margin-bottom:16px;color:var(--ink);outline:0}
.card input:focus,.card textarea:focus{border-color:var(--org)}
.sum{display:flex;justify-content:space-between;align-items:center;background:var(--alab);border-radius:14px;padding:12px 16px;margin-bottom:18px;font-size:15px}
.sum b{font-family:Cairo;color:var(--bur);font-size:20px}
.go{width:100%;padding:17px;font-size:18px;background:linear-gradient(90deg,var(--bur),#8a1b1f 55%,var(--org))}
.go:hover{background:var(--org)}
.note{text-align:center;font-size:13px;color:var(--mut);margin-top:12px}
footer{padding:36px 0;text-align:center;color:var(--mut);font-size:13px}
@media(max-width:860px){
.grid,.co{grid-template-columns:1fr;gap:32px}.stage{position:static}
.hero{padding-top:100px}.brand i{display:none}
.wk{grid-template-columns:1fr;gap:8px;padding:24px}.wk .bar{width:100%}
.card{padding:24px}.bundles{gap:10px}.bun{padding:22px 14px}.bun p{font-size:24px}
}
</style>
</head>
<body>
<header><div class="glass">
 <a class="brand" href="#top"><span class="emb"><img src="_assets/MAHewvjWA-A/1" alt=""></span><b>تيرس</b><i>TIRIS</i></a>
 <a class="btn" href="#order">اطلب الآن</a>
</div></header>

<main id="top" class="hero"><div class="wrap grid">
 <div class="stage">
  <div class="main"><img id="big" src="_assets/MAHewhxcgIg/1" alt="عبوة تيرس MultiVit Daily"><span class="cap" id="cap">العبوة</span></div>
  <div class="thumbs" id="th">
   <button class="on" data-s="_assets/MAHewhxcgIg/1" data-c="العبوة" style="--p:50% 78%"><img src="_assets/MAHewhxcgIg/1" style="object-position:50% 82%;transform:scale(2.2);transform-origin:50% 82%" alt=""></button>
   <button data-s="_assets/MAHewj_8lXQ/1" data-c="لحظة يومية منعشة"><img src="_assets/MAHewj_8lXQ/1" alt=""></button>
   <button data-s="_assets/MAHewnvUAHU/1" data-c="30 حلوى يومياً"><img src="_assets/MAHewnvUAHU/1" alt=""></button>
   <button data-s="_assets/MAHewhxcgIg/1" data-c="مكونات حقيقية" data-pos="50% 25%"><img src="_assets/MAHewhxcgIg/1" style="object-position:70% 30%;transform:scale(1.6);transform-origin:70% 30%" alt=""></button>
  </div>
 </div>
 <div>
  <div class="eyebrow">MULTIVIT DAILY · 30 GUMMIES</div>
  <h1>تيرس MultiVit Daily<small>حلوى الفيتامينات اليومية</small></h1>
  <p class="lead">حلوى واحدة كل يوم بنكهة البرتقال والفواكه، لطاقة مستقرة ومناعة قوية وإشراقة تدوم. مكونات حقيقية، وطعم تنتظره كل صباح.</p>
  <div class="price"><b>149 درهم</b><s>249 درهم</s><em>وفّر 100 درهم</em></div>
  <div class="sub">عبوة واحدة · 30 حلوى · الدفع عند الاستلام</div>
  <div class="bundles" id="bun">
   <button class="bun" data-q="1" data-p="149" data-n="عبوة واحدة"><h3>عبوة واحدة</h3><p>149 درهم</p><span>30 يوماً</span></button>
   <button class="bun on" data-q="2" data-p="259" data-n="2 عبوات"><i class="tag">الأكثر مبيعاً</i><h3>2 عبوات</h3><p>259 درهم</p><span>60 يوماً</span></button>
   <button class="bun" data-q="3" data-p="349" data-n="3 عبوات" style="grid-column:1/-1"><h3>3 عبوات</h3><p>349 درهم</p><span>90 يوماً · أفضل قيمة</span></button>
  </div>
  <a class="btn" href="#order" style="width:100%;padding:16px;font-size:18px">اطلب الآن</a>
  <div class="perks"><span>الدفع عند الاستلام</span><span>مكونات حقيقية</span><span>تركيبة نظيفة</span></div>
 </div>
</div></main>

<section><div class="wrap">
 <div class="eyebrow">30 DAYS</div><h2>رحلتك خلال 30 يوماً</h2>
 <div class="weeks">
  <div class="wk"><span class="n">الأسبوع 1</span><h3>طاقة مستقرة</h3><div class="bar"><i style="width:25%"></i></div></div>
  <div class="wk"><span class="n">الأسبوع 2</span><h3>مناعة ونشاط</h3><div class="bar"><i style="width:50%"></i></div></div>
  <div class="wk"><span class="n">الأسبوع 3–4</span><h3>إشراقة وتركيز</h3><div class="bar"><i style="width:100%"></i></div></div>
 </div>
</div></section>

<div class="checkout" id="order"><div class="wrap co">
 <div><div class="eyebrow">CASH ON DELIVERY</div><h2>أكمل طلبك في دقيقة</h2><p class="t">املأ بياناتك ونؤكد الطلب معك عبر واتساب. تدفع عند الاستلام فقط.</p></div>
 <form class="card" id="f">
  <label for="a">الاسم الكامل</label><input id="a" required autocomplete="name">
  <label for="b">رقم الهاتف</label><input id="b" type="tel" required inputmode="tel" dir="ltr" style="text-align:right">
  <label for="c">المدينة</label><input id="c" required>
  <label for="d">العنوان</label><textarea id="d" rows="2" required style="resize:none"></textarea>
  <div class="sum"><span id="sn">2 عبوات</span><b id="sp">259 درهم</b></div>
  <button class="btn go" type="submit">تأكيد الطلب عبر واتساب</button>
  <p class="note">الدفع عند الاستلام · سيفتح واتساب برسالة جاهزة</p>
 </form>
</div></div>
<footer>© TIRIS · تيرس</footer>

<script>
const big=document.getElementById('big'),cap=document.getElementById('cap');
document.querySelectorAll('#th button').forEach(b=>b.onclick=()=>{
 document.querySelectorAll('#th button').forEach(x=>x.classList.remove('on'));b.classList.add('on');
 big.src=b.dataset.s;cap.textContent=b.dataset.c;
 const z=b.querySelector('img').style.transform;
 big.style.objectPosition=b.dataset.c==='العبوة'?'50% 85%':'50% 50%';
});
big.style.objectPosition='50% 50%';
let cur=document.querySelector('.bun.on');
document.querySelectorAll('.bun').forEach(b=>b.onclick=()=>{
 cur.classList.remove('on');b.classList.add('on');cur=b;
 sn.textContent=b.dataset.n;sp.textContent=b.dataset.p+' درهم';
});
f.onsubmit=e=>{e.preventDefault();
 const t=`طلب جديد — تيرس MultiVit Daily\nالباقة: ${cur.dataset.n} (${cur.dataset.p} درهم)\nالاسم: ${a.value}\nالهاتف: ${b.value}\nالمدينة: ${c.value}\nالعنوان: ${d.value}\nالدفع عند الاستلام`;
 window.open('https://wa.me/212658412040?text='+encodeURIComponent(t),'_blank');
};
</script>
</body></html>
