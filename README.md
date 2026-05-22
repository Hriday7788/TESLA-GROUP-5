[Tesla_Team_Tesla_Enhanced.html](https://github.com/user-attachments/files/28144120/Tesla_Team_Tesla_Enhanced.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tesla in China — Strategic Case Analysis</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,700;1,300;1,400&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --red:#E31E24;--red-dim:#9C1418;--red-glow:rgba(227,30,36,.18);
  --gold:#C8A84B;--gold-dim:#7A6425;
  --blue:#3A8ACD;--green:#2EA84A;--amber:#E8A020;--teal:#20A8A0;
  --black:#090909;--ink:#111;--card:#181818;--card2:#1E1E1E;
  --border:#252525;--border2:#303030;
  --white:#F4F4EE;--off:#C8C8C0;--muted:#888;--dim:#444;
  --ff-head:"Bebas Neue",sans-serif;
  --ff-body:"DM Sans",sans-serif;
  --ff-mono:"JetBrains Mono",monospace;
}
html{scroll-behavior:smooth}
body{background:var(--black);color:var(--white);font-family:var(--ff-body);line-height:1.6;overflow-x:hidden}
::selection{background:var(--red);color:#fff}
::-webkit-scrollbar{width:4px}::-webkit-scrollbar-track{background:var(--ink)}::-webkit-scrollbar-thumb{background:var(--red);border-radius:2px}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:999;background:rgba(9,9,9,.94);backdrop-filter:blur(16px);border-bottom:1px solid var(--border);padding:0 2rem;display:flex;align-items:center;justify-content:space-between;height:54px;transition:all .3s}
nav.scrolled{background:rgba(9,9,9,.98);border-bottom-color:var(--red-dim)}
.nav-logo{font-family:var(--ff-head);font-size:1.35rem;letter-spacing:.08em;color:var(--white);display:flex;align-items:center;gap:.4rem}
.nav-logo span{color:var(--red)}
.nav-links{display:flex;gap:1.4rem;list-style:none}
.nav-links a{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.12em;text-transform:uppercase;color:var(--dim);text-decoration:none;transition:color .2s;white-space:nowrap;padding:.25rem 0}
.nav-links a:hover,.nav-links a.active{color:var(--red)}
.nav-links a.active{border-bottom:1px solid var(--red)}
.nav-tag{font-family:var(--ff-mono);font-size:.58rem;color:var(--dim);letter-spacing:.1em}

/* HERO */
.hero{position:relative;min-height:100vh;display:flex;align-items:center;padding-top:54px;overflow:hidden}
.hero-bg{position:absolute;inset:0;z-index:0}
.hero-bg img{width:100%;height:100%;object-fit:cover;object-position:center 38%;filter:brightness(.52) saturate(1.25)}
.hero-overlay-l{position:absolute;inset:0;background:linear-gradient(105deg,rgba(9,9,9,.96) 0%,rgba(9,9,9,.82) 38%,rgba(9,9,9,.35) 68%,rgba(9,9,9,.08) 100%)}
.hero-overlay-b{position:absolute;bottom:0;left:0;right:0;height:35%;background:linear-gradient(to top,rgba(9,9,9,.9),transparent)}
.hero-overlay-t{position:absolute;top:0;left:0;right:0;height:20%;background:linear-gradient(to bottom,rgba(9,9,9,.4),transparent)}
.hero-content{position:relative;z-index:2;padding:3rem 4rem 4rem;max-width:740px}
.hero-badge{font-family:var(--ff-mono);font-size:.63rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:1.4rem;display:flex;align-items:center;gap:.6rem;opacity:0;animation:fadeUp .8s .3s forwards}
.hero-badge::before{content:"";display:block;width:28px;height:1.5px;background:var(--red)}
.hero-title{font-family:var(--ff-head);font-size:clamp(4.5rem,10vw,9.5rem);line-height:.9;letter-spacing:.02em;margin-bottom:1rem;opacity:0;animation:fadeUp .9s .5s forwards}
.hero-title .wh{color:var(--white);display:block}
.hero-title .rd{color:var(--red);display:block}
.hero-sub{font-size:1rem;color:var(--off);font-style:italic;margin-bottom:2rem;max-width:500px;line-height:1.75;opacity:0;animation:fadeUp .9s .7s forwards}
.hero-ctas{display:flex;gap:.75rem;flex-wrap:wrap;opacity:0;animation:fadeUp .8s .9s forwards}
.btn{font-family:var(--ff-mono);font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;padding:.75rem 1.5rem;text-decoration:none;transition:all .22s;cursor:pointer;border:none;display:inline-flex;align-items:center;gap:.5rem}
.btn-red{background:var(--red);color:#fff}.btn-red:hover{background:#bf1a1f;transform:translateY(-1px)}
.btn-outline{background:transparent;color:var(--white);border:1px solid rgba(255,255,255,.2)}.btn-outline:hover{border-color:var(--red);color:var(--red);background:rgba(227,30,36,.06)}
.hero-stats{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.08);margin-top:2.5rem;opacity:0;animation:fadeUp .8s 1.1s forwards}
.stat-item{background:rgba(9,9,9,.7);backdrop-filter:blur(8px);padding:.9rem .8rem}
.stat-num{font-family:var(--ff-head);font-size:1.75rem;line-height:1;letter-spacing:.02em}
.stat-label{font-family:var(--ff-mono);font-size:.57rem;letter-spacing:.1em;color:var(--muted);margin-top:.25rem;text-transform:uppercase}
.stat-sub{font-family:var(--ff-mono);font-size:.52rem;color:var(--dim);margin-top:.1rem}
.scroll-hint{margin-top:2.5rem;font-family:var(--ff-mono);font-size:.58rem;letter-spacing:.15em;color:rgba(255,255,255,.3);display:flex;align-items:center;gap:.7rem;animation:pulse 2.5s ease-in-out infinite;opacity:0;animation:fadeUp .8s 1.3s forwards,pulse 2.5s 2s ease-in-out infinite}
.scroll-hint::before{content:"";display:block;width:1px;height:36px;background:linear-gradient(to bottom,transparent,var(--red))}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:none}}
@keyframes pulse{0%,100%{opacity:.3}50%{opacity:.8}}

/* PROGRESS BAR */
#progress-bar{position:fixed;top:54px;left:0;z-index:998;height:2px;background:var(--red);width:0%;transition:width .1s linear}

/* SECTIONS */
section{padding:5rem 4rem;position:relative;scroll-margin-top:54px}
section:nth-child(even){background:rgba(17,17,17,.95)}
.section-tag{font-family:var(--ff-mono);font-size:.63rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:.7rem;display:flex;align-items:center;gap:.5rem}
.section-tag::before{content:"";display:block;width:14px;height:1px;background:var(--red)}
.section-title{font-family:var(--ff-head);font-size:clamp(2rem,3.8vw,3.5rem);line-height:1.05;letter-spacing:.02em;margin-bottom:.5rem}
.section-title .red{color:var(--red)}
.section-lead{color:var(--muted);font-size:.93rem;font-style:italic;max-width:800px;margin-bottom:2.5rem;line-height:1.75;padding-left:.9rem;border-left:2px solid var(--red-dim)}

/* CARDS */
.card{background:var(--card);border:1px solid var(--border);padding:1.5rem;position:relative;overflow:hidden;transition:border-color .25s,transform .25s,box-shadow .25s}
.card:hover{border-color:var(--border2);transform:translateY(-2px);box-shadow:0 8px 32px rgba(0,0,0,.4)}

/* GRIDS */
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--border)}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--border)}
.grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border)}

/* EXEC SUMMARY */
.exec-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-bottom:1.5rem}
.exec-card{background:var(--card);border:1px solid var(--border);padding:1.4rem 1.2rem;position:relative;overflow:hidden;cursor:pointer;transition:all .3s}
.exec-card:hover{transform:translateY(-3px);box-shadow:0 12px 40px rgba(0,0,0,.5)}
.exec-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.exec-card.c-red::before{background:var(--red)}.exec-card.c-gold::before{background:var(--gold)}.exec-card.c-amber::before{background:var(--amber)}.exec-card.c-blue::before{background:var(--blue)}
.ec-n{font-family:var(--ff-head);font-size:2.4rem;line-height:1;margin-bottom:.4rem}
.c-red .ec-n{color:var(--red)}.c-gold .ec-n{color:var(--gold)}.c-amber .ec-n{color:var(--amber)}.c-blue .ec-n{color:var(--blue)}
.ec-lbl{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;margin-bottom:.5rem;color:var(--off)}
.ec-divider{width:28px;height:1px;margin:.55rem 0;background:var(--border2)}
.ec-body{font-size:.875rem;color:var(--muted);line-height:1.65}
.insight-bar{background:var(--card2);border:1px solid var(--border);padding:1.15rem 1.4rem;display:flex;align-items:center;gap:1.4rem;margin-top:1rem}
.ib-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.15em;color:var(--red);white-space:nowrap}
.ib-divider{width:1px;height:38px;background:var(--border2);flex-shrink:0}
.ib-text{font-size:.875rem;color:var(--off);font-style:italic;line-height:1.6}

/* MARKET */
.market-grid{display:grid;grid-template-columns:1fr 1fr;gap:2rem}
.mkt-kpi{background:var(--card);border:1px solid var(--border);padding:1.2rem 1.4rem;display:flex;gap:1.4rem;align-items:center;transition:all .25s;cursor:default}
.mkt-kpi:hover{border-color:var(--border2)}
.mkn{font-family:var(--ff-head);font-size:2.6rem;line-height:1}
.mkt-kpi-right .lbl{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.12em;text-transform:uppercase;color:var(--white);margin-bottom:.25rem}
.mkt-kpi-right .sub{font-size:.84rem;color:var(--muted);line-height:1.5}
.comp-table{background:var(--card);border:1px solid var(--border)}
.comp-hdr{padding:.75rem 1.15rem;background:var(--card2);font-family:var(--ff-mono);font-size:.63rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);border-bottom:1px solid var(--border)}
.comp-row{display:grid;grid-template-columns:1.3fr 2fr 1.6fr 1.8fr;padding:.85rem 1.15rem;border-bottom:1px solid var(--border);align-items:center;transition:background .18s,transform .18s;cursor:default}
.comp-row:hover{background:var(--card2)}.comp-row:last-child{border-bottom:none}
.comp-row.highlight{border-left:3px solid var(--red)}
.cr-name{font-weight:700;font-size:.88rem}
.cr-pos{font-size:.77rem;color:var(--muted)}
.cr-price{font-family:var(--ff-mono);font-size:.73rem;color:var(--off)}
.cr-note{font-size:.73rem;color:var(--dim);font-style:italic}

/* WHY CHINA */
.drivers-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}
.driver-card{background:var(--card);border:1px solid var(--border);padding:1.4rem;position:relative;overflow:hidden;transition:all .28s;cursor:default}
.driver-card:hover{transform:translateY(-3px);box-shadow:0 10px 36px rgba(0,0,0,.45)}
.driver-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.dc-num{font-family:var(--ff-head);font-size:1.4rem;color:var(--dim);margin-bottom:.35rem}
.dc-title{font-family:var(--ff-mono);font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;margin-bottom:.7rem;font-weight:700}
.dc-body{font-size:.875rem;color:var(--muted);line-height:1.65}

/* TIMELINE */
.timeline-wrap{position:relative;padding:2.5rem 0 1rem;overflow-x:auto;min-width:0;-webkit-overflow-scrolling:touch}
.timeline-track{display:flex;position:relative;gap:0;min-width:900px}
.timeline-track::before{content:"";position:absolute;top:50%;left:0;right:0;height:1px;background:linear-gradient(to right,transparent,var(--red-dim) 10%,var(--red-dim) 90%,transparent);transform:translateY(-50%)}
.tl-item{flex:1;display:flex;flex-direction:column;align-items:center;position:relative;cursor:pointer}
.tl-item:hover .tl-node{transform:scale(1.5)}
.tl-item:hover .tl-card{border-color:var(--red-dim);background:var(--card2)}
.tl-node{width:18px;height:18px;border-radius:50%;background:var(--red);border:2px solid var(--black);position:relative;z-index:2;flex-shrink:0;margin:0 auto;transition:transform .22s,box-shadow .22s}
.tl-item:hover .tl-node{box-shadow:0 0 12px var(--red)}
.tl-node-inner{width:7px;height:7px;border-radius:50%;background:var(--white);position:absolute;top:50%;left:50%;transform:translate(-50%,-50%)}
.tl-above,.tl-below{padding:0 .45rem;text-align:center;flex:1;display:flex;flex-direction:column;align-items:center;min-height:140px}
.tl-above{justify-content:flex-end;padding-bottom:1.1rem}
.tl-below{justify-content:flex-start;padding-top:1.1rem}
.tl-year{font-family:var(--ff-head);font-size:1.35rem;color:var(--red);line-height:1;margin-bottom:.22rem}
.tl-title{font-size:.83rem;font-weight:700;color:var(--white);margin-bottom:.35rem}
.tl-card{background:var(--card);border:1px solid var(--border);padding:.7rem;font-size:.75rem;color:var(--muted);line-height:1.5;max-width:155px;transition:all .22s;text-align:left}
.tl-connector{height:40px;display:flex;align-items:center;justify-content:center}
.tl-line{width:1px;height:100%;background:var(--red-dim);margin:0 auto}

/* ANALYSIS */
.analysis-split{display:grid;grid-template-columns:1fr 1fr;gap:2rem}
.force-row{background:var(--card);border:1px solid var(--border);margin-bottom:6px;overflow:hidden;cursor:pointer;transition:border-color .2s,background .2s}
.force-row:hover{border-color:var(--border2);background:var(--card2)}
.force-row.open{border-color:var(--red-dim)}
.force-header{display:grid;grid-template-columns:1fr auto auto;align-items:center;padding:.8rem 1.1rem;gap:.9rem;position:relative}
.force-bar-bg{position:absolute;bottom:0;left:0;right:0;height:2px;background:var(--border)}
.force-fill{height:2px;position:absolute;bottom:0;left:0;transition:width .8s cubic-bezier(.4,0,.2,1)}
.force-name{font-family:var(--ff-mono);font-size:.68rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase}
.force-rating{font-family:var(--ff-mono);font-size:.72rem;font-weight:700}
.force-arrow{font-size:.55rem;color:var(--dim);transition:transform .25s;display:inline-block}
.force-row.open .force-arrow{transform:rotate(180deg)}
.force-body{max-height:0;overflow:hidden;transition:max-height .35s ease,opacity .3s}
.force-body-inner{padding:.1rem 1.1rem .9rem;font-size:.85rem;color:var(--muted);line-height:1.6}
.force-row.open .force-body{max-height:300px}
.pestle-grid{display:grid;grid-template-columns:1fr 1fr;gap:.55rem}
.pestle-item{background:var(--card);border:1px solid var(--border);padding:.85rem .95rem;display:flex;gap:.85rem;align-items:flex-start;cursor:pointer;transition:all .22s}
.pestle-item:hover,.pestle-item.active{background:var(--card2);border-color:var(--border2);transform:scale(1.02)}
.pestle-icon{width:30px;height:30px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--ff-head);font-size:.95rem;color:#fff;flex-shrink:0}
.pestle-lbl{font-family:var(--ff-mono);font-size:.63rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;margin-bottom:.2rem}
.pestle-text{font-size:.78rem;color:var(--muted);line-height:1.5;max-height:0;overflow:hidden;transition:max-height .3s ease,opacity .3s;opacity:0}
.pestle-item.active .pestle-text{max-height:250px;opacity:1}
.pestle-preview{font-size:.78rem;color:var(--dim);font-style:italic;transition:opacity .2s}
.pestle-item.active .pestle-preview{display:none}

/* CHALLENGES */
.challenges-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}
.challenge-col{background:var(--card);border:1px solid var(--border);overflow:hidden}
.challenge-col-hdr{padding:1.15rem 1.2rem .75rem;position:relative;cursor:default}
.challenge-col-hdr::after{content:"";position:absolute;bottom:0;left:1.2rem;right:1.2rem;height:1px;background:var(--border)}
.ch-severity{font-family:var(--ff-mono);font-size:.58rem;letter-spacing:.15em;text-transform:uppercase;margin-bottom:.28rem}
.ch-label{font-family:var(--ff-mono);font-size:.68rem;letter-spacing:.11em;text-transform:uppercase;color:var(--off);margin-bottom:.35rem}
.ch-title{font-size:1.2rem;font-weight:700;color:var(--white)}
.ch-divider{height:2px;width:28px;margin:.55rem 0}
.issue-list{list-style:none;padding:0 1.2rem 1.2rem}
.issue-item{border-bottom:1px solid var(--border);overflow:hidden;cursor:pointer;transition:background .18s}
.issue-item:last-child{border-bottom:none}
.issue-item:hover{background:rgba(255,255,255,.02)}
.issue-header{display:flex;align-items:center;gap:.65rem;padding:.6rem 0}
.issue-dot{width:6px;height:6px;border-radius:50%;flex-shrink:0}
.issue-title{font-size:.85rem;font-weight:700;color:var(--white);flex:1}
.issue-chevron{font-size:.55rem;color:var(--dim);transition:transform .22s;flex-shrink:0}
.issue-item.open .issue-chevron{transform:rotate(180deg)}
.issue-body{max-height:0;overflow:hidden;transition:max-height .3s ease,opacity .3s;opacity:0;padding-left:1.2rem;font-size:.82rem;color:var(--muted);line-height:1.6}
.issue-item.open .issue-body{max-height:300px;opacity:1;padding-bottom:.55rem}

/* SWOT — Flip cards */
.swot-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.swot-flip{perspective:1000px;height:280px;cursor:pointer}
.swot-flip-inner{position:relative;width:100%;height:100%;transition:transform .55s cubic-bezier(.4,0,.2,1);transform-style:preserve-3d}
.swot-flip.flipped .swot-flip-inner{transform:rotateY(180deg)}
.swot-front,.swot-back{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;background:var(--card);border:1px solid var(--border);padding:1.5rem;overflow:hidden}
.swot-back{transform:rotateY(180deg);background:var(--card2)}
.swot-front::before,.swot-back::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.sf-icon{width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--ff-head);font-size:1.4rem;color:#fff;margin-bottom:.9rem}
.sf-lbl{font-family:var(--ff-mono);font-size:.72rem;letter-spacing:.18em;text-transform:uppercase;font-weight:700;margin-bottom:.5rem}
.sf-count{font-size:.82rem;color:var(--muted);margin-bottom:.6rem}
.sf-hint{font-family:var(--ff-mono);font-size:.62rem;color:var(--dim);letter-spacing:.08em;position:absolute;bottom:1rem;right:1rem}
.swot-back-title{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.15em;text-transform:uppercase;font-weight:700;margin-bottom:.8rem}
.sb-points{list-style:none;padding:0}
.sb-points li{font-size:.82rem;color:var(--muted);line-height:1.6;padding:.25rem 0;border-bottom:1px solid var(--border);display:flex;gap:.55rem;align-items:baseline}
.sb-points li:last-child{border-bottom:none}
.sb-bullet{flex-shrink:0;font-size:.45rem;margin-top:5px}
.flip-back-hint{position:absolute;bottom:.8rem;right:1rem;font-family:var(--ff-mono);font-size:.58rem;color:var(--dim);letter-spacing:.06em}

/* TOWS — Tab interface */
.tows-tabs{display:flex;gap:0;margin-bottom:0;border-bottom:1px solid var(--border)}
.tows-tab{font-family:var(--ff-mono);font-size:.68rem;letter-spacing:.1em;text-transform:uppercase;padding:.75rem 1.4rem;cursor:pointer;border-bottom:2px solid transparent;margin-bottom:-1px;transition:all .2s;color:var(--dim);background:none;border-top:none;border-left:none;border-right:none}
.tows-tab:hover{color:var(--white)}
.tows-tab.active{color:var(--white);border-bottom-color:var(--red)}
.tows-panels{background:var(--card);border:1px solid var(--border);border-top:none;padding:1.6rem}
.tows-panel{display:none}
.tows-panel.active{display:grid;grid-template-columns:1fr 1fr 1fr;gap:1.2rem;animation:fadeIn .3s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.tq-card{background:var(--card2);border:1px solid var(--border);padding:1.1rem;position:relative;overflow:hidden;cursor:pointer;transition:all .22s}
.tq-card:hover{transform:translateY(-2px);border-color:var(--border2)}
.tq-card.open{border-color:var(--red-dim)}
.tq-card::before{content:"";position:absolute;top:0;left:0;right:0;height:2px}
.tq-num{font-family:var(--ff-head);font-size:1.2rem;line-height:1;margin-bottom:.3rem}
.tq-title{font-size:.88rem;font-weight:700;color:var(--white);margin-bottom:.3rem}
.tq-body{font-size:.82rem;color:var(--muted);line-height:1.6;max-height:0;overflow:hidden;transition:max-height .35s ease,opacity .3s;opacity:0;margin-top:.4rem;padding-top:.4rem;border-top:1px solid var(--border)}
.tq-card.open .tq-body{max-height:400px;opacity:1}
.tq-hint{font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);margin-top:.5rem;display:flex;align-items:center;gap:.3rem}

/* TOWS context bar */
.tows-context{background:var(--card2);border:1px solid var(--border);margin-bottom:0;display:grid;grid-template-columns:1fr 1fr;gap:0;border-bottom:none}
.tc-half{padding:.85rem 1.2rem}
.tc-half:first-child{border-right:1px solid var(--border)}
.tc-title{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.15em;text-transform:uppercase;font-weight:700;margin-bottom:.3rem}
.tc-items{font-size:.78rem;color:var(--dim);line-height:1.6}

/* FINANCIAL */
.fin-grid{display:grid;grid-template-columns:1.15fr 1fr;gap:2rem;align-items:start}
.chart-wrap{background:var(--card);border:1px solid var(--border);padding:1.4rem}
.chart-title{font-family:var(--ff-mono);font-size:.63rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-bottom:1.1rem}
.bar-chart{display:flex;align-items:flex-end;gap:.45rem;height:195px;padding-bottom:2rem;position:relative;border-bottom:1px solid var(--border)}
.bar-item{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;gap:.35rem;height:100%;position:relative}
.bar-fill{width:100%;background:linear-gradient(to top,var(--red-dim),var(--red));border-radius:2px 2px 0 0;height:0%;transition:height .9s cubic-bezier(.4,0,.2,1);position:relative;cursor:pointer}
.bar-fill:hover{filter:brightness(1.25)}
.bar-fill:hover::after{content:attr(data-tip);position:absolute;top:-2rem;left:50%;transform:translateX(-50%);background:var(--red);color:#fff;font-family:var(--ff-mono);font-size:.6rem;padding:.2rem .5rem;white-space:nowrap;pointer-events:none}
.bar-val{font-family:var(--ff-mono);font-size:.63rem;color:var(--white);position:absolute;top:-1.2rem;left:50%;transform:translateX(-50%);white-space:nowrap}
.bar-yr{font-family:var(--ff-mono);font-size:.58rem;color:var(--muted);position:absolute;bottom:-1.4rem;left:50%;transform:translateX(-50%)}
.margin-row{display:grid;grid-template-columns:88px 1fr 60px;gap:.7rem;align-items:center;font-family:var(--ff-mono);font-size:.73rem;margin-bottom:.55rem}
.margin-label{color:var(--muted)}
.margin-track{height:11px;background:var(--card2);border-radius:2px;overflow:hidden;cursor:pointer;position:relative}
.margin-fill{height:100%;border-radius:2px;width:0%;transition:width .9s cubic-bezier(.4,0,.2,1)}
.margin-track:hover .margin-fill{filter:brightness(1.2)}
.margin-val{text-align:right;font-weight:700}
.fin-kpi-row{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border);margin-top:1.5rem}
.fkpi{background:var(--card);padding:1.15rem;position:relative;overflow:hidden;cursor:default;transition:background .2s}
.fkpi:hover{background:var(--card2)}
.fkpi::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.fkpi-num{font-family:var(--ff-head);font-size:1.9rem;line-height:1;margin-bottom:.25rem}
.fkpi-lbl{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.11em;text-transform:uppercase;color:var(--off);margin-bottom:.22rem}
.fkpi-sub{font-size:.78rem;color:var(--muted)}
.price-row{display:grid;grid-template-columns:115px 1fr 52px;gap:.45rem;align-items:center;margin-bottom:.38rem;font-family:var(--ff-mono);font-size:.68rem}
.price-name{color:var(--off);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.price-track{height:9px;background:var(--card2);border-radius:1px;overflow:hidden}
.price-fill{height:100%;border-radius:1px;width:0%;transition:width .9s ease}

/* RECOMMENDATIONS */
.recs-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem}
.rec-card{background:var(--card);border:1px solid var(--border);padding:1.35rem;position:relative;overflow:hidden;cursor:pointer;transition:all .25s}
.rec-card:hover{transform:translateY(-2px);box-shadow:0 8px 32px rgba(0,0,0,.4)}
.rec-card.active{border-color:var(--red-dim);background:var(--card2)}
.rec-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.rec-hdr{display:flex;align-items:center;gap:.7rem;margin-bottom:.7rem;flex-wrap:wrap}
.rec-n{font-family:var(--ff-head);font-size:1.75rem;line-height:1}
.rec-badges{display:flex;gap:.35rem;flex-wrap:wrap;flex:1;justify-content:flex-end}
.badge{font-family:var(--ff-mono);font-size:.56rem;letter-spacing:.09em;text-transform:uppercase;padding:.22rem .55rem;font-weight:700}
.badge-crit{background:var(--red);color:#fff}.badge-high{background:#7A4D00;color:var(--gold)}.badge-med{background:#0D2A45;color:var(--blue)}
.rec-title{font-size:.98rem;font-weight:700;color:var(--white);margin-bottom:.45rem}
.rec-body{font-size:.85rem;color:var(--muted);line-height:1.65;max-height:0;overflow:hidden;transition:max-height .4s ease,opacity .35s;opacity:0}
.rec-card.active .rec-body{max-height:400px;opacity:1}
.rec-meta{margin-top:.7rem;font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);display:flex;gap:.9rem;flex-wrap:wrap}
.rec-expand-hint{font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);margin-top:.4rem;transition:opacity .2s}
.rec-card.active .rec-expand-hint{display:none}

/* VERDICT */
.verdict-box{background:var(--card);border:1px solid var(--red-dim);padding:2rem;position:relative;overflow:hidden;margin-bottom:2rem}
.verdict-box::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:var(--red)}
.vb-label{font-family:var(--ff-mono);font-size:.63rem;letter-spacing:.2em;text-transform:uppercase;color:var(--red);margin-bottom:.7rem}
.vb-text{font-size:1.05rem;color:var(--white);line-height:1.8;font-style:italic}
.learnings-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:1px;background:var(--border);margin-top:1.2rem}
.learning-item{background:var(--card);padding:1.2rem;cursor:pointer;transition:all .25s;position:relative;overflow:hidden}
.learning-item:hover,.learning-item.active{background:var(--card2)}
.learning-item::before{content:"";position:absolute;top:0;left:0;right:0;height:2px;transition:background .2s}
.li-num{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-family:var(--ff-head);font-size:1rem;color:#fff;margin-bottom:.7rem}
.li-t{font-size:.88rem;font-weight:700;color:var(--white);margin-bottom:.4rem;line-height:1.35}
.li-b{font-size:.8rem;color:var(--muted);line-height:1.6;max-height:0;overflow:hidden;transition:max-height .4s ease,opacity .3s;opacity:0}
.learning-item.active .li-b{max-height:400px;opacity:1}
.li-hint{font-family:var(--ff-mono);font-size:.58rem;color:var(--dim);margin-top:.5rem}
.learning-item.active .li-hint{display:none}

/* CLOSING */
.closing{background:var(--black);padding:5rem 4rem 3rem;text-align:center;border-top:1px solid var(--border)}
.closing-quote{font-family:var(--ff-head);font-size:clamp(1.8rem,3vw,3rem);color:var(--gold);max-width:820px;margin:0 auto 1.5rem;line-height:1.2}
.closing-sub{font-size:.9rem;color:var(--muted);margin-bottom:3rem}
.sources{background:var(--card);border:1px solid var(--border);padding:1.15rem 1.4rem;max-width:820px;margin:0 auto 2rem;text-align:left}
.sources-lbl{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.14em;color:var(--gold);text-transform:uppercase;margin-bottom:.45rem}
.sources-text{font-size:.78rem;color:var(--dim);line-height:1.7}
.footer-bar{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.11em;color:var(--dim);text-align:center;padding-top:1.5rem;border-top:1px solid var(--border)}

/* ══ NEW SECTIONS CSS ══ */
.priority-winner{background:var(--card);border:2px solid var(--red);padding:2rem;position:relative;overflow:hidden;margin-bottom:1.5rem}
.priority-winner::before{content:"";position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(to right,var(--red),var(--gold))}
.pw-badge{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;text-transform:uppercase;color:var(--red);margin-bottom:.5rem;display:flex;align-items:center;gap:.5rem}
.pw-badge::before{content:"★";font-size:.8rem}
.pw-title{font-family:var(--ff-head);font-size:2.2rem;color:var(--white);margin-bottom:.5rem;letter-spacing:.02em}
.pw-sub{font-size:.9rem;color:var(--off);line-height:1.7;max-width:800px}
.priority-options{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border);margin-bottom:1.5rem}
.popt{background:var(--card);padding:1.1rem;cursor:default;transition:background .2s;position:relative;overflow:hidden}
.popt:hover{background:var(--card2)}
.popt.selected{background:rgba(227,30,36,.08);border:1px solid var(--red-dim)}
.popt-icon{font-size:1.5rem;margin-bottom:.5rem}
.popt-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.1em;text-transform:uppercase;color:var(--off);margin-bottom:.3rem}
.popt-status{font-family:var(--ff-mono);font-size:.55rem;letter-spacing:.1em;margin-top:.4rem}
.popt.selected .popt-status{color:var(--red)}
.popt:not(.selected) .popt-status{color:var(--dim)}
.justify-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-bottom:1.5rem}
.justify-card{background:var(--card);border:1px solid var(--border);padding:1.3rem;position:relative;overflow:hidden;cursor:pointer;transition:all .25s}
.justify-card:hover{transform:translateY(-2px);border-color:var(--border2)}
.justify-card.open{border-color:var(--gold-dim);background:var(--card2)}
.justify-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:var(--gold)}
.jc-num{font-family:var(--ff-head);font-size:1.8rem;color:var(--gold);margin-bottom:.3rem;line-height:1}
.jc-title{font-size:.9rem;font-weight:700;color:var(--white);margin-bottom:.3rem}
.jc-hint{font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);margin-top:.3rem}
.justify-card.open .jc-hint{display:none}
.jc-body{font-size:.84rem;color:var(--muted);line-height:1.65;max-height:0;overflow:hidden;transition:max-height .4s ease,opacity .3s;opacity:0}
.justify-card.open .jc-body{max-height:500px;opacity:1}
.longterm-box{background:var(--card2);border:1px solid var(--border);border-left:3px solid var(--gold);padding:1.4rem 1.6rem}
.ltb-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);margin-bottom:.6rem}
.ltb-text{font-size:.92rem;color:var(--off);line-height:1.75;font-style:italic}
.failure-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-bottom:1.5rem}
.fail-card{background:var(--card);border:1px solid var(--border);position:relative;overflow:hidden;cursor:pointer;transition:all .28s}
.fail-card:hover{transform:translateY(-3px);box-shadow:0 12px 40px rgba(0,0,0,.5)}
.fail-card.open{border-color:var(--red-dim);background:var(--card2)}
.fail-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:var(--red)}
.fc-hdr{padding:1.3rem 1.3rem .5rem;display:flex;align-items:center;gap:.8rem}
.fc-rank{font-family:var(--ff-head);font-size:2.5rem;color:var(--red);line-height:1}
.fc-title{font-size:.95rem;font-weight:700;color:var(--white);line-height:1.3}
.fc-body{padding:0 1.3rem 1.3rem;font-size:.84rem;color:var(--muted);line-height:1.65;max-height:0;overflow:hidden;transition:max-height .4s ease,opacity .3s;opacity:0}
.fail-card.open .fc-body{max-height:600px;opacity:1}
.fc-hint{font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);padding:.3rem 1.3rem .8rem}
.fail-card.open .fc-hint{display:none}
.warning-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1.5rem}
.warn-card{background:rgba(227,30,36,.05);border:1px solid rgba(227,30,36,.2);padding:1.1rem 1.3rem;display:flex;gap:1rem;align-items:flex-start}
.warn-icon{color:var(--red);font-size:1.2rem;flex-shrink:0;margin-top:.1rem}
.warn-title{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.1em;text-transform:uppercase;color:var(--red);margin-bottom:.3rem}
.warn-text{font-size:.83rem;color:var(--muted);line-height:1.6}
.prevention-box{background:var(--card);border:1px solid var(--border);border-left:3px solid var(--green);padding:1.4rem 1.6rem}
.prev-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--green);margin-bottom:.9rem}
.prev-items{display:grid;grid-template-columns:repeat(3,1fr);gap:.8rem}
.prev-item{background:var(--card2);border:1px solid var(--border);padding:.9rem 1rem}
.prev-n{font-family:var(--ff-head);font-size:1.4rem;color:var(--green);margin-bottom:.25rem}
.prev-t{font-size:.82rem;font-weight:700;color:var(--white);margin-bottom:.25rem}
.prev-b{font-size:.78rem;color:var(--muted);line-height:1.55}
.leader-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border);margin-bottom:1.5rem}
.leader-card{background:var(--card);padding:1.4rem 1.2rem;position:relative;overflow:hidden;cursor:default;transition:all .28s}
.leader-card:hover{background:var(--card2)}
.leader-card.winner{background:rgba(46,168,74,.06);border:1px solid rgba(46,168,74,.25)}
.leader-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.lc-role{font-family:var(--ff-mono);font-size:.58rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-bottom:.3rem}
.lc-title{font-size:1rem;font-weight:700;color:var(--white);margin-bottom:.6rem}
.lc-focus{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.08em;padding:.3rem .6rem;display:inline-block;margin-bottom:.7rem}
.lc-body{font-size:.82rem;color:var(--muted);line-height:1.6}
.lc-verdict{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.08em;text-transform:uppercase;margin-top:.6rem;padding:.25rem .5rem;display:inline-block}
.winner-badge{position:absolute;top:.7rem;right:.7rem;font-family:var(--ff-mono);font-size:.52rem;letter-spacing:.1em;text-transform:uppercase;background:var(--green);color:#fff;padding:.2rem .5rem}
.decision-banner{background:var(--card);border:1px solid var(--border);border-top:3px solid var(--green);padding:1.5rem;margin-bottom:1.5rem}
.db-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--green);margin-bottom:.5rem}
.db-title{font-size:1.1rem;font-weight:700;color:var(--white);margin-bottom:.6rem}
.db-text{font-size:.88rem;color:var(--muted);line-height:1.7}
.risk-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:.7rem}
.risk-item{background:var(--card2);border:1px solid var(--border);padding:.9rem 1rem;border-left:2px solid var(--red)}
.ri-t{font-size:.85rem;font-weight:700;color:var(--white);margin-bottom:.3rem}
.ri-b{font-size:.78rem;color:var(--muted);line-height:1.55}
.reverse-split{display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin-bottom:1.5rem}
.attack-item{background:var(--card);border:1px solid var(--border);border-left:3px solid var(--amber);margin-bottom:.6rem;cursor:pointer;transition:all .22s;overflow:hidden}
.attack-item:hover,.attack-item.open{border-color:var(--amber);background:var(--card2)}
.ai-hdr{display:flex;align-items:center;gap:.7rem;padding:.85rem 1rem}
.ai-n{font-family:var(--ff-head);font-size:1.2rem;color:var(--amber);line-height:1;flex-shrink:0}
.ai-title{font-size:.88rem;font-weight:700;color:var(--white);flex:1}
.ai-arrow{font-size:.55rem;color:var(--dim);transition:transform .25s;flex-shrink:0}
.attack-item.open .ai-arrow{transform:rotate(180deg)}
.ai-body{font-size:.82rem;color:var(--muted);line-height:1.6;max-height:0;overflow:hidden;transition:max-height .35s ease,opacity .3s;opacity:0;padding:0 1rem}
.attack-item.open .ai-body{max-height:150px;opacity:1;padding-bottom:.9rem}
.defense-item{background:var(--card);border:1px solid var(--border);border-left:3px solid var(--blue);margin-bottom:.6rem;cursor:pointer;transition:all .22s;overflow:hidden}
.defense-item:hover,.defense-item.open{background:var(--card2);border-color:var(--blue)}
.di-hdr{display:flex;align-items:center;gap:.7rem;padding:.85rem 1rem}
.di-n{font-family:var(--ff-head);font-size:1.2rem;color:var(--blue);line-height:1;flex-shrink:0}
.di-title{font-size:.88rem;font-weight:700;color:var(--white);flex:1}
.di-arrow{font-size:.55rem;color:var(--dim);transition:transform .25s}
.defense-item.open .di-arrow{transform:rotate(180deg)}
.di-body{font-size:.82rem;color:var(--muted);line-height:1.6;max-height:0;overflow:hidden;transition:max-height .35s ease,opacity .3s;opacity:0;padding:0 1rem}
.defense-item.open .di-body{max-height:150px;opacity:1;padding-bottom:.9rem}
.exploit-box{background:var(--card2);border:1px solid var(--border);border-top:3px solid var(--amber);padding:1.4rem}
.eb-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--amber);margin-bottom:.9rem}
.exploit-chips{display:flex;flex-wrap:wrap;gap:.5rem}
.exploit-chip{background:rgba(232,160,32,.1);border:1px solid rgba(232,160,32,.25);padding:.35rem .75rem;font-size:.78rem;color:var(--off);font-family:var(--ff-mono);letter-spacing:.05em}
.dilemma-box{background:linear-gradient(135deg,rgba(227,30,36,.06),rgba(0,0,0,0));border:1px solid var(--red-dim);padding:2rem;position:relative;overflow:hidden;margin-bottom:1.5rem}
.dilemma-box::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--red),var(--amber))}
.db2-tag{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.18em;text-transform:uppercase;color:var(--red);margin-bottom:.5rem}
.db2-headline{font-size:1.1rem;font-weight:700;color:var(--white);margin-bottom:.8rem;line-height:1.4}
.db2-text{font-size:.9rem;color:var(--off);line-height:1.75}
.stakeholder-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:1px;background:var(--border);margin-bottom:1.5rem}
.sh-card{background:var(--card);padding:1.1rem .9rem;cursor:pointer;transition:background .2s;text-align:center;position:relative;overflow:hidden}
.sh-card:hover,.sh-card.active{background:var(--card2)}
.sh-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.sh-icon{font-size:1.6rem;margin-bottom:.5rem}
.sh-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.12em;text-transform:uppercase;color:var(--off);margin-bottom:.4rem}
.sh-impact{font-family:var(--ff-mono);font-size:.62rem;margin-bottom:.4rem;font-weight:700}
.sh-body{font-size:.75rem;color:var(--muted);line-height:1.55;max-height:0;overflow:hidden;transition:max-height .4s ease,opacity .3s;opacity:0;text-align:left}
.sh-card.active .sh-body{max-height:500px;opacity:1}
.sh-hint{font-family:var(--ff-mono);font-size:.55rem;color:var(--dim)}
.sh-card.active .sh-hint{display:none}
.response-steps{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-bottom:1.5rem}
.rs-card{background:var(--card);border:1px solid var(--border);padding:1.2rem;position:relative;overflow:hidden}
.rs-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.rs-n{font-family:var(--ff-head);font-size:1.5rem;line-height:1;margin-bottom:.35rem}
.rs-title{font-size:.88rem;font-weight:700;color:var(--white);margin-bottom:.4rem}
.rs-text{font-size:.8rem;color:var(--muted);line-height:1.6}
.values-debate{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.vd-side{background:var(--card);border:1px solid var(--border);padding:1.3rem}
.vd-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.14em;text-transform:uppercase;margin-bottom:.6rem}
.vd-title{font-size:.95rem;font-weight:700;color:var(--white);margin-bottom:.55rem}
.vd-points{list-style:none;padding:0}
.vd-points li{font-size:.83rem;color:var(--muted);padding:.3rem 0;border-bottom:1px solid var(--border);display:flex;gap:.6rem;align-items:baseline;line-height:1.5}
.vd-points li:last-child{border-bottom:none}
.vd-dot{flex-shrink:0;font-size:.45rem;margin-top:5px}
.verdict-final{background:var(--card2);border:1px solid var(--border);border-left:3px solid var(--teal);padding:1.3rem 1.6rem;margin-top:1rem}
.vf-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--teal);margin-bottom:.5rem}
.vf-text{font-size:.9rem;color:var(--off);line-height:1.75;font-style:italic}
/* TOOLTIP */
.tooltip{position:relative}
.tooltip:hover::after{content:attr(data-tooltip);position:absolute;bottom:calc(100% + 6px);left:50%;transform:translateX(-50%);background:var(--card2);border:1px solid var(--border);color:var(--white);font-family:var(--ff-mono);font-size:.65rem;padding:.4rem .75rem;white-space:nowrap;z-index:100;pointer-events:none}

/* REVEAL */
.reveal{opacity:0;transform:translateY(26px);transition:opacity .7s cubic-bezier(.4,0,.2,1),transform .7s cubic-bezier(.4,0,.2,1)}
.reveal.visible{opacity:1;transform:none}

/* RESPONSIVE */
@media(max-width:900px){
  section{padding:3rem 1.5rem}
  .hero-content{padding:2rem 1.5rem 3rem}
  .exec-grid,.fin-kpi-row,.learnings-grid{grid-template-columns:1fr 1fr}
  .market-grid,.analysis-split,.fin-grid,.drivers-grid,.challenges-grid{grid-template-columns:1fr}
  .swot-grid,.recs-grid,.tows-panel.active{grid-template-columns:1fr}
  .hero-stats{grid-template-columns:repeat(2,1fr)}
  .hero-title{font-size:clamp(3.5rem,14vw,6rem)}
}

/* TEAM MEMBERS */
.team-section{position:relative;background:var(--black);padding:0;overflow:hidden}
.team-inner{display:flex;align-items:stretch;min-height:100vh;padding-top:54px}
.team-bg-art{position:absolute;inset:0;z-index:0;pointer-events:none}
.team-bg-art svg{width:100%;height:100%;opacity:.07}
.team-content{position:relative;z-index:2;width:100%;padding:4rem 4rem 5rem}
.team-eyebrow{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.25em;color:var(--red);text-transform:uppercase;margin-bottom:1.5rem;display:flex;align-items:center;gap:.7rem}
.team-eyebrow::before{content:"";display:block;width:36px;height:1.5px;background:var(--red)}
.team-headline{font-family:var(--ff-head);font-size:clamp(3rem,7vw,7.5rem);line-height:.88;letter-spacing:.02em;margin-bottom:1.2rem}
.team-headline .line1{color:var(--white);display:block}
.team-headline .line2{color:var(--red);display:block}
.team-tagline{font-size:.95rem;color:var(--muted);font-style:italic;max-width:480px;line-height:1.75;margin-bottom:3rem;padding-left:1rem;border-left:2px solid var(--red-dim)}
.team-members-wrap{display:grid;grid-template-columns:repeat(5,1fr);gap:1px;background:var(--border);max-width:900px}
.member-card{background:var(--card);padding:1.5rem 1.2rem 1.3rem;position:relative;overflow:hidden;transition:all .3s;cursor:default}
.member-card:hover{background:var(--card2);transform:translateY(-3px);box-shadow:0 12px 40px rgba(0,0,0,.5)}
.member-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px}
.member-avatar{width:52px;height:52px;border-radius:50%;background:var(--card2);border:2px solid var(--border2);display:flex;align-items:center;justify-content:center;font-family:var(--ff-head);font-size:1.5rem;color:var(--red);margin-bottom:.9rem;position:relative;overflow:hidden;transition:all .3s}
.member-card:hover .member-avatar{border-color:var(--red-dim)}
.member-avatar-letter{transition:all .3s}
.member-card:hover .member-avatar-letter{transform:scale(1.15)}
.member-name{font-family:var(--ff-head);font-size:1.45rem;letter-spacing:.04em;color:var(--white);line-height:1;margin-bottom:.3rem}
.member-role{font-family:var(--ff-mono);font-size:.56rem;letter-spacing:.14em;text-transform:uppercase;color:var(--dim);margin-bottom:.6rem}
.member-tagline-text{font-size:.78rem;color:var(--muted);line-height:1.55;font-style:italic}
.team-divider{width:100%;height:1px;background:linear-gradient(to right,var(--red-dim),transparent);margin:3rem 0 2rem}
.team-case-tag{font-family:var(--ff-mono);font-size:.58rem;letter-spacing:.2em;color:var(--dim);text-transform:uppercase}


/* ELON WOBBLE */
.elon-section{background:var(--black);padding:4rem 4rem 3rem;text-align:center;border-top:1px solid var(--border);position:relative;overflow:hidden}
.elon-section::before{content:"";position:absolute;inset:0;background:radial-gradient(ellipse 60% 80% at 50% 50%,rgba(227,30,36,.07),transparent)}
.elon-tag{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.22em;color:var(--red);text-transform:uppercase;margin-bottom:1.5rem}
.elon-quote{font-family:var(--ff-head);font-size:clamp(1.4rem,2.5vw,2.4rem);color:var(--gold);max-width:700px;margin:0 auto 2.5rem;line-height:1.2}
.elon-wobble-wrap{display:inline-block;margin-bottom:1.5rem;position:relative}
.elon-face-img{width:200px;height:200px;object-fit:cover;object-position:center top;border-radius:50%;display:inline-block;transform-origin:50% 70%;animation:wobble-elon 0.55s ease-in-out infinite alternate, float-elon 3s ease-in-out infinite;box-shadow:0 0 0 4px var(--red-dim),0 0 40px rgba(227,30,36,.35);background:white;}
@keyframes wobble-elon{
  0%{transform:rotate(-8deg) scaleX(1) scaleY(1)}
  25%{transform:rotate(6deg) scaleX(1.08) scaleY(.95)}
  50%{transform:rotate(-5deg) scaleX(.95) scaleY(1.07)}
  75%{transform:rotate(7deg) scaleX(1.05) scaleY(.97)}
  100%{transform:rotate(-9deg) scaleX(1) scaleY(1)}
}
@keyframes float-elon{
  0%,100%{transform:translateY(0px)}
  50%{transform:translateY(-14px)}
}
.elon-caption{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.15em;color:var(--dim);text-transform:uppercase;margin-top:.5rem}
.elon-sub{font-size:.85rem;color:var(--muted);font-style:italic;max-width:500px;margin:.8rem auto 0;line-height:1.65}
.elon-stars{color:var(--gold);font-size:1.1rem;letter-spacing:.3rem;margin:1.2rem 0 .4rem}

/* ══ ENHANCEMENT CSS — Quantification, Switching Triggers, Risk Matrix, Governance, Synthesis ══ */

/* Quantified trade-off cost panel */
.tradeoff-cost{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin:1.5rem 0}
.tc-card{background:var(--card);border:1px solid var(--border);padding:1.4rem;position:relative;overflow:hidden;transition:all .25s}
.tc-card:hover{border-color:var(--border2);transform:translateY(-2px)}
.tc-card.give-up{border-left:3px solid var(--red)}
.tc-card.get{border-left:3px solid var(--green)}
.tc-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.18em;text-transform:uppercase;margin-bottom:.6rem;display:flex;align-items:center;gap:.5rem}
.tc-card.give-up .tc-label{color:var(--red)}
.tc-card.get .tc-label{color:var(--green)}
.tc-amount{font-family:var(--ff-head);font-size:2.4rem;line-height:1;letter-spacing:.02em;margin-bottom:.5rem}
.tc-card.give-up .tc-amount{color:var(--red)}
.tc-card.get .tc-amount{color:var(--green)}
.tc-body{font-size:.85rem;color:var(--muted);line-height:1.65}

/* Switching triggers — when to pivot */
.switch-section{background:linear-gradient(135deg,rgba(200,168,75,.04),transparent);border:1px solid var(--border);border-left:3px solid var(--gold);padding:1.5rem 1.6rem;margin-top:1.5rem}
.switch-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--gold);text-transform:uppercase;margin-bottom:1rem;display:flex;align-items:center;gap:.5rem}
.switch-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:.8rem}
.switch-trigger{background:var(--card);border:1px solid var(--border);padding:1rem 1.1rem;position:relative;transition:all .22s;cursor:pointer}
.switch-trigger:hover{border-color:var(--gold-dim);transform:translateY(-2px)}
.switch-trigger::before{content:"";position:absolute;top:0;left:0;bottom:0;width:2px;background:var(--gold);transition:width .25s}
.switch-trigger:hover::before{width:4px}
.switch-metric{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.12em;color:var(--gold);text-transform:uppercase;margin-bottom:.35rem;font-weight:700}
.switch-value{font-family:var(--ff-head);font-size:1.5rem;color:var(--white);line-height:1;margin-bottom:.4rem;letter-spacing:.02em}
.switch-desc{font-size:.78rem;color:var(--muted);line-height:1.55}

/* Risk × Severity matrix */
.risk-matrix-wrap{background:var(--card);border:1px solid var(--border);padding:1.6rem;margin:1.5rem 0;position:relative;overflow:hidden}
.risk-matrix-wrap::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--green),var(--amber),var(--red))}
.matrix-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:1rem;display:flex;align-items:center;gap:.5rem}
.risk-matrix{position:relative;height:340px;background:linear-gradient(to top right,rgba(46,168,74,.05),rgba(232,160,32,.05),rgba(227,30,36,.05));border:1px solid var(--border);overflow:hidden}
.matrix-grid-lines{position:absolute;inset:0;pointer-events:none}
.matrix-grid-lines::before,.matrix-grid-lines::after{content:"";position:absolute;background:var(--border2);opacity:.4}
.matrix-grid-lines::before{left:33.33%;top:0;width:1px;height:100%}
.matrix-grid-lines::after{left:66.66%;top:0;width:1px;height:100%}
.matrix-hgrid::before,.matrix-hgrid::after{content:"";position:absolute;background:var(--border2);opacity:.4;left:0;width:100%;height:1px}
.matrix-hgrid::before{top:33.33%}.matrix-hgrid::after{top:66.66%}
.matrix-axis-x{position:absolute;bottom:-1.6rem;left:0;right:0;display:flex;justify-content:space-between;font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);letter-spacing:.1em;text-transform:uppercase}
.matrix-axis-y{position:absolute;left:-2.5rem;top:0;bottom:0;display:flex;flex-direction:column;justify-content:space-between;font-family:var(--ff-mono);font-size:.6rem;color:var(--dim);letter-spacing:.1em;text-transform:uppercase;writing-mode:vertical-rl;transform:rotate(180deg)}
.matrix-title-x,.matrix-title-y{position:absolute;font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.15em;color:var(--off);text-transform:uppercase;font-weight:700}
.matrix-title-x{bottom:-3rem;left:50%;transform:translateX(-50%)}
.matrix-title-y{left:-3.8rem;top:50%;transform:rotate(-90deg) translateX(50%);transform-origin:right center}
.risk-dot{position:absolute;width:54px;height:54px;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer;transition:all .3s;font-family:var(--ff-head);font-size:1.1rem;font-weight:700;color:#fff;border:2px solid var(--black);transform:translate(-50%,-50%);z-index:2;box-shadow:0 4px 16px rgba(0,0,0,.4)}
.risk-dot:hover{transform:translate(-50%,-50%) scale(1.15);box-shadow:0 6px 24px rgba(0,0,0,.6);z-index:5}
.risk-dot.r1{background:var(--red);left:78%;top:22%}
.risk-dot.r2{background:var(--amber);left:62%;top:38%}
.risk-dot.r3{background:var(--gold);left:45%;top:50%}
.risk-tooltip{position:absolute;background:var(--ink);border:1px solid var(--red-dim);padding:.8rem 1rem;min-width:220px;font-size:.78rem;color:var(--off);line-height:1.5;pointer-events:none;opacity:0;transform:translateY(8px);transition:all .25s;z-index:10;left:calc(100% + 12px);top:50%;margin-top:-30px}
.risk-dot:hover .risk-tooltip{opacity:1;transform:translateY(0)}
.risk-dot.r2 .risk-tooltip,.risk-dot.r3 .risk-tooltip{left:calc(100% + 12px)}
.matrix-legend{display:grid;grid-template-columns:repeat(3,1fr);gap:.8rem;margin-top:1.2rem}
.ml-item{background:var(--card2);border:1px solid var(--border);padding:.85rem 1rem;border-left:3px solid;font-size:.8rem;color:var(--muted);line-height:1.55}
.ml-name{font-family:var(--ff-mono);font-size:.7rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;margin-bottom:.3rem;color:var(--white)}

/* Prevention timeline — when each fix was still possible */
.prev-timeline{margin-top:1.2rem;background:var(--card2);border:1px solid var(--border);padding:1.4rem;border-radius:0;position:relative;overflow:hidden}
.prev-tl-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--amber);text-transform:uppercase;margin-bottom:1.2rem}
.prev-tl-track{position:relative;height:90px;margin:0 1rem}
.prev-tl-line{position:absolute;top:50%;left:0;right:0;height:2px;background:linear-gradient(to right,var(--green) 0%,var(--green) 30%,var(--amber) 30%,var(--amber) 60%,var(--red) 60%,var(--red) 100%);transform:translateY(-50%)}
.prev-tl-marker{position:absolute;top:50%;transform:translate(-50%,-50%);width:16px;height:16px;border-radius:50%;border:3px solid var(--black);cursor:pointer;transition:transform .2s;z-index:2}
.prev-tl-marker:hover{transform:translate(-50%,-50%) scale(1.3)}
.prev-tl-marker.p1{background:var(--green);left:18%}
.prev-tl-marker.p2{background:var(--amber);left:45%}
.prev-tl-marker.p3{background:var(--red);left:75%}
.prev-tl-year{position:absolute;top:calc(50% + 18px);font-family:var(--ff-mono);font-size:.7rem;font-weight:700;letter-spacing:.08em;transform:translateX(-50%);white-space:nowrap}
.prev-tl-year.p1{color:var(--green);left:18%}
.prev-tl-year.p2{color:var(--amber);left:45%}
.prev-tl-year.p3{color:var(--red);left:75%}
.prev-tl-label-top{position:absolute;top:calc(50% - 38px);font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.1em;text-transform:uppercase;transform:translateX(-50%);text-align:center;white-space:nowrap}
.prev-tl-label-top.p1{color:var(--green);left:18%}
.prev-tl-label-top.p2{color:var(--amber);left:45%}
.prev-tl-label-top.p3{color:var(--red);left:75%}

/* Governance mechanism cards */
.gov-section{margin:1.5rem 0 1rem;background:linear-gradient(135deg,rgba(46,168,74,.04),transparent);border:1px solid var(--border);border-left:3px solid var(--green);padding:1.5rem 1.6rem}
.gov-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--green);text-transform:uppercase;margin-bottom:1rem;display:flex;align-items:center;gap:.5rem}
.gov-mech-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem}
.gov-mech{background:var(--card);border:1px solid var(--border);padding:1.1rem 1.2rem;position:relative;transition:all .22s;cursor:pointer}
.gov-mech:hover{border-color:var(--green);transform:translateY(-3px);box-shadow:0 8px 24px rgba(0,0,0,.4)}
.gov-mech-icon{font-size:1.4rem;margin-bottom:.6rem;display:inline-block}
.gov-mech-title{font-size:.88rem;font-weight:700;color:var(--white);margin-bottom:.4rem;line-height:1.3}
.gov-mech-body{font-size:.78rem;color:var(--muted);line-height:1.55}

/* Asymmetry callout */
.asymm-callout{background:linear-gradient(135deg,rgba(227,30,36,.07),rgba(232,160,32,.04));border:1px solid var(--red-dim);padding:1.5rem 1.7rem;margin:1.5rem 0;position:relative;overflow:hidden}
.asymm-callout::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--red),var(--amber))}
.asymm-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:.7rem;display:flex;align-items:center;gap:.5rem}
.asymm-headline{font-family:var(--ff-head);font-size:1.7rem;color:var(--white);line-height:1.15;margin-bottom:.8rem;letter-spacing:.01em}
.asymm-headline .red{color:var(--red)}
.asymm-body{font-size:.92rem;color:var(--off);line-height:1.75;max-width:980px}
.asymm-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:1.2rem}
.asymm-col{background:rgba(9,9,9,.4);border:1px solid var(--border);padding:1.1rem 1.2rem}
.asymm-col-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;margin-bottom:.8rem;font-weight:700}
.asymm-col.attacker .asymm-col-label{color:var(--red)}
.asymm-col.defender .asymm-col-label{color:var(--blue)}
.asymm-list{list-style:none;padding:0}
.asymm-list li{font-size:.82rem;color:var(--muted);line-height:1.6;padding:.35rem 0;border-bottom:1px solid var(--border);display:flex;gap:.55rem;align-items:flex-start}
.asymm-list li:last-child{border-bottom:none}
.asymm-list li::before{content:"●";font-size:.5rem;margin-top:7px;flex-shrink:0}
.asymm-col.attacker .asymm-list li::before{color:var(--red)}
.asymm-col.defender .asymm-list li::before{color:var(--blue)}

/* Defence window clock */
.def-window{margin-top:1.2rem;background:var(--card);border:1px solid var(--border);padding:1.3rem 1.5rem;display:flex;align-items:center;gap:1.5rem;border-left:3px solid var(--amber)}
.def-window-icon{font-size:2.5rem;color:var(--amber);flex-shrink:0}
.def-window-content{flex:1}
.def-window-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.15em;color:var(--amber);text-transform:uppercase;margin-bottom:.35rem;font-weight:700}
.def-window-text{font-size:.88rem;color:var(--off);line-height:1.7}

/* Musk dilemma — additional ethical lens */
.musk-dilemma{margin:1.8rem 0;background:linear-gradient(135deg,rgba(227,30,36,.06),rgba(58,138,205,.04));border:1px solid var(--red-dim);padding:1.8rem;position:relative;overflow:hidden}
.musk-dilemma::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--red),var(--blue))}
.musk-tag{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:.7rem;display:flex;align-items:center;gap:.5rem}
.musk-headline{font-family:var(--ff-head);font-size:1.7rem;color:var(--white);line-height:1.2;margin-bottom:.9rem;letter-spacing:.01em}
.musk-headline .red{color:var(--red)}
.musk-body{font-size:.92rem;color:var(--off);line-height:1.75;max-width:1000px}
.musk-evidence{margin-top:1.2rem;display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}
.musk-ev-card{background:rgba(9,9,9,.5);border:1px solid var(--border);padding:1rem 1.1rem;border-left:3px solid var(--red)}
.musk-ev-date{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.12em;color:var(--red);text-transform:uppercase;margin-bottom:.35rem;font-weight:700}
.musk-ev-title{font-size:.86rem;font-weight:700;color:var(--white);margin-bottom:.35rem;line-height:1.3}
.musk-ev-text{font-size:.78rem;color:var(--muted);line-height:1.55}

/* Values line — clear position */
.values-line{margin:1.5rem 0;background:var(--card);border:1px solid var(--border);overflow:hidden}
.values-line-hdr{padding:1rem 1.4rem;background:var(--card2);border-bottom:1px solid var(--border);font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);font-weight:700;display:flex;align-items:center;gap:.5rem}
.values-line-grid{display:grid;grid-template-columns:1fr 1fr}
.values-line-cell{padding:1.3rem 1.5rem;position:relative}
.values-line-cell:first-child{border-right:1px solid var(--border)}
.vlc-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;font-weight:700;margin-bottom:.6rem}
.vlc-cell.acceptable .vlc-label{color:var(--green)}
.vlc-cell.unacceptable .vlc-label{color:var(--red)}
.values-line-cell.acceptable .vlc-label{color:var(--green)}
.values-line-cell.unacceptable .vlc-label{color:var(--red)}
.vlc-title{font-size:1rem;font-weight:700;color:var(--white);margin-bottom:.5rem}
.vlc-body{font-size:.85rem;color:var(--muted);line-height:1.7}
.vlc-icon{position:absolute;top:1.3rem;right:1.5rem;font-size:1.6rem;opacity:.5}

/* Cross-cutting synthesis */
.synthesis-section{padding:5rem 4rem;background:radial-gradient(ellipse at center,rgba(227,30,36,.08),transparent 70%),var(--ink);border-top:1px solid var(--border);border-bottom:1px solid var(--border);position:relative;overflow:hidden}
.synthesis-bg{position:absolute;inset:0;opacity:.04;pointer-events:none;background-image:radial-gradient(circle at 20% 30%,var(--red) 0%,transparent 40%),radial-gradient(circle at 80% 70%,var(--gold) 0%,transparent 40%)}
.synth-content{position:relative;z-index:2}
.synth-tag{font-family:var(--ff-mono);font-size:.65rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:.7rem;display:flex;align-items:center;gap:.5rem}
.synth-tag::before{content:"";display:block;width:14px;height:1px;background:var(--red)}
.synth-title{font-family:var(--ff-head);font-size:clamp(2rem,3.8vw,3.4rem);line-height:1.05;letter-spacing:.02em;margin-bottom:1rem;max-width:1100px}
.synth-title .red{color:var(--red)}
.synth-lead{color:var(--muted);font-size:1rem;font-style:italic;max-width:900px;margin-bottom:2.5rem;line-height:1.75}

/* Synthesis flow diagram */
.synth-flow{display:grid;grid-template-columns:repeat(5,1fr);gap:0;background:var(--card);border:1px solid var(--border);margin-bottom:2rem;position:relative;overflow:hidden}
.synth-flow::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--red),var(--amber),var(--gold),var(--blue),var(--teal))}
.sf-node{padding:1.4rem 1.2rem;border-right:1px solid var(--border);position:relative;cursor:pointer;transition:background .25s}
.sf-node:last-child{border-right:none}
.sf-node:hover{background:var(--card2)}
.sf-node.active{background:rgba(227,30,36,.06)}
.sf-num{font-family:var(--ff-head);font-size:1.6rem;line-height:1;margin-bottom:.4rem}
.sf-node.n1 .sf-num{color:var(--red)}
.sf-node.n2 .sf-num{color:var(--amber)}
.sf-node.n3 .sf-num{color:var(--gold)}
.sf-node.n4 .sf-num{color:var(--blue)}
.sf-node.n5 .sf-num{color:var(--teal)}
.sf-label{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.12em;text-transform:uppercase;color:var(--off);margin-bottom:.45rem;font-weight:700}
.sf-title{font-size:.85rem;font-weight:700;color:var(--white);margin-bottom:.35rem;line-height:1.3}
.sf-body{font-size:.74rem;color:var(--muted);line-height:1.55}
.sf-arrow{position:absolute;right:-8px;top:50%;transform:translateY(-50%);font-size:1rem;color:var(--red-dim);z-index:2;background:var(--card);padding:0 2px}
.sf-node:last-child .sf-arrow{display:none}

/* Synthesis interaction map */
.interaction-map{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:1rem}
.im-card{background:var(--card);border:1px solid var(--border);padding:1.3rem 1.4rem;position:relative;overflow:hidden}
.im-card::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--red),var(--blue))}
.im-conn{font-family:var(--ff-mono);font-size:.6rem;letter-spacing:.12em;text-transform:uppercase;color:var(--red);margin-bottom:.55rem;font-weight:700;display:flex;align-items:center;gap:.4rem;flex-wrap:wrap}
.im-conn .arrow{color:var(--gold)}
.im-text{font-size:.85rem;color:var(--off);line-height:1.7}
.im-text strong{color:var(--white);font-weight:700}

/* Synthesis verdict */
.synth-verdict{margin-top:2rem;background:var(--card);border:1px solid var(--red-dim);padding:1.8rem 2rem;position:relative;overflow:hidden}
.synth-verdict::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right,var(--red),var(--gold))}
.sv-label{font-family:var(--ff-mono);font-size:.62rem;letter-spacing:.2em;color:var(--red);text-transform:uppercase;margin-bottom:.7rem}
.sv-text{font-size:1rem;color:var(--white);line-height:1.85;font-style:italic;max-width:1100px}

/* Risk dot pulse animation */
@keyframes risk-pulse{0%,100%{box-shadow:0 4px 16px rgba(0,0,0,.4)}50%{box-shadow:0 4px 24px rgba(227,30,36,.4),0 0 0 8px rgba(227,30,36,.08)}}
.risk-dot.r1{animation:risk-pulse 3s ease-in-out infinite}

/* Responsive */
@media(max-width:960px){
  .tradeoff-cost,.switch-grid,.gov-mech-grid,.musk-evidence,.interaction-map,.synth-flow,.values-line-grid,.asymm-grid{grid-template-columns:1fr}
  .synth-flow .sf-node{border-right:none;border-bottom:1px solid var(--border)}
  .sf-arrow{display:none!important}
  .matrix-axis-y{display:none}
  .values-line-cell:first-child{border-right:none;border-bottom:1px solid var(--border)}
  .synthesis-section{padding:3rem 1.5rem}
}
</style>
</head>
<body>

<div id="progress-bar"></div>

<nav id="main-nav">
  <div class="nav-logo">TESLA <span>×</span> CHINA</div>
  <ul class="nav-links">
    <li><a href="#summary">Summary</a></li>
    <li><a href="#market">Market</a></li>
    <li><a href="#why">Entry</a></li>
    <li><a href="#timeline">Timeline</a></li>
    <li><a href="#analysis">Analysis</a></li>
    <li><a href="#challenges">Challenges</a></li>
    <li><a href="#swot">SWOT</a></li>
    <li><a href="#tows">TOWS</a></li>
    <li><a href="#financial">Financials</a></li>
    <li><a href="#recs">Recs</a></li>
    <li><a href="#verdict">Verdict</a></li>
    <li><a href="#tradeoff">Trade-Off</a></li>
    <li><a href="#failure">Failure</a></li>
    <li><a href="#leadership">Leadership</a></li>
    <li><a href="#reverse">Counter</a></li>
    <li><a href="#ethics">Ethics</a></li>
    <li><a href="#synthesis" style="color:var(--gold)">Synthesis</a></li>
  </ul>
  <div class="nav-tag">TEAM TESLA · GROUP 5</div>
</nav>


<!-- TEAM TESLA — MEMBERS INTRO -->
<div class="team-section" id="team">
  <div class="team-bg-art">
    <svg viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <radialGradient id="tg1" cx="20%" cy="50%" r="60%">
          <stop offset="0%" stop-color="#E31E24" stop-opacity=".35"/>
          <stop offset="100%" stop-color="transparent"/>
        </radialGradient>
      </defs>
      <rect width="1440" height="900" fill="url(#tg1)"/>
      <line x1="0" y1="900" x2="1440" y2="0" stroke="#E31E24" stroke-width=".5" opacity=".4"/>
      <line x1="0" y1="450" x2="1440" y2="450" stroke="#E31E24" stroke-width=".3" opacity=".25"/>
      <text x="900" y="820" font-family="Bebas Neue" font-size="320" fill="#E31E24" opacity=".04" letter-spacing="4">T</text>
    </svg>
  </div>
  <div class="team-content">
    <div class="team-eyebrow">Presented By</div>
    <h1 class="team-headline">
      <span class="line1">TEAM</span>
      <span class="line2">TESLA</span>
    </h1>

    <div class="team-members-wrap">
      <div class="member-card" style="--mc:var(--red)">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--red)"></div>
        <div class="member-avatar" style="background:rgba(227,30,36,.1)">
          <span class="member-avatar-letter" style="color:var(--red)">S</span>
        </div>
        <div class="member-name">SHAUN</div>
      </div>
      <div class="member-card" style="--mc:var(--gold)">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--gold)"></div>
        <div class="member-avatar" style="background:rgba(200,168,75,.1)">
          <span class="member-avatar-letter" style="color:var(--gold)">H</span>
        </div>
        <div class="member-name">HRIDAY</div>
      </div>
      <div class="member-card" style="--mc:var(--blue)">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--blue)"></div>
        <div class="member-avatar" style="background:rgba(58,138,205,.1)">
          <span class="member-avatar-letter" style="color:var(--blue)">K</span>
        </div>
        <div class="member-name">KRISTHIHA</div>
      </div>
      <div class="member-card" style="--mc:var(--amber)">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--amber)"></div>
        <div class="member-avatar" style="background:rgba(232,160,32,.1)">
          <span class="member-avatar-letter" style="color:var(--amber)">R</span>
        </div>
        <div class="member-name">RAHUL</div>
      </div>
      <div class="member-card" style="--mc:var(--teal)">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--teal)"></div>
        <div class="member-avatar" style="background:rgba(32,168,160,.1)">
          <span class="member-avatar-letter" style="color:var(--teal)">S</span>
        </div>
        <div class="member-name">SAMIP</div>
      </div>
    </div>

    <div class="team-divider"></div>
    <div class="team-case-tag">GROUP 5 &nbsp;·&nbsp; TEAM TESLA &nbsp;·&nbsp; TESLA IN CHINA — STRATEGIC CASE ANALYSIS</div>
  </div>
</div>

<!-- HERO — full-bleed image background -->
<div class="hero" id="hero">
  <div class="hero-bg">
    <img src="data:image/jpeg;base64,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" alt="Tesla Model 3">
  </div>
  <div class="hero-overlay-l"></div>
  <div class="hero-overlay-b"></div>
  <div class="hero-overlay-t"></div>
  <div class="hero-content">
    <div class="hero-badge">TEAM TESLA · GROUP 5 · STRATEGIC CASE ANALYSIS</div>
    <h1 class="hero-title">
      <span class="wh">TESLA</span>
      <span class="rd">IN CHINA</span>
    </h1>
    <p class="hero-sub">Cross-Border Expansion & Strategic Operations Analysis — A consulting-style case study examining how Tesla built the world's most productive EV factory and what global managers must learn from it.</p>
    <div class="hero-ctas">
      <a href="#summary" class="btn btn-red">↓ Explore the Case</a>
      <a href="#tows" class="btn btn-outline">View TOWS Matrix</a>
      <a href="#swot" class="btn btn-outline">Interactive SWOT</a>
    </div>
    <div class="hero-stats">
      <div class="stat-item"><div class="stat-num" style="color:var(--white)">947K</div><div class="stat-label">Peak Deliveries</div><div class="stat-sub">2023</div></div>
      <div class="stat-item"><div class="stat-num" style="color:var(--white)">51%</div><div class="stat-label">Global Output</div><div class="stat-sub">Giga Shanghai</div></div>
      <div class="stat-item"><div class="stat-num" style="color:var(--red)">13.6%</div><div class="stat-label">Auto Margin</div><div class="stat-sub">Q3 2024 ↓ from 28%</div></div>
      <div class="stat-item"><div class="stat-num" style="color:var(--red)">4M+</div><div class="stat-label">Cumulative Units</div><div class="stat-sub">Dec 2025</div></div>
    </div>
    <div class="scroll-hint">Scroll to explore</div>
  </div>
</div>

<!-- 01 EXEC SUMMARY -->
<section id="summary">
  <div class="section-tag reveal">00 · Executive Summary</div>
  <h2 class="section-title reveal">China Was Tesla's Greatest Growth Engine <span class="red">— And Its Emerging Strategic Dependency</span></h2>
  <p class="section-lead reveal">Giga Shanghai delivered operational supremacy — but structural concentration risk now defines Tesla's most critical strategic challenge.</p>
  <div class="exec-grid reveal" id="exec-grid"></div>
  <div class="insight-bar reveal">
    <div class="ib-label">Key Insight</div>
    <div class="ib-divider"></div>
    <div class="ib-text">"Giga Shanghai transformed Tesla from a premium import brand into a global manufacturing powerhouse — but created an irreversible dependency on a market it cannot fully control."</div>
  </div>
</section>

<!-- 02 MARKET CONTEXT -->
<section id="market">
  <div class="section-tag reveal">01 · Market Context</div>
  <h2 class="section-title reveal">China Became the Unavoidable <span class="red">Epicenter of the EV Revolution</span></h2>
  <p class="section-lead reveal">China's EV market isn't just large — it's structurally dominant, government-backed, and innovation-driven. Non-participation was not an option.</p>
  <div class="market-grid reveal">
    <div class="mkt-data" id="mkt-data"></div>
    <div class="comp-table">
      <div class="comp-hdr">Competitive Landscape — China EV Players</div>
      <div id="comp-rows"></div>
    </div>
  </div>
</section>

<!-- 03 WHY CHINA -->
<section id="why">
  <div class="section-tag reveal">02 · Strategic Rationale</div>
  <h2 class="section-title reveal">China Entry Was Not Optional — <span class="red">It Was Existential</span></h2>
  <p class="section-lead reveal">Tesla faced a binary choice: manufacture locally or cede the world's largest EV market to domestic rivals. Every strategic vector pointed the same direction.</p>
  <div class="drivers-grid reveal" id="drivers-grid"></div>
</section>

<!-- 04 TIMELINE -->
<section id="timeline">
  <div class="section-tag reveal">03 · Strategic Timeline</div>
  <h2 class="section-title reveal">From Impossible Import Prices <span class="red">To 4 Million Units: A Decade of Transformation</span></h2>
  <div class="timeline-wrap reveal">
    <div class="timeline-track" id="timeline-track"></div>
  </div>
  <p style="text-align:center;font-style:italic;font-size:.85rem;color:var(--gold);margin-top:1.5rem" class="reveal">"No foreign company has ever built and scaled an automotive operation in China as fast — or with as much structural dependency."</p>
</section>

<!-- 05 ANALYSIS -->
<section id="analysis">
  <div class="section-tag reveal">04 · Strategic Analysis</div>
  <h2 class="section-title reveal">Operational Dominance Did Not <span class="red">Eliminate Competitive Vulnerability</span></h2>
  <p class="section-lead reveal">Click each force to expand. Click each PESTLE factor to reveal the full analysis.</p>
  <div class="analysis-split reveal">
    <div>
      <div class="section-tag" style="margin-bottom:.75rem;font-size:.6rem">Porter's Five Forces — click to expand</div>
      <div id="forces-list"></div>
    </div>
    <div>
      <div class="section-tag" style="margin-bottom:.75rem;font-size:.6rem">PESTLE — click factors to reveal</div>
      <div class="pestle-grid" id="pestle-grid"></div>
    </div>
  </div>
</section>

<!-- 06 CHALLENGES -->
<section id="challenges">
  <div class="section-tag reveal">05 · Core Challenges</div>
  <h2 class="section-title reveal">Three Structural Pressure Points <span class="red">Defining Tesla's China Position</span></h2>
  <p class="section-lead reveal">Click any issue to expand the full analysis.</p>
  <div class="challenges-grid reveal" id="challenges-grid"></div>
</section>

<!-- 07 SWOT — Flip Cards -->
<section id="swot">
  <div class="section-tag reveal">06 · SWOT Analysis</div>
  <h2 class="section-title reveal">Giga Shanghai Created Formidable Strengths <span class="red">But Simultaneously Forged Structural Vulnerabilities</span></h2>
  <p class="section-lead reveal">Click each quadrant card to flip it over and reveal the strategic points.</p>
  <div class="swot-grid reveal" id="swot-grid"></div>
</section>

<!-- 08 TOWS — Tabbed + Click to reveal -->
<section id="tows">
  <div class="section-tag reveal">07 · TOWS Matrix</div>
  <h2 class="section-title reveal">From SWOT to Strategy: <span class="red">Four Action Pathways</span></h2>
  <p class="section-lead reveal">Select a strategic pathway below. Click each strategy card to read the full consulting recommendation.</p>
  <div class="tows-context reveal">
    <div class="tc-half"><div class="tc-title" style="color:var(--green)">Internal Strengths</div><div class="tc-items">Data cert · Giga output · FSD moat · Brand equity · Energy ecosystem</div></div>
    <div class="tc-half"><div class="tc-title" style="color:var(--red)">Internal Weaknesses</div><div class="tc-items">Margin erosion · No JV cover · Localization gaps · Single factory risk</div></div>
  </div>
  <div class="tows-tabs reveal" id="tows-tabs"></div>
  <div class="tows-panels reveal" id="tows-panels"></div>
</section>

<!-- 09 FINANCIAL -->
<section id="financial">
  <div class="section-tag reveal">08 · Financial & Operational Impact</div>
  <h2 class="section-title reveal">China Delivered Volume. The Price War <span class="red">Eroded the Margin That Made It Profitable.</span></h2>
  <div class="fin-grid reveal">
    <div>
      <div class="chart-wrap">
        <div class="chart-title">Giga Shanghai Annual Deliveries (000 Units)</div>
        <div class="bar-chart" id="delivery-chart"></div>
      </div>
    </div>
    <div>
      <div class="chart-wrap" style="margin-bottom:1rem">
        <div class="chart-title">Gross Auto Margin Compression</div>
        <div id="margin-chart"></div>
        <div style="margin-top:1rem;font-family:var(--ff-mono);font-size:.82rem;color:var(--red);font-weight:700">▼ 14.4 percentage points in 24 months</div>
      </div>
      <div class="chart-wrap">
        <div class="chart-title">China EV Pricing — Tesla vs Rivals (¥, 000)</div>
        <div id="price-bars"></div>
      </div>
    </div>
  </div>
  <div class="fin-kpi-row reveal" id="fin-kpis"></div>
</section>

<!-- 10 RECOMMENDATIONS — Click to expand -->
<section id="recs">
  <div class="section-tag reveal">09 · Strategic Recommendations</div>
  <h2 class="section-title reveal">Six Consulting Recommendations <span class="red">Prioritized by Impact × Feasibility</span></h2>
  <p class="section-lead reveal">Click each recommendation to read the full strategic rationale.</p>
  <div class="recs-grid reveal" id="recs-grid"></div>
</section>

<!-- 11 VERDICT — Click to reveal learnings -->
<section id="verdict">
  <div class="section-tag reveal">10 · Final Verdict & Key Learnings</div>
  <h2 class="section-title reveal">Verdict: Operational Master Class. <span class="red">Strategic Warning Sign for Global Managers.</span></h2>
  <div class="verdict-box reveal">
    <div class="vb-label">Consulting Verdict</div>
    <div class="vb-text">Tesla's China strategy is a qualified success: extraordinary operational execution that delivered manufacturing leadership, but insufficient strategic depth to convert factory dominance into market control. The structural dependency created — 51% of global output in one jurisdiction, under a government that backs its rivals — is the defining strategic vulnerability of the next decade.</div>
  </div>
  <div class="section-tag reveal" style="margin-bottom:.8rem">Key Learnings — Click each to expand</div>
  <div class="learnings-grid reveal" id="learnings-grid"></div>
</section>

<!-- 12 EXECUTIVE TRADE-OFF -->
<section id="tradeoff">
  <div class="section-tag reveal">11 · Executive Trade-Off Decision</div>
  <h2 class="section-title reveal">First 24 Months: <span class="red">One Priority Only</span></h2>
  <p class="section-lead reveal">With limited resources and competing agendas, Tesla's China entry required a single overriding strategic objective. Our recommendation: <strong style="color:var(--gold)">Market Share Growth</strong> — here is why.</p>

  <div class="priority-options reveal">
    <div class="popt selected"><div class="popt-icon">📈</div><div class="popt-label">Market Share Growth</div><div class="popt-status">★ SELECTED</div></div>
    <div class="popt"><div class="popt-icon">💰</div><div class="popt-label">Profitability</div><div class="popt-status">Deferred — Year 3+</div></div>
    <div class="popt"><div class="popt-icon">🏭</div><div class="popt-label">Supply Chain Expansion</div><div class="popt-status">Supporting role only</div></div>
    <div class="popt"><div class="popt-icon">🌐</div><div class="popt-label">Localization</div><div class="popt-status">Embedded, not primary</div></div>
    <div class="popt"><div class="popt-icon">🧲</div><div class="popt-label">Customer Acquisition</div><div class="popt-status">Consequence of share</div></div>
    <div class="popt"><div class="popt-icon">🏷️</div><div class="popt-label">Brand Building</div><div class="popt-status">Already established</div></div>
    <div class="popt"><div class="popt-icon">⚡</div><div class="popt-label">Tech Investment</div><div class="popt-status">Ongoing, not primary</div></div>
    <div class="popt"><div class="popt-icon">🏛️</div><div class="popt-label">Regulatory Relations</div><div class="popt-status">Prerequisite, not goal</div></div>
  </div>

  <div class="priority-winner reveal">
    <div class="pw-badge">Recommended Priority — First 24 Months</div>
    <div class="pw-title">MARKET SHARE GROWTH</div>
    <div class="pw-sub">China's EV market was in hypergrowth — early market share leadership compounds over time through network effects, brand recognition, and service infrastructure density. Tesla had a narrow window to establish dominance before BYD, NIO, and Li Auto closed the technology and quality gaps. Profitability could wait; the market position clock could not be paused.</div>
  </div>

  <div class="justify-grid reveal">
    <div class="justify-card" onclick="this.classList.toggle('open')">
      <div class="jc-num">01</div>
      <div class="jc-title">Why Market Share Beats Profitability in Year 1–2</div>
      <div class="jc-hint">▼ Click to expand</div>
      <div class="jc-body">In a high-growth emerging market, early share compounds. Every 1% of market share captured in 2019–2021 locked in customers who would then refer others, build the Supercharger utilisation case, and create the social proof that a $50,000 EV was viable in China. Profitability follows volume — not the other way around. Attempting to protect margins in Year 1 would have required pricing that excluded the mass-premium segment, handing BYD permanent occupancy of the middle market.</div>
    </div>
    <div class="justify-card" onclick="this.classList.toggle('open')">
      <div class="jc-num">02</div>
      <div class="jc-title">Market Share Unlocks All Other Objectives</div>
      <div class="jc-hint">▼ Click to expand</div>
      <div class="jc-body">High market share creates the data flywheel (FSD training miles), the supplier negotiating leverage (Giga Shanghai local content), the regulatory goodwill (government prefers winners), and the brand association (China consumers equate market leadership with product quality). Every other strategic objective — localisation, supply chain depth, tech investment — is made easier and cheaper by having a large, visible, growing customer base. Market share is the enabler, not a trade-off against other goals.</div>
    </div>
    <div class="justify-card" onclick="this.classList.toggle('open')">
      <div class="jc-num">03</div>
      <div class="jc-title">Long-Term Defence: Why Share Must Be Built Early</div>
      <div class="jc-hint">▼ Click to expand</div>
      <div class="jc-body">By 2023, BYD had overtaken Tesla globally. Had Tesla deprioritised share growth in favour of margin protection in 2020–2021, it would have entered the BYD price war from a position of weakness — fewer customers, fewer service touchpoints, less local supply chain integration. The aggressive pricing that later destroyed margins was necessary precisely because market share had not been consolidated fast enough. The lesson is not that share growth was wrong — it is that Tesla did not pursue it aggressively enough early enough.</div>
    </div>
  </div>

  <div class="longterm-box reveal">
    <div class="ltb-label">Long-Term Business Perspective</div>
    <div class="ltb-text">"A company that prioritises profitability in Year 1 of an emerging market entry is optimising for the wrong time horizon. The only durable competitive advantage in a market growing at 40% per year is installed base — and installed base is bought with market share, not margin. Tesla should have been willing to operate at breakeven or slight loss in 2020–2021 to establish a share position that could not be challenged without a decade of competitor investment."</div>
  </div>

  <!-- ENHANCEMENT: Quantified cost of the trade-off -->
  <div class="section-tag reveal" style="margin-top:2rem;margin-bottom:.8rem">What This Trade-Off Actually Costs (and Pays Back)</div>
  <div class="tradeoff-cost reveal">
    <div class="tc-card give-up">
      <div class="tc-label">What Tesla Gives Up · 2020–2022</div>
      <div class="tc-amount">~$1.2B</div>
      <div class="tc-body">Estimated foregone near-term profit from operating Giga Shanghai at breakeven-to-marginal-loss instead of premium pricing. Assumes 4–6 percentage points of margin sacrificed across roughly 1.2 million units delivered in 2020–2022 to defend price points that drive volume. This is the genuine cost of the choice — not a footnote.</div>
    </div>
    <div class="tc-card get">
      <div class="tc-label">What Tesla Gains · By 2024</div>
      <div class="tc-amount">~$8–11B</div>
      <div class="tc-body">Estimated installed-base value created by 2024: ~2.1M Chinese owners locked into the Supercharger ecosystem, FSD training data flywheel, brand defensibility, and Shanghai supplier negotiating leverage. Even at conservative customer lifetime value assumptions, the share-first choice generates 7–9x return on the foregone Year 1 margin within four years.</div>
    </div>
  </div>

  <!-- ENHANCEMENT: Switching triggers — when to pivot -->
  <div class="switch-section reveal">
    <div class="switch-label">⟳ Switching Triggers — When Tesla Should Pivot from Share to Profitability</div>
    <p style="font-size:.88rem;color:var(--off);line-height:1.65;margin-bottom:.5rem">A priority is only useful if the organisation knows when to switch off it. We define three explicit, measurable triggers — any one of which signals that the share-first phase has done its job and profitability optimisation must take over.</p>
    <div class="switch-grid">
      <div class="switch-trigger">
        <div class="switch-metric">Trigger 01 · Market Position</div>
        <div class="switch-value">≥ 15%</div>
        <div class="switch-desc">When Tesla holds 15% or more of the China premium EV segment for two consecutive quarters, share consolidation is complete enough that further share gains cost more than they return. Switch focus to margin recovery.</div>
      </div>
      <div class="switch-trigger">
        <div class="switch-metric">Trigger 02 · Factory Utilisation</div>
        <div class="switch-value">≥ 85%</div>
        <div class="switch-desc">When Giga Shanghai sustained capacity utilisation hits 85% for three consecutive quarters, the cost-per-unit advantage from scale is maximised. Additional volume now compromises quality rather than improving economics. Switch to pricing discipline.</div>
      </div>
      <div class="switch-trigger">
        <div class="switch-metric">Trigger 03 · Local Content</div>
        <div class="switch-value">≥ 90%</div>
        <div class="switch-desc">When local supply chain content exceeds 90% of bill-of-materials, the operational dependencies that share-first protected are secured. Tesla can defend share without further price cuts, and margin optimisation becomes the binding strategic question.</div>
      </div>
    </div>
  </div>
</section>

<!-- 13 FAILURE SCENARIO -->
<section id="failure">
  <div class="section-tag reveal">12 · Failure Scenario Analysis</div>
  <h2 class="section-title reveal">If Tesla's China Expansion <span class="red">Failed Within 3 Years</span></h2>
  <p class="section-lead reveal">Assume Giga Shanghai was shut down or divested by 2025. Click each failure reason to read the full analysis.</p>

  <div class="failure-grid reveal">
    <div class="fail-card" onclick="this.classList.toggle('open')">
      <div class="fc-hdr"><div class="fc-rank">#1</div><div class="fc-title">Geopolitical Decoupling & Forced Exit</div></div>
      <div class="fc-hint">▼ Click to read full analysis</div>
      <div class="fc-body">The most plausible failure mode: escalating US–China tensions (Taiwan conflict, sanctions, technology controls) forcing Tesla to divest or shut down Giga Shanghai under government pressure from either Washington or Beijing. Tesla's 100% ownership structure — no Chinese JV partner — meant there was no local political buffer. If China classified Tesla as a strategic security risk, or the US government prohibited American companies from operating advanced manufacturing in China, Tesla would have faced forced exit with no partners to negotiate on its behalf. The 51% output concentration meant this would instantly halve global production capacity.</div>
    </div>
    <div class="fail-card" onclick="this.classList.toggle('open')">
      <div class="fc-hdr"><div class="fc-rank">#2</div><div class="fc-title">Margin Collapse Leading to Unsustainable Operations</div></div>
      <div class="fc-hint">▼ Click to read full analysis</div>
      <div class="fc-body">Tesla's gross auto margin fell from 28% in 2022 to 13.6% by Q3 2024 — a 14-point collapse in 24 months. If BYD and local competitors had continued aggressive pricing into 2025 with further government EV subsidy support, Tesla could have been forced below breakeven on Chinese-market vehicles. At that point, Giga Shanghai becomes a cash drain rather than a profit engine. Continuing to operate would destroy shareholder value; exiting would eliminate half of global supply. This was not a theoretical risk — the trajectory was already in motion. Management underestimated the structural cost advantage Chinese OEMs would develop through vertical integration of batteries, chips, and software.</div>
    </div>
    <div class="fail-card" onclick="this.classList.toggle('open')">
      <div class="fc-hdr"><div class="fc-rank">#3</div><div class="fc-title">Data Security Regulation & Operational Shutdown</div></div>
      <div class="fc-hint">▼ Click to read full analysis</div>
      <div class="fc-body">China's 2021 data security laws and 2022 restrictions on Tesla vehicles near military facilities revealed a fundamental tension: Tesla's core product is a data-collecting computer on wheels. Chinese regulators have the legal authority to prohibit Tesla from collecting, storing, or transmitting the camera and sensor data that powers FSD development. A strict enforcement of these rules would have crippled Tesla's FSD training pipeline in China, destroyed the core value proposition versus local competitors, and potentially resulted in product bans in government and military-adjacent zones covering hundreds of millions of customers. Tesla navigated this narrowly — but a less cooperative regulatory environment would have been fatal.</div>
    </div>
  </div>

  <!-- ENHANCEMENT: Risk × Severity prioritisation matrix -->
  <div class="risk-matrix-wrap reveal">
    <div class="matrix-label">▣ Risk Prioritisation Matrix — Not All Three Failures Are Equally Likely</div>
    <p style="font-size:.85rem;color:var(--off);line-height:1.65;margin-bottom:1.2rem;max-width:900px">The three failure scenarios above are <strong style="color:var(--white)">not equally probable, nor equally catastrophic</strong>. Plotting them against likelihood and severity reveals which deserved the most pre-emptive management attention.</p>
    <div style="display:grid;grid-template-columns:1fr;gap:1rem;margin-top:2rem;padding:0 4rem">
      <div class="risk-matrix">
        <div class="matrix-grid-lines matrix-hgrid"></div>
        <div class="risk-dot r1">#1
          <div class="risk-tooltip"><strong style="color:var(--red)">Geopolitical Decoupling</strong><br>Most severe (full halt of 51% global output) but lowest predictable probability. Required management's most expensive hedging — and got the least.</div>
        </div>
        <div class="risk-dot r2">#2
          <div class="risk-tooltip"><strong style="color:var(--amber)">Margin Collapse</strong><br>The most foreseeable failure. BYD's trajectory was visible from 2020. Management saw the data and chose to compete on price anyway.</div>
        </div>
        <div class="risk-dot r3">#3
          <div class="risk-tooltip"><strong style="color:var(--gold)">Data Sovereignty</strong><br>Moderate probability, severe but contained impact. Tesla navigated this — but only because Beijing chose cooperation over confrontation.</div>
        </div>
        <div class="matrix-axis-x"><span>Low</span><span>Medium</span><span>High</span></div>
        <div class="matrix-title-x">Probability →</div>
        <div class="matrix-title-y">Severity →</div>
      </div>
    </div>
    <div class="matrix-legend">
      <div class="ml-item" style="border-left-color:var(--red)"><div class="ml-name" style="color:var(--red)">#1 Geopolitical · High Severity / Low Probability</div>The classic black swan: catastrophic if it happens, hard to predict when. Required board-level scenario planning that Tesla did not perform.</div>
      <div class="ml-item" style="border-left-color:var(--amber)"><div class="ml-name" style="color:var(--amber)">#2 Margin Collapse · High Severity / High Probability</div>The failure Tesla saw coming and walked into. BYD's cost advantage was a public fact by 2021. Management's pricing response made it worse.</div>
      <div class="ml-item" style="border-left-color:var(--gold)"><div class="ml-name" style="color:var(--gold)">#3 Data Sovereignty · Medium Severity / Medium Probability</div>Survived through regulatory diplomacy rather than design. A different administration in Beijing would have made this fatal.</div>
    </div>
  </div>

  <div class="section-tag reveal" style="margin-bottom:.8rem">⚠ Key Warning Signs Management May Have Ignored</div>
  <div class="warning-grid reveal">
    <div class="warn-card">
      <div class="warn-icon">⚠</div>
      <div><div class="warn-title">BYD's Vertical Integration Speed</div><div class="warn-text">BYD's Blade Battery (2020), in-house chips (2022), and DM-i hybrid system were public milestones that signalled a cost and technology convergence rate Tesla's models did not fully account for. The warning was visible 18 months before the price war erupted.</div></div>
    </div>
    <div class="warn-card">
      <div class="warn-icon">⚠</div>
      <div><div class="warn-title">China's Data Sovereignty Legislation</div><div class="warn-text">The Personal Information Protection Law (PIPL) and Data Security Law (both 2021) were enacted with two years of public draft consultation. Tesla had ample notice that data localisation would restrict its AI training model — but no contingency architecture was built in time.</div></div>
    </div>
    <div class="warn-card">
      <div class="warn-icon">⚠</div>
      <div><div class="warn-title">Customer Sentiment Signals</div><div class="warn-text">The Shanghai Auto Show brake failure protest (April 2021) and subsequent social media backlash revealed a quality perception vulnerability and an inability to manage Chinese consumer relations with the same directness that worked in the US. Tesla's initial response was seen as dismissive — a brand risk signal that was not fully internalised.</div></div>
    </div>
    <div class="warn-card">
      <div class="warn-icon">⚠</div>
      <div><div class="warn-title">Single Factory Concentration Risk</div><div class="warn-text">By 2022 it was clear that Giga Shanghai would become 50%+ of global output. No parallel capacity expansion in an alternative market was initiated as a hedge. The geopolitical risk of this concentration was flagged by multiple external analysts — but internal capital allocation continued to deepen the China dependency rather than diversify it.</div></div>
    </div>
  </div>

  <div class="prevention-box reveal">
    <div class="prev-label">How the Failure Could Have Been Prevented</div>
    <div class="prev-items">
      <div class="prev-item"><div class="prev-n">P1</div><div class="prev-t">Joint Venture Structure</div><div class="prev-b">A Chinese JV partner (SAIC, BYD, or a state enterprise) would have provided political protection, local market intelligence, regulatory navigation, and a buffer against forced exit scenarios — at the cost of equity dilution and some operational control.</div></div>
      <div class="prev-item"><div class="prev-n">P2</div><div class="prev-t">Geo-Diversified Capacity</div><div class="prev-b">Accelerating Giga Mexico or a Southeast Asian facility in 2021–2022 would have prevented the 51% concentration risk. Global output should never have exceeded 35% from any single jurisdiction — a standard risk management threshold for multinational manufacturers.</div></div>
      <div class="prev-item"><div class="prev-n">P3</div><div class="prev-t">Data Architecture Redesign</div><div class="prev-b">Proactively partnering with Baidu or Alibaba Cloud for China-compliant data localisation before the legislation passed would have removed the regulatory risk entirely and positioned Tesla as a cooperative partner rather than a potential enforcement target.</div></div>
    </div>
  </div>

  <!-- ENHANCEMENT: Prevention timeline — when each fix was still feasible -->
  <div class="prev-timeline reveal">
    <div class="prev-tl-label">⏳ Prevention Window — When Each Fix Was Still Feasible</div>
    <p style="font-size:.84rem;color:var(--muted);line-height:1.65;margin-bottom:2rem;max-width:900px">Each of the three preventions above had a specific window in which it remained operationally possible. Naming when each option <strong style="color:var(--white)">closed</strong> is the difference between strategic hindsight and operational intelligence.</p>
    <div class="prev-tl-track">
      <div class="prev-tl-line"></div>
      <div class="prev-tl-label-top p1">JV Structure</div>
      <div class="prev-tl-marker p1" title="P1: JV window closed 2018"></div>
      <div class="prev-tl-year p1">Closed 2018</div>
      <div class="prev-tl-label-top p2">Geo-Diversification</div>
      <div class="prev-tl-marker p2" title="P2: Diversification window closed 2022"></div>
      <div class="prev-tl-year p2">Closed 2022</div>
      <div class="prev-tl-label-top p3">Data Architecture</div>
      <div class="prev-tl-marker p3" title="P3: Data redesign window closed 2021"></div>
      <div class="prev-tl-year p3">Closed 2021</div>
    </div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:1.5rem">
      <div style="background:rgba(46,168,74,.05);border:1px solid var(--border);border-left:2px solid var(--green);padding:.9rem 1.1rem;font-size:.78rem;color:var(--muted);line-height:1.6"><strong style="color:var(--green);font-family:var(--ff-mono);font-size:.7rem;letter-spacing:.08em;display:block;margin-bottom:.3rem">P1 · CLOSED 2018</strong>The JV option was foreclosed the moment the WFOE deal was signed in July 2018. Any reversal would have required tearing up the agreement and starting Chinese regulatory approval from scratch — politically impossible.</div>
      <div style="background:rgba(232,160,32,.05);border:1px solid var(--border);border-left:2px solid var(--amber);padding:.9rem 1.1rem;font-size:.78rem;color:var(--muted);line-height:1.6"><strong style="color:var(--amber);font-family:var(--ff-mono);font-size:.7rem;letter-spacing:.08em;display:block;margin-bottom:.3rem">P3 · CLOSED 2021</strong>Data architecture redesign was feasible until the Data Security Law passed in September 2021. After enactment, Tesla was building under enforcement scrutiny rather than ahead of regulation — far more expensive, far less effective.</div>
      <div style="background:rgba(227,30,36,.05);border:1px solid var(--border);border-left:2px solid var(--red);padding:.9rem 1.1rem;font-size:.78rem;color:var(--muted);line-height:1.6"><strong style="color:var(--red);font-family:var(--ff-mono);font-size:.7rem;letter-spacing:.08em;display:block;margin-bottom:.3rem">P2 · CLOSED 2022</strong>Geo-diversified capacity required 2–3 year lead times. By 2022, the 51% concentration was already structural. Giga Mexico's delays after this point meant the diversification window effectively closed without management acting on it.</div>
    </div>
  </div>
</section>

<!-- 14 LEADERSHIP CONFLICT -->
<section id="leadership">
  <div class="section-tag reveal">13 · Leadership Conflict Simulation</div>
  <h2 class="section-title reveal">Four Leaders, <span class="red">Four Conflicting Priorities</span></h2>
  <p class="section-lead reveal">CFO wants profit. COO wants stability. CMO wants growth. Local management wants localisation. Our verdict: the COO's framework should lead Phase 1 — but with a sequenced mandate.</p>

  <div class="leader-grid reveal">
    <div class="leader-card" style="--lc:var(--red)" >
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--red)"></div>
      <div class="lc-role">CFO</div>
      <div class="lc-title">Focus on Profitability</div>
      <div class="lc-focus" style="background:rgba(227,30,36,.1);color:var(--red)">Protect margins · Control costs · ROI discipline</div>
      <div class="lc-body">Argues Tesla cannot afford margin erosion at scale. Wants premium pricing maintained, capex tightly controlled, and payback periods modelled before expansion. Valid concern — but wrong timing for a market-entry phase.</div>
      <div class="lc-verdict" style="background:rgba(227,30,36,.1);color:var(--red)">❌ Premature for Phase 1</div>
    </div>
    <div class="leader-card winner" style="--lc:var(--green)">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--green)"></div>
      <div class="winner-badge">✓ Recommended</div>
      <div class="lc-role">COO</div>
      <div class="lc-title">Focus on Operational Stability</div>
      <div class="lc-focus" style="background:rgba(46,168,74,.1);color:var(--green)">Build foundations · Execution quality · Risk management</div>
      <div class="lc-body">Correctly identifies that without supply chain reliability, quality consistency, and regulatory compliance, no other strategy is executable. Giga Shanghai must work flawlessly before it can be leveraged for share or profit. Stability is the precondition for all other goals.</div>
      <div class="lc-verdict" style="background:rgba(46,168,74,.1);color:var(--green)">✓ Leads Phase 1 (Months 0–12)</div>
    </div>
    <div class="leader-card" style="--lc:var(--blue)">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--blue)"></div>
      <div class="lc-role">CMO</div>
      <div class="lc-title">Aggressive Expansion</div>
      <div class="lc-focus" style="background:rgba(58,138,205,.1);color:var(--blue)">Volume · Market share · Brand visibility</div>
      <div class="lc-body">Correctly reads the market window — early mover advantage is real and perishable. However, aggressive customer acquisition before operations are stable creates quality complaints, service failures, and brand damage that is very hard to recover from in China's social-media-saturated consumer environment.</div>
      <div class="lc-verdict" style="background:rgba(58,138,205,.1);color:var(--blue)">⏱ Takes over Phase 2 (Months 12–24)</div>
    </div>
    <div class="leader-card" style="--lc:var(--amber)">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--amber)"></div>
      <div class="lc-role">Local Management</div>
      <div class="lc-title">Focus on Localisation</div>
      <div class="lc-focus" style="background:rgba(232,160,32,.1);color:var(--amber)">China-specific product · Local supply chain · Cultural fit</div>
      <div class="lc-body">Understands that Chinese consumers expect features the global Model 3/Y do not offer: longer wheelbases, rear-seat entertainment, karaoke integration, social media connectivity. This insight is correct and critical — but localisation takes 18–36 months to execute and cannot be the primary focus when the factory is still ramping.</div>
      <div class="lc-verdict" style="background:rgba(232,160,32,.1);color:var(--amber)">⏱ Integrated across all phases</div>
    </div>
  </div>

  <div class="decision-banner reveal">
    <div class="db-label">Our Decision: COO Framework Leads — With a Sequenced Mandate</div>
    <div class="db-title">Operational Stability (0–12 months) → Market Expansion (12–24 months) → Profitability Optimisation (24+ months)</div>
    <div class="db-text">Phase 1 is won or lost in the factory, not the marketing campaign. Giga Shanghai's ramp to 250,000 units/year required flawless supply chain execution, quality control, and regulatory compliance. Only once those systems were proven could the CMO's volume ambitions be safely pursued. Localisation runs as a parallel workstream throughout — it cannot wait, but it also cannot dominate when production stability is the gating constraint. Profitability follows naturally once market position is established and scale drives cost reduction.</div>
  </div>

  <div class="section-tag reveal" style="margin-bottom:.8rem">Risks of Poor Leadership Alignment</div>
  <div class="risk-grid reveal">
    <div class="risk-item"><div class="ri-t">CFO vs CMO Deadlock</div><div class="ri-b">If the CFO's margin protection and the CMO's volume push are both pursued simultaneously, Tesla ends up with neither — pricing too high to win volume, spending too much to protect margin. The result is a middle-of-market position with no clear value proposition.</div></div>
    <div class="risk-item"><div class="ri-t">COO vs CMO Tension</div><div class="ri-b">Aggressive marketing before operational stability creates the worst possible scenario: high demand that cannot be fulfilled on time, at quality, driving social media complaints and government scrutiny in a market where peer reviews are the dominant purchase trigger. <strong style="color:var(--white)">The Auto Shanghai 2021 protest is the real-world evidence for this</strong> — quality complaints amplified by social media damaged the brand more in three weeks than two years of marketing could rebuild.</div></div>
    <div class="risk-item"><div class="ri-t">Local vs Global Misalignment</div><div class="ri-b">If local management's localisation requirements are overridden by global product teams, Tesla ships a product that is technically superior but experientially inferior for Chinese buyers — losing to NIO and Xpeng on the dimensions Chinese consumers actually prioritise.</div></div>
    <div class="risk-item"><div class="ri-t">No Clear Decision Authority</div><div class="ri-b">In cross-border expansions, the most dangerous failure is not choosing the wrong priority — it is choosing nothing. Without a clear hierarchy of decision authority, each leader optimises for their function, resource allocation fragments, and execution stalls while committees debate.</div></div>
  </div>

  <!-- ENHANCEMENT: Governance mechanism — how alignment is actually maintained -->
  <div class="gov-section reveal">
    <div class="gov-label">⚙ Governance Mechanism — How Leadership Alignment Is Operationalised</div>
    <p style="font-size:.88rem;color:var(--off);line-height:1.7;margin-bottom:1.2rem;max-width:980px">Choosing the COO to lead is the strategic decision. <strong style="color:var(--white)">Building the structure that prevents future drift is the executional one</strong> — and where most cross-border expansions actually fail. We propose four governance mechanisms that make the COO-led phase work in practice, not just on paper.</p>
    <div class="gov-mech-grid">
      <div class="gov-mech">
        <div class="gov-mech-icon">🏛️</div>
        <div class="gov-mech-title">China Steering Committee</div>
        <div class="gov-mech-body">Weekly forum chaired by the COO with defined seats for CFO, CMO, local GM, and regulatory lead. Decisions logged, escalations time-bound, no anonymous vetoes. The committee is the single source of truth for China-related calls.</div>
      </div>
      <div class="gov-mech">
        <div class="gov-mech-icon">📊</div>
        <div class="gov-mech-title">Phase-Gate Metrics</div>
        <div class="gov-mech-body">Phase 1 only ends when three operational KPIs hit thresholds: 85% utilisation sustained, &lt;1.5% defect rate, &lt;48hr supplier resolution time. Until then, CMO requests for accelerated volume are auto-deferred. Metrics decide the handoff, not opinions.</div>
      </div>
      <div class="gov-mech">
        <div class="gov-mech-icon">⚖️</div>
        <div class="gov-mech-title">CEO Override Protocol</div>
        <div class="gov-mech-body">If the Steering Committee cannot reach decision in two cycles, the matter escalates to a defined CEO arbitration within 14 days. No matter sits unresolved beyond one month. Speed of resolution is itself a governance metric.</div>
      </div>
      <div class="gov-mech">
        <div class="gov-mech-icon">🔄</div>
        <div class="gov-mech-title">Quarterly Phase Review</div>
        <div class="gov-mech-body">Every quarter, the board reviews phase-gate progress against pre-committed milestones. Phase transitions (Operational → Expansion → Profit) are board decisions, not management ones. This prevents the COO from over-extending Phase 1 to protect their own remit.</div>
      </div>
    </div>
  </div>
</section>

<!-- 15 REVERSE STRATEGY -->
<section id="reverse">
  <div class="section-tag reveal">14 · Reverse Strategy Challenge</div>
  <h2 class="section-title reveal">If You Were BYD: <span class="red">How Would You Stop Tesla?</span></h2>
  <p class="section-lead reveal">Assume the role of a major Chinese competitor. How would you exploit Tesla's weaknesses and defend your position? Click each item to expand.</p>

  <div class="reverse-split reveal">
    <div>
      <div class="section-tag" style="font-size:.6rem;margin-bottom:.75rem;color:var(--amber)">Attack Strategies — How to Weaken Tesla</div>
      <div class="attack-item" onclick="this.classList.toggle('open')">
        <div class="ai-hdr"><div class="ai-n">A1</div><div class="ai-title">Price War Below Tesla's Break-Even</div><div class="ai-arrow">▼</div></div>
        <div class="ai-body">Leverage vertical battery and chip integration to sell EVs at prices Tesla structurally cannot match without destroying its margin. BYD's Blade Battery costs ~30% less per kWh than Tesla's CATL-sourced cells. Offer a ¥179,999 sedan that matches 80% of Model 3's features at 68% of the price — force Tesla to choose between protecting margin (losing volume) or cutting price (destroying profitability).</div>
      </div>
      <div class="attack-item" onclick="this.classList.toggle('open')">
        <div class="ai-hdr"><div class="ai-n">A2</div><div class="ai-title">Exploit Localisation Gaps</div><div class="ai-arrow">▼</div></div>
        <div class="ai-body">Chinese consumers want rear-seat massage, 15.6" rear screens, native WeChat/Douyin integration, longer wheelbase, and karaoke mode. Aggressively market these features in platforms where Tesla's minimalist UI is a weakness. Partner with Tencent and ByteDance to create deeply integrated in-car experiences that Tesla's US-designed software stack cannot replicate without major re-architecture.</div>
      </div>
      <div class="attack-item" onclick="this.classList.toggle('open')">
        <div class="ai-hdr"><div class="ai-n">A3</div><div class="ai-title">Lobby for Data Sovereignty Enforcement</div><div class="ai-arrow">▼</div></div>
        <div class="ai-body">Work through industry associations to accelerate Chinese regulatory enforcement of data localisation requirements on foreign OEMs. Tesla's FSD system depends on uploading driving data to US servers for model training — stricter enforcement of China's Data Security Law would cripple Tesla's autonomy development pipeline while leaving Chinese OEMs (who already store data locally) unaffected.</div>
      </div>
      <div class="attack-item" onclick="this.classList.toggle('open')">
        <div class="ai-hdr"><div class="ai-n">A4</div><div class="ai-title">Build a Denser Service Network</div><div class="ai-arrow">▼</div></div>
        <div class="ai-body">Tesla's service centres are concentrated in Tier 1 cities. Rapidly expand BYD service and charging infrastructure in Tier 2–4 cities where Tesla has low coverage. Chinese EV buyers outside Shanghai, Beijing, and Shenzhen have limited access to Tesla service — turn this into a decisive purchase consideration by making BYD's after-sales experience visibly superior in these markets.</div>
      </div>
    </div>
    <div>
      <div class="section-tag" style="font-size:.6rem;margin-bottom:.75rem;color:var(--blue)">Tesla's Defence — How to Counter These Attacks</div>
      <div class="defense-item" onclick="this.classList.toggle('open')">
        <div class="di-hdr"><div class="di-n">D1</div><div class="di-title">Defend on FSD Technology Moat</div><div class="di-arrow">▼</div></div>
        <div class="di-body">No Chinese OEM has a Full Self-Driving system with Tesla's miles-trained neural network. Position FSD as a future asset that no competitor can replicate in under 5 years — make consumers understand they are not just buying a car, they are buying into an autonomous driving capability that will improve monthly. This justifies a premium that price competition cannot erode.</div>
      </div>
      <div class="defense-item" onclick="this.classList.toggle('open')">
        <div class="di-hdr"><div class="di-n">D2</div><div class="di-title">Accelerate China-Specific Features</div><div class="di-arrow">▼</div></div>
        <div class="di-body">Partner with Baidu Apollo for local AI/navigation integration, integrate WeChat natively, and release a China-only extended-wheelbase Model Y variant. These are known gaps — they require will and localisation budget, not new technology. Closing them within 18 months removes the experiential inferiority argument Chinese OEMs are using against Tesla in Tier 2+ cities.</div>
      </div>
      <div class="defense-item" onclick="this.classList.toggle('open')">
        <div class="di-hdr"><div class="di-n">D3</div><div class="di-title">Build Data Localisation Architecture Proactively</div><div class="di-arrow">▼</div></div>
        <div class="di-body">Partner with Alibaba Cloud or a state-backed provider to build a fully China-compliant data infrastructure before regulators force it. This converts a regulatory vulnerability into a compliance advantage — Tesla becomes the safest foreign OEM in China, not the most scrutinised. It also preserves the FSD training data pipeline by creating a dual-architecture that is compliant in both jurisdictions.</div>
      </div>
      <div class="defense-item" onclick="this.classList.toggle('open')">
        <div class="di-hdr"><div class="di-n">D4</div><div class="di-title">Leverage Supercharger Network as a Moat</div><div class="di-arrow">▼</div></div>
        <div class="di-body">Tesla's Supercharger network in China (1,700+ stations by 2024) is a physical infrastructure moat that takes years to replicate. Accelerate expansion into Tier 2–4 cities before BYD's fast-charging network catches up. Announce partnerships with major highway operators for exclusive Supercharger placement. Infrastructure density becomes a purchase consideration that software and features alone cannot overcome.</div>
      </div>
    </div>
  </div>

  <div class="exploit-box reveal">
    <div class="eb-label">Key Local Advantages a Chinese Competitor Would Exploit Against Tesla</div>
    <div class="exploit-chips">
      <span class="exploit-chip">Government procurement favouritism</span>
      <span class="exploit-chip">Battery cost advantage (vertical integration)</span>
      <span class="exploit-chip">WeChat / Douyin native integration</span>
      <span class="exploit-chip">Tier 2–4 city service density</span>
      <span class="exploit-chip">Consumer nationalism sentiment</span>
      <span class="exploit-chip">Local regulatory intelligence</span>
      <span class="exploit-chip">State-subsidised R&amp;D</span>
      <span class="exploit-chip">No IP licensing costs</span>
      <span class="exploit-chip">Faster product iteration cycles</span>
      <span class="exploit-chip">JV partner political protection</span>
      <span class="exploit-chip">Data localisation compliance</span>
      <span class="exploit-chip">Price-point flexibility below Tesla floor</span>
    </div>
  </div>

  <!-- ENHANCEMENT: Asymmetric competition reality -->
  <div class="asymm-callout reveal">
    <div class="asymm-label">⚡ The Core Structural Reality — Why This Battle Is Asymmetric</div>
    <h3 class="asymm-headline">This Is Not a Fair Fight. <span class="red">Pretending Otherwise Is the Real Strategic Mistake.</span></h3>
    <p class="asymm-body">BYD attacks with three structural advantages Tesla cannot match: state-subsidised battery manufacturing, regulatory relationships built over decades, and a cost floor that no foreign OEM can legally access. <strong style="color:var(--white)">Every defence Tesla mounts costs more and takes longer than the equivalent attack costs BYD.</strong> Matching BYD's strengths is not a viable strategy — it is a losing one. The defence only works if Tesla competes on dimensions where the asymmetry runs the other way: software, AI, and energy infrastructure, where neither government backing nor vertical battery integration provides a meaningful advantage.</p>
    <div class="asymm-grid">
      <div class="asymm-col attacker">
        <div class="asymm-col-label">⚔ Chinese Competitor's Asymmetric Advantages</div>
        <ul class="asymm-list">
          <li>State-subsidised battery and chip manufacturing — direct cost reduction unavailable to foreign OEMs</li>
          <li>Government procurement preference for domestic brands (taxi fleets, ride-share, ministry vehicles)</li>
          <li>Native access to Chinese AI training data without cross-border restrictions</li>
          <li>Political channels for regulatory intelligence and policy pre-notification</li>
          <li>Cultural and language proximity in marketing, service, consumer relationships</li>
          <li>Lower effective tax rates and faster permitting for domestic expansion</li>
        </ul>
      </div>
      <div class="asymm-col defender">
        <div class="asymm-col-label">🛡 Where Tesla's Asymmetry Runs the Other Way</div>
        <ul class="asymm-list">
          <li>FSD training data from global fleet — uncopyable scale advantage no Chinese rival can replicate</li>
          <li>Dojo supercomputer + custom AI silicon — capex investment that takes 5+ years to match</li>
          <li>Supercharger physical network density — physical infrastructure cannot be cloned via software</li>
          <li>Global brand equity in markets BYD cannot easily enter (Europe, Australia, North America)</li>
          <li>Energy ecosystem (Megapack, Powerwall) integrated with vehicle business in ways pure-EV rivals cannot</li>
          <li>Vertical integration of motor, software, OTA, and silicon under one P&amp;L architecture</li>
        </ul>
      </div>
    </div>
  </div>

  <!-- ENHANCEMENT: Defence window timing -->
  <div class="def-window reveal">
    <div class="def-window-icon">⏱</div>
    <div class="def-window-content">
      <div class="def-window-label">Critical Timing Risk — The FSD Defence Window</div>
      <div class="def-window-text">Tesla's defence strategy depends entirely on FSD regulatory approval being secured <strong style="color:var(--white)">before Huawei ADS and Xpeng XNGP close the autonomy gap</strong>. We estimate that window at 18–24 months from late 2024. If MIIT approval slips past 2026, Chinese rivals will have shipped comparable Level 2+ autonomy at lower price points, eliminating Tesla's primary defensible moat. The recommendation in TOWS-SO1 (Accelerate FSD Regulatory Clearance) is not just the highest-ROI action — it is the action that determines whether the rest of the defence strategy works at all.</div>
    </div>
  </div>
</section>

<!-- 16 ETHICS & REPUTATION -->
<section id="ethics">
  <div class="section-tag reveal">15 · Ethical, Political &amp; Reputation Dilemma</div>
  <h2 class="section-title reveal">The Dilemma No Strategy Deck <span class="red">Can Fully Resolve</span></h2>
  <p class="section-lead reveal">Cross-border expansion forces leaders to choose between global values and local market realities. For Tesla in China, one dilemma stands above all others.</p>

  <div class="dilemma-box reveal">
    <div class="db2-tag">The Core Ethical Dilemma</div>
    <div class="db2-headline">Tesla's Surveillance Data Infrastructure Operates Within a State That Uses Technology for Political Repression</div>
    <div class="db2-text">Tesla vehicles collect continuous high-resolution camera footage, GPS data, microphone input, and behavioural data from every journey. In the United States, this data is used for FSD training. In China, it is subject to the National Intelligence Law (2017), which legally compels any Chinese entity to "support, assist, and cooperate with state intelligence work." By operating Giga Shanghai and selling vehicles in China, Tesla is — at minimum — one legal order away from becoming an instrument of state surveillance. This is not hypothetical: in 2021, China restricted Tesla vehicles near military facilities precisely because of their data collection capabilities. The same capabilities that enable autonomy also enable surveillance of political dissidents, foreign officials, and minority populations. Tesla must decide: does operational success in China require accepting complicity in a system its home-country values explicitly oppose?</div>
  </div>

  <div class="section-tag reveal" style="margin-bottom:.8rem">Impact on Stakeholders — Click each to expand</div>
  <div class="stakeholder-grid reveal">
    <div class="sh-card" onclick="this.classList.toggle('active')">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--red)"></div>
      <div class="sh-icon">👥</div>
      <div class="sh-label">Customers</div>
      <div class="sh-impact" style="color:var(--red)">HIGH RISK</div>
      <div class="sh-body">Chinese customers may face surveillance of their movements and associations. US customers may reject Tesla if they believe their data is accessible to Chinese state actors through Giga Shanghai's data infrastructure. Both concerns are legitimate and operate simultaneously, creating contradictory reputational pressures in Tesla's two largest markets.</div>
      <div class="sh-hint">▼ Click to expand</div>
    </div>
    <div class="sh-card" onclick="this.classList.toggle('active')">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--amber)"></div>
      <div class="sh-icon">👷</div>
      <div class="sh-label">Employees</div>
      <div class="sh-impact" style="color:var(--amber)">MEDIUM RISK</div>
      <div class="sh-body">Chinese employees at Giga Shanghai are subject to the same legal compulsions as the factory itself. US and global employees face a values alignment conflict — many joined Tesla because of its stated mission of sustainable energy for humanity, not geopolitical technology partnerships. Retention of mission-driven talent becomes harder when the ethical position is ambiguous.</div>
      <div class="sh-hint">▼ Click to expand</div>
    </div>
    <div class="sh-card" onclick="this.classList.toggle('active')">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--blue)"></div>
      <div class="sh-icon">🏛️</div>
      <div class="sh-label">Regulators</div>
      <div class="sh-impact" style="color:var(--blue)">HIGH RISK</div>
      <div class="sh-body">US regulators (Commerce Dept, CFIUS, Congress) are increasingly scrutinising American companies operating in China, particularly in AI, data, and dual-use technology sectors. Tesla's FSD system and its China data infrastructure may attract mandatory disclosure requirements, export control reviews, or operating restrictions. Chinese regulators simultaneously hold the power to restrict or terminate operations at will.</div>
      <div class="sh-hint">▼ Click to expand</div>
    </div>
    <div class="sh-card" onclick="this.classList.toggle('active')">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--gold)"></div>
      <div class="sh-icon">📈</div>
      <div class="sh-label">Investors</div>
      <div class="sh-impact" style="color:var(--gold)">MEDIUM-HIGH</div>
      <div class="sh-body">ESG-focused institutional investors are increasingly applying human rights and technology ethics screens to portfolio holdings. A documented link between Tesla's data infrastructure and Chinese state surveillance would trigger ESG fund exclusions, shareholder activism, and potential proxy battles. Meanwhile, the China revenue dependency ($7B+ annually) creates the opposite pressure — investors who value growth cannot afford the factory to be shut down.</div>
      <div class="sh-hint">▼ Click to expand</div>
    </div>
    <div class="sh-card" onclick="this.classList.toggle('active')">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--teal)"></div>
      <div class="sh-icon">🌐</div>
      <div class="sh-label">Brand Reputation</div>
      <div class="sh-impact" style="color:var(--teal)">SEVERE LONG-TERM</div>
      <div class="sh-body">Tesla's brand is built on innovation, sustainability, and a better future — values that are hard to reconcile with implicit complicity in authoritarian surveillance infrastructure. A single major incident (e.g. Tesla data used in a high-profile political prosecution) could permanently associate the Tesla brand with authoritarian technology in Western markets, damaging sales far more than any competitor could through pricing or product alone.</div>
      <div class="sh-hint">▼ Click to expand</div>
    </div>
  </div>

  <div class="section-tag reveal" style="margin-bottom:.8rem">How Leadership Should Respond — A 4-Step Framework</div>
  <div class="response-steps reveal">
    <div class="rs-card">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--red)"></div>
      <div class="rs-n" style="color:var(--red)">01</div>
      <div class="rs-title">Radical Transparency on Data Architecture</div>
      <div class="rs-text">Publish a detailed, independently audited data governance report explaining exactly what data is collected, where it is stored, who can access it, and under what legal conditions it could be compelled. Do not wait for regulators to demand this — proactive disclosure is the only credible response to surveillance concerns.</div>
    </div>
    <div class="rs-card">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--amber)"></div>
      <div class="rs-n" style="color:var(--amber)">02</div>
      <div class="rs-title">Build Genuine Data Segregation</div>
      <div class="rs-text">Invest in technical architecture that makes it structurally impossible for China-collected data to reach US servers without explicit consent, and vice versa. This is not just a legal firewall — it must be a technical one, provably auditable. "Air gap" the two data ecosystems so that no single legal order in either jurisdiction can access the other's data.</div>
    </div>
    <div class="rs-card">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--blue)"></div>
      <div class="rs-n" style="color:var(--blue)">03</div>
      <div class="rs-title">Engage on Policy, Not Just Compliance</div>
      <div class="rs-text">Tesla should advocate — through industry associations, diplomatic channels, and public positioning — for data governance standards that protect users in authoritarian contexts. Being a passive compliance actor is a reputational risk; being an active advocate for digital rights while operating in China creates a more defensible position that ESG investors, NGOs, and Western regulators can respect.</div>
    </div>
    <div class="rs-card">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:var(--green)"></div>
      <div class="rs-n" style="color:var(--green)">04</div>
      <div class="rs-title">Establish a Red Line: Pre-Define Exit Conditions</div>
      <div class="rs-text">The board should formally define the specific conditions under which Tesla would exit China — not reactively after a crisis, but proactively as a governance matter. This creates a credible ethical commitment, signals to investors that management has thought through the downside, and provides clarity to employees about the organisation's values. The red line itself is the reputational asset.</div>
    </div>
  </div>

  <div class="section-tag reveal" style="margin-bottom:.8rem">Should Global Values Be Adapted to Local Market Realities?</div>
  <div class="values-debate reveal">
    <div class="vd-side" style="border-top:3px solid var(--blue)">
      <div class="vd-label" style="color:var(--blue)">The Case for Adaptation</div>
      <div class="vd-title">Engagement Over Isolation</div>
      <ul class="vd-points">
        <li><span class="vd-dot" style="color:var(--blue)">●</span>Western companies that exit authoritarian markets do not improve them — they leave the field to local firms with no ethical constraints at all</li>
        <li><span class="vd-dot" style="color:var(--blue)">●</span>Tesla's presence in China accelerates EV adoption, which has genuine climate benefits that transcend political systems</li>
        <li><span class="vd-dot" style="color:var(--blue)">●</span>Engagement creates leverage — companies operating in China have more influence over its business practices than those that have exited</li>
        <li><span class="vd-dot" style="color:var(--blue)">●</span>All multinational operations require some degree of legal compliance in host countries — this is not unique to China</li>
      </ul>
    </div>
    <div class="vd-side" style="border-top:3px solid var(--red)">
      <div class="vd-label" style="color:var(--red)">The Case for Non-Negotiable Values</div>
      <div class="vd-title">Values as Competitive Advantage</div>
      <ul class="vd-points">
        <li><span class="vd-dot" style="color:var(--red)">●</span>Companies that adapt values to the most repressive market in their portfolio create a credibility deficit in every other market they operate in</li>
        <li><span class="vd-dot" style="color:var(--red)">●</span>The surveillance dilemma is not a "local custom" — it is a fundamental conflict between the company's stated mission and its operational reality</li>
        <li><span class="vd-dot" style="color:var(--red)">●</span>Once a company accepts one compelled data disclosure, the precedent is set — future requests will be harder to refuse</li>
        <li><span class="vd-dot" style="color:var(--red)">●</span>Tesla's most valuable long-term asset is trust — and trust is not jurisdiction-specific</li>
      </ul>
    </div>
  </div>

  <div class="verdict-final reveal">
    <div class="vf-label">Leadership Verdict</div>
    <div class="vf-text">"Global values should not be abandoned — but they must be operationalised, not merely declared. Tesla cannot resolve the China surveillance dilemma through a press release or a CSR report. It must resolve it through technical architecture, transparent governance, and a pre-defined ethical red line that gives the market, the regulators, and its own employees a credible answer to the question: what will Tesla not do, regardless of the commercial cost? That answer — more than any product feature or market share statistic — is what separates companies that endure from companies that simply win for a while."</div>
  </div>

  <!-- ENHANCEMENT: Musk dilemma — the second, more current ethical lens -->
  <div class="musk-dilemma reveal">
    <div class="musk-tag">▸ The Second Dilemma — Less Discussed, More Current</div>
    <h3 class="musk-headline">When the CEO's Personal Politics in One Country <span class="red">Become a Brand Liability in Another</span></h3>
    <p class="musk-body">The surveillance dilemma above is structural. But there is a second, more immediate ethical and reputational challenge that Tesla's board has never formally addressed: <strong style="color:var(--white)">Elon Musk's personal political activity in the United States is now a documented commercial risk in Tesla's most production-critical market</strong>. When the CEO of a company that depends on China for 51% of its global output becomes publicly associated with a US administration that has identified China as a strategic adversary, the boundary between personal expression and fiduciary risk dissolves. This is not theoretical. It is happening now, and it raises a governance question that has no precedent: at what point does a CEO's external conduct become a board-level matter that requires intervention?</p>
    <div class="musk-evidence">
      <div class="musk-ev-card">
        <div class="musk-ev-date">January 2025</div>
        <div class="musk-ev-title">Inauguration Optics</div>
        <div class="musk-ev-text">Musk's prominent appearance at the Trump inauguration was extensively covered in Chinese state media. Brand sentiment surveys in the weeks following showed a measurable decline in Tesla's Chinese consumer favourability.</div>
      </div>
      <div class="musk-ev-card">
        <div class="musk-ev-date">Q1 2025</div>
        <div class="musk-ev-title">DOGE & Trade Posture</div>
        <div class="musk-ev-text">Musk's role in the DOGE programme and association with an administration imposing new China tariffs created a perceived alignment that domestic competitors began exploiting in marketing language — positioning Tesla as a foreign-aligned brand.</div>
      </div>
      <div class="musk-ev-card">
        <div class="musk-ev-date">Ongoing</div>
        <div class="musk-ev-title">Social Media Volatility</div>
        <div class="musk-ev-text">Each individual Musk post on US politics generates measurable Chinese-market brand effects in 24–72 hours. No other automotive CEO carries this level of cross-border political signal risk — it is a Tesla-specific governance challenge.</div>
      </div>
    </div>
  </div>

  <!-- ENHANCEMENT: Drawing the line — clear position on adaptation -->
  <div class="section-tag reveal" style="margin-top:2rem;margin-bottom:.8rem">Drawing the Line — Our Specific Position on Adaptation</div>
  <p style="font-size:.9rem;color:var(--off);line-height:1.7;margin-bottom:1rem;max-width:1000px" class="reveal">A balanced presentation of both sides is the weakest type of answer to "should global values be adapted." Our group's position is specific: <strong style="color:var(--white)">there are two different categories of adaptation, and they require fundamentally different ethical treatment</strong>.</p>
  <div class="values-line reveal">
    <div class="values-line-hdr">⚖ The Two Categories of Adaptation</div>
    <div class="values-line-grid">
      <div class="values-line-cell acceptable">
        <div class="vlc-icon">✓</div>
        <div class="vlc-label">Legitimate Adaptation</div>
        <div class="vlc-title">Legal Compliance With Local Law</div>
        <div class="vlc-body">Storing China-collected data on China-based servers. Filing required regulatory documentation. Following local labor, tax, and environmental laws. This is not an ethical compromise — it is the cost of operating in any foreign jurisdiction, and every multinational company accepts it as the baseline of market access. Refusing legal compliance is not a moral stance; it is a refusal to operate.</div>
      </div>
      <div class="values-line-cell unacceptable">
        <div class="vlc-icon">✗</div>
        <div class="vlc-label">Unacceptable Crossing</div>
        <div class="vlc-title">Active Collaboration With Surveillance Apparatus</div>
        <div class="vlc-body">Building surveillance-enabling features into vehicles at state request. Providing customer data outside the bounds of published legal compulsion. Operating differently for politically-sensitive populations than for general consumers. This crosses from compliance into collaboration — and it cannot be justified by commercial necessity, no matter how significant the market. A company that crosses this line in China loses the credibility to refuse similar requests in any other market.</div>
      </div>
    </div>
  </div>
</section>

<!-- 17 STRATEGIC SYNTHESIS — CROSS-CUTTING INTEGRATION -->
<section id="synthesis" class="synthesis-section">
  <div class="synthesis-bg"></div>
  <div class="synth-content">
    <div class="synth-tag reveal">16 · Strategic Synthesis</div>
    <h2 class="synth-title reveal">The Five Mandatory Challenges Are <span class="red">Not Separate Problems — They Are One Problem Viewed Five Ways</span></h2>
    <p class="synth-lead reveal">Every consulting case framework risks treating its components as silos. The trade-off, the failure modes, the leadership conflict, the competitive defence, and the ethical dilemma are not five different analyses — they are five lenses on the same underlying strategic decision. Understanding how they connect is the difference between a report and a recommendation.</p>

    <!-- Causal flow -->
    <div class="synth-flow reveal" id="synth-flow">
      <div class="sf-node n1" data-target="tradeoff">
        <div class="sf-num">01</div>
        <div class="sf-label">Trade-Off</div>
        <div class="sf-title">Market Share First</div>
        <div class="sf-body">The Year 1–2 share choice creates concentration risk that defines every other challenge.</div>
        <div class="sf-arrow">→</div>
      </div>
      <div class="sf-node n2" data-target="failure">
        <div class="sf-num">02</div>
        <div class="sf-label">Failure Modes</div>
        <div class="sf-title">Concentration Risk</div>
        <div class="sf-body">Share-first creates 51% output in one jurisdiction — the precondition for both the geopolitical and margin failure scenarios.</div>
        <div class="sf-arrow">→</div>
      </div>
      <div class="sf-node n3" data-target="leadership">
        <div class="sf-num">03</div>
        <div class="sf-label">Leadership</div>
        <div class="sf-title">Execution Speed</div>
        <div class="sf-body">CMO-led acceleration would deepen concentration faster. COO-led discipline buys time to build regulatory and supply resilience.</div>
        <div class="sf-arrow">→</div>
      </div>
      <div class="sf-node n4" data-target="reverse">
        <div class="sf-num">04</div>
        <div class="sf-label">Competition</div>
        <div class="sf-title">BYD Asymmetric Attack</div>
        <div class="sf-body">The exact concentration that gives BYD its leverage is what the leadership choice in #3 either accelerates or constrains.</div>
        <div class="sf-arrow">→</div>
      </div>
      <div class="sf-node n5" data-target="ethics">
        <div class="sf-num">05</div>
        <div class="sf-label">Ethics</div>
        <div class="sf-title">No Exit Optionality</div>
        <div class="sf-body">By the time the ethical dilemma demands a response, the share-first / concentration-creating trade-off has already removed the ability to credibly threaten exit.</div>
      </div>
    </div>

    <!-- Interconnection map -->
    <div class="section-tag reveal" style="margin-top:2rem;margin-bottom:.8rem">How the Five Challenges Interconnect</div>
    <div class="interaction-map reveal">
      <div class="im-card">
        <div class="im-conn"><span>Trade-Off</span><span class="arrow">↔</span><span>Failure</span></div>
        <div class="im-text">The choice to prioritise <strong>market share growth</strong> over profitability in Years 1–2 was operationally correct — but it directly created the <strong>51% output concentration</strong> that became Failure Scenario #1. The right strategic choice produced the structural risk. This is not a contradiction; it is the unavoidable cost of the share-first path, and it should have been anticipated and hedged in parallel rather than discovered after the fact.</div>
      </div>
      <div class="im-card">
        <div class="im-conn"><span>Leadership</span><span class="arrow">↔</span><span>Failure</span></div>
        <div class="im-text">The <strong>COO-led operational stability</strong> phase is precisely the period during which the prevention windows from Failure Scenario closed. The data architecture redesign (P3) had to be initiated in 2020–2021 — exactly when the COO's mandate was at its peak. <strong>If the COO does not include regulatory resilience in the operational stability brief, the leadership choice itself becomes the warning sign management ignored.</strong></div>
      </div>
      <div class="im-card">
        <div class="im-conn"><span>Reverse Strategy</span><span class="arrow">↔</span><span>Ethics</span></div>
        <div class="im-text">BYD's <strong>most powerful attack vector — A3 (Lobbying for Data Sovereignty Enforcement)</strong> — is the exact mechanism that activates the ethical dilemma in section 15. Chinese competitors do not just exploit Tesla's localisation gaps; they actively turn the regulatory environment into an ethical pressure point. The competitive defence and the ethical response cannot be designed separately because they are the same intervention.</div>
      </div>
      <div class="im-card">
        <div class="im-conn"><span>Trade-Off</span><span class="arrow">↔</span><span>Ethics</span></div>
        <div class="im-text">Once Tesla chose <strong>share growth over exit optionality</strong>, the ability to credibly threaten withdrawal as a response to surveillance demands was eliminated. The Year 1 trade-off and the Year 5 ethical position are causally linked. <strong>The "red line" recommendation in section 15 has to be set before the trade-off is irreversible</strong> — which means before Year 2, not after the dilemma emerges.</div>
      </div>
      <div class="im-card">
        <div class="im-conn"><span>Leadership</span><span class="arrow">↔</span><span>Reverse Strategy</span></div>
        <div class="im-text">The COO-led phase determines whether Tesla builds <strong>defensible technology moats (FSD, Supercharger density)</strong> before BYD's asymmetric advantages compound. If operational stability is achieved without simultaneously hardening the defensible assets, the competitive position erodes during the very phase meant to stabilise it. Phase 1 needs to be measured against competitive position, not just internal stability.</div>
      </div>
      <div class="im-card">
        <div class="im-conn"><span>Ethics</span><span class="arrow">↔</span><span>Failure</span></div>
        <div class="im-text">The <strong>Musk dilemma</strong> introduced in section 15 is itself a Failure Mode #4 — one that is not in the original three scenarios because it did not exist in 2018. When the CEO's external conduct becomes a quantifiable commercial risk, it requires the board to apply governance frameworks that were not part of the original strategic plan. The failure scenarios cannot be static — they must update as the underlying risk environment evolves.</div>
      </div>
    </div>

    <!-- Synthesis verdict -->
    <div class="synth-verdict reveal">
      <div class="sv-label">★ Synthesis Verdict</div>
      <div class="sv-text">"Tesla's China case is not a story about whether to enter, whether to localise, or whether to compete on price. It is a story about <strong style="color:var(--white)">the cascading consequences of a single strategic choice made under uncertainty</strong>. The share-first trade-off produced the concentration that creates the failure modes that the leadership conflict either accelerates or contains, while shaping the competitive ground on which BYD attacks and removing the exit optionality that would make the ethical dilemma resolvable. The professor's instruction that there is no single correct answer is the most important framing in this entire case. The differentiating skill is not picking the right priority, the right leader, or the right defence — it is seeing that those choices were never independent in the first place."</div>
    </div>
  </div>
</section>

<!-- CLOSING -->
<div class="closing">
  <div class="closing-quote">"The factory was the easy part. Sustaining advantage in the market it created — that is the real strategic challenge."</div>
  <p class="closing-sub">Team Tesla · Group 5 · Emerging Market Hotspots · Strategic Case Analysis</p>
  <div class="sources">
    <div class="sources-lbl">Primary Sources</div>
    <div class="sources-text">Tesla SEC filings (Q4'22, Q3'24) · China Daily · InsideEVs · CNEVPost · The Diplomat · Atlas Institute (2025) · Yahoo Finance (Dec 2025) · Nikkei Asia · McKinsey EV Outlook 2024 · BloombergNEF · MIIT China EV Policy Reports</div>
  </div>
  <div class="footer-bar">© 2025 Team Tesla · Group 5 · Tesla in China — Strategic Case Analysis</div>
</div>

<script>
// ═══════════════════════════════════════════════════════
// DATA
// ═══════════════════════════════════════════════════════
const execCards=[
  {n:"01",lbl:"Why China",body:"Escape 25% import tariffs, access the world's largest EV market (35% of global sales), and build a cost-competitive manufacturing base serving 60+ export markets.",cl:"c-red"},
  {n:"02",lbl:"Strategic Outcome",body:"947K deliveries in 2023. Shanghai = 51% of global Tesla output. 60+ export markets served. First-mover advantage in China's premium EV segment captured.",cl:"c-gold"},
  {n:"03",lbl:"Biggest Risk",body:"28% → 13.6% gross margin collapse. BYD overtook Tesla globally in 2024. 51% output concentration in one geopolitically contested jurisdiction.",cl:"c-amber"},
  {n:"04",lbl:"Final Verdict",body:"Operational triumph, strategic vulnerability. Market access was achieved — market control was not. The next 3 years define crown jewel vs. structural drag.",cl:"c-blue"},
];

const mktKpis=[
  {num:"35%",lbl:"EV Share of China New Car Sales",sub:"By 2023, 1 in 3 new cars sold in China was electric — fastest adoption globally.",col:"var(--red)"},
  {num:"8.1M",lbl:"China EV Units Sold (2023)",sub:"China outsells the rest of the world combined. Market projected at 15M by 2030.",col:"var(--gold)"},
  {num:"$500B+",lbl:"Gov. EV Investment 2020–2025",sub:"Beijing's NEV ecosystem: subsidies, charging, R&D grants, purchasing mandates.",col:"var(--blue)"},
];

const competitors=[
  {name:"TESLA",pos:"Premium EV Leader",price:"¥235K–¥264K",note:"Benchmark quality, under pressure",hl:true},
  {name:"BYD",pos:"Global #1 (2024)",price:"¥109K–¥280K",note:"Vertical integration king"},
  {name:"XPENG",pos:"Tech-forward EV",price:"¥119K–¥360K",note:"AI driving & smart features"},
  {name:"NIO",pos:"Premium segment",price:"¥258K–¥580K",note:"Battery swap ecosystem"},
  {name:"XIAOMI",pos:"Disruptive entrant",price:"¥215K+",note:"90K SU7 orders in 24 hrs"},
  {name:"LI AUTO",pos:"EREV leader",price:"¥298K–¥460K",note:"Range anxiety solution"},
];

const drivers=[
  {n:"01",t:"Tariff Elimination",b:"25% US tariff + 17% VAT made Model 3 uncompetitive at ¥400K+. Local production unlocked the mass-market price point and cost parity with domestic rivals.",col:"var(--red)"},
  {n:"02",t:"Market Scale Access",b:"China = 35% of global EV sales. Missing China meant missing the primary proving ground for volume, learning curves, and future EV economics at scale.",col:"var(--gold)"},
  {n:"03",t:"Supply Chain Proximity",b:"~40% of Tesla's battery supply chain (Nikkei Asia) is China-sourced: CATL, BYD Blade, POSCO, Ganfeng Lithium. Local production cuts logistics cost materially.",col:"var(--blue)"},
  {n:"04",t:"Global Export Hub",b:"Giga Shanghai now exports to 60+ markets. ~Half of 2023's 947K units shipped overseas. China became Tesla's most efficient global export base.",col:"var(--teal)"},
  {n:"05",t:"Manufacturing Efficiency",b:"Chinese labor, suppliers, and infrastructure offered a 30–40% cost advantage over Fremont. Cost-per-vehicle at Shanghai is the lowest across all Tesla facilities.",col:"var(--amber)"},
  {n:"06",t:"AI & Robotics Ambitions",b:"Long-term: Giga Shanghai as launch pad for Megapack (10K units/yr), Optimus humanoid manufacturing evaluation (2025), and FSD localization in China's AI zones.",col:"var(--red)"},
];

const tlEvents=[
  {yr:"2013",t:"Painful Entry",d:"Model S launches in China. Import duties + 25% tariff make it uncompetitive at ¥400K+.",above:true,nc:"var(--red)"},
  {yr:"2018",t:"The Deal",d:"July: Giga Shanghai negotiated. WFOE structure agreed. 864,885 sqm plot secured in Lingang FTZ.",above:false,nc:"var(--red)"},
  {yr:"2019",t:"Record Build",d:"$1.6B state loan. Factory built in <12 months. First delivery Dec 2019. First wholly foreign-owned EV plant.",above:true,nc:"var(--red)"},
  {yr:"2020",t:"13% Share",d:"200K units. Captures 13% of China EV market in year one. Rapid scaling exceeds projections.",above:false,nc:"var(--red)"},
  {yr:"2022",t:"Data Crisis",d:"COVID shutdowns. Military data ban. 2nd assembly line blocked by regulators. 710K units despite disruptions.",above:true,nc:"var(--red)"},
  {yr:"2023",t:"Peak Output",d:"947K deliveries. 51% global Tesla output. Data security cert granted. Exports to 60+ markets.",above:false,nc:"var(--gold)"},
  {yr:"2024–25",t:"Headwinds",d:"BYD overtakes globally. Margin 28%→13.6%. Price war. 4M+ cumulative units. Strategic reckoning.",above:true,nc:"var(--red-dim)"},
];

const forces=[
  {name:"Competitive Rivalry",rating:"EXTREME",col:"var(--red)",pct:100,body:"BYD, Xpeng, NIO, Xiaomi, Li Auto — all well-funded, fast-iterating, government-supported. Price war initiated 2023 has structurally compressed margins across the sector."},
  {name:"Buyer Power",rating:"HIGH",col:"var(--amber)",pct:75,body:"Chinese EV buyers are tech-savvy, price-sensitive, and increasingly nationalistic. Tesla's software moat is shrinking as local competitors catch up rapidly."},
  {name:"Supplier Power",rating:"MODERATE",col:"var(--gold)",pct:50,body:"Battery dependency on CATL creates leverage, but deep integration and multi-sourcing strategies (LG, BYD Blade) are actively diluting supplier risk over time."},
  {name:"New Entrants",rating:"HIGH",col:"var(--amber)",pct:75,body:"Xiaomi's market debut proves entry barriers are low. Any Chinese tech firm with capital and brand equity can challenge EV incumbents in this structurally open market."},
  {name:"Substitutes",rating:"LOW",col:"var(--green)",pct:20,body:"Within EVs: limited. Tesla's energy ecosystem (Megapack, Powerwall, FSD) creates defensive breadth that pure-play automakers cannot replicate easily."},
];

const pestle=[
  {l:"P",lbl:"Political",text:"US-China tension creates involuntary concentration risk. Tesla is caught between two superpowers' industrial policies simultaneously.",col:"#E31E24",preview:"Geopolitical risk escalating"},
  {l:"E",lbl:"Economic",text:"RMB depreciation risk. Price wars compress margins. State subsidies distort competitor cost structures Tesla cannot access or match.",col:"#C8A84B",preview:"Macro headwinds building"},
  {l:"S",lbl:"Social",text:"Rising Chinese EV brand patriotism. Viral Auto Shanghai 2021 protest damaged consumer trust significantly and durably.",col:"#E8A020",preview:"Consumer sentiment shifting"},
  {l:"T",lbl:"Technology",text:"China AI regulations evolving rapidly. FSD localization requires MIIT approval. Domestic rivals (Huawei, Xpeng) advancing at comparable speed.",col:"#3A8ACD",preview:"FSD approval is the prize"},
  {l:"L",lbl:"Legal",text:"Cybersecurity Law, Data Security Law, PIPL create compliance overhead and created military bans until 2024 certification was achieved.",col:"#20A8A0",preview:"Data sovereignty non-negotiable"},
  {l:"E",lbl:"Environmental",text:"China's carbon neutrality 2060 target perfectly aligns with Tesla's mission — creating structural tailwind for Megapack & energy business.",col:"#2EA84A",preview:"Carbon neutral 2060 tailwind"},
];

const challenges=[
  {lbl:"PEOPLE & CULTURE",severity:"HIGH",title:"Consumer Trust Deficit",col:"#E31E24",
   issues:[
    {t:"D2C Model Friction",b:"Chinese buyers conditioned by dealer networks. Tesla's direct-sales + OTA model requires fundamental consumer re-education at scale."},
    {t:"Brand Erosion via Price Cuts",b:"6 price reductions in 18 months. Early buyers felt betrayed. Social media backlash amplified brand damage nationally."},
    {t:"Auto Shanghai 2021 Protest",b:"Viral brake protest at Shanghai Auto Show. Regulatory investigation. Government-mandated recall. Consumer trust gap exposed publicly."},
    {t:"Localization Gap",b:"WeChat integration, Baidu maps, Mandarin NLP all lagged domestic competitors — perceived as a foreign-built car."},
   ]},
  {lbl:"OPERATIONS & REGULATION",severity:"CRITICAL",title:"Regulatory & Data Risk",col:"#C8A84B",
   issues:[
    {t:"Data Sovereignty Laws",b:"Cybersecurity & Data Security Law require local data storage. Military zone bans persisted until 2024 security certification."},
    {t:"2nd Assembly Line Blocked",b:"Regulator approval for capacity expansion delayed by years — a structural constraint on Tesla's China growth ceiling."},
    {t:"COVID Disruption (2022)",b:"Shanghai lockdown shut Giga for 3+ weeks. Lost 50K+ units. Exposed the strategic cost of single-site concentration risk."},
    {t:"US Chip Dependency",b:"Nvidia chips and US software require export licenses. Heightens geopolitical supply chain fragility in an escalating trade war."},
   ]},
  {lbl:"COMPETITION & STRATEGY",severity:"EXTREME",title:"Market Control Illusion",col:"#E8A020",
   issues:[
    {t:"BYD Overtook Tesla Globally",b:"2024: BYD sold more EVs globally. In China, BYD outsells Tesla roughly 4:1 across all price segments combined."},
    {t:"Margin War",b:"Gross auto margin: 28% (2022) → 13.6% (Q3 2024). Price war initiated by Tesla, exploited structurally by rivals with lower cost bases."},
    {t:"Xiaomi SU7 Shock",b:"90,000 SU7 orders in 24 hours at launch. Proved Tesla's premium position is attackable by non-automotive brand challengers."},
    {t:"FSD Regulatory Barrier",b:"Full Self-Driving requires MIIT approval in China. Domestic rivals (Huawei ADS, Xpeng XNGP) advancing at comparable speed."},
   ]},
];

const swotData=[
  {icon:"S",lbl:"Strengths",col:"#2EA84A",
   points:["Only foreign automaker with China data security certification (2024)","Giga Shanghai: 51% of global Tesla output at lowest cost-per-unit","Brand premium: aspirational positioning vs local EVs persists","Integrated energy ecosystem: vehicles + Megapack + Powerwall + FSD","Dojo + FSD data moat: billions of miles of training data advantage"]},
  {icon:"W",lbl:"Weaknesses",col:"#E31E24",
   points:["Gross margin collapsed 14.4pp in 24 months — pricing power eroded","No JV partner = no political cover in regulatory disputes","Slow localization: WeChat, Baidu, Mandarin NLP behind competitors","Single-factory concentration amplifies shutdown risk","Musk's US political prominence creates Chinese consumer resistance"]},
  {icon:"O",lbl:"Opportunities",col:"#3A8ACD",
   points:["FSD monetization in China: 1.4B population, highest adoption potential","Megapack energy storage: China 2060 carbon neutral = multi-decade tailwind","Optimus humanoid: manufacturing automation at Giga Shanghai","Lower-cost model (<¥200K) to compete in volume sweet spot","Battery technology licensing to Chinese partners for diversification"]},
  {icon:"T",lbl:"Threats",col:"#E8A020",
   points:["BYD vertical integration — cost floor Tesla cannot structurally match","US export controls on chips: Nvidia restriction escalation risk","Chinese government preference shifting to domestic champions","Geopolitical decoupling could trigger asset seizure scenario","Xiaomi, Huawei entering premium segment — brand moat erosion"]},
];

const towsData=[
  {quad:"SO",label:"SO Strategy",subtitle:"Leverage Strengths → Seize Opportunities",col:"#2EA84A",tabLabel:"SO — Seize",
   strats:[
    {n:"01",t:"FSD Accelerated Monetization",b:"Leverage 2024 data certification to push MIIT approval of FSD in China. First-to-market premium software revenue of $3K–$15K per vehicle, zero COGS."},
    {n:"02",t:"Megapack as Standalone Business",b:"Deploy Megapack independently targeting China's grid operators. Carbon neutral 2060 alignment = multi-decade revenue stream independent of vehicle sales."},
    {n:"03",t:"Optimus at Giga Shanghai",b:"Use manufacturing scale + AI capabilities to deploy humanoid robots at Shanghai — showcasing AI-manufacturing leadership and creating a $100B+ revenue opportunity."},
   ]},
  {quad:"ST",label:"ST Strategy",subtitle:"Use Strengths to Neutralize Threats",col:"#E8A020",tabLabel:"ST — Defend",
   strats:[
    {n:"01",t:"Multi-Source Battery Strategy",b:"Reduce CATL dependency via BYD Blade, Panasonic, and POSCO diversification. Remove single-supplier leverage point before a geopolitical crisis forces the issue."},
    {n:"02",t:"AI Differentiation Moat",b:"FSD data volume + Dojo training = sustainable technology leadership that BYD's vertical integration model alone cannot replicate in the near term."},
    {n:"03",t:"Geopolitical Risk Hedging",b:"Expand export base from Shanghai beyond China-proximate markets. Dilute China revenue concentration below 25% of global mix as a strategic buffer."},
   ]},
  {quad:"WO",label:"WO Strategy",subtitle:"Fix Weaknesses via Opportunities",col:"#3A8ACD",tabLabel:"WO — Transform",
   strats:[
    {n:"01",t:"Affordable Model for Volume",b:"Launch sub-¥200K model using Giga Shanghai cost base. Recover market share while competing directly in BYD's core volume segment where Tesla currently has no product."},
    {n:"02",t:"Local R&D Partnership",b:"Partner with Baidu/Alibaba for Mandarin AI integration. Address the localization gap while simultaneously building regulatory political capital with key stakeholders."},
    {n:"03",t:"Margin Recovery via Software",b:"Deploy OTA software features as premium add-ons. Rebuild price-quality perception without further MSP cuts that permanently train buyers to wait for the next reduction."},
   ]},
  {quad:"WT",label:"WT Strategy",subtitle:"Defensive Strategic Moves",col:"#E31E24",tabLabel:"WT — Protect",
   strats:[
    {n:"01",t:"China Governance Ring-Fence",b:"Establish independent China entity with local leadership. Reduce Elon Musk exposure in Chinese media. Political insulation buffer takes years to build — start now."},
    {n:"02",t:"Capacity Export Shift",b:"Redirect Giga Shanghai excess capacity to APAC/Europe export. Reduce China-domestic market dependency below 40% of Shanghai output to dilute concentration risk."},
    {n:"03",t:"Premium Brand Rebuilding",b:"Freeze price cuts. Rebuild aspirational positioning. Use Cybertruck/Roadster halo effect in Chinese media to restore brand equity damaged by the 2022–2024 price war."},
   ]},
];

const deliveries=[{yr:"2019",val:30},{yr:"2020",val:200},{yr:"2021",val:484},{yr:"2022",val:710},{yr:"2023",val:947},{yr:"2024",val:917}];
const margins=[{yr:"2022 PEAK",val:28,pct:100,col:"var(--green)"},{yr:"2023",val:18.2,pct:65,col:"var(--gold)"},{yr:"Q3 2024",val:13.6,pct:48,col:"var(--red)"}];
const prices=[{name:"BYD Qin L",val:119.8,col:"var(--green)"},{name:"Xpeng Mona M03",val:119.8,col:"var(--blue)"},{name:"Xiaomi SU7",val:215,col:"var(--teal)"},{name:"Tesla Model 3",val:235.5,col:"var(--red)"},{name:"Tesla Model Y",val:263.5,col:"var(--red-dim)"}];
const finKpis=[
  {num:"51%",lbl:"Global Production",sub:"Shanghai outproduces CA, TX & Berlin combined",col:"var(--red)"},
  {num:"29.6%",lbl:"Global Deliveries",sub:"China = Tesla's most critical single market",col:"var(--gold)"},
  {num:"60+",lbl:"Export Markets",sub:"Shanghai = true global manufacturing hub",col:"var(--blue)"},
  {num:"4M+",lbl:"Cumulative Units",sub:"Dec 2025 milestone in just 6 years",col:"var(--green)"},
];

const recs=[
  {n:"01",pri:"CRITICAL",horizon:"0–12 M",col:"var(--red)",pc:"badge-crit",t:"Accelerate FSD Regulatory Clearance",b:"Deploy dedicated China regulatory team to secure MIIT autonomous driving certification. FSD monetization is the highest-ROI action available — $3,000–$15,000 per vehicle, zero COGS.",impact:"VERY HIGH",feas:"MEDIUM"},
  {n:"02",pri:"CRITICAL",horizon:"0–18 M",col:"var(--red)",pc:"badge-crit",t:"Freeze Price Cuts — Rebuild Premium Brand",b:"Establish a ¥235K price floor on Model 3. Reinvest in brand equity via content, Cybertruck visibility, and after-sales experience. Price wars destroy margin without guaranteeing share.",impact:"HIGH",feas:"HIGH"},
  {n:"03",pri:"HIGH",horizon:"12–24 M",col:"var(--gold)",pc:"badge-high",t:"Launch Affordable China-Specific Model",b:"Develop sub-¥200K EV using Giga Shanghai cost base. Targets BYD's Seagull/Qin L volume segment. Required to maintain relevance in China's mass-market sweet spot.",impact:"VERY HIGH",feas:"HIGH"},
  {n:"04",pri:"HIGH",horizon:"12–24 M",col:"var(--gold)",pc:"badge-high",t:"Diversify Supply Chain Beyond CATL",b:"Dual-source batteries: CATL (50%) + BYD Blade + LG/Panasonic (30%) + POSCO/others (20%). Eliminate single-supplier leverage point before geopolitical crisis forces the issue.",impact:"HIGH",feas:"HIGH"},
  {n:"05",pri:"MEDIUM",horizon:"18–36 M",col:"var(--blue)",pc:"badge-med",t:"Establish Independent China Governance",b:"Create autonomous China subsidiary board with Chinese independent directors. Reduce Musk exposure in Chinese media. Political insulation is strategic capital that takes years to build.",impact:"HIGH",feas:"MEDIUM"},
  {n:"06",pri:"MEDIUM",horizon:"24–48 M",col:"var(--blue)",pc:"badge-med",t:"Deploy Megapack as Standalone China Business",b:"Establish Tesla Energy China as a B2B entity targeting grid operators, industrial parks, and renewable developers. China 2060 commitment creates a multi-decade structural tailwind.",impact:"VERY HIGH",feas:"HIGH"},
];

const learnings=[
  {n:"01",col:"var(--red)",t:"Market Access ≠ Market Control",b:"Winning entry conditions — state financing, WFOE structure, regulatory approval — do not guarantee sustainable competitive position. Entry enablers can become long-term structural constraints."},
  {n:"02",col:"var(--gold)",t:"Concentration Risk Is Strategic, Not Operational",b:"51% global output in a single geopolitical jurisdiction is a board-level strategic risk. Diversification must be planned before the crisis, not during it."},
  {n:"03",col:"var(--blue)",t:"First-Mover Advantage Decays in Funded Markets",b:"China's state-backed competitors benefit from an asymmetric subsidy floor Tesla cannot access. Time-to-market leads erode faster when rivals face different cost structures."},
  {n:"04",col:"var(--amber)",t:"Price Wars Destroy Brand Before Competitors",b:"Tesla's 2022–2024 cuts failed to dislodge BYD while permanently shifting consumer expectations. Competing on price against government-backed rivals is rarely sustainable."},
  {n:"05",col:"var(--teal)",t:"AI Is the Only Sustainable Moat in Hardware",b:"Any hardware advantage is replicable in China within 24 months. Software (FSD), AI infrastructure (Dojo), and robotics (Optimus) are the only structural competitive advantages."},
];

// ═══════════════════════════════════════════════════════
// RENDER
// ═══════════════════════════════════════════════════════

// Exec cards
const execEl = document.getElementById('exec-grid');
execCards.forEach(c => {
  const d = document.createElement('div');
  d.className = `exec-card ${c.cl}`;
  d.innerHTML = `<div class="ec-n">${c.n}</div><div class="ec-lbl">${c.lbl}</div><div class="ec-divider"></div><div class="ec-body">${c.body}</div>`;
  execEl.appendChild(d);
});

// Market KPIs
const mktEl = document.getElementById('mkt-data');
mktKpis.forEach(k => {
  const d = document.createElement('div');
  d.className = 'mkt-kpi';
  d.style.borderLeft = `3px solid ${k.col}`;
  d.innerHTML = `<div class="mkn" style="color:${k.col}">${k.num}</div><div class="mkt-kpi-right"><div class="lbl">${k.lbl}</div><div class="sub">${k.sub}</div></div>`;
  mktEl.appendChild(d);
});

// Competitors
const compEl = document.getElementById('comp-rows');
competitors.forEach(c => {
  const d = document.createElement('div');
  d.className = 'comp-row' + (c.hl?' highlight':'');
  d.innerHTML = `<div><div class="cr-name" style="${c.hl?'color:var(--red)':''}">${c.name}</div><div class="cr-pos">${c.pos}</div></div><div class="cr-price">${c.price}</div><div class="cr-note">${c.note}</div><div></div>`;
  compEl.appendChild(d);
});

// Drivers
const drvEl = document.getElementById('drivers-grid');
drivers.forEach(d => {
  const div = document.createElement('div');
  div.className = 'driver-card';
  div.innerHTML = `<div style="position:absolute;top:0;left:0;right:0;height:3px;background:${d.col}"></div><div class="dc-num">${d.n}</div><div class="dc-title" style="color:${d.col}">${d.t}</div><div class="dc-body">${d.b}</div>`;
  drvEl.appendChild(div);
});

// Timeline
const tlEl = document.getElementById('timeline-track');
tlEvents.forEach((e,i) => {
  const item = document.createElement('div');
  item.className = 'tl-item';
  const cardHtml = `<div class="tl-card"><div class="tl-year" style="color:${e.nc}">${e.yr}</div><div class="tl-title">${e.t}</div>${e.d}</div>`;
  if (e.above) {
    item.innerHTML = `<div class="tl-above">${cardHtml}</div><div class="tl-connector"><div class="tl-line"></div></div><div class="tl-node" style="background:${e.nc}"><div class="tl-node-inner"></div></div><div style="min-height:140px"></div>`;
  } else {
    item.innerHTML = `<div style="min-height:140px"></div><div class="tl-node" style="background:${e.nc}"><div class="tl-node-inner"></div></div><div class="tl-connector"><div class="tl-line"></div></div><div class="tl-below">${cardHtml}</div>`;
  }
  tlEl.appendChild(item);
});

// Forces (accordion)
const forceEl = document.getElementById('forces-list');
forces.forEach(f => {
  const d = document.createElement('div');
  d.className = 'force-row';
  d.style.position = 'relative';
  d.innerHTML = `
    <div class="force-header">
      <span class="force-name">${f.name}</span>
      <span class="force-rating" style="color:${f.col}">${f.rating}</span>
      <span class="force-arrow">▼</span>
      <div class="force-bar-bg"></div>
      <div class="force-fill" style="background:${f.col};width:0" data-pct="${f.pct}"></div>
    </div>
    <div class="force-body"><div class="force-body-inner">${f.body}</div></div>`;
  d.addEventListener('click', () => {
    const isOpen = d.classList.contains('open');
    forceEl.querySelectorAll('.force-row').forEach(r => r.classList.remove('open'));
    if (!isOpen) d.classList.add('open');
  });
  forceEl.appendChild(d);
});

// PESTLE (toggle expand)
const pestleEl = document.getElementById('pestle-grid');
pestle.forEach(p => {
  const d = document.createElement('div');
  d.className = 'pestle-item';
  d.innerHTML = `<div class="pestle-icon" style="background:${p.col}">${p.l}</div><div><div class="pestle-lbl" style="color:${p.col}">${p.lbl}</div><div class="pestle-preview">${p.preview}</div><div class="pestle-text">${p.text}</div></div>`;
  d.addEventListener('click', () => d.classList.toggle('active'));
  pestleEl.appendChild(d);
});

// Challenges
const challEl = document.getElementById('challenges-grid');
challenges.forEach(c => {
  const col = document.createElement('div');
  col.className = 'challenge-col';
  const issues = c.issues.map(iss => `
    <li class="issue-item">
      <div class="issue-header">
        <div class="issue-dot" style="background:${c.col}"></div>
        <div class="issue-title">${iss.t}</div>
        <span class="issue-chevron">▼</span>
      </div>
      <div class="issue-body">${iss.b}</div>
    </li>`).join('');
  col.innerHTML = `
    <div class="challenge-col-hdr" style="border-top:3px solid ${c.col}">
      <div class="ch-severity" style="color:${c.col}">${c.severity}</div>
      <div class="ch-label">${c.lbl}</div>
      <div class="ch-title">${c.title}</div>
      <div class="ch-divider" style="background:${c.col}"></div>
    </div>
    <ul class="issue-list">${issues}</ul>`;
  col.querySelectorAll('.issue-item').forEach(item => {
    item.addEventListener('click', () => {
      const isOpen = item.classList.contains('open');
      col.querySelectorAll('.issue-item').forEach(i => i.classList.remove('open'));
      if (!isOpen) item.classList.add('open');
    });
  });
  challEl.appendChild(col);
});

// SWOT — Flip cards
const swotEl = document.getElementById('swot-grid');
swotData.forEach(q => {
  const div = document.createElement('div');
  div.className = 'swot-flip';
  const pts = q.points.map(p => `<li class="sb-points-item"><span class="sb-bullet" style="color:${q.col}">■</span>${p}</li>`).join('');
  div.innerHTML = `
    <div class="swot-flip-inner">
      <div class="swot-front" style="--acc:${q.col}">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:${q.col}"></div>
        <div class="sf-icon" style="background:${q.col}">${q.icon}</div>
        <div class="sf-lbl" style="color:${q.col}">${q.lbl}</div>
        <div class="sf-count">${q.points.length} strategic points identified</div>
        <div style="font-size:.8rem;color:var(--muted);line-height:1.6;margin-top:.5rem">${q.points[0]}...</div>
        <div class="sf-hint">Click to reveal all →</div>
      </div>
      <div class="swot-back">
        <div style="position:absolute;top:0;left:0;right:0;height:3px;background:${q.col}"></div>
        <div class="swot-back-title" style="color:${q.col}">${q.icon} · ${q.lbl.toUpperCase()}</div>
        <ul class="sb-points" style="list-style:none;padding:0">${pts}</ul>
        <div class="flip-back-hint">← Click to flip back</div>
      </div>
    </div>`;
  div.addEventListener('click', () => div.classList.toggle('flipped'));
  swotEl.appendChild(div);
});

// TOWS — Tabs + expandable cards
const towsTabs = document.getElementById('tows-tabs');
const towsPanels = document.getElementById('tows-panels');

towsData.forEach((td, i) => {
  // Tab
  const tab = document.createElement('button');
  tab.className = 'tows-tab' + (i===0?' active':'');
  tab.style.cssText = i===0?`color:var(--white);border-bottom-color:${td.col}`:'';
  tab.textContent = td.tabLabel;
  tab.addEventListener('click', () => {
    document.querySelectorAll('.tows-tab').forEach((t,j) => {
      t.classList.toggle('active', j===i);
      t.style.cssText = j===i?`color:var(--white);border-bottom-color:${towsData[j].col}`:'';
    });
    document.querySelectorAll('.tows-panel').forEach((p,j) => p.classList.toggle('active', j===i));
  });
  towsTabs.appendChild(tab);

  // Panel
  const panel = document.createElement('div');
  panel.className = 'tows-panel' + (i===0?' active':'');
  panel.innerHTML = `<div style="grid-column:1/-1;font-family:var(--ff-mono);font-size:.7rem;color:${td.col};letter-spacing:.12em;text-transform:uppercase;font-weight:700;margin-bottom:.2rem">${td.label} — ${td.subtitle}</div>`;
  td.strats.forEach(st => {
    const card = document.createElement('div');
    card.className = 'tq-card';
    card.innerHTML = `
      <div style="position:absolute;top:0;left:0;right:0;height:2px;background:${td.col}"></div>
      <div class="tq-num" style="color:${td.col}">${st.n}</div>
      <div class="tq-title">${st.t}</div>
      <div class="tq-body">${st.b}</div>
      <div class="tq-hint">▼ Click to read strategy</div>`;
    card.addEventListener('click', () => {
      const isOpen = card.classList.contains('open');
      panel.querySelectorAll('.tq-card').forEach(c => c.classList.remove('open'));
      if (!isOpen) card.classList.add('open');
    });
    panel.appendChild(card);
  });
  towsPanels.appendChild(panel);
});

// Delivery chart
const chartEl = document.getElementById('delivery-chart');
const maxVal = Math.max(...deliveries.map(d=>d.val));
deliveries.forEach(d => {
  const pct = (d.val/maxVal)*85;
  const item = document.createElement('div');
  item.className = 'bar-item';
  item.innerHTML = `<div class="bar-fill" data-target="${pct}" data-tip="${d.val}K units" style="height:0"><span class="bar-val">${d.val}</span></div><span class="bar-yr">${d.yr}</span>`;
  chartEl.appendChild(item);
});

// Margin chart
const marginEl = document.getElementById('margin-chart');
margins.forEach(m => {
  const row = document.createElement('div');
  row.className = 'margin-row';
  row.innerHTML = `<span class="margin-label">${m.yr}</span><div class="margin-track"><div class="margin-fill" style="background:${m.col}" data-target="${m.pct}"></div></div><span class="margin-val" style="color:${m.col}">${m.val}%</span>`;
  marginEl.appendChild(row);
});

// Price bars
const priceEl = document.getElementById('price-bars');
const maxP = 280;
prices.forEach(p => {
  const pct = (p.val/maxP)*100;
  const row = document.createElement('div');
  row.className = 'price-row';
  row.innerHTML = `<span class="price-name">${p.name}</span><div class="price-track"><div class="price-fill" style="background:${p.col}" data-target="${pct}"></div></div><span style="font-family:var(--ff-mono);font-size:.68rem;color:${p.col};text-align:right">${p.val}</span>`;
  priceEl.appendChild(row);
});

// Fin KPIs
const kpiEl = document.getElementById('fin-kpis');
finKpis.forEach(k => {
  const d = document.createElement('div');
  d.className = 'fkpi';
  d.innerHTML = `<div style="position:absolute;top:0;left:0;right:0;height:3px;background:${k.col}"></div><div class="fkpi-num" style="color:${k.col}">${k.num}</div><div class="fkpi-lbl">${k.lbl}</div><div class="fkpi-sub">${k.sub}</div>`;
  kpiEl.appendChild(d);
});

// Recs
const recsEl = document.getElementById('recs-grid');
recs.forEach(r => {
  const d = document.createElement('div');
  d.className = 'rec-card';
  d.innerHTML = `
    <div style="position:absolute;top:0;left:0;right:0;height:3px;background:${r.col}"></div>
    <div class="rec-hdr">
      <span class="rec-n" style="color:${r.col}">${r.n}</span>
      <div class="rec-badges"><span class="badge ${r.pc}">${r.pri}</span><span class="badge" style="background:var(--card2);color:var(--muted)">${r.horizon}</span></div>
    </div>
    <div class="rec-title">${r.t}</div>
    <div class="rec-expand-hint" style="font-family:var(--ff-mono);font-size:.62rem;color:var(--dim);margin-top:.3rem">▼ Click to read full rationale</div>
    <div class="rec-body">${r.b}</div>
    <div class="rec-meta"><span>Impact: <strong style="color:${r.col}">${r.impact}</strong></span><span>Feasibility: ${r.feas}</span></div>`;
  d.addEventListener('click', () => d.classList.toggle('active'));
  recsEl.appendChild(d);
});

// Learnings
const learnEl = document.getElementById('learnings-grid');
learnings.forEach(l => {
  const d = document.createElement('div');
  d.className = 'learning-item';
  d.style.setProperty('--lc', l.col);
  d.innerHTML = `
    <div style="position:absolute;top:0;left:0;right:0;height:2px;background:${l.col}"></div>
    <div class="li-num" style="background:${l.col}">${l.n}</div>
    <div class="li-t">${l.t}</div>
    <div class="li-hint" style="font-family:var(--ff-mono);font-size:.6rem;color:var(--dim)">▼ Click to expand</div>
    <div class="li-b">${l.b}</div>`;
  d.addEventListener('click', () => {
    const isOpen = d.classList.contains('active');
    learnEl.querySelectorAll('.learning-item').forEach(i => i.classList.remove('active'));
    if (!isOpen) d.classList.add('active');
  });
  learnEl.appendChild(d);
});

// ═══════════════════════════════════════════════════════
// SCROLL & INTERSECTION OBSERVERS
// ═══════════════════════════════════════════════════════

// Progress bar
window.addEventListener('scroll', () => {
  const h = document.documentElement;
  const pct = (window.scrollY / (h.scrollHeight - h.clientHeight)) * 100;
  document.getElementById('progress-bar').style.width = pct + '%';
  document.getElementById('main-nav').classList.toggle('scrolled', window.scrollY > 60);
});

// Reveal observer
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (!e.isIntersecting) return;
    e.target.classList.add('visible');
    // Animate bars
    e.target.querySelectorAll('.bar-fill[data-target]').forEach(b => {
      setTimeout(() => { b.style.height = b.dataset.target + '%'; }, 200);
    });
    e.target.querySelectorAll('.margin-fill[data-target]').forEach(b => {
      setTimeout(() => { b.style.width = b.dataset.target + '%'; }, 250);
    });
    e.target.querySelectorAll('.price-fill[data-target]').forEach(b => {
      setTimeout(() => { b.style.width = b.dataset.target + '%'; }, 300);
    });
    e.target.querySelectorAll('.force-fill[data-pct]').forEach(b => {
      setTimeout(() => { b.style.width = b.dataset.pct + '%'; }, 400);
    });
  });
}, { threshold: 0.07, rootMargin: '0px 0px -50px 0px' });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

// Also trigger chart animations when fin-grid comes into view
new IntersectionObserver(entries => {
  if (!entries[0].isIntersecting) return;
  document.querySelectorAll('.bar-fill[data-target]').forEach(b => {
    setTimeout(() => { b.style.height = b.dataset.target + '%'; }, 100);
  });
  document.querySelectorAll('.margin-fill[data-target]').forEach(b => {
    setTimeout(() => { b.style.width = b.dataset.target + '%'; }, 180);
  });
  document.querySelectorAll('.price-fill[data-target]').forEach(b => {
    setTimeout(() => { b.style.width = b.dataset.target + '%'; }, 250);
  });
}, { threshold: 0.1 }).observe(document.getElementById('financial'));

// Nav active state
const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-links a');
new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (!e.isIntersecting) return;
    navLinks.forEach(a => a.classList.remove('active'));
    const lnk = document.querySelector(`.nav-links a[href="#${e.target.id}"]`);
    if (lnk) lnk.classList.add('active');
  });
}, { rootMargin:'-40% 0px -55% 0px' }).observe;
sections.forEach(s => {
  new IntersectionObserver(entries => {
    if (!entries[0].isIntersecting) return;
    navLinks.forEach(a => a.classList.remove('active'));
    const lnk = document.querySelector(`.nav-links a[href="#${s.id}"]`);
    if (lnk) lnk.classList.add('active');
  }, { rootMargin:'-40% 0px -55% 0px' }).observe(s);
});

// Synthesis flow — click nodes to jump to source sections
document.querySelectorAll('.sf-node').forEach(node => {
  node.addEventListener('click', () => {
    const target = node.dataset.target;
    if (target) {
      document.querySelectorAll('.sf-node').forEach(n => n.classList.remove('active'));
      node.classList.add('active');
      const el = document.getElementById(target);
      if (el) {
        setTimeout(() => {
          el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }, 200);
      }
    }
  });
});

// Risk matrix dots — keyboard accessible
document.querySelectorAll('.risk-dot').forEach(dot => {
  dot.setAttribute('tabindex', '0');
  dot.setAttribute('role', 'button');
});

// Switching trigger cards — subtle hover engagement
document.querySelectorAll('.switch-trigger').forEach(trig => {
  trig.addEventListener('mouseenter', () => trig.style.borderColor = 'var(--gold)');
  trig.addEventListener('mouseleave', () => trig.style.borderColor = '');
});
</script>

<!-- ELON MUSK WOBBLE FINALE -->
<div class="elon-section">
  <div class="elon-tag">The Visionary Behind It All</div>
  <div class="elon-quote">"The factory is the product. China was proof."</div>
  <div class="elon-wobble-wrap">
    <img class="elon-face-img" src="data:image/jpeg;base64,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" alt="Elon Musk" />
  </div>
  <div class="elon-caption">Elon Musk &nbsp;·&nbsp; Chief Executive Officer, Tesla Inc.</div>
  <div class="elon-stars">★ ★ ★ ★ ★</div>
  <div class="elon-sub">"Sometimes you win, sometimes you learn — and sometimes you build a Gigafactory in 357 days and change the entire auto industry. Then you go on X and post memes about it."</div>
</div>

</body>
</html>
