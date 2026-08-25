<!DOCTYPE html>
<html lang="en" dir="ltr">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Development &amp; Projects — Portfolio Control Dashboard</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Condensed:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#0A0D11;--panel:#131A23;--panel2:#1A222D;--panel3:#212B37;
  --line:#2C3846;--line2:#3B4A5C;
  --text:#E8EDF3;--muted:#9AA7B5;--dim:#7A8794;
  --brass:#D4AE3A;--red:#EE6A60;--amber:#E5B052;--green:#4FB489;--blue:#6D9FD4;--violet:#9A89CE;
  --disp:"IBM Plex Sans Condensed","Helvetica Neue",Arial,sans-serif;
  --body:"IBM Plex Sans",system-ui,-apple-system,sans-serif;
  --mono:"IBM Plex Mono",ui-monospace,SFMono-Regular,Menlo,monospace;
}
*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{background:var(--ink);color:var(--text);font-family:var(--body);font-size:14px;line-height:1.6;-webkit-font-smoothing:antialiased}
.wrap{max-width:1560px;margin:0 auto;padding:0 22px 90px}
header.mast{border-bottom:1px solid var(--line);padding:26px 0 18px}
.mast-top{display:flex;flex-wrap:wrap;gap:18px;align-items:flex-end;justify-content:space-between}
.eyebrow{font-family:var(--disp);font-size:11.5px;letter-spacing:.2em;text-transform:uppercase;color:var(--brass);font-weight:700}
h1{font-family:var(--disp);font-weight:700;font-size:clamp(26px,3.4vw,40px);margin:7px 0 6px;line-height:1.08}
.sub{color:var(--muted);font-size:13.5px;max-width:66ch}
.asof{text-align:right;font-family:var(--mono);font-size:11px;color:var(--dim);line-height:1.85}
.asof b{color:var(--text);font-weight:500}
nav.tabs{display:flex;flex-wrap:wrap;border-bottom:1px solid var(--line2);position:sticky;top:0;background:var(--ink);z-index:60}
nav.tabs button{appearance:none;background:none;border:0;border-bottom:2px solid transparent;color:var(--muted);font-family:var(--disp);font-size:12.5px;font-weight:600;letter-spacing:.09em;text-transform:uppercase;padding:14px 14px;cursor:pointer;white-space:nowrap}
nav.tabs button:hover{color:var(--text)}
nav.tabs button[aria-selected="true"]{color:var(--brass);border-bottom-color:var(--brass)}
nav.tabs button:focus-visible{outline:2px solid var(--blue);outline-offset:-2px}
.pane{display:none;padding-top:28px}
.pane.on{display:block}
.sect{margin:0 0 34px}
.sect-h{display:flex;align-items:baseline;gap:12px;margin:0 0 12px;flex-wrap:wrap}
.sect-h h2{font-family:var(--disp);font-size:15.5px;font-weight:700;letter-spacing:.11em;text-transform:uppercase;margin:0}
.sect-h .rule{flex:1;min-width:20px;height:1px;background:var(--line)}
.sect-h .note{font-family:var(--mono);font-size:10.5px;color:var(--dim)}
.lede{color:var(--muted);font-size:13.5px;margin:0 0 16px;max-width:100ch}
.card{background:var(--panel);border:1px solid var(--line);border-radius:4px}
.pad{padding:18px 20px}
.grid{display:grid;gap:14px}
.g4{grid-template-columns:repeat(4,1fr)}
.g3{grid-template-columns:repeat(3,1fr)}
.g2{grid-template-columns:repeat(2,1fr)}
@media(max-width:1080px){.g4{grid-template-columns:repeat(2,1fr)}.g3,.g2{grid-template-columns:1fr}}
@media(max-width:640px){.g4{grid-template-columns:1fr}}
.kpi{background:var(--panel);border:1px solid var(--line);border-left:3px solid var(--line2);border-radius:4px;padding:15px 17px}
.kpi.k-red{border-left-color:var(--red)}.kpi.k-amber{border-left-color:var(--amber)}
.kpi.k-green{border-left-color:var(--green)}.kpi.k-brass{border-left-color:var(--brass)}
.kpi.k-blue{border-left-color:var(--blue)}.kpi.k-grey{border-left-color:var(--line2)}
.kpi .lbl{font-family:var(--disp);font-size:11px;letter-spacing:.13em;text-transform:uppercase;color:var(--muted);font-weight:600}
.kpi .val{font-family:var(--mono);font-size:23px;font-weight:500;margin:7px 0 4px;word-break:break-word}
.kpi .val small{font-size:12px;color:var(--muted);font-weight:400}
.kpi .foot{font-size:12px;color:var(--dim);line-height:1.55}
.scroll{overflow-x:auto;border:1px solid var(--line);border-radius:4px;background:var(--panel)}
table{width:100%;border-collapse:collapse;font-size:13px}
thead th{font-family:var(--disp);font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--text);font-weight:700;text-align:left;padding:13px 12px;background:var(--panel3);border-bottom:2px solid var(--line2);vertical-align:bottom;line-height:1.35}
tbody td{padding:12px 12px;border-bottom:1px solid var(--line);vertical-align:top;line-height:1.55}
tbody tr:nth-child(even) td{background:rgba(255,255,255,.018)}
tbody tr:hover td{background:rgba(109,159,212,.07)}
td.n,th.n{text-align:right;font-family:var(--mono);font-variant-numeric:tabular-nums;white-space:nowrap}
tfoot td{border-top:2px solid var(--line2);border-bottom:0;font-weight:700;background:var(--panel3);padding:13px 12px}
.pname{font-weight:600;white-space:nowrap}
.ploc{color:var(--dim);font-size:11.5px;display:block;font-family:var(--mono);white-space:nowrap;font-weight:400}
.wrapcell{white-space:normal;min-width:190px}
.t-score{min-width:1120px}.t-fin{min-width:1000px}.t-sched{min-width:1080px}
.t-slip{min-width:880px}.t-man{min-width:780px}.t-pkg{min-width:1040px}
.t-ho{min-width:1180px}.t-hzn{min-width:780px}.t-dq{min-width:1180px}.t-mit{min-width:960px}
.t-cls{min-width:1100px}.t-rev{min-width:1140px}
.chip{display:inline-block;font-family:var(--disp);font-size:10.5px;font-weight:700;letter-spacing:.07em;text-transform:uppercase;padding:3px 8px;border-radius:3px;border:1px solid;white-space:nowrap}
.c-red{color:var(--red);border-color:rgba(238,106,96,.5);background:rgba(238,106,96,.10)}
.c-amber{color:var(--amber);border-color:rgba(229,176,82,.5);background:rgba(229,176,82,.10)}
.c-green{color:var(--green);border-color:rgba(79,180,137,.5);background:rgba(79,180,137,.10)}
.c-blue{color:var(--blue);border-color:rgba(109,159,212,.5);background:rgba(109,159,212,.10)}
.c-grey{color:var(--muted);border-color:var(--line2);background:var(--panel2)}
.pos{color:var(--green)}.neg{color:var(--red)}.warn{color:var(--amber)}.mut{color:var(--muted)}
.spine{display:grid;grid-template-columns:210px 1fr 130px;gap:16px;align-items:center;padding:11px 0;border-bottom:1px solid var(--line)}
.spine:last-child{border-bottom:0}
.spine .nm{font-family:var(--disp);font-size:13.5px;font-weight:600}
.spine .nm span{display:block;font-family:var(--mono);font-size:10.5px;color:var(--dim);font-weight:400}
.bar{display:flex;height:24px;width:100%;border:1px solid var(--line2);background:var(--panel2);overflow:hidden;border-radius:3px}
.bar i{display:block;height:100%}
.s-paid{background:var(--green)}.s-cert{background:rgba(79,180,137,.38)}
.s-appr{background:rgba(109,159,212,.34)}.s-unlet{background:repeating-linear-gradient(135deg,rgba(238,106,96,.34) 0 5px,rgba(238,106,96,.11) 5px 10px)}
.spine .amt{font-family:var(--mono);font-size:12.5px;text-align:right;color:var(--muted)}
.legend{display:flex;flex-wrap:wrap;gap:18px;margin-top:16px;font-size:12px;color:var(--muted);font-family:var(--mono)}
.legend i{display:inline-block;width:24px;height:10px;border:1px solid var(--line2);margin-right:7px;vertical-align:middle;border-radius:2px}
@media(max-width:760px){.spine{grid-template-columns:1fr!important;gap:6px}.spine .amt{text-align:left}}
.mini{position:relative;height:18px;background:var(--panel3);border-radius:3px;min-width:150px;border:1px solid var(--line)}
.mini .pl{position:absolute;top:0;bottom:0;left:0;background:rgba(109,159,212,.32)}
.mini .ac{position:absolute;top:0;bottom:0;left:0;background:var(--brass);opacity:.9}
.mini .tick{position:absolute;top:-3px;bottom:-3px;width:2px;background:var(--text)}
.rk{border:1px solid var(--line);border-left:4px solid var(--line2);border-radius:4px;background:var(--panel);padding:15px 17px;margin-bottom:11px}
.rk.sev-critical{border-left-color:var(--red)}.rk.sev-high{border-left-color:var(--amber)}.rk.sev-medium{border-left-color:var(--blue)}
.rk-h{display:flex;flex-wrap:wrap;gap:9px;align-items:center;margin-bottom:8px}
.rk-id{font-family:var(--mono);font-size:11px;color:var(--dim)}
.rk-t{font-family:var(--disp);font-size:15.5px;font-weight:600;flex:1;min-width:240px}
.rk-b{color:var(--muted);font-size:13px;margin:0 0 9px}
.rk-m{display:flex;flex-wrap:wrap;gap:7px 22px;font-family:var(--mono);font-size:11px;color:var(--dim)}
.rk-m b{color:var(--text);font-weight:500}
.filters{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:18px}
.filters button{background:var(--panel2);border:1px solid var(--line2);color:var(--muted);font-family:var(--disp);font-size:11.5px;letter-spacing:.08em;text-transform:uppercase;font-weight:600;padding:6px 12px;border-radius:3px;cursor:pointer}
.filters button[aria-pressed="true"]{background:var(--brass);border-color:var(--brass);color:#0A0D11}
.call{border:1px solid var(--line2);border-left:4px solid var(--brass);background:var(--panel2);padding:16px 18px;border-radius:4px;margin:0 0 24px}
.call h3{font-family:var(--disp);font-size:12.5px;letter-spacing:.13em;text-transform:uppercase;margin:0 0 9px;color:var(--brass)}
.call p{margin:0 0 9px;font-size:13.5px}
.call p:last-child{margin-bottom:0}
.call.red{border-left-color:var(--red)}.call.red h3{color:var(--red)}
.call.blue{border-left-color:var(--blue)}.call.blue h3{color:var(--blue)}
ul.tight{margin:7px 0 0;padding-left:19px;color:var(--muted);font-size:13px}
ul.tight li{margin-bottom:7px}
.tag{font-family:var(--mono);font-size:10.5px;color:var(--dim);border:1px solid var(--line);padding:1px 5px;border-radius:2px}
.inp{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--line)}
.inp:last-child{border-bottom:0}
.inp label{font-size:12.5px;flex:1}
.inp label em{display:block;font-style:normal;font-size:11px;color:var(--dim);margin-top:3px;line-height:1.45}
.inp input{width:112px;background:var(--panel3);border:1px solid var(--line2);color:var(--text);font-family:var(--mono);font-size:13px;padding:7px 9px;border-radius:3px;text-align:right;flex:none}
.inp input:focus{outline:2px solid var(--blue);outline-offset:1px}
.tier{display:inline-block;font-family:var(--disp);font-size:9.5px;font-weight:700;letter-spacing:.09em;text-transform:uppercase;padding:1px 6px;border-radius:2px;border:1px solid;margin-left:7px}
.t-pub{color:var(--green);border-color:rgba(79,180,137,.5)}
.t-der{color:var(--blue);border-color:rgba(109,159,212,.5)}
.t-asm{color:var(--amber);border-color:rgba(229,176,82,.5)}
footer.fin{border-top:1px solid var(--line);margin-top:38px;padding-top:18px;font-family:var(--mono);font-size:11px;color:var(--dim);line-height:1.9}
</style>

<div class="wrap">
<header class="mast">
  <div class="mast-top">
    <div>
      <div class="eyebrow">Abdullah Al Othaim Investments &middot; Development &amp; Projects</div>
      <h1>Portfolio Control Dashboard</h1>
      <div class="sub">Ten active assets consolidated from the weekly planning dashboards, split by asset class, with a stabilised revenue model layered on top. Built for the delivery decisions only the CEO can make.</div>
    </div>
    <div class="asof">
      REPORTING WINDOW <b>13 &ndash; 20 AUG 2026</b><br>
      ASSETS <b>10</b> &nbsp;&middot;&nbsp; REGIONS <b>6</b> &nbsp;&middot;&nbsp; CLASSES <b>7</b><br>
      SOURCE <b>AOIC Weekly Dashboards</b><br>
      BASIS <b>SAR, excl. VAT unless noted</b>
    </div>
  </div>
</header>
<nav class="tabs" role="tablist" id="tabs"></nav>

<section class="pane on" id="p-overview" role="tabpanel">
  <div class="call red"><h3>Read this first</h3>
  <p><b>The portfolio is not behind on construction. It is behind on procurement, and that is a decision problem sitting on your desk, not the contractors'.</b> SAR 959M of budgeted scope &mdash; 24% of portfolio value &mdash; has no approved contract value against it. Hail alone has façade, insulation, elevators, FF&amp;E, landscape and fountain entirely unawarded while its structural package is 413 days late; its own report notes the structural contract signing is pending <em>from the owner side</em>.</p>
  <p>Two projects show owner-side delay in paying interim certificates while four have live or anticipated EOT claims. You cannot defend a delay-damages position on a programme where you are the party in payment default.</p></div>
  <div class="grid g4 sect" id="kpis"></div>
  <div class="sect"><div class="sect-h"><h2>Capital exposure spine</h2><div class="rule"></div><div class="note">Paid → certified unpaid → approved unbilled → unlet</div></div>
  <p class="lede">Each bar is one asset's full contract value. The hatched red segment is scope carried in the budget with no approved contract behind it &mdash; unpriced, unprogrammed, and invisible in every "remaining to pay" column.</p>
  <div class="card pad" id="spine"></div></div>
  <div class="sect"><div class="sect-h"><h2>Asset scorecard</h2><div class="rule"></div><div class="note">Ranked by schedule performance index</div></div>
  <div class="scroll"><table class="t-score" id="score"></table></div></div>
</section>

<section class="pane" id="p-classes" role="tabpanel">
  <div class="call blue"><h3>How the class split was built</h3>
  <p>The weekly dashboards do not report by asset class &mdash; they report by contract component (Mall, Hotel, Residential, Offices, Conference Hall, Basement, Uncovered Areas, Site Works, Warehouse, Dome). Every one of those components has been mapped to one of seven classes and the values reconcile exactly to the SAR 3,974.6M portfolio total.</p>
  <p><b>What this split cannot tell you is leasable area.</b> Only Al Othaim Marina publishes retail GLA. Nine of ten assets publish total BUA or GFA but no lettable breakdown, so class-level area is a derived estimate, not a source figure. That constraint drives everything on the Revenue tab.</p></div>
  <div class="grid g4 sect" id="clskpis"></div>
  <div class="sect"><div class="sect-h"><h2>Capital allocation by asset class</h2><div class="rule"></div></div>
  <div class="scroll"><table class="t-cls" id="clstab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Class weighting per asset</h2><div class="rule"></div><div class="note">Share of each asset's contract value by class</div></div>
  <div class="card pad" id="clsmix"></div></div>
  <div class="sect"><div class="sect-h"><h2>Published physical metrics</h2><div class="rule"></div><div class="note">Only fields that actually appear in the source pack</div></div>
  <div class="scroll"><table class="t-cls" id="phystab"></table></div></div>
</section>

<section class="pane" id="p-revenue" role="tabpanel">
  <div class="call red"><h3>This tab is a model, not a report</h3>
  <p><b>Projected revenue cannot be derived from the weekly dashboards.</b> They contain no GLA, no rent roll, no ADR, no leasing status and no opening dates. One asset out of ten &mdash; Al Othaim Marina &mdash; publishes lettable area (9,240 sqm retail store, 810 sqm kiosk, 2,305 sqm anchor). Everything else is unit counts and gross built-up area.</p>
  <p>So this is a driver model with editable assumptions, every input tagged by evidence tier: <span class="tier t-pub">published</span> straight from the pack, <span class="tier t-der">derived</span> calculated from published fields, <span class="tier t-asm">assumed</span> my input and yours to overrule. Change any number and everything below recalculates. <b>Do not circulate the outputs until leasing has replaced the assumed rents with an actual rent roll.</b></p></div>
  <div class="grid g4 sect" id="revkpis"></div>
  <div class="sect"><div class="sect-h"><h2>Model assumptions</h2><div class="rule"></div><div class="note">Editable — outputs update live</div></div>
  <div class="grid g3">
    <div class="card pad"><div class="sect-h"><h2 style="font-size:13px">Retail &amp; F&amp;B</h2><div class="rule"></div></div><div id="inp-retail"></div></div>
    <div class="card pad"><div class="sect-h"><h2 style="font-size:13px">Hotel &amp; serviced apartments</h2><div class="rule"></div></div><div id="inp-hotel"></div></div>
    <div class="card pad"><div class="sect-h"><h2 style="font-size:13px">Residential, offices &amp; parking</h2><div class="rule"></div></div><div id="inp-other"></div></div>
  </div></div>
  <div class="sect"><div class="sect-h"><h2>Stabilised revenue and NOI by asset</h2><div class="rule"></div><div class="note">Annual, at stabilisation, SAR millions</div></div>
  <div class="scroll"><table class="t-rev" id="revtab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Revenue by asset class</h2><div class="rule"></div></div>
  <div class="scroll"><table class="t-rev" id="revcls"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>What this model deliberately excludes</h2><div class="rule"></div></div>
  <div class="card pad"><ul class="tight">
    <li><b>Land, professional fees, finance cost and pre-opening cost.</b> The yield shown is on construction contract value only. Set the cost uplift factor above 1.00 to gross it up once land and soft costs are confirmed.</li>
    <li><b>Dammam Park hotel keys.</b> The sheet publishes 275 residential units and 980 retail units but no key count. Portfolio hotel revenue is understated until that number is entered.</li>
    <li><b>Lease-up curve and rent-free periods.</b> These are stabilised figures. Year one will be materially below.</li>
    <li><b>Service charge, turnover rent, specialty leasing, media income, and car park revenue where parking is free.</b></li>
    <li><b>Escalation.</b> All figures are in current-day SAR.</li>
    <li><b>The revenue start date.</b> Nothing in the source pack gives a tenant handover or rent commencement date, so no asset can be placed on a timeline yet.</li>
  </ul></div></div>
</section>

<section class="pane" id="p-financial" role="tabpanel">
  <div class="grid g4 sect" id="fkpis"></div>
  <div class="sect"><div class="sect-h"><h2>Contract and cash position by asset</h2><div class="rule"></div><div class="note">SAR millions</div></div>
  <div class="scroll"><table class="t-fin" id="fintab"></table></div></div>
  <div class="grid g2 sect">
    <div class="card pad"><div class="sect-h"><h2>Where the SAR 401M gap sits</h2><div class="rule"></div></div>
    <p class="lede" style="margin-bottom:10px">Contract value less amounts paid is SAR 1,925.5M. The dashboards report "remaining to pay" of SAR 1,524.3M. The SAR 401.2M difference is real committed exposure that no project sheet forecasts, because the remaining column is calculated against approved value rather than contract value.</p>
    <ul class="tight">
      <li>Contingency lines are carried at full value but excluded from every remaining-to-pay column.</li>
      <li>Packages with zero approved value (Hail façade, Taif hotel MEP and finishes, Marina electromechanical) show blank remainders.</li>
      <li>Three lines carry <span class="neg">negative</span> remainders — Dammam general (−0.29M), Al Ahsa retail structural (−0.64M), Dammam chiller yard structural (0.00M) — meaning payment has run past certification.</li>
    </ul></div>
    <div class="card pad"><div class="sect-h"><h2>Certification vs payment</h2><div class="rule"></div></div>
    <p class="lede" style="margin-bottom:10px">SAR 96.7M is certified but unpaid — 4.5% of total certification. Inside normal terms in aggregate, but concentrated, and two assets are paying <em>ahead</em> of certification.</p>
    <div id="certpay"></div></div>
  </div>
  <div class="sect"><div class="sect-h"><h2>Cost intelligence this pack cannot give you</h2><div class="rule"></div></div>
  <div class="card pad"><ul class="tight">
    <li><b>No forecast final account.</b> None of the ten sheets reports anticipated final cost. You cannot tell whether SAR 3.97B lands at 3.97B or 4.4B.</li>
    <li><b>No variation register.</b> Jubail carries the only visible variation in the pack, a design-change line of SAR 12.9M. Ten live sites with one disclosed variation is not credible.</li>
    <li><b>No contingency drawdown.</b> Roughly SAR 40M of contingency shows zero certified everywhere.</li>
    <li><b>No retention position, no bond or insurance expiry, no cashflow S-curve.</b> Retention on SAR 2.15B certified is likely SAR 100M+ of your money held by contractors.</li>
    <li><b>No cost-to-complete against remaining programme.</b> Al Ahsa has spent 26% of contract value against 84% of planned time. That ratio predicts the overrun and it is nowhere in the pack.</li>
  </ul></div></div>
</section>

<section class="pane" id="p-schedule" role="tabpanel">
  <div class="call"><h3>The schedule headline</h3>
  <p>Portfolio schedule variance is <b class="neg">−SAR 302.0M</b> of earned value against plan, an SPI of <b>0.888</b>. The aggregate hides the shape: Dammam Park at 53% of portfolio value is running at 0.96 and masking four assets below 0.80. Al Ahsa at <b class="neg">0.31</b> is not a delay — it is a project that has effectively not started against its baseline.</p></div>
  <div class="sect"><div class="sect-h"><h2>Schedule performance by asset</h2><div class="rule"></div><div class="note">Blue = planned, brass = actual</div></div>
  <div class="scroll"><table class="t-sched" id="schedtab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Critical slippage register</h2><div class="rule"></div><div class="note">Activities slipped more than 90 days</div></div>
  <p class="lede">Anything past 180 days has almost certainly consumed float on a downstream trade and is now driving the handover date, not just its own package.</p>
  <div class="scroll"><table class="t-slip" id="sliptab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Manpower against budget</h2><div class="rule"></div><div class="note">Man-days, cumulative except where noted</div></div>
  <p class="lede">Every asset is under-resourced against its own labour budget. Al Ahsa at 31% and Arar at 51% explain their schedule performance without any other analysis.</p>
  <div class="scroll"><table class="t-man" id="mantab"></table></div></div>
</section>

<section class="pane" id="p-risk" role="tabpanel">
  <div class="lede">Thirty-two risks extracted from the concerns, issues, EOT and contractor-report fields across the ten dashboards, plus exposures visible only on consolidation. Severity reflects likely impact on handover date, final cost and revenue, not how the source flagged it.</div>
  <div class="filters" id="rfilters"></div><div id="risks"></div>
</section>

<section class="pane" id="p-mitigation" role="tabpanel">
  <div class="call"><h3>How to read this tab</h3>
  <p>Actions are grouped by who has to move. The first block is the only one that needs you personally — everything below is delegable once the decision above it is made. Dates are proposed, not agreed.</p></div>
  <div id="mitig"></div>
</section>

<section class="pane" id="p-packages" role="tabpanel">
  <div class="grid g4 sect" id="pkgkpis"></div>
  <div class="call red"><h3>Procurement is the binding constraint</h3>
  <p>Across ten assets there are <b>37 packages</b> with no signed contract, nine of them on projects whose finishing sequence is already the critical path. A finishing or MEP package awarded today still needs 8–12 weeks to mobilise, submit and get approvals through, so every week of award delay adds a week to handover, one-for-one, with no recovery mechanism.</p></div>
  <div class="sect"><div class="sect-h"><h2>Unawarded and unsigned package register</h2><div class="rule"></div></div>
  <div class="scroll"><table class="t-pkg" id="pkgtab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Award coverage by asset</h2><div class="rule"></div><div class="note">Approved value as a share of contract value</div></div>
  <div class="card pad" id="cover"></div></div>
</section>

<section class="pane" id="p-handover" role="tabpanel">
  <div class="call red"><h3>Testing and handover is at 0% actual on every single asset</h3>
  <p>Nine of ten dashboards carry a "Testing &amp; Handing Over" line weighted 1.5% to 2.0%. All nine report <b>0.00% actual</b>. Dammam does not carry the line at all. No commissioning manager, no integrated systems testing plan, no authority-inspection sequence, no practical completion date on any asset.</p>
  <p>For a retail-anchored portfolio this is the expensive gap. Construction completion is not the revenue event — <b>tenant handover is</b>. Nothing here tells you when a tenant can start fit-out, so nothing tells you when rent starts, which is why the Revenue tab has no timeline on it.</p></div>
  <div class="sect"><div class="sect-h"><h2>Handover readiness matrix</h2><div class="rule"></div><div class="note">Against the eight gates between construction completion and rent commencement</div></div>
  <div class="scroll"><table class="t-ho" id="hotab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Forecast completion horizon</h2><div class="rule"></div></div>
  <div class="scroll"><table class="t-hzn" id="hzntab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>The eight gates this reporting does not track</h2><div class="rule"></div></div>
  <div class="card pad"><ul class="tight">
    <li><b>Authority approvals sequence</b> — Civil Defence, MOMRAH occupancy, SEC energisation, NWC connection, lift authority. Only Marina and Al Ahsa surface these, both as problems rather than tracked milestones.</li>
    <li><b>Integrated systems testing and commissioning</b> — no T&amp;C programme, no witness schedule, no black-building test dates.</li>
    <li><b>Snagging and de-snagging</b> — no NCR count, no open-defect register, no closure rate.</li>
    <li><b>Tenant handover and fit-out readiness</b> — shell-and-core completion per unit, landlord works sign-off, fit-out guide issue, tenant coordination.</li>
    <li><b>Operator mobilisation</b> — six assets carry hotel or serviced-apartment components and no operator readiness milestone appears anywhere.</li>
    <li><b>O&amp;M handover</b> — as-builts, warranties, spares, training, CAFM data load. Typically 3–4 months nobody has scheduled.</li>
    <li><b>Defects liability start and retention release</b> — the trigger for releasing SAR 100M+ of retention.</li>
    <li><b>Rent commencement and opening date</b> — the only date the board cares about, and the only one not in this pack.</li>
  </ul></div></div>
</section>

<section class="pane" id="p-data" role="tabpanel">
  <div class="call red"><h3>Do not present the consolidated numbers to the board until these are closed</h3>
  <p>Every figure on the preceding tabs is arithmetically correct against the source. That is not the same as being right. The source pack contains twelve identified integrity defects, three of which mean the consolidated EVM and any revenue projection are not comparable across assets.</p></div>
  <div class="sect"><div class="sect-h"><h2>Integrity exception register</h2><div class="rule"></div><div class="note">Severity reflects effect on decision-making, not effort to fix</div></div>
  <div class="scroll"><table class="t-dq" id="dqtab"></table></div></div>
  <div class="sect"><div class="sect-h"><h2>Reporting standard to mandate</h2><div class="rule"></div></div>
  <div class="card pad"><ul class="tight">
    <li><b>One reporting date.</b> Three cut-offs in one pack makes consolidation indefensible.</li>
    <li><b>One EVM basis.</b> Cumulative-to-date, in SAR, against a baselined budget. Ban period-based EVM in the same table.</li>
    <li><b>One manpower basis.</b> Cumulative man-days. Khobar and Hail report weekly figures in a cumulative column.</li>
    <li><b>No formula errors in a published document.</b> Five sheets ship with visible <span class="tag">#DIV/0!</span> and one with <span class="tag">#REF!</span>.</li>
    <li><b>Paid may never exceed certified.</b> Add the validation rule at source.</li>
    <li><b>An area schedule per asset.</b> GFA, BUA, GLA and NLA by component, plus key counts. Nine of ten assets publish no lettable area, which is why revenue has to be modelled rather than reported.</li>
    <li><b>Mandatory fields:</b> forecast final cost, variation value, contingency drawn, retention held, open EOT days, practical completion date, tenant handover date, rent commencement date.</li>
  </ul></div></div>
</section>

<footer class="fin">
  Consolidated from AOIC Weekly Dashboard Project's Status Reports, reporting dates 13–20 August 2026 · Ten assets · Seven asset classes · All values SAR unless stated.<br>
  Contract, certified and paid figures are arithmetic consolidations of the source pack. Asset-class allocation is a mapping of source contract components and reconciles to the portfolio total. Areas, rents, ADR, occupancy and all revenue outputs are modelled assumptions, not source data, and are tagged accordingly.
</footer>
</div>

<script>
const P=[
 {id:"dammam",n:"Dammam Park",loc:"Dammam · Eastern",cfg:"Mall + Hotel G+14 + 13F Residential",
  contract:2119139616,approved:1588221890,certified:1218927215,paid:1177286890,remaining:941852726,
  pv:1415577162,ev:1359150754,plan:66.80,act:64.14,worstSlip:-268,mpPlan:6145189,mpAct:6024695,mpBasis:"cumulative",
  retailUnits:980,keys:0,keysNote:1,resiUnits:275,officeNLA:0,bays:4100,retailGLA:0,
  comp:{retail:563566186,hotel:221753588,resi:557138206,office:61389755,leisure:85844608,warehouse:0,common:629447272}},
 {id:"jubail",n:"Al Othaim Park",loc:"Jubail · Eastern",cfg:"Mall G+1 + Hotel G+M+10+R",
  contract:504773566,approved:475248640,certified:338876694,paid:329285450,remaining:152858005,
  pv:444631829,ev:370653618,plan:100.00,act:79.22,worstSlip:-390,mpPlan:287379,mpAct:263108,mpBasis:"cumulative",
  retailUnits:190,keys:200,resiUnits:0,officeNLA:0,bays:3348,retailGLA:0,
  comp:{retail:327938316,hotel:116693514,resi:0,office:0,leisure:0,warehouse:0,common:60141736}},
 {id:"khobar",n:"Al Othaim Circle",loc:"Khobar · Eastern",cfg:"Mall B+G+2 + Offices B+G+2",
  contract:412803549,approved:402075560,certified:309658486,paid:285215765,remaining:116859796,
  pv:356228100,ev:340665700,plan:89.63,act:85.32,worstSlip:-141,mpPlan:578,mpAct:532,mpBasis:"weekly",
  retailUnits:211,keys:0,resiUnits:0,officeNLA:37038,bays:1530,retailGLA:0,
  comp:{retail:197572665,hotel:0,resi:0,office:183015267,leisure:0,warehouse:0,common:32215617}},
 {id:"ahsa",n:"Al Othaim Train",loc:"Al Ahsa · Eastern",cfg:"Mall + Hotel G+8",
  contract:117889289,approved:55403870,certified:30243482,paid:32826670,remaining:44719363,
  pv:112721824,ev:35142033,plan:83.73,act:37.58,worstSlip:-160,mpPlan:130768,mpAct:40300,mpBasis:"cumulative",
  retailUnits:57,keys:133,resiUnits:0,officeNLA:0,bays:881,retailGLA:0,
  comp:{retail:23643102,hotel:69564698,resi:0,office:0,leisure:0,warehouse:0,common:24681490}},
 {id:"rabwa",n:"The O Grand Hotel",loc:"Rabwa · Riyadh",cfg:"Hotel 2B+G+M+13+R",
  contract:106553897,approved:100092152,certified:45415625,paid:41494441,remaining:58547568,
  pv:70777498,ev:52125245,plan:70.71,act:52.08,worstSlip:-252,mpPlan:23216,mpAct:21386,mpBasis:"cumulative",
  retailUnits:0,keys:170,resiUnits:0,officeNLA:0,bays:54,retailGLA:0,
  comp:{retail:0,hotel:86531469,resi:0,office:0,leisure:0,warehouse:0,common:20022428}},
 {id:"arar",n:"The O Grand Hotel",loc:"Arar · Northern",cfg:"Hotel 1B+G+5+R",
  contract:72192883,approved:68734524,certified:27835063,paid:26281722,remaining:42230802,
  pv:65154077,ev:45134990,plan:90.25,act:62.52,worstSlip:-184,mpPlan:33281,mpAct:17051,mpBasis:"cumulative",
  retailUnits:9,keys:92,resiUnits:0,officeNLA:0,bays:0,bayNote:"with mall",retailGLA:0,
  comp:{retail:0,hotel:72192883,resi:0,office:0,leisure:0,warehouse:0,common:0}},
 {id:"taif",n:"Al Othaim Hills",loc:"Taif · Western",cfg:"Entertainment + Commercial + Warehouse + Hotel",
  contract:195774744,approved:76513247,certified:41229722,paid:25889405,remaining:48546037,
  pv:15741293,ev:14162276,plan:86.46,act:69.81,worstSlip:-123,mpPlan:18250,mpAct:16250,mpBasis:"suspect",
  retailUnits:43,keys:128,resiUnits:0,officeNLA:0,bays:881,retailGLA:0,
  comp:{retail:24613713,hotel:77361590,resi:0,office:4330693,leisure:21718929,warehouse:5485576,common:62264243}},
 {id:"hail",n:"Al Othaim Park",loc:"Hail",cfg:"Mall G+M + Hotel G+F+6+R",
  contract:157509640,approved:144292267,certified:63626697,paid:65802254,remaining:78857574,
  pv:91938377,ev:79936142,plan:58.37,act:50.75,worstSlip:-413,mpPlan:53,mpAct:0,mpBasis:"suspect",
  retailUnits:48,keys:152,resiUnits:0,officeNLA:0,bays:0,bayNote:"not published",retailGLA:0,
  comp:{retail:78640473,hotel:65060063,resi:0,office:0,leisure:0,warehouse:0,common:13809104}},
 {id:"marina",n:"Al Othaim Marina",loc:"Jazan",cfg:"Mall retail + Entertainment + Admin",
  contract:84965719,approved:28911495,certified:12616373,paid:12189353,remaining:16722141,
  pv:10906230,ev:10161684,plan:29.47,act:27.46,worstSlip:0,mpPlan:47213,mpAct:43990,mpBasis:"cumulative",
  retailUnits:154,keys:0,resiUnits:0,officeNLA:500,bays:830,retailGLA:12355,
  comp:{retail:34334602,hotel:0,resi:0,office:0,leisure:0,warehouse:0,common:50631117}},
 {id:"buraidah",n:"Al Othaim Heart",loc:"Buraidah · Qassim",cfg:"Mall G + Hotel & Apartments G+6+R",
  contract:203038829,approved:75959769,certified:57351214,paid:52849604,remaining:23110165,
  pv:114824128,ev:89410492,plan:56.55,act:44.04,worstSlip:0,mpPlan:18250,mpAct:16250,mpBasis:"suspect",
  retailUnits:300,keys:97,resiUnits:0,officeNLA:0,bays:1333,retailGLA:0,
  comp:{retail:128615837,hotel:60975433,resi:0,office:0,leisure:0,warehouse:0,common:13447560}}
];
P.forEach(p=>{p.spi=p.ev/p.pv;p.unlet=p.contract-p.approved;p.certUnpaid=p.certified-p.paid;
 p.apprUnbilled=Math.max(0,p.approved-p.certified);p.toComplete=p.contract-p.paid;});
const CLS=[
 {k:"retail",n:"Retail &amp; F&amp;B",c:"#D4AE3A",map:"Mall, Retail, Commercial, Plot A (Mall)"},
 {k:"hotel",n:"Hotel &amp; serviced apartments",c:"#6D9FD4",map:"Hotel, Hotel &amp; Serviced Apartments"},
 {k:"resi",n:"Residential",c:"#4FB489",map:"Residential"},
 {k:"office",n:"Offices &amp; administrative",c:"#9A89CE",map:"Offices, Plot B (Offices), Administrative Building"},
 {k:"leisure",n:"Entertainment, leisure &amp; MICE",c:"#EE6A60",map:"Conference Hall, Health Club, Dome, Existing Garden Renovation"},
 {k:"warehouse",n:"Warehouse &amp; logistics",c:"#E5B052",map:"Warehouse"},
 {k:"common",n:"Common, parking &amp; infrastructure",c:"#5C6875",map:"Basement, Uncovered Areas, Site Area, Site Works, Plaza, Chiller Yard"}
];
const T=k=>P.reduce((a,p)=>a+p[k],0);
const SUM={contract:T("contract"),approved:T("approved"),certified:T("certified"),paid:T("paid"),
 remaining:T("remaining"),pv:T("pv"),ev:T("ev"),unlet:T("unlet"),certUnpaid:T("certUnpaid"),toComplete:T("toComplete")};
SUM.spi=SUM.ev/SUM.pv;SUM.sv=SUM.ev-SUM.pv;SUM.gap=SUM.toComplete-SUM.remaining;
const clsTotal=k=>P.reduce((a,p)=>a+(p.comp[k]||0),0);
const M=v=>(v/1e6).toLocaleString('en-US',{minimumFractionDigits:1,maximumFractionDigits:1});
const M0=v=>(v/1e6).toLocaleString('en-US',{maximumFractionDigits:0});
const Bn=v=>(v/1e9).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
const N=v=>Math.round(v).toLocaleString('en-US');
const pct=v=>(v*100).toFixed(1)+'%';

const TABS=[["overview","Overview"],["classes","Asset classes"],["revenue","Projected revenue"],
 ["financial","Financial"],["schedule","Schedule & gaps"],["risk","Risk register"],
 ["mitigation","Mitigation"],["packages","Packages"],["handover","Handover readiness"],["data","Data quality"]];
const nav=document.getElementById('tabs');
TABS.forEach(([id,label],i)=>{const b=document.createElement('button');b.textContent=label;b.setAttribute('role','tab');
 b.setAttribute('aria-selected',i===0?'true':'false');
 b.onclick=()=>{document.querySelectorAll('nav.tabs button').forEach(x=>x.setAttribute('aria-selected','false'));
  b.setAttribute('aria-selected','true');document.querySelectorAll('.pane').forEach(x=>x.classList.remove('on'));
  document.getElementById('p-'+id).classList.add('on');window.scrollTo(0,0);};nav.appendChild(b);});

function kpi(el,arr){el.innerHTML=arr.map(k=>`<div class="kpi k-${k.c}"><div class="lbl">${k.l}</div>
 <div class="val">${k.v}${k.s?` <small>${k.s}</small>`:''}</div><div class="foot">${k.f}</div></div>`).join('')}

kpi(document.getElementById('kpis'),[
 {l:"Portfolio contract value",v:"SAR "+Bn(SUM.contract)+"B",c:"brass",f:"10 assets, 6 regions, 7 asset classes."},
 {l:"Unlet scope",v:"SAR "+M(SUM.unlet)+"M",c:"red",f:pct(SUM.unlet/SUM.contract)+" of value with no approved contract behind it."},
 {l:"Schedule variance",v:"−SAR "+M(Math.abs(SUM.sv))+"M",c:"red",s:"SPI "+SUM.spi.toFixed(3),f:"Earned value behind planned value portfolio-wide."},
 {l:"Cash still to spend",v:"SAR "+Bn(SUM.toComplete)+"B",c:"amber",f:"Contract less paid. Reported remaining understates by SAR "+M(SUM.gap)+"M."}]);
kpi(document.getElementById('fkpis'),[
 {l:"Certified to date",v:"SAR "+Bn(SUM.certified)+"B",c:"green",f:pct(SUM.certified/SUM.contract)+" of contract value certified."},
 {l:"Paid to date",v:"SAR "+Bn(SUM.paid)+"B",c:"green",f:pct(SUM.paid/SUM.certified)+" of certified value discharged."},
 {l:"Certified unpaid",v:"SAR "+M(SUM.certUnpaid)+"M",c:"amber",f:"Owed to contractors. Two assets are paid ahead of certification."},
 {l:"Reconciliation gap",v:"SAR "+M(SUM.gap)+"M",c:"red",f:"Committed exposure absent from every remaining-to-pay column."}]);

const maxC=Math.max(...P.map(p=>p.contract));
document.getElementById('spine').innerHTML=[...P].sort((a,b)=>b.contract-a.contract).map(p=>{
 const w=p.contract/maxC*100,seg=x=>x/p.contract*100;
 return `<div class="spine"><div class="nm">${p.n}<span>${p.loc.toUpperCase()}</span></div>
 <div style="width:${w}%"><div class="bar"><i class="s-paid" style="width:${seg(p.paid)}%"></i>
 <i class="s-cert" style="width:${seg(Math.max(0,p.certUnpaid))}%"></i>
 <i class="s-appr" style="width:${seg(p.apprUnbilled)}%"></i>
 <i class="s-unlet" style="width:${seg(p.unlet)}%"></i></div></div>
 <div class="amt">${M(p.contract)}M</div></div>`}).join('')
 +`<div class="legend"><span><i class="s-paid"></i>Paid</span><span><i class="s-cert"></i>Certified, unpaid</span>
 <span><i class="s-appr"></i>Approved, unbilled</span><span><i class="s-unlet"></i>Unlet — no approved contract</span></div>`;

const spiChip=s=>`<span class="chip ${s>=0.95?'c-green':s>=0.85?'c-amber':'c-red'}">${s.toFixed(3)}</span>`;
const mini=(pl,ac)=>`<div class="mini"><div class="pl" style="width:${pl}%"></div><div class="ac" style="width:${ac}%"></div><div class="tick" style="left:${pl}%"></div></div>`;

document.getElementById('score').innerHTML=`
<thead><tr><th>Asset</th><th class="wrapcell">Configuration</th><th class="n">Contract<br>SAR M</th><th class="n">Unlet<br>SAR M</th>
<th style="width:170px">Progress</th><th class="n">Plan %</th><th class="n">Actual %</th><th class="n">SPI</th><th class="n">Worst slip<br>days</th><th>Status</th></tr></thead>
<tbody>${[...P].sort((a,b)=>a.spi-b.spi).map(p=>{
 const st=p.spi<0.5?['c-red','Critical']:p.spi<0.80?['c-red','Recovery required']:p.spi<0.92?['c-amber','Off track']:['c-green','On track'];
 return `<tr><td class="pname">${p.n}<span class="ploc">${p.loc}</span></td><td class="wrapcell mut">${p.cfg}</td>
 <td class="n">${M(p.contract)}</td><td class="n ${p.unlet/p.contract>0.15?'neg':'mut'}">${M(p.unlet)}</td>
 <td>${mini(p.plan,p.act)}</td><td class="n mut">${p.plan.toFixed(1)}</td><td class="n">${p.act.toFixed(1)}</td>
 <td class="n">${spiChip(p.spi)}</td><td class="n ${p.worstSlip<-180?'neg':p.worstSlip<0?'warn':'mut'}">${p.worstSlip||'—'}</td>
 <td><span class="chip ${st[0]}">${st[1]}</span></td></tr>`}).join('')}</tbody>
<tfoot><tr><td>Portfolio</td><td class="mut">10 assets</td><td class="n">${M(SUM.contract)}</td><td class="n neg">${M(SUM.unlet)}</td>
<td></td><td class="n mut">—</td><td class="n">—</td><td class="n">${spiChip(SUM.spi)}</td><td class="n neg">−413</td>
<td><span class="chip c-red">Off track</span></td></tr></tfoot>`;

/* ---- ASSET CLASSES ---- */
const totRetailUnits=P.reduce((a,p)=>a+p.retailUnits,0), totKeys=P.reduce((a,p)=>a+p.keys,0);
kpi(document.getElementById('clskpis'),[
 {l:"Retail & F&B",v:"SAR "+M0(clsTotal('retail'))+"M",c:"brass",f:pct(clsTotal('retail')/SUM.contract)+" of portfolio. "+N(totRetailUnits)+" retail and F&B units across 8 assets."},
 {l:"Hotel & serviced apts",v:"SAR "+M0(clsTotal('hotel'))+"M",c:"blue",f:pct(clsTotal('hotel')/SUM.contract)+" of portfolio. "+N(totKeys)+" keys published; Dammam key count missing."},
 {l:"Residential",v:"SAR "+M0(clsTotal('resi'))+"M",c:"green",f:pct(clsTotal('resi')/SUM.contract)+" of portfolio, entirely Dammam Park. 275 units."},
 {l:"Non-revenue capital",v:"SAR "+M0(clsTotal('common')+clsTotal('leisure')+clsTotal('warehouse'))+"M",c:"grey",
  f:pct((clsTotal('common')+clsTotal('leisure')+clsTotal('warehouse'))/SUM.contract)+" in basements, parking, site works, MICE and warehouse with no revenue basis in the pack."}]);

document.getElementById('clstab').innerHTML=`
<thead><tr><th class="wrapcell">Asset class</th><th class="n">Contract<br>SAR M</th><th class="n">Share of<br>portfolio</th>
<th class="n">Approved<br>SAR M</th><th class="n">Unlet<br>SAR M</th><th class="n">Coverage</th><th class="n">Assets</th>
<th class="wrapcell">Source components mapped</th></tr></thead>
<tbody>${CLS.map(c=>{
 const tot=clsTotal(c.k),assets=P.filter(p=>(p.comp[c.k]||0)>0);
 const appr=assets.reduce((a,p)=>a+(p.comp[c.k]*(p.approved/p.contract)),0);
 const cov=tot?appr/tot:0;
 return `<tr><td class="wrapcell" style="border-left:3px solid ${c.c};padding-left:11px;font-weight:600">${c.n}</td>
 <td class="n">${M(tot)}</td><td class="n">${pct(tot/SUM.contract)}</td><td class="n">${M(appr)}</td>
 <td class="n ${1-cov>0.2?'neg':'mut'}">${M(tot-appr)}</td>
 <td class="n"><span class="chip ${cov>=0.9?'c-green':cov>=0.7?'c-amber':'c-red'}">${(cov*100).toFixed(0)}%</span></td>
 <td class="n">${assets.length}</td><td class="wrapcell mut">${c.map}</td></tr>`}).join('')}</tbody>
<tfoot><tr><td>Total</td><td class="n">${M(SUM.contract)}</td><td class="n">100.0%</td><td class="n">${M(SUM.approved)}</td>
<td class="n neg">${M(SUM.unlet)}</td><td class="n">${(SUM.approved/SUM.contract*100).toFixed(0)}%</td><td class="n">10</td>
<td class="mut">All source components reconciled</td></tr></tfoot>`;

document.getElementById('clsmix').innerHTML=[...P].sort((a,b)=>b.contract-a.contract).map(p=>{
 const segs=CLS.map(c=>{const v=p.comp[c.k]||0;return v?`<i style="width:${v/p.contract*100}%;background:${c.c};opacity:.82"></i>`:''}).join('');
 return `<div class="spine"><div class="nm">${p.n}<span>${p.loc.toUpperCase()}</span></div>
 <div class="bar">${segs}</div><div class="amt">${M(p.contract)}M</div></div>`}).join('')
 +`<div class="legend">${CLS.map(c=>`<span><i style="background:${c.c};opacity:.82"></i>${c.n}</span>`).join('')}</div>`;

document.getElementById('phystab').innerHTML=`
<thead><tr><th>Asset</th><th class="n">Retail &amp; F&amp;B<br>units</th><th class="n">Retail GLA<br>sqm</th>
<th class="n">Hotel<br>keys</th><th class="n">Residential<br>units</th><th class="n">Office<br>NLA sqm</th>
<th class="n">Parking<br>bays</th><th class="wrapcell">Area data gap</th></tr></thead>
<tbody>${P.map(p=>`<tr><td class="pname">${p.n}<span class="ploc">${p.loc}</span></td>
 <td class="n">${p.retailUnits||'—'}</td>
 <td class="n ${p.retailGLA?'pos':'neg'}">${p.retailGLA?N(p.retailGLA):'not published'}</td>
 <td class="n ${p.keysNote?'neg':''}">${p.keys||(p.keysNote?'not published':'—')}</td>
 <td class="n">${p.resiUnits||'—'}</td><td class="n">${p.officeNLA?N(p.officeNLA):'—'}</td>
 <td class="n">${p.bays?N(p.bays):(p.bayNote||'—')}</td>
 <td class="wrapcell mut">${p.retailGLA?'GLA published — the calibration anchor for the revenue model':
  p.keysNote?'Hotel key count absent; hotel revenue understated until entered':'No lettable area published; GLA derived from unit count'}</td></tr>`).join('')}</tbody>
<tfoot><tr><td>Total published</td><td class="n">${N(totRetailUnits)}</td>
<td class="n">${N(P.reduce((a,p)=>a+p.retailGLA,0))}</td><td class="n">${N(totKeys)}</td>
<td class="n">${N(P.reduce((a,p)=>a+p.resiUnits,0))}</td><td class="n">${N(P.reduce((a,p)=>a+p.officeNLA,0))}</td>
<td class="n">${N(P.reduce((a,p)=>a+p.bays,0))}</td><td class="mut">1 of 10 assets publishes lettable area</td></tr></tfoot>`;

/* ---- REVENUE MODEL ---- */
const A={retailUnitSqm:80,retailRent:1200,retailOcc:88,retailNOI:72,
 adr:500,hotelOcc:62,fbUplift:35,hotelGOP:32,dammamKeys:0,
 resiRent:55000,resiOcc:90,resiNOI:75,officeRent:900,officeOcc:85,officeNOI:75,
 parkRev:0,parkNOI:80,costUplift:1.00};
const INPUTS={
 retail:[["retailUnitSqm","Average retail unit size","sqm","der","Calibrated on Al Othaim Marina: 154 units against 12,355 sqm published lettable area = 80 sqm per unit"],
  ["retailRent","Average base rent","SAR/sqm/yr","asm","Blended line-shop and anchor. Replace with actual rent roll"],
  ["retailOcc","Occupancy at stabilisation","%","asm","Excludes the lease-up period"],
  ["retailNOI","NOI margin","%","asm","Net of service charge shortfall, marketing and management"]],
 hotel:[["adr","Average daily rate","SAR","asm","Blended across upscale and midscale positioning"],
  ["hotelOcc","Occupancy","%","asm","Stabilised, year 3 onward"],
  ["fbUplift","F&B and other revenue","% of rooms","asm","Food, beverage, banqueting and ancillary"],
  ["hotelGOP","GOP margin","%","asm","Before management fee, FF&E reserve and rent"],
  ["dammamKeys","Dammam Park hotel keys","keys","asm","Not published in the source pack. Enter a figure to include Dammam hotel revenue"]],
 other:[["resiRent","Residential rent per unit","SAR/yr","asm","Dammam Park, 275 units published"],
  ["resiOcc","Residential occupancy","%","asm",""],
  ["resiNOI","Residential NOI margin","%","asm",""],
  ["officeRent","Office rent","SAR/sqm/yr","asm","Khobar Plot B and Taif administrative"],
  ["officeOcc","Office occupancy","%","asm",""],
  ["officeNOI","Office NOI margin","%","asm",""],
  ["parkRev","Parking revenue per bay","SAR/yr","asm","Set to zero where free parking applies"],
  ["parkNOI","Parking NOI margin","%","asm",""],
  ["costUplift","Development cost uplift factor","×","asm","Grosses construction contract value up for land, fees, finance and pre-opening. 1.00 = construction cost only"]]};
const tierLbl={pub:'<span class="tier t-pub">published</span>',der:'<span class="tier t-der">derived</span>',asm:'<span class="tier t-asm">assumed</span>'};
Object.entries(INPUTS).forEach(([grp,list])=>{
 document.getElementById('inp-'+grp).innerHTML=list.map(([k,lab,unit,tier,note])=>
  `<div class="inp"><label for="i-${k}">${lab} <span class="mut">(${unit})</span>${tierLbl[tier]}${note?`<em>${note}</em>`:''}</label>
   <input id="i-${k}" type="number" value="${A[k]}" step="any"></div>`).join('');
 list.forEach(([k])=>{document.getElementById('i-'+k).oninput=e=>{A[k]=parseFloat(e.target.value)||0;calc();};});});

function assetRev(p){
 const keys=p.id==='dammam'?A.dammamKeys:p.keys;
 const gla=p.retailGLA||p.retailUnits*A.retailUnitSqm;
 const retail=gla*A.retailRent*(A.retailOcc/100);
 const hotel=keys*A.adr*(A.hotelOcc/100)*365*(1+A.fbUplift/100);
 const resi=p.resiUnits*A.resiRent*(A.resiOcc/100);
 const office=p.officeNLA*A.officeRent*(A.officeOcc/100);
 const park=p.bays*A.parkRev;
 const rev=retail+hotel+resi+office+park;
 const noi=retail*(A.retailNOI/100)+hotel*(A.hotelGOP/100)+resi*(A.resiNOI/100)+office*(A.officeNOI/100)+park*(A.parkNOI/100);
 return {gla,keys,retail,hotel,resi,office,park,rev,noi,y:noi/(p.contract*(A.costUplift||1))};}

function calc(){
 const rows=P.map(p=>({p,r:assetRev(p)})).sort((a,b)=>b.r.rev-a.r.rev);
 const t=rows.reduce((a,x)=>({retail:a.retail+x.r.retail,hotel:a.hotel+x.r.hotel,resi:a.resi+x.r.resi,
  office:a.office+x.r.office,park:a.park+x.r.park,rev:a.rev+x.r.rev,noi:a.noi+x.r.noi,gla:a.gla+x.r.gla,keys:a.keys+x.r.keys}),
  {retail:0,hotel:0,resi:0,office:0,park:0,rev:0,noi:0,gla:0,keys:0});
 const devCost=SUM.contract*(A.costUplift||1);
 kpi(document.getElementById('revkpis'),[
  {l:"Stabilised annual revenue",v:"SAR "+M0(t.rev)+"M",c:"brass",f:"Across all revenue-generating classes at full occupancy."},
  {l:"Stabilised NOI",v:"SAR "+M0(t.noi)+"M",c:"green",f:(t.rev?pct(t.noi/t.rev):'—')+" blended NOI margin."},
  {l:"Yield on development cost",v:(t.noi/devCost*100).toFixed(2)+"%",c:(t.noi/devCost)<0.07?"red":"green",
   f:"NOI ÷ SAR "+Bn(devCost)+"B. At uplift 1.00 this is construction cost only, so true development yield is lower."},
  {l:"Derived retail GLA",v:N(t.gla)+" sqm",c:"amber",f:"Only "+N(P.reduce((a,p)=>a+p.retailGLA,0))+" sqm of this is published. The rest is unit count × assumed unit size."}]);

 document.getElementById('revtab').innerHTML=`
 <thead><tr><th>Asset</th><th class="n">Retail GLA<br>sqm</th><th class="n">Keys</th><th class="n">Retail<br>SAR M</th>
 <th class="n">Hotel<br>SAR M</th><th class="n">Resi<br>SAR M</th><th class="n">Office<br>SAR M</th><th class="n">Parking<br>SAR M</th>
 <th class="n">Total revenue<br>SAR M</th><th class="n">NOI<br>SAR M</th><th class="n">Yield on<br>dev cost</th></tr></thead>
 <tbody>${rows.map(({p,r})=>`<tr><td class="pname">${p.n}<span class="ploc">${p.loc}</span></td>
 <td class="n ${p.retailGLA?'pos':'mut'}">${r.gla?N(r.gla):'—'}</td>
 <td class="n">${r.keys||(p.keysNote?'<span class="neg">n/p</span>':'—')}</td>
 <td class="n">${r.retail?M(r.retail):'—'}</td><td class="n">${r.hotel?M(r.hotel):'—'}</td>
 <td class="n">${r.resi?M(r.resi):'—'}</td><td class="n">${r.office?M(r.office):'—'}</td>
 <td class="n">${r.park?M(r.park):'—'}</td><td class="n"><b>${M(r.rev)}</b></td><td class="n">${M(r.noi)}</td>
 <td class="n"><span class="chip ${r.y>=0.08?'c-green':r.y>=0.05?'c-amber':'c-red'}">${(r.y*100).toFixed(2)}%</span></td></tr>`).join('')}</tbody>
 <tfoot><tr><td>Portfolio</td><td class="n">${N(t.gla)}</td><td class="n">${N(t.keys)}</td><td class="n">${M(t.retail)}</td>
 <td class="n">${M(t.hotel)}</td><td class="n">${M(t.resi)}</td><td class="n">${M(t.office)}</td><td class="n">${M(t.park)}</td>
 <td class="n">${M(t.rev)}</td><td class="n">${M(t.noi)}</td><td class="n">${(t.noi/devCost*100).toFixed(2)}%</td></tr></tfoot>`;

 const byCls=[
  {n:"Retail &amp; F&amp;B",rev:t.retail,noi:t.retail*(A.retailNOI/100),cap:clsTotal('retail'),c:"#D4AE3A",note:"Largest revenue class. Sensitivity to unit size and rent is the model's biggest uncertainty."},
  {n:"Hotel &amp; serviced apartments",rev:t.hotel,noi:t.hotel*(A.hotelGOP/100),cap:clsTotal('hotel'),c:"#6D9FD4",note:"Excludes Dammam Park until a key count is entered."},
  {n:"Residential",rev:t.resi,noi:t.resi*(A.resiNOI/100),cap:clsTotal('resi'),c:"#4FB489",note:"Dammam Park only. Modelled as rental; a sales exit would change this entirely."},
  {n:"Offices &amp; administrative",rev:t.office,noi:t.office*(A.officeNOI/100),cap:clsTotal('office'),c:"#9A89CE",note:"NLA derived from Khobar Plot B built-up area at an assumed efficiency."},
  {n:"Parking",rev:t.park,noi:t.park*(A.parkNOI/100),cap:0,c:"#5C6875",note:"Capital sits inside common and infrastructure. Zero by default where parking is free."},
  {n:"Entertainment, leisure &amp; MICE",rev:0,noi:0,cap:clsTotal('leisure'),c:"#EE6A60",note:""},
  {n:"Warehouse &amp; logistics",rev:0,noi:0,cap:clsTotal('warehouse'),c:"#E5B052",note:""},
  {n:"Common, parking &amp; infrastructure",rev:0,noi:0,cap:clsTotal('common'),c:"#5C6875",note:""}];
 document.getElementById('revcls').innerHTML=`
 <thead><tr><th class="wrapcell">Asset class</th><th class="n">Capital<br>SAR M</th><th class="n">Revenue<br>SAR M</th>
 <th class="n">NOI<br>SAR M</th><th class="n">Share of<br>revenue</th><th class="n">Yield on<br>class capital</th><th class="wrapcell">Note</th></tr></thead>
 <tbody>${byCls.map(c=>{const y=c.cap?c.noi/(c.cap*(A.costUplift||1)):0;
  const note=c.rev===0&&c.cap>0?'<span class="neg">Capital allocated, no revenue modelled — no area, pricing or operating data in the source pack</span>':c.note;
  return `<tr><td class="wrapcell" style="border-left:3px solid ${c.c};padding-left:11px;font-weight:600">${c.n}</td>
  <td class="n">${c.cap?M(c.cap):'—'}</td><td class="n">${c.rev?M(c.rev):'<span class="neg">not modelled</span>'}</td>
  <td class="n">${c.noi?M(c.noi):'—'}</td><td class="n">${c.rev&&t.rev?pct(c.rev/t.rev):'—'}</td>
  <td class="n">${c.cap&&c.noi?`<span class="chip ${y>=0.08?'c-green':y>=0.05?'c-amber':'c-red'}">${(y*100).toFixed(2)}%</span>`:'—'}</td>
  <td class="wrapcell mut">${note}</td></tr>`}).join('')}</tbody>
 <tfoot><tr><td>Total</td><td class="n">${M(SUM.contract)}</td><td class="n">${M(t.rev)}</td><td class="n">${M(t.noi)}</td>
 <td class="n">100.0%</td><td class="n">${(t.noi/devCost*100).toFixed(2)}%</td>
 <td class="mut">SAR ${M0(clsTotal('common')+clsTotal('leisure')+clsTotal('warehouse'))}M of capital generates no modelled revenue</td></tr></tfoot>`;}
calc();

/* ---- FINANCIAL ---- */
document.getElementById('fintab').innerHTML=`
<thead><tr><th>Asset</th><th class="n">Contract</th><th class="n">Approved</th><th class="n">Certified</th><th class="n">Paid</th>
<th class="n">Certified<br>unpaid</th><th class="n">Unlet</th><th class="n">Cash to<br>complete</th><th class="n">% paid</th></tr></thead>
<tbody>${[...P].sort((a,b)=>b.contract-a.contract).map(p=>`<tr><td class="pname">${p.n}<span class="ploc">${p.loc}</span></td>
<td class="n">${M(p.contract)}</td><td class="n">${M(p.approved)}</td><td class="n">${M(p.certified)}</td><td class="n">${M(p.paid)}</td>
<td class="n ${p.certUnpaid<0?'neg':''}">${M(p.certUnpaid)}</td>
<td class="n ${p.unlet/p.contract>0.15?'neg':'mut'}">${M(p.unlet)}</td><td class="n">${M(p.toComplete)}</td>
<td class="n mut">${(p.paid/p.contract*100).toFixed(0)}%</td></tr>`).join('')}</tbody>
<tfoot><tr><td>Total</td><td class="n">${M(SUM.contract)}</td><td class="n">${M(SUM.approved)}</td><td class="n">${M(SUM.certified)}</td>
<td class="n">${M(SUM.paid)}</td><td class="n">${M(SUM.certUnpaid)}</td><td class="n neg">${M(SUM.unlet)}</td>
<td class="n">${M(SUM.toComplete)}</td><td class="n">${(SUM.paid/SUM.contract*100).toFixed(0)}%</td></tr></tfoot>`;

document.getElementById('certpay').innerHTML=P.filter(p=>p.certUnpaid!==0).sort((a,b)=>a.certUnpaid-b.certUnpaid).map(p=>{
 const neg=p.certUnpaid<0,mx=Math.max(...P.map(x=>Math.abs(x.certUnpaid)));
 return `<div class="spine" style="grid-template-columns:180px 1fr 120px">
 <div class="nm">${p.n}<span>${p.loc.toUpperCase()}</span></div>
 <div class="bar" style="border:0;background:none;justify-content:${neg?'flex-end':'flex-start'}">
 <i style="width:${Math.abs(p.certUnpaid)/mx*100}%;background:${neg?'var(--red)':'var(--green)'};opacity:.78;border-radius:3px"></i></div>
 <div class="amt ${neg?'neg':'pos'}">${neg?'−':''}${M(Math.abs(p.certUnpaid))}M</div></div>`}).join('')
 +`<p class="lede" style="margin:14px 0 0;font-size:12.5px">Red bars are assets where payment has run <b>ahead</b> of certification — Al Ahsa by SAR 2.6M and Hail by SAR 2.2M.</p>`;

/* ---- SCHEDULE ---- */
document.getElementById('schedtab').innerHTML=`
<thead><tr><th>Asset</th><th class="n">Planned value<br>SAR M</th><th class="n">Earned value<br>SAR M</th><th class="n">Variance<br>SAR M</th>
<th class="n">SPI</th><th style="width:180px">Progress</th><th class="n">Plan %</th><th class="n">Actual %</th><th class="n">Gap</th></tr></thead>
<tbody>${[...P].sort((a,b)=>a.spi-b.spi).map(p=>`<tr><td class="pname">${p.n}<span class="ploc">${p.loc}</span></td>
<td class="n">${M(p.pv)}</td><td class="n">${M(p.ev)}</td><td class="n neg">−${M(p.pv-p.ev)}</td>
<td class="n">${spiChip(p.spi)}</td><td>${mini(p.plan,p.act)}</td><td class="n mut">${p.plan.toFixed(1)}</td>
<td class="n">${p.act.toFixed(1)}</td>
<td class="n ${(p.act-p.plan)<-15?'neg':(p.act-p.plan)<-5?'warn':'mut'}">${(p.act-p.plan).toFixed(1)}</td></tr>`).join('')}</tbody>
<tfoot><tr><td>Portfolio</td><td class="n">${M(SUM.pv)}</td><td class="n">${M(SUM.ev)}</td><td class="n neg">−${M(SUM.pv-SUM.ev)}</td>
<td class="n">${spiChip(SUM.spi)}</td><td></td><td></td><td></td><td></td></tr></tfoot>`;

const SLIP=[["Hail","Structural works — mall and hotel",-413,"Baseline finish 10-Feb-25 vs forecast 30-Mar-26. Everything downstream inherits this."],
 ["Jubail","Hotel interior design",-390,"Forecast 2-Mar-27. Drives hotel FF&E, fit-out and operator mobilisation."],
 ["Jubail","Hotel façade works",-384,"Forecast 24-Feb-27. Blocks weathertight date and internal finishes."],
 ["Jubail","Mall MEP works",-273,"Forecast 29-Dec-26. Sits directly on the mall handover path."],
 ["Dammam","Interior design — fountain",-268,"Forecast 30-Oct-26 vs 4-Feb-26 baseline."],
 ["Dammam","Skylight — external",-268,"Forecast 30-Oct-26; explicitly flagged as blocking MEP final fix."],
 ["Rabwa","Façade works",-252,"Forecast 30-Dec-26. Compounded by unapproved façade maintenance system."],
 ["Jubail","Hotel structural works",-225,"Forecast 2-Feb-27 — structure still incomplete on a hotel."],
 ["Jubail","General site works",-195,"Forecast 29-Dec-26."],
 ["Jubail","Mall finishing works",-194,"Forecast 30-Sep-26."],
 ["Arar","Structural works",-184,"Forecast 31-Jan-26 against 31-Jul-25 baseline — already realised."],
 ["Jubail","Mall excavation and structure",-182,"Forecast 29-Dec-26."],
 ["Jubail","Elevators",-177,"Forecast 16-Dec-26. Long-lead with no recovery lever."],
 ["Al Ahsa","Hotel façade works",-160,"Forecast 28-Nov-26, contract not signed."],
 ["Dammam","Interior design — furniture and landscape",-150,"Two packages at −150 days, neither awarded."],
 ["Rabwa","MEP works",-145,"Forecast 30-Nov-26 at 44% against 58% planned."],
 ["Khobar","Site infrastructure, plantation, fountain, transformer",-141,"Four packages at −141 days, all 0% actual, all in contracting."],
 ["Khobar","Conveying works",-133,"Forecast 9-Sep-26 at 26.6% actual against 62.9% planned."],
 ["Khobar","Wayfinding and screens",-125,"Not started. Cannot open a mall without it."],
 ["Taif","Finishing works — commercial and cinema",-123,"Forecast 7-Sep-26."],
 ["Khobar","MEP works Plot A",-123,"Forecast 30-Sep-26."],
 ["Arar","MEP works",-121,"Forecast 12-Nov-26 at 51% against 100% planned."],
 ["Al Ahsa","MEP works",-119,"Forecast 28-Nov-26 at 24.1% against 100% planned."],
 ["Rabwa","General site works",-109,"Forecast 30-Nov-26 at 25% actual."],
 ["Khobar","MEP works Plot B",-108,"Forecast 15-Sep-26."],
 ["Al Ahsa","General site works",-107,"Forecast 15-Oct-26. Blocks NWC and SEC tie-in."]].sort((a,b)=>a[2]-b[2]);
document.getElementById('sliptab').innerHTML=`
<thead><tr><th>Asset</th><th class="wrapcell">Activity</th><th class="n">Slip<br>days</th><th class="wrapcell">Consequence</th></tr></thead>
<tbody>${SLIP.map(s=>`<tr><td class="pname">${s[0]}</td><td class="wrapcell">${s[1]}</td>
<td class="n ${s[2]<=-180?'neg':'warn'}"><b>${s[2]}</b></td><td class="wrapcell mut">${s[3]}</td></tr>`).join('')}</tbody>`;

document.getElementById('mantab').innerHTML=`
<thead><tr><th>Asset</th><th class="n">Budgeted<br>man-days</th><th class="n">Earned<br>man-days</th><th class="n">Variance</th>
<th class="n">Achievement</th><th>Basis</th></tr></thead>
<tbody>${[...P].sort((a,b)=>(a.mpAct/Math.max(a.mpPlan,1))-(b.mpAct/Math.max(b.mpPlan,1))).map(p=>{
 const r=p.mpAct/Math.max(p.mpPlan,1);
 return `<tr><td class="pname">${p.n}<span class="ploc">${p.loc}</span></td><td class="n">${N(p.mpPlan)}</td>
 <td class="n">${N(p.mpAct)}</td><td class="n neg">${N(p.mpAct-p.mpPlan)}</td>
 <td class="n"><span class="chip ${r>=0.9?'c-green':r>=0.7?'c-amber':'c-red'}">${(r*100).toFixed(0)}%</span></td>
 <td>${p.mpBasis==='suspect'?'<span class="chip c-red">Suspect</span>':p.mpBasis==='weekly'?'<span class="chip c-amber">Weekly</span>':'<span class="chip c-grey">Cumulative</span>'}</td></tr>`}).join('')}</tbody>`;

/* ---- RISKS ---- */
const R=[
 {id:"REG-01",sev:"critical",cat:"Regulatory",t:"Civil Defence suspension threat, Marina Jazan",a:"Marina",b:"Verbal notification from the Civil Defence Authority requiring attendance at the Jazan centre and submission of drawings by the stated deadline. The report states non-compliance results in project suspension plus penalties and fines.",i:"Full site stoppage",l:"Occurring",o:"Technical Manager / Project Director",d:"Immediate"},
 {id:"REG-02",sev:"critical",cat:"Regulatory",t:"Building permit not issued, Buraidah",a:"Buraidah",b:"Permit status recorded as in progress with delay in issuance, on an asset carrying SAR 203M of contract value with structure at 94.5%. Construction is proceeding ahead of permit.",i:"Stop-work order, retrospective compliance cost, insurance void",l:"High",o:"Technical Manager",d:"Within 2 weeks"},
 {id:"REG-03",sev:"high",cat:"Regulatory",t:"SEC and NWC tie-in not secured, Al Ahsa",a:"Al Ahsa",b:"Delay in tie-in with NWC and SEC listed as a live risk. Utility connection is a serial predecessor to commissioning and cannot be compressed.",i:"Handover slips regardless of construction progress",l:"High",o:"MEP Manager",d:"Within 4 weeks"},
 {id:"COM-01",sev:"critical",cat:"Commercial",t:"Owner-side payment default on interim certificates",a:"Khobar, Al Ahsa",b:"Khobar lists delay in payment of contractor interim payment certificates as a risk. Al Ahsa lists delay in payment of consultant IPCs. Both are owner obligations.",i:"Forfeits the delay-damages position; converts contractor delay into compensable delay",l:"Occurring",o:"CEO / Finance",d:"Immediate"},
 {id:"COM-02",sev:"critical",cat:"Commercial",t:"Unlet scope of SAR 959M across the portfolio",a:"Portfolio",b:"Contract value SAR 3,974.6M against approved contract value SAR 3,015.5M. Marina, Buraidah, Taif and Al Ahsa each carry more than half their value unapproved.",i:"Cost certainty does not exist; schedule recovery impossible on unlet packages",l:"Certain",o:"CEO / Procurement",d:"Immediate"},
 {id:"COM-03",sev:"high",cat:"Commercial",t:"Extension of time claim wave",a:"Al Ahsa, Rabwa, Buraidah, Arar",b:"Al Ahsa and Rabwa report EOT applications submitted and pending client review. Buraidah states additional extensions will be reviewed due to previous work stoppages. No claimed-days figure disclosed anywhere.",i:"Unquantified prolongation cost and date exposure",l:"Occurring",o:"Contracts / QS",d:"Within 2 weeks"},
 {id:"COM-04",sev:"high",cat:"Commercial",t:"Contractor reporting non-compliance, Dammam",a:"Dammam",b:"The contractor has not submitted the weekly report with required supporting data despite repeated letters and emails. Dammam is 53% of portfolio value.",i:"Largest asset's progress data unverified; weakens future claim defence",l:"Occurring",o:"Project Director",d:"Immediate"},
 {id:"COM-05",sev:"medium",cat:"Commercial",t:"No forecast final cost anywhere in the portfolio",a:"Portfolio",b:"No asset reports anticipated final account, variation register value or contingency drawdown. Contingency of roughly SAR 40M shows zero certified across all ten sheets.",i:"Board cannot be given a defensible outturn cost",l:"Certain",o:"Cost Manager",d:"Next reporting cycle"},
 {id:"REV-01",sev:"critical",cat:"Revenue",t:"No lettable area published on nine of ten assets",a:"Portfolio",b:"Only Al Othaim Marina publishes GLA. Every other asset reports gross built-up area and unit counts only, with no GLA, NLA or key schedule by component.",i:"Revenue cannot be forecast from delivery reporting; every projection is a modelled assumption",l:"Certain",o:"Technical Manager / Leasing",d:"Within 4 weeks"},
 {id:"REV-02",sev:"critical",cat:"Revenue",t:"No rent commencement date on any asset",a:"Portfolio",b:"No tenant handover milestone, no fit-out guide issue date, no opening date, no leasing status. The delivery programme has no revenue event attached to it.",i:"Revenue start date unknown and unmanaged across SAR 3.97B",l:"Certain",o:"CEO / Leasing",d:"Within 4 weeks"},
 {id:"REV-03",sev:"high",cat:"Revenue",t:"SAR 1,020M of capital in classes with no modelled revenue",a:"Portfolio",b:"Common areas, parking and infrastructure (SAR 906.7M), entertainment and MICE (SAR 107.6M) and warehouse (SAR 5.5M) carry capital with no area, pricing or operating data in the pack.",i:"26% of portfolio capital cannot be tested for return",l:"Certain",o:"Cost Manager / Leasing",d:"Within 6 weeks"},
 {id:"REV-04",sev:"high",cat:"Revenue",t:"Dammam Park hotel key count not published",a:"Dammam",b:"The sheet reports 275 residential units and 980 retail units but no key count for the hotel component of a G+14 tower.",i:"Portfolio hotel revenue understated; largest asset's return cannot be assessed",l:"Certain",o:"Technical Manager",d:"Within 2 weeks"},
 {id:"REV-05",sev:"medium",cat:"Revenue",t:"Residential exit strategy undefined",a:"Dammam",b:"SAR 557M of residential contract value, 14% of the portfolio, with 275 units. Nothing in the pack indicates whether these are held for rent or built for sale.",i:"A sales exit changes the cashflow shape and the funding requirement entirely",l:"Certain",o:"CEO / Finance",d:"Within 6 weeks"},
 {id:"PRC-01",sev:"critical",cat:"Procurement",t:"Hail: seven packages entirely unawarded",a:"Hail",b:"Façade, roof insulation, elevators, furniture, landscape and fountain have no contractor awarded. Finishing works contract not issued. MEP awaiting signature from both parties. Structural contract signing pending from the owner side.",i:"Handover date undefinable",l:"Certain",o:"Procurement",d:"Immediate"},
 {id:"PRC-02",sev:"critical",cat:"Procurement",t:"Al Ahsa: hotel finishes, MEP and elevator contracts unsigned",a:"Al Ahsa",b:"Explicitly listed under issues. Hotel MEP shows SAR 28.1M contract with SAR 0.56M approved. Hotel finishes and façade show zero approved value.",i:"Hotel completion not achievable on current programme",l:"Certain",o:"Procurement",d:"Immediate"},
 {id:"PRC-03",sev:"high",cat:"Procurement",t:"Khobar: six external packages at 0% with contracting incomplete",a:"Khobar",b:"Site infrastructure networks, plantation and fountain, middle area landscape, transformer connection, STC/Mobily communications and wayfinding all 0% actual with contracting in process or not started.",i:"Mall is 85% built and cannot open — these are opening-critical",l:"Certain",o:"Procurement",d:"Within 2 weeks"},
 {id:"PRC-04",sev:"high",cat:"Procurement",t:"Marina: electromechanical contractor not approved",a:"Marina",b:"Report states a contractor for electromechanical works still needs approval, on an asset where MEP, finishing and façade all show zero approved value against SAR 21.3M of contract.",i:"MEP cannot start; every downstream trade waits",l:"Certain",o:"Procurement",d:"Within 2 weeks"},
 {id:"PRC-05",sev:"high",cat:"Procurement",t:"Taif: hotel phase effectively unprocured",a:"Taif",b:"Hotel carries SAR 77.4M of contract value with SAR 9.5M approved. MEP, finishes and façade show no approved value at all.",i:"SAR 68M of scope with no programme, price or contractor",l:"Certain",o:"Procurement",d:"Within 4 weeks"},
 {id:"PRC-06",sev:"medium",cat:"Procurement",t:"Soft-landscape and FF&E packages unawarded across five assets",a:"Dammam, Rabwa, Arar, Buraidah, Hail",b:"Furniture, landscape and fountain packages show blank, TBD or not-awarded status. Buraidah's own sheet asks 'What is the status??' against façade and elevator.",i:"Late award of visible finish packages damages opening quality",l:"High",o:"Procurement",d:"Within 6 weeks"},
 {id:"SUP-01",sev:"high",cat:"Supply chain",t:"Elevator delivery delay, KONE",a:"Dammam",b:"Remaining elevators delayed since 1-Mar-26. Jubail elevators separately at −177 days.",i:"Vertical transportation gates occupancy certification",l:"Occurring",o:"MEP Manager",d:"Within 2 weeks"},
 {id:"SUP-02",sev:"high",cat:"Supply chain",t:"Electrical long-lead package delay, Arar",a:"Arar",b:"Transformer and RMU, ATS, MDB and SMDB panels, BMS, data and CCTV active equipment, CBS and lighting control all delayed. Mechanical FF pumps, domestic and hot water pumps and RO system also delayed.",i:"No energisation, no commissioning, no handover",l:"Occurring",o:"MEP Manager",d:"Immediate"},
 {id:"SUP-03",sev:"high",cat:"Supply chain",t:"Medium-voltage and busway delivery delays, Dammam",a:"Dammam",b:"Missing busway and cable from CLC since 15-Jul-26. CCMS medium-voltage delay from Wafcon since 25-Jul-26. Water meter and grease interceptor delay from GTS since 1-Aug-26.",i:"Blocks MEP final fix and energisation on the largest asset",l:"Occurring",o:"MEP Manager",d:"Within 2 weeks"},
 {id:"SUP-04",sev:"medium",cat:"Supply chain",t:"Steel structure material delivery delay",a:"Buraidah",b:"The sole major area of concern, against a structure package at 94.5% and a zone 5 steel frame in progress.",i:"Delays weathertight date and MEP first fix",l:"High",o:"Project Director",d:"Within 3 weeks"},
 {id:"RES-01",sev:"critical",cat:"Resourcing",t:"Al Ahsa at 31% of budgeted man-days",a:"Al Ahsa",b:"40,300 earned man-days against 130,768 budgeted. SPI 0.31. No scenario in which the current labour force delivers the baseline.",i:"Programme is fictional until labour is trebled or the date rebaselined",l:"Certain",o:"Project Director",d:"Immediate"},
 {id:"RES-02",sev:"high",cat:"Resourcing",t:"Arar at 51% of budgeted man-days",a:"Arar",b:"17,051 earned against 33,281 budgeted, with MEP at 51% and finishing at 27% against 100% planned.",i:"Hotel completion date not achievable as reported",l:"Certain",o:"Project Director",d:"Within 2 weeks"},
 {id:"RES-03",sev:"high",cat:"Resourcing",t:"GTS manpower and material shortage, Dammam",a:"Dammam",b:"Flagged since 1-Jul-26 and unresolved. GTS holds MEP scope on the largest asset in the portfolio.",i:"MEP is 29% of Dammam contract value with SAR 61.2M unpaid on that package alone",l:"Occurring",o:"MEP Manager",d:"Immediate"},
 {id:"RES-04",sev:"medium",cat:"Resourcing",t:"Labour reduction due to humidity, Khobar",a:"Khobar",b:"Reported as the explanation for a −46 man-day weekly variance. Seasonal and predictable, so it belongs in the baseline not in variance reporting.",i:"Recurring seasonal loss not planned for",l:"Certain",o:"Planning",d:"Next baseline"},
 {id:"DES-01",sev:"critical",cat:"Design",t:"MEP design issues driving long-lead approval failure, Dammam",a:"Dammam",b:"The report states MEP design issues at the residential building, hotel and conference hall have caused delays that affected approval of long-lead items and that consequently the project will not complete within the timeline. The source pack itself declares the date is gone.",i:"Stated non-completion on the SAR 2.12B asset",l:"Certain",o:"Technical Manager",d:"Immediate"},
 {id:"DES-02",sev:"high",cat:"Design",t:"Frequent drawing revisions causing rework, Rabwa",a:"Rabwa",b:"Repeated architectural and MEP revisions causing rework and disrupted sequencing, plus delays in client decisions on critical finishing matters. Second-floor pool and rainwater drainage not commenced. VRF louvres not started, blocking façade fans. Façade maintenance system unapproved, blocking roof waterproofing.",i:"Four interlocking design blockages on one asset",l:"Occurring",o:"Technical Manager",d:"Within 2 weeks"},
 {id:"DES-03",sev:"high",cat:"Design",t:"Finishing and MEP drawings not submitted or approved, Hail",a:"Hail",b:"Design and drawings for finishing and MEP not submitted or approved. MEP contractors have not submitted programmes. The sheet warns the slow pace may prevent completion within the specified time.",i:"Cannot tender or award the packages that are already unawarded",l:"Certain",o:"Technical Manager",d:"Immediate"},
 {id:"DES-04",sev:"medium",cat:"Design",t:"Client-side design information outstanding, Dammam",a:"Dammam",b:"Irrigation system design information required from the client since 30-Jun-26; landscape works not started since the same date.",i:"Owner-caused delay on an external works package",l:"Occurring",o:"Technical Manager",d:"Within 2 weeks"},
 {id:"INT-01",sev:"high",cat:"Interface",t:"Skylight sequence blocking MEP final fix, Dammam",a:"Dammam",b:"Skylight E and F supporting works delayed; skylight delay explicitly flagged as impacting MEP final fix since 30-Jul-26. Entrance door and skylight area on hold pending site readiness. Health club civil works delaying MEP and finishing in Zone L.",i:"Three interface blockages converging on the same finishing sequence",l:"Occurring",o:"Project Director",d:"Within 2 weeks"},
 {id:"INT-02",sev:"medium",cat:"Interface",t:"Consultant and contractor submission backlog, Jubail",a:"Jubail",b:"Consolidated mall drawings not submitted, roof aluminium colour approval outstanding, façade testing requirements not issued, fire and smoke stopping not commenced, skylight steel support details outstanding.",i:"Five open items each with a stated date passed or imminent",l:"Occurring",o:"Project Director",d:"Within 1 week"},
 {id:"HND-01",sev:"critical",cat:"Handover",t:"Testing and handover at 0% on every asset",a:"Portfolio",b:"Nine dashboards carry a testing and handing-over line weighted 1.5% to 2.0%. All nine report 0.00% actual. Dammam does not carry the line. No commissioning plan, no authority inspection sequence, no practical completion date.",i:"Handover unplanned across a SAR 3.97B portfolio",l:"Certain",o:"CEO / Delivery Director",d:"Within 4 weeks"},
 {id:"HND-02",sev:"medium",cat:"Handover",t:"No operator mobilisation milestones on six hotel assets",a:"Dammam, Jubail, Rabwa, Arar, Al Ahsa, Buraidah",b:"Six assets contain hotel or serviced-apartment components. No operator readiness, technical services review, pre-opening or FF&E installation milestone appears in any sheet.",i:"Hotel pre-opening typically needs 6-9 months of parallel planning",l:"High",o:"Delivery Director",d:"Within 6 weeks"}];
const cats=[...new Set(R.map(r=>r.cat))];let filt="All";
const fb=document.getElementById('rfilters');
["All","Critical only",...cats].forEach(c=>{const b=document.createElement('button');b.textContent=c;
 b.setAttribute('aria-pressed',c==="All");
 b.onclick=()=>{filt=c;[...fb.children].forEach(x=>x.setAttribute('aria-pressed',x===b));drawR();};fb.appendChild(b);});
const so={critical:0,high:1,medium:2};
function drawR(){const list=R.filter(r=>filt==="All"?1:filt==="Critical only"?r.sev==="critical":r.cat===filt).sort((a,b)=>so[a.sev]-so[b.sev]);
 document.getElementById('risks').innerHTML=list.map(r=>`<div class="rk sev-${r.sev}">
 <div class="rk-h"><span class="rk-id">${r.id}</span><span class="chip ${r.sev==='critical'?'c-red':r.sev==='high'?'c-amber':'c-blue'}">${r.sev}</span>
 <span class="chip c-grey">${r.cat}</span><span class="rk-t">${r.t}</span></div><p class="rk-b">${r.b}</p>
 <div class="rk-m"><span>ASSET <b>${r.a}</b></span><span>IMPACT <b>${r.i}</b></span><span>LIKELIHOOD <b>${r.l}</b></span>
 <span>OWNER <b>${r.o}</b></span><span>ACT BY <b>${r.d}</b></span></div></div>`).join('')
 +`<p class="lede" style="margin-top:16px">Showing ${list.length} of ${R.length} risks.</p>`;}
drawR();

/* ---- MITIGATION ---- */
const MIT=[
 {who:"CEO decisions — nobody else can make these",c:"red",items:[
  ["Clear the payment default this week","Khobar contractor IPCs and Al Ahsa consultant IPCs. Until these are paid you have no defensible position on any delay claim in the portfolio.","Finance","Immediate"],
  ["Convene a single procurement war room for the 37 unsigned packages","Hail, Al Ahsa hotel, Taif hotel, Marina electromechanical and Khobar externals. One award decision meeting per week with pre-cleared authority limits.","Procurement + CEO","Week 1"],
  ["Sign the Hail structural contract","The sheet records signing as pending from the owner side on a package already 413 days late.","CEO","Immediate"],
  ["Order a rebaseline of Al Ahsa, Arar and Rabwa","SPI 0.31, 0.69 and 0.74 with labour at 31%, 51% and 92% of budget. These programmes are not recoverable.","Planning + Delivery Director","Week 2"],
  ["Commission an area schedule and rent roll for all ten assets","GLA, NLA and key counts by component plus signed heads of terms. Without it every revenue number on this dashboard stays an assumption.","Technical Manager + Leasing","Week 3"],
  ["Decide the Dammam residential exit","SAR 557M and 275 units with no stated hold-or-sell position. The answer changes the funding requirement.","CEO + Finance","Week 4"],
  ["Instruct a portfolio handover and opening strategy","Appoint a commissioning lead, define practical completion per asset, add tenant handover and rent commencement to the weekly report as mandatory fields.","Delivery Director","Week 4"]]},
 {who:"Revenue and asset management",c:"blue",items:[
  ["Replace assumed rents with actual rent roll and heads of terms","The retail rent assumption alone moves portfolio NOI by more than SAR 25M per SAR 200/sqm of change.","Leasing","3 weeks"],
  ["Enter the Dammam Park hotel key count","Not published in the source pack. The largest asset's hotel revenue is currently zero in the model.","Technical Manager","2 weeks"],
  ["Verify the 80 sqm average retail unit assumption per asset","Calibrated on Marina, which is community retail with kiosks. Regional malls with department-store anchors will run materially higher.","Leasing","3 weeks"],
  ["Build the lease-up curve per asset","These are stabilised figures. Year one revenue will be materially below and needs its own line in the cashflow.","Leasing + Finance","4 weeks"],
  ["Price the entertainment, MICE and warehouse components","SAR 113M of capital with no revenue basis in the pack at all.","Leasing","6 weeks"],
  ["Gross construction cost up to full development cost","Land, professional fees, finance and pre-opening sit outside this pack. The yield shown is flattered until they are added.","Finance","4 weeks"]]},
 {who:"Technical — design and approvals",c:"amber",items:[
  ["Close the Dammam MEP design issues at residential, hotel and conference hall","The report already states the project will not complete within the timeline because of these. Freeze the design and issue one consolidated IFC set.","Technical Manager","2 weeks"],
  ["Break the four-way Rabwa deadlock","Second-floor pool, rainwater drainage, VRF louvres and façade maintenance system. Decide all four in one session.","Technical Manager","2 weeks"],
  ["Issue Hail finishing and MEP design for tender","No design means no tender means no award. Upstream of every other Hail problem.","Technical Manager","3 weeks"],
  ["Release the Dammam irrigation design information","Outstanding from the client side since 30-Jun-26; landscape has not started as a result.","Technical Manager","1 week"],
  ["Impose a drawing revision freeze protocol","Revisions after IFC require written CEO-level approval and a cost impact statement.","Technical Manager","Immediate"]]},
 {who:"Regulatory and utilities",c:"red",items:[
  ["Attend the Jazan Civil Defence centre and submit drawings before the deadline","Suspension and fines are the stated consequence. Send the technical manager personally.","Project Director","Immediate"],
  ["Escalate the Buraidah building permit","SAR 203M of construction is proceeding with the permit unissued. Establish whether works must pause.","Technical Manager","2 weeks"],
  ["Formalise SEC and NWC tie-in applications at Al Ahsa","Utility connection is a serial predecessor to commissioning.","MEP Manager","4 weeks"],
  ["Build a permits and approvals register across all ten assets","Civil Defence, MOMRAH occupancy, SEC energisation, NWC connection, lift authority — with dates, owners and status.","Technical Manager","4 weeks"]]},
 {who:"Supply chain and MEP",c:"amber",items:[
  ["Escalate KONE elevator delivery to executive level","Delayed since 1-Mar-26 at Dammam and −177 days at Jubail. Vertical transportation gates occupancy certification.","MEP Manager","2 weeks"],
  ["Recover the Arar electrical long-lead package","Consider expediting fees or alternative suppliers; the cost is trivial against prolongation.","MEP Manager","Immediate"],
  ["Resolve CLC busway, Wafcon MV and GTS water meter delays at Dammam","All three flagged in July and unresolved. Set a delivery-or-substitute deadline.","MEP Manager","2 weeks"],
  ["Issue a formal notice to GTS on manpower and materials","Flagged since 1-Jul-26 on the largest asset. Notice creates the record you will need.","Project Director","1 week"]]},
 {who:"Contract administration",c:"amber",items:[
  ["Issue formal notice to the Dammam contractor on reporting non-compliance","Repeated verbal and written reminders have failed. Escalate to a contractual notice.","Contracts","1 week"],
  ["Quantify every open EOT claim in days and SAR","No asset discloses claimed days. You cannot manage what has not been counted.","QS / Contracts","3 weeks"],
  ["Build a variation register per asset","Jubail alone discloses a design-change cost line. Ten live sites with one visible variation is not credible.","Cost Manager","4 weeks"],
  ["Reconcile the SAR 96.7M certified-unpaid balance and the two assets paid ahead of certification","Al Ahsa and Hail show payment running past certification.","Finance + QS","2 weeks"],
  ["Confirm retention held and bond and insurance expiry across all contracts","Neither appears anywhere in the pack. On SAR 2.15B certified, retention is likely material.","QS","4 weeks"]]},
 {who:"Reporting discipline",c:"blue",items:[
  ["Mandate one cut-off date for all ten dashboards","Three different reporting dates in one pack makes consolidation indefensible.","Planning","Next cycle"],
  ["Standardise EVM and manpower to a cumulative SAR and man-day basis","Taif, Khobar and Hail report on different bases in the same columns.","Planning","Next cycle"],
  ["Eliminate formula errors before publication","Five sheets ship with visible #DIV/0! and one with #REF!.","Planning","Immediate"],
  ["Add an area schedule to every weekly report","GFA, BUA, GLA and NLA by component plus key counts. Nine of ten assets currently publish no lettable area.","Planning","Next cycle"],
  ["Add mandatory fields: forecast final cost, variations, contingency drawn, retention, EOT days, practical completion, tenant handover, rent commencement","These eight fields are the difference between a construction report and a development report.","Planning","Next cycle"]]}];
document.getElementById('mitig').innerHTML=MIT.map(g=>`<div class="sect">
<div class="sect-h"><h2 style="color:${g.c==='red'?'var(--red)':g.c==='amber'?'var(--amber)':'var(--blue)'}">${g.who}</h2>
<div class="rule"></div><div class="note">${g.items.length} actions</div></div>
<div class="scroll"><table class="t-mit"><thead><tr><th class="wrapcell" style="width:26%">Action</th>
<th class="wrapcell">Why it matters</th><th style="width:16%">Owner</th><th style="width:11%">By</th></tr></thead>
<tbody>${g.items.map(i=>`<tr><td class="wrapcell" style="font-weight:600">${i[0]}</td><td class="wrapcell mut">${i[1]}</td>
<td>${i[2]}</td><td><span class="chip ${i[3]==='Immediate'?'c-red':(i[3]==='Week 1'||i[3]==='1 week')?'c-amber':'c-grey'}">${i[3]}</span></td></tr>`).join('')}
</tbody></table></div></div>`).join('');

/* ---- PACKAGES ---- */
const PKG=[
 ["Hail","Structural works","Modern Settlement","Awarded, unsigned","Contract signing pending from owner side","critical"],
 ["Hail","MEP works","Matic International","Awarded, unsigned","Awaiting signature from both parties","critical"],
 ["Hail","Finishing works","Modern Settlement","Contract not issued","The contract has not been issued yet","critical"],
 ["Hail","Façade works","—","Not awarded","No contractor has been awarded yet","critical"],
 ["Hail","Roof insulation","—","Not awarded","No contractor has been awarded yet","high"],
 ["Hail","Elevators","—","Not awarded","No contractor has been awarded yet","critical"],
 ["Hail","Furniture / FF&E","—","Not awarded","No contractor has been awarded yet","high"],
 ["Hail","Landscape","—","Not awarded","No contractor has been awarded yet","medium"],
 ["Hail","Fountain","—","Not awarded","No contractor has been awarded yet","medium"],
 ["Al Ahsa","Hotel finishing works","Roumeh","Not signed","Mall only signed; hotel scope outstanding","critical"],
 ["Al Ahsa","Hotel MEP works","Mrooj","Not signed","SAR 28.1M contract, SAR 0.56M approved","critical"],
 ["Al Ahsa","Elevators","TKE","Not signed","Listed under issues as still unsigned","critical"],
 ["Al Ahsa","Façade works","Rataal","No signing date","Nomination 31-Jan-26, no contract signing date recorded","high"],
 ["Al Ahsa","Furniture / FF&E","TBD","Not awarded","Vendor to be determined","medium"],
 ["Khobar","Site infrastructure networks A & B","Many","In process","0% actual against 0% planned; −141 days","critical"],
 ["Khobar","Plantation, irrigation & fountain A & B","—","In process","0% actual; delay in contracting flagged as a risk","high"],
 ["Khobar","Middle area landscape","—","Not started","0% actual; delay in contracting flagged as a risk","high"],
 ["Khobar","Transformer delivery & connection","—","In process","0% actual; power supply contract listed as top risk","critical"],
 ["Khobar","Communication network (STC / Mobily)","—","Not started","0% actual","medium"],
 ["Khobar","Wayfinding & screens","—","Not started","0% actual; opening-critical","high"],
 ["Marina","Electromechanical works","—","Not approved","Report states a contractor needs to be approved","critical"],
 ["Marina","MEP works","—","Not awarded","No vendor recorded; SAR 6.6M contract, zero approved","critical"],
 ["Marina","Finishing works","—","Not awarded","No vendor recorded; SAR 5.0M contract, zero approved","high"],
 ["Marina","Façade works","—","Not awarded","No vendor recorded","high"],
 ["Marina","General site works","—","Not awarded","No vendor recorded","medium"],
 ["Taif","Hotel MEP works","—","Not awarded","SAR 31.7M contract, zero approved","critical"],
 ["Taif","Hotel finishing works","—","Not awarded","SAR 20.6M contract, zero approved","critical"],
 ["Taif","Hotel façade works","—","Not awarded","SAR 6.6M contract, zero approved","high"],
 ["Taif","Elevators","—","Not awarded","Vendor field blank","medium"],
 ["Taif","Furniture / FF&E","—","Not awarded","Vendor field blank","medium"],
 ["Dammam","Furniture / FF&E","—","Not awarded","Interior design at −150 days","high"],
 ["Dammam","Landscape","—","Not signed","Nomination 17-Jan-26, forecast 1-Jul-26, unsigned","high"],
 ["Dammam","Fountain","—","Not awarded","Interior design at −268 days","medium"],
 ["Dammam","Hotel MEP & finishing","—","Not signed","Forecast 22-Jul-26 and 30-Jul-26, unsigned","critical"],
 ["Rabwa","Furniture, landscape, fountain","NA","Not awarded","All three recorded as NA with 30-Dec-26 nomination","medium"],
 ["Arar","General site, elevator, FF&E, landscape, fountain","—","Not awarded","Vendor fields blank","high"],
 ["Buraidah","Elevator, furniture, landscape, fountain","TBD","Not awarded","All four TBD; sheet queries façade and elevator status","high"]];
kpi(document.getElementById('pkgkpis'),[
 {l:"Packages unsigned or unawarded",v:String(PKG.length),c:"red",f:"Across 9 of 10 assets. Only Jubail is fully let."},
 {l:"On the critical path",v:String(PKG.filter(p=>p[5]==="critical").length),c:"red",f:"MEP, finishing, façade, elevators and power connection."},
 {l:"Unlet value",v:"SAR "+M(SUM.unlet)+"M",c:"amber",f:pct(SUM.unlet/SUM.contract)+" of portfolio contract value."},
 {l:"Worst coverage",v:"Marina 34%",c:"red",f:"Approved as a share of contract value. Buraidah 37%, Taif 39%, Al Ahsa 47%."}]);
document.getElementById('pkgtab').innerHTML=`
<thead><tr><th>Asset</th><th class="wrapcell">Package</th><th>Nominated vendor</th><th>Status</th>
<th class="wrapcell">Source note</th><th>Path</th></tr></thead>
<tbody>${PKG.map(p=>`<tr><td class="pname">${p[0]}</td><td class="wrapcell">${p[1]}</td><td class="mut">${p[2]}</td>
<td><span class="chip ${/Not awarded|not issued|Not approved|Not started/.test(p[3])?'c-red':'c-amber'}">${p[3]}</span></td>
<td class="wrapcell mut">${p[4]}</td>
<td><span class="chip ${p[5]==='critical'?'c-red':p[5]==='high'?'c-amber':'c-grey'}">${p[5]}</span></td></tr>`).join('')}</tbody>`;
document.getElementById('cover').innerHTML=[...P].sort((a,b)=>(a.approved/a.contract)-(b.approved/b.contract)).map(p=>{
 const cov=p.approved/p.contract;
 return `<div class="spine" style="grid-template-columns:210px 1fr 190px">
 <div class="nm">${p.n}<span>${p.loc.toUpperCase()}</span></div>
 <div class="bar"><i style="width:${cov*100}%;background:${cov<0.5?'var(--red)':cov<0.8?'var(--amber)':'var(--green)'};opacity:.82"></i></div>
 <div class="amt">${(cov*100).toFixed(0)}% &middot; unlet ${M(p.unlet)}M</div></div>`}).join('');

/* ---- HANDOVER ---- */
const HO=[["Dammam","0% — line absent","30-Dec-28","Structure and MEP still live; T&C line not present in the report."],
 ["Jubail","0.00%","2-Mar-27","Highest slippage in portfolio; hotel interior at −390 days."],
 ["Khobar","0.00%","30-Oct-26","85% built but six opening-critical external packages at 0%."],
 ["Al Ahsa","0.00%","28-Nov-26","SEC and NWC tie-in unsecured; hotel contracts unsigned."],
 ["Rabwa","0.00%","30-Dec-26","Four design deadlocks unresolved; façade at −252 days."],
 ["Arar","0.00%","12-Nov-26","Electrical long leads undelivered; no energisation path."],
 ["Taif","0.00%","30-Sep-26","Hotel unprocured; entertainment zone nearing completion."],
 ["Hail","0.00%","22-Nov-26","Seven packages unawarded; date is not meaningful."],
 ["Marina","0.00%","29-Apr-27","Civil Defence suspension risk live; electromechanical unawarded."],
 ["Buraidah","0.00%","18-Sep-27","Building permit unissued; steel delivery delayed."]];
document.getElementById('hotab').innerHTML=`
<thead><tr><th>Asset</th><th class="n">T&amp;C<br>actual</th><th>Commissioning<br>plan</th><th>Authority<br>sequence</th>
<th>Snagging<br>register</th><th>Tenant<br>handover</th><th>Operator<br>readiness</th><th class="n">Latest forecast<br>finish</th>
<th class="wrapcell">Blocking issue</th></tr></thead>
<tbody>${HO.map(h=>`<tr><td class="pname">${h[0]}</td><td class="n neg">${h[1]}</td>
${[1,2,3,4,5].map(()=>`<td><span class="chip c-red">Not tracked</span></td>`).join('')}
<td class="n">${h[2]}</td><td class="wrapcell mut">${h[3]}</td></tr>`).join('')}</tbody>`;
const HZN=[["Dammam","30-Dec-28","Residential MEP works","28 months from reporting date"],
 ["Buraidah","18-Sep-27","Hotel MEP, finishing, elevator, FF&E","13 months"],
 ["Marina","29-Apr-27","Mall MEP works","8 months"],["Jubail","2-Mar-27","Hotel interior design","6 months"],
 ["Rabwa","30-Dec-26","Façade and finishing works","4 months"],["Al Ahsa","28-Nov-26","MEP and façade works","3 months"],
 ["Hail","22-Nov-26","MEP and finishing works","3 months — with seven packages unawarded"],
 ["Arar","12-Nov-26","MEP works","3 months"],["Khobar","30-Oct-26","Externals and wayfinding","2 months"],
 ["Taif","30-Sep-26","Hotel structure","1 month — hotel scope unprocured"]];
document.getElementById('hzntab').innerHTML=`
<thead><tr><th>Asset</th><th class="n">Latest forecast finish</th><th class="wrapcell">Driving activity</th>
<th class="wrapcell">Runway from reporting date</th></tr></thead>
<tbody>${HZN.map(h=>`<tr><td class="pname">${h[0]}</td><td class="n">${h[1]}</td><td class="wrapcell">${h[2]}</td>
<td class="wrapcell mut">${h[3]}</td></tr>`).join('')}</tbody>`;

/* ---- DATA QUALITY ---- */
const DQ=[
 ["DQ-01","Critical","Payment exceeds certification","Al Ahsa and Hail","Paid exceeds certified by SAR 2.58M and SAR 2.18M. Al Ahsa retail structural shows a negative remaining-to-pay of SAR 0.64M.","Either advances are unreconciled or the columns use different bases. Cash position unreliable on those assets."],
 ["DQ-02","Critical","EVM reported on inconsistent bases","Taif, Khobar, Hail","Taif reports planned value SAR 15.7M against a SAR 195.8M contract with SAR 41.2M already certified — a period figure in a cumulative column. Khobar reports 578 man-days where others report hundreds of thousands.","The consolidated SPI of 0.888 is directionally right but not defensible line by line."],
 ["DQ-03","Critical","No lettable area published on nine of ten assets","Portfolio","Only Marina publishes GLA (9,240 retail store, 810 kiosk, 2,305 anchor). Others publish BUA, GFA and unit counts only.","Revenue cannot be reported, only modelled. Every projection is an assumption."],
 ["DQ-04","High","Duplicated figures across two assets","Taif and Buraidah","Both report budgeted manpower 18,250, earned 16,250, variance −2,000 and 89.04% performance. Identical to the digit.","One of the two is a copy-paste. Neither can be trusted until confirmed."],
 ["DQ-05","High","Manpower figure implausible","Hail","53 budgeted man-days with 0 earned, on an asset where the skeleton is 100% complete and SAR 63.6M certified.","Manpower reporting at Hail is not functioning."],
 ["DQ-06","High","Corrupted area figures","Hail","Mall area reported as 32,262,046 sqm and total GFA as 30,261,076 sqm against a total mall BUA of 74,393 sqm. Factor-of-1,000 error.","Area data at Hail cannot be used for density, cost-per-sqm or revenue calculation."],
 ["DQ-07","High","Reporting dates not synchronised","Portfolio","Three cut-offs in one pack: 13, 19 and 20 August. Four assets are a week older than the rest.","Any consolidated total mixes two reporting weeks."],
 ["DQ-08","High","Visible formula errors in a published document","Rabwa, Arar, Buraidah, Hail, Taif","#DIV/0! appears in the progress overview of five assets. #REF! appears at Taif.","Signals the underlying workbook is not controlled."],
 ["DQ-09","Medium","Remaining-to-pay understates exposure","Portfolio","Reported remaining totals SAR 1,524.3M. Contract less paid is SAR 1,925.5M. Gap SAR 401.2M.","Forward cash forecast short by roughly SAR 400M."],
 ["DQ-10","Medium","Negative remainders on three lines","Dammam ×2, Al Ahsa ×1","Dammam general −SAR 0.29M, Dammam chiller yard structural SAR 0.00M, Al Ahsa retail structural −SAR 0.64M.","Overpayment or mis-mapped columns."],
 ["DQ-11","Medium","Progress percentages inconsistent with header summaries","Hail","Header reports 56% planned and 47% actual; the progress overview reports 58.37% and 50.75%.","Two different progress figures on the same page."],
 ["DQ-12","Medium","Contingency shows zero drawdown everywhere","Portfolio","Roughly SAR 40M of contingency across ten assets, none certified, on projects with acknowledged design changes and rework.","Either untouched, which is implausible, or drawdown hidden in package lines."]];
document.getElementById('dqtab').innerHTML=`
<thead><tr><th>Ref</th><th>Severity</th><th class="wrapcell">Defect</th><th class="wrapcell">Where</th>
<th class="wrapcell">Evidence</th><th class="wrapcell">Consequence</th></tr></thead>
<tbody>${DQ.map(d=>`<tr><td class="mut" style="font-family:var(--mono);font-size:11px">${d[0]}</td>
<td><span class="chip ${d[1]==='Critical'?'c-red':d[1]==='High'?'c-amber':'c-blue'}">${d[1]}</span></td>
<td class="wrapcell" style="font-weight:600">${d[2]}</td><td class="wrapcell mut">${d[3]}</td>
<td class="wrapcell mut">${d[4]}</td><td class="wrapcell">${d[5]}</td></tr>`).join('')}</tbody>`;
</script>
</html>
