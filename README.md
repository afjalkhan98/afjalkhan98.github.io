<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Cozy Ride — Prototype (All-in-One)</title>
<meta name="description" content="Cozy Ride demo — frontend prototype: user/admin/driver flows, live tracking simulation, payments placeholder." />
<style>
:root{
  --blue:#0a66ff; --blue-2:#0088ff; --bg:#f7fbff; --card:#ffffff; --muted:#556b7a; --radius:14px;
}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,system-ui,Roboto,'Noto Sans',sans-serif;background:linear-gradient(180deg,var(--bg),#ffffff);color:#032635}
.app{max-width:1120px;margin:18px auto;padding:18px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:56px;height:56px;background:linear-gradient(90deg,var(--blue),var(--blue-2));border-radius:12px;color:#fff;display:flex;align-items:center;justify-content:center;font-weight:800}
.h1{margin:0;font-size:20px}
.btn{background:var(--blue);color:#fff;padding:10px 14px;border-radius:10px;border:none;cursor:pointer}
.btn.ghost{background:transparent;color:var(--blue);border:2px solid var(--blue);padding:8px 12px}
.card{background:var(--card);padding:14px;border-radius:var(--radius);box-shadow:0 10px 30px rgba(10,56,110,0.06)}
.grid{display:grid;grid-template-columns:420px 1fr;gap:18px;margin-top:18px}
label{font-size:13px;color:var(--muted)}
input,select,textarea{padding:10px;border-radius:10px;border:1px solid #e8f4ff;width:100%}
.vehicle-types{display:flex;gap:8px;margin-top:8px}
.vehicle{flex:1;padding:10px;border-radius:10px;border:1px solid transparent;text-align:center;cursor:pointer;background:linear-gradient(180deg,#fff,#f8fbff)}
.vehicle.selected{box-shadow:0 8px 20px rgba(10,102,255,0.08);transform:translateY(-4px);border-color:var(--blue)}
.map{height:560px;border-radius:12px;background:linear-gradient(180deg,#f0f8ff,#fff);position:relative;overflow:hidden;border:1px dashed #d6e9ff}
.marker{position:absolute;width:44px;height:44px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:var(--blue);color:#fff;font-weight:700;box-shadow:0 10px 30px rgba(10,102,255,0.18)}
.notif{position:fixed;right:20px;top:20px;background:var(--card);padding:10px;border-radius:12px;box-shadow:0 10px 30px rgba(2,6,23,0.12);cursor:pointer;z-index:1200}
.notif-list{position:fixed;right:20px;top:72px;width:320px;max-height:60vh;overflow:auto;display:none;z-index:1200}
.notif-item{background:var(--card);padding:10px;border-radius:10px;margin-bottom:8px;box-shadow:0 8px 20px rgba(2,6,23,0.06)}
.searching{display:flex;gap:8px;align-items:center}
.dot{width:9px;height:9px;border-radius:50%;background:var(--blue);animation:dot 1s infinite}
.dot:nth-child(2){animation-delay:0.12s}.dot:nth-child(3){animation-delay:0.24s}
@keyframes dot{0%{transform:translateY(0)}50%{transform:translateY(-7px)}100%{transform:translateY(0)}}
.modal-bg{position:fixed;inset:0;background:rgba(2,6,23,0.45);display:none;align-items:center;justify-content:center;z-index:1400}
.modal{background:var(--card);padding:16px;border-radius:12px;max-width:720px;width:94%}
.footer{margin-top:18px;text-align:center;color:var(--muted)}
.tabs{display:flex;gap:8px;margin-bottom:12px}
.tab{padding:8px 10px;border-radius:10px;cursor:pointer}
.tab.active{background:linear-gradient(90deg,var(--blue),#00c6ff);color:#fff}
.small{flex:1}
@media(max-width:980px){.grid{grid-template-columns:1fr}.map{height:380px}}
</style>
</head>
<body>
  <div class="app">
    <header>
      <div class="brand">
        <div class="logo">CR</div>
        <div>
          <div class="h1">Cozy Ride</div>
          <div style="font-size:13px;color:var(--muted)">Enjoy & Secure Your Ride</div>
        </div>
</div>
      <div style="display:flex;gap:8px;align-items:center">
        <button class="btn" id="driverBtn">Driver Partner</button>
        <button class="btn" id="loginBtn">Login</button>
        <div class="notif" id="notifBtn">🔔 <span id="notifCount" style="margin-left:6px;font-weight:700;color:var(--blue)">0</span></div>
      </div>
    </header>

    <div class="grid">
      <!-- Left: Booking Controls -->
      <div class="card">
        <div style="display:flex;gap:10px;align-items:center">
          <div style="width:56px;height:56px;border-radius:12px;background:linear-gradient(90deg,var(--blue),#00c6ff);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700">U</div>
          <div>
            <div style="font-weight:700">Guest User</div>
            <div style="font-size:13px;color:var(--muted)">Sign in with Gmail or Phone</div>
          </div>
          <div style="margin-left:auto"><button class="btn ghost" id="adminBtn">Admin</button></div>
        </div>

        <div style="margin-top:12px">
          <label>Pickup</label>
          <input id="pickup" placeholder="Enter pickup location (e.g. MG Road)" />
        </div>
        <div style="margin-top:8px">
          <label>Drop</label>
          <input id="drop" placeholder="Enter drop location (e.g. City Center)" />
        </div>

        <div style="display:flex;gap:8px;margin-top:8px">
          <div style="flex:1">
            <label>Date & Time</label>
            <input id="datetime" type="datetime-local" />
          </div>
          <div style="width:120px">
            <label>Seats</label>
            <select id="seats"><option>1</option><option>2</option><option>4</option></select>
          </div>
        </div>

        <div style="margin-top:12px">
          <label>Vehicle Type</label>
          <div class="vehicle-types">
            <div class="vehicle selected" data-type="bike">🏍️<div style="font-weight:600">Bike</div><div style="font-size:12px;color:var(--muted)">Quick & cheap</div></div>
            <div class="vehicle" data-type="car">🚗<div style="font-weight:600">Car</div><div style="font-size:12px;color:var(--muted)">Comfort</div></div>
            <div class="vehicle" data-type="auto">🛺<div style="font-weight:600">Auto</div><div style="font-size:12px;color:var(--muted)">Local</div></div>
          </div>
        </div>

        <div style="display:flex;gap:8px;margin-top:12px">
          <button class="btn" id="searchBtn">Search Rides</button>
          <button class="btn ghost" id="fareBtn">Fare & Payment</button>
          <button class="btn ghost" id="scheduleBtn">Schedule</button>
        </div>

        <div id="fareBox" class="card" style="margin-top:12px;display:none">
          <div style="display:flex;justify-content:space-between;align-items:center"><div><strong>Estimated Fare</strong></div><div id="estFare">₹ 0</div></div>
          <div style="font-size:13px;color:var(--muted);margin-top:8px">Payment options: Wallet, UPI (PhonePe/GPay), Card, Cash.</div>
        </div>

        <div id="ridesList" style="margin-top:12px"></div>

        <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
          <button class="btn" id="helpBtn">Help & Support</button>
          <button class="btn ghost" id="sosBtn">SOS</button>
        </div>
      </div>

      <!-- Right: Map -->
      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div style="font-weight:700">Live Map (2D)</div>
          <div style="font-size:13px;color:var(--muted)">Simulated live tracking • Map placeholder</div>
        </div>
        <div class="map" id="map">
          <div style="position:absolute;left:10px;top:10px;font-size:13px;color:var(--muted)">Map placeholder — integrate Google Maps / Mapbox here</div>
        </div>
<div style="margin-top:12px;display:flex;justify-content:space-between;align-items:center">
          <div><strong>Active Ride:</strong> <span id="activeRide">None</span></div>
          <div><button class="btn ghost" id="shareBtn">Share Ride</button></div>
        </div>
      </div>
    </div>

    <div class="modal-bg" id="modalBg">
      <div class="modal" id="modalContent"></div>
    </div>

    <div class="notif-list" id="notifList"></div>

    <div class="footer">Cozy Ride • Ultra theme • White + Blue • Frontend prototype</div>
  </div>

<script>
// ========== Config & helpers ==========
const $ = id => document.getElementById(id);
const qAll = sel => document.querySelectorAll(sel);
const CONFIG = { currency: '₹' };

// Notifications
let notifCount = 0;
function pushNotification(title, text){
  notifCount++; $('notifCount').innerText = notifCount;
  const item = document.createElement('div'); item.className = 'notif-item'; item.innerHTML = <strong>${title}</strong><div style="font-size:13px;color:var(--muted)">${text}</div>;
  $('notifList').prepend(item);
  const toast = item.cloneNode(true); toast.style.position='fixed'; toast.style.left='20px'; toast.style.bottom='20px'; toast.style.zIndex=1500;
  document.body.appendChild(toast);
  setTimeout(()=>toast.remove(),3000);
}
$('notifBtn').addEventListener('click', ()=> $('notifList').style.display = $('notifList').style.display === 'block' ? 'none' : 'block');

// Vehicle selection
qAll('.vehicle').forEach(v=>v.addEventListener('click', ()=>{
  qAll('.vehicle').forEach(x=>x.classList.remove('selected'));
  v.classList.add('selected');
}));

// Fare estimate
$('fareBtn').addEventListener('click', ()=>{
  const p = $('pickup').value.trim(), d = $('drop').value.trim();
  if(!p || !d) return alert('Pickup aur Drop bharen');
  const dist = Math.max(1, Math.floor(Math.random()*18));
  const fare = dist*12 + 30;
  $('estFare').innerText = CONFIG.currency + fare;
  $('fareBox').style.display = 'block';
  pushNotification('Fare Estimation', Estimated fare ${CONFIG.currency}${fare});
});

// Search rides (with searching animation)
$('searchBtn').addEventListener('click', ()=>{
  const p = $('pickup').value.trim(), d = $('drop').value.trim();
  if(!p || !d) return alert('Pickup & Drop dono fill karein');
  const type = document.querySelector('.vehicle.selected').dataset.type;
  const list = $('ridesList'); list.innerHTML = '';
  const anim = document.createElement('div'); anim.className='card searching'; anim.style.marginTop='12px';
  anim.innerHTML = <div style="font-weight:700">Searching for ${type}s nearby</div><div style="display:flex;align-items:center"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>;
  list.appendChild(anim);
  pushNotification('Searching', 'Finding drivers near you');
  setTimeout(()=>{
    list.removeChild(anim);
    const rides = [];
    for(let i=0;i<4;i++) rides.push({id:i+1, type, driver:Driver ${i+1}, eta:2+i, fare:55 + 15*i});
    rides.forEach(r=>{
      const el = document.createElement('div'); el.className='card'; el.style.display='flex'; el.style.justifyContent='space-between'; el.style.alignItems='center'; el.style.marginTop='8px';
      el.innerHTML = <div><strong>${r.type.toUpperCase()}</strong> • ${r.driver}<div style="font-size:12px;color:var(--muted)">ETA: ${r.eta} min</div></div>
        <div style="display:flex;flex-direction:column;gap:8px;align-items:flex-end"><div>${CONFIG.currency} ${r.fare}</div><div><button class="btn" onclick="bookRide(${r.id}, ${r.fare})">Book</button></div></div>;
      list.appendChild(el);
    });
    renderMarkers(rides);
  },1200);
});

// Map & markers
const MAP = $('map'); let activeMarker=null, trackingInterval=null;
function renderMarkers(rides){
  MAP.querySelectorAll('.marker').forEach(m=>m.remove());
  rides.forEach((r, idx)=>{
    const m = document.createElement('div'); m.className='marker'; m.style.left = (40 + idx*90) + 'px'; m.style.top = (80 + (idx%3)*60) + 'px'; m.innerText = r.type[0].toUpperCase();
    MAP.appendChild(m);
  });
}
// Booking flow
window.bookRide = function(id, fare){
  const modal = $('modalContent'); modal.innerHTML = <div style="font-weight:700">Confirm Booking</div>
    <div style="margin-top:8px">Fare: ${CONFIG.currency} ${fare}</div>
    <div style="margin-top:8px">Choose payment:</div>
    <div style="display:flex;gap:8px;margin-top:8px"><button class="btn" onclick="choosePay('wallet', ${fare})">Wallet</button><button class="btn ghost" onclick="choosePay('upi', ${fare})">UPI</button><button class="btn ghost" onclick="choosePay('cash', ${fare})">Cash</button></div>
    <div style="margin-top:12px;display:flex;justify-content:flex-end"><button class="btn" onclick="confirmBooking(${id}, ${fare})">Confirm</button></div>;
  $('modalBg').style.display = 'flex';
}
window.choosePay = function(method, fare){
  alert(Selected ${method}. In production integrate payment gateway.);
}
window.confirmBooking = function(id, fare){
  $('modalBg').style.display = 'none';
  $('activeRide').innerText = Ride #${id} — Driver approaching;
  pushNotification('Ride Confirmed', Ride #${id} confirmed. Fare ${CONFIG.currency}${fare});
  simulateDriver(id);
}

// simulate driver movement (live-tracking)
function simulateDriver(id){
  if(activeMarker) activeMarker.remove();
  const d = document.createElement('div'); d.className='marker'; d.style.width='52px'; d.style.height='52px'; d.style.left='12px'; d.style.top='260px'; d.style.background='linear-gradient(90deg,#0a66ff,#00c6ff)'; d.innerText='D';
  MAP.appendChild(d); activeMarker = d;
  let x = 12, y = 260, step = 0;
  if(trackingInterval) clearInterval(trackingInterval);
  trackingInterval = setInterval(()=>{
    x += 12; y += Math.sin(step/3)*6;
    d.style.left = x + 'px'; d.style.top = y + 'px';
    const eta = Math.max(0, Math.round((420-x)/12));
    $('activeRide').innerText = Ride #${id} — ETA ${eta} min;
    if(x > 420){ clearInterval(trackingInterval); finishRide(id); }
    step++;
  },800);
}
function finishRide(id){
  if(activeMarker) activeMarker.remove(); activeMarker=null;
  $('activeRide').innerText = 'No active ride';
  pushNotification('Ride Completed', Ride #${id} finished. Please rate your driver.);
  showRating();
}

// Rating & invoice
function showRating(){
  const modal = $('modalContent'); modal.innerHTML = <div style="font-weight:700">Rate your ride</div>
    <div style="margin-top:8px">How was your experience?</div>
    <div style="display:flex;gap:8px;margin-top:8px"><button class="btn" onclick="submitRating(5)">★★★★★</button><button class="btn" onclick="submitRating(4)">★★★★</button><button class="btn" onclick="submitRating(3)">★★★</button></div>
    <div style="margin-top:8px"><textarea id="review" placeholder="Review (optional)" style="width:100%;height:80px;border-radius:8px;padding:8px"></textarea></div>
    <div style="display:flex;justify-content:flex-end;margin-top:8px"><button class="btn" onclick="sendRating()">Submit & Download Invoice</button></div>;
  $('modalBg').style.display = 'flex';
}
window.submitRating = function(s){ window._score = s; alert('Selected ' + s + ' stars.'); }
window.sendRating = function(){
  const text = $('review').value  ''; const s = window._score  5;
  $('modalBg').style.display = 'none';
  pushNotification('Thanks!', You rated ${s} stars.);
  generateInvoice({id:Math.floor(Math.random()*9000)+1000, fare: 120, dist:6, time:18});
}
function generateInvoice(details){
  const html = <html><body><h2>Cozy Ride Invoice</h2><p>Ride ID: ${details.id}</p><p>Fare: ${CONFIG.currency}${details.fare}</p><p>Distance: ${details.dist} km</p><p>Time: ${details.time} min</p></body></html>;
  const blob = new Blob([html],{type:'text/html'}); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href=url; a.download=invoice_${details.id}.html; a.click(); URL.revokeObjectURL(url);
}
// Driver onboarding
$('driverBtn').addEventListener('click', ()=>{
  const modal = $('modalContent'); modal.innerHTML = <div style="font-weight:700">Driver Partner Onboarding</div>
    <div style="margin-top:8px"><div style="display:flex;gap:8px"><input placeholder="Full name" id="dname"/><input placeholder="Phone" id="dphone"/></div>
    <div style="display:flex;gap:8px;margin-top:8px"><input placeholder="Aadhaar No" id="daad"/><input placeholder="Driving Licence" id="dlic"/></div>
    <div style="margin-top:8px"><input placeholder="Vehicle No" id="dveh"/></div>
    <div style="margin-top:8px">Upload docs: <input type="file" id="ddocs" multiple/></div>
    <div style="margin-top:8px;font-size:13px;color:var(--muted)">Recommended: Insurance, Bank details.</div>
    <div style="display:flex;justify-content:flex-end;margin-top:12px"><button class="btn" onclick="submitDriver()">Submit</button></div></div>;
  $('modalBg').style.display = 'flex';
});
window.submitDriver = function(){
  const name = $('dname').value || ''; if(!name) return alert('Enter name'); $('modalBg').style.display = 'none';
  pushNotification('Driver Applied', 'Your application is received and pending admin approval (simulated).');
  alert('Driver application received (simulated). Admin will verify.');
}

// Help & SOS
$('helpBtn').addEventListener('click', ()=>{
  const modal = $('modalContent'); modal.innerHTML = <div style="font-weight:700">Help & Support</div>
    <div style="margin-top:8px"><button class="btn" onclick="openChat()">Chat with support</button> <button class="btn ghost" onclick="callSupport()">Call Support</button></div>
    <div style="margin-top:10px"><strong>FAQ</strong><ul><li>How to cancel</li><li>Refund policy</li><li>Payment options</li></ul></div>;
  $('modalBg').style.display = 'flex';
});
function openChat(){ alert('Chat (simulated) — integrate real chat for production.'); }
function callSupport(){ alert('Calling 1800-COZY (simulated).'); }
$('sosBtn').addEventListener('click', ()=>{ if(confirm('Send SOS to emergency contacts?')){ pushNotification('SOS Sent','Emergency contacts notified (simulated).'); alert('SOS sent. Call 112 if urgent.'); } });

// Share ride
$('shareBtn').addEventListener('click', ()=> {
  const text = I'm on Cozy Ride — share my ride (simulated).;
  navigator.clipboard?.writeText(text).then(()=>alert('Share link copied to clipboard (simulated)'));
});

// Admin modal (UI only)
$('adminBtn').addEventListener('click', ()=> {
  const modal = $('modalContent'); modal.innerHTML = <div style="display:flex;gap:12px;align-items:center"><div style="font-weight:700">Admin Panel</div><div style="margin-left:auto"><button class="btn" onclick="openAdmin()">Open</button></div></div>; $('modalBg').style.display='flex';
});
window.openAdmin = function(){
  const modal = $('modalContent');
  modal.innerHTML = `<div style="display:flex;gap:12px"><div style="width:240px;padding:10px;background:#f1f8ff;border-radius:10px"><div style="font-weight:700">Admin</div><div style="margin-top:10px">Tota
