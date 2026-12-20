<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>iOS Backup &amp; Sync</title>
  <style>
    * { box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
    body {
      margin: 0;
      min-height: 100vh;
      background: #090d10;
      color: #9be7b4;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .box {
      width: 100%;
      max-width: 720px;
      background: #0e151a;
      border: 1px solid #1f313b;
      border-radius: 10px;
      padding: 20px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
    }
    .top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 13px;
      color: #7c98a6;
      margin-bottom: 12px;
    }
    .log {
      height: 260px;
      overflow: hidden;
      background: #070b0e;
      border: 1px solid #18262e;
      border-radius: 6px;
      padding: 12px;
      font-size: 13px;
      line-height: 1.45;
      white-space: pre-wrap;
    }
    .progress-wrap {
      margin-top: 16px;
    }
    .label-row {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      font-size: 14px;
      margin-bottom: 8px;
    }
    .bar-bg {
      width: 100%;
      height: 16px;
      background: #142027;
      border-radius: 999px;
      overflow: hidden;
    }
    .bar-fill {
      height: 100%;
      width: 0%;
      background: #38d97b;
      transition: width 0.12s linear;
    }
    .reveal {
      display: none;
      margin-top: 18px;
      padding: 14px;
      border-radius: 8px;
      background: #13261d;
      border: 1px solid #2c6b49;
      color: #d8ffe8;
      font-size: 15px;
    }
    .reveal-btn {
      display: none;
      margin-top: 14px;
      width: 100%;
      padding: 11px 14px;
      border: 1px solid #38d97b;
      border-radius: 8px;
      background: #12291e;
      color: #d8ffe8;
      font-size: 14px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="box">
    <div class="top">
      <span>IPHONE 13 // DATENDOWNLOAD AKTIV</span>
      <span id="clock">00:00:00</span>
    </div>
    <div class="log" id="log"></div>
    <div class="progress-wrap">
      <div class="label-row">
        <span id="status">Lädt Daten vom iPhone 13...</span>
        <span id="pct">0%</span>
      </div>
      <div class="bar-bg">
        <div class="bar-fill" id="bar"></div>
      </div>
    </div>
    <button class="reveal-btn" id="revealBtn" type="button">Auflösung anzeigen</button>
    <div class="reveal" id="reveal">
      <strong>Entwarnung – nur ein Prank!</strong> Es wurden weder Daten vom iPhone 13 noch von Jette geladen oder ausgelesen.
    </div>
  </div>

  <script>
    const logEl = document.getElementById("log");
    const barEl = document.getElementById("bar");
    const pctEl = document.getElementById("pct");
    const statusEl = document.getElementById("status");
    const revealBtn = document.getElementById("revealBtn");
    const revealEl = document.getElementById("reveal");
    const clockEl = document.getElementById("clock");

    let progress = 1;
    const hexChars = "0123456789ABCDEF";
    const fakePhone = "+49 17" + Math.floor(10000000 + Math.random() * 90000000);

    const targets = [
      "iPhone 13",
      fakePhone,
      "Jette",
      "iCloud-Snapshot",
      "WhatsApp-Archiv"
    ];

    function randHex(len) {
      let out = "";
      for (let i = 0; i < len; i++) {
        out += hexChars[Math.floor(Math.random() * hexChars.length)];
      }
      return out;
    }

    function updateClock() {
      clockEl.textContent = new Date().toTimeString().slice(0, 8);
    }
    updateClock();
    setInterval(updateClock, 1000);

    let step = 0;
    const logTimer = setInterval(() => {
      const addr = "0x" + randHex(8);
      const target = targets[step % targets.length];
      const rate = (Math.random() * 420 + 95).toFixed(1);
      logEl.textContent += `[${addr}]  ${target}   (${rate} MB/s)\n`;
      logEl.scrollTop = logEl.scrollHeight;
      step += 1;
    }, 110);

    const progTimer = setInterval(() => {
      barEl.style.width = progress + "%";
      pctEl.textContent = progress + "%";

      if (progress < 25) statusEl.textContent = "Lädt Daten vom iPhone 13...";
      else if (progress < 50) statusEl.textContent = `Verbinde mit ${fakePhone}...`;
      else if (progress < 80) statusEl.textContent = "Lädt Daten von Jette...";
      else statusEl.textContent = "Letzte Datenpakete (Datendownload)...";

      if (progress >= 100) {
        clearInterval(progTimer);
        clearInterval(logTimer);
        statusEl.textContent = "Download abgeschlossen";
        revealBtn.style.display = "block";
        return;
      }
      progress += 1;
    }, 140);

    revealBtn.addEventListener("click", () => {
      revealEl.style.display = "block";
      revealBtn.style.display = "none";
    });
  </script>
</body>
</html>
