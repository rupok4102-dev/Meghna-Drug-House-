<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Meghna Drug House — Online Pharmacy & Healthcare</title>
  <meta name="description" content="Meghna Drug House online medicine and healthcare store" />
  <style>
    :root {
      --navy: #071b34;
      --navy2: #102b4b;
      --navy3: #17395f;
      --orange: #ff7900;
      --orange-hover: #e56b00;
      --ink: #f3f7fc;
      --muted: #b8c8dc;
      --border: #294767;
      --danger: #dc2626;
      --success: #059669;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, 'Noto Sans Bengali', sans-serif;
      background: var(--navy);
      color: var(--ink);
      padding-bottom: 84px;
    }

    header {
      background: var(--navy2);
      padding: 16px 4%;
      position: sticky;
      top: 0;
      z-index: 20;
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.25);
      border-bottom: 1px solid var(--border);
    }

    .header-top {
      max-width: 1240px;
      margin: auto;
      display: flex;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
    }

    header h1 {
      margin: 0;
      font-size: 1.35rem;
      color: #fff;
    }

    header small {
      color: var(--muted);
      font-size: 0.85rem;
    }

    .btn {
      border: 0;
      border-radius: 10px;
      padding: 10px 14px;
      background: var(--orange);
      color: #fff;
      font-weight: 700;
      font-size: 0.88rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn:hover { background: var(--orange-hover); }
    .btn.alt { background: #fff; color: var(--navy); }
    .btn.alt:hover { background: #e2e8f0; }
    .btn.red { background: var(--danger); color: #fff; }
    .btn.dark { background: var(--navy); color: #fff; }
    .btn.sm { padding: 6px 10px; font-size: 0.78rem; }

    .wrap {
      max-width: 1240px;
      margin: auto;
      padding: 18px 20px 90px;
    }

    .search {
      width: 100%;
      background: var(--navy3);
      color: #fff;
      border: 1px solid #2d527a;
      border-radius: 28px;
      padding: 14px 20px;
      font-size: 1rem;
      margin: 0 0 22px;
      outline: none;
    }

    .search::placeholder { color: var(--muted); }
    .search:focus { border-color: var(--orange); }

    .category-section { margin: 24px 0 34px; }

    .category-heading {
      font-size: 1.2rem;
      font-weight: 800;
      margin: 0 0 16px;
      padding-left: 14px;
      border-left: 6px solid var(--orange);
      color: #fff;
    }

    .category-heading span {
      float: right;
      color: var(--orange);
      font-size: 0.9rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 16px;
    }

    .card {
      position: relative;
      background: var(--navy2);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 0 0 14px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.16);
      color: #fff;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .discount-tag {
      position: absolute;
      top: 12px;
      left: 12px;
      z-index: 2;
      background: var(--orange);
      color: #fff;
      border-radius: 20px;
      padding: 6px 12px;
      font-size: 0.85rem;
      font-weight: 800;
    }

    .favorite {
      position: absolute;
      right: 12px;
      top: 12px;
      border: 0;
      border-radius: 50%;
      width: 38px;
      height: 38px;
      background: rgba(16, 24, 32, 0.88);
      color: #fff;
      font-size: 1.2rem;
      z-index: 2;
      cursor: pointer;
    }

    .product-photo {
      height: 185px;
      background: #fff;
      padding: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .product-photo img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      border-radius: 10px;
    }

    .card h3 {
      padding: 10px 14px 0;
      margin: 0 0 12px;
      min-height: 46px;
      font-size: 0.98rem;
      line-height: 1.4;
      color: #f4f7fb;
    }

    .product-buyrow {
      padding: 0 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-top: auto;
    }

    .product-prices {
      display: flex;
      align-items: baseline;
      gap: 8px;
      flex-wrap: wrap;
    }

    .price {
      font-size: 1.2rem;
      font-weight: 800;
      color: #fff;
    }

    .old-price {
      color: #b9c5d1;
      text-decoration: line-through;
      font-size: 0.88rem;
    }

    .plus-cart {
      border: 0;
      border-radius: 50%;
      width: 44px;
      height: 44px;
      min-width: 44px;
      background: var(--orange);
      color: #fff;
      font-size: 1.7rem;
      line-height: 1;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .plus-cart:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .panel {
      background: #ffffff;
      color: #162b25;
      padding: 20px;
      border-radius: 16px;
      margin: 18px 0;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    }

    .row {
      display: flex;
      gap: 10px;
      align-items: center;
      flex-wrap: wrap;
    }

    input, select, textarea {
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      width: 100%;
      font-family: inherit;
      font-size: 0.92rem;
    }

    .row input.inline-field {
      width: auto;
      flex: 1;
      min-width: 180px;
    }

    .muted {
      color: #61746c;
      font-size: 0.88rem;
    }

    .empty-state {
      color: #c7d6e8;
      padding: 24px;
      background: var(--navy2);
      border: 1px dashed var(--border);
      border-radius: 14px;
      grid-column: 1 / -1;
      text-align: center;
    }

    .admin-item {
      padding: 10px 0;
      border-bottom: 1px solid #e2e8f0;
      display: flex;
      justify-content: space-between;
      gap: 10px;
      align-items: center;
      flex-wrap: wrap;
    }

    #cartlist div {
      padding: 8px 0;
      border-bottom: 1px solid #e2e8f0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    dialog {
      border: 0;
      border-radius: 16px;
      max-width: 640px;
      width: 94%;
      padding: 20px;
      background: #ffffff;
      color: #0f172a;
      box-shadow: 0 14px 42px rgba(0, 0, 0, 0.35);
    }

    dialog::backdrop { background: rgba(0, 0, 0, 0.65); }

    .image-picker {
      display: flex;
      flex-direction: column;
      gap: 8px;
      min-width: 220px;
    }

    .image-preview {
      width: 110px;
      height: 110px;
      border: 1px dashed #9aa9a1;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      background: #f8fafc;
      color: #64748b;
      font-size: 0.8rem;
    }

    .image-preview img {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }

    .form-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
      margin-top: 8px;
    }

    /* English Invoice */
    .invoice-box {
      background: #ffffff;
      color: #0f172a;
      border: 1px solid #cbd5e1;
      border-radius: 12px;
      padding: 20px;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    .invoice-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      border-bottom: 2px solid var(--navy);
      padding-bottom: 12px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .invoice-brand {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--navy);
      margin: 0 0 4px;
    }

    .invoice-meta {
      text-align: right;
      font-size: 0.85rem;
      color: #334155;
    }

    .invoice-customer {
      font-size: 0.88rem;
      margin-bottom: 14px;
      line-height: 1.55;
      color: #1e293b;
    }

    .invoice-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
      margin-bottom: 14px;
    }

    .invoice-table th, .invoice-table td {
      border: 1px solid #cbd5e1;
      padding: 8px 10px;
      text-align: left;
    }

    .invoice-table th {
      background: #f1f5f9;
      color: #0f172a;
      font-weight: 700;
    }

    .invoice-table .num { text-align: right; }

    .invoice-total-row td {
      font-weight: 800;
      background: #f8fafc;
      font-size: 0.95rem;
    }

    .invoice-note {
      font-size: 0.78rem;
      color: #64748b;
      border-top: 1px dashed #cbd5e1;
      padding-top: 10px;
    }

    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 20;
      background: var(--navy2);
      border-top: 1px solid #2b4b6c;
      display: flex;
      justify-content: space-around;
      padding: 10px 8px calc(10px + env(safe-area-inset-bottom));
    }

    .bottom-nav button {
      background: none;
      border: 0;
      color: #b9cce0;
      font-size: 1.25rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      cursor: pointer;
    }

    .bottom-nav small { font-size: 0.68rem; }

    .foot {
      text-align: center;
      color: #b4c6dc;
      padding: 24px 12px;
      font-size: 0.88rem;
    }

    .hide { display: none !important; }

    @media (max-width: 600px) {
      header h1 { font-size: 1.18rem; }
      .wrap { padding: 14px 14px 90px; }
      .grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
      .product-photo { height: 150px; }
      .card h3 { font-size: 0.9rem; min-height: 42px; }
      .price { font-size: 1.05rem; }
      .plus-cart { width: 40px; height: 40px; min-width: 40px; }
      .category-heading { font-size: 1.08rem; }
      .invoice-meta { text-align: left; }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-top">
      <div>
        <h1>🌿 Meghna Drug House</h1>
        <small>আপনার প্রয়োজনীয় পণ্য, সহজ অর্ডার</small>
      </div>
      <div class="row">
        <button class="btn alt" onclick="openCart()">🛒 Cart <span id="cartcount">0</span></button>
        <button class="btn alt" onclick="showAdmin()">Admin</button>
      </div>
    </div>
  </header>

  <main class="wrap">
    <input class="search" id="search" placeholder="পণ্য খুঁজুন..." oninput="renderProducts()" />
    <div id="products" class="grid"></div>

    <section class="panel hide" id="admin">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;">
        <h2 style="margin:0;">Admin Panel</h2>
        <button class="btn dark sm" onclick="showAdmin()">স্টোরে ফিরুন</button>
      </div>

      <div id="login" style="margin-top:14px;">
        <p>Admin লগইন (Firebase Authentication)</p>
        <div class="row">
          <input class="inline-field" id="email" type="email" placeholder="Admin email" />
          <input class="inline-field" id="password" type="password" placeholder="Password" />
          <button class="btn" onclick="loginAdmin()">Login</button>
        </div>
        <p id="loginmsg" style="color:#dc2626;font-weight:600;"></p>
      </div>

      <div id="admininside" class="hide" style="margin-top:14px;">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">
          <strong style="color:#059669;">● Authenticated</strong>
          <button class="btn red sm" onclick="logoutAdmin()">Logout</button>
        </div>

        <h3 id="formtitle">পণ্য যোগ করুন</h3>
        <form id="productform" class="row">
          <input class="inline-field" id="pname" placeholder="পণ্যের নাম" required />
          <input class="inline-field" id="pcat" placeholder="Category (e.g. Medicine)" required />
          <input class="inline-field" id="pmrp" type="number" min="0" step="0.01" placeholder="MRP / আসল দাম (৳)" required />
          <input class="inline-field" id="pdiscount" type="number" min="0" max="100" step="0.01" placeholder="Discount (%)" value="0" />
          <input class="inline-field" id="pstock" type="number" min="0" placeholder="Stock" value="10" />

          <div class="image-picker">
            <label for="pimage"><b>পণ্যের ছবি</b></label>
            <input id="pimage" type="file" accept="image/*" />
            <div class="image-preview" id="imagepreview">ছবির Preview</div>
            <small class="muted" id="imagehint">Gallery থেকে ছবি নির্বাচন করুন</small>
          </div>

          <div class="form-actions">
            <button class="btn" id="saveproductbtn" type="submit">Save Product</button>
            <button class="btn red hide" type="button" id="cancelEditBtn" onclick="cancelEdit()">বাতিল</button>
          </div>
        </form>

        <p class="muted" id="uploadstatus"></p>

        <h3 style="margin-top:22px;">পণ্য তালিকা</h3>
        <div id="adminproducts"></div>

        <h3 style="margin-top:22px;">Orders</h3>
        <div id="orders"></div>
      </div>
    </section>
  </main>

  <dialog id="cartdialog">
    <h2 style="margin-top:0;">আপনার কার্ট</h2>
    <div id="cartlist"></div>
    <p id="total" style="font-weight:800;"></p>

    <h3>অর্ডারের তথ্য</h3>
    <div style="display:flex;flex-direction:column;gap:8px;margin-bottom:10px;">
      <input id="custname" placeholder="আপনার নাম (Customer Name)" />
      <input id="custphone" placeholder="ফোন নম্বর (Phone Number)" />
      <textarea id="custaddress" rows="2" placeholder="ডেলিভারি ঠিকানা (Delivery Address)"></textarea>
    </div>
    <p class="muted">অর্ডার সম্পন্ন হলে স্বয়ংক্রিয়ভাবে English Invoice তৈরি হবে।</p>

    <div class="row">
      <button class="btn" onclick="submitOrder()">অর্ডার করুন ও Invoice দেখুন</button>
      <button class="btn red" onclick="document.getElementById('cartdialog').close()">বন্ধ</button>
    </div>
    <p id="ordermsg" style="color:#059669;font-weight:700;"></p>
  </dialog>

  <dialog id="invoicedialog">
    <div id="invoiceContent" class="invoice-box"></div>
    <div class="row" style="margin-top:14px;justify-content:flex-end;">
      <button class="btn dark" onclick="printEnglishInvoice()">🖨️ Print / Save PDF</button>
      <button class="btn red" onclick="document.getElementById('invoicedialog').close()">Close</button>
    </div>
  </dialog>

  <nav class="bottom-nav">
    <button onclick="scrollToTop()">⌂<small>Home</small></button>
    <button onclick="scrollToCategory()">▦<small>Categories</small></button>
    <button onclick="openCart()">🛒<small>Cart</small></button>
    <button onclick="showAdmin()">♙<small>Account</small></button>
  </nav>

  <div class="foot">Meghna Drug House · Online Store</div>

  <script type="module">
    import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js';
    import { getFirestore, collection, addDoc, updateDoc, deleteDoc, doc, onSnapshot, query, orderBy } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js';
    import { getAuth, signInWithEmailAndPassword, signOut, onAuthStateChanged } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js';
    import { getStorage, ref, uploadBytes, getDownloadURL } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js';

    // For Firebase JS SDK v7.20.0 and later, measurementId is optional
    const firebaseConfig = {
      apiKey: "AIzaSyA93x9A5F7Eiv6HIH0T7ygDnk2qag-nawM",
      authDomain: "meghna-drug-house.firebaseapp.com",
      projectId: "meghna-drug-house",
      storageBucket: "meghna-drug-house.firebasestorage.app",
      messagingSenderId: "148434652167",
      appId: "1:148434652167:web:b279247c7aec5083a82ea2",
      measurementId: "G-YCLWYENWVY"
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const auth = getAuth(app);
    const storage = getStorage(app);

    let products = [];
    let cart = JSON.parse(localStorage.getItem('mdh_cart') || '[]');
    let admin = false;
    let editingId = null;
    let currentImageUrl = '';
    let selectedImage = null;

    const $ = id => document.getElementById(id);

    function escapeHtml(s) {
      return String(s ?? '').replace(/[&<>"']/g, c => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[c]));
    }

    onSnapshot(collection(db, 'products'), snap => {
      products = snap.docs.map(d => ({ id: d.id, ...d.data() }));
      renderProducts();
      if (admin) renderAdminProducts();
    });

    onAuthStateChanged(auth, user => {
      admin = !!user;
      $('login').classList.toggle('hide', admin);
      $('admininside').classList.toggle('hide', !admin);
      if (admin) {
        renderAdminProducts();
        loadOrders();
      }
    });

    window.renderProducts = () => {
      const term = ($('search').value || '').trim().toLowerCase();
      const el = $('products');
      const filtered = products.filter(p =>
        (p.name || '').toLowerCase().includes(term) ||
        (p.category || '').toLowerCase().includes(term)
      );

      if (!filtered.length) {
        el.innerHTML = '<p class="empty-state">এখনও পণ্য যোগ করা হয়নি।</p>';
        return;
      }

      const groups = new Map();
      filtered.forEach(p => {
        const cat = (p.category || 'অন্যান্য').trim() || 'অন্যান্য';
        if (!groups.has(cat)) groups.set(cat, []);
        groups.get(cat).push(p);
      });

      const card = p => {
        const mrp = Number(p.mrp ?? p.price ?? 0);
        const price = Number(p.price ?? mrp);
        const discount = Number(p.discount || 0);
        return `
          <div class="card">
            ${discount > 0 ? `<span class="discount-tag">-${discount}%</span>` : ''}
            <button class="favorite" aria-label="পছন্দের তালিকা" onclick="this.textContent=this.textContent==='♡'?'♥':'♡'">♡</button>
            <div class="product-photo">
              ${p.image ? `<img src="${escapeHtml(p.image)}" alt="${escapeHtml(p.name)}">` : '<span style="font-size:2.2rem;">💊</span>'}
            </div>
            <h3>${escapeHtml(p.name)}</h3>
            <div class="product-buyrow">
              <div class="product-prices">
                <span class="price">৳${price.toFixed(0)}</span>
                ${discount > 0 ? `<span class="old-price">৳${mrp.toFixed(0)}</span>` : ''}
              </div>
              <button class="plus-cart" ${Number(p.stock) === 0 ? 'disabled' : ''} aria-label="কার্টে যোগ করুন" onclick="addCart('${p.id}')">+</button>
            </div>
          </div>
        `;
      };

      el.innerHTML = [...groups.entries()].map(([category, items]) => `
        <section class="category-section" style="grid-column:1/-1;">
          <h2 class="category-heading">${escapeHtml(category)} <span>${items.length} পণ্য</span></h2>
          <div class="grid">${items.map(card).join('')}</div>
        </section>
      `).join('');
    };

    window.scrollToCategory = () => $('products').scrollIntoView({ behavior: 'smooth' });
    window.scrollToTop = () => window.scrollTo({ top: 0, behavior: 'smooth' });

    window.addCart = id => {
      const p = products.find(x => x.id === id);
      if (!p) return;
      const existing = cart.find(x => x.id === id);
      if (existing) existing.qty += 1;
      else cart.push({ id, name: p.name, price: Number(p.price), qty: 1 });
      saveCart();
    };

    function saveCart() {
      localStorage.setItem('mdh_cart', JSON.stringify(cart));
      $('cartcount').textContent = cart.reduce((sum, item) => sum + item.qty, 0);
    }
    saveCart();

    window.openCart = () => {
      $('ordermsg').textContent = '';
      $('cartlist').innerHTML = cart.map(item => `
        <div>
          <span>${escapeHtml(item.name)} — ৳${item.price} × ${item.qty}</span>
          <button class="btn red sm" onclick="removeCart('${item.id}')">−</button>
        </div>
      `).join('') || '<div class="muted">কার্ট খালি</div>';

      $('total').textContent = 'মোট: ৳' + cart.reduce((sum, item) => sum + item.price * item.qty, 0);
      $('cartdialog').showModal();
    };

    window.removeCart = id => {
      const item = cart.find(x => x.id === id);
      if (item) item.qty -= 1;
      cart = cart.filter(x => x.qty > 0);
      saveCart();
      openCart();
    };

    function buildEnglishInvoiceHtml(order) {
      const rows = (order.items || []).map((item, idx) => {
        const unitPrice = Number(item.price || 0);
        const qty = Number(item.qty || 1);
        const lineTotal = unitPrice * qty;
        return `
          <tr>
            <td>${idx + 1}</td>
            <td>${escapeHtml(item.name)}</td>
            <td class="num">BDT ${unitPrice.toFixed(2)}</td>
            <td class="num">${qty}</td>
            <td class="num">BDT ${lineTotal.toFixed(2)}</td>
          </tr>
        `;
      }).join('');

      const formattedDate = new Date(order.createdAt).toLocaleString('en-GB', {
        year: 'numeric', month: 'short', day: '2-digit', hour: '2-digit', minute: '2-digit'
      });

      return `
        <div class="invoice-top">
          <div>
            <h2 class="invoice-brand">MEGHNA DRUG HOUSE</h2>
            <div style="font-size:0.82rem;color:#475569;">Medicine &amp; Healthcare Store · Official Order Invoice</div>
          </div>
          <div class="invoice-meta">
            <div><strong>INVOICE NO:</strong> ${escapeHtml(order.invoiceNo)}</div>
            <div><strong>DATE:</strong> ${escapeHtml(formattedDate)}</div>
            <div><strong>STATUS:</strong> ${escapeHtml(order.status || 'Pending')}</div>
          </div>
        </div>

        <div class="invoice-customer">
          <div><strong>Billed To:</strong> ${escapeHtml(order.customer)}</div>
          <div><strong>Phone:</strong> ${escapeHtml(order.phone)}</div>
          <div><strong>Delivery Address:</strong> ${escapeHtml(order.address)}</div>
        </div>

        <table class="invoice-table">
          <thead>
            <tr>
              <th style="width:42px;">#</th>
              <th>Item Description</th>
              <th class="num">Unit Price</th>
              <th class="num" style="width:65px;">Qty</th>
              <th class="num">Amount</th>
            </tr>
          </thead>
          <tbody>
            ${rows}
            <tr class="invoice-total-row">
              <td colspan="4" class="num">Grand Total</td>
              <td class="num">BDT ${Number(order.total || 0).toFixed(2)}</td>
            </tr>
          </tbody>
        </table>

        <div class="invoice-note">
          Thank you for shopping with <strong>Meghna Drug House</strong>. Medicines are dispensed in accordance with applicable laws and medical prescriptions.
        </div>
      `;
    }

    function openEnglishInvoice(order) {
      $('invoiceContent').innerHTML = buildEnglishInvoiceHtml(order);
      if ($('cartdialog').open) $('cartdialog').close();
      $('invoicedialog').showModal();
    }

    window.printEnglishInvoice = () => {
      const content = $('invoiceContent').innerHTML;
      const printWin = window.open('', '_blank', 'width=800,height=650');
      if (!printWin) return alert('Please allow pop-ups to print the invoice.');
      printWin.document.write(`
        <!doctype html>
        <html>
        <head>
          <title>Invoice - Meghna Drug House</title>
          <style>
            body { font-family: Arial, sans-serif; padding: 24px; color: #0f172a; }
            .invoice-top { display: flex; justify-content: space-between; border-bottom: 2px solid #071b34; padding-bottom: 12px; margin-bottom: 14px; }
            .invoice-brand { margin: 0 0 4px; color: #071b34; }
            .invoice-meta { text-align: right; font-size: 13px; }
            .invoice-customer { margin-bottom: 14px; font-size: 14px; line-height: 1.5; }
            table { width: 100%; border-collapse: collapse; margin-bottom: 14px; font-size: 13px; }
            th, td { border: 1px solid #cbd5e1; padding: 8px; text-align: left; }
            th { background: #f1f5f9; }
            .num { text-align: right; }
            .invoice-total-row td { font-weight: bold; background: #f8fafc; }
            .invoice-note { font-size: 12px; color: #64748b; border-top: 1px dashed #cbd5e1; padding-top: 10px; }
          </style>
        </head>
        <body>${content}</body>
        </html>
      `);
      printWin.document.close();
      printWin.focus();
      printWin.print();
    };

    window.submitOrder = async () => {
      if (!cart.length) return alert('কার্ট খালি');
      const name = $('custname').value.trim();
      const phone = $('custphone').value.trim();
      const address = $('custaddress').value.trim();
      if (!name || !phone || !address) return alert('নাম, ফোন নম্বর ও ঠিকানা পূরণ করুন');

      const invoiceNo = 'MDH-' + Date.now().toString().slice(-8);
      const order = {
        invoiceNo,
        customer: name,
        phone,
        address,
        items: [...cart],
        total: cart.reduce((sum, item) => sum + item.price * item.qty, 0),
        createdAt: new Date().toISOString(),
        status: 'Pending'
      };

      try {
        await addDoc(collection(db, 'orders'), order);
        $('ordermsg').textContent = 'অর্ডার গ্রহণ করা হয়েছে! Invoice তৈরি হয়েছে।';
        cart = [];
        saveCart();
        $('custname').value = '';
        $('custphone').value = '';
        $('custaddress').value = '';
        openEnglishInvoice(order);
      } catch (err) {
        alert('অর্ডার পাঠানো যায়নি: ' + err.message);
      }
    };

    window.showAdmin = () => $('admin').classList.toggle('hide');

    window.loginAdmin = async () => {
      try {
        await signInWithEmailAndPassword(auth, $('email').value.trim(), $('password').value);
        $('loginmsg').textContent = '';
      } catch (err) {
        $('loginmsg').textContent = err.message;
      }
    };

    window.logoutAdmin = () => signOut(auth);

    $('pimage').addEventListener('change', e => {
      selectedImage = e.target.files?.[0] || null;
      if (!selectedImage) {
        showPreview(currentImageUrl);
        $('imagehint').textContent = currentImageUrl ? 'বর্তমান ছবি রাখা হবে' : 'Gallery থেকে ছবি নির্বাচন করুন';
        return;
      }
      if (!selectedImage.type.startsWith('image/')) {
        alert('শুধু ছবির ফাইল নির্বাচন করুন');
        e.target.value = '';
        selectedImage = null;
        return;
      }
      if (selectedImage.size > 5 * 1024 * 1024) {
        alert('ছবির সাইজ ৫ MB-এর কম রাখুন');
        e.target.value = '';
        selectedImage = null;
        return;
      }
      const reader = new FileReader();
      reader.onload = () => showPreview(reader.result);
      reader.readAsDataURL(selectedImage);
      $('imagehint').textContent = selectedImage.name;
    });

    function showPreview(src) {
      $('imagepreview').innerHTML = src ? `<img src="${src}" alt="Preview">` : 'ছবির Preview';
    }

    function resetProductForm() {
      $('productform').reset();
      editingId = null;
      currentImageUrl = '';
      selectedImage = null;
      $('formtitle').textContent = 'পণ্য যোগ করুন';
      $('saveproductbtn').textContent = 'Save Product';
      $('cancelEditBtn').classList.add('hide');
      $('uploadstatus').textContent = '';
      $('imagehint').textContent = 'Gallery থেকে ছবি নির্বাচন করুন';
      showPreview('');
    }
    window.cancelEdit = resetProductForm;

    async function uploadProductImage(file) {
      const safeName = file.name.replace(/[^a-zA-Z0-9._-]/g, '_');
      const imageRef = ref(storage, `products/${auth.currentUser.uid}/${Date.now()}-${safeName}`);
      await uploadBytes(imageRef, file, { contentType: file.type });
      return await getDownloadURL(imageRef);
    }

    $('productform').addEventListener('submit', async e => {
      e.preventDefault();
      if (!admin) return alert('প্রথমে Admin Login করুন');

      const mrp = Number($('pmrp').value);
      const discount = Math.min(100, Math.max(0, Number($('pdiscount').value || 0)));
      if (!Number.isFinite(mrp) || mrp <= 0) return alert('সঠিক MRP লিখুন');

      const price = Number((mrp * (1 - discount / 100)).toFixed(2));
      const payload = {
        name: $('pname').value.trim(),
        category: $('pcat').value.trim(),
        mrp,
        discount,
        price,
        stock: Number($('pstock').value || 0),
        image: currentImageUrl
      };

      const btn = $('saveproductbtn');
      btn.disabled = true;
      try {
        if (selectedImage) {
          $('uploadstatus').textContent = 'ছবি Firebase-এ আপলোড হচ্ছে...';
          payload.image = await uploadProductImage(selectedImage);
        }
        $('uploadstatus').textContent = 'পণ্য সংরক্ষণ হচ্ছে...';
        if (editingId) {
          await updateDoc(doc(db, 'products', editingId), payload);
        } else {
          await addDoc(collection(db, 'products'), payload);
        }
        resetProductForm();
        $('uploadstatus').textContent = 'পণ্য সফলভাবে সংরক্ষণ হয়েছে';
      } catch (err) {
        alert('সংরক্ষণ হয়নি: ' + err.message);
        $('uploadstatus').textContent = 'ত্রুটি হয়েছে। Firebase Firestore/Storage Rules চেক করুন।';
      } finally {
        btn.disabled = false;
      }
    });

    function renderAdminProducts() {
      if (!admin) return;
      $('adminproducts').innerHTML = products.map(p => `
        <div class="admin-item">
          <span><strong>${escapeHtml(p.name)}</strong> · MRP ৳${p.mrp ?? p.price} · ছাড় ${p.discount ?? 0}% · বিক্রয়মূল্য ৳${p.price} · Stock ${p.stock}</span>
          <div class="row">
            <button class="btn sm" onclick="editProduct('${p.id}')">Edit</button>
            <button class="btn red sm" onclick="deleteProduct('${p.id}')">Delete</button>
          </div>
        </div>
      `).join('');
    }

    window.editProduct = id => {
      const p = products.find(x => x.id === id);
      if (!p) return;
      editingId = id;
      currentImageUrl = p.image || '';
      selectedImage = null;
      $('pname').value = p.name || '';
      $('pcat').value = p.category || '';
      $('pmrp').value = p.mrp ?? p.price ?? '';
      $('pdiscount').value = p.discount ?? 0;
      $('pstock').value = p.stock ?? 0;
      $('pimage').value = '';
      showPreview(currentImageUrl);
      $('imagehint').textContent = currentImageUrl ? 'বর্তমান ছবি। নতুন ছবি দিলে বদলে যাবে' : 'এখনও ছবি দেওয়া হয়নি';
      $('formtitle').textContent = 'পণ্য পরিবর্তন করুন';
      $('saveproductbtn').textContent = 'Update Product';
      $('cancelEditBtn').classList.remove('hide');
      $('productform').scrollIntoView({ behavior: 'smooth', block: 'center' });
    };

    window.deleteProduct = async id => {
      if (confirm('পণ্যটি মুছে ফেলবেন?')) await deleteDoc(doc(db, 'products', id));
    };

    function loadOrders() {
      onSnapshot(query(collection(db, 'orders'), orderBy('createdAt', 'desc')), snap => {
        $('orders').innerHTML = snap.docs.map(d => {
          const o = d.data();
          return `
            <div class="admin-item">
              <span>
                <b>${escapeHtml(o.invoiceNo ? o.invoiceNo + ' · ' : '')}${escapeHtml(o.customer || '')}</b> · ${escapeHtml(o.phone || '')} · ৳${o.total}<br/>
                <small class="muted">${escapeHtml(o.address || '')}</small><br/>
                <small>${(o.items || []).map(x => escapeHtml(x.name) + '×' + x.qty).join(', ')}</small>
              </span>
            </div>
          `;
        }).join('');
      });
    }

    renderProducts();
  </script>
</body>
</html>
