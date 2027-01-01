# TEACHERS-ATTENDENCE-4
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
<title>LUCENT COACHING CENTRE — Teacher & Admin Attendance Portal</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/dist/face-api.min.js"></script>
<style>
  :root {
    --forest: #0c2b1e;
    --forest-mid: #164230;
    --gold: #d4a853;
    --bg: #f1f5f9;
    --card: #ffffff;
    --text: #0f172a;
    --muted: #64748b;
    --border: #e2e8f0;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
  body { background: var(--bg); color: var(--text); font-size: 16px; padding-bottom: 50px; }

  .topbar {
    background: var(--forest); color: #fff; padding: 14px 16px;
    display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px;
    position: sticky; top: 0; z-index: 100;
  }
  .topbar h1 { font-size: 18px; font-weight: 800; }
  .topbar small { font-size: 12px; color: #b9cfc2; display: block; }

  .tabs {
    display: flex; gap: 6px; padding: 10px 12px; background: #fff;
    border-bottom: 1px solid var(--border); overflow-x: auto;
    position: sticky; top: 62px; z-index: 90;
  }
  .tab-btn {
    padding: 10px 14px; border: 1.5px solid #cbd5e1; border-radius: 10px;
    background: #f8fafc; font-weight: 700; font-size: 14px; cursor: pointer; white-space: nowrap;
  }
  .tab-btn.active { background: var(--forest-mid); color: #fff; border-color: var(--forest-mid); }
  .admin-only { display: none !important; }
  body.is-admin .admin-only { display: inline-flex !important; }
  body.is-admin .admin-block { display: block !important; }
  .admin-block { display: none !important; }

  .wrap { max-width: 960px; margin: 0 auto; padding: 14px; }
  .card {
    background: var(--card); border-radius: 14px; padding: 16px;
    margin-bottom: 14px; border: 1px solid var(--border);
    box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  }
  .panel { display: none; }
  .panel.active { display: block; }

  .kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 14px; }
  .kpi { background: #fff; padding: 14px; border-radius: 12px; border-left: 5px solid var(--forest-mid); box-shadow: 0 2px 6px rgba(0,0,0,0.04); }
  .kpi .lbl { font-size: 12px; color: var(--muted); font-weight: 700; }
  .kpi .val { font-size: 26px; font-weight: 800; margin-top: 2px; }

  .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 10px; margin-bottom: 12px; }
  label { display: block; font-size: 13px; font-weight: 700; margin-bottom: 4px; }
  input, select {
    width: 100%; padding: 11px 12px; border: 1.5px solid #cbd5e1;
    border-radius: 10px; font-size: 15px; background: #f8fafc;
  }

  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 6px;
    padding: 11px 16px; border: none; border-radius: 10px;
    font-weight: 700; font-size: 14px; cursor: pointer; text-decoration: none;
  }
  .btn-forest { background: var(--forest-mid); color: #fff; }
  .btn-success { background: #16a34a; color: #fff; }
  .btn-danger { background: #dc2626; color: #fff; }
  .btn-warning { background: var(--gold); color: var(--forest); }
  .btn-outline { background: #fff; border: 1.5px solid #cbd5e1; color: var(--text); }
  .btn-sm { padding: 7px 11px; font-size: 12.5px; border-radius: 8px; }

  .st-ok { background: #dcfce7; color: #166534; }
  .st-warn { background: #fef3c7; color: #92400e; }
  .st-err { background: #fee2e2; color: #991b1b; }

  .status-pill {
    padding: 10px 14px; border-radius: 10px; font-weight: 700; font-size: 14px;
    text-align: center; margin-top: 10px;
  }

  /* TEACHER BIG ACTION CARDS */
  .teacher-actions { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; }
  .t-action-card {
    background: #fff; border: 2px solid var(--border); border-radius: 16px;
    padding: 22px 16px; text-align: center; box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  }
  .t-action-card .icon { font-size: 46px; margin-bottom: 8px; }
  .t-action-card h3 { font-size: 18px; margin-bottom: 6px; }
  .t-action-card p { font-size: 13px; color: var(--muted); margin-bottom: 16px; }

  /* ADMIN LOGIN MODAL */
  .modal-bg {
    display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.65);
    z-index: 6000; align-items: center; justify-content: center; padding: 16px;
  }
  .modal-bg.open { display: flex; }
  .modal-card {
    background: #fff; border-radius: 16px; padding: 24px 20px; width: 100%; max-width: 380px;
    box-shadow: 0 20px 50px rgba(0,0,0,0.35); border-top: 5px solid var(--gold);
  }

  /* FULLSCREEN CAMERA OVERLAY */
  .fullscreen-cam {
    display: none; position: fixed; inset: 0;
    width: 100vw; height: 100vh; background: #000;
    z-index: 5000; flex-direction: column; justify-content: space-between;
  }
  .fullscreen-cam.open { display: flex; }
  .fs-header {
    position: absolute; top: 0; left: 0; right: 0; z-index: 5010;
    padding: 14px 16px;
    background: linear-gradient(to bottom, rgba(0,0,0,0.85), transparent);
    display: flex; justify-content: space-between; align-items: center; color: #fff; gap: 8px;
  }
  .fs-video-wrap {
    flex: 1; width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center; overflow: hidden;
    position: relative;
  }
  .fs-video-wrap video { width: 100%; height: 100%; object-fit: cover; }
  #face-guide {
    position: absolute; width: 230px; height: 290px;
    border: 3px dashed rgba(212, 168, 83, 0.9);
    border-radius: 50%; pointer-events: none;
  }
  #qr-reader-fs { width: 100%; max-width: 100vw; height: 100%; }
  #qr-reader-fs video { width: 100% !important; height: 100vh !important; object-fit: cover !important; }
  .fs-footer {
    position: absolute; bottom: 0; left: 0; right: 0; z-index: 5010;
    padding: 18px 16px 26px;
    background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
    text-align: center;
  }
  .fs-status {
    background: rgba(255,255,255,0.96); color: #0f172a;
    padding: 12px 16px; border-radius: 12px; font-weight: 800; font-size: 14px;
    margin-bottom: 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.3);
  }

  .id-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 12px; }
  .id-card {
    border: 2px solid var(--forest); border-radius: 12px; padding: 12px;
    background: #fff; text-align: center; page-break-inside: avoid;
  }
  .id-head { background: var(--forest); color: #fff; padding: 6px; border-radius: 8px; font-size: 12px; font-weight: 800; margin-bottom: 8px; }
  .qr-holder { display: flex; justify-content: center; margin: 8px 0; }
  .tea-thumb { width: 64px; height: 64px; border-radius: 50%; object-fit: cover; border: 2px solid var(--gold); margin: 4px auto; display: block; }

  .photo-btn-row { display: flex; gap: 8px; flex-wrap: wrap; }
  .photo-btn-row .btn { flex: 1; min-width: 130px; }
  #photo-preview-wrap { margin-top: 8px; display: none; align-items: center; gap: 10px; }
  #photo-preview { width: 64px; height: 64px; border-radius: 50%; object-fit: cover; border: 2px solid var(--gold); }

  .tbl-wrap { overflow-x: auto; border: 1px solid var(--border); border-radius: 10px; }
  table { width: 100%; border-collapse: collapse; min-width: 600px; font-size: 14px; }
  th { background: var(--forest); color: #fff; text-align: left; padding: 10px; }
  td { padding: 10px; border-bottom: 1px solid var(--border); vertical-align: middle; }
  .toast {
    position: fixed; bottom: 18px; left: 50%; transform: translateX(-50%);
    background: var(--forest); color: #fff; padding: 12px 20px; border-radius: 10px;
    font-weight: 700; z-index: 9999; display: none; box-shadow: 0 8px 24px rgba(0,0,0,0.3);
  }

  @media print {
    .topbar, .tabs, .no-print, .fullscreen-cam, .modal-bg { display: none !important; }
    .panel { display: none !important; }
    #panel-idcards { display: block !important; }
    .card { border: none; box-shadow: none; padding: 0; }
  }
</style>
</head>
<body>

<div id="toast" class="toast"></div>

<!-- ADMIN LOGIN MODAL -->
<div id="admin-modal" class="modal-bg">
  <div class="modal-card">
    <h3 style="margin-bottom:4px;color:var(--forest);">🔐 Admin Panel Login</h3>
    <p style="font-size:12.5px;color:var(--muted);margin-bottom:14px;">Sirf Admin (Shahabuddin Sir) ke liye</p>
    <div style="margin-bottom:10px;">
      <label>Admin Username</label>
      <input id="adm-user" placeholder="Username">
    </div>
    <div style="margin-bottom:14px;">
      <label>Admin Password</label>
      <input id="adm-pass" type="password" placeholder="Password">
    </div>
    <div style="display:flex;gap:8px;">
      <button class="btn btn-forest" style="flex:1;" onclick="doAdminLogin()">Unlock Admin</button>
      <button class="btn btn-outline" onclick="closeAdminModal()">Cancel</button>
    </div>
  </div>
</div>

<!-- FULLSCREEN QR CAMERA OVERLAY -->
<div id="fs-qr-overlay" class="fullscreen-cam">
  <div class="fs-header">
    <div>
      <strong style="font-size:16px;">📷 Teacher QR Attendance</strong>
      <div style="font-size:12px;color:#cbd5e1;">Teacher ID Card camera ke samne rakhein</div>
    </div>
    <button class="btn btn-danger btn-sm" onclick="stopQRScanner()">✖ Close</button>
  </div>
  <div class="fs-video-wrap">
    <div id="qr-reader-fs"></div>
  </div>
  <div class="fs-footer">
    <div id="qr-fs-status" class="fs-status">Camera chalu ho raha hai...</div>
    <button class="btn btn-warning" onclick="stopQRScanner()">⏹ Band Karein & Wapas Jayein</button>
  </div>
</div>

<!-- FULLSCREEN AI FACE CAMERA OVERLAY -->
<div id="fs-face-overlay" class="fullscreen-cam">
  <div class="fs-header">
    <div>
      <strong style="font-size:16px;">😊 Teacher AI Face Attendance</strong>
      <div style="font-size:12px;color:#cbd5e1;">Chehra gol frame ke andar rakhein</div>
    </div>
    <div style="display:flex;gap:6px;">
      <button class="btn btn-warning btn-sm" onclick="switchFaceCamera()">🔄 Flip</button>
      <button class="btn btn-danger btn-sm" onclick="stopFaceCamera()">✖ Close</button>
    </div>
  </div>
  <div class="fs-video-wrap">
    <video id="face-video" autoplay muted playsinline></video>
    <div id="face-guide"></div>
  </div>
  <div class="fs-footer">
    <div id="face-fs-status" class="fs-status">Camera chalu ho raha hai...</div>
    <button class="btn btn-warning" onclick="stopFaceCamera()">⏹ Band Karein & Wapas Jayein</button>
  </div>
</div>

<div class="topbar">
  <div>
    <h1>👨‍🏫 LUCENT COACHING CENTRE</h1>
    <small id="mode-subtitle">Teacher Attendance Panel • Sirf Check-In / Check-Out</small>
  </div>
  <div style="display:flex;gap:6px;align-items:center;">
    <input type="date" id="att-date" class="admin-only" onchange="renderAll()" style="padding:7px;border-radius:8px;border:none;font-weight:700;width:auto;">
    <button class="btn btn-warning btn-sm admin-only" onclick="downloadA4Pdf()">📄 PDF</button>
    <button id="btn-admin-login" class="btn btn-warning btn-sm" onclick="openAdminModal()">🔐 Admin Login</button>
    <button id="btn-admin-logout" class="btn btn-danger btn-sm admin-only" onclick="doAdminLogout()">🚪 Exit Admin</button>
  </div>
</div>

<div class="tabs no-print">
  <button class="tab-btn active" onclick="openTab('teacher', this)">✅ Teacher Attendance</button>
  <button class="tab-btn admin-only" onclick="openTab('register', this)">➕ Add Teacher & Photo</button>
  <button class="tab-btn admin-only" onclick="openTab('idcards', this)">🪪 Teacher ID Cards</button>
  <button class="tab-btn admin-only" onclick="openTab('log', this)">📋 Daily Duty Report</button>
  <button class="tab-btn admin-only" onclick="openTab('sync', this)">☁️ Backup & Sync</button>
</div>

<div class="wrap">
  <!-- ADMIN-ONLY KPI SUMMARY -->
  <div class="kpi-grid no-print admin-block" style="display:none;">
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px;margin-bottom:14px;">
      <div class="kpi"><div class="lbl">Total Teachers</div><div class="val" id="k-total">0</div></div>
      <div class="kpi" style="border-left-color:#16a34a;"><div class="lbl">Present Today</div><div class="val" id="k-pres" style="color:#16a34a;">0</div></div>
      <div class="kpi" style="border-left-color:#dc2626;"><div class="lbl">Not Arrived</div><div class="val" id="k-abs" style="color:#dc2626;">0</div></div>
    </div>
  </div>

  <!-- TAB 1: TEACHER PANEL (ONLY FACE & QR ATTENDANCE) -->
  <div id="panel-teacher" class="panel active">
    <div class="teacher-actions">
      <div class="t-action-card">
        <div class="icon">😊</div>
        <h3>Face Check-In / Check-Out</h3>
        <p>Apna chehra camera ke samne dikhayein aur attendance lagayein.</p>
        <button class="btn btn-forest" style="width:100%;font-size:15px;padding:13px;" onclick="startFaceAttendance()">▶ Start Face Attendance</button>
        <div id="face-status" class="status-pill st-warn">Camera band hai.</div>
      </div>

      <div class="t-action-card">
        <div class="icon">📷</div>
        <h3>QR Code Check-In / Check-Out</h3>
        <p>Apna Teacher QR ID Card camera ke samne scan karke turant attendance lagayein.</p>
        <button class="btn btn-success" style="width:100%;font-size:15px;padding:13px;" onclick="startQRScanner()">▶ Start QR Attendance</button>
        <div id="qr-status" class="status-pill st-warn">Camera band hai.</div>
      </div>
    </div>
  </div>

  <!-- ADMIN TAB: REGISTER TEACHER WITH GALLERY OR CAMERA PHOTO -->
  <div id="panel-register" class="panel">
    <div class="card">
      <h3>➕ Add New Teacher / Faculty (Admin Only)</h3>
      <div class="form-grid" style="margin-top:10px;">
        <div><label>Teacher Name *</label><input id="t-name" placeholder="e.g. Shahabuddin Sir"></div>
        <div><label>Subject / Role *</label>
          <select id="t-sub">
            <option>Mathematics</option>
            <option>Science</option>
            <option>Social Studies</option>
            <option>English</option>
            <option>Hindi</option>
            <option>Urdu</option>
            <option>GK / Reasoning</option>
            <option>All Subjects / Admin</option>
          </select>
        </div>
        <div><label>Shift / Timing</label><input id="t-shift" placeholder="e.g. 7:00 AM - 12:00 PM"></div>
        <div><label>Mobile Number *</label><input id="t-mob" type="tel" placeholder="10-digit Mobile"></div>
      </div>

      <div style="margin-bottom:12px;">
        <label>Teacher Face Photo (Gallery se chunein ya Camera se lein)</label>
        <div class="photo-btn-row">
          <button type="button" class="btn btn-outline" onclick="document.getElementById('t-photo-gallery').click()">🖼️ Choose from Gallery</button>
          <button type="button" class="btn btn-outline" onclick="document.getElementById('t-photo-cam').click()">📷 Take Photo (Camera)</button>
        </div>
        <input id="t-photo-gallery" type="file" accept="image/*" style="display:none;" onchange="handlePhotoSelect(this)">
        <input id="t-photo-cam" type="file" accept="image/*" capture="user" style="display:none;" onchange="handlePhotoSelect(this)">
        <div id="photo-preview-wrap">
          <img id="photo-preview" src="" alt="Preview">
          <span style="font-size:13px;font-weight:700;color:#16a34a;">✅ Photo Selected</span>
          <button type="button" class="btn btn-danger btn-sm" onclick="clearSelectedPhoto()">Remove</button>
        </div>
      </div>

      <button class="btn btn-success" onclick="addTeacher()">✅ Save Teacher & Generate ID</button>
    </div>
    <div class="card">
      <h3>Registered Teachers</h3>
      <div class="tbl-wrap" style="margin-top:8px;"><table id="tbl-teachers"></table></div>
    </div>
  </div>

  <!-- ADMIN TAB: PRINTABLE TEACHER ID CARDS -->
  <div id="panel-idcards" class="panel">
    <div class="card">
      <div class="no-print" style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;margin-bottom:12px;">
        <h3>🪪 Printable Teacher QR ID Cards</h3>
        <button class="btn btn-forest" onclick="window.print()">🖨️ Print All ID Cards</button>
      </div>
      <div class="id-grid" id="idcards-grid"></div>
    </div>
  </div>

  <!-- ADMIN TAB: DAILY DUTY REPORT -->
  <div id="panel-log" class="panel">
    <div class="card">
      <h3>📋 Today's Teacher Duty Log (Check-In & Check-Out)</h3>
      <div class="tbl-wrap" style="margin-top:10px;"><table id="tbl-log"></table></div>
    </div>
  </div>

  <!-- ADMIN TAB: BACKUP & GOOGLE SHEET SYNC -->
  <div id="panel-sync" class="panel">
    <div class="card">
      <h3>☁️ Google Sheet Sync & Backup (Admin Only)</h3>
      <label style="margin-top:8px;">Apps Script Web App URL (<code>.../exec</code>)</label>
      <input id="gs-url" placeholder="https://script.google.com/macros/s/.../exec">
      <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px;">
        <button class="btn btn-forest" onclick="saveAndSyncSheet()">🔄 Save URL & Push Data</button>
        <button class="btn btn-success" onclick="exportJsonBackup()">📦 Download JSON Backup</button>
      </div>
    </div>
  </div>
</div>

<script>
const DB_KEY = "LUCENT_TEACHER_ROLES_V9";
const ADMIN_USER = "sonusmp01";
const ADMIN_PASS = "786786";

let STATE = {
  gsUrl: "",
  teachers: [],
  attendance: {}
};

let isAdmin = false;
let selectedPhotoData = "";
let qrScanner = null;
let faceStream = null;
let faceLoop = null;
let modelsLoaded = false;
let currentFacing = "user";

function todayStr() { return new Date().toISOString().slice(0, 10); }
function nowTime() { return new Date().toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit' }); }

/* ==================== ADMIN LOGIN / LOGOUT ==================== */
function openAdminModal() {
  document.getElementById("adm-user").value = "";
  document.getElementById("adm-pass").value = "";
  document.getElementById("admin-modal").classList.add("open");
}
function closeAdminModal() {
  document.getElementById("admin-modal").classList.remove("open");
}
function doAdminLogin() {
  const u = (document.getElementById("adm-user").value || "").trim().toLowerCase();
  const p = (document.getElementById("adm-pass").value || "").trim();
  if (u === ADMIN_USER && p === ADMIN_PASS) {
    isAdmin = true;
    document.body.classList.add("is-admin");
    document.getElementById("btn-admin-login").style.display = "none";
    document.getElementById("mode-subtitle").textContent = "Admin Panel Unlocked • Full Control (Shahabuddin Sir)";
    closeAdminModal();
    renderAll();
    toast("✅ Admin Panel Unlocked!");
  } else {
    alert("❌ Galat Username ya Password!");
  }
}
function doAdminLogout() {
  isAdmin = false;
  document.body.classList.remove("is-admin");
  document.getElementById("btn-admin-login").style.display = "inline-flex";
  document.getElementById("mode-subtitle").textContent = "Teacher Attendance Panel • Sirf Check-In / Check-Out";
  openTab("teacher", document.querySelector(".tab-btn"));
  toast("🔒 Admin Panel Locked");
}

function loadState() {
  try {
    const saved = localStorage.getItem(DB_KEY);
    if (saved) STATE = Object.assign(STATE, JSON.parse(saved));
  } catch(e) {}
  document.getElementById("att-date").value = todayStr();
  document.getElementById("gs-url").value = STATE.gsUrl || "";
}
function saveState() {
  try {
    localStorage.setItem(DB_KEY, JSON.stringify(STATE));
  } catch(e) {
    alert("⚠️ Storage full ho gaya! Kuch purane photos delete karein ya JSON backup download karein.");
  }
  renderAll();
}
function toast(msg) {
  const t = document.getElementById("toast");
  t.textContent = msg; t.style.display = "block";
  clearTimeout(window._tt); window._tt = setTimeout(() => t.style.display = "none", 3000);
}
function speak(txt) {
  try {
    const u = new SpeechSynthesisUtterance(txt);
    u.lang = "en-IN";
    window.speechSynthesis.speak(u);
  } catch(e) {}
}

function openTab(id, btn) {
  if (id !== "teacher" && !isAdmin) {
    openAdminModal();
    return;
  }
  document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
  document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
  document.getElementById("panel-" + id).classList.add("active");
  if (btn) btn.classList.add("active");
  if (id === "idcards") renderIDCards();
  renderAll();
}

/* ==================== PHOTO COMPRESS & REGISTER ==================== */
function compressImageFile(file, maxW = 280, quality = 0.78) {
  return new Promise((resolve) => {
    const reader = new FileReader();
    reader.onload = (e) => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement("canvas");
        const scale = Math.min(1, maxW / img.width);
        canvas.width = img.width * scale;
        canvas.height = img.height * scale;
        const ctx = canvas.getContext("2d");
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        resolve(canvas.toDataURL("image/jpeg", quality));
      };
      img.src = e.target.result;
    };
    reader.readAsDataURL(file);
  });
}
async function handlePhotoSelect(input) {
  const file = input.files && input.files[0];
  if (!file) return;
  selectedPhotoData = await compressImageFile(file);
  document.getElementById("photo-preview").src = selectedPhotoData;
  document.getElementById("photo-preview-wrap").style.display = "flex";
}
function clearSelectedPhoto() {
  selectedPhotoData = "";
  document.getElementById("t-photo-gallery").value = "";
  document.getElementById("t-photo-cam").value = "";
  document.getElementById("photo-preview-wrap").style.display = "none";
}

function markTeacherAttendance(tId, mode) {
  const t = STATE.teachers.find(x => x.id === tId);
  if (!t) return null;
  const dt = document.getElementById("att-date").value || todayStr();
  if (!STATE.attendance[dt]) STATE.attendance[dt] = {};
  const rec = STATE.attendance[dt][tId];
  const now = Date.now();

  if (!rec) {
    STATE.attendance[dt][tId] = { inTime: nowTime(), outTime: "", inTs: now, mode: mode };
    saveState();
    speak(t.name + " checked in");
    toast(`✅ ${t.name} — Check-In (${nowTime()})`);
    if (STATE.gsUrl) pushToSheetSilent();
    return `✅ CHECK-IN: ${t.name} (${nowTime()})`;
  } else if (!rec.outTime && (now - (rec.inTs || 0) > 60000)) {
    rec.outTime = nowTime();
    rec.outMode = mode;
    saveState();
    speak(t.name + " checked out");
    toast(`👋 ${t.name} — Check-Out (${rec.outTime})`);
    if (STATE.gsUrl) pushToSheetSilent();
    return `👋 CHECK-OUT: ${t.name} (${rec.outTime})`;
  } else {
    return `✅ ${t.name} — In: ${rec.inTime}` + (rec.outTime ? ` | Out: ${rec.outTime}` : " (Already Checked In)");
  }
}

/* ==================== 1. FULLSCREEN QR SCANNER ==================== */
function startQRScanner() {
  const overlay = document.getElementById("fs-qr-overlay");
  const stFs = document.getElementById("qr-fs-status");
  const st = document.getElementById("qr-status");
  overlay.classList.add("open");
  stFs.textContent = "📷 Camera chalu ho raha hai...";

  if (qrScanner) return;
  qrScanner = new Html5Qrcode("qr-reader-fs");
  qrScanner.start(
    { facingMode: "environment" },
    { fps: 10, qrbox: { width: 250, height: 250 } },
    (decodedText) => {
      const msg = markTeacherAttendance(decodedText.trim(), "QR");
      if (msg) {
        stFs.textContent = msg;
        st.className = "status-pill st-ok";
        st.textContent = msg;
      } else {
        stFs.textContent = `❌ Unknown QR: ${decodedText}`;
      }
    },
    () => {}
  ).then(() => {
    stFs.textContent = "📷 Teacher QR ID Card camera ke samne rakhein";
    st.className = "status-pill st-ok";
    st.textContent = "QR Camera chal raha hai.";
  }).catch(() => {
    stFs.textContent = "❌ Camera Error: Permission Allow karein.";
    qrScanner = null;
  });
}
function stopQRScanner() {
  document.getElementById("fs-qr-overlay").classList.remove("open");
  if (qrScanner) {
    qrScanner.stop().then(() => { qrScanner.clear(); qrScanner = null; }).catch(() => { qrScanner = null; });
    document.getElementById("qr-status").textContent = "Camera band hai.";
  }
}

/* ==================== 2. FULLSCREEN AI FACE CAMERA ==================== */
function loadImageFromDataUrl(dataUrl) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.crossOrigin = "anonymous";
    img.onload = () => resolve(img);
    img.onerror = reject;
    img.src = dataUrl;
  });
}
function switchFaceCamera() {
  currentFacing = (currentFacing === "user") ? "environment" : "user";
  stopFaceCamera(false);
  startFaceAttendance();
}
async function startFaceAttendance() {
  const overlay = document.getElementById("fs-face-overlay");
  const stFs = document.getElementById("face-fs-status");
  const st = document.getElementById("face-status");
  const video = document.getElementById("face-video");

  overlay.classList.add("open");
  stFs.textContent = "📷 Camera chalu ho raha hai...";

  try {
    faceStream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: currentFacing, width: { ideal: 640 }, height: { ideal: 480 } },
      audio: false
    });
    video.srcObject = faceStream;
    await video.play();
    stFs.textContent = "✅ Camera ON! AI Face models load ho rahe hain...";
    st.className = "status-pill st-ok";
    st.textContent = "Face Camera ON hai.";
  } catch (err) {
    stFs.textContent = "❌ Camera Error: Permission Allow karein.";
    return;
  }

  const withPhotos = STATE.teachers.filter(t => t.photo);
  if (!withPhotos.length) {
    stFs.textContent = "⚠️ Admin ne abhi kisi teacher ki photo save nahi ki hai.";
    return;
  }

  try {
    if (!modelsLoaded) {
      const MODEL_URL = "https://justadudewhohacks.github.io/face-api.js/models";
      await Promise.all([
        faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL),
        faceapi.nets.faceLandmark68Net.loadFromUri(MODEL_URL),
        faceapi.nets.faceRecognitionNet.loadFromUri(MODEL_URL)
      ]);
      modelsLoaded = true;
    }

    stFs.textContent = `⏳ ${withPhotos.length} teacher photo(s) read ho rahi hain...`;
    const detectorOpts = new faceapi.TinyFaceDetectorOptions({ inputSize: 320, scoreThreshold: 0.4 });
    const labeled = [];

    for (const t of withPhotos) {
      try {
        const img = await loadImageFromDataUrl(t.photo);
        const det = await faceapi.detectSingleFace(img, detectorOpts).withFaceLandmarks().withFaceDescriptor();
        if (det) labeled.push(new faceapi.LabeledFaceDescriptors(t.id, [det.descriptor]));
      } catch (e) {}
    }

    if (!labeled.length) {
      stFs.textContent = "❌ Saved photo mein chehra detect nahi hua!";
      return;
    }

    const matcher = new faceapi.FaceMatcher(labeled, 0.62);
    stFs.textContent = `😊 AI Ready! Gol frame mein seedhe dekhein.`;

    clearInterval(faceLoop);
    faceLoop = setInterval(async () => {
      if (!faceStream || video.readyState < 2) return;
      try {
        const det = await faceapi.detectSingleFace(video, detectorOpts).withFaceLandmarks().withFaceDescriptor();
        if (!det) {
          stFs.textContent = "🔍 Chehra dhundha ja raha hai...";
          return;
        }
        const best = matcher.findBestMatch(det.descriptor);
        const matchPct = Math.max(0, Math.round((1 - best.distance) * 100));

        if (best.label !== "unknown") {
          const msg = markTeacherAttendance(best.label, "FACE");
          stFs.textContent = `${msg} (${matchPct}% match)`;
        } else {
          stFs.textContent = `⚠️ Match kam hai (${matchPct}%). Roshni mein seedhe dekhein.`;
        }
      } catch (err) {}
    }, 1000);
  } catch (e) {
    stFs.textContent = "❌ AI model load nahi hua. Internet check karein.";
  }
}
function stopFaceCamera(hideOverlay = true) {
  if (hideOverlay) document.getElementById("fs-face-overlay").classList.remove("open");
  clearInterval(faceLoop);
  if (faceStream) {
    faceStream.getTracks().forEach(t => t.stop());
    faceStream = null;
  }
  document.getElementById("face-video").srcObject = null;
  if (hideOverlay) document.getElementById("face-status").textContent = "Camera band hai.";
}

/* ==================== ADMIN CRUD & RENDER ==================== */
function addTeacher() {
  if (!isAdmin) return;
  const name = document.getElementById("t-name").value.trim();
  const sub = document.getElementById("t-sub").value;
  const shift = document.getElementById("t-shift").value.trim() || "Regular";
  const mobile = document.getElementById("t-mob").value.trim();
  if (!name || !mobile) return alert("Teacher Name aur Mobile zaroori hai!");

  const id = "T" + Date.now().toString().slice(-4);
  STATE.teachers.unshift({ id, name, sub, shift, mobile, photo: selectedPhotoData });
  document.getElementById("t-name").value = "";
  document.getElementById("t-mob").value = "";
  document.getElementById("t-shift").value = "";
  clearSelectedPhoto();
  saveState();
  toast("✅ Teacher Saved!");
}
function deleteTeacher(id) {
  if (!isAdmin) return;
  if (confirm("Teacher ko delete karna hai?")) {
    STATE.teachers = STATE.teachers.filter(t => t.id !== id);
    saveState();
  }
}
function renderIDCards() {
  const grid = document.getElementById("idcards-grid");
  grid.innerHTML = "";
  STATE.teachers.forEach(t => {
    const card = document.createElement("div");
    card.className = "id-card";
    card.innerHTML = `
      <div class="id-head">LUCENT COACHING — FACULTY</div>
      ${t.photo ? `<img src="${t.photo}" class="tea-thumb">` : ""}
      <div style="font-weight:800;font-size:15px;">${t.name}</div>
      <div style="font-size:12.5px;color:#475569;">${t.sub} | ${t.shift}</div>
      <div class="qr-holder" id="qr-${t.id}"></div>
      <div style="font-size:11px;font-weight:700;color:#0c2b1e;">ID: ${t.id} | 📞 ${t.mobile}</div>
    `;
    grid.appendChild(card);
    new QRCode(document.getElementById("qr-" + t.id), { text: t.id, width: 110, height: 110 });
  });
}
function renderAll() {
  const dt = document.getElementById("att-date").value || todayStr();
  const day = STATE.attendance[dt] || {};
  let pres = 0, abs = 0;

  STATE.teachers.forEach(t => { if (day[t.id]) pres++; else abs++; });
  document.getElementById("k-total").textContent = STATE.teachers.length;
  document.getElementById("k-pres").textContent = pres;
  document.getElementById("k-abs").textContent = abs;

  document.getElementById("tbl-teachers").innerHTML = `<thead><tr><th>ID</th><th>Teacher</th><th>Subject</th><th>Mobile</th><th>Today Status</th><th>Action</th></tr></thead><tbody>` +
    (STATE.teachers.length ? STATE.teachers.map(t => {
      const rec = day[t.id];
      return `<tr>
        <td><b>${t.id}</b></td>
        <td><b>${t.name}</b> ${t.photo ? "📸" : ""}</td>
        <td>${t.sub}<br><small>${t.shift}</small></td>
        <td>${t.mobile}</td>
        <td>${rec ? `<span style="color:#16a34a;font-weight:800;">In: ${rec.inTime}${rec.outTime ? '<br>Out: ' + rec.outTime : ''}</span>` : `<button class="btn btn-success btn-sm" onclick="markTeacherAttendance('${t.id}','MANUAL')">Check-In</button>`}</td>
        <td><button class="btn btn-danger btn-sm" onclick="deleteTeacher('${t.id}')">🗑️</button></td>
      </tr>`;
    }).join("") : `<tr><td colspan="6" style="text-align:center;color:#64748b;">Abhi koi teacher add nahi hai.</td></tr>`) + `</tbody>`;

  document.getElementById("tbl-log").innerHTML = `<thead><tr><th>Teacher</th><th>Subject</th><th>Check-In</th><th>Check-Out</th><th>Mode</th></tr></thead><tbody>` +
    (STATE.teachers.length ? STATE.teachers.map(t => {
      const r = day[t.id];
      return `<tr>
        <td><b>${t.name}</b></td>
        <td>${t.sub}</td>
        <td style="color:${r ? '#16a34a' : '#dc2626'};font-weight:700;">${r ? r.inTime : 'Absent'}</td>
        <td>${r && r.outTime ? r.outTime : '—'}</td>
        <td>${r ? r.mode : '—'}</td>
      </tr>`;
    }).join("") : `<tr><td colspan="5" style="text-align:center;color:#64748b;">Koi record nahi hai.</td></tr>`) + `</tbody>`;
}

function saveAndSyncSheet() {
  if (!isAdmin) return;
  STATE.gsUrl = document.getElementById("gs-url").value.trim();
  saveState();
  pushToSheetSilent(true);
}
function pushToSheetSilent(showMsg = false) {
  if (!STATE.gsUrl || !STATE.gsUrl.includes("/exec")) return;
  fetch(STATE.gsUrl, { method: "POST", mode: "no-cors", body: JSON.stringify(STATE) })
    .then(() => { if (showMsg) toast("☁️ Google Sheet mein sync ho gaya!"); });
}
function exportJsonBackup() {
  if (!isAdmin) return;
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([JSON.stringify(STATE, null, 2)], { type: "application/json" }));
  a.download = `Lucent_Teacher_Roles_Backup_${todayStr()}.json`; a.click();
  toast("📦 Backup Downloaded!");
}
function downloadA4Pdf() {
  if (!isAdmin) return;
  const dt = document.getElementById("att-date").value || todayStr();
  const day = STATE.attendance[dt] || {};
  const lines = [
    "LUCENT COACHING CENTRE - TEACHER ATTENDANCE REPORT",
    "Date: " + dt + " | Musrigharari, Samastipur (Bihar)",
    "------------------------------------------------------------------",
    "ID    | TEACHER NAME         | SUBJECT      | CHECK-IN | CHECK-OUT",
    "------------------------------------------------------------------"
  ];
  STATE.teachers.forEach(t => {
    const r = day[t.id];
    const inT = r ? r.inTime : "ABSENT";
    const outT = (r && r.outTime) ? r.outTime : "-";
    lines.push(`${t.id.padEnd(5)} | ${t.name.slice(0,20).padEnd(20)} | ${t.sub.slice(0,12).padEnd(12)} | ${inT.padEnd(8)} | ${outT}`);
  });
  const esc = str => str.replace(/\\/g, "\\\\").replace(/\(/g, "\\(").replace(/\)/g, "\\)");
  let stream = "BT /F1 10 Tf 40 790 Td 14 TL\n";
  lines.forEach((l, i) => { stream += (i === 0 ? "" : "T* ") + `(${esc(l)}) Tj\n`; });
  stream += "ET";
  const objs = [
    "1 0 obj << /Type /Catalog /Pages 2 0 R >> endobj",
    "2 0 obj << /Type /Pages /Kids [3 0 R] /Count 1 >> endobj",
    "3 0 obj << /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Contents 4 0 R /Resources << /Font << /F1 5 0 R >> >> >> endobj",
    `4 0 obj << /Length ${stream.length} >> stream\n${stream}\nendstream endobj`,
    "5 0 obj << /Type /Font /Subtype /Type1 /BaseFont /Courier >> endobj"
  ];
  let pdf = "%PDF-1.4\n"; const offsets = [0];
  objs.forEach(o => { offsets.push(pdf.length); pdf += o + "\n"; });
  const xref = pdf.length;
  pdf += `xref\n0 ${objs.length + 1}\n0000000000 65535 f \n`;
  for (let i = 1; i < offsets.length; i++) pdf += String(offsets[i]).padStart(10, "0") + " 00000 n \n";
  pdf += `trailer << /Size ${objs.length + 1} /Root 1 0 R >>\nstartxref\n${xref}\n%%EOF`;
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([pdf], { type: "application/pdf" }));
  a.download = `Lucent_Teacher_Attendance_${dt}.pdf`; a.click();
}

loadState();
renderAll();
</script>
</body>
</html>
