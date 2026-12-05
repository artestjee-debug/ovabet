<!DOCTYPE html>
<html lang="id" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>OVABET - Sportsbook, Parlay & Kasir Deposit</title>
  <meta name="theme-color" content="#0d1117" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <link rel="manifest" href="manifest.json" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');
    body {
      font-family: 'Inter', sans-serif;
      background-color: #0b0e14;
      color: #ffffff;
      -webkit-tap-highlight-color: transparent;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .odds-btn.active {
      background: linear-gradient(135deg, #2563eb, #1d4ed8);
      border-color: #60a5fa;
      color: #ffffff;
    }
    .pay-card.selected {
      border-color: #76b82a;
      background-color: rgba(118, 184, 42, 0.14);
    }
  </style>
</head>
<body class="min-h-screen flex justify-center bg-[#06080c]">
  <div class="w-full max-w-[440px] bg-[#0f131a] min-h-screen pb-24 relative shadow-2xl border-x border-white/5">
    
    <!-- Top Header -->
    <header class="sticky top-0 z-30 bg-[#121721]/95 backdrop-blur-md px-3.5 py-2.5 flex items-center justify-between border-b border-white/5">
      <div class="flex items-center gap-1">
        <span class="text-2xl font-black italic tracking-tighter text-white">OVA<span class="text-[#38bdf8]">BET</span></span>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="openCashierModal('deposit')" class="flex items-center gap-1.5 bg-[#76b82a] hover:bg-[#68a324] active:scale-95 transition text-white font-bold text-xs pl-1.5 pr-3 py-1 rounded-full shadow">
          <span class="w-5 h-5 rounded-full bg-white text-[#76b82a] flex items-center justify-center font-black text-sm">+</span>
          <span id="balanceDisplay">308.000 Rp</span>
        </button>
        <button onclick="toggleSearch()" class="w-8 h-8 rounded-full bg-white/5 flex items-center justify-center text-gray-300 hover:text-white">
          <i class="fa-solid fa-magnifying-glass text-sm"></i>
        </button>
      </div>
    </header
