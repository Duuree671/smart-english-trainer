// script.js — DOM бүрэн ачаалагдсан дээр ажиллах, null-шалгалттай хувилбар

document.addEventListener("DOMContentLoaded", () => {
  try {
    // === Word Data ===
    const words = [
      {
        word: "achieve",
        definition: "To successfully reach a goal or result by effort.",
        translations: {
          mn: "хүрэх, биелүүлэх",
          es: "lograr",
          fr: "atteindre",
          ja: "達成する",
          ko: "달성하다",
          zh: "实现"
        },
        sentence: "She worked hard to achieve her dreams.",
        correctTranslation: "Тэр мөрөөдлөө биелүүлэхийн тулд их хичээсэн.",
        rule: "Verb — used with 'goal', 'dream', 'success'. Structure: achieve + noun."
      },
      {
        word: "create",
        definition: "To make something new or original.",
        translations: {
          mn: "бүтээх",
          es: "crear",
          fr: "créer",
          ja: "作る",
          ko: "창조하다",
          zh: "创造"
        },
        sentence: "Artists create beauty through imagination.",
        correctTranslation: "Уран бүтээлчид төсөөллөөрөө гоо сайхан бүтээдэг.",
        rule: "Verb — 'create + object' (create art, create ideas)."
      },
      {
        word: "sleep",
        definition: "To rest with your eyes closed and your body not active.",
        translations: {
          mn: "унтах",
          es: "dormir",
          fr: "dormir",
          ja: "寝る",
          ko: "자다",
          zh: "睡觉"
        },
        sentence: "He goes to sleep at 11 p.m.",
        correctTranslation: "Тэр 11 цагт унтдаг.",
        rule: "Verb — go to sleep = fall asleep. Noun form: sleep."
      }
    ];

    // === DOM elements (safe get + checks) ===
    let index = parseInt(localStorage.getItem("index") || "0", 10);
    let score = parseInt(localStorage.getItem("score") || "0", 10);

    const $ = id => document.getElementById(id);

    const wordEl = $("word");
    const defEl = $("definition");
    const listEl = $("translationList");
    const ruleEl = $("rule");
    const sentenceEl = $("sentence");
    const feedbackEl = $("feedback");
    const textarea = $("translation");
    const scoreDisplay = $("scoreDisplay");
    const progressBar = $("progressBar");

    // quick null-check
    const required = { wordEl, defEl, listEl, ruleEl, sentenceEl, feedbackEl, textarea, scoreDisplay, progressBar };
    for (const [k, v] of Object.entries(required)) {
      if (!v) {
        console.error(`Required element missing: ${k}. Make sure an element with id="${k.replace('El','') || k}" exists in HTML.`);
      }
    }
    // if any essential element missing, stop to avoid runtime errors
    if (!wordEl || !defEl || !listEl || !ruleEl || !sentenceEl || !feedbackEl || !textarea || !scoreDisplay || !progressBar) {
      console.warn("One or more required DOM elements are missing — script initialization halted.");
      return;
    }

    // === Functions ===
    function showCard() {
      const w = words[index];
      if (!w) {
        console.warn("No word found for index", index);
        return;
      }
      wordEl.textContent = w.word;
      defEl.textContent = w.definition;
      ruleEl.textContent = `📘 ${w.rule || ""}`;
      sentenceEl.textContent = w.sentence || "";
      listEl.innerHTML = "";
      if (w.translations) {
        for (let [lang, trans] of Object.entries(w.translations)) {
          const li = document.createElement("li");
          li.textContent = `${lang.toUpperCase()}: ${trans}`;
          listEl.appendChild(li);
        }
      }
      textarea.value = "";
      feedbackEl.textContent = "";
      updateProgress();
      scoreDisplay.textContent = "⭐ Score: " + score;
    }

    function similarity(a, b) {
      const clean = s => (s || "").replace(/[^\p{L}\p{N}\s]/gu, "").toLowerCase();
      const A = clean(a).split(/\s+/).filter(Boolean);
      const B = clean(b).split(/\s+/).filter(Boolean);
      const common = A.filter(x => B.includes(x));
      return common.length / Math.max(B.length, 1);
    }

    function findMissingWords(user, correct) {
      const u = (user || "").split(/\s+/).filter(Boolean);
      const c = (correct || "").split(/\s+/).filter(Boolean);
      return c.filter(w => !u.includes(w)).slice(0, 5);
    }

    function updateProgress() {
      const progress = ((index + 1) / Math.max(words.length, 1)) * 100;
      progressBar.style.width = progress + "%";
      localStorage.setItem("index", index);
    }

    // === Events (guarded) ===
    const nextBtn = $("nextBtn");
    const prevBtn = $("prevBtn");
    const speakBtn = $("speakSentence");
    const checkBtn = $("checkBtn");
    const themeToggle = $("themeToggle");

    if (nextBtn) nextBtn.addEventListener("click", () => {
      index = (index + 1) % words.length;
      showCard();
    });
    if (prevBtn) prevBtn.addEventListener("click", () => {
      index = (index - 1 + words.length) % words.length;
      showCard();
    });

    if (speakBtn) speakBtn.addEventListener("click", () => {
      try {
        const utter = new SpeechSynthesisUtterance(words[index].sentence || "");
        utter.lang = "en-US";
        speechSynthesis.speak(utter);
      } catch (e) {
        console.warn("SpeechSynthesis error:", e);
      }
    });

    if (checkBtn) checkBtn.addEventListener("click", () => {
      const user = textarea.value.trim();
      const correct = words[index].correctTranslation || "";
      if (!user) {
        feedbackEl.style.color = "#ffd966";
        feedbackEl.textContent = "📝 Орчуулгаа бичнэ үү.";
        return;
      }

      const scoreSim = similarity(user, correct);
      if (scoreSim > 0.8) {
        feedbackEl.style.color = "#6aff6a";
        feedbackEl.textContent = "✅ Зөв байна! Маш сайн!";
        score += 10;
      } else {
        feedbackEl.style.color = "#ff6666";
        const missing = findMissingWords(user, correct);
        feedbackEl.innerHTML = `❌ Алдаа байна.<br>Орхисон үгс: ${missing.join(", ")}`;
        score = Math.max(0, score - 2);
      }
      localStorage.setItem("score", score);
      scoreDisplay.textContent = "⭐ Score: " + score;
    });

    if (themeToggle) themeToggle.addEventListener("click", () => {
      document.body.classList.toggle("light");
    });

    // keyboard
    document.addEventListener("keydown", e => {
      if (e.key === "ArrowRight" && nextBtn) nextBtn.click();
      if (e.key === "ArrowLeft" && prevBtn) prevBtn.click();
    });

    // swipe
    let startX = 0;
    document.addEventListener("touchstart", e => {
      startX = e.touches && e.touches[0] ? e.touches[0].clientX : 0;
    });
    document.addEventListener("touchend", e => {
      const diff = (e.changedTouches && e.changedTouches[0] ? e.changedTouches[0].clientX : 0) - startX;
      if (diff > 50 && prevBtn) prevBtn.click();
      if (diff < -50 && nextBtn) nextBtn.click();
    });

    // init
    showCard();

  } catch (err) {
    console.error("Initialization error in script.js:", err);
  }
}); // DOMContentLoaded
