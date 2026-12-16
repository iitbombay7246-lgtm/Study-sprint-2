<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#102b46">
<title>StudySprint — Smart Study Planner</title>
<style>
:root{--navy:#102b46;--blue:#2563eb;--teal:#0f9b8e;--ink:#172b42;--muted:#64748b;--line:#e4eaf1;--bg:#f4f7fb;--white:#fff;--orange:#f59e0b;--red:#dc5353;--green:#16845d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif}
header{background:linear-gradient(115deg,#102b46,#174b68);color:white;padding:24px max(20px,calc((100% - 1180px)/2));}
.top{display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}.brand{font-size:23px;font-weight:800;letter-spacing:-.6px}.brand span{color:#6ee7d4}.tag{font-size:12px;color:#c6d8e6;letter-spacing:1.5px;text-transform:uppercase}
main{max-width:1180px;margin:26px auto;padding:0 18px 50px}.welcome{display:flex;justify-content:space-between;align-items:end;gap:16px;margin-bottom:20px;flex-wrap:wrap}.welcome h1{font-size:26px;margin:0 0 4px}.welcome p{margin:0;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px}.panel,.stat{background:var(--white);border:1px solid var(--line);border-radius:16px;box-shadow:0 5px 18px #15345108}.stat{padding:17px}.stat .label{font-size:12px;color:var(--muted);font-weight:650}.stat .value{font-size:28px;font-weight:800;margin-top:5px;letter-spacing:-.8px}.stat .sub{font-size:12px;color:var(--muted)}
.content{display:grid;grid-template-columns:1.05fr .95fr;gap:16px;margin-top:16px}.panel{padding:19px}.panel h2{font-size:17px;margin:0 0 14px}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{display:flex;flex-direction:column;gap:5px}.field.full{grid-column:1/-1}label{font-size:12px;font-weight:700;color:#42556b}input,select{width:100%;padding:11px 12px;border:1px solid #d6e0eb;border-radius:10px;background:white;color:var(--ink);font:inherit;min-width:0}input:focus,select:focus{outline:3px solid #2563eb20;border-color:var(--blue)}
button{border:0;border-radius:10px;padding:10px 14px;font:700 13px inherit;cursor:pointer;background:var(--blue);color:white}button:hover{filter:brightness(.96)}button:focus-visible{outline:3px solid #60a5fa;outline-offset:2px}.btn-secondary{background:#eaf0f7;color:#28415b}.btn-danger{background:#fff0f0;color:#b63b3b}.btn-small{padding:7px 10px;font-size:12px}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}
.progress-wrap{height:12px;background:#e9eff5;border-radius:20px;overflow:hidden;margin:12px 0 7px}.progress{height:100%;width:0;background:linear-gradient(90deg,#0f9b8e,#43c6a8);border-radius:20px;transition:width .25s}.progress-meta{display:flex;justify-content:space-between;color:var(--muted);font-size:12px}
.alerts{display:grid;gap:9px}.alert{padding:11px 12px;border-radius:11px;background:#fff8e8;border:1px solid #f6e4b9;color:#765313;font-size:13px}.alert.good{background:#edfaf5;border-color:#c7ebdc;color:#17654b}.alert.info{background:#eff6ff;border-color:#d7e6fb;color:#28558c}
.chart-area{height:230px;position:relative}.chart-area canvas{width:100%;height:100%;display:block}.chart-note{color:var(--muted);font-size:12px;margin-top:4px}
.toolbar{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:12px}.toolbar input,.toolbar select{max-width:220px}.table-wrap{overflow-x:auto}table{border-collapse:collapse;width:100%;min-width:620px}th,td{text-align:left;padding:11px 9px;border-bottom:1px solid var(--line);font-size:13px}th{font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:.5px}td .muted{color:var(--muted)}.confidence{font-weight:800}.empty{text-align:center;padding:28px 12px;color:var(--muted)}
footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
.toast{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);background:#102b46;color:white;padding:10px 16px;border-radius:10px;box-shadow:0 8px 25px #0002;opacity:0;pointer-events:none;transition:opacity .2s;z-index:10}.toast.show{opacity:1}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.content{grid-template-columns:1fr}}
@media(max-width:520px){header{padding:18px}.brand{font-size:20px}main{margin-top:18px;padding:0 12px 35px}.grid{gap:9px}.stat{padding:13px}.stat .value{font-size:23px}.panel{padding:15px}.form-grid{grid-template-columns:1fr}.field.full{grid-column:auto}.welcome h1{font-size:22px}.toolbar input,.toolbar select{max-width:none;flex:1 1 130px}}
</style>
</head>
<body>
<header><div class="top"><div class="brand">Study<span>Sprint</span></div><div class="tag">Smart Study Planner · IAIB 2026</div></div></header>
<main>
  <div class="welcome"><div><h1>Your study dashboard</h1><p>Small, consistent sessions add up. Track your progress and revise smarter.</p></div><div class="tag" style="color:#64748b" id="todayLabel"></div></div>
  <section class="grid" aria-label="Study summary">
    <div class="stat"><div class="label">LAST 7 DAYS</div><div class="value" id="totalHours">0h 0m</div><div class="sub">Total time studied</div></div>
    <div class="stat"><div class="label">SESSIONS</div><div class="value" id="sessionCount">0</div><div class="sub">In the last 7 days</div></div>
    <div class="stat"><div class="label">WEAKEST SUBJECT</div><div class="value" style="font-size:21px" id="weakest">—</div><div class="sub" id="weakestSub">Based on lowest confidence</div></div>
    <div class="stat"><div class="label">WEEKLY GOAL</div><div class="value" id="goalHours">10h</div><div class="sub" id="goalSub">Set your target below</div></div>
  </section>
  <section class="content">
    <div class="panel">
      <h2 id="formTitle">＋ Add a study session</h2>
      <form id="sessionForm">
        <div class="form-grid">
          <div class="field"><label for="studyDate">Date</label><input id="studyDate" type="date" required></div>
          <div class="field"><label for="subject">Subject</label><input id="subject" list="subjectOptions" placeholder="e.g. Science" maxlength="40" required><datalist id="subjectOptions"><option>Maths</option><option>Science</option><option>English</option><option>Social Studies</option><option>Computer</option></datalist></div>
          <div class="field"><label for="minutes">Minutes studied</label><input id="minutes" type="number" min="1" max="1440" step="1" placeholder="45" required></div>
          <div class="field"><label for="confidence">Confidence (1–5)</label><select id="confidence" required><option value="">Choose rating</option><option value="1">1 — Need help</option><option value="2">2 — Not confident</option><option value="3">3 — Getting there</option><option value="4">4 — Confident</option><option value="5">5 — Very confident</option></select></div>
        </div>
        <div class="actions"><button type="submit" id="saveBtn">Save session</button><button type="button" class="btn-secondary" id="cancelEdit" hidden>Cancel edit</button></div>
      </form>
    </div>
    <div class="panel">
      <h2>🎯 Weekly study goal</h2>
      <div class="field"><label for="goalInput">Target hours in the last 7 days</label><input id="goalInput" type="number" min="1" max="168" step="1" value="10"></div>
      <div class="progress-wrap"><div class="progress" id="goalProgress"></div></div>
      <div class="progress-meta"><span id="progressText">0 of 10 hours</span><strong id="progressPercent">0%</strong></div>
      <div class="actions"><button id="saveGoal">Update goal</button></div>
      <div style="height:16px"></div><h2>🔔 Smart alerts</h2><div class="alerts" id="alerts"><div class="alert info">Add a session to start receiving study reminders.</div></div>
    </div>
  </section>
  <section class="content">
    <div class="panel"><h2>Study time by subject</h2><div class="chart-area"><canvas id="subjectChart" aria-label="Bar chart showing study minutes by subject"></canvas></div><div class="chart-note">Minutes studied in the last 7 days.</div></div>
    <div class="panel"><h2>Study tips</h2><div id="tips" class="alerts"><div class="alert info">Your personal study suggestions will appear here as you log sessions.</div></div></div>
  </section>
  <section class="panel" style="margin-top:16px">
    <h2>📚 Saved study history</h2>
    <div class="toolbar"><input id="search" type="search" placeholder="Search subject…"><select id="subjectFilter"><option value="">All subjects</option></select><label class="field" style="max-width:160px"><span>From</span><input id="fromDate" type="date"></label><label class="field" style="max-width:160px"><span>To</span><input id="toDate" type="date"></label><button class="btn-secondary" id="clearFilters">Clear filters</button></div>
    <div class="table-wrap"><table><thead><tr><th>Date</th><th>Subject</th><th>Minutes</th><th>Confidence</th><th>Actions</th></tr></thead><tbody id="historyBody"></tbody></table><div id="emptyState" class="empty">No study sessions yet. Add your first session above.</div></div>
  </section>
  <footer>StudySprint · Your study data is saved on this device in this browser. Use sample or fictional data only.</footer>
</main>
<div class="toast" id="toast" role="status" aria-live="polite"></div>
<script>
(() => {
  const STORE_KEY = "studysprint_sessions_v1";
  const GOAL_KEY = "studysprint_goal_v1";
  const $ = id => document.getElementById(id);
  let sessions = loadSessions();
  let goal = Number(localStorage.getItem(GOAL_KEY)) || 10;
  let editingId = null;

  function loadSessions() {
    try {
      const data = JSON.parse(localStorage.getItem(STORE_KEY) || "[]");
      return Array.isArray(data) ? data.filter(x => x && typeof x.subject === "string" && Number.isFinite(Number(x.minutes))) : [];
    } catch { return []; }
  }
  function persist() { localStorage.setItem(STORE_KEY, JSON.stringify(sessions)); }
  function dateLocal(d = new Date()) {
    const y=d.getFullYear(), m=String(d.getMonth()+1).padStart(2,"0"), day=String(d.getDate()).padStart(2,"0");
    return `${y}-${m}-${day}`;
  }
  function parseDate(s) { const [y,m,d]=s.split("-").map(Number); return new Date(y,m-1,d,12); }
  function daysAgo(n) { const d=new Date(); d.setHours(12,0,0,0); d.setDate(d.getDate()-n); return dateLocal(d); }
  function inLastSeven(s) { return s.date >= daysAgo(6) && s.date <= dateLocal(); }
  function hoursMins(mins) { return `${Math.floor(mins/60)}h ${mins%60}m`; }
  function escapeHtml(s) { return String(s).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c])); }
  function notify(msg) { const t=$("toast"); t.textContent=msg; t.classList.add("show"); setTimeout(()=>t.classList.remove("show"),2200); }
  function validDate(value) {
    if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) return false;
    const d=parseDate(value); return dateLocal(d)===value && d <= new Date(new Date().setHours(23,59,59,999));
  }
  $("todayLabel").textContent = new Intl.DateTimeFormat(undefined,{weekday:"long",day:"numeric",month:"long",year:"numeric"}).format(new Date());
  $("studyDate").value = dateLocal();
  $("goalInput").value = goal;

  $("sessionForm").addEventListener("submit", e => {
    e.preventDefault();
    const date=$("studyDate").value, subject=$("subject").value.trim(), minutes=Number($("minutes").value), confidence=Number($("confidence").value);
    if (!validDate(date)) return notify("Please enter a valid date that is not in the future.");
    if (!subject) return notify("Please enter a subject.");
    if (!Number.isInteger(minutes) || minutes < 1 || minutes > 1440) return notify("Minutes must be a whole number from 1 to 1440.");
    if (!Number.isInteger(confidence) || confidence < 1 || confidence > 5) return notify("Choose a confidence rating from 1 to 5.");
    if (editingId) {
      const i=sessions.findIndex(s=>s.id===editingId);
      if (i>=0) sessions[i]={...sessions[i],date,subject,minutes,confidence};
      notify("Session updated.");
    } else {
      sessions.push({id:crypto.randomUUID ? crypto.randomUUID() : String(Date.now())+Math.random(),date,subject,minutes,confidence});
      notify("Study session saved.");
    }
    persist(); resetForm(); render();
  });
  function resetForm() {
    editingId=null; $("sessionForm").reset(); $("studyDate").value=dateLocal();
    $("formTitle").textContent="＋ Add a study session"; $("saveBtn").textContent="Save session"; $("cancelEdit").hidden=true;
  }
  $("cancelEdit").addEventListener("click",resetForm);
  $("saveGoal").addEventListener("click",()=>{
    const v=Number($("goalInput").value);
    if (!Number.isInteger(v)||v<1||v>168) return notify("Set a whole-number goal from 1 to 168 hours.");
    goal=v; localStorage.setItem(GOAL_KEY,String(goal)); render(); notify("Weekly goal updated.");
  });
  $("historyBody").addEventListener("click",e=>{
    const btn=e.target.closest("button[data-action]"); if(!btn)return;
    const id=btn.dataset.id, item=sessions.find(s=>s.id===id); if(!item)return;
    if(btn.dataset.action==="edit"){
      editingId=id; $("studyDate").value=item.date; $("subject").value=item.subject; $("minutes").value=item.minutes; $("confidence").value=item.confidence;
      $("formTitle").textContent="✎ Edit study session"; $("saveBtn").textContent="Update session"; $("cancelEdit").hidden=false;
      $("sessionForm").scrollIntoView({behavior:"smooth",block:"center"});
    } else if(btn.dataset.action==="delete"){
      if(confirm("Delete this study session?")){sessions=sessions.filter(s=>s.id!==id);persist();if(editingId===id)resetForm();render();notify("Session deleted.");}
    }
  });
  ["search","subjectFilter","fromDate","toDate"].forEach(id=>$(id).addEventListener(id==="search"?"input":"change",renderHistory));
  $("clearFilters").addEventListener("click",()=>{$("search").value="";$("subjectFilter").value="";$("fromDate").value="";$("toDate").value="";renderHistory();});

  function render() {
    const recent=sessions.filter(inLastSeven);
    const total=recent.reduce((a,s)=>a+s.minutes,0);
    $("totalHours").textContent=hoursMins(total); $("sessionCount").textContent=recent.length;
    $("goalHours").textContent=goal+"h"; $("goalSub").textContent=`${(total/60).toFixed(1)} of ${goal} hours`;
    const pct=Math.min(100,total/(goal*60)*100);
    $("goalProgress").style.width=pct+"%"; $("progressText").textContent=`${(total/60).toFixed(1)} of ${goal} hours`; $("progressPercent").textContent=Math.round(pct)+"%";
    const bySubject={}; recent.forEach(s=>{const k=s.subject.trim();bySubject[k]=(bySubject[k]||0)+s.minutes;});
    const allSubjects={}; sessions.forEach(s=>{const k=s.subject.trim();(allSubjects[k]??=[]).push(s.confidence);});
    let weakest="—", low=Infinity;
    Object.entries(allSubjects).forEach(([name,ratings])=>{const lowest=Math.min(...ratings);if(lowest<low){low=lowest;weakest=name;}});
    $("weakest").textContent=weakest; $("weakestSub").textContent=weakest==="—"?"Based on lowest confidence":`Lowest recorded confidence: ${low}/5`;
    renderAlerts(recent,total,bySubject); renderTips(bySubject,weakest,low); drawChart(bySubject); renderHistory();
  }
  function renderAlerts(recent,total,bySubject) {
    const alerts=[];
    const names=[...new Set(sessions.map(s=>s.subject.trim()))];
    names.forEach(name=>{
      const latest=sessions.filter(s=>s.subject.trim().toLowerCase()===name.toLowerCase()).map(s=>s.date).sort().at(-1);
      if(latest){const gap=Math.floor((parseDate(dateLocal())-parseDate(latest))/86400000);if(gap>=3)alerts.push({type:"",text:`You haven’t studied ${name} for ${gap} days. Time to revise it!`});}
    });
    const remaining=Math.max(0,goal-total/60);
    if(remaining>0) alerts.push({type:"info",text:`You’re ${remaining.toFixed(1)} hours short of this week’s target.`});
    else alerts.push({type:"good",text:"Great work! You’ve reached your weekly study-hours target."});
    if(!alerts.length)alerts.push({type:"good",text:"Your study routine is up to date. Keep going!"});
    $("alerts").innerHTML=alerts.map(a=>`<div class="alert ${a.type}">${escapeHtml(a.text)}</div>`).join("");
  }
  function renderTips(bySubject,weakest,low) {
    const items=[];
    if(weakest!=="—"&&low<=3)items.push(`Give ${weakest} a little extra revision time; its lowest recorded confidence is ${low}/5.`);
    const entries=Object.entries(bySubject).sort((a,b)=>a[1]-b[1]);
    if(entries.length>1)items.push(`${entries[0][0]} has the least study time in the last 7 days. Consider scheduling a short session.`);
    if(!items.length)items.push("Log a few sessions to unlock suggestions based on your study pattern.");
    $("tips").innerHTML=items.map(x=>`<div class="alert info">${escapeHtml(x)}</div>`).join("");
  }
  function drawChart(data) {
    const canvas=$("subjectChart"), rect=canvas.getBoundingClientRect(), dpr=window.devicePixelRatio||1;
    canvas.width=Math.max(1,rect.width*dpr);canvas.height=Math.max(1,rect.height*dpr);
    const ctx=canvas.getContext("2d");ctx.scale(dpr,dpr);
    const w=rect.width,h=rect.height, entries=Object.entries(data).sort((a,b)=>b[1]-a[1]);
    ctx.clearRect(0,0,w,h);
    if(!entries.length){ctx.fillStyle="#64748b";ctx.font="13px system-ui";ctx.textAlign="center";ctx.fillText("Your subject chart will appear after you add sessions.",w/2,h/2);return;}
    const left=entries.length>4?95:85, right=35, top=12, bottom=18, plotW=w-left-right, rowH=Math.min(34,(h-top-bottom)/entries.length), max=Math.max(...entries.map(x=>x[1]));
    entries.slice(0,7).forEach(([name,value],i)=>{
      const y=top+i*rowH+4, barH=Math.min(18,rowH-8), width=Math.max(3,(value/max)*plotW);
      ctx.fillStyle="#53677d";ctx.font="12px system-ui";ctx.textAlign="right";ctx.textBaseline="middle";
      let label=name;while(ctx.measureText(label).width>left-12&&label.length>5)label=label.slice(0,-2)+"…";
      ctx.fillText(label,left-10,y+barH/2);
      ctx.fillStyle="#dce8f1";ctx.fillRect(left,y,plotW,barH);
      ctx.fillStyle="#168f91";ctx.beginPath();ctx.roundRect(left,y,width,barH,6);ctx.fill();
      ctx.fillStyle="#53677d";ctx.textAlign="left";ctx.fillText(value+"m",Math.min(left+width+6,w-28),y+barH/2);
    });
  }
  function renderHistory() {
    const q=$("search").value.trim().toLowerCase(), subj=$("subjectFilter").value, from=$("fromDate").value, to=$("toDate").value;
    const subjects=[...new Set(sessions.map(s=>s.subject.trim()))].sort((a,b)=>a.localeCompare(b));
    const select=$("subjectFilter"), old=select.value;
    select.innerHTML='<option value="">All subjects</option>'+subjects.map(s=>`<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`).join("");
    select.value=subjects.includes(old)?old:"";
    const filtered=sessions.filter(s=>(!q||s.subject.toLowerCase().includes(q))&&(!select.value||s.subject.trim()===select.value)&&(!from||s.date>=from)&&(!to||s.date<=to)).sort((a,b)=>b.date.localeCompare(a.date));
    $("historyBody").innerHTML=filtered.map(s=>`<tr><td>${escapeHtml(s.date)}</td><td><strong>${escapeHtml(s.subject)}</strong></td><td>${s.minutes} min</td><td><span class="confidence">${s.confidence}/5</span></td><td><button class="btn-secondary btn-small" data-action="edit" data-id="${escapeHtml(s.id)}">Edit</button> <button class="btn-danger btn-small" data-action="delete" data-id="${escapeHtml(s.id)}">Delete</button></td></tr>`).join("");
    $("emptyState").hidden=filtered.length>0;
  }
  window.addEventListener("resize",()=>drawChart(Object.fromEntries(sessions.filter(inLastSeven).reduce((m,s)=>m.set(s.subject,(m.get(s.subject)||0)+s.minutes),new Map()))));
  render();
})();
</script>
</body>
</html>
