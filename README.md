<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=1200">
<title>ChainGuard · 一站式链上地址安全与资产监控平台</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,400&family=JetBrains+Mono:wght@300;400;500;600&family=Noto+Serif+SC:wght@300;400;500;600;700&family=Noto+Sans+SC:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg-0:#05080a;
  --bg-1:#0a0f12;
  --bg-2:#0e1418;
  --bg-3:#141c21;
  --line:#1a2328;
  --line-2:#243038;
  --text-1:#e8f0ec;
  --text-2:#98a9a2;
  --text-3:#5a6b64;
  --mint:#4ade9a;
  --mint-glow:#6ff3b3;
  --mint-deep:#0e6b44;
  --cyan:#7df9d1;
  --amber:#d4a456;
  --danger:#e06b5c;
  --serif:'Fraunces','Noto Serif SC',serif;
  --sans:'Noto Sans SC',system-ui,sans-serif;
  --mono:'JetBrains Mono',ui-monospace,monospace;
}
*{margin:0;padding:0;box-sizing:border-box}
html,body{background:var(--bg-0);color:var(--text-1);font-family:var(--sans);font-weight:300;line-height:1.6;overflow-x:hidden}
a{color:inherit;text-decoration:none}
button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit}

/* ─────── NOISE OVERLAY ─────── */
body::before{
  content:'';
  position:fixed;inset:0;
  background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='200' height='200'><filter id='n'><feTurbulence baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.08 0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
  pointer-events:none;z-index:9999;mix-blend-mode:overlay;opacity:.6;
}

/* ─────── NAV ─────── */
.nav{
  position:fixed;top:0;left:0;right:0;z-index:100;
  padding:18px 48px;
  display:flex;align-items:center;justify-content:space-between;
  background:rgba(5,8,10,0.7);
  backdrop-filter:blur(18px);
  border-bottom:1px solid var(--line);
}
.logo{
  display:flex;align-items:center;gap:12px;font-family:var(--serif);
  font-size:22px;font-weight:500;letter-spacing:-.01em;
}
.logo-mark{
  width:34px;height:34px;position:relative;
  display:grid;place-items:center;
}
.logo-mark svg{width:100%;height:100%}
.logo em{color:var(--mint);font-style:normal}
.nav-links{display:flex;gap:40px;font-size:14px;color:var(--text-2)}
.nav-links a{position:relative;transition:color .2s;padding:6px 0}
.nav-links a:hover{color:var(--text-1)}
.nav-links a::after{
  content:'';position:absolute;bottom:0;left:50%;width:0;height:1px;
  background:var(--mint);transition:all .3s;
}
.nav-links a:hover::after{left:0;width:100%}
.nav-cta{display:flex;gap:14px;align-items:center;font-size:13px}
.nav-cta .lang{color:var(--text-3);border-right:1px solid var(--line-2);padding-right:14px;font-family:var(--mono);font-size:12px}
.btn-ghost{
  padding:9px 18px;border:1px solid var(--line-2);border-radius:2px;
  color:var(--text-1);transition:all .2s;font-size:13px;
}
.btn-ghost:hover{border-color:var(--mint);color:var(--mint)}
.btn-primary{
  padding:9px 20px;
  background:var(--mint);color:#042318;font-weight:500;border-radius:2px;
  position:relative;overflow:hidden;transition:all .2s;font-size:13px;
}
.btn-primary:hover{background:var(--mint-glow);box-shadow:0 0 28px -4px var(--mint)}

/* ─────── HERO ─────── */
.hero{
  position:relative;min-height:100vh;padding:140px 48px 80px;
  display:grid;grid-template-columns:1.3fr .9fr;gap:80px;align-items:center;
  overflow:hidden;
}
.hero-bg{
  position:absolute;inset:0;pointer-events:none;z-index:0;
  background:
    radial-gradient(ellipse 70% 50% at 85% 30%, rgba(74,222,154,.12), transparent 60%),
    radial-gradient(ellipse 50% 40% at 20% 80%, rgba(125,249,209,.06), transparent 60%);
}
.grid-bg{
  position:absolute;inset:0;z-index:0;pointer-events:none;
  background-image:
    linear-gradient(var(--line) 1px, transparent 1px),
    linear-gradient(90deg, var(--line) 1px, transparent 1px);
  background-size:80px 80px;
  mask-image:radial-gradient(ellipse 80% 60% at 50% 50%, black 20%, transparent 70%);
  opacity:.35;
}
.hero-content{position:relative;z-index:2}
.hero-tag{
  display:inline-flex;align-items:center;gap:10px;
  font-family:var(--mono);font-size:11px;
  padding:6px 14px;border:1px solid var(--line-2);border-radius:2px;
  color:var(--text-2);margin-bottom:32px;
  background:rgba(74,222,154,.04);
}
.hero-tag-dot{
  width:6px;height:6px;border-radius:50%;background:var(--mint);
  box-shadow:0 0 12px var(--mint);
  animation:pulse 2s infinite;
}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.hero h1{
  font-family:var(--serif);font-weight:400;
  font-size:84px;line-height:.98;letter-spacing:-.035em;
  margin-bottom:28px;color:var(--text-1);
}
.hero h1 .italic{font-style:italic;font-weight:300;color:var(--mint)}
.hero h1 .small{font-size:60px;display:block;color:var(--text-2);font-weight:300}
.hero-lead{
  font-size:17px;color:var(--text-2);max-width:520px;
  line-height:1.75;margin-bottom:40px;font-weight:300;
}
.hero-lead strong{color:var(--text-1);font-weight:400}
.hero-ctas{display:flex;gap:16px;margin-bottom:56px}
.cta-primary{
  display:inline-flex;align-items:center;gap:10px;
  padding:15px 28px;background:var(--mint);color:#042318;
  font-weight:500;font-size:14px;border-radius:2px;
  transition:all .25s;position:relative;overflow:hidden;
}
.cta-primary:hover{background:var(--mint-glow);box-shadow:0 6px 32px -8px var(--mint)}
.cta-primary svg{width:16px;height:16px}
.cta-secondary{
  display:inline-flex;align-items:center;gap:10px;
  padding:15px 24px;border:1px solid var(--line-2);border-radius:2px;
  font-size:14px;color:var(--text-1);transition:all .25s;
}
.cta-secondary:hover{border-color:var(--mint);color:var(--mint)}

/* Hero stats */
.hero-stats{
  display:grid;grid-template-columns:repeat(4,1fr);gap:0;
  border-top:1px solid var(--line);padding-top:32px;max-width:640px;
}
.stat{padding-right:24px;border-right:1px solid var(--line)}
.stat:last-child{border-right:none}
.stat-num{
  font-family:var(--serif);font-size:32px;font-weight:500;
  color:var(--mint);letter-spacing:-.02em;line-height:1;
}
.stat-num .unit{font-size:16px;color:var(--text-2);margin-left:3px;font-weight:400}
.stat-label{font-size:11px;color:var(--text-3);margin-top:8px;letter-spacing:.05em;text-transform:uppercase;font-family:var(--mono)}

/* Hero visual — terminal-like monitor panel */
.hero-visual{position:relative;z-index:2}
.monitor{
  background:linear-gradient(180deg, var(--bg-2), var(--bg-1));
  border:1px solid var(--line-2);border-radius:4px;
  overflow:hidden;
  box-shadow:
    0 0 0 1px rgba(74,222,154,.08),
    0 30px 60px -20px rgba(0,0,0,.6),
    0 0 80px -30px rgba(74,222,154,.25);
}
.monitor-head{
  padding:12px 16px;border-bottom:1px solid var(--line);
  display:flex;align-items:center;gap:10px;
  background:var(--bg-3);
}
.dot{width:10px;height:10px;border-radius:50%}
.dot.r{background:#ff5e5b}.dot.y{background:#f6c744}.dot.g{background:#35d488}
.monitor-title{font-family:var(--mono);font-size:12px;color:var(--text-3);margin-left:8px}
.monitor-title em{color:var(--mint);font-style:normal}
.monitor-body{padding:22px 24px;font-family:var(--mono);font-size:12.5px;line-height:1.9}
.line-num{color:var(--text-3);margin-right:14px;user-select:none;display:inline-block;width:18px;text-align:right}
.log-line{display:block;color:var(--text-2);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.log-line.ok{color:#5fd8a2}
.log-line.warn{color:var(--amber)}
.log-line.err{color:var(--danger)}
.log-line .tag{
  display:inline-block;padding:1px 6px;font-size:10px;border-radius:2px;
  margin-right:8px;background:rgba(74,222,154,.1);color:var(--mint);
}
.log-line.warn .tag{background:rgba(212,164,86,.12);color:var(--amber)}
.log-line.err .tag{background:rgba(224,107,92,.12);color:var(--danger)}
.ts{color:var(--text-3)}
.addr{color:#8cc9e0}
.cursor{
  display:inline-block;width:7px;height:14px;background:var(--mint);
  vertical-align:text-bottom;animation:blink 1s infinite;margin-left:2px;
}
@keyframes blink{0%,49%{opacity:1}50%,100%{opacity:0}}

.monitor-foot{
  padding:14px 24px;border-top:1px solid var(--line);
  display:flex;justify-content:space-between;align-items:center;
  font-family:var(--mono);font-size:11px;color:var(--text-3);
  background:var(--bg-2);
}
.monitor-foot .live{color:var(--mint);display:flex;align-items:center;gap:6px}
.monitor-foot .live::before{content:'';width:6px;height:6px;background:var(--mint);border-radius:50%;animation:pulse 1.4s infinite}

/* Floating badges around monitor */
.float-badge{
  position:absolute;font-family:var(--mono);font-size:11px;
  padding:8px 12px;border-radius:3px;backdrop-filter:blur(10px);
  background:rgba(14,20,24,.85);border:1px solid var(--line-2);
  display:flex;align-items:center;gap:8px;
  box-shadow:0 8px 32px -12px rgba(0,0,0,.5);
}
.float-badge.a{top:-18px;right:40px;animation:floatA 6s ease-in-out infinite}
.float-badge.b{bottom:40px;left:-30px;animation:floatB 7s ease-in-out infinite}
.float-badge .ico{width:14px;height:14px;color:var(--mint)}
@keyframes floatA{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
@keyframes floatB{0%,100%{transform:translateY(0)}50%{transform:translateY(8px)}}

/* ─────── SECTION COMMON ─────── */
section{position:relative;padding:120px 48px}
.section-head{max-width:1360px;margin:0 auto 72px;position:relative}
.eyebrow{
  font-family:var(--mono);font-size:11px;color:var(--mint);
  letter-spacing:.15em;text-transform:uppercase;margin-bottom:20px;
  display:flex;align-items:center;gap:14px;
}
.eyebrow::before{content:'';width:40px;height:1px;background:var(--mint);display:inline-block}
.section-head h2{
  font-family:var(--serif);font-weight:400;font-size:58px;
  line-height:1.05;letter-spacing:-.025em;margin-bottom:20px;
}
.section-head h2 .italic{font-style:italic;color:var(--mint);font-weight:300}
.section-head p{
  font-size:16px;color:var(--text-2);max-width:640px;line-height:1.7;
}

/* ─────── FEATURES ─────── */
.features{background:linear-gradient(180deg,var(--bg-0),var(--bg-1) 50%,var(--bg-0))}
.features-grid{
  max-width:1360px;margin:0 auto;
  display:grid;grid-template-columns:repeat(12,1fr);gap:1px;
  background:var(--line);border:1px solid var(--line);
}
.f-card{
  background:var(--bg-1);padding:40px 36px;
  position:relative;transition:background .3s;
  min-height:360px;display:flex;flex-direction:column;
}
.f-card:hover{background:var(--bg-2)}
.f-card.wide{grid-column:span 6}
.f-card.narrow{grid-column:span 4}
.f-card.half{grid-column:span 6}
.f-card.third{grid-column:span 4}

.f-index{
  font-family:var(--mono);font-size:11px;color:var(--text-3);
  letter-spacing:.1em;margin-bottom:40px;display:flex;justify-content:space-between;align-items:center;
}
.f-index .live-tag{
  padding:2px 8px;background:rgba(74,222,154,.08);color:var(--mint);
  border-radius:2px;font-size:10px;
}
.f-icon{
  width:48px;height:48px;margin-bottom:28px;
  display:grid;place-items:center;
  border:1px solid var(--line-2);border-radius:3px;
  background:radial-gradient(circle at 30% 30%, rgba(74,222,154,.15), transparent 70%);
  color:var(--mint);
}
.f-icon svg{width:22px;height:22px}
.f-card h3{
  font-family:var(--serif);font-size:28px;font-weight:500;
  letter-spacing:-.02em;margin-bottom:14px;line-height:1.2;
}
.f-card h3 .italic{font-style:italic;color:var(--mint);font-weight:400}
.f-card p{font-size:14px;color:var(--text-2);line-height:1.75;margin-bottom:24px;flex-grow:1}
.f-link{
  display:inline-flex;align-items:center;gap:8px;
  font-family:var(--mono);font-size:12px;color:var(--mint);
  padding-top:16px;border-top:1px solid var(--line);
  transition:gap .2s;
}
.f-link:hover{gap:14px}
.f-link svg{width:12px;height:12px}

/* Special feature cards with visual content */
.f-card.featured{
  background:
    radial-gradient(ellipse at top right, rgba(74,222,154,.08), transparent 60%),
    var(--bg-2);
  border:none;
}
.mini-chart{
  margin-top:auto;padding-top:20px;
  display:flex;align-items:flex-end;gap:3px;height:60px;
}
.mini-chart span{
  flex:1;background:linear-gradient(to top,var(--mint-deep),var(--mint));
  opacity:.7;border-radius:1px 1px 0 0;
}
.mini-chart span:hover{opacity:1}

/* address check visual */
.addr-preview{
  margin-top:auto;padding:16px;background:var(--bg-0);border:1px solid var(--line);
  border-radius:3px;font-family:var(--mono);font-size:11.5px;
}
.addr-row{display:flex;justify-content:space-between;padding:4px 0;color:var(--text-2)}
.addr-row .risk-high{color:var(--danger)}
.addr-row .risk-low{color:var(--mint)}
.addr-row .risk-mid{color:var(--amber)}

/* ping alert */
.ping-list{margin-top:auto;font-family:var(--mono);font-size:11.5px}
.ping-row{padding:7px 0;border-bottom:1px dashed var(--line);display:flex;justify-content:space-between;color:var(--text-2)}
.ping-row:last-child{border:none}
.ping-row .pt{color:var(--mint)}

/* ─────── TRX swap visual ─────── */
.swap-viz{margin-top:24px;padding:20px;background:var(--bg-0);border:1px solid var(--line);border-radius:3px}
.swap-row{display:flex;align-items:center;justify-content:space-between;font-family:var(--mono);padding:8px 0}
.swap-coin{display:flex;align-items:center;gap:10px}
.swap-icon{width:24px;height:24px;border-radius:50%;background:linear-gradient(135deg,var(--mint),var(--mint-deep));display:grid;place-items:center;font-weight:600;font-size:11px;color:#042318}
.swap-arrow{margin:4px 0;text-align:center;color:var(--mint)}

/* ─────── eSIM SECTION ─────── */
.esim{
  background:var(--bg-1);
  border-top:1px solid var(--line);
  border-bottom:1px solid var(--line);
}
.esim-wrap{max-width:1360px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center}
.esim-visual{position:relative;height:540px}
.world-grid{
  position:absolute;inset:0;
  background-image:
    radial-gradient(circle, var(--line-2) 1px, transparent 1px);
  background-size:24px 24px;
  mask-image:radial-gradient(ellipse 60% 60% at center, black 30%, transparent 80%);
}
.globe-ring{
  position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);
  width:400px;height:400px;border-radius:50%;
  border:1px solid var(--line-2);
}
.globe-ring.r2{width:300px;height:300px;border-color:rgba(74,222,154,.2)}
.globe-ring.r3{width:200px;height:200px;border-color:rgba(74,222,154,.4);
  background:radial-gradient(circle,rgba(74,222,154,.08),transparent 70%)}

.pin{
  position:absolute;width:10px;height:10px;border-radius:50%;
  background:var(--mint);box-shadow:0 0 16px var(--mint);
  animation:pulse 2s infinite;
}
.pin::after{
  content:attr(data-label);position:absolute;top:16px;left:16px;
  font-family:var(--mono);font-size:10px;color:var(--text-2);
  white-space:nowrap;padding:2px 6px;background:var(--bg-0);border:1px solid var(--line);border-radius:2px;
}
.pin.p1{top:30%;left:25%}
.pin.p2{top:45%;left:60%;animation-delay:.5s}
.pin.p3{top:25%;left:70%;animation-delay:1s}
.pin.p4{top:60%;left:35%;animation-delay:1.5s}
.pin.p5{top:55%;left:75%;animation-delay:.7s}
.pin.p6{top:70%;left:50%;animation-delay:.3s}

.esim-content h2{font-family:var(--serif);font-size:52px;font-weight:400;line-height:1.05;letter-spacing:-.025em;margin-bottom:24px}
.esim-content h2 .italic{font-style:italic;color:var(--mint);font-weight:300}
.esim-content p{color:var(--text-2);font-size:16px;line-height:1.75;margin-bottom:36px;max-width:540px}
.esim-feats{display:grid;grid-template-columns:1fr 1fr;gap:28px;margin-bottom:40px}
.esim-feat-item{display:flex;gap:14px;align-items:flex-start}
.esim-feat-ico{
  width:32px;height:32px;flex-shrink:0;border:1px solid var(--line-2);
  border-radius:3px;display:grid;place-items:center;color:var(--mint);
}
.esim-feat-ico svg{width:14px;height:14px}
.esim-feat-item h4{font-family:var(--serif);font-size:17px;font-weight:500;margin-bottom:4px}
.esim-feat-item p{font-size:13px;margin:0;color:var(--text-3)}

.esim-countries{
  display:flex;flex-wrap:wrap;gap:8px;margin-bottom:32px;
  font-family:var(--mono);font-size:11px;
}
.esim-countries span{padding:4px 10px;border:1px solid var(--line-2);border-radius:2px;color:var(--text-2)}
.esim-countries span.more{color:var(--mint);border-color:var(--mint)}

/* ─────── HOW IT WORKS ─────── */
.how{background:var(--bg-0)}
.how-steps{max-width:1360px;margin:0 auto;display:grid;grid-template-columns:repeat(4,1fr);gap:48px;position:relative}
.how-steps::before{
  content:'';position:absolute;top:32px;left:8%;right:8%;height:1px;
  background:linear-gradient(90deg, transparent, var(--line-2) 20%, var(--line-2) 80%, transparent);
}
.step{position:relative}
.step-num{
  width:64px;height:64px;border-radius:50%;
  background:var(--bg-1);border:1px solid var(--line-2);
  display:grid;place-items:center;
  font-family:var(--serif);font-size:24px;font-weight:500;color:var(--mint);
  margin-bottom:28px;position:relative;z-index:2;
}
.step-num::after{
  content:'';position:absolute;inset:-4px;border-radius:50%;
  border:1px solid transparent;background:conic-gradient(var(--mint), transparent 60%, var(--mint)) border-box;
  -webkit-mask:linear-gradient(#000 0 0) padding-box, linear-gradient(#000 0 0);
  -webkit-mask-composite:xor;mask-composite:exclude;opacity:.4;
}
.step h4{font-family:var(--serif);font-size:22px;font-weight:500;margin-bottom:12px;letter-spacing:-.01em}
.step p{color:var(--text-2);font-size:14px;line-height:1.7}

/* ─────── PRICING ─────── */
.pricing{background:linear-gradient(180deg,var(--bg-0),var(--bg-1))}
.pricing-grid{max-width:1360px;margin:0 auto;display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.plan{
  padding:44px 36px;background:var(--bg-1);border:1px solid var(--line);
  border-radius:4px;position:relative;transition:all .3s;
  display:flex;flex-direction:column;
}
.plan:hover{border-color:var(--line-2);transform:translateY(-4px)}
.plan.featured{
  background:
    radial-gradient(ellipse at top, rgba(74,222,154,.08), transparent 60%),
    var(--bg-2);
  border-color:var(--mint);
}
.plan.featured::before{
  content:'推荐';position:absolute;top:-1px;right:24px;
  padding:4px 14px;background:var(--mint);color:#042318;
  font-family:var(--mono);font-size:10px;font-weight:600;
  border-radius:0 0 3px 3px;letter-spacing:.05em;
}
.plan-name{
  font-family:var(--mono);font-size:12px;color:var(--text-3);
  letter-spacing:.15em;text-transform:uppercase;margin-bottom:16px;
}
.plan-title{
  font-family:var(--serif);font-size:32px;font-weight:500;
  margin-bottom:10px;letter-spacing:-.02em;
}
.plan-desc{font-size:13px;color:var(--text-3);margin-bottom:28px;min-height:40px}
.plan-price{
  display:flex;align-items:baseline;gap:6px;margin-bottom:8px;
  padding-bottom:28px;border-bottom:1px solid var(--line);
}
.plan-price .curr{font-family:var(--serif);font-size:18px;color:var(--text-2)}
.plan-price .num{font-family:var(--serif);font-size:52px;font-weight:500;color:var(--text-1);letter-spacing:-.03em;line-height:1}
.plan-price .period{font-size:14px;color:var(--text-3);margin-left:4px}
.plan.featured .plan-price .num{color:var(--mint)}
.plan-cta{
  display:block;text-align:center;padding:14px;margin:28px 0;
  border:1px solid var(--line-2);border-radius:2px;font-size:13px;
  transition:all .2s;
}
.plan-cta:hover{border-color:var(--mint);color:var(--mint)}
.plan.featured .plan-cta{background:var(--mint);color:#042318;border-color:var(--mint);font-weight:500}
.plan.featured .plan-cta:hover{background:var(--mint-glow)}
.plan-list{list-style:none;font-size:13.5px;color:var(--text-2);line-height:1.9}
.plan-list li{display:flex;align-items:flex-start;gap:10px;padding:5px 0}
.plan-list li::before{
  content:'';width:14px;height:14px;flex-shrink:0;margin-top:4px;
  background:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' fill='none' stroke='%234ade9a' stroke-width='2'><path d='M3 8l3 3 7-7'/></svg>") center/contain no-repeat;
}
.plan-list li.off{color:var(--text-3)}
.plan-list li.off::before{background:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' fill='none' stroke='%235a6b64' stroke-width='2'><path d='M4 4l8 8M12 4l-8 8'/></svg>") center/contain no-repeat}

.pricing-extra{
  max-width:1360px;margin:64px auto 0;
  display:grid;grid-template-columns:repeat(3,1fr);gap:24px;
}
.extra-card{
  padding:32px;background:var(--bg-2);border:1px solid var(--line);
  border-radius:3px;display:flex;gap:20px;align-items:flex-start;
}
.extra-ico{
  width:44px;height:44px;flex-shrink:0;
  background:rgba(74,222,154,.08);color:var(--mint);
  display:grid;place-items:center;border-radius:3px;
}
.extra-ico svg{width:20px;height:20px}
.extra-card h4{font-family:var(--serif);font-size:18px;font-weight:500;margin-bottom:8px}
.extra-card p{font-size:13px;color:var(--text-2);line-height:1.65}
.extra-card a{color:var(--mint);font-size:12px;font-family:var(--mono);margin-top:12px;display:inline-block}

/* ─────── ABOUT ─────── */
.about{background:var(--bg-0);border-top:1px solid var(--line)}
.about-wrap{max-width:1360px;margin:0 auto;display:grid;grid-template-columns:1fr 1.2fr;gap:100px;align-items:center}
.about-quote{
  font-family:var(--serif);font-style:italic;font-weight:300;
  font-size:44px;line-height:1.2;letter-spacing:-.02em;color:var(--text-1);
}
.about-quote em{color:var(--mint);font-style:italic;font-weight:400;not-italic:true}
.about-quote::before{
  content:'"';display:block;font-size:100px;color:var(--mint);line-height:.5;margin-bottom:20px;opacity:.4;
}
.about-text{color:var(--text-2);font-size:15px;line-height:1.85;margin-bottom:32px}
.about-text p{margin-bottom:20px}
.about-text strong{color:var(--text-1);font-weight:400}

.about-meta{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);border:1px solid var(--line);margin-top:40px}
.about-meta-item{padding:24px;background:var(--bg-1)}
.about-meta-item .label{font-family:var(--mono);font-size:10px;color:var(--text-3);letter-spacing:.1em;margin-bottom:10px}
.about-meta-item .val{font-family:var(--serif);font-size:22px;color:var(--mint);font-weight:500}

/* ─────── CONTACT ─────── */
.contact{
  background:linear-gradient(180deg,var(--bg-0),var(--bg-1));
  border-top:1px solid var(--line);
}
.contact-wrap{
  max-width:1100px;margin:0 auto;text-align:center;
}
.contact-wrap h2{
  font-family:var(--serif);font-weight:400;font-size:72px;line-height:1;
  letter-spacing:-.03em;margin-bottom:24px;
}
.contact-wrap h2 .italic{font-style:italic;color:var(--mint);font-weight:300}
.contact-wrap > p{font-size:17px;color:var(--text-2);max-width:600px;margin:0 auto 56px;line-height:1.7}
.contact-methods{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.contact-card{
  padding:40px;background:var(--bg-1);border:1px solid var(--line);
  border-radius:4px;text-align:left;transition:all .3s;
  position:relative;overflow:hidden;
}
.contact-card:hover{border-color:var(--mint);transform:translateY(-3px)}
.contact-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:1px;
  background:linear-gradient(90deg,transparent,var(--mint),transparent);
  transform:translateX(-100%);transition:transform .6s;
}
.contact-card:hover::before{transform:translateX(100%)}
.contact-card .ico{
  width:48px;height:48px;display:grid;place-items:center;
  background:rgba(74,222,154,.08);color:var(--mint);border-radius:3px;
  margin-bottom:20px;
}
.contact-card .ico svg{width:22px;height:22px}
.contact-card .label{font-family:var(--mono);font-size:11px;color:var(--text-3);margin-bottom:8px;letter-spacing:.1em;text-transform:uppercase}
.contact-card .val{font-family:var(--serif);font-size:26px;font-weight:500;color:var(--text-1);letter-spacing:-.01em;margin-bottom:6px}
.contact-card .desc{font-size:13px;color:var(--text-2);line-height:1.6}

/* Access panel */
.access-panel{
  max-width:1100px;margin:80px auto 0;
  padding:48px;background:var(--bg-2);border:1px solid var(--line-2);
  border-radius:4px;
  display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:center;
  position:relative;overflow:hidden;
}
.access-panel::before{
  content:'';position:absolute;top:-50%;right:-10%;width:500px;height:500px;
  background:radial-gradient(circle, rgba(74,222,154,.12), transparent 60%);
  pointer-events:none;
}
.access-panel h3{
  font-family:var(--serif);font-size:32px;font-weight:500;letter-spacing:-.02em;margin-bottom:14px;line-height:1.2;
}
.access-panel h3 .italic{font-style:italic;color:var(--mint)}
.access-panel p{color:var(--text-2);font-size:14px;line-height:1.7}
.access-opts{display:flex;flex-direction:column;gap:14px}
.access-opt{
  padding:20px;background:var(--bg-0);border:1px solid var(--line);
  border-radius:3px;display:flex;align-items:center;gap:18px;
  transition:all .2s;cursor:pointer;position:relative;z-index:2;
}
.access-opt:hover{border-color:var(--mint)}
.access-opt .ico{width:42px;height:42px;background:rgba(74,222,154,.08);border-radius:3px;display:grid;place-items:center;color:var(--mint);flex-shrink:0}
.access-opt .ico svg{width:20px;height:20px}
.access-opt .content{flex:1}
.access-opt h5{font-family:var(--serif);font-size:16px;font-weight:500;margin-bottom:3px}
.access-opt .meta{font-family:var(--mono);font-size:11px;color:var(--text-3)}
.access-opt .arrow{color:var(--text-3);transition:all .2s}
.access-opt:hover .arrow{color:var(--mint);transform:translateX(3px)}

/* ─────── FOOTER ─────── */
footer{
  background:var(--bg-0);border-top:1px solid var(--line);
  padding:72px 48px 40px;
}
.foot-wrap{max-width:1360px;margin:0 auto;display:grid;grid-template-columns:2fr 1fr 1fr 1fr 1fr;gap:60px;margin-bottom:60px}
.foot-brand p{font-size:13px;color:var(--text-3);line-height:1.7;margin-top:20px;max-width:320px}
.foot-col h5{font-family:var(--mono);font-size:11px;color:var(--text-2);letter-spacing:.15em;text-transform:uppercase;margin-bottom:20px}
.foot-col ul{list-style:none;font-size:13px}
.foot-col li{margin-bottom:12px}
.foot-col a{color:var(--text-3);transition:color .2s}
.foot-col a:hover{color:var(--mint)}
.foot-bottom{
  max-width:1360px;margin:0 auto;padding-top:30px;border-top:1px solid var(--line);
  display:flex;justify-content:space-between;align-items:center;
  font-family:var(--mono);font-size:11px;color:var(--text-3);
}
.foot-bottom .warning{color:var(--amber)}

/* Responsive hint */
@media (max-width:1200px){
  .hero{grid-template-columns:1fr;gap:60px}
  .pricing-grid,.pricing-extra{grid-template-columns:1fr 1fr}
  .foot-wrap{grid-template-columns:1fr 1fr}
}
</style>
</head>
<body>

<!-- ═══════════════ NAVIGATION ═══════════════ -->
<nav class="nav">
  <div class="logo">
    <div class="logo-mark">
      <svg viewBox="0 0 34 34" fill="none">
        <path d="M17 2 L30 9 V20 C30 26 24 31 17 32 C10 31 4 26 4 20 V9 Z" stroke="#4ade9a" stroke-width="1.5"/>
        <path d="M17 10 L23 13.5 V19 C23 22 20 24.5 17 25 C14 24.5 11 22 11 19 V13.5 Z" fill="#4ade9a" fill-opacity=".2" stroke="#4ade9a" stroke-width="1"/>
        <circle cx="17" cy="17" r="2" fill="#4ade9a"/>
      </svg>
    </div>
    <span>Chain<em>Guard</em></span>
  </div>
  <div class="nav-links">
    <a href="#home">首页</a>
    <a href="#features">功能服务</a>
    <a href="#esim">eSIM 全球</a>
    <a href="#pricing">定价</a>
    <a href="#about">关于我们</a>
    <a href="#contact">联系我们</a>
  </div>
  <div class="nav-cta">
    <span class="lang">ZH / EN</span>
    <button class="btn-ghost">登录</button>
    <button class="btn-primary">免费试用</button>
  </div>
</nav>

<!-- ═══════════════ HERO ═══════════════ -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="grid-bg"></div>

  <div class="hero-content">
    <div class="hero-tag">
      <span class="hero-tag-dot"></span>
      <span>正在监控 · 全链实时数据流</span>
    </div>
    <h1>
      链上资产的<br>
      <span class="italic">守护者</span><br>
      <span class="small">一站式地址风控平台</span>
    </h1>
    <p class="hero-lead">
      企业级链上风险监控与地址风控平台，为 Web3 项目提供<strong>实时安全监控与资产保护</strong>。利用 AI 与区块链大数据，实现链上链下数据的深度关联与标签化。
    </p>
    <div class="hero-ctas">
      <a class="cta-primary" href="#features">
        立即体验
        <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
      </a>
      <a class="cta-secondary" href="#how">查看工作原理</a>
    </div>

    <div class="hero-stats">
      <div class="stat">
        <div class="stat-num">50<span class="unit">M+</span></div>
        <div class="stat-label">监控地址</div>
      </div>
      <div class="stat">
        <div class="stat-num">24/7</div>
        <div class="stat-label">实时告警</div>
      </div>
      <div class="stat">
        <div class="stat-num">99.9<span class="unit">%</span></div>
        <div class="stat-label">平台可用</div>
      </div>
      <div class="stat">
        <div class="stat-num">180<span class="unit">+</span></div>
        <div class="stat-label">支持国家</div>
      </div>
    </div>
  </div>

  <div class="hero-visual">
    <div class="float-badge a">
      <svg class="ico" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M7 1v12M1 7h12"/></svg>
      <span>新增高危地址 +3</span>
    </div>
    <div class="float-badge b">
      <svg class="ico" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 7l3 3 7-7"/></svg>
      <span>风控评分 A+</span>
    </div>

    <div class="monitor">
      <div class="monitor-head">
        <span class="dot r"></span><span class="dot y"></span><span class="dot g"></span>
        <span class="monitor-title">chainguard <em>~/monitor</em> — realtime</span>
      </div>
      <div class="monitor-body">
        <span class="log-line ok"><span class="line-num">01</span><span class="ts">[14:32:01]</span> <span class="tag">SAFE</span>Address <span class="addr">TXr9...e4F2</span> verified</span>
        <span class="log-line"><span class="line-num">02</span><span class="ts">[14:32:04]</span> <span class="tag">SCAN</span>Checking interaction history...</span>
        <span class="log-line warn"><span class="line-num">03</span><span class="ts">[14:32:07]</span> <span class="tag">WARN</span>Mixer exposure detected</span>
        <span class="log-line"><span class="line-num">04</span><span class="ts">[14:32:09]</span> <span class="tag">INFO</span>Risk score: 6.2 / 10</span>
        <span class="log-line err"><span class="line-num">05</span><span class="ts">[14:32:12]</span> <span class="tag">ALERT</span>Blacklist match · flagged</span>
        <span class="log-line ok"><span class="line-num">06</span><span class="ts">[14:32:15]</span> <span class="tag">SAFE</span>Incoming <span style="color:#d4a456">+1,200 USDT</span></span>
        <span class="log-line"><span class="line-num">07</span><span class="ts">[14:32:18]</span> <span class="tag">SYNC</span>Cross-chain data updated</span>
        <span class="log-line ok"><span class="line-num">08</span><span class="ts">[14:32:20]</span> <span class="tag">SWAP</span>TRX → USDT executed<span class="cursor"></span></span>
      </div>
      <div class="monitor-foot">
        <span class="live">LIVE · 监控中</span>
        <span>TRON · ETH · BSC · POLYGON · ARB</span>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════ FEATURES ═══════════════ -->
<section class="features" id="features">
  <div class="section-head">
    <div class="eyebrow">功能服务 · Core Services</div>
    <h2>四大核心能力，<span class="italic">守护每一笔交易</span></h2>
    <p>从地址安全检测到资产实时监控，从预警监听到即时兑换，ChainGuard 覆盖 Web3 链上安全的全生命周期。</p>
  </div>

  <div class="features-grid">
    <!-- Card 1: Address Check (Wide, Featured) -->
    <div class="f-card featured wide">
      <div class="f-index"><span>01 / 地址检测</span><span class="live-tag">● LIVE</span></div>
      <div class="f-icon">
        <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.4">
          <circle cx="10" cy="10" r="6"/><path d="M15 15l5 5"/><path d="M7 10h6M10 7v6"/>
        </svg>
      </div>
      <h3>Address <span class="italic">Check</span> · 地址检测</h3>
      <p>基于多维链上数据与风控数据平台，解析地址的历史行为与潜在风险路径，提前识别隐性风险。支持 TRON、ETH、BSC 等多链检测，秒级出具风险评分。</p>
      <div class="addr-preview">
        <div class="addr-row"><span>TXr9x...e4F2a</span><span class="risk-low">● 低风险 · 2.1</span></div>
        <div class="addr-row"><span>0x8f...91Bd</span><span class="risk-mid">● 中风险 · 5.8</span></div>
        <div class="addr-row"><span>TMhK7...dP8z</span><span class="risk-high">● 高风险 · 8.9</span></div>
      </div>
      <a class="f-link">立即检测 <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 6h8M7 2l4 4-4 4"/></svg></a>
    </div>

    <!-- Card 2: Alert Monitor (Narrow) -->
    <div class="f-card half">
      <div class="f-index"><span>02 / 预警监听</span><span class="live-tag">● ACTIVE</span></div>
      <div class="f-icon">
        <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M11 3C7 3 5 6 5 10v4l-2 3h16l-2-3v-4c0-4-2-7-6-7zM9 19a2 2 0 004 0"/>
        </svg>
      </div>
      <h3>Alert <span class="italic">Listener</span> · 预警监听</h3>
      <p>订阅目标地址的任意动作：转账、授权、合约调用、黑名单命中。通过 Telegram、邮件、Webhook 多通道秒级推送，让你永不错过关键事件。</p>
      <div class="ping-list">
        <div class="ping-row"><span>0xA4...dE1 · 大额转出</span><span class="pt">12s 前</span></div>
        <div class="ping-row"><span>TKx9...mN4 · 异常授权</span><span class="pt">48s 前</span></div>
        <div class="ping-row"><span>0x71...cB8 · 疑似被盗</span><span class="pt">2m 前</span></div>
      </div>
      <a class="f-link">配置告警 <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 6h8M7 2l4 4-4 4"/></svg></a>
    </div>

    <!-- Card 3: Balance Notify (Narrow) -->
    <div class="f-card half">
      <div class="f-index"><span>03 / 动账通知</span><span class="live-tag">● TRACKING</span></div>
      <div class="f-icon">
        <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.4">
          <rect x="3" y="6" width="16" height="12" rx="2"/><path d="M3 10h16M7 14h2M11 14h6"/>
        </svg>
      </div>
      <h3>Balance <span class="italic">Notify</span> · 动账通知</h3>
      <p>实时追踪钱包的余额变化与收付往来，一张卡片看清资产动向。支持多地址聚合视图，自定义阈值触发通知，让每一次流入流出都尽在掌握。</p>
      <div class="mini-chart">
        <span style="height:30%"></span><span style="height:45%"></span><span style="height:28%"></span>
        <span style="height:62%"></span><span style="height:50%"></span><span style="height:75%"></span>
        <span style="height:40%"></span><span style="height:68%"></span><span style="height:85%"></span>
        <span style="height:55%"></span><span style="height:72%"></span><span style="height:90%"></span>
      </div>
      <a class="f-link">开启通知 <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 6h8M7 2l4 4-4 4"/></svg></a>
    </div>

    <!-- Card 4: TRX Swap -->
    <div class="f-card third">
      <div class="f-index"><span>04 / TRX 实时闪兑</span><span class="live-tag">● 1.2s</span></div>
      <div class="f-icon">
        <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M4 8h12l-3-3M18 14H6l3 3"/>
        </svg>
      </div>
      <h3>TRX <span class="italic">Swap</span></h3>
      <p>链上 TRX 实时闪兑，秒级到账、无需等待。透明报价、无中间商，小额大额皆可支持。</p>
      <div class="swap-viz">
        <div class="swap-row">
          <div class="swap-coin"><div class="swap-icon">U</div><span style="color:var(--text-2);font-size:12px">USDT</span></div>
          <span style="color:var(--text-1);font-family:var(--mono)">100.00</span>
        </div>
        <div class="swap-arrow">↓</div>
        <div class="swap-row">
          <div class="swap-coin"><div class="swap-icon" style="background:linear-gradient(135deg,#d4a456,#8a6632);color:#fff">T</div><span style="color:var(--text-2);font-size:12px">TRX</span></div>
          <span style="color:var(--mint);font-family:var(--mono)">~ 512.3</span>
        </div>
      </div>
      <a class="f-link">立即兑换 <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 6h8M7 2l4 4-4 4"/></svg></a>
    </div>

    <!-- Card 5: API -->
    <div class="f-card third">
      <div class="f-index"><span>05 / 开放 API</span><span class="live-tag">● REST</span></div>
      <div class="f-icon">
        <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M7 5L2 11l5 6M15 5l5 6-5 6M13 3L9 19"/>
        </svg>
      </div>
      <h3>Open <span class="italic">API</span></h3>
      <p>RESTful 接口 + Webhook 双向集成，把 ChainGuard 的风控能力嵌入你的业务系统、交易所、钱包或合规流程。</p>
      <div class="addr-preview" style="margin-top:20px">
        <div style="color:var(--mint)">GET /v1/risk/:address</div>
        <div style="color:var(--text-3);margin-top:6px">Authorization: Bearer sk_live_...</div>
        <div style="color:var(--text-2);margin-top:6px">→ { "risk": 2.1, "tags": [...] }</div>
      </div>
      <a class="f-link">查看文档 <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 6h8M7 2l4 4-4 4"/></svg></a>
    </div>

    <!-- Card 6: eSIM Teaser -->
    <div class="f-card third" style="background:linear-gradient(135deg, rgba(74,222,154,.08), var(--bg-1))">
      <div class="f-index"><span>06 / eSIM 全球</span><span class="live-tag">● 180+ 国家</span></div>
      <div class="f-icon">
        <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.4">
          <circle cx="11" cy="11" r="8"/><path d="M3 11h16M11 3c3 3 3 13 0 16M11 3c-3 3-3 13 0 16"/>
        </svg>
      </div>
      <h3>eSIM <span class="italic">Global</span></h3>
      <p>全球流量卡，数字开卡、秒级激活。覆盖 180+ 国家与地区，为 Web3 差旅与多地协作提供稳定网络。</p>
      <div style="margin-top:auto;padding-top:20px">
        <div style="font-family:var(--mono);font-size:11px;color:var(--text-3);margin-bottom:10px">HOT DESTINATIONS</div>
        <div style="display:flex;flex-wrap:wrap;gap:6px">
          <span style="padding:3px 9px;border:1px solid var(--line-2);border-radius:2px;font-size:11px;color:var(--text-2)">🇯🇵 日本</span>
          <span style="padding:3px 9px;border:1px solid var(--line-2);border-radius:2px;font-size:11px;color:var(--text-2)">🇺🇸 美国</span>
          <span style="padding:3px 9px;border:1px solid var(--line-2);border-radius:2px;font-size:11px;color:var(--text-2)">🇸🇬 新加坡</span>
          <span style="padding:3px 9px;border:1px solid var(--line-2);border-radius:2px;font-size:11px;color:var(--text-2)">🇦🇪 迪拜</span>
        </div>
      </div>
      <a class="f-link" style="margin-top:20px">探索 eSIM <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 6h8M7 2l4 4-4 4"/></svg></a>
    </div>
  </div>
</section>

<!-- ═══════════════ HOW IT WORKS ═══════════════ -->
<section class="how" id="how">
  <div class="section-head">
    <div class="eyebrow">工作原理 · How it works</div>
    <h2>四步接入，<span class="italic">即刻守护</span></h2>
    <p>从注册账户到接收第一条告警，平均不到 5 分钟。</p>
  </div>
  <div class="how-steps">
    <div class="step">
      <div class="step-num">01</div>
      <h4>注册账户</h4>
      <p>邮箱或 Telegram 一键注册，免费额度即刻可用，无需信用卡。</p>
    </div>
    <div class="step">
      <div class="step-num">02</div>
      <h4>添加地址</h4>
      <p>粘贴需要监控的钱包地址，支持批量导入与多链自动识别。</p>
    </div>
    <div class="step">
      <div class="step-num">03</div>
      <h4>配置规则</h4>
      <p>自定义告警阈值、推送渠道与风控偏好，一次设置终身生效。</p>
    </div>
    <div class="step">
      <div class="step-num">04</div>
      <h4>实时守护</h4>
      <p>后台 24/7 扫描链上数据，异常事件秒级推送至你的手机或邮箱。</p>
    </div>
  </div>
</section>

<!-- ═══════════════ eSIM ═══════════════ -->
<section class="esim" id="esim">
  <div class="esim-wrap">
    <div class="esim-visual">
      <div class="world-grid"></div>
      <div class="globe-ring"></div>
      <div class="globe-ring r2"></div>
      <div class="globe-ring r3"></div>
      <div class="pin p1" data-label="USA"></div>
      <div class="pin p2" data-label="JPN"></div>
      <div class="pin p3" data-label="SGP"></div>
      <div class="pin p4" data-label="UK"></div>
      <div class="pin p5" data-label="UAE"></div>
      <div class="pin p6" data-label="AUS"></div>
    </div>
    <div class="esim-content">
      <div class="eyebrow">eSIM 全球流量卡</div>
      <h2>您计划到哪里<br><span class="italic">旅行？</span></h2>
      <p>为 Web3 从业者与全球旅行者量身打造的 eSIM 解决方案。覆盖 180+ 国家和地区，数字开卡、即买即用，再不用为境外网络烦恼。</p>
      <div class="esim-feats">
        <div class="esim-feat-item">
          <div class="esim-feat-ico"><svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 7l3 3 7-7"/></svg></div>
          <div><h4>即买即用</h4><p>扫码激活，秒级上网</p></div>
        </div>
        <div class="esim-feat-item">
          <div class="esim-feat-ico"><svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="7" cy="7" r="5"/><path d="M2 7h10M7 2v10"/></svg></div>
          <div><h4>全球覆盖</h4><p>180+ 国家与地区</p></div>
        </div>
        <div class="esim-feat-item">
          <div class="esim-feat-ico"><svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="2" width="8" height="10" rx="1"/><circle cx="7" cy="10" r="1"/></svg></div>
          <div><h4>多设备共享</h4><p>双卡双号同时在线</p></div>
        </div>
        <div class="esim-feat-item">
          <div class="esim-feat-ico"><svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 7l3 3 5-6"/></svg></div>
          <div><h4>灵活套餐</h4><p>按天/按量自由选择</p></div>
        </div>
      </div>
      <div class="esim-countries">
        <span>🇯🇵 日本</span><span>🇺🇸 美国</span><span>🇰🇷 韩国</span><span>🇸🇬 新加坡</span><span>🇦🇪 阿联酋</span><span>🇹🇭 泰国</span><span>🇬🇧 英国</span><span>🇦🇺 澳大利亚</span><span class="more">+ 172 国家</span>
      </div>
      <a class="cta-primary">
        立即开卡
        <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
      </a>
    </div>
  </div>
</section>

<!-- ═══════════════ PRICING ═══════════════ -->
<section class="pricing" id="pricing">
  <div class="section-head">
    <div class="eyebrow">定价方案 · Pricing</div>
    <h2>透明定价，<span class="italic">按需付费</span></h2>
    <p>从个人开发者到企业级客户，我们为不同规模的 Web3 团队提供合适的方案。另有邀请奖励与代理合作。</p>
  </div>

  <div class="pricing-grid">
    <!-- Free -->
    <div class="plan">
      <div class="plan-name">Starter · 体验</div>
      <div class="plan-title">免费版</div>
      <div class="plan-desc">适合个人用户初次体验链上监控。</div>
      <div class="plan-price">
        <span class="curr">¥</span><span class="num">0</span><span class="period">/ 月</span>
      </div>
      <a class="plan-cta">免费开始</a>
      <ul class="plan-list">
        <li>3 个监控地址</li>
        <li>每日 10 次地址检测</li>
        <li>邮件告警推送</li>
        <li>基础风控标签</li>
        <li class="off">API 接入</li>
        <li class="off">专属客服</li>
      </ul>
    </div>

    <!-- Pro (featured) -->
    <div class="plan featured">
      <div class="plan-name">Pro · 专业</div>
      <div class="plan-title">专业版</div>
      <div class="plan-desc">为 Web3 项目方与活跃交易者设计。</div>
      <div class="plan-price">
        <span class="curr">¥</span><span class="num">298</span><span class="period">/ 月</span>
      </div>
      <a class="plan-cta">升级专业版</a>
      <ul class="plan-list">
        <li>50 个监控地址</li>
        <li>无限次地址检测</li>
        <li>Telegram / Webhook 推送</li>
        <li>AI 智能风险评分</li>
        <li>REST API · 10k/日</li>
        <li>优先客服响应</li>
      </ul>
    </div>

    <!-- Enterprise -->
    <div class="plan">
      <div class="plan-name">Enterprise · 企业</div>
      <div class="plan-title">企业定制</div>
      <div class="plan-desc">适合交易所、托管机构与合规团队。</div>
      <div class="plan-price">
        <span class="num" style="font-size:40px">定制报价</span>
      </div>
      <a class="plan-cta">联系销售</a>
      <ul class="plan-list">
        <li>无限监控地址</li>
        <li>私有化部署可选</li>
        <li>定制风控规则引擎</li>
        <li>SLA 99.95% 保障</li>
        <li>无限 API 调用</li>
        <li>专属客户经理</li>
      </ul>
    </div>
  </div>

  <div class="pricing-extra">
    <div class="extra-card">
      <div class="extra-ico">
        <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="10" cy="10" r="7"/><path d="M10 6v4l3 2"/></svg>
      </div>
      <div>
        <h4>邀请好友</h4>
        <p>每成功邀请一位付费用户，双方各得 30 天 Pro 会员或等额返现。</p>
        <a>查看邀请规则 →</a>
      </div>
    </div>
    <div class="extra-card">
      <div class="extra-ico">
        <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M4 10l4 4 8-8"/><circle cx="10" cy="10" r="8"/></svg>
      </div>
      <div>
        <h4>代理合作</h4>
        <p>面向区域市场与社区 KOL，提供分层返佣与白标方案，共建 Web3 安全生态。</p>
        <a>申请成为代理 →</a>
      </div>
    </div>
    <div class="extra-card">
      <div class="extra-ico">
        <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="4" width="14" height="12" rx="1"/><path d="M7 8h6M7 12h4"/></svg>
      </div>
      <div>
        <h4>企业定制</h4>
        <p>私有云/本地化部署、定制风控规则、深度 API 集成、SLA 保障与 VIP 服务通道。</p>
        <a>获取企业方案 →</a>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════ ABOUT ═══════════════ -->
<section class="about" id="about">
  <div class="about-wrap">
    <div>
      <div class="eyebrow">关于我们 · About</div>
      <div class="about-quote">
        让每一笔<em> 链上资产 </em>都被看见，每一次风险都被提前发现。
      </div>
    </div>
    <div>
      <div class="about-text">
        <p><strong>ChainGuard</strong> 由一群来自安全、量化与 Web3 的从业者创立。我们相信，透明公开的区块链不应成为黑产的温床——通过数据智能与风控工程的结合，我们为 Web3 项目方、交易所、钱包与机构投资者构建一道"链上防火墙"。</p>
        <p>过去三年，我们的系统已覆盖 <strong>主流公链</strong>、处理超过 <strong>百亿级链上事件</strong>，为数千客户拦截了大量可疑资金流与授权攻击。安全不是事后补救，而是贯穿每一笔交易的基础设施。</p>
      </div>
      <div class="about-meta">
        <div class="about-meta-item"><div class="label">FOUNDED</div><div class="val">2022</div></div>
        <div class="about-meta-item"><div class="label">CLIENTS</div><div class="val">3,800+</div></div>
        <div class="about-meta-item"><div class="label">CHAINS</div><div class="val">12+</div></div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════ CONTACT / ACCESS ═══════════════ -->
<section class="contact" id="contact">
  <div class="contact-wrap">
    <div class="eyebrow" style="justify-content:center">联系我们 · Get in touch</div>
    <h2>准备好开始<br>为资产<span class="italic">加上守护</span>?</h2>
    <p>无论您是寻求技术合作、商务洽谈还是售后支持，我们的团队都随时待命。</p>
    <div class="contact-methods">
      <a class="contact-card">
        <div class="ico">
          <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="5" width="18" height="12" rx="1.5"/><path d="M2 7l9 6 9-6"/></svg>
        </div>
        <div class="label">Email · 邮箱</div>
        <div class="val">contact@chainguard.io</div>
        <div class="desc">商务、技术、媒体合作请发邮件至此地址，工作日 24 小时内回复。</div>
      </a>
      <a class="contact-card">
        <div class="ico">
          <svg viewBox="0 0 22 22" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M2 11l18-7-3 16-6-5-3 4-1-6z"/></svg>
        </div>
        <div class="label">Telegram · 电报</div>
        <div class="val">@ChainGuard_Official</div>
        <div class="desc">加入官方电报群，与团队与社区成员实时交流反馈。</div>
      </a>
    </div>

    <!-- Access Panel -->
    <div class="access-panel">
      <div>
        <h3><span class="italic">即刻接入</span><br>随处可用</h3>
        <p>ChainGuard 目前以 PWA 应用和 Telegram Bot 双形态提供服务。PC 端管理后台近期上线，欢迎关注。</p>
      </div>
      <div class="access-opts">
        <div class="access-opt">
          <div class="ico">
            <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="4" y="2" width="12" height="16" rx="2"/><circle cx="10" cy="15" r="1" fill="currentColor"/></svg>
          </div>
          <div class="content">
            <h5>安装 PWA 应用</h5>
            <div class="meta">跨平台 · 无需下载商店 · 离线可用</div>
          </div>
          <svg class="arrow" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M5 3l5 5-5 5"/></svg>
        </div>
        <div class="access-opt">
          <div class="ico">
            <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M2 10l16-6-3 14-5-4-3 3-1-5z"/></svg>
          </div>
          <div class="content">
            <h5>前往 Telegram Bot</h5>
            <div class="meta">@ChainGuardBot · 聊天窗中直接操作</div>
          </div>
          <svg class="arrow" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M5 3l5 5-5 5"/></svg>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════ FOOTER ═══════════════ -->
<footer>
  <div class="foot-wrap">
    <div class="foot-brand">
      <div class="logo">
        <div class="logo-mark">
          <svg viewBox="0 0 34 34" fill="none">
            <path d="M17 2 L30 9 V20 C30 26 24 31 17 32 C10 31 4 26 4 20 V9 Z" stroke="#4ade9a" stroke-width="1.5"/>
            <path d="M17 10 L23 13.5 V19 C23 22 20 24.5 17 25 C14 24.5 11 22 11 19 V13.5 Z" fill="#4ade9a" fill-opacity=".2" stroke="#4ade9a" stroke-width="1"/>
            <circle cx="17" cy="17" r="2" fill="#4ade9a"/>
          </svg>
        </div>
        <span>Chain<em>Guard</em></span>
      </div>
      <p>一站式链上地址安全与资产监控平台。让 Web3 世界的每一笔资产都有守护。</p>
    </div>
    <div class="foot-col">
      <h5>产品</h5>
      <ul>
        <li><a>地址检测</a></li>
        <li><a>预警监听</a></li>
        <li><a>动账通知</a></li>
        <li><a>TRX 闪兑</a></li>
        <li><a>eSIM 全球</a></li>
      </ul>
    </div>
    <div class="foot-col">
      <h5>资源</h5>
      <ul>
        <li><a>API 文档</a></li>
        <li><a>帮助中心</a></li>
        <li><a>风控白皮书</a></li>
        <li><a>开发者博客</a></li>
      </ul>
    </div>
    <div class="foot-col">
      <h5>公司</h5>
      <ul>
        <li><a>关于我们</a></li>
        <li><a>代理合作</a></li>
        <li><a>企业定制</a></li>
        <li><a>加入我们</a></li>
      </ul>
    </div>
    <div class="foot-col">
      <h5>法律</h5>
      <ul>
        <li><a>服务条款</a></li>
        <li><a>隐私政策</a></li>
        <li><a>免责声明</a></li>
        <li><a>合规说明</a></li>
      </ul>
    </div>
  </div>
  <div class="foot-bottom">
    <span>© 2026 ChainGuard Labs · All rights reserved</span>
    <span class="warning">⚠ 数字资产具有风险 · 请谨慎投资</span>
    <span>v2.4.1 · built on TRON · ETH · BSC</span>
  </div>
</footer>

</body>
</html>
