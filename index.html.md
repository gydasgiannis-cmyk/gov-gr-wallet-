<!DOCTYPE html>  
<html lang="el">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />  
  <!-- iOS Add to Home Screen meta tags -->  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />  
  <meta name="apple-mobile-web-app-title" content="gov.gr Wallet" />  
  <meta name="theme-color" content="#002460" />  
  <title>gov.gr Wallet — Demo</title>  
  
  <!-- Tailwind CSS -->  
  <script src="https://cdn.tailwindcss.com"></script>  
  
  <style>  
    /* Clean Greek-supporting system sans-serif stack */  
    html, body {  
      margin: 0;  
      padding: 0;  
      width: 100%;  
      height: 100%;  
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;  
      background-color: #081120;  
      overflow: hidden;  
      -webkit-tap-highlight-color: transparent;  
    }  
  
    /* Full-bleed on iPhone, centered phone frame on desktop */  
    .phone-shell {  
      position: relative;  
      width: 100%;  
      height: 100%;  
      background: linear-gradient(180deg, #002460 0%, #002d6b 55%, #00357a 100%);  
      overflow: hidden;  
      display: flex;  
      flex-direction: column;  
    }  
  
    @media (min-width: 480px) {  
      body {  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        background: radial-gradient(circle at 50% 25%, #16305a 0%, #081120 72%);  
      }  
      .phone-shell {  
        width: 390px;  
        height: 844px;  
        max-height: 96vh;  
        border-radius: 44px;  
        box-shadow: 0 30px 90px rgba(0, 0, 0, 0.75), 0 0 0 10px #111827, 0 0 0 12px #374151;  
      }  
    }  
  
    /* Safe area insets */  
    .safe-top {  
      padding-top: max(env(safe-area-inset-top), 14px);  
    }  
    .safe-bottom {  
      padding-bottom: max(env(safe-area-inset-bottom), 18px);  
    }  
  
    /* Home background: deep navy gradient + curved dotted halftone wave */  
    .bg-home {  
      background-color: #002460;  
      background-image:  
        radial-gradient(circle at 82% 28%, rgba(0, 128, 224, 0.28) 0%, transparent 55%),  
        url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='390' height='340' viewBox='0 0 390 340'%3E%3Cg fill='%23007ee5' fill-opacity='0.48'%3E%3Ccircle cx='12' cy='210' r='1.4'/%3E%3Ccircle cx='28' cy='205' r='1.6'/%3E%3Ccircle cx='44' cy='201' r='1.7'/%3E%3Ccircle cx='60' cy='198' r='1.8'/%3E%3Ccircle cx='76' cy='196' r='1.9'/%3E%3Ccircle cx='92' cy='195' r='2.0'/%3E%3Ccircle cx='108' cy='195' r='2.0'/%3E%3Ccircle cx='124' cy='197' r='2.1'/%3E%3Ccircle cx='140' cy='201' r='2.2'/%3E%3Ccircle cx='156' cy='206' r='2.2'/%3E%3Ccircle cx='172' cy='212' r='2.2'/%3E%3Ccircle cx='188' cy='218' r='2.2'/%3E%3Ccircle cx='204' cy='223' r='2.1'/%3E%3Ccircle cx='220' cy='227' r='2.1'/%3E%3Ccircle cx='236' cy='229' r='2.0'/%3E%3Ccircle cx='252' cy='229' r='1.9'/%3E%3Ccircle cx='268' cy='227' r='1.9'/%3E%3Ccircle cx='284' cy='222' r='1.8'/%3E%3Ccircle cx='300' cy='216' r='1.8'/%3E%3Ccircle cx='316' cy='208' r='1.7'/%3E%3Ccircle cx='332' cy='199' r='1.6'/%3E%3Ccircle cx='348' cy='190' r='1.5'/%3E%3Ccircle cx='364' cy='181' r='1.4'/%3E%3Ccircle cx='380' cy='173' r='1.3'/%3E%3Ccircle cx='20' cy='228' r='1.3'/%3E%3Ccircle cx='36' cy='223' r='1.5'/%3E%3Ccircle cx='52' cy='219' r='1.6'/%3E%3Ccircle cx='68' cy='216' r='1.8'/%3E%3Ccircle cx='84' cy='214' r='1.9'/%3E%3Ccircle cx='100' cy='213' r='2.0'/%3E%3Ccircle cx='116' cy='214' r='2.1'/%3E%3Ccircle cx='132' cy='217' r='2.2'/%3E%3Ccircle cx='148' cy='222' r='2.2'/%3E%3Ccircle cx='164' cy='228' r='2.3'/%3E%3Ccircle cx='180' cy='234' r='2.3'/%3E%3Ccircle cx='196' cy='240' r='2.2'/%3E%3Ccircle cx='212' cy='245' r='2.1'/%3E%3Ccircle cx='228' cy='248' r='2.0'/%3E%3Ccircle cx='244' cy='249' r='1.9'/%3E%3Ccircle cx='260' cy='248' r='1.8'/%3E%3Ccircle cx='276' cy='244' r='1.8'/%3E%3Ccircle cx='292' cy='238' r='1.7'/%3E%3Ccircle cx='308' cy='230' r='1.6'/%3E%3Ccircle cx='324' cy='221' r='1.5'/%3E%3Ccircle cx='340' cy='212' r='1.4'/%3E%3Ccircle cx='356' cy='203' r='1.3'/%3E%3Ccircle cx='372' cy='195' r='1.2'/%3E%3Ccircle cx='14' cy='246' r='1.1'/%3E%3Ccircle cx='30' cy='241' r='1.2'/%3E%3Ccircle cx='46' cy='237' r='1.3'/%3E%3Ccircle cx='62' cy='234' r='1.5'/%3E%3Ccircle cx='78' cy='232' r='1.6'/%3E%3Ccircle cx='94' cy='231' r='1.7'/%3E%3Ccircle cx='110' cy='232' r='1.8'/%3E%3Ccircle cx='126' cy='235' r='1.9'/%3E%3Ccircle cx='142' cy='240' r='2.0'/%3E%3Ccircle cx='158' cy='246' r='2.0'/%3E%3Ccircle cx='174' cy='252' r='2.0'/%3E%3Ccircle cx='190' cy='258' r='1.9'/%3E%3Ccircle cx='206' cy='263' r='1.8'/%3E%3Ccircle cx='222' cy='266' r='1.7'/%3E%3Ccircle cx='238' cy='266' r='1.6'/%3E%3Ccircle cx='254' cy='264' r='1.5'/%3E%3Ccircle cx='270' cy='259' r='1.4'/%3E%3Ccircle cx='286' cy='252' r='1.3'/%3E%3Ccircle cx='302' cy='244' r='1.2'/%3E%3Ccircle cx='318' cy='235' r='1.1'/%3E%3C/g%3E%3C/svg%3E"),  
        linear-gradient(180deg, #002460 0%, #002c6a 50%, #00357a 100%);  
      background-repeat: no-repeat, no-repeat, no-repeat;  
      background-position: top right, center 44px, center;  
      background-size: 100% 420px, 100% 340px, 100% 100%;  
    }  
  
    /* Hide scrollbars cleanly */  
    .no-scrollbar::-webkit-scrollbar { display: none; }  
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }  
  
    /* Carousel */  
    .carousel-track {  
      display: flex;  
      overflow-x: auto;  
      scroll-snap-type: x mandatory;  
      scroll-behavior: smooth;  
      gap: 12px;  
      padding: 0 16px;  
    }  
    .carousel-card {  
      flex: 0 0 100%;  
      scroll-snap-align: center;  
      border-radius: 14px;  
      position: relative;  
      overflow: hidden;  
      min-height: 196px;  
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.32);  
      background-color: #ffffff;  
      transition: transform 0.14s ease;  
    }  
    .carousel-card:active {  
      transform: scale(0.985);  
    }  
  
    /* Vertical wavy guilloché SVG + faint Greek Coat of Arms watermark for card top halves */  
    .card-top-watermark {  
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='360' height='108' viewBox='0 0 360 108'%3E%3Cg fill='none' stroke='%23ffffff' stroke-opacity='0.26' stroke-width='0.9'%3E%3Cpath d='M52 -10 Q72 20 52 54 T52 118'/%3E%3Cpath d='M59 -10 Q79 20 59 54 T59 118'/%3E%3Cpath d='M66 -10 Q86 20 66 54 T66 118'/%3E%3Cpath d='M73 -10 Q93 20 73 54 T73 118'/%3E%3Cpath d='M98 -10 Q78 24 100 58 T95 118'/%3E%3Cpath d='M105 -10 Q85 24 107 58 T102 118'/%3E%3Cpath d='M112 -10 Q92 24 114 58 T109 118'/%3E%3Cpath d='M280 -10 Q300 20 280 54 T280 118'/%3E%3Cpath d='M287 -10 Q307 20 287 54 T287 118'/%3E%3Cpath d='M294 -10 Q314 20 294 54 T294 118'/%3E%3Cpath d='M322 -10 Q302 22 325 56 T320 118'/%3E%3Cpath d='M329 -10 Q309 22 332 56 T327 118'/%3E%3Cpath d='M336 -10 Q316 22 339 56 T334 118'/%3E%3C/g%3E%3Cg transform='translate(198,52)' fill='none' stroke='%23ffffff' stroke-opacity='0.24' stroke-width='1.5'%3E%3Cpath d='M-24 -36 H24 V2 C24 22 0 36 0 36 C0 36 -24 22 -24 2 Z'/%3E%3Crect x='-5' y='-34' width='10' height='66' fill='%23ffffff' fill-opacity='0.14' stroke='none'/%3E%3Crect x='-22' y='-8' width='44' height='10' fill='%23ffffff' fill-opacity='0.14' stroke='none'/%3E%3Cpath d='M-36 -20 C-44 6 -34 32 -12 40' stroke-width='1.8'/%3E%3Cpath d='M36 -20 C44 6 34 32 12 40' stroke-width='1.8'/%3E%3C/g%3E%3C/svg%3E");  
      background-size: cover;  
      background-position: center;  
    }  
  
    /* Tabular numbers for ID & License codes */  
    .tabular-code {  
      font-variant-numeric: tabular-nums;  
      letter-spacing: 0.02em;  
    }  
  
    /* Detail view deep navy gradient */  
    .detail-body-navy {  
      background: linear-gradient(180deg, #003377 0%, #002863 55%, #00205b 100%);  
    }  
  
    /* Screen transitions */  
    .screen {  
      position: absolute;  
      inset: 0;  
      display: flex;  
      flex-direction: column;  
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.22s ease;  
    }  
    .screen.hidden-right {  
      transform: translateX(100%);  
      pointer-events: none;  
      opacity: 0;  
    }  
    .screen.active {  
      transform: translateX(0);  
      pointer-events: auto;  
      opacity: 1;  
    }  
  
    /* Side Drawer */  
    .drawer-backdrop {  
      position: absolute;  
      inset: 0;  
      background: rgba(0, 12, 30, 0.58);  
      opacity: 0;  
      pointer-events: none;  
      transition: opacity 0.24s ease;  
      z-index: 40;  
    }  
    .drawer-backdrop.open {  
      opacity: 1;  
      pointer-events: auto;  
    }  
    .drawer-panel {  
      position: absolute;  
      top: 0;  
      left: 0;  
      bottom: 0;  
      width: 82%;  
      max-width: 318px;  
      background: linear-gradient(180deg, #002b60 0%, #001f49 100%);  
      transform: translateX(-100%);  
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);  
      z-index: 50;  
      display: flex;  
      flex-direction: column;  
      box-shadow: 6px 0 30px rgba(0, 0, 0, 0.45);  
    }  
    .drawer-panel.open {  
      transform: translateX(0);  
    }  
  
    /* Form inputs inside Edit Modal */  
    .modal-input {  
      width: 100%;  
      background: rgba(255, 255, 255, 0.12);  
      border: 1px solid rgba(168, 196, 229, 0.45);  
      border-radius: 10px;  
      padding: 9px 12px;  
      color: #ffffff;  
      font-size: 15px;  
      outline: none;  
    }  
    .modal-input:focus {  
      border-color: #00a3e0;  
      background: rgba(0, 163, 224, 0.18);  
    }  
    .modal-label {  
      display: block;  
      font-size: 11px;  
      text-transform: uppercase;  
      letter-spacing: 0.06em;  
      color: #9ec5f0;  
      margin-bottom: 4px;  
      font-weight: 600;  
    }  
  </style>  
</head>  
<body>  
  <div class="phone-shell" id="app">  
  
    <!-- ==================== 1. HOME SCREEN ==================== -->  
    <div id="screen-home" class="screen active bg-home">  
      <!-- Top Header -->  
      <header class="safe-top px-4 pb-3 flex items-center justify-between shrink-0 z-10">  
        <div class="flex items-center gap-3">  
          <button onclick="openDrawer()" aria-label="Μενού" class="p-1.5 -ml-1.5 rounded-full active:bg-white/10">  
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.2" stroke-linecap="round">  
              <line x1="3" y1="6" x2="21" y2="6" />  
              <line x1="3" y1="12" x2="21" y2="12" />  
              <line x1="3" y1="18" x2="21" y2="18" />  
            </svg>  
          </button>  
          <div class="flex items-center gap-1.5">  
            <div class="flex items-baseline font-extrabold tracking-tight leading-none text-[24px]">  
              <span class="text-white">gov</span><span class="text-[#00a3e0]">.gr</span>  
            </div>  
            <span class="bg-[#dc1e3e] text-white text-[10px] font-bold px-1.5 py-0.5 rounded-[4px] uppercase tracking-wide leading-none">demo</span>  
          </div>  
        </div>  
  
        <div class="flex items-center gap-3">  
          <button onclick="showDemoModal()" class="flex items-center gap-1.5 active:opacity-80">  
            <span class="w-8 h-8 rounded-full bg-white flex items-center justify-center shadow-sm">  
              <svg width="21" height="21" viewBox="0 0 24 24" fill="none">  
                <circle cx="12" cy="12" r="10" fill="#00a3e0"/>  
                <rect x="6" y="8" width="12" height="8" rx="4" fill="#ffffff"/>  
                <circle cx="9.5" cy="12" r="1.4" fill="#003476"/>  
                <circle cx="14.5" cy="12" r="1.4" fill="#003476"/>  
                <path d="M12 4.5V7" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>  
              </svg>  
            </span>  
            <span class="text-white font-semibold text-[14.5px] tracking-tight">mAIgov</span>  
          </button>  
  
          <button onclick="openScreen('screen-messages')" aria-label="Μηνύματα" class="w-9 h-9 rounded-full bg-white flex items-center justify-center shadow-sm active:scale-95 transition">  
            <svg width="18" height="18" viewBox="0 0 24 24" fill="#003476">  
              <path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/>  
            </svg>  
          </button>  
        </div>  
      </header>  
  
      <!-- Scrollable Home Content -->  
      <main class="flex-1 overflow-y-auto no-scrollbar pb-24">  
        <!-- Swipeable Card Carousel -->  
        <div class="mt-2">  
          <div id="carousel-track" class="carousel-track no-scrollbar">  
            <!-- Card 1: Δελτίο Ταυτότητας -->  
            <div onclick="openDetail('id')" class="carousel-card flex flex-col cursor-pointer">  
              <div class="card-top-watermark bg-[#689cd0] px-4 pt-3.5 h-[104px] relative shrink-0">  
                <span class="text-white text-[17.5px] font-normal tracking-tight">Δελτίο Ταυτότητας</span>  
              </div>  
              <div class="bg-white px-4 py-3.5 flex-1 flex flex-col justify-center">  
                <div id="home-id-number" class="text-[#1a202c] text-[28px] font-bold tabular-code leading-tight">AB123456</div>  
                <div class="text-[#718096] text-[13.5px] mt-1">  
                  Ημ. Έκδοσης: <span id="home-id-date">2025-04-29</span>  
                </div>  
              </div>  
              <div class="absolute right-4 top-[54px] w-[92px] h-[110px] rounded-[12px] overflow-hidden bg-white shadow-[0_6px_18px_rgba(0,0,0,0.18)] border border-white">  
                <img id="home-id-photo" src="" alt="Φωτογραφία Ταυτότητας" class="w-full h-full object-cover" />  
              </div>  
            </div>  
  
            <!-- Card 2: Άδεια Οδήγησης -->  
            <div onclick="openDetail('license')" class="carousel-card flex flex-col cursor-pointer">  
              <div class="card-top-watermark bg-[#d29b9a] px-4 pt-3.5 h-[104px] relative shrink-0">  
                <span class="text-white text-[17.5px] font-normal tracking-tight">Άδεια Οδήγησης</span>  
              </div>  
              <div class="bg-white px-4 py-3.5 flex-1 flex flex-col justify-center">  
                <div id="home-license-number" class="text-[#1a202c] text-[28px] font-bold tabular-code leading-tight">130467892</div>  
                <div class="text-[#718096] text-[13.5px] mt-1">  
                  Ισχύς μέχρι: <span id="home-license-expiry">2035-04-29</span>  
                </div>  
              </div>  
              <div class="absolute right-4 top-[54px] w-[92px] h-[110px] rounded-[12px] overflow-hidden bg-white shadow-[0_6px_18px_rgba(0,0,0,0.18)] border border-white">  
                <img id="home-license-photo" src="" alt="Φωτογραφία Άδειας" class="w-full h-full object-cover" />  
              </div>  
            </div>  
          </div>  
  
          <!-- Pagination Dots -->  
          <div class="flex items-center justify-center gap-2 mt-3">  
            <span id="dot-0" class="w-2 h-2 rounded-full bg-white transition-all"></span>  
            <span id="dot-1" class="w-2 h-2 rounded-full bg-white/40 transition-all"></span>  
          </div>  
        </div>  
  
        <!-- Προσωπικός Αριθμός Toggle Card -->  
        <div class="px-4 mt-5">  
          <div class="rounded-[12px] border border-white/25 bg-[#002a60]/65 px-4 py-3.5 flex items-center justify-between">  
            <div>  
              <div class="text-white text-[16px] font-medium">Προσωπικός Αριθμός</div>  
              <div id="pa-value" class="text-[#00a3e0] text-[14px] font-semibold tracking-widest mt-0.5 hidden">123-456-789-01</div>  
            </div>  
            <button onclick="togglePersonalNumber()" class="p-1.5 rounded-full active:bg-white/10" aria-label="Εμφάνιση ή απόκρυψη">  
              <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">  
                <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>  
                <circle cx="12" cy="12" r="3"/>  
              </svg>  
            </button>  
          </div>  
        </div>  
  
        <!-- Section: My wallet -->  
        <section class="mt-6 px-4">  
          <div class="flex items-center justify-between mb-3">  
            <h2 class="text-white text-[17px] font-medium">My wallet</h2>  
            <button onclick="showDemoModal()" class="text-[#a8c4e5] text-[14px] flex items-center gap-1 active:opacity-70">  
              <span>Προβολή</span>  
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><polyline points="9 18 15 12 9 6"/></svg>  
            </button>  
          </div>  
          <div class="flex gap-3 overflow-x-auto no-scrollbar">  
            <button onclick="showDemoModal()" class="flex flex-col items-center gap-1.5 shrink-0 active:scale-95 transition">  
              <div class="w-[74px] h-[74px] rounded-[14px] bg-white flex items-center justify-center shadow-md">  
                <svg width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="#003476" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">  
                  <path d="M2 9a3 3 0 0 1 0 6v2a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2v-2a3 3 0 0 1 0-6V7a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2Z"/>  
                  <path d="M13 5v2"/><path d="M13 17v2"/><path d="M13 11v2"/>  
                </svg>  
              </div>  
              <span class="text-white text-[12px] font-medium">Εισιτήρια</span>  
            </button>  
            <div class="w-[74px] h-[74px] rounded-[14px] bg-[#0a3c7d]/45 border border-white/10 shrink-0"></div>  
            <div class="w-[74px] h-[74px] rounded-[14px] bg-[#0a3c7d]/45 border border-white/10 shrink-0"></div>  
            <div class="w-[74px] h-[74px] rounded-[14px] bg-[#0a3c7d]/45 border border-white/10 shrink-0"></div>  
          </div>  
        </section>  
  
        <!-- Section: Η θυρίδα μου -->  
        <section class="mt-6 px-4">  
          <div class="flex items-center justify-between mb-3">  
            <h2 class="text-white text-[17px] font-medium">Η θυρίδα μου</h2>  
            <button onclick="showDemoModal()" class="text-[#a8c4e5] text-[14px] flex items-center gap-1 active:opacity-70">  
              <span>Προβολή</span>  
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><polyline points="9 18 15 12 9 6"/></svg>  
            </button>  
          </div>  
          <div class="flex gap-3 overflow-x-auto no-scrollbar">  
            <button onclick="showDemoModal()" class="w-[156px] h-[112px] rounded-[14px] bg-[#0e4082]/75 border border-white/15 p-3.5 text-left flex flex-col justify-between shrink-0 active:bg-[#0e4082]">  
              <div class="text-white text-[13.5px] font-medium leading-snug">Ψηφιακή Βεβαίωση Εγγράφου</div>  
              <div class="text-[#a8c4e5] text-[11.5px]">05/03/2025, 10:49</div>  
            </button>  
            <div class="w-[156px] h-[112px] rounded-[14px] bg-[#0a3c7d]/45 border border-white/10 shrink-0"></div>  
          </div>  
        </section>  
  
        <!-- Section: Επίκαιρες υπηρεσίες -->  
        <section class="mt-6 px-4">  
          <div class="flex items-center justify-between mb-3">  
            <h2 class="text-white text-[17px] font-medium">Επίκαιρες υπηρεσίες</h2>  
            <button onclick="showDemoModal()" class="text-[#a8c4e5] text-[14px] flex items-center gap-1 active:opacity-70">  
              <span>Όλες οι υπηρεσίες</span>  
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><polyline points="9 18 15 12 9 6"/></svg>  
            </button>  
          </div>  
          <div class="flex gap-3 overflow-x-auto no-scrollbar">  
            <button onclick="showDemoModal()" class="w-[156px] h-[102px] rounded-[14px] bg-[#0e4082]/75 border border-white/15 p-3.5 text-left shrink-0 active:bg-[#0e4082]">  
              <div class="text-white text-[13.5px] font-medium leading-snug">1. Έκδοση<br/>Προσωπικού Αριθμού</div>  
            </button>  
            <div class="w-[156px] h-[102px] rounded-[14px] bg-[#0a3c7d]/45 border border-white/10 shrink-0"></div>  
          </div>  
        </section>  
  
        <!-- Footer -->  
        <footer class="mt-8 px-4 text-center pb-4">  
          <button onclick="showDemoModal()" class="text-[#56a8e8] text-[13px] underline underline-offset-2">Πολιτική Προστασίας Προσωπικών Δεδομένων</button>  
          <div class="text-[#a8c4e5]/85 text-[12.5px] mt-1">Έκδοση εφαρμογής : 3.6.6 (100)</div>  
        </footer>  
      </main>  
  
      <!-- Floating Action Button (+) -->  
      <button onclick="openEditModal()" aria-label="Επεξεργασία στοιχείων" class="absolute right-5 bottom-7 safe-bottom w-[58px] h-[58px] rounded-full bg-[#00a3e0] shadow-xl flex items-center justify-center active:scale-95 transition z-20" style="box-shadow: 0 8px 20px rgba(0, 163, 224, 0.45);">  
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round">  
          <line x1="12" y1="5" x2="12" y2="19"/>  
          <line x1="5" y1="12" x2="19" y2="12"/>  
        </svg>  
      </button>  
    </div>  
  
    <!-- ==================== 2. SIDE DRAWER MENU ==================== -->  
    <div id="drawer-backdrop" class="drawer-backdrop" onclick="closeDrawer()"></div>  
    <aside id="drawer-panel" class="drawer-panel safe-top safe-bottom">  
      <div class="px-5 pt-3 pb-4 flex items-center gap-3.5">  
        <div class="w-12 h-12 rounded-full overflow-hidden border-2 border-white/25 bg-gray-200 shrink-0">  
          <img id="drawer-avatar" src="" alt="Avatar" class="w-full h-full object-cover" />  
        </div>  
        <div class="text-white font-semibold text-[15px] leading-tight uppercase" id="drawer-fullname">  
          ΠΕΤΡΟΣ<br/>ΠΑΠΑΔΟΠΟΥΛΟΣ  
        </div>  
      </div>  
  
      <div class="px-5 pb-5 grid grid-cols-2 gap-2.5">  
        <button onclick="closeDrawer(); showDemoModal();" class="bg-[#009fe3] text-white text-[13.5px] font-medium py-2.5 rounded-[8px] active:opacity-85">Η θυρίδα μου</button>  
        <button onclick="closeDrawer(); openEditModal();" class="border border-[#009fe3] text-[#7ed3ff] text-[13.5px] font-medium py-2.5 rounded-[8px] active:bg-white/10">Το προφίλ μου</button>  
      </div>  
  
      <nav class="flex-1 overflow-y-auto no-scrollbar px-5 divide-y divide-white/15">  
        <button onclick="closeDrawer()" class="w-full py-3.5 flex items-center justify-between text-white text-[15px] active:opacity-70">  
          <span>Αρχική</span>  
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"><polyline points="9 18 15 12 9 6"/></svg>  
        </button>  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-3.5 flex items-center justify-between text-white text-[15px] active:opacity-70">  
          <span>Όλες οι υπηρεσίες</span>  
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"><polyline points="9 18 15 12 9 6"/></svg>  
        </button>  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-3.5 flex items-center justify-between text-white text-[15px] active:opacity-70">  
          <span>Συχνές ερωτήσεις</span>  
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#a8c4e5" stroke-width="2" stroke-linecap="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>  
        </button>  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-3.5 flex items-center justify-between text-white text-[15px] active:opacity-70">  
          <span>Επικοινωνία</span>  
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#a8c4e5" stroke-width="2" stroke-linecap="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>  
        </button>  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-3.5 flex items-center justify-between text-white text-[15px] active:opacity-70">  
          <span>Επικοινωνία για τα εισιτήρια</span>  
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#a8c4e5" stroke-width="2" stroke-linecap="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>  
        </button>  
      </nav>  
  
      <div class="px-5 pt-4 space-y-2.5">  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-2.5 px-4 rounded-[8px] border border-white/55 text-white text-[15px] font-medium flex items-center gap-3 active:bg-white/10">  
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="1.9"><path d="M2 9a3 3 0 0 1 0 6v2a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2v-2a3 3 0 0 1 0-6V7a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2Z"/></svg>  
          <span>Εισιτήρια</span>  
        </button>  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-2.5 px-4 rounded-[8px] border border-white/55 text-white text-[15px] font-medium flex items-center gap-3 active:bg-white/10">  
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="1.9"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>  
          <span>Έλεγχος Εγγράφου</span>  
        </button>  
        <button onclick="closeDrawer(); showDemoModal();" class="w-full py-2.5 px-4 rounded-[8px] border border-white/55 text-white text-[15px] font-medium flex items-center gap-3 active:bg-white/10">  
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="1.9"><circle cx="12" cy="12" r="9" stroke-dasharray="3 3"/><text x="12" y="15.5" text-anchor="middle" fill="#ffffff" font-size="8.5" font-weight="700" stroke="none">18+</text></svg>  
          <span>Επαλήθευση Ηλικίας</span>  
        </button>  
  
        <div class="pt-2 flex items-center gap-3">  
          <button onclick="closeDrawer(); showDemoModal();" class="flex-1 bg-[#dc1e3e] text-white py-3 px-4 rounded-[8px] text-[15px] font-semibold flex items-center gap-3 active:opacity-85 shadow-md">  
            <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2" stroke-linejoin="round"><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>  
            <span>Μήνυμα 112</span>  
          </button>  
          <button onclick="closeDrawer(); showDemoModal();" aria-label="Αποσύνδεση" class="p-3 rounded-[8px] text-white active:bg-white/10">  
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>  
          </button>  
        </div>  
      </div>  
    </aside>  
  
    <!-- ==================== 3. DOCUMENT DETAIL VIEW (ID & LICENSE) ==================== -->  
    <div id="screen-detail" class="screen hidden-right detail-body-navy">  
      <!-- Top Bar (solid #689cd0 for ID, #d29b9a for License) -->  
      <header id="detail-header" class="safe-top px-3 pb-3 flex items-center justify-between relative z-20 shrink-0 bg-[#689cd0]">  
        <button onclick="closeScreen('screen-detail')" class="p-2 rounded-full active:bg-white/15 text-white" aria-label="Πίσω">  
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 18 9 12 15 6"/></svg>  
        </button>  
        <h1 id="detail-title" class="text-white text-[18px] font-medium">Δελτίο Ταυτότητας</h1>  
        <div class="flex items-center gap-0.5">  
          <button onclick="openEditModal()" class="p-2 rounded-full active:bg-white/15 text-white" aria-label="Επεξεργασία">  
            <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round">  
              <path d="M12 20h9"/>  
              <path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/>  
            </svg>  
          </button>  
          <button onclick="showDemoModal()" class="p-2 rounded-full active:bg-white/15 text-white" aria-label="Επιλογές">  
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">  
              <circle cx="12" cy="5" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="12" cy="19" r="2"/>  
            </svg>  
          </button>  
        </div>  
      </header>  
  
      <!-- Scrollable Detail Content -->  
      <div class="flex-1 overflow-y-auto no-scrollbar relative">  
        <!-- Extended Colored Hero Section (#689cd0 or #d29b9a) with overlapping photo -->  
        <div id="detail-hero" class="relative px-4 pt-3 pb-7 bg-[#689cd0] z-10">  
          <div class="max-w-[62%]">  
            <div id="detail-doc-number-label" class="text-white/90 text-[13.5px]">Αριθμός Ταυτότητας:</div>  
            <div id="detail-doc-number" class="text-white text-[28px] font-bold tabular-code leading-tight mt-0.5">AB123456</div>  
            <div id="detail-doc-date-label" class="text-white/90 text-[13.5px] mt-3">Ημ. Έκδοσης:</div>  
            <div id="detail-doc-date" class="text-white text-[18px] font-medium mt-0.5">2025-04-29</div>  
          </div>  
  
          <!-- Overlapping Rounded-Square Portrait Photo -->  
          <div class="absolute right-4 top-2 w-[112px] h-[134px] rounded-[14px] overflow-hidden bg-white shadow-[0_8px_22px_rgba(0,0,0,0.28)] border-2 border-white z-20">  
            <img id="detail-photo" src="" alt="Φωτογραφία" class="w-full h-full object-cover" />  
          </div>  
        </div>  
  
        <!-- Deep Navy Body with large Greek Coat of Arms + Guilloché watermark -->  
        <div class="relative px-4 pt-12 pb-12 min-h-[580px] detail-body-navy overflow-hidden">  
          <!-- Prominent translucent Greek Coat of Arms & Guilloché Watermark -->  
          <svg class="pointer-events-none absolute left-1/2 -translate-x-1/2 top-4 w-[380px] h-[520px] opacity-[0.22]" viewBox="0 0 380 520" fill="none">  
            <g stroke="#5ea8ff" stroke-width="1.2">  
              <path d="M190 12 Q256 36 306 94 T368 258 T306 422 T190 508 T74 422 T12 258 T74 94 T190 12 Z"/>  
              <path d="M190 28 Q248 50 292 104 T352 258 T292 412 T190 492 T88 412 T28 258 T88 104 T190 28 Z"/>  
              <path d="M190 44 Q240 64 278 114 T336 258 T278 402 T190 476 T102 402 T44 258 T102 114 T190 44 Z"/>  
              <path d="M190 60 Q232 78 264 124 T320 258 T264 392 T190 460 T116 392 T60 258 T116 124 T190 60 Z"/>  
              <path d="M190 76 Q224 92 250 134 T304 258 T250 382 T190 444 T130 382 T76 258 T130 134 T190 76 Z"/>  
              <!-- Greek Shield with Cross -->  
              <path d="M132 162 H248 V256 C248 312 190 348 190 348 C190 348 132 312 132 256 Z" stroke-width="2.6" fill="#3a86e8" fill-opacity="0.12"/>  
              <rect x="177" y="168" width="26" height="172" fill="#7ab8ff" fill-opacity="0.26" stroke="none"/>  
              <rect x="137" y="238" width="106" height="26" fill="#7ab8ff" fill-opacity="0.26" stroke="none"/>  
              <!-- Laurel Branches -->  
              <path d="M118 178 C86 242 104 328 172 366" stroke-width="2.8"/>  
              <path d="M262 178 C294 242 276 328 208 366" stroke-width="2.8"/>  
              <ellipse cx="102" cy="212" rx="10" ry="4" transform="rotate(-35 102 212)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="96" cy="242" rx="11" ry="4.5" transform="rotate(-20 96 242)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="100" cy="274" rx="11" ry="4.5" transform="rotate(5 100 274)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="114" cy="306" rx="11" ry="4.5" transform="rotate(25 114 306)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="136" cy="336" rx="11" ry="4.5" transform="rotate(42 136 336)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="278" cy="212" rx="10" ry="4" transform="rotate(35 278 212)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="284" cy="242" rx="11" ry="4.5" transform="rotate(20 284 242)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="280" cy="274" rx="11" ry="4.5" transform="rotate(-5 280 274)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="266" cy="306" rx="11" ry="4.5" transform="rotate(-25 266 306)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
              <ellipse cx="244" cy="336" rx="11" ry="4.5" transform="rotate(-42 244 336)" fill="#7ab8ff" fill-opacity="0.2" stroke="none"/>  
            </g>  
          </svg>  
  
          <!-- 2x2 Action Buttons Grid -->  
          <div class="grid grid-cols-2 gap-3 mb-7 relative z-10">  
            <button onclick="showDemoModal()" class="bg-[#091c34] border border-white/30 rounded-[12px] py-2.5 px-3 flex items-center gap-2.5 text-left active:scale-[0.98] transition">  
              <div class="w-8 h-6 rounded-[4px] bg-[#1c2331] flex flex-col justify-end p-0.5 border border-white/25 shrink-0">  
                <div class="h-1 bg-[#34c759] rounded-full mb-0.5"></div>  
                <div class="h-1 bg-[#ff9500] rounded-full"></div>  
              </div>  
              <span class="text-white text-[12px] font-medium leading-tight">Προσθήκη στο<br/>Apple Wallet</span>  
            </button>  
  
            <button onclick="showDemoModal()" class="bg-[#8ba3c0] rounded-[12px] py-2.5 px-3 flex items-center gap-2.5 text-left active:scale-[0.98] transition">  
              <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1e293b" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>  
              <span id="detail-copy-label" class="text-[#1e293b] text-[13.5px] font-medium leading-tight">Αντίγραφο</span>  
            </button>  
  
            <button onclick="openQrModal()" class="bg-white rounded-[12px] py-2.5 px-3 flex items-center gap-2.5 text-left shadow-sm active:scale-[0.98] transition">  
              <svg width="22" height="22" viewBox="0 0 24 24" fill="#111827">  
                <path d="M3 3h8v8H3V3zm2 2v4h4V5H5zm8-2h8v8h-8V3zm2 2v4h4V5h-4zM3 13h8v8H3v-8zm2 2v4h4v-4H5zm10 0h2v2h-2v-2zm4-2h2v4h-2v-4zm-4 4h2v4h-2v-4zm4 2h2v2h-2v-2zm-2-6h2v2h-2v-2z"/>  
              </svg>  
              <span class="text-[#111827] text-[12.5px] font-medium leading-tight">Προβολή<br/>QR κωδικού</span>  
            </button>  
  
            <button onclick="showDemoModal()" class="bg-[#8ba3c0] rounded-[12px] py-2.5 px-3 flex items-center gap-2.5 text-left active:scale-[0.98] transition">  
              <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1e293b" stroke-width="2"><path d="M3 7V5a2 2 0 0 1 2-2h2"/><path d="M17 3h2a2 2 0 0 1 2 2v2"/><path d="M21 17v2a2 2 0 0 1-2 2h-2"/><path d="M7 21H5a2 2 0 0 1-2-2v-2"/><rect x="8" y="8" width="8" height="8" rx="1"/></svg>  
              <span class="text-[#1e293b] text-[13.5px] font-medium">Quick Scan</span>  
            </button>  
          </div>  
  
          <!-- Stacked Detail Fields with thin white divider lines -->  
          <div class="space-y-4 relative z-10">  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΕΠΩΝΥΜΟ</div>  
              <div id="val-surname-gr" class="text-white text-[22px] font-normal mt-0.5 uppercase">ΠΑΠΑΔΟΠΟΥΛΟΣ</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">SURNAME</div>  
              <div id="val-surname-en" class="text-white text-[22px] font-normal mt-0.5 uppercase">PAPADOPOULOS</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΟΝΟΜΑ</div>  
              <div id="val-name-gr" class="text-white text-[22px] font-normal mt-0.5 uppercase">ΠΕΤΡΟΣ</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">GIVEN NAME</div>  
              <div id="val-name-en" class="text-white text-[22px] font-normal mt-0.5 uppercase">PETROS</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΟΝΟΜΑ ΠΑΤΕΡΑ</div>  
              <div id="val-father-gr" class="text-white text-[22px] font-normal mt-0.5 uppercase">ΑΝΤΩΝΙΟΣ</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">FATHER'S NAME</div>  
              <div id="val-father-en" class="text-white text-[22px] font-normal mt-0.5 uppercase">ANTONIOS</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΟΝΟΜΑ ΜΗΤΕΡΑΣ</div>  
              <div id="val-mother-gr" class="text-white text-[22px] font-normal mt-0.5 uppercase">ΕΛΕΝΑ</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">MOTHER'S NAME</div>  
              <div id="val-mother-en" class="text-white text-[22px] font-normal mt-0.5 uppercase">ELENA</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΗΜΕΡΟΜΗΝΙΑ ΓΕΝΝΗΣΗΣ</div>  
              <div id="val-dob" class="text-white text-[22px] font-normal mt-0.5">31/05/1976</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΤΟΠΟΣ ΓΕΝΝΗΣΗΣ</div>  
              <div id="val-pob" class="text-white text-[22px] font-normal mt-0.5 uppercase">ΑΘΗΝΑ</div>  
            </div>  
            <div class="border-b border-white/80 pb-2">  
              <div class="text-[#9ec5f0] text-[11px] uppercase tracking-wider">ΑΡΧΗ ΕΚΔΟΣΗΣ</div>  
              <div id="val-authority" class="text-white text-[20px] font-normal mt-0.5 uppercase">Τ.Α. ΣΥΝΤΑΓΜΑΤΟΣ</div>  
            </div>  
          </div>  
        </div>  
      </div>  
    </div>  
  
    <!-- ==================== 4. MESSAGES SCREEN ==================== -->  
    <div id="screen-messages" class="screen hidden-right bg-[#002d6b]">  
      <div class="safe-top px-4 pb-3 flex items-center gap-3 border-b border-white/15 bg-[#002460]">  
        <button onclick="closeScreen('screen-messages')" class="p-2 -ml-2 rounded-full text-white active:bg-white/10">  
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><polyline points="15 18 9 12 15 6"/></svg>  
        </button>  
        <h2 class="text-white text-[18px] font-medium">Μηνύματα</h2>  
      </div>  
      <div class="flex-1 flex flex-col items-center justify-center px-6 text-center">  
        <div class="w-16 h-16 rounded-full bg-white/10 flex items-center justify-center mb-4">  
          <svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="#9ec5f0" stroke-width="1.8"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4-8 5-8-5"/></svg>  
        </div>  
        <p class="text-white text-[17px] font-medium">Δε βρέθηκαν μηνύματα</p>  
        <p class="text-[#9ec5f0] text-[13.5px] mt-1">Όλες οι ειδοποιήσεις σας από το gov.gr θα εμφανίζονται εδώ.</p>  
      </div>  
    </div>  
  
    <!-- ==================== 5. EDIT PROFILE / ID MODAL ==================== -->  
    <div id="edit-modal" class="hidden absolute inset-0 bg-black/70 z-[80] flex items-end sm:items-center justify-center">  
      <div class="w-full max-w-[390px] max-h-[90%] bg-[#0b254a] rounded-t-[24px] sm:rounded-[24px] border border-white/15 flex flex-col overflow-hidden shadow-2xl">  
        <div class="px-5 py-4 border-b border-white/15 flex items-center justify-between shrink-0">  
          <h3 class="text-white text-[17px] font-semibold">Επεξεργασία Στοιχείων</h3>  
          <button onclick="closeEditModal()" class="text-[#9ec5f0] text-[15px] font-medium">Άκυρο</button>  
        </div>  
  
        <form id="edit-form" class="flex-1 overflow-y-auto no-scrollbar px-5 py-4 space-y-3.5" onsubmit="saveEditForm(event)">  
          <!-- Portrait Photo Upload -->  
          <div class="flex items-center gap-4 pb-2">  
            <img id="edit-photo-preview" src="" alt="Προεπισκόπηση" class="w-16 h-20 rounded-[10px] object-cover bg-white border border-white/30 shrink-0" />  
            <div class="flex-1">  
              <label class="modal-label">Φωτογραφία Ταυτότητας</label>  
              <input type="file" accept="image/*" onchange="handlePhotoUpload(event)" class="text-xs text-[#9ec5f0] w-full" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Αριθμός Ταυτότητας</label>  
              <input id="inp-idNumber" type="text" class="modal-input uppercase" />  
            </div>  
            <div>  
              <label class="modal-label">Ημ. Έκδοσης</label>  
              <input id="inp-issueDate" type="text" class="modal-input" placeholder="YYYY-MM-DD" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Αριθμός Άδειας</label>  
              <input id="inp-licenseNumber" type="text" class="modal-input" />  
            </div>  
            <div>  
              <label class="modal-label">Ισχύς Άδειας</label>  
              <input id="inp-licenseExpiry" type="text" class="modal-input" placeholder="YYYY-MM-DD" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Επώνυμο (GR)</label>  
              <input id="inp-surnameGr" type="text" class="modal-input uppercase" />  
            </div>  
            <div>  
              <label class="modal-label">Surname (EN)</label>  
              <input id="inp-surnameEn" type="text" class="modal-input uppercase" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Όνομα (GR)</label>  
              <input id="inp-nameGr" type="text" class="modal-input uppercase" />  
            </div>  
            <div>  
              <label class="modal-label">Given Name (EN)</label>  
              <input id="inp-nameEn" type="text" class="modal-input uppercase" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Όνομα Πατέρα (GR)</label>  
              <input id="inp-fatherGr" type="text" class="modal-input uppercase" />  
            </div>  
            <div>  
              <label class="modal-label">Father's Name</label>  
              <input id="inp-fatherEn" type="text" class="modal-input uppercase" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Όνομα Μητέρας (GR)</label>  
              <input id="inp-motherGr" type="text" class="modal-input uppercase" />  
            </div>  
            <div>  
              <label class="modal-label">Mother's Name</label>  
              <input id="inp-motherEn" type="text" class="modal-input uppercase" />  
            </div>  
          </div>  
  
          <div class="grid grid-cols-2 gap-3">  
            <div>  
              <label class="modal-label">Ημ. Γέννησης</label>  
              <input id="inp-dob" type="text" class="modal-input" placeholder="DD/MM/YYYY" />  
            </div>  
            <div>  
              <label class="modal-label">Τόπος Γέννησης</label>  
              <input id="inp-pob" type="text" class="modal-input uppercase" />  
            </div>  
          </div>  
  
          <div>  
            <label class="modal-label">Αρχή Έκδοσης</label>  
            <input id="inp-authority" type="text" class="modal-input uppercase" />  
          </div>  
  
          <div>  
            <label class="modal-label">Προσωπικός Αριθμός</label>  
            <input id="inp-personalNumber" type="text" class="modal-input" />  
          </div>  
  
          <div class="pt-2 pb-3">  
            <button type="submit" class="w-full py-3 rounded-[12px] bg-[#00a3e0] text-white font-semibold text-[16px] shadow-md active:opacity-90">  
              Αποθήκευση Αλλαγών  
            </button>  
          </div>  
        </form>  
      </div>  
    </div>  
  
    <!-- ==================== 6. DEMO UNAVAILABLE MODAL ==================== -->  
    <div id="demo-modal" class="hidden absolute inset-0 bg-black/55 z-[90] flex items-center justify-center px-8">  
      <div class="w-full max-w-[300px] bg-[#1d2e4c]/95 backdrop-blur-md border border-white/15 rounded-[16px] overflow-hidden shadow-2xl text-center">  
        <div class="px-5 pt-5 pb-4">  
          <h3 class="text-white text-[17px] font-semibold">Λειτουργία Μη Διαθέσιμη</h3>  
          <p class="text-white/85 text-[13.5px] mt-1.5 leading-snug">  
            Δυστυχώς, αυτή η λειτουργία δεν είναι διαθέσιμη στο demo mode.  
          </p>  
        </div>  
        <button onclick="hideDemoModal()" class="w-full py-3 border-t border-white/15 text-[#4da6ff] text-[16px] font-semibold active:bg-white/10">  
          OK  
        </button>  
      </div>  
    </div>  
  
    <!-- ==================== 7. QR CODE MODAL ==================== -->  
    <div id="qr-modal" class="hidden absolute inset-0 bg-black/70 z-[95] flex items-center justify-center px-7" onclick="closeQrModal()">  
      <div class="w-full max-w-[310px] bg-white rounded-[20px] p-6 text-center shadow-2xl" onclick="event.stopPropagation()">  
        <h3 id="qr-modal-title" class="text-[#002460] text-[18px] font-bold">Κωδικός QR</h3>  
        <p id="qr-modal-subtitle" class="text-gray-500 text-[13px] mt-1 tabular-code">AB123456</p>  
        <div class="my-5 flex justify-center">  
          <svg width="190" height="190" viewBox="0 0 21 21" class="rounded-[8px] border border-gray-200 p-2 bg-white">  
            <rect width="21" height="21" fill="#fff"/>  
            <path d="M1 1h7v7H1zM2 2v5h5V2zM3 3h3v3H3zM13 1h7v7h-7zM14 2v5h5V2zM15 3h3v3h-3zM1 13h7v7H1zM2 14v5h5v-5zM3 15h3v3H3zM10 1h1v2h-1zM10 5h1v4h-1zM1 10h4v1H1zM7 10h3v1H7zM12 10h3v1h-3zM17 10h3v1h-3zM10 12h2v2h-2zM14 12h2v2h-2zM18 12h2v2h-2zM10 16h2v4h-2zM13 15h2v2h-2zM16 14h2v2h-2zM15 18h5v2h-5zM18 15h2v2h-2z" fill="#002460"/>  
          </svg>  
        </div>  
        <button onclick="closeQrModal()" class="w-full py-2.5 rounded-[10px] bg-[#002460] text-white font-semibold text-[15px]">Κλείσιμο</button>  
      </div>  
    </div>  
  
  </div>  
  
  <script>  
    const DEFAULT_AVATAR = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 140'%3E%3Crect width='120' height='140' fill='%23eef2f6'/%3E%3Ccircle cx='60' cy='50' r='24' fill='%23334155'/%3E%3Cpath d='M18 140 C18 96 102 96 102 140 Z' fill='%231e293b'/%3E%3Crect x='42' y='43' width='15' height='10' rx='3' fill='none' stroke='%23ffffff' stroke-width='2'/%3E%3Crect x='63' y='43' width='15' height='10' rx='3' fill='none' stroke='%23ffffff' stroke-width='2'/%3E%3Cline x1='57' y1='48' x2='63' y2='48' stroke='%23ffffff' stroke-width='2'/%3E%3C/svg%3E";  
    const STORAGE_KEY = 'govgr_wallet_demo_clean_v1';  
  
    const DEFAULT_DATA = {  
      idNumber: 'AB123456',  
      issueDate: '2025-04-29',  
      licenseNumber: '130467892',  
      licenseExpiry: '2035-04-29',  
      surnameGr: 'ΠΑΠΑΔΟΠΟΥΛΟΣ',  
      surnameEn: 'PAPADOPOULOS',  
      nameGr: 'ΠΕΤΡΟΣ',  
      nameEn: 'PETROS',  
      fatherGr: 'ΑΝΤΩΝΙΟΣ',  
      fatherEn: 'ANTONIOS',  
      motherGr: 'ΕΛΕΝΑ',  
      motherEn: 'ELENA',  
      dob: '31/05/1976',  
      pob: 'ΑΘΗΝΑ',  
      authority: 'Τ.Α. ΣΥΝΤΑΓΜΑΤΟΣ',  
      personalNumber: '123-456-789-01',  
      photo: DEFAULT_AVATAR  
    };  
  
    let state = loadState();  
    let currentDetailType = 'id';  
    let paVisible = false;  
    let pendingPhoto = null;  
  
    function loadState() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEY);  
        if (raw) {  
          return Object.assign({}, DEFAULT_DATA, JSON.parse(raw));  
        }  
      } catch (err) {  
        console.warn('localStorage unavailable', err);  
      }  
      return Object.assign({}, DEFAULT_DATA);  
    }  
  
    function saveState() {  
      try {  
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));  
      } catch (err) {  
        console.warn('localStorage save failed', err);  
      }  
    }  
  
    function renderAll() {  
      const photo = state.photo || DEFAULT_AVATAR;  
  
      // Home carousel cards  
      document.getElementById('home-id-number').textContent = state.idNumber;  
      document.getElementById('home-id-date').textContent = state.issueDate;  
      document.getElementById('home-id-photo').src = photo;  
  
      document.getElementById('home-license-number').textContent = state.licenseNumber;  
      document.getElementById('home-license-expiry').textContent = state.licenseExpiry;  
      document.getElementById('home-license-photo').src = photo;  
  
      // Personal number  
      document.getElementById('pa-value').textContent = state.personalNumber;  
  
      // Side drawer  
      document.getElementById('drawer-avatar').src = photo;  
      document.getElementById('drawer-fullname').innerHTML = escapeHtml(state.nameGr) + '<br/>' + escapeHtml(state.surnameGr);  
  
      // Detail screen shared fields  
      document.getElementById('detail-photo').src = photo;  
      document.getElementById('val-surname-gr').textContent = state.surnameGr;  
      document.getElementById('val-surname-en').textContent = state.surnameEn;  
      document.getElementById('val-name-gr').textContent = state.nameGr;  
      document.getElementById('val-name-en').textContent = state.nameEn;  
      document.getElementById('val-father-gr').textContent = state.fatherGr;  
      document.getElementById('val-father-en').textContent = state.fatherEn;  
      document.getElementById('val-mother-gr').textContent = state.motherGr;  
      document.getElementById('val-mother-en').textContent = state.motherEn;  
      document.getElementById('val-dob').textContent = state.dob;  
      document.getElementById('val-pob').textContent = state.pob;  
      document.getElementById('val-authority').textContent = state.authority;  
  
      // Detail screen theme & hero info  
      const isId = currentDetailType === 'id';  
      const themeColor = isId ? '#689cd0' : '#d29b9a';  
      document.getElementById('detail-header').style.backgroundColor = themeColor;  
      document.getElementById('detail-hero').style.backgroundColor = themeColor;  
      document.getElementById('detail-title').textContent = isId ? 'Δελτίο Ταυτότητας' : 'Άδεια Οδήγησης';  
      document.getElementById('detail-doc-number-label').textContent = isId ? 'Αριθμός Ταυτότητας:' : 'Αριθμός Άδειας:';  
      document.getElementById('detail-doc-number').textContent = isId ? state.idNumber : state.licenseNumber;  
      document.getElementById('detail-doc-date-label').textContent = isId ? 'Ημ. Έκδοσης:' : 'Ισχύς μέχρι:';  
      document.getElementById('detail-doc-date').textContent = isId ? state.issueDate : state.licenseExpiry;  
      document.getElementById('detail-copy-label').textContent = isId ? 'Αντίγραφο' : 'ΣΕΣΟ παραβάσεις';  
    }  
  
    function openScreen(id) {  
      const el = document.getElementById(id);  
      if (el) {  
        el.classList.remove('hidden-right');  
        el.classList.add('active');  
      }  
    }  
  
    function closeScreen(id) {  
      const el = document.getElementById(id);  
      if (el) {  
        el.classList.remove('active');  
        el.classList.add('hidden-right');  
      }  
    }  
  
    function openDetail(type) {  
      currentDetailType = type === 'license' ? 'license' : 'id';  
      renderAll();  
      openScreen('screen-detail');  
    }  
  
    function openDrawer() {  
      document.getElementById('drawer-backdrop').classList.add('open');  
      document.getElementById('drawer-panel').classList.add('open');  
    }  
  
    function closeDrawer() {  
      document.getElementById('drawer-backdrop').classList.remove('open');  
      document.getElementById('drawer-panel').classList.remove('open');  
    }  
  
    function togglePersonalNumber() {  
      paVisible = !paVisible;  
      document.getElementById('pa-value').classList.toggle('hidden', !paVisible);  
    }  
  
    function openEditModal() {  
      pendingPhoto = null;  
      document.getElementById('edit-photo-preview').src = state.photo || DEFAULT_AVATAR;  
      document.getElementById('inp-idNumber').value = state.idNumber;  
      document.getElementById('inp-issueDate').value = state.issueDate;  
      document.getElementById('inp-licenseNumber').value = state.licenseNumber;  
      document.getElementById('inp-licenseExpiry').value = state.licenseExpiry;  
      document.getElementById('inp-surnameGr').value = state.surnameGr;  
      document.getElementById('inp-surnameEn').value = state.surnameEn;  
      document.getElementById('inp-nameGr').value = state.nameGr;  
      document.getElementById('inp-nameEn').value = state.nameEn;  
      document.getElementById('inp-fatherGr').value = state.fatherGr;  
      document.getElementById('inp-fatherEn').value = state.fatherEn;  
      document.getElementById('inp-motherGr').value = state.motherGr;  
      document.getElementById('inp-motherEn').value = state.motherEn;  
      document.getElementById('inp-dob').value = state.dob;  
      document.getElementById('inp-pob').value = state.pob;  
      document.getElementById('inp-authority').value = state.authority;  
      document.getElementById('inp-personalNumber').value = state.personalNumber;  
      document.getElementById('edit-modal').classList.remove('hidden');  
    }  
  
    function closeEditModal() {  
      document.getElementById('edit-modal').classList.add('hidden');  
    }  
  
    function handlePhotoUpload(event) {  
      const file = event.target.files && event.target.files[0];  
      if (!file) return;  
      const reader = new FileReader();  
      reader.onload = function (e) {  
        pendingPhoto = e.target.result;  
        document.getElementById('edit-photo-preview').src = pendingPhoto;  
      };  
      reader.readAsDataURL(file);  
    }  
  
    function saveEditForm(event) {  
      event.preventDefault();  
      state.idNumber = (document.getElementById('inp-idNumber').value.trim() || state.idNumber).toUpperCase();  
      state.issueDate = document.getElementById('inp-issueDate').value.trim() || state.issueDate;  
      state.licenseNumber = document.getElementById('inp-licenseNumber').value.trim() || state.licenseNumber;  
      state.licenseExpiry = document.getElementById('inp-licenseExpiry').value.trim() || state.licenseExpiry;  
      state.surnameGr = (document.getElementById('inp-surnameGr').value.trim() || state.surnameGr).toUpperCase();  
      state.surnameEn = (document.getElementById('inp-surnameEn').value.trim() || state.surnameEn).toUpperCase();  
      state.nameGr = (document.getElementById('inp-nameGr').value.trim() || state.nameGr).toUpperCase();  
      state.nameEn = (document.getElementById('inp-nameEn').value.trim() || state.nameEn).toUpperCase();  
      state.fatherGr = (document.getElementById('inp-fatherGr').value.trim() || state.fatherGr).toUpperCase();  
      state.fatherEn = (document.getElementById('inp-fatherEn').value.trim() || state.fatherEn).toUpperCase();  
      state.motherGr = (document.getElementById('inp-motherGr').value.trim() || state.motherGr).toUpperCase();  
      state.motherEn = (document.getElementById('inp-motherEn').value.trim() || state.motherEn).toUpperCase();  
      state.dob = document.getElementById('inp-dob').value.trim() || state.dob;  
      state.pob = (document.getElementById('inp-pob').value.trim() || state.pob).toUpperCase();  
      state.authority = (document.getElementById('inp-authority').value.trim() || state.authority).toUpperCase();  
      state.personalNumber = document.getElementById('inp-personalNumber').value.trim() || state.personalNumber;  
      if (pendingPhoto) {  
        state.photo = pendingPhoto;  
      }  
      saveState();  
      renderAll();  
      closeEditModal();  
    }  
  
    function showDemoModal() {  
      document.getElementById('demo-modal').classList.remove('hidden');  
    }  
  
    function hideDemoModal() {  
      document.getElementById('demo-modal').classList.add('hidden');  
    }  
  
    function openQrModal() {  
      const isId = currentDetailType === 'id';  
      document.getElementById('qr-modal-title').textContent = isId ? 'QR Δελτίου Ταυτότητας' : 'QR Άδειας Οδήγησης';  
      document.getElementById('qr-modal-subtitle').textContent = isId ? state.idNumber : state.licenseNumber;  
      document.getElementById('qr-modal').classList.remove('hidden');  
    }  
  
    function closeQrModal() {  
      document.getElementById('qr-modal').classList.add('hidden');  
    }  
  
    function escapeHtml(str) {  
      return String(str || '').replace(/[&<>"']/g, function (c) {  
        return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];  
      });  
    }  
  
    // Carousel pagination sync  
    const carouselTrack = document.getElementById('carousel-track');  
    carouselTrack.addEventListener('scroll', function () {  
      const idx = Math.round(carouselTrack.scrollLeft / Math.max(1, carouselTrack.clientWidth - 20));  
      document.getElementById('dot-0').className = idx === 0 ? 'w-2 h-2 rounded-full bg-white transition-all' : 'w-2 h-2 rounded-full bg-white/40 transition-all';  
      document.getElementById('dot-1').className = idx === 1 ? 'w-2 h-2 rounded-full bg-white transition-all' : 'w-2 h-2 rounded-full bg-white/40 transition-all';  
    });  
  
    // Initial render  
    renderAll();  
  </script>  
</body>  
</html>  
