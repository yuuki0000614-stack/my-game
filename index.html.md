<!DOCTYPE html>  
<html lang="ja">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />  
<title>PIXEL BACKGAMMON</title>  
<!-- レトロドット絵フォント -->  
<link rel="preconnect" href="https://fonts.googleapis.com" />  
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
<link href="https://fonts.googleapis.com/css2?family=DotGothic16&family=Press+Start+2P&display=swap" rel="stylesheet" />  
<style>  
:root {  
--bg-outer: #0c120d;  
--bg-cabinet: #18231a;  
--wood-dark: #2c180b;  
--wood-mid: #573219;  
--wood-light: #87512b;  
--felt-green: #1b5e20;  
--felt-dark: #144a18;  
--spike-red: #c62828;  
--spike-red-hi: #e53935;  
--spike-yellow: #fbc02d;  
--spike-yellow-hi: #fdd835;  
--text-main: #f4f4ee;  
--text-dim: #9ba89e;  
--accent-gold: #ffd24c;  
--accent-cyan: #4ce8ff;  
--accent-lime: #6bff84;  
--btn-green: #247d44;  
--btn-green-hi: #32a85d;  
--btn-red: #b52b2b;  
}  
* {  
box-sizing: border-box;  
margin: 0;  
padding: 0;  
user-select: none;  
-webkit-user-select: none;  
-webkit-tap-highlight-color: transparent;  
}  
html, body {  
width: 100%;  
height: 100vh;  
height: 100dvh;  
max-height: 100dvh;  
overflow: hidden;  
background-color: var(--bg-outer);  
color: var(--text-main);  
font-family: 'DotGothic16', monospace;  
display: flex;  
justify-content: center;  
align-items: center;  
}  
/* スマホ1画面完結コンテナ（PCでも中央に480px幅で美しく表示） */  
#app {  
width: 100%;  
max-width: 480px;  
height: 100vh;  
height: 100dvh;  
max-height: 100dvh;  
overflow: hidden;  
background-color: var(--bg-cabinet);  
border-left: 3px solid var(--wood-mid);  
border-right: 3px solid var(--wood-mid);  
box-shadow: 0 0 36px rgba(0, 0, 0, 0.9);  
display: flex;  
flex-direction: column;  
position: relative;  
}  
/* ピクセル風ボタン共通スタイル（360px端末でもはみ出し防止） */  
.px-btn {  
box-sizing: border-box;  
min-width: 0;  
font-family: 'DotGothic16', monospace;  
color: #ffffff;  
background: #2f3b33;  
border: 2px solid #0c0f0d;  
box-shadow:  
inset 2px 2px 0px rgba(255, 255, 255, 0.24),  
inset -2px -2px 0px rgba(0, 0, 0, 0.48);  
cursor: pointer;  
display: inline-flex;  
align-items: center;  
justify-content: center;  
text-align: center;  
line-height: 1.05;  
white-space: nowrap;  
overflow: hidden;  
text-overflow: ellipsis;  
position: relative;  
transition: transform 0.05s;  
}  
.px-btn:active:not(:disabled) {  
transform: translateY(2px);  
box-shadow:  
inset 2px 2px 0px rgba(0, 0, 0, 0.5),  
inset -1px -1px 0px rgba(255, 255, 255, 0.15);  
}  
.px-btn:disabled {  
opacity: 0.4;  
cursor: not-allowed;  
}  
.px-btn-primary {  
background: var(--btn-green);  
}  
.px-btn-primary:hover:not(:disabled) {  
background: var(--btn-green-hi);  
}  
.px-btn-gold {  
background: #b87a10;  
color: #fffbe6;  
}  
.px-btn-cyan {  
background: #186b82;  
color: #e6fbff;  
}  
.px-btn-red {  
background: var(--btn-red);  
}  
/* オーディオボタンのOFF視覚表示（斜線＋グレーアウト） */  
.audio-btn.is-off {  
background: #1d2420;  
color: #6b7870;  
}  
.audio-btn.is-off::after {  
content: '';  
position: absolute;  
width: 120%;  
height: 2px;  
background: #e53935;  
transform: rotate(-35deg);  
pointer-events: none;  
}  
/* ================= タイトル画面 ================= */  
#title-screen {  
position: absolute;  
inset: 0;  
z-index: 30;  
background:  
repeating-linear-gradient(  
0deg,  
rgba(0, 0, 0, 0.14) 0px,  
rgba(0, 0, 0, 0.14) 2px,  
transparent 2px,  
transparent 4px  
),  
radial-gradient(circle at center, #1b5e20 0%, #0e2611 100%);  
display: flex;  
flex-direction: column;  
justify-content: space-between;  
align-items: center;  
padding: 10px 12px;  
overflow: hidden;  
}  
.title-top-row {  
width: 100%;  
max-width: 360px;  
display: flex;  
justify-content: flex-end;  
gap: 4px;  
}  
.title-header {  
text-align: center;  
}  
.en-logo {  
font-family: 'Press Start 2P', monospace;  
font-size: clamp(15px, 4.6vw, 21px);  
color: var(--accent-gold);  
text-shadow:  
3px 3px 0px #5c1919,  
-2px -2px 0px #111;  
letter-spacing: 1px;  
line-height: 1.28;  
}  
.jp-subtitle {  
margin-top: 3px;  
font-size: 12.5px;  
color: #d8f2e1;  
letter-spacing: 2px;  
text-shadow: 2px 2px 0 #0d1f14;  
}  
#title-art-canvas {  
width: 204px;  
height: 54px;  
image-rendering: pixelated;  
border: 3px solid var(--wood-light);  
box-shadow: 0 3px 0 #1a0e06;  
background: var(--felt-green);  
flex-shrink: 0;  
}  
/* 設定パネル共通 */  
.setup-box {  
width: 100%;  
max-width: 360px;  
background: rgba(12, 20, 14, 0.9);  
border: 2px solid var(--wood-light);  
box-shadow: inset 0 0 0 2px #0a100b;  
padding: 7px 9px;  
}  
.setup-box-title {  
font-size: 11.5px;  
color: var(--accent-gold);  
text-align: center;  
margin-bottom: 5px;  
letter-spacing: 1px;  
}  
/* マッチ形式選択（シングル vs 3/5/7/11pt） */  
.match-grid {  
display: grid;  
grid-template-columns: 1.45fr 1fr 1fr 1fr 1fr;  
gap: 4px;  
}  
.match-option {  
padding: 5px 2px;  
background: #222e24;  
border: 2px solid #0b100c;  
color: #c5d1c8;  
display: flex;  
flex-direction: column;  
align-items: center;  
justify-content: center;  
gap: 2px;  
cursor: pointer;  
font-size: 12px;  
}  
.match-option .m-sub {  
font-size: 9px;  
color: #8fa395;  
}  
.match-option.selected {  
background: #247d44;  
color: #ffffff;  
border-color: var(--accent-gold);  
box-shadow: inset 1px 1px 0 rgba(255, 255, 255, 0.3);  
}  
.match-option.selected .m-sub {  
color: var(--accent-gold);  
}  
/* CPU強さ選択（王冠バッジ付き） */  
.level-grid {  
display: grid;  
grid-template-columns: repeat(4, 1fr);  
gap: 5px;  
}  
.level-option {  
padding: 5px 2px;  
font-size: 12px;  
background: #222e24;  
border: 2px solid #0b100c;  
color: #c5d1c8;  
display: flex;  
flex-direction: column;  
align-items: center;  
gap: 2px;  
cursor: pointer;  
}  
.level-option .lv-num {  
font-family: 'Press Start 2P', monospace;  
font-size: 9px;  
}  
.level-option.selected {  
background: #247d44;  
color: #ffffff;  
border-color: var(--accent-gold);  
box-shadow: inset 1px 1px 0 rgba(255, 255, 255, 0.3);  
}  
.level-option.selected .lv-num {  
color: var(--accent-gold);  
}  
.crown-icon {  
width: 14px;  
height: 10px;  
display: inline-block;  
image-rendering: pixelated;  
}  
/* 累計戦績バー */  
.career-bar {  
width: 100%;  
max-width: 360px;  
background: rgba(10, 15, 11, 0.88);  
border: 2px solid #3c4a41;  
padding: 4px 8px;  
font-size: 11px;  
color: #c5d6ca;  
display: flex;  
justify-content: space-around;  
align-items: center;  
}  
.career-bar span b {  
color: var(--accent-gold);  
font-family: 'Press Start 2P', monospace;  
font-size: 9px;  
}  
.title-actions-wrap {  
width: 100%;  
max-width: 360px;  
display: flex;  
flex-direction: column;  
gap: 6px;  
}  
.title-actions {  
width: 100%;  
display: flex;  
gap: 8px;  
}  
.btn-start {  
flex: 2;  
height: 42px;  
font-size: 15px;  
letter-spacing: 1px;  
}  
.btn-rule-open {  
flex: 1;  
height: 42px;  
font-size: 13px;  
}  
.btn-resume {  
width: 100%;  
height: 36px;  
font-size: 13px;  
display: none;  
}  
/* ================= メインゲーム画面 ================= */  
#game-screen {  
width: 100%;  
height: 100%;  
display: flex;  
flex-direction: column;  
overflow: hidden;  
}  
/* 上部ヘッダーバー（360px端末でもBGM/SEボタン並置で絶対にはみ出さない設計） */  
#top-bar {  
height: 44px;  
flex-shrink: 0;  
background: var(--wood-dark);  
border-bottom: 3px solid var(--wood-light);  
padding: 0 4px;  
display: flex;  
align-items: center;  
justify-content: space-between;  
gap: 2px;  
overflow: hidden;  
}  
.top-left-btns {  
display: flex;  
align-items: center;  
gap: 2px;  
flex-shrink: 0;  
}  
.icon-btn {  
height: 29px;  
padding: 0 5px;  
font-size: 11px;  
}  
.audio-btn {  
width: 26px;  
height: 29px;  
padding: 0;  
font-size: 12px;  
}  
.match-pill {  
display: flex;  
align-items: center;  
gap: 3px;  
background: #121a15;  
border: 2px solid #596b5e;  
padding: 2px 4px;  
font-size: clamp(9.5px, 2.7vw, 11px);  
color: #e8f5ec;  
white-space: nowrap;  
flex-shrink: 1;  
min-width: 0;  
overflow: hidden;  
}  
.crawford-tag {  
background: #c62828;  
color: #ffd24c;  
padding: 1px 3px;  
font-size: 8.5px;  
font-weight: bold;  
}  
.top-right-info {  
display: flex;  
align-items: center;  
gap: 2px;  
flex-shrink: 0;  
}  
.pip-badge {  
display: flex;  
align-items: center;  
gap: 3px;  
background: #141a16;  
border: 2px solid #455249;  
padding: 2px 4px;  
font-size: clamp(10px, 2.7vw, 11px);  
white-space: nowrap;  
flex-shrink: 0;  
}  
.checker-dot {  
width: 9px;  
height: 9px;  
display: inline-block;  
border: 1px solid #000;  
flex-shrink: 0;  
}  
.checker-dot.black {  
background: #202228;  
box-shadow: inset 2px 2px 0 #7b8494;  
}  
.checker-dot.white {  
background: #f8f8f6;  
box-shadow: inset -2px -2px 0 #9aa0a8;  
}  
.pip-val {  
font-family: 'Press Start 2P', monospace;  
font-size: clamp(8.5px, 2.5vw, 10px);  
color: var(--accent-gold);  
}  
#turn-status {  
font-size: clamp(9.5px, 2.7vw, 11px);  
padding: 3px 4px;  
background: #1c3d29;  
border: 2px solid #3fa365;  
color: #e8fff0;  
white-space: nowrap;  
text-align: center;  
}  
#turn-status.cpu-turn {  
background: #3b1c1c;  
border-color: #c83232;  
color: #ffe3e3;  
}  
/* 中央メイン盤面エリア */  
#board-container {  
flex: 1;  
min-height: 0;  
width: 100%;  
display: flex;  
align-items: center;  
justify-content: center;  
padding: 3px;  
background: #111813;  
position: relative;  
overflow: hidden;  
}  
#board-canvas {  
display: block;  
image-rendering: pixelated;  
image-rendering: crisp-edges;  
touch-action: manipulation;  
cursor: pointer;  
}  
/* 下部コントロールバー（緑色ボタンはみ出し防止） */  
#bottom-bar {  
height: 52px;  
flex-shrink: 0;  
width: 100%;  
background: var(--wood-dark);  
border-top: 3px solid var(--wood-light);  
padding: 0 5px;  
display: flex;  
align-items: center;  
justify-content: space-between;  
gap: 4px;  
overflow: hidden;  
}  
.bottom-actions {  
display: flex;  
align-items: center;  
justify-content: flex-end;  
gap: 3px;  
flex: 1 1 auto;  
min-width: 0;  
overflow: hidden;  
}  
.ctrl-btn {  
height: 36px;  
padding: 0 6px;  
font-size: clamp(11px, 3vw, 13px);  
flex: 0 1 auto;  
}  
#btn-double {  
height: 36px;  
padding: 0 7px;  
font-size: clamp(11px, 3vw, 13px);  
font-weight: bold;  
flex: 0 1 auto;  
display: none;  
}  
#btn-action {  
height: 38px;  
padding: 0 8px;  
font-size: clamp(11px, 3.1vw, 13px);  
font-weight: bold;  
flex: 1 1 auto;  
min-width: 0;  
max-width: 130px;  
}  
@keyframes pulseBtn {  
0%, 100% { box-shadow: inset 2px 2px 0 rgba(255,255,255,0.4), 0 0 0 2px #ffd24c; }  
50% { box-shadow: inset 2px 2px 0 rgba(255,255,255,0.4), 0 0 0 2px #247d44; }  
}  
.pulse-ready {  
animation: pulseBtn 1s infinite;  
}  
/* ================= モーダル（ルール説明・ダブル応答・リザルト） ================= */  
.modal-overlay {  
position: absolute;  
inset: 0;  
z-index: 50;  
background: rgba(8, 12, 10, 0.86);  
display: none;  
align-items: center;  
justify-content: center;  
padding: 10px;  
}  
.modal-overlay.active {  
display: flex;  
}  
.modal-window {  
width: 100%;  
max-width: 410px;  
max-height: 92dvh;  
background: #1b241e;  
border: 4px solid var(--wood-light);  
box-shadow: inset 0 0 0 2px #0b100d, 0 8px 24px rgba(0,0,0,0.9);  
display: flex;  
flex-direction: column;  
overflow: hidden;  
}  
.modal-header {  
background: var(--wood-dark);  
border-bottom: 3px solid var(--wood-light);  
padding: 7px 10px;  
display: flex;  
align-items: center;  
justify-content: space-between;  
}  
.modal-title {  
font-size: 15px;  
color: var(--accent-gold);  
}  
.modal-body {  
padding: 10px 12px;  
overflow-y: auto;  
font-size: 12.5px;  
line-height: 1.48;  
color: #ebf2ed;  
}  
.rule-diagram-wrap {  
display: flex;  
justify-content: center;  
margin-bottom: 8px;  
}  
#rule-canvas {  
width: 260px;  
height: 104px;  
image-rendering: pixelated;  
border: 2px solid var(--wood-light);  
background: var(--felt-green);  
}  
.rule-list {  
list-style: none;  
display: flex;  
flex-direction: column;  
gap: 6px;  
}  
.rule-list li {  
background: rgba(13, 19, 15, 0.78);  
border-left: 3px solid var(--accent-gold);  
padding: 5px 8px;  
}  
.rule-list strong {  
color: var(--accent-gold);  
display: block;  
margin-bottom: 2px;  
}  
.modal-footer {  
padding: 8px 8px;  
background: #141b17;  
border-top: 2px solid #2e3b33;  
display: flex;  
justify-content: center;  
gap: 6px;  
}  
/* リザルト＆ダブルモーダル専用 */  
.result-box {  
text-align: center;  
padding: 14px 10px;  
}  
.result-title {  
font-family: 'Press Start 2P', monospace;  
font-size: 17px;  
line-height: 1.4;  
margin-bottom: 6px;  
}  
.result-win {  
color: var(--accent-gold);  
text-shadow: 2px 2px 0 #5c1919;  
}  
.result-lose {  
color: #ff6b6b;  
text-shadow: 2px 2px 0 #2b0d0d;  
}  
.result-type-badge {  
display: inline-block;  
padding: 4px 10px;  
background: #247d44;  
border: 2px solid var(--accent-gold);  
color: #fff;  
font-family: 'Press Start 2P', monospace;  
font-size: 10px;  
margin: 6px 0 10px;  
}  
.result-type-badge.lose-badge {  
background: #7a2828;  
border-color: #ff8f8f;  
}  
.result-score-line {  
font-family: 'Press Start 2P', monospace;  
font-size: 11px;  
color: var(--accent-cyan);  
margin-bottom: 8px;  
}  
.result-desc {  
font-size: 13px;  
color: #d5e0d8;  
}  
.cube-offer-box {  
display: inline-flex;  
align-items: center;  
justify-content: center;  
width: 52px;  
height: 52px;  
background: #f8f8f2;  
color: #141618;  
border: 4px solid #090b0a;  
box-shadow: inset 3px 3px 0 #fff, inset -3px -3px 0 #b8bec7, 0 4px 0 #000;  
font-family: 'Press Start 2P', monospace;  
font-size: 18px;  
margin: 8px 0;  
}  
</style>  
</head>  
<body>  
<div id="app">  
<!-- ==================== タイトル画面 ==================== -->  
<section id="title-screen">  
<div class="title-top-row">  
<button id="btn-title-bgm" class="px-btn audio-btn" title="BGM ON/OFF">♪</button>  
<button id="btn-title-se" class="px-btn audio-btn" title="効果音 ON/OFF">  
<svg width="14" height="14" viewBox="0 0 14 14" fill="currentColor" style="image-rendering:pixelated">  
<path d="M2 5h2l3-3v10L4 9H2V5zm7 0h1v4H9V5zm2-2h1v8h-1V3z"/>  
</svg>  
</button>  
</div>  
<div class="title-header">  
<div class="en-logo">PIXEL  
BACKGAMMON</div>  
<div class="jp-subtitle">- レトロ・バックギャモン -</div>  
</div>  
<canvas id="title-art-canvas" width="120" height="36"></canvas>  
<!-- マッチ形式選択 -->  
<div class="setup-box">  
<div class="setup-box-title">▼ マッチ形式（ダブル有無） ▼</div>  
<div class="match-grid" id="match-selector">  
<div class="match-option selected" data-target="1">  
<span>シングル</span>  
<span class="m-sub">ダブル無</span>  
</div>  
<div class="match-option" data-target="3">  
<span>3pt</span>  
<span class="m-sub">ダブル有</span>  
</div>  
<div class="match-option" data-target="5">  
<span>5pt</span>  
<span class="m-sub">ダブル有</span>  
</div>  
<div class="match-option" data-target="7">  
<span>7pt</span>  
<span class="m-sub">ダブル有</span>  
</div>  
<div class="match-option" data-target="11">  
<span>11pt</span>  
<span class="m-sub">ダブル有</span>  
</div>  
</div>  
</div>  
<!-- CPU強さ選択（王冠バッジ付き） -->  
<div class="setup-box">  
<div class="setup-box-title">▼ CPUの強さ（制覇王冠） ▼</div>  
<div class="level-grid" id="level-selector">  
<div class="level-option" data-lv="1">  
<canvas class="crown-icon" id="crown-1" width="14" height="10"></canvas>  
<span class="lv-num">Lv.1</span>  
<span>入門</span>  
</div>  
<div class="level-option selected" data-lv="2">  
<canvas class="crown-icon" id="crown-2" width="14" height="10"></canvas>  
<span class="lv-num">Lv.2</span>  
<span>初級</span>  
</div>  
<div class="level-option" data-lv="3">  
<canvas class="crown-icon" id="crown-3" width="14" height="10"></canvas>  
<span class="lv-num">Lv.3</span>  
<span>中級</span>  
</div>  
<div class="level-option" data-lv="4">  
<canvas class="crown-icon" id="crown-4" width="14" height="10"></canvas>  
<span class="lv-num">Lv.4</span>  
<span>上級</span>  
</div>  
</div>  
</div>  
<!-- 累計戦績バー -->  
<div class="career-bar">  
<span>勝敗: <b id="stat-wl">0W-0L</b></span>  
<span>ギャモン: <b id="stat-gammon">0</b></span>  
<span>累計: <b id="stat-pts">0pt</b></span>  
</div>  
<div class="title-actions-wrap">  
<div class="title-actions">  
<button id="btn-start-game" class="px-btn px-btn-primary btn-start">▶ ゲーム開始</button>  
<button id="btn-title-rules" class="px-btn btn-rule-open">？ ルール</button>  
</div>  
<button id="btn-resume-game" class="px-btn px-btn-gold btn-resume">▶ つづきから (RESUME)</button>  
</div>  
</section>  
<!-- ==================== メインゲーム画面 ==================== -->  
<main id="game-screen">  
<!-- 上部ヘッダーバー -->  
<header id="top-bar">  
<div class="top-left-btns">  
<button id="btn-menu" class="px-btn icon-btn" title="タイトルへ">TOP</button>  
<button id="btn-rules" class="px-btn icon-btn" title="ルール説明">？</button>  
<button id="btn-bgm" class="px-btn audio-btn" title="BGM ON/OFF">♪</button>  
<button id="btn-se" class="px-btn audio-btn" title="効果音 ON/OFF">  
<svg width="14" height="14" viewBox="0 0 14 14" fill="currentColor" style="image-rendering:pixelated">  
<path d="M2 5h2l3-3v10L4 9H2V5zm7 0h1v4H9V5zm2-2h1v8h-1V3z"/>  
</svg>  
</button>  
</div>  
<div id="match-badge" class="match-pill">SINGLE</div>  
<div class="top-right-info">  
<div class="pip-badge" title="CPUの残りピップ数">  
<span class="checker-dot black"></span>  
<span id="cpu-pip" class="pip-val">167</span>  
</div>  
<div id="turn-status">先手決め</div>  
</div>  
</header>  
<!-- メイン盤面エリア -->  
<div id="board-container">  
<canvas id="board-canvas"></canvas>  
</div>  
<!-- 下部コントロールバー -->  
<footer id="bottom-bar">  
<div class="pip-badge" title="あなたの残りピップ数">  
<span class="checker-dot white"></span>  
<span id="player-pip" class="pip-val">167</span>  
</div>  
<div class="bottom-actions">  
<button id="btn-double" class="px-btn px-btn-gold">ダブル</button>  
<button id="btn-hint" class="px-btn px-btn-gold ctrl-btn" disabled>ヒント</button>  
<button id="btn-undo" class="px-btn ctrl-btn" disabled>戻す</button>  
<button id="btn-action" class="px-btn px-btn-primary">先手決め</button>  
</div>  
</footer>  
</main>  
<!-- ==================== ルール説明モーダル ==================== -->  
<div id="rules-modal" class="modal-overlay">  
<div class="modal-window">  
<div class="modal-header">  
<span class="modal-title">■ バックギャモンのルール</span>  
<button id="btn-close-rules-x" class="px-btn icon-btn">×</button>  
</div>  
<div class="modal-body">  
<div class="rule-diagram-wrap">  
<canvas id="rule-canvas" width="130" height="52"></canvas>  
</div>  
<ul class="rule-list">  
<li>  
<strong>1. 勝利条件（ゴール）</strong>  
白の15個すべてのコマを右下の自陣インナー（1～6）へ集め、盤外（右下トレイ）へ出し切れば勝利です（ベアオフは6pt～1ptに全コマが揃った時のみ可能で、大きい目は一番奥のコマから順に繰り下げて出せます）。  
</li>  
<li>  
<strong>2. 進行方向（逆向きのU字）</strong>  
白（あなた）は右上(24)→左上→左下→右下(1)へ進み、黒（CPU）は逆向きのU字（右下1→左下→左上→右上24→右上トレイ）で進みます。  
</li>  
<li>  
<strong>3. 壁とヒット＆バー復帰</strong>  
相手のコマが<b>2個以上</b>ある場所には止まれません。<b>1個だけ</b>の場所（ブロット）に止まると相手を中央のバーへ弾き出せます。バーに乗ったコマは、すべて復帰（19～24pt）するまで他のコマを動かせません。  
</li>  
<li>  
<strong>4. ダイスの使い方＆強制義務</strong>  
2つの目は別々のコマにも1つのコマにも使え、ゾロ目は<b>4回分</b>動けます。自分のコマを<b>ダブルタップ</b>すると大きい方の目で素早く1歩進めます（緑枠をタップすると2ダイス合算で一気に2歩進めます）。両方使える時は両方使う義務があり、片方しか使えない時は<b>大きい方の目</b>を使う義務があります。  
</li>  
<li>  
<strong>5. 得点とポイントマッチ（クラフォードルール）</strong>  
<b>SINGLE (1pt)</b> / <b>GAMMON (2pt:相手0個ゴール)</b> / <b>BACKGAMMON (3pt:さらに相手がバーか自陣残留)</b>。3/5/7/11pt戦ではロール前に<b>ダブル（×2～×64）</b>を宣言でき、どちらかが最初に目標まであと1点に達した直後の1局（<b>CRAWFORD</b>）のみダブル禁止となります。  
</li>  
</ul>  
</div>  
<div class="modal-footer">  
<button id="btn-close-rules" class="px-btn px-btn-primary ctrl-btn" style="width: 130px;">とじる</button>  
</div>  
</div>  
</div>  
<!-- ==================== CPUダブル応答モーダル ==================== -->  
<div id="double-modal" class="modal-overlay">  
<div class="modal-window">  
<div class="modal-header">  
<span class="modal-title">■ DOUBLING CUBE</span>  
</div>  
<div class="modal-body result-box">  
<div style="font-size: 15px; color: #ffd24c; margin-bottom: 4px;">CPUがダブルを宣言！</div>  
<div id="double-offer-cube" class="cube-offer-box">2</div>  
<div id="double-offer-desc" class="result-desc">ゲームの得点が 2倍 になります。受けますか？</div>  
</div>  
<div class="modal-footer">  
<button id="btn-take-double" class="px-btn px-btn-primary ctrl-btn" style="flex:1;">TAKE (受ける)</button>  
<button id="btn-pass-double" class="px-btn px-btn-red ctrl-btn" style="flex:1;">PASS (降りる)</button>  
</div>  
</div>  
</div>  
<!-- ==================== リザルトモーダル ==================== -->  
<div id="result-modal" class="modal-overlay">  
<div class="modal-window">  
<div class="modal-header">  
<span id="result-modal-header" class="modal-title">■ GAME SET</span>  
</div>  
<div class="modal-body result-box">  
<div id="result-headline" class="result-title result-win">YOU WIN!</div>  
<div id="result-type" class="result-type-badge">SINGLE WIN (+1pt)</div>  
<div id="result-match-score" class="result-score-line">YOU 1 - 0 CPU / 5pt</div>  
<div id="result-detail" class="result-desc">15個のコマをすべてゴールさせました！</div>  
</div>  
<div class="modal-footer">  
<button id="btn-result-title" class="px-btn ctrl-btn">タイトルへ</button>  
<button id="btn-copy-result" class="px-btn px-btn-cyan ctrl-btn">結果をコピー</button>  
<button id="btn-next-game" class="px-btn px-btn-primary ctrl-btn">次のゲームへ</button>  
</div>  
</div>  
</div>  
</div>  
<script>  
/  
* ============================================================================  
* PIXEL BACKGAMMON - 完全単一ファイル実装（ゴール右側統一・精密ヒント監査改善版）  
* ============================================================================  
*/  
// ============================================================================  
// 1. 戦績＆設定＆オートセーブデータ永続化 (localStorage)  
// ============================================================================  
const STORAGE_KEY = 'pixel_backgammon_save_v4';  
const AUTOSAVE_KEY = 'pixel_backgammon_autosave_v4';  
function loadSaveData() {  
const defaults = {  
bgmEnabled: true,  
seEnabled: true,  
wins: 0,  
losses: 0,  
gammons: 0,  
totalPoints: 0,  
beatenLevels: { 1: false, 2: false, 3: false, 4: false }  
};  
try {  
const raw = localStorage.getItem(STORAGE_KEY);  
if (!raw) return defaults;  
const parsed = JSON.parse(raw);  
return {  
...defaults,  
...parsed,  
beatenLevels: { ...defaults.beatenLevels, ...(parsed.beatenLevels || {}) }  
};  
} catch (e) {  
return defaults;  
}  
}  
function persistSaveData() {  
try {  
localStorage.setItem(STORAGE_KEY, JSON.stringify(saveData));  
} catch (e) {  
// ストレージ制限時は無視  
}  
}  
const saveData = loadSaveData();  
function saveOngoingMatch() {  
try {  
if (game.phase === PHASE.TITLE || game.phase === PHASE.GAME_OVER) return;  
const safePhase = game.phase === PHASE.HINT_ANALYZING ? PHASE.PLAYER_MOVE : game.phase;  
const snapshot = {  
cpuLevel: game.cpuLevel,  
matchTarget: game.matchTarget,  
matchScore: { ...game.matchScore },  
crawfordUsed: game.crawfordUsed,  
isCrawfordGame: game.isCrawfordGame,  
cubeValue: game.cubeValue,  
cubeOwner: game.cubeOwner,  
phase: safePhase,  
state: cloneState(game.state),  
turnStartState: game.turnStartState ? cloneState(game.turnStartState) : null,  
moveHistory: game.moveHistory.map(m => ({ ...m })),  
activeDice: game.activeDice.map(d => ({ ...d })),  
cpuLastMoves: game.cpuLastMoves.map(m => ({ ...m }))  
};  
localStorage.setItem(AUTOSAVE_KEY, JSON.stringify(snapshot));  
} catch (e) {  
// ストレージ制限時は無視  
}  
}  
function loadOngoingMatch() {  
try {  
const raw = localStorage.getItem(AUTOSAVE_KEY);  
if (!raw) return null;  
const data = JSON.parse(raw);  
if (!data || !data.state || !Array.isArray(data.state.points) || data.state.points.length !== 26) {  
return null;  
}  
return data;  
} catch (e) {  
return null;  
}  
}  
function clearOngoingMatch() {  
try {  
localStorage.removeItem(AUTOSAVE_KEY);  
} catch (e) {  
// 無視  
}  
}  
// ============================================================================  
// 2. レトロ 8-BIT BGM & SE サウンドエンジン (Web Audio API)  
// ============================================================================  
class RetroAudioEngine {  
constructor() {  
this.ctx = null;  
this.bgmEnabled = saveData.bgmEnabled !== false;  
this.seEnabled = saveData.seEnabled !== false;  
this.currentTrack = 'title';  
this.stepIndex = 0;  
this.nextNoteTime = 0;  
this.schedulerTimer = null;  
this.isHidden = false;  
this.N = {  
REST: 0,  
G2: 98.00, A2: 110.00, B2: 123.47,  
C3: 130.81, D3: 146.83, E3: 164.81, F3: 174.61, G3: 196.00, A3: 220.00, B3: 246.94,  
C4: 261.63, D4: 293.66, E4: 329.63, F4: 349.23, G4: 392.00, A4: 440.00, B4: 493.88,  
C5: 523.25, D5: 587.33, E5: 659.25, F5: 698.46, G5: 783.99, A5: 880.00  
};  
const N = this.N;  
this.tracks = {  
title: {  
stepDur: 0.19,  
lead: [  
N.E5, N.REST, N.C5, N.D5, N.E5, N.G5, N.E5, N.D5,  
N.C5, N.REST, N.A4, N.C5, N.D5, N.REST, N.B4, N.G4,  
N.A4, N.REST, N.C5, N.E5, N.D5, N.REST, N.C5, N.B4,  
N.C5, N.REST, N.E5, N.D5, N.C5, N.REST, N.REST, N.REST  
],  
bass: [  
N.C3, N.REST, N.G3, N.REST, N.C3, N.REST, N.G3, N.REST,  
N.A2, N.REST, N.E3, N.REST, N.G2, N.REST, N.D3, N.REST,  
N.F3, N.REST, N.C3, N.REST, N.G3, N.REST, N.D3, N.REST,  
N.C3, N.REST, N.G3, N.REST, N.C3, N.REST, N.G3, N.REST  
],  
arp: [  
N.G4, N.E4, N.G4, N.E4, N.G4, N.E4, N.G4, N.E4,  
N.E4, N.C4, N.E4, N.C4, N.D4, N.B3, N.D4, N.B3,  
N.F4, N.C4, N.F4, N.C4, N.G4, N.D4, N.G4, N.D4,  
N.E4, N.C4, N.E4, N.C4, N.E4, N.REST, N.REST, N.REST  
]  
},  
game: {  
stepDur: 0.21,  
lead: [  
N.D4, N.REST, N.F4, N.A4, N.G4, N.REST, N.F4, N.E4,  
N.F4, N.REST, N.D4, N.C4, N.D4, N.REST, N.REST, N.REST,  
N.A4, N.REST, N.C5, N.A4, N.G4, N.REST, N.E4, N.F4,  
N.G4, N.REST, N.F4, N.E4, N.D4, N.REST, N.REST, N.REST  
],  
bass: [  
N.D3, N.REST, N.A3, N.REST, N.D3, N.REST, N.A3, N.REST,  
N.C3, N.REST, N.G3, N.REST, N.D3, N.REST, N.A3, N.REST,  
N.F3, N.REST, N.C3, N.REST, N.C3, N.REST, N.G3, N.REST,  
N.A2, N.REST, N.E3, N.REST, N.D3, N.REST, N.A3, N.REST  
],  
arp: [  
N.A3, N.D4, N.F4, N.D4, N.A3, N.D4, N.F4, N.D4,  
N.G3, N.C4, N.E4, N.C4, N.A3, N.D4, N.F4, N.D4,  
N.C4, N.F4, N.A4, N.F4, N.G3, N.C4, N.E4, N.C4,  
N.A3, N.C4, N.E4, N.C4, N.A3, N.D4, N.REST, N.REST  
]  
}  
};  
document.addEventListener('visibilitychange', () => {  
this.isHidden = document.hidden;  
if (!this.ctx) return;  
if (this.isHidden) {  
this.ctx.suspend().catch(() => {});  
} else if (this.bgmEnabled || this.seEnabled) {  
this.ctx.resume().catch(() => {});  
this.nextNoteTime = this.ctx.currentTime + 0.05;  
}  
});  
}  
unlock() {  
if (!this.ctx) {  
const AudioCtx = window.AudioContext || window.webkitAudioContext;  
if (AudioCtx) {  
this.ctx = new AudioCtx();  
}  
}  
if (this.ctx && this.ctx.state === 'suspended' && !this.isHidden) {  
this.ctx.resume().catch(() => {});  
}  
if (this.bgmEnabled && !this.schedulerTimer && this.ctx) {  
this.startScheduler();  
}  
}  
setTrack(trackName) {  
if (this.currentTrack === trackName) return;  
this.currentTrack = trackName;  
this.stepIndex = 0;  
if (this.ctx) {  
this.nextNoteTime = this.ctx.currentTime + 0.05;  
}  
}  
startScheduler() {  
if (this.schedulerTimer || !this.ctx) return;  
this.nextNoteTime = this.ctx.currentTime + 0.05;  
this.schedulerTimer = setInterval(() => {  
if (!this.bgmEnabled || this.isHidden || !this.ctx || this.ctx.state !== 'running') {  
return;  
}  
const track = this.tracks[this.currentTrack];  
while (this.nextNoteTime < this.ctx.currentTime + 0.15) {  
this.scheduleBgmStep(this.nextNoteTime, this.stepIndex, track);  
this.nextNoteTime += track.stepDur;  
this.stepIndex = (this.stepIndex + 1) % track.lead.length;  
}  
}, 45);  
}  
stopScheduler() {  
if (this.schedulerTimer) {  
clearInterval(this.schedulerTimer);  
this.schedulerTimer = null;  
}  
}  
scheduleBgmStep(time, idx, track) {  
const dur = track.stepDur;  
const leadFreq = track.lead[idx];  
const bassFreq = track.bass[idx];  
const arpFreq = track.arp[idx];  
if (leadFreq > 0) {  
this.triggerBgmVoice(leadFreq, time, dur * 0.85, 'square', 0.022);  
}  
if (bassFreq > 0) {  
this.triggerBgmVoice(bassFreq, time, dur * 0.9, 'triangle', 0.036);  
}  
if (arpFreq > 0) {  
this.triggerBgmVoice(arpFreq, time, dur * 0.55, 'square', 0.011);  
}  
}  
triggerBgmVoice(freq, startTime, duration, type, peakGain) {  
if (!this.ctx) return;  
const osc = this.ctx.createOscillator();  
const gain = this.ctx.createGain();  
osc.type = type;  
osc.frequency.setValueAtTime(freq, startTime);  
gain.gain.setValueAtTime(0.0001, startTime);  
gain.gain.linearRampToValueAtTime(peakGain, startTime + 0.012);  
gain.gain.exponentialRampToValueAtTime(0.0001, startTime + duration);  
osc.connect(gain);  
gain.connect(this.ctx.destination);  
osc.start(startTime);  
osc.stop(startTime + duration + 0.01);  
}  
toggleBgm() {  
this.bgmEnabled = !this.bgmEnabled;  
saveData.bgmEnabled = this.bgmEnabled;  
persistSaveData();  
if (this.bgmEnabled) {  
this.unlock();  
this.startScheduler();  
} else {  
this.stopScheduler();  
}  
return this.bgmEnabled;  
}  
toggleSe() {  
this.seEnabled = !this.seEnabled;  
saveData.seEnabled = this.seEnabled;  
persistSaveData();  
if (this.seEnabled) {  
this.unlock();  
this.select();  
}  
return this.seEnabled;  
}  
playTone(freq, duration, type = 'square', gainVal = 0.08, delay = 0, slideTo = null) {  
if (!this.seEnabled) return;  
this.unlock();  
if (!this.ctx) return;  
const now = this.ctx.currentTime + delay;  
const osc = this.ctx.createOscillator();  
const gain = this.ctx.createGain();  
osc.type = type;  
osc.frequency.setValueAtTime(freq, now);  
if (slideTo) {  
osc.frequency.exponentialRampToValueAtTime(slideTo, now + duration);  
}  
gain.gain.setValueAtTime(gainVal, now);  
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);  
osc.connect(gain);  
gain.connect(this.ctx.destination);  
osc.start(now);  
osc.stop(now + duration);  
}  
rollTick() {  
const f = 330 + Math.random() * 240;  
this.playTone(f, 0.04, 'square', 0.055);  
}  
diceStop() {  
this.playTone(195, 0.07, 'triangle', 0.13, 0, 115);  
}  
select() {  
this.playTone(680, 0.05, 'square', 0.065);  
}  
move() {  
this.playTone(290, 0.06, 'triangle', 0.13, 0, 185);  
}  
hit() {  
this.playTone(220, 0.18, 'sawtooth', 0.15, 0, 55);  
this.playTone(145, 0.16, 'square', 0.11, 0.03, 45);  
}  
bearOff() {  
this.playTone(523.25, 0.07, 'square', 0.085, 0);  
this.playTone(659.25, 0.07, 'square', 0.085, 0.06);  
this.playTone(783.99, 0.11, 'square', 0.085, 0.12);  
}  
passBuzzer() {  
this.playTone(170, 0.13, 'sawtooth', 0.095, 0);  
this.playTone(135, 0.20, 'sawtooth', 0.095, 0.14);  
}  
doubleChime() {  
this.playTone(440, 0.08, 'square', 0.095, 0);  
this.playTone(659.25, 0.08, 'square', 0.095, 0.08);  
this.playTone(880, 0.14, 'square', 0.095, 0.16);  
}  
win(points = 1) {  
const notes = points >= 3  
? [523, 659, 784, 1046, 784, 1046, 1318]  
: points === 2  
? [523, 659, 784, 1046, 784, 1046]  
: [523, 659, 784, 1046];  
notes.forEach((n, idx) => {  
this.playTone(n, idx === notes.length - 1 ? 0.28 : 0.1, 'square', 0.095, idx * 0.1);  
});  
}  
lose() {  
const notes = [392, 349, 311, 261];  
notes.forEach((n, idx) => {  
this.playTone(n, idx === notes.length - 1 ? 0.3 : 0.12, 'triangle', 0.11, idx * 0.13);  
});  
}  
}  
const audio = new RetroAudioEngine();  
// ============================================================================  
// 3. バックギャモン公式ルール・完全合法手ツリー生成エンジン  
// ============================================================================  
function createInitialState() {  
const points = new Array(26).fill(0);  
// プレイヤー(白)初期配置  
points[24] = 2;  
points[13] = 5;  
points[8] = 3;  
points[6] = 5;  
// CPU(黒)初期配置（点対称）  
points[1] = -2;  
points[12] = -5;  
points[17] = -3;  
points[19] = -5;  
return {  
points,  
cpuBar: 0,  
cpuOff: 0  
};  
}  
function cloneState(s) {  
return {  
points: s.points.slice(),  
cpuBar: s.cpuBar,  
cpuOff: s.cpuOff  
};  
}  
function flipState(s) {  
const flipped = new Array(26).fill(0);  
for (let i = 1; i <= 24; i++) {  
flipped[25 - i] = -s.points[i];  
}  
flipped[0] = s.cpuOff;  
flipped[25] = s.cpuBar;  
return {  
points: flipped,  
cpuBar: s.points[25],  
cpuOff: s.points[0]  
};  
}  
function canBearOff(s) {  
if (s.points[25] > 0) return false;  
for (let i = 7; i <= 24; i++) {  
if (s.points[i] > 0) return false;  
}  
return true;  
}  
function getSingleStepMoves(s, die) {  
const moves = [];  
// 1. バーに駒がある場合は必ず相手インナー(19..24)へのエンターのみ  
if (s.points[25] > 0) {  
const to = 25 - die;  
if (to >= 19 && to <= 24 && s.points[to] >= -1) {  
moves.push({  
from: 25,  
to,  
die,  
isHit: s.points[to] === -1  
});  
}  
return moves;  
}  
// 2. バーに駒がない場合は24ptから1ptまで走査  
const bearOffAllowed = canBearOff(s);  
for (let from = 24; from >= 1; from--) {  
if (s.points[from] <= 0) continue;  
const target = from - die;  
if (target >= 1) {  
if (s.points[target] >= -1) {  
moves.push({  
from,  
to: target,  
die,  
isHit: s.points[target] === -1  
});  
}  
} else if (bearOffAllowed) {  
if (target === 0) {  
moves.push({  
from,  
to: 0,  
die,  
isHit: false  
});  
} else {  
// fromより奥（番号が大きいポイント）に自駒が1個もない場合のみ可能  
let hasHigher = false;  
for (let higher = from + 1; higher <= 6; higher++) {  
if (s.points[higher] > 0) {  
hasHigher = true;  
break;  
}  
}  
if (!hasHigher) {  
moves.push({  
from,  
to: 0,  
die,  
isHit: false  
});  
}  
}  
}  
}  
return moves;  
}  
function applyStep(s, step) {  
const next = cloneState(s);  
next.points[step.from] -= 1;  
if (step.to === 0) {  
next.points[0] += 1;  
} else {  
if (next.points[step.to] === -1) {  
next.points[step.to] = 1;  
next.cpuBar += 1;  
} else {  
next.points[step.to] += 1;  
}  
}  
return next;  
}  
/  
* 公式ルールに基づく全合法ムーブシーケンス生成  
*/  
function generateLegalSequences(initialState, dice) {  
if (!dice || dice.length === 0) return [];  
const isDoubles = dice.length === 4 || (dice.length > 1 && dice.every(v => v === dice[0]));  
const orders = isDoubles || dice.length === 1  
? [dice.slice()]  
: [  
[dice[0], dice[1]],  
[dice[1], dice[0]]  
];  
const rawSequences = [];  
function dfs(state, order, idx, path) {  
if (idx >= order.length) {  
rawSequences.push({ steps: path.slice(), finalState: state });  
return;  
}  
const die = order[idx];  
const steps = getSingleStepMoves(state, die);  
if (steps.length === 0) {  
rawSequences.push({ steps: path.slice(), finalState: state });  
return;  
}  
for (const step of steps) {  
path.push(step);  
dfs(applyStep(state, step), order, idx + 1, path);  
path.pop();  
}  
}  
for (const order of orders) {  
dfs(initialState, order, 0, []);  
}  
let maxLen = 0;  
for (const seq of rawSequences) {  
if (seq.steps.length > maxLen) {  
maxLen = seq.steps.length;  
}  
}  
if (maxLen === 0) return [];  
let valid = rawSequences.filter(seq => seq.steps.length === maxLen);  
if (!isDoubles && dice.length === 2 && maxLen === 1) {  
const highDie = Math.max(dice[0], dice[1]);  
const highMoves = valid.filter(seq => seq.steps[0].die === highDie);  
if (highMoves.length > 0) {  
valid = highMoves;  
}  
}  
const seen = new Set();  
const unique = [];  
for (const seq of valid) {  
const sig = seq.steps.map(st => ⁠${st.from}>${st.to}(${st.die})⁠).join('|');  
if (!seen.has(sig)) {  
seen.add(sig);  
unique.push(seq);  
}  
}  
return unique;  
}  
function calculatePips(s) {  
let playerPip = s.points[25] * 25;  
let cpuPip = s.cpuBar * 25;  
for (let i = 1; i <= 24; i++) {  
if (s.points[i] > 0) {  
playerPip += s.points[i] * i;  
} else if (s.points[i] < 0) {  
cpuPip += (-s.points[i]) * (25 - i);  
}  
}  
return { playerPip, cpuPip };  
}  
// ============================================================================  
// 4. 精密36通り確率計算付き 4段階CPU AI（既存バランス完全維持）  
// ============================================================================  
const UNIQUE_DICE_ROLLS = [];  
for (let d1 = 1; d1 <= 6; d1++) {  
for (let d2 = d1; d2 <= 6; d2++) {  
UNIQUE_DICE_ROLLS.push({  
d1,  
d2,  
weight: d1 === d2 ? 1 : 2  
});  
}  
}  
function computeExactBlotDanger(s, includeIndirect = true) {  
const blots = [];  
for (let pt = 1; pt <= 24; pt++) {  
if (s.points[pt] === 1) {  
blots.push(pt);  
}  
}  
if (blots.length === 0) return 0;  
let oppHomeWalls = 0;  
for (let j = 19; j <= 24; j++) {  
if (s.points[j] <= -2) oppHomeWalls++;  
}  
const trapMultiplier = 1.0 + oppHomeWalls * 0.24;  
const oppBar = s.cpuBar;  
const oppCheckers = [];  
if (oppBar === 0) {  
for (let p = 1; p <= 23; p++) {  
if (s.points[p] < 0) oppCheckers.push(p);  
}  
}  
let weightedRiskSum = 0;  
for (const roll of UNIQUE_DICE_ROLLS) {  
const { d1, d2, weight } = roll;  
let maxHitValueThisRoll = 0;  
for (const targetPt of blots) {  
let canHitTarget = false;  
if (oppBar > 0) {  
const enter1 = d1;  
const enter2 = d2;  
const canEnter1 = s.points[enter1] <= 1;  
const canEnter2 = s.points[enter2] <= 1;  
if (targetPt === enter1 && canEnter1) canHitTarget = true;  
else if (targetPt === enter2 && canEnter2) canHitTarget = true;  
else if (includeIndirect && oppBar === 1) {  
if (canEnter1 && enter1 + d2 === targetPt) canHitTarget = true;  
else if (canEnter2 && enter2 + d1 === targetPt) canHitTarget = true;  
else if (d1 === d2 && canEnter1) {  
if (enter1 + d1 === targetPt && s.points[enter1 + d1] <= 1) canHitTarget = true;  
else if (enter1 + d1 * 2 === targetPt && s.points[enter1 + d1] <= 1) canHitTarget = true;  
else if (enter1 + d1 * 3 === targetPt && s.points[enter1 + d1] <= 1 && s.points[enter1 + d1 * 2] <= 1) canHitTarget = true;  
}  
}  
} else {  
for (let k = 0; k < oppCheckers.length; k++) {  
const op = oppCheckers[k];  
if (op >= targetPt) break;  
const dist = targetPt - op;  
if (dist === d1 || dist === d2) {  
canHitTarget = true;  
break;  
}  
if (includeIndirect) {  
if (dist === d1 + d2) {  
if (s.points[op + d1] <= 1 || s.points[op + d2] <= 1) {  
canHitTarget = true;  
break;  
}  
} else if (d1 === d2 && dist <= d1 * 4 && dist % d1 === 0) {  
const stepsNeeded = dist / d1;  
let blocked = false;  
for (let st = 1; st < stepsNeeded; st++) {  
if (s.points[op + d1 * st] >= 2) {  
blocked = true;  
break;  
}  
}  
if (!blocked) {  
canHitTarget = true;  
break;  
}  
}  
}  
}  
}  
if (canHitTarget) {  
const pipLoss = 25 - targetPt;  
const zoneWeight = targetPt <= 6 ? 1.45 : targetPt <= 12 ? 1.2 : 0.9;  
const val = (14 + pipLoss * 0.85) * zoneWeight;  
if (val > maxHitValueThisRoll) {  
maxHitValueThisRoll = val;  
}  
}  
}  
weightedRiskSum += maxHitValueThisRoll * weight;  
}  
return (weightedRiskSum / 36) * trapMultiplier;  
}  
function evaluateBoardForSelf(s, options = { includeIndirect: true }) {  
if (s.points[0] === 15) {  
return 100000 - s.cpuOff * 120 + s.cpuBar * 600;  
}  
let score = 0;  
const pips = calculatePips(s);  
const pipDiff = pips.cpuPip - pips.playerPip;  
let maxSelf = s.points[25] > 0 ? 25 : 0;  
if (maxSelf === 0) {  
for (let i = 24; i >= 1; i--) {  
if (s.points[i] > 0) { maxSelf = i; break; }  
}  
}  
let minOpp = s.cpuBar > 0 ? 0 : 25;  
if (minOpp === 25) {  
for (let i = 1; i <= 24; i++) {  
if (s.points[i] < 0) { minOpp = i; break; }  
}  
}  
const hasContact = maxSelf > minOpp;  
// 1. レースフェーズ  
if (!hasContact) {  
score += pipDiff * 2.4;  
score += s.points[0] * 26;  
for (let i = 7; i <= 24; i++) {  
if (s.points[i] > 0) {  
score -= s.points[i] * (i * 0.85 + 6);  
}  
}  
for (let i = 1; i <= 6; i++) {  
if (s.points[i] > 3) {  
score -= (s.points[i] - 3) * 3.8;  
}  
}  
let highestOccupied = 0;  
for (let i = 6; i >= 1; i--) {  
if (s.points[i] > 0) { highestOccupied = i; break; }  
}  
for (let i = 1; i < highestOccupied; i++) {  
if (s.points[i] === 0) score -= 2.2;  
}  
return score;  
}  
// 2. コンタクトフェーズ  
score += pipDiff * 1.35;  
score += s.points[0] * 20;  
let homeWalls = 0;  
for (let i = 1; i <= 6; i++) {  
if (s.points[i] >= 2) homeWalls++;  
}  
score += s.cpuBar * (28 + homeWalls * 7.5);  
score -= s.points[25] * 38;  
const pointWeights = {  
5: 26, 4: 22, 7: 20, 3: 16, 6: 14, 8: 13,  
20: 17, 18: 15, 21: 14, 9: 9, 10: 8, 11: 7, 2: 8, 1: 4  
};  
let primeStreak = 0;  
let maxPrime = 0;  
for (let i = 1; i <= 24; i++) {  
const cnt = s.points[i];  
if (cnt >= 2) {  
primeStreak++;  
if (primeStreak > maxPrime) maxPrime = primeStreak;  
score += (pointWeights[i] || 6);  
if (cnt >= 5 && i !== 6 && i !== 13) {  
score -= (cnt - 4) * 3.2;  
}  
} else {  
primeStreak = 0;  
}  
}  
if (maxPrime >= 3) {  
score += Math.pow(maxPrime, 2.3) * 3.8;  
}  
let backMen = s.points[25];  
for (let i = 19; i <= 24; i++) {  
if (s.points[i] > 0) backMen += s.points[i];  
}  
if (backMen >= 3) {  
score -= (backMen - 2) * 11;  
} else if (backMen === 1) {  
score += 4;  
} else if (backMen === 0) {  
score += 9;  
}  
const blotRisk = computeExactBlotDanger(s, options.includeIndirect);  
score -= blotRisk;  
return score;  
}  
function deduplicateByFinalState(sequences) {  
const seenStates = new Set();  
const uniqueSeqs = [];  
for (const seq of sequences) {  
const stateSig = ⁠${seq.finalState.cpuBar}:${seq.finalState.cpuOff}:${seq.finalState.points.join(',')}⁠;  
if (!seenStates.has(stateSig)) {  
seenStates.add(stateSig);  
uniqueSeqs.push(seq);  
}  
}  
return uniqueSeqs;  
}  
function chooseBestSequence(state, dice, level = 4) {  
const rawSequences = generateLegalSequences(state, dice);  
if (rawSequences.length === 0) return null;  
const sequences = deduplicateByFinalState(rawSequences);  
if (sequences.length === 1) return sequences[0];  
if (level === 1) {  
const scored = sequences.map(seq => {  
const hits = seq.steps.filter(st => st.isHit).length;  
return { seq, val: Math.random() * 120 + hits * 10 };  
});  
scored.sort((a, b) => b.val - a.val);  
return scored[0].seq;  
}  
if (level === 2) {  
const scored = sequences.map(seq => {  
const base = evaluateBoardForSelf(seq.finalState, { includeIndirect: false }) * 0.55;  
const noise = (Math.random() - 0.5) * 58;  
return { seq, val: base + noise };  
});  
scored.sort((a, b) => b.val - a.val);  
return scored[0].seq;  
}  
if (level === 3) {  
const scored = sequences.map(seq => {  
const base = evaluateBoardForSelf(seq.finalState, { includeIndirect: true });  
const noise = (Math.random() - 0.5) * 16;  
return { seq, val: base + noise };  
});  
scored.sort((a, b) => b.val - a.val);  
return scored[0].seq;  
}  
let bestSeq = sequences[0];  
let bestScore = -Infinity;  
for (const seq of sequences) {  
const val = evaluateBoardForSelf(seq.finalState, { includeIndirect: true });  
if (val > bestScore) {  
bestScore = val;  
bestSeq = seq;  
}  
}  
return bestSeq;  
}  
function estimateCpuWinProb() {  
const cpuPersp = flipState(game.state);  
const pips = calculatePips(cpuPersp);  
let maxCpu = cpuPersp.points[25] > 0 ? 25 : 0;  
if (maxCpu === 0) {  
for (let i = 24; i >= 1; i--) {  
if (cpuPersp.points[i] > 0) { maxCpu = i; break; }  
}  
}  
let minPlr = cpuPersp.cpuBar > 0 ? 0 : 25;  
if (minPlr === 25) {  
for (let i = 1; i <= 24; i++) {  
if (cpuPersp.points[i] < 0) { minPlr = i; break; }  
}  
}  
if (maxCpu <= minPlr && pips.playerPip > 0) {  
const lead = pips.cpuPip - pips.playerPip;  
const stdDev = Math.sqrt(Math.max(12, pips.playerPip)) * 1.45;  
const z = (lead + 2.5) / stdDev;  
const prob = 1 / (1 + Math.exp(-1.7 * z));  
return Math.max(0.03, Math.min(0.97, prob));  
}  
const rawEval = evaluateBoardForSelf(cpuPersp, { includeIndirect: true });  
const prob = 1 / (1 + Math.exp(-rawEval / 40));  
return Math.max(0.04, Math.min(0.96, prob));  
}  
function shouldCpuDouble() {  
if (!canCpuDouble()) return false;  
if (game.cpuLevel === 1) return false;  
const cpuAway = game.matchTarget - game.matchScore.cpu;  
const playerAway = game.matchTarget - game.matchScore.player;  
if (playerAway === 1 && cpuAway > 1 && game.cubeValue === 1) {  
return true;  
}  
const winProb = estimateCpuWinProb();  
if (game.cpuLevel === 2) {  
return winProb >= 0.72 && winProb <= 0.87;  
}  
const upperCap = cpuAway <= game.cubeValue * 2 ? 0.94 : 0.83;  
return winProb >= 0.67 && winProb <= upperCap;  
}  
function shouldCpuTakeDouble() {  
const cpuWinProb = estimateCpuWinProb();  
const playerAway = game.matchTarget - game.matchScore.player;  
if (game.matchTarget - game.matchScore.cpu === 1 && playerAway > 1) {  
return cpuWinProb >= 0.52;  
}  
const threshold = game.cpuLevel === 1 ? 0.18 : game.cpuLevel === 2 ? 0.22 : 0.255;  
return cpuWinProb >= threshold;  
}  
// ============================================================================  
// 4-B. 【世界最高クラスヒント専用】精密バランス型ハイブリッド解析エンジン  
//      （序盤構造重視・ルースヒット罠回避・リターンヒット二重損失・選択的3-ply・CRNロールアウト）  
// ============================================================================  
function getStateSignature(s) {  
return ⁠${s.cpuBar}:${s.cpuOff}:${s.points.join(',')}⁠;  
}  
function isInitialBoardState(s) {  
if (s.cpuBar !== 0 || s.cpuOff !== 0) return false;  
const init = createInitialState();  
for (let i = 0; i < 26; i++) {  
if (s.points[i] !== init.points[i]) return false;  
}  
return true;  
}  
// 現代バックギャモン理論に基づく初手オープニング定石ブック（全21通り）  
const OPENING_BOOK_MOVES = {  
'3-1': [{ from: 8, to: 5 }, { from: 6, to: 5 }],  
'4-2': [{ from: 8, to: 4 }, { from: 6, to: 4 }],  
'5-3': [{ from: 8, to: 3 }, { from: 6, to: 3 }],  
'6-1': [{ from: 13, to: 7 }, { from: 8, to: 7 }],  
'6-5': [{ from: 24, to: 18 }, { from: 18, to: 13 }],  
'6-4': [{ from: 24, to: 18 }, { from: 13, to: 9 }],  
'6-3': [{ from: 24, to: 18 }, { from: 13, to: 10 }],  
'6-2': [{ from: 24, to: 18 }, { from: 13, to: 11 }],  
'5-4': [{ from: 24, to: 20 }, { from: 13, to: 8 }],  
'5-2': [{ from: 24, to: 22 }, { from: 13, to: 8 }],  
'5-1': [{ from: 24, to: 23 }, { from: 13, to: 8 }],  
'4-3': [{ from: 13, to: 10 }, { from: 13, to: 9 }],  
'4-1': [{ from: 24, to: 23 }, { from: 13, to: 9 }],  
'3-2': [{ from: 24, to: 21 }, { from: 13, to: 11 }],  
'2-1': [{ from: 13, to: 11 }, { from: 6, to: 5 }],  
'6-6': [{ from: 24, to: 18 }, { from: 24, to: 18 }, { from: 13, to: 7 }, { from: 13, to: 7 }],  
'5-5': [{ from: 13, to: 8 }, { from: 13, to: 8 }, { from: 8, to: 3 }, { from: 8, to: 3 }],  
'4-4': [{ from: 24, to: 20 }, { from: 24, to: 20 }, { from: 13, to: 9 }, { from: 13, to: 9 }],  
'3-3': [{ from: 8, to: 5 }, { from: 8, to: 5 }, { from: 6, to: 3 }, { from: 6, to: 3 }],  
'2-2': [{ from: 13, to: 11 }, { from: 13, to: 11 }, { from: 6, to: 4 }, { from: 6, to: 4 }],  
'1-1': [{ from: 8, to: 7 }, { from: 8, to: 7 }, { from: 6, to: 5 }, { from: 6, to: 5 }]  
};  
function lookupOpeningBookSequence(state, unusedDice, candidateSequences) {  
if (game.moveHistory.length !== 0 || !isInitialBoardState(state)) return null;  
if (unusedDice.length !== 2 && unusedDice.length !== 4) return null;  
const dHigh = Math.max(...unusedDice);  
const dLow = Math.min(...unusedDice);  
const key = ⁠${dHigh}-${dLow}⁠;  
const bookSteps = OPENING_BOOK_MOVES[key];  
if (!bookSteps) return null;  
let targetState = cloneState(state);  
for (const st of bookSteps) {  
targetState = applyStep(targetState, { from: st.from, to: st.to, die: st.from - st.to, isHit: false });  
}  
const targetSig = getStateSignature(targetState);  
for (const seq of candidateSequences) {  
if (getStateSignature(seq.finalState) === targetSig) {  
return seq;  
}  
}  
return null;  
}  
/  
* ヒント専用：リターンヒット（反撃二重損失）＆被弾リスク精密計算  
*/  
function computeGrandmasterBlotAndReturnRisk(s, minOpp) {  
const blots = [];  
for (let pt = 1; pt <= 24; pt++) {  
// すれ違い後の安全なブロット（pt <= minOpp かつ oppBar === 0）はリスクゼロ  
if (s.points[pt] === 1 && (s.cpuBar > 0 || pt > minOpp)) {  
blots.push(pt);  
}  
}  
if (blots.length === 0) return 0;  
let oppHomeWalls = 0;  
for (let j = 19; j <= 24; j++) {  
if (s.points[j] <= -2) oppHomeWalls++;  
}  
const trapMultiplier = 1.0 + oppHomeWalls * 0.28;  
const oppBar = s.cpuBar;  
const oppCheckers = [];  
if (oppBar === 0) {  
for (let p = 1; p <= 23; p++) {  
if (s.points[p] < 0) oppCheckers.push(p);  
}  
}  
let weightedRiskSum = 0;  
for (let r = 0; r < UNIQUE_DICE_ROLLS.length; r++) {  
const { d1, d2, weight } = UNIQUE_DICE_ROLLS[r];  
let maxHitValueThisRoll = 0;  
for (let b = 0; b < blots.length; b++) {  
const targetPt = blots[b];  
let canHitTarget = false;  
let isReturnHitFromBar = false;  
if (oppBar > 0) {  
const enter1 = d1;  
const enter2 = d2;  
const canEnter1 = s.points[enter1] <= 1;  
const canEnter2 = s.points[enter2] <= 1;  
if (targetPt === enter1 && canEnter1) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
} else if (targetPt === enter2 && canEnter2) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
} else if (oppBar === 1) {  
if (canEnter1 && enter1 + d2 === targetPt) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
} else if (canEnter2 && enter2 + d1 === targetPt) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
} else if (d1 === d2 && canEnter1) {  
if (enter1 + d1 === targetPt && s.points[enter1 + d1] <= 1) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
} else if (enter1 + d1 * 2 === targetPt && s.points[enter1 + d1] <= 1) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
} else if (enter1 + d1 * 3 === targetPt && s.points[enter1 + d1] <= 1 && s.points[enter1 + d1 * 2] <= 1) {  
canHitTarget = true;  
isReturnHitFromBar = true;  
}  
}  
}  
} else {  
for (let k = 0; k < oppCheckers.length; k++) {  
const op = oppCheckers[k];  
if (op >= targetPt) break;  
const dist = targetPt - op;  
if (dist === d1 || dist === d2) {  
canHitTarget = true;  
break;  
}  
if (dist === d1 + d2) {  
if (s.points[op + d1] <= 1 || s.points[op + d2] <= 1) {  
canHitTarget = true;  
break;  
}  
} else if (d1 === d2 && dist <= d1 * 4 && dist % d1 === 0) {  
const stepsNeeded = dist / d1;  
let blocked = false;  
for (let st = 1; st < stepsNeeded; st++) {  
if (s.points[op + d1 * st] >= 2) {  
blocked = true;  
break;  
}  
}  
if (!blocked) {  
canHitTarget = true;  
break;  
}  
}  
}  
}  
if (canHitTarget) {  
const pipLoss = 25 - targetPt;  
// 自陣インナー（特に5pt/4pt/3pt）での被弾は「自分が25ptへ戻される損失＋相手が絶好のアンカーを得る二重損失」  
const zoneWeight = targetPt <= 6 ? 1.85 : targetPt <= 12 ? 1.35 : 0.95;  
// バーからのリターンヒットは相手が生還＋反撃のダブルテンポを得るため追加ペナルティ  
const returnHitBonus = isReturnHitFromBar ? 18.0 : 0.0;  
const val = (16 + pipLoss * 0.95 + returnHitBonus) * zoneWeight;  
if (val > maxHitValueThisRoll) {  
maxHitValueThisRoll = val;  
}  
}  
}  
weightedRiskSum += maxHitValueThisRoll * weight;  
}  
// 複数のブロット（ダブル・トリプルブロット）を同時に晒す構造的脆弱性ペナルティ  
const multiBlotPenalty = blots.length >= 2 ? Math.pow(blots.length - 1, 1.65) * 9.5 : 0;  
return (weightedRiskSum / 36) * trapMultiplier + multiBlotPenalty;  
}  
/  
* Keith Count（キースカウント）による終盤実効ピップ計算  
*/  
function computeKeithCounts(s) {  
let selfBase = s.points[25] * 25;  
let oppBase = s.cpuBar * 25;  
for (let i = 1; i <= 24; i++) {  
if (s.points[i] > 0) selfBase += s.points[i] * i;  
else if (s.points[i] < 0) oppBase += (-s.points[i]) * (25 - i);  
}  
let selfPenalty = 0;  
if (s.points[1] > 2) selfPenalty += (s.points[1] - 2) * 2;  
if (s.points[2] > 2) selfPenalty += (s.points[2] - 2) * 1;  
if (s.points[3] > 3) selfPenalty += (s.points[3] - 3) * 1;  
if (s.points[4] === 0) selfPenalty += 1;  
if (s.points[5] === 0) selfPenalty += 1;  
if (s.points[6] === 0) selfPenalty += 1;  
let oppPenalty = 0;  
const o1 = -s.points[24];  
const o2 = -s.points[23];  
const o3 = -s.points[22];  
if (o1 > 2) oppPenalty += (o1 - 2) * 2;  
if (o2 > 2) oppPenalty += (o2 - 2) * 1;  
if (o3 > 3) oppPenalty += (o3 - 3) * 1;  
if (s.points[21] >= 0) oppPenalty += 1;  
if (s.points[20] >= 0) oppPenalty += 1;  
if (s.points[19] >= 0) oppPenalty += 1;  
return {  
selfKeith: selfBase + selfPenalty,  
oppKeith: oppBase + oppPenalty  
};  
}  
/  
* ヒント専用・最高精度静的盤面評価関数  
* - ルースヒットの過大評価を是正し、構造的ポイントメイク・序盤展開・リターンヒット損失を厳密評価  
*/  
function evaluateBoardForGrandmaster(s) {  
if (s.points[0] === 15) {  
if (s.cpuOff > 0) return 100000;  
let oppTrapped = s.cpuBar > 0;  
if (!oppTrapped) {  
for (let i = 1; i <= 6; i++) {  
if (s.points[i] < 0) { oppTrapped = true; break; }  
}  
}  
return oppTrapped ? 160000 : 135000;  
}  
let score = 0;  
let maxSelf = s.points[25] > 0 ? 25 : 0;  
if (maxSelf === 0) {  
for (let i = 24; i >= 1; i--) {  
if (s.points[i] > 0) { maxSelf = i; break; }  
}  
}  
let minOpp = s.cpuBar > 0 ? 0 : 25;  
if (minOpp === 25) {  
for (let i = 1; i <= 24; i++) {  
if (s.points[i] < 0) { minOpp = i; break; }  
}  
}  
const hasContact = maxSelf > minOpp;  
// 1. レースフェーズ（Keith Count + ベアオフ効率最適化）  
if (!hasContact) {  
const kc = computeKeithCounts(s);  
score += (kc.oppKeith - kc.selfKeith) * 2.85;  
score += (s.points[0] - s.cpuOff) * 28;  
for (let i = 7; i <= 24; i++) {  
if (s.points[i] > 0) {  
score -= s.points[i] * (i * 0.95 + 7);  
}  
}  
let highestOccupied = 0;  
for (let i = 6; i >= 1; i--) {  
if (s.points[i] > 0) { highestOccupied = i; break; }  
}  
for (let i = 1; i <= 6; i++) {  
if (s.points[i] > 3) {  
score -= (s.points[i] - 3) * 4.2;  
}  
if (i < highestOccupied && s.points[i] === 0) {  
score -= 2.6;  
}  
}  
return score;  
}  
// 2. コンタクトフェーズ（構造的ポイント価値・ヒット適正化・リターンヒット防御）  
const pips = calculatePips(s);  
const isEarlyGame = (pips.playerPip + pips.cpuPip) >= 295 && s.points[0] === 0 && s.cpuOff === 0;  
// 序盤はピップ差（単発ヒットでの見かけ上のピップ利得）よりボード構造を重視する  
const pipWeight = isEarlyGame ? 0.95 : 1.32;  
score += (pips.cpuPip - pips.playerPip) * pipWeight;  
score += (s.points[0] - s.cpuOff) * 22;  
let homeWalls = 0;  
for (let i = 1; i <= 6; i++) {  
if (s.points[i] >= 2) homeWalls++;  
}  
let oppHomeWalls = 0;  
for (let i = 19; i <= 24; i++) {  
if (s.points[i] <= -2) oppHomeWalls++;  
}  
// 【重要改善】バー閉じ込め価値を「自陣ホームボードの壁の数（homeWalls）」に連動させる  
// 壁が1つしかない序盤はバー送りの価値を抑え、壁が3～4個ある中盤では高く評価する  
const barCaptureValue = 13 + Math.pow(homeWalls, 1.45) * 6.5;  
score += s.cpuBar * barCaptureValue;  
score -= s.points[25] * (36 + oppHomeWalls * 7.5);  
// 構造的ポイント（壁）価値：5pt / 4pt / 7pt / 3pt のゴールデンポイント構築を最優先  
const pointWeights = {  
5: 36, 4: 31, 7: 27, 3: 23, 6: 18, 8: 16,  
20: 25, 18: 21, 21: 20, 9: 11, 10: 10, 22: 12, 2: 9, 11: 8, 1: 4  
};  
let primeStreak = 0;  
let maxPrime = 0;  
let bestPrimeStart = 0;  
for (let i = 1; i <= 24; i++) {  
const cnt = s.points[i];  
if (cnt >= 2) {  
primeStreak++;  
if (primeStreak >= maxPrime) {  
maxPrime = primeStreak;  
bestPrimeStart = i - primeStreak + 1;  
}  
score += (pointWeights[i] || 6);  
// 1ポイントへの過度な積み上げ（Candlestick）ペナルティ  
if (cnt >= 5 && i !== 6 && i !== 13) {  
score -= (cnt - 4) * 3.8;  
} else if (cnt >= 6 && (i === 6 || i === 13)) {  
score -= (cnt - 5) * 2.5;  
}  
} else {  
primeStreak = 0;  
}  
}  
if (maxPrime >= 3) {  
score += Math.pow(maxPrime, 2.35) * 4.5;  
let trappedOpp = s.cpuBar;  
for (let i = 1; i < bestPrimeStart; i++) {  
if (s.points[i] < 0) trappedOpp += (-s.points[i]);  
}  
score += trappedOpp * maxPrime * 3.8;  
}  
// 序盤～中盤の最重要拠点（13ptミッドポイント維持・1ptデッドチェッカー抑制）  
if (s.points[13] === 1) {  
score -= 16; // 13ptを1枚にして裸で晒す悪手を防止  
} else if (s.points[13] === 0 && isEarlyGame) {  
score -= 12; // 序盤に13ptを完全に放棄する手を抑制  
}  
if (s.points[1] === 1 && isEarlyGame) {  
score -= 14; // 序盤に1ptで裸叩きして死にコマを作る手を抑制  
}  
// 敵陣アンカー＆バックマン（24ptの2枚）展開バランス  
let anchors = 0;  
for (let i = 19; i <= 24; i++) {  
if (s.points[i] >= 2) anchors++;  
}  
if (anchors >= 1) score += 12;  
let backMen = s.points[25];  
for (let i = 19; i <= 24; i++) {  
if (s.points[i] > 0) backMen += s.points[i];  
}  
if (backMen >= 3) {  
score -= (backMen - 2) * 13;  
} else if (backMen === 0) {  
score += 11;  
}  
// 序盤に24ptの2枚が固まったまま動かず、相手が壁を作り始めている場合の停滞ペナルティ  
if (s.points[24] === 2 && isEarlyGame && oppHomeWalls >= 2) {  
score -= 8;  
}  
// 建設的ビルダー（Builders / ポイントメイク柔軟性）評価  
const keyTargets = [5, 4, 7, 3, 20, 18];  
for (let t = 0; t < keyTargets.length; t++) {  
const target = keyTargets[t];  
if (s.points[target] === 0 || s.points[target] === 1) {  
let coverSources = 0;  
for (let d = 1; d <= 6; d++) {  
const src = target + d;  
if (src <= 24 && (s.points[src] === 1 || s.points[src] >= 3)) {  
coverSources++;  
}  
}  
if (coverSources >= 2) {  
score += coverSources * 1.8;  
}  
}  
}  
// リターンヒット二重損失を含む精密ブロットリスク減点  
score -= computeGrandmasterBlotAndReturnRisk(s, minOpp);  
return score;  
}  
/  
* 探索用の高速ユニーク最終盤面展開（途中状態の同一盤面メモ化）  
*/  
function generateUniqueFinalStatesFast(initialState, dice) {  
if (!dice || dice.length === 0) return [];  
const isDoubles = dice.length === 4 || (dice.length > 1 && dice.every(v => v === dice[0]));  
const orders = isDoubles || dice.length === 1  
? [dice.slice()]  
: [[dice[0], dice[1]], [dice[1], dice[0]]];  
let maxLen = 0;  
const resultsByLen = [[], [], [], [], []];  
for (let oIdx = 0; oIdx < orders.length; oIdx++) {  
const order = orders[oIdx];  
const visited = new Set();  
function dfs(state, idx) {  
const sig = ⁠${idx}|${getStateSignature(state)}⁠;  
if (visited.has(sig)) return;  
visited.add(sig);  
if (idx >= order.length) {  
if (idx >= maxLen) {  
maxLen = idx;  
resultsByLen[idx].push({ finalState: state, firstDie: null });  
}  
return;  
}  
const die = order[idx];  
const steps = getSingleStepMoves(state, die);  
if (steps.length === 0) {  
if (idx >= maxLen) {  
maxLen = idx;  
resultsByLen[idx].push({ finalState: state, firstDie: null });  
}  
return;  
}  
for (let i = 0; i < steps.length; i++) {  
const nextState = applyStep(state, steps[i]);  
if (idx === 0 && !isDoubles && dice.length === 2) {  
const beforeCount = resultsByLen[1].length;  
dfs(nextState, idx + 1);  
for (let k = beforeCount; k < resultsByLen[1].length; k++) {  
if (resultsByLen[1][k].firstDie === null) {  
resultsByLen[1][k].firstDie = die;  
}  
}  
} else {  
dfs(nextState, idx + 1);  
}  
}  
}  
dfs(initialState, 0);  
}  
if (maxLen === 0) return [];  
let valid = resultsByLen[maxLen];  
if (!isDoubles && dice.length === 2 && maxLen === 1) {  
const highDie = Math.max(dice[0], dice[1]);  
const highMoves = valid.filter(item => item.firstDie === highDie);  
if (highMoves.length > 0) {  
valid = highMoves;  
}  
}  
const seen = new Set();  
const uniqueStates = [];  
for (let i = 0; i < valid.length; i++) {  
const s = valid[i].finalState;  
const sig = getStateSignature(s);  
if (!seen.has(sig)) {  
seen.add(sig);  
uniqueStates.push(s);  
}  
}  
return uniqueStates;  
}  
/  
* ポイントマッチ用・動的マッチ勝率（MWC: Match Winning Chances）算出  
*/  
function getMatchWinningChance(playerAway, cpuAway) {  
if (playerAway <= 0) return 1.0;  
if (cpuAway <= 0) return 0.0;  
if (playerAway === 1 && cpuAway === 1) return 0.5;  
const diff = cpuAway - playerAway;  
const denom = Math.sqrt(playerAway + cpuAway);  
return 1 / (1 + Math.exp(-0.88 * (diff / denom)));  
}  
/  
* 共通乱数（CRN）ロールアウト内の高速盤面評価関数（本評価関数と整合・ヒット過大評価防止）  
*/  
function evaluateFastPlayoutState(s) {  
if (s.points[0] === 15) return 99999;  
let homeWalls = 0;  
for (let i = 1; i <= 6; i++) {  
if (s.points[i] >= 2) homeWalls++;  
}  
const barVal = 14 + homeWalls * 5.5;  
let score = (s.points[0] - s.cpuOff) * 24 + s.cpuBar * barVal - s.points[25] * 38;  
let selfPip = s.points[25] * 25;  
let oppPip = s.cpuBar * 25;  
let maxSelf = s.points[25] > 0 ? 25 : 0;  
let minOpp = s.cpuBar > 0 ? 0 : 25;  
let prime = 0;  
let blotSum = 0;  
for (let i = 1; i <= 24; i++) {  
const v = s.points[i];  
if (v > 0) {  
selfPip += v * i;  
if (i > maxSelf) maxSelf = i;  
if (v >= 2) {  
prime++;  
score += (i <= 7 ? 20 : 10) + prime * 3.5;  
} else {  
prime = 0;  
if (s.cpuBar > 0 || i > minOpp) {  
blotSum += (i <= 6 ? 15 : i <= 12 ? 11 : 6);  
}  
}  
} else if (v < 0) {  
oppPip += (-v) * (25 - i);  
if (i < minOpp) minOpp = i;  
prime = 0;  
} else {  
prime = 0;  
}  
}  
if (maxSelf > minOpp) {  
score -= blotSum;  
score += (oppPip - selfPip) * 1.25;  
} else {  
score += (oppPip - selfPip) * 2.35;  
}  
return score;  
}  
/  
* 共通乱数（CRN）を用いた高速1ゲーム・プレイアウト（無限ループ防止ガード付き）  
*/  
function runSingleCrnPlayout(startStateAfterPlayerMove, diceStream) {  
let cur = cloneState(startStateAfterPlayerMove);  
if (cur.points[0] === 15) {  
if (cur.cpuOff > 0) return 1;  
let trapped = cur.cpuBar > 0;  
for (let i = 1; i <= 6 && !trapped; i++) {  
if (cur.points[i] < 0) trapped = true;  
}  
return trapped ? 3 : 2;  
}  
let isPlayerTurn = false;  
const MAX_TURNS = 130;  
for (let turn = 0; turn < MAX_TURNS; turn++) {  
const rollIdx = (turn * 2) % diceStream.length;  
const d1 = diceStream[rollIdx];  
const d2 = diceStream[rollIdx + 1];  
const dice = d1 === d2 ? [d1, d1, d1, d1] : [d1, d2];  
const persp = isPlayerTurn ? cur : flipState(cur);  
const nextStates = generateUniqueFinalStatesFast(persp, dice);  
if (nextStates.length > 0) {  
let bestNext = nextStates[0];  
let bestVal = -Infinity;  
for (let i = 0; i < nextStates.length; i++) {  
const val = evaluateFastPlayoutState(nextStates[i]);  
if (val > bestVal) {  
bestVal = val;  
bestNext = nextStates[i];  
}  
}  
cur = isPlayerTurn ? bestNext : flipState(bestNext);  
}  
if (cur.points[0] === 15) {  
if (cur.cpuOff > 0) return 1;  
let trapped = cur.cpuBar > 0;  
for (let i = 1; i <= 6 && !trapped; i++) {  
if (cur.points[i] < 0) trapped = true;  
}  
return trapped ? 3 : 2;  
}  
if (cur.cpuOff === 15) {  
if (cur.points[0] > 0) return -1;  
let trapped = cur.points[25] > 0;  
for (let i = 19; i <= 24 && !trapped; i++) {  
if (cur.points[i] > 0) trapped = true;  
}  
return trapped ? -3 : -2;  
}  
isPlayerTurn = !isPlayerTurn;  
}  
const evalDiff = evaluateBoardForGrandmaster(cur);  
return Math.max(-1.5, Math.min(1.5, evalDiff / 80));  
}  
function yieldToUI() {  
return new Promise(resolve => setTimeout(resolve, 0));  
}  
/  
* 世界最高クラスハイブリッドヒント解析エンジン（非同期タイムスライス・最大4.25秒）  
*/  
async function computeWorldClassHintSequence(currentState, unusedDice, matchingSequences, reqId) {  
const uniqueSeqs = deduplicateByFinalState(matchingSequences);  
if (uniqueSeqs.length === 0) return null;  
if (uniqueSeqs.length === 1) return uniqueSeqs[0];  
// 1. 初手オープニング定石ブック判定（0ms即決）  
const bookSeq = lookupOpeningBookSequence(currentState, unusedDice, uniqueSeqs);  
if (bookSeq) return bookSeq;  
const startTime = performance.now();  
const TIME_BUDGET_MS = 4250;  
let sliceStart = performance.now();  
// 1-ply精密評価で事前に候補をソート  
const orderedSeqs = uniqueSeqs  
.map(seq => ({ seq, staticEval: evaluateBoardForGrandmaster(seq.finalState) }))  
.sort((a, b) => b.staticEval - a.staticEval)  
.map(item => item.seq);  
// 2. 第2段階：全候補フル 2-ply 期待値探索（全36通り展開）  
const candidates = [];  
for (let c = 0; c < orderedSeqs.length; c++) {  
if (reqId !== game.hintRequestId) return null;  
if (c >= 2 && performance.now() - startTime >= TIME_BUDGET_MS * 0.62) break;  
const candState = orderedSeqs[c].finalState;  
if (candState.points[0] === 15) {  
return orderedSeqs[c];  
}  
const oppState = flipState(candState);  
let weightedSum = 0;  
const oppReplies = [];  
for (let r = 0; r < UNIQUE_DICE_ROLLS.length; r++) {  
const { d1, d2, weight } = UNIQUE_DICE_ROLLS[r];  
const oppDice = d1 === d2 ? [d1, d1, d1, d1] : [d1, d2];  
const oppNextStates = generateUniqueFinalStatesFast(oppState, oppDice);  
let maxOppScore = -Infinity;  
let bestOppNext = oppState;  
if (oppNextStates.length === 0) {  
maxOppScore = evaluateBoardForGrandmaster(oppState);  
} else {  
for (let j = 0; j < oppNextStates.length; j++) {  
const sVal = evaluateBoardForGrandmaster(oppNextStates[j]);  
if (sVal > maxOppScore) {  
maxOppScore = sVal;  
bestOppNext = oppNextStates[j];  
}  
}  
}  
weightedSum += (-maxOppScore) * weight;  
oppReplies.push({  
weight,  
oppScore: maxOppScore,  
afterOppState: flipState(bestOppNext)  
});  
if (performance.now() - sliceStart >= 14) {  
await yieldToUI();  
sliceStart = performance.now();  
if (reqId !== game.hintRequestId || game.phase !== PHASE.HINT_ANALYZING) return null;  
}  
}  
candidates.push({  
seq: orderedSeqs[c],  
score2Ply: weightedSum / 36,  
score3Ply: null,  
oppReplies,  
rolloutMwcSum: 0,  
rolloutTrials: 0  
});  
}  
candidates.sort((a, b) => b.score2Ply - a.score2Ply);  
// 3. 第3段階：上位候補（最大4候補）に対する危険分岐優先・選択的 3-ply 先読み  
const topK = candidates.slice(0, Math.min(4, candidates.length));  
const nonDoubleRolls = UNIQUE_DICE_ROLLS.filter(r => r.d1 !== r.d2);  
for (let k = 0; k < topK.length; k++) {  
if (performance.now() - startTime >= TIME_BUDGET_MS * 0.78) break;  
const cand = topK[k];  
let sum3Ply = 0;  
let totalW = 0;  
// 相手にとって有利（自分にとって危険）な応手分岐を優先して最大14通り展開  
const sortedReplies = cand.oppReplies  
.slice()  
.sort((a, b) => b.oppScore - a.oppScore)  
.slice(0, 14);  
for (let r = 0; r < sortedReplies.length; r++) {  
if (performance.now() - startTime >= TIME_BUDGET_MS * 0.78) break;  
const reply = sortedReplies[r];  
const sAfterOpp = reply.afterOppState;  
let myExpected = 0;  
for (let mr = 0; mr < nonDoubleRolls.length; mr++) {  
const { d1, d2 } = nonDoubleRolls[mr];  
const myNextStates = generateUniqueFinalStatesFast(sAfterOpp, [d1, d2]);  
let bestMyVal = -Infinity;  
if (myNextStates.length === 0) {  
bestMyVal = evaluateBoardForGrandmaster(sAfterOpp);  
} else {  
for (let m = 0; m < myNextStates.length; m++) {  
const v = evaluateBoardForGrandmaster(myNextStates[m]);  
if (v > bestMyVal) bestMyVal = v;  
}  
}  
myExpected += bestMyVal;  
}  
sum3Ply += (myExpected / nonDoubleRolls.length) * reply.weight;  
totalW += reply.weight;  
if (performance.now() - sliceStart >= 14) {  
await yieldToUI();  
sliceStart = performance.now();  
if (reqId !== game.hintRequestId || game.phase !== PHASE.HINT_ANALYZING) return null;  
}  
}  
if (totalW > 0) {  
cand.score3Ply = (cand.score2Ply * 0.45) + ((sum3Ply / totalW) * 0.55);  
} else {  
cand.score3Ply = cand.score2Ply;  
}  
}  
topK.sort((a, b) => (b.score3Ply ?? b.score2Ply) - (a.score3Ply ?? a.score2Ply));  
// 4. 第4段階：共通乱数（CRN）モンテカルロ・ロールアウト（残り時間フル活用）  
const rolloutCandidates = topK.slice(0, Math.min(3, topK.length));  
const isMatchPlay = game.matchTarget > 1;  
const pAway = game.matchTarget - game.matchScore.player;  
const cAway = game.matchTarget - game.matchScore.cpu;  
const cube = game.cubeValue;  
while (performance.now() - startTime < TIME_BUDGET_MS) {  
if (reqId !== game.hintRequestId || game.phase !== PHASE.HINT_ANALYZING) return null;  
const diceStream = new Uint8Array(260);  
for (let i = 0; i < 260; i++) {  
diceStream[i] = Math.floor(Math.random() * 6) + 1;  
}  
for (let k = 0; k < rolloutCandidates.length; k++) {  
const cand = rolloutCandidates[k];  
const outcome = runSingleCrnPlayout(cand.seq.finalState, diceStream);  
let utility = outcome;  
if (isMatchPlay) {  
const pts = Math.round(Math.abs(outcome)) * cube;  
if (outcome > 0) {  
utility = getMatchWinningChance(pAway - pts, cAway);  
} else if (outcome < 0) {  
utility = getMatchWinningChance(pAway, cAway - pts);  
} else {  
utility = getMatchWinningChance(pAway, cAway);  
}  
}  
cand.rolloutMwcSum += utility;  
cand.rolloutTrials += 1;  
}  
if (performance.now() - sliceStart >= 14) {  
await yieldToUI();  
sliceStart = performance.now();  
if (reqId !== game.hintRequestId || game.phase !== PHASE.HINT_ANALYZING) return null;  
}  
}  
// 5. 最終順位決定（3-ply評価 + CRNロールアウト期待値の統合）  
if (rolloutCandidates[0].rolloutTrials >= 4) {  
const baseEval = rolloutCandidates[0].score3Ply ?? rolloutCandidates[0].score2Ply;  
rolloutCandidates.sort((a, b) => {  
const avgA = a.rolloutMwcSum / a.rolloutTrials;  
const avgB = b.rolloutMwcSum / b.rolloutTrials;  
const evalDiffA = ((a.score3Ply ?? a.score2Ply) - baseEval) * 0.0025;  
const evalDiffB = ((b.score3Ply ?? b.score2Ply) - baseEval) * 0.0025;  
return (avgB + evalDiffB) - (avgA + evalDiffA);  
});  
}  
return rolloutCandidates[0].seq;  
}  
// ============================================================================  
// 5. ゲーム状態管理（シングル & ポイントマッチ・クラフォード対応）  
// ============================================================================  
const PHASE = {  
TITLE: 'TITLE',  
OPENING_IDLE: 'OPENING_IDLE',  
OPENING_ROLLING: 'OPENING_ROLLING',  
OPENING_DRAW: 'OPENING_DRAW',  
PLAYER_ROLL_WAIT: 'PLAYER_ROLL_WAIT',  
ROLLING: 'ROLLING',  
PLAYER_MOVE: 'PLAYER_MOVE',  
HINT_ANALYZING: 'HINT_ANALYZING',  
CPU_THINK: 'CPU_THINK',  
DOUBLE_OFFERED: 'DOUBLE_OFFERED',  
GAME_OVER: 'GAME_OVER'  
};  
const game = {  
phase: PHASE.TITLE,  
cpuLevel: 2,  
matchTarget: 1,  
matchScore: { player: 0, cpu: 0 },  
crawfordUsed: false,  
isCrawfordGame: false,  
cubeValue: 1,  
cubeOwner: 'center',  
state: createInitialState(),  
turnStartState: null,  
moveHistory: [],  
legalSequences: [],  
activeDice: [],  
selectedFrom: null,  
hintMove: null,  
hintQueue: [],  
hintRequestId: 0,  
cpuLastMoves: [],  
bannerText: '',  
bannerTimer: 0,  
confetti: [],  
lastResultShareText: ''  
};  
const elTitleScreen = document.getElementById('title-screen');  
const elMatchBadge = document.getElementById('match-badge');  
const elCpuPip = document.getElementById('cpu-pip');  
const elPlayerPip = document.getElementById('player-pip');  
const elTurnStatus = document.getElementById('turn-status');  
const elBtnDouble = document.getElementById('btn-double');  
const elBtnHint = document.getElementById('btn-hint');  
const elBtnUndo = document.getElementById('btn-undo');  
const elBtnAction = document.getElementById('btn-action');  
const elBtnResume = document.getElementById('btn-resume-game');  
const elRulesModal = document.getElementById('rules-modal');  
const elDoubleModal = document.getElementById('double-modal');  
const elResultModal = document.getElementById('result-modal');  
function canPlayerDouble() {  
if (game.matchTarget <= 1) return false;  
if (game.isCrawfordGame) return false;  
if (game.cubeValue >= 64) return false;  
if (game.cubeOwner !== 'center' && game.cubeOwner !== 'player') return false;  
if (game.matchTarget - game.matchScore.player <= game.cubeValue) return false;  
return true;  
}  
function canCpuDouble() {  
if (game.matchTarget <= 1) return false;  
if (game.isCrawfordGame) return false;  
if (game.cubeValue >= 64) return false;  
if (game.cubeOwner !== 'center' && game.cubeOwner !== 'cpu') return false;  
if (game.matchTarget - game.matchScore.cpu <= game.cubeValue) return false;  
return true;  
}  
// ============================================================================  
// 6. ドット絵 Canvas レンダリングエンジン (論理解像度 324 x 436・ゴール右側統一)  
// ============================================================================  
const LOGICAL_W = 324;  
const LOGICAL_H = 436;  
const canvas = document.getElementById('board-canvas');  
const ctx = canvas.getContext('2d');  
const boardContainer = document.getElementById('board-container');  
const L = {  
leftBoardX: 6,  
boardW: 132,  
barX: 138,  
barW: 26,  
rightBoardX: 164,  
dividerX: 296,  
rightTrayX: 298,  
trayW: 20,  
topY: 16,  
bottomY: 420,  
spikeW: 22,  
spikeH: 158  
};  
function getPointRect(pt) {  
if (pt === 25) {  
return { x: L.barX, y: 226, w: L.barW, h: 190, isTop: false };  
}  
if (pt === 0) {  
return { x: L.rightTrayX, y: 224, w: L.trayW, h: 196, isTop: false };  
}  
if (pt >= 13 && pt <= 18) {  
const idx = pt - 13;  
return {  
x: L.leftBoardX + idx * L.spikeW,  
y: L.topY,  
w: L.spikeW,  
h: L.spikeH,  
isTop: true  
};  
}  
if (pt >= 19 && pt <= 24) {  
const idx = pt - 19;  
return {  
x: L.rightBoardX + idx * L.spikeW,  
y: L.topY,  
w: L.spikeW,  
h: L.spikeH,  
isTop: true  
};  
}  
if (pt >= 7 && pt <= 12) {  
const idx = 12 - pt;  
return {  
x: L.leftBoardX + idx * L.spikeW,  
y: L.bottomY - L.spikeH,  
w: L.spikeW,  
h: L.spikeH,  
isTop: false  
};  
}  
const idx = 6 - pt;  
return {  
x: L.rightBoardX + idx * L.spikeW,  
y: L.bottomY - L.spikeH,  
w: L.spikeW,  
h: L.spikeH,  
isTop: false  
};  
}  
function resizeCanvas() {  
const rect = boardContainer.getBoundingClientRect();  
const availW = Math.max(200, rect.width - 6);  
const availH = Math.max(260, rect.height - 6);  
const scale = Math.min(availW / LOGICAL_W, availH / LOGICAL_H);  
const dispW = Math.floor(LOGICAL_W * scale);  
const dispH = Math.floor(LOGICAL_H * scale);  
canvas.style.width = ⁠${dispW}px⁠;  
canvas.style.height = ⁠${dispH}px⁠;  
const dpr = Math.min(window.devicePixelRatio || 1, 3);  
const renderScale = Math.max(1, Math.round(scale * dpr));  
canvas.width = LOGICAL_W * renderScale;  
canvas.height = LOGICAL_H * renderScale;  
ctx.setTransform(renderScale, 0, 0, renderScale, 0, 0);  
ctx.imageSmoothingEnabled = false;  
}  
function drawPixelSpike(x, y, w, h, isTop, isRed) {  
const mainCol = isRed ? '#c62828' : '#fbc02d';  
const hiCol = isRed ? '#e53935' : '#fdd835';  
const darkCol = isRed ? '#6e1414' : '#7a5208';  
const halfW = w / 2;  
for (let row = 0; row < h; row += 2) {  
const progress = row / h;  
const currHalf = Math.max(1, Math.round(halfW * (1 - progress)));  
const drawY = isTop ? y + row : y + h - row - 2;  
const leftX = Math.round(x + halfW - currHalf);  
const spanW = Math.min(w, currHalf * 2);  
ctx.fillStyle = darkCol;  
ctx.fillRect(leftX, drawY, spanW, 2);  
if (spanW > 2) {  
ctx.fillStyle = mainCol;  
ctx.fillRect(leftX + 1, drawY, spanW - 2, 2);  
ctx.fillStyle = hiCol;  
ctx.fillRect(leftX + 1, drawY, 1, 2);  
}  
}  
}  
function drawPixelChecker(cx, cy, isWhite, isHighlighted = false) {  
const r = 9;  
const x = Math.round(cx - r);  
const y = Math.round(cy - r);  
const rows = [  
[6, 7], [4, 11], [3, 13], [2, 15], [1, 17], [1, 17],  
[0, 19], [0, 19], [0, 19], [0, 19], [0, 19], [0, 19], [0, 19],  
[1, 17], [1, 17], [2, 15], [3, 13], [4, 11], [6, 7]  
];  
ctx.fillStyle = '#0b0d0c';  
for (let dy = 0; dy < 19; dy++) {  
ctx.fillRect(x + rows[dy][0], y + dy, rows[dy][1], 1);  
}  
ctx.fillStyle = isWhite ? '#f8f8f6' : '#202228';  
for (let dy = 1; dy < 18; dy++) {  
const w = Math.max(1, rows[dy][1] - 2);  
ctx.fillRect(x + rows[dy][0] + 1, y + dy, w, 1);  
}  
if (isWhite) {  
ctx.fillStyle = '#b4b9c2';  
ctx.fillRect(x + 4, y + 15, 11, 2);  
ctx.fillRect(x + 15, y + 6, 2, 9);  
ctx.fillStyle = '#ffffff';  
ctx.fillRect(x + 4, y + 2, 8, 2);  
ctx.fillRect(x + 2, y + 4, 2, 7);  
ctx.fillStyle = '#cfd4dc';  
ctx.fillRect(x + 5, y + 5, 9, 1);  
ctx.fillRect(x + 5, y + 13, 9, 1);  
} else {  
ctx.fillStyle = '#7e8899';  
ctx.fillRect(x + 4, y + 2, 8, 2);  
ctx.fillRect(x + 2, y + 4, 2, 7);  
ctx.fillStyle = '#121317';  
ctx.fillRect(x + 4, y + 15, 11, 2);  
ctx.fillStyle = '#474e59';  
ctx.fillRect(x + 5, y + 5, 9, 1);  
ctx.fillRect(x + 5, y + 13, 9, 1);  
}  
if (isHighlighted) {  
const blink = Math.floor(Date.now() / 180) % 2 === 0;  
ctx.strokeStyle = blink ? '#4ce8ff' : '#ffd24c';  
ctx.lineWidth = 2;  
ctx.strokeRect(x - 1, y - 1, 21, 21);  
}  
}  
function drawPixelDice(d) {  
ctx.save();  
const size = 24;  
const half = size / 2;  
ctx.translate(Math.round(d.x), Math.round(d.y));  
if (d.scale && d.scale !== 1) {  
ctx.scale(d.scale, d.scale);  
}  
ctx.globalAlpha = d.used ? 0.34 : 1.0;  
const x = -half;  
const y = -half;  
ctx.fillStyle = 'rgba(0, 0, 0, 0.48)';  
ctx.fillRect(x + 2, y + 3, size, size);  
ctx.fillStyle = '#090b0a';  
ctx.fillRect(x + 1, y, size - 2, size);  
ctx.fillRect(x, y + 1, size, size - 2);  
ctx.fillStyle = '#f8f8f4';  
ctx.fillRect(x + 2, y + 2, size - 4, size - 4);  
ctx.fillStyle = '#ffffff';  
ctx.fillRect(x + 2, y + 2, size - 4, 2);  
ctx.fillRect(x + 2, y + 2, 2, size - 4);  
ctx.fillStyle = '#c2c7d0';  
ctx.fillRect(x + 2, y + size - 4, size - 4, 2);  
ctx.fillRect(x + size - 4, y + 2, 2, size - 4);  
const pipCoords = {  
1: [[0, 0]],  
2: [[-5, -5], [5, 5]],  
3: [[-5, -5], [0, 0], [5, 5]],  
4: [[-5, -5], [5, -5], [-5, 5], [5, 5]],  
5: [[-5, -5], [5, -5], [0, 0], [-5, 5], [5, 5]],  
6: [[-5, -6], [5, -6], [-5, 0], [5, 0], [-5, 6], [5, 6]]  
};  
const pips = pipCoords[d.val] || pipCoords[1];  
for (const [px, py] of pips) {  
if (d.val === 1) {  
ctx.fillStyle = '#d92626';  
ctx.fillRect(px - 3, py - 3, 6, 6);  
} else {  
ctx.fillStyle = '#141618';  
ctx.fillRect(px - 2, py - 2, 4, 4);  
}  
}  
ctx.restore();  
}  
function drawDoublingCube() {  
if (game.matchTarget <= 1) return;  
const cx = L.barX + Math.floor(L.barW / 2);  
let cy = 218;  
if (game.cubeOwner === 'cpu') cy = 96;  
else if (game.cubeOwner === 'player') cy = 340;  
const size = 20;  
const x = cx - size / 2;  
const y = cy - size / 2;  
ctx.fillStyle = 'rgba(0,0,0,0.5)';  
ctx.fillRect(x + 2, y + 2, size, size);  
ctx.fillStyle = '#090b0a';  
ctx.fillRect(x, y, size, size);  
ctx.fillStyle = game.isCrawfordGame ? '#7a1c1c' : '#ffd24c';  
ctx.fillRect(x + 2, y + 2, size - 4, size - 4);  
ctx.fillStyle = game.isCrawfordGame ? '#ffd24c' : '#141618';  
ctx.font = 'bold 7px "Press Start 2P", monospace';  
ctx.textAlign = 'center';  
ctx.textBaseline = 'middle';  
const label = game.isCrawfordGame  
? 'CR'  
: game.cubeOwner === 'center'  
? '64'  
: String(game.cubeValue);  
ctx.fillText(label, cx, cy + 1);  
}  
function renderBoard() {  
ctx.clearRect(0, 0, LOGICAL_W, LOGICAL_H);  
// 1. 外枠（木目ピクセルフレーム：上下16px、左右6px）  
ctx.fillStyle = '#3b2110';  
ctx.fillRect(0, 0, LOGICAL_W, LOGICAL_H);  
ctx.fillStyle = '#7c4a27';  
ctx.fillRect(2, 2, LOGICAL_W - 4, 2);  
ctx.fillRect(2, 2, 2, LOGICAL_H - 4);  
ctx.fillStyle = '#1f1006';  
ctx.fillRect(2, LOGICAL_H - 4, LOGICAL_W - 4, 2);  
ctx.fillRect(LOGICAL_W - 4, 2, 2, LOGICAL_H - 4);  
// 2. 盤面背景（フェルトグリーン #1b5e20 & #144a18 ピクセルドットテクスチャ）  
ctx.fillStyle = '#1b5e20';  
ctx.fillRect(L.leftBoardX, L.topY, L.boardW, L.bottomY - L.topY);  
ctx.fillRect(L.rightBoardX, L.topY, L.boardW, L.bottomY - L.topY);  
ctx.fillStyle = '#144a18';  
for (let gx = L.leftBoardX; gx < L.leftBoardX + L.boardW; gx += 4) {  
for (let gy = L.topY; gy < L.bottomY; gy += 4) {  
if ((((gx - L.leftBoardX) + gy) / 4) % 2 === 0) {  
ctx.fillRect(gx, gy, 2, 2);  
}  
}  
}  
for (let gx = L.rightBoardX; gx < L.rightBoardX + L.boardW; gx += 4) {  
for (let gy = L.topY; gy < L.bottomY; gy += 4) {  
if ((((gx - L.rightBoardX) + gy) / 4) % 2 === 0) {  
ctx.fillRect(gx, gy, 2, 2);  
}  
}  
}  
// 3. 中央バー & 右端ベアオフトレイ（右上＝敵黒ゴール / 右下＝味方白ゴール）  
ctx.fillStyle = '#2d180b';  
ctx.fillRect(L.barX, L.topY, L.barW, L.bottomY - L.topY);  
ctx.fillStyle = '#5c351b';  
ctx.fillRect(L.barX + 2, L.topY, 2, L.bottomY - L.topY);  
ctx.fillStyle = '#1f1006';  
ctx.fillRect(L.barX + L.barW - 2, L.topY, 2, L.bottomY - L.topY);  
ctx.fillStyle = '#5c351b';  
ctx.fillRect(L.rightTrayX, 217, L.trayW, 2);  
// 右上トレイ（相手・CPU黒ゴール：y: 16..212）  
ctx.fillStyle = '#123b18';  
ctx.fillRect(L.rightTrayX, L.topY, L.trayW, 196);  
ctx.strokeStyle = '#6b3e20';  
ctx.lineWidth = 2;  
ctx.strokeRect(L.rightTrayX, L.topY, L.trayW, 196);  
// 右下トレイ（自分・プレイヤー白ゴール：y: 224..420）  
ctx.fillStyle = '#123b18';  
ctx.fillRect(L.rightTrayX, 224, L.trayW, 196);  
ctx.strokeStyle = '#6b3e20';  
ctx.lineWidth = 2;  
ctx.strokeRect(L.rightTrayX, 224, L.trayW, 196);  
// 4. ポイント番号と24個の赤・黄スパイク  
ctx.font = '7px "Press Start 2P", monospace';  
ctx.textAlign = 'center';  
ctx.textBaseline = 'middle';  
for (let pt = 1; pt <= 24; pt++) {  
const r = getPointRect(pt);  
const isRed = pt % 2 === 0;  
drawPixelSpike(r.x, r.y, r.w, r.h, r.isTop, isRed);  
ctx.fillStyle = '#d9b89c';  
const numY = r.isTop ? 9 : 428;  
ctx.fillText(String(pt), r.x + Math.floor(r.w / 2), numY);  
}  
// 5. U字進行方向ドット矢印  
drawDirectionArrows();  
// 6. CPU直前ムーブの軌跡表示（プレイヤーが次のダイスを振るまで表示）  
if (game.cpuLastMoves.length > 0 && game.phase === PHASE.PLAYER_ROLL_WAIT) {  
drawCpuTrajectory(game.cpuLastMoves);  
}  
// 7. バー復帰の視覚サポート  
if (game.state.points[25] > 0) {  
drawBarEntryHelpers();  
}  
// 8. 駒の描画  
const validFromSet = getValidFromPoints();  
const { oneStepTargets, twoStepMap } = getValidMovesForSelected();  
for (let pt = 1; pt <= 24; pt++) {  
const val = game.state.points[pt];  
if (val === 0) continue;  
const isWhite = val > 0;  
const count = Math.abs(val);  
const r = getPointRect(pt);  
const cx = r.x + Math.floor(r.w / 2);  
const maxVisible = Math.min(count, 5);  
const stepY = count <= 5 ? 19 : Math.floor(82 / (maxVisible - 1));  
for (let i = 0; i < maxVisible; i++) {  
const cy = r.isTop  
? r.y + 10 + i * stepY  
: r.y + r.h - 10 - i * stepY;  
const isTopChecker = i === maxVisible - 1;  
const isSelected = isTopChecker && game.selectedFrom === pt;  
drawPixelChecker(cx, cy, isWhite, isSelected);  
if (isTopChecker && count > 5) {  
ctx.fillStyle = isWhite ? '#111111' : '#ffffff';  
ctx.font = 'bold 8px "Press Start 2P", monospace';  
ctx.fillText(String(count), cx, cy + 1);  
}  
}  
}  
// CPUバー（上半分）  
const barCenterX = L.barX + Math.floor(L.barW / 2);  
if (game.state.cpuBar > 0) {  
const maxVis = Math.min(game.state.cpuBar, 4);  
for (let i = 0; i < maxVis; i++) {  
const cy = 152 + i * 16;  
drawPixelChecker(barCenterX, cy, false, false);  
if (i === maxVis - 1 && game.state.cpuBar > 1) {  
ctx.fillStyle = '#ffffff';  
ctx.font = 'bold 8px "Press Start 2P", monospace';  
ctx.fillText(String(game.state.cpuBar), barCenterX, cy + 1);  
}  
}  
}  
// プレイヤーバー（下半分）  
if (game.state.points[25] > 0) {  
const pBar = game.state.points[25];  
const maxVis = Math.min(pBar, 4);  
for (let i = 0; i < maxVis; i++) {  
const cy = 284 - i * 16;  
const isSel = i === maxVis - 1 && game.selectedFrom === 25;  
drawPixelChecker(barCenterX, cy, true, isSel);  
if (i === maxVis - 1 && pBar > 1) {  
ctx.fillStyle = '#111111';  
ctx.font = 'bold 8px "Press Start 2P", monospace';  
ctx.fillText(String(pBar), barCenterX, cy + 1);  
}  
}  
}  
// 右端ベアオフトレイ描画（右上＝相手黒コマ、右下＝自分白コマ）  
drawBearOffTray(game.state.cpuOff, L.rightTrayX + 2, L.topY + 4, false);  
drawBearOffTray(game.state.points[0], L.rightTrayX + 2, 416, true);  
// 9. ダブリングキューブ描画  
drawDoublingCube();  
// 10. 移動可能ポイント＆1歩目・合算2歩目ハイライト  
const blink = Math.floor(Date.now() / 220) % 2 === 0;  
if (game.phase === PHASE.PLAYER_MOVE && game.selectedFrom === null) {  
for (const fromPt of validFromSet) {  
const r = getPointRect(fromPt);  
ctx.strokeStyle = blink ? '#ffd24c' : 'rgba(255, 210, 76, 0.35)';  
ctx.lineWidth = 2;  
ctx.strokeRect(r.x + 1, r.y + 1, r.w - 2, r.h - 2);  
}  
}  
if (game.phase === PHASE.PLAYER_MOVE && game.selectedFrom !== null) {  
// 1歩目の移動先（シアン枠）  
for (const toPt of oneStepTargets) {  
const r = getPointRect(toPt);  
ctx.fillStyle = blink ? 'rgba(76, 232, 255, 0.35)' : 'rgba(76, 232, 255, 0.15)';  
ctx.fillRect(r.x + 1, r.y + 1, r.w - 2, r.h - 2);  
ctx.strokeStyle = blink ? '#4ce8ff' : '#ffffff';  
ctx.lineWidth = 2;  
ctx.strokeRect(r.x + 1, r.y + 1, r.w - 2, r.h - 2);  
}  
// 合算2歩目の移動先（ライムグリーン枠＋×2バッジ）  
for (const to2Pt of twoStepMap.keys()) {  
if (oneStepTargets.has(to2Pt)) continue;  
const r = getPointRect(to2Pt);  
ctx.fillStyle = blink ? 'rgba(107, 255, 132, 0.32)' : 'rgba(107, 255, 132, 0.14)';  
ctx.fillRect(r.x + 1, r.y + 1, r.w - 2, r.h - 2);  
ctx.strokeStyle = blink ? '#6bff84' : '#ffd24c';  
ctx.lineWidth = 2;  
ctx.strokeRect(r.x + 1, r.y + 1, r.w - 2, r.h - 2);  
const badgeX = r.x + Math.floor(r.w / 2);  
const badgeY = to2Pt === 0 ? r.y + 20 : (r.isTop ? r.y + r.h - 10 : r.y + 10);  
ctx.fillStyle = 'rgba(10, 18, 12, 0.88)';  
ctx.fillRect(badgeX - 7, badgeY - 5, 14, 10);  
ctx.fillStyle = '#6bff84';  
ctx.font = 'bold 6px "Press Start 2P", monospace';  
ctx.textAlign = 'center';  
ctx.textBaseline = 'middle';  
ctx.fillText('x2', badgeX, badgeY + 1);  
}  
}  
// 11. 解説なしのビジュアルヒントガイド描画  
if (game.phase === PHASE.PLAYER_MOVE && game.hintMove) {  
drawHintVisualGuide(game.hintMove.from, game.hintMove.to);  
}  
// 12. 白いドット絵ダイス描画  
for (const d of game.activeDice) {  
drawPixelDice(d);  
}  
// 13. 勝利紙吹雪パーティクル  
if (game.confetti.length > 0) {  
updateAndDrawConfetti();  
}  
// 14. 中央カットインバナー  
if (game.phase === PHASE.HINT_ANALYZING) {  
drawCenterBanner('ANALYZING...');  
} else if (game.bannerText && game.bannerTimer > 0) {  
drawCenterBanner(game.bannerText);  
}  
}  
function drawDirectionArrows() {  
ctx.fillStyle = 'rgba(255, 255, 255, 0.22)';  
const rightCenter = L.rightBoardX + Math.floor(L.boardW / 2);  
const leftCenter = L.leftBoardX + Math.floor(L.boardW / 2);  
for (const ax of [rightCenter, leftCenter]) {  
ctx.fillRect(ax - 6, 185, 12, 2);  
ctx.fillRect(ax - 4, 183, 2, 6);  
ctx.fillRect(ax - 2, 181, 2, 10);  
}  
for (const ax of [leftCenter, rightCenter]) {  
ctx.fillRect(ax - 6, 249, 12, 2);  
ctx.fillRect(ax + 2, 247, 2, 6);  
ctx.fillRect(ax, 245, 2, 10);  
}  
}  
function drawCpuTrajectory(moves) {  
for (const m of moves) {  
const rFrom = m.from === 25  
? { x: L.barX, y: 120, w: L.barW, h: 70, isTop: true }  
: getPointRect(m.from);  
const rTo = m.to === 0  
? { x: L.rightTrayX, y: L.topY, w: L.trayW, h: 196, isTop: true }  
: getPointRect(m.to);  
ctx.strokeStyle = 'rgba(255, 130, 130, 0.55)';  
ctx.lineWidth = 1;  
ctx.strokeRect(rFrom.x + 2, rFrom.y + 2, rFrom.w - 4, rFrom.h - 4);  
ctx.strokeStyle = m.isHit ? '#ff5252' : 'rgba(255, 210, 76, 0.65)';  
ctx.lineWidth = 2;  
ctx.strokeRect(rTo.x + 1, rTo.y + 1, rTo.w - 2, rTo.h - 2);  
const sx = rFrom.x + rFrom.w / 2;  
const sy = rFrom.isTop ? rFrom.y + 26 : rFrom.y + rFrom.h - 26;  
const ex = rTo.x + rTo.w / 2;  
const ey = m.to === 0 ? rTo.y + 98 : (rTo.isTop ? rTo.y + 26 : rTo.y + rTo.h - 26);  
const steps = 8;  
for (let i = 1; i < steps; i++) {  
const t = i / steps;  
const px = Math.round(sx + (ex - sx) * t);  
const py = Math.round(sy + (ey - sy) * t);  
ctx.fillStyle = m.isHit ? 'rgba(255, 90, 90, 0.8)' : 'rgba(255, 225, 110, 0.7)';  
ctx.fillRect(px - 1, py - 1, 3, 3);  
}  
}  
}  
function drawBarEntryHelpers() {  
for (let pt = 19; pt <= 24; pt++) {  
if (game.state.points[pt] >= -1) {  
const needDie = 25 - pt;  
const r = getPointRect(pt);  
const cx = r.x + Math.floor(r.w / 2);  
const cy = r.y + r.h - 10;  
ctx.fillStyle = 'rgba(10, 16, 12, 0.85)';  
ctx.fillRect(cx - 6, cy - 6, 12, 12);  
ctx.strokeStyle = '#ffd24c';  
ctx.lineWidth = 1;  
ctx.strokeRect(cx - 6, cy - 6, 12, 12);  
ctx.fillStyle = '#ffd24c';  
ctx.font = 'bold 7px "Press Start 2P", monospace';  
ctx.textAlign = 'center';  
ctx.textBaseline = 'middle';  
ctx.fillText(String(needDie), cx, cy + 1);  
}  
}  
}  
function drawBearOffTray(count, x, baseY, isBottomUp) {  
if (count <= 0) return;  
for (let i = 0; i < count; i++) {  
const y = isBottomUp ? baseY - (i + 1) * 11 : baseY + i * 11;  
ctx.fillStyle = '#090b0a';  
ctx.fillRect(x, y, 16, 9);  
ctx.fillStyle = isBottomUp ? '#f8f8f6' : '#202228';  
ctx.fillRect(x + 1, y + 1, 14, 7);  
ctx.fillStyle = isBottomUp ? '#ffffff' : '#7e8899';  
ctx.fillRect(x + 2, y + 1, 12, 2);  
}  
}  
function drawHintVisualGuide(fromPt, toPt) {  
const blink = Math.floor(Date.now() / 160) % 2 === 0;  
const rFrom = getPointRect(fromPt);  
const rTo = getPointRect(toPt);  
ctx.strokeStyle = blink ? '#4ce8ff' : '#ffd24c';  
ctx.lineWidth = 3;  
ctx.strokeRect(rFrom.x, rFrom.y, rFrom.w, rFrom.h);  
ctx.fillStyle = blink ? 'rgba(255, 210, 76, 0.35)' : 'rgba(76, 232, 255, 0.25)';  
ctx.fillRect(rTo.x + 1, rTo.y + 1, rTo.w - 2, rTo.h - 2);  
ctx.strokeStyle = blink ? '#ffd24c' : '#4ce8ff';  
ctx.lineWidth = 3;  
ctx.strokeRect(rTo.x, rTo.y, rTo.w, rTo.h);  
const sx = rFrom.x + rFrom.w / 2;  
const sy = rFrom.isTop ? rFrom.y + 30 : rFrom.y + rFrom.h - 30;  
const ex = rTo.x + rTo.w / 2;  
const ey = toPt === 0 ? rTo.y + rTo.h / 2 : (rTo.isTop ? rTo.y + 30 : rTo.y + rTo.h - 30);  
const steps = 10;  
const phaseOffset = Math.floor(Date.now() / 120) % 2;  
for (let i = 1; i < steps; i++) {  
if ((i + phaseOffset) % 2 !== 0) continue;  
const t = i / steps;  
const px = Math.round(sx + (ex - sx) * t);  
const py = Math.round(sy + (ey - sy) * t);  
ctx.fillStyle = '#ffd24c';  
ctx.fillRect(px - 2, py - 2, 5, 5);  
ctx.fillStyle = '#000000';  
ctx.strokeRect(px - 2, py - 2, 5, 5);  
}  
}  
function drawCenterBanner(text) {  
const bw = 264;  
const bh = 38;  
const bx = (LOGICAL_W - bw) / 2;  
const by = (LOGICAL_H - bh) / 2;  
ctx.fillStyle = 'rgba(10, 15, 12, 0.94)';  
ctx.fillRect(bx, by, bw, bh);  
ctx.strokeStyle = '#ffd24c';  
ctx.lineWidth = 3;  
ctx.strokeRect(bx, by, bw, bh);  
ctx.fillStyle = '#ffd24c';  
ctx.font = 'bold 12.5px "DotGothic16", monospace';  
ctx.textAlign = 'center';  
ctx.textBaseline = 'middle';  
ctx.fillText(text, LOGICAL_W / 2, LOGICAL_H / 2);  
}  
function showBanner(text, durationMs = 1250) {  
game.bannerText = text;  
game.bannerTimer = durationMs;  
}  
function spawnConfetti() {  
const colors = ['#ffd24c', '#ff5959', '#4ce8ff', '#6bff84', '#ffffff'];  
game.confetti = [];  
for (let i = 0; i < 45; i++) {  
game.confetti.push({  
x: Math.random() * LOGICAL_W,  
y: -Math.random() * 140,  
vx: (Math.random() - 0.5) * 1.6,  
vy: 1.2 + Math.random() * 2.2,  
size: Math.random() < 0.5 ? 3 : 4,  
col: colors[i % colors.length]  
});  
}  
}  
function updateAndDrawConfetti() {  
for (const p of game.confetti) {  
p.x += p.vx;  
p.y += p.vy;  
if (p.y > LOGICAL_H) {  
p.y = -8;  
p.x = Math.random() * LOGICAL_W;  
}  
ctx.fillStyle = p.col;  
ctx.fillRect(Math.round(p.x), Math.round(p.y), p.size, p.size);  
}  
}  
// ============================================================================  
// 7. ダイス転がりアニメーション制御（双方とも白ダイス・新レイアウト座標連動）  
// ============================================================================  
function animateDiceRoll(diceConfigs, onComplete) {  
const duration = 600;  
const startTime = performance.now();  
let lastTick = 0;  
game.activeDice = diceConfigs.map(cfg => ({  
val: Math.floor(Math.random() * 6) + 1,  
used: false,  
owner: cfg.owner,  
x: cfg.startX,  
y: cfg.startY,  
scale: 1.15  
}));  
function step(now) {  
if (game.phase === PHASE.TITLE) return;  
const elapsed = now - startTime;  
const t = Math.min(1, elapsed / duration);  
const ease = 1 - Math.pow(1 - t, 2.4);  
if (elapsed - lastTick > 65 && t < 0.92) {  
lastTick = elapsed;  
audio.rollTick();  
for (const d of game.activeDice) {  
d.val = Math.floor(Math.random() * 6) + 1;  
}  
}  
diceConfigs.forEach((cfg, idx) => {  
const d = game.activeDice[idx];  
const bounce = Math.abs(Math.sin(t * Math.PI * 3.2)) * (1 - t) * 26;  
d.x = cfg.startX + (cfg.endX - cfg.startX) * ease;  
d.y = cfg.startY + (cfg.endY - cfg.startY) * ease - bounce;  
d.scale = 1 + (bounce / 65);  
});  
if (t < 1) {  
requestAnimationFrame(step);  
} else {  
if (game.phase === PHASE.TITLE) return;  
audio.diceStop();  
diceConfigs.forEach((cfg, idx) => {  
const d = game.activeDice[idx];  
d.val = cfg.finalVal;  
d.x = cfg.endX;  
d.y = cfg.endY;  
d.scale = 1;  
});  
if (onComplete) onComplete();  
}  
}  
requestAnimationFrame(step);  
}  
// 先手決めロール（プレイヤー＝右側ボード中央 x:230、CPU＝左側ボード中央 x:72 に白ダイス1個ずつ）  
function executeOpeningRoll() {  
game.phase = PHASE.OPENING_ROLLING;  
game.hintMove = null;  
game.hintQueue = [];  
game.selectedFrom = null;  
game.cpuLastMoves = [];  
updateUI();  
const pDie = Math.floor(Math.random() * 6) + 1;  
const cDie = Math.floor(Math.random() * 6) + 1;  
const configs = [  
{ owner: 'player', finalVal: pDie, startX: 288, startY: 255, endX: 230, endY: 218 },  
{ owner: 'cpu', finalVal: cDie, startX: 16, startY: 180, endX: 72, endY: 218 }  
];  
animateDiceRoll(configs, () => {  
if (pDie === cDie) {  
game.phase = PHASE.OPENING_DRAW;  
audio.passBuzzer();  
showBanner('DRAW - 振り直し!', 1150);  
updateUI();  
setTimeout(() => {  
if (game.phase === PHASE.OPENING_DRAW) {  
executeOpeningRoll();  
}  
}, 1200);  
return;  
}  
const dicePair = [pDie, cDie];  
if (pDie > cDie) {  
showBanner(⁠YOU FIRST! (${pDie} - ${cDie})⁠, 900);  
setTimeout(() => {  
if (game.phase === PHASE.TITLE) return;  
game.activeDice = [  
{ val: pDie, used: false, owner: 'player', x: 208, y: 218, scale: 1 },  
{ val: cDie, used: false, owner: 'player', x: 252, y: 218, scale: 1 }  
];  
beginPlayerMovePhase(dicePair);  
}, 850);  
} else {  
showBanner(⁠CPU FIRST! (${cDie} - ${pDie})⁠, 900);  
setTimeout(() => {  
if (game.phase === PHASE.TITLE) return;  
game.activeDice = [  
{ val: cDie, used: false, owner: 'cpu', x: 50, y: 218, scale: 1 },  
{ val: pDie, used: false, owner: 'cpu', x: 94, y: 218, scale: 1 }  
];  
beginCpuMovePhase(dicePair);  
}, 850);  
}  
});  
}  
// 通常ターンの白ダイスロール（自分＝右側エリア、相手＝左側エリア）  
function executeNormalRoll(isPlayer) {  
game.phase = PHASE.ROLLING;  
game.hintMove = null;  
game.hintQueue = [];  
game.selectedFrom = null;  
if (isPlayer) {  
game.cpuLastMoves = [];  
}  
updateUI();  
const d1 = Math.floor(Math.random() * 6) + 1;  
const d2 = Math.floor(Math.random() * 6) + 1;  
const isDoubles = d1 === d2;  
const diceArray = isDoubles ? [d1, d1, d1, d1] : [d1, d2];  
let configs = [];  
if (isPlayer) {  
if (isDoubles) {  
const xs = [184, 214, 244, 274];  
configs = xs.map((ex, i) => ({  
owner: 'player',  
finalVal: d1,  
startX: 288,  
startY: 245 + (i % 2) * 14,  
endX: ex,  
endY: 218  
}));  
} else {  
configs = [  
{ owner: 'player', finalVal: d1, startX: 288, startY: 242, endX: 208, endY: 218 },  
{ owner: 'player', finalVal: d2, startX: 288, startY: 262, endX: 252, endY: 218 }  
];  
}  
} else {  
if (isDoubles) {  
const xs = [26, 56, 86, 116];  
configs = xs.map((ex, i) => ({  
owner: 'cpu',  
finalVal: d1,  
startX: 16,  
startY: 175 + (i % 2) * 14,  
endX: ex,  
endY: 218  
}));  
} else {  
configs = [  
{ owner: 'cpu', finalVal: d1, startX: 16, startY: 175, endX: 50, endY: 218 },  
{ owner: 'cpu', finalVal: d2, startX: 16, startY: 195, endX: 94, endY: 218 }  
];  
}  
}  
animateDiceRoll(configs, () => {  
if (isPlayer) {  
beginPlayerMovePhase(diceArray);  
} else {  
beginCpuMovePhase(diceArray);  
}  
});  
}  
// ============================================================================  
// 8. プレイヤー移動（1歩＋合算2歩）・ダブルタップ・Undo・連続ヒント  
// ============================================================================  
function beginPlayerMovePhase(diceArray) {  
game.phase = PHASE.PLAYER_MOVE;  
game.turnStartState = cloneState(game.state);  
game.moveHistory = [];  
game.selectedFrom = null;  
game.hintMove = null;  
game.hintQueue = [];  
game.legalSequences = generateLegalSequences(game.state, diceArray);  
if (game.legalSequences.length === 0) {  
audio.passBuzzer();  
showBanner('NO MOVES - PASS!', 1300);  
updateUI();  
setTimeout(() => {  
if (game.phase === PHASE.PLAYER_MOVE) {  
startCpuTurn();  
}  
}, 1350);  
return;  
}  
if (game.state.points[25] > 0) {  
game.selectedFrom = 25;  
}  
saveOngoingMatch();  
updateUI();  
}  
function getMatchingSequences() {  
return game.legalSequences.filter(seq => {  
if (seq.steps.length < game.moveHistory.length) return false;  
for (let i = 0; i < game.moveHistory.length; i++) {  
const a = seq.steps[i];  
const b = game.moveHistory[i];  
if (a.from !== b.from || a.to !== b.to || a.die !== b.die) return false;  
}  
return true;  
});  
}  
function getValidFromPoints() {  
const set = new Set();  
if (game.phase !== PHASE.PLAYER_MOVE) return set;  
const stepIdx = game.moveHistory.length;  
const matching = getMatchingSequences();  
for (const seq of matching) {  
if (seq.steps[stepIdx]) {  
set.add(seq.steps[stepIdx].from);  
}  
}  
return set;  
}  
/  
* 選択中のコマから「1歩目の移動先」と「同一コマ連続2歩目の合算移動先」を返す  
*/  
function getValidMovesForSelected() {  
const oneStepTargets = new Set();  
const twoStepMap = new Map();  
if (game.phase !== PHASE.PLAYER_MOVE || game.selectedFrom === null) {  
return { oneStepTargets, twoStepMap };  
}  
const stepIdx = game.moveHistory.length;  
const matching = getMatchingSequences();  
for (const seq of matching) {  
const st1 = seq.steps[stepIdx];  
if (!st1 || st1.from !== game.selectedFrom) continue;  
oneStepTargets.add(st1.to);  
const st2 = seq.steps[stepIdx + 1];  
if (st2 && st1.to !== 0 && st2.from === st1.to) {  
const existing = twoStepMap.get(st2.to);  
if (!existing || (!existing.midHit && st1.isHit)) {  
twoStepMap.set(st2.to, { midTo: st1.to, finalTo: st2.to, midHit: st1.isHit });  
}  
}  
}  
return { oneStepTargets, twoStepMap };  
}  
function performPlayerStep(fromPt, toPt, suppressAutoSave = false) {  
if (game.phase !== PHASE.PLAYER_MOVE) return;  
const stepIdx = game.moveHistory.length;  
const matching = getMatchingSequences();  
// ヒントガイド中（特にベアオフ時のダイス番号一致）はヒントのダイス目を優先一致させる  
const expectedHint = game.hintQueue.length > 0 ? game.hintQueue[0] : null;  
let targetSeq = null;  
if (expectedHint && expectedHint.from === fromPt && expectedHint.to === toPt) {  
targetSeq = matching.find(seq => {  
const st = seq.steps[stepIdx];  
return st && st.from === fromPt && st.to === toPt && st.die === expectedHint.die;  
});  
}  
if (!targetSeq) {  
targetSeq = matching.find(seq => {  
const st = seq.steps[stepIdx];  
return st && st.from === fromPt && st.to === toPt;  
});  
}  
if (!targetSeq) return;  
const step = targetSeq.steps[stepIdx];  
game.state = applyStep(game.state, step);  
game.moveHistory.push(step);  
if (step.isHit) {  
audio.hit();  
} else if (step.to === 0) {  
audio.bearOff();  
} else {  
audio.move();  
}  
const dieObj = game.activeDice.find(d => !d.used && d.val === step.die);  
if (dieObj) dieObj.used = true;  
if (game.state.points[0] === 15) {  
game.hintMove = null;  
game.hintQueue = [];  
handleGameOver(true, false);  
return;  
}  
if (game.hintQueue.length > 0) {  
const expected = game.hintQueue[0];  
if (expected && expected.from === fromPt && expected.to === toPt) {  
game.hintQueue.shift();  
if (game.hintQueue.length > 0) {  
game.hintMove = { from: game.hintQueue[0].from, to: game.hintQueue[0].to };  
game.selectedFrom = game.hintQueue[0].from;  
} else {  
game.hintMove = null;  
}  
} else {  
game.hintQueue = [];  
game.hintMove = null;  
}  
} else {  
game.hintMove = null;  
}  
const nextFroms = getValidFromPoints();  
if (nextFroms.size === 0) {  
game.selectedFrom = null;  
game.hintMove = null;  
} else if (!game.hintMove) {  
if (game.state.points[25] > 0 && nextFroms.has(25)) {  
game.selectedFrom = 25;  
} else if (!nextFroms.has(fromPt)) {  
game.selectedFrom = null;  
}  
}  
if (!suppressAutoSave) {  
saveOngoingMatch();  
}  
updateUI();  
}  
function performQuickDoubleTapMove(fromPt) {  
if (game.phase !== PHASE.PLAYER_MOVE) return false;  
const stepIdx = game.moveHistory.length;  
const matching = getMatchingSequences();  
const candidateSteps = [];  
for (const seq of matching) {  
const st = seq.steps[stepIdx];  
if (st && st.from === fromPt) {  
candidateSteps.push(st);  
}  
}  
if (candidateSteps.length === 0) return false;  
candidateSteps.sort((a, b) => b.die - a.die);  
performPlayerStep(fromPt, candidateSteps[0].to);  
return true;  
}  
function undoPlayerStep() {  
if (game.phase !== PHASE.PLAYER_MOVE || game.moveHistory.length === 0) return;  
audio.select();  
const keptSteps = game.moveHistory.slice(0, -1);  
let rebuilt = cloneState(game.turnStartState);  
for (const d of game.activeDice) d.used = false;  
for (const st of keptSteps) {  
rebuilt = applyStep(rebuilt, st);  
const dieObj = game.activeDice.find(d => !d.used && d.val === st.die);  
if (dieObj) dieObj.used = true;  
}  
game.state = rebuilt;  
game.moveHistory = keptSteps;  
game.hintMove = null;  
game.hintQueue = [];  
game.selectedFrom = game.state.points[25] > 0 ? 25 : null;  
saveOngoingMatch();  
updateUI();  
}  
async function triggerVisualHint() {  
if (game.phase !== PHASE.PLAYER_MOVE) return;  
const stepIdx = game.moveHistory.length;  
const matching = getMatchingSequences();  
if (matching.length === 0 || !matching[0].steps[stepIdx]) return;  
audio.select();  
// 1. 同一ターン内のキャッシュチェック（ガイド通りの手を指した直後は0ms即時応答）  
if (game.hintQueue.length > 0) {  
const cachedStep = game.hintQueue[0];  
const isStillLegal = matching.some(seq => {  
const st = seq.steps[stepIdx];  
return st && st.from === cachedStep.from && st.to === cachedStep.to;  
});  
if (isStillLegal) {  
game.hintMove = {  
from: cachedStep.from,  
to: cachedStep.to  
};  
game.selectedFrom = cachedStep.from;  
updateUI();  
return;  
}  
}  
// 2. 世界最高クラスハイブリッド解析エンジンを非同期タイムスライスで起動  
const reqId = ++game.hintRequestId;  
game.phase = PHASE.HINT_ANALYZING;  
game.hintMove = null;  
game.hintQueue = [];  
updateUI();  
const unusedDice = game.activeDice.filter(d => !d.used).map(d => d.val);  
const bestSeq = await computeWorldClassHintSequence(game.state, unusedDice, matching, reqId);  
// 計算中にメニューへ戻った場合などのキャンセル判定  
if (reqId !== game.hintRequestId || game.phase !== PHASE.HINT_ANALYZING) {  
return;  
}  
game.phase = PHASE.PLAYER_MOVE;  
const chosenSeq = bestSeq || matching[0];  
const remainingSteps = chosenSeq.steps.slice(stepIdx);  
if (remainingSteps.length > 0) {  
game.hintQueue = remainingSteps;  
const firstStep = remainingSteps[0];  
game.hintMove = {  
from: firstStep.from,  
to: firstStep.to  
};  
game.selectedFrom = firstStep.from;  
}  
updateUI();  
}  
function confirmPlayerTurn() {  
if (game.phase !== PHASE.PLAYER_MOVE) return;  
if (getValidFromPoints().size > 0) return;  
audio.select();  
startCpuTurn();  
}  
function offerPlayerDouble() {  
if (game.phase !== PHASE.PLAYER_ROLL_WAIT || !canPlayerDouble()) return;  
audio.doubleChime();  
const nextVal = game.cubeValue * 2;  
game.phase = PHASE.DOUBLE_OFFERED;  
updateUI();  
showBanner(⁠DOUBLE! (×${nextVal})⁠, 1000);  
setTimeout(() => {  
if (game.phase !== PHASE.DOUBLE_OFFERED) return;  
if (shouldCpuTakeDouble()) {  
audio.doubleChime();  
game.cubeValue = nextVal;  
game.cubeOwner = 'cpu';  
showBanner(⁠CPU: TAKE! (×${nextVal})⁠, 1100);  
game.phase = PHASE.PLAYER_ROLL_WAIT;  
saveOngoingMatch();  
updateUI();  
} else {  
audio.passBuzzer();  
showBanner('CPU: PASS!', 1100);  
setTimeout(() => {  
if (game.phase === PHASE.TITLE) return;  
handleGameOver(true, true);  
}, 900);  
}  
}, 1050);  
}  
// ============================================================================  
// 9. CPU ターン進行・ダブル判断・AI移動演出  
// ============================================================================  
function startCpuTurn() {  
game.phase = PHASE.CPU_THINK;  
game.selectedFrom = null;  
game.hintMove = null;  
game.hintQueue = [];  
saveOngoingMatch();  
updateUI();  
setTimeout(() => {  
if (game.phase !== PHASE.CPU_THINK) return;  
if (shouldCpuDouble()) {  
audio.doubleChime();  
const nextVal = game.cubeValue * 2;  
game.phase = PHASE.DOUBLE_OFFERED;  
document.getElementById('double-offer-cube').textContent = String(nextVal);  
document.getElementById('double-offer-desc').textContent =  
⁠ゲームの賭け点が ${game.cubeValue}pt → ${nextVal}pt になります。受けますか？⁠;  
elDoubleModal.classList.add('active');  
updateUI();  
return;  
}  
executeNormalRoll(false);  
}, 450);  
}  
function beginCpuMovePhase(diceArray) {  
game.phase = PHASE.CPU_THINK;  
game.cpuLastMoves = [];  
updateUI();  
const cpuPerspective = flipState(game.state);  
const bestSeq = chooseBestSequence(cpuPerspective, diceArray, game.cpuLevel);  
if (!bestSeq || bestSeq.steps.length === 0) {  
audio.passBuzzer();  
showBanner('NO MOVES - PASS!', 1250);  
setTimeout(() => {  
if (game.phase === PHASE.CPU_THINK) {  
game.phase = PHASE.PLAYER_ROLL_WAIT;  
saveOngoingMatch();  
updateUI();  
}  
}, 1300);  
return;  
}  
const worldSteps = bestSeq.steps.map(st => ({  
from: st.from === 25 ? 25 : 25 - st.from,  
to: st.to === 0 ? 0 : 25 - st.to,  
die: st.die,  
isHit: st.isHit  
}));  
let idx = 0;  
function executeNextCpuStep() {  
if (game.phase !== PHASE.CPU_THINK) return;  
if (idx >= worldSteps.length) {  
setTimeout(() => {  
if (game.phase === PHASE.CPU_THINK) {  
game.phase = PHASE.PLAYER_ROLL_WAIT;  
saveOngoingMatch();  
updateUI();  
}  
}, 350);  
return;  
}  
const st = worldSteps[idx];  
game.cpuLastMoves.push({ from: st.from, to: st.to, isHit: st.isHit });  
if (st.from === 25) {  
game.state.cpuBar -= 1;  
} else {  
game.state.points[st.from] += 1;  
}  
if (st.to === 0) {  
game.state.cpuOff += 1;  
audio.bearOff();  
} else if (game.state.points[st.to] === 1) {  
game.state.points[st.to] = -1;  
game.state.points[25] += 1;  
audio.hit();  
} else {  
game.state.points[st.to] -= 1;  
audio.move();  
}  
const dieObj = game.activeDice.find(d => !d.used && d.val === st.die);  
if (dieObj) dieObj.used = true;  
updateUI();  
if (game.state.cpuOff === 15) {  
handleGameOver(false, false);  
return;  
}  
idx++;  
setTimeout(executeNextCpuStep, 460);  
}  
setTimeout(executeNextCpuStep, 500);  
}  
// ============================================================================  
// 10. 勝敗判定（シングル/ギャモン/バックギャモン × キューブ倍率 & 結果コピー）  
// ============================================================================  
function copyTextToClipboard(text) {  
if (navigator.clipboard && window.isSecureContext) {  
return navigator.clipboard.writeText(text).catch(() => fallbackCopyText(text));  
}  
return fallbackCopyText(text);  
}  
function fallbackCopyText(text) {  
const ta = document.createElement('textarea');  
ta.value = text;  
ta.style.position = 'fixed';  
ta.style.left = '-9999px';  
document.body.appendChild(ta);  
ta.focus();  
ta.select();  
try {  
document.execCommand('copy');  
} catch (e) {  
// コピー非対応環境では無視  
}  
document.body.removeChild(ta);  
}  
function handleGameOver(playerWon, wonByDoublePass = false) {  
game.phase = PHASE.GAME_OVER;  
game.selectedFrom = null;  
game.hintMove = null;  
game.hintQueue = [];  
updateUI();  
let baseMult = 1;  
let baseName = 'SINGLE';  
let detailText = '';  
if (wonByDoublePass) {  
baseMult = 1;  
baseName = 'DOUBLE PASS';  
detailText = playerWon  
? 'CPUがダブルを降りて投了しました！'  
: 'ダブルを降りて現在の倍率分の失点となりました。';  
} else if (playerWon) {  
if (game.state.cpuOff === 0) {  
let cpuInPlayerHomeOrBar = game.state.cpuBar > 0;  
for (let i = 1; i <= 6; i++) {  
if (game.state.points[i] < 0) cpuInPlayerHomeOrBar = true;  
}  
if (cpuInPlayerHomeOrBar) {  
baseMult = 3;  
baseName = 'BACKGAMMON';  
detailText = '相手が1個もゴールできず、バーまたは自陣インナーに残っています！';  
} else {  
baseMult = 2;  
baseName = 'GAMMON';  
detailText = '相手が1個もゴールする前にすべて出し切りました！';  
}  
} else {  
detailText = '相手より先に15個のコマをすべてゴールさせました！';  
}  
} else {  
if (game.state.points[0] === 0) {  
let playerInCpuHomeOrBar = game.state.points[25] > 0;  
for (let i = 19; i <= 24; i++) {  
if (game.state.points[i] > 0) playerInCpuHomeOrBar = true;  
}  
if (playerInCpuHomeOrBar) {  
baseMult = 3;  
baseName = 'BACKGAMMON';  
detailText = '1個もゴールできず、バーまたは敵陣インナーに残ってしまいました…';  
} else {  
baseMult = 2;  
baseName = 'GAMMON';  
detailText = '1個もゴールする前にCPUにすべて出し切られました…';  
}  
} else {  
detailText = 'CPUが先に15個のコマをゴールさせました。';  
}  
}  
const earnedPts = baseMult * game.cubeValue;  
const cubeSuffix = game.cubeValue > 1 ? ⁠ ×${game.cubeValue}⁠ : '';  
if (playerWon) {  
game.matchScore.player += earnedPts;  
} else {  
game.matchScore.cpu += earnedPts;  
}  
const isMatchFinished =  
game.matchTarget <= 1 ||  
game.matchScore.player >= game.matchTarget ||  
game.matchScore.cpu >= game.matchTarget;  
if (isMatchFinished) {  
clearOngoingMatch();  
if (playerWon) {  
saveData.wins += 1;  
if (baseMult >= 2) saveData.gammons += 1;  
saveData.totalPoints += earnedPts;  
saveData.beatenLevels[game.cpuLevel] = true;  
} else {  
saveData.losses += 1;  
}  
persistSaveData();  
refreshTitleStats();  
} else {  
if (playerWon) {  
if (baseMult >= 2) saveData.gammons += 1;  
saveData.totalPoints += earnedPts;  
persistSaveData();  
}  
}  
const headline = document.getElementById('result-headline');  
const badge = document.getElementById('result-type');  
const scoreLine = document.getElementById('result-match-score');  
const headerTitle = document.getElementById('result-modal-header');  
const btnNext = document.getElementById('btn-next-game');  
const btnCopy = document.getElementById('btn-copy-result');  
btnCopy.textContent = '結果をコピー';  
const dispPlr = game.matchTarget > 1 ? Math.min(game.matchTarget, game.matchScore.player) : game.matchScore.player;  
const dispCpu = game.matchTarget > 1 ? Math.min(game.matchTarget, game.matchScore.cpu) : game.matchScore.cpu;  
if (playerWon) {  
audio.win(Math.min(3, earnedPts));  
spawnConfetti();  
headline.textContent = isMatchFinished && game.matchTarget > 1 ? 'MATCH WIN!' : 'YOU WIN!';  
headline.className = 'result-title result-win';  
badge.textContent = ⁠${baseName}${cubeSuffix} (+${earnedPts}pt)⁠;  
badge.className = 'result-type-badge';  
game.lastResultShareText = game.matchTarget > 1  
? ⁠🎲 PIXEL BACKGAMMON Lv.${game.cpuLevel} [${baseName} WIN!] ${dispPlr}-${dispCpu} (${game.matchTarget}pt)⁠  
: ⁠🎲 PIXEL BACKGAMMON Lv.${game.cpuLevel} [${baseName} WIN!] (+${earnedPts}pt)⁠;  
} else {  
audio.lose();  
headline.textContent = isMatchFinished && game.matchTarget > 1 ? 'MATCH LOSE...' : 'YOU LOSE...';  
headline.className = 'result-title result-lose';  
badge.textContent = ⁠${baseName}${cubeSuffix} (-${earnedPts}pt)⁠;  
badge.className = 'result-type-badge lose-badge';  
game.lastResultShareText = game.matchTarget > 1  
? ⁠🎲 PIXEL BACKGAMMON Lv.${game.cpuLevel} [${baseName} LOSE] ${dispPlr}-${dispCpu} (${game.matchTarget}pt)⁠  
: ⁠🎲 PIXEL BACKGAMMON Lv.${game.cpuLevel} [${baseName} LOSE] (-${earnedPts}pt)⁠;  
}  
if (game.matchTarget > 1) {  
scoreLine.style.display = 'block';  
scoreLine.textContent = ⁠YOU ${dispPlr} - ${dispCpu} CPU / ${game.matchTarget}pt⁠;  
} else {  
scoreLine.style.display = 'none';  
}  
document.getElementById('result-detail').textContent = detailText;  
if (isMatchFinished) {  
headerTitle.textContent = game.matchTarget > 1 ? '■ MATCH RESULT' : '■ GAME SET';  
btnNext.textContent = 'もう一度遊ぶ';  
btnNext.dataset.mode = 'restart';  
} else {  
headerTitle.textContent = '■ GAME CLEAR';  
btnNext.textContent = '次のゲームへ';  
btnNext.dataset.mode = 'next';  
}  
updateUI();  
setTimeout(() => {  
if (game.phase === PHASE.GAME_OVER) {  
elResultModal.classList.add('active');  
}  
}, 420);  
}  
// ============================================================================  
// 11. UI更新 & タッチ/ダブルタップ入力ハンドリング  
// ============================================================================  
function updateUI() {  
const pips = calculatePips(game.state);  
elPlayerPip.textContent = String(pips.playerPip);  
elCpuPip.textContent = String(pips.cpuPip);  
if (game.matchTarget <= 1) {  
elMatchBadge.innerHTML = 'SINGLE';  
} else {  
const crHtml = game.isCrawfordGame ? '<span class="crawford-tag">CRAWFORD</span>' : '';  
elMatchBadge.innerHTML = ⁠${game.matchScore.player}-${game.matchScore.cpu}/${game.matchTarget}pt ${crHtml}⁠;  
}  
elBtnAction.classList.remove('pulse-ready');  
elBtnDouble.style.display = 'none';  
switch (game.phase) {  
case PHASE.OPENING_IDLE:  
elTurnStatus.textContent = '先手決め';  
elTurnStatus.className = '';  
elBtnAction.textContent = '先手決め';  
elBtnAction.disabled = false;  
elBtnAction.classList.add('pulse-ready');  
elBtnHint.disabled = true;  
elBtnUndo.disabled = true;  
break;  
case PHASE.OPENING_ROLLING:  
case PHASE.OPENING_DRAW:  
case PHASE.ROLLING:  
case PHASE.DOUBLE_OFFERED:  
elTurnStatus.textContent = '回転中';  
elTurnStatus.className = '';  
elBtnAction.textContent = 'ROLLING...';  
elBtnAction.disabled = true;  
elBtnHint.disabled = true;  
elBtnUndo.disabled = true;  
break;  
case PHASE.PLAYER_ROLL_WAIT:  
elTurnStatus.textContent = 'あなた';  
elTurnStatus.className = '';  
if (canPlayerDouble()) {  
elBtnDouble.style.display = 'inline-flex';  
elBtnDouble.disabled = false;  
}  
elBtnAction.textContent = 'サイコロを振る';  
elBtnAction.disabled = false;  
elBtnAction.classList.add('pulse-ready');  
elBtnHint.disabled = true;  
elBtnUndo.disabled = true;  
break;  
case PHASE.PLAYER_MOVE: {  
elTurnStatus.textContent = 'あなた';  
elTurnStatus.className = '';  
const canStillMove = getValidFromPoints().size > 0;  
elBtnHint.disabled = !canStillMove;  
elBtnUndo.disabled = game.moveHistory.length === 0;  
if (canStillMove) {  
elBtnAction.textContent = 'コマを移動';  
elBtnAction.disabled = true;  
} else {  
elBtnAction.textContent = '確定';  
elBtnAction.disabled = false;  
elBtnAction.classList.add('pulse-ready');  
}  
break;  
}  
case PHASE.HINT_ANALYZING:  
elTurnStatus.textContent = '解析中';  
elTurnStatus.className = '';  
elBtnAction.textContent = 'ANALYZING...';  
elBtnAction.disabled = true;  
elBtnHint.disabled = true;  
elBtnUndo.disabled = true;  
break;  
case PHASE.CPU_THINK:  
elTurnStatus.textContent = ⁠CPU Lv.${game.cpuLevel}⁠;  
elTurnStatus.className = 'cpu-turn';  
elBtnAction.textContent = 'CPU思考中';  
elBtnAction.disabled = true;  
elBtnHint.disabled = true;  
elBtnUndo.disabled = true;  
break;  
case PHASE.GAME_OVER:  
elTurnStatus.textContent = '決着！';  
elTurnStatus.className = '';  
elBtnAction.textContent = 'GAME SET';  
elBtnAction.disabled = true;  
elBtnHint.disabled = true;  
elBtnUndo.disabled = true;  
break;  
}  
}  
function hitTestPoint(clientX, clientY) {  
const rect = canvas.getBoundingClientRect();  
const lx = ((clientX - rect.left) / rect.width) * LOGICAL_W;  
const ly = ((clientY - rect.top) / rect.height) * LOGICAL_H;  
const rBar = getPointRect(25);  
if (lx >= rBar.x && lx <= rBar.x + rBar.w && ly >= rBar.y && ly <= rBar.y + rBar.h) {  
return 25;  
}  
const rOff = getPointRect(0);  
if (lx >= L.dividerX && lx <= LOGICAL_W && ly >= rOff.y && ly <= rOff.y + rOff.h) {  
return 0;  
}  
for (let pt = 1; pt <= 24; pt++) {  
const r = getPointRect(pt);  
const padY = 14;  
const minY = r.isTop ? r.y - 6 : r.y - padY;  
const maxY = r.isTop ? r.y + r.h + padY : r.y + r.h + 6;  
if (lx >= r.x && lx <= r.x + r.w && ly >= minY && ly <= maxY) {  
return pt;  
}  
}  
return null;  
}  
let lastTapTime = 0;  
let lastTapPt = null;  
canvas.addEventListener('click', (e) => {  
audio.unlock();  
if (game.phase === PHASE.OPENING_IDLE) {  
executeOpeningRoll();  
return;  
}  
if (game.phase === PHASE.PLAYER_ROLL_WAIT) {  
executeNormalRoll(true);  
return;  
}  
if (game.phase !== PHASE.PLAYER_MOVE) return;  
const now = performance.now();  
const clickedPt = hitTestPoint(e.clientX, e.clientY);  
const isDoubleTap = clickedPt !== null && clickedPt === lastTapPt && (now - lastTapTime) < 340;  
lastTapTime = now;  
lastTapPt = clickedPt;  
if (clickedPt === null) {  
if (game.state.points[25] === 0) {  
game.selectedFrom = null;  
}  
return;  
}  
const validFroms = getValidFromPoints();  
const { oneStepTargets, twoStepMap } = getValidMovesForSelected();  
if (isDoubleTap && validFroms.has(clickedPt)) {  
if (performQuickDoubleTapMove(clickedPt)) {  
lastTapTime = 0;  
return;  
}  
}  
if (game.selectedFrom !== null && oneStepTargets.has(clickedPt)) {  
performPlayerStep(game.selectedFrom, clickedPt);  
return;  
}  
if (game.selectedFrom !== null && twoStepMap.has(clickedPt)) {  
const chain = twoStepMap.get(clickedPt);  
const startPt = game.selectedFrom;  
performPlayerStep(startPt, chain.midTo, true);  
performPlayerStep(chain.midTo, chain.finalTo, false);  
return;  
}  
if (game.selectedFrom === clickedPt) {  
if (oneStepTargets.size === 1 && twoStepMap.size === 0) {  
const singleTo = Array.from(oneStepTargets)[0];  
performPlayerStep(clickedPt, singleTo);  
} else if (game.state.points[25] === 0) {  
audio.select();  
game.selectedFrom = null;  
}  
return;  
}  
if (validFroms.has(clickedPt)) {  
audio.select();  
game.selectedFrom = clickedPt;  
return;  
}  
});  
// ============================================================================  
// 12. タイトルアート・王冠バッジ・ルール図解 Canvas 描画  
// ============================================================================  
function drawTitleArt() {  
const c = document.getElementById('title-art-canvas');  
const g = c.getContext('2d');  
g.imageSmoothingEnabled = false;  
g.fillStyle = '#1b5e20';  
g.fillRect(0, 0, 120, 36);  
for (let i = 0; i < 6; i++) {  
const x = 4 + i * 19;  
g.fillStyle = i % 2 === 0 ? '#c62828' : '#fbc02d';  
for (let row = 0; row < 30; row += 2) {  
const hw = Math.max(1, Math.round(8 * (1 - row / 30)));  
g.fillRect(x + 8 - hw, 36 - row - 2, hw * 2, 2);  
}  
}  
const drawMiniPiece = (cx, cy, white) => {  
g.fillStyle = '#090b0a';  
g.fillRect(cx - 5, cy - 5, 10, 10);  
g.fillStyle = white ? '#f8f8f6' : '#202228';  
g.fillRect(cx - 4, cy - 4, 8, 8);  
g.fillStyle = white ? '#ffffff' : '#7e8899';  
g.fillRect(cx - 3, cy - 3, 4, 2);  
};  
drawMiniPiece(12, 30, true);  
drawMiniPiece(12, 20, true);  
drawMiniPiece(50, 30, false);  
drawMiniPiece(50, 20, false);  
drawMiniPiece(88, 30, true);  
drawMiniPiece(107, 30, false);  
}  
function drawCrownIcon(canvasId, isLit) {  
const c = document.getElementById(canvasId);  
if (!c) return;  
const g = c.getContext('2d');  
g.clearRect(0, 0, 14, 10);  
const rows = [  
'..1........1..',  
'.111..11..111.',  
'.121.1221.121.',  
'.[121112211121](tel:121112211121).',  
'.[122222222221](tel:122222222221).',  
'.[123223322321](tel:123223322321).',  
'.[122222222221](tel:122222222221).',  
'.[111111111111](tel:111111111111).',  
'..[1222222221](tel:1222222221)..',  
'..[1111111111](tel:1111111111)..'  
];  
const palette = isLit  
? { '1': '#1a1204', '2': '#ffd24c', '3': '#ff4d4d' }  
: { '1': '#141a16', '2': '#45544a', '3': '#5b6e62' };  
for (let y = 0; y < 10; y++) {  
for (let x = 0; x < 14; x++) {  
const ch = rows[y][x];  
if (ch !== '.') {  
g.fillStyle = palette[ch];  
g.fillRect(x, y, 1, 1);  
}  
}  
}  
}  
function refreshTitleStats() {  
document.getElementById('stat-wl').textContent = ⁠${saveData.wins}W-${saveData.losses}L⁠;  
document.getElementById('stat-gammon').textContent = String(saveData.gammons);  
document.getElementById('stat-pts').textContent = ⁠${saveData.totalPoints}pt⁠;  
for (let lv = 1; lv <= 4; lv++) {  
drawCrownIcon(⁠crown-${lv}⁠, Boolean(saveData.beatenLevels[lv]));  
}  
refreshResumeButton();  
}  
function refreshResumeButton() {  
const saved = loadOngoingMatch();  
if (saved) {  
elBtnResume.style.display = 'inline-flex';  
const modeLabel = saved.matchTarget > 1  
? ⁠${saved.matchScore.player}-${saved.matchScore.cpu}/${saved.matchTarget}pt⁠  
: 'SINGLE';  
elBtnResume.textContent = ⁠▶ つづきから (Lv.${saved.cpuLevel} ${modeLabel})⁠;  
} else {  
elBtnResume.style.display = 'none';  
}  
}  
function drawRuleDiagram() {  
const c = document.getElementById('rule-canvas');  
const g = c.getContext('2d');  
g.imageSmoothingEnabled = false;  
g.fillStyle = '#1b5e20';  
g.fillRect(0, 0, 130, 52);  
g.fillStyle = '#3b2110';  
g.fillRect(61, 0, 8, 52);  
g.strokeStyle = '#ffd24c';  
g.lineWidth = 2;  
g.beginPath();  
g.moveTo(116, 12);  
g.lineTo(14, 12);  
g.lineTo(14, 40);  
g.lineTo(116, 40);  
g.stroke();  
g.fillStyle = '#ffd24c';  
g.fillRect(112, 36, 2, 8);  
g.fillRect(114, 38, 2, 4);  
g.fillRect(116, 39, 2, 2);  
g.fillStyle = '#ffffff';  
g.font = '6px "Press Start 2P", monospace';  
g.fillText('START', 86, 9);  
g.fillText('GOAL', 88, 49);  
}  
// ============================================================================  
// 13. BGM/SEボタン同期・マッチ開始・つづきから復元 & イベントリスナー  
// ============================================================================  
function syncAudioButtons() {  
const bgmBtns = [document.getElementById('btn-bgm'), document.getElementById('btn-title-bgm')];  
const seBtns = [document.getElementById('btn-se'), document.getElementById('btn-title-se')];  
bgmBtns.forEach(btn => {  
if (!btn) return;  
btn.classList.toggle('is-off', !audio.bgmEnabled);  
});  
seBtns.forEach(btn => {  
if (!btn) return;  
btn.classList.toggle('is-off', !audio.seEnabled);  
});  
}  
function startFreshMatch() {  
audio.unlock();  
audio.select();  
audio.setTrack('game');  
clearOngoingMatch();  
game.matchScore = { player: 0, cpu: 0 };  
game.crawfordUsed = false;  
startSingleBoardGame();  
}  
function startSingleBoardGame() {  
game.state = createInitialState();  
game.turnStartState = null;  
game.moveHistory = [];  
game.legalSequences = [];  
game.activeDice = [];  
game.selectedFrom = null;  
game.hintMove = null;  
game.hintQueue = [];  
game.cpuLastMoves = [];  
game.bannerText = '';  
game.bannerTimer = 0;  
game.confetti = [];  
game.cubeValue = 1;  
game.cubeOwner = 'center';  
if (  
game.matchTarget > 1 &&  
!game.crawfordUsed &&  
(game.matchScore.player === game.matchTarget - 1 || game.matchScore.cpu === game.matchTarget - 1)  
) {  
game.isCrawfordGame = true;  
game.crawfordUsed = true;  
} else {  
game.isCrawfordGame = false;  
}  
game.phase = PHASE.OPENING_IDLE;  
saveOngoingMatch();  
elTitleScreen.style.display = 'none';  
elResultModal.classList.remove('active');  
elDoubleModal.classList.remove('active');  
resizeCanvas();  
updateUI();  
if (game.isCrawfordGame) {  
audio.doubleChime();  
showBanner('CRAWFORD GAME (ダブル不可)', 1350);  
}  
}  
function resumeSavedMatch() {  
const saved = loadOngoingMatch();  
if (!saved) return;  
audio.unlock();  
audio.select();  
audio.setTrack('game');  
game.cpuLevel = saved.cpuLevel || 2;  
game.matchTarget = saved.matchTarget || 1;  
game.matchScore = { ...saved.matchScore };  
game.crawfordUsed = Boolean(saved.crawfordUsed);  
game.isCrawfordGame = Boolean(saved.isCrawfordGame);  
game.cubeValue = saved.cubeValue || 1;  
game.cubeOwner = saved.cubeOwner || 'center';  
game.state = cloneState(saved.state);  
game.turnStartState = saved.turnStartState ? cloneState(saved.turnStartState) : cloneState(saved.state);  
game.moveHistory = (saved.moveHistory || []).map(m => ({ ...m }));  
game.activeDice = (saved.activeDice || []).map(d => ({ ...d }));  
game.cpuLastMoves = (saved.cpuLastMoves || []).map(m => ({ ...m }));  
game.selectedFrom = null;  
game.hintMove = null;  
game.hintQueue = [];  
game.bannerText = '';  
game.bannerTimer = 0;  
game.confetti = [];  
if (saved.phase === PHASE.PLAYER_MOVE && game.activeDice.length > 0) {  
game.phase = PHASE.PLAYER_MOVE;  
const turnDiceVals = game.activeDice.map(d => d.val);  
game.legalSequences = generateLegalSequences(game.turnStartState, turnDiceVals);  
if (game.state.points[25] > 0) {  
game.selectedFrom = 25;  
}  
} else if (saved.phase === PHASE.CPU_THINK) {  
game.phase = PHASE.CPU_THINK;  
} else if (saved.phase === PHASE.OPENING_IDLE) {  
game.phase = PHASE.OPENING_IDLE;  
} else {  
game.phase = PHASE.PLAYER_ROLL_WAIT;  
}  
elTitleScreen.style.display = 'none';  
elResultModal.classList.remove('active');  
elDoubleModal.classList.remove('active');  
resizeCanvas();  
updateUI();  
showBanner('RESUME!', 850);  
if (game.phase === PHASE.CPU_THINK) {  
startCpuTurn();  
}  
}  
document.addEventListener('pointerdown', () => {  
audio.unlock();  
}, { once: true });  
['btn-bgm', 'btn-title-bgm'].forEach(id => {  
document.getElementById(id).addEventListener('click', (e) => {  
e.stopPropagation();  
audio.toggleBgm();  
syncAudioButtons();  
});  
});  
['btn-se', 'btn-title-se'].forEach(id => {  
document.getElementById(id).addEventListener('click', (e) => {  
e.stopPropagation();  
audio.toggleSe();  
syncAudioButtons();  
});  
});  
document.querySelectorAll('.match-option').forEach(opt => {  
opt.addEventListener('click', () => {  
audio.unlock();  
audio.select();  
document.querySelectorAll('.match-option').forEach(el => el.classList.remove('selected'));  
opt.classList.add('selected');  
game.matchTarget = Number(opt.dataset.target) || 1;  
});  
});  
document.querySelectorAll('.level-option').forEach(opt => {  
opt.addEventListener('click', () => {  
audio.unlock();  
audio.select();  
document.querySelectorAll('.level-option').forEach(el => el.classList.remove('selected'));  
opt.classList.add('selected');  
game.cpuLevel = Number(opt.dataset.lv) || 2;  
});  
});  
document.getElementById('btn-start-game').addEventListener('click', startFreshMatch);  
elBtnResume.addEventListener('click', resumeSavedMatch);  
document.getElementById('btn-title-rules').addEventListener('click', () => {  
audio.unlock();  
audio.select();  
elRulesModal.classList.add('active');  
});  
document.getElementById('btn-menu').addEventListener('click', () => {  
audio.select();  
audio.setTrack('title');  
game.hintRequestId++;  
if (game.phase === PHASE.HINT_ANALYZING) {  
game.phase = PHASE.PLAYER_MOVE;  
}  
saveOngoingMatch();  
game.phase = PHASE.TITLE;  
game.confetti = [];  
refreshTitleStats();  
elTitleScreen.style.display = 'flex';  
});  
document.getElementById('btn-rules').addEventListener('click', () => {  
audio.select();  
elRulesModal.classList.add('active');  
});  
elBtnDouble.addEventListener('click', offerPlayerDouble);  
elBtnHint.addEventListener('click', triggerVisualHint);  
elBtnUndo.addEventListener('click', undoPlayerStep);  
elBtnAction.addEventListener('click', () => {  
audio.unlock();  
if (game.phase === PHASE.OPENING_IDLE) {  
executeOpeningRoll();  
} else if (game.phase === PHASE.PLAYER_ROLL_WAIT) {  
executeNormalRoll(true);  
} else if (game.phase === PHASE.PLAYER_MOVE) {  
confirmPlayerTurn();  
}  
});  
document.getElementById('btn-take-double').addEventListener('click', () => {  
audio.doubleChime();  
elDoubleModal.classList.remove('active');  
game.cubeValue *= 2;  
game.cubeOwner = 'player';  
showBanner(⁠TAKE! (×${game.cubeValue})⁠, 950);  
game.phase = PHASE.CPU_THINK;  
saveOngoingMatch();  
updateUI();  
setTimeout(() => {  
if (game.phase === PHASE.CPU_THINK) {  
executeNormalRoll(false);  
}  
}, 650);  
});  
document.getElementById('btn-pass-double').addEventListener('click', () => {  
audio.passBuzzer();  
elDoubleModal.classList.remove('active');  
handleGameOver(false, true);  
});  
const closeRules = () => {  
audio.select();  
elRulesModal.classList.remove('active');  
};  
document.getElementById('btn-close-rules').addEventListener('click', closeRules);  
document.getElementById('btn-close-rules-x').addEventListener('click', closeRules);  
document.getElementById('btn-copy-result').addEventListener('click', (e) => {  
audio.select();  
copyTextToClipboard(game.lastResultShareText);  
e.target.textContent = 'コピー完了！';  
setTimeout(() => {  
e.target.textContent = '結果をコピー';  
}, 1500);  
});  
document.getElementById('btn-next-game').addEventListener('click', (e) => {  
audio.select();  
if (e.target.dataset.mode === 'next') {  
startSingleBoardGame();  
} else {  
startFreshMatch();  
}  
});  
document.getElementById('btn-result-title').addEventListener('click', () => {  
audio.select();  
audio.setTrack('title');  
elResultModal.classList.remove('active');  
game.phase = PHASE.TITLE;  
game.confetti = [];  
refreshTitleStats();  
elTitleScreen.style.display = 'flex';  
});  
let lastFrameTime = performance.now();  
function mainLoop(now) {  
const dt = now - lastFrameTime;  
lastFrameTime = now;  
if (game.bannerTimer > 0) {  
game.bannerTimer = Math.max(0, game.bannerTimer - dt);  
if (game.bannerTimer === 0) {  
game.bannerText = '';  
}  
}  
if (game.phase !== PHASE.TITLE) {  
renderBoard();  
}  
requestAnimationFrame(mainLoop);  
}  
window.addEventListener('resize', resizeCanvas);  
if (window.visualViewport) {  
window.visualViewport.addEventListener('resize', resizeCanvas);  
}  
window.onload = () => {  
drawTitleArt();  
drawRuleDiagram();  
refreshTitleStats();  
syncAudioButtons();  
resizeCanvas();  
lastFrameTime = performance.now();  
requestAnimationFrame(mainLoop);  
};  
</script>  
</body>  
</html>  
