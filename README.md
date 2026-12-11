# Shadow-Arena
Shadow Arena — standalone 2D martial arts tournament fighter built with HTML Canvas and Web Audio.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Shadow Dojo — Monkey King Tournament</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Inter:wght@600;800;900&display=swap');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #07050a;
            font-family: 'Inter', system-ui, sans-serif;
            color: #f8fafc;
            touch-action: none;
        }

        #game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
            overflow: hidden;
            background: #07050a;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* ================= HUD ================= */
        #hud {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: clamp(8px, 1.8vw, 18px) clamp(10px, 2.5vw, 28px);
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 10px;
            pointer-events: none;
            z-index: 10;
        }

        .fighter-hud {
            flex: 1;
            max-width: 41%;
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .fighter-hud.right {
            align-items: flex-end;
        }

        .name-row {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
            font-family: 'Cinzel', serif;
            font-weight: 900;
            font-size: clamp(11px, 1.6vw, 18px);
            letter-spacing: 1.2px;
            text-shadow: 0 2px 8px rgba(0, 0, 0, 0.95);
        }

        .fighter-hud.right .name-row {
            flex-direction: row-reverse;
        }

        .armor-badge {
            font-family: 'Inter', sans-serif;
            font-size: clamp(9px, 1vw, 11px);
            font-weight: 800;
            padding: 2px 7px;
            border-radius: 999px;
            background: rgba(15, 23, 42, 0.8);
            border: 1px solid rgba(251, 191, 36, 0.65);
            color: #fde047;
            letter-spacing: 0.6px;
        }

        .armor-badge.enemy {
            border-color: rgba(248, 113, 113, 0.75);
            color: #fca5a5;
        }

        .bar-shell {
            width: 100%;
            height: clamp(14px, 2.2vw, 22px);
            background: rgba(9, 9, 15, 0.85);
            border: 2px solid rgba(255, 255, 255, 0.25);
            border-radius: 10px;
            overflow: hidden;
            position: relative;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.65), inset 0 2px 6px rgba(0, 0, 0, 0.8);
        }

        .hp-damage {
            position: absolute;
            top: 0;
            bottom: 0;
            width: 100%;
            background: #f8fafc;
            transition: width 0.35s ease-out;
        }

        .fighter-hud.right .hp-damage,
        .fighter-hud.right .hp-fill,
        .fighter-hud.right .energy-fill {
            right: 0;
            left: auto;
        }

        .hp-fill {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 0;
            width: 100%;
            background: linear-gradient(90deg, #b91c1c, #ef4444, #f59e0b);
            transition: width 0.08s linear;
        }

        .fighter-hud.left .hp-fill {
            background: linear-gradient(90deg, #d97706, #f59e0b, #fde047);
        }

        .energy-shell {
            width: 82%;
            height: clamp(8px, 1.2vw, 12px);
            background: rgba(9, 9, 18, 0.85);
            border: 1.5px solid rgba(192, 132, 252, 0.45);
            border-radius: 999px;
            overflow: hidden;
            position: relative;
        }

        .energy-fill {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 0;
            width: 0%;
            background: linear-gradient(90deg, #7e22ce, #c026d3, #38bdf8);
            box-shadow: 0 0 12px rgba(192, 38, 211, 0.85);
            transition: width 0.1s linear;
        }

        .energy-ready {
            animation: energyPulse 0.8s infinite alternate;
        }

        @keyframes energyPulse {
            from { filter: brightness(1); }
            to { filter: brightness(1.45); }
        }

        .round-orbs {
            display: flex;
            gap: 7px;
            margin-top: 2px;
        }

        .orb {
            width: clamp(11px, 1.5vw, 15px);
            height: clamp(11px, 1.5vw, 15px);
            border-radius: 50%;
            border: 2px solid rgba(255, 255, 255, 0.45);
            background: rgba(0, 0, 0, 0.55);
            transition: all 0.3s ease;
        }

        .orb.won-p1 {
            background: radial-gradient(circle, #fef08a, #f59e0b);
            border-color: #fef08a;
            box-shadow: 0 0 12px #f59e0b;
        }

        .orb.won-p2 {
            background: radial-gradient(circle, #fda4af, #dc2626);
            border-color: #fda4af;
            box-shadow: 0 0 12px #ef4444;
        }

        /* Center Timer & Stage Info */
        #center-hud {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            min-width: clamp(68px, 10vw, 110px);
        }

        #stage-badge {
            font-size: clamp(9px, 1.1vw, 12px);
            font-weight: 800;
            letter-spacing: 1.5px;
            color: #fde047;
            background: rgba(0, 0, 0, 0.65);
            border: 1px solid rgba(250, 204, 21, 0.45);
            padding: 2px 10px;
            border-radius: 999px;
            text-transform: uppercase;
            white-space: nowrap;
        }

        #timer-box {
            font-family: 'Cinzel', serif;
            font-size: clamp(22px, 3.6vw, 38px);
            font-weight: 900;
            line-height: 1;
            color: #ffffff;
            text-shadow: 0 0 16px rgba(251, 191, 36, 0.7), 0 3px 6px rgba(0, 0, 0, 0.9);
            background: rgba(10, 10, 18, 0.72);
            border: 2px solid rgba(255, 255, 255, 0.25);
            border-radius: 12px;
            padding: 4px 12px;
        }

        #top-actions {
            display: flex;
            gap: 6px;
            pointer-events: auto;
            margin-top: 2px;
        }

        .mini-btn {
            background: rgba(15, 23, 42, 0.8);
            color: #f8fafc;
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 8px;
            padding: 4px 9px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
            transition: transform 0.15s, background 0.15s;
        }

        .mini-btn:hover {
            background: rgba(51, 65, 85, 0.95);
            transform: scale(1.06);
        }

        /* ================= ANNOUNCEMENTS & POPUPS ================= */
        #announcement {
            position: absolute;
            top: 44%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0.6);
            font-family: 'Cinzel', serif;
            font-size: clamp(32px, 6.5vw, 76px);
            font-weight: 900;
            letter-spacing: 5px;
            color: #fffbeb;
            text-align: center;
            text-shadow: 0 0 30px rgba(245, 158, 11, 0.95), 0 6px 0 #78350f, 0 12px 30px rgba(0, 0, 0, 0.95);
            pointer-events: none;
            opacity: 0;
            transition: opacity 0.25s ease, transform 0.25s cubic-bezier(0.2, 1.3, 0.4, 1);
            z-index: 20;
            white-space: nowrap;
        }

        #announcement.show {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1);
        }

        /* Animated Impact Callout Pop-up (HARD HIT / BRUTAL / INSANE HIT) */
        #impact-callout {
            position: absolute;
            top: 28%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0.3) rotate(-6deg);
            font-weight: 900;
            font-style: italic;
            letter-spacing: 5px;
            text-transform: uppercase;
            pointer-events: none;
            z-index: 22;
            opacity: 0;
            white-space: nowrap;
            text-align: center;
        }

        #impact-callout.pop-active {
            animation: calloutPop 0.95s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        #impact-callout.tier-hard {
            font-size: clamp(28px, 5vw, 54px);
            color: #fef08a;
            text-shadow: 0 0 18px rgba(245, 158, 11, 0.95), 0 4px 0 #78350f, 0 8px 20px rgba(0, 0, 0, 0.85);
        }

        #impact-callout.tier-brutal {
            font-size: clamp(36px, 6.5vw, 68px);
            color: #fb923c;
            text-shadow: 0 0 28px rgba(239, 68, 68, 1), 0 5px 0 #7f1d1d, 0 10px 28px rgba(0, 0, 0, 0.95);
        }

        #impact-callout.tier-insane {
            font-size: clamp(42px, 7.8vw, 84px);
            background: linear-gradient(180deg, #ffffff 0%, #f0abfc 45%, #ef4444 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 22px rgba(217, 70, 239, 0.95)) drop-shadow(0 5px 0 rgba(88, 28, 135, 0.95));
        }

        @keyframes calloutPop {
            0%   { opacity: 0; transform: translate(-50%, -50%) scale(0.25) rotate(-10deg); }
            18%  { opacity: 1; transform: translate(-50%, -50%) scale(1.22) rotate(3deg); }
            34%  { opacity: 1; transform: translate(-50%, -50%) scale(0.96) rotate(-2deg); }
            75%  { opacity: 1; transform: translate(-50%, -54%) scale(1.04) rotate(0deg); }
            100% { opacity: 0; transform: translate(-50%, -68%) scale(1.18) rotate(2deg); }
        }

        /* ================= OVERLAYS ================= */
        .overlay {
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at center, rgba(24, 12, 34, 0.86), rgba(5, 3, 8, 0.96));
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            z-index: 30;
            text-align: center;
            backdrop-filter: blur(6px);
        }

        .overlay.hidden {
            display: none;
        }

        .title-logo {
            font-family: 'Cinzel', serif;
            font-size: clamp(30px, 6vw, 66px);
            font-weight: 900;
            letter-spacing: 4px;
            background: linear-gradient(180deg, #fef08a 0%, #f59e0b 55%, #dc2626 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 6px 22px rgba(245, 158, 11, 0.45));
            margin-bottom: 6px;
        }

        .subtitle {
            font-size: clamp(13px, 1.8vw, 17px);
            color: #cbd5e1;
            max-width: 650px;
            margin-bottom: 18px;
            line-height: 1.5;
        }

        .diff-row {
            display: flex;
            gap: 10px;
            margin-bottom: 18px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .diff-btn {
            padding: 9px 18px;
            border-radius: 999px;
            border: 2px solid rgba(255, 255, 255, 0.25);
            background: rgba(15, 23, 42, 0.75);
            color: #e2e8f0;
            font-weight: 800;
            font-size: 13px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .diff-btn.active {
            background: linear-gradient(135deg, #f59e0b, #b91c1c);
            border-color: #fde047;
            color: #ffffff;
            box-shadow: 0 0 18px rgba(245, 158, 11, 0.65);
        }

        .primary-btn {
            padding: 14px 36px;
            border-radius: 14px;
            border: 2px solid #fde047;
            background: linear-gradient(135deg, #f59e0b, #dc2626);
            color: #ffffff;
            font-family: 'Cinzel', serif;
            font-size: clamp(16px, 2.2vw, 22px);
            font-weight: 900;
            letter-spacing: 2px;
            cursor: pointer;
            box-shadow: 0 8px 26px rgba(220, 38, 38, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.4);
            transition: transform 0.18s, box-shadow 0.18s;
        }

        .primary-btn:hover {
            transform: translateY(-2px) scale(1.04);
            box-shadow: 0 12px 32px rgba(245, 158, 11, 0.7);
        }

        .primary-btn:active {
            transform: scale(0.97);
        }

        .controls-card {
            margin-top: 20px;
            background: rgba(15, 23, 42, 0.72);
            border: 1px solid rgba(255, 255, 255, 0.16);
            border-radius: 14px;
            padding: 12px 18px;
            max-width: 720px;
            width: 100%;
            font-size: clamp(11px, 1.3vw, 13px);
            color: #cbd5e1;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
            gap: 8px 14px;
            text-align: left;
        }

        .controls-card b {
            color: #fde047;
        }

        /* ================= TOUCH / ON-SCREEN CONTROLS ================= */
        #controls-bar {
            position: absolute;
            bottom: clamp(8px, 1.8vh, 18px);
            left: 0;
            width: 100%;
            padding: 0 clamp(10px, 2.2vw, 24px);
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            pointer-events: none;
            z-index: 15;
        }

        .ctrl-cluster {
            display: flex;
            gap: clamp(6px, 1.2vw, 12px);
            align-items: center;
            pointer-events: auto;
        }

        .action-grid {
            display: flex;
            flex-direction: column;
            gap: 7px;
            align-items: flex-end;
            pointer-events: auto;
        }

        .btn-row {
            display: flex;
            gap: clamp(6px, 1.1vw, 10px);
        }

        .game-btn {
            min-width: clamp(46px, 6.2vw, 62px);
            height: clamp(44px, 5.8vw, 56px);
            padding: 0 10px;
            border-radius: 14px;
            border: 2px solid rgba(255, 255, 255, 0.28);
            background: linear-gradient(180deg, rgba(30, 41, 59, 0.85), rgba(15, 23, 42, 0.92));
            color: #f8fafc;
            font-weight: 800;
            font-size: clamp(11px, 1.25vw, 13px);
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.55);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            line-height: 1.1;
            transition: transform 0.08s, filter 0.1s;
        }

        .game-btn small {
            font-size: 9px;
            opacity: 0.72;
            font-weight: 700;
        }

        .game-btn:active, .game-btn.pressed {
            transform: scale(0.92);
            filter: brightness(1.3);
        }

        .btn-atk {
            border-color: rgba(251, 191, 36, 0.65);
            background: linear-gradient(180deg, rgba(180, 83, 9, 0.85), rgba(120, 53, 15, 0.92));
        }

        .btn-sp {
            border-color: rgba(216, 180, 254, 0.7);
            background: linear-gradient(180deg, rgba(126, 34, 206, 0.85), rgba(88, 28, 135, 0.95));
            opacity: 0.52;
        }

        .btn-sp.ready {
            opacity: 1;
            box-shadow: 0 0 16px rgba(192, 38, 211, 0.85);
            border-color: #f0abfc;
        }

        @media (max-width: 640px) {
            .controls-card { display: none; }
            .game-btn { min-width: 44px; height: 42px; font-size: 10px; padding: 0 6px; }
        }
    </style>
</head>
<body>
    <div id="game-container">
        <canvas id="gameCanvas"></canvas>

        <!-- HUD -->
        <div id="hud">
            <div class="fighter-hud left">
                <div class="name-row">
                    <span id="p1-name">MONKEY KING</span>
                    <span id="p1-armor" class="armor-badge">ARMOR LV.1</span>
                </div>
                <div class="bar-shell">
                    <div id="p1-hp-dmg" class="hp-damage"></div>
                    <div id="p1-hp" class="hp-fill"></div>
                </div>
                <div class="energy-shell">
                    <div id="p1-energy" class="energy-fill"></div>
                </div>
                <div class="round-orbs">
                    <div id="p1-orb-1" class="orb"></div>
                    <div id="p1-orb-2" class="orb"></div>
                </div>
            </div>

            <div id="center-hud">
                <div id="stage-badge">STAGE 1 / 10</div>
                <div id="timer-box">99</div>
                <div id="top-actions">
                    <button id="mute-btn" class="mini-btn" title="Toggle Sound">🔊 SFX</button>
                    <button id="restart-btn" class="mini-btn" title="Main Menu">☰ MENU</button>
                </div>
            </div>

            <div class="fighter-hud right">
                <div class="name-row">
                    <span id="p2-name">CRIMSON KATANA</span>
                    <span id="p2-armor" class="armor-badge enemy">ARMOR LV.1</span>
                </div>
                <div class="bar-shell">
                    <div id="p2-hp-dmg" class="hp-damage"></div>
                    <div id="p2-hp" class="hp-fill"></div>
                </div>
                <div class="energy-shell">
                    <div id="p2-energy" class="energy-fill"></div>
                </div>
                <div class="round-orbs">
                    <div id="p2-orb-1" class="orb"></div>
                    <div id="p2-orb-2" class="orb"></div>
                </div>
            </div>
        </div>

        <!-- Center Announcement -->
        <div id="announcement">ROUND 1</div>

        <!-- Dynamic Impact Callout Pop-up -->
        <div id="impact-callout"></div>

        <!-- Start Screen Overlay -->
        <div id="start-overlay" class="overlay">
            <div class="title-logo">SHADOW DOJO</div>
            <div class="subtitle">
                Play as the <b>Monkey King</b> in a <b>10-Stage Shadow Tournament</b>. Win <b>2 rounds</b> to advance—every opponent grows stronger with upgraded armor, deadlier weapons, and slow-motion special attacks!
            </div>
            <div class="diff-row">
                <button class="diff-btn active" data-diff="normal">WARRIOR (NORMAL)</button>
                <button class="diff-btn" data-diff="hard">MASTER (HARD)</button>
                <button class="diff-btn" data-diff="insane">SHADOW GOD (INSANE)</button>
            </div>
            <button id="start-btn" class="primary-btn">ENTER TOURNAMENT</button>
            <div class="controls-card">
                <div><b>A / D</b> or <b>← / →</b> : Move</div>
                <div><b>W / ↑</b> : Jump &nbsp;|&nbsp; <b>S / ↓</b> : Block</div>
                <div><b>J</b> : Punch &nbsp;|&nbsp; <b>K</b> : Kick &nbsp;|&nbsp; <b>L</b> : Bo Staff</div>
                <div><b>SPACE / U</b> : Shadow Dash (50%)</div>
                <div><b>E / I</b> : Cyclone Spin (75%)</div>
                <div><b>Q / O</b> : Sky Shatter (100%)</div>
            </div>
        </div>

        <!-- Stage Promotion / Match End Overlay -->
        <div id="result-overlay" class="overlay hidden">
            <div id="result-title" class="title-logo">STAGE CLEARED!</div>
            <div id="result-sub" class="subtitle">You defeated Crimson Katana and earned promotion!</div>
            <button id="result-btn" class="primary-btn">NEXT OPPONENT</button>
        </div>

        <!-- On-Screen Touch & Mouse Controls -->
        <div id="controls-bar">
            <div class="ctrl-cluster">
                <button class="game-btn" data-key="left">◀<small>A</small></button>
                <button class="game-btn" data-key="down">🛡<small>BLK</small></button>
                <button class="game-btn" data-key="up">▲<small>JMP</small></button>
                <button class="game-btn" data-key="right">▶<small>D</small></button>
            </div>
            <div class="action-grid">
                <div class="btn-row">
                    <button id="btn-sp1" class="game-btn btn-sp" data-action="shadowStrike">⚡DASH<small>50%</small></button>
                    <button id="btn-sp2" class="game-btn btn-sp" data-action="cyclone">🌀SPIN<small>75%</small></button>
                    <button id="btn-sp3" class="game-btn btn-sp" data-action="ultimate">💥SHATTER<small>100%</small></button>
                </div>
                <div class="btn-row">
                    <button class="game-btn btn-atk" data-action="punch">👊PUNCH<small>J</small></button>
                    <button class="game-btn btn-atk" data-action="kick">🦶KICK<small>K</small></button>
                    <button class="game-btn btn-atk" data-action="weapon">🏑STAFF<small>L</small></button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // 1. SYNTHESIZED WEB AUDIO ENGINE (STUDIO MASTERED)
        // ==========================================
        class SoundEngine {
            constructor() {
                this.ctx = null;
                this.master = null;
                this.muted = false;
            }

            init() {
                try {
                    if (!this.ctx) {
                        const AudioCtx = window.AudioContext || window.webkitAudioContext;
                        if (AudioCtx) {
                            this.ctx = new AudioCtx();
                            const compressor = this.ctx.createDynamicsCompressor();
                            compressor.threshold.value = -14;
                            compressor.knee.value = 18;
                            compressor.ratio.value = 8;
                            compressor.attack.value = 0.003;
                            compressor.release.value = 0.16;

                            const masterGain = this.ctx.createGain();
                            masterGain.gain.value = 0.92;

                            compressor.connect(masterGain);
                            masterGain.connect(this.ctx.destination);
                            this.master = compressor;
                        }
                    }
                    if (this.ctx && this.ctx.state === 'suspended') {
                        this.ctx.resume();
                    }
                } catch (e) {
                    // Fail silently if audio context is blocked
                }
            }

            toggleMute() {
                this.muted = !this.muted;
                return this.muted;
            }

            createNoiseBuffer(duration = 0.2) {
                const len = Math.floor(this.ctx.sampleRate * duration);
                const buffer = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < len; i++) data[i] = Math.random() * 2 - 1;
                return buffer;
            }

            playWhoosh(pitch = 1) {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;
                const noise = this.ctx.createBufferSource();
                noise.buffer = this.createNoiseBuffer(0.18);

                const filter = this.ctx.createBiquadFilter();
                filter.type = 'bandpass';
                filter.frequency.setValueAtTime(360 * pitch, now);
                filter.frequency.exponentialRampToValueAtTime(1850 * pitch, now + 0.055);
                filter.frequency.exponentialRampToValueAtTime(180 * pitch, now + 0.17);
                filter.Q.value = 2.0;

                const gain = this.ctx.createGain();
                gain.gain.setValueAtTime(0.01, now);
                gain.gain.linearRampToValueAtTime(0.32, now + 0.035);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.17);

                noise.connect(filter);
                filter.connect(gain);
                gain.connect(this.master);
                noise.start(now);
            }

            playSlash() {
                if (this.muted || !this.ctx || !this.master) return;
                this.playWhoosh(1.6);
                const now = this.ctx.currentTime;

                [1380, 2150].forEach((startFreq, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = idx === 0 ? 'sawtooth' : 'triangle';
                    osc.frequency.setValueAtTime(startFreq, now);
                    osc.frequency.exponentialRampToValueAtTime(startFreq * 0.24, now + 0.19);

                    const filter = this.ctx.createBiquadFilter();
                    filter.type = 'highpass';
                    filter.frequency.value = 850;

                    gain.gain.setValueAtTime(idx === 0 ? 0.16 : 0.1, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);

                    osc.connect(filter);
                    filter.connect(gain);
                    gain.connect(this.master);
                    osc.start(now);
                    osc.stop(now + 0.21);
                });
            }

            playHit(heavy = false) {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;

                const sub = this.ctx.createOscillator();
                const subGain = this.ctx.createGain();
                sub.type = 'sine';
                sub.frequency.setValueAtTime(heavy ? 165 : 210, now);
                sub.frequency.exponentialRampToValueAtTime(heavy ? 32 : 48, now + (heavy ? 0.22 : 0.12));

                subGain.gain.setValueAtTime(heavy ? 0.65 : 0.42, now);
                subGain.gain.exponentialRampToValueAtTime(0.001, now + (heavy ? 0.24 : 0.13));

                sub.connect(subGain);
                subGain.connect(this.master);
                sub.start(now);
                sub.stop(now + (heavy ? 0.25 : 0.14));

                const crack = this.ctx.createBufferSource();
                crack.buffer = this.createNoiseBuffer(0.09);
                const bp = this.ctx.createBiquadFilter();
                bp.type = 'bandpass';
                bp.frequency.value = heavy ? 1150 : 1650;
                bp.Q.value = 0.9;

                const crackGain = this.ctx.createGain();
                crackGain.gain.setValueAtTime(heavy ? 0.45 : 0.28, now);
                crackGain.gain.exponentialRampToValueAtTime(0.001, now + 0.085);

                crack.connect(bp);
                bp.connect(crackGain);
                crackGain.connect(this.master);
                crack.start(now);
            }

            playBrutalHit() {
                if (this.muted || !this.ctx || !this.master) return;
                this.playHit(true);
                const now = this.ctx.currentTime;

                const boom = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                boom.type = 'sawtooth';
                boom.frequency.setValueAtTime(115, now);
                boom.frequency.exponentialRampToValueAtTime(28, now + 0.36);

                const lp = this.ctx.createBiquadFilter();
                lp.type = 'lowpass';
                lp.frequency.setValueAtTime(700, now);
                lp.frequency.exponentialRampToValueAtTime(90, now + 0.36);

                gain.gain.setValueAtTime(0.55, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.38);

                boom.connect(lp);
                lp.connect(gain);
                gain.connect(this.master);
                boom.start(now);
                boom.stop(now + 0.4);
            }

            playInsaneHit() {
                if (this.muted || !this.ctx || !this.master) return;
                this.playBrutalHit();
                this.playSlowMoDrop();
                const now = this.ctx.currentTime;

                [520, 780, 1170].forEach((freq, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now);
                    osc.frequency.exponentialRampToValueAtTime(freq * 0.72, now + 0.55);
                    gain.gain.setValueAtTime(0.14 / (idx + 1), now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.58);
                    osc.connect(gain);
                    gain.connect(this.master);
                    osc.start(now);
                    osc.stop(now + 0.6);
                });
            }

            playSlowMoDrop() {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(140, now);
                osc.frequency.exponentialRampToValueAtTime(30, now + 0.52);

                gain.gain.setValueAtTime(0.65, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.56);

                osc.connect(gain);
                gain.connect(this.master);
                osc.start(now);
                osc.stop(now + 0.58);
            }

            playBlock() {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;
                [920, 1480, 2340, 3120].forEach((freq, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = idx % 2 === 0 ? 'square' : 'triangle';
                    osc.frequency.setValueAtTime(freq, now);
                    osc.frequency.exponentialRampToValueAtTime(freq * 0.94, now + 0.22);
                    gain.gain.setValueAtTime(0.11 / (idx + 1), now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
                    osc.connect(gain);
                    gain.connect(this.master);
                    osc.start(now);
                    osc.stop(now + 0.23);
                });
            }

            playShadowStrike() {
                if (this.muted || !this.ctx || !this.master) return;
                this.playSlowMoDrop();
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(90, now);
                osc.frequency.exponentialRampToValueAtTime(520, now + 0.14);
                osc.frequency.exponentialRampToValueAtTime(50, now + 0.45);

                const filter = this.ctx.createBiquadFilter();
                filter.type = 'lowpass';
                filter.frequency.setValueAtTime(2200, now);
                filter.frequency.exponentialRampToValueAtTime(180, now + 0.45);

                gain.gain.setValueAtTime(0.36, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.48);

                osc.connect(filter);
                filter.connect(gain);
                gain.connect(this.master);
                osc.start(now);
                osc.stop(now + 0.5);
            }

            playCyclone() {
                if (this.muted || !this.ctx || !this.master) return;
                this.playSlowMoDrop();
                for (let i = 0; i < 3; i++) {
                    setTimeout(() => this.playWhoosh(1.25 + i * 0.25), i * 110);
                }
            }

            playUltimate() {
                if (this.muted || !this.ctx || !this.master) return;
                this.playSlowMoDrop();
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(210, now);
                osc.frequency.exponentialRampToValueAtTime(28, now + 0.72);

                const filter = this.ctx.createBiquadFilter();
                filter.type = 'lowpass';
                filter.frequency.setValueAtTime(1800, now);
                filter.frequency.exponentialRampToValueAtTime(100, now + 0.72);

                gain.gain.setValueAtTime(0.48, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.75);

                osc.connect(filter);
                filter.connect(gain);
                gain.connect(this.master);
                osc.start(now);
                osc.stop(now + 0.78);
            }

            playGong() {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;
                [110, 146.8, 220, 311.1, 440, 587.3].forEach((f, i) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = i % 2 === 0 ? 'sine' : 'triangle';
                    osc.frequency.setValueAtTime(f, now);
                    gain.gain.setValueAtTime(0.22 / (i + 1), now);
                    gain.gain.exponentialRampToValueAtTime(0.0008, now + 2.0);
                    osc.connect(gain);
                    gain.connect(this.master);
                    osc.start(now);
                    osc.stop(now + 2.05);
                });
            }

            playVictoryEmote(isHero = true) {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;
                const notes = isHero ? [293.66, 369.99, 440, 587.33] : [220, 207.65, 185, 146.83];
                notes.forEach((freq, i) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = isHero ? 'triangle' : 'sawtooth';
                    osc.frequency.setValueAtTime(freq, now + i * 0.1);
                    gain.gain.setValueAtTime(isHero ? 0.2 : 0.13, now + i * 0.1);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.1 + 0.55);
                    osc.connect(gain);
                    gain.connect(this.master);
                    osc.start(now + i * 0.1);
                    osc.stop(now + i * 0.1 + 0.58);
                });
            }

            playPromotion() {
                if (this.muted || !this.ctx || !this.master) return;
                const now = this.ctx.currentTime;
                [330, 440, 554.37, 659.25, 880].forEach((freq, i) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now + i * 0.085);
                    gain.gain.setValueAtTime(0.18, now + i * 0.085);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.085 + 0.55);
                    osc.connect(gain);
                    gain.connect(this.master);
                    osc.start(now + i * 0.085);
                    osc.stop(now + i * 0.085 + 0.6);
                });
            }
        }

        const sound = new SoundEngine();

        // ==========================================
        // 2. CANVAS & WORLD COORDINATE SETUP
        // ==========================================
        const WORLD_W = 1280;
        const WORLD_H = 720;
        const GROUND_Y = 595;
        const STAGE_LEFT = 90;
        const STAGE_RIGHT = WORLD_W - 90;

        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        let scale = 1, offsetX = 0, offsetY = 0;

        function resizeCanvas() {
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            const w = window.innerWidth;
            const h = window.innerHeight;
            canvas.width = Math.floor(w * dpr);
            canvas.height = Math.floor(h * dpr);
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

            const sx = w / WORLD_W;
            const sy = h / WORLD_H;
            scale = Math.max(sx, sy);
            // Keep fighters always framed cleanly on narrow mobile screens
            if (w / h < 1.2) scale = Math.min(sx * 1.18, sy);
            offsetX = (w - WORLD_W * scale) * 0.5;
            offsetY = (h - WORLD_H * scale) * 0.5;
        }
        window.addEventListener('resize', resizeCanvas);

        // ==========================================
        // 3. HERO & 10-STAGE TOURNAMENT ROSTER
        // ==========================================
        const HERO_CONFIG = {
            name: 'MONKEY KING',
            weapon: 'staff',
            hair: 'monkey',
            accentColor: '#fbbf24',
            eyeColor: '#fde047',
            hasTail: true,
            armorLevel: 1,
            maxHp: 130,
            speed: 350,
            muscleScale: 1.08
        };

        const TOURNAMENT_STAGES = [
            {
                name: 'CRIMSON KATANA',
                stageName: 'SUNSET DOJO',
                weapon: 'katana',
                hair: 'bob',
                accentColor: '#ef4444',
                eyeColor: '#fca5a5',
                armorLevel: 1,
                maxHp: 115,
                speed: 315,
                aiLevel: 0.45,
                muscleScale: 0.96,
                skyTop: '#260812', skyMid: '#7f1d1d', skyBot: '#ea580c', sun: '#fef08a', petal: '#fda4af'
            },
            {
                name: 'VIOLET SPEAR',
                stageName: 'TWILIGHT PAGODA',
                weapon: 'spear',
                hair: 'ponytail',
                accentColor: '#c084fc',
                eyeColor: '#e9d5ff',
                armorLevel: 1,
                maxHp: 125,
                speed: 325,
                aiLevel: 0.52,
                muscleScale: 0.98,
                skyTop: '#140826', skyMid: '#4c1d95', skyBot: '#9333ea', sun: '#f5d0fe', petal: '#e9d5ff'
            },
            {
                name: 'FROST SICKLE',
                stageName: 'FROZEN PEAK',
                weapon: 'sickle',
                hair: 'topknot',
                accentColor: '#38bdf8',
                eyeColor: '#bae6fd',
                armorLevel: 2,
                maxHp: 140,
                speed: 335,
                aiLevel: 0.58,
                muscleScale: 1.12,
                skyTop: '#061529', skyMid: '#0c4a6e', skyBot: '#38bdf8', sun: '#e0f2fe', petal: '#bae6fd'
            },
            {
                name: 'SHADOW NUNCHAKU',
                stageName: 'MIDNIGHT SHRINE',
                weapon: 'nunchaku',
                hair: 'headband',
                accentColor: '#a855f7',
                eyeColor: '#d8b4fe',
                armorLevel: 2,
                maxHp: 150,
                speed: 350,
                aiLevel: 0.64,
                muscleScale: 1.06,
                skyTop: '#09051a', skyMid: '#312e81', skyBot: '#6d28d9', sun: '#ddd6fe', petal: '#c4b5fd'
            },
            {
                name: 'LOTUS SAI',
                stageName: 'MISTY BAMBOO',
                weapon: 'sai',
                hair: 'ponytail',
                accentColor: '#34d399',
                eyeColor: '#a7f3d0',
                armorLevel: 2,
                maxHp: 160,
                speed: 365,
                aiLevel: 0.70,
                muscleScale: 1.0,
                skyTop: '#051f1c', skyMid: '#065f46', skyBot: '#10b981', sun: '#d1fae5', petal: '#a7f3d0'
            },
            {
                name: 'IRON TONFA',
                stageName: 'AMBER COURTYARD',
                weapon: 'tonfa',
                hair: 'spiky',
                accentColor: '#fb923c',
                eyeColor: '#fed7aa',
                armorLevel: 3,
                maxHp: 175,
                speed: 355,
                aiLevel: 0.75,
                muscleScale: 1.16,
                skyTop: '#1c0f06', skyMid: '#7c2d12', skyBot: '#d97706', sun: '#fef3c7', petal: '#fdba74'
            },
            {
                name: 'WAR AXE STRIKER',
                stageName: 'SCORCHED RUINS',
                weapon: 'axe',
                hair: 'spiky',
                accentColor: '#f97316',
                eyeColor: '#fde047',
                armorLevel: 3,
                maxHp: 190,
                speed: 345,
                aiLevel: 0.80,
                muscleScale: 1.22,
                skyTop: '#1a0606', skyMid: '#7f1d1d', skyBot: '#b45309', sun: '#fed7aa', petal: '#fca5a5'
            },
            {
                name: 'CRIMSON SCYTHE',
                stageName: 'STORM TEMPLE',
                weapon: 'sickle',
                hair: 'headband',
                accentColor: '#f43f5e',
                eyeColor: '#fecdd3',
                armorLevel: 3,
                maxHp: 205,
                speed: 370,
                aiLevel: 0.85,
                muscleScale: 1.08,
                skyTop: '#111827', skyMid: '#374151', skyBot: '#9f1239', sun: '#ffe4e6', petal: '#fda4af'
            },
            {
                name: 'CLAW MASTER LYNX',
                stageName: 'BLOOD MOON ECLIPSE',
                weapon: 'claws',
                hair: 'lynx',
                accentColor: '#e11d48',
                eyeColor: '#fda4af',
                armorLevel: 4,
                maxHp: 225,
                speed: 385,
                aiLevel: 0.90,
                muscleScale: 1.14,
                skyTop: '#090205', skyMid: '#4c0519', skyBot: '#9f1239', sun: '#fb7185', petal: '#f43f5e'
            },
            {
                name: 'BOSS: SHADOW SHOGUN',
                stageName: 'OBSIDIAN THRONE',
                weapon: 'odachi',
                hair: 'shogun',
                accentColor: '#f59e0b',
                eyeColor: '#fef08a',
                armorLevel: 4,
                hasCape: true,
                maxHp: 260,
                speed: 375,
                aiLevel: 0.96,
                muscleScale: 1.24,
                skyTop: '#05020a', skyMid: '#2e1065', skyBot: '#9a3412', sun: '#fde047', petal: '#fbbf24'
            }
        ];

        // ==========================================
        // 4. FX, PARTICLES, CAMERA & POP-UP STATE
        // ==========================================
        const particles = [];
        const slashTrails = [];
        const shockwaves = [];
        const afterimages = [];
        const floatingTexts = [];
        const petals = [];

        let shakeTime = 0, shakeIntensity = 0;
        let hitStopTimer = 0;
        let slowMoTimer = 0;
        let specialFlashTimer = 0;
        let specialFlashColor = 'rgba(88, 28, 135, 0.42)';

        // Dynamic Action Camera (Zoom-In for BRUTAL / INSANE Hits & Victory Emotes)
        let camZoom = 1;
        let camTargetZoom = 1;
        let camFocusX = WORLD_W * 0.5;
        let camFocusY = WORLD_H * 0.5;
        let camZoomTimer = 0;

        function lerp(a, b, t) {
            return a + (b - a) * Math.min(1, Math.max(0, t));
        }

        function triggerShake(intensity = 8, duration = 0.22) {
            shakeIntensity = Math.max(shakeIntensity, intensity);
            shakeTime = Math.max(shakeTime, duration);
        }

        function triggerSlowMo(duration = 0.5) {
            slowMoTimer = Math.max(slowMoTimer, duration);
        }

        function triggerCameraZoom(x, y, zoom = 1.32, duration = 0.45) {
            camFocusX = x;
            camFocusY = y;
            camTargetZoom = Math.max(camTargetZoom, zoom);
            camZoomTimer = Math.max(camZoomTimer, duration);
        }

        const impactCalloutEl = document.getElementById('impact-callout');
        let calloutTimeout = null;

        function triggerImpactCallout(tier, hitX, hitY) {
            const config = {
                hard:   { text: 'HARD HIT!',   cls: 'tier-hard' },
                brutal: { text: 'BRUTAL!',     cls: 'tier-brutal' },
                insane: { text: 'INSANE HIT!', cls: 'tier-insane' }
            }[tier];
            if (!config) return;

            impactCalloutEl.className = '';
            impactCalloutEl.textContent = config.text;
            void impactCalloutEl.offsetWidth;
            impactCalloutEl.classList.add(config.cls, 'pop-active');

            if (calloutTimeout) clearTimeout(calloutTimeout);
            calloutTimeout = setTimeout(() => {
                impactCalloutEl.className = '';
            }, 960);

            if (tier === 'brutal') {
                triggerCameraZoom(hitX, hitY, 1.34, 0.48);
                specialFlashTimer = Math.max(specialFlashTimer, 0.24);
                specialFlashColor = 'rgba(185, 28, 28, 0.28)';
            } else if (tier === 'insane') {
                triggerCameraZoom(hitX, hitY, 1.52, 0.72);
                triggerSlowMo(0.65);
                specialFlashTimer = Math.max(specialFlashTimer, 0.42);
                specialFlashColor = 'rgba(126, 34, 206, 0.38)';
            }
        }

        // Ambient drifting sakura / snow / ember petals
        for (let i = 0; i < 42; i++) {
            petals.push({
                x: Math.random() * WORLD_W,
                y: Math.random() * WORLD_H,
                vx: -24 - Math.random() * 42,
                vy: 18 + Math.random() * 28,
                size: 3 + Math.random() * 5,
                rot: Math.random() * Math.PI * 2,
                rotSpd: (Math.random() - 0.5) * 3
            });
        }

        function spawnSparks(x, y, color, count = 16, speed = 420) {
            for (let i = 0; i < count; i++) {
                const ang = Math.random() * Math.PI * 2;
                const spd = speed * (0.3 + Math.random() * 0.7);
                particles.push({
                    x, y,
                    vx: Math.cos(ang) * spd,
                    vy: Math.sin(ang) * spd - 60,
                    life: 0.25 + Math.random() * 0.25,
                    maxLife: 0.5,
                    size: 2 + Math.random() * 3.5,
                    color,
                    type: 'spark'
                });
            }
        }

        function spawnDust(x, y, count = 8) {
            for (let i = 0; i < count; i++) {
                particles.push({
                    x: x + (Math.random() - 0.5) * 30,
                    y: y - Math.random() * 8,
                    vx: (Math.random() - 0.5) * 140,
                    vy: -25 - Math.random() * 65,
                    life: 0.35 + Math.random() * 0.25,
                    maxLife: 0.6,
                    size: 5 + Math.random() * 7,
                    color: 'rgba(203, 213, 225, 0.45)',
                    type: 'dust'
                });
            }
        }

        function spawnShockwave(x, y, color, maxRadius = 120) {
            shockwaves.push({ x, y, radius: 14, maxRadius, color, life: 0.3, maxLife: 0.3 });
        }

        function spawnFloatingText(x, y, text, color = '#fef08a', size = 24) {
            floatingTexts.push({ x, y, text, color, size, vy: -70, life: 0.85, maxLife: 0.85 });
        }

        // ==========================================
        // 5. ATTACK DEFINITIONS
        // ==========================================
        const ATTACKS = {
            punch:        { dmg: 9,  range: 108, windup: 0.08, active: 0.12, recover: 0.14, knockback: 180, energyGain: 10, heavy: false, multiHit: false },
            kick:         { dmg: 14, range: 124, windup: 0.11, active: 0.13, recover: 0.18, knockback: 260, energyGain: 14, heavy: true,  multiHit: false },
            weapon:       { dmg: 18, range: 158, windup: 0.13, active: 0.15, recover: 0.22, knockback: 310, energyGain: 16, heavy: true,  multiHit: false },
            shadowStrike: { dmg: 26, range: 185, windup: 0.12, active: 0.24, recover: 0.22, knockback: 420, energyGain: 0,  heavy: true,  multiHit: false, cost: 50 },
            cyclone:      { dmg: 11, range: 155, windup: 0.10, active: 0.46, recover: 0.24, knockback: 240, energyGain: 0,  heavy: true,  multiHit: true,  cost: 75 },
            ultimate:     { dmg: 38, range: 215, windup: 0.24, active: 0.28, recover: 0.30, knockback: 540, energyGain: 0,  heavy: true,  multiHit: false, cost: 100 }
        };

        // ==========================================
        // 6. ARTICULATED MUSCULAR SHADOW FIGHTER CLASS
        // ==========================================
        class Fighter {
            constructor(x, facing, isPlayer, config) {
                this.isPlayer = isPlayer;
                this.config = { ...config };
                this.x = x;
                this.y = GROUND_Y;
                this.vx = 0;
                this.vy = 0;
                this.facing = facing; // +1 = right, -1 = left
                this.onGround = true;

                this.maxHp = config.maxHp;
                this.hp = config.maxHp;
                this.shadowEnergy = 0;
                this.armorLevel = config.armorLevel || 1;
                this.armorReduction = 1 - (this.armorLevel - 1) * 0.08; // LV.1=0%, LV.2=8%, LV.3=16%, LV.4=24% dmg reduction

                this.state = 'idle'; // idle, walk, jump, block, punch, kick, weapon, shadowStrike, cyclone, ultimate, hit, ko, victory
                this.stateTimer = 0;
                this.attackHasHit = false;
                this.multiHitTicks = 0;
                this.comboCount = 0;
                this.comboTimer = 0;
                this.animTime = Math.random() * 10;

                // Smoothly interpolated limb angles (positive = forward in facing direction)
                this.pose = {
                    hipY: -86, torso: 0.08, head: 0.04,
                    fThigh: 0.34, fShin: -0.35,
                    bThigh: -0.34, bShin: -0.25,
                    fUpperArm: 0.72, fLowerArm: 0.88,
                    bUpperArm: -0.25, bLowerArm: 1.05,
                    sword: -0.45
                };

                // Flowing physics headband / hair / tail nodes
                this.headband = Array.from({ length: 6 }, () => ({ x: this.x, y: this.y - 140 }));
                this.tail = Array.from({ length: 7 }, () => ({ x: this.x, y: this.y - 80 }));
            }

            // Always turn body toward opponent when enemy crosses behind!
            faceOpponent(opponent) {
                if (this.state === 'ko') return;
                const dx = opponent.x - this.x;
                if (Math.abs(dx) > 8) {
                    this.facing = dx >= 0 ? 1 : -1;
                }
            }

            isAttacking() {
                return ['punch', 'kick', 'weapon', 'shadowStrike', 'cyclone', 'ultimate'].includes(this.state);
            }

            canAct() {
                return ['idle', 'walk', 'block', 'jump'].includes(this.state);
            }

            startAttack(type, opponent) {
                if (!this.canAct()) return false;
                const atk = ATTACKS[type];
                if (!atk) return false;
                if (atk.cost && this.shadowEnergy < atk.cost) return false;

                // Snap to face opponent straight before striking
                if (opponent) this.faceOpponent(opponent);

                if (atk.cost) {
                    this.shadowEnergy = Math.max(0, this.shadowEnergy - atk.cost);
                }

                this.state = type;
                this.stateTimer = 0;
                this.attackHasHit = false;
                this.multiHitTicks = 0;

                if (type === 'punch') sound.playWhoosh(1.1);
                else if (type === 'kick') sound.playWhoosh(0.85);
                else if (type === 'weapon') sound.playSlash();
                else if (type === 'shadowStrike') {
                    sound.playShadowStrike();
                    this.vx = this.facing * 780;
                    triggerSlowMo(0.42);
                    specialFlashTimer = 0.38;
                    specialFlashColor = this.isPlayer ? 'rgba(180, 83, 9, 0.34)' : 'rgba(126, 34, 206, 0.38)';
                    spawnFloatingText(this.x, this.y - 175, '⚡ SHADOW DASH!', this.isPlayer ? '#fde047' : '#e879f9', 24);
                } else if (type === 'cyclone') {
                    sound.playCyclone();
                    this.vx = this.facing * 320;
                    triggerSlowMo(0.48);
                    specialFlashTimer = 0.45;
                    specialFlashColor = 'rgba(56, 189, 248, 0.28)';
                    spawnFloatingText(this.x, this.y - 180, '🌀 CYCLONE SPIN!', '#7dd3fc', 26);
                } else if (type === 'ultimate') {
                    sound.playUltimate();
                    this.vy = -520;
                    this.vx = this.facing * 340;
                    this.onGround = false;
                    triggerSlowMo(0.65);
                    specialFlashTimer = 0.58;
                    specialFlashColor = 'rgba(153, 27, 27, 0.40)';
                    spawnFloatingText(this.x, this.y - 190, '💥 SKY SHATTER!', '#f0abfc', 30);
                }
                return true;
            }

            update(dt, opponent, input) {
                this.animTime += dt;
                this.stateTimer += dt;

                if (this.comboTimer > 0) {
                    this.comboTimer -= dt;
                    if (this.comboTimer <= 0) this.comboCount = 0;
                }

                // Passive slow energy regen
                if (this.state !== 'ko' && gameState === 'fighting') {
                    this.shadowEnergy = Math.min(100, this.shadowEnergy + dt * 2.2);
                }

                // Auto-turn to face opponent whenever not mid-swing or knocked out
                if (!this.isAttacking() && this.state !== 'ko' && this.state !== 'victory') {
                    this.faceOpponent(opponent);
                }

                // State Logic
                if (this.state === 'ko') {
                    this.vx *= Math.pow(0.05, dt);
                } else if (this.state === 'victory') {
                    this.vx *= Math.pow(0.02, dt);
                    if (Math.random() < dt * 18) {
                        particles.push({
                            x: this.x + (Math.random() - 0.5) * 75,
                            y: this.y - 10 - Math.random() * 145,
                            vx: (Math.random() - 0.5) * 45,
                            vy: -75 - Math.random() * 95,
                            life: 0.45, maxLife: 0.45,
                            size: 3 + Math.random() * 3,
                            color: this.isPlayer ? '#fde047' : this.config.accentColor,
                            type: 'aura'
                        });
                    }
                } else if (this.state === 'hit') {
                    this.vx *= Math.pow(0.06, dt);
                    if (this.stateTimer >= 0.24) {
                        this.state = this.onGround ? 'idle' : 'jump';
                        this.stateTimer = 0;
                    }
                } else if (this.isAttacking()) {
                    const atk = ATTACKS[this.state];
                    const total = atk.windup + atk.active + atk.recover;

                    // Spawn afterimages during specials
                    if (['shadowStrike', 'cyclone', 'ultimate'].includes(this.state) && Math.random() < dt * 32) {
                        afterimages.push({
                            x: this.x, y: this.y, facing: this.facing,
                            pose: { ...this.pose },
                            color: this.isPlayer ? 'rgba(251, 191, 36, 0.32)' : 'rgba(192, 38, 211, 0.34)',
                            life: 0.22, maxLife: 0.22,
                            muscleScale: this.config.muscleScale || 1
                        });
                    }

                    // Movement momentum during attacks
                    if (this.state === 'shadowStrike') {
                        this.vx *= Math.pow(0.08, dt);
                    } else if (this.state === 'cyclone') {
                        this.vx = this.facing * 190;
                    } else if (this.state === 'ultimate') {
                        if (this.stateTimer > atk.windup && !this.onGround) {
                            this.vy += 2600 * dt; // Slam downward fast
                        }
                    } else {
                        this.vx *= Math.pow(0.04, dt);
                    }

                    // Active hit window
                    if (this.stateTimer >= atk.windup && this.stateTimer <= atk.windup + atk.active) {
                        if (atk.multiHit) {
                            const expectedTicks = Math.floor((this.stateTimer - atk.windup) / 0.14) + 1;
                            if (expectedTicks > this.multiHitTicks) {
                                this.multiHitTicks = expectedTicks;
                                this.checkHit(opponent, atk);
                            }
                        } else if (!this.attackHasHit) {
                            this.checkHit(opponent, atk);
                        }
                    }

                    if (this.stateTimer >= total) {
                        this.state = this.onGround ? 'idle' : 'jump';
                        this.stateTimer = 0;
                    }
                } else if (gameState === 'fighting') {
                    // Normal movement & blocking
                    if (input.down && this.onGround) {
                        this.state = 'block';
                        this.vx *= Math.pow(0.02, dt);
                    } else {
                        const moveDir = (input.right ? 1 : 0) - (input.left ? 1 : 0);
                        if (moveDir !== 0) {
                            this.vx = moveDir * this.config.speed;
                            if (this.onGround) this.state = 'walk';
                        } else {
                            this.vx *= Math.pow(0.01, dt);
                            if (this.onGround) this.state = 'idle';
                        }

                        if (input.up && this.onGround) {
                            this.vy = -680;
                            this.onGround = false;
                            this.state = 'jump';
                            spawnDust(this.x, GROUND_Y, 8);
                            sound.playWhoosh(0.95);
                        }
                    }
                } else {
                    this.vx *= Math.pow(0.02, dt);
                    if (this.onGround && this.state !== 'ko' && this.state !== 'victory') this.state = 'idle';
                }

                // Physics Integration
                if (!this.onGround) {
                    this.vy += 1750 * dt;
                }
                this.x += this.vx * dt;
                this.y += this.vy * dt;

                if (this.y >= GROUND_Y) {
                    if (!this.onGround) {
                        this.y = GROUND_Y;
                        this.vy = 0;
                        this.onGround = true;
                        spawnDust(this.x, GROUND_Y, this.state === 'ultimate' ? 20 : 7);
                        if (this.state === 'ultimate') {
                            spawnShockwave(this.x, GROUND_Y, this.isPlayer ? '#fde047' : '#e879f9', 180);
                            triggerShake(14, 0.3);
                        }
                        if (this.state === 'jump') this.state = 'idle';
                    }
                }

                // Stage Boundaries
                this.x = Math.max(STAGE_LEFT, Math.min(STAGE_RIGHT, this.x));

                // Soft Fighter-to-Fighter Body Push (prevents overlapping while still allowing jump-overs!)
                const dist = Math.abs(this.x - opponent.x);
                const verticalGap = Math.abs(this.y - opponent.y);
                if (dist < 56 && verticalGap < 95 && this.state !== 'shadowStrike' && opponent.state !== 'shadowStrike') {
                    const push = (56 - dist) * 0.5;
                    if (this.x < opponent.x) this.x -= push;
                    else this.x += push;
                }

                // Update Pose & Physics Strands
                this.updatePose(dt);
                this.updatePhysicsStrands(dt);
            }

            checkHit(target, atk) {
                if (target.state === 'ko') return;
                const dx = (target.x - this.x) * this.facing;
                const dy = Math.abs(target.y - this.y);

                // Must be in front (or very close for cyclone) and within weapon range
                const minFront = this.state === 'cyclone' ? -atk.range * 0.65 : -25;
                if (dx >= minFront && dx <= atk.range && dy <= 115) {
                    this.attackHasHit = true;

                    const hitX = (this.x + target.x) * 0.5 + this.facing * 18;
                    const hitY = target.y - 105 + (Math.random() - 0.5) * 28;

                    // Weapon Slash Trail Arc
                    if (['weapon', 'shadowStrike', 'cyclone', 'ultimate'].includes(this.state)) {
                        slashTrails.push({
                            x: this.x + this.facing * 26,
                            y: this.y - 108,
                            facing: this.facing,
                            radius: atk.range * 0.72,
                            color: this.state === 'shadowStrike' ? '#e879f9' : (this.isPlayer ? '#fde047' : this.config.accentColor),
                            life: 0.22, maxLife: 0.22
                        });
                    }

                    // Check if target is blocking
                    const isBlocking = target.state === 'block' && target.facing !== this.facing;
                    if (isBlocking && this.state !== 'ultimate') {
                        const chip = Math.max(2, Math.round(atk.dmg * 0.22 * target.armorReduction));
                        target.hp = Math.max(0, target.hp - chip);
                        target.vx = this.facing * atk.knockback * 0.45;
                        this.shadowEnergy = Math.min(100, this.shadowEnergy + atk.energyGain * 0.4);
                        target.shadowEnergy = Math.min(100, target.shadowEnergy + 8);
                        sound.playBlock();
                        spawnSparks(hitX, hitY, '#e2e8f0', 12, 320);
                        spawnFloatingText(hitX, hitY - 18, 'BLOCKED', '#cbd5e1', 18);
                        triggerShake(4, 0.12);
                    } else {
                        const scaledDmg = Math.max(3, Math.round(atk.dmg * target.armorReduction));
                        target.hp = Math.max(0, target.hp - scaledDmg);
                        target.vx = this.facing * atk.knockback;
                        if (this.state === 'ultimate') target.vy = -260;

                        target.state = target.hp <= 0 ? 'ko' : 'hit';
                        target.stateTimer = 0;

                        this.comboCount++;
                        this.comboTimer = 1.65;
                        this.shadowEnergy = Math.min(100, this.shadowEnergy + atk.energyGain);
                        target.shadowEnergy = Math.min(100, target.shadowEnergy + scaledDmg * 0.85);

                        // Hit Intensity Tier: INSANE > BRUTAL > HARD HIT
                        const isInsane = scaledDmg >= 30 || this.comboCount >= 5 || this.state === 'ultimate';
                        const isBrutal = !isInsane && (scaledDmg >= 20 || this.comboCount >= 3 || this.state === 'shadowStrike' || this.state === 'cyclone');
                        const isHard = !isInsane && !isBrutal && (scaledDmg >= 14 || atk.heavy);

                        if (isInsane) {
                            sound.playInsaneHit();
                            triggerImpactCallout('insane', hitX, hitY);
                        } else if (isBrutal) {
                            sound.playBrutalHit();
                            triggerImpactCallout('brutal', hitX, hitY);
                        } else {
                            sound.playHit(atk.heavy);
                            if (isHard) triggerImpactCallout('hard', hitX, hitY);
                        }

                        const sparkColor = isInsane ? '#f0abfc' : (this.state === 'shadowStrike' ? '#e879f9' : (this.isPlayer ? '#fbbf24' : '#f87171'));
                        spawnSparks(hitX, hitY, sparkColor, isInsane ? 36 : (isBrutal ? 28 : (atk.heavy ? 22 : 14)), isInsane ? 620 : (atk.heavy ? 520 : 360));
                        if (isInsane || isBrutal || atk.heavy || this.state === 'shadowStrike') {
                            spawnShockwave(hitX, hitY, sparkColor, isInsane ? 185 : (isBrutal ? 145 : 92));
                            hitStopTimer = isInsane ? 0.085 : (isBrutal ? 0.065 : 0.04);
                        }

                        spawnFloatingText(hitX, hitY - 22, `-${scaledDmg}`, isInsane ? '#f0abfc' : (this.state === 'shadowStrike' ? '#e879f9' : '#fef08a'), isInsane ? 34 : (atk.heavy ? 28 : 22));
                        if (this.comboCount >= 2) {
                            spawnFloatingText(this.x, this.y - 175, `${this.comboCount} HIT COMBO!`, '#fb923c', 22);
                        }

                        triggerShake(isInsane ? 18 : (isBrutal ? 14 : (atk.heavy ? 10 : 5)), 0.25);

                        if (target.hp <= 0) {
                            triggerSlowMo(0.9);
                            endRound(this.isPlayer ? 'p1' : 'p2');
                        }
                    }
                    updateHUD();
                }
            }

            updatePose(dt) {
                const t = this.animTime;
                // Natural forward-facing martial arts stance (positive angle = forward)
                const target = {
                    hipY: -86 + Math.sin(t * 4.5) * 3,
                    torso: 0.12 + Math.sin(t * 4.5) * 0.03,
                    head: 0.05,
                    fThigh: 0.36, fShin: -0.38,
                    bThigh: -0.36, bShin: -0.26,
                    fUpperArm: 0.72, fLowerArm: 0.92,
                    bUpperArm: -0.22, bLowerArm: 1.05,
                    sword: -0.45
                };

                if (this.state === 'walk') {
                    const stride = Math.sin(t * 11);
                    target.hipY = -85 + Math.abs(stride) * 5;
                    target.torso = 0.2;
                    target.fThigh = stride * 0.62;
                    target.fShin = -0.35 - Math.max(0, -stride) * 0.45;
                    target.bThigh = -stride * 0.62;
                    target.bShin = -0.35 - Math.max(0, stride) * 0.45;
                    target.fUpperArm = 0.65 - stride * 0.22;
                    target.bUpperArm = -0.2 + stride * 0.22;
                } else if (this.state === 'jump') {
                    target.hipY = -82;
                    target.torso = 0.22;
                    target.fThigh = 0.85; target.fShin = -1.1;
                    target.bThigh = -0.25; target.bShin = -0.95;
                    target.fUpperArm = 1.2; target.fLowerArm = 0.7;
                    target.bUpperArm = -0.5; target.bLowerArm = 0.8;
                } else if (this.state === 'block') {
                    target.hipY = -78;
                    target.torso = -0.05;
                    target.fThigh = 0.48; target.fShin = -0.55;
                    target.bThigh = -0.45; target.bShin = -0.35;
                    target.fUpperArm = 1.15; target.fLowerArm = 1.45;
                    target.bUpperArm = 0.85; target.bLowerArm = 1.35;
                    target.sword = -1.25;
                } else if (this.state === 'punch') {
                    const p = this.stateTimer / 0.34;
                    if (p < 0.25) {
                        target.torso = -0.1; target.fUpperArm = -0.3; target.fLowerArm = 1.4;
                    } else if (p < 0.7) {
                        target.torso = 0.28; target.fUpperArm = 1.52; target.fLowerArm = 0.08;
                        target.bUpperArm = -0.55; target.bLowerArm = 1.2;
                    }
                } else if (this.state === 'kick') {
                    const p = this.stateTimer / 0.42;
                    if (p < 0.26) {
                        target.torso = -0.15; target.fThigh = 1.2; target.fShin = -1.3;
                    } else if (p < 0.72) {
                        target.torso = -0.28; target.hipY = -88;
                        target.fThigh = 1.55; target.fShin = -0.06;
                        target.bThigh = -0.22; target.bShin = -0.18;
                        target.fUpperArm = 0.3; target.bUpperArm = -0.65;
                    }
                } else if (this.state === 'weapon') {
                    const p = this.stateTimer / 0.5;
                    if (p < 0.26) {
                        target.torso = -0.22;
                        target.fUpperArm = 2.25; target.fLowerArm = 0.5;
                        target.sword = -1.2;
                    } else if (p < 0.72) {
                        target.torso = 0.36;
                        target.fUpperArm = 1.05; target.fLowerArm = 0.15;
                        target.sword = 0.65;
                    }
                } else if (this.state === 'shadowStrike') {
                    target.hipY = -74;
                    target.torso = 0.56;
                    target.fThigh = 0.75; target.fShin = -0.7;
                    target.bThigh = -0.75; target.bShin = -0.2;
                    target.fUpperArm = 1.48; target.fLowerArm = 0.1;
                    target.bUpperArm = -0.8; target.bLowerArm = 0.4;
                    target.sword = 0.35;
                } else if (this.state === 'cyclone') {
                    const spin = this.stateTimer * 22;
                    target.hipY = -82;
                    target.torso = Math.sin(spin) * 0.28;
                    target.fUpperArm = 1.45; target.fLowerArm = 0.15;
                    target.bUpperArm = -1.35; target.bLowerArm = 0.15;
                    target.sword = spin;
                } else if (this.state === 'ultimate') {
                    const p = this.stateTimer / 0.82;
                    if (p < 0.35) {
                        target.torso = -0.3;
                        target.fUpperArm = 2.65; target.fLowerArm = 0.25;
                        target.bUpperArm = 2.3; target.bLowerArm = 0.3;
                        target.sword = -1.45;
                    } else {
                        target.hipY = -72;
                        target.torso = 0.52;
                        target.fUpperArm = 0.78; target.fLowerArm = 0.12;
                        target.sword = 0.95;
                    }
                } else if (this.state === 'hit') {
                    target.torso = -0.35;
                    target.head = -0.32;
                    target.fUpperArm = 0.2; target.fLowerArm = 0.6;
                    target.bUpperArm = -0.7; target.bLowerArm = 0.5;
                } else if (this.state === 'ko') {
                    target.hipY = -16;
                    target.torso = -1.48;
                    target.head = -0.2;
                    target.fThigh = 1.42; target.fShin = -0.22;
                    target.bThigh = 1.25; target.bShin = -0.32;
                    target.fUpperArm = 1.8; target.fLowerArm = 0.3;
                    target.bUpperArm = 1.2; target.bLowerArm = 0.2;
                } else if (this.state === 'victory') {
                    const pulse = Math.sin(this.stateTimer * 7);
                    if (this.isPlayer) {
                        // Monkey King Heroic Victory Emote: Bo Staff overhead spin & fist pump!
                        target.hipY = -86 - Math.abs(pulse) * 6;
                        target.torso = -0.14;
                        target.head = -0.12;
                        target.fUpperArm = 2.65 + pulse * 0.14;
                        target.fLowerArm = 0.22;
                        target.bUpperArm = 1.95 - pulse * 0.2;
                        target.bLowerArm = 0.95;
                        target.fThigh = 0.45; target.fShin = -0.38;
                        target.bThigh = -0.42; target.bShin = -0.25;
                        target.sword = this.stateTimer * 12;
                    } else {
                        // Opponent Menacing Warrior Salute
                        target.hipY = -84;
                        target.torso = -0.18 + pulse * 0.04;
                        target.head = -0.1;
                        target.fUpperArm = 2.45; target.fLowerArm = 0.35;
                        target.bUpperArm = -0.55; target.bLowerArm = 1.35;
                        target.fThigh = 0.35; target.fShin = -0.32;
                        target.bThigh = -0.35; target.bShin = -0.22;
                        target.sword = -0.25 + pulse * 0.15;
                    }
                }

                const spd = this.state === 'ko' ? 8 * dt : (this.state === 'cyclone' ? 35 * dt : 22 * dt);
                for (const k in target) {
                    this.pose[k] = lerp(this.pose[k], target[k], spd);
                }
            }

            updatePhysicsStrands(dt) {
                const headX = this.x + Math.sin(this.pose.torso) * 58 * this.facing;
                const headY = this.y + this.pose.hipY - Math.cos(this.pose.torso) * 58 - 14;
                this.headband[0].x = headX - this.facing * 10;
                this.headband[0].y = headY;
                for (let i = 1; i < this.headband.length; i++) {
                    const prev = this.headband[i - 1];
                    const cur = this.headband[i];
                    const wind = -this.facing * 14 + Math.sin(this.animTime * 8 + i) * 3;
                    cur.x = lerp(cur.x, prev.x + wind, 16 * dt);
                    cur.y = lerp(cur.y, prev.y + 4.5, 16 * dt);
                }

                if (this.config.hasTail) {
                    this.tail[0].x = this.x - this.facing * 10;
                    this.tail[0].y = this.y + this.pose.hipY + 6;
                    for (let i = 1; i < this.tail.length; i++) {
                        const prev = this.tail[i - 1];
                        const cur = this.tail[i];
                        const curlX = -this.facing * (12 - i * 0.8);
                        const curlY = -5 - Math.sin(this.animTime * 5 + i * 0.6) * 5;
                        cur.x = lerp(cur.x, prev.x + curlX, 15 * dt);
                        cur.y = lerp(cur.y, prev.y + curlY, 15 * dt);
                    }
                }
            }

            // Helper: Sculpted muscular limb segment with armor highlight
            drawMuscleLimb(ctx, x1, y1, x2, y2, r1, r2, fill, trimColor, armored = false) {
                const dx = x2 - x1, dy = y2 - y1;
                const len = Math.hypot(dx, dy) || 1;
                const nx = -dy / len, ny = dx / len;
                const mx = (x1 + x2) * 0.5, my = (y1 + y2) * 0.5;
                const bulge = Math.max(r1, r2) * 1.18;

                ctx.fillStyle = fill;
                ctx.beginPath();
                ctx.moveTo(x1 + nx * r1, y1 + ny * r1);
                ctx.quadraticCurveTo(mx + nx * bulge, my + ny * bulge, x2 + nx * r2, y2 + ny * r2);
                ctx.lineTo(x2 - nx * r2, y2 - ny * r2);
                ctx.quadraticCurveTo(mx - nx * (bulge * 0.85), my - ny * (bulge * 0.85), x1 - nx * r1, y1 - ny * r1);
                ctx.closePath();
                ctx.fill();

                // Rounded joint caps
                ctx.beginPath();
                ctx.arc(x1, y1, r1, 0, Math.PI * 2);
                ctx.arc(x2, y2, r2, 0, Math.PI * 2);
                ctx.fill();

                // Armor plate / bracer / greave trim
                if (armored && trimColor) {
                    ctx.strokeStyle = trimColor;
                    ctx.lineWidth = 2.2;
                    ctx.beginPath();
                    ctx.moveTo(x1 + dx * 0.25 + nx * (r1 * 0.9), y1 + dy * 0.25 + ny * (r1 * 0.9));
                    ctx.lineTo(x1 + dx * 0.78 + nx * (r2 * 0.95), y1 + dy * 0.78 + ny * (r2 * 0.95));
                    ctx.stroke();
                }
            }

            drawWeapon(ctx, handX, handY, angle, silhouetteOnly = false) {
                ctx.save();
                ctx.translate(handX, handY);
                ctx.rotate(angle);

                const base = silhouetteOnly ? ctx.fillStyle : '#09090f';
                const accent = silhouetteOnly ? ctx.fillStyle : this.config.accentColor;
                const w = this.config.weapon;

                if (w === 'staff') {
                    // Monkey King Golden-Tipped Bo Staff
                    ctx.strokeStyle = base;
                    ctx.lineWidth = 8.5;
                    ctx.lineCap = 'round';
                    ctx.beginPath();
                    ctx.moveTo(-66, 0);
                    ctx.lineTo(86, 0);
                    ctx.stroke();

                    if (!silhouetteOnly) {
                        ctx.strokeStyle = '#fbbf24';
                        ctx.lineWidth = 10;
                        ctx.beginPath();
                        ctx.moveTo(-68, 0); ctx.lineTo(-48, 0);
                        ctx.moveTo(64, 0); ctx.lineTo(88, 0);
                        ctx.stroke();
                        ctx.strokeStyle = '#fef08a';
                        ctx.lineWidth = 2.5;
                        ctx.beginPath();
                        ctx.moveTo(-45, 0); ctx.lineTo(60, 0);
                        ctx.stroke();
                    }
                } else if (w === 'katana' || w === 'odachi') {
                    const len = w === 'odachi' ? 115 : 88;
                    ctx.fillStyle = base;
                    ctx.beginPath();
                    ctx.moveTo(-18, -3);
                    ctx.lineTo(0, -3.5);
                    ctx.quadraticCurveTo(len * 0.55, -7, len, -2);
                    ctx.lineTo(len - 8, 3);
                    ctx.quadraticCurveTo(len * 0.5, 1, 0, 3.5);
                    ctx.lineTo(-18, 3);
                    ctx.closePath();
                    ctx.fill();

                    if (!silhouetteOnly) {
                        ctx.strokeStyle = accent;
                        ctx.lineWidth = 2.2;
                        ctx.beginPath();
                        ctx.moveTo(2, -3.5);
                        ctx.quadraticCurveTo(len * 0.55, -7, len, -2);
                        ctx.stroke();
                        // Guard (tsuba)
                        ctx.fillStyle = accent;
                        ctx.fillRect(-2, -9, 4, 18);
                    }
                } else if (w === 'spear') {
                    ctx.strokeStyle = base;
                    ctx.lineWidth = 6;
                    ctx.beginPath();
                    ctx.moveTo(-55, 0); ctx.lineTo(75, 0);
                    ctx.stroke();
                    ctx.fillStyle = base;
                    ctx.beginPath();
                    ctx.moveTo(72, -8); ctx.lineTo(106, 0); ctx.lineTo(72, 8); ctx.closePath();
                    ctx.fill();
                    if (!silhouetteOnly) {
                        ctx.strokeStyle = accent;
                        ctx.lineWidth = 2;
                        ctx.stroke();
                    }
                } else if (w === 'sickle') {
                    ctx.strokeStyle = base;
                    ctx.lineWidth = 6.5;
                    ctx.beginPath(); ctx.moveTo(-14, 0); ctx.lineTo(36, 0); ctx.stroke();
                    ctx.fillStyle = base;
                    ctx.beginPath();
                    ctx.moveTo(32, -4);
                    ctx.quadraticCurveTo(68, -28, 76, 18);
                    ctx.quadraticCurveTo(54, -4, 32, 4);
                    ctx.closePath();
                    ctx.fill();
                    if (!silhouetteOnly) { ctx.strokeStyle = accent; ctx.lineWidth = 2.2; ctx.stroke(); }
                } else if (w === 'axe') {
                    ctx.strokeStyle = base;
                    ctx.lineWidth = 7.5;
                    ctx.beginPath(); ctx.moveTo(-24, 0); ctx.lineTo(66, 0); ctx.stroke();
                    ctx.fillStyle = base;
                    ctx.beginPath();
                    ctx.moveTo(46, -4);
                    ctx.quadraticCurveTo(78, -32, 82, 0);
                    ctx.quadraticCurveTo(78, 32, 46, 4);
                    ctx.closePath();
                    ctx.fill();
                    if (!silhouetteOnly) { ctx.strokeStyle = accent; ctx.lineWidth = 2.5; ctx.stroke(); }
                } else if (w === 'claws') {
                    for (let i = -1; i <= 1; i++) {
                        ctx.strokeStyle = silhouetteOnly ? base : accent;
                        ctx.lineWidth = 3.2;
                        ctx.beginPath();
                        ctx.moveTo(0, i * 6);
                        ctx.quadraticCurveTo(28, i * 10 - 4, 48, i * 7 + 4);
                        ctx.stroke();
                    }
                } else if (w === 'nunchaku' || w === 'tonfa' || w === 'sai') {
                    ctx.strokeStyle = base;
                    ctx.lineWidth = 7;
                    ctx.beginPath(); ctx.moveTo(-14, 0); ctx.lineTo(44, 0); ctx.stroke();
                    if (!silhouetteOnly) {
                        ctx.strokeStyle = accent;
                        ctx.lineWidth = 2.5;
                        ctx.beginPath(); ctx.moveTo(14, -8); ctx.lineTo(46, 0); ctx.lineTo(14, 8); ctx.stroke();
                    }
                }
                ctx.restore();
            }

            draw(ctx, customColor = null) {
                const p = this.pose;
                const ms = this.config.muscleScale || 1;
                const bodyColor = customColor || '#08070d';
                const trimColor = customColor ? null : this.config.accentColor;
                const armorLv = this.armorLevel;

                // Ground contact shadow
                if (!customColor) {
                    const heightRatio = Math.max(0.25, 1 - (GROUND_Y - this.y) / 300);
                    ctx.fillStyle = 'rgba(0, 0, 0, 0.45)';
                    ctx.beginPath();
                    ctx.ellipse(this.x, GROUND_Y + 4, 46 * heightRatio, 10 * heightRatio, 0, 0, Math.PI * 2);
                    ctx.fill();
                }

                // Draw physics monkey tail (behind body)
                if (!customColor && this.config.hasTail) {
                    ctx.strokeStyle = bodyColor;
                    ctx.lineWidth = 6.5;
                    ctx.lineCap = 'round';
                    ctx.beginPath();
                    ctx.moveTo(this.tail[0].x, this.tail[0].y);
                    for (let i = 1; i < this.tail.length; i++) ctx.lineTo(this.tail[i].x, this.tail[i].y);
                    ctx.stroke();
                }

                // Draw flowing physics headband / scarf
                if (!customColor) {
                    ctx.strokeStyle = this.isPlayer ? '#f59e0b' : this.config.accentColor;
                    ctx.lineWidth = this.config.hasCape ? 14 : 5.5;
                    ctx.lineCap = 'round';
                    ctx.beginPath();
                    ctx.moveTo(this.headband[0].x, this.headband[0].y);
                    for (let i = 1; i < this.headband.length; i++) ctx.lineTo(this.headband[i].x, this.headband[i].y);
                    ctx.stroke();
                }

                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.scale(this.facing, 1);

                // Joint Positions (in local forward-facing coordinates: +X is forward, -Y is up)
                const hipX = 0, hipY = p.hipY;
                const torsoLen = 58;
                const shoulderX = hipX + Math.sin(p.torso) * torsoLen;
                const shoulderY = hipY - Math.cos(p.torso) * torsoLen;
                const headX = shoulderX + Math.sin(p.torso + p.head) * 20;
                const headY = shoulderY - Math.cos(p.torso + p.head) * 20;

                const thighLen = 44, shinLen = 44;
                const upperArmLen = 33, lowerArmLen = 31;

                // Back Leg
                const bKneeX = hipX + Math.sin(p.bThigh) * thighLen;
                const bKneeY = hipY + Math.cos(p.bThigh) * thighLen;
                const bFootX = bKneeX + Math.sin(p.bThigh + p.bShin) * shinLen;
                const bFootY = bKneeY + Math.cos(p.bThigh + p.bShin) * shinLen;

                // Front Leg
                const fKneeX = hipX + Math.sin(p.fThigh) * thighLen;
                const fKneeY = hipY + Math.cos(p.fThigh) * thighLen;
                const fFootX = fKneeX + Math.sin(p.fThigh + p.fShin) * shinLen;
                const fFootY = fKneeY + Math.cos(p.fThigh + p.fShin) * shinLen;

                // Back Arm
                const bElbowX = shoulderX + Math.sin(p.bUpperArm) * upperArmLen;
                const bElbowY = shoulderY + Math.cos(p.bUpperArm) * upperArmLen;
                const bHandX = bElbowX + Math.sin(p.bUpperArm + p.bLowerArm) * lowerArmLen;
                const bHandY = bElbowY + Math.cos(p.bUpperArm + p.bLowerArm) * lowerArmLen;

                // Front Arm
                const fElbowX = shoulderX + Math.sin(p.fUpperArm) * upperArmLen;
                const fElbowY = shoulderY + Math.cos(p.fUpperArm) * upperArmLen;
                const fHandX = fElbowX + Math.sin(p.fUpperArm + p.fLowerArm) * lowerArmLen;
                const fHandY = fElbowY + Math.cos(p.fUpperArm + p.fLowerArm) * lowerArmLen;

                // 1. Back Limbs
                this.drawMuscleLimb(ctx, hipX, hipY, bKneeX, bKneeY, 12 * ms, 9 * ms, bodyColor, trimColor, armorLv >= 3);
                this.drawMuscleLimb(ctx, bKneeX, bKneeY, bFootX, bFootY, 9 * ms, 6.5 * ms, bodyColor, trimColor, armorLv
