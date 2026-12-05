<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>دردشة للجميع - العملات والهدايا والرتب</title>
  <style>
    :root {
      --bg-main: #0d0f14;
      --bg-card: #161922;
      --bg-soft: #1f2430;
      --gold: #f5b942;
      --gold-soft: rgba(245, 185, 66, 0.14);
      --text: #f3f5f8;
      --muted: #9aa3b2;
      --border: rgba(255, 255, 255, 0.08);
      --accent: #3b82f6;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: var(--bg-main);
      color: var(--text);
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: 12px;
    }

    .app {
      width: 100%;
      max-width: 820px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 18px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }

    .header {
      background: linear-gradient(135deg, #171b26, #11141c);
      padding: 16px 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand h1 {
      font-size: 1.15rem;
      color: var(--gold);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .brand p {
      font-size: 0.8rem;
      color: var(--muted);
      margin-top: 3px;
    }

    .stats-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .pill {
      background: var(--bg-soft);
      border: 1px solid var(--border);
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 0.82rem;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .pill.gold {
      border-color: rgba(245, 185, 66, 0.35);
      color: var(--gold);
      background: var(--gold-soft);
      font-weight: 600;
    }

    .profile-strip {
      background: #12151d;
      padding: 12px 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .user-box {
      display: flex;
      align-items: center;
      gap: 10px;
      flex: 1;
      min-width: 220px;
    }

    .avatar {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: var(--gold-soft);
      border: 2px solid var(--gold);
      display: grid;
      place-items: center;
      font-size: 1.25rem;
      flex-shrink: 0;
    }

    .name-input {
      background: var(--bg-soft);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 7px 11px;
      border-radius: 10px;
      font-size: 0.9rem;
      width: 170px;
      outline: none;
    }

    .name-input:focus {
      border-color: var(--gold);
    }

    .rank-badge {
      display: inline-block;
      padding: 2px 9px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      margin-right: 6px;
      background: var(--gold-soft);
      color: var(--gold);
      border: 1px solid rgba(245, 185, 66, 0.35);
    }

    .xp-box {
      flex: 1;
      min-width: 210px;
    }

    .xp-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.76rem;
      color: var(--muted);
      margin-bottom: 5px;
    }

    .progress-track {
      width: 100%;
      height: 8px;
      background: var(--bg-soft);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--gold), #ffdf8e);
      transition: width 0.35s ease;
    }

    .chat-box {
      height: 410px;
      overflow-y: auto;
      padding: 16px 18px;
      display: flex;
      flex-direction: column;
      gap: 11px;
      background: #0f1219;
    }

    .msg {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 13px;
      animation: fadeIn 0.2s ease;
    }

    .msg.gift-msg {
      background: linear-gradient(135deg, rgba(245, 185, 66, 0.14), rgba(22, 25, 34, 0.95));
      border-color: rgba(245, 185, 66, 0.45);
    }

    .msg.bot-msg {
      border-color: rgba(59, 130, 246, 0.35);
      background: rgba(59, 130, 246, 0.08);
    }

    .msg-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 5px;
      font-size: 0.82rem;
    }

    .sender-wrap {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
    }

    .sender-name {
      font-weight: 700;
      color: var(--text);
    }

    .lvl-tag {
      font-size: 0.72rem;
      padding: 1px 7px;
      border-radius: 6px;
      background: var(--bg-soft);
      color: var(--muted);
    }

    .msg-time {
      font-size: 0.72rem;
      color: var(--muted);
    }

    .msg-body {
      font-size: 0.93rem;
      line-height: 1.55;
      word-break: break-word;
    }

    .gifts-bar {
      padding: 10px 18px;
      background: #131720;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .gifts-list {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
    }

    .btn {
      border: 1px solid var(--border);
      background: var(--bg-soft);
      color: var(--text);
      padding: 7px 12px;
      border-radius: 10px;
      font-size: 0.82rem;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.2s ease, border-color 0.2s ease;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .btn:hover {
      transform: translateY(-1px);
      border-color: rgba(255, 255, 255, 0.22);
    }

    .btn.gold {
      background: var(--gold-soft);
      border-color: rgba(245, 185, 66, 0.45);
      color: var(--gold);
      font-weight: 600;
    }

    .btn.primary {
      background: var(--gold);
      color: #111318;
      border: none;
      font-weight: 700;
    }

    .composer {
      padding: 13px 18px 16px;
      background: var(--bg-card);
      border-top: 1px solid var(--border);
      display: flex;
      gap: 9px;
    }

    .msg-input {
      flex: 1;
      background: var(--bg-soft);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 13px;
      border-radius: 12px;
      font-size: 0.94rem;
      outline: none;
    }

    .msg-input:focus {
      border-color: var(--gold);
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: #1e2433;
      color: var(--gold);
      border: 1px solid rgba(245, 185, 66, 0.45);
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 0.85rem;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
      z-index: 99;
    }

    .toast.show {
      opacity: 1;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 560px) {
      .chat-box { height: 340px; }
      .name-input { width: 100%; }
    }
  </style>
</head>
<body>
  <div class="app">
    <header class="header">
      <div class="brand">
        <h1>💬 دردشة للجميع</h1>
        <p id="connStatus">جاري الاتصال بالغرفة المباشرة...</p>
      </div>
      <div class="stats-bar">
        <div class="pill gold">🪙 العملات: <span id="coinsCount">0</span></div>
        <div class="pill">⭐ الخبرة: <span id="xpCount">0</span> XP</div>
        <div class="pill">🏆 المستوى: <span id="levelCount">1</span></div>
      </div>
    </header>

    <section class="profile-strip">
      <div class="user-box">
        <div class="avatar" id="userAvatar">🌱</div>
        <div>
          <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
            <input
              type="text"
              id="usernameInput"
              class="name-input"
              maxlength="24"
              placeholder="اكتب اسمك..."
            />
            <span class="rank-badge" id="rankBadge">عضو جديد</span>
          </div>
        </div>
      </div>

      <div class="xp-box">
        <div class="xp-labels">
          <span id="nextRankHint">الرتبة القادمة: نشيط (المستوى 2)</span>
          <span id="xpProgressText">0 / 100 XP</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" id="xpProgressBar"></div>
        </div>
      </div>
    </section>

    <main class="chat-box" id="chatBox"></main>

    <section class="gifts-bar">
      <div class="gifts-list">
        <button class="btn gold" onclick="sendGift('🌹 وردة ذهبية', 25, 20)">🌹 وردة (25)</button>
        <button class="btn gold" onclick="sendGift('💎 جوهرة ملكية', 60, 45)">💎 جوهرة (60)</button>
        <button class="btn gold" onclick="sendGift('👑 تاج VIP', 120, 90)">👑 تاج (120)</button>
        <button class="btn" onclick="claimDailyReward()">🎁 مكافأة (+50)</button>
      </div>
      <button class="btn" onclick="resetDemoData()" title="إعادة ضبط بياناتك المحلية">🔄 ضبط</button>
    </section>

    <form class="composer" id="chatForm">
      <input
        type="text"
        id="messageInput"
        class="msg-input"
        maxlength="300"
        placeholder="اكتب رسالتك هنا... (+10 عملات و +15 XP لكل رسالة)"
        autocomplete="off"
        required
      />
      <button type="submit" class="btn primary">إرسال</button>
    </form>
  </div>

  <div class="toast" id="toast"></div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getDatabase,
      ref,
      push,
      onValue,
      query,
      limitToLast
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

    const firebaseConfig = {
      apiKey: "AIzaSyAhsKGuySA1_i8FKnueKVm-QlYBp2_ySMw",
      authDomain: "khalil-general-room-ad3be.firebaseapp.com",
      databaseURL: "https://khalil-general-room-ad3be-default-rtdb.firebaseio.com",
      projectId: "khalil-general-room-ad3be",
      storageBucket: "khalil-general-room-ad3be.firebasestorage.app",
      messagingSenderId: "653815231022",
      appId: "1:653815231022:web:212789bab4cad3d1de25bf",
      measurementId: "G-5P26K9MP77"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);
    const messagesRef = ref(db, "public_chat/messages");
    document.getElementById("connStatus").textContent = "🟢 متصل بالدردشة الحية للجميع";

    const LOCAL_USER_KEY = "khalil_chat_user_v1";

    const RANKS = [
      { minLevel: 1, title: "عضو جديد", icon: "🌱" },
      { minLevel: 2, title: "نشيط", icon: "⚡" },
      { minLevel: 4, title: "مميز", icon: "🌟" },
      { minLevel: 7, title: "نجم الدردشة", icon: "🔥" },
      { minLevel: 10, title: "VIP ملكي", icon: "👑" }
    ];

    const defaultUser = {
      username: "خليل",
      coins: 150,
      xp: 0,
      lastClaim: 0
    };

    function getTimeNow() {
      return new Date().toLocaleTimeString("ar-EG", {
        hour: "2-digit",
        minute: "2-digit"
      });
    }

    function loadUser() {
      try {
        const raw = localStorage.getItem(LOCAL_USER_KEY);
        return raw ? { ...structuredClone(defaultUser), ...JSON.parse(raw) } : structuredClone(defaultUser);
      } catch {
        return structuredClone(defaultUser);
      }
    }

    function saveUser() {
      localStorage.setItem(LOCAL_USER_KEY, JSON.stringify(user));
    }

    let user = loadUser();

    function showToast(text) {
      const toast = document.getElementById("toast");
      toast.textContent = text;
      toast.classList.add("show");
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => toast.classList.remove("show"), 2400);
    }

    function calculateLevel(xp) {
      return Math.floor(Math.max(0, xp) / 100) + 1;
    }

    function getRankByLevel(level) {
      let current = RANKS[0];
      for (const r of RANKS) {
        if (level >= r.minLevel) current = r;
      }
      return current;
    }

    function getNextRankInfo(level) {
      const next = RANKS.find((r) => r.minLevel > level);
      if (!next) return "وصلت لأعلى رتبة حالية 👑";
      return `الرتبة القادمة: ${next.title} (المستوى ${next.minLevel})`;
    }

    function renderStats() {
      const level = calculateLevel(user.xp);
      const rank = getRankByLevel(level);
      const xpInLevel = user.xp - (level - 1) * 100;
      const percent = Math.min(100, Math.max(0, xpInLevel));

      document.getElementById("coinsCount").textContent = user.coins;
      document.getElementById("xpCount").textContent = user.xp;
      document.getElementById("levelCount").textContent = level;
      document.getElementById("usernameInput").value = user.username;
      document.getElementById("rankBadge").textContent = `${rank.icon} ${rank.title}`;
      document.getElementById("userAvatar").textContent = rank.icon;
      document.getElementById("nextRankHint").textContent = getNextRankInfo(level);
      document.getElementById("xpProgressText").textContent = `${xpInLevel} / 100 XP`;
      document.getElementById("xpProgressBar").style.width = `${percent}%`;
    }

    function escapeHtml(str) {
      const div = document.createElement("div");
      div.textContent = str ?? "";
      return div.innerHTML;
    }

    function renderMessages(list) {
      const chatBox = document.getElementById("chatBox");
      if (!list.length) {
        chatBox.innerHTML = `<div class="msg bot-msg"><div class="msg-body">مرحباً بك في «دردشة للجميع»! أرسل أول رسالة ليراها الجميع.</div></div>`;
        return;
      }

      chatBox.innerHTML = list
        .map((m) => {
          const extraClass = m.isGift ? "gift-msg" : m.isBot ? "bot-msg" : "";
          return `
            <article class="msg ${extraClass}">
              <div class="msg-head">
                <div class="sender-wrap">
                  <span class="sender-name">${escapeHtml(m.sender)}</span>
                  <span class="rank-badge">${escapeHtml(m.rank)}</span>
                  <span class="lvl-tag">Lv.${escapeHtml(m.level)}</span>
                </div>
                <span class="msg-time">${escapeHtml(m.time)}</span>
              </div>
              <div class="msg-body">${escapeHtml(m.text)}</div>
            </article>
          `;
        })
        .join("");

      chatBox.scrollTop = chatBox.scrollHeight;
    }

    async function publishMessage(payload) {
      await push(messagesRef, {
        ...payload,
        time: getTimeNow(),
        createdAt: Date.now()
      });
    }

    async function grantXpAndCheckLevelUp(xpGain) {
      const oldLevel = calculateLevel(user.xp);
      user.xp += xpGain;
      const newLevel = calculateLevel(user.xp);

      if (newLevel > oldLevel) {
        const newRank = getRankByLevel(newLevel);
        user.coins += 30;
        await publishMessage({
          sender: "بوت الدردشة",
          rank: "ترقية",
          level: newLevel,
          isBot: true,
          isGift: false,
          text: `🎉 مبروك لـ ${user.username}! ارتقيت إلى المستوى ${newLevel} برتبة «${newRank.title}» وحصلت على +30 عملة إضافية.`
        });
        showToast(`🎉 مستوى جديد ${newLevel} - رتبة ${newRank.title}!`);
      }
    }

    window.sendGift = async function (giftName, cost, xpReward) {
      if (user.coins < cost) {
        showToast(`رصيدك غير كافٍ لإرسال ${giftName} (تحتاج ${cost} عملة)`);
        return;
      }

      const level = calculateLevel(user.xp);
      const rank = getRankByLevel(level);

      user.coins -= cost;
      await publishMessage({
        sender: user.username || "زائر",
        rank: rank.title,
        level,
        isBot: false,
        isGift: true,
        text: `أرسل هدية ${giftName} إلى جميع أعضاء الغرفة!`
      });

      await grantXpAndCheckLevelUp(xpReward);
      saveUser();
      renderStats();
      showToast(`تم إرسال ${giftName} (+${xpReward} XP)`);
    };

    window.claimDailyReward = async function () {
      const now = Date.now();
      const cooldownMs = 60 * 1000;
      if (now - user.lastClaim < cooldownMs) {
        const leftSec = Math.ceil((cooldownMs - (now - user.lastClaim)) / 1000);
        showToast(`انتظر ${leftSec} ثانية قبل طلب المكافأة التالية`);
        return;
      }

      user.lastClaim = now;
      user.coins += 50;
      await grantXpAndCheckLevelUp(20);
      saveUser();
      renderStats();
      showToast("🎁 حصلت على +50 عملة و +20 XP!");
    };

    window.resetDemoData = function () {
      user = structuredClone(defaultUser);
      saveUser();
      renderStats();
      showToast("تمت إعادة ضبط بياناتك المحلية");
    };

    document.getElementById("usernameInput").addEventListener("change", (e) => {
      const cleanName = e.target.value.trim();
      user.username = cleanName || "زائر";
      saveUser();
      renderStats();
      showToast("تم حفظ اسمك");
    });

    document.getElementById("chatForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const input = document.getElementById("messageInput");
      const text = input.value.trim();
      if (!text) return;

      const level = calculateLevel(user.xp);
      const rank = getRankByLevel(level);

      await publishMessage({
        sender: user.username || "زائر",
        rank: rank.title,
        level,
        isBot: false,
        isGift: false,
        text
      });

      user.coins += 10;
      await grantXpAndCheckLevelUp(15);

      input.value = "";
      saveUser();
      renderStats();
    });

    const q = query(messagesRef, limitToLast(80));
    onValue(q, (snapshot) => {
      const val = snapshot.val();
      const list = val ? Object.values(val) : [];
      renderMessages(list);
    });

    renderStats();
  </script>
</body>
</html>
