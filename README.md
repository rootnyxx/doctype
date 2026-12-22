<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>StreakTracker</title>
  <style>
    :root {
      --bg: #121214;
      --surface: #1c1c20;
      --surface-alt: #24242a;
      --text: #ffffff;
      --muted: #9e9ea7;
      --orange: #ff6d00;
      --green: #4caf50;
      --red: #ff5252;
      --yellow: #ffb300;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: 16px;
    }

    .app {
      width: 100%;
      max-width: 440px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .header-card {
      background: var(--surface-alt);
      border-radius: 20px;
      padding: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .streak-label {
      color: var(--muted);
      font-size: 13px;
      margin-bottom: 4px;
    }

    .streak-value {
      font-size: 36px;
      font-weight: 800;
      color: var(--orange);
      display: flex;
      align-items: baseline;
      gap: 8px;
    }

    .streak-value.zero {
      color: var(--muted);
    }

    .streak-unit {
      font-size: 16px;
      font-weight: 500;
      color: #d0d0d6;
    }

    .stats {
      text-align: right;
      font-size: 13px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .stats .green { color: var(--green); }
    .stats .red { color: var(--red); }

    .month-nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0 4px;
    }

    .month-nav button {
      background: var(--surface);
      border: none;
      color: var(--text);
      width: 40px;
      height: 40px;
      border-radius: 12px;
      font-size: 20px;
      cursor: pointer;
    }

    .month-title {
      font-size: 19px;
      font-weight: 600;
      text-transform: capitalize;
    }

    .weekdays, .grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 6px;
    }

    .weekday {
      text-align: center;
      font-size: 12px;
      color: var(--muted);
      font-weight: 600;
      padding-bottom: 4px;
    }

    .day {
      aspect-ratio: 0.85;
      background: var(--surface);
      border-radius: 12px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      cursor: pointer;
      border: 1.5px solid transparent;
      user-select: none;
      transition: transform 0.1s ease;
    }

    .day:active {
      transform: scale(0.95);
    }

    .day.empty {
      background: transparent;
      cursor: default;
    }

    .day.today {
      border-color: #ffffff;
    }

    .day.protected { background: rgba(76, 175, 80, 0.2); }
    .day.unprotected { background: rgba(255, 82, 82, 0.2); }
    .day.both { background: rgba(255, 179, 0, 0.2); }

    .day-num {
      font-size: 14px;
      font-weight: 500;
    }

    .day.today .day-num {
      font-weight: 800;
    }

    .flame {
      font-size: 13px;
      line-height: 1;
    }

    .dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
    }

    .dot.protected { background: var(--green); }
    .dot.unprotected { background: var(--red); }
    .dot.both { background: var(--yellow); }

    .legend {
      display: flex;
      justify-content: space-evenly;
      padding: 8px 0;
      font-size: 12px;
      color: #cfcfd6;
    }

    .legend-item {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.7);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: var(--surface-alt);
      border-radius: 20px;
      padding: 20px;
      width: 100%;
      max-width: 340px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .modal h2 {
      font-size: 18px;
      margin-bottom: 4px;
    }

    .btn {
      width: 100%;
      padding: 12px;
      border-radius: 12px;
      border: none;
      font-size: 15px;
      font-weight: 700;
      color: #ffffff;
      cursor: pointer;
    }

    .btn.protected { background: var(--green); }
    .btn.unprotected { background: var(--red); }
    .btn.both { background: var(--yellow); color: #121214; }
    .btn.delete {
      background: transparent;
      border: 1px solid var(--red);
      color: var(--red);
    }
    .btn.cancel {
      background: transparent;
      color: var(--muted);
      font-weight: 500;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="header-card">
      <div>
        <div class="streak-label">Aktuelle Serie</div>
        <div id="streakValue" class="streak-value zero">
          <span>0</span>
          <span class="streak-unit">Tage</span>
        </div>
      </div>
      <div class="stats">
        <div class="green" id="protectedCount">🟢 0 Geschützt</div>
        <div class="red" id="unprotectedCount">🔴 0 Ungeschützt</div>
      </div>
    </div>

    <div class="month-nav">
      <button id="prevMonth" aria-label="Vorheriger Monat">&lt;</button>
      <div id="monthTitle" class="month-title"></div>
      <button id="nextMonth" aria-label="Nächster Monat">&gt;</button>
    </div>

    <div>
      <div class="weekdays">
        <div class="weekday">Mo</div>
        <div class="weekday">Di</div>
        <div class="weekday">Mi</div>
        <div class="weekday">Do</div>
        <div class="weekday">Fr</div>
        <div class="weekday">Sa</div>
        <div class="weekday">So</div>
      </div>
      <div id="calendarGrid" class="grid"></div>
    </div>

    <div class="legend">
      <div class="legend-item"><span class="dot protected"></span> Geschützt</div>
      <div class="legend-item"><span class="dot unprotected"></span> Ungeschützt</div>
      <div class="legend-item"><span class="dot both"></span> Beides</div>
    </div>
  </div>

  <div id="modalBackdrop" class="modal-backdrop">
    <div class="modal">
      <h2 id="modalTitle">Eintrag</h2>
      <button class="btn protected" data-status="protected">🔥 Geschützt</button>
      <button class="btn unprotected" data-status="unprotected">🔥 Ungeschützt</button>
      <button class="btn both" data-status="both">🔥 Beides</button>
      <button id="deleteBtn" class="btn delete" style="display:none;">Eintrag löschen</button>
      <button id="cancelBtn" class="btn cancel">Abbrechen</button>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "streak_tracker_entries_v1";
    let entries = loadEntries();
    let currentDate = new Date();
    currentDate.setDate(1);
    let selectedKey = null;

    const streakValueEl = document.getElementById("streakValue");
    const protectedCountEl = document.getElementById("protectedCount");
    const unprotectedCountEl = document.getElementById("unprotectedCount");
    const monthTitleEl = document.getElementById("monthTitle");
    const calendarGridEl = document.getElementById("calendarGrid");
    const modalBackdrop = document.getElementById("modalBackdrop");
    const modalTitle = document.getElementById("modalTitle");
    const deleteBtn = document.getElementById("deleteBtn");

    function loadEntries() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || {};
      } catch {
        return {};
      }
    }

    function saveEntries() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
    }

    function formatKey(date) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, "0");
      const d = String(date.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }

    function calculateStreak() {
      const keys = Object.keys(entries);
      if (keys.length === 0) return 0;

      const check = new Date();
      check.setHours(0, 0, 0, 0);

      if (!entries[formatKey(check)]) {
        check.setDate(check.getDate() - 1);
        if (!entries[formatKey(check)]) return 0;
      }

      let count = 0;
      while (entries[formatKey(check)]) {
        count++;
        check.setDate(check.getDate() - 1);
      }
      return count;
    }

    function render() {
      // Streak & Stats
      const streak = calculateStreak();
      streakValueEl.className = streak > 0 ? "streak-value" : "streak-value zero";
      streakValueEl.innerHTML = `<span>${streak > 0 ? "🔥 " + streak : "0"}</span><span class="streak-unit">${streak === 1 ? "Tag" : "Tage"}</span>`;

      const values = Object.values(entries);
      const pCount = values.filter(v => v === "protected").length;
      const uCount = values.filter(v => v === "unprotected").length;
      protectedCountEl.textContent = `🟢 ${pCount} Geschützt`;
      unprotectedCountEl.textContent = `🔴 ${uCount} Ungeschützt`;

      // Month title
      monthTitleEl.textContent = currentDate.toLocaleDateString("de-DE", {
        month: "long",
        year: "numeric"
      });

      // Calendar Grid
      calendarGridEl.innerHTML = "";
      const year = currentDate.getFullYear();
      const month = currentDate.getMonth();
      const firstDay = new Date(year, month, 1);
      const leadingEmpty = (firstDay.getDay() + 6) % 7; // Montag = 0
      const daysInMonth = new Date(year, month + 1, 0).getDate();
      const todayKey = formatKey(new Date());

      for (let i = 0; i < leadingEmpty; i++) {
        const empty = document.createElement("div");
        empty.className = "day empty";
        calendarGridEl.appendChild(empty);
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const cellDate = new Date(year, month, day);
        const key = formatKey(cellDate);
        const status = entries[key];

        const cell = document.createElement("div");
        cell.className = "day";
        if (status) cell.classList.add(status);
        if (key === todayKey) cell.classList.add("today");

        cell.innerHTML = `
          <div class="day-num">${day}</div>
          ${status ? `<div class="flame">🔥</div><div class="dot ${status}"></div>` : `<div style="height:21px;"></div>`}
        `;

        cell.addEventListener("click", () => openModal(key, cellDate));
        calendarGridEl.appendChild(cell);
      }
    }

    function openModal(key, dateObj) {
      selectedKey = key;
      modalTitle.textContent = `Eintrag für ${dateObj.toLocaleDateString("de-DE")}`;
      deleteBtn.style.display = entries[key] ? "block" : "none";
      modalBackdrop.classList.add("open");
    }

    function closeModal() {
      modalBackdrop.classList.remove("open");
      selectedKey = null;
    }

    document.getElementById("prevMonth").addEventListener("click", () => {
      currentDate.setMonth(currentDate.getMonth() - 1);
      render();
    });

    document.getElementById("nextMonth").addEventListener("click", () => {
      currentDate.setMonth(currentDate.getMonth() + 1);
      render();
    });

    document.querySelectorAll("[data-status]").forEach(btn => {
      btn.addEventListener("click", () => {
        if (!selectedKey) return;
        entries[selectedKey] = btn.getAttribute("data-status");
        saveEntries();
        render();
        closeModal();
      });
    });

    deleteBtn.addEventListener("click", () => {
      if (!selectedKey) return;
      delete entries[selectedKey];
      saveEntries();
      render();
      closeModal();
    });

    document.getElementById("cancelBtn").addEventListener("click", closeModal);
    modalBackdrop.addEventListener("click", (e) => {
      if (e.target === modalBackdrop) closeModal();
    });

    render();
  </script>
</body>
</html>
