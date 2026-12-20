# index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Family Relationship Calculator</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Fraunces -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Fraunces', 'serif'],
          },
          colors: {
            cream: {
              50: '#fcfaf4',
              100: '#f7f1e1',
              200: '#efe2be',
              800: '#5a4923',
            },
            sage: {
              50: '#f1f7f2',
              100: '#dfeee2',
              200: '#c2dfc7',
              600: '#3f7349',
              700: '#2f5737',
            },
            skysoft: {
              50: '#eff6fc',
              100: '#dcebf9',
              200: '#bdd9f3',
              600: '#2b6191',
              700: '#1f476b',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #fcfaf4;
      background-image: radial-gradient(#e6dec8 1px, transparent 1px);
      background-size: 22px 22px;
    }
    .soft-shadow {
      box-shadow: 0 10px 30px -10px rgba(47, 87, 55, 0.12), 0 2px 8px -2px rgba(0, 0, 0, 0.04);
    }
    .step-card {
      transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease, background-color 0.15s ease;
    }
    .step-card:hover {
      transform: translateY(-2px);
    }
    .pop-in {
      animation: popIn 0.25s ease-out;
    }
    @keyframes popIn {
      from { opacity: 0.4; transform: scale(0.985); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>
<body class="text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Simple Header -->
  <header class="w-full pt-6 pb-2 px-4">
    <div class="max-w-3xl mx-auto text-center space-y-2">
      <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-cream-100 border border-cream-200 text-xs font-semibold text-cream-800">
        <span>💡</span> Count family tree levels, not ages!
      </div>
      <h1 class="font-display text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
        How Are We Related?
      </h1>
      <p class="text-sm sm:text-base text-slate-500 max-w-md mx-auto">
        Tap a quick example or answer two simple questions below.
      </p>
    </div>
  </header>

  <main class="flex-1 w-full max-w-3xl mx-auto px-4 py-5 space-y-6">

    <!-- Quick Sentence Chips -->
    <section class="bg-white/90 rounded-3xl p-4 sm:p-5 soft-shadow border border-cream-200/70 space-y-3">
      <p class="text-xs font-bold uppercase tracking-wider text-slate-400 text-center">
        Quick examples — tap one!
      </p>
      <div id="chipsContainer" class="flex flex-wrap justify-center gap-2">
        <!-- Populated by JS -->
      </div>
    </section>

    <!-- Main 2-Step Card -->
    <section class="bg-white rounded-3xl p-5 sm:p-7 soft-shadow border border-sage-100 space-y-7">

      <!-- Step 1 -->
      <div class="space-y-3">
        <div class="flex items-center gap-2.5">
          <span class="w-7 h-7 rounded-full bg-sage-600 text-white text-sm font-bold flex items-center justify-center shrink-0">1</span>
          <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900">
            Who is the closest relative you both share?
          </h2>
        </div>

        <div id="sharedGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5">
          <!-- Populated by JS -->
        </div>
      </div>

      <!-- Step 2 -->
      <div class="space-y-3">
        <div class="flex items-center gap-2.5">
          <span class="w-7 h-7 rounded-full bg-skysoft-600 text-white text-sm font-bold flex items-center justify-center shrink-0">2</span>
          <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900">
            Are you on the same level of the family tree?
          </h2>
        </div>

        <div id="levelGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <!-- Populated by JS -->
        </div>
      </div>

    </section>

    <!-- BIG Friendly Result Card -->
    <section id="resultCard" class="rounded-3xl bg-gradient-to-br from-sage-100 via-cream-50 to-skysoft-100 p-6 sm:p-8 soft-shadow border-2 border-white text-center space-y-5 pop-in">
      <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-white/90 text-sage-700 text-xs font-bold uppercase tracking-wider border border-sage-200/70">
        <span id="resultTag">Full Blood</span>
      </div>

      <div class="space-y-1.5">
        <p class="text-xs sm:text-sm font-semibold text-slate-500 uppercase tracking-wide">
          They are your...
        </p>
        <h2 id="resultTitle" class="font-display text-4xl sm:text-5xl font-bold text-slate-900 leading-tight">
          First Cousin
        </h2>
      </div>

      <p id="resultSentence" class="text-base sm:text-lg text-slate-700 max-w-xl mx-auto leading-relaxed bg-white/75 rounded-2xl px-5 py-3.5 border border-white">
        Your parent and their parent are siblings.
      </p>

      <!-- Mini Cartoon Family Tree SVG -->
      <div class="w-full max-w-lg mx-auto rounded-2xl bg-white/90 border border-cream-200/80 p-3 shadow-inner">
        <svg id="miniTreeSvg" class="w-full h-auto block" viewBox="0 0 460 220" role="img" aria-label="Simple cartoon family tree diagram">
          <!-- Rendered by JS -->
        </svg>
      </div>
    </section>

  </main>

  <footer class="py-6 text-center text-xs text-slate-400">
    Simple Family Relationship Finder • Made to be understood in 3 seconds
  </footer>

  <script>
    // --- Simple State ---
    // sharedKey: 'both_parents' | 'one_parent' | 'grandparents' | 'great_grandparents' | 'step'
    // levelKey:  'same' | 'they_down_1' | 'me_down_1' | 'apart_2'
    let sharedKey = 'grandparents';
    let levelKey = 'same';

    // Step 1 options
    const SHARED_OPTIONS = [
      { key: 'both_parents', emoji: '👨‍👩‍👧', label: 'Same Mom & Dad' },
      { key: 'one_parent', emoji: '👤', label: 'Only 1 Same Parent' },
      { key: 'grandparents', emoji: '👵', label: 'Same Grandparents' },
      { key: 'great_grandparents', emoji: '🌳', label: 'Same Great-Grandparents' },
      { key: 'step', emoji: '💍', label: 'Married In (Step)' },
    ];

    // Step 2 options
    const LEVEL_OPTIONS = [
      { key: 'same', emoji: '↔️', label: 'Same level', sub: 'Same generation' },
      { key: 'they_down_1', emoji: '👇', label: "They're 1 level below me", sub: 'e.g. my cousin’s child' },
      { key: 'me_down_1', emoji: '👆', label: "I'm 1 level below them", sub: 'e.g. my parent’s cousin' },
      { key: 'apart_2', emoji: '↕️', label: '2 levels apart', sub: 'e.g. my grandpa’s cousin' },
    ];

    // Quick Sentence Chips
    const QUICK_CHIPS = [
      { text: "My mom's sister's son", shared: 'grandparents', level: 'same' },
      { text: "My aunt's daughter", shared: 'grandparents', level: 'same' },
      { text: "My first cousin's child", shared: 'grandparents', level: 'they_down_1' },
      { text: "My grandpa's cousin", shared: 'grandparents', level: 'apart_2' },
      { text: "My dad's new wife's son", shared: 'step', level: 'same' },
      { text: "Same dad, different mom", shared: 'one_parent', level: 'same' },
    ];

    // --- Plain-English Result Lookup ---
    function getResult(shared, level) {
      // Tag label
      let tag = 'Full Blood';
      if (shared === 'one_parent') tag = 'Half (1 Shared Parent)';
      if (shared === 'step') tag = 'Step / Marriage Only';

      // Step
      if (shared === 'step') {
        if (level === 'same') {
          return {
            tag,
            title: 'Stepsibling',
            sentence: "A child of your stepparent from another relationship.",
            topLabel: 'Married Parents',
            leftMid: null,
            rightMid: null,
            meLabel: 'Me',
            themLabel: 'Stepsibling',
            meY: 165,
            themY: 165,
            dashed: true,
          };
        }
        if (level === 'they_down_1') {
          return {
            tag,
            title: 'Step-Niece / Nephew',
            sentence: "Your stepsibling's child — one generation below you.",
            topLabel: 'Married Parents',
            leftMid: null,
            rightMid: 'Stepsibling',
            meLabel: 'Me',
            themLabel: 'Their Child',
            meY: 135,
            themY: 185,
            dashed: true,
          };
        }
        if (level === 'me_down_1') {
          return {
            tag,
            title: 'Step-Aunt / Uncle',
            sentence: "Your parent's stepsibling — one generation above you.",
            topLabel: 'Married Couple',
            leftMid: 'My Parent',
            rightMid: null,
            meLabel: 'Me',
            themLabel: 'Step-Aunt/Uncle',
            meY: 185,
            themY: 135,
            dashed: true,
          };
        }
        return {
          tag,
          title: 'Step-Relative (2 Levels Apart)',
          sentence: "Connected by marriage and two generations apart on the family tree.",
          topLabel: 'Married Couple',
          leftMid: 'My Parent',
          rightMid: null,
          meLabel: 'Me',
          themLabel: 'Step-Relative',
          meY: 188,
          themY: 112,
          dashed: true,
        };
      }

      // Same Mom & Dad
      if (shared === 'both_parents') {
        if (level === 'same') {
          return {
            tag,
            title: 'Brother / Sister',
            sentence: "You share the exact same mom and dad.",
            topLabel: 'Mom & Dad',
            leftMid: null,
            rightMid: null,
            meLabel: 'Me',
            themLabel: 'Sibling',
            meY: 165,
            themY: 165,
          };
        }
        if (level === 'they_down_1') {
          return {
            tag,
            title: 'Niece / Nephew',
            sentence: "Your brother's or sister's child — one level below you.",
            topLabel: 'Mom & Dad',
            leftMid: null,
            rightMid: 'Sibling',
            meLabel: 'Me',
            themLabel: 'Niece/Nephew',
            meY: 135,
            themY: 185,
          };
        }
        if (level === 'me_down_1') {
          return {
            tag,
            title: 'Aunt / Uncle',
            sentence: "Your mom's or dad's brother or sister — one level above you.",
            topLabel: 'Grandparents',
            leftMid: 'My Parent',
            rightMid: null,
            meLabel: 'Me',
            themLabel: 'Aunt/Uncle',
            meY: 185,
            themY: 135,
          };
        }
        return {
          tag,
          title: 'Great-Niece / Nephew',
          sentence: "Your sibling's grandchild — two levels below you.",
          topLabel: 'Mom & Dad',
          leftMid: null,
          rightMid: 'Sibling → Child',
          meLabel: 'Me',
          themLabel: 'Great-Niece',
          meY: 115,
          themY: 188,
        };
      }

      // Only 1 Same Parent
      if (shared === 'one_parent') {
        if (level === 'same') {
          return {
            tag,
            title: 'Half-Sibling',
            sentence: "You share exactly one biological parent together.",
            topLabel: '1 Shared Parent',
            leftMid: null,
            rightMid: null,
            meLabel: 'Me',
            themLabel: 'Half-Sibling',
            meY: 165,
            themY: 165,
            half: true,
          };
        }
        if (level === 'they_down_1') {
          return {
            tag,
            title: 'Half-Niece / Nephew',
            sentence: "Your half-sibling's child — one level below you.",
            topLabel: '1 Shared Parent',
            leftMid: null,
            rightMid: 'Half-Sibling',
            meLabel: 'Me',
            themLabel: 'Their Child',
            meY: 135,
            themY: 185,
            half: true,
          };
        }
        if (level === 'me_down_1') {
          return {
            tag,
            title: 'Half-Aunt / Uncle',
            sentence: "Your parent's half-sibling — one level above you.",
            topLabel: '1 Shared Grandparent',
            leftMid: 'My Parent',
            rightMid: null,
            meLabel: 'Me',
            themLabel: 'Half-Aunt/Uncle',
            meY: 185,
            themY: 135,
            half: true,
          };
        }
        return {
          tag,
          title: 'Half-First Cousin Twice Removed',
          sentence: "You share one ancestor and sit two generations apart.",
          topLabel: '1 Shared Ancestor',
          leftMid: 'My Parent',
          rightMid: null,
          meLabel: 'Me',
          themLabel: 'Relative',
          meY: 188,
          themY: 115,
          half: true,
        };
      }

      // Same Grandparents (First Cousin family)
      if (shared === 'grandparents') {
        if (level === 'same') {
          return {
            tag,
            title: 'First Cousin',
            sentence: "Your parent and their parent are brothers or sisters.",
            topLabel: 'Grandparents',
            leftMid: 'My Parent',
            rightMid: 'Aunt / Uncle',
            meLabel: 'Me',
            themLabel: '1st Cousin',
            meY: 175,
            themY: 175,
          };
        }
        if (level === 'they_down_1') {
          return {
            tag,
            title: 'First Cousin Once Removed',
            sentence: "Your first cousin's child — you're one generation apart.",
            topLabel: 'Grandparents',
            leftMid: 'My Parent',
            rightMid: '1st Cousin',
            meLabel: 'Me',
            themLabel: 'Their Child',
            meY: 145,
            themY: 188,
          };
        }
        if (level === 'me_down_1') {
          return {
            tag,
            title: 'First Cousin Once Removed',
            sentence: "Your parent's first cousin — you're one generation apart.",
            topLabel: 'Grandparents',
            leftMid: 'My Parent',
            rightMid: 'Aunt / Uncle',
            meLabel: 'Me',
            themLabel: '1st Cousin',
            meY: 188,
            themY: 145,
          };
        }
        return {
          tag,
          title: 'First Cousin Twice Removed',
          sentence: "Two generations apart from a first cousin (like your grandpa's cousin).",
          topLabel: 'Shared Ancestors',
          leftMid: 'Grandparent',
          rightMid: null,
          meLabel: 'Me',
          themLabel: '1st Cousin 2×',
          meY: 188,
          themY: 115,
        };
      }

      // Same Great-Grandparents (Second Cousin family)
      if (level === 'same') {
        return {
          tag,
          title: 'Second Cousin',
          sentence: "Your parent and their parent are first cousins.",
          topLabel: 'Great-Grandparents',
          leftMid: 'My Parent',
          rightMid: 'Their Parent',
          meLabel: 'Me',
          themLabel: '2nd Cousin',
          meY: 175,
          themY: 175,
        };
      }
      if (level === 'they_down_1') {
        return {
          tag,
          title: 'Second Cousin Once Removed',
          sentence: "Your second cousin's child — one generation apart.",
          topLabel: 'Great-Grandparents',
          leftMid: 'My Parent',
          rightMid: '2nd Cousin',
          meLabel: 'Me',
          themLabel: 'Their Child',
          meY: 145,
          themY: 188,
        };
      }
      if (level === 'me_down_1') {
        return {
          tag,
          title: 'Second Cousin Once Removed',
          sentence: "Your parent's second cousin — one generation apart.",
          topLabel: 'Great-Grandparents',
          leftMid: 'My Parent',
          rightMid: 'Their Parent',
          meLabel: 'Me',
          themLabel: '2nd Cousin',
          meY: 188,
          themY: 145,
        };
      }
      return {
        tag,
        title: 'Second Cousin Twice Removed',
        sentence: "You are two generations apart from a second cousin.",
        topLabel: 'Great-Grandparents',
        leftMid: 'Grandparent',
        rightMid: null,
        meLabel: 'Me',
        themLabel: '2nd Cousin 2×',
        meY: 188,
        themY: 115,
      };
    }

    // --- Cute Simple Avatar SVG Helper ---
    function avatarSvg(cx, cy, shirtColor, label, isHighlight = false) {
      return `
        <g transform="translate(${cx}, ${cy})">
          <!-- Shoulders / Shirt -->
          <path d="M -18 10 C -18 -2, 18 -2, 18 10 Z" fill="${shirtColor}" />
          <!-- Head -->
          <circle cx="0" cy="-9" r="11" fill="#f7d2b4" stroke="${isHighlight ? '#2f5737' : '#e2b898'}" stroke-width="1.5" />
          <!-- Hair -->
          <path d="M -11 -10 C -11 -22, 11 -22, 11 -10 C 8 -14, -8 -14, -11 -10 Z" fill="#6b4f3a" />
          <!-- Cute eyes & smile -->
          <circle cx="-4" cy="-9" r="1.4" fill="#334155" />
          <circle cx="4" cy="-9" r="1.4" fill="#334155" />
          <path d="M -3 -5 Q 0 -2 3 -5" fill="none" stroke="#334155" stroke-width="1.2" stroke-linecap="round" />
          <!-- Label pill -->
          <rect x="-46" y="13" width="92" height="20" rx="10" fill="${isHighlight ? '#3f7349' : '#eff6fc'}" stroke="${isHighlight ? '#2f5737' : '#bdd9f3'}" stroke-width="1.2" />
          <text x="0" y="26" text-anchor="middle" font-size="10.5" font-weight="700" fill="${isHighlight ? '#ffffff' : '#1f476b'}" font-family="Inter, sans-serif">${label}</text>
        </g>
      `;
    }

    // --- Render Mini Cartoon Family Tree ---
    function renderMiniTree(res) {
      const svg = document.getElementById('miniTreeSvg');
      const lineColor = res.dashed ? '#94a3b8' : (res.half ? '#d97706' : '#64748b');
      const dashAttr = res.dashed ? 'stroke-dasharray="6,4"' : (res.half ? 'stroke-dasharray="3,4"' : '');

      const topX = 230;
      const topY = 34;
      const leftX = 120;
      const rightX = 340;
      const branchY = 66;

      let html = `
        <!-- Branch lines -->
        <path d="M ${topX} ${topY + 14} L ${topX} ${branchY} L ${leftX} ${branchY} L ${leftX} ${res.meY - 22}"
              fill="none" stroke="${lineColor}" stroke-width="2.5" ${dashAttr} stroke-linejoin="round" />
        <path d="M ${topX} ${branchY} L ${rightX} ${branchY} L ${rightX} ${res.themY - 22}"
              fill="none" stroke="${lineColor}" stroke-width="2.5" ${dashAttr} stroke-linejoin="round" />

        <!-- Shared ancestor pill -->
        <rect x="${topX - 82}" y="${topY - 16}" width="164" height="32" rx="16" fill="#f7f1e1" stroke="#efe2be" stroke-width="2" />
        <text x="${topX}" y="${topY + 4}" text-anchor="middle" font-size="12" font-weight="700" fill="#5a4923" font-family="Inter, sans-serif">${res.topLabel}</text>
      `;

      // Optional middle nodes
      if (res.leftMid) {
        const my = (branchY + (res.meY - 22)) / 2;
        html += `
          <rect x="${leftX - 48}" y="${my - 12}" width="96" height="24" rx="12" fill="#dfeee2" stroke="#c2dfc7" stroke-width="1.5" />
          <text x="${leftX}" y="${my + 4}" text-anchor="middle" font-size="10.5" font-weight="600" fill="#2f5737" font-family="Inter, sans-serif">${res.leftMid}</text>
        `;
      }
      if (res.rightMid) {
        const ry = (branchY + (res.themY - 22)) / 2;
        html += `
          <rect x="${rightX - 54}" y="${ry - 12}" width="108" height="24" rx="12" fill="#dcebf9" stroke="#bdd9f3" stroke-width="1.5" />
          <text x="${rightX}" y="${ry + 4}" text-anchor="middle" font-size="10.5" font-weight="600" fill="#1f476b" font-family="Inter, sans-serif">${res.rightMid}</text>
        `;
      }

      // Cute avatars for Me and Them
      html += avatarSvg(leftX, res.meY - 10, '#3f7349', res.meLabel, true);
      html += avatarSvg(rightX, res.themY - 10, '#2b6191', res.themLabel, false);

      svg.innerHTML = html;
    }

    // --- Render Controls ---
    function renderControls() {
      // Chips
      const chipsContainer = document.getElementById('chipsContainer');
      chipsContainer.innerHTML = '';
      QUICK_CHIPS.forEach(chip => {
        const btn = document.createElement('button');
        const active = chip.shared === sharedKey && chip.level === levelKey;
        btn.className = active
          ? 'px-3.5 py-2 rounded-full text-xs sm:text-sm font-semibold bg-sage-600 text-white shadow-sm cursor-pointer transition'
          : 'px-3.5 py-2 rounded-full text-xs sm:text-sm font-medium bg-cream-100 hover:bg-cream-200 text-cream-800 border border-cream-200 cursor-pointer transition';
        btn.textContent = chip.text;
        btn.addEventListener('click', () => {
          sharedKey = chip.shared;
          levelKey = chip.level;
          updateUI();
        });
        chipsContainer.appendChild(btn);
      });

      // Step 1 Grid
      const sharedGrid = document.getElementById('sharedGrid');
      sharedGrid.innerHTML = '';
      SHARED_OPTIONS.forEach(opt => {
        const active = opt.key === sharedKey;
        const btn = document.createElement('button');
        btn.className = `step-card rounded-2xl p-3 text-center flex flex-col items-center justify-center gap-1.5 border-2 cursor-pointer ${
          active
            ? 'bg-sage-100 border-sage-600 text-sage-700 shadow-sm'
            : 'bg-sage-50/60 border-sage-100 text-slate-700 hover:border-sage-200'
        }`;
        btn.innerHTML = `
          <span class="text-2xl leading-none">${opt.emoji}</span>
          <span class="text-xs font-bold leading-tight">${opt.label}</span>
        `;
        btn.addEventListener('click', () => {
          sharedKey = opt.key;
          updateUI();
        });
        sharedGrid.appendChild(btn);
      });

      // Step 2 Grid
      const levelGrid = document.getElementById('levelGrid');
      levelGrid.innerHTML = '';
      LEVEL_OPTIONS.forEach(opt => {
        const active = opt.key === levelKey;
        const btn = document.createElement('button');
        btn.className = `step-card rounded-2xl px-4 py-3 text-left flex items-center gap-3 border-2 cursor-pointer ${
          active
            ? 'bg-skysoft-100 border-skysoft-600 text-skysoft-700 shadow-sm'
            : 'bg-skysoft-50/60 border-skysoft-100 text-slate-700 hover:border-skysoft-200'
        }`;
        btn.innerHTML = `
          <span class="text-xl leading-none shrink-0">${opt.emoji}</span>
          <div>
            <div class="text-sm font-bold leading-tight">${opt.label}</div>
            <div class="text-xs opacity-75">${opt.sub}</div>
          </div>
        `;
        btn.addEventListener('click', () => {
          levelKey = opt.key;
          updateUI();
        });
        levelGrid.appendChild(btn);
      });
    }

    function updateUI() {
      renderControls();
      const res = getResult(sharedKey, levelKey);

      document.getElementById('resultTag').textContent = res.tag;
      document.getElementById('resultTitle').textContent = res.title;
      document.getElementById('resultSentence').textContent = res.sentence;

      // Subtle pop animation on update
      const card = document.getElementById('resultCard');
      card.classList.remove('pop-in');
      void card.offsetWidth;
      card.classList.add('pop-in');

      renderMiniTree(res);
    }

    // Initialize
    updateUI();
  </script>
</body>
</html>