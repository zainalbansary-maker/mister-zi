let missions = [];
let audioCtx = null;
let soundOn = true;
let paused = false;
let currentIdx = 0;
let timeLeft = 180;
let timerId = null;
const results = {};

function playTone(type) {
  if (!soundOn) return;
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    if (type === "ok") {
      osc.frequency.setValueAtTime(523.25, audioCtx.currentTime);
      osc.frequency.setValueAtTime(659.25, audioCtx.currentTime + 0.08);
    } else if (type === "bad") {
      osc.frequency.setValueAtTime(220, audioCtx.currentTime);
      osc.frequency.setValueAtTime(165, audioCtx.currentTime + 0.1);
    } else {
      osc.frequency.setValueAtTime(440, audioCtx.currentTime);
    }
    gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.22);
    osc.start();
    osc.stop(audioCtx.currentTime + 0.24);
  } catch (_) {}
}

function buildStrip() {
  const strip = document.getElementById("missionStrip");
  strip.innerHTML = "";
  missions.forEach((m, i) => {
    const chip = document.createElement("button");
    chip.type = "button";
    chip.className = "mission-chip";
    chip.textContent = m.label;
    chip.dataset.id = m.id;
    chip.addEventListener("click", () => {
      playTone("click");
      renderMission(i);
      chip.scrollIntoView({ behavior: "smooth", inline: "center", block: "nearest" });
    });
    strip.appendChild(chip);
  });
}

function updateHUD() {
  const vals = Object.values(results);
  const correctCount = vals.filter((r) => r.correct).length;
  document.getElementById("score").textContent = correctCount * 10;
  document.getElementById("solvedCount").textContent = vals.length;
  document.getElementById("timeLeft").textContent = timeLeft;
  document.getElementById("timerPill").classList.toggle("warn", timeLeft <= 30);

  document.querySelectorAll(".mission-chip").forEach((chip) => {
    const id = chip.dataset.id;
    chip.classList.toggle("active", missions[currentIdx]?.id === id);
    chip.classList.remove("done", "wrong");
    if (results[id]) chip.classList.add(results[id].correct ? "done" : "wrong");
  });
}

function renderMission(idx) {
  if (!missions.length) return;
  currentIdx = (idx + missions.length) % missions.length;
  const m = missions[currentIdx];

  document.getElementById("missionPanel").style.display = "grid";
  document.getElementById("summaryPanel").classList.remove("show");
  document.getElementById("missionBadge").textContent = `Mission ${currentIdx + 1} of ${missions.length}`;
  document.getElementById("missionFocus").textContent = `Focus: ${m.focus}`;
  document.getElementById("missionTitle").textContent = m.title;
  document.getElementById("missionHabitat").textContent = `Habitat: ${m.habitat}`;
  document.getElementById("missionSentence").textContent = m.sentence;

  const img = document.getElementById("animalPhoto");
  const fallback = document.getElementById("photoFallback");
  fallback.hidden = true;
  img.alt = m.title;
  img.onload = () => { fallback.hidden = true; };
  img.onerror = () => { fallback.hidden = false; };
  img.src = m.photo;

  const choices = document.getElementById("choices");
  const feedback = document.getElementById("feedback");
  choices.innerHTML = "";
  const prev = results[m.id];

  feedback.textContent = prev
    ? `${prev.correct ? "✓ Answered correctly: " : `✗ Recorded answer (${prev.chosen}): `}${m.note}`
    : "";

  m.options.forEach((opt) => {
    const b = document.createElement("button");
    b.type = "button";
    b.className = "opt";
    b.textContent = opt;
    b.disabled = Boolean(prev);
    b.addEventListener("click", () => {
      const isOk = opt === m.answer;
      results[m.id] = { correct: isOk, chosen: opt };
      playTone(isOk ? "ok" : "bad");
      updateHUD();
      renderMission(currentIdx);
      if (Object.keys(results).length === missions.length) {
        setTimeout(showSummary, 550);
      }
    });
    choices.appendChild(b);
  });

  updateHUD();
}

function showSummary() {
  clearInterval(timerId);
  const vals = Object.values(results);
  const correctCount = vals.filter((r) => r.correct).length;
  const finalScore = correctCount * 10;
  const acc = missions.length ? Math.round((correctCount / missions.length) * 100) : 0;

  document.getElementById("missionPanel").style.display = "none";
  document.getElementById("summaryPanel").classList.add("show");
  document.getElementById("sumScore").textContent = `${finalScore}/100`;
  document.getElementById("sumAcc").textContent = `${acc}%`;
  document.getElementById("sumTime").textContent = `${timeLeft}s`;

  const log = document.getElementById("summaryLog");
  log.innerHTML = "";
  missions.forEach((m, i) => {
    const r = results[m.id];
    const div = document.createElement("div");
    div.className = `log-item ${r ? (r.correct ? "ok" : "bad") : "bad"}`;
    div.textContent = `${i + 1}. ${m.title} — ${r ? (r.correct ? "Correct" : `Your: ${r.chosen}`) : "Unanswered"} (Answer: ${m.answer})`;
    log.appendChild(div);
  });
}

function startTimer() {
  clearInterval(timerId);
  timerId = setInterval(() => {
    if (paused) return;
    timeLeft = Math.max(0, timeLeft - 1);
    updateHUD();
    if (timeLeft === 0) showSummary();
  }, 1000);
}

function resetGame() {
  Object.keys(results).forEach((k) => delete results[k]);
  timeLeft = 180;
  paused = false;
  document.getElementById("pauseBtn").textContent = "Pause";
  renderMission(0);
  startTimer();
}

async function init() {
  const res = await fetch("./assets/data/missions.json");
  missions = await res.json();
  buildStrip();

  document.getElementById("prevBtn").addEventListener("click", () => renderMission(currentIdx - 1));
  document.getElementById("nextBtn").addEventListener("click", () => renderMission(currentIdx + 1));
  document.getElementById("finishBtn").addEventListener("click", showSummary);
  document.getElementById("toggleSound").addEventListener("click", (e) => {
    soundOn = !soundOn;
    e.target.textContent = `Sound: ${soundOn ? "ON" : "OFF"}`;
  });
  document.getElementById("pauseBtn").addEventListener("click", (e) => {
    paused = !paused;
    e.target.textContent = paused ? "Resume" : "Pause";
  });
  document.getElementById("restartBtn").addEventListener("click", resetGame);
  document.getElementById("playAgainBtn").addEventListener("click", resetGame);

  renderMission(0);
  startTimer();
}

init();
