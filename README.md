<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>الشاشة الرئيسية | شات خليل</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
  <style>
    * { box-sizing: border-box; font-family: 'Cairo', sans-serif; margin: 0; padding: 0; }
    html, body { height: 100%; background: #141c2b; overflow: hidden; }

    .top-bar {
      height: 44px; background: #0f172a; color: #fff;
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 12px; border-bottom: 1px solid rgba(255,255,255,0.08); font-size: 0.85rem;
    }
    .room-pill { background: #1e293b; padding: 4px 12px; border-radius: 999px; font-weight: 700; }

    .app-shell { height: calc(100% - 44px); display: flex; background: #f1f5f9; position: relative; }

    .left-dock {
      width: 46px; background: #fff; border-left: 1px solid #cbd5e1;
      display: flex; flex-direction: column; align-items: center; padding: 8px 4px; gap: 6px; z-index: 5; overflow-y: auto;
    }
    .dock-btn {
      width: 34px; height: 34px; border: none; border-radius: 8px; color: #fff;
      font-size: 0.95rem; cursor: pointer; display: flex; align-items: center; justify-content: center;
      box-shadow: 0 2px 4px rgba(0,0,0,0.12); flex-shrink: 0;
    }

    .center-stage { flex: 1; display: flex; flex-direction: column; background: #e5e7eb; min-width: 0; }
    .messages-feed { flex: 1; overflow-y: auto; padding: 10px; display: flex; flex-direction: column; gap: 8px; }

    .msg-row { display: flex; align-items: flex-start; gap: 8px; max-width: 96%; }
    .msg-avatar {
      width: 36px; height: 36px; border-radius: 50%; background: #0f172a; color: #fff;
      font-weight: 800; font-size: 0.85rem; display: flex; align-items: center; justify-content: center;
      flex-shrink: 0; border: 2px solid #fff; cursor: pointer;
    }
    .msg-bubble {
      background: #dcfce7; border: 1px solid #86efac; border-radius: 10px;
      padding: 6px 10px; min-width: 120px; box-shadow: 0 1px 2px rgba(0,0,0,0.06);
    }
    .msg-bubble.dark-gold {
      background: #09090b; color: #facc15; border: 2px solid #ca8a04; box-shadow: 0 0 0 2px #18181b inset;
    }
    .msg-meta { display: flex; align-items: center; gap: 5px; font-size: 0.72rem; margin-bottom: 2px; font-weight: 700; }
    .msg-rank { background: #b91c1c; color: #fff; padding: 0 5px; border-radius: 4px; font-size: 0.65rem; }
    .msg-text { font-size: 0.88rem; line-height: 1.45; word-break: break-word; }

    .topic-banner {
      background: #2563eb; color: #fff; padding: 6px 10px; font-size: 0.74rem; font-weight: 700;
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
    }
    .topic-banner span { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

    .composer {
      background: #fff; padding: 6px 8px; display: flex; align-items: center; gap: 6px; border-top: 1px solid #cbd5e1;
    }
    .composer input { flex: 1; border: 1px solid #cbd5e1; border-radius: 999px; padding: 7px 12px; font-size: 0.86rem; outline: none; }
    .icon-action { width: 32px; height: 32px; border: none; border-radius: 50%; background: #7c3aed; color: #fff; font-weight: 800; cursor: pointer; }
    .send-arrow { background: transparent; border: none; color: #0f172a; font-size: 1.15rem; cursor: pointer; padding: 0 4px; }

    .right-users {
      width: 170px; background: #fff; border-right: 1px solid #cbd5e1;
      display: flex; flex-direction: column; overflow-y: auto; padding: 6px; gap: 6px;
    }
    .room-card { background: #7e22ce; color: #fff; border-radius: 8px; padding: 6px 8px; font-size: 0.72rem; text-align: center; font-weight: 700; }
    .online-pill { background: #0284c7; color: #fff; font-size: 0.72rem; font-weight: 800; text-align: center; padding: 3px; border-radius: 999px; }
    .sec-bar { color: #fff; font-size: 0.72rem; font-weight: 800; text-align: center; padding: 3px 6px; border-radius: 4px; }
    .u-row { display: flex; align-items: center; gap: 6px; padding: 4px; border-bottom: 1px solid #f1f5f9; font-size: 0.75rem; cursor: pointer; }
    .u-dot { width: 26px; height: 26px; border-radius: 50%; background: #334155; color: #fff; display: flex; align-items: center; justify-content: center; font-weight: 800; font-size: 0.7rem; flex-shrink: 0; }
    .u-name { font-weight: 700; color: #0f172a; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

    /* النوافذ المنبثقة */
    .modal-bg {
      position: fixed; inset: 0; background: rgba(15, 23, 42, 0.72);
      display: none; align-items: center; justify-content: center; z-index: 60; padding: 14px;
    }
    .modal-bg.open { display: flex; }
    .modal-card {
      background: #fff; width: 100%; max-width: 420px; max-height: 85vh; overflow-y: auto;
      border-radius: 14px; padding: 14px; box-shadow: 0 20px 40px rgba(0,0,0,0.35);
    }
    .modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; border-bottom: 1px solid #e2e8f0; padding-bottom: 6px; }
    .x-btn { border: none; background: #fee2e2; color: #b91c1c; width: 28px; height: 28px; border-radius: 6px; font-weight: 800; cursor: pointer; }

    /* شبكة المتجر مثل الصورة */
    .banners-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
    .banner-tile {
      border-radius: 8px; padding: 8px 4px; text-align: center; color: #fff;
      font-size: 0.68rem; font-weight: 800; cursor: pointer; border: 2px solid transparent;
      background: linear-gradient(135deg, #0f172a, #334155);
    }
    .banner-tile.selected { border-color: #0284c7; transform: scale(1.02); }
    .save-bar { margin-top: 10px; display: flex; justify-content: flex-end; }
    .save-btn { background: #0284c7; color: #fff; border: none; padding: 7px 18px; border-radius: 8px; font-weight: 800; cursor: pointer; }

    /* البروفايل */
    .p-cover { height: 115px; background: linear-gradient(135deg, #1e1b4b, #991b1b); border-radius: 10px; position: relative; margin-bottom: 34px; }
    .p-avatar {
      width: 66px; height: 66px; border-radius: 50%; background: #0f172a; color: #fff;
      border: 3px solid #fff; display: flex; align-items: center; justify-content: center;
      font-size: 1.5rem; font-weight: 800; position: absolute; bottom: -28px; right: 14px;
    }
    .p-menu-btn {
      width: 100%; text-align: right; background: #f8fafc; border: 1px solid #e2e8f0;
      padding: 8px 10px; border-radius: 8px; margin-bottom: 6px; font-weight: 700; font-size: 0.82rem; cursor: pointer;
    }

    .rank-list-item { display: flex; justify-content: space-between; padding: 7px 10px; background: #f8fafc; border-radius: 8px; margin-bottom: 6px; font-size: 0.82rem; font-weight: 700; }
    .field { width: 100%; padding: 8px; margin: 6px 0; border: 1px solid #cbd5e1; border-radius: 8px; }
    .btn-main { width: 100%; padding: 9px; border: none; border-radius: 8px; background: #0f766e; color: #fff; font-weight: 800; cursor: pointer; }
  </style>
</head>
<body>

  <div class="top-bar">
    <div class="room-pill">🏠 الغرفة العامة</div>
    <div>🪙 <span id="coinsVal">0</span> | 💎 <span id="gemsVal">0</span></div>
  </div>

  <div class="app-shell">
    <div class="left-dock">
      <button class="dock-btn" style="background:#334155" title="بروفايلي" onclick="openProfile(me)">👤</button>
      <button class="dock-btn" style="background:#0284c7" title="الرسائل الخاصة" onclick="openModal('pmModal')">✉️</button>
      <button class="dock-btn" style="background:#16a34a" title="المتصلين" onclick="toggleUsers()">👥</button>
      <button class="dock-btn" style="background:#eab308" title="المتجر" onclick="openShop()">🛒</button>
      <button class="dock-btn" style="background:#ec4899" title="التصنيف" onclick="openRanks()">🏆</button>
      <button class="dock-btn" style="background:#f97316" title="الذهب" onclick="openProfile(me)">💰</button>
      <button class="dock-btn" style="background:#dc2626" title="أدوات المالك" onclick="openOwner()">🛡️</button>
    </div>

    <div class="center-stage">
      <div class="messages-feed" id="feed"></div>
      <div class="topic-banner">
        <span>📢 الموضوع: مرحباً بكم في شات خليل — اضغط على المتجر لتغيير البنر</span>
        <button onclick="this.parentElement.style.display='none'" style="background:none;border:none;color:#fff;font-weight:800;cursor:pointer;">×</button>
      </div>
      <div class="composer">
        <button class="icon-action" onclick="sendMsg()">⚡</button>
        <button class="send-arrow" onclick="sendMsg()">➤</button>
        <input id="msgBox" type="text" placeholder="اكتب هنا..." onkeypress="if(event.key==='Enter') sendMsg()" />
      </div>
    </div>

    <aside class="right-users" id="usersCol">
      <div class="room-card">قصص الأصدقاء<br><small>الغرفة العامة</small></div>
      <div class="online-pill">متصل <span id="onlineNum">1</span></div>
      <div class="sec-bar" style="background:#dc2626">صاحب الشات</div>
      <div id="ownerList"></div>
      <div class="sec-bar" style="background:#16a34a">بوت</div>
      <div class="u-row"><div class="u-dot" style="background:#0f766e">🤖</div><div class="u-name">بوت المزاج</div></div>
      <div class="sec-bar" style="background:#334155">كبار الشخصيات</div>
      <div id="vipList"></div>
      <div class="sec-bar" style="background:#2563eb">مميز</div>
      <div id="memberList"></div>
    </aside>
  </div>

  <!-- دخول -->
  <div class="modal-bg open" id="loginModal">
    <div class="modal-card" style="max-width:340px;text-align:center;">
      <h3 style="margin-bottom:6px;">دخول شات خليل</h3>
      <input id="uName" class="field" type="text" placeholder="اكتب اسمك" />
      <input id="uPin" class="field" type="password" placeholder="كلمة سر المالك (khalil2026)" />
      <button class="btn-main" onclick="enterChat()">دخول</button>
    </div>
  </div>

  <!-- المتجر -->
  <div class="modal-bg" id="shopModal">
    <div class="modal-card">
      <div class="modal-head"><strong>🛒 متجر البنرات والرتب</strong><button class="x-btn" onclick="closeModal('shopModal')">×</button></div>
      <div class="banners-grid" id="bannersGrid"></div>
      <div class="save-bar"><button class="save-btn" onclick="saveSelectedBanner()">💾 حفظ</button></div>
    </div>
  </div>

  <!-- البروفايل -->
  <div class="modal-bg" id="profileModal">
    <div class="modal-card" id="profileBody"></div>
  </div>

  <!-- التصنيف -->
  <div class="modal-bg" id="ranksModal">
    <div class="modal-card">
      <div class="modal-head"><strong>🏆 الأكثر تفاعلاً (XP)</strong><button class="x-btn" onclick="closeModal('ranksModal')">×</button></div>
      <div id="ranksList"></div>
    </div>
  </div>

  <!-- رسائل خاصة -->
  <div class="modal-bg" id="pmModal">
    <div class="modal-card">
      <div class="modal-head"><strong>✉️ رسالة خاصة</strong><button class="x-btn" onclick="closeModal('pmModal')">×</button></div>
      <input id="pmTo" class="field" placeholder="اسم العضو" />
      <input id="pmText" class="field" placeholder="اكتب رسالتك الخاصة" />
      <button class="btn-main" onclick="sendPM()">إرسال</button>
    </div>
  </div>

  <!-- لوحة المالك -->
  <div class="modal-bg" id="ownerModal">
    <div class="modal-card">
      <div class="modal-head"><strong>🛡️ لوحة مالك الشات</strong><button class="x-btn" onclick="closeModal('ownerModal')">×</button></div>
      <input id="owTarget" class="field" placeholder="اسم العضو" />
      <input id="owCoins" class="field" type="number" placeholder="إضافة ذهب (مثال: 5000)" />
      <select id="owRank" class="field">
        <option value="">-- بدون تغيير رتبة --</option>
        <option value="صاحب الشات">صاحب الشات</option>
        <option value="كبار الشخصيات">كبار الشخصيات</option>
        <option value="مميز">مميز</option>
      </select>
      <button class="btn-main" onclick="applyOwner()">تطبيق</button>
    </div>
  </div>

  <script>
    firebase.initializeApp({ databaseURL: "https://khalil-general-room-ad3be-default-rtdb.firebaseio.com/" });
    const db = firebase.database();

    const BANNERS = [
      { id: 'b1', name: 'كبار الشخصيات', price: 100, bg: 'linear-gradient(135deg,#0f172a,#b45309)', style: 'dark-gold' },
      { id: 'b2', name: 'صاحب الشات', price: 300, bg: 'linear-gradient(135deg,#7f1d1d,#000)', style: 'dark-gold' },
      { id: 'b3', name: 'مميز', price: 50, bg: 'linear-gradient(135deg,#0369a1,#0f766e)', style: '' },
      { id: 'b4', name: 'اساطير الشات', price: 1000, bg: 'linear-gradient(135deg,#6d28d9,#db2777)', style: 'dark-gold' },
      { id: 'b5', name: 'ملوك الشات', price: 2000, bg: 'linear-gradient(135deg,#111827,#eab308)', style: 'dark-gold' },
      { id: 'b6', name: 'سفير', price: 20, bg: 'linear-gradient(135deg,#334155,#64748b)', style: '' }
    ];

    let me = null, usersMap = {}, selectedBanner = null;

    function enterChat() {
      const name = document.getElementById('uName').value.trim();
      if (!name) return alert('اكتب اسمك');
      const isOwner = document.getElementById('uPin').value.trim() === 'khalil2026';
      const id = name.replace(/[.#$/[\]]/g, '_');

      db.ref('users/' + id).once('value').then(snap => {
        me = snap.exists() ? snap.val() : {
          id, name, isOwner, rank: isOwner ? 'صاحب الشات' : 'مميز',
          coins: isOwner ? 999999 : 500, gems: isOwner ? 50000 : 20, xp: 0, likes: 0, bubbleStyle: isOwner ? 'dark-gold' : ''
        };
        if (isOwner) { me.isOwner = true; me.rank = 'صاحب الشات'; }
        db.ref('users/' + id).set(me);
        closeModal('loginModal');
        syncWallet();
        startListeners();
      });
    }

    function syncWallet() {
      if (!me) return;
      document.getElementById('coinsVal').textContent = me.coins || 0;
      document.getElementById('gemsVal').textContent = me.gems || 0;
    }

    function sendMsg() {
      const box = document.getElementById('msgBox');
      const text = box.value.trim();
      if (!text || !me) return;
      db.ref('messages').push({
        id: me.id, name: me.name, rank: me.rank, isOwner: !!me.isOwner,
        bubbleStyle: me.bubbleStyle || '', text,
        time: new Date().toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' })
      });
      me.xp = (me.xp || 0) + 10;
      me.coins = (me.coins || 0) + 5;
      db.ref('users/' + me.id).update({ xp: me.xp, coins: me.coins });
      syncWallet();
      box.value = '';
    }

    function startListeners() {
      db.ref('messages').limitToLast(35).on('child_added', snap => {
        const m = snap.val();
        const feed = document.getElementById('feed');
        const row = document.createElement('div');
        row.className = 'msg-row';
        row.innerHTML = `
          <div class="msg-avatar" onclick="openProfileById('${m.id}')">${(m.name || 'م')[0]}</div>
          <div class="msg-bubble ${m.bubbleStyle || (m.isOwner ? 'dark-gold' : '')}">
            <div class="msg-meta">
              <span class="msg-rank">${m.rank || 'مميز'}</span>
              <span style="cursor:pointer" onclick="openProfileById('${m.id}')">${m.name}</span>
              <span style="opacity:.7;margin-right:auto">${m.time || ''}</span>
            </div>
            <div class="msg-text">${esc(m.text)}</div>
          </div>`;
        feed.appendChild(row);
        feed.scrollTop = feed.scrollHeight;
      });

      db.ref('users').on('value', snap => {
        usersMap = snap.val() || {};
        if (me && usersMap[me.id]) { me = usersMap[me.id]; syncWallet(); }
        const users = Object.values(usersMap);
        document.getElementById('onlineNum').textContent = users.length;
        const ownerList = document.getElementById('ownerList'), vipList = document.getElementById('vipList'), memberList = document.getElementById('memberList');
        ownerList.innerHTML = vipList.innerHTML = memberList.innerHTML = '';
        users.forEach(u => {
          const item = `<div class="u-row" onclick="openProfileById('${u.id}')"><div class="u-dot">${u.name[0]}</div><div class="u-name">${u.name}</div></div>`;
          if (u.isOwner) ownerList.innerHTML += item;
          else if (u.rank === 'كبار الشخصيات') vipList.innerHTML += item;
          else memberList.innerHTML += item;
        });
      });

      db.ref('pm/' + me.id).limitToLast(1).on('child_added', snap => {
        const pm = snap.val();
        if (pm && pm.from !== me.id) alert(`رسالة خاصة من ${pm.from}: ${pm.text}`);
      });
    }

    function openShop() {
      const grid = document.getElementById('bannersGrid');
      grid.innerHTML = '';
      BANNERS.forEach(b => {
        const tile = document.createElement('div');
        tile.className = 'banner-tile';
        tile.style.background = b.bg;
        tile.innerHTML = `<div>★ ${b.name}</div><div style="margin-top:4px;">🪙 ${b.price}</div>`;
        tile.onclick = () => {
          selectedBanner = b;
          document.querySelectorAll('.banner-tile').forEach(el => el.classList.remove('selected'));
          tile.classList.add('selected');
        };
        grid.appendChild(tile);
      });
      openModal('shopModal');
    }

    function saveSelectedBanner() {
      if (!selectedBanner || !me) return;
      if ((me.coins || 0) < selectedBanner.price) return alert('ذهبك غير كافٍ');
      me.coins -= selectedBanner.price;
      me.rank = selectedBanner.name;
      me.bubbleStyle = selectedBanner.style;
      db.ref('users/' + me.id).update({ coins: me.coins, rank: me.rank, bubbleStyle: me.bubbleStyle });
      syncWallet();
      alert('تم حفظ البنر والرتبة');
      closeModal('shopModal');
    }

    function openProfileById(id) { if (usersMap[id]) openProfile(usersMap[id]); }
    function openProfile(u) {
      if (!u) return;
      document.getElementById('profileBody').innerHTML = `
        <div class="modal-head"><strong>👤 ${u.name}</strong><button class="x-btn" onclick="closeModal('profileModal')">×</button></div>
        <div class="p-cover"><div class="p-avatar">${u.name[0]}</div></div>
        <div style="font-weight:800;">${u.name} <small style="color:#0f766e">(${u.rank})</small></div>
        <div style="font-size:0.8rem;color:#475569;margin:6px 0 10px;">🪙 ${u.coins || 0} | ⚡ ${u.xp || 0} | 👍 ${u.likes || 0}</div>
        ${u.id !== me.id ? `<button class="p-menu-btn" onclick="sendLike('${u.id}')">👍 إعجاب بالملف</button>` : ''}
        <button class="p-menu-btn" onclick="closeModal('profileModal');openShop();">🛒 تغيير البنر / الرتبة</button>
      `;
      openModal('profileModal');
    }

    function sendLike(id) {
      const target = usersMap[id];
      if (!target) return;
      db.ref('users/' + id).update({ likes: (target.likes || 0) + 1 });
      alert('تم إرسال إعجاب');
    }

    function openRanks() {
      const list = document.getElementById('ranksList');
      const top = Object.values(usersMap).sort((a, b) => (b.xp || 0) - (a.xp || 0)).slice(0, 10);
      list.innerHTML = top.map((u, i) => `<div class="rank-list-item"><span>#${i + 1} ${u.name}</span><span>⚡ ${u.xp || 0}</span></div>`).join('');
      openModal('ranksModal');
    }

    function sendPM() {
      const to = document.getElementById('pmTo').value.trim().replace(/[.#$/[\]]/g, '_');
      const text = document.getElementById('pmText').value.trim();
      if (!to || !text) return;
      db.ref('pm/' + to).push({ from: me.name, text });
      alert('تم إرسال الرسالة الخاصة');
      closeModal('pmModal');
    }

    function openOwner() {
      if (!me || !me.isOwner) return alert('هذه اللوحة لصاحب الشات فقط');
      openModal('ownerModal');
    }

    function applyOwner() {
      const id = document.getElementById('owTarget').value.trim().replace(/[.#$/[\]]/g, '_');
      const addCoins = parseInt(document.getElementById('owCoins').value || '0', 10);
      const rank = document.getElementById('owRank').value;
      if (!usersMap[id]) return alert('العضو غير موجود');
      const upd = {};
      if (addCoins) upd.coins = (usersMap[id].coins || 0) + addCoins;
      if (rank) { upd.rank = rank; upd.isOwner = rank === 'صاحب الشات'; }
      db.ref('users/' + id).update(upd);
      alert('تم التحديث');
      closeModal('ownerModal');
    }

    function openModal(id) { document.getElementById(id).classList.add('open'); }
    function closeModal(id) { document.getElementById(id).classList.remove('open'); }
    function toggleUsers() { const c = document.getElementById('usersCol'); c.style.display = c.style.display === 'none' ? 'flex' : 'none'; }
    function esc(s) { return s.replace(/[&<>"']/g, c => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[c])); }
  </script>
</body>
</html>
