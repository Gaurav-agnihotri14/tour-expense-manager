<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wayfarer — Collaborative Group Trip Planner</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', system-ui, -apple-system, sans-serif; }
    .leaflet-container { font-family: 'Inter', system-ui, sans-serif; z-index: 1; }
    .custom-pin {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 30px;
      height: 30px;
      border-radius: 9999px;
      background: #4f46e5;
      color: #ffffff;
      font-weight: 700;
      font-size: 13px;
      border: 2.5px solid #ffffff;
      box-shadow: 0 4px 10px rgba(15, 23, 42, 0.3);
    }
    .custom-pin.active {
      background: #059669;
      transform: scale(1.15);
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
    ::-webkit-scrollbar-track { background: transparent; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen antialiased">

  <!-- Top Navigation Bar -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center shrink-0 shadow-sm">
          <i data-lucide="compass" class="w-5 h-5"></i>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 id="tripTitleDisplay" class="text-base sm:text-lg font-bold text-slate-900 truncate">Rajasthan Heritage Loop</h1>
            <button id="editTripBtn" title="Edit Trip Details" class="text-slate-400 hover:text-indigo-600 p-1 rounded-md transition">
              <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
            </button>
          </div>
          <p id="tripMetaDisplay" class="text-xs text-slate-500 truncate">Dec 14 – Dec 22, 2026 • 5 stops • 8 nights</p>
        </div>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <!-- Active User Switcher -->
        <div class="flex items-center gap-1.5 bg-slate-100 rounded-lg px-2.5 py-1.5">
          <span class="text-xs text-slate-500 hidden sm:inline">Viewing as</span>
          <select id="activeUserSelect" class="bg-transparent text-xs font-semibold text-slate-800 focus:outline-none cursor-pointer"></select>
        </div>

        <!-- Currency Switcher -->
        <select id="currencySelect" class="bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-800 rounded-lg px-2.5 py-1.5 focus:outline-none cursor-pointer transition">
          <option value="INR">INR (₹)</option>
          <option value="USD">USD ($)</option>
          <option value="EUR">EUR (€)</option>
          <option value="GBP">GBP (£)</option>
        </select>

        <!-- Collaborator Avatars -->
        <button id="openGroupBtn" class="hidden md:flex items-center -space-x-1.5 pl-1 pr-2 py-1 rounded-lg hover:bg-slate-100 transition" title="Manage Travelers">
          <span id="headerAvatars" class="flex items-center -space-x-1.5"></span>
          <span class="ml-2 text-xs font-medium text-slate-600">+ Group</span>
        </button>

        <!-- Share / Sync Button -->
        <button id="openShareBtn" class="inline-flex items-center gap-1.5 bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold px-3 py-2 rounded-lg shadow-sm transition cursor-pointer">
          <i data-lucide="share-2" class="w-3.5 h-3.5"></i>
          <span>Share &amp; Sync</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Summary KPI Strip -->
  <section class="max-w-7xl mx-auto px-4 sm:px-6 pt-4">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-sm">
        <div class="flex items-center justify-between text-xs font-medium text-slate-500">
          <span>Total Route Distance</span>
          <i data-lucide="route" class="w-4 h-4 text-indigo-500"></i>
        </div>
        <div id="kpiDistance" class="mt-1 text-lg sm:text-xl font-bold text-slate-900">0 km</div>
        <div id="kpiStopsSub" class="text-xs text-slate-500 mt-0.5">0 legs across 0 stops</div>
      </div>

      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-sm">
        <div class="flex items-center justify-between text-xs font-medium text-slate-500">
          <span>Total Group Spend</span>
          <i data-lucide="wallet" class="w-4 h-4 text-emerald-500"></i>
        </div>
        <div id="kpiTotalSpend" class="mt-1 text-lg sm:text-xl font-bold text-slate-900">₹0</div>
        <div id="kpiPerPerson" class="text-xs text-slate-500 mt-0.5">₹0 avg per traveler</div>
      </div>

      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-sm">
        <div class="flex items-center justify-between text-xs font-medium text-slate-500">
          <span>Your Net Balance</span>
          <i data-lucide="scale" class="w-4 h-4 text-amber-500"></i>
        </div>
        <div id="kpiUserBalance" class="mt-1 text-lg sm:text-xl font-bold text-slate-900">₹0</div>
        <div id="kpiUserBalanceSub" class="text-xs text-slate-500 mt-0.5">Settled up</div>
      </div>

      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-sm">
        <div class="flex items-center justify-between text-xs font-medium text-slate-500">
          <span>Smart Settlements</span>
          <i data-lucide="sparkles" class="w-4 h-4 text-violet-500"></i>
        </div>
        <div id="kpiTransfers" class="mt-1 text-lg sm:text-xl font-bold text-slate-900">0 transfers</div>
        <div id="kpiTransfersSub" class="text-xs text-slate-500 mt-0.5">Minimum cash flow</div>
      </div>
    </div>
  </section>

  <!-- Main Workspace -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 py-4 space-y-4">
    <!-- Interactive Multi-Stop Map Card -->
    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
      <div class="px-4 py-3 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <i data-lucide="map" class="w-4 h-4 text-indigo-600"></i>
          <h2 class="text-sm font-bold text-slate-800">Multi-Stop Route Map</h2>
          <span id="mapRouteSummary" class="text-xs text-slate-500 hidden sm:inline"></span>
        </div>
        <div class="flex items-center gap-2">
          <button id="fitMapBtn" class="text-xs font-medium text-slate-600 hover:text-indigo-600 px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-indigo-50 transition cursor-pointer">
            Fit Route
          </button>
          <button id="openAddStopBtn" class="inline-flex items-center gap-1 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 px-3 py-1.5 rounded-lg transition cursor-pointer">
            <i data-lucide="plus" class="w-3.5 h-3.5"></i>
            <span>Add Stop</span>
          </button>
        </div>
      </div>
      <div id="tripMap" class="w-full h-[300px] sm:h-[360px]"></div>
    </div>

    <!-- Navigation Tabs -->
    <div class="flex items-center gap-1.5 bg-white p-1.5 rounded-xl border border-slate-200 shadow-sm overflow-x-auto">
      <button data-tab="route" class="tab-btn flex-1 min-w-[120px] inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition cursor-pointer">
        <i data-lucide="map-pin" class="w-4 h-4"></i>
        <span>Route &amp; Itinerary</span>
      </button>
      <button data-tab="expenses" class="tab-btn flex-1 min-w-[120px] inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition cursor-pointer">
        <i data-lucide="receipt" class="w-4 h-4"></i>
        <span>Group Expenses</span>
      </button>
      <button data-tab="settlement" class="tab-btn flex-1 min-w-[130px] inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition cursor-pointer">
        <i data-lucide="arrow-left-right" class="w-4 h-4"></i>
        <span>Smart Settlement</span>
      </button>
      <button data-tab="group" class="tab-btn flex-1 min-w-[120px] inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition cursor-pointer">
        <i data-lucide="users" class="w-4 h-4"></i>
        <span>Group &amp; Feed</span>
      </button>
    </div>

    <!-- TAB 1: Route & Itinerary -->
    <section id="tab-route" class="tab-panel space-y-4">
      <div id="stopsContainer" class="space-y-3"></div>
    </section>

    <!-- TAB 2: Group Expenses -->
    <section id="tab-expenses" class="tab-panel hidden space-y-4">
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex flex-wrap items-center justify-between gap-3">
        <div class="flex flex-wrap items-center gap-2">
          <select id="expenseCategoryFilter" class="bg-slate-100 text-xs font-medium text-slate-700 rounded-lg px-3 py-2 focus:outline-none">
            <option value="ALL">All Categories</option>
            <option value="Stay">Stay</option>
            <option value="Transport">Transport</option>
            <option value="Food">Food</option>
            <option value="Tickets">Tickets</option>
            <option value="Shopping">Shopping</option>
          </select>
          <select id="expensePayerFilter" class="bg-slate-100 text-xs font-medium text-slate-700 rounded-lg px-3 py-2 focus:outline-none">
            <option value="ALL">All Payers</option>
          </select>
        </div>
        <button id="openAddExpenseBtn" class="inline-flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-lg shadow-sm transition cursor-pointer">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          <span>Log Expense</span>
        </button>
      </div>

      <div id="expensesList" class="space-y-2.5"></div>
    </section>

    <!-- TAB 3: Smart Settlement & Analytics -->
    <section id="tab-settlement" class="tab-panel hidden space-y-4">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <!-- Minimal Transfers Card -->
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-1">
              <h3 class="text-sm sm:text-base font-bold text-slate-900 flex items-center gap-2">
                <i data-lucide="sparkles" class="w-4 h-4 text-indigo-600"></i>
                <span>Optimized Settlement Plan</span>
              </h3>
              <button id="copySettlementBtn" class="text-xs font-semibold text-indigo-600 hover:text-indigo-700 bg-indigo-50 hover:bg-indigo-100 px-2.5 py-1.5 rounded-lg transition cursor-pointer">
                Copy Summary
              </button>
            </div>
            <p class="text-xs text-slate-500 mb-4">Debt simplification reduces all group expenses into the fewest possible transfers.</p>
            <div id="settlementTransfersList" class="space-y-2.5"></div>
          </div>
          <div id="settlementSavingsNote" class="mt-4 pt-3 border-t border-slate-100 text-xs text-slate-500"></div>
        </div>

        <!-- Member Net Balances Card -->
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <h3 class="text-sm sm:text-base font-bold text-slate-900 mb-1">Traveler Balances</h3>
          <p class="text-xs text-slate-500 mb-4">Total paid vs. fair share across all logged expenses.</p>
          <div id="memberBalancesList" class="space-y-3"></div>
        </div>
      </div>

      <!-- Charts Row -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <h3 class="text-sm font-bold text-slate-800 mb-3">Spend by Category</h3>
          <div class="relative h-72">
            <canvas id="categoryChart"></canvas>
          </div>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <h3 class="text-sm font-bold text-slate-800 mb-3">Paid vs. Fair Share</h3>
          <div class="relative h-72">
            <canvas id="balanceChart"></canvas>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 4: Group & Activity Feed -->
    <section id="tab-group" class="tab-panel hidden space-y-4">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-sm sm:text-base font-bold text-slate-900">Trip Collaborators</h3>
            <button id="addMemberInlineBtn" class="text-xs font-semibold text-indigo-600 hover:text-indigo-700 bg-indigo-50 px-2.5 py-1.5 rounded-lg cursor-pointer">
              + Add Traveler
            </button>
          </div>
          <div id="membersManageList" class="space-y-2.5"></div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-sm sm:text-base font-bold text-slate-900">Collaboration Feed</h3>
            <span class="text-xs text-slate-400">Live session log</span>
          </div>
          <div id="activityFeedList" class="space-y-2.5 max-h-80 overflow-y-auto pr-1"></div>
        </div>
      </div>
    </section>
  </main>

  <!-- MODAL: Add / Edit Stop -->
  <div id="stopModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Add Route Stop</h3>
        <button class="close-modal text-slate-400 hover:text-slate-600 p-1"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <form id="stopForm" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">City / Destination Name</label>
          <div class="flex gap-2">
            <input id="stopNameInput" type="text" required placeholder="e.g. Jaisalmer, Rishikesh, Goa" class="flex-1 border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
            <button type="button" id="lookupCoordsBtn" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold px-3 py-2 rounded-lg transition cursor-pointer">
              Find Coords
            </button>
          </div>
          <p id="coordStatusText" class="text-[11px] text-slate-500 mt-1">Type a city and click "Find Coords", or pick a quick preset below.</p>
          <div class="flex flex-wrap gap-1.5 mt-2">
            <button type="button" data-city="Jaisalmer" data-lat="26.9157" data-lng="70.9083" class="preset-city-btn text-[11px] bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-medium px-2 py-1 rounded-md cursor-pointer">Jaisalmer</button>
            <button type="button" data-city="Pushkar" data-lat="26.4899" data-lng="74.5511" class="preset-city-btn text-[11px] bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-medium px-2 py-1 rounded-md cursor-pointer">Pushkar</button>
            <button type="button" data-city="Rishikesh" data-lat="30.0869" data-lng="78.2676" class="preset-city-btn text-[11px] bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-medium px-2 py-1 rounded-md cursor-pointer">Rishikesh</button>
            <button type="button" data-city="Mumbai" data-lat="19.0760" data-lng="72.8777" class="preset-city-btn text-[11px] bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-medium px-2 py-1 rounded-md cursor-pointer">Mumbai</button>
            <button type="button" data-city="Goa" data-lat="15.2993" data-lng="74.1240" class="preset-city-btn text-[11px] bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-medium px-2 py-1 rounded-md cursor-pointer">Goa</button>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Latitude</label>
            <input id="stopLatInput" type="number" step="any" required placeholder="26.9157" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Longitude</label>
            <input id="stopLngInput" type="number" step="any" required placeholder="70.9083" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nights</label>
            <input id="stopNightsInput" type="number" min="0" max="30" value="2" required class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Travel Mode to Next</label>
            <select id="stopModeInput" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none">
              <option value="Drive">Drive</option>
              <option value="Train">Train</option>
              <option value="Flight">Flight</option>
              <option value="Bus">Bus</option>
            </select>
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Notes</label>
          <input id="stopNotesInput" type="text" placeholder="Key sights, hotel area, or arrival notes" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" class="close-modal px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 rounded-lg">Cancel</button>
          <button type="submit" class="px-4 py-2 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-lg cursor-pointer">Add Stop</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Add Expense -->
  <div id="expenseModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl space-y-4 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Log Group Expense</h3>
        <button class="close-modal text-slate-400 hover:text-slate-600 p-1"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <form id="expenseForm" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Description</label>
          <input id="expTitleInput" type="text" required placeholder="e.g. Lake Pichola Boat & Dinner" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Amount (<span id="expCurrLabel">INR</span>)</label>
            <input id="expAmountInput" type="number" min="1" step="0.01" required placeholder="2400" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Category</label>
            <select id="expCategoryInput" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
              <option value="Food">Food</option>
              <option value="Stay">Stay</option>
              <option value="Transport">Transport</option>
              <option value="Tickets">Tickets</option>
              <option value="Shopping">Shopping</option>
            </select>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Paid By</label>
            <select id="expPayerInput" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none"></select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Split Method</label>
            <select id="expSplitModeInput" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
              <option value="equal">Equal (All)</option>
              <option value="selected">Equal (Selected)</option>
              <option value="exact">Exact Amounts</option>
              <option value="shares">By Shares (1x, 2x...)</option>
            </select>
          </div>
        </div>
        <div id="expSplitDetails" class="bg-slate-50 rounded-xl p-3 border border-slate-200 space-y-2"></div>
        <div id="expSplitError" class="text-xs text-rose-600 font-medium hidden"></div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" class="close-modal px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 rounded-lg">Cancel</button>
          <button type="submit" class="px-4 py-2 text-xs font-semibold text-white bg-emerald-600 hover:bg-emerald-700 rounded-lg cursor-pointer">Save Expense</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Edit Trip Details -->
  <div id="tripModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Trip Settings</h3>
        <button class="close-modal text-slate-400 hover:text-slate-600 p-1"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <form id="tripForm" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Trip Name</label>
          <input id="tripNameInput" type="text" required class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Start Date</label>
          <input id="tripStartInput" type="date" required class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
        </div>
        <div class="flex justify-between items-center pt-2">
          <button type="button" id="resetDemoBtn" class="text-xs font-semibold text-rose-600 hover:text-rose-700 cursor-pointer">Reset Sample Trip</button>
          <div class="flex gap-2">
            <button type="button" class="close-modal px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 rounded-lg">Cancel</button>
            <button type="submit" class="px-4 py-2 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-lg cursor-pointer">Save</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Add Traveler -->
  <div id="memberModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Add Traveler</h3>
        <button class="close-modal text-slate-400 hover:text-slate-600 p-1"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <form id="memberForm" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Name</label>
          <input id="memberNameInput" type="text" required placeholder="e.g. Rohan" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" class="close-modal px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 rounded-lg">Cancel</button>
          <button type="submit" class="px-4 py-2 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-lg cursor-pointer">Add to Trip</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Share & Sync -->
  <div id="shareModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Share &amp; Collaborate</h3>
        <button class="close-modal text-slate-400 hover:text-slate-600 p-1"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <p class="text-xs text-slate-600">Share a live snapshot link with your group or export/import trip JSON to merge updates across devices.</p>
      <div class="space-y-2">
        <button id="copyShareLinkBtn" class="w-full inline-flex items-center justify-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold px-4 py-2.5 rounded-xl transition cursor-pointer">
          <i data-lucide="link" class="w-4 h-4"></i>
          <span>Copy Shareable Trip Link</span>
        </button>
        <button id="downloadJsonBtn" class="w-full inline-flex items-center justify-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold px-4 py-2.5 rounded-xl transition cursor-pointer">
          <i data-lucide="download" class="w-4 h-4"></i>
          <span>Download Trip JSON</span>
        </button>
      </div>
      <div class="pt-2 border-t border-slate-100 space-y-2">
        <label class="block text-xs font-semibold text-slate-700">Import Trip JSON</label>
        <textarea id="importJsonInput" rows="3" placeholder="Paste exported trip JSON here..." class="w-full border border-slate-300 rounded-lg p-2.5 text-xs font-mono focus:ring-2 focus:ring-indigo-500 focus:outline-none"></textarea>
        <button id="importJsonBtn" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold px-4 py-2 rounded-lg transition cursor-pointer">
          Load Imported Trip
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-4 right-4 z-50 bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-xl shadow-lg opacity-0 pointer-events-none transition-opacity duration-200"></div>

  <script>
    const STORAGE_KEY = 'wayfarer_group_trip_v1';
    const CURRENCIES = {
      INR: { symbol: '₹', locale: 'en-IN' },
      USD: { symbol: '$', locale: 'en-US' },
      EUR: { symbol: '€', locale: 'en-IE' },
      GBP: { symbol: '£', locale: 'en-GB' }
    };
    const AVATAR_COLORS = ['#4f46e5', '#059669', '#d97706', '#db2777', '#0284c7', '#7c3aed', '#dc2626'];

    function getDefaultState() {
      return {
        tripName: 'Rajasthan Heritage Loop',
        startDate: '2026-12-14',
        currency: 'INR',
        activeUserId: 'm1',
        members: [
          { id: 'm1', name: 'Aarav', color: '#4f46e5' },
          { id: 'm2', name: 'Priya', color: '#059669' },
          { id: 'm3', name: 'Kabir', color: '#d97706' },
          { id: 'm4', name: 'Meera', color: '#db2777' }
        ],
        stops: [
          {
            id: 's1', name: 'New Delhi', lat: 28.6139, lng: 77.2089, nights: 1, mode: 'Drive',
            notes: 'Arrive by noon, Old Delhi street food walk',
            activities: [
              { id: 'a1', title: "Humayun's Tomb Sunset Walk", proposerId: 'm1', votes: ['m1', 'm2', 'm4'], status: 'Confirmed' },
              { id: 'a2', title: 'Chandni Chowk Paratha & Chaat Tour', proposerId: 'm2', votes: ['m1', 'm2', 'm3'], status: 'Confirmed' }
            ]
          },
          {
            id: 's2', name: 'Agra', lat: 27.1800, lng: 78.0200, nights: 1, mode: 'Drive',
            notes: 'Yamuna Expressway drive, Taj Mahal at sunrise',
            activities: [
              { id: 'a3', title: 'Taj Mahal Sunrise Entry', proposerId: 'm4', votes: ['m1', 'm2', 'm3', 'm4'], status: 'Confirmed' },
              { id: 'a4', title: 'Mehtab Bagh Riverfront View', proposerId: 'm3', votes: ['m3', 'm4'], status: 'Proposed' }
            ]
          },
          {
            id: 's3', name: 'Jaipur', lat: 26.9150, lng: 75.8200, nights: 2, mode: 'Train',
            notes: 'Pink City forts, stepwells & Johari Bazaar',
            activities: [
              { id: 'a5', title: 'Amber Fort & Panna Meena Kund', proposerId: 'm2', votes: ['m1', 'm2', 'm4'], status: 'Confirmed' },
              { id: 'a6', title: 'Nahargarh Sunset Rooftop Dinner', proposerId: 'm1', votes: ['m1', 'm3'], status: 'Proposed' }
            ]
          },
          {
            id: 's4', name: 'Jodhpur', lat: 26.2800, lng: 73.0200, nights: 2, mode: 'Drive',
            notes: 'Blue City heritage lanes & Mehrangarh Fort',
            activities: [
              { id: 'a7', title: 'Mehrangarh Fort Audio Tour', proposerId: 'm3', votes: ['m1', 'm2', 'm3', 'm4'], status: 'Confirmed' }
            ]
          },
          {
            id: 's5', name: 'Udaipur', lat: 24.5800, lng: 73.6800, nights: 2, mode: 'Drive',
            notes: 'City of Lakes finale & farewell dinner',
            activities: [
              { id: 'a8', title: 'Lake Pichola Sunset Boat Ride', proposerId: 'm4', votes: ['m1', 'm2', 'm3', 'm4'], status: 'Confirmed' }
            ]
          }
        ],
        expenses: [
          {
            id: 'e1', title: 'SUV Rental & Driver (Delhi–Agra–Jaipur)', amount: 18000, category: 'Transport',
            payerId: 'm1', date: '2026-12-14', splitMode: 'equal',
            splits: { m1: 4500, m2: 4500, m3: 4500, m4: 4500 }
          },
          {
            id: 'e2', title: 'Jaipur Heritage Haveli (2 Nights)', amount: 22400, category: 'Stay',
            payerId: 'm2', date: '2026-12-16', splitMode: 'equal',
            splits: { m1: 5600, m2: 5600, m3: 5600, m4: 5600 }
          },
          {
            id: 'e3', title: 'Taj Mahal & Agra Fort Tickets', amount: 3200, category: 'Tickets',
            payerId: 'm3', date: '2026-12-15', splitMode: 'equal',
            splits: { m1: 800, m2: 800, m3: 800, m4: 800 }
          },
          {
            id: 'e4', title: 'Chokhi Dhani Group Dinner', amount: 6400, category: 'Food',
            payerId: 'm1', date: '2026-12-17', splitMode: 'equal',
            splits: { m1: 1600, m2: 1600, m3: 1600, m4: 1600 }
          },
          {
            id: 'e5', title: 'Jodhpur Blue City Boutique Stay', amount: 16800, category: 'Stay',
            payerId: 'm2', date: '2026-12-18', splitMode: 'equal',
            splits: { m1: 4200, m2: 4200, m3: 4200, m4: 4200 }
          },
          {
            id: 'e6', title: 'Udaipur Lake Pichola Boat Charter', amount: 4800, category: 'Tickets',
            payerId: 'm4', date: '2026-12-20', splitMode: 'selected',
            splits: { m1: 1600, m2: 1600, m4: 1600 }
          }
        ],
        settledTransferKeys: [],
        activityLog: [
          { id: 'l1', text: 'Aarav created the Rajasthan Heritage Loop route (5 stops).', time: '2h ago' },
          { id: 'l2', text: 'Priya logged Jaipur Heritage Haveli (₹22,400).', time: '1h ago' },
          { id: 'l3', text: 'Meera proposed Lake Pichola Sunset Boat Ride.', time: '35m ago' }
        ]
      };
    }

    let state = loadInitialState();
    let currentTab = 'route';
    let map = null;
    let mapLayerGroup = null;
    let categoryChartInstance = null;
    let balanceChartInstance = null;

    function loadInitialState() {
      try {
        if (window.location.hash && window.location.hash.startsWith('#trip=')) {
          const encoded = window.location.hash.slice(6);
          const decoded = JSON.parse(decodeURIComponent(escape(atob(encoded))));
          if (decoded && Array.isArray(decoded.members) && Array.isArray(decoded.stops)) {
            return decoded;
          }
        }
      } catch (e) {}
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (parsed && Array.isArray(parsed.members) && Array.isArray(parsed.stops)) {
            return parsed;
          }
        }
      } catch (e) {}
      return getDefaultState();
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('opacity-0');
      el.classList.add('opacity-100');
      clearTimeout(el._timer);
      el._timer = setTimeout(() => {
        el.classList.remove('opacity-100');
        el.classList.add('opacity-0');
      }, 2400);
    }

    function formatMoney(val) {
      const cfg = CURRENCIES[state.currency] || CURRENCIES.INR;
      const num = Number(val) || 0;
      return cfg.symbol + Math.round(num).toLocaleString(cfg.locale);
    }

    function formatMoneyPrecise(val) {
      const cfg = CURRENCIES[state.currency] || CURRENCIES.INR;
      const num = Number(val) || 0;
      const rounded = Math.round(num * 100) / 100;
      return cfg.symbol + rounded.toLocaleString(cfg.locale, { maximumFractionDigits: 2 });
    }

    function haversineKm(lat1, lon1, lat2, lon2) {
      const R = 6371;
      const dLat = (lat2 - lat1) * Math.PI / 180;
      const dLon = (lon2 - lon1) * Math.PI / 180;
      const a = Math.sin(dLat / 2) ** 2 +
        Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
        Math.sin(dLon / 2) ** 2;
      return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    function estimateLegHours(km, mode) {
      if (mode === 'Flight') return (km / 650) + 1.5;
      if (mode === 'Train') return km / 75;
      if (mode === 'Bus') return km / 50;
      return km / 60;
    }

    function formatDuration(hours) {
      const h = Math.floor(hours);
      const m = Math.round((hours - h) * 60);
      if (h === 0) return m + 'm';
      if (m === 0) return h + 'h';
      return h + 'h ' + m + 'm';
    }

    function getMember(id) {
      return state.members.find(m => m.id === id) || { id, name: 'Unknown', color: '#64748b' };
    }

    function logActivity(text) {
      state.activityLog.unshift({
        id: 'l_' + Date.now(),
        text,
        time: 'Just now'
      });
      if (state.activityLog.length > 30) state.activityLog.pop();
    }

    function computeFinancials() {
      const paid = {};
      const share = {};
      state.members.forEach(m => { paid[m.id] = 0; share[m.id] = 0; });

      let totalSpend = 0;
      const categoryTotals = { Stay: 0, Transport: 0, Food: 0, Tickets: 0, Shopping: 0 };

      state.expenses.forEach(exp => {
        const amt = Number(exp.amount) || 0;
        totalSpend += amt;
        categoryTotals[exp.category] = (categoryTotals[exp.category] || 0) + amt;
        if (paid[exp.payerId] !== undefined) paid[exp.payerId] += amt;
        Object.entries(exp.splits || {}).forEach(([mid, sAmt]) => {
          if (share[mid] !== undefined) share[mid] += Number(sAmt) || 0;
        });
      });

      const net = {};
      const debtors = [];
      const creditors = [];
      state.members.forEach(m => {
        const n = Math.round((paid[m.id] - share[m.id]) * 100) / 100;
        net[m.id] = n;
        if (n < -0.01) debtors.push({ id: m.id, amount: -n });
        else if (n > 0.01) creditors.push({ id: m.id, amount: n });
      });

      debtors.sort((a, b) => b.amount - a.amount);
      creditors.sort((a, b) => b.amount - a.amount);

      const transfers = [];
      let i = 0, j = 0;
      while (i < debtors.length && j < creditors.length) {
        const d = debtors[i];
        const c = creditors[j];
        const xfer = Math.min(d.amount, c.amount);
        if (xfer > 0.01) {
          const roundedXfer = Math.round(xfer * 100) / 100;
          const key = `${d.id}->${c.id}:${Math.round(roundedXfer)}`;
          transfers.push({
            fromId: d.id,
            toId: c.id,
            amount: roundedXfer,
            key,
            settled: state.settledTransferKeys.includes(key)
          });
        }
        d.amount -= xfer;
        c.amount -= xfer;
        if (d.amount <= 0.01) i++;
        if (c.amount <= 0.01) j++;
      }

      return { totalSpend, paid, share, net, transfers, categoryTotals };
    }

    function initMap() {
      if (map) return;
      map = L.map('tripMap', { scrollWheelZoom: false }).setView([26.8, 75.5], 6);
      L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}', {
        attribution: 'Tiles &copy; Esri',
        maxZoom: 18
      }).addTo(map);
      mapLayerGroup = L.layerGroup().addTo(map);
    }

    function renderMap() {
      initMap();
      mapLayerGroup.clearLayers();
      if (state.stops.length === 0) return;

      const latlngs = [];
      state.stops.forEach((stop, idx) => {
        const ll = [stop.lat, stop.lng];
        latlngs.push(ll);
        const icon = L.divIcon({
          className: '',
          html: `<div class="custom-pin">${idx + 1}</div>`,
          iconSize: [30, 30],
          iconAnchor: [15, 15]
        });
        const marker = L.marker(ll, { icon }).addTo(mapLayerGroup);
        marker.bindPopup(`
          <div style="min-width:140px">
            <strong>${idx + 1}. ${escapeHtml(stop.name)}</strong><br/>
            <span style="font-size:12px;color:#475569">${stop.nights} night${stop.nights === 1 ? '' : 's'} • ${stop.activities.length} activities</span>
          </div>
        `);
      });

      if (latlngs.length > 1) {
        L.polyline(latlngs, {
          color: '#4f46e5',
          weight: 3.5,
          opacity: 0.85,
          dashArray: '8, 6'
        }).addTo(mapLayerGroup);
      }

      fitMapBounds();
    }

    function fitMapBounds() {
      if (!map || state.stops.length === 0) return;
      const bounds = L.latLngBounds(state.stops.map(s => [s.lat, s.lng]));
      map.fitBounds(bounds, { padding: [36, 36], maxZoom: 10 });
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, c => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[c]));
    }

    function renderHeaderAndKpis() {
      const totalNights = state.stops.reduce((acc, s) => acc + (Number(s.nights) || 0), 0);
      const start = new Date(state.startDate + 'T00:00:00');
      const end = new Date(start);
      end.setDate(end.getDate() + totalNights);
      const fmtDate = d => isNaN(d.getTime()) ? '' : d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
      const yearStr = isNaN(end.getTime()) ? '' : ', ' + end.getFullYear();

      document.getElementById('tripTitleDisplay').textContent = state.tripName;
      document.getElementById('tripMetaDisplay').textContent =
        `${fmtDate(start)} – ${fmtDate(end)}${yearStr} • ${state.stops.length} stops • ${totalNights} nights`;

      const userSel = document.getElementById('activeUserSelect');
      userSel.innerHTML = state.members.map(m =>
        `<option value="${m.id}" ${m.id === state.activeUserId ? 'selected' : ''}>${escapeHtml(m.name)}</option>`
      ).join('');

      document.getElementById('currencySelect').value = state.currency;

      document.getElementById('headerAvatars').innerHTML = state.members.map(m =>
        `<span class="w-7 h-7 rounded-full text-white text-[11px] font-bold flex items-center justify-center ring-2 ring-white" style="background:${m.color}" title="${escapeHtml(m.name)}">${escapeHtml(m.name.slice(0, 1).toUpperCase())}</span>`
      ).join('');

      let totalKm = 0;
      for (let i = 0; i < state.stops.length - 1; i++) {
        totalKm += haversineKm(state.stops[i].lat, state.stops[i].lng, state.stops[i + 1].lat, state.stops[i + 1].lng);
      }
      const legs = Math.max(0, state.stops.length - 1);
      document.getElementById('kpiDistance').textContent = `${Math.round(totalKm).toLocaleString()} km`;
      document.getElementById('kpiStopsSub').textContent = `${legs} leg${legs === 1 ? '' : 's'} across ${state.stops.length} stops`;
      document.getElementById('mapRouteSummary').textContent = `(${Math.round(totalKm).toLocaleString()} km total)`;

      const fin = computeFinancials();
      const memberCount = Math.max(1, state.members.length);
      document.getElementById('kpiTotalSpend').textContent = formatMoney(fin.totalSpend);
      document.getElementById('kpiPerPerson').textContent = `${formatMoney(fin.totalSpend / memberCount)} avg per traveler`;

      const userNet = fin.net[state.activeUserId] || 0;
      const balEl = document.getElementById('kpiUserBalance');
      const balSubEl = document.getElementById('kpiUserBalanceSub');
      if (userNet > 0.5) {
        balEl.textContent = '+' + formatMoney(userNet);
        balEl.className = 'mt-1 text-lg sm:text-xl font-bold text-emerald-600';
        balSubEl.textContent = 'You are owed';
      } else if (userNet < -0.5) {
        balEl.textContent = '-' + formatMoney(Math.abs(userNet));
        balEl.className = 'mt-1 text-lg sm:text-xl font-bold text-rose-600';
        balSubEl.textContent = 'You owe the group';
      } else {
        balEl.textContent = formatMoney(0);
        balEl.className = 'mt-1 text-lg sm:text-xl font-bold text-slate-900';
        balSubEl.textContent = 'All settled up';
      }

      const pendingXfers = fin.transfers.filter(t => !t.settled).length;
      document.getElementById('kpiTransfers').textContent = `${pendingXfers} transfer${pendingXfers === 1 ? '' : 's'}`;
      document.getElementById('kpiTransfersSub').textContent = pendingXfers === 0 ? 'Everyone is settled' : 'Minimum cash flow';
    }

    function renderStops() {
      const container = document.getElementById('stopsContainer');
      if (state.stops.length === 0) {
        container.innerHTML = `<div class="bg-white rounded-2xl border border-dashed border-slate-300 p-8 text-center text-sm text-slate-500">No stops added yet. Click <strong>Add Stop</strong> above to start your route.</div>`;
        return;
      }

      let dayCursor = new Date(state.startDate + 'T00:00:00');
      container.innerHTML = state.stops.map((stop, idx) => {
        const arrivalStr = isNaN(dayCursor.getTime()) ? '' : dayCursor.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
        dayCursor.setDate(dayCursor.getDate() + (Number(stop.nights) || 0));
        const departStr = isNaN(dayCursor.getTime()) ? '' : dayCursor.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });

        let nextLegHtml = '';
        if (idx < state.stops.length - 1) {
          const next = state.stops[idx + 1];
          const km = haversineKm(stop.lat, stop.lng, next.lat, next.lng);
          const hrs = estimateLegHours(km, stop.mode);
          nextLegHtml = `
            <div class="flex items-center justify-center py-1">
              <div class="inline-flex items-center gap-2 bg-indigo-50 border border-indigo-100 text-indigo-700 text-xs font-medium px-3 py-1 rounded-full">
                <i data-lucide="arrow-down" class="w-3.5 h-3.5"></i>
                <select data-stop-id="${stop.id}" class="stop-mode-select bg-transparent font-semibold focus:outline-none cursor-pointer">
                  <option value="Drive" ${stop.mode === 'Drive' ? 'selected' : ''}>Drive</option>
                  <option value="Train" ${stop.mode === 'Train' ? 'selected' : ''}>Train</option>
                  <option value="Flight" ${stop.mode === 'Flight' ? 'selected' : ''}>Flight</option>
                  <option value="Bus" ${stop.mode === 'Bus' ? 'selected' : ''}>Bus</option>
                </select>
                <span>• ${Math.round(km)} km • ~${formatDuration(hrs)} to ${escapeHtml(next.name)}</span>
              </div>
            </div>
          `;
        }

        const activitiesHtml = stop.activities.map(act => {
          const voted = act.votes.includes(state.activeUserId);
          const proposer = getMember(act.proposerId);
          return `
            <div class="flex items-center justify-between gap-2 bg-slate-50 border border-slate-200/80 rounded-xl px-3 py-2">
              <div class="min-w-0">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">${escapeHtml(act.title)}</span>
                  <button data-stop-id="${stop.id}" data-act-id="${act.id}" class="toggle-act-status text-[10px] font-bold px-2 py-0.5 rounded-full cursor-pointer ${act.status === 'Confirmed' ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'}">
                    ${act.status}
                  </button>
                </div>
                <p class="text-[11px] text-slate-500">Proposed by ${escapeHtml(proposer.name)}</p>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                <button data-stop-id="${stop.id}" data-act-id="${act.id}" class="vote-act-btn inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-semibold border transition cursor-pointer ${voted ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-100'}">
                  <i data-lucide="thumbs-up" class="w-3 h-3"></i>
                  <span>${act.votes.length}</span>
                </button>
                <button data-stop-id="${stop.id}" data-act-id="${act.id}" class="del-act-btn text-slate-400 hover:text-rose-600 p-1 cursor-pointer" title="Remove activity">
                  <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                </button>
              </div>
            </div>
          `;
        }).join('');

        return `
          <div>
            <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
              <div class="flex flex-wrap items-start justify-between gap-3">
                <div class="flex items-start gap-3">
                  <button data-lat="${stop.lat}" data-lng="${stop.lng}" class="focus-stop-btn w-8 h-8 rounded-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm flex items-center justify-center shrink-0 cursor-pointer" title="Focus on map">
                    ${idx + 1}
                  </button>
                  <div>
                    <div class="flex items-center gap-2 flex-wrap">
                      <h3 class="text-sm sm:text-base font-bold text-slate-900">${escapeHtml(stop.name)}</h3>
                      <span class="text-xs font-medium text-indigo-700 bg-indigo-50 px-2 py-0.5 rounded-md">${arrivalStr}${stop.nights > 0 ? ' – ' + departStr : ''} (${stop.nights}n)</span>
                    </div>
                    <p class="text-xs text-slate-500 mt-0.5">${escapeHtml(stop.notes || 'No notes yet')}</p>
                  </div>
                </div>
                <div class="flex items-center gap-1">
                  <button data-idx="${idx}" class="move-up-btn p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 disabled:opacity-30 cursor-pointer" ${idx === 0 ? 'disabled' : ''} title="Move up">
                    <i data-lucide="chevron-up" class="w-4 h-4"></i>
                  </button>
                  <button data-idx="${idx}" class="move-down-btn p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 disabled:opacity-30 cursor-pointer" ${idx === state.stops.length - 1 ? 'disabled' : ''} title="Move down">
                    <i data-lucide="chevron-down" class="w-4 h-4"></i>
                  </button>
                  <button data-stop-id="${stop.id}" class="del-stop-btn p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 cursor-pointer" title="Delete stop">
                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                  </button>
                </div>
              </div>

              <div class="mt-3 space-y-2">
                ${activitiesHtml}
                <form data-stop-id="${stop.id}" class="add-act-form flex gap-2 pt-1">
                  <input type="text" required placeholder="Propose an activity or restaurant..." class="flex-1 bg-slate-50 border border-slate-200 rounded-lg px-3 py-1.5 text-xs focus:ring-2 focus:ring-indigo-500 focus:outline-none" />
                  <button type="submit" class="bg-slate-800 hover:bg-slate-900 text-white text-xs font-semibold px-3 py-1.5 rounded-lg cursor-pointer">Propose</button>
                </form>
              </div>
            </div>
            ${nextLegHtml}
          </div>
        `;
      }).join('');
    }

    function renderExpenses() {
      const catFilter = document.getElementById('expenseCategoryFilter').value;
      const payerFilter = document.getElementById('expensePayerFilter');
      const prevPayer = payerFilter.value;
      payerFilter.innerHTML = `<option value="ALL">All Payers</option>` + state.members.map(m =>
        `<option value="${m.id}" ${m.id === prevPayer ? 'selected' : ''}>Paid by ${escapeHtml(m.name)}</option>`
      ).join('');

      const filtered = state.expenses.filter(e =>
        (catFilter === 'ALL' || e.category === catFilter) &&
        (payerFilter.value === 'ALL' || e.payerId === payerFilter.value)
      );

      const listEl = document.getElementById('expensesList');
      if (filtered.length === 0) {
        listEl.innerHTML = `<div class="bg-white rounded-2xl border border-dashed border-slate-300 p-8 text-center text-sm text-slate-500">No expenses match the current filter.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(exp => {
        const payer = getMember(exp.payerId);
        const participantsCount = Object.keys(exp.splits || {}).length;
        const userShare = (exp.splits && exp.splits[state.activeUserId]) ? exp.splits[state.activeUserId] : 0;
        return `
          <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-sm flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-9 h-9 rounded-xl text-white font-bold text-xs flex items-center justify-center shrink-0" style="background:${payer.color}">
                ${escapeHtml(payer.name.slice(0, 1).toUpperCase())}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="text-sm font-bold text-slate-900 truncate">${escapeHtml(exp.title)}</span>
                  <span class="text-[10px] font-semibold bg-slate-100 text-slate-600 px-2 py-0.5 rounded-full">${escapeHtml(exp.category)}</span>
                </div>
                <p class="text-xs text-slate-500">
                  Paid by <strong>${escapeHtml(payer.name)}</strong> • Split (${exp.splitMode}) across ${participantsCount} • Your share: ${formatMoneyPrecise(userShare)}
                </p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <span class="text-sm sm:text-base font-bold text-slate-900">${formatMoney(exp.amount)}</span>
              <button data-exp-id="${exp.id}" class="del-exp-btn text-slate-400 hover:text-rose-600 p-1.5 rounded-lg hover:bg-rose-50 cursor-pointer" title="Delete expense">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderSettlement() {
      const fin = computeFinancials();
      const xferEl = document.getElementById('settlementTransfersList');

      if (fin.transfers.length === 0) {
        xferEl.innerHTML = `<div class="bg-emerald-50 border border-emerald-200 text-emerald-800 rounded-xl p-4 text-xs font-medium">All group expenses are balanced. No transfers needed!</div>`;
      } else {
        xferEl.innerHTML = fin.transfers.map(t => {
          const from = getMember(t.fromId);
          const to = getMember(t.toId);
          return `
            <div class="flex items-center justify-between gap-3 p-3 rounded-xl border ${t.settled ? 'bg-slate-50 border-slate-200 opacity-65' : 'bg-indigo-50/50 border-indigo-200'}">
              <div class="flex items-center gap-2 min-w-0">
                <span class="w-7 h-7 rounded-full text-white text-xs font-bold flex items-center justify-center shrink-0" style="background:${from.color}">${escapeHtml(from.name.slice(0, 1))}</span>
                <span class="text-xs sm:text-sm font-semibold text-slate-800 truncate">${escapeHtml(from.name)}</span>
                <i data-lucide="arrow-right" class="w-3.5 h-3.5 text-slate-400 shrink-0"></i>
                <span class="w-7 h-7 rounded-full text-white text-xs font-bold flex items-center justify-center shrink-0" style="background:${to.color}">${escapeHtml(to.name.slice(0, 1))}</span>
                <span class="text-xs sm:text-sm font-semibold text-slate-800 truncate">${escapeHtml(to.name)}</span>
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <span class="text-sm font-bold ${t.settled ? 'line-through text-slate-500' : 'text-indigo-700'}">${formatMoneyPrecise(t.amount)}</span>
                <button data-key="${escapeHtml(t.key)}" class="toggle-settled-btn text-[11px] font-semibold px-2.5 py-1 rounded-lg border cursor-pointer transition ${t.settled ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-700 border-slate-300 hover:bg-emerald-50'}">
                  ${t.settled ? 'Settled ✓' : 'Mark Paid'}
                </button>
              </div>
            </div>
          `;
        }).join('');
      }

      const maxPairwise = Math.max(0, (state.members.length * (state.members.length - 1)) / 2);
      document.getElementById('settlementSavingsNote').textContent =
        `Simplified ${state.expenses.length} expenses across ${state.members.length} travelers into ${fin.transfers.length} transfer${fin.transfers.length === 1 ? '' : 's'} (vs. up to ${maxPairwise} pairwise debts).`;

      const balEl = document.getElementById('memberBalancesList');
      balEl.innerHTML = state.members.map(m => {
        const paid = fin.paid[m.id] || 0;
        const share = fin.share[m.id] || 0;
        const net = fin.net[m.id] || 0;
        const badgeClass = net > 0.5 ? 'text-emerald-700 bg-emerald-50' : net < -0.5 ? 'text-rose-700 bg-rose-50' : 'text-slate-600 bg-slate-100';
        const netLabel = net > 0.5 ? `+${formatMoneyPrecise(net)} owed` : net < -0.5 ? `-${formatMoneyPrecise(Math.abs(net))} owes` : 'Settled';
        return `
          <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200/80">
            <div class="flex items-center gap-2.5">
              <span class="w-8 h-8 rounded-full text-white text-xs font-bold flex items-center justify-center" style="background:${m.color}">${escapeHtml(m.name.slice(0, 1))}</span>
              <div>
                <div class="text-sm font-bold text-slate-900">${escapeHtml(m.name)}</div>
                <div class="text-[11px] text-slate-500">Paid ${formatMoney(paid)} • Share ${formatMoney(share)}</div>
              </div>
            </div>
            <span class="text-xs font-bold px-2.5 py-1 rounded-lg ${badgeClass}">${netLabel}</span>
          </div>
        `;
      }).join('');

      renderCharts(fin);
    }

    function renderCharts(fin) {
      if (currentTab !== 'settlement') return;
      const catCtx = document.getElementById('categoryChart').getContext('2d');
      const balCtx = document.getElementById('balanceChart').getContext('2d');

      if (categoryChartInstance) categoryChartInstance.destroy();
      if (balanceChartInstance) balanceChartInstance.destroy();

      const catLabels = Object.keys(fin.categoryTotals).filter(k => fin.categoryTotals[k] > 0);
      const catData = catLabels.map(k => fin.categoryTotals[k]);

      categoryChartInstance = new Chart(catCtx, {
        type: 'doughnut',
        data: {
          labels: catLabels.length ? catLabels : ['No Data'],
          datasets: [{
            data: catData.length ? catData : [1],
            backgroundColor: ['#4f46e5', '#059669', '#f59e0b', '#ec4899', '#0ea5e9'],
            borderWidth: 2,
            borderColor: '#ffffff'
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { position: 'bottom' } }
        }
      });

      balanceChartInstance = new Chart(balCtx, {
        type: 'bar',
        data: {
          labels: state.members.map(m => m.name),
          datasets: [
            {
              label: 'Total Paid',
              data: state.members.map(m => Math.round(fin.paid[m.id] || 0)),
              backgroundColor: '#4f46e5',
              borderRadius: 6
            },
            {
              label: 'Fair Share',
              data: state.members.map(m => Math.round(fin.share[m.id] || 0)),
              backgroundColor: '#94a3b8',
              borderRadius: 6
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { position: 'bottom' } },
          scales: { y: { beginAtZero: true } }
        }
      });
    }

    function renderGroupAndFeed() {
      const memEl = document.getElementById('membersManageList');
      memEl.innerHTML = state.members.map(m => `
        <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 border border-slate-200/80">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-full text-white text-xs font-bold flex items-center justify-center" style="background:${m.color}">${escapeHtml(m.name.slice(0, 1))}</span>
            <div>
              <span class="text-sm font-bold text-slate-900">${escapeHtml(m.name)}</span>
              ${m.id === state.activeUserId ? '<span class="ml-1.5 text-[10px] font-bold bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded-full">You</span>' : ''}
            </div>
          </div>
          <div class="flex items-center gap-2">
            <button data-member-id="${m.id}" class="switch-user-btn text-xs font-semibold text-indigo-600 hover:underline cursor-pointer">Switch To</button>
            ${state.members.length > 2 ? `<button data-member-id="${m.id}" class="del-member-btn text-slate-400 hover:text-rose-600 p-1 cursor-pointer" title="Remove member"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>` : ''}
          </div>
        </div>
      `).join('');

      const feedEl = document.getElementById('activityFeedList');
      feedEl.innerHTML = state.activityLog.map(item => `
        <div class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 border border-slate-100">
          <span class="w-2 h-2 rounded-full bg-indigo-500 mt-1.5 shrink-0"></span>
          <div class="min-w-0 flex-1">
            <p class="text-xs text-slate-700">${escapeHtml(item.text)}</p>
            <span class="text-[10px] text-slate-400">${escapeHtml(item.time)}</span>
          </div>
        </div>
      `).join('');
    }

    function renderAll() {
      saveState();
      renderHeaderAndKpis();
      renderMap();
      renderStops();
      renderExpenses();
      renderSettlement();
      renderGroupAndFeed();

      document.querySelectorAll('.tab-btn').forEach(btn => {
        const active = btn.dataset.tab === currentTab;
        btn.className = `tab-btn flex-1 min-w-[120px] inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition cursor-pointer ${
          active ? 'bg-indigo-600 text-white shadow-sm' : 'text-slate-600 hover:bg-slate-100'
        }`;
      });
      document.querySelectorAll('.tab-panel').forEach(panel => {
        panel.classList.toggle('hidden', panel.id !== `tab-${currentTab}`);
      });

      if (window.lucide) lucide.createIcons();
    }

    function openModal(id) {
      const m = document.getElementById(id);
      m.classList.remove('hidden');
      m.classList.add('flex');
    }
    function closeAllModals() {
      document.querySelectorAll('#stopModal, #expenseModal, #tripModal, #memberModal, #shareModal').forEach(m => {
        m.classList.add('hidden');
        m.classList.remove('flex');
      });
    }

    function renderExpenseSplitInputs() {
      const mode = document.getElementById('expSplitModeInput').value;
      const box = document.getElementById('expSplitDetails');
      if (mode === 'equal') {
        box.innerHTML = `<p class="text-xs text-slate-600">Split equally across all ${state.members.length} travelers.</p>`;
        return;
      }
      if (mode === 'selected') {
        box.innerHTML = state.members.map(m => `
          <label class="flex items-center justify-between text-xs font-medium text-slate-700 cursor-pointer">
            <span>${escapeHtml(m.name)}</span>
            <input type="checkbox" name="splitCheck" value="${m.id}" checked class="rounded text-emerald-600" />
          </label>
        `).join('');
        return;
      }
      if (mode === 'exact') {
        box.innerHTML = state.members.map(m => `
          <div class="flex items-center justify-between gap-2 text-xs">
            <span class="font-medium text-slate-700">${escapeHtml(m.name)}</span>
            <input type="number" step="0.01" min="0" data-exact-id="${m.id}" value="0" class="exp-exact-input w-28 border border-slate-300 rounded-md px-2 py-1 text-right" />
          </div>
        `).join('');
        return;
      }
      if (mode === 'shares') {
        box.innerHTML = state.members.map(m => `
          <div class="flex items-center justify-between gap-2 text-xs">
            <span class="font-medium text-slate-700">${escapeHtml(m.name)}</span>
            <input type="number" step="0.5" min="0" data-share-id="${m.id}" value="1" class="exp-share-input w-20 border border-slate-300 rounded-md px-2 py-1 text-right" />
          </div>
        `).join('');
      }
    }

    function copyTextFallback(text) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast('Copied to clipboard!')).catch(() => {
          fallbackExecCopy(text);
        });
      } else {
        fallbackExecCopy(text);
      }
    }
    function fallbackExecCopy(text) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); showToast('Copied to clipboard!'); } catch (e) { showToast('Copy failed'); }
      document.body.removeChild(ta);
    }

    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        currentTab = btn.dataset.tab;
        renderAll();
      });
    });

    document.querySelectorAll('.close-modal').forEach(btn => btn.addEventListener('click', closeAllModals));

    document.getElementById('activeUserSelect').addEventListener('change', e => {
      state.activeUserId = e.target.value;
      renderAll();
    });

    document.getElementById('currencySelect').addEventListener('change', e => {
      state.currency = e.target.value;
      renderAll();
    });

    document.getElementById('fitMapBtn').addEventListener('click', fitMapBounds);

    document.getElementById('openAddStopBtn').addEventListener('click', () => {
      document.getElementById('stopForm').reset();
      document.getElementById('coordStatusText').textContent = 'Type a city and click "Find Coords", or pick a quick preset below.';
      openModal('stopModal');
    });

    document.querySelectorAll('.preset-city-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.getElementById('stopNameInput').value = btn.dataset.city;
        document.getElementById('stopLatInput').value = btn.dataset.lat;
        document.getElementById('stopLngInput').value = btn.dataset.lng;
        document.getElementById('coordStatusText').textContent = `Loaded coordinates for ${btn.dataset.city}.`;
      });
    });

    document.getElementById('lookupCoordsBtn').addEventListener('click', async () => {
      const q = document.getElementById('stopNameInput').value.trim();
      const status = document.getElementById('coordStatusText');
      if (!q) { status.textContent = 'Enter a city name first.'; return; }
      status.textContent = 'Looking up coordinates...';
      try {
        const res = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(q)}&count=1&language=en&format=json`);
        const data = await res.json();
        if (data && data.results && data.results.length > 0) {
          const hit = data.results[0];
          document.getElementById('stopLatInput').value = hit.latitude.toFixed(4);
          document.getElementById('stopLngInput').value = hit.longitude.toFixed(4);
          status.textContent = `Found: ${hit.name}${hit.country ? ', ' + hit.country : ''}`;
        } else {
          status.textContent = 'City not found. Enter latitude/longitude manually.';
        }
      } catch (err) {
        status.textContent = 'Lookup unavailable offline. Enter latitude/longitude manually.';
      }
    });

    document.getElementById('stopForm').addEventListener('submit', e => {
      e.preventDefault();
      const name = document.getElementById('stopNameInput').value.trim();
      const lat = parseFloat(document.getElementById('stopLatInput').value);
      const lng = parseFloat(document.getElementById('stopLngInput').value);
      const nights = parseInt(document.getElementById('stopNightsInput').value, 10) || 0;
      const mode = document.getElementById('stopModeInput').value;
      const notes = document.getElementById('stopNotesInput').value.trim();
      if (!name || isNaN(lat) || isNaN(lng)) return;

      state.stops.push({
        id: 's_' + Date.now(),
        name, lat, lng, nights, mode, notes,
        activities: []
      });
      logActivity(`${getMember(state.activeUserId).name} added stop: ${name} (${nights}n).`);
      closeAllModals();
      renderAll();
      showToast(`Added ${name} to route`);
    });

    document.getElementById('stopsContainer').addEventListener('click', e => {
      const focusBtn = e.target.closest('.focus-stop-btn');
      if (focusBtn && map) {
        map.setView([parseFloat(focusBtn.dataset.lat), parseFloat(focusBtn.dataset.lng)], 9, { animate: true });
        return;
      }
      const upBtn = e.target.closest('.move-up-btn');
      if (upBtn) {
        const idx = parseInt(upBtn.dataset.idx, 10);
        if (idx > 0) {
          [state.stops[idx - 1], state.stops[idx]] = [state.stops[idx], state.stops[idx - 1]];
          renderAll();
        }
        return;
      }
      const downBtn = e.target.closest('.move-down-btn');
      if (downBtn) {
        const idx = parseInt(downBtn.dataset.idx, 10);
        if (idx < state.stops.length - 1) {
          [state.stops[idx + 1], state.stops[idx]] = [state.stops[idx], state.stops[idx + 1]];
          renderAll();
        }
        return;
      }
      const delStop = e.target.closest('.del-stop-btn');
      if (delStop) {
        const sid = delStop.dataset.stopId;
        const stop = state.stops.find(s => s.id === sid);
        state.stops = state.stops.filter(s => s.id !== sid);
        if (stop) logActivity(`${getMember(state.activeUserId).name} removed stop: ${stop.name}.`);
        renderAll();
        return;
      }
      const voteBtn = e.target.closest('.vote-act-btn');
      if (voteBtn) {
        const stop = state.stops.find(s => s.id === voteBtn.dataset.stopId);
        const act = stop && stop.activities.find(a => a.id === voteBtn.dataset.actId);
        if (act) {
          const i = act.votes.indexOf(state.activeUserId);
          if (i >= 0) act.votes.splice(i, 1);
          else act.votes.push(state.activeUserId);
          renderAll();
        }
        return;
      }
      const statusBtn = e.target.closest('.toggle-act-status');
      if (statusBtn) {
        const stop = state.stops.find(s => s.id === statusBtn.dataset.stopId);
        const act = stop && stop.activities.find(a => a.id === statusBtn.dataset.actId);
        if (act) {
          act.status = act.status === 'Confirmed' ? 'Proposed' : 'Confirmed';
          renderAll();
        }
        return;
      }
      const delAct = e.target.closest('.del-act-btn');
      if (delAct) {
        const stop = state.stops.find(s => s.id === delAct.dataset.stopId);
        if (stop) {
          stop.activities = stop.activities.filter(a => a.id !== delAct.dataset.actId);
          renderAll();
        }
      }
    });

    document.getElementById('stopsContainer').addEventListener('change', e => {
      const modeSel = e.target.closest('.stop-mode-select');
      if (modeSel) {
        const stop = state.stops.find(s => s.id === modeSel.dataset.stopId);
        if (stop) {
          stop.mode = modeSel.value;
          renderAll();
        }
      }
    });

    document.getElementById('stopsContainer').addEventListener('submit', e => {
      const form = e.target.closest('.add-act-form');
      if (!form) return;
      e.preventDefault();
      const input = form.querySelector('input');
      const title = input.value.trim();
      if (!title) return;
      const stop = state.stops.find(s => s.id === form.dataset.stopId);
      if (stop) {
        stop.activities.push({
          id: 'a_' + Date.now(),
          title,
          proposerId: state.activeUserId,
          votes: [state.activeUserId],
          status: 'Proposed'
        });
        logActivity(`${getMember(state.activeUserId).name} proposed "${title}" in ${stop.name}.`);
        renderAll();
      }
    });

    document.getElementById('expenseCategoryFilter').addEventListener('change', renderExpenses);
    document.getElementById('expensePayerFilter').addEventListener('change', renderExpenses);

    document.getElementById('openAddExpenseBtn').addEventListener('click', () => {
      document.getElementById('expenseForm').reset();
      document.getElementById('expCurrLabel').textContent = state.currency;
      document.getElementById('expPayerInput').innerHTML = state.members.map(m =>
        `<option value="${m.id}" ${m.id === state.activeUserId ? 'selected' : ''}>${escapeHtml(m.name)}</option>`
      ).join('');
      document.getElementById('expSplitError').classList.add('hidden');
      renderExpenseSplitInputs();
      openModal('expenseModal');
    });

    document.getElementById('expSplitModeInput').addEventListener('change', renderExpenseSplitInputs);

    document.getElementById('expenseForm').addEventListener('submit', e => {
      e.preventDefault();
      const title = document.getElementById('expTitleInput').value.trim();
      const amount = parseFloat(document.getElementById('expAmountInput').value);
      const category = document.getElementById('expCategoryInput').value;
      const payerId = document.getElementById('expPayerInput').value;
      const splitMode = document.getElementById('expSplitModeInput').value;
      const errEl = document.getElementById('expSplitError');
      errEl.classList.add('hidden');

      if (!title || isNaN(amount) || amount <= 0) return;

      const splits = {};
      if (splitMode === 'equal') {
        const each = amount / state.members.length;
        state.members.forEach(m => { splits[m.id] = each; });
      } else if (splitMode === 'selected') {
        const checked = Array.from(document.querySelectorAll('input[name="splitCheck"]:checked')).map(c => c.value);
        if (checked.length === 0) {
          errEl.textContent = 'Select at least one participant.';
          errEl.classList.remove('hidden');
          return;
        }
        const each = amount / checked.length;
        checked.forEach(id => { splits[id] = each; });
      } else if (splitMode === 'exact') {
        let sum = 0;
        document.querySelectorAll('.exp-exact-input').forEach(inp => {
          const v = parseFloat(inp.value) || 0;
          if (v > 0) splits[inp.dataset.exactId] = v;
          sum += v;
        });
        if (Math.abs(sum - amount) > 0.5) {
          errEl.textContent = `Exact amounts sum to ${formatMoneyPrecise(sum)}, must equal ${formatMoneyPrecise(amount)}.`;
          errEl.classList.remove('hidden');
          return;
        }
      } else if (splitMode === 'shares') {
        let totalShares = 0;
        const weights = {};
        document.querySelectorAll('.exp-share-input').forEach(inp => {
          const w = parseFloat(inp.value) || 0;
          if (w > 0) { weights[inp.dataset.shareId] = w; totalShares += w; }
        });
        if (totalShares <= 0) {
          errEl.textContent = 'Total shares must be greater than 0.';
          errEl.classList.remove('hidden');
          return;
        }
        Object.entries(weights).forEach(([id, w]) => { splits[id] = amount * (w / totalShares); });
      }

      state.expenses.unshift({
        id: 'e_' + Date.now(),
        title, amount, category, payerId,
        date: state.startDate,
        splitMode, splits
      });
      logActivity(`${getMember(payerId).name} logged "${title}" (${formatMoney(amount)}).`);
      closeAllModals();
      renderAll();
      showToast('Expense added & settlements updated');
    });

    document.getElementById('expensesList').addEventListener('click', e => {
      const delBtn = e.target.closest('.del-exp-btn');
      if (delBtn) {
        const exp = state.expenses.find(x => x.id === delBtn.dataset.expId);
        state.expenses = state.expenses.filter(x => x.id !== delBtn.dataset.expId);
        if (exp) logActivity(`${getMember(state.activeUserId).name} deleted expense "${exp.title}".`);
        renderAll();
      }
    });

    document.getElementById('settlementTransfersList').addEventListener('click', e => {
      const btn = e.target.closest('.toggle-settled-btn');
      if (!btn) return;
      const key = btn.dataset.key;
      const idx = state.settledTransferKeys.indexOf(key);
      if (idx >= 0) {
        state.settledTransferKeys.splice(idx, 1);
      } else {
        state.settledTransferKeys.push(key);
        logActivity(`${getMember(state.activeUserId).name} marked a settlement transfer as paid.`);
      }
      renderAll();
    });

    document.getElementById('copySettlementBtn').addEventListener('click', () => {
      const fin = computeFinancials();
      const lines = [`${state.tripName} — Smart Settlement Summary (Total: ${formatMoney(fin.totalSpend)})`];
      if (fin.transfers.length === 0) {
        lines.push('All expenses are settled.');
      } else {
        fin.transfers.forEach(t => {
          lines.push(`• ${getMember(t.fromId).name} pays ${getMember(t.toId).name}: ${formatMoneyPrecise(t.amount)}${t.settled ? ' [Settled]' : ''}`);
        });
      }
      copyTextFallback(lines.join('\n'));
    });

    document.getElementById('editTripBtn').addEventListener('click', () => {
      document.getElementById('tripNameInput').value = state.tripName;
      document.getElementById('tripStartInput').value = state.startDate;
      openModal('tripModal');
    });

    document.getElementById('tripForm').addEventListener('submit', e => {
      e.preventDefault();
      state.tripName = document.getElementById('tripNameInput').value.trim() || state.tripName;
      state.startDate = document.getElementById('tripStartInput').value || state.startDate;
      closeAllModals();
      renderAll();
    });

    document.getElementById('resetDemoBtn').addEventListener('click', () => {
      state = getDefaultState();
      try { window.location.hash = ''; } catch (e) {}
      closeAllModals();
      renderAll();
      showToast('Sample trip restored');
    });

    document.getElementById('openGroupBtn').addEventListener('click', () => {
      currentTab = 'group';
      renderAll();
    });

    document.getElementById('addMemberInlineBtn').addEventListener('click', () => {
      document.getElementById('memberForm').reset();
      openModal('memberModal');
    });

    document.getElementById('memberForm').addEventListener('submit', e => {
      e.preventDefault();
      const name = document.getElementById('memberNameInput').value.trim();
      if (!name) return;
      const color = AVATAR_COLORS[state.members.length % AVATAR_COLORS.length];
      state.members.push({ id: 'm_' + Date.now(), name, color });
      logActivity(`${name} joined the trip group.`);
      closeAllModals();
      renderAll();
      showToast(`Added ${name} to group`);
    });

    document.getElementById('membersManageList').addEventListener('click', e => {
      const sw = e.target.closest('.switch-user-btn');
      if (sw) {
        state.activeUserId = sw.dataset.memberId;
        renderAll();
        return;
      }
      const del = e.target.closest('.del-member-btn');
      if (del && state.members.length > 2) {
        const mid = del.dataset.memberId;
        const m = getMember(mid);
        state.members = state.members.filter(x => x.id !== mid);
        if (state.activeUserId === mid) state.activeUserId = state.members[0].id;
        logActivity(`${m.name} left the trip group.`);
        renderAll();
      }
    });

    document.getElementById('openShareBtn').addEventListener('click', () => {
      document.getElementById('importJsonInput').value = '';
      openModal('shareModal');
    });

    document.getElementById('copyShareLinkBtn').addEventListener('click', () => {
      try {
        const encoded = btoa(unescape(encodeURIComponent(JSON.stringify(state))));
        const url = window.location.href.split('#')[0] + '#trip=' + encoded;
        copyTextFallback(url);
      } catch (e) {
        showToast('Could not encode link');
      }
    });

    document.getElementById('downloadJsonBtn').addEventListener('click', () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `${state.tripName.toLowerCase().replace(/[^a-z0-9]+/g, '-')}.json`;
      a.click();
      URL.revokeObjectURL(a.href);
      showToast('Trip JSON downloaded');
    });

    document.getElementById('importJsonBtn').addEventListener('click', () => {
      try {
        const raw = document.getElementById('importJsonInput').value.trim();
        const parsed = JSON.parse(raw);
        if (!parsed || !Array.isArray(parsed.members) || !Array.isArray(parsed.stops)) {
          showToast('Invalid trip JSON format');
          return;
        }
        state = parsed;
        closeAllModals();
        renderAll();
        showToast('Trip imported successfully!');
      } catch (e) {
        showToast('Invalid JSON syntax');
      }
    });

    window.addEventListener('DOMContentLoaded', renderAll);
  </script>
</body>
</html>
