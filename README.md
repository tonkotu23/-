[対戦1.html](https://github.com/user-attachments/files/37033571/1.html)
# -<!DOCTYPE html>
<html lang="ja" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>ユニオンアリーナ 対戦ツール</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            uaBg: '#0f172a',
            uaPanel: '#1e293b',
            uaCard: '#172033',
            uaSky: '#38bdf8',
            uaAmber: '#f59e0b'
          },
          fontFamily: {
            sans: ['Inter', 'Hiragino Kaku Gothic ProN', 'Yu Gothic', 'sans-serif']
          }
        }
      }
    };
  </script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
  <style>
    *, *::before, *::after {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: #0f172a;
      color: #f8fafc;
      font-family: 'Inter', 'Hiragino Kaku Gothic ProN', 'Yu Gothic', sans-serif;
      overscroll-behavior-y: none;
      touch-action: manipulation;
    }

    /* モーダルや非表示要素が絶対に剥き出しにならないための明示的ルール */
    .hidden {
      display: none !important;
    }

    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* カード比率統一 */
    .card-aspect {
      aspect-ratio: 5 / 7;
    }

    /* レスト状態（横向き） */
    .card-rest {
      transform: rotate(90deg) scale(0.84);
      opacity: 0.9;
    }

    /* ドロップハイライト */
    .drop-active {
      outline: 2px solid #38bdf8 !important;
      outline-offset: 2px;
      background-color: rgba(56, 189, 248, 0.18) !important;
      box-shadow: 0 0 14px rgba(56, 189, 248, 0.45);
    }

    /* ドラッグ中のゴースト */
    #drag-ghost {
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      width: 68px;
      aspect-ratio: 5 / 7;
      border-radius: 10px;
      overflow: hidden;
      border: 2px solid #38bdf8;
      box-shadow: 0 14px 28px rgba(0, 0, 0, 0.6);
      transform: translate(-50%, -55%) scale(1.06);
      opacity: 0.95;
    }

    /* 横画面（landscape）プレイマット風切替 */
    .landscape-only {
      display: none;
    }
    .portrait-only {
      display: block;
    }

    @media (orientation: landscape) and (max-height: 600px) {
      .landscape-only {
        display: flex !important;
      }
      .portrait-only {
        display: none !important;
      }
      .board-grid-wrapper {
        display: grid;
        grid-template-columns: 1fr 142px;
        gap: 0.5rem;
        align-items: start;
      }
      .hand-strip {
        padding-top: 0.25rem;
        padding-bottom: 0.25rem;
      }
    }

    /* 安全なモーダル共通スタイル */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(2, 6, 23, 0.86);
      backdrop-filter: blur(4px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 0.75rem;
    }
  </style>
</head>
<body class="min-h-screen bg-uaBg text-slate-100 flex flex-col">

  <!-- ==========================================
       ヘッダー（1人回し切替 / デッキ / 次へ）
  =========================================== -->
  <header class="sticky top-0 z-30 bg-uaPanel/95 backdrop-blur border-b border-slate-700/80 px-2.5 py-2 flex items-center justify-between gap-2">
    <div class="flex items-center gap-2 min-w-0">
      <div class="w-7 h-7 rounded-lg bg-gradient-to-br from-rose-500 to-amber-500 flex items-center justify-center shadow shrink-0">
        <i class="fa-solid fa-layer-group text-xs text-slate-950"></i>
      </div>
      <div class="min-w-0">
        <div class="text-xs font-extrabold tracking-tight truncate">UNION ARENA 対戦ツール</div>
        <div class="flex items-center gap-1.5 text-[10px] text-slate-400">
          <span id="header-seat-label" class="text-uaSky font-bold">P1 操作中</span>
          <span>•</span>
          <span id="header-turn-label">T1</span>
        </div>
      </div>
    </div>

    <div class="flex items-center gap-1.5 shrink-0">
      <button type="button" onclick="toggleSeat()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-100 active:scale-95 transition">
        <i class="fa-solid fa-repeat text-uaSky mr-1"></i>切替
      </button>
      <button type="button" onclick="openDeckModal()" class="px-2.5 py-1.5 rounded-lg bg-uaAmber text-slate-950 text-[11px] font-extrabold active:scale-95 transition shadow">
        <i class="fa-solid fa-clone mr-1"></i>デッキ
      </button>
      <button type="button" onclick="endTurn()" class="px-2.5 py-1.5 rounded-lg bg-uaSky text-slate-950 text-[11px] font-extrabold active:scale-95 transition shadow">
        次へ
      </button>
    </div>
  </header>

  <!-- ==========================================
       メイン盤面エリア
  =========================================== -->
  <main class="flex-1 w-full max-w-4xl mx-auto p-2 flex flex-col gap-2 pb-36">

    <!-- 相手盤面（コンパクト表示） -->
    <section class="bg-uaPanel/60 border border-slate-700/60 rounded-2xl p-2">
      <div class="flex items-center justify-between text-[10px] text-slate-400 mb-1.5 px-1">
        <span class="font-bold text-slate-300" id="opp-label">P2（相手）</span>
        <div class="flex items-center gap-2.5">
          <span>ライフ <b id="opp-life-count" class="text-rose-300">7</b></span>
          <span>山札 <b id="opp-deck-count" class="text-slate-200">36</b></span>
          <span>手札 <b id="opp-hand-count" class="text-uaSky">7</b></span>
          <span>場外 <b id="opp-trash-count" class="text-purple-300">0</b></span>
        </div>
      </div>
      <div class="grid grid-cols-4 gap-1.5 mb-1.5" id="opp-energy-grid"></div>
      <div class="grid grid-cols-4 gap-1.5" id="opp-front-grid"></div>
    </section>

    <!-- 自分盤面（スワイプドロップ対応） -->
    <section class="board-grid-wrapper">
      <div class="flex flex-col gap-2">
        <!-- フロントライン（4枠） -->
        <div class="bg-uaPanel/80 border border-slate-700/80 rounded-2xl p-2">
          <div class="flex items-center justify-between text-[10px] text-slate-400 mb-1 px-1">
            <span class="font-bold text-uaSky">フロントライン</span>
            <span id="own-energy-summary" class="text-[10px] font-bold text-amber-300">エナジー枠: 0/4</span>
          </div>
          <div id="own-front-grid" class="grid grid-cols-4 gap-1.5"></div>
        </div>

        <!-- エナジーライン（4枠） -->
        <div class="bg-uaPanel/80 border border-slate-700/80 rounded-2xl p-2">
          <div class="flex items-center justify-between text-[10px] text-slate-400 mb-1 px-1">
            <span class="font-bold text-amber-300">エナジーライン</span>
            <div class="flex items-center gap-1">
              <button type="button" onclick="activeAll()" class="px-2 py-0.5 rounded bg-slate-800 border border-slate-600 text-[10px] text-slate-200 font-bold active:scale-95">
                全アクティブ
              </button>
              <button type="button" onclick="drawCard()" class="px-2 py-0.5 rounded bg-uaSky/20 border border-uaSky/50 text-[10px] text-uaSky font-bold active:scale-95">
                +1ドロー
              </button>
            </div>
          </div>
          <div id="own-energy-grid" class="grid grid-cols-4 gap-1.5"></div>
        </div>

        <!-- 縦画面用：AP・ライフ・山札・場外・リムーブ -->
        <div class="portrait-only bg-uaPanel/80 border border-slate-700/80 rounded-2xl p-2">
          <div class="flex items-center justify-between mb-1.5 px-1">
            <div class="flex items-center gap-1.5">
              <span class="text-[10px] font-bold text-slate-300">AP</span>
              <span id="ap-text" class="text-xs font-extrabold text-uaAmber">3/3</span>
            </div>
            <div id="ap-line" class="flex items-center gap-1.5"></div>
          </div>
          <div class="grid grid-cols-4 gap-1.5">
            <!-- ライフ -->
            <button type="button" data-drop-zone="life" onclick="openZoneModal('life')" class="relative rounded-xl border border-rose-500/60 bg-uaCard overflow-hidden p-1 flex flex-col items-center justify-center active:scale-95 transition card-aspect">
              <img class="card-back-img absolute inset-0 w-full h-full object-cover pointer-events-none" alt="ライフ裏面">
              <div class="relative z-10 bg-slate-950/75 border border-rose-400/50 rounded-md px-1.5 py-0.5 text-center pointer-events-none">
                <div class="text-[9px] font-bold text-rose-200 leading-none">ライフ</div>
                <div id="zone-count-life" class="text-sm font-extrabold text-white leading-tight">7</div>
              </div>
            </button>
            <!-- 山札 -->
            <button type="button" data-drop-zone="deck" onclick="openZoneModal('deck')" class="relative rounded-xl border border-slate-500/70 bg-uaCard overflow-hidden p-1 flex flex-col items-center justify-center active:scale-95 transition card-aspect">
              <img class="card-back-img absolute inset-0 w-full h-full object-cover pointer-events-none" alt="山札裏面">
              <div class="relative z-10 bg-slate-950/75 border border-slate-400/50 rounded-md px-1.5 py-0.5 text-center pointer-events-none">
                <div class="text-[9px] font-bold text-slate-200 leading-none">山札</div>
                <div id="zone-count-deck" class="text-sm font-extrabold text-white leading-tight">36</div>
              </div>
            </button>
            <!-- 場外 -->
            <button type="button" data-drop-zone="trash" onclick="openZoneModal('trash')" class="rounded-xl border border-purple-500/50 bg-uaCard p-1 flex flex-col items-center justify-center active:scale-95 transition card-aspect">
              <i class="fa-solid fa-skull text-purple-300 text-xs mb-0.5"></i>
              <div class="text-[9px] font-bold text-purple-200">場外</div>
              <div id="zone-count-trash" class="text-sm font-extrabold text-white">0</div>
            </button>
            <!-- リムーブ -->
            <button type="button" data-drop-zone="removed" onclick="openZoneModal('removed')" class="rounded-xl border border-slate-600 bg-uaCard p-1 flex flex-col items-center justify-center active:scale-95 transition card-aspect">
              <i class="fa-solid fa-ban text-slate-400 text-xs mb-0.5"></i>
              <div class="text-[9px] font-bold text-slate-300">リムーブ</div>
              <div id="zone-count-removed" class="text-sm font-extrabold text-white">0</div>
            </button>
          </div>
          <div class="mt-1.5">
            <button type="button" onclick="openZoneModal('life')" class="w-full py-1.5 rounded-xl bg-rose-500/20 border border-rose-500/50 text-rose-200 text-[11px] font-extrabold active:scale-95">
              <i class="fa-solid fa-bolt mr-1"></i>ライフから1枚選ぶ（裏向き一覧）
            </button>
          </div>
        </div>
      </div>

      <!-- 横画面用：右サイドパネル -->
      <aside class="landscape-only flex-col gap-1.5 bg-uaPanel/80 border border-slate-700/80 rounded-2xl p-2">
        <div class="bg-slate-900/70 border border-slate-700 rounded-xl p-1.5 text-center">
          <div class="text-[10px] font-bold text-slate-300 mb-1">AP <span id="ap-text-side" class="text-uaAmber">3/3</span></div>
          <div id="ap-line-side" class="flex justify-center gap-1"></div>
        </div>
        <div class="grid grid-cols-2 gap-1.5">
          <button type="button" data-drop-zone="life" onclick="openZoneModal('life')" class="relative rounded-xl border border-rose-500/60 bg-uaCard overflow-hidden p-1 flex flex-col items-center justify-center active:scale-95 card-aspect">
            <img class="card-back-img absolute inset-0 w-full h-full object-cover pointer-events-none" alt="ライフ裏面">
            <div class="relative z-10 bg-slate-950/75 rounded px-1 py-0.5 text-center pointer-events-none">
              <div class="text-[8px] font-bold text-rose-200 leading-none">ライフ</div>
              <div id="zone-count-life-side" class="text-xs font-extrabold text-white">7</div>
            </div>
          </button>
          <button type="button" data-drop-zone="deck" onclick="openZoneModal('deck')" class="relative rounded-xl border border-slate-500/70 bg-uaCard overflow-hidden p-1 flex flex-col items-center justify-center active:scale-95 card-aspect">
            <img class="card-back-img absolute inset-0 w-full h-full object-cover pointer-events-none" alt="山札裏面">
            <div class="relative z-10 bg-slate-950/75 rounded px-1 py-0.5 text-center pointer-events-none">
              <div class="text-[8px] font-bold text-slate-200 leading-none">山札</div>
              <div id="zone-count-deck-side" class="text-xs font-extrabold text-white">36</div>
            </div>
          </button>
          <button type="button" data-drop-zone="trash" onclick="openZoneModal('trash')" class="rounded-xl border border-purple-500/50 bg-uaCard py-1.5 flex flex-col items-center justify-center active:scale-95">
            <div class="text-[8px] font-bold text-purple-200">場外</div>
            <div id="zone-count-trash-side" class="text-xs font-extrabold text-white">0</div>
          </button>
          <button type="button" data-drop-zone="removed" onclick="openZoneModal('removed')" class="rounded-xl border border-slate-600 bg-uaCard py-1.5 flex flex-col items-center justify-center active:scale-95">
            <div class="text-[8px] font-bold text-slate-300">リムーブ</div>
            <div id="zone-count-removed-side" class="text-xs font-extrabold text-white">0</div>
          </button>
        </div>
        <button type="button" onclick="openZoneModal('life')" class="w-full py-1.5 rounded-lg bg-rose-500/20 border border-rose-500/50 text-[10px] font-bold text-rose-200 active:scale-95">
          ライフ表（選択）
        </button>
      </aside>
    </section>
  </main>

  <!-- ==========================================
       手札エリア（下部固定・クイック操作バー＋上スワイプ移動）
  =========================================== -->
  <footer data-drop-zone="hand" class="hand-strip fixed bottom-0 inset-x-0 z-20 bg-slate-950/95 backdrop-blur border-t border-slate-700/80 px-2 pt-1.5 pb-2">
    <div class="max-w-4xl mx-auto">
      <!-- クイック操作バー（4ボタン横並び） -->
      <div class="grid grid-cols-4 gap-1.5 mb-1.5">
        <button type="button" onclick="drawCard()" class="py-1.5 rounded-xl bg-uaSky/20 border border-uaSky/60 text-sky-200 text-[10px] sm:text-[11px] font-extrabold flex items-center justify-center gap-1 active:scale-95 transition shadow-sm">
          <i class="fa-solid fa-plus text-[9px]"></i>ドロー
        </button>
        <button type="button" onclick="openZoneModal('life')" class="py-1.5 rounded-xl bg-rose-500/25 border border-rose-500/70 text-rose-200 text-[10px] sm:text-[11px] font-extrabold flex items-center justify-center gap-1 active:scale-95 transition shadow-sm">
          <i class="fa-solid fa-bolt text-[9px]"></i>ライフ表
        </button>
        <button type="button" onclick="requestMulligan()" class="py-1.5 rounded-xl bg-uaAmber/20 border border-uaAmber/60 text-amber-200 text-[10px] sm:text-[11px] font-extrabold flex items-center justify-center gap-1 active:scale-95 transition shadow-sm">
          <i class="fa-solid fa-shuffle text-[9px]"></i>マリガン
        </button>
        <button type="button" onclick="requestResetBoard()" class="py-1.5 rounded-xl bg-slate-800 border border-slate-600 text-slate-200 text-[10px] sm:text-[11px] font-extrabold flex items-center justify-center gap-1 active:scale-95 transition shadow-sm">
          <i class="fa-solid fa-rotate-left text-[9px]"></i>リセット
        </button>
      </div>
      <div class="flex items-center justify-between text-[10px] text-slate-400 px-1 mb-1">
        <span class="font-bold text-slate-200">手札 (<span id="hand-count">7</span>)</span>
        <span>上スワイプで盤面へ / タップで操作</span>
      </div>
      <div id="own-hand-list" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5 min-h-[78px]"></div>
    </div>
  </footer>

  <!-- ==========================================
       モーダル1：カード操作ボトムシート（z-[50]）
  =========================================== -->
  <div id="card-sheet" class="hidden fixed inset-0 z-[50] bg-black/60 backdrop-blur-xs flex items-end justify-center" onclick="if(event.target===this) closeCardSheet()">
    <div class="w-full max-w-lg bg-uaPanel border-t border-slate-600 rounded-t-3xl p-4 shadow-2xl" onclick="event.stopPropagation()">
      <div class="w-10 h-1 bg-slate-600 rounded-full mx-auto mb-3"></div>
      <div class="flex items-center gap-3 mb-3">
        <div id="sheet-card-preview" class="w-16 rounded-xl overflow-hidden border border-slate-500 bg-uaCard card-aspect shrink-0"></div>
        <div class="flex-1 grid grid-cols-2 gap-2">
          <button type="button" onclick="toggleRestSelected()" class="py-2.5 rounded-xl bg-uaAmber/20 border border-uaAmber/60 text-amber-200 text-xs font-extrabold active:scale-95">
            <i class="fa-solid fa-rotate-right mr-1"></i>レスト/復帰
          </button>
          <button type="button" onclick="openZoomFromSelected()" class="py-2.5 rounded-xl bg-uaSky/20 border border-uaSky/60 text-sky-200 text-xs font-extrabold active:scale-95">
            <i class="fa-solid fa-magnifying-glass-plus mr-1"></i>拡大表示
          </button>
          <button type="button" id="btn-unraid" onclick="unraidSelected()" class="hidden py-2.5 rounded-xl bg-rose-500/20 border border-rose-500/60 text-rose-200 text-xs font-extrabold active:scale-95">
            <i class="fa-solid fa-layer-group mr-1"></i>レイド解除
          </button>
          <label class="py-2.5 rounded-xl bg-slate-800 border border-slate-600 text-slate-100 text-xs font-extrabold flex items-center justify-center cursor-pointer active:scale-95">
            <i class="fa-solid fa-image mr-1"></i>画像変更
            <input type="file" accept="image/*" class="hidden" onchange="changeSelectedCardImage(event)">
          </label>
        </div>
      </div>

      <div class="grid grid-cols-4 gap-1.5 mb-2">
        <button type="button" onclick="moveSelectedToZone('front')" class="py-2 rounded-xl bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-100 active:scale-95">フロント</button>
        <button type="button" onclick="moveSelectedToZone('energy')" class="py-2 rounded-xl bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-100 active:scale-95">エナジー</button>
        <button type="button" onclick="moveSelectedToZone('hand')" class="py-2 rounded-xl bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-100 active:scale-95">手札</button>
        <button type="button" onclick="moveSelectedToZone('trash')" class="py-2 rounded-xl bg-purple-500/20 border border-purple-500/50 text-[11px] font-bold text-purple-200 active:scale-95">場外</button>
      </div>
      <div class="grid grid-cols-3 gap-1.5">
        <button type="button" onclick="moveSelectedToZone('removed')" class="py-2 rounded-xl bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-300 active:scale-95">リムーブ</button>
        <button type="button" onclick="moveSelectedToZone('deck')" class="py-2 rounded-xl bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-300 active:scale-95">山札戻し</button>
        <button type="button" onclick="closeCardSheet()" class="py-2 rounded-xl bg-slate-700 text-[11px] font-extrabold text-white active:scale-95">閉じる</button>
      </div>
    </div>
  </div>

  <!-- ==========================================
       モーダル2：ゾーン一覧（ライフ・山札・場外・リムーブ）（z-[55]）
  =========================================== -->
  <div id="zone-modal" class="hidden modal-backdrop z-[55]" onclick="if(event.target===this) closeZoneModal()">
    <div class="w-full max-w-2xl max-h-[82vh] bg-uaPanel border border-slate-600 rounded-2xl flex flex-col overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-700 gap-2">
        <h2 id="zone-modal-title" class="text-sm font-extrabold text-white truncate">ゾーン一覧</h2>
        <button type="button" onclick="closeZoneModal()" class="w-8 h-8 rounded-full bg-slate-800 border border-slate-600 text-slate-200 flex items-center justify-center active:scale-95 shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="zone-modal-list" class="p-3 grid grid-cols-4 sm:grid-cols-5 gap-2 overflow-y-auto"></div>
    </div>
  </div>

  <!-- ==========================================
       モーダル3：画像拡大プレビュー / ライフ確認（2コマンドのみ）（z-[70]）
  =========================================== -->
  <div id="zoom-modal" class="hidden modal-backdrop z-[70] flex-col gap-3" onclick="if(event.target===this) closeZoomModal()">
    <button type="button" onclick="closeZoomModal()" class="fixed top-4 right-4 z-10 w-10 h-10 rounded-full bg-slate-800/90 border border-slate-600 text-white flex items-center justify-center active:scale-95">
      <i class="fa-solid fa-xmark"></i>
    </button>
    <div id="zoom-card-wrap" class="w-full max-w-[290px] card-aspect rounded-2xl overflow-hidden border-2 border-slate-600 bg-uaCard shadow-2xl flex items-center justify-center" onclick="event.stopPropagation()"></div>
    <div id="trigger-actions" class="hidden w-full max-w-[300px] grid grid-cols-2 gap-2.5" onclick="event.stopPropagation()">
      <button type="button" onclick="resolveTrigger('trash')" class="py-3 px-2 rounded-xl bg-purple-500 text-white text-xs font-extrabold active:scale-95 shadow">
        トリガーチェック
      </button>
      <button type="button" onclick="resolveTrigger('return')" class="py-3 px-2 rounded-xl bg-rose-500 text-white text-xs font-extrabold active:scale-95 shadow">
        表にして戻す
      </button>
    </div>
  </div>

  <!-- ==========================================
       モーダル4：デッキ編集（画像オンリー・複数追加・裏面変更）（z-[70]）
  =========================================== -->
  <div id="deck-modal" class="hidden modal-backdrop z-[70]" onclick="if(event.target===this) closeDeckModal()">
    <div class="w-full max-w-2xl max-h-[90vh] bg-uaPanel border border-slate-600 rounded-2xl flex flex-col overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
      <!-- ヘッダー -->
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-700 gap-2">
        <div class="flex items-center gap-2 min-w-0">
          <h2 class="text-sm font-extrabold text-white truncate">デッキ編集</h2>
          <span id="deck-seat-badge" class="px-1.5 py-0.5 rounded bg-slate-800 border border-slate-600 text-[10px] font-bold text-uaSky">P1</span>
          <span id="deck-total-badge" class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[11px] font-extrabold">合計 50 / 50 枚</span>
        </div>
        <button type="button" onclick="closeDeckModal()" class="w-8 h-8 rounded-full bg-slate-800 border border-slate-600 text-slate-200 flex items-center justify-center active:scale-95 shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <!-- アクションバー -->
      <div class="p-3 border-b border-slate-700/80 bg-slate-900/50 flex flex-col gap-2">
        <div class="flex items-center gap-2">
          <label class="flex-1 py-2.5 px-3 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 text-xs font-extrabold flex items-center justify-center gap-1.5 cursor-pointer active:scale-95 shadow">
            <i class="fa-solid fa-images"></i>複数画像をまとめて追加
            <input type="file" accept="image/*" multiple class="hidden" onchange="handleBatchImageAdd(event)">
          </label>
          <button type="button" onclick="clearDeckEntries()" class="py-2.5 px-3 rounded-xl bg-slate-800 border border-slate-600 text-slate-300 text-xs font-bold active:scale-95">
            全消去
          </button>
        </div>

        <!-- カード裏面画像設定 -->
        <div class="flex items-center justify-between gap-2 bg-uaCard border border-slate-700/80 rounded-xl px-2.5 py-1.5">
          <div class="flex items-center gap-2 min-w-0">
            <img id="deck-back-preview" class="w-8 h-11 rounded object-cover border border-slate-600 shrink-0" alt="裏面プレビュー">
            <span class="text-[11px] font-bold text-slate-300 truncate">カード裏面画像</span>
          </div>
          <div class="flex items-center gap-1.5 shrink-0">
            <label class="px-2.5 py-1.5 rounded-lg bg-slate-800 border border-slate-600 text-[11px] font-bold text-slate-100 cursor-pointer active:scale-95">
              裏面画像を変更
              <input type="file" accept="image/*" class="hidden" onchange="handleCardBackChange(event)">
            </label>
            <button type="button" onclick="resetCardBackImage()" class="px-2 py-1.5 rounded-lg bg-slate-800/70 border border-slate-700 text-[10px] font-bold text-slate-400 active:scale-95">
              戻す
            </button>
          </div>
        </div>
      </div>

      <!-- カード画像グリッド -->
      <div id="deck-grid" class="flex-1 p-3 grid grid-cols-3 sm:grid-cols-4 gap-2 overflow-y-auto"></div>

      <!-- フッター -->
      <div class="p-3 border-t border-slate-700 bg-slate-900/60 grid grid-cols-2 gap-2">
        <button type="button" onclick="closeDeckModal()" class="py-2.5 rounded-xl bg-slate-700 text-white text-xs font-extrabold active:scale-95">
          キャンセル
        </button>
        <button type="button" onclick="applyDeckChanges()" class="py-2.5 rounded-xl bg-uaSky text-slate-950 text-xs font-extrabold active:scale-95 shadow">
          デッキを反映
        </button>
      </div>
    </div>
  </div>

  <!-- ==========================================
       モーダル5：カスタム確認モーダル（マリガン・リセット用）（z-[80]）
  =========================================== -->
  <div id="confirm-modal" class="hidden modal-backdrop z-[80]" onclick="if(event.target===this) closeConfirmModal()">
    <div class="w-full max-w-xs bg-uaPanel border border-slate-600 rounded-2xl p-4 shadow-2xl flex flex-col gap-3" onclick="event.stopPropagation()">
      <div class="flex items-center gap-2">
        <div class="w-8 h-8 rounded-full bg-uaAmber/20 border border-uaAmber/50 flex items-center justify-center text-uaAmber shrink-0">
          <i class="fa-solid fa-circle-question text-sm"></i>
        </div>
        <h3 id="confirm-modal-title" class="text-sm font-extrabold text-white">確認</h3>
      </div>
      <p id="confirm-modal-message" class="text-xs text-slate-300 leading-relaxed"></p>
      <div class="grid grid-cols-2 gap-2 pt-1">
        <button type="button" onclick="closeConfirmModal()" class="py-2 rounded-xl bg-slate-700 text-slate-100 text-xs font-extrabold active:scale-95">
          キャンセル
        </button>
        <button type="button" id="confirm-modal-ok-btn" class="py-2 rounded-xl bg-uaSky text-slate-950 text-xs font-extrabold active:scale-95 shadow">
          実行する
        </button>
      </div>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toast" class="hidden fixed top-14 left-1/2 -translate-x-1/2 z-[90] px-4 py-2 rounded-full bg-slate-900/95 border border-slate-600 text-xs font-bold text-white shadow-xl pointer-events-none whitespace-nowrap"></div>

  <script>
    // ==========================================
    // 定数・赤い「UNION ARENA」公式風カード裏面SVG
    // ==========================================
    const DEFAULT_CARD_BACK_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 280">
      <defs>
        <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#dc2626"/>
          <stop offset="50%" stop-color="#b91c1c"/>
          <stop offset="100%" stop-color="#7f1d1d"/>
        </linearGradient>
        <radialGradient id="glow" cx="50%" cy="48%" r="42%">
          <stop offset="0%" stop-color="#fde68a" stop-opacity="0.85"/>
          <stop offset="45%" stop-color="#f97316" stop-opacity="0.35"/>
          <stop offset="100%" stop-color="#dc2626" stop-opacity="0"/>
        </radialGradient>
      </defs>
      <rect width="200" height="280" rx="14" fill="#3b0a0a"/>
      <rect x="6" y="6" width="188" height="268" rx="10" fill="url(#bg)"/>
      <polygon points="6,6 92,6 6,84" fill="#991b1b" opacity="0.85"/>
      <polygon points="24,6 64,46 6,54" fill="#ef4444" opacity="0.45"/>
      <polygon points="108,6 194,6 194,76" fill="#7f1d1d" opacity="0.9"/>
      <polygon points="154,6 194,40 162,92" fill="#f87171" opacity="0.35"/>
      <polygon points="6,196 106,274 6,274" fill="#991b1b" opacity="0.9"/>
      <polygon points="6,214 58,274 6,274" fill="#ef4444" opacity="0.45"/>
      <polygon points="100,274 194,174 194,274" fill="#7f1d1d" opacity="0.85"/>
      <polygon points="6,82 194,6 194,14 6,90" fill="#ffffff" opacity="0.92"/>
      <polygon points="6,194 194,264 194,270 6,200" fill="#ffffff" opacity="0.92"/>
      <circle cx="100" cy="136" r="76" fill="url(#glow)"/>
      <text x="100" y="114" text-anchor="middle" fill="#ffffff" font-family="Inter,Arial,sans-serif" font-size="8.5" font-weight="800" letter-spacing="1.4">TRADING CARD GAME</text>
      <text x="100" y="142" text-anchor="middle" fill="#ffffff" stroke="#1f2937" stroke-width="3.2" paint-order="stroke" font-family="Inter,Arial,sans-serif" font-size="31" font-weight="900" letter-spacing="0.5">UNION</text>
      <text x="100" y="168" text-anchor="middle" fill="#ffffff" stroke="#1f2937" stroke-width="3.2" paint-order="stroke" font-family="Inter,Arial,sans-serif" font-size="29" font-weight="900" letter-spacing="0.5">ARENA</text>
      <text x="100" y="182" text-anchor="middle" fill="#fef2f2" font-family="Inter,Arial,sans-serif" font-size="9" font-weight="700" letter-spacing="1.2">ユニオンアリーナ</text>
    </svg>`;

    const DEFAULT_CARD_BACK_IMAGE = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(DEFAULT_CARD_BACK_SVG);
    const CARD_BACK_STORAGE_KEY = 'ua_card_back_image';
    let CARD_BACK_IMAGE = DEFAULT_CARD_BACK_IMAGE;

    // ==========================================
    // アプリ状態
    // ==========================================
    let mySeat = 'p1';
    let turnCount = 1;
    let selectedRef = null;
    let pendingTriggerIndex = null;
    let suppressClickUntil = 0;
    let confirmCallback = null;
    let uidCounter = 1;

    const deckEntriesBySeat = { p1: [], p2: [] };
    let tempDeckEntries = [];

    const gameState = {
      p1: createEmptyBoard(),
      p2: createEmptyBoard()
    };

    function createEmptyBoard() {
      return {
        ap: 3,
        maxAp: 3,
        front: [null, null, null, null],
        energy: [null, null, null, null],
        hand: [],
        life: [],
        deck: [],
        trash: [],
        removed: []
      };
    }

    function nextId(prefix = 'c') {
      return `${prefix}_${uidCounter++}_${Math.random().toString(36).slice(2, 6)}`;
    }

    // 文字なしのカラフルなサンプルカード画像（SVG Data URL）
    function makeSampleCardSvg(bg1, bg2, accent, shapeType = 0) {
      let motif = '';
      if (shapeType % 3 === 0) {
        motif = `<circle cx="100" cy="108" r="50" fill="${accent}" opacity="0.28"/>
                 <circle cx="100" cy="108" r="30" fill="${accent}" opacity="0.65"/>`;
      } else if (shapeType % 3 === 1) {
        motif = `<polygon points="100,48 152,140 48,140" fill="${accent}" opacity="0.35"/>
                 <polygon points="100,68 134,132 66,132" fill="${accent}" opacity="0.7"/>`;
      } else {
        motif = `<rect x="58" y="64" width="84" height="84" rx="18" transform="rotate(45 100 106)" fill="${accent}" opacity="0.32"/>
                 <rect x="74" y="80" width="52" height="52" rx="10" transform="rotate(45 100 106)" fill="${accent}" opacity="0.68"/>`;
      }

      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 280">
        <defs>
          <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="${bg1}"/>
            <stop offset="100%" stop-color="${bg2}"/>
          </linearGradient>
        </defs>
        <rect width="200" height="280" rx="14" fill="#0f172a"/>
        <rect x="7" y="7" width="186" height="266" rx="10" fill="url(#g)"/>
        <rect x="16" y="18" width="168" height="176" rx="8" fill="#0f172a" opacity="0.32"/>
        ${motif}
        <rect x="16" y="206" width="168" height="50" rx="8" fill="#0f172a" opacity="0.42"/>
        <circle cx="38" cy="231" r="10" fill="${accent}" opacity="0.8"/>
        <rect x="58" y="224" width="110" height="14" rx="7" fill="${accent}" opacity="0.35"/>
      </svg>`;
      return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    function createSampleEntries(isP1) {
      const palette = isP1
        ? [
            ['#0284c7', '#1e3a8a', '#38bdf8'],
            ['#0ea5e9', '#312e81', '#7dd3fc'],
            ['#2563eb', '#0f172a', '#60a5fa'],
            ['#0891b2', '#164e63', '#22d3ee'],
            ['#4f46e5', '#1e1b4b', '#818cf8'],
            ['#0d9488', '#134e4a', '#2dd4bf'],
            ['#0369a1', '#0c4a6e', '#38bdf8'],
            ['#1d4ed8', '#1e293b', '#93c5fd'],
            ['#0f766e', '#0f172a', '#5eead4'],
            ['#3b82f6', '#1e3a8a', '#bfdbfe'],
            ['#06b6d4', '#1e3a8a', '#67e8f9'],
            ['#6366f1', '#0f172a', '#a5b4fc'],
            ['#0284c7', '#134e4a', '#7dd3fc']
          ]
        : [
            ['#e11d48', '#4c0519', '#fb7185'],
            ['#f97316', '#431407', '#fdba74'],
            ['#d97706', '#451a03', '#fcd34d'],
            ['#dc2626', '#450a0a', '#fca5a5'],
            ['#c026d3', '#4a044e', '#f0abfc'],
            ['#ea580c', '#1c1917', '#fb923c'],
            ['#be123c', '#312e81', '#fda4af'],
            ['#9333ea', '#3b0764', '#d8b4fe'],
            ['#b91c1c', '#0f172a', '#f87171'],
            ['#ca8a04', '#422006', '#fde047'],
            ['#db2777', '#500724', '#f472b6'],
            ['#e11d48', '#1e293b', '#fda4af'],
            ['#f59e0b', '#7c2d12', '#fef08a']
          ];

      // 合計50枚（4枚×12種 + 2枚×1種）
      return palette.map((p, idx) => ({
        id: nextId('entry'),
        count: idx < 12 ? 4 : 2,
        img: makeSampleCardSvg(p[0], p[1], p[2], idx)
      }));
    }

    function shuffle(arr) {
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function setupDeckForSeat(seat, entries) {
      const b = createEmptyBoard();
      const cards = [];
      entries.forEach(entry => {
        const cnt = Math.max(0, Math.min(4, Number(entry.count) || 0));
        for (let i = 0; i < cnt; i++) {
          cards.push({
            id: nextId(seat),
            img: entry.img || '',
            rest: false,
            under: []
          });
        }
      });
      shuffle(cards);

      b.life = cards.splice(0, 7);
      b.hand = cards.splice(0, 7);
      b.deck = cards;
      gameState[seat] = b;
    }

    // ==========================================
    // 裏面画像の保存・読み込み
    // ==========================================
    function loadSavedCardBack() {
      try {
        const saved = localStorage.getItem(CARD_BACK_STORAGE_KEY);
        if (saved && saved.startsWith('data:image/')) {
          CARD_BACK_IMAGE = saved;
        }
      } catch (e) {
        console.warn('Card back load skipped:', e);
      }
    }

    function applyCardBackImagesToUI() {
      document.querySelectorAll('.card-back-img').forEach(img => {
        img.src = CARD_BACK_IMAGE;
      });
      const preview = document.getElementById('deck-back-preview');
      if (preview) preview.src = CARD_BACK_IMAGE;
    }

    window.handleCardBackChange = async (event) => {
      const file = event.target.files && event.target.files[0];
      event.target.value = '';
      if (!file) return;
      const dataUrl = await readAndResizeImageFile(file, 420, 0.84);
      if (!dataUrl) return;
      CARD_BACK_IMAGE = dataUrl;
      try {
        localStorage.setItem(CARD_BACK_STORAGE_KEY, dataUrl);
      } catch (e) {
        console.warn('Card back save skipped:', e);
      }
      applyCardBackImagesToUI();
      render();
      showToast('裏面画像を変更しました');
    };

    window.resetCardBackImage = () => {
      CARD_BACK_IMAGE = DEFAULT_CARD_BACK_IMAGE;
      try {
        localStorage.removeItem(CARD_BACK_STORAGE_KEY);
      } catch (e) {}
      applyCardBackImagesToUI();
      render();
      showToast('裏面画像を初期デザインに戻しました');
    };

    function readAndResizeImageFile(file, maxW = 360, quality = 0.82) {
      return new Promise((resolve) => {
        try {
          const reader = new FileReader();
          reader.onerror = () => resolve(null);
          reader.onload = (e) => {
            const img = new Image();
            img.onerror = () => resolve(e.target.result || null);
            img.onload = () => {
              const scale = img.width > maxW ? maxW / img.width : 1;
              const canvas = document.createElement('canvas');
              canvas.width = Math.max(1, Math.round(img.width * scale));
              canvas.height = Math.max(1, Math.round(img.height * scale));
              const ctx = canvas.getContext('2d');
              ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
              resolve(canvas.toDataURL('image/jpeg', quality));
            };
            img.src = e.target.result;
          };
          reader.readAsDataURL(file);
        } catch (err) {
          resolve(null);
        }
      });
    }

    // ==========================================
    // 盤面描画
    // ==========================================
    function render() {
      const oppSeat = mySeat === 'p1' ? 'p2' : 'p1';
      const own = gameState[mySeat];
      const opp = gameState[oppSeat];

      document.getElementById('header-seat-label').textContent = `${mySeat.toUpperCase()} 操作中`;
      document.getElementById('header-turn-label').textContent = `T${turnCount}`;
      document.getElementById('opp-label').textContent = `${oppSeat.toUpperCase()}（相手）`;
      document.getElementById('opp-life-count').textContent = opp.life.length;
      document.getElementById('opp-deck-count').textContent = opp.deck.length;
      document.getElementById('opp-hand-count').textContent = opp.hand.length;
      document.getElementById('opp-trash-count').textContent = opp.trash.length;

      // 相手フロント・エナジー
      renderSlotGrid('opp-front-grid', opp.front, 'front', false);
      renderSlotGrid('opp-energy-grid', opp.energy, 'energy', false);

      // 自分フロント・エナジー
      renderSlotGrid('own-front-grid', own.front, 'front', true);
      renderSlotGrid('own-energy-grid', own.energy, 'energy', true);

      const energyCount = own.energy.filter(Boolean).length;
      document.getElementById('own-energy-summary').textContent = `エナジー枠: ${energyCount}/4`;

      // ゾーン枚数
      ['life', 'deck', 'trash', 'removed'].forEach(z => {
        const el = document.getElementById(`zone-count-${z}`);
        const elSide = document.getElementById(`zone-count-${z}-side`);
        if (el) el.textContent = own[z].length;
        if (elSide) elSide.textContent = own[z].length;
      });

      // AP描画
      renderApLine('ap-line', own.ap, own.maxAp);
      renderApLine('ap-line-side', own.ap, own.maxAp);
      document.getElementById('ap-text').textContent = `${own.ap}/${own.maxAp}`;
      document.getElementById('ap-text-side').textContent = `${own.ap}/${own.maxAp}`;

      // 手札描画
      document.getElementById('hand-count').textContent = own.hand.length;
      const handEl = document.getElementById('own-hand-list');
      handEl.innerHTML = '';
      own.hand.forEach((card, idx) => {
        const el = createCardElement(card, 'hand', idx, true, 'w-[56px] shrink-0 card-aspect');
        handEl.appendChild(el);
      });

      applyCardBackImagesToUI();
    }

    function renderApLine(containerId, ap, maxAp) {
      const wrap = document.getElementById(containerId);
      if (!wrap) return;
      wrap.innerHTML = '';
      for (let i = 0; i < maxAp; i++) {
        const active = i < ap;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `w-6 h-6 rounded-full border text-[10px] font-extrabold transition active:scale-90 ${
          active ? 'bg-uaAmber border-amber-300 text-slate-950 shadow' : 'bg-slate-800 border-slate-600 text-slate-500'
        }`;
        btn.textContent = 'AP';
        btn.onclick = () => {
          const b = gameState[mySeat];
          b.ap = active ? Math.max(0, b.ap - 1) : Math.min(b.maxAp, b.ap + 1);
          render();
        };
        wrap.appendChild(btn);
      }
    }

    function renderSlotGrid(containerId, slots, zone, isOwn) {
      const grid = document.getElementById(containerId);
      grid.innerHTML = '';
      slots.forEach((card, idx) => {
        const slot = document.createElement('div');
        slot.className = 'rounded-xl border border-dashed border-slate-700/90 bg-slate-900/50 card-aspect flex items-center justify-center relative overflow-hidden p-0.5';
        if (isOwn) {
          slot.setAttribute('data-drop-zone', zone);
          slot.setAttribute('data-drop-index', String(idx));
        }
        if (card) {
          slot.appendChild(createCardElement(card, zone, idx, isOwn, 'w-full h-full'));
        }
        grid.appendChild(slot);
      });
    }

    function createCardElement(card, zone, index, isOwn, extraClass = '', forceBack = false) {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = `relative rounded-xl border border-slate-600/90 bg-uaCard overflow-hidden shadow-md transition ${card.rest ? 'card-rest' : ''} ${extraClass}`;

      const stackCount = 1 + (card.under ? card.under.length : 0);
      const displayImg = forceBack ? CARD_BACK_IMAGE : card.img;

      const imgHtml = displayImg
        ? `<img src="${displayImg}" draggable="false" class="w-full h-full object-cover pointer-events-none" alt="card">`
        : `<div class="w-full h-full flex items-center justify-center text-slate-500 text-lg pointer-events-none"><i class="fa-regular fa-image"></i></div>`;

      // レイド時のみ最小限の重なり枚数バッジ（x2など）を表示
      const badgeHtml = !forceBack && stackCount > 1
        ? `<span class="absolute top-1 right-1 px-1.5 py-0.5 rounded bg-rose-500/95 text-white text-[10px] font-extrabold leading-none shadow pointer-events-none">x${stackCount}</span>`
        : '';

      btn.innerHTML = `${imgHtml}${badgeHtml}`;

      if (isOwn && !forceBack) {
        attachDragListeners(btn, zone, index, card);
        btn.addEventListener('click', (e) => {
          if (Date.now() < suppressClickUntil) {
            e.preventDefault();
            return;
          }
          openCardSheet(zone, index);
        });
      } else if (isOwn && zone === 'life' && forceBack) {
        // ライフ一覧から好きな1枚をタップ → 表向き拡大モーダル（トリガーチェック / 表にして戻す）
        btn.addEventListener('click', () => {
          closeZoneModal();
          openLifeCardCheck(index);
        });
      } else {
        btn.addEventListener('click', () => openZoomModal(displayImg, false));
      }

      return btn;
    }

    // ==========================================
    // スワイプ（ドラッグ＆ドロップ）移動 & レイド重ね
    // ==========================================
    let dragState = null;

    function attachDragListeners(el, zone, index, card) {
      el.addEventListener('pointerdown', (e) => {
        if (e.button !== undefined && e.button !== 0) return;
        dragState = {
          zone,
          index,
          card,
          startX: e.clientX,
          startY: e.clientY,
          dragging: false,
          ghost: null,
          hoverEl: null
        };
      });
    }

    window.addEventListener('pointermove', (e) => {
      if (!dragState) return;
      const dx = e.clientX - dragState.startX;
      const dy = e.clientY - dragState.startY;
      const dist = Math.hypot(dx, dy);

      if (!dragState.dragging) {
        // 手札は上方向へのスワイプ時のみ移動開始（左右は横スクロールを優先）
        if (dragState.zone === 'hand') {
          if (Math.abs(dx) > 14 && Math.abs(dx) > Math.abs(dy)) {
            dragState = null;
            return;
          }
          if (dy < -12) {
            dragState.dragging = true;
          } else {
            return;
          }
        } else {
          if (dist > 10) {
            dragState.dragging = true;
          } else {
            return;
          }
        }

        const ghost = document.createElement('div');
        ghost.id = 'drag-ghost';
        ghost.innerHTML = dragState.card.img
          ? `<img src="${dragState.card.img}" class="w-full h-full object-cover">`
          : `<div class="w-full h-full bg-uaCard"></div>`;
        document.body.appendChild(ghost);
        dragState.ghost = ghost;
      }

      if (dragState.dragging && dragState.ghost) {
        dragState.ghost.style.left = `${e.clientX}px`;
        dragState.ghost.style.top = `${e.clientY}px`;

        const elUnder = document.elementFromPoint(e.clientX, e.clientY);
        const target = elUnder ? elUnder.closest('[data-drop-zone]') : null;
        if (dragState.hoverEl !== target) {
          if (dragState.hoverEl) dragState.hoverEl.classList.remove('drop-active');
          dragState.hoverEl = target;
          if (target) target.classList.add('drop-active');
        }
      }
    }, { passive: true });

    window.addEventListener('pointerup', () => {
      if (!dragState) return;
      const st = dragState;
      dragState = null;

      if (st.hoverEl) st.hoverEl.classList.remove('drop-active');
      if (st.ghost) st.ghost.remove();

      if (!st.dragging) return;
      suppressClickUntil = Date.now() + 260;

      if (!st.hoverEl) return;
      const destZone = st.hoverEl.getAttribute('data-drop-zone');
      const destIndexAttr = st.hoverEl.getAttribute('data-drop-index');
      const destIndex = destIndexAttr !== null ? Number(destIndexAttr) : null;

      executeCardMove(st.zone, st.index, destZone, destIndex);
    });

    function executeCardMove(fromZone, fromIndex, toZone, toIndex) {
      const b = gameState[mySeat];
      if (fromZone === toZone && fromIndex === toIndex) return;

      let card;
      if (fromZone === 'front' || fromZone === 'energy') {
        card = b[fromZone][fromIndex];
        if (!card) return;
        b[fromZone][fromIndex] = null;
      } else {
        card = b[fromZone][fromIndex];
        if (!card) return;
        b[fromZone].splice(fromIndex, 1);
      }

      const isToBoard = (toZone === 'front' || toZone === 'energy');
      const isFromBoard = (fromZone === 'front' || fromZone === 'energy');

      if (fromZone === 'hand' && isToBoard) {
        // 手札から盤面（フロント・エナジー）へ出した時は基本的にレスト状態（横向き）
        card.rest = true;
      } else if (isFromBoard && isToBoard) {
        // 盤面から盤面の別枠へ移動した場合は、現在のアクティブ/レスト状態をそのまま維持
      } else {
        card.rest = false;
      }

      if (isToBoard) {
        const idx = toIndex !== null ? toIndex : b[toZone].findIndex(s => s === null);
        if (idx === -1 || idx === undefined) {
          card.rest = false;
          b.hand.push(card);
          showToast('空き枠がないため手札に戻しました');
        } else if (b[toZone][idx]) {
          // 既存カード上にドロップ → レイド（重ねる）
          const base = b[toZone][idx];
          card.under = [...(card.under || []), { ...base, under: [] }, ...(base.under || [])];
          b[toZone][idx] = card;
          showToast('レイドしました！');
        } else {
          b[toZone][idx] = card;
        }
      } else {
        b[toZone].push(card);
      }

      render();
    }

    // ==========================================
    // 基本操作（ターン切替・ドロー・全アクティブ・ライフ確認）
    // ==========================================
    window.toggleSeat = () => {
      mySeat = mySeat === 'p1' ? 'p2' : 'p1';
      render();
      showToast(`${mySeat.toUpperCase()} の盤面に切り替えました`);
    };

    window.endTurn = () => {
      // ターンを終了するプレイヤーの盤面もすべてアクティブにする
      const endingBoard = gameState[mySeat];
      endingBoard.front.forEach(c => {
        if (c && c.rest) c.rest = false;
      });
      endingBoard.energy.forEach(c => {
        if (c && c.rest) c.rest = false;
      });

      turnCount++;
      mySeat = mySeat === 'p1' ? 'p2' : 'p1';
      const b = gameState[mySeat];
      b.ap = b.maxAp;
      // 次のターンを開始するプレイヤーのレストカードをすべてアクティブにする
      b.front.forEach(c => {
        if (c && c.rest) c.rest = false;
      });
      b.energy.forEach(c => {
        if (c && c.rest) c.rest = false;
      });
      if (b.deck.length > 0) b.hand.push(b.deck.pop());
      render();
      showToast(`ターン${turnCount}（${mySeat.toUpperCase()}：両プレイヤー全アクティブ）`);
    };

    window.activeAll = () => {
      const b = gameState[mySeat];
      b.front.forEach(c => { if (c) c.rest = false; });
      b.energy.forEach(c => { if (c) c.rest = false; });
      b.ap = b.maxAp;
      render();
      showToast('全アクティブ・AP回復');
    };

    window.drawCard = () => {
      const b = gameState[mySeat];
      if (b.deck.length === 0) return showToast('山札が0枚です');
      b.hand.push(b.deck.pop());
      render();
      showToast('1枚ドローしました');
    };

    // ライフから選んだ1枚を表向きで拡大表示（コマンドは2つのみ）
    window.openLifeCardCheck = (index) => {
      const b = gameState[mySeat];
      const card = b.life[index];
      if (!card) return showToast('カードが見つかりません');
      pendingTriggerIndex = index;
      openZoomModal(card.img, true);
    };

    window.resolveTrigger = (action) => {
      if (pendingTriggerIndex === null) return closeZoomModal();
      const b = gameState[mySeat];
      const idx = pendingTriggerIndex;
      pendingTriggerIndex = null;

      if (action === 'trash') {
        // トリガーチェック：表を見て場外に置く
        const card = b.life[idx];
        if (card) {
          b.life.splice(idx, 1);
          card.rest = false;
          b.trash.push(card);
          showToast('トリガーチェック（場外に置きました）');
        }
      } else {
        // 表にして戻す：元のライフ位置に戻す
        showToast('表を確認してライフに戻しました');
      }
      render();
      closeZoomModal();
    };

    // ==========================================
    // カスタム確認モーダル（confirm()代替）
    // ==========================================
    function openConfirmModal(title, message, okLabel, okClass, onConfirm) {
      document.getElementById('confirm-modal-title').textContent = title;
      document.getElementById('confirm-modal-message').textContent = message;
      const okBtn = document.getElementById('confirm-modal-ok-btn');
      okBtn.textContent = okLabel || '実行する';
      okBtn.className = `py-2 rounded-xl text-xs font-extrabold active:scale-95 shadow ${okClass || 'bg-uaSky text-slate-950'}`;
      confirmCallback = onConfirm;
      okBtn.onclick = () => {
        const fn = confirmCallback;
        closeConfirmModal();
        if (typeof fn === 'function') fn();
      };
      document.getElementById('confirm-modal').classList.remove('hidden');
    }

    window.closeConfirmModal = () => {
      confirmCallback = null;
      document.getElementById('confirm-modal').classList.add('hidden');
    };

    // マリガン
    window.requestMulligan = () => {
      openConfirmModal(
        `マリガン（${mySeat.toUpperCase()}）`,
        '現在の手札をすべて山札に戻してシャッフルし、新たに7枚引き直しますか？',
        'マリガンする',
        'bg-uaAmber text-slate-950',
        () => {
          const b = gameState[mySeat];
          while (b.hand.length > 0) {
            const c = b.hand.pop();
            c.rest = false;
            c.under = [];
            b.deck.push(c);
          }
          shuffle(b.deck);
          const drawCount = Math.min(7, b.deck.length);
          for (let i = 0; i < drawCount; i++) {
            b.hand.push(b.deck.pop());
          }
          render();
          showToast(`マリガン完了（手札${drawCount}枚）`);
        }
      );
    };

    // リセット（レイド下敷きもすべて分解して山札へ → シャッフル → ライフ7・手札7・山札36）
    window.requestResetBoard = () => {
      openConfirmModal(
        `盤面リセット（${mySeat.toUpperCase()}）`,
        '盤面のカードをすべて山札に戻してシャッフルし、初期状態（ライフ7・手札7）に戻しますか？',
        'リセットする',
        'bg-rose-500 text-white',
        () => {
          const b = gameState[mySeat];
          const allCards = [];

          const collect = (card) => {
            if (!card) return;
            if (Array.isArray(card.under) && card.under.length > 0) {
              card.under.forEach(u => collect(u));
            }
            allCards.push({ id: card.id, img: card.img || '', rest: false, under: [] });
          };

          b.front.forEach(collect);
          b.energy.forEach(collect);
          b.hand.forEach(collect);
          b.life.forEach(collect);
          b.deck.forEach(collect);
          b.trash.forEach(collect);
          b.removed.forEach(collect);

          shuffle(allCards);

          const nextBoard = createEmptyBoard();
          nextBoard.life = allCards.splice(0, 7);
          nextBoard.hand = allCards.splice(0, 7);
          nextBoard.deck = allCards;
          gameState[mySeat] = nextBoard;

          render();
          showToast(`${mySeat.toUpperCase()} をリセットしました（ライフ7・手札7）`);
        }
      );
    };

    // ==========================================
    // カード操作ボトムシート
    // ==========================================
    window.openCardSheet = (zone, index) => {
      const card = gameState[mySeat][zone][index];
      if (!card) return;
      selectedRef = { zone, index };

      document.getElementById('sheet-card-preview').innerHTML = card.img
        ? `<img src="${card.img}" class="w-full h-full object-cover">`
        : `<div class="w-full h-full flex items-center justify-center text-slate-500"><i class="fa-regular fa-image"></i></div>`;

      const unraidBtn = document.getElementById('btn-unraid');
      unraidBtn.classList.toggle('hidden', !(card.under && card.under.length > 0));

      document.getElementById('card-sheet').classList.remove('hidden');
    };

    window.closeCardSheet = () => {
      selectedRef = null;
      document.getElementById('card-sheet').classList.add('hidden');
    };

    window.toggleRestSelected = () => {
      if (!selectedRef) return;
      const card = gameState[mySeat][selectedRef.zone][selectedRef.index];
      if (!card) return;
      card.rest = !card.rest;
      render();
      closeCardSheet();
    };

    window.unraidSelected = () => {
      if (!selectedRef) return;
      const b = gameState[mySeat];
      const card = b[selectedRef.zone][selectedRef.index];
      if (!card || !card.under || card.under.length === 0) return;
      const popped = card.under.shift();
      b.hand.push({ ...popped, rest: false, under: [] });
      render();
      closeCardSheet();
      showToast('下敷きのカードを手札に戻しました');
    };

    window.changeSelectedCardImage = async (event) => {
      const file = event.target.files && event.target.files[0];
      event.target.value = '';
      if (!file || !selectedRef) return;
      const dataUrl = await readAndResizeImageFile(file, 360, 0.82);
      if (!dataUrl) return;
      const card = gameState[mySeat][selectedRef.zone][selectedRef.index];
      if (card) card.img = dataUrl;
      render();
      closeCardSheet();
      showToast('画像を個別変更しました');
    };

    window.moveSelectedToZone = (destZone) => {
      if (!selectedRef) return;
      const { zone, index } = selectedRef;
      closeCardSheet();
      executeCardMove(zone, index, destZone, null);
    };

    // ==========================================
    // 拡大表示 / ライフ確認モーダル
    // ==========================================
    window.openZoomModal = (imgSrc, isLifeCheck = false) => {
      const wrap = document.getElementById('zoom-card-wrap');
      wrap.innerHTML = imgSrc
        ? `<img src="${imgSrc}" class="w-full h-full object-cover" alt="zoom">`
        : `<i class="fa-regular fa-image text-5xl text-slate-500"></i>`;

      document.getElementById('trigger-actions').classList.toggle('hidden', !isLifeCheck);
      document.getElementById('zoom-modal').classList.remove('hidden');
    };

    window.openZoomFromSelected = () => {
      if (!selectedRef) return;
      const card = gameState[mySeat][selectedRef.zone][selectedRef.index];
      if (card) openZoomModal(card.img, false);
    };

    window.closeZoomModal = () => {
      pendingTriggerIndex = null;
      document.getElementById('trigger-actions').classList.add('hidden');
      document.getElementById('zoom-modal').classList.add('hidden');
    };

    // ==========================================
    // ゾーン一覧モーダル
    // ==========================================
    window.openZoneModal = (zone) => {
      const labels = { life: 'ライフ（1枚選択）', deck: '山札（裏向き）', trash: '場外', removed: 'リムーブ' };
      const arr = gameState[mySeat][zone];
      const forceBack = zone === 'life' || zone === 'deck';

      document.getElementById('zone-modal-title').textContent = `${labels[zone] || zone} (${arr.length})`;
      const list = document.getElementById('zone-modal-list');
      list.innerHTML = '';

      if (arr.length === 0) {
        list.innerHTML = '<div class="col-span-4 text-center text-xs text-slate-500 py-8">カードなし</div>';
      } else {
        arr.forEach((card, idx) => {
          list.appendChild(createCardElement(card, zone, idx, true, 'w-full card-aspect', forceBack));
        });
      }

      document.getElementById('zone-modal').classList.remove('hidden');
    };

    window.closeZoneModal = () => {
      document.getElementById('zone-modal').classList.add('hidden');
    };

    // ==========================================
    // デッキ編集モーダル（画像のみ・複数追加）
    // ==========================================
    window.openDeckModal = () => {
      tempDeckEntries = deckEntriesBySeat[mySeat].map(e => ({ ...e }));
      document.getElementById('deck-seat-badge').textContent = mySeat.toUpperCase();
      applyCardBackImagesToUI();
      renderDeckGrid();
      document.getElementById('deck-modal').classList.remove('hidden');
    };

    window.closeDeckModal = () => {
      document.getElementById('deck-modal').classList.add('hidden');
    };

    function renderDeckGrid() {
      const total = tempDeckEntries.reduce((sum, e) => sum + (Number(e.count) || 0), 0);
      const badge = document.getElementById('deck-total-badge');
      badge.textContent = `合計 ${total} / 50 枚`;
      badge.className = total === 50
        ? 'px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[11px] font-extrabold'
        : total > 50
          ? 'px-2 py-0.5 rounded bg-rose-500/20 text-rose-300 text-[11px] font-extrabold'
          : 'px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[11px] font-extrabold';

      const grid = document.getElementById('deck-grid');
      grid.innerHTML = '';

      if (tempDeckEntries.length === 0) {
        grid.innerHTML = '<div class="col-span-3 sm:col-span-4 text-center text-xs text-slate-400 py-10">「複数画像をまとめて追加」からカード画像を選んでください</div>';
        return;
      }

      tempDeckEntries.forEach((entry, idx) => {
        const tile = document.createElement('div');
        tile.className = 'bg-slate-900/80 border border-slate-700 rounded-xl p-1.5 flex flex-col gap-1.5';
        tile.innerHTML = `
          <label class="relative block w-full card-aspect rounded-lg overflow-hidden border border-slate-600 bg-uaCard cursor-pointer">
            <img src="${entry.img}" class="w-full h-full object-cover" alt="deck-card">
            <input type="file" accept="image/*" class="hidden" onchange="replaceDeckEntryImage(event, ${idx})">
          </label>
          <div class="flex items-center justify-between gap-1">
            <button type="button" onclick="adjustDeckEntryCount(${idx}, -1)" class="w-7 h-7 rounded-lg bg-slate-800 border border-slate-600 text-slate-100 text-sm font-extrabold active:scale-90">－</button>
            <span class="text-xs font-extrabold text-white">${entry.count}</span>
            <button type="button" onclick="adjustDeckEntryCount(${idx}, 1)" class="w-7 h-7 rounded-lg bg-slate-800 border border-slate-600 text-slate-100 text-sm font-extrabold active:scale-90">＋</button>
          </div>
        `;
        grid.appendChild(tile);
      });
    }

    window.handleBatchImageAdd = async (event) => {
      const files = Array.from(event.target.files || []);
      event.target.value = '';
      if (files.length === 0) return;

      showToast(`${files.length}枚を読み込み中...`);
      for (const file of files) {
        const dataUrl = await readAndResizeImageFile(file, 360, 0.82);
        if (dataUrl) {
          tempDeckEntries.push({
            id: nextId('entry'),
            count: 4,
            img: dataUrl
          });
        }
      }
      renderDeckGrid();
      showToast(`${files.length}種を各4枚で追加しました`);
    };

    window.replaceDeckEntryImage = async (event, idx) => {
      const file = event.target.files && event.target.files[0];
      event.target.value = '';
      if (!file || !tempDeckEntries[idx]) return;
      const dataUrl = await readAndResizeImageFile(file, 360, 0.82);
      if (!dataUrl) return;
      tempDeckEntries[idx].img = dataUrl;
      renderDeckGrid();
      showToast('この枠の画像を変更しました');
    };

    window.adjustDeckEntryCount = (idx, delta) => {
      const entry = tempDeckEntries[idx];
      if (!entry) return;
      const next = entry.count + delta;
      if (next <= 0) {
        tempDeckEntries.splice(idx, 1);
      } else {
        entry.count = Math.min(4, next);
      }
      renderDeckGrid();
    };

    window.clearDeckEntries = () => {
      tempDeckEntries = [];
      renderDeckGrid();
    };

    window.applyDeckChanges = () => {
      const total = tempDeckEntries.reduce((sum, e) => sum + (Number(e.count) || 0), 0);
      if (total === 0) return showToast('カードが1枚もありません');
      deckEntriesBySeat[mySeat] = tempDeckEntries.map(e => ({ ...e }));
      setupDeckForSeat(mySeat, deckEntriesBySeat[mySeat]);
      closeDeckModal();
      render();
      showToast(`${mySeat.toUpperCase()} のデッキを反映しました（${total}枚）`);
    };

    // ==========================================
    // トースト通知・Escapeキー対応
    // ==========================================
    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast');
      if (!el) return;
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('hidden'), 1900);
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeConfirmModal();
        closeZoomModal();
        closeCardSheet();
        closeZoneModal();
        closeDeckModal();
      }
    });

    // ==========================================
    // 安全な起動処理
    // ==========================================
    document.addEventListener('DOMContentLoaded', () => {
      try {
        loadSavedCardBack();
        deckEntriesBySeat.p1 = createSampleEntries(true);
        deckEntriesBySeat.p2 = createSampleEntries(false);
        setupDeckForSeat('p1', deckEntriesBySeat.p1);
        setupDeckForSeat('p2', deckEntriesBySeat.p2);
        render();
      } catch (err) {
        console.error('Initialization error:', err);
        showToast('起動エラーが発生しました');
      }
    });
  </script>
</body>
</html>
