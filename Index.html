# MoreIKnowTheLessIKnow.github.io
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DICE</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800;900&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; overflow-x: hidden; }
        
        /* Dice Container & Faces */
        .die {
            width: 72px;
            height: 72px;
            background-color: white;
            border-radius: 14px;
            box-shadow: inset 0 0 12px rgba(0,0,0,0.1), 0 6px 8px rgba(0,0,0,0.3);
            padding: 8px;
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            user-select: none;
        }

        .die-grid {
            width: 100%;
            height: 100%;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: repeat(3, 1fr);
        }

        .dot {
            width: 14px;
            height: 14px;
            background-color: #0f172a; /* slate-900 */
            border-radius: 50%;
            margin: auto;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.4);
        }

        /* Dot Layouts */
        .d-top-left { grid-row: 1; grid-column: 1; }
        .d-top-right { grid-row: 1; grid-column: 3; }
        .d-mid-left { grid-row: 2; grid-column: 1; }
        .d-center { grid-row: 2; grid-column: 2; }
        .d-mid-right { grid-row: 2; grid-column: 3; }
        .d-bot-left { grid-row: 3; grid-column: 1; }
        .d-bot-right { grid-row: 3; grid-column: 3; }

        /* States */
        .die.unrolled {
            background-color: transparent;
            border: 3px dashed rgba(167, 243, 208, 0.3);
            box-shadow: none;
            cursor: default;
        }
        
        .die.held {
            background-color: #fef08a; /* yellow-200 */
            box-shadow: 0 0 0 4px #eab308, 0 8px 12px rgba(0,0,0,0.4); 
            transform: translateY(-6px) scale(1.05);
        }
        
        .die.locked {
            background-color: #cbd5e1; /* slate-300 */
            cursor: not-allowed;
            opacity: 0.85;
            box-shadow: inset 0 0 8px rgba(0,0,0,0.2), 0 2px 4px rgba(0,0,0,0.2);
            transform: scale(0.95);
        }
        .die.locked .dot { background-color: #64748b; }

        /* Animations */
        @keyframes shake {
            0% { transform: rotate(0deg) translate(0, 0); }
            20% { transform: rotate(20deg) translate(3px, -3px); }
            40% { transform: rotate(-20deg) translate(-3px, 3px); }
            60% { transform: rotate(15deg) translate(2px, -2px); }
            80% { transform: rotate(-15deg) translate(-2px, 2px); }
            100% { transform: rotate(0deg) translate(0, 0); }
        }
        
        .rolling {
            animation: shake 0.4s ease-in-out;
            pointer-events: none;
        }

        /* Custom Scrollbar for scoreboard */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #111827; }
        ::-webkit-scrollbar-thumb { background: #374151; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #4b5563; }

    </style>
</head>
<body class="bg-emerald-900 text-white min-h-screen flex flex-col md:flex-row antialiased selection:bg-emerald-500">

    <!-- Toast Notification -->
    <div id="toast" class="fixed top-6 left-1/2 transform -translate-x-1/2 -translate-y-[150%] opacity-0 transition-all duration-300 z-50 bg-gray-900 text-emerald-300 px-8 py-4 rounded-2xl shadow-2xl font-bold border border-emerald-700 pointer-events-none text-center min-w-[280px] text-lg">
        Message
    </div>

    <!-- Turn Announcement Overlay -->
    <div id="turn-announcement" class="fixed inset-0 flex items-center justify-center pointer-events-none z-[60] opacity-0 transition-opacity duration-500 backdrop-blur-sm bg-black/40">
        <div id="turn-announcement-box" class="bg-emerald-900 border-[3px] border-amber-500 rounded-2xl p-5 md:p-7 shadow-[0_0_30px_rgba(245,158,11,0.5)] transform scale-50 transition-transform duration-500 ease-out">
            <h2 id="turn-announcement-text" class="text-3xl md:text-5xl font-black text-transparent bg-clip-text bg-gradient-to-b from-amber-200 to-amber-500 uppercase tracking-widest drop-shadow-lg text-center whitespace-nowrap">
                Player's Turn!
            </h2>
        </div>
    </div>

    <!-- Main Game Area -->
    <main class="flex-1 flex flex-col items-center p-4 md:p-8 relative justify-center min-h-[70vh]">
        <h1 class="text-4xl md:text-5xl font-black mb-6 tracking-tighter text-emerald-50 drop-shadow-lg">DICE</h1>

        <!-- Turn Dashboard -->
        <div class="bg-emerald-800 rounded-3xl p-6 shadow-2xl w-full max-w-lg mb-6 border border-emerald-700 relative overflow-hidden">
            <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-emerald-400 to-blue-500"></div>
            <h2 class="text-2xl font-black text-center text-emerald-100 uppercase tracking-wide" id="current-player-name">Player's Turn</h2>
            
            <div class="flex justify-between items-end mt-6 bg-emerald-900/50 p-4 rounded-2xl">
                <div>
                    <p class="text-xs text-emerald-400 uppercase tracking-widest font-bold mb-1">Turn Score</p>
                    <div class="text-4xl font-mono font-black text-white" id="turn-score-display">0</div>
                </div>
                <div class="text-right">
                    <p class="text-xs text-emerald-400 uppercase tracking-widest font-bold mb-1">Held Value</p>
                    <div class="text-2xl font-mono font-bold text-yellow-400" id="potential-score-display">+0</div>
                </div>
            </div>
        </div>

        <!-- Dice Table -->
        <div class="bg-emerald-700/40 w-full max-w-lg rounded-3xl p-8 shadow-inner mb-8 border-2 border-emerald-600/30 min-h-[220px] flex items-center justify-center backdrop-blur-sm">
            <div id="dice-container" class="flex flex-wrap justify-center gap-5">
                <!-- Dice injected via JS -->
            </div>
        </div>

        <!-- Action Controls -->
        <div class="flex gap-4 w-full max-w-lg">
            <button onclick="handleRoll()" id="btn-roll" class="flex-1 bg-blue-600 hover:bg-blue-500 text-white font-black py-4 rounded-2xl shadow-[0_6px_0_0_#1e3a8a] active:shadow-none active:translate-y-[6px] transition-all text-xl uppercase tracking-wider disabled:opacity-40 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-[0_6px_0_0_#1e3a8a]">
                Roll
            </button>
            <button onclick="handleBank()" id="btn-bank" class="flex-1 bg-amber-500 hover:bg-amber-400 text-amber-950 font-black py-4 rounded-2xl shadow-[0_6px_0_0_#92400e] active:shadow-none active:translate-y-[6px] transition-all text-xl uppercase tracking-wider disabled:opacity-40 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-[0_6px_0_0_#92400e]">
                Bank
            </button>
        </div>
    </main>

    <!-- Scoreboard Sidebar -->
    <aside class="w-full md:w-80 bg-gray-900 border-l border-gray-800 p-6 flex flex-col shadow-2xl z-10 min-h-[30vh] md:min-h-screen">
        <h3 class="text-lg font-black mb-6 text-gray-500 uppercase tracking-widest border-b border-gray-800 pb-4 flex justify-between">
            <span>Leaderboard</span>
            <span>🏁 10K</span>
        </h3>
        
        <div id="scoreboard" class="flex flex-col gap-3 overflow-y-auto pr-2">
            <!-- Scoreboard injected via JS -->
        </div>
        
        <div class="mt-auto pt-8 border-t border-gray-800">
            <div class="text-xs text-gray-400 space-y-2 font-medium">
                <p><span class="text-white font-bold">1</span> = 100 &nbsp; | &nbsp; <span class="text-white font-bold">5</span> = 50</p>
                <p>3 of a kind = Face x 100 (1s = 1000)</p>
                <p>3 Pairs = 1500 &nbsp; | &nbsp; 1-6 Straight = 1500</p>
                <p class="text-emerald-500 mt-2 font-bold">First to 10,000 wins!</p>
                <p class="text-amber-500 mt-1 font-bold text-[10px] uppercase tracking-wider">Must score 650 to get on board</p>
            </div>
        </div>
    </aside>

    <!-- Add Player Widget -->
    <div class="fixed bottom-4 right-4 bg-gray-900/90 backdrop-blur-md p-3 rounded-2xl border border-emerald-700/50 shadow-[0_8px_30px_rgb(0,0,0,0.5)] flex gap-2 z-50">
        <input type="text" id="new-player-name" placeholder="New player..." class="bg-gray-800 text-white px-4 py-2 rounded-xl border border-gray-700 focus:outline-none focus:border-emerald-500 w-32 md:w-48 text-sm placeholder-gray-500 transition-colors">
        <button onclick="addPlayer()" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-2 px-4 rounded-xl shadow-lg active:scale-95 transition-all text-sm uppercase tracking-wider">
            Add
        </button>
    </div>

    <script>
        // Game State
        const WINNING_SCORE = 10000;
        let players = [
            { name: 'Shayne', score: 0 },
            { name: 'Mawmaw', score: 0 }
        ];
        let currentPlayerIndex = 0;
        let turnScore = 0;
        // Dice states: 'unrolled', 'rolled', 'held', 'locked'
        let dice = Array(6).fill().map((_, id) => ({ id, value: 1, state: 'unrolled', rolling: false }));
        let isAnimating = false;
        let toastTimeout;
        let turnAnnouncementTimeout;

        // DOM Elements
        const diceContainer = document.getElementById('dice-container');
        const scoreboardEl = document.getElementById('scoreboard');
        const currentPlayerNameEl = document.getElementById('current-player-name');
        const turnScoreDisplay = document.getElementById('turn-score-display');
        const potentialScoreDisplay = document.getElementById('potential-score-display');
        const btnRoll = document.getElementById('btn-roll');
        const btnBank = document.getElementById('btn-bank');

        // Scoring Logic
        function getValidScore(diceVals) {
            if (diceVals.length === 0) return 0;
            let score = 0;
            const counts = {1:0, 2:0, 3:0, 4:0, 5:0, 6:0};
            diceVals.forEach(v => counts[v]++);

            // Check Straight (1,2,3,4,5,6)
            if (diceVals.length === 6 && counts[1]===1 && counts[2]===1 && counts[3]===1 && counts[4]===1 && counts[5]===1 && counts[6]===1) return 1500;

            // Check 3 Pairs
            let pairs = 0;
            for (let i = 1; i <= 6; i++) if (counts[i] === 2) pairs++;
            if (diceVals.length === 6 && pairs === 3) return 1500;

            // Standard Combinations
            for (let i = 1; i <= 6; i++) {
                let count = counts[i];
                if (count >= 3) {
                    let base = (i === 1) ? 1000 : i * 100;
                    score += base * Math.pow(2, count - 3); // 3 of kind = x1, 4 = x2, 5 = x4, etc.
                } else if (i === 1) {
                    score += count * 100;
                } else if (i === 5) {
                    score += count * 50;
                } else if (count > 0) {
                    // Contains a non-scoring die, so the entire selection is invalid
                    return 0; 
                }
            }
            return score;
        }

        // Detect Farkle (No possible points in the roll)
        function hasAnyScore(diceVals) {
            const counts = {1:0, 2:0, 3:0, 4:0, 5:0, 6:0};
            diceVals.forEach(v => counts[v]++);

            if (counts[1] > 0 || counts[5] > 0) return true;
            let pairs = 0;
            for (let i = 1; i <= 6; i++) {
                if (counts[i] >= 3) return true;
                if (counts[i] === 2) pairs++;
            }
            if (pairs === 3) return true;

            return false;
        }

        // UI Feedback
        function showToast(msg, duration = 3000) {
            const toast = document.getElementById('toast');
            toast.innerHTML = msg;
            toast.classList.remove('-translate-y-[150%]', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');
            clearTimeout(toastTimeout);
            if (duration > 0) {
                toastTimeout = setTimeout(() => {
                    toast.classList.remove('translate-y-0', 'opacity-100');
                    toast.classList.add('-translate-y-[150%]', 'opacity-0');
                }, duration);
            }
        }

        function showTurnAnnouncement(name) {
            const overlay = document.getElementById('turn-announcement');
            const box = document.getElementById('turn-announcement-box');
            const text = document.getElementById('turn-announcement-text');
            
            text.textContent = `${name}'s Turn!`;
            
            overlay.classList.remove('opacity-0');
            overlay.classList.add('opacity-100');
            box.classList.remove('scale-50');
            box.classList.add('scale-100');
            
            clearTimeout(turnAnnouncementTimeout);
            turnAnnouncementTimeout = setTimeout(() => {
                overlay.classList.remove('opacity-100');
                overlay.classList.add('opacity-0');
                box.classList.remove('scale-100');
                box.classList.add('scale-50');
            }, 2000);
        }

        function getDotsHTML(value) {
            switch(value) {
                case 1: return `<div class="dot d-center"></div>`;
                case 2: return `<div class="dot d-top-right"></div><div class="dot d-bot-left"></div>`;
                case 3: return `<div class="dot d-top-right"></div><div class="dot d-center"></div><div class="dot d-bot-left"></div>`;
                case 4: return `<div class="dot d-top-left"></div><div class="dot d-top-right"></div><div class="dot d-bot-left"></div><div class="dot d-bot-right"></div>`;
                case 5: return `<div class="dot d-top-left"></div><div class="dot d-top-right"></div><div class="dot d-center"></div><div class="dot d-bot-left"></div><div class="dot d-bot-right"></div>`;
                case 6: return `<div class="dot d-top-left"></div><div class="dot d-mid-left"></div><div class="dot d-bot-left"></div><div class="dot d-top-right"></div><div class="dot d-mid-right"></div><div class="dot d-bot-right"></div>`;
                default: return '';
            }
        }

        function updateUI() {
            // Render Dice
            diceContainer.innerHTML = dice.map(d => {
                const isUnrolled = d.state === 'unrolled';
                const content = isUnrolled ? '' : `<div class="die-grid">${getDotsHTML(d.value)}</div>`;
                return `
                    <div class="die ${d.state} ${d.rolling ? 'rolling' : ''}" onclick="toggleDie(${d.id})">
                        ${content}
                    </div>
                `;
            }).join('');

            // Render Scoreboard
            scoreboardEl.innerHTML = players.map((p, i) => `
                <div class="p-3 rounded-xl border ${i === currentPlayerIndex ? 'bg-emerald-900/50 border-emerald-500 shadow-[0_0_15px_rgba(16,185,129,0.2)]' : 'bg-gray-800 border-gray-700 opacity-70'} flex justify-between items-center transition-all">
                    <div class="flex items-center gap-2">
                        <button onclick="removePlayer(${i})" class="text-gray-500 hover:text-red-400 transition-colors text-sm px-1 active:scale-90" title="Remove ${p.name}">✖</button>
                        <span class="font-bold ${i === currentPlayerIndex ? 'text-emerald-400' : 'text-gray-300'}">${p.name}</span>
                    </div>
                    <span class="font-mono text-lg ${i === currentPlayerIndex ? 'text-white' : 'text-gray-400'}">${p.score.toLocaleString()}</span>
                </div>
            `).join('');

            // Update Dash
            currentPlayerNameEl.textContent = `${players[currentPlayerIndex].name}'s Turn`;
            turnScoreDisplay.textContent = turnScore.toLocaleString();

            // Calculate potential score of held dice
            let heldVals = dice.filter(d => d.state === 'held').map(d => d.value);
            let potentialScore = getValidScore(heldVals);
            
            if (heldVals.length > 0) {
                if (potentialScore > 0) {
                    potentialScoreDisplay.innerHTML = `+${potentialScore.toLocaleString()}`;
                    potentialScoreDisplay.className = "text-2xl font-mono font-bold text-emerald-400";
                } else {
                    potentialScoreDisplay.innerHTML = "Invalid!";
                    potentialScoreDisplay.className = "text-xl font-bold text-red-400 animate-pulse mt-1";
                }
            } else {
                potentialScoreDisplay.innerHTML = `+0`;
                potentialScoreDisplay.className = "text-2xl font-mono font-bold text-gray-500";
            }

            // Update Buttons Logic
            let hasActiveDice = dice.some(d => d.state === 'rolled' || d.state === 'held');
            let canRoll = false;
            let canBank = false;
            let needsToGetOnBoard = players[currentPlayerIndex].score === 0;
            let currentTurnTotal = turnScore + potentialScore;

            if (!hasActiveDice && turnScore === 0) {
                // Initial state
                canRoll = true;
            } else {
                // Mid-turn
                if (heldVals.length > 0 && potentialScore > 0) {
                    canRoll = true;
                    if (!needsToGetOnBoard || currentTurnTotal >= 650) {
                        canBank = true;
                    }
                }
            }

            // Update bank button text if needed
            if (needsToGetOnBoard && currentTurnTotal < 650 && hasActiveDice) {
                btnBank.innerHTML = `Bank<br><span class="text-xs normal-case tracking-normal opacity-80">(Need 650)</span>`;
            } else {
                btnBank.innerHTML = "Bank";
            }

            btnRoll.disabled = !canRoll || isAnimating;
            btnBank.disabled = !canBank || isAnimating;
        }

        function toggleDie(id) {
            if (isAnimating) return;
            let die = dice.find(d => d.id === id);
            if (die.state === 'rolled') die.state = 'held';
            else if (die.state === 'held') die.state = 'rolled';
            updateUI();
        }

        function handleRoll() {
            if (isAnimating || btnRoll.disabled) return;

            let hasActiveDice = dice.some(d => d.state === 'rolled' || d.state === 'held');
            let heldDice = dice.filter(d => d.state === 'held');

            // If mid-turn, validate and lock held dice
            if (hasActiveDice) {
                let score = getValidScore(heldDice.map(d=>d.value));
                if (score === 0) {
                    showToast("⚠️ Invalid dice combination selected!");
                    return;
                }
                turnScore += score;
                heldDice.forEach(d => d.state = 'locked');
            }

            // Hot Dice Check
            if (dice.every(d => d.state === 'locked')) {
                dice.forEach(d => d.state = 'unrolled');
                showToast("🔥 HOT DICE! Keep rolling! 🔥", 2000);
            }

            // Prepare dice to roll
            let diceToRoll = dice.filter(d => d.state === 'unrolled' || d.state === 'rolled');
            isAnimating = true;
            
            diceToRoll.forEach(d => {
                d.value = Math.floor(Math.random() * 6) + 1;
                d.st
