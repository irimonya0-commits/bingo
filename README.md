[index-2.html](https://github.com/user-attachments/files/35907233/index-2.html)
# bingo<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Бинго гостей</title>
<style>
  :root {
    --bg: #09090b;
    --card-bg: #141417;
    --card-border: #3f151b;
    --card-done: #0d2b1d;
    --card-done-border: #10b981;
    --text: #f4f4f5;
    --text-muted: #a1a1aa;
    --accent-red: #dc2626;
    --accent-red-hover: #b91c1c;
    --accent-green: #10b981;
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
  }

  body {
    margin: 0;
    padding: 16px;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
    background-color: var(--bg);
    color: var(--text);
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
  }

  .container {
    width: 100%;
    max-width: 480px;
  }

  header {
    text-align: center;
    margin-bottom: 14px;
  }

  h1 {
    font-size: 22px;
    font-weight: 800;
    margin: 0 0 6px;
    letter-spacing: -0.02em;
    color: #fff;
  }

  h1 span {
    color: var(--accent-red);
  }

  .subtitle {
    font-size: 13px;
    color: var(--text-muted);
    margin: 0;
    line-height: 1.4;
  }

  .status-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 12px;
    padding: 10px 14px;
    margin-bottom: 12px;
    font-size: 13px;
  }

  .stat span {
    font-weight: 700;
    color: var(--accent-green);
  }

  .reset-btn {
    background: none;
    border: none;
    color: var(--text-muted);
    font-size: 12px;
    text-decoration: underline;
    cursor: pointer;
    padding: 4px;
  }

  .bingo-banner {
    display: none;
    background: linear-gradient(135deg, #991b1b 0%, #dc2626 50%, #059669 100%);
    color: #fff;
    text-align: center;
    padding: 14px 16px;
    border-radius: 12px;
    margin-bottom: 12px;
    font-weight: 800;
    font-size: 15px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    box-shadow: 0 4px 24px rgba(220, 38, 38, 0.4);
    animation: popIn 0.25s ease-out;
  }

  .bingo-banner.visible {
    display: block;
  }

  .bingo-banner small {
    display: block;
    font-weight: 500;
    font-size: 12px;
    opacity: 0.95;
    margin-top: 3px;
  }

  @keyframes popIn {
    0% { transform: scale(0.95); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 7px;
  }

  .cell {
    background: var(--card-bg);
    border: 1.5px solid var(--card-border);
    border-radius: 10px;
    padding: 8px 6px;
    min-height: 98px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    text-align: center;
    cursor: pointer;
    transition: transform 0.1s ease, border-color 0.2s ease, background-color 0.2s ease;
    user-select: none;
    position: relative;
    overflow: hidden;
  }

  .cell:active {
    transform: scale(0.96);
  }

  .cell-text {
    font-size: 10.5px;
    line-height: 1.25;
    color: var(--text);
    font-weight: 500;
    word-break: break-word;
  }

  .cell-name {
    margin-top: 6px;
    font-size: 11px;
    font-weight: 700;
    color: #f87171;
    background: rgba(220, 38, 38, 0.12);
    border-radius: 6px;
    padding: 3px 4px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .cell.done {
    background: var(--card-done);
    border-color: var(--card-done-border);
  }

  .cell.done .cell-name {
    background: rgba(16, 185, 129, 0.22);
    color: #34d399;
  }

  /* Modal */
  .modal-backdrop {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(4px);
    z-index: 100;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }

  .modal-backdrop.open {
    display: flex;
  }

  .modal {
    background: #16161a;
    border: 1px solid #451a1f;
    border-radius: 16px;
    width: 100%;
    max-width: 360px;
    padding: 20px;
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.65);
  }

  .modal-task {
    font-size: 15px;
    font-weight: 600;
    line-height: 1.4;
    margin: 0 0 14px;
    color: var(--text);
  }

  .modal input {
    width: 100%;
    padding: 12px 14px;
    border-radius: 10px;
    border: 1.5px solid #3f3f46;
    background: #0c0c0e;
    color: #fff;
    font-size: 16px;
    outline: none;
    margin-bottom: 14px;
  }

  .modal input:focus {
    border-color: var(--accent-red);
  }

  .modal-actions {
    display: flex;
    gap: 8px;
  }

  .btn {
    flex: 1;
    padding: 11px 14px;
    border-radius: 10px;
    border: none;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
  }

  .btn-primary {
    background: var(--accent-green);
    color: #052e16;
    font-weight: 700;
  }

  .btn-primary:active {
    background: #059669;
  }

  .btn-secondary {
    background: #27272a;
    color: var(--text);
  }

  .btn-danger {
    background: rgba(220, 38, 38, 0.18);
    color: #f87171;
    flex: 0 0 auto;
    padding: 11px 12px;
  }
</style>
</head>
<body>

<div class="container">
  <header>
    <h1>Бинго <span>гостей</span></h1>
    <p class="subtitle">1 человек = 1 клетка. Нажми на квадрат и впиши имя. Закрой все 16 клеток, чтобы собрать бинго!</p>
  </header>

  <div class="status-bar">
    <div class="stat">Закрыто: <span id="done-count">0</span> / 16</div>
    <button class="reset-btn" id="reset-all">Сбросить</button>
  </div>

  <div class="bingo-banner" id="bingo-banner">
    <div>БИНГО! Все 16 клеток собраны!</div>
    <small>Покажи этот экран организаторам или на баре</small>
  </div>

  <div class="grid" id="grid"></div>
</div>

<div class="modal-backdrop" id="modal-backdrop">
  <div class="modal">
    <p class="modal-task" id="modal-task"></p>
    <input type="text" id="name-input" placeholder="Впиши имя гостя..." maxlength="24" autocomplete="off">
    <div class="modal-actions">
      <button class="btn btn-danger" id="clear-cell" title="Очистить клетку">Удалить</button>
      <button class="btn btn-secondary" id="cancel-modal">Отмена</button>
      <button class="btn btn-primary" id="save-cell">Готово</button>
    </div>
  </div>
</div>

<script>
  const TASKS = [
    "Был(а) больше чем в 10 странах",
    "Есть татуировка или пирсинг",
    "Водит машину (есть права)",
    "Опаздывает вообще везде",
    "Дома живет экзотический питомец",
    "Знает больше 2 иностранных языков",
    "Наиграл(а) 1000+ часов в игру",
    "Родился(ась) с тобой в один месяц",
    "Такой же цвет глаз, как у тебя",
    "Учится в другой группе",
    "Приехал(а) из другого города или с края города",
    "Никогда не смотрел(а) «Гарри Поттера»",
    "Сова: ложится после 3–4 утра",
    "Пьет по 3+ чашки кофе в день",
    "Не верит в гороскопы",
    "Свободная клетка (любой факт)"
  ];

  const STORAGE_KEY = "party_bingo_full_v1";
  let state = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null") || Array(16).fill("");
  let activeIndex = null;

  const gridEl = document.getElementById("grid");
  const doneCountEl = document.getElementById("done-count");
  const bannerEl = document.getElementById("bingo-banner");

  const backdropEl = document.getElementById("modal-backdrop");
  const modalTaskEl = document.getElementById("modal-task");
  const nameInputEl = document.getElementById("name-input");
  const clearBtn = document.getElementById("clear-cell");

  function saveState() {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  }

  function render() {
    gridEl.innerHTML = "";
    const doneCount = state.filter(name => name.trim() !== "").length;
    doneCountEl.textContent = doneCount;

    if (doneCount === 16) {
      bannerEl.classList.add("visible");
    } else {
      bannerEl.classList.remove("visible");
    }

    TASKS.forEach((task, idx) => {
      const name = state[idx].trim();
      const cell = document.createElement("div");
      cell.className = "cell";
      if (name) {
        cell.classList.add("done");
      }

      const taskDiv = document.createElement("div");
      taskDiv.className = "cell-text";
      taskDiv.textContent = task;

      const nameDiv = document.createElement("div");
      nameDiv.className = "cell-name";
      nameDiv.textContent = name ? name : "+ имя";

      cell.appendChild(taskDiv);
      cell.appendChild(nameDiv);
      cell.addEventListener("click", () => openModal(idx));
      gridEl.appendChild(cell);
    });
  }

  function openModal(idx) {
    activeIndex = idx;
    modalTaskEl.textContent = TASKS[idx];
    nameInputEl.value = state[idx];
    clearBtn.style.display = state[idx].trim() ? "block" : "none";
    backdropEl.classList.add("open");
    setTimeout(() => nameInputEl.focus(), 50);
  }

  function closeModal() {
    backdropEl.classList.remove("open");
    activeIndex = null;
  }

  document.getElementById("save-cell").addEventListener("click", () => {
    if (activeIndex !== null) {
      state[activeIndex] = nameInputEl.value.trim();
      saveState();
      render();
    }
    closeModal();
  });

  clearBtn.addEventListener("click", () => {
    if (activeIndex !== null) {
      state[activeIndex] = "";
      saveState();
      render();
    }
    closeModal();
  });

  document.getElementById("cancel-modal").addEventListener("click", closeModal);

  backdropEl.addEventListener("click", (e) => {
    if (e.target === backdropEl) closeModal();
  });

  nameInputEl.addEventListener("keydown", (e) => {
    if (e.key === "Enter") {
      document.getElementById("save-cell").click();
    }
  });

  document.getElementById("reset-all").addEventListener("click", () => {
    if (confirm("Очистить всю карточку?")) {
      state = Array(16).fill("");
      saveState();
      render();
    }
  });

  render();
</script>
</body>
</html>
