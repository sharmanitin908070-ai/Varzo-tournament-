<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090d18">
<meta name="description" content="VARZO Tournament - Free Fire tournament hub">
<link rel="manifest" href="manifest.webmanifest">
<title>VARZO Tournament</title>
<style>
:root{--bg:#090d18;--panel:#111a2b;--panel2:#17233a;--text:#f4f7ff;--muted:#9ba9c4;--line:#263550;--orange:#ff8a24;--cyan:#38d9ff;--green:#39d98a}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 85% 0%,#182b48 0,transparent 32%),var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,Arial}
button,input,select{font:inherit}button{cursor:pointer;border:0;border-radius:12px;padding:11px 15px;font-weight:750;background:linear-gradient(100deg,var(--orange),#ffbd58);color:#17100a}
button.secondary{background:#24334d;color:var(--text);border:1px solid var(--line)}button:disabled{opacity:.45;cursor:not-allowed}
.wrap{max-width:1100px;margin:auto;padding:18px}.top{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:8px 0 18px}
.brand{display:flex;align-items:center;gap:10px;font-weight:950;letter-spacing:1px}.logo{width:42px;height:42px;border-radius:13px;background:linear-gradient(140deg,var(--orange),#ffcf74);display:grid;place-items:center;color:#17100a;font-weight:1000;font-size:19px}
nav{display:flex;gap:7px;flex-wrap:wrap}nav button{background:transparent;color:var(--muted);border:1px solid transparent}nav button.active{background:#1b2a43;color:white;border-color:#344966}
.hero{border:1px solid #35435d;border-radius:22px;padding:25px;background:linear-gradient(120deg,#182a46,#111a2b 65%,#392419);display:grid;grid-template-columns:1.4fr .8fr;gap:20px;align-items:center}
.eyebrow{color:var(--cyan);font-size:12px;font-weight:900;letter-spacing:2px}.hero h1{font-size:clamp(30px,5vw,48px);line-height:1.05;margin:9px 0}.hero p,.muted{color:var(--muted)}.hero-art{font-size:76px;text-align:center;filter:drop-shadow(0 8px 18px #0008)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:16px 0}.stat,.card{background:var(--panel);border:1px solid var(--line);border-radius:17px;padding:16px}.stat b{font-size:23px;display:block}.stat span{color:var(--muted);font-size:12px}
.section-head{display:flex;justify-content:space-between;align-items:center;margin:24px 0 12px;gap:10px}.section-head h2{margin:0;font-size:21px}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}.tag{display:inline-block;font-size:11px;font-weight:850;color:#15100a;background:var(--cyan);padding:4px 8px;border-radius:20px}.tag.orange{background:#ffb45b}.tag.green{background:#65e6a8}
.card h3{margin:9px 0 4px}.meta{display:flex;justify-content:space-between;color:var(--muted);font-size:13px;margin:12px 0}.prizes{display:flex;gap:8px;flex-wrap:wrap;font-size:12px;color:#ffd18e}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:13px}.field{display:grid;gap:5px;margin:10px 0}.field label{color:var(--muted);font-size:12px}.field input,.field select{width:100%;background:#0b1322;border:1px solid var(--line);color:white;border-radius:10px;padding:11px}
.hidden{display:none!important}.notice{padding:12px;border:1px solid #5b4828;background:#2b2115;border-radius:12px;color:#ffd69c;font-size:13px}.row{display:flex;gap:9px;align-items:center;flex-wrap:wrap}.table{width:100%;border-collapse:collapse}.table td,.table th{text-align:left;padding:10px;border-bottom:1px solid var(--line);font-size:13px}.table th{color:var(--muted)}
footer{margin:35px 0 12px;text-align:center;color:var(--muted);font-size:12px}.toast{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);background:#e9f5ff;color:#07111e;padding:11px 17px;border-radius:12px;font-weight:750;box-shadow:0 8px 30px #0008;display:none;z-index:5}
@media(max-width:760px){.hero{grid-template-columns:1fr}.hero-art{display:none}.cards{grid-template-columns:1fr}.stats{grid-template-columns:repeat(3,1fr)}.grid2{grid-template-columns:1fr}.wrap{padding:13px}.top{align-items:flex-start;flex-direction:column}.stats .stat{padding:11px}.stat b{font-size:19px}}
</style>
</head>
<body>
<div class="wrap">
<header class="top">
 <div class="brand"><div class="logo">V</div><div>VARZO <span style="color:var(--orange)">TOURNAMENT</span><div class="muted" style="font-size:10px;letter-spacing:2px">PLAY • COMPETE • WIN</div></div></div>
 <nav id="nav">
  <button class="active" data-page="home">Home</button><button data-page="tournaments">Tournaments</button><button data-page="leaderboard">Leaderboard</button><button data-page="profile">Profile</button><button data-page="admin">Admin</button>
 </nav>
</header>
<main>
<section id="home" class="page">
 <div class="hero"><div><div class="eyebrow">FREE FIRE COMMUNITY</div><h1>ENTER THE<br><span style="color:var(--orange)">BATTLE ARENA.</span></h1><p>Join tournaments, compete with your squad and climb the leaderboard.</p><div class="row"><button onclick="showPage('tournaments')">Explore Tournaments</button><button class="secondary" onclick="showPage('profile')">Player Profile</button></div></div><div class="hero-art">🏆</div></div>
 <div class="stats"><div class="stat"><b id="activeCount">3</b><span>Listed tournaments</span></div><div class="stat"><b>₹20</b><span>Demo entry fee</span></div><div class="stat"><b>₹310+</b><span>Example prize pool</span></div></div>
 <div class="section-head"><h2>Featured matches</h2><button class="secondary" onclick="showPage('tournaments')">View all</button></div><div id="featured" class="cards"></div>
 <div class="notice" style="margin-top:16px">Demo notice: This starter version does not collect real payments or distribute cash prizes. Connect a verified backend and payment provider before launching real-money tournaments.</div>
</section>
<section id="tournaments" class="page hidden">
 <div class="section-head"><div><div class="eyebrow">COMPETE NOW</div><h2>Available Tournaments</h2></div><span class="tag green">OPEN FOR ENTRY</span></div>
 <div id="tournamentCards" class="cards"></div>
 <div class="notice" style="margin-top:15px">Joining here is a local demo only. No real room ID, payment or registration is sent to a server.</div>
</section>
<section id="leaderboard" class="page hidden">
 <div class="section-head"><h2>Leaderboard</h2><span class="tag">SEASON 01</span></div>
 <div class="card"><table class="table"><thead><tr><th>Rank</th><th>Player</th><th>Kills</th><th>Points</th></tr></thead><tbody id="leaderRows"></tbody></table></div>
</section>
<section id="profile" class="page hidden">
 <div class="section-head"><h2>Player Profile</h2><span class="tag orange">PLAYER</span></div>
 <div class="grid2"><div class="card"><h3>Register / Update profile</h3><div class="field"><label>Player name</label><input id="playerName" placeholder="Enter your in-game name"></div><div class="field"><label>Free Fire UID</label><input id="playerUid" inputmode="numeric" placeholder="Enter your UID"></div><div class="field"><label>Game mode</label><select id="playerMode"><option>Solo</option><option>Duo</option><option>Squad</option></select></div><button onclick="saveProfile()">Save Profile</button></div><div class="card"><h3>Your details</h3><p class="muted">Name: <b id="showName">Not set</b></p><p class="muted">UID: <b id="showUid">Not set</b></p><p class="muted">Mode: <b id="showMode">Solo</b></p><p class="muted">Joined demo matches: <b id="joinedCount">0</b></p></div></div>
</section>
<section id="admin" class="page hidden">
 <div class="section-head"><h2>Admin Panel</h2><span class="tag orange">DEMO ADMIN</span></div>
 <div class="notice">This is a front-end demonstration, not a secure admin system. Real admin access must be protected by server-side authentication and role permissions.</div>
 <div class="grid2" style="margin-top:14px"><div class="card"><h3>Create tournament (demo)</h3><div class="field"><label>Tournament name</label><input id="newTitle" placeholder="e.g. Night Battle"></div><div class="field"><label>Mode</label><select id="newMode"><option>Solo</option><option>Duo</option><option>Squad</option></select></div><div class="field"><label>Entry fee (₹)</label><input id="newFee" type="number" value="20" min="0"></div><div class="field"><label>Prize pool (₹)</label><input id="newPrize" type="number" value="310" min="0"></div><button onclick="createTournament()">Add Tournament</button></div>
 <div class="card"><h3>Prize structure</h3><p>🥇 1st place <b>₹160</b></p><p>🥈 2nd place <b>₹100</b></p><p>🥉 3rd place <b>₹50</b></p><p>🎯 Per kill <b>₹3</b></p><p class="muted">Example values supplied for this demo. Confirm your actual rules before publishing.</p></div></div>
 <div class="card" style="margin-top:14px"><h3>Registered demo players</h3><div id="adminPlayers" class="muted">No players yet.</div></div>
</section>
</main>
<footer>© 2026 VARZO Tournament • Community tournament demo</footer>
</div>
<div id="toast" class="toast"></div>
<script>
const initial=[
 {id:1,title:"Solo Battle Royale",mode:"Solo",fee:20,prize:310,slots:"12/48",status:"Registration Open"},
 {id:2,title:"Duo Clash",mode:"Duo",fee:20,prize:310,slots:"8/24 teams",status:"Registration Open"},
 {id:3,title:"Squad Championship",mode:"Squad",fee:20,prize:620,slots:"5/12 teams",status:"Registration Open"}
];
let tournaments=JSON.parse(localStorage.getItem("vz_tournaments")||"null")||initial;
let joined=JSON.parse(localStorage.getItem("vz_joined")||"[]");
let players=JSON.parse(localStorage.getItem("vz_players")||"[]");
let profile=JSON.parse(localStorage.getItem("vz_profile")||"{}");
const $=id=>document.getElementById(id);
function toast(msg){$("toast").textContent=msg;$("toast").style.display="block";setTimeout(()=>$("toast").style.display="none",2400)}
function showPage(id){document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));$(id).classList.remove("hidden");document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));window.scrollTo(0,0);if(id==="admin")renderAdmin()}
document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.page)));
function card(t){return `<article class="card"><div class="row" style="justify-content:space-between"><span class="tag">${t.mode.toUpperCase()}</span><span class="tag green">${t.status}</span></div><h3>${escapeHtml(t.title)}</h3><div class="meta"><span>Entry fee</span><b style="color:white">₹${t.fee}</b></div><div class="meta"><span>Prize pool</span><b style="color:#ffd18e">₹${t.prize}</b></div><div class="meta"><span>Slots</span><b style="color:white">${t.slots||"0 joined"}</b></div><div class="prizes">🥇 ₹160 &nbsp; 🥈 ₹100 &nbsp; 🥉 ₹50 &nbsp; • Kill ₹3</div><button style="width:100%;margin-top:14px" onclick="joinTournament(${t.id})" ${joined.includes(t.id)?"disabled":""}>${joined.includes(t.id)?"Joined (Demo)":"Join Tournament"}</button></article>`}
function escapeHtml(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function render(){ $("tournamentCards").innerHTML=tournaments.map(card).join("");$("featured").innerHTML=tournaments.slice(0,3).map(card).join("");$("activeCount").textContent=tournaments.length;$("joinedCount").textContent=joined.length;renderLeaderboard();renderAdmin()}
function joinTournament(id){if(!profile.name||!profile.uid){toast("Please save your player name and UID first.");showPage("profile");return}if(!joined.includes(id)){joined.push(id);players.push({name:profile.name,uid:profile.uid,mode:profile.mode,tournament:tournaments.find(t=>t.id===id)?.title||"Tournament"});localStorage.setItem("vz_joined",JSON.stringify(joined));localStorage.setItem("vz_players",JSON.stringify(players));toast("Demo registration saved on this device.");render()}}
function saveProfile(){const name=$("playerName").value.trim(),uid=$("playerUid").value.trim();if(!name||!uid){toast("Enter player name and UID.");return}profile={name,uid,mode:$("playerMode").value};localStorage.setItem("vz_profile",JSON.stringify(profile));updateProfile();toast("Profile saved on this device.")}
function updateProfile(){$("showName").textContent=profile.name||"Not set";$("showUid").textContent=profile.uid||"Not set";$("showMode").textContent=profile.mode||"Solo";$("playerName").value=profile.name||"";$("playerUid").value=profile.uid||"";$("playerMode").value=profile.mode||"Solo"}
function createTournament(){let title=$("newTitle").value.trim(),fee=Number($("newFee").value),prize=Number($("newPrize").value);if(!title||fee<0||prize<0){toast("Enter valid tournament details.");return}tournaments.unshift({id:Date.now(),title,mode:$("newMode").value,fee,prize,slots:"0 joined",status:"Registration Open"});localStorage.setItem("vz_tournaments",JSON.stringify(tournaments));$("newTitle").value="";render();toast("Tournament added in this demo.")}
function renderLeaderboard(){let rows=[{name:"ShadowX",kills:18,points:240},{name:"ViperYT",kills:15,points:210},{name:"NitinLive",kills:12,points:180},{name:"ProHunter",kills:9,points:145}];$("leaderRows").innerHTML=rows.map((r,i)=>`<tr><td>#${i+1}</td><td>${r.name}</td><td>${r.kills}</td><td>${r.points}</td></tr>`).join("")}
function renderAdmin(){$("adminPlayers").innerHTML=players.length?`<table class="table"><tr><th>Player</th><th>UID</th><th>Mode</th><th>Tournament</th></tr>${players.map(p=>`<tr><td>${escapeHtml(p.name)}</td><td>${escapeHtml(p.uid)}</td><td>${escapeHtml(p.mode)}</td><td>${escapeHtml(p.tournament)}</td></tr>`).join("")}</table>`:"No players yet."}
updateProfile();render();
if("serviceWorker" in navigator && location.protocol.startsWith("http"))navigator.serviceWorker.register("./service-worker.js").catch(()=>{});
</script>
</body></html>
