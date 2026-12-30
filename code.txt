// ==UserScript==
// @name         PR.SOCIAL All-in-One Smart Auto Bot (Sheet Controlled Mobile Mises Pro)
// @namespace    http://tampermonkey.net/
// @version      5.1
// @description  Mobile Mises Edition: Google Sheet Controlled Automation (User Auth, Remote ON/OFF, Daily Income Sync + IG/GH Star/Follow/Fork)
// @match        https://pr.social/*
// @match        https://*.instagram.com/*
// @match        https://instagram.com/*
// @match        https://github.com/*
// @run-at       document-end
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_xmlhttpRequest
// @grant        window.close
// @connect      script.google.com
// @connect      script.googleusercontent.com
// ==/UserScript==

(function () {
    'use strict';

    // ========================================================
    // এখানে আপনার Google Apps Script Web App URL টি বসানো আছে:
    // ========================================================
    const GAS_WEBAPP_URL = 'https://script.google.com/macros/s/AKfycbzxern280AWfP69SLkGENYnKPmMNOz2tnUi5Yd7iNyE1cp63UjfsHuKVxFvBFk8PYVC3Q/exec';

    const host = window.location.hostname;
    const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
    const rand = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
    const supportsDisplayCapture = !!(navigator.mediaDevices && typeof navigator.mediaDevices.getDisplayMedia === 'function');

    const SPEED_PROFILES = {
        turbo: {
            label: '⚡ Turbo',
            color: '#facc15',
            loopPoll: 90,
            clickPre: [50, 120],
            extPoll: 85,
            extPreClick: [70, 160],
            extCloseDelay: [90, 180],
            extTimeout: 17000,
            breakEvery: 0,
            breakSec: [0, 0]
        },
        fast: {
            label: '🚀 Fast',
            color: '#38bdf8',
            loopPoll: 130,
            clickPre: [130, 260],
            extPoll: 120,
            extPreClick: [160, 320],
            extCloseDelay: [180, 340],
            extTimeout: 21000,
            breakEvery: 30,
            breakSec: [6, 10]
        },
        safe: {
            label: '🛡 Safe',
            color: '#4ade80',
            loopPoll: 320,
            clickPre: [450, 800],
            extPoll: 280,
            extPreClick: [500, 950],
            extCloseDelay: [450, 850],
            extTimeout: 26000,
            breakEvery: 15,
            breakSec: [15, 22]
        }
    };

    const SPEED_ORDER = ['turbo', 'fast', 'safe'];
    const WORK_MODES = [
        { key: 'all_nocmt', label: 'Auto (No Cmt)' },
        { key: 'all', label: 'All (IG+GH)' },
        { key: 'ig_all', label: 'IG Only' },
        { key: 'ig_fl', label: 'IG (F+L)' },
        { key: 'ig_f', label: 'IG Follow' },
        { key: 'gh', label: 'GH Only' }
    ];

    function isVisible(el) {
        if (!el) return false;
        const style = window.getComputedStyle(el);
        return (
            style.display !== 'none' &&
            style.visibility !== 'hidden' &&
            style.opacity !== '0' &&
            el.getClientRects().length > 0
        );
    }

    function getVisible(selector) {
        return Array.from(document.querySelectorAll(selector)).find(isVisible) || null;
    }

    async function waitUntil(conditionFn, timeoutMs = 2500, pollMs = 90) {
        const start = Date.now();
        while (Date.now() - start < timeoutMs) {
            if (conditionFn()) return true;
            await sleep(pollMs);
        }
        return false;
    }

    function parseIgTarget(urlStr) {
        try {
            const u = new URL(urlStr);
            const parts = u.pathname.split('/').filter(Boolean);
            if (!parts.length) return { type: 'unknown', key: '' };
            if (['p', 'reel', 'reels', 'tv'].includes(parts[0].toLowerCase())) {
                return { type: 'like', key: (parts[1] || '').toLowerCase() };
            }
            return { type: 'follow', key: parts[0].toLowerCase() };
        } catch {
            return { type: 'unknown', key: '' };
        }
    }

    function parseGhTarget(urlStr, hintText = '') {
        try {
            const u = new URL(urlStr);
            const targetPath = u.pathname.replace(/\/+$/, '').toLowerCase();
            const segments = targetPath.split('/').filter(Boolean);
            if (!segments.length) return { type: 'unknown', path: '', repoName: '' };
            let type = 'gh_follow';
            if (segments.length >= 2) {
                type = /ফর্ক|fork/i.test(hintText) ? 'gh_fork' : 'gh_star';
            }
            return {
                type,
                path: targetPath,
                repoName: (segments[1] || '').toLowerCase()
            };
        } catch {
            return { type: 'unknown', path: '', repoName: '' };
        }
    }

    function parseLimitDurationMs(txt) {
        let ms = 0;
        const hrMatch = txt.match(/(\d+)\s*(?:ঘণ্টা|ঘন্টা)/);
        const minMatch = txt.match(/(\d+)\s*মিনিট/);
        const secMatch = txt.match(/(\d+)\s*সেকেন্ড/);
        if (hrMatch) ms += parseInt(hrMatch[1], 10) * 3600000;
        if (minMatch) ms += parseInt(minMatch[1], 10) * 60000;
        if (secMatch) ms += parseInt(secMatch[1], 10) * 1000;
        return ms > 0 ? ms : 10 * 60000;
    }

    function formatRemainingShort(ms) {
        const totalSec = Math.max(0, Math.ceil(ms / 1000));
        const mins = Math.floor(totalSec / 60);
        const secs = totalSec % 60;
        if (mins >= 60) {
            const hrs = Math.floor(mins / 60);
            const remM = mins % 60;
            return `${hrs}h ${remM}m`;
        }
        return mins > 0 ? `${mins}m ${secs}s` : `${secs}s`;
    }

    function safeCloseWindow() {
        try {
            window.close();
        } catch {}
    }

    // ==========================================
    // PART 1: PR.SOCIAL UNIFIED CONTROLLER + SHEET AUTH
    // ==========================================
    if (host.includes('pr.social')) {
        let authCreds = GM_getValue('pr_sheet_creds', null); // { userId, password }
        let isAuthActive = false;
        let authErrorMsg = '';
        let sheetTodayStats = { tasks: 0, earned: 0 };
        let pendingSync = GM_getValue('pr_pending_sync', { tasks: 0, earned: 0 });
        let lastSheetSyncAt = 0;
        let isSyncingSheet = false;

        let isRunning = GM_getValue('pr_auto_running', false);
        let workMode = GM_getValue('pr_work_mode', supportsDisplayCapture ? 'all' : 'all_nocmt');
        if (!WORK_MODES.some((m) => m.key === workMode)) workMode = 'all_nocmt';

        let speedMode = GM_getValue('pr_speed_mode', 'turbo');
        if (!SPEED_PROFILES[speedMode]) speedMode = 'turbo';

        let stats = GM_getValue('pr_stats', { done: 0, earned: 0 });
        let igLimitUntil = GM_getValue('pr_ig_limit_until', 0);
        let lastIgCheckAt = 0;

        let isHidden = GM_getValue('pr_hud_hidden', false);
        let isFullHidden = GM_getValue('pr_hud_full_hidden', false);
        let savedPos = GM_getValue('pr_hud_pos', null);

        let stage = 'idle';
        let stageStart = 0;
        let activeUrl = '';
        let currentReward = 0;
        let verifyAttempts = 0;
        let sessionStreak = 0;

        let noTaskSince = 0;
        let lastNetRefreshAt = 0;
        let lastClickedCardSig = '';
        let lastClickedCardAt = 0;

        let snapStream = null;
        let snapVideo = null;
        let pendingScreenshotBlob = null;

        function isDualMode() {
            return workMode === 'all' || workMode === 'all_nocmt';
        }

        function isWebAppConfigured() {
            return GAS_WEBAPP_URL && GAS_WEBAPP_URL.startsWith('https://script.google.com/');
        }

        function postToGoogleSheet(payload) {
            return new Promise((resolve) => {
                if (!isWebAppConfigured()) {
                    resolve({ ok: false, code: 'NO_URL', message: 'Script-এ Apps Script URL বসানো হয়নি!' });
                    return;
                }
                GM_xmlhttpRequest({
                    method: 'POST',
                    url: GAS_WEBAPP_URL,
                    headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                    data: JSON.stringify(payload),
                    timeout: 18000,
                    onload: (res) => {
                        try {
                            const data = JSON.parse(res.responseText);
                            resolve(data);
                        } catch {
                            resolve({ ok: false, code: 'PARSE_ERR', message: 'Sheet রেসপন্স পাওয়া যায়নি!' });
                        }
                    },
                    onerror: () => resolve({ ok: false, code: 'NET_ERR', message: 'নেটওয়ার্ক এরর! Sheet কানেক্ট হয়নি।' }),
                    ontimeout: () => resolve({ ok: false, code: 'TIMEOUT', message: 'Sheet কানেকশন টাইমআউট!' })
                });
            });
        }

        async function syncWithGoogleSheet(credsOverride = null) {
            const creds = credsOverride || authCreds;
            if (!creds || !creds.userId || !creds.password) {
                isAuthActive = false;
                isRunning = false;
                GM_setValue('pr_auto_running', false);
                updateUI();
                return { ok: false, code: 'NO_CREDS' };
            }

            if (isSyncingSheet) return { ok: isAuthActive };
            isSyncingSheet = true;

            const sentTasks = pendingSync.tasks || 0;
            const sentEarned = Number((pendingSync.earned || 0).toFixed(6));

            const res = await postToGoogleSheet({
                action: 'auth_sync',
                userId: creds.userId,
                password: creds.password,
                deltaTasks: sentTasks,
                deltaEarned: sentEarned
            });

            lastSheetSyncAt = Date.now();
            isSyncingSheet = false;

            if (res && res.ok) {
                if (sentTasks > 0 || sentEarned > 0) {
                    pendingSync.tasks = Math.max(0, (pendingSync.tasks || 0) - sentTasks);
                    pendingSync.earned = Math.max(0, Number(((pendingSync.earned || 0) - sentEarned).toFixed(6)));
                    GM_setValue('pr_pending_sync', pendingSync);
                }
                authCreds = creds;
                GM_setValue('pr_sheet_creds', authCreds);
                isAuthActive = true;
                authErrorMsg = '';
                sheetTodayStats = {
                    tasks: Number(res.todayTasks || 0),
                    earned: Number(res.todayEarned || 0)
                };
                updateUI();
                return res;
            }

            if (res && res.code === 'USER_DISABLED') {
                if (sentTasks > 0 || sentEarned > 0) {
                    pendingSync.tasks = Math.max(0, (pendingSync.tasks || 0) - sentTasks);
                    pendingSync.earned = Math.max(0, Number(((pendingSync.earned || 0) - sentEarned).toFixed(6)));
                    GM_setValue('pr_pending_sync', pendingSync);
                }
                isAuthActive = false;
                isRunning = false;
                GM_setValue('pr_auto_running', false);
                authErrorMsg = res.message || 'Account turned OFF by Admin';
                updateUI();
                return res;
            }

            if (res && res.code === 'INVALID_AUTH') {
                isAuthActive = false;
                isRunning = false;
                GM_setValue('pr_auto_running', false);
                authCreds = null;
                GM_setValue('pr_sheet_creds', null);
                authErrorMsg = res.message || 'Invalid User ID or Password';
                updateUI();
                return res;
            }

            if (!isAuthActive) {
                authErrorMsg = res?.message || 'Connection failed';
                updateUI();
            }
            return res;
        }

        function isSnapActive() {
            if (!snapStream) return false;
            const t = snapStream.getVideoTracks()[0];
            return !!(t && t.readyState === 'live');
        }

        function isIgLimited() {
            return igLimitUntil > Date.now();
        }

        function setIgLimit(durationMs) {
            igLimitUntil = Date.now() + durationMs;
            lastIgCheckAt = Date.now();
            GM_setValue('pr_ig_limit_until', igLimitUntil);
        }

        function clearIgLimit() {
            if (igLimitUntil !== 0) {
                igLimitUntil = 0;
                GM_setValue('pr_ig_limit_until', 0);
            }
        }

        function isTaskAllowed(platform, taskType) {
            if (platform !== 'instagram' && platform !== 'github') return false;
            if (workMode === 'all') return true;
            if (workMode === 'all_nocmt') return !(platform === 'instagram' && taskType === 'comment');
            if (workMode === 'gh') return platform === 'github';
            if (platform !== 'instagram') return false;
            if (workMode === 'ig_all') return true;
            if (workMode === 'ig_fl') return taskType === 'follow' || taskType === 'like';
            if (workMode === 'ig_f') return taskType === 'follow';
            return true;
        }

        // ---------- Mobile-Friendly Floating Draggable HUD ----------
        const hud = document.createElement('div');
        hud.style.cssText = `
            position: fixed;
            z-index: 999999;
            font-family: system-ui, -apple-system, sans-serif;
            font-size: 12px;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        `;

        if (savedPos && typeof savedPos.left === 'number' && typeof savedPos.top === 'number') {
            hud.style.left = Math.max(6, Math.min(window.innerWidth - 90, savedPos.left)) + 'px';
            hud.style.top = Math.max(6, Math.min(window.innerHeight - 45, savedPos.top)) + 'px';
        } else {
            hud.style.bottom = '14px';
            hud.style.right = '10px';
        }

        hud.innerHTML = `
            <div id="pr-full-panel" style="
                width: min(286px, calc(100vw - 16px));
                background: rgba(15, 23, 42, 0.96);
                color: #f8fafc;
                border: 1px solid rgba(148, 163, 184, 0.3);
                border-radius: 12px;
                padding: 10px;
                box-shadow: 0 10px 28px rgba(0,0,0,0.55);
                backdrop-filter: blur(8px);
            ">
                <div id="pr-drag-handle" title="Drag to move" style="
                    display: flex;
                    justify-content: space-between;
                    align-items: center;
                    margin-bottom: 8px;
                    cursor: grab;
                    padding-bottom: 6px;
                    border-bottom: 1px solid rgba(148,163,184,0.18);
                    touch-action: none;
                ">
                    <span id="pr-brand-title" style="font-weight:700;font-size:12.5px;color:#38bdf8;">⠿ PR Mises Bot</span>
                    <div style="display:flex;align-items:center;gap:4px;">
                        <span id="pr-stats-badge" style="background:#1e293b;padding:2px 6px;border-radius:6px;color:#4ade80;font-weight:600;font-size:11px;">
                            0 | $0.0000
                        </span>
                        <button id="pr-clear-btn" title="Clear local counter" style="
                            background: #1e293b;
                            color: #f87171;
                            border: 1px solid rgba(248,113,113,0.3);
                            border-radius: 6px;
                            width: 24px;
                            height: 24px;
                            line-height: 20px;
                            text-align: center;
                            cursor: pointer;
                            font-weight: 700;
                            font-size: 12px;
                            padding: 0;
                        ">↺</button>
                        <button id="pr-logout-btn" title="Logout / Switch User" style="
                            display: none;
                            background: #1e293b;
                            color: #fbbf24;
                            border: 1px solid rgba(251,191,36,0.3);
                            border-radius: 6px;
                            width: 24px;
                            height: 24px;
                            line-height: 20px;
                            text-align: center;
                            cursor: pointer;
                            font-weight: 700;
                            font-size: 11px;
                            padding: 0;
                        ">⏏</button>
                        <button id="pr-hide-btn" title="Minimize" style="
                            background: #1e293b;
                            color: #cbd5e1;
                            border: 1px solid rgba(148,163,184,0.25);
                            border-radius: 6px;
                            width: 24px;
                            height: 24px;
                            line-height: 20px;
                            text-align: center;
                            cursor: pointer;
                            font-weight: 700;
                            padding: 0;
                        ">—</button>
                    </div>
                </div>

                <!-- LOGIN VIEW -->
                <div id="pr-login-view" style="display:none;">
                    <div id="pr-login-msg" style="
                        background:#0f172a;
                        border:1px solid #1e293b;
                        border-radius:6px;
                        padding:6px 8px;
                        margin-bottom:8px;
                        color:#fbbf24;
                        font-size:11px;
                    ">🔐 Google Sheet User ID ও Password দিন</div>
                    <input id="pr-login-id" type="text" placeholder="User ID" style="
                        width:100%;box-sizing:border-box;margin-bottom:6px;padding:8px 10px;
                        border-radius:7px;border:1px solid #334155;background:#0f172a;color:#fff;font-size:13px;outline:none;
                    " />
                    <input id="pr-login-pass" type="password" placeholder="Password" style="
                        width:100%;box-sizing:border-box;margin-bottom:8px;padding:8px 10px;
                        border-radius:7px;border:1px solid #334155;background:#0f172a;color:#fff;font-size:13px;outline:none;
                    " />
                    <button id="pr-login-btn" style="
                        width:100%;padding:9px;border:none;border-radius:8px;
                        background:#2563eb;color:#fff;font-weight:700;cursor:pointer;font-size:12.5px;
                    ">🔐 Verify & Login</button>
                </div>

                <!-- BOT CONTROLS VIEW -->
                <div id="pr-bot-view" style="display:none;">
                    <div id="pr-status-text" style="
                        background: #0f172a;
                        border: 1px solid #1e293b;
                        border-radius: 6px;
                        padding: 6px 8px;
                        margin-bottom: 5px;
                        color: #cbd5e1;
                        white-space: nowrap;
                        overflow: hidden;
                        text-overflow: ellipsis;
                        font-size: 11.5px;
                    ">Status: Idle</div>
                    <div id="pr-sheet-info" style="
                        font-size: 10.5px;
                        color: #94a3b8;
                        margin-bottom: 7px;
                        display: flex;
                        justify-content: space-between;
                    ">
                        <span id="pr-user-label">👤 -</span>
                        <span id="pr-sheet-today">Sheet: 0 | $0.0000</span>
                    </div>
                    <div style="display:flex;gap:5px;margin-bottom:6px;">
                        <button id="pr-toggle-btn" style="flex:1;padding:9px 5px;border:none;border-radius:8px;font-weight:700;cursor:pointer;color:#fff;font-size:12px;"></button>
                        <button id="pr-mode-btn" title="Switch Mode" style="padding:9px 7px;border:none;border-radius:8px;font-weight:600;cursor:pointer;background:#334155;color:#e2e8f0;font-size:11px;"></button>
                        <button id="pr-speed-btn" title="Switch Speed" style="padding:9px 7px;border:none;border-radius:8px;font-weight:700;cursor:pointer;background:#1e293b;border:1px solid rgba(148,163,184,0.25);font-size:11px;"></button>
                    </div>
                    <button id="pr-snap-btn" style="
                        width: 100%;
                        padding: 6px 8px;
                        border: 1px solid rgba(148,163,184,0.25);
                        border-radius: 8px;
                        font-weight: 700;
                        cursor: pointer;
                        font-size: 11px;
                    "></button>
                </div>
            </div>

            <div id="pr-mini-pill" title="Tap to Open | Drag to move" style="
                display: none;
                align-items: center;
                gap: 6px;
                background: rgba(15, 23, 42, 0.96);
                color: #f8fafc;
                border: 1px solid rgba(148, 163, 184, 0.4);
                border-radius: 999px;
                padding: 8px 12px;
                box-shadow: 0 6px 18px rgba(0,0,0,0.45);
                cursor: grab;
                font-weight: 700;
                font-size: 12px;
                touch-action: none;
            ">
                <span id="pr-mini-dot" style="width:9px;height:9px;border-radius:50%;background:#dc2626;display:inline-block;"></span>
                <span>⚡ Bot</span>
            </div>
        `;
        document.body.appendChild(hud);

        const fullPanel = hud.querySelector('#pr-full-panel');
        const miniPill = hud.querySelector('#pr-mini-pill');
        const dragHandle = hud.querySelector('#pr-drag-handle');
        const clearBtn = hud.querySelector('#pr-clear-btn');
        const logoutBtn = hud.querySelector('#pr-logout-btn');
        const hideBtn = hud.querySelector('#pr-hide-btn');
        const miniDot = hud.querySelector('#pr-mini-dot');

        const loginView = hud.querySelector('#pr-login-view');
        const loginMsg = hud.querySelector('#pr-login-msg');
        const loginIdInput = hud.querySelector('#pr-login-id');
        const loginPassInput = hud.querySelector('#pr-login-pass');
        const loginBtn = hud.querySelector('#pr-login-btn');

        const botView = hud.querySelector('#pr-bot-view');
        const userLabelEl = hud.querySelector('#pr-user-label');
        const sheetTodayEl = hud.querySelector('#pr-sheet-today');
        const toggleBtn = hud.querySelector('#pr-toggle-btn');
        const modeBtn = hud.querySelector('#pr-mode-btn');
        const speedBtn = hud.querySelector('#pr-speed-btn');
        const snapBtn = hud.querySelector('#pr-snap-btn');
        const statusEl = hud.querySelector('#pr-status-text');
        const statsEl = hud.querySelector('#pr-stats-badge');

        function getProfile() {
            return SPEED_PROFILES[speedMode] || SPEED_PROFILES.turbo;
        }

        function getWorkModeObj() {
            return WORK_MODES.find((m) => m.key === workMode) || WORK_MODES[0];
        }

        function clampHudToViewport() {
            if (!hud.style.left || !hud.style.top) return;
            const curLeft = parseInt(hud.style.left, 10) || 0;
            const curTop = parseInt(hud.style.top, 10) || 0;
            const maxL = Math.max(6, window.innerWidth - hud.offsetWidth - 6);
            const maxT = Math.max(6, window.innerHeight - hud.offsetHeight - 6);
            hud.style.left = Math.max(6, Math.min(maxL, curLeft)) + 'px';
            hud.style.top = Math.max(6, Math.min(maxT, curTop)) + 'px';
        }

        function applyVisibility() {
            if (isFullHidden) {
                hud.style.display = 'none';
                return;
            }
            hud.style.display = 'block';
            fullPanel.style.display = isHidden ? 'none' : 'block';
            miniPill.style.display = isHidden ? 'flex' : 'none';
            clampHudToViewport();
        }

        function setStatus(text, color = '#cbd5e1') {
            if (statusEl.textContent !== text) statusEl.textContent = text;
            if (statusEl.style.color !== color) statusEl.style.color = color;
        }

        function updateUI() {
            const prof = getProfile();
            const wm = getWorkModeObj();
            const snapOn = isSnapActive();

            if (!isAuthActive) {
                loginView.style.display = 'block';
                botView.style.display = 'none';
                logoutBtn.style.display = authCreds ? 'inline-block' : 'none';
                if (!isWebAppConfigured()) {
                    loginMsg.textContent = '⚠️ Script-এ Google Apps Script URL বসান!';
                    loginMsg.style.color = '#f87171';
                } else if (authErrorMsg) {
                    loginMsg.textContent = `⛔ ${authErrorMsg}`;
                    loginMsg.style.color = '#f87171';
                } else {
                    loginMsg.textContent = '🔐 Google Sheet User ID ও Password দিন';
                    loginMsg.style.color = '#fbbf24';
                }
            } else {
                loginView.style.display = 'none';
                botView.style.display = 'block';
                logoutBtn.style.display = 'inline-block';
                userLabelEl.textContent = `👤 ${authCreds?.userId || '-'}`;
                sheetTodayEl.textContent = `Sheet: ${sheetTodayStats.tasks} | $${sheetTodayStats.earned.toFixed(4)}`;
            }

            toggleBtn.textContent = isRunning ? '⏸ ON' : '▶ OFF';
            toggleBtn.style.backgroundColor = isRunning ? '#16a34a' : '#dc2626';
            miniDot.style.backgroundColor = isRunning && isAuthActive ? '#4ade80' : '#ef4444';
            modeBtn.textContent = wm.label;
            speedBtn.textContent = prof.label;
            speedBtn.style.color = prof.color;
            statsEl.textContent = `${stats.done} | $${stats.earned.toFixed(4)}`;

            if (!supportsDisplayCapture) {
                snapBtn.textContent = '📱 Mobile: Auto (No Cmt) মোডে চালান';
                snapBtn.style.backgroundColor = '#1e293b';
                snapBtn.style.color = '#94a3b8';
            } else {
                snapBtn.textContent = snapOn
                    ? '📷 Auto-Screenshot: ON ✅ (Stop)'
                    : '📷 Auto-Screenshot: OFF (Enable)';
                snapBtn.style.backgroundColor = snapOn ? '#065f46' : '#1e293b';
                snapBtn.style.color = snapOn ? '#6ee7b7' : '#fbbf24';
            }

            applyVisibility();
        }

        // ---------- Login & Logout Actions ----------
        async function handleLogin() {
            const uid = loginIdInput.value.trim();
            const pwd = loginPassInput.value.trim();
            if (!uid || !pwd) {
                authErrorMsg = 'User ID এবং Password লিখুন!';
                updateUI();
                return;
            }
            loginBtn.disabled = true;
            loginBtn.textContent = '⏳ Checking Google Sheet...';
            authErrorMsg = '';
            const res = await syncWithGoogleSheet({ userId: uid, password: pwd });
            loginBtn.disabled = false;
            loginBtn.textContent = '🔐 Verify & Login';

            if (res && res.ok) {
                setStatus('✅ Sheet Connected!', '#4ade80');
                updateUI();
            }
        }

        loginBtn.addEventListener('click', handleLogin);
        loginPassInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') handleLogin();
        });

        logoutBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            isRunning = false;
            isAuthActive = false;
            authCreds = null;
            authErrorMsg = '';
            GM_setValue('pr_auto_running', false);
            GM_setValue('pr_sheet_creds', null);
            GM_setValue('pr_task_info', null);
            updateUI();
        });

        // ---------- Auto Screenshot Capture Helpers ----------
        function stopAutoSnap() {
            if (snapStream) {
                snapStream.getTracks().forEach((t) => t.stop());
                snapStream = null;
            }
            if (snapVideo) {
                snapVideo.srcObject = null;
                snapVideo.remove();
                snapVideo = null;
            }
            updateUI();
        }

        async function startAutoSnap() {
            if (!supportsDisplayCapture) {
                workMode = 'all_nocmt';
                GM_setValue('pr_work_mode', workMode);
                setStatus('✅ Switched to Auto (No Cmt)', '#4ade80');
                updateUI();
                return false;
            }
            try {
                const stream = await navigator.mediaDevices.getDisplayMedia({
                    video: { frameRate: { ideal: 10, max: 15 } },
                    audio: false
                });

                const track = stream.getVideoTracks()[0];
                const settings = track.getSettings ? track.getSettings() : {};
                if (settings.displaySurface === 'browser') {
                    setStatus('⚠️ Window বা Entire Screen দিন!', '#fbbf24');
                }

                snapStream = stream;
                track.addEventListener('ended', () => {
                    snapStream = null;
                    if (snapVideo) {
                        snapVideo.remove();
                        snapVideo = null;
                    }
                    setStatus('Auto-Screenshot stopped', '#94a3b8');
                    updateUI();
                });

                snapVideo = document.createElement('video');
                snapVideo.muted = true;
                snapVideo.playsInline = true;
                snapVideo.srcObject = stream;
                snapVideo.style.cssText =
                    'position:fixed;bottom:0;right:0;width:2px;height:2px;opacity:0.01;pointer-events:none;z-index:-1;';
                document.body.appendChild(snapVideo);
                await snapVideo.play().catch(() => {});

                setStatus('✅ Auto-Screenshot Ready!', '#4ade80');
                updateUI();
                return true;
            } catch {
                setStatus('Screenshot permission cancelled', '#f87171');
                stopAutoSnap();
                return false;
            }
        }

        async function captureScreenBlob() {
            if (!isSnapActive()) return null;
            const track = snapStream.getVideoTracks()[0];

            try {
                let width = 0;
                let height = 0;
                let source = null;

                if (typeof ImageCapture !== 'undefined') {
                    try {
                        const ic = new ImageCapture(track);
                        const bitmap = await ic.grabFrame();
                        width = bitmap.width;
                        height = bitmap.height;
                        source = bitmap;
                    } catch {}
                }

                if (!source && snapVideo && snapVideo.videoWidth > 0) {
                    width = snapVideo.videoWidth;
                    height = snapVideo.videoHeight;
                    source = snapVideo;
                }

                if (!source || !width || !height) return null;

                const scale = width > 1600 ? 1600 / width : 1;
                const canvas = document.createElement('canvas');
                canvas.width = Math.round(width * scale);
                canvas.height = Math.round(height * scale);

                const ctx = canvas.getContext('2d');
                ctx.drawImage(source, 0, 0, canvas.width, canvas.height);
                if (typeof source.close === 'function') source.close();

                const px1 = ctx.getImageData(Math.floor(canvas.width / 2), Math.floor(canvas.height / 2), 1, 1).data;
                const px2 = ctx.getImageData(25, 25, 1, 1).data;
                if (px1[0] === 0 && px1[1] === 0 && px1[2] === 0 && px2[0] === 0 && px2[1] === 0 && px2[2] === 0) {
                    return null;
                }

                return await new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
            } catch (err) {
                console.error('[PR Smart Bot] Capture error:', err);
                return null;
            }
        }

        async function attachScreenshotBlob(blob) {
            if (!blob) return false;
            const file = new File([blob], 'screenshot.png', {
                type: 'image/png',
                lastModified: Date.now()
            });

            let reportBtn = findReportButton();
            if (
                reportBtn &&
                reportBtn.textContent.includes('রিপোর্টটি যোগ করুন') &&
                !document.body.innerText.includes('একটি স্ক্রিনশট যোগ করুন')
            ) {
                reportBtn.click();
                await sleep(350);
            }

            const isReadyToSend = () => {
                const b = findReportButton();
                return !!(
                    b &&
                    (b.textContent.includes('যাচাইয়ের জন্য পাঠান') || b.textContent.includes('যাচাইয়ের জন্য পাঠান'))
                );
            };

            const fileInputs = Array.from(document.querySelectorAll('input[type="file"]'));
            for (const inp of fileInputs) {
                try {
                    const dt = new DataTransfer();
                    dt.items.add(file);
                    inp.files = dt.files;
                    inp.dispatchEvent(new Event('input', { bubbles: true }));
                    inp.dispatchEvent(new Event('change', { bubbles: true }));
                } catch {}
            }

            if (await waitUntil(isReadyToSend, 900, 100)) return true;

            try {
                const dtPaste = new DataTransfer();
                dtPaste.items.add(file);
                const pasteEvt = new ClipboardEvent('paste', {
                    bubbles: true,
                    cancelable: true,
                    clipboardData: dtPaste
                });
                document.dispatchEvent(pasteEvt);
                window.dispatchEvent(pasteEvt);
            } catch {}

            if (await waitUntil(isReadyToSend, 900, 100)) return true;

            const dropTarget = Array.from(document.querySelectorAll('div, label')).find(
                (el) => isVisible(el) && el.textContent.includes('স্ক্রিনশটটি এখানে')
            );
            if (dropTarget) {
                try {
                    const dtDrop = new DataTransfer();
                    dtDrop.items.add(file);
                    dropTarget.dispatchEvent(new DragEvent('dragenter', { bubbles: true, dataTransfer: dtDrop }));
                    dropTarget.dispatchEvent(new DragEvent('dragover', { bubbles: true, dataTransfer: dtDrop }));
                    dropTarget.dispatchEvent(new DragEvent('drop', { bubbles: true, dataTransfer: dtDrop }));
                } catch {}
                if (await waitUntil(isReadyToSend, 900, 100)) return true;
            }

            return isReadyToSend();
        }

        snapBtn.addEventListener('click', async () => {
            if (isSnapActive()) {
                stopAutoSnap();
            } else {
                await startAutoSnap();
            }
        });

        // ---------- Smooth Mobile Touch & Mouse Drag ----------
        let dragging = false;
        let dragMoved = false;
        let dragStartX = 0;
        let dragStartY = 0;
        let origLeft = 0;
        let origTop = 0;

        function startDrag(clientX, clientY) {
            const rect = hud.getBoundingClientRect();
            hud.style.left = rect.left + 'px';
            hud.style.top = rect.top + 'px';
            hud.style.right = 'auto';
            hud.style.bottom = 'auto';

            dragging = true;
            dragMoved = false;
            dragStartX = clientX;
            dragStartY = clientY;
            origLeft = rect.left;
            origTop = rect.top;
            dragHandle.style.cursor = 'grabbing';
            miniPill.style.cursor = 'grabbing';
        }

        function moveDrag(clientX, clientY) {
            if (!dragging) return;
            const dx = clientX - dragStartX;
            const dy = clientY - dragStartY;
            if (Math.abs(dx) > 4 || Math.abs(dy) > 4) dragMoved = true;
            const maxL = Math.max(6, window.innerWidth - hud.offsetWidth - 6);
            const maxT = Math.max(6, window.innerHeight - hud.offsetHeight - 6);
            hud.style.left = Math.max(6, Math.min(maxL, origLeft + dx)) + 'px';
            hud.style.top = Math.max(6, Math.min(maxT, origTop + dy)) + 'px';
        }

        function endDrag() {
            if (!dragging) return;
            dragging = false;
            dragHandle.style.cursor = 'grab';
            miniPill.style.cursor = 'grab';
            if (dragMoved) {
                GM_setValue('pr_hud_pos', {
                    left: parseInt(hud.style.left, 10),
                    top: parseInt(hud.style.top, 10)
                });
            }
        }

        [dragHandle, miniPill].forEach((handle) => {
            handle.addEventListener('mousedown', (e) => {
                if (e.target.closest('button, input')) return;
                e.preventDefault();
                startDrag(e.clientX, e.clientY);
            });
            handle.addEventListener('touchstart', (e) => {
                if (e.target.closest('button, input')) return;
                const t = e.touches[0];
                startDrag(t.clientX, t.clientY);
            }, { passive: true });
        });

        document.addEventListener('mousemove', (e) => moveDrag(e.clientX, e.clientY));
        document.addEventListener('touchmove', (e) => {
            if (!dragging) return;
            e.preventDefault();
            const t = e.touches[0];
            moveDrag(t.clientX, t.clientY);
        }, { passive: false });
        document.addEventListener('mouseup', endDrag);
        document.addEventListener('touchend', endDrag);
        window.addEventListener('resize', clampHudToViewport);

        clearBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            stats = { done: 0, earned: 0 };
            sessionStreak = 0;
            clearIgLimit();
            GM_setValue('pr_stats', stats);
            setStatus('Local counter cleared!', '#4ade80');
            updateUI();
        });

        hideBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            isHidden = true;
            GM_setValue('pr_hud_hidden', true);
            applyVisibility();
        });

        miniPill.addEventListener('click', () => {
            if (dragMoved) return;
            isHidden = false;
            GM_setValue('pr_hud_hidden', false);
            applyVisibility();
        });

        document.addEventListener('keydown', (e) => {
            if (e.altKey && e.key.toLowerCase() === 'h') {
                isFullHidden = !isFullHidden;
                GM_setValue('pr_hud_full_hidden', isFullHidden);
                applyVisibility();
            }
        });

        toggleBtn.addEventListener('click', async () => {
            if (!isRunning) {
                setStatus('Verifying sheet status...', '#38bdf8');
                const res = await syncWithGoogleSheet();
                if (!res || !res.ok) return;
            }
            isRunning = !isRunning;
            GM_setValue('pr_auto_running', isRunning);
            stage = 'idle';
            activeUrl = '';
            verifyAttempts = 0;
            noTaskSince = 0;
            lastClickedCardSig = '';
            pendingScreenshotBlob = null;
            clearIgLimit();
            GM_setValue('pr_task_info', null);
            setStatus(isRunning ? 'Starting...' : 'Paused by user', isRunning ? '#38bdf8' : '#f87171');
            updateUI();
        });

        modeBtn.addEventListener('click', () => {
            const idx = WORK_MODES.findIndex((m) => m.key === workMode);
            workMode = WORK_MODES[(idx + 1) % WORK_MODES.length].key;
            GM_setValue('pr_work_mode', workMode);
            noTaskSince = 0;
            lastClickedCardSig = '';
            clearIgLimit();
            updateUI();
        });

        speedBtn.addEventListener('click', () => {
            const idx = SPEED_ORDER.indexOf(speedMode);
            speedMode = SPEED_ORDER[(idx + 1) % SPEED_ORDER.length];
            GM_setValue('pr_speed_mode', speedMode);
            updateUI();
        });

        updateUI();

        if (authCreds && authCreds.userId && authCreds.password) {
            loginIdInput.value = authCreds.userId;
            loginPassInput.value = authCreds.password;
            syncWithGoogleSheet();
        } else {
            isRunning = false;
            GM_setValue('pr_auto_running', false);
        }

        function findCancelButton() {
            const direct = getVisible('button[data-go="cancel"]');
            if (direct) return direct;
            const btns = Array.from(document.querySelectorAll('button, a'));
            return btns.find((el) => isVisible(el) && el.textContent.includes('টাস্ক বাতিল')) || null;
        }

        async function cancelTaskWithConfirm(prof, prevHref = '') {
            let yesBtn = getVisible('button[data-go="cancel-yes"]');
            if (yesBtn) {
                setStatus('🗑 Confirming cancel...', '#fb923c');
                await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                yesBtn.click();
                await waitUntil(() => !getVisible('button[data-go="cancel-yes"]'), 2500, prof.loopPoll);
                await sleep(300);
                return true;
            }

            const cancelBtn = findCancelButton();
            if (cancelBtn) {
                setStatus('🗑 Cancelling task...', '#fb923c');
                await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                cancelBtn.click();

                const modalOpened = await waitUntil(() => !!getVisible('button[data-go="cancel-yes"]'), 2000, prof.loopPoll);
                if (modalOpened) {
                    yesBtn = getVisible('button[data-go="cancel-yes"]');
                    if (yesBtn) {
                        await sleep(rand(120, 240));
                        yesBtn.click();
                        await waitUntil(() => !getVisible('button[data-go="cancel-yes"]'), 2500, prof.loopPoll);
                        await sleep(300);
                        return true;
                    }
                }

                const changed = await waitUntil(
                    () =>
                        !findCancelButton() ||
                        (prevHref && (!getVisible('a[data-go="do-open"]') || getVisible('a[data-go="do-open"]').href !== prevHref)),
                    1400,
                    prof.loopPoll
                );
                return changed;
            }
            return false;
        }

        async function reportBrokenLink(prof, prevHref = '') {
            let reportedBtn = getVisible('button[data-go="reported"]');
            if (reportedBtn) {
                setStatus('🚩 Reporting broken link...', '#fb923c');
                await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                reportedBtn.click();
                await waitUntil(
                    () =>
                        !getVisible('button[data-go="reported"]') &&
                        (!prevHref || !getVisible('a[data-go="do-open"]') || getVisible('a[data-go="do-open"]').href !== prevHref),
                    2500,
                    prof.loopPoll
                );
                await sleep(300);
                return true;
            }

            const reportLinkBtn = getVisible('button[data-go="report"]');
            if (reportLinkBtn) {
                setStatus('🚩 Reporting broken link...', '#fb923c');
                await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                reportLinkBtn.click();

                const modalOpened = await waitUntil(() => !!getVisible('button[data-go="reported"]'), 2200, prof.loopPoll);
                if (modalOpened) {
                    reportedBtn = getVisible('button[data-go="reported"]');
                    if (reportedBtn) {
                        await sleep(rand(150, 300));
                        reportedBtn.click();
                        await waitUntil(
                            () =>
                                !getVisible('button[data-go="reported"]') &&
                                (!prevHref || !getVisible('a[data-go="do-open"]') || getVisible('a[data-go="do-open"]').href !== prevHref),
                            2500,
                            prof.loopPoll
                        );
                        await sleep(300);
                        return true;
                    }
                }
            }
            return false;
        }

        async function cancelOrReportTask(prof, prevHref, preferReport = false) {
            if (preferReport) {
                const reported = await reportBrokenLink(prof, prevHref);
                if (reported) return true;
            }

            const cancelled = await cancelTaskWithConfirm(prof, prevHref);
            if (cancelled) return true;

            if (!preferReport) {
                return await reportBrokenLink(prof, prevHref);
            }
            return false;
        }

        function findBusyOrCountdownButton() {
            const btns = Array.from(document.querySelectorAll('button'));
            return (
                btns.find((b) => {
                    if (!isVisible(b) || hud.contains(b)) return false;
                    const txt = b.textContent.trim();
                    return (
                        /\d+\s*সেকেন্ড পর/.test(txt) ||
                        txt.includes('চালু হচ্ছে') ||
                        txt.includes('যাচাই হচ্ছে') ||
                        txt.includes('পাঠানো হচ্ছে') ||
                        txt.includes('অপেক্ষা করুন')
                    );
                }) || null
            );
        }

        function findReportButton() {
            const btns = Array.from(document.querySelectorAll('button'));
            return (
                btns.find((b) => {
                    if (!isVisible(b) || hud.contains(b)) return false;
                    const txt = b.textContent.trim();
                    return (
                        txt.includes('রিপোর্টটি যোগ করুন') ||
                        txt.includes('যাচাইয়ের জন্য পাঠান') ||
                        txt.includes('যাচাইয়ের জন্য পাঠান') ||
                        txt.includes('পাঠানো হচ্ছে')
                    );
                }) || null
            );
        }

        function findCommentOpenLink() {
            const direct = getVisible('a[data-go="do-open"]');
            if (direct) return direct;
            const links = Array.from(document.querySelectorAll('a[href*="instagram.com/"]'));
            return links.find((a) => isVisible(a) && /\/(p|reel|reels)\//i.test(a.href)) || null;
        }

        function getCurrentPanelHeadingText() {
            const headings = Array.from(document.querySelectorAll('h1, h2, h3'));
            for (const h of headings) {
                if (!isVisible(h) || hud.contains(h)) continue;
                const t = h.textContent.trim();
                if (/(Instagram|GitHub|Telegram|LinkedIn|TikTok|YouTube|Twitter|Facebook|Snapchat|Reddit|Pinterest|Discord|ফলো|লাইক|কমেন্ট|স্টার|ফর্ক|যোগদান)/i.test(t)) {
                    return t;
                }
            }
            return '';
        }

        function getCurrentPanelPlatform() {
            const t = getCurrentPanelHeadingText();
            if (!t) return null;
            if (/Instagram/i.test(t) && /(ফলো|লাইক|কমেন্ট)/i.test(t)) return 'instagram';
            if (/GitHub/i.test(t) && /(স্টার|ফলো|ফর্ক)/i.test(t)) return 'github';
            if (!/Instagram|GitHub/i.test(t)) return 'other';
            return null;
        }

        function hasAnyTaskOnPanel() {
            return !!(
                getVisible('button[data-go="reported"]') ||
                getVisible('button[data-go="cancel-yes"]') ||
                getVisible('button[data-go="next"]') ||
                getVisible('button[data-go="resume"]') ||
                getVisible('button[data-go="start"]') ||
                findBusyOrCountdownButton() ||
                getVisible('a[data-go="do-open"]') ||
                getVisible('button[data-go="apicheck"]') ||
                (findReportButton() && findCommentOpenLink())
            );
        }

        function getCardTaskType(txt) {
            if (/Instagram-?এ কমেন্ট|Instagram কমেন্ট/i.test(txt)) return { platform: 'instagram', taskType: 'comment' };
            if (/Instagram ফলো/i.test(txt)) return { platform: 'instagram', taskType: 'follow' };
            if (/Instagram লাইক/i.test(txt)) return { platform: 'instagram', taskType: 'like' };
            if (/GitHub-?এ ফর্ক|GitHub ফর্ক/i.test(txt)) return { platform: 'github', taskType: 'gh_fork' };
            if (/GitHub-?এ স্টার|GitHub স্টার/i.test(txt)) return { platform: 'github', taskType: 'gh_star' };
            if (/GitHub ফলো/i.test(txt)) return { platform: 'github', taskType: 'gh_follow' };
            return null;
        }

        function findAvailableTaskCard() {
            const candidates = Array.from(document.querySelectorAll('div, button, a, li, [role="button"]'));
            const matches = [];

            for (const el of candidates) {
                if (!isVisible(el)) continue;
                if (hud.contains(el)) continue;
                if (el.hasAttribute('data-net') || el.closest('[data-net], nav, aside')) continue;

                const rect = el.getBoundingClientRect();
                if (rect.height < 40 || rect.height > 210 || rect.width < 130) continue;

                const txt = (el.innerText || '').trim();
                if (!txt || txt.length > 240) continue;
                if (txt.includes('শুরু করুন') || txt.includes('যাচাই করুন') || txt.includes('পরের টাস্ক') || txt.includes('চালু হচ্ছে')) {
                    continue;
                }

                const prices = txt.match(/\$\s*0\.\d+/g);
                if (!prices || prices.length !== 1) continue;

                const info = getCardTaskType(txt);
                if (!info || !isTaskAllowed(info.platform, info.taskType)) continue;
                if (info.platform === 'instagram' && isIgLimited()) continue;

                const isClickable =
                    el.matches('button, a, [role="button"], [tabindex]') ||
                    window.getComputedStyle(el).cursor === 'pointer';
                if (!isClickable) continue;

                const sig = txt.replace(/\s+/g, ' ').slice(0, 60);
                if (lastClickedCardSig === sig && Date.now() - lastClickedCardAt < 4000) continue;

                matches.push({ el, area: rect.width * rect.height, sig, info });
            }

            if (!matches.length) return null;

            matches.sort((a, b) => {
                const topA = a.el.getBoundingClientRect().top;
                const topB = b.el.getBoundingClientRect().top;
                if (Math.abs(topA - topB) > 12) return topA - topB;
                return a.area - b.area;
            });

            return matches[0];
        }

        function findNetBtn(net) {
            return (
                getVisible(`button.sl[data-net="${net}"]`) ||
                getVisible(`button[data-net="${net}"]`) ||
                document.querySelector(`button.sl[data-net="${net}"]`) ||
                document.querySelector(`button[data-net="${net}"]`)
            );
        }

        function isOnGithubTab() {
            const ghBtn = findNetBtn('github');
            const igBtn = findNetBtn('instagram');
            if (ghBtn && ghBtn.getAttribute('aria-pressed') === 'true') return true;
            if (igBtn && igBtn.getAttribute('aria-pressed') === 'true') return false;
            const txt = document.body?.innerText || '';
            return (
                txt.includes('এই মুহূর্তে কোনো GitHub টাস্ক নেই') ||
                txt.includes('GitHub-এ স্টার') ||
                txt.includes('GitHub-এ ফর্ক') ||
                txt.includes('GitHub ফলো')
            );
        }

        function isOnInstagramTab() {
            const igBtn = findNetBtn('instagram');
            return !!(igBtn && igBtn.getAttribute('aria-pressed') === 'true');
        }

        function detectInstagramTimeLimit() {
            if (workMode === 'gh' || isOnGithubTab()) return null;
            const txt = document.body?.innerText || '';
            if (
                txt.includes('আপনার অ্যাকাউন্ট নিরাপদ রাখতে একটি বিরতি') ||
                txt.includes('ঘণ্টার সীমা পূর্ণ হয়েছে') ||
                txt.includes('ঘন্টার সীমা পূর্ণ হয়েছে') ||
                txt.includes('ঘণ্টার সীমা পূর্ণ')
            ) {
                const timeMatch = txt.match(/(\d+\s*(?:মিনিট|ঘণ্টা|ঘন্টা|সেকেন্ড))/);
                return {
                    label: timeMatch ? timeMatch[1] : 'Hourly Limit',
                    durationMs: parseLimitDurationMs(txt)
                };
            }
            return null;
        }

        async function clickNetTab(net) {
            const btn = findNetBtn(net);
            if (!btn) return false;
            btn.scrollIntoView({ block: 'nearest' });
            btn.click();
            return true;
        }

        async function checkInstagramLimitStatus() {
            lastIgCheckAt = Date.now();
            setStatus('🔍 Checking if IG limit ended...', '#38bdf8');
            await clickNetTab('instagram');
            await sleep(2000);
            if (!isRunning || !isAuthActive) return false;

            const stillLimited = detectInstagramTimeLimit();
            if (stillLimited) {
                setIgLimit(stillLimited.durationMs);
                setStatus(`⏳ IG still limited (${stillLimited.label})`, '#fbbf24');
                if (isDualMode()) {
                    await clickNetTab('github');
                    await sleep(1800);
                }
                return false;
            }

            clearIgLimit();
            noTaskSince = 0;
            setStatus('✅ IG Limit Ended! Auto-Starting...', '#4ade80');
            return true;
        }

        async function cycleNetworkToRefresh() {
            lastNetRefreshAt = Date.now();

            if (isIgLimited()) {
                const dueForIgCheck =
                    Date.now() >= igLimitUntil || Date.now() - lastIgCheckAt >= (isDualMode() ? 40000 : 60000);

                if (dueForIgCheck) {
                    const unlocked = await checkInstagramLimitStatus();
                    if (unlocked || !isRunning || !isAuthActive) return;
                    noTaskSince = 0;
                    return;
                }

                if (isDualMode()) {
                    setStatus(`🔄 Refreshing GH (IG ${formatRemainingShort(igLimitUntil - Date.now())})...`, '#60a5fa');
                    if (isOnGithubTab()) {
                        await clickNetTab('instagram');
                        await sleep(1100);
                        if (!isRunning || !isAuthActive) return;
                    }
                    await clickNetTab('github');
                    await sleep(1800);
                    noTaskSince = 0;
                    return;
                }

                noTaskSince = 0;
                return;
            }

            if (workMode === 'gh') {
                if (isOnGithubTab()) {
                    setStatus('🔄 Refreshing: GH → IG...', '#60a5fa');
                    await clickNetTab('instagram');
                    await sleep(1600);
                    if (!isRunning || !isAuthActive) return;
                }
                setStatus('🔄 Returning: IG → GH...', '#60a5fa');
                await clickNetTab('github');
                await sleep(2200);
                noTaskSince = 0;
                return;
            }

            if (!isOnGithubTab()) {
                setStatus('🔄 Switching: IG → GH...', '#38bdf8');
                await clickNetTab('github');
                await sleep(1700);
                if (!isRunning || !isAuthActive) return;

                if (isDualMode() && (hasAnyTaskOnPanel() || findAvailableTaskCard())) {
                    setStatus('✅ GitHub task found!', '#4ade80');
                    noTaskSince = 0;
                    return;
                }
            }

            setStatus('🔄 Returning: GH → IG...', '#38bdf8');
            await clickNetTab('instagram');
            await sleep(1600);

            if (isRunning && isAuthActive && isOnGithubTab()) {
                await clickNetTab('instagram');
                await sleep(1500);
            }

            noTaskSince = 0;
        }

        function extractCommentInfo() {
            const allEls = Array.from(document.querySelectorAll('div, span, p, h3, h4, label'));
            const labelEl = allEls.find((el) => {
                if (!isVisible(el)) return false;
                const txt = el.textContent.trim();
                return txt === 'কমেন্টটি কপি করুন' || (txt.includes('কমেন্টটি কপি করুন') && txt.length < 40);
            });
            if (!labelEl) return { text: '', copyBtn: null };

            let container = labelEl.parentElement;
            let text = '';
            let copyBtn = null;

            for (let depth = 0; depth < 3 && container; depth++) {
                if (!copyBtn) {
                    const candidateBtn = Array.from(container.querySelectorAll('button, [role="button"]')).find((b) => {
                        if (!isVisible(b)) return false;
                        const bt = b.textContent.trim();
                        return !/(রিপোর্ট|যাচাই|শুরু|পরের|বাতিল|লিঙ্ক|লিংক)/.test(bt);
                    });
                    if (candidateBtn) copyBtn = candidateBtn;
                }

                if (!text) {
                    const inputEl = container.querySelector('textarea, pre, code');
                    if (inputEl && isVisible(inputEl)) {
                        const val = (inputEl.value || inputEl.textContent || '').trim();
                        if (val && !val.includes('কমেন্টটি কপি করুন')) text = val;
                    }
                }

                if (!text) {
                    const candidates = Array.from(container.querySelectorAll('div, p, span')).filter((el) => {
                        if (!isVisible(el)) return false;
                        if (el === labelEl || el.contains(labelEl) || labelEl.contains(el)) return false;
                        const t = (el.innerText || '').trim();
                        if (!t || t.includes('কমেন্টটি কপি করুন') || t.includes('দুইবার দেখে') || t.includes('পোস্টটি খুলুন')) return false;
                        return el.children.length <= 2 && t.length >= 2;
                    });

                    if (candidates.length > 0) {
                        candidates.sort((a, b) => b.innerText.trim().length - a.innerText.trim().length);
                        text = candidates[0].innerText.trim();
                    }
                }

                if (text) break;
                container = container.parentElement;
            }

            return { text, copyBtn };
        }

        function resetTaskState() {
            stage = 'idle';
            activeUrl = '';
            verifyAttempts = 0;
            pendingScreenshotBlob = null;
            GM_setValue('pr_task_info', null);
        }

        function recordCompletedTask() {
            stats.done += 1;
            stats.earned += currentReward;
            sessionStreak += 1;
            GM_setValue('pr_stats', stats);

            pendingSync.tasks = (pendingSync.tasks || 0) + 1;
            pendingSync.earned = Number(((pendingSync.earned || 0) + currentReward).toFixed(6));
            GM_setValue('pr_pending_sync', pendingSync);

            currentReward = 0;
            updateUI();

            if (Date.now() - lastSheetSyncAt > 8000) {
                syncWithGoogleSheet();
            }
        }

        async function runLoop() {
            while (true) {
                const prof = getProfile();
                try {
                    if (isAuthActive && authCreds) {
                        const syncInterval = pendingSync.tasks > 0 ? 10000 : 25000;
                        if (Date.now() - lastSheetSyncAt > syncInterval) {
                            syncWithGoogleSheet();
                        }
                    }

                    if (!isAuthActive || !isRunning) {
                        await sleep(350);
                        continue;
                    }

                    // Smart IG Time Limit Handler
                    const igLimit = detectInstagramTimeLimit();
                    if (igLimit) {
                        setIgLimit(igLimit.durationMs);
                        resetTaskState();
                        noTaskSince = 0;

                        if (isDualMode()) {
                            setStatus(`⏳ IG Limit (${igLimit.label}) → Switching to GH`, '#fbbf24');
                            await clickNetTab('github');
                            await sleep(1800);
                            continue;
                        } else {
                            const nextCheckIn = Math.max(0, Math.min(igLimitUntil - Date.now(), 60000 - (Date.now() - lastIgCheckAt)));
                            setStatus(`⏳ IG Limit (${igLimit.label}) | Check: ${formatRemainingShort(nextCheckIn)}`, '#fbbf24');
                            if (Date.now() >= igLimitUntil || Date.now() - lastIgCheckAt >= 60000) {
                                await checkInstagramLimitStatus();
                            } else {
                                await sleep(1000);
                            }
                            continue;
                        }
                    }

                    if (
                        isIgLimited() &&
                        isDualMode() &&
                        stage === 'idle' &&
                        !hasAnyTaskOnPanel() &&
                        (Date.now() >= igLimitUntil || Date.now() - lastIgCheckAt >= 180000)
                    ) {
                        const unlocked = await checkInstagramLimitStatus();
                        if (unlocked) continue;
                    }

                    // 0. If broken-link confirmation modal is open -> confirm
                    const reportedModalBtn = getVisible('button[data-go="reported"]');
                    if (reportedModalBtn) {
                        noTaskSince = 0;
                        resetTaskState();
                        setStatus('🚩 Confirming broken link...', '#fb923c');
                        await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                        reportedModalBtn.click();
                        await waitUntil(() => !getVisible('button[data-go="reported"]'), 2500, prof.loopPoll);
                        continue;
                    }

                    // 0.5 STRICT GUARD: Never run tasks other than Instagram & GitHub
                    const panelPlatform = getCurrentPanelPlatform();
                    if (panelPlatform === 'other') {
                        noTaskSince = 0;
                        resetTaskState();
                        if (getVisible('button[data-go="cancel-yes"]') || findCancelButton()) {
                            setStatus('🚫 Non-IG/GH task! Cancelling...', '#f87171');
                            await cancelTaskWithConfirm(prof);
                        } else {
                            setStatus('🚫 Ignoring non-IG/GH task...', '#fbbf24');
                            await clickNetTab(workMode === 'gh' || isIgLimited() ? 'github' : 'instagram');
                            await sleep(1200);
                        }
                        continue;
                    }

                    // 1. Next Task (data-go="next")
                    const nextBtn = getVisible('button[data-go="next"]');
                    if (nextBtn && !nextBtn.disabled) {
                        noTaskSince = 0;
                        if (stage === 'verifying' || stage === 'submitting_comment' || activeUrl) {
                            recordCompletedTask();
                        }

                        resetTaskState();

                        if (prof.breakEvery > 0 && sessionStreak > 0 && sessionStreak % prof.breakEvery === 0) {
                            const waitSec = rand(prof.breakSec[0], prof.breakSec[1]);
                            for (let s = waitSec; s > 0 && isRunning && isAuthActive; s--) {
                                setStatus(`Cooldown: ${s}s`, '#fbbf24');
                                await sleep(1000);
                            }
                            if (!isRunning || !isAuthActive) continue;
                        }

                        setStatus('Next task...', '#4ade80');
                        await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                        nextBtn.click();
                        await waitUntil(() => !getVisible('button[data-go="next"]'), 2200, prof.loopPoll);
                        continue;
                    }

                    // 1.5 Resume running task if blocked
                    const resumeBtn = getVisible('button[data-go="resume"]');
                    if (resumeBtn && !resumeBtn.disabled) {
                        noTaskSince = 0;
                        resetTaskState();
                        setStatus('🔄 Opening stuck task...', '#fbbf24');
                        await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                        resumeBtn.click();
                        await waitUntil(() => !getVisible('button[data-go="resume"]'), 2500, prof.loopPoll);
                        continue;
                    }

                    // 2. Loading / Countdown Guard
                    const busyBtn = findBusyOrCountdownButton();
                    if (busyBtn) {
                        noTaskSince = 0;
                        const bTxt = busyBtn.textContent.trim();
                        setStatus(`⏳ ${bTxt}`, '#fbbf24');
                        await sleep(prof.loopPoll);
                        continue;
                    }

                    // 3. Start Task (data-go="start")
                    const startBtn = getVisible('button[data-go="start"]');
                    if (startBtn) {
                        noTaskSince = 0;
                        const txt = startBtn.textContent.trim();
                        if (txt.includes('শুরু করুন') && !startBtn.disabled) {
                            const m = txt.match(/\$([0-9.]+)/);
                            currentReward = m ? parseFloat(m[1]) : 0;
                            resetTaskState();
                            setStatus('Starting...', '#38bdf8');
                            await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                            startBtn.click();
                            await waitUntil(
                                () =>
                                    !getVisible('button[data-go="start"]') ||
                                    !!findBusyOrCountdownButton() ||
                                    !!getVisible('a[data-go="do-open"]') ||
                                    !!getVisible('button[data-go="resume"]') ||
                                    !!findReportButton(),
                                2500,
                                prof.loopPoll
                            );
                            continue;
                        }
                        await sleep(prof.loopPoll);
                        continue;
                    }

                    // 4. API-Verified Tasks (Instagram Follow/Like & GitHub Star/Follow/Fork)
                    const openLink = getVisible('a[data-go="do-open"]');
                    const checkBtn = getVisible('button[data-go="apicheck"]');

                    if (openLink && checkBtn) {
                        noTaskSince = 0;
                        const href = openLink.href;
                        const isGithub = href.includes('github.com');
                        const isInstagram = href.includes('instagram.com');

                        if (!isGithub && !isInstagram) {
                            setStatus('🚫 Non-IG/GH link! Cancelling...', '#f87171');
                            resetTaskState();
                            await cancelTaskWithConfirm(prof, href);
                            continue;
                        }

                        if (isInstagram) clearIgLimit();

                        const platform = isGithub ? 'github' : 'instagram';
                        let taskType = '';
                        let targetKey = '';
                        let targetPath = '';
                        let repoName = '';

                        if (isGithub) {
                            const hintTxt = `${getCurrentPanelHeadingText()} ${checkBtn.textContent}`;
                            const gh = parseGhTarget(href, hintTxt);
                            taskType = gh.type;
                            targetPath = gh.path;
                            repoName = gh.repoName;
                        } else {
                            const ig = parseIgTarget(href);
                            const isLikeBtn = checkBtn.textContent.includes('লাইক');
                            taskType = (isLikeBtn || ig.type === 'like') ? 'like' : 'follow';
                            targetKey = ig.key;
                        }

                        if (!isTaskAllowed(platform, taskType)) {
                            setStatus(`Skipping ${taskType}...`, '#fbbf24');
                            resetTaskState();
                            await cancelTaskWithConfirm(prof, href);
                            continue;
                        }

                        if (stage === 'idle' || activeUrl !== href) {
                            if ((isGithub && !targetPath) || (isInstagram && !targetKey)) {
                                await sleep(300);
                                continue;
                            }
                            activeUrl = href;
                            verifyAttempts = 0;
                            stage = 'waiting_ext';
                            stageStart = Date.now();

                            GM_setValue('pr_task_info', {
                                platform,
                                taskType,
                                targetKey,
                                targetPath,
                                repoName,
                                forkSubmitted: false,
                                status: 'pending',
                                speedMode,
                                timestamp: Date.now()
                            });

                            const displayTarget = isGithub ? targetPath.replace(/^\//, '') : targetKey;
                            setStatus(`Opening (${taskType}): ${displayTarget}`, isGithub ? '#60a5fa' : '#38bdf8');
                            openLink.click();
                            await sleep(200);
                            continue;
                        }

                        if (stage === 'waiting_ext') {
                            const info = GM_getValue('pr_task_info', null);
                            const elapsed = Date.now() - stageStart;
                            const baseTimeout = taskType === 'gh_fork' ? Math.max(prof.extTimeout, 24000) : prof.extTimeout;
                            // Mobile protection: while external tab is open (document.hidden === true), give extra grace time
                            const waitTimeout = document.hidden ? baseTimeout + 12000 : baseTimeout;

                            if (info && info.status === 'rate_limited') {
                                isRunning = false;
                                GM_setValue('pr_auto_running', false);
                                setStatus(`⛔ ${platform.toUpperCase()} Rate Limit! Paused`, '#f87171');
                                updateUI();
                                continue;
                            }

                            if (info && info.status === 'auth_error') {
                                isRunning = false;
                                GM_setValue('pr_auto_running', false);
                                setStatus(`⛔ Login to ${isGithub ? 'GitHub' : 'Instagram'}!`, '#f87171');
                                updateUI();
                                continue;
                            }

                            if (info && info.status === 'broken') {
                                resetTaskState();
                                await cancelOrReportTask(prof, href, true);
                                continue;
                            }

                            if ((info && info.status === 'done') || elapsed > waitTimeout) {
                                const checkTxt = checkBtn.textContent.trim();
                                if (checkBtn.disabled || checkTxt.includes('সেকেন্ড')) {
                                    setStatus(`Verify wait: ${checkTxt}`, '#fbbf24');
                                    await sleep(prof.loopPoll);
                                    continue;
                                }

                                stage = 'verifying';
                                stageStart = Date.now();
                                verifyAttempts += 1;
                                setStatus('Verifying...', '#a78bfa');
                                await sleep(rand(prof.clickPre[0], prof.clickPre[1]));

                                if (!checkBtn.disabled && !checkTxt.includes('যাচাই হচ্ছে') && !checkTxt.includes('সেকেন্ড')) {
                                    checkBtn.click();
                                    await waitUntil(
                                        () =>
                                            checkBtn.disabled ||
                                            checkBtn.textContent.includes('যাচাই হচ্ছে') ||
                                            checkBtn.textContent.includes('সেকেন্ড') ||
                                            !!getVisible('button[data-go="next"]'),
                                        1500,
                                        prof.loopPoll
                                    );
                                }
                                continue;
                            }

                            setStatus(`${isGithub ? 'GH' : 'IG'} active (${(elapsed / 1000).toFixed(1)}s)...`, '#94a3b8');
                            await sleep(prof.loopPoll);
                            continue;
                        }

                        if (stage === 'verifying') {
                            const checkTxt = checkBtn.textContent.trim();
                            if (checkBtn.disabled || checkTxt.includes('যাচাই হচ্ছে') || checkTxt.includes('সেকেন্ড')) {
                                setStatus(
                                    checkTxt.includes('সেকেন্ড') ? `Cooldown: ${checkTxt}` : 'Checking API...',
                                    checkTxt.includes('সেকেন্ড') ? '#fbbf24' : '#a78bfa'
                                );
                                stageStart = Date.now();
                                await sleep(prof.loopPoll);
                                continue;
                            }

                            if (Date.now() - stageStart > 1800) {
                                const maxRetries = isGithub ? 3 : 2;
                                if (verifyAttempts < maxRetries) {
                                    verifyAttempts += 1;
                                    stageStart = Date.now();
                                    setStatus(`Retry verify (${verifyAttempts}/${maxRetries})...`, '#fbbf24');
                                    await sleep(450);
                                    checkBtn.click();
                                    await waitUntil(
                                        () =>
                                            checkBtn.disabled ||
                                            checkBtn.textContent.includes('যাচাই হচ্ছে') ||
                                            checkBtn.textContent.includes('সেকেন্ড') ||
                                            !!getVisible('button[data-go="next"]'),
                                        1500,
                                        prof.loopPoll
                                    );
                                } else {
                                    resetTaskState();
                                    const cleared = await cancelOrReportTask(prof, href, false);
                                    if (!cleared) await sleep(1000);
                                }
                                continue;
                            }
                        }
                        await sleep(prof.loopPoll);
                        continue;
                    }

                    // 5. Instagram Comment Task
                    const reportBtn = findReportButton();
                    const commentLink = findCommentOpenLink();

                    if (reportBtn && (commentLink || stage === 'waiting_screenshot' || stage === 'submitting_comment')) {
                        noTaskSince = 0;
                        clearIgLimit();

                        if (!isTaskAllowed('instagram', 'comment')) {
                            setStatus('Comment skipped (Mode)', '#fbbf24');
                            resetTaskState();
                            await cancelTaskWithConfirm(prof);
                            continue;
                        }

                        if (!currentReward) {
                            const panelMatch = document.body.innerText.match(/Instagram-এ কমেন্ট[\s\S]{0,120}\$([0-9.]+)/) || [];
                            if (panelMatch[1]) currentReward = parseFloat(panelMatch[1]);
                        }

                        const reportTxt = reportBtn.textContent.trim();

                        if (reportBtn.disabled || reportTxt.includes('পাঠানো হচ্ছে')) {
                            stage = 'submitting_comment';
                            setStatus('Uploading report...', '#a78bfa');
                            await sleep(prof.loopPoll);
                            continue;
                        }

                        if (reportTxt.includes('যাচাইয়ের জন্য পাঠান') || reportTxt.includes('যাচাইয়ের জন্য পাঠান')) {
                            stage = 'submitting_comment';
                            setStatus('Submitting comment proof...', '#4ade80');
                            await sleep(200);
                            reportBtn.click();
                            await waitUntil(
                                () => {
                                    const b = findReportButton();
                                    return !b || b.disabled || b.textContent.includes('পাঠানো হচ্ছে');
                                },
                                2500,
                                prof.loopPoll
                            );
                            await waitUntil(
                                () => {
                                    const b = findReportButton();
                                    return !b || (!b.textContent.includes('পাঠানো হচ্ছে') && !b.textContent.includes('যাচাই'));
                                },
                                15000,
                                150
                            );
                            if (!getVisible('button[data-go="next"]')) {
                                recordCompletedTask();
                                resetTaskState();
                            }
                            continue;
                        }

                        const href = commentLink ? commentLink.href : activeUrl;
                        if (stage === 'idle' || (href && activeUrl !== href)) {
                            const { text: commentText, copyBtn } = extractCommentInfo();
                            const target = parseIgTarget(href);

                            if (!commentText || !target.key) {
                                setStatus('Reading comment task...', '#94a3b8');
                                await sleep(350);
                                continue;
                            }

                            if (copyBtn) copyBtn.click();
                            try {
                                navigator.clipboard?.writeText(commentText).catch(() => {});
                            } catch {}

                            activeUrl = href;
                            pendingScreenshotBlob = null;
                            stage = 'waiting_comment_ig';
                            stageStart = Date.now();

                            GM_setValue('pr_task_info', {
                                platform: 'instagram',
                                taskType: 'comment',
                                targetKey: target.key,
                                commentText,
                                autoSnap: isSnapActive(),
                                status: 'pending',
                                speedMode,
                                timestamp: Date.now()
                            });

                            setStatus(`Opening IG Comment: ${target.key}`, '#38bdf8');
                            if (commentLink) commentLink.click();
                            await sleep(200);
                            continue;
                        }

                        if (stage === 'waiting_comment_ig') {
                            const info = GM_getValue('pr_task_info', null);

                            if (info && info.status === 'rate_limited') {
                                isRunning = false;
                                GM_setValue('pr_auto_running', false);
                                setStatus('⛔ IG Rate Limit! Paused', '#f87171');
                                updateUI();
                                continue;
                            }

                            if (info && info.status === 'auth_error') {
                                isRunning = false;
                                GM_setValue('pr_auto_running', false);
                                setStatus('⛔ Login to Instagram!', '#f87171');
                                updateUI();
                                continue;
                            }

                            if (info && info.status === 'broken') {
                                resetTaskState();
                                await cancelOrReportTask(prof, href, true);
                                continue;
                            }

                            if (info && info.status === 'capture_now') {
                                setStatus('📸 Capturing screenshot...', '#38bdf8');
                                const blob = await captureScreenBlob();
                                if (blob) {
                                    pendingScreenshotBlob = blob;
                                    info.status = 'captured';
                                    GM_setValue('pr_task_info', info);
                                    stage = 'waiting_screenshot';
                                    setStatus('📎 Pasting screenshot...', '#4ade80');
                                    await sleep(300);
                                    await attachScreenshotBlob(pendingScreenshotBlob);
                                } else {
                                    info.status = 'capture_failed';
                                    GM_setValue('pr_task_info', info);
                                    stage = 'waiting_screenshot';
                                }
                                continue;
                            }

                            if (info && info.status === 'comment_posted') {
                                const hasDropzone = document.body.innerText.includes('একটি স্ক্রিনশট যোগ করুন');
                                if (!hasDropzone && reportTxt.includes('রিপোর্টটি যোগ করুন')) {
                                    reportBtn.click();
                                    await sleep(300);
                                }
                                stage = 'waiting_screenshot';
                                setStatus('📸 Upload Screenshot manually!', '#fbbf24');
                                continue;
                            }

                            setStatus('Posting comment on IG...', '#38bdf8');
                            await sleep(prof.loopPoll);
                            continue;
                        }

                        if (stage === 'waiting_screenshot') {
                            if (pendingScreenshotBlob) {
                                setStatus('📎 Attaching screenshot...', '#4ade80');
                                const ok = await attachScreenshotBlob(pendingScreenshotBlob);
                                if (ok) {
                                    pendingScreenshotBlob = null;
                                    continue;
                                }
                            }

                            const hasDropzone = document.body.innerText.includes('একটি স্ক্রিনশট যোগ করুন');
                            if (!hasDropzone && reportTxt.includes('রিপোর্টটি যোগ করুন')) {
                                reportBtn.click();
                                await sleep(300);
                            }
                            setStatus('📸 স্ক্রিনশট আপলোড করুন', '#fbbf24');
                            await sleep(250);
                            continue;
                        }
                    }

                    // 6. If sitting on "সব নেটওয়ার্ক" (All Networks) tab, switch to Instagram or GitHub
                    if (!isOnInstagramTab() && !isOnGithubTab() && !hasAnyTaskOnPanel()) {
                        const targetNet = workMode === 'gh' || isIgLimited() ? 'github' : 'instagram';
                        setStatus(`↪ Switching to ${targetNet === 'github' ? 'GitHub' : 'Instagram'}...`, '#38bdf8');
                        await clickNetTab(targetNet);
                        await sleep(1400);
                        noTaskSince = 0;
                        continue;
                    }

                    // 7. Detail panel truly empty -> Try clicking an IG/GH card in the list
                    if (!hasAnyTaskOnPanel()) {
                        if (!noTaskSince) noTaskSince = Date.now();
                        const emptyElapsed = Date.now() - noTaskSince;

                        if (emptyElapsed > 900) {
                            const card = findAvailableTaskCard();
                            if (card) {
                                setStatus(`🎯 Opening ${card.info.taskType} card...`, '#38bdf8');
                                lastClickedCardSig = card.sig;
                                lastClickedCardAt = Date.now();
                                card.el.scrollIntoView({ block: 'nearest' });
                                await sleep(rand(prof.clickPre[0], prof.clickPre[1]));
                                card.el.click();
                                await waitUntil(() => hasAnyTaskOnPanel(), 2200, prof.loopPoll);
                                noTaskSince = 0;
                                continue;
                            }
                        }

                        // 8. Refresh logic
                        const sinceLastRefresh = Date.now() - lastNetRefreshAt;
                        const refreshCooldown = isIgLimited() ? 15000 : 4000;

                        if (emptyElapsed > 2200 && sinceLastRefresh > refreshCooldown) {
                            await cycleNetworkToRefresh();
                            continue;
                        }

                        if (isIgLimited()) {
                            const rem = formatRemainingShort(igLimitUntil - Date.now());
                            const nextCheck = Math.max(0, 40 - Math.floor((Date.now() - lastIgCheckAt) / 1000));
                            setStatus(`⏳ IG (${rem}) | GH Watch (${nextCheck}s)`, '#fbbf24');
                        } else {
                            setStatus('Waiting for task...', '#94a3b8');
                        }
                    } else {
                        noTaskSince = 0;
                    }
                } catch (err) {
                    console.error('[PR Smart Bot]', err);
                }
                await sleep(prof.loopPoll);
            }
        }

        runLoop();
    }

    // ==========================================
    // PART 2: INSTAGRAM MOBILE + DESKTOP EXECUTOR
    // ==========================================
    if (host.includes('instagram.com')) {
        const isRunning = GM_getValue('pr_auto_running', false);
        const taskInfo = GM_getValue('pr_task_info', null);

        if (
            !isRunning ||
            !taskInfo ||
            taskInfo.platform !== 'instagram' ||
            taskInfo.status !== 'pending' ||
            Date.now() - taskInfo.timestamp > 45000
        ) {
            return;
        }

        const prof = SPEED_PROFILES[taskInfo.speedMode] || SPEED_PROFILES.turbo;
        const currentTarget = parseIgTarget(window.location.href);
        const pathLower = window.location.pathname.toLowerCase();

        if (pathLower.includes('/accounts/login')) {
            taskInfo.status = 'auth_error';
            GM_setValue('pr_task_info', taskInfo);
            return;
        }

        if (
            taskInfo.targetKey &&
            currentTarget.key !== taskInfo.targetKey &&
            !pathLower.includes(taskInfo.targetKey)
        ) {
            return;
        }

        function hasPageText(phrases) {
            const bodyTxt = (document.body?.innerText || '').toLowerCase();
            return phrases.some((p) => bodyTxt.includes(p.toLowerCase()));
        }

        // Works on both Desktop (<header>) and Mobile (<main>/<section>) IG layouts
        function findFollowActionButton(regex) {
            const headerBtns = Array.from(document.querySelectorAll('header button, header [role="button"]'));
            const matchHeader = headerBtns.find(
                (b) => isVisible(b) && regex.test((b.innerText || b.textContent || '').trim())
            );
            if (matchHeader) return matchHeader;

            const mainBtns = Array.from(document.querySelectorAll('main button, main [role="button"], section button, section [role="button"]'));
            return (
                mainBtns.find((b) => {
                    if (!isVisible(b) || b.closest('[role="dialog"]')) return false;
                    const rect = b.getBoundingClientRect();
                    if (rect.top < 0 || rect.top > window.innerHeight * 0.8) return false;
                    return regex.test((b.innerText || b.textContent || '').trim());
                }) || null
            );
        }

        function findMainHeartButton(ariaRegex) {
            const svgs = Array.from(document.querySelectorAll('svg[aria-label]'));
            for (const svg of svgs) {
                const label = svg.getAttribute('aria-label') || '';
                if (!ariaRegex.test(label)) continue;
                const rect = svg.getBoundingClientRect();
                if (rect.width >= 16 && rect.height >= 16 && rect.top >= -20 && rect.top <= window.innerHeight + 20) {
                    const btn = svg.closest('button, [role="button"]');
                    if (btn && isVisible(btn)) return btn;
                }
            }
            return null;
        }

        function showIgBanner(msg, bg = '#16a34a', showCloseBtn = false) {
            let banner = document.getElementById('pr-ig-toast');
            if (!banner) {
                banner = document.createElement('div');
                banner.id = 'pr-ig-toast';
                banner.style.cssText = `
                    position: fixed;
                    bottom: 16px;
                    left: 12px;
                    right: 12px;
                    z-index: 999999;
                    padding: 10px 14px;
                    border-radius: 10px;
                    color: #fff;
                    font-family: system-ui, sans-serif;
                    font-size: 13px;
                    font-weight: 700;
                    box-shadow: 0 6px 20px rgba(0,0,0,0.45);
                    display: flex;
                    align-items: center;
                    justify-content: space-between;
                    gap: 8px;
                `;
                document.body.appendChild(banner);
            }
            banner.style.backgroundColor = bg;
            banner.innerHTML = '';
            const span = document.createElement('span');
            span.textContent = msg;
            banner.appendChild(span);

            if (showCloseBtn) {
                const cBtn = document.createElement('button');
                cBtn.textContent = 'Close Tab';
                cBtn.style.cssText = 'background:#fff;color:#111;border:none;border-radius:6px;padding:6px 10px;font-weight:700;cursor:pointer;flex-shrink:0;';
                cBtn.onclick = safeCloseWindow;
                banner.appendChild(cBtn);
            }
        }

        async function finishTask(status = 'done', customDelay = null, shouldClose = true) {
            const d = customDelay !== null ? customDelay : rand(prof.extCloseDelay[0], prof.extCloseDelay[1]);
            await sleep(d);
            taskInfo.status = status;
            GM_setValue('pr_task_info', taskInfo);
            if (shouldClose) {
                safeCloseWindow();
                setTimeout(() => {
                    showIgBanner('✅ টাস্ক সম্পন্ন! অটো ক্লোজ না হলে ট্যাবটি বন্ধ করুন।', '#16a34a', true);
                }, 1500);
            }
        }

        async function triggerAutoCaptureAndClose() {
            document.getElementById('pr-ig-toast')?.remove();
            await sleep(450);

            taskInfo.status = 'capture_now';
            GM_setValue('pr_task_info', taskInfo);

            const waitStart = Date.now();
            while (Date.now() - waitStart < 4500) {
                const latest = GM_getValue('pr_task_info', null);
                if (latest && latest.status === 'captured') {
                    await sleep(100);
                    safeCloseWindow();
                    return;
                }
                if (latest && latest.status === 'capture_failed') {
                    break;
                }
                await sleep(100);
            }

            taskInfo.status = 'comment_posted';
            GM_setValue('pr_task_info', taskInfo);
            showIgBanner('📸 কমেন্ট হয়েছে! স্ক্রিনশট নিয়ে pr.social-এ আপলোড করুন।', '#d97706', true);
        }

        async function postIgComment(commentText) {
            const startTime = Date.now();
            let posted = false;
            let openedCommentDrawer = false;

            while (Date.now() - startTime < 26000) {
                if (hasPageText(['try again later', 'we restrict certain activity', 'action was blocked'])) {
                    await finishTask('rate_limited', 50, true);
                    return;
                }

                if (window.location.pathname.includes('/accounts/login')) {
                    await finishTask('auth_error', 50, true);
                    return;
                }

                if (
                    Date.now() - startTime > 600 &&
                    hasPageText([
                        "sorry, this page isn't available",
                        'the link you followed may be broken',
                        'page not found'
                    ])
                ) {
                    await finishTask('broken', 50, true);
                    return;
                }

                if (!posted) {
                    let textarea =
                        document.querySelector('form textarea[aria-label*="comment" i]') ||
                        document.querySelector('form textarea[placeholder*="comment" i]') ||
                        document.querySelector('form textarea');

                    // Mobile IG: tap comment icon if textarea is collapsed
                    if ((!textarea || !isVisible(textarea)) && !openedCommentDrawer && Date.now() - startTime > 1200) {
                        const cmtSvg = Array.from(document.querySelectorAll('svg[aria-label]')).find((s) =>
                            /^(Comment|মন্তব্য)$/i.test(s.getAttribute('aria-label') || '')
                        );
                        const cmtBtn = cmtSvg ? cmtSvg.closest('button, a, [role="button"]') : null;
                        if (cmtBtn && isVisible(cmtBtn)) {
                            cmtBtn.click();
                            openedCommentDrawer = true;
                            await sleep(500);
                            continue;
                        }
                    }

                    if (textarea && isVisible(textarea)) {
                        textarea.scrollIntoView({ block: 'center' });
                        textarea.focus();
                        textarea.click();
                        await sleep(160);

                        textarea =
                            document.querySelector('form textarea[aria-label*="comment" i]') ||
                            document.querySelector('form textarea[placeholder*="comment" i]') ||
                            document.querySelector('form textarea');

                        if (textarea) {
                            const setter = Object.getOwnPropertyDescriptor(
                                window.HTMLTextAreaElement.prototype,
                                'value'
                            ).set;
                            setter.call(textarea, commentText);
                            textarea.dispatchEvent(new Event('input', { bubbles: true }));
                            textarea.dispatchEvent(new Event('change', { bubbles: true }));
                            await sleep(240);

                            const form = textarea.closest('form') || textarea.parentElement?.parentElement;
                            const postBtn = form
                                ? Array.from(form.querySelectorAll('button, [role="button"]')).find(
                                      (b) =>
                                          isVisible(b) &&
                                          !b.disabled &&
                                          b.getAttribute('aria-disabled') !== 'true' &&
                                          /^(Post|পোস্ট করুন)$/i.test((b.innerText || b.textContent || '').trim())
                                  )
                                : null;

                            if (postBtn) {
                                postBtn.click();
                                posted = true;
                                await sleep(1300);
                                continue;
                            }
                        }
                    }
                } else {
                    const currentArea = document.querySelector('form textarea');
                    const snippet = commentText.slice(0, 18).toLowerCase();
                    const areaCleared = !currentArea || currentArea.value.trim() === '';
                    const appearedInDom = snippet && (document.body?.innerText || '').toLowerCase().includes(snippet);

                    if (areaCleared && appearedInDom) {
                        if (taskInfo.autoSnap) {
                            await triggerAutoCaptureAndClose();
                        } else {
                            taskInfo.status = 'comment_posted';
                            GM_setValue('pr_task_info', taskInfo);
                            showIgBanner('✅ কমেন্ট পোস্ট হয়েছে! স্ক্রিনশট নিয়ে pr.social-এ আপলোড করুন।', '#16a34a', true);
                        }
                        return;
                    }
                }

                await sleep(160);
            }

            if (posted) {
                if (taskInfo.autoSnap) {
                    await triggerAutoCaptureAndClose();
                } else {
                    taskInfo.status = 'comment_posted';
                    GM_setValue('pr_task_info', taskInfo);
                    showIgBanner('✅ কমেন্ট হয়েছে! স্ক্রিনশট নিয়ে pr.social-এ আপলোড করুন।', '#2563eb', true);
                }
            }
        }

        async function executeIgTask() {
            if (taskInfo.taskType === 'comment' && taskInfo.commentText) {
                await postIgComment(taskInfo.commentText);
                return;
            }

            let clickedAt = 0;
            const startTime = Date.now();

            while (Date.now() - startTime < prof.extTimeout) {
                if (hasPageText(['try again later', 'we restrict certain activity', 'action was blocked'])) {
                    await finishTask('rate_limited', 50);
                    return;
                }

                if (window.location.pathname.includes('/accounts/login')) {
                    await finishTask('auth_error', 50);
                    return;
                }

                if (
                    Date.now() - startTime > 450 &&
                    hasPageText([
                        "sorry, this page isn't available",
                        'the link you followed may be broken',
                        'page not found'
                    ])
                ) {
                    await finishTask('broken', 50);
                    return;
                }

                if (taskInfo.taskType === 'follow') {
                    const doneBtn = findFollowActionButton(/^(Following|Requested|অনুসরণ করছেন)$/i);
                    if (doneBtn) {
                        await finishTask('done');
                        return;
                    }

                    const followBtn = findFollowActionButton(/^(Follow|Follow Back|ফলো করুন)$/i);
                    if (followBtn && (!clickedAt || Date.now() - clickedAt > 2400)) {
                        await sleep(rand(prof.extPreClick[0], prof.extPreClick[1]));
                        followBtn.scrollIntoView({ block: 'center' });
                        followBtn.click();
                        clickedAt = Date.now();
                    }
                }

                if (taskInfo.taskType === 'like') {
                    const unlikeBtn = findMainHeartButton(/^(Unlike|অপছন্দ)$/i);
                    if (unlikeBtn) {
                        await finishTask('done');
                        return;
                    }

                    const likeBtn = findMainHeartButton(/^(Like|পছন্দ)$/i);
                    if (likeBtn && (!clickedAt || Date.now() - clickedAt > 2400)) {
                        await sleep(rand(prof.extPreClick[0], prof.extPreClick[1]));
                        likeBtn.scrollIntoView({ block: 'center' });
                        likeBtn.click();
                        clickedAt = Date.now();
                    }
                }

                await sleep(prof.extPoll);
            }

            await finishTask('done', 50);
        }

        executeIgTask();
    }

    // ==========================================
    // PART 3: GITHUB MOBILE + DESKTOP STAR, FOLLOW & FORK
    // ==========================================
    if (host === 'github.com') {
        const isRunning = GM_getValue('pr_auto_running', false);
        const taskInfo = GM_getValue('pr_task_info', null);

        if (
            !isRunning ||
            !taskInfo ||
            taskInfo.platform !== 'github' ||
            taskInfo.status !== 'pending' ||
            Date.now() - taskInfo.timestamp > 45000
        ) {
            return;
        }

        const getCurrentPath = () => window.location.pathname.replace(/\/+$/, '').toLowerCase();
        const initialPath = getCurrentPath();
        const matchesOriginalRepo = taskInfo.targetPath && initialPath.startsWith(taskInfo.targetPath);
        const matchesForkedRepo =
            taskInfo.taskType === 'gh_fork' &&
            taskInfo.forkSubmitted &&
            taskInfo.repoName &&
            initialPath.endsWith(`/${taskInfo.repoName}`);

        if (!matchesOriginalRepo && !matchesForkedRepo) {
            return;
        }

        function hasGhText(phrases) {
            const bodyTxt = (document.body?.innerText || '').toLowerCase();
            return phrases.some((p) => bodyTxt.includes(p.toLowerCase()));
        }

        async function finishGhTask(status = 'done', customDelay = null) {
            const prof = SPEED_PROFILES[taskInfo.speedMode] || SPEED_PROFILES.turbo;
            const d = customDelay !== null ? customDelay : rand(prof.extCloseDelay[0], prof.extCloseDelay[1]);
            await sleep(d);
            taskInfo.status = status;
            GM_setValue('pr_task_info', taskInfo);
            safeCloseWindow();
            setTimeout(() => {
                const toast = document.createElement('div');
                toast.textContent = '✅ GitHub টাস্ক সম্পন্ন! এই ট্যাবটি বন্ধ করুন।';
                toast.style.cssText = 'position:fixed;bottom:14px;left:12px;right:12px;z-index:999999;background:#16a34a;color:#fff;padding:10px 14px;border-radius:10px;font-weight:700;text-align:center;';
                toast.onclick = safeCloseWindow;
                document.body.appendChild(toast);
            }, 1500);
        }

        async function executeGhTask() {
            const prof = SPEED_PROFILES[taskInfo.speedMode] || SPEED_PROFILES.turbo;
            const startTime = Date.now();
            const maxWait = taskInfo.taskType === 'gh_fork' ? 22000 : Math.min(prof.extTimeout, 15000);
            let clickedAt = 0;
            let forkBtnClickedAt = 0;
            let createForkClickedAt = 0;

            while (Date.now() - startTime < maxWait) {
                const elapsed = Date.now() - startTime;
                const curPath = getCurrentPath();

                if (
                    document.title.toLowerCase().includes('page not found') ||
                    document.querySelector('img[alt*="404"]') ||
                    hasGhText(['this is not the web page you are looking for'])
                ) {
                    await finishGhTask('broken', 50);
                    return;
                }

                if (
                    elapsed > 300 &&
                    hasGhText(['activity is private', 'this profile is private'])
                ) {
                    await finishGhTask('broken', 50);
                    return;
                }

                // Mobile + Desktop reliable login check
                const userMeta = document.querySelector('meta[name="user-login"]');
                const loggedUser = userMeta ? (userMeta.getAttribute('content') || '').trim() : null;
                const signInLink = getVisible('a[href^="/login"]');
                if ((userMeta && !loggedUser) || (signInLink && !getVisible('button[aria-label="Open user navigation menu"], img.avatar'))) {
                    await finishGhTask('auth_error', 50);
                    return;
                }

                if (taskInfo.taskType === 'gh_fork') {
                    const isRedirectedFork =
                        taskInfo.forkSubmitted &&
                        !curPath.endsWith('/fork') &&
                        !curPath.startsWith(taskInfo.targetPath) &&
                        taskInfo.repoName &&
                        curPath.endsWith(`/${taskInfo.repoName}`);

                    if (isRedirectedFork || hasGhText(['forked from '])) {
                        if (hasGhText(['forking '])) {
                            await sleep(1400);
                        }
                        await finishGhTask('done', 450);
                        return;
                    }

                    if (curPath.endsWith('/fork')) {
                        if (hasGhText(['already exists'])) {
                            await finishGhTask('done', 150);
                            return;
                        }

                        const createBtn =
                            getVisible('button[data-telemetry-action="repo.fork.submit"]') ||
                            Array.from(document.querySelectorAll('button[type="submit"]')).find(
                                (b) => isVisible(b) && b.textContent.trim().includes('Create fork')
                            );

                        if (
                            createBtn &&
                            !createBtn.disabled &&
                            createBtn.getAttribute('data-loading') !== 'true' &&
                            createBtn.getAttribute('aria-disabled') !== 'true' &&
                            !hasGhText(['checking availability']) &&
                            (!createForkClickedAt || Date.now() - createForkClickedAt > 4000)
                        ) {
                            await sleep(rand(prof.extPreClick[0], prof.extPreClick[1]));
                            taskInfo.forkSubmitted = true;
                            GM_setValue('pr_task_info', taskInfo);
                            createBtn.scrollIntoView({ block: 'center' });
                            createBtn.click();
                            createForkClickedAt = Date.now();
                        }
                    } else {
                        const forkBtn =
                            getVisible('a[data-testid="fork-button"]') ||
                            getVisible('a[href$="/fork"]') ||
                            Array.from(document.querySelectorAll('a, button')).find(
                                (el) =>
                                    isVisible(el) &&
                                    el.querySelector('svg.octicon-repo-forked') &&
                                    el.textContent.includes('Fork')
                            );

                        if (forkBtn && (!forkBtnClickedAt || Date.now() - forkBtnClickedAt > 3000)) {
                            await sleep(rand(prof.extPreClick[0], prof.extPreClick[1]));
                            forkBtn.scrollIntoView({ block: 'center' });
                            forkBtn.click();
                            forkBtnClickedAt = Date.now();
                        } else if (!forkBtn && !forkBtnClickedAt && elapsed > 2200) {
                            // On narrow mobile screens, Fork button may be inside an overflow menu; navigate directly if repo loaded
                            const hiddenForkLink = document.querySelector('a[href$="/fork"]');
                            if (hiddenForkLink && hiddenForkLink.href) {
                                forkBtnClickedAt = Date.now();
                                window.location.href = hiddenForkLink.href;
                            } else if (elapsed > 4500) {
                                await finishGhTask('broken', 50);
                                return;
                            }
                        }
                    }
                } else if (taskInfo.taskType === 'gh_star') {
                    const unstarFormBtn = getVisible('form[action$="/unstar"] button, form[action*="/unstar"] button[type="submit"]');
                    const scopeButtons = Array.from(
                        document.querySelectorAll('#repository-details-container button, ul.pagehead-actions button, main button, button')
                    ).filter(isVisible);

                    const starredBtn =
                        unstarFormBtn ||
                        scopeButtons.find((btn) => {
                            const hasFill = btn.querySelector('svg.octicon-star-fill');
                            const labelEl = btn.querySelector('span[data-component="text"] > span:first-child, .js-toggler-target');
                            const txt = labelEl ? labelEl.textContent.trim() : btn.innerText.trim().split(/\s+/)[0];
                            return hasFill || txt === 'Starred' || txt === 'Unstar';
                        });

                    if (starredBtn) {
                        await finishGhTask('done');
                        return;
                    }

                    const starFormBtn = getVisible('form[action$="/star"] button, form[action*="/star"] button[type="submit"]');
                    const starBtn =
                        starFormBtn ||
                        scopeButtons.find((btn) => {
                            const hasStarIcon = btn.querySelector('svg.octicon-star');
                            const labelEl = btn.querySelector('span[data-component="text"] > span:first-child, .js-toggler-target');
                            const txt = labelEl ? labelEl.textContent.trim() : btn.innerText.trim().split(/\s+/)[0];
                            return hasStarIcon && txt === 'Star';
                        });

                    if (starBtn && (!clickedAt || Date.now() - clickedAt > 2200)) {
                        await sleep(rand(prof.extPreClick[0], prof.extPreClick[1]));
                        starBtn.scrollIntoView({ block: 'center' });
                        starBtn.click();
                        clickedAt = Date.now();
                    } else if (!starBtn && !clickedAt && elapsed > 4000) {
                        await finishGhTask('broken', 50);
                        return;
                    }
                } else {
                    const unfollowBtn =
                        getVisible('input[type="submit"][name="commit"][value="Unfollow"]') ||
                        getVisible('form[action*="/unfollow"] input[type="submit"], form[action*="/unfollow"] button');
                    if (unfollowBtn) {
                        await finishGhTask('done');
                        return;
                    }

                    const followBtn =
                        getVisible('input[type="submit"][name="commit"][value="Follow"]') ||
                        getVisible('form[action*="/follow"] input[type="submit"], form[action*="/follow"] button');
                    if (followBtn && (!clickedAt || Date.now() - clickedAt > 2200)) {
                        await sleep(rand(prof.extPreClick[0], prof.extPreClick[1]));
                        followBtn.scrollIntoView({ block: 'center' });
                        followBtn.click();
                        clickedAt = Date.now();
                    } else if (!followBtn && !clickedAt && elapsed > 4000) {
                        await finishGhTask('broken', 50);
                        return;
                    }
                }

                await sleep(prof.extPoll);
            }

            const didAct = clickedAt || createForkClickedAt || taskInfo.forkSubmitted;
            await finishGhTask(didAct ? 'done' : 'broken', 50);
        }

        executeGhTask();
    }
})();
