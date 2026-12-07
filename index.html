<!DOCTYPE html>
<html lang="kn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KundaFresh - Pro Shop Owner App</title>
  <style>
    :root { --primary: #0f766e; --primary-dark: #115e59; --accent: #f97316; --bg: #f1f5f9; --card: #ffffff; --text: #0f172a; --muted: #64748b; --border: #cbd5e1; --success: #16a34a; --danger: #dc2626; --blue: #0284c7; --purple: #6d28d9; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 70px; }
    header { background: linear-gradient(135deg, #115e59 0%, #0f172a 100%); color: white; padding: 13px 16px; position: sticky; top: 0; z-index: 120; box-shadow: 0 4px 14px rgba(15,23,42,0.24); }
    .header-inner { max-width: 780px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; gap: 6px; flex-wrap: wrap; }
    .brand h1 { font-size: 1.1rem; font-weight: 800; }
    .brand small { font-size: 0.68rem; color: #99f6e4; display: block; }
    .hdr-actions { display: flex; gap: 5px; align-items: center; flex-wrap: wrap; }

    .shop-toggle-pill { display: inline-flex; align-items: center; gap: 6px; padding: 6px 11px; border-radius: 999px; font-size: 0.72rem; font-weight: 800; border: none; cursor: pointer; transition: 0.2s; }
    .shop-open { background: #16a34a; color: #fff; box-shadow: 0 0 0 3px rgba(22,163,74,0.25); }
    .shop-closed { background: #dc2626; color: #fff; box-shadow: 0 0 0 3px rgba(220,38,38,0.25); }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: #fff; }

    .container { max-width: 780px; margin: 0 auto; padding: 14px; }
    .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; margin-bottom: 12px; }
    @media(min-width:600px){ .stats-grid { grid-template-columns: repeat(4, 1fr); } }
    .stat-box { background: white; padding: 11px 10px; border-radius: 13px; text-align: center; border: 1px solid #e2e8f0; box-shadow: 0 1px 4px rgba(0,0,0,0.03); }
    .stat-box small { font-size: 0.67rem; color: var(--muted); display: block; font-weight: 700; }
    .stat-box b { font-size: 1.14rem; display: block; margin-top: 3px; color: var(--primary); }

    .card { background: var(--card); border-radius: 15px; padding: 14px; margin-bottom: 12px; border: 1px solid #e2e8f0; box-shadow: 0 2px 6px rgba(0,0,0,0.04); }
    label { font-size: 0.75rem; font-weight: 700; color: var(--primary); display: block; margin-top: 8px; margin-bottom: 4px; }
    label:first-child { margin-top: 0; }
    select, input, textarea { width: 100%; padding: 9px 11px; border: 1.5px solid var(--border); border-radius: 10px; font-size: 0.88rem; background: #fff; outline: none; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

    .tabs { display: flex; gap: 6px; margin-bottom: 12px; overflow-x: auto; padding-bottom: 2px; }
    .tab-btn { padding: 8px 13px; border-radius: 10px; border: 1px solid #cbd5e1; background: white; font-weight: 800; font-size: 0.78rem; cursor: pointer; white-space: nowrap; }
    .tab-btn.active { background: var(--primary); color: white; border-color: var(--primary); }

    .btn { background: var(--primary); color: white; border: none; padding: 9px 12px; border-radius: 10px; font-weight: 700; cursor: pointer; font-size: 0.8rem; text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: 5px; }
    .btn-accent { background: var(--accent); }
    .btn-success { background: var(--success); }
    .btn-danger { background: var(--danger); }
    .btn-blue { background: var(--blue); }
    .btn-purple { background: var(--purple); }
    .btn-sm { padding: 6px 10px; font-size: 0.74rem; }

    .pill { padding: 3px 9px; border-radius: 14px; font-size: 0.7rem; font-weight: 800; background: #fef3c7; color: #92400e; }
    .pill.ok { background: #dcfce7; color: #166534; }
    .pill.warn { background: #ffedd5; color: #9a3412; }
    .pill.bad { background: #fee2e2; color: #991b1b; }

    .order-card, .item-row { border: 1px solid #cbd5e1; border-radius: 13px; padding: 12px; margin-top: 10px; background: #f8fafc; font-size: 0.85rem; }
    .order-note { margin-top: 6px; font-size: 0.8rem; font-weight: 800; color: #9a3412; background: #ffedd5; padding: 5px 9px; border-radius: 8px; }
    .item-row.out-of-stock { opacity: 0.78; background: #fef2f2; border-color: #fecaca; }
    .row-flex { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
    .locked-box { padding: 10px 12px; border-radius: 10px; background: #f0fdfa; border: 1.5px solid #99f6e4; font-weight: 800; color: var(--primary-dark); font-size: 0.86rem; }
    .closed-banner { padding: 10px 12px; border-radius: 12px; background: #fee2e2; color: #991b1b; border: 1px solid #fca5a5; font-size: 0.83rem; font-weight: 800; margin-top: 10px; }
    .open-banner { padding: 10px 12px; border-radius: 12px; background: #dcfce7; color: #166534; border: 1px solid #86efac; font-size: 0.83rem; font-weight: 800; margin-top: 10px; }
    .alert-ring-banner { padding: 11px 13px; border-radius: 12px; background: #fef08a; color: #713f12; border: 2px solid #eab308; font-size: 0.85rem; font-weight: 900; margin-bottom: 12px; display: none; animation: pulseAlert 1s infinite alternate; }
    @keyframes pulseAlert { from { transform: scale(1); } to { transform: scale(1.015); } }
    .toast { position: fixed; top: 72px; left: 50%; transform: translateX(-50%); background: #0f172a; color: white; padding: 9px 16px; border-radius: 22px; font-size: 0.84rem; font-weight: 700; z-index: 600; display: none; }

    .modal { display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.65); z-index: 400; align-items: flex-end; justify-content: center; }
    .modal.open { display: flex; }
    .modal-sheet { background: white; width: 100%; max-width: 720px; border-radius: 22px 22px 0 0; padding: 20px; max-height: 92vh; overflow-y: auto; }
    .menu-tabs { display: flex; gap: 6px; overflow-x: auto; margin: 12px 0; padding-bottom: 4px; }
    .menu-tab { padding: 7px 11px; border-radius: 10px; border: 1px solid var(--border); background: #f1f5f9; font-size: 0.74rem; font-weight: 800; cursor: pointer; white-space: nowrap; }
    .menu-tab.active { background: var(--primary); color: #fff; border-color: var(--primary); }
    .wallet-box { background: linear-gradient(135deg, #0f766e 0%, #1e1b4b 100%); color: #fff; border-radius: 16px; padding: 16px; margin-bottom: 12px; }
    .wallet-box small { font-size: 0.72rem; opacity: 0.88; display: block; }
    .wallet-box b { font-size: 1.65rem; font-weight: 900; display: block; margin-top: 4px; }
  </style>
</head>
<body>

<div id="toast" class="toast"></div>

<header>
  <div class="header-inner">
    <div class="brand">
      <h1>🏪 KundaFresh Shop Pro</h1>
      <small id="hdrSub">Firebase RTDB • Secure Shop Owner Portal</small>
    </div>
    <div class="hdr-actions">
      <button type="button" id="soundToggleBtn" class="btn btn-sm btn-success" onclick="toggleAlertSound()">🔔 Sound ON</button>
      <button type="button" id="shopToggleBtn" class="shop-toggle-pill shop-open" style="display:none;" onclick="toggleShopOpenClose()">
        <span class="dot"></span>
        <span id="shopToggleLabel">SHOP OPEN</span>
      </button>
      <button type="button" class="btn btn-sm btn-accent" onclick="pullOwnerCloud(true)">🔄</button>
      <button type="button" class="btn btn-sm btn-blue" onclick="openOwnerMenuModal('profile')">👤 Menu</button>
    </div>
  </div>
</header>

<div class="container">
  <div id="newOrderAlertBanner" class="alert-ring-banner" onclick="stopVisualAlert()">
    🚨 ಹೊಸ ಆರ್ಡರ್ ಬಂದಿದೆ! ಆರ್ಡರ್ ಪರಿಶೀಲಿಸಿ Accept ಮಾಡಿ. (Stop Alert)
  </div>

  <div id="shopLoginCard" class="card">
    <h3 style="font-size:1rem;">🔐 Shop Owner Login</h3>
    <small style="color:var(--muted); display:block; margin-top:3px; margin-bottom:8px;">
      Admin ಕಡೆಯಿಂದ ನೀಡಲಾದ <b>Shop ID</b> ಮತ್ತು <b>Access PIN</b> ನಮೂದಿಸಿ ಲಾಗಿನ್ ಆಗಿ.
    </small>

    <label>ನಿಮ್ಮ Shop ID *</label>
    <input type="text" id="loginShopIdInput" placeholder="ಉದಾ: JAYA09 / JAYAELEC01 / JAYAPLUMB01" autocomplete="off">

    <label>Access PIN / Key *</label>
    <input type="password" id="loginShopPinInput" placeholder="Admin ನೀಡಿದ PIN ನಮೂದಿಸಿ" autocomplete="off">

    <button type="button" class="btn btn-success" style="width:100%; margin-top:12px;" onclick="loginWithShopIdAndPin()">🔓 Login to My Shop</button>
  </div>

  <div id="ownerDashboard" style="display:none;">
    <div class="stats-grid">
      <div class="stat-box">
        <small>Today's Orders</small>
        <b id="sTodayOrders">0</b>
      </div>
      <div class="stat-box">
        <small>Today's Earnings</small>
        <b id="sTodayEarnings" style="color:var(--success);">₹0</b>
      </div>
      <div class="stat-box">
        <small>New / Pending</small>
        <b id="sPendingCount" style="color:var(--accent);">0</b>
      </div>
      <div class="stat-box">
        <small>Total Earnings</small>
        <b id="sTotalEarnings" style="color:var(--blue);">₹0</b>
      </div>
    </div>

    <div class="card">
      <div class="grid-2">
        <div>
          <label>🏪 Active Shop</label>
          <div id="lockedShopBadge" class="locked-box"></div>
        </div>
        <div>
          <label>📍 Assigned Zone & Category</label>
          <div id="lockedZoneCatBadge" class="locked-box"></div>
        </div>
      </div>
      <div id="shopStatusBanner"></div>
    </div>

    <div class="tabs">
      <button type="button" class="tab-btn active" id="tab-orders" onclick="setOwnerTab('orders', this)">📦 Orders</button>
      <button type="button" class="tab-btn" id="tab-items" onclick="setOwnerTab('items', this)">🏷️ Items & Stock</button>
      <button type="button" class="tab-btn" id="tab-earnings" onclick="setOwnerTab('earnings', this)">💰 Daily Earnings</button>
    </div>

    <div id="view-orders">
      <div class="card">
        <div class="row-flex">
          <h3 id="ownerOrdersTitle" style="font-size:1rem;">📦 Shop Orders</h3>
          <input type="text" id="ownerOrderSearch" placeholder="🔍 Order ID / ಹೆಸರು..." oninput="renderOwnerView()" style="max-width:200px; padding:6px 10px; font-size:0.8rem;">
        </div>
        <div id="ownerOrdersBox"></div>
      </div>
    </div>

    <div id="view-items" style="display:none;">
      <div class="card">
        <h3 id="addItemTitle" style="font-size:1rem;">➕ Add New Item to My Shop</h3>
        <label>ಐಟಂ / ಸೇವೆ ಹೆಸರು *</label>
        <input type="text" id="newItemName" placeholder="ಉದಾ: ಬಂಗುಡೆ / Switch Board / Pipe Fitting">
        <div class="grid-2">
          <div>
            <label id="newItemPriceLabel">500g ಬೆಲೆ (₹) *</label>
            <input type="number" id="newItemPrice" min="1" placeholder="ಉದಾ: 140">
          </div>
          <div>
            <label>ಫೋಟೋ URL (ಐಚ್ಛಿಕ)</label>
            <input type="text" id="newItemImg" placeholder="https://...">
          </div>
        </div>
        <button type="button" class="btn btn-success" style="width:100%; margin-top:12px;" onclick="addShopItem()">+ Add Item to My Shop</button>
      </div>

      <div class="card">
        <div class="row-flex">
          <h3 id="ownerItemsTitle" style="font-size:1rem;">🏷️ My Shop Items & Stock</h3>
          <small style="color:var(--muted);">Stock ಇದೆ / Stock ಇಲ್ಲ ಟಾಗಲ್ ಮಾಡಿ</small>
        </div>
        <div id="ownerItemsBox"></div>
      </div>
    </div>

    <div id="view-earnings" style="display:none;">
      <div class="card">
        <h3 style="font-size:1rem;">💰 Daily & Order-wise Shop Earnings</h3>
        <div id="earningsBreakdownBox"></div>
      </div>
    </div>
  </div>
</div>

<!-- Owner Menu Modal -->
<div class="modal" id="ownerMenuModal">
  <div class="modal-sheet">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>👤 Owner Menu</h3>
      <button type="button" class="btn btn-sm btn-danger" onclick="closeOwnerMenuModal()">✕</button>
    </div>

    <div class="menu-tabs">
      <button type="button" class="menu-tab active" id="mtab-profile" onclick="switchOwnerMenuTab('profile')">👤 Profile</button>
      <button type="button" class="menu-tab" id="mtab-history" onclick="switchOwnerMenuTab('history')">📜 History</button>
      <button type="button" class="menu-tab" id="mtab-withdraw" onclick="switchOwnerMenuTab('withdraw')">💸 Money Withdrawal</button>
      <button type="button" class="menu-tab" id="mtab-help" onclick="switchOwnerMenuTab('help')">📞 Help Center</button>
      <button type="button" class="menu-tab" id="mtab-logout" onclick="switchOwnerMenuTab('logout')">🚪 Login Out</button>
    </div>

    <div id="mpane-profile">
      <label>Owner ಹೆಸರು *</label>
      <input type="text" id="ownProfName" placeholder="ಉದಾ: ಜಯಲಕ್ಷ್ಮಿ">
      <label>ಮೊಬೈಲ್ ನಂಬರ್ (10 ಅಂಕಿ) *</label>
      <input type="tel" id="ownProfPhone" maxlength="10" placeholder="9876543210">
      <label>ಶಾಪ್ ವಿಳಾಸ / ಲ್ಯಾಂಡ್‌ಮಾರ್ಕ್</label>
      <textarea id="ownProfAddr" rows="2" placeholder="ಉದಾ: ಬಗ್ವಾಡಿ ರಸ್ತೆ, ಕುಂದಾಪುರ"></textarea>
      <div class="locked-box" style="margin-top:10px;" id="menuShopSummaryBox">Shop: Not Logged In</div>
      <button type="button" class="btn btn-success" style="width:100%; margin-top:12px;" onclick="saveOwnerProfile()">💾 Save Profile</button>
    </div>

    <div id="mpane-history" style="display:none;">
      <div id="ownerHistoryBox"></div>
    </div>

    <div id="mpane-withdraw" style="display:none;">
      <div class="wallet-box">
        <small>Available Shop Earnings to Withdraw</small>
        <b id="ownerAvailBalDisplay">₹0</b>
        <small id="ownerWdSubInfo" style="margin-top:4px;">Total Earned: ₹0 • Pending: ₹0 • Paid: ₹0</small>
      </div>

      <label>Withdraw ಮೊತ್ತ (₹) *</label>
      <input type="number" id="ownWdAmount" min="1" placeholder="ಉದಾ: 500">

      <label>ಪಾವತಿ ವಿಧಾನ (UPI ಅಥವಾ Bank Account) *</label>
      <select id="ownWdMethod" onchange="toggleOwnWdFields()">
        <option value="UPI">📱 UPI ID (GPay / PhonePe / Paytm / BHIM)</option>
        <option value="BANK">🏦 Bank Account (Account No + IFSC)</option>
      </select>

      <div id="ownWdUpiBox">
        <label>ನಿಮ್ಮ UPI ID *</label>
        <input type="text" id="ownWdUpiId" placeholder="ಉದಾ: jaya@okicici ಅಥವಾ 9876543210@ybl">
      </div>

      <div id="ownWdBankBox" style="display:none;">
        <label>ಖಾತೆದಾರರ ಹೆಸರು (Account Holder Name) *</label>
        <input type="text" id="ownWdAccHolder" placeholder="ಬ್ಯಾಂಕ್ ಪಾಸ್‌ಬುಕ್‌ನಲ್ಲಿರುವ ಹೆಸರು">
        <div class="grid-2">
          <div>
            <label>Bank Account Number *</label>
            <input type="text" id="ownWdAccNo" placeholder="Account Number">
          </div>
          <div>
            <label>IFSC Code *</label>
            <input type="text" id="ownWdIfsc" placeholder="ಉದಾ: SBIN0001234">
          </div>
        </div>
      </div>

      <button type="button" class="btn btn-purple" style="width:100%; margin-top:12px;" onclick="submitOwnerWithdraw()">💸 Request Withdraw</button>
      <div id="ownerWdHistoryBox" style="margin-top:12px;"></div>
    </div>

    <div id="mpane-help" style="display:none;">
      <div class="card" style="background:#f0fdfa; border-color:#99f6e4; text-align:center; margin-bottom:0;">
        <h4 style="font-size:1rem; color:var(--primary-dark); margin-bottom:6px;">📞 KundaFresh Owner Help Center</h4>
        <p style="font-size:0.82rem; color:var(--muted); margin-bottom:12px;">
          ಆರ್ಡರ್, Shop ID / PIN ಅಥವಾ Money Withdrawal ಸಹಾಯಕ್ಕಾಗಿ ತಕ್ಷಣ ಸಂಪರ್ಕಿಸಿ:
        </p>
        <div style="display:flex; gap:8px; justify-content:center; flex-wrap:wrap;">
          <a class="btn btn-success" href="https://wa.me/919876543210?text=%F0%9F%8F%AA%20KundaFresh%20Owner%20Help%20Center" target="_blank" rel="noopener noreferrer">💬 WhatsApp Support</a>
          <a class="btn btn-blue" href="tel:9876543210">📞 Call Support</a>
        </div>
      </div>
    </div>

    <div id="mpane-logout" style="display:none;">
      <div class="card" style="background:#fffbeb; border-color:#fde68a; margin-bottom:0;">
        <h4 style="font-size:1rem; color:#92400e;">🚪 Login Out</h4>
        <p style="font-size:0.82rem; color:var(--muted); margin-top:6px;">
          ಈಗ ಲಾಗಿನ್ ಆಗಿರುವ Shop ನಿಂದ Login Out ಆದರೆ, ಮತ್ತೆ Admin ನೀಡಿದ Shop ID ಮತ್ತು PIN ಹಾಕಿ ಲಾಗಿನ್ ಆಗಬೇಕಾಗುತ್ತದೆ.
        </p>
        <button type="button" class="btn btn-danger" style="width:100%; margin-top:12px;" onclick="logoutOwnerShop()">🚪 Confirm Login Out</button>
      </div>
    </div>
  </div>
</div>

<script>
  const RTDB_BASE = "https://hudkoreels-22c3d-default-rtdb.firebaseio.com/kundafresh_rtdb";
  const ORDERS_KEY = "kundafresh_pro_orders_v1";
  const CATALOG_KEY = "kundafresh_pro_catalog_v2";
  const ZONES_KEY = "kundafresh_master_zones_v1";
  const SHOPS_KEY = "kundafresh_master_shops_v1";
  const SHOP_STATUS_KEY = "kundafresh_shop_status_v1";
  const LOCKED_SHOP_KEY = "kundafresh_locked_shop_id";
  const SOUND_KEY = "kundafresh_shop_sound_enabled";
  const OWNER_PROFILE_KEY = "kundafresh_owner_profile_v1";
  const OWNER_WITHDRAW_KEY = "kundafresh_owner_withdraws_v1";

  const CAT_LABELS = {
    fish: "Fresh Fish",
    chicken: "Chicken",
    grocery: "Grocery",
    fruits: "Fruits",
    masala: "Masala",
    dairy: "Dairy Products",
    home_products: "Home Products",
    electric: "Electric Work",
    plumbing: "Plumbing Work",
    climber: "Tree Climber",
    grass_cutting: "Grass Cutting"
  };

  const PACKET_CATS = ["dairy", "home_products"];
  const SERVICE_CATS = ["electric", "plumbing", "climber", "grass_cutting"];

  const DEFAULT_ZONES = ["Bagvadi - Hemmadi - Noojadi - Haklady", "Kundapura - Koteshwara - Tekkatte"];
  const DEFAULT_SHOPS = [
    { shopId: "JAYA09", name: "Jayalakshmi Fresh Fish", cat: "fish", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", pin: "1111" },
    { shopId: "JAYAELEC01", name: "Jayalakshmi Electric", cat: "electric", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", pin: "2222" },
    { shopId: "JAYAPLUMB01", name: "Jayalakshmi Plumbing", cat: "plumbing", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", pin: "3333" },
    { shopId: "SHOP_CHICKEN_Z1", name: "Chicken - Zone 1", cat: "chicken", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", pin: "5294" },
    { shopId: "SHOP_FISH_Z2", name: "Fresh Fish - Zone 2", cat: "fish", zone: "Kundapura - Koteshwara - Tekkatte", pin: "8319" }
  ];

  const DEFAULT_CATALOG = [
    { id: "z1_f1", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "JAYA09", shopName: "Jayalakshmi Fresh Fish", cat: "fish", name: "ಬಂಗುಡೆ (Bangude)", pricePer500g: 120, inStock: true, img: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=300&q=75" },
    { id: "z1_f2", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "JAYA09", shopName: "Jayalakshmi Fresh Fish", cat: "fish", name: "ಅಂಜಲ್ (Anjal / Seer)", pricePer500g: 480, inStock: true, img: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=300&q=75" },
    { id: "z1_e1", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "JAYAELEC01", shopName: "Jayalakshmi Electric", cat: "electric", name: "Switch Board & Wiring Repair", pricePer500g: 250, inStock: true, img: "" },
    { id: "z1_p1", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "JAYAPLUMB01", shopName: "Jayalakshmi Plumbing", cat: "plumbing", name: "Tap & Pipe Leak Service", pricePer500g: 200, inStock: true, img: "" },
    { id: "z1_c1", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", shopId: "SHOP_CHICKEN_Z1", shopName: "Chicken - Zone 1", cat: "chicken", name: "ಬ್ರಾಯ್ಲರ್ ಚಿಕನ್ (Broiler)", pricePer500g: 115, inStock: true, img: "https://images.unsplash.com/photo-1604503468506-a8da13d82571?auto=format&fit=crop&w=300&q=75" }
  ];

  let currentOwnerTab = "orders";
  let lastOwnerHash = "";
  let seenPendingOrderIds = null;
  let audioCtx = null;

  function normShopKey(v) {
    return String(v || "").trim().toLowerCase().replace(/[\s_-]+/g, "");
  }

  function normText(v) {
    return String(v || "").trim().toLowerCase();
  }

  function getCategoryLabel(cat) {
    return CAT_LABELS[cat] || String(cat || "Fresh Fish");
  }

  function getUnitRateText(cat) {
    if (SERVICE_CATS.includes(cat)) return "Service Charge";
    if (PACKET_CATS.includes(cat)) return "Packet";
    return "500g";
  }

  function isSoundEnabled() {
    const raw = localStorage.getItem(SOUND_KEY);
    return raw === null ? true : raw === "true";
  }

  function updateSoundBtnUI() {
    const btn = document.getElementById("soundToggleBtn");
    if (!btn) return;
    const on = isSoundEnabled();
    btn.className = `btn btn-sm ${on ? "btn-success" : "btn-danger"}`;
    btn.textContent = on ? "🔔 Sound ON" : "🔕 Sound OFF";
  }

  function unlockAudioContext() {
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") audioCtx.resume().catch(() => {});
    } catch (e) {}
  }

  function playBigSirenAlert(repeats = 3) {
    if (!isSoundEnabled()) return;
    unlockAudioContext();
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") audioCtx.resume().catch(() => {});

      const now = audioCtx.currentTime;
      for (let r = 0; r < repeats; r++) {
        const start = now + r * 0.48;
        const osc1 = audioCtx.createOscillator();
        const osc2 = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        osc1.type = "sawtooth";
        osc2.type = "square";
        osc1.frequency.setValueAtTime(780, start);
        osc1.frequency.linearRampToValueAtTime(1180, start + 0.18);
        osc1.frequency.linearRampToValueAtTime(780, start + 0.36);

        osc2.frequency.setValueAtTime(520, start);
        osc2.frequency.linearRampToValueAtTime(880, start + 0.18);
        osc2.frequency.linearRampToValueAtTime(520, start + 0.36);

        gain.gain.setValueAtTime(0.001, start);
        gain.gain.exponentialRampToValueAtTime(0.45, start + 0.04);
        gain.gain.exponentialRampToValueAtTime(0.001, start + 0.4);

        osc1.connect(gain);
        osc2.connect(gain);
        gain.connect(audioCtx.destination);

        osc1.start(start);
        osc2.start(start);
        osc1.stop(start + 0.42);
        osc2.stop(start + 0.42);
      }

      if (navigator.vibrate) navigator.vibrate([350, 150, 350, 150, 450]);
    } catch (e) {}
  }

  function toggleAlertSound() {
    unlockAudioContext();
    const next = !isSoundEnabled();
    localStorage.setItem(SOUND_KEY, String(next));
    updateSoundBtnUI();
    if (next) {
      playBigSirenAlert(2);
      toast("🔔 Big Alert Sound ON ಆಗಿದೆ!");
    } else {
      toast("🔕 Alert Sound OFF ಆಗಿದೆ.");
    }
  }

  function stopVisualAlert() {
    const b = document.getElementById("newOrderAlertBanner");
    if (b) b.style.display = "none";
  }

  function safeNum(v, fallback = 0) {
    const n = Number(v);
    return Number.isFinite(n) ? n : fallback;
  }

  function isUserTypingOrEditing() {
    const active = document.activeElement;
    if (!active) return false;
    const tag = active.tagName;
    return tag === "INPUT" || tag === "TEXTAREA" || tag === "SELECT";
  }

  function toast(msg) {
    const el = document.getElementById("toast");
    if (!el) return;
    el.textContent = msg;
    el.style.display = "block";
    clearTimeout(window._ot);
    window._ot = setTimeout(() => { el.style.display = "none"; }, 2300);
  }

  function isSafeUrl(u) {
    return /^https?:\/\//i.test(String(u || "").trim());
  }

  async function rtdbPut(path, val) {
    try {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 5000);
      await fetch(`${RTDB_BASE}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(val),
        signal: controller.signal
      });
      clearTimeout(timer);
    } catch (e) {}
  }

  async function rtdbGet(path) {
    try {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 5000);
      const res = await fetch(`${RTDB_BASE}/${path}.json`, { signal: controller.signal });
      clearTimeout(timer);
      if (!res.ok) return null;
      return await res.json();
    } catch (e) { return null; }
  }

  function mergeArraysById(localArr, cloudArr, idKey = "id") {
    const map = new Map();
    if (Array.isArray(cloudArr)) {
      cloudArr.forEach(item => {
        if (item && typeof item === "object") {
          const k = item[idKey] || JSON.stringify(item);
          map.set(k, item);
        }
      });
    }
    if (Array.isArray(localArr)) {
      localArr.forEach(item => {
        if (item && typeof item === "object") {
          const k = item[idKey] || JSON.stringify(item);
          map.set(k, { ...(map.get(k) || {}), ...item });
        }
      });
    }
    return Array.from(map.values());
  }

  function checkAndTriggerNewOrderAlert(ordersList) {
    const lockedId = getLockedShopId();
    if (!lockedId || !Array.isArray(ordersList)) return;
    const meta = getShopMeta(lockedId);
    const pendingNow = ordersList
      .filter(o => o && o.status === "Pending" && belongsToLockedShop(o, meta))
      .map(o => String(o.id));

    if (seenPendingOrderIds === null) {
      seenPendingOrderIds = new Set(pendingNow);
      return;
    }

    const brandNew = pendingNow.filter(id => !seenPendingOrderIds.has(id));
    seenPendingOrderIds = new Set(pendingNow);

    if (brandNew.length > 0) {
      const banner = document.getElementById("newOrderAlertBanner");
      if (banner) {
        banner.textContent = `🚨 ಹೊಸ ಆರ್ಡರ್ (#${brandNew.join(", #")}) ಬಂದಿದೆ! ತಕ್ಷಣ Accept ಮಾಡಿ. (Stop Alert)`;
        banner.style.display = "block";
      }
      playBigSirenAlert(3);
      toast(`🚨 ಹೊಸ ಆರ್ಡರ್ #${brandNew[0]} ಬಂದಿದೆ!`);
    }
  }

  async function pullOwnerCloud(forceRender = false) {
    if (!forceRender && isUserTypingOrEditing()) return;
    const [orders, catalog, zones, shops, shopStatus, cloudOwnerWd] = await Promise.all([
      rtdbGet("orders"), rtdbGet("catalog"), rtdbGet("zones"), rtdbGet("shops"), rtdbGet("shop_status"), rtdbGet("owner_withdraws")
    ]);
    if (Array.isArray(orders)) {
      localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
      checkAndTriggerNewOrderAlert(orders);
    }
    if (Array.isArray(catalog) && catalog.length) localStorage.setItem(CATALOG_KEY, JSON.stringify(catalog));
    if (Array.isArray(zones) && zones.length) localStorage.setItem(ZONES_KEY, JSON.stringify(zones));
    if (Array.isArray(shops) && shops.length) localStorage.setItem(SHOPS_KEY, JSON.stringify(shops));
    if (shopStatus && typeof shopStatus === "object") localStorage.setItem(SHOP_STATUS_KEY, JSON.stringify(shopStatus));
    if (Array.isArray(cloudOwnerWd)) localStorage.setItem(OWNER_WITHDRAW_KEY, JSON.stringify(cloudOwnerWd));

    const snap = JSON.stringify({ orders, catalog, zones, shops, shopStatus, cloudOwnerWd, locked: getLockedShopId(), tab: currentOwnerTab });
    if (forceRender || snap !== lastOwnerHash) {
      lastOwnerHash = snap;
      syncOwnerSessionUI();
      if (document.getElementById("ownerMenuModal")?.classList.contains("open")) {
        renderOwnerMenuHistory();
        renderOwnerWithdrawPanel();
      }
    }
  }

  function getZones() {
    const raw = localStorage.getItem(ZONES_KEY);
    if (!raw) { localStorage.setItem(ZONES_KEY, JSON.stringify(DEFAULT_ZONES)); return [...DEFAULT_ZONES]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) && a.length ? a : [...DEFAULT_ZONES]; } catch (e) { return [...DEFAULT_ZONES]; }
  }

  function getShops() {
    const raw = localStorage.getItem(SHOPS_KEY);
    if (!raw) { localStorage.setItem(SHOPS_KEY, JSON.stringify(DEFAULT_SHOPS)); return [...DEFAULT_SHOPS]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) && a.length ? a : [...DEFAULT_SHOPS]; } catch (e) { return [...DEFAULT_SHOPS]; }
  }

  function getCatalog() {
    const raw = localStorage.getItem(CATALOG_KEY);
    if (!raw) { localStorage.setItem(CATALOG_KEY, JSON.stringify(DEFAULT_CATALOG)); return [...DEFAULT_CATALOG]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) ? a : [...DEFAULT_CATALOG]; } catch (e) { return [...DEFAULT_CATALOG]; }
  }

  async function saveCatalog(a, isDelete = false) {
    let finalList = Array.isArray(a) ? a : [];
    if (!isDelete) {
      const cloudC = await rtdbGet("catalog");
      finalList = mergeArraysById(finalList, cloudC, "id");
    }
    localStorage.setItem(CATALOG_KEY, JSON.stringify(finalList));
    await rtdbPut("catalog", finalList);
  }

  function getOrders() {
    try { const a = JSON.parse(localStorage.getItem(ORDERS_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  async function saveOrders(a) {
    const cloudO = await rtdbGet("orders");
    const merged = mergeArraysById(a, cloudO, "id");
    localStorage.setItem(ORDERS_KEY, JSON.stringify(merged));
    await rtdbPut("orders", merged);
  }

  function getShopStatusMap() {
    try {
      const m = JSON.parse(localStorage.getItem(SHOP_STATUS_KEY) || "{}");
      return m && typeof m === "object" ? m : {};
    } catch (e) { return {}; }
  }

  function isShopOpen(shopId) {
    const map = getShopStatusMap();
    return map[shopId] === undefined ? true : Boolean(map[shopId]);
  }

  async function toggleShopOpenClose() {
    unlockAudioContext();
    const lockedId = getLockedShopId();
    if (!lockedId) return;
    const cloudMap = await rtdbGet("shop_status");
    const map = { ...(cloudMap && typeof cloudMap === "object" ? cloudMap : {}), ...getShopStatusMap() };
    const nextOpen = !isShopOpen(lockedId);
    map[lockedId] = nextOpen;
    localStorage.setItem(SHOP_STATUS_KEY, JSON.stringify(map));
    await rtdbPut("shop_status", map);
    syncOwnerSessionUI();
    toast(nextOpen ? "🟢 ಶಾಪ್ ಈಗ OPEN ಆಗಿದೆ!" : "🔴 ಶಾಪ್ ಈಗ CLOSED ಆಗಿದೆ!");
  }

  function getLockedShopId() {
    return localStorage.getItem(LOCKED_SHOP_KEY) || "";
  }

  function findRegisteredShop(shopIdInput) {
    const rawTrim = String(shopIdInput || "").trim();
    const normInput = normShopKey(rawTrim);
    if (!normInput) return null;
    const shops = getShops();
    const fromSaved = shops.find(s => s && (
      normText(s.shopId || s.id) === normText(rawTrim) ||
      normShopKey(s.shopId || s.id) === normInput
    ));
    if (fromSaved) return fromSaved;
    return DEFAULT_SHOPS.find(s => normShopKey(s.shopId || s.id) === normInput) || null;
  }

  async function loginWithShopIdAndPin() {
    unlockAudioContext();
    const rawId = (document.getElementById("loginShopIdInput").value || "").trim();
    const pin = (document.getElementById("loginShopPinInput").value || "").trim();

    if (!rawId) { toast("ದಯವಿಟ್ಟು ನಿಮ್ಮ Shop ID ನಮೂದಿಸಿ."); return; }
    if (!pin) { toast("ದಯವಿಟ್ಟು Admin ನೀಡಿದ Access PIN ನಮೂದಿಸಿ."); return; }

    const cloudShops = await rtdbGet("shops");
    if (Array.isArray(cloudShops) && cloudShops.length) {
      localStorage.setItem(SHOPS_KEY, JSON.stringify(cloudShops));
    }

    const foundShop = findRegisteredShop(rawId);
    if (!foundShop) {
      toast("ಮಾನ್ಯವಾದ Shop ID ಅಲ್ಲ. Admin ನೀಡಿದ Shop ID ಪರಿಶೀಲಿಸಿ.");
      return;
    }

    const assignedPin = String(foundShop.pin || "").trim();
    if (!assignedPin || pin !== assignedPin) {
      toast("ತಪ್ಪಾದ Access PIN! Admin ನೀಡಿದ PIN ನಮೂದಿಸಿ.");
      return;
    }

    const exactShopId = foundShop.shopId || foundShop.id;
    localStorage.setItem(LOCKED_SHOP_KEY, exactShopId);
    document.getElementById("loginShopIdInput").value = "";
    document.getElementById("loginShopPinInput").value = "";
    seenPendingOrderIds = null;
    loadOwnerProfileIntoForm();
    syncOwnerSessionUI();
    toast(`${foundShop.name || exactShopId} ಲಾಗಿನ್ ಆಗಿದೆ!`);
  }

  function getShopMeta(shopId) {
    const shops = getShops();
    const found = shops.find(s => s && normShopKey(s.shopId || s.id) === normShopKey(shopId));
    if (found) {
      const cat = found.cat || "fish";
      return {
        shopId: found.shopId || found.id,
        shopName: found.name || found.shopId || found.id,
        zone: found.zone || DEFAULT_ZONES[0],
        cat,
        catLabel: getCategoryLabel(cat)
      };
    }
    const zones = getZones();
    const upper = String(shopId || "").toUpperCase();
    const isZ2 = upper.endsWith("_Z2");
    const zone = isZ2 && zones[1] ? zones[1] : zones[0];
    let cat = "fish";
    if (upper.includes("CHICKEN")) cat = "chicken";
    else if (upper.includes("ELEC")) cat = "electric";
    else if (upper.includes("PLUMB")) cat = "plumbing";
    else if (upper.includes("GROCERY")) cat = "grocery";
    else if (upper.includes("FRUIT")) cat = "fruits";
    else if (upper.includes("MASALA")) cat = "masala";
    else if (upper.includes("DAIRY")) cat = "dairy";
    else if (upper.includes("HOME")) cat = "home_products";
    else if (upper.includes("CLIMB")) cat = "climber";
    else if (upper.includes("GRASS")) cat = "grass_cutting";

    return {
      shopId,
      shopName: shopId,
      zone,
      cat,
      catLabel: getCategoryLabel(cat)
    };
  }

  /* Shows all items matching Shop ID OR Shop Name OR same Zone + Category (Fish, Electric, Plumbing, etc.) */
  function isItemForLockedShop(item, meta) {
    if (!item || !meta) return false;
    const itemSidNorm = normShopKey(item.shopId);
    const metaSidNorm = normShopKey(meta.shopId);

    if (itemSidNorm && metaSidNorm && itemSidNorm === metaSidNorm) return true;
    if (item.shopName && meta.shopName && normText(item.shopName) === normText(meta.shopName)) return true;

    const sameZone = !item.zone || normText(item.zone) === normText(meta.zone);
    const sameCat = normText(item.cat) === normText(meta.cat);
    return sameZone && sameCat;
  }

  function getOwnerProfile() {
    try { return JSON.parse(localStorage.getItem(OWNER_PROFILE_KEY) || "{}"); } catch (e) { return {}; }
  }

  function loadOwnerProfileIntoForm() {
    const p = getOwnerProfile();
    if (document.getElementById("ownProfName")) document.getElementById("ownProfName").value = p.name || "";
    if (document.getElementById("ownProfPhone")) document.getElementById("ownProfPhone").value = p.phone || "";
    if (document.getElementById("ownProfAddr")) document.getElementById("ownProfAddr").value = p.addr || "";
    const lockedId = getLockedShopId();
    const sumBox = document.getElementById("menuShopSummaryBox");
    if (sumBox) {
      if (lockedId) {
        const meta = getShopMeta(lockedId);
        sumBox.textContent = `Shop: ${meta.shopName} (${meta.shopId}) • ${meta.catLabel} • ${meta.zone}`;
      } else {
        sumBox.textContent = "Shop: ಇನ್ನೂ ಲಾಗಿನ್ ಆಗಿಲ್ಲ";
      }
    }
  }

  function saveOwnerProfile() {
    const name = (document.getElementById("ownProfName").value || "").trim();
    const phone = (document.getElementById("ownProfPhone").value || "").trim();
    const addr = (document.getElementById("ownProfAddr").value || "").trim();
    if (!name || !/^[6-9][0-9]{9}$/.test(phone)) {
      toast("Owner ಹೆಸರು ಮತ್ತು 10 ಅಂಕಿಯ ಮೊಬೈಲ್ ನಂಬರ್ ನಮೂದಿಸಿ.");
      return;
    }
    localStorage.setItem(OWNER_PROFILE_KEY, JSON.stringify({ name, phone, addr }));
    toast("Owner Profile ಸೇವ್ ಆಗಿದೆ!");
  }

  function openOwnerMenuModal(tab = "profile") {
    loadOwnerProfileIntoForm();
    switchOwnerMenuTab(tab);
    document.getElementById("ownerMenuModal").classList.add("open");
  }

  function closeOwnerMenuModal() {
    document.getElementById("ownerMenuModal").classList.remove("open");
  }

  function switchOwnerMenuTab(tab) {
    ["profile", "history", "withdraw", "help", "logout"].forEach(t => {
      document.getElementById("mpane-" + t).style.display = t === tab ? "block" : "none";
      document.getElementById("mtab-" + t).classList.toggle("active", t === tab);
    });
    if (tab === "profile") loadOwnerProfileIntoForm();
    if (tab === "history") renderOwnerMenuHistory();
    if (tab === "withdraw") renderOwnerWithdrawPanel();
  }

  function renderOwnerMenuHistory() {
    const box = document.getElementById("ownerHistoryBox");
    if (!box) return;
    const lockedId = getLockedShopId();
    if (!lockedId) {
      box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಮೊದಲು Shop Login ಮಾಡಿ.</p>";
      return;
    }
    const meta = getShopMeta(lockedId);
    const list = getOrders().filter(Boolean).filter(o => belongsToLockedShop(o, meta));
    if (!list.length) {
      box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಇನ್ನೂ ಯಾವುದೇ Order History ಇಲ್ಲ.</p>";
      return;
    }
    box.innerHTML = list.map(o => `
      <div class="order-card">
        <div class="row-flex">
          <b>#${esc(o.id)} • ₹${getOrderShopAmount(o, meta)}</b>
          <span class="pill ${o.status === "Delivered" ? "ok" : o.status === "Rejected by Shop" ? "bad" : "warn"}">${esc(o.status)}</span>
        </div>
        <small style="color:var(--muted); display:block; margin-top:3px;">
          ಗ್ರಾಹಕ: ${esc(o.name)} (${esc(o.phone)}) • ${esc(o.paymentMethod || "COD")} • ${esc(o.createdAt || "")}
        </small>
      </div>
    `).join("");
  }

  function getOwnerWithdraws() {
    try { const a = JSON.parse(localStorage.getItem(OWNER_WITHDRAW_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  function getOwnerTotalEarned() {
    const lockedId = getLockedShopId();
    if (!lockedId) return 0;
    const meta = getShopMeta(lockedId);
    return getOrders()
      .filter(Boolean)
      .filter(o => belongsToLockedShop(o, meta) && !["Pending", "Rejected by Shop"].includes(o.status))
      .reduce((s, o) => s + getOrderShopAmount(o, meta), 0);
  }

  function getOwnerWithdrawStats() {
    const lockedId = getLockedShopId();
    let pending = 0, paid = 0;
    getOwnerWithdraws().forEach(w => {
      if (!w || w.status === "Rejected") return;
      if (lockedId && w.shopId && normShopKey(w.shopId) !== normShopKey(lockedId)) return;
      const amt = Math.max(0, safeNum(w.amount, 0));
      if (w.status === "Paid") paid += amt;
      else pending += amt;
    });
    return { pending, paid };
  }

  function toggleOwnWdFields() {
    const m = document.getElementById("ownWdMethod").value;
    document.getElementById("ownWdUpiBox").style.display = m === "UPI" ? "block" : "none";
    document.getElementById("ownWdBankBox").style.display = m === "BANK" ? "block" : "none";
  }

  function renderOwnerWithdrawPanel() {
    const earned = getOwnerTotalEarned();
    const { pending, paid } = getOwnerWithdrawStats();
    const avail = Math.max(0, earned - pending - paid);

    document.getElementById("ownerAvailBalDisplay").textContent = "₹" + avail;
    document.getElementById("ownerWdSubInfo").textContent = `Total Earned: ₹${earned} • Pending: ₹${pending} • Paid: ₹${paid}`;

    const lockedId = getLockedShopId();
    const mine = getOwnerWithdraws().filter(w => w && (!lockedId || !w.shopId || normShopKey(w.shopId) === normShopKey(lockedId)));
    const hBox = document.getElementById("ownerWdHistoryBox");
    if (!mine.length) {
      hBox.innerHTML = "<small style='color:var(--muted);'>ಇನ್ನೂ ಯಾವುದೇ Withdrawal ರಿಕ್ವೆಸ್ಟ್ ಇಲ್ಲ.</small>";
    } else {
      hBox.innerHTML = mine.map(w => {
        const st = w.status || "Pending";
        const cls = st === "Paid" ? "ok" : st === "Rejected" ? "bad" : "warn";
        return `
          <div class="order-card">
            <div class="row-flex">
              <b>₹${safeNum(w.amount, 0)} • ${esc(w.method || "UPI")}</b>
              <span class="pill ${cls}">${esc(st)}</span>
            </div>
            <small style="color:var(--muted); display:block; margin-top:3px;">${esc(w.destSummary || "")} • ${esc(w.createdAt || "")}</small>
          </div>
        `;
      }).join("");
    }
  }

  async function submitOwnerWithdraw() {
    const lockedId = getLockedShopId();
    if (!lockedId) { toast("ಮೊದಲು Shop Login ಮಾಡಿ."); return; }
    const amt = Math.round(safeNum(document.getElementById("ownWdAmount").value, 0));
    const method = document.getElementById("ownWdMethod").value;

    const earned = getOwnerTotalEarned();
    const { pending, paid } = getOwnerWithdrawStats();
    const avail = Math.max(0, earned - pending - paid);

    if (amt <= 0) { toast("ಸರಿಯಾದ Withdraw ಮೊತ್ತ (₹) ನಮೂದಿಸಿ."); return; }
    if (amt > avail) { toast(`Withdraw ಗೆ ಲಭ್ಯವಿರುವ ಹಣ ₹${avail} ಮಾತ್ರ.`); return; }

    let destSummary = "", details = {};
    if (method === "UPI") {
      const upiId = (document.getElementById("ownWdUpiId").value || "").trim();
      if (!upiId || !upiId.includes("@")) { toast("ಸರಿಯಾದ UPI ID ನಮೂದಿಸಿ."); return; }
      destSummary = `UPI: ${upiId}`;
      details = { upiId };
    } else {
      const holder = (document.getElementById("ownWdAccHolder").value || "").trim();
      const accNo = (document.getElementById("ownWdAccNo").value || "").trim();
      const ifsc = (document.getElementById("ownWdIfsc").value || "").trim().toUpperCase();
      if (!holder || !accNo || !ifsc) { toast("Account Holder, Account No ಮತ್ತು IFSC ಹಾಕಿ."); return; }
      destSummary = `Bank: ${holder} (${accNo} / ${ifsc})`;
      details = { holder, accNo, ifsc };
    }

    const prof = getOwnerProfile();
    const meta = getShopMeta(lockedId);
    const list = getOwnerWithdraws();
    list.unshift({
      id: "OWD-" + Math.floor(1000 + Math.random() * 9000),
      shopId: meta.shopId,
      shopName: meta.shopName,
      ownerName: prof.name || meta.shopName,
      ownerPhone: prof.phone || "",
      amount: amt,
      method,
      destSummary,
      details,
      status: "Pending",
      createdAt: new Date().toLocaleString()
    });
    localStorage.setItem(OWNER_WITHDRAW_KEY, JSON.stringify(list));
    await rtdbPut("owner_withdraws", list);
    document.getElementById("ownWdAmount").value = "";
    renderOwnerWithdrawPanel();
    toast(`₹${amt} Withdrawal ವಿನಂತಿ ಸಲ್ಲಿಕೆಯಾಗಿದೆ!`);
  }

  function logoutOwnerShop() {
    localStorage.removeItem(LOCKED_SHOP_KEY);
    seenPendingOrderIds = null;
    closeOwnerMenuModal();
    syncOwnerSessionUI();
    toast("Shop ನಿಂದ Login Out ಆಗಿದೆ.");
  }

  function setOwnerTab(tab, btn) {
    unlockAudioContext();
    currentOwnerTab = tab;
    ["orders", "items", "earnings"].forEach(t => {
      document.getElementById("view-" + t).style.display = t === tab ? "block" : "none";
    });
    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
    if (btn) btn.classList.add("active");
    renderOwnerView();
  }

  function syncOwnerSessionUI() {
    updateSoundBtnUI();
    const lockedId = getLockedShopId();
    const loginCard = document.getElementById("shopLoginCard");
    const dash = document.getElementById("ownerDashboard");
    const toggleBtn = document.getElementById("shopToggleBtn");

    if (!lockedId) {
      loginCard.style.display = "block";
      dash.style.display = "none";
      toggleBtn.style.display = "none";
      return;
    }

    loginCard.style.display = "none";
    dash.style.display = "block";
    toggleBtn.style.display = "inline-flex";

    const open = isShopOpen(lockedId);
    toggleBtn.className = `shop-toggle-pill ${open ? "shop-open" : "shop-closed"}`;
    document.getElementById("shopToggleLabel").textContent = open ? "SHOP OPEN" : "SHOP CLOSED";

    const meta = getShopMeta(lockedId);
    const unitText = getUnitRateText(meta.cat);
    document.getElementById("lockedShopBadge").textContent = `${meta.shopName} (${meta.shopId})`;
    document.getElementById("lockedZoneCatBadge").textContent = `${meta.catLabel} • ${meta.zone}`;
    document.getElementById("ownerOrdersTitle").textContent = `📦 ${meta.catLabel} Orders (${meta.zone})`;
    document.getElementById("addItemTitle").textContent = `➕ Add ${meta.catLabel} Item (${meta.zone} Only)`;
    document.getElementById("newItemPriceLabel").textContent = `${unitText} ಬೆಲೆ (₹) *`;
    document.getElementById("ownerItemsTitle").textContent = `🏷️ ${meta.catLabel} Items & Stock (${meta.zone})`;

    document.getElementById("shopStatusBanner").innerHTML = open
      ? `<div class="open-banner">🟢 Shop is OPEN — ಗ್ರಾಹಕರಿಗೆ ಆರ್ಡರ್ / ಸೇವೆ ಲಭ್ಯವಿದೆ.</div>`
      : `<div class="closed-banner">🔴 Shop is CLOSED — ಶಾಪ್ ಸದ್ಯಕ್ಕೆ ಮುಚ್ಚಲಾಗಿದೆ (OFF).</div>`;

    renderOwnerView();
  }

  function belongsToLockedShop(o, meta) {
    if (!o) return false;
    const items = Array.isArray(o.items) ? o.items : [];
    const itemCats = items.map(i => i && i.cat).filter(Boolean);
    if (o.zone && normText(o.zone) !== normText(meta.zone)) return false;
    if (itemCats.length) return itemCats.includes(meta.cat);
    return normText(o.cat) === normText(meta.cat);
  }

  function getOrderShopAmount(o, meta) {
    const items = Array.isArray(o.items) ? o.items : [];
    const matching = items.filter(i => i && (!i.cat || i.cat === meta.cat));
    if (matching.length && matching.length < items.length) {
      return matching.reduce((s, i) => s + Math.max(0, safeNum(i.price, 0)), 0);
    }
    return Math.max(0, safeNum(o.total, 0));
  }

  function isTodayOrder(o) {
    if (!o || !o.createdAt) return true;
    const todayStr = new Date().toLocaleDateString();
    const orderDate = new Date(o.createdAt);
    if (!isNaN(orderDate.getTime())) return orderDate.toLocaleDateString() === todayStr;
    return String(o.createdAt).includes(todayStr);
  }

  async function addShopItem() {
    unlockAudioContext();
    const lockedId = getLockedShopId();
    if (!lockedId) return;
    const meta = getShopMeta(lockedId);

    const name = (document.getElementById("newItemName").value || "").trim();
    const price = safeNum(document.getElementById("newItemPrice").value, 0);
    const rawImg = (document.getElementById("newItemImg").value || "").trim();
    const img = isSafeUrl(rawImg) ? rawImg : "";

    if (!name || price <= 0) {
      toast(`ಐಟಂ ಹೆಸರು ಮತ್ತು ಸರಿಯಾದ ${getUnitRateText(meta.cat)} ಬೆಲೆ ನಮೂದಿಸಿ.`);
      return;
    }

    const items = getCatalog();
    items.unshift({
      id: "shop_" + meta.cat + "_" + Date.now(),
      zone: meta.zone,
      shopId: meta.shopId,
      shopName: meta.shopName,
      cat: meta.cat,
      name,
      pricePer500g: Math.round(price),
      inStock: true,
      img
    });
    await saveCatalog(items, false);
    document.getElementById("newItemName").value = "";
    document.getElementById("newItemPrice").value = "";
    document.getElementById("newItemImg").value = "";
    renderOwnerView();
    toast(`'${name}' ನಿಮ್ಮ ${meta.catLabel} ಶಾಪ್ (${meta.zone}) ಗೆ ಸೇರಿಸಲಾಗಿದೆ!`);
  }

  async function updateShopItemPrice(id, val) {
    unlockAudioContext();
    const p = safeNum(val, 0);
    if (p <= 0) { toast("ಸರಿಯಾದ ಬೆಲೆ ನಮೂದಿಸಿ."); return; }
    const lockedId = getLockedShopId();
    const meta = lockedId ? getShopMeta(lockedId) : null;
    const items = getCatalog();
    const it = items.find(x => x && x.id === id);
    if (!it) return;
    it.pricePer500g = Math.round(p);
    if (meta) { it.shopId = meta.shopId; it.shopName = meta.shopName; }
    await saveCatalog(items, false);
    renderOwnerView();
    toast("ಬೆಲೆ ಅಪ್‌ಡೇಟ್ ಆಗಿದೆ!");
  }

  async function toggleShopItemStock(id) {
    unlockAudioContext();
    const lockedId = getLockedShopId();
    const meta = lockedId ? getShopMeta(lockedId) : null;
    const items = getCatalog();
    const it = items.find(x => x && x.id === id);
    if (!it) return;
    it.inStock = it.inStock === false ? true : false;
    if (meta) { it.shopId = meta.shopId; it.shopName = meta.shopName; }
    await saveCatalog(items, false);
    renderOwnerView();
    toast(it.inStock ? `✅ '${it.name}' — Stock ಇದೆ` : `❌ '${it.name}' — Stock ಇಲ್ಲ`);
  }

  async function deleteShopItem(id) {
    unlockAudioContext();
    if (!confirm("ಈ ಐಟಂ ತೆಗೆದುಹಾಕಬೇಕೇ?")) return;
    await saveCatalog(getCatalog().filter(x => x && x.id !== id), true);
    renderOwnerView();
    toast("ಐಟಂ ತೆಗೆದುಹಾಕಲಾಗಿದೆ.");
  }

  async function acceptShopOrder(oid) {
    unlockAudioContext();
    stopVisualAlert();
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.shopAccepted = true;
    if (o.status === "Pending") o.status = "Accepted";
    await saveOrders(orders);
    renderOwnerView();
    toast(`ಆರ್ಡರ್ #${oid} Accept ಆಗಿದೆ!`);
  }

  async function markReadyForPickup(oid) {
    unlockAudioContext();
    stopVisualAlert();
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.shopAccepted = true;
    o.status = "Ready for Pickup";
    await saveOrders(orders);
    renderOwnerView();
    toast(`#${oid} Ready for Pickup! Rider ಗೆ ಅಲರ್ಟ್ ಕಳುಹಿಸಲಾಗಿದೆ.`);
  }

  async function rejectShopOrder(oid) {
    unlockAudioContext();
    stopVisualAlert();
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.shopAccepted = false;
    o.status = "Rejected by Shop";
    await saveOrders(orders);
    renderOwnerView();
    toast(`#${oid} Rejected.`);
  }

  function renderOwnerView() {
    const lockedId = getLockedShopId();
    if (!lockedId) return;
    const meta = getShopMeta(lockedId);
    const unitText = getUnitRateText(meta.cat);

    const allOrders = getOrders().filter(Boolean);
    const shopOrders = allOrders.filter(o => belongsToLockedShop(o, meta));
    const validOrders = shopOrders.filter(o => o.status !== "Rejected by Shop");
    const earningOrders = shopOrders.filter(o => !["Pending", "Rejected by Shop"].includes(o.status));
    const todayOrdersList = validOrders.filter(isTodayOrder);
    const todayEarningsList = earningOrders.filter(isTodayOrder);

    const pendingCount = shopOrders.filter(o => o.status === "Pending").length;
    if (pendingCount === 0) stopVisualAlert();

    const todayEarnings = todayEarningsList.reduce((s, o) => s + getOrderShopAmount(o, meta), 0);
    const totalEarnings = earningOrders.reduce((s, o) => s + getOrderShopAmount(o, meta), 0);

    document.getElementById("sTodayOrders").textContent = String(todayOrdersList.length);
    document.getElementById("sTodayEarnings").textContent = "₹" + todayEarnings;
    document.getElementById("sPendingCount").textContent = String(pendingCount);
    document.getElementById("sTotalEarnings").textContent = "₹" + totalEarnings;

    const q = (document.getElementById("ownerOrderSearch")?.value || "").trim().toLowerCase();
    const filteredOrders = shopOrders.filter(o =>
      !q || String(o.id || "").toLowerCase().includes(q) || String(o.name || "").toLowerCase().includes(q)
    );

    const oBox = document.getElementById("ownerOrdersBox");
    if (!filteredOrders.length) {
      oBox.innerHTML = `<p style='color:var(--muted); margin-top:8px;'>ಈ ${meta.catLabel} ಶಾಪ್ (${meta.zone}) ಗೆ ಸದ್ಯಕ್ಕೆ ಆರ್ಡರ್‌ಗಳಿಲ್ಲ.</p>`;
    } else {
      oBox.innerHTML = filteredOrders.map(o => {
        const pClass = o.status === "Delivered" || o.status === "Ready for Pickup" ? "pill ok" : o.status === "Rejected by Shop" ? "pill bad" : "pill warn";
        const canModify = !["Ready for Pickup", "Out for Delivery", "Delivered", "Rejected by Shop"].includes(o.status) && !o.assignedRider;
        const matchingItems = (o.items || []).filter(i => i && (!i.cat || i.cat === meta.cat));
        const shopAmt = getOrderShopAmount(o, meta);
        const payInfo = `${o.paymentMethod || "COD"} (${o.paymentStatus || "Pending"})`;
        const cpnInfo = o.couponCode ? ` • Coupon: ${o.couponCode} (-₹${safeNum(o.discount, 0)})` : "";

        return `
          <div class="order-card">
            <div class="row-flex">
              <b>#${esc(o.id)} • ₹${shopAmt}</b>
              <span class="${pClass}">${esc(o.status)}</span>
            </div>
            <div style="margin-top:4px;"><b>ಗ್ರಾಹಕ:</b> ${esc(o.name)} • 📞 ${esc(o.phone)}</div>
            <small style="color:var(--muted); display:block;">📍 ${esc(o.addr)} (${esc(o.zone)}) • ${esc(payInfo)}${esc(cpnInfo)}${o.assignedRider ? ` • Rider: ${esc(o.assignedRider)}` : ""}</small>
            <div style="margin-top:5px;">${matchingItems.map(i => `${esc(i.name)} (${esc(i.cut)}) ×${safeNum(i.qty, 1)}`).join(", ")}</div>
            ${o.note ? `<div class="order-note">📝 Note: ${esc(o.note)}</div>` : ""}
            <div style="display:flex; gap:8px; margin-top:10px; flex-wrap:wrap;">
              ${o.status === "Pending" ? `<button type="button" class="btn btn-sm btn-success" onclick="acceptShopOrder('${esc(o.id)}')">✓ Accept</button>` : ""}
              ${!["Ready for Pickup", "Out for Delivery", "Delivered", "Rejected by Shop"].includes(o.status) ? `<button type="button" class="btn btn-sm btn-blue" onclick="markReadyForPickup('${esc(o.id)}')">📦 Ready for Pickup</button>` : ""}
              ${canModify ? `<button type="button" class="btn btn-sm btn-danger" onclick="rejectShopOrder('${esc(o.id)}')">✕ Reject</button>` : ""}
            </div>
          </div>
        `;
      }).join("");
    }

    const myItems = getCatalog().filter(p => isItemForLockedShop(p, meta));

    const iBox = document.getElementById("ownerItemsBox");
    if (!myItems.length) {
      iBox.innerHTML = `<p style='color:var(--muted); margin-top:8px;'>ನಿಮ್ಮ ${meta.catLabel} ಶಾಪ್ (${meta.zone}) ನಲ್ಲಿ ಇನ್ನೂ ಯಾವುದೇ ಐಟಂ ಇಲ್ಲ. ಮೇಲೆ + Add ಮಾಡಿ.</p>`;
    } else {
      iBox.innerHTML = myItems.map(it => {
        const inStock = it.inStock !== false;
        return `
          <div class="item-row row-flex ${inStock ? "" : "out-of-stock"}">
            <div>
              <b>${esc(it.name)}</b>
              <span class="pill ${inStock ? "ok" : "bad"}">${inStock ? "✓ Stock ಇದೆ" : "✕ Stock ಇಲ್ಲ"}</span><br>
              <small style="color:var(--muted);">📍 ${esc(it.zone || meta.zone)} • ${esc(getCategoryLabel(it.cat || meta.cat))}</small>
            </div>
            <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
              <span style="font-size:0.78rem; font-weight:700;">${esc(unitText)}: ₹</span>
              <input type="number" min="1" value="${safeNum(it.pricePer500g, 0)}" style="width:74px; padding:5px 7px;" onchange="updateShopItemPrice('${esc(it.id)}', this.value)">
              <button type="button" class="btn btn-sm ${inStock ? "btn-danger" : "btn-success"}" onclick="toggleShopItemStock('${esc(it.id)}')">
                ${inStock ? "Stock ಇಲ್ಲ" : "Stock ಇದೆ"}
              </button>
              <button type="button" class="btn btn-sm btn-accent" onclick="deleteShopItem('${esc(it.id)}')">🗑️</button>
            </div>
          </div>
        `;
      }).join("");
    }

    const eBox = document.getElementById("earningsBreakdownBox");
    if (!earningOrders.length) {
      eBox.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಇನ್ನೂ ಯಾವುದೇ Accepted / Completed ಆರ್ಡರ್‌ಗಳಿಂದ ಗಳಿಕೆ ದಾಖಲಾಗಿಲ್ಲ.</p>";
    } else {
      eBox.innerHTML = earningOrders.map(o => `
        <div class="order-card row-flex">
          <div>
            <b>#${esc(o.id)} • <span style="color:var(--success);">+₹${getOrderShopAmount(o, meta)}</span></b> <small style="color:var(--muted);">(${esc(o.name)})</small><br>
            <small style="color:var(--muted);">Status: ${esc(o.status)} • ${(o.items || []).filter(i => i && (!i.cat || i.cat === meta.cat)).map(i => `${esc(i.name)} ×${safeNum(i.qty, 1)}`).join(", ")}</small>
          </div>
          <span class="pill ok">${esc(o.status)}</span>
        </div>
      `).join("");
    }
  }

  function esc(s) {
    return String(s || "").replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
  }

  document.addEventListener("pointerdown", unlockAudioContext, { passive: true });
  document.addEventListener("keydown", unlockAudioContext, { passive: true });
  window.addEventListener("error", () => {});
  window.addEventListener("unhandledrejection", () => {});
  loadOwnerProfileIntoForm();
  syncOwnerSessionUI();
  pullOwnerCloud(true);
  setInterval(() => pullOwnerCloud(false), 5000);
</script>
</body>
</html>
