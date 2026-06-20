<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover" />
<title>Arcane Track — Game-style Dashboard</title>
<style>
  :root{
    --bg-beige:#efe6da;
    --glass-rgba: rgba(255,255,255,0.08);
    --glass-border: rgba(255,255,255,0.12);
    --accent:#ffd166;
    --accent-2:#ff7b7b;
    --muted:#b9a89a;
    --glass-blur: 10px;
    --card-radius:16px;
    --text-dark:#0f1720;
  }

  /* Full-screen beige glow background - responsive, no repeats, always covers */
  html,body{
    height:100%;
    margin:0;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    color:var(--text-dark);
    background: radial-gradient(1200px 700px at 10% 10%, rgba(255,235,204,0.35), transparent 20%),
                radial-gradient(1000px 500px at 90% 80%, rgba(255,245,220,0.24), transparent 15%),
                linear-gradient(180deg, var(--bg-beige) 0%, #efe0c9 100%);
    overflow:hidden;
  }

  /* subtle vignette */
  body::after{
    content:"";
    position:fixed;inset:0;
    pointer-events:none;
    background: radial-gradient(60% 50% at 50% 50%, rgba(255,255,255,0.03), transparent 30%), linear-gradient(180deg, rgba(0,0,0,0.02), rgba(0,0,0,0.06));
    mix-blend-mode: multiply;
  }

  /* App container */
  .app{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:28px;
    box-sizing:border-box;
    gap:20px;
  }

  /* Center panel */
  .shell{
    width:100%;
    max-width:920px;
    height:calc(100vh - 56px);
    display:flex;
    flex-direction:column;
    border-radius:24px;
    padding:18px;
    box-sizing:border-box;
    position:relative;
    overflow:hidden;
    background: linear-gradient(180deg, rgba(255,255,255,0.06), rgba(255,255,255,0.02));
    border: 1px solid rgba(255,255,255,0.06);
    box-shadow:
      0 8px 30px rgba(16,24,40,0.18),
      0 0 80px rgba(255,210,120,0.06) inset;
    backdrop-filter: blur(6px);
  }

  /* Top bar */
  .topbar{
    display:flex;
    align-items:center;
    gap:12px;
    justify-content:space-between;
    padding:6px 8px;
  }

  .brand{
    display:flex;
    gap:12px;
    align-items:center;
  }
  .brand .logo{
    width:54px;height:54px;border-radius:12px;
    display:grid;place-items:center;
    background: linear-gradient(135deg, rgba(255,210,120,0.24), rgba(255,140,120,0.12));
    box-shadow: 0 6px 22px rgba(255,180,90,0.12);
    border:1px solid rgba(255,255,255,0.06);
    font-weight:700;color:#3b2f2a;font-size:18px;
  }
  .brand h1{margin:0;font-size:18px;letter-spacing:0.6px;}
  .brand p{margin:0;font-size:12px;color:var(--muted);}

  .user-actions{display:flex;align-items:center;gap:10px;}

  .glass-card{
    background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02));
    border:1px solid var(--glass-border);
    border-radius:var(--card-radius);
    padding:12px;
    box-shadow: 0 6px 20px rgba(12,18,24,0.09);
    backdrop-filter: blur(var(--glass-blur));
    color:var(--text-dark);
  }

  /* login screen */
  .login-wrap{
    width:100%;height:100%;
    display:grid;grid-template-columns: 1fr 420px;gap:20px;
    align-items:center;
  }

  .login-left{
    padding:28px;
  }
  .login-left h2{margin:0;font-size:28px;}
  .login-left p{color:var(--muted);margin-top:10px;line-height:1.4}
  .login-right{
    justify-self:center;align-self:center;
    width:100%;
  }

  .login-card{
    width:100%;
    padding:18px;
    border-radius:16px;
    display:flex;flex-direction:column;gap:12px;
  }
  .input{
    display:flex;flex-direction:column;gap:6px;
  }
  .input label{font-size:12px;color:var(--muted);font-weight:600;}
  .input input{
    padding:12px 14px;border-radius:12px;border:1px solid rgba(255,255,255,0.06);
    background: rgba(255,255,255,0.02);color:var(--text-dark);font-size:16px;
    outline:none;box-shadow:none;
  }

  .btn{
    padding:12px 16px;border-radius:12px;border:none;cursor:pointer;
    font-weight:700;color:#2b2b2b;
    background:linear-gradient(90deg,var(--accent), #ffd4a3);
    box-shadow: 0 10px 30px rgba(255,168,64,0.14), 0 2px 8px rgba(43,43,43,0.06);
    transition:transform .18s ease, box-shadow .18s ease;
  }
  .btn:active{transform:translateY(1px)}
  .btn.ghost{
    background:transparent;border:1px solid rgba(255,255,255,0.06);
    color:var(--text-dark);font-weight:600;box-shadow:none;
  }

  /* main dashboard layout */
  .main{
    display:flex;flex-direction:column;gap:12px;height:100%;
  }
  .nav{
    display:flex;gap:8px;align-items:center;
  }
  .tabs{display:flex;gap:8px;align-items:center;}
  .tab{
    padding:10px 14px;border-radius:999px;font-weight:700;font-size:14px;color:var(--muted);
    background:transparent;border:1px solid transparent;cursor:pointer;
    transition:all .18s ease;
  }
  .tab.active{
    background:linear-gradient(90deg, rgba(255,210,120,0.12), rgba(255,140,120,0.06));
    color:#3b2f2a;border:1px solid rgba(255,255,255,0.06);
    box-shadow: 0 8px 30px rgba(255,185,60,0.06);
  }

  .content{
    display:flex;gap:12px;flex:1;overflow:auto;padding:6px;
  }
  .col{
    display:flex;flex-direction:column;gap:12px;
  }
  .col.left{flex:0 0 320px;min-width:280px;max-width:360px;}
  .col.right{flex:1;min-width:280px;}

  /* cards */
  .card{padding:14px;border-radius:14px;background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));border:1px solid rgba(255,255,255,0.04);backdrop-filter:blur(8px);}
  .hero{
    display:flex;align-items:center;gap:14px;
  }
  .points{
    font-size:40px;font-weight:900;letter-spacing:0.6px;
    color:#3b2f2a;
  }
  .small{font-size:13px;color:var(--muted);}

  .progress-wrap{
    margin-top:8px;
  }
  .progress{
    height:12px;background:rgba(255,255,255,0.03);border-radius:999px;overflow:hidden;
  }
  .progress > i{display:block;height:100%;background:linear-gradient(90deg,#ffd166,#ffb199);width:20%;box-shadow:0 6px 20px rgba(255,182,70,0.12);}

  .stat-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;}
  .stat{padding:8px;border-radius:10px;text-align:center;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));}

  /* tasks list */
  .task{display:flex;align-items:center;justify-content:space-between;padding:10px;border-radius:12px;}
  .task .meta{display:flex;gap:10px;align-items:center}
  .task .title{font-weight:700}
  .task .badge{padding:6px 8px;border-radius:8px;background:linear-gradient(90deg,#fff3d1,#ffd166);font-weight:800;color:#3b2f2a}

  /* activity */
  .activity-list{display:flex;flex-direction:column;gap:8px;max-height:280px;overflow:auto;padding-right:6px}
  .activity-item{display:flex;justify-content:space-between;gap:12px;padding:10px;border-radius:10px;background:linear-gradient(90deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02));align-items:center}
  .muted{color:var(--muted)}

  /* admin table */
  .table{width:100%;border-collapse:collapse;font-size:14px;}
  .table th,.table td{padding:10px;text-align:left;border-bottom:1px dashed rgba(0,0,0,0.03)}
  .table th{color:var(--muted);font-weight:700;font-size:13px;}

  /* small responsive adjustments */
  @media (max-width:880px){
    .login-wrap{grid-template-columns: 1fr;}
    .login-left{order:2}
    .login-right{order:1}
    .shell{height:100vh;border-radius:0;padding:14px}
    .app{padding:0}
    .content{flex-direction:column}
    .col.left{flex:unset;min-width:unset;max-width:unset}
  }
</style>
</head>
<body>
<div class="app">
  <div class="shell glass-card" id="appShell" aria-live="polite">
    <!-- content injected by JS -->
  </div>
</div>

<script>
/*
  Arcane Track - Single-file game-style dashboard.
  - Uses localStorage to persist
  - Default users: Marwan (2410), Aya (4558), Habiba (5058)
  - Admin: admin/admin123
*/

/* Utilities */
const $ = selector => document.querySelector(selector);
const fmt = (d) => {
  const dt = new Date(d);
  return dt.toLocaleString();
};
const nowISO = () => new Date().toISOString();
const clamp = (v,min,max)=>Math.max(min,Math.min(max,v));

/* Data structure
users = {
  username: {
    password: '2410', role:'player'|'admin',
    displayName:'Marwan',
    points: 420,
    tasks: [{id, title, points, done, created_at}],
    activities: [{id, ts, delta, total, note}],
    prevTotal: number (for percent calc)
  }
}
*/
const STORAGE_KEY = 'arcane_track_v1';

function defaultSeed(){
  const base = {
    admin: {
      password:'admin123', role:'admin', displayName:'Administrator',
      points:0, tasks:[], activities:[], prevTotal:0, lastActive: null
    },
    Marwan: {
      password:'2410', role:'player', displayName:'Marwan',
      points:420, tasks:[
        {id:'t1',title:'Daily Run',points:20,done:false,created_at:nowISO()},
        {id:'t2',title:'Collect Treasures',points:50,done:true,created_at:nowISO()}
      ],
      activities:[
        {id:'a1',ts:new Date(Date.now()-2*86400000).toISOString(),delta:50,total:400,note:'Completed quest'},
        {id:'a2',ts:new Date().toISOString(),delta:20,total:420,note:'Daily run'}
      ],
      prevTotal:400, lastActive: nowISO()
    },
    Aya: {
      password:'4558', role:'player', displayName:'Aya',
      points:860, tasks:[
        {id:'t1',title:'Puzzle Mastery',points:100,done:true,created_at:nowISO()},
        {id:'t2',title:'Arena Victory',points:60,done:false,created_at:nowISO()}
      ],
      activities:[
        {id:'b1',ts:new Date(Date.now()-3*86400000).toISOString(),delta:200,total:660,note:'Rank-up reward'},
        {id:'b2',ts:new Date().toISOString(),delta:200,total:860,note:'Arena bonus'}
      ],
      prevTotal:660, lastActive: nowISO()
    },
    Habiba: {
      password:'5058', role:'player', displayName:'Habiba',
      points:130, tasks:[
        {id:'t1',title:'Treasure Hunt',points:30,done:false,created_at:nowISO()},
      ],
      activities:[
        {id:'c1',ts:new Date(Date.now()-1*86400000).toISOString(),delta:30,total:100,note:'Found treasure'},
        {id:'c2',ts:new Date().toISOString(),delta:30,total:130,note:'Daily points'}
      ],
      prevTotal:100, lastActive: nowISO()
    }
  };
  return base;
}

let store = { users: {} };
let currentUser = null;

/* load & save */
function loadStore(){
  const raw = localStorage.getItem(STORAGE_KEY);
  if(raw){
    try{
      store = JSON.parse(raw);
      // ensure we have admin & players
      if(!store.users || Object.keys(store.users).length===0){
        store = {users: defaultSeed()};
        saveStore();
      }
    }catch(e){
      store = {users: defaultSeed()};
      saveStore();
    }
  }else{
    store = {users: defaultSeed()};
    saveStore();
  }
}
let saveTimer = null;
function saveStore(){
  if(saveTimer) clearTimeout(saveTimer);
  saveTimer = setTimeout(()=>{
    localStorage.setItem(STORAGE_KEY, JSON.stringify(store));
    saveTimer = null;
  }, 180);
}

/* Auth */
function attemptLogin(username, password){
  const u = store.users[username];
  if(!u) return {ok:false,msg:'No such player.'};
  if(u.password !== password) return {ok:false,msg:'Incorrect password.'};
  currentUser = { username, ...u };
  // update lastActive
  store.users[username].lastActive = nowISO();
  saveStore();
  return {ok:true,user:currentUser};
}

/* UI helpers */
function clearShell(){ $('#appShell').innerHTML = ''; }
function mount(html){
  $('#appShell').innerHTML = html;
}

/* Render Login Screen */
function renderLogin(){
  const html = `
    <div class="topbar">
      <div class="brand"><div class="logo">AT</div><div><h1>Arcane Track</h1><p class="small">Premium mobile game-like dashboard</p></div></div>
      <div class="user-actions"><div class="small muted">Local demo • Data stored in browser</div></div>
    </div>

    <div class="main" style="height:calc(100% - 64px);">
      <div class="login-wrap">
        <div class="login-left">
          <h2>Welcome back</h2>
          <p>Sign in to access your personal dashboard and progress. Designed for mobile-first experience with glass & glow UI. Use the credentials below for quick demo.</p>
          <div style="margin-top:14px" class="glass-card">
            <div class="small muted">Demo credentials</div>
            <div style="display:flex;gap:8px;margin-top:8px">
              <div class="card" style="padding:10px;border-radius:10px;">
                <strong>Marwan</strong><div class="small muted">2410</div>
              </div>
              <div class="card" style="padding:10px;border-radius:10px;">
                <strong>Aya</strong><div class="small muted">4558</div>
              </div>
              <div class="card" style="padding:10px;border-radius:10px;">
                <strong>Habiba</strong><div class="small muted">5058</div>
              </div>
            </div>
            <div style="margin-top:10px" class="small muted">Admin: admin / admin123</div>
          </div>
        </div>

        <div class="login-right">
          <div class="login-card glass-card" id="loginCard">
            <div style="display:flex;align-items:center;justify-content:space-between">
              <div>
                <div class="small muted">Sign in</div>
                <div style="font-weight:800;font-size:22px;margin-top:4px">Enter your credentials</div>
              </div>
              <div style="font-size:12px;color:var(--muted)">Secure · Local</div>
            </div>

            <div class="input"><label for="userName">Username</label><input id="userName" placeholder="Marwan / Aya / Habiba / admin" /></div>
            <div class="input"><label for="pass">Password</label><input id="pass" type="password" placeholder="••••" /></div>
            <div style="display:flex;gap:8px;align-items:center;margin-top:6px">
              <button class="btn" id="loginBtn">Sign In</button>
              <button class="btn ghost" id="guestBtn">Quick Guest (preview)</button>
            </div>
            <div id="loginMsg" class="small muted" style="margin-top:8px"></div>
          </div>
        </div>
      </div>
    </div>
  `;
  mount(html);
  $('#loginBtn').addEventListener('click',()=>{
    const u = $('#userName').value.trim();
    const p = $('#pass').value.trim();
    const r = attemptLogin(u,p);
    if(!r.ok){
      $('#loginMsg').textContent = r.msg;
      return;
    }
    renderApp();
  });
  $('#guestBtn').addEventListener('click',()=>{
    // guest view with limited preview (not saved)
    currentUser = {username:'Guest', displayName:'Guest', role:'guest', points:120, tasks:[], activities:[], prevTotal:0};
    renderApp();
  });

  // quick enter on Enter key
  $('#pass').addEventListener('keyup', (e)=>{ if(e.key==='Enter') $('#loginBtn').click()});
}

/* Main App render depending on role */
function renderApp(){
  if(!currentUser) return renderLogin();
  if(currentUser.role === 'admin') {
    renderAdminDashboard();
  } else if(currentUser.role === 'guest'){
    renderPlayerDashboard(currentUser.username, true);
  } else {
    renderPlayerDashboard(currentUser.username, false);
  }
}

/* Topbar component shared */
function topbarHtml(displayName){
  return `
    <div class="topbar">
      <div class="brand"><div class="logo">AT</div><div><h1>Arcane Track</h1><p class="small">Game-like progress & tracker</p></div></div>
      <div class="user-actions">
        <div style="text-align:right">
          <div style="font-weight:800">${displayName}</div>
          <div class="small muted">Signed in</div>
        </div>
        <div style="width:10px"></div>
        <button class="btn ghost" id="logoutBtn">Logout</button>
      </div>
    </div>
  `;
}

/* compute rank across players by points */
function computeRanks(){
  const list = Object.entries(store.users)
    .filter(([k,u])=>u.role!=='admin')
    .map(([k,u])=>({username:k,points:u.points || 0,displayName:u.displayName || k}));
  list.sort((a,b)=>b.points - a.points);
  list.forEach((l,i)=> l.rank = i+1);
  return list;
}

/* Render player dashboard */
function renderPlayerDashboard(username, isPreview=false){
  const user = isPreview ? currentUser : store.users[username];
  const ranks = computeRanks();
  const rankObj = ranks.find(r=>r.username === username) || {rank:'—'};
  const level = Math.floor((user.points || 0) / 100);
  const dailyPoints = (user.activities || []).filter(a=>{
    const d = new Date(a.ts);
    const now = new Date();
    return d.getFullYear()===now.getFullYear() && d.getMonth()===now.getMonth() && d.getDate()===now.getDate();
  }).reduce((s,a)=>s+a.delta,0);

  const lastActivity = user.activities && user.activities.length ? user.activities[user.activities.length-1] : null;
  const percent = lastActivity && lastActivity.total>0 ? Math.round(((lastActivity.total - (user.prevTotal||1)) / Math.max(user.prevTotal||1,1)) * 100) : 0;

  const html = `
    ${topbarHtml(user.displayName)}
    <div class="main">
      <div class="nav">
        <div class="tabs glass-card" id="tabs">
          <div class="tab active" data-tab="tracker">Tracker</div>
          <div class="tab" data-tab="tasks">Tasks</div>
          <div class="tab" data-tab="stats">Stats</div>
        </div>
        <div style="flex:1"></div>
      </div>

      <div class="content" id="mainContent">
        <div class="col left">
          <div class="card hero">
            <div>
              <div class="small muted">Level</div>
              <div style="font-size:22px;font-weight:900">${level}</div>
              <div class="small muted" style="margin-top:8px">Rank • #${rankObj.rank}</div>
            </div>
            <div style="margin-left:auto;text-align:right">
              <div class="small muted">Points</div>
              <div class="points">${user.points}</div>
              <div class="small muted">Daily +${dailyPoints} • +${percent}%</div>
            </div>
          </div>

          <div class="card">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <div class="small muted">Progress</div>
                <div style="font-weight:800;font-size:16px">Daily Goal</div>
              </div>
              <div style="text-align:right">
                <div class="small muted">Goal</div>
                <div style="font-weight:800">+100 pts</div>
              </div>
            </div>
            <div class="progress-wrap">
              <div class="progress" style="margin-top:10px">
                <i style="width:${clamp((user.points%100),0,100)}%"></i>
              </div>
              <div class="small muted" style="margin-top:8px">Next level in ${100 - (user.points % 100)} pts</div>
            </div>
          </div>

          <div class="card">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div><div class="small muted">Quick Actions</div><div style="font-weight:800">Update Points</div></div>
              <div style="display:flex;gap:8px;align-items:center">
                <button class="btn ghost" id="dec10">-10</button>
                <button class="btn ghost" id="dec1">-1</button>
                <button class="btn" id="inc1">+1</button>
                <button class="btn" id="inc10">+10</button>
              </div>
            </div>
            <div style="margin-top:10px;display:flex;gap:8px;align-items:center">
              <input id="manualDelta" type="number" step="1" value="50" style="flex:1;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.05);background:transparent">
              <button class="btn" id="addPointsBtn">Add</button>
            </div>
            <div class="small muted" style="margin-top:8px">Actions auto-save and add to activity history with timestamp.</div>
          </div>

        </div>

        <div class="col right">
          <div id="tabContent">
            <!-- Tracker tab co
