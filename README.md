<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>גן שאגת הארי — שיבוץ</title>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-database-compat.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#f7f6f2;--card:#fff;--border:#e8e5de;--border2:#d0ccc2;
  --text:#1a1917;--muted:#6b6760;--light:#a09c96;
  --green:#2d6a4f;--greenl:#e8f5ee;--greend:#1b4332;
  --blue:#1a4971;--bluel:#ddeeff;
  --red:#b83232;--redl:#fdeaea;
  --r1l:#d8f3dc;--r1b:#1b4332;
  --r15l:#ddeeff;--r15b:#0d2b45;
  --r2l:#f0e6f7;--r2b:#3d1652;
  --r3l:#fdf0dc;--r3b:#5c3a0a;
  --radius:10px;--shadow:0 1px 4px rgba(0,0,0,.06),0 4px 16px rgba(0,0,0,.04)
}
body{font-family:system-ui,-apple-system,'Segoe UI',sans-serif;background:var(--bg);color:var(--text);font-size:15px}

/* ── LOADING ── */
#loading{position:fixed;inset:0;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;z-index:999}
.spinner{width:36px;height:36px;border:3px solid var(--border);border-top-color:var(--green);border-radius:50%;animation:spin .8s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}

/* ── SCREENS ── */
.screen{display:none;min-height:100vh}
.screen.active{display:block}

/* ── HOME ── */
#home{display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100vh;padding:24px;gap:20px}
.home-logo{font-size:56px}
.home-title{font-size:26px;font-weight:600}
.home-sub{font-size:14px;color:var(--muted)}
.home-cards{display:flex;gap:14px;width:100%;max-width:380px}
.home-card{flex:1;background:var(--card);border:2px solid var(--border);border-radius:var(--radius);padding:22px 16px;text-align:center;cursor:pointer;transition:.15s}
.home-card:hover{border-color:var(--green);background:var(--greenl)}
.home-card .icon{font-size:32px;margin-bottom:8px}
.home-card h3{font-size:14px;font-weight:500}
.home-card p{font-size:12px;color:var(--muted);margin-top:3px}

/* ── ADMIN AUTH ── */
#admin-auth{display:flex;align-items:center;justify-content:center;min-height:100vh;padding:24px}
.auth-box{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:36px;width:100%;max-width:340px;text-align:center;box-shadow:var(--shadow)}
.auth-box h2{font-size:20px;font-weight:600;margin-bottom:6px}
.auth-box p{font-size:13px;color:var(--muted);margin-bottom:24px}
.auth-input{width:100%;padding:11px;border:1.5px solid var(--border2);border-radius:8px;font-size:16px;text-align:center;letter-spacing:4px;background:var(--bg);color:var(--text);margin-bottom:10px}
.auth-input:focus{outline:none;border-color:var(--green)}
.auth-error{color:var(--red);font-size:13px;margin-top:6px}
.btn-back{background:none;border:none;color:var(--muted);font-size:13px;cursor:pointer;margin-top:12px;text-decoration:underline}

/* ── TOPBAR ── */
.topbar{background:var(--card);border-bottom:1px solid var(--border);height:52px;display:flex;align-items:center;justify-content:space-between;padding:0 16px;position:sticky;top:0;z-index:100}
.topbar-left{display:flex;align-items:center;gap:10px;font-size:15px;font-weight:500}
.badge{font-size:11px;padding:2px 8px;border-radius:20px;font-weight:500}
.badge-admin{background:var(--greenl);color:var(--greend)}
.badge-parent{background:#fff3e0;color:#e65100}
.topbar-right{display:flex;align-items:center;gap:8px}
.btn-sm{padding:5px 12px;border:1px solid var(--border2);border-radius:6px;font-size:12px;cursor:pointer;background:transparent;color:var(--text);font-family:inherit}
.btn-sm:hover{background:var(--bg)}
.btn-red{border-color:var(--red);color:var(--red)}
.btn-red:hover{background:var(--redl)}
#sync-status{font-size:11px;color:var(--green)}

/* ── MAIN ── */
.main{padding:16px;max-width:900px;margin:0 auto}

/* ── TABS ── */
.tabs{display:flex;gap:3px;background:#eeece7;border-radius:10px;padding:4px;margin-bottom:18px;overflow-x:auto}
.tab{padding:7px 15px;border-radius:7px;font-size:13px;cursor:pointer;border:none;background:transparent;color:var(--muted);white-space:nowrap;font-family:inherit}
.tab.on{background:var(--card);color:var(--text);font-weight:500;box-shadow:0 1px 3px rgba(0,0,0,.1)}

/* ── CALENDAR ── */
.cal-nav{display:flex;align-items:center;gap:10px;margin-bottom:14px}
.cal-nav button{border:1px solid var(--border2);background:transparent;border-radius:7px;padding:5px 12px;cursor:pointer;font-size:13px}
.cal-title{font-size:16px;font-weight:600;flex:1;text-align:center}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}
.cal-hdr{text-align:center;font-size:11px;color:var(--muted);font-weight:500;padding:3px}
.cal-day{border:1.5px solid var(--border);border-radius:7px;padding:5px 4px;min-height:68px;cursor:pointer;transition:.12s;position:relative}
.cal-day:hover{border-color:var(--green)}
.cal-day.sel{border-color:var(--green);background:var(--greenl)}
.cal-day.today .dn{color:var(--green);font-weight:700}
.cal-day.sat{background:#f5f4f0;opacity:.35;pointer-events:none}
.cal-day.other{opacity:.3;pointer-events:none}
.cal-day .dn{font-size:11px;font-weight:500;color:var(--muted);margin-bottom:3px}
.pips{display:flex;gap:2px;flex-wrap:wrap}
.pip{width:7px;height:7px;border-radius:50%;display:inline-block}
.p-confirmed{background:var(--green)}
.p-interested{background:transparent;border:1.5px solid #888}
.p-staff{background:#7b2d8b}

/* ── DAY PANEL ── */
.day-panel{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:18px;margin-top:14px;box-shadow:var(--shadow)}
.dp-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
.dp-title{font-size:15px;font-weight:600}
.branches-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.branch-box{border:1.5px solid var(--border);border-radius:10px;padding:13px}
.branch-title{font-size:13px;font-weight:600;margin-bottom:6px;display:flex;justify-content:space-between}
.cap-bar{height:4px;background:var(--border);border-radius:2px;margin-bottom:8px;overflow:hidden}
.cap-fill{height:100%;border-radius:2px}
.section-label{font-size:10px;font-weight:600;letter-spacing:.5px;text-transform:uppercase;padding:6px 0 3px;border-bottom:1px solid var(--border);margin-bottom:4px}
.label-confirmed{color:var(--green)}
.label-interested{color:var(--muted)}
.person-row{display:flex;align-items:center;gap:6px;padding:3px 0;font-size:13px}
.person-row+.person-row{border-top:1px solid var(--border)}
.rbadge{font-size:10px;font-weight:600;padding:1px 6px;border-radius:20px}
.rb1{background:var(--r1l);color:var(--r1b)}
.rb15{background:var(--r15l);color:var(--r15b)}
.rb2{background:var(--r2l);color:var(--r2b)}
.rb3{background:var(--r3l);color:var(--r3b)}
.rb-staff{background:#f0e6f7;color:#5a1a80}
.btn-plus{border:none;background:var(--green);color:#fff;border-radius:4px;font-size:12px;padding:2px 8px;cursor:pointer;margin-left:auto;flex-shrink:0}
.btn-x{border:none;background:none;color:var(--light);font-size:13px;cursor:pointer;padding:0 2px;margin-left:auto;flex-shrink:0}
.btn-x:hover{color:var(--red)}
.empty-note{font-size:12px;color:var(--light);padding:6px 0}

/* ── PARENTS TABLE ── */
.filter-row{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px;align-items:center}
.filter-row input{flex:1;min-width:150px;padding:7px 10px;border:1.5px solid var(--border2);border-radius:7px;font-family:inherit;font-size:13px;background:var(--bg);color:var(--text)}
.filter-row input:focus{outline:none;border-color:var(--green)}
.fbtn{padding:5px 11px;border:1.5px solid var(--border2);border-radius:7px;font-size:12px;cursor:pointer;background:transparent;color:var(--muted)}
.fbtn.on{background:var(--green);color:#fff;border-color:var(--green);font-weight:500}
.tbl{width:100%;border-collapse:collapse;font-size:13px}
.tbl th{text-align:right;padding:7px 8px;font-size:11px;font-weight:600;color:var(--muted);border-bottom:1.5px solid var(--border)}
.tbl td{padding:7px 8px;border-bottom:1px solid var(--border);vertical-align:middle}
.tbl tr:last-child td{border-bottom:none}
.tbl tr:hover td{background:#fafaf8}
.ei{border:1px solid var(--border2);border-radius:4px;padding:3px 6px;font-family:inherit;font-size:12px;background:#fafaf8;color:var(--text);width:100%}
.ei:focus{outline:none;border-color:var(--green)}

/* ── STAFF ── */
.staff-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:12px}
.staff-card{background:var(--card);border:1.5px solid var(--border);border-radius:10px;padding:14px}
.staff-name{border:none;border-bottom:1.5px solid var(--border);font-size:15px;font-weight:500;width:100%;background:transparent;color:var(--text);padding-bottom:4px;margin-bottom:4px;font-family:inherit}
.staff-name:focus{outline:none;border-color:var(--green)}
.day-btns{display:flex;gap:4px;flex-wrap:wrap;margin:8px 0}
.dbtn{padding:3px 8px;border:1.5px solid var(--border2);border-radius:6px;font-size:12px;cursor:pointer;background:transparent;color:var(--muted)}
.dbtn.on{background:var(--bluel);color:var(--r15b);border-color:var(--blue);font-weight:500}
.sec-label{font-size:11px;color:var(--muted);margin-bottom:4px}

/* ── PARENT VIEW ── */
.parent-wrap{max-width:480px;margin:0 auto;padding:16px}
.parent-hdr{text-align:center;padding:20px 0 16px}
.parent-hdr h1{font-size:22px;font-weight:600}
.parent-hdr p{font-size:13px;color:var(--muted);margin-top:4px}
.pcard{background:var(--card);border:1.5px solid var(--border);border-radius:12px;padding:20px;margin-bottom:14px;box-shadow:var(--shadow)}
.pcard h3{font-size:14px;font-weight:600;margin-bottom:14px;display:flex;align-items:center;gap:7px}
.search-wrap{position:relative;margin-bottom:10px}
.search-wrap input{width:100%;padding:9px 12px 9px 36px;border:1.5px solid var(--border2);border-radius:8px;font-size:14px;font-family:inherit;background:var(--bg);color:var(--text)}
.search-wrap input:focus{outline:none;border-color:var(--green)}
.search-icon{position:absolute;left:10px;top:50%;transform:translateY(-50%);color:var(--light);font-size:15px;pointer-events:none}
.search-results{border:1.5px solid var(--border);border-radius:8px;overflow:hidden;max-height:260px;overflow-y:auto}
.search-item{padding:10px 12px;cursor:pointer;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:10px;transition:.1s}
.search-item:last-child{border-bottom:none}
.search-item:hover{background:var(--greenl)}
.search-avatar{width:36px;height:36px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:600;font-size:13px;flex-shrink:0}
.search-info h4{font-size:13px;font-weight:500}
.search-info p{font-size:11px;color:var(--muted);margin-top:1px}

/* Calendar for parent */
.pcal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:3px}
.pcal-hdr{text-align:center;font-size:10px;color:var(--muted);font-weight:600;padding:2px}
.pcal-day{border:1.5px solid var(--border);border-radius:6px;padding:5px 3px;text-align:center;cursor:pointer;min-height:42px;transition:.12s}
.pcal-day:hover:not(.pcal-sat):not(.pcal-past):not(.pcal-other){border-color:var(--green)}
.pcal-day.pcal-on{background:var(--greenl);border-color:var(--green)}
.pcal-day.pcal-sat,.pcal-day.pcal-other{opacity:.3;pointer-events:none;background:#f5f4f0}
.pcal-day.pcal-past{opacity:.4;pointer-events:none}
.pcal-day.pcal-today .pcal-dn{color:var(--green);font-weight:700}
.pcal-dn{font-size:10px;font-weight:500;color:var(--muted)}
.pcal-check{font-size:9px;color:var(--green);margin-top:2px}

/* Toggle */
.toggle-row{display:flex;align-items:center;justify-content:space-between;padding:11px 0;border-bottom:1px solid var(--border)}
.toggle-row:last-child{border-bottom:none}
.toggle-label span{font-size:14px}
.toggle-label small{display:block;font-size:11px;color:var(--muted);margin-top:2px}
.tog{width:42px;height:24px;background:var(--border2);border-radius:12px;position:relative;cursor:pointer;border:none;transition:.2s;flex-shrink:0}
.tog.on{background:var(--green)}
.tog::after{content:'';width:18px;height:18px;background:#fff;border-radius:50%;position:absolute;top:3px;right:3px;transition:.2s}
.tog.on::after{right:calc(100% - 21px)}
.btn-save{width:100%;padding:12px;background:var(--green);color:#fff;border:none;border-radius:8px;font-size:15px;font-weight:500;cursor:pointer;margin-top:4px;font-family:inherit}
.btn-save:hover{background:var(--greend)}
.saved-ok{text-align:center;color:var(--green);font-size:13px;margin-top:8px}

/* Modal */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:200;display:none;align-items:center;justify-content:center;padding:20px}
.overlay.open{display:flex}
.modal{background:var(--card);border-radius:14px;padding:24px;width:100%;max-width:480px;max-height:90vh;overflow-y:auto;box-shadow:0 8px 40px rgba(0,0,0,.15)}
.modal h3{font-size:16px;font-weight:600;margin-bottom:16px}
.form-row{margin-bottom:12px}
.form-row label{font-size:11px;font-weight:600;color:var(--muted);display:block;margin-bottom:4px}
.form-input{width:100%;padding:8px 10px;border:1.5px solid var(--border2);border-radius:7px;font-family:inherit;font-size:13px;background:var(--bg);color:var(--text)}
.form-input:focus{outline:none;border-color:var(--green)}
.modal-btns{display:flex;gap:10px;margin-top:18px}
.btn-cancel{flex:1;padding:10px;border:1.5px solid var(--border2);border-radius:7px;font-family:inherit;font-size:13px;cursor:pointer;background:transparent}
.btn-confirm{flex:1;padding:10px;background:var(--green);color:#fff;border:none;border-radius:7px;font-family:inherit;font-size:13px;font-weight:500;cursor:pointer}
.slot-search{width:100%;padding:8px 10px;border:1.5px solid var(--border2);border-radius:7px;font-family:inherit;font-size:13px;background:var(--bg);color:var(--text);margin-bottom:8px}
.slot-search:focus{outline:none;border-color:var(--green)}
.slot-list{border:1.5px solid var(--border);border-radius:7px;max-height:220px;overflow-y:auto}
.slot-item{padding:8px 12px;cursor:pointer;border-bottom:1px solid var(--border);font-size:13px;display:flex;align-items:center;gap:8px}
.slot-item:last-child{border-bottom:none}
.slot-item:hover,.slot-item.selected{background:var(--greenl)}
.slot-count{font-size:11px;color:var(--muted);margin-top:4px}

/* Stats */
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:10px;margin-bottom:18px}
.stat{background:var(--card);border:1px solid var(--border);border-radius:9px;padding:13px;text-align:center}
.stat-val{font-size:24px;font-weight:600;color:var(--green)}
.stat-label{font-size:11px;color:var(--muted);margin-top:2px}

/* Proposal */
.prop-stat{background:var(--card);border:1px solid var(--border);border-radius:9px;padding:14px}
.prop-stat-name{font-size:13px;font-weight:600;margin-bottom:8px}
.pct-bar{height:5px;background:var(--border);border-radius:3px;margin-bottom:6px;overflow:hidden}
.pct-fill{height:100%;border-radius:3px}
.pct-num{font-size:20px;font-weight:600}

mark{background:#fff9c4;border-radius:2px;padding:0 1px}
</style>
</head>
<body>

<!-- LOADING -->
<div id="loading">
  <div class="spinner"></div>
  <div style="font-size:14px;color:var(--muted)">מתחבר...</div>
</div>

<!-- HOME -->
<div id="home" class="screen">
  <div class="home-logo">🦁</div>
  <div class="home-title">גן שאגת הארי</div>
  <div class="home-sub">מערכת שיבוץ הורים</div>
  <div class="home-cards">
    <div class="home-card" onclick="goParent()">
      <div class="icon">👨‍👩‍👧</div>
      <h3>כניסת הורים</h3>
      <p>סימון זמינות</p>
    </div>
    <div class="home-card" onclick="goAdminAuth()">
      <div class="icon">🔐</div>
      <h3>כניסת מנהל</h3>
      <p>ניהול מלא</p>
    </div>
  </div>
</div>

<!-- ADMIN AUTH -->
<div id="admin-auth" class="screen">
  <div class="auth-box">
    <div style="font-size:40px;margin-bottom:12px">🔐</div>
    <h2>כניסת מנהל</h2>
    <p>הזן את קוד הגישה</p>
    <input class="auth-input" type="password" id="pw-input" placeholder="••••••"
      onkeydown="if(event.key==='Enter')checkPw()">
    <button class="btn-confirm" style="width:100%;padding:11px;font-size:15px" onclick="checkPw()">כניסה</button>
    <div class="auth-error" id="pw-error"></div>
    <button class="btn-back" onclick="show('home')">← חזרה</button>
  </div>
</div>

<!-- ADMIN APP -->
<div id="admin-app" class="screen">
  <div class="topbar">
    <div class="topbar-left">🦁 שאגת הארי <span class="badge badge-admin">מנהל</span></div>
    <div class="topbar-right">
      <span id="sync-status"></span>
      <button class="btn-sm" onclick="confirmReset()" title="אפס נתונים">↺</button>
      <button class="btn-sm btn-red" onclick="goHome()">יציאה</button>
    </div>
  </div>
  <div class="main">
    <div class="tabs">
      <button class="tab on" onclick="aTab('cal',this)">לוח שנה</button>
      <button class="tab" onclick="aTab('parents',this)">הורים</button>
      <button class="tab" onclick="aTab('staff',this)">צוות</button>
      <button class="tab" onclick="aTab('proposal',this)">שיבוץ מוצע</button>
    </div>
    <div id="atab-cal">
      <div class="stats" id="stats-row"></div>
      <div style="background:var(--card);border:1px solid var(--border);border-radius:10px;padding:16px">
        <div class="cal-nav">
          <button onclick="prevMonth()">→</button>
          <div class="cal-title" id="cal-title"></div>
          <button onclick="nextMonth()">←</button>
        </div>
        <div style="font-size:11px;color:var(--muted);display:flex;gap:14px;margin-bottom:10px;flex-wrap:wrap">
          <span><span class="pip p-confirmed" style="display:inline-block"></span> מאושר</span>
          <span><span class="pip p-interested" style="display:inline-block"></span> מעוניין (ממתין)</span>
          <span><span class="pip p-staff" style="display:inline-block"></span> צוות</span>
        </div>
        <div class="cal-grid" id="cal-grid"></div>
      </div>
      <div class="day-panel" id="day-panel" style="display:none"></div>
    </div>
    <div id="atab-parents" style="display:none">
      <div style="background:var(--card);border:1px solid var(--border);border-radius:10px;padding:16px">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <div style="font-size:15px;font-weight:600">רשימת הורים</div>
          <button class="btn-confirm" style="padding:6px 14px;font-size:13px" onclick="openAddParent()">+ הוסף הורה</button>
        </div>
        <div class="filter-row">
          <input type="text" id="p-search" placeholder="חיפוש שם משפחה / ילד..." oninput="renderParentsTable()">
          <button class="fbtn on" onclick="pf('all',this)">הכל</button>
          <button class="fbtn" onclick="pf('1',this)">דירוג 1</button>
          <button class="fbtn" onclick="pf('2',this)">1.5</button>
          <button class="fbtn" onclick="pf('3',this)">2</button>
          <button class="fbtn" onclick="pf('4',this)">3</button>
          <button class="fbtn" onclick="pf('nachala',this)">נחלה</button>
          <button class="fbtn" onclick="pf('ramat',this)">רמה״ש</button>
        </div>
        <div style="overflow-x:auto">
          <table class="tbl">
            <thead><tr>
              <th>שם משפחה</th><th>ילד/ה</th><th>גן מקור</th><th>קבוצה</th><th>גן מבוקש</th>
              <th>דירוג</th><th>עיסוק א׳</th><th>עיסוק ב׳</th><th>ימים</th><th>פעיל</th>
            </tr></thead>
            <tbody id="parents-tbody"></tbody>
          </table>
        </div>
      </div>
    </div>
    <div id="atab-staff" style="display:none">
      <div style="text-align:left;margin-bottom:12px">
        <button class="btn-confirm" style="padding:6px 14px;font-size:13px" onclick="addStaff()">+ הוסף איש צוות</button>
      </div>
      <div class="staff-grid" id="staff-grid"></div>
    </div>
    <div id="atab-proposal" style="display:none">
      <div style="display:flex;gap:10px;align-items:center;margin-bottom:16px;flex-wrap:wrap">
        <button class="btn-confirm" style="padding:9px 18px;font-size:14px" onclick="runProposal()">✦ הצע שיבוץ אוטומטי</button>
        <span style="font-size:12px;color:var(--muted)">לפי דירוג ← קבוצה ← תורנות</span>
      </div>
      <div id="proposal-area"></div>
    </div>
  </div>
</div>

<!-- PARENT APP -->
<div id="parent-app" class="screen">
  <div class="topbar">
    <div class="topbar-left">🦁 שאגת הארי <span class="badge badge-parent">הורה</span></div>
    <div class="topbar-right">
      <button class="btn-sm btn-red" onclick="goHome()">יציאה</button>
    </div>
  </div>
  <div class="parent-wrap">
    <!-- Step 1: Search -->
    <div id="p-step1">
      <div class="parent-hdr">
        <h1>שלום!</h1>
        <p>חפש/י את שם הילד/ה שלך</p>
      </div>
      <div class="pcard">
        <h3>🔍 חיפוש</h3>
        <div class="search-wrap">
          <span class="search-icon">🔍</span>
          <input type="text" id="child-search" placeholder="שם ילד/ה או שם משפחה..."
            oninput="searchChild(this.value)" autocomplete="off">
        </div>
        <div id="child-results"></div>
      </div>
    </div>
    <!-- Step 2: Calendar -->
    <div id="p-step2" style="display:none">
      <div class="parent-hdr">
        <h1 id="p-greeting">שלום!</h1>
        <p>סמן/י את הימים שתוכל/י להגיע לגן</p>
      </div>
      <div class="pcard">
        <h3>📅 הימים שאני זמין/ה</h3>
        <div id="p-cal"></div>
        <div id="p-avail-count" style="font-size:12px;color:var(--muted);margin-top:8px"></div>
      </div>
      <div class="pcard">
        <h3>⚙️ הגדרות</h3>
        <div class="toggle-row">
          <div class="toggle-label">
            <span>אני רוצה להשתתף</span>
            <small>ביטול יסיר אותך מרשימות השיבוץ</small>
          </div>
          <button class="tog on" id="p-tog-active" onclick="toggleActive()"></button>
        </div>
        <div class="toggle-row">
          <div class="toggle-label"><span>גן מועדף</span></div>
          <select class="ei" id="p-branch" style="width:110px" onchange="saveParent()">
            <option>נחלה</option><option>רמה״ש</option><option>לא משנה</option>
          </select>
        </div>
      </div>
      <button class="btn-save" onclick="saveParent()">שמור</button>
      <div class="saved-ok" id="p-saved" style="display:none">✓ נשמר בהצלחה!</div>
      <button style="background:none;border:none;color:var(--muted);font-size:13px;cursor:pointer;margin-top:14px;text-decoration:underline;display:block;text-align:center" onclick="backToSearch()">← חזרה לחיפוש</button>
    </div>
  </div>
</div>

<!-- ADD PARENT MODAL -->
<div class="overlay" id="add-parent-overlay">
  <div class="modal">
    <h3>הוספת הורה</h3>
    <div style="background:#fafaf8;border:1px solid var(--border);border-radius:8px;padding:10px;margin-bottom:14px">
      <div style="font-size:11px;font-weight:600;color:var(--muted);margin-bottom:6px">בדיקה — האם כבר קיים?</div>
      <input class="form-input" id="ap-check" placeholder="חפש שם..." oninput="checkExists(this.value)">
      <div id="ap-check-res" style="font-size:12px;color:var(--muted);margin-top:4px"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
      <div class="form-row"><label>שם משפחה *</label><input class="form-input" id="ap-fam"></div>
      <div class="form-row"><label>שם ילד/ה *</label><input class="form-input" id="ap-child"></div>
      <div class="form-row"><label>גן מקור</label>
        <select class="form-input" id="ap-src" onchange="updateGroupOpts()">
          <option>מידטאון</option><option>נחלה</option><option>רמה״ש</option><option>שיכון דן</option>
        </select></div>
      <div class="form-row"><label>קבוצה</label><select class="form-input" id="ap-grp"></select></div>
      <div class="form-row"><label>גן שיבוץ</label>
        <select class="form-input" id="ap-req">
          <option>נחלה</option><option>רמה״ש</option><option>לא משנה</option>
        </select></div>
      <div class="form-row"><label>דירוג</label>
        <select class="form-input" id="ap-rank">
          <option value="1">1</option><option value="1.5">1.5</option>
          <option value="2" selected>2</option><option value="3">3</option>
        </select></div>
      <div class="form-row"><label>טלפון</label><input class="form-input" id="ap-phone"></div>
      <div class="form-row"><label>פעיל</label>
        <select class="form-input" id="ap-active"><option value="true">כן</option><option value="false">לא</option></select></div>
    </div>
    <div class="form-row"><label>עיסוק הורה א׳</label><input class="form-input" id="ap-ja"></div>
    <div class="form-row"><label>עיסוק הורה ב׳</label><input class="form-input" id="ap-jb"></div>
    <div class="form-row"><label>הערה</label><input class="form-input" id="ap-note"></div>
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeOverlay('add-parent-overlay')">ביטול</button>
      <button class="btn-confirm" onclick="saveNewParent()">הוסף</button>
    </div>
  </div>
</div>

<!-- ADD SLOT MODAL -->
<div class="overlay" id="add-slot-overlay">
  <div class="modal" style="max-width:380px">
    <h3 id="slot-title">הוסף הורה</h3>
    <input class="slot-search" id="slot-search" placeholder="חפש שם משפחה / ילד..." oninput="filterSlots(this.value)">
    <div class="slot-list" id="slot-list"></div>
    <div class="slot-count" id="slot-count"></div>
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeOverlay('add-slot-overlay')">ביטול</button>
      <button class="btn-confirm" onclick="confirmSlot()">הוסף</button>
    </div>
  </div>
</div>

<script>
// ═══════════════════════════════════════════════
//  FIREBASE
// ═══════════════════════════════════════════════
const FB_CFG = {
  apiKey: "AIzaSyCIAeGvgSZllxKOTGmSxolghJlyXr_yDxs",
  authDomain: "essentials-shaagat-haari.firebaseapp.com",
  databaseURL: "https://essentials-shaagat-haari-default-rtdb.firebaseio.com",
  projectId: "essentials-shaagat-haari",
  storageBucket: "essentials-shaagat-haari.firebasestorage.app",
  messagingSenderId: "841094724818",
  appId: "1:841094724818:web:dacb70488bcaff8e25010b"
};
firebase.initializeApp(FB_CFG);
const db = firebase.database();

// ═══════════════════════════════════════════════
//  DEFAULT DATA
// ═══════════════════════════════════════════════
const ADMIN_PW   = 'haari2026';
const BRANCHES   = ['נחלה','רמה״ש'];
const SOURCES    = ['מידטאון','נחלה','רמה״ש','שיכון דן'];
const MAX_CAP    = 12;
const MONTHS     = ['ינואר','פברואר','מרץ','אפריל','מאי','יוני','יולי','אוגוסט','ספטמבר','אוקטובר','נובמבר','דצמבר'];
const DAY_NAMES  = ['ראשון','שני','שלישי','רביעי','חמישי'];
const GROUPS_BY_SRC = {
  'מידטאון':  ['עופרה חזה','לאה גולדברג'],
  'נחלה':     ['נעמי שמר','אריק אינשטיין','נתן אלתרמן'],
  'רמה״ש':    ['ענת גוב','צביקה פיק'],
  'שיכון דן': ['יונה עטרי','אורנה פורת','יוסי גרבר'],
};

const DEFAULT_PARENTS = [
  {id:1,  family:'גולדברג',    child:'הילי',      source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'רופא מתמחה יח מאיר',       jobB:'רופאה מתמחה איכילוב',  phone:'0544443903', active:true,  avail:[], note:'בבקשה להתחשב בנו',   group:'עופרה חזה'},
  {id:2,  family:'צוקר',       child:'עפרי',       source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'רופאה בבית החולים',         jobB:'מילואים',              phone:'0524739620', active:true,  avail:[], note:'תאומות',            group:'עופרה חזה'},
  {id:3,  family:'שוולב',      child:'אדם',        source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'רופאה',                     jobB:'רופא',                 phone:'0545300268', active:true,  avail:[], note:'',                  group:'לאה גולדברג'},
  {id:4,  family:'נדלר',       child:'יהלי',       source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'משרד הביטחון',              jobB:'רפאל',                 phone:'0505964640', active:true,  avail:[], note:'',                  group:'נחום גוטמן'},
  {id:5,  family:'גורלי',      child:'תום',        source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'איכילוב',                   jobB:'מילואים שלדג',         phone:'0547262716', active:true,  avail:[], note:'בינתיים עם סבא',   group:'עופרה חזה'},
  {id:6,  family:'חוגי ואן מיל',child:'נרי',       source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'רופא',                      jobB:'רופאה',                phone:'0523496923', active:true,  avail:[], note:'',                  group:'נחום גוטמן'},
  {id:7,  family:'דמארי',      child:'גאיה',       source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'איכילוב שיקום',             jobB:'מכבי התפתחות',         phone:'0542226048', active:true,  avail:[], note:'',                  group:'עופרה חזה'},
  {id:8,  family:'כהן',        child:'עומר',       source:'נחלה',     requested:'נחלה',    rank:1,   jobA:'רופאה',                     jobB:'בורסה',                phone:'0523298883', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:9,  family:'לוין',       child:'גפן',        source:'נחלה',     requested:'נחלה',    rank:1,   jobA:'שניידר',                    jobB:'מכשור רפואי',          phone:'0508860943', active:true,  avail:[], note:'שני הורים חיוניים',group:'נעמי שמר'},
  {id:10, family:'ארביב',      child:'נועם',       source:'נחלה',     requested:'נחלה',    rank:1,   jobA:'רופאה',                     jobB:'צו 8',                 phone:'0524881655', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:11, family:'אליאב',      child:'תבור',       source:'נחלה',     requested:'נחלה',    rank:1,   jobA:'בנק מזרחי',                 jobB:'בנק סיטי',             phone:'0547846408', active:true,  avail:[], note:'יספקו אישור',       group:'אריק אינשטיין'},
  {id:12, family:'אלישע',      child:'עומר',       source:'רמה״ש',    requested:'רמה״ש',   rank:1,   jobA:'רופא שיבא',                 jobB:'תעשייה אווירית',       phone:'0546586839', active:true,  avail:[], note:'',                  group:'ענת גוב'},
  {id:13, family:'אופק',       child:'ברק',        source:'מידטאון',  requested:'נחלה',    rank:1,   jobA:'מילואים צו 8',              jobB:'הייטק',                phone:'0503337771', active:true,  avail:[], note:'',                  group:'לאה גולדברג'},
  {id:14, family:'סודאי',      child:'אוריה',      source:'שיכון דן', requested:'רמה״ש',   rank:1,   jobA:'רופא בילינסון',             jobB:'פסיכולוגית',           phone:'0544213237', active:true,  avail:[], note:'יומיים-שלושה',      group:'יונה עטרי'},
  {id:15, family:'לוקר',       child:'איתן',       source:'רמה״ש',    requested:'רמה״ש',   rank:1,   jobA:'טייס מילואים',              jobB:'נדל״ן לא חיוני',       phone:'0505911093', active:true,  avail:[], note:'',                  group:'ענת גוב'},
  {id:16, family:'קנולר',      child:'רון',        source:'רמה״ש',    requested:'רמה״ש',   rank:1.5, jobA:'רופאה א.א.ג בילינסון',      jobB:'עורכת וידאו',          phone:'0544351594', active:true,  avail:[], note:'שתי בנות',          group:'צביקה פיק'},
  {id:17, family:'שריג',       child:'נבו',        source:'רמה״ש',    requested:'רמה״ש',   rank:1.5, jobA:'מילואים מבצעיים',           jobB:'מורה',                 phone:'0545835749', active:true,  avail:[], note:'',                  group:'צביקה פיק'},
  {id:18, family:'זהבי',       child:'דן',         source:'רמה״ש',    requested:'רמה״ש',   rank:1.5, jobA:'רופא',                      jobB:'—',                    phone:'0522573784', active:true,  avail:[], note:'',                  group:'ענת גוב'},
  {id:19, family:'ברט',        child:'גיא',        source:'רמה״ש',    requested:'רמה״ש',   rank:1.5, jobA:'פסיכולוגית ילדים',          jobB:'הייטק',                phone:'0528490800', active:true,  avail:[], note:'',                  group:'ענת גוב'},
  {id:20, family:'בר משה',     child:'גון',        source:'רמה״ש',    requested:'רמה״ש',   rank:1.5, jobA:'רופאת עיניים',              jobB:'—',                    phone:'0527555475', active:true,  avail:[], note:'',                  group:'צביקה פיק'},
  {id:21, family:'גרוס',       child:'דן',         source:'מידטאון',  requested:'לא משנה', rank:1.5, jobA:'רופאה איכילוב',             jobB:'מכירות',               phone:'0503143131', active:true,  avail:[], note:'',                  group:'לאה גולדברג'},
  {id:22, family:'מגן',        child:'איימי',      source:'רמה״ש',    requested:'רמה״ש',   rank:1.5, jobA:'תחנת דלק פז',              jobB:'תחנת דלק פז',          phone:'0509000025', active:true,  avail:[], note:'',                  group:'ענת גוב'},
  {id:23, family:'ענפי',       child:'מייקי',      source:'שיכון דן', requested:'רמה״ש',   rank:1.5, jobA:'מילואים צו 8',              jobB:'לא חיונית',            phone:'0542226650', active:true,  avail:[], note:'',                  group:'אורנה פורת'},
  {id:54, family:'גת אליהו',   child:'לילה',       source:'מידטאון',  requested:'נחלה',    rank:2,   jobA:'טייס מילואים',              jobB:'—',                    phone:'0508523228', active:true,  avail:[], note:'',                  group:'לאה גולדברג'},
  {id:24, family:'ליבנה עמרם', child:'פלג',        source:'מידטאון',  requested:'נחלה',    rank:2,   jobA:'עיריית ת״א חמ״ל',           jobB:'עצמאי',                phone:'0508849886', active:true,  avail:[], note:'',                  group:'עופרה חזה'},
  {id:25, family:'שירין',      child:'אלון',       source:'מידטאון',  requested:'נחלה',    rank:2,   jobA:'איכילוב',                   jobB:'משרד עו״ד',            phone:'0542428940', active:true,  avail:[], note:'שני הורים חיוניים',group:'לאה גולדברג'},
  {id:26, family:'יהודה',      child:'אדם',        source:'מידטאון',  requested:'נחלה',    rank:2,   jobA:'בילינסון אורתופד',          jobB:'פולקסווגן',            phone:'0522622817', active:true,  avail:[], note:'',                  group:'עופרה חזה'},
  {id:27, family:'תבור',       child:'אימרי',      source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'צבא',                       jobB:'עצמאי',                phone:'0509935636', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:28, family:'רוזנברג',    child:'אייל',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'רופאה מתמחה',               jobB:'מובילאי',              phone:'0542223513', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:29, family:'ברסקי',      child:'רפאל',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'צה״ל',                      jobB:'צ׳קפוינט',             phone:'0504430342', active:true,  avail:[], note:'',                  group:'נתן אלתרמן'},
  {id:30, family:'לואיס',      child:'איתי',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'רופא',                      jobB:'גיוס צ׳קפוינט',        phone:'0548192108', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:31, family:'בין',        child:'נועה',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'רופאה',                     jobB:'תשתיות הייטק',         phone:'0523988977', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:32, family:'נטף',        child:'נבו',        source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'מכבי',                      jobB:'אסטרזניקה',            phone:'0546718990', active:true,  avail:[], note:'',                  group:'נתן אלתרמן'},
  {id:33, family:'תורג׳מן',    child:'ינאי',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'נווט',                      jobB:'רו״ח דלוייט',          phone:'0523261262', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:34, family:'אידיסיס',    child:'יובל',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'משרד הביטחון',              jobB:'הייטק',                phone:'0547247747', active:true,  avail:[], note:'',                  group:'נתן אלתרמן'},
  {id:35, family:'וגנר',       child:'נועה',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'הייטק',                     jobB:'חיל האוויר',           phone:'0546546014', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:36, family:'אברון',      child:'נועם',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'רופאה בילינסון',            jobB:'מהנדס',                phone:'0543452798', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:37, family:'הרשקוביץ',   child:'פלג',        source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'אדריכל חיל האוויר',         jobB:'—',                    phone:'0547510010', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:38, family:'ברגיל',      child:'לני',        source:'רמה״ש',    requested:'רמה״ש',   rank:2,   jobA:'משרד הביטחון',              jobB:'הייטק לא חיוני',       phone:'0542223345', active:true,  avail:[], note:'',                  group:'צביקה פיק'},
  {id:39, family:'יוסף',       child:'אלה סופיה',  source:'רמה״ש',    requested:'רמה״ש',   rank:2,   jobA:'הייטק ביטחוני',             jobB:'הייטק',                phone:'0508585955', active:true,  avail:[], note:'',                  group:'צביקה פיק'},
  {id:40, family:'אבצן',       child:'ארד',        source:'מידטאון',  requested:'לא משנה', rank:2,   jobA:'טייס קרב',                  jobB:'יעוץ אסטרטגי',         phone:'0524440898', active:false, avail:[], note:'עדין לא בטוחה',     group:'עופרה חזה'},
  {id:41, family:'רומנו',      child:'אריאל',      source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'סליקה Payplus',             jobB:'שמאות',                phone:'0544660153', active:true,  avail:[], note:'',                  group:'נתן אלתרמן'},
  {id:42, family:'לייסט',      child:'אורי',       source:'שיכון דן', requested:'רמה״ש',   rank:2,   jobA:'משרד המשפטים',              jobB:'עצמאי',                phone:'0506215435', active:true,  avail:[], note:'',                  group:'אורנה פורת'},
  {id:43, family:'אטרה',       child:'עומר',       source:'שיכון דן', requested:'רמה״ש',   rank:2,   jobA:'שירותי בריאות כללית',       jobB:'א.ב אלקטרוניקה',       phone:'0547594711', active:true,  avail:[], note:'',                  group:'יוסי גרבר'},
  {id:44, family:'זוארץ',      child:'דניאל',      source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'מילואים',                   jobB:'הייטק',                phone:'0505470040', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:45, family:'אשכנזי',     child:'אורי',       source:'נחלה',     requested:'נחלה',    rank:2,   jobA:'צבא',                       jobB:'הייטק',                phone:'0546662083', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:46, family:'אלברג',      child:'נוגה',       source:'נחלה',     requested:'נחלה',    rank:3,   jobA:'Rentokil',                  jobB:'מיקרוסופט',            phone:'0506927274', active:true,  avail:[], note:'Rentokil חיונית',   group:'אריק אינשטיין'},
  {id:47, family:'וטורי',      child:'הראל',       source:'נחלה',     requested:'נחלה',    rank:3,   jobA:'ניהול פרויקט בנייה',        jobB:'אדריכלית',             phone:'0525457871', active:true,  avail:[], note:'ענף בנייה חיוני',  group:'נתן אלתרמן'},
  {id:48, family:'מינרבי',     child:'יונתן',      source:'מידטאון',  requested:'נחלה',    rank:3,   jobA:'אגף תקציבים האוצר',        jobB:'—',                    phone:'0528350306', active:true,  avail:[], note:'',                  group:'עופרה חזה'},
  {id:49, family:'אבשלום',     child:'תום',        source:'מידטאון',  requested:'נחלה',    rank:3,   jobA:'ניהול בנייה',               jobB:'—',                    phone:'0522602949', active:true,  avail:[], note:'',                  group:'לאה גולדברג'},
  {id:50, family:'הוקמן יוסף', child:'גל',         source:'נחלה',     requested:'נחלה',    rank:3,   jobA:'תשתיות ותכנון',             jobB:'בנייה',                phone:'0545865538', active:true,  avail:[], note:'',                  group:'נעמי שמר'},
  {id:51, family:'אטס',        child:'טומי',       source:'נחלה',     requested:'נחלה',    rank:3,   jobA:'ענף הבנייה',                jobB:'תיירות',               phone:'0542455317', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:52, family:'סגל',        child:'מיקה',       source:'נחלה',     requested:'נחלה',    rank:3,   jobA:'אלביט',                     jobB:'עורכי דין',            phone:'0545897980', active:true,  avail:[], note:'',                  group:'אריק אינשטיין'},
  {id:53, family:'דרורי',      child:'יהונתן',     source:'שיכון דן', requested:'לא משנה', rank:3,   jobA:'משרד הביטחון',              jobB:'—',                    phone:'0522685845', active:false, avail:[], note:'יש ילדה גדולה',     group:'יונה עטרי'},
];

const DEFAULT_STAFF = [
  {id:1, name:'מדריך א׳', role:'מדריך', homeGan:'מידטאון', assignGan:'נחלה',    days:[0,1,2,3,4]},
  {id:2, name:'מדריך ב׳', role:'מדריך', homeGan:'נחלה',    assignGan:'נחלה',    days:[0,1,2,3,4]},
  {id:3, name:'מדריך ג׳', role:'מדריך', homeGan:'רמה״ש',   assignGan:'רמה״ש',   days:[0,1,2,3,4]},
  {id:4, name:'מדריך ד׳', role:'מדריך', homeGan:'שיכון דן',assignGan:'רמה״ש',   days:[1,2,3]},
];

// ═══════════════════════════════════════════════
//  STATE
// ═══════════════════════════════════════════════
let parents  = JSON.parse(JSON.stringify(DEFAULT_PARENTS));
let staff    = JSON.parse(JSON.stringify(DEFAULT_STAFF));
let schedule = {}; // { dateKey: { branch: [parentIds] } }
let currentMonth = new Date(2026, 2, 1);
let selectedDay  = null;
let currentParentId = null;
let pFilterMode  = 'all';
let slotCtx      = {};
let slotAll      = [];
let selectedSlotId = null;

// ═══════════════════════════════════════════════
//  FIREBASE SYNC
// ═══════════════════════════════════════════════
let saveTimer = null;
let fbListeners = [];

function syncStatus(msg, color) {
  const el = document.getElementById('sync-status');
  if (!el) return;
  el.textContent = msg;
  el.style.color = color || 'var(--muted)';
}

function saveToFirebase() {
  clearTimeout(saveTimer);
  saveTimer = setTimeout(() => {
    syncStatus('↑ שומר...', 'var(--muted)');
    db.ref('gan').set({ parents, staff, schedule, ts: Date.now() })
      .then(() => { syncStatus('✓ נשמר', 'var(--green)'); setTimeout(() => syncStatus(''), 2000); })
      .catch(e => { syncStatus('✗ שגיאה', 'var(--red)'); console.error(e); });
  }, 600);
}

function subscribeAdmin() {
  // Listen for parent availability changes (from parent devices)
  const ref = db.ref('gan/parents');
  const handler = ref.on('value', snap => {
    const data = snap.val();
    if (!data || !Array.isArray(data)) return;
    // Merge avail from Firebase into local parents
    data.forEach(fp => {
      const lp = parents.find(p => p.id === fp.id);
      if (lp) lp.avail = fp.avail || [];
    });
    if (selectedDay) renderDayPanel();
    renderCalendar();
  });
  fbListeners.push({ ref, handler });

  // Listen for schedule changes
  const ref2 = db.ref('gan/schedule');
  const handler2 = ref2.on('value', snap => {
    const data = snap.val();
    if (data && typeof data === 'object') {
      schedule = data;
      if (selectedDay) renderDayPanel();
      renderCalendar();
    }
  });
  fbListeners.push({ ref2, handler2 });
}

function unsubscribe() {
  fbListeners.forEach(({ ref, handler }) => { try { ref.off('value', handler); } catch(e){} });
  fbListeners = [];
}

async function loadFromFirebase() {
  syncStatus('↓ טוען...', 'var(--muted)');
  try {
    const snap = await db.ref('gan').once('value');
    const data = snap.val();
    if (data) {
      if (Array.isArray(data.parents)) parents = data.parents;
      if (Array.isArray(data.staff))   staff   = data.staff;
      if (data.schedule && typeof data.schedule === 'object') schedule = data.schedule;
    }
    syncStatus('');
  } catch(e) {
    syncStatus('⚠ אופליין', 'var(--red)');
    console.error('Firebase load failed:', e);
  }
}

function confirmReset() {
  if (!confirm('למחוק את כל הנתונים ולחזור לברירת מחדל?')) return;
  db.ref('gan').remove().then(() => location.reload());
}

// ═══════════════════════════════════════════════
//  SCREEN NAVIGATION
// ═══════════════════════════════════════════════
function show(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function goHome() { unsubscribe(); show('home'); }

function goAdminAuth() {
  show('admin-auth');
  setTimeout(() => document.getElementById('pw-input').focus(), 100);
}

function checkPw() {
  if (document.getElementById('pw-input').value === ADMIN_PW) {
    enterAdmin();
  } else {
    document.getElementById('pw-error').textContent = 'קוד שגוי';
  }
}

async function enterAdmin() {
  show('admin-app');
  await loadFromFirebase();
  renderStats();
  renderCalendar();
  subscribeAdmin();
}

async function goParent() {
  show('parent-app');
  await loadFromFirebase();
  renderParentStep1();
}

// ═══════════════════════════════════════════════
//  UTILS
// ═══════════════════════════════════════════════
function dk(d) { return d.toISOString().slice(0,10); }

function workDays(y, m) {
  const days = [];
  let d = new Date(y, m, 1);
  while (d.getMonth() === m) {
    if (d.getDay() !== 6) days.push(new Date(d));
    d.setDate(d.getDate() + 1);
  }
  return days;
}

function prefBranch(p) {
  if (p.requested !== 'לא משנה') return p.requested;
  return (p.source === 'מידטאון' || p.source === 'נחלה') ? 'נחלה' : 'רמה״ש';
}

function rb(rank) {
  if (rank===1)   return 'rb1';
  if (rank===1.5) return 'rb15';
  if (rank===2)   return 'rb2';
  return 'rb3';
}

function hl(text, term) {
  if (!term) return text;
  const i = text.toLowerCase().indexOf(term.toLowerCase());
  if (i < 0) return text;
  return text.slice(0,i) + '<mark>' + text.slice(i,i+term.length) + '</mark>' + text.slice(i+term.length);
}

// ═══════════════════════════════════════════════
//  ADMIN — STATS
// ═══════════════════════════════════════════════
function renderStats() {
  const wds = workDays(currentMonth.getFullYear(), currentMonth.getMonth());
  document.getElementById('stats-row').innerHTML = [
    [parents.filter(p=>p.active&&p.rank===1).length, 'הורים דירוג 1'],
    [parents.filter(p=>p.active).length, 'הורים פעילים'],
    [wds.length, 'ימי פעילות'],
    [staff.length, 'אנשי צוות'],
  ].map(([v,l]) => `<div class="stat"><div class="stat-val">${v}</div><div class="stat-label">${l}</div></div>`).join('');
}

// ═══════════════════════════════════════════════
//  ADMIN — CALENDAR
// ═══════════════════════════════════════════════
function renderCalendar() {
  const y = currentMonth.getFullYear(), m = currentMonth.getMonth();
  document.getElementById('cal-title').textContent = MONTHS[m] + ' ' + y;
  const grid = document.getElementById('cal-grid');
  grid.innerHTML = '';
  ['א׳','ב׳','ג׳','ד׳','ה׳','ו׳','ש׳'].forEach(h => {
    const el = document.createElement('div'); el.className='cal-hdr'; el.textContent=h; grid.appendChild(el);
  });
  const firstDow = new Date(y,m,1).getDay();
  const total    = new Date(y,m+1,0).getDate();
  const prevDays = new Date(y,m,0).getDate();
  const today    = new Date();
  for (let i=firstDow;i>0;i--) {
    const el=document.createElement('div'); el.className='cal-day other';
    el.innerHTML='<div class="dn">'+(prevDays-i+1)+'</div>'; grid.appendChild(el);
  }
  for (let d=1;d<=total;d++) {
    const date=new Date(y,m,d), dow=date.getDay(), key=dk(date);
    const el=document.createElement('div');
    let cls='cal-day';
    if (dow===6) cls+=' sat';
    if (date.toDateString()===today.toDateString()) cls+=' today';
    if (selectedDay && dk(selectedDay)===key) cls+=' sel';
    el.className=cls;
    const confirmed = schedule[key] ? Object.values(schedule[key]).flat() : [];
    const interested = parents.filter(p=>p.active&&p.avail.includes(key)&&!confirmed.includes(p.id));
    const dowIdx = dow===0?0:dow-1;
    const sc = staff.filter(s=>s.days.includes(dowIdx)).length;
    let pipsHtml = '<div class="pips">';
    confirmed.slice(0,6).forEach(()=>pipsHtml+='<span class="pip p-confirmed"></span>');
    interested.slice(0,4).forEach(()=>pipsHtml+='<span class="pip p-interested"></span>');
    for(let i=0;i<Math.min(sc,2);i++) pipsHtml+='<span class="pip p-staff"></span>';
    pipsHtml += '</div>';
    el.innerHTML = '<div class="dn">'+d+'</div>'+(dow!==6?pipsHtml:'');
    if (dow!==6) el.onclick=()=>selectDay(date);
    grid.appendChild(el);
  }
}

function prevMonth() {
  currentMonth.setMonth(currentMonth.getMonth()-1);
  selectedDay=null; document.getElementById('day-panel').style.display='none';
  renderCalendar(); renderStats();
}
function nextMonth() {
  currentMonth.setMonth(currentMonth.getMonth()+1);
  selectedDay=null; document.getElementById('day-panel').style.display='none';
  renderCalendar(); renderStats();
}

function selectDay(date) { selectedDay=date; renderCalendar(); renderDayPanel(); }

// ═══════════════════════════════════════════════
//  ADMIN — DAY PANEL
// ═══════════════════════════════════════════════
function renderDayPanel() {
  if (!selectedDay) { document.getElementById('day-panel').style.display='none'; return; }
  const panel = document.getElementById('day-panel');
  panel.style.display = 'block';
  const key = dk(selectedDay);
  const dow = selectedDay.getDay(), dowIdx = dow===0?0:dow-1;
  if (!schedule[key]) schedule[key] = {};
  const dayStaff = staff.filter(s=>s.days.includes(dowIdx));
  const dateStr = 'יום '+DAY_NAMES[dowIdx]+' '+selectedDay.getDate()+'/'+(selectedDay.getMonth()+1)+'/'+selectedDay.getFullYear();

  let html = '<div class="dp-hdr"><div class="dp-title">'+dateStr+'</div>'
    +'<button class="btn-sm" onclick="closePanel()">סגור ✕</button></div>'
    +'<div class="branches-grid">';

  BRANCHES.forEach(branch => {
    if (!schedule[key][branch]) schedule[key][branch] = [];
    const confirmed  = schedule[key][branch];
    const interested = parents.filter(p =>
      p.active && p.avail.includes(key) &&
      (p.requested===branch||p.requested==='לא משנה') &&
      !confirmed.includes(p.id)
    ).sort((a,b)=>a.rank-b.rank);
    const pct = Math.round(confirmed.length/MAX_CAP*100);
    const fillColor = pct>=80?'var(--green)':pct>=50?'var(--blue)':'#8a5c1a';

    html += '<div class="branch-box">'
      +'<div class="branch-title">'+branch+'<span style="font-size:11px;color:var(--muted)">'+confirmed.length+'/'+MAX_CAP+'</span></div>'
      +'<div class="cap-bar"><div class="cap-fill" style="width:'+pct+'%;background:'+fillColor+'"></div></div>';

    // Confirmed
    if (confirmed.length>0) {
      html += '<div class="section-label label-confirmed">✓ מאושרים ('+confirmed.length+')</div>';
      confirmed.forEach(pid => {
        const p=parents.find(x=>x.id===pid); if(!p) return;
        html += '<div class="person-row" style="background:var(--greenl);border-radius:4px;padding:3px 5px;margin-bottom:2px">'
          +'<button class="btn-x" data-key="'+key+'" data-branch="'+branch+'" data-pid="'+pid+'" onclick="removeConfirmed(this)">✕</button>'
          +'<span style="font-weight:500">'+p.family+'</span>'
          +'<span style="color:var(--muted);font-size:12px"> — '+p.child+'</span>'
          +'<span class="rbadge '+rb(p.rank)+'">'+p.rank+'</span>'
          +'</div>';
      });
    }

    // Staff
    if (branch===BRANCHES[0] && dayStaff.length>0) {
      dayStaff.forEach(s=>{
        html+='<div class="person-row"><span>'+s.name+'</span><span class="rbadge rb-staff">צוות</span></div>';
      });
    }

    // Interested
    if (interested.length>0) {
      const rem = MAX_CAP - confirmed.length;
      html += '<div class="section-label label-interested">מעוניינים ('+interested.length+')'+(rem>0?' — '+rem+' מקומות':' — מלא')+'</div>';
      interested.forEach(p=>{
        const full = confirmed.length>=MAX_CAP;
        html += '<div class="person-row">'
          +(full
            ? '<span style="font-size:11px;color:var(--light);width:20px">—</span>'
            : '<button class="btn-plus" data-key="'+key+'" data-branch="'+branch+'" data-pid="'+p.id+'" onclick="addConfirmed(this)">+</button>')
          +'<span>'+p.family+'</span>'
          +'<span style="color:var(--muted);font-size:12px"> — '+p.child+'</span>'
          +'<span class="rbadge '+rb(p.rank)+'">'+p.rank+'</span>'
          +'</div>';
      });
    } else if (confirmed.length===0) {
      html += '<div class="empty-note">אין הורים שסימנו יום זה</div>';
    }

    html += '<div class="add-link" style="font-size:12px;color:var(--muted);cursor:pointer;margin-top:6px;display:flex;align-items:center;gap:4px" '
      +'onclick="openSlotModal(\''+key+'\',\''+branch+'\')" '
      +'>+ הוסף ידנית</div>';
    html += '</div>';
  });

  html += '</div>';
  panel.innerHTML = html;
  panel.scrollIntoView({behavior:'smooth',block:'nearest'});
}

function addConfirmed(btn) {
  const key=btn.dataset.key, branch=btn.dataset.branch, pid=parseInt(btn.dataset.pid);
  if (!schedule[key]) schedule[key]={};
  if (!schedule[key][branch]) schedule[key][branch]=[];
  if (!schedule[key][branch].includes(pid) && schedule[key][branch].length<MAX_CAP) {
    schedule[key][branch].push(pid);
    saveToFirebase();
    renderDayPanel(); renderCalendar();
  }
}

function removeConfirmed(btn) {
  const key=btn.dataset.key, branch=btn.dataset.branch, pid=parseInt(btn.dataset.pid);
  if (schedule[key]&&schedule[key][branch])
    schedule[key][branch]=schedule[key][branch].filter(id=>id!==pid);
  saveToFirebase();
  renderDayPanel(); renderCalendar();
}

function closePanel() {
  selectedDay=null;
  document.getElementById('day-panel').style.display='none';
  renderCalendar();
}

// ═══════════════════════════════════════════════
//  ADMIN — SLOT MODAL (manual add)
// ═══════════════════════════════════════════════
function openSlotModal(key, branch) {
  slotCtx = {key, branch};
  const alreadyIn = schedule[key] ? Object.values(schedule[key]).flat() : [];
  slotAll = parents.filter(p =>
    p.active && !alreadyIn.includes(p.id) &&
    (p.requested===branch||p.requested==='לא משנה')
  ).sort((a,b)=>a.rank-b.rank||a.family.localeCompare(b.family,'he'));
  selectedSlotId = null;
  document.getElementById('slot-search').value = '';
  document.getElementById('slot-title').textContent = 'הוסף ידנית ל'+branch;
  renderSlotList(slotAll);
  openOverlay('add-slot-overlay');
  setTimeout(()=>document.getElementById('slot-search').focus(),150);
}

function renderSlotList(list) {
  document.getElementById('slot-list').innerHTML = list.map(p =>
    '<div class="slot-item'+(selectedSlotId===p.id?' selected':'')+'" onclick="selectSlot('+p.id+',this)">'
    +'<span class="rbadge '+rb(p.rank)+'">'+p.rank+'</span>'
    +'<span style="font-weight:500">'+p.family+'</span> — '+p.child
    +'</div>'
  ).join('') || '<div style="padding:12px;text-align:center;color:var(--muted);font-size:13px">לא נמצאו</div>';
  document.getElementById('slot-count').textContent = list.length+' הורים זמינים';
}

function filterSlots(q) {
  const t=q.trim().toLowerCase();
  renderSlotList(t ? slotAll.filter(p=>p.family.toLowerCase().includes(t)||p.child.toLowerCase().includes(t)) : slotAll);
}

function selectSlot(id, el) {
  selectedSlotId = id;
  document.querySelectorAll('.slot-item').forEach(i=>i.classList.remove('selected'));
  el.classList.add('selected');
}

function confirmSlot() {
  if (!selectedSlotId) return;
  const {key,branch}=slotCtx;
  if (!schedule[key]) schedule[key]={};
  if (!schedule[key][branch]) schedule[key][branch]=[];
  if (!schedule[key][branch].includes(selectedSlotId) && schedule[key][branch].length<MAX_CAP) {
    schedule[key][branch].push(selectedSlotId);
    saveToFirebase();
    renderDayPanel(); renderCalendar();
  }
  closeOverlay('add-slot-overlay');
}

// ═══════════════════════════════════════════════
//  ADMIN — PARENTS TABLE
// ═══════════════════════════════════════════════
function aTab(name, btn) {
  ['cal','parents','staff','proposal'].forEach(t=>{
    document.getElementById('atab-'+t).style.display=t===name?'block':'none';
  });
  document.querySelectorAll('.tabs .tab').forEach(t=>t.classList.remove('on'));
  btn.classList.add('on');
  if (name==='parents') renderParentsTable();
  if (name==='staff') renderStaff();
  if (name==='proposal') runProposal();
}

function pf(f, btn) {
  pFilterMode = f;
  document.querySelectorAll('.filter-row .fbtn').forEach(b=>b.classList.remove('on'));
  btn.classList.add('on');
  renderParentsTable();
}

function renderParentsTable() {
  const q = (document.getElementById('p-search').value||'').toLowerCase();
  let list = [...parents];
  if (q) list=list.filter(p=>p.family.toLowerCase().includes(q)||p.child.toLowerCase().includes(q));
  if (pFilterMode==='1') list=list.filter(p=>p.rank===1);
  else if (pFilterMode==='2') list=list.filter(p=>p.rank===1.5);
  else if (pFilterMode==='3') list=list.filter(p=>p.rank===2);
  else if (pFilterMode==='4') list=list.filter(p=>p.rank===3);
  else if (pFilterMode==='nachala') list=list.filter(p=>p.requested==='נחלה');
  else if (pFilterMode==='ramat') list=list.filter(p=>p.requested==='רמה״ש');
  list.sort((a,b)=>a.rank-b.rank||a.family.localeCompare(b.family,'he'));
  document.getElementById('parents-tbody').innerHTML = list.map(p => {
    const grpOpts = ['',...(GROUPS_BY_SRC[p.source]||[])].map(g=>'<option '+(p.group===g?'selected':'')+'>'+g+'</option>').join('');
    const rankOpts = [1,1.5,2,3].map(r=>'<option value="'+r+'" '+(p.rank===r?'selected':'')+'>'+r+'</option>').join('');
    const srcOpts = SOURCES.map(s=>'<option '+(p.source===s?'selected':'')+'>'+s+'</option>').join('');
    const reqOpts = [...BRANCHES,'לא משנה'].map(b=>'<option '+(p.requested===b?'selected':'')+'>'+b+'</option>').join('');
    return '<tr>'
      +'<td><input class="ei" value="'+p.family+'" onchange="upd('+p.id+',\'family\',this.value)" style="width:90px"></td>'
      +'<td><input class="ei" value="'+p.child+'" onchange="upd('+p.id+',\'child\',this.value)" style="width:70px"></td>'
      +'<td><select class="ei" onchange="upd('+p.id+',\'source\',this.value);renderParentsTable()" style="width:82px">'+srcOpts+'</select></td>'
      +'<td><select class="ei" onchange="upd('+p.id+',\'group\',this.value)" style="width:96px">'+grpOpts+'</select></td>'
      +'<td><select class="ei" onchange="upd('+p.id+',\'requested\',this.value)" style="width:82px">'+reqOpts+'</select></td>'
      +'<td><select class="ei" onchange="upd('+p.id+',\'rank\',parseFloat(this.value))" style="width:52px">'+rankOpts+'</select></td>'
      +'<td><input class="ei" value="'+p.jobA+'" onchange="upd('+p.id+',\'jobA\',this.value)" style="width:120px"></td>'
      +'<td><input class="ei" value="'+p.jobB+'" onchange="upd('+p.id+',\'jobB\',this.value)" style="width:100px"></td>'
      +'<td style="font-size:12px;color:var(--muted);text-align:center">'+p.avail.length+'</td>'
      +'<td style="text-align:center"><input type="checkbox" '+(p.active?'checked':'')+' onchange="upd('+p.id+',\'active\',this.checked)"></td>'
      +'</tr>';
  }).join('');
}

function upd(id,f,v) {
  const p=parents.find(x=>x.id===id); if(p){p[f]=v;saveToFirebase();}
}

function openAddParent() {
  document.getElementById('ap-check').value='';
  document.getElementById('ap-check-res').textContent='';
  updateGroupOpts();
  openOverlay('add-parent-overlay');
  setTimeout(()=>document.getElementById('ap-check').focus(),150);
}

function checkExists(q) {
  const el=document.getElementById('ap-check-res');
  if (!q||q.length<2){el.textContent='';return;}
  const m=parents.filter(p=>p.family.includes(q)||p.child.includes(q));
  el.innerHTML=m.length
    ?'<span style="color:var(--red)">⚠ קיים: '+m.map(p=>p.family+' ('+p.child+')').join(', ')+'</span>'
    :'<span style="color:var(--green)">✓ לא נמצא — ניתן להוסיף</span>';
}

function updateGroupOpts() {
  const src=document.getElementById('ap-src').value;
  const opts=['',...(GROUPS_BY_SRC[src]||[])].map(g=>'<option>'+g+'</option>').join('');
  document.getElementById('ap-grp').innerHTML=opts;
}

function saveNewParent() {
  const fam=document.getElementById('ap-fam').value.trim();
  const child=document.getElementById('ap-child').value.trim();
  if(!fam||!child){alert('שם משפחה ושם ילד/ה הם שדות חובה');return;}
  parents.push({
    id: Math.max(...parents.map(p=>p.id))+1, family:fam, child,
    source:document.getElementById('ap-src').value,
    group:document.getElementById('ap-grp').value,
    requested:document.getElementById('ap-req').value,
    rank:parseFloat(document.getElementById('ap-rank').value),
    jobA:document.getElementById('ap-ja').value,
    jobB:document.getElementById('ap-jb').value,
    phone:document.getElementById('ap-phone').value,
    active:document.getElementById('ap-active').value==='true',
    avail:[], note:document.getElementById('ap-note').value
  });
  saveToFirebase();
  closeOverlay('add-parent-overlay');
  renderParentsTable();
  ['ap-fam','ap-child','ap-ja','ap-jb','ap-phone','ap-note','ap-check'].forEach(i=>document.getElementById(i).value='');
}

// ═══════════════════════════════════════════════
//  ADMIN — STAFF
// ═══════════════════════════════════════════════
function renderStaff() {
  document.getElementById('staff-grid').innerHTML=staff.map(s=>`
    <div class="staff-card">
      <input class="staff-name" value="${s.name}" onchange="updS(${s.id},'name',this.value)">
      <input class="ei" value="${s.role}" onchange="updS(${s.id},'role',this.value)" style="width:100%;margin-bottom:10px" placeholder="תפקיד">
      <div class="sec-label">גן האם (קבוע)</div>
      <select class="ei" onchange="updS(${s.id},'homeGan',this.value)" style="width:100%;margin-bottom:10px">
        ${SOURCES.map(b=>`<option ${s.homeGan===b?'selected':''}>${b}</option>`).join('')}
      </select>
      <div class="sec-label">גן שיבוץ (ניתן לשינוי)</div>
      <select class="ei" onchange="updS(${s.id},'assignGan',this.value)" style="width:100%;margin-bottom:10px;border-color:var(--green)">
        ${BRANCHES.map(b=>`<option ${s.assignGan===b?'selected':''}>${b}</option>`).join('')}
      </select>
      <div class="sec-label">ימי עבודה</div>
      <div class="day-btns">${['א׳','ב׳','ג׳','ד׳','ה׳'].map((d,i)=>`<button class="dbtn ${s.days.includes(i)?'on':''}" onclick="tSD(${s.id},${i})">${d}</button>`).join('')}</div>
      <button onclick="delStaff(${s.id})" style="margin-top:10px;font-size:12px;color:var(--muted);border:none;background:none;cursor:pointer">✕ הסר</button>
    </div>`).join('');
}

function updS(id,f,v){const s=staff.find(x=>x.id===id);if(s){s[f]=v;saveToFirebase();}}
function tSD(id,day){
  const s=staff.find(x=>x.id===id);if(!s)return;
  if(s.days.includes(day))s.days=s.days.filter(d=>d!==day);else s.days.push(day);
  saveToFirebase();renderStaff();
}
function delStaff(id){staff=staff.filter(s=>s.id!==id);saveToFirebase();renderStaff();}
function addStaff(){
  const name=prompt('שם:');if(!name)return;
  staff.push({id:Math.max(...staff.map(s=>s.id),0)+1,name,role:'מדריך',homeGan:'נחלה',assignGan:'נחלה',days:[0,1,2,3,4]});
  saveToFirebase();renderStaff();
}

// ═══════════════════════════════════════════════
//  ADMIN — PROPOSAL
// ═══════════════════════════════════════════════
function runProposal() {
  const y=currentMonth.getFullYear(), m=currentMonth.getMonth();
  const wds=workDays(y,m);
  const dayCount={};
  parents.forEach(p=>{dayCount[p.id]=0;});
  const grpCount={};
  BRANCHES.forEach(b=>{grpCount[b]={};});
  const fullSched={};

  wds.forEach(day=>{
    const key=dk(day), dowIdx=(day.getDay()===0?0:day.getDay()-1);
    fullSched[key]={};
    BRANCHES.forEach(branch=>{
      const slots=[...(schedule[key]?.[branch]||[])];
      const can=p=>p.active&&!slots.includes(p.id)&&p.avail.includes(key)&&slots.length<MAX_CAP;
      [1,1.5,2,3].forEach(rank=>{
        parents.filter(p=>p.rank===rank&&prefBranch(p)===branch&&can(p))
          .sort((a,b)=>{
            const ag=grpCount[branch][a.group]||0, bg=grpCount[branch][b.group]||0;
            return bg!==ag?bg-ag:dayCount[a.id]-dayCount[b.id];
          })
          .forEach(p=>{
            if(slots.length<MAX_CAP){
              slots.push(p.id); dayCount[p.id]++;
              grpCount[branch][p.group]=(grpCount[branch][p.group]||0)+1;
            }
          });
      });
      fullSched[key][branch]=slots;
    });
  });

  // Tally
  const tally={};
  BRANCHES.forEach(b=>{tally[b]={};});
  wds.forEach(day=>{
    const key=dk(day);
    BRANCHES.forEach(b=>{
      (fullSched[key][b]||[]).forEach(pid=>{tally[b][pid]=(tally[b][pid]||0)+1;});
    });
  });

  const allAssigned=new Set(Object.values(tally).flatMap(t=>Object.keys(t).map(Number)));
  let html='<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin-bottom:18px">';
  BRANCHES.forEach(b=>{
    const t=tally[b], filled=Object.values(t).reduce((a,c)=>a+c,0);
    const total=wds.length*MAX_CAP, pct=Math.round(filled/total*100);
    const col=pct>=80?'var(--green)':pct>=50?'var(--blue)':'#8a5c1a';
    html+='<div class="prop-stat"><div class="prop-stat-name">'+(pct>=80?'🔴':'🟡')+' '+b+'</div>'
      +'<div class="pct-bar"><div class="pct-fill" style="width:'+pct+'%;background:'+col+'"></div></div>'
      +'<div class="pct-num" style="color:'+col+'">'+pct+'%</div>'
      +'<div style="font-size:11px;color:var(--muted)">'+filled+' / '+total+' חריצים</div>'
      +'</div>';
  });
  html+='</div>';

  BRANCHES.forEach(branch=>{
    const entries=Object.entries(tally[branch]).sort((a,b)=>{
      const pa=parents.find(x=>x.id===parseInt(a[0]));
      const pb=parents.find(x=>x.id===parseInt(b[0]));
      return (pa?.rank||9)-(pb?.rank||9)||b[1]-a[1];
    });
    if(!entries.length) return;
    const byGrp={};
    entries.forEach(([pid,days])=>{
      const p=parents.find(x=>x.id===parseInt(pid));if(!p) return;
      const g=p.group||'ללא קבוצה';
      if(!byGrp[g]) byGrp[g]=[];
      byGrp[g].push({p,days});
    });
    html+='<div style="background:var(--card);border:1px solid var(--border);border-radius:10px;padding:14px;margin-bottom:12px">'
      +'<div style="font-size:14px;font-weight:600;margin-bottom:10px">📍 '+branch+'</div>';
    Object.entries(byGrp).forEach(([grp,items])=>{
      html+='<div style="font-size:10px;font-weight:600;color:var(--muted);text-transform:uppercase;border-bottom:1px solid var(--border);padding-bottom:3px;margin:8px 0 5px">קבוצת '+grp+' ('+items.length+')</div>'
        +'<table class="tbl"><thead><tr><th>הורה</th><th>ילד/ה</th><th>דירוג</th><th>ימים</th><th></th></tr></thead><tbody>';
      items.forEach(({p,days})=>{
        html+='<tr><td><b>'+p.family+'</b></td><td>'+p.child+'</td>'
          +'<td><span class="rbadge '+rb(p.rank)+'">'+p.rank+'</span></td>'
          +'<td>'+days+' / '+wds.length+'</td>'
          +'<td><div style="display:flex;gap:4px">'
          +'<button data-branch="'+branch+'" data-pid="'+p.id+'" onclick="applyProp(this)" style="padding:2px 8px;border:1px solid var(--green);color:var(--green);border-radius:4px;font-size:11px;cursor:pointer;background:transparent">✓ אשר</button>'
          +'<button data-branch="'+branch+'" data-pid="'+p.id+'" onclick="rejectProp(this)" style="padding:2px 8px;border:1px solid var(--red);color:var(--red);border-radius:4px;font-size:11px;cursor:pointer;background:transparent">✕ דחה</button>'
          +'</div></td></tr>';
      });
      html+='</tbody></table>';
    });
    html+='</div>';
  });

  const waiting=parents.filter(p=>p.active&&!allAssigned.has(p.id)).sort((a,b)=>a.rank-b.rank);
  if(waiting.length){
    html+='<div style="background:var(--card);border:1px solid var(--border);border-radius:10px;padding:14px">'
      +'<div style="font-size:13px;font-weight:600;color:var(--muted);margin-bottom:10px">⏳ רשימת המתנה ('+waiting.length+')</div>'
      +'<table class="tbl"><thead><tr><th>הורה</th><th>ילד/ה</th><th>דירוג</th><th>גן מבוקש</th></tr></thead><tbody>';
    waiting.forEach(p=>{
      html+='<tr><td><b>'+p.family+'</b></td><td>'+p.child+'</td>'
        +'<td><span class="rbadge '+rb(p.rank)+'">'+p.rank+'</span></td>'
        +'<td>'+p.requested+'</td></tr>';
    });
    html+='</tbody></table></div>';
  }

  document.getElementById('proposal-area').innerHTML=html;
}

function applyProp(btn) {
  const branch=btn.dataset.branch, pid=parseInt(btn.dataset.pid);
  const wds=workDays(currentMonth.getFullYear(),currentMonth.getMonth());
  wds.forEach(day=>{
    const key=dk(day), p=parents.find(x=>x.id===pid);
    if(!p||!p.avail.includes(key)) return;
    if(!schedule[key]) schedule[key]={};
    if(!schedule[key][branch]) schedule[key][branch]=[];
    if(!schedule[key][branch].includes(pid)&&schedule[key][branch].length<MAX_CAP)
      schedule[key][branch].push(pid);
  });
  saveToFirebase(); renderCalendar(); runProposal();
}

function rejectProp(btn) {
  const branch=btn.dataset.branch, pid=parseInt(btn.dataset.pid);
  const wds=workDays(currentMonth.getFullYear(),currentMonth.getMonth());
  wds.forEach(day=>{
    const key=dk(day);
    if(schedule[key]?.[branch]) schedule[key][branch]=schedule[key][branch].filter(id=>id!==pid);
  });
  saveToFirebase(); renderCalendar(); runProposal();
}

// ═══════════════════════════════════════════════
//  PARENT — STEP 1: SEARCH
// ═══════════════════════════════════════════════
function renderParentStep1() {
  document.getElementById('p-step1').style.display='block';
  document.getElementById('p-step2').style.display='none';
  document.getElementById('child-search').value='';
  document.getElementById('child-results').innerHTML='';
  setTimeout(()=>document.getElementById('child-search').focus(),100);
}

function searchChild(q) {
  const el=document.getElementById('child-results');
  const term=q.trim();
  if(!term||term.length<1){el.innerHTML='';return;}
  const matches=parents.filter(p=>
    p.child.toLowerCase().includes(term.toLowerCase()) ||
    p.family.toLowerCase().includes(term.toLowerCase())
  ).slice(0,8);
  if(!matches.length){
    el.innerHTML='<div style="padding:12px;text-align:center;font-size:13px;color:var(--muted)">לא נמצא — פנה/י לגן</div>';
    return;
  }
  const colors=['#d8f3dc','#ddeeff','#f0e6f7','#fdf0dc'];
  const textColors=['#1b4332','#0d2b45','#3d1652','#5c3a0a'];
  el.innerHTML='<div class="search-results">'+matches.map(p=>{
    const ci=Math.min(Math.floor(p.rank)-1,3);
    return '<div class="search-item" onclick="selectChild('+p.id+')">'
      +'<div class="search-avatar" style="background:'+colors[ci]+';color:'+textColors[ci]+'">'+p.family.charAt(0)+'</div>'
      +'<div class="search-info"><h4>'+hl(p.family,term)+' — '+hl(p.child,term)+'</h4>'
      +'<p>'+p.source+' · '+p.group+'</p></div>'
      +'</div>';
  }).join('')+'</div>';
}

function selectChild(id) {
  currentParentId=id;
  const p=parents.find(x=>x.id===id);
  document.getElementById('p-greeting').textContent='שלום, משפחת '+p.family+'!';
  const tog=document.getElementById('p-tog-active');
  tog.className='tog'+(p.active?' on':'');
  const branchSel=document.getElementById('p-branch');
  branchSel.value = BRANCHES.includes(p.requested) ? p.requested : 'לא משנה';
  document.getElementById('p-step1').style.display='none';
  document.getElementById('p-step2').style.display='block';
  renderParentCal();
}

function backToSearch() { renderParentStep1(); }

// ═══════════════════════════════════════════════
//  PARENT — STEP 2: CALENDAR
// ═══════════════════════════════════════════════
function renderParentCal() {
  const p=parents.find(x=>x.id===currentParentId);
  const today=new Date(); today.setHours(0,0,0,0);
  const y=currentMonth.getFullYear(), m=currentMonth.getMonth();
  const firstDay=new Date(y,m,1);
  const lastDay=new Date(y,m+1,0);
  const startSun=new Date(firstDay);
  startSun.setDate(firstDay.getDate()-firstDay.getDay());

  const weeks=[];
  let cur=new Date(startSun);
  while(cur<=lastDay||cur.getMonth()<m){
    const week=[];
    for(let d=0;d<7;d++){week.push(new Date(cur));cur.setDate(cur.getDate()+1);}
    weeks.push(week);
    if(cur>lastDay&&cur.getDay()===0) break;
  }

  let html='<div class="pcal-grid">'
    +['א׳','ב׳','ג׳','ד׳','ה׳','ו׳','ש׳'].map(h=>'<div class="pcal-hdr">'+h+'</div>').join('')
    +'</div>';

  weeks.forEach(week=>{
    html+='<div class="pcal-grid">';
    week.forEach(day=>{
      const dow=day.getDay(), inMonth=day.getMonth()===m;
      const isSat=dow===6, isPast=day<today, key=dk(day);
      const isOn=p.avail.includes(key), isToday=day.getTime()===today.getTime();
      let cls='pcal-day';
      if(!inMonth) cls+=' pcal-other';
      else if(isSat) cls+=' pcal-sat';
      else if(isPast) cls+=' pcal-past';
      else if(isOn) cls+=' pcal-on';
      if(isToday) cls+=' pcal-today';
      const clickable=inMonth&&!isSat&&!isPast;
      html+='<div class="'+cls+'"'+(clickable?' data-key="'+key+'" onclick="toggleDate(this.dataset.key)"':'')+' style="min-height:40px;text-align:center;padding:4px 2px">'
        +'<div class="pcal-dn">'+day.getDate()+'</div>'
        +(inMonth&&!isSat?'<div class="pcal-check">'+(isOn?'✓':'')+'</div>':'')
        +'</div>';
    });
    html+='</div>';
  });

  const count=p.avail.length;
  document.getElementById('p-cal').innerHTML=html;
  document.getElementById('p-avail-count').textContent=
    count?'✓ סימנת '+count+' ימים':'לחץ על תאריך לסימון';
}

function toggleDate(key) {
  const p=parents.find(x=>x.id===currentParentId);
  if(p.avail.includes(key)) p.avail=p.avail.filter(d=>d!==key);
  else p.avail.push(key);
  saveToFirebase();
  renderParentCal();
}

function toggleActive() {
  const p=parents.find(x=>x.id===currentParentId);
  p.active=!p.active;
  const tog=document.getElementById('p-tog-active');
  tog.className='tog'+(p.active?' on':'');
  saveToFirebase();
}

function saveParent() {
  const p=parents.find(x=>x.id===currentParentId);
  if(p) { p.requested=document.getElementById('p-branch').value; }
  saveToFirebase();
  const msg=document.getElementById('p-saved');
  msg.style.display='block';
  setTimeout(()=>msg.style.display='none',2000);
}

// ═══════════════════════════════════════════════
//  MODALS
// ═══════════════════════════════════════════════
function openOverlay(id){document.getElementById(id).classList.add('open');}
function closeOverlay(id){document.getElementById(id).classList.remove('open');}
document.querySelectorAll('.overlay').forEach(el=>{
  el.addEventListener('click',e=>{if(e.target===el)el.classList.remove('open');});
});

// ═══════════════════════════════════════════════
//  URL MODE + INIT
// ═══════════════════════════════════════════════
// Hide loading and init — works even if Firebase CDN is slow
function initApp() {
  document.getElementById('loading').style.display='none';
  const params=new URLSearchParams(location.search);
  if(params.get('mode')==='parent') goParent();
  else if(params.get('mode')==='admin'&&params.get('pw')===ADMIN_PW) enterAdmin();
  else show('home');
}
// Fallback: init after 5s even if something is slow
const initTimer = setTimeout(initApp, 5000);
window.addEventListener('load', () => { clearTimeout(initTimer); initApp(); });
</script>
</body>
</html>
