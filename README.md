<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>VAYNAH SHOP</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: radial-gradient(circle at 20% 30%, #0a0f1a, #03060c);
            color: #fff;
            min-height: 100vh;
        }
        .header {
            background: rgba(5, 10, 20, 0.85);
            backdrop-filter: blur(12px);
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            border-bottom: 2px solid #00ffff;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .logo { font-size: 22px; font-weight: 900; background: linear-gradient(135deg, #00ffff, #ff44ff); -webkit-background-clip: text; background-clip: text; color: transparent; cursor: pointer; }
        .nav-tabs { display: flex; gap: 5px; flex-wrap: wrap; }
        .tab-btn { background: transparent; border: 1px solid #00ffff; color: white; padding: 5px 12px; border-radius: 40px; cursor: pointer; }
        .tab-btn.active { background: #00ffff; color: #000; }
        .search-box { display: flex; gap: 5px; }
        .search-box input { padding: 5px 10px; border-radius: 40px; border: 1px solid #00ffff; background: #0f1a24; color: #fff; width: 150px; }
        .search-box button { background: #00ffff; border: none; padding: 5px 12px; border-radius: 40px; cursor: pointer; }
        .user-area { display: flex; gap: 8px; align-items: center; }
        .user-btn { background: #ff44ff; border: none; padding: 5px 12px; border-radius: 40px; cursor: pointer; font-weight: bold; }
        .cart-icon { position: relative; cursor: pointer; font-size: 22px; background: #0f1a24; padding: 3px 8px; border-radius: 40px; border: 1px solid #00ffff; }
        .cart-count { position: absolute; top: -8px; right: -8px; background: #ff44ff; padding: 2px 5px; border-radius: 50%; font-size: 10px; }
        .filters { padding: 10px 20px; display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; border-bottom: 1px solid #1e2a3a; }
        .filter-btn { background: transparent; border: 1px solid #00ffff; color: white; padding: 4px 12px; border-radius: 40px; cursor: pointer; }
        .filter-btn.active { background: #00ffff; color: #000; }
        .catalog { padding: 25px 20px; display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 20px; max-width: 1300px; margin: 0 auto; }
        .empty-catalog { text-align: center; color: #aaa; font-size: 18px; background: rgba(0,0,0,0.5); padding: 30px; border-radius: 25px; border: 1px dashed #00ffff; grid-column: 1 / -1; }
        .product-card { background: rgba(10, 20, 28, 0.7); border-radius: 18px; padding: 12px; border: 1px solid rgba(0,255,255,0.3); text-align: center; }
        .product-icon { font-size: 36px; }
        .product-title { font-size: 14px; font-weight: bold; margin: 5px 0; }
        .product-price { font-size: 20px; color: #ffaa44; margin: 5px 0; }
        .add-to-cart { width: 100%; padding: 6px; background: linear-gradient(95deg, #00aaff, #ff44cc); border: none; border-radius: 40px; cursor: pointer; font-weight: bold; }
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.95); align-items: center; justify-content: center; z-index: 200; }
        .modal-content { background: #0f1a24; border-radius: 20px; max-width: 400px; width: 90%; padding: 18px; border: 2px solid #00ffff; max-height: 80vh; overflow-y: auto; }
        .review-item, .chat-message { background: #1e2a32; margin: 6px 0; padding: 8px; border-radius: 12px; }
        .chat-input { display: flex; gap: 6px; margin-top: 10px; }
        .chat-input input { flex: 1; padding: 8px; border-radius: 40px; border: 1px solid #00ffff; background: #1e2a32; color: white; }
        .admin-toggle { position: fixed; bottom: 20px; right: 20px; background: #ff44ff; width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 22px; z-index: 99; box-shadow: 0 0 15px #ff44ff; }
        .admin-panel { position: fixed; bottom: 75px; right: 20px; width: 340px; background: #0a0f1c; border: 1px solid #ff44ff; border-radius: 16px; padding: 12px; display: none; z-index: 100; max-height: 70vh; overflow-y: auto; }
        input, select, textarea { background: #1e2a32; border: 1px solid #00ffff; padding: 6px; border-radius: 20px; color: white; width: 100%; margin: 4px 0; }
        button.small { background: #00ffff; border: none; padding: 6px; border-radius: 30px; font-weight: bold; margin-top: 4px; cursor: pointer; width: 100%; }
        .user-card { background: #1e2a32; margin: 6px 0; padding: 6px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 5px; }
        .role-badge { font-size: 9px; padding: 2px 6px; border-radius: 12px; display: inline-block; margin-left: 5px; }
        .role-founder { background: gold; color: black; }
        .role-senior { background: orange; color: black; }
        .role-junior { background: #00ffaa; color: black; }
        .role-moder { background: #44aaff; color: black; }
        .cart-item { display: flex; justify-content: space-between; padding: 6px 0; border-bottom: 1px solid #2a3a44; }
        .checkout-btn { background: #00ffaa; width: 100%; padding: 8px; border-radius: 40px; font-weight: bold; border: none; margin-top: 10px; cursor: pointer; }
        .delete-btn { background: #ff4444; border: none; padding: 2px 8px; border-radius: 15px; cursor: pointer; color: white; }
        @media (max-width: 650px) { .header { flex-direction: column; } .nav-tabs { order: 1; } }
    </style>
</head>
<body>

<div class="header">
    <div class="logo" onclick="showTab('shop')">VAYNAH SHOP 🔥</div>
    <div class="nav-tabs">
        <button class="tab-btn active" id="tabShopBtn" onclick="showTab('shop')">🛍️ Магазин</button>
        <button class="tab-btn" id="tabReviewsBtn" onclick="showTab('reviews')">⭐ Отзывы</button>
        <button class="tab-btn" id="tabChatBtn" onclick="showTab('chat')">💬 Общение</button>
    </div>
    <div class="search-box">
        <input type="text" id="searchInput" placeholder="Поиск...">
        <button onclick="filterProducts()">🔍</button>
    </div>
    <div class="user-area" id="userArea">
        <button class="user-btn" onclick="openAuthModal()">👤 Войти</button>
    </div>
    <div class="cart-icon" onclick="openCart()">
        🛒 <span class="cart-count" id="cartCount">0</span>
    </div>
</div>

<div id="shopTab">
    <div class="filters">
        <button class="filter-btn active" data-game="all" onclick="setFilter('all')">🔥 ВСЕ</button>
        <button class="filter-btn" data-game="freefire" onclick="setFilter('freefire')">🔫 FREE FIRE</button>
        <button class="filter-btn" data-game="standoff" onclick="setFilter('standoff')">🔪 STANDOFF 2</button>
        <button class="filter-btn" data-game="pubg" onclick="setFilter('pubg')">🪖 PUBG</button>
        <button class="filter-btn" data-game="games" onclick="setFilter('games')">🎮 ИГРЫ</button>
    </div>
    <div class="catalog" id="catalog"></div>
</div>

<div id="reviewsTab" style="display:none; padding: 20px; max-width: 700px; margin: 0 auto;">
    <h2>⭐ Отзывы</h2>
    <div id="reviewsList" style="margin: 15px 0;"></div>
    <textarea id="reviewText" rows="2" placeholder="Напишите отзыв..." style="width:100%; padding:8px; border-radius:16px; background:#1e2a32; border:1px solid #00ffff; color:white;"></textarea>
    <button class="small" onclick="addReview()">📝 Оставить отзыв</button>
</div>

<div id="chatTab" style="display:none; padding: 20px; max-width: 700px; margin: 0 auto;">
    <h2>💬 Чат</h2>
    <div id="chatMessages" style="height: 320px; overflow-y: auto; background: #0f1a24; border-radius: 16px; padding: 12px; margin-bottom: 12px;"></div>
    <div class="chat-input">
        <input type="text" id="chatInput" placeholder="Сообщение...">
        <button class="small" onclick="sendMessage()" style="width: auto; padding: 6px 18px;">📨</button>
    </div>
</div>

<!-- Модалки -->
<div id="authModal" class="modal"><div class="modal-content"><span style="float:right;font-size:22px;cursor:pointer;" onclick="closeAuthModal()">&times;</span><h3>🔐 Вход / Регистрация</h3><input type="text" id="authLogin" placeholder="Логин"><input type="password" id="authPass" placeholder="Пароль"><button class="small" onclick="login()">Войти</button><button class="small" onclick="register()">Регистрация</button></div></div>
<div id="profileModal" class="modal"><div class="modal-content"><span style="float:right;font-size:22px;cursor:pointer;" onclick="closeProfileModal()">&times;</span><h3>👤 <span id="profileName"></span> <span id="profileRole"></span></h3><h4>📦 Мои заказы</h4><div id="userOrdersList"></div><button class="small" onclick="logout()">🚪 Выйти</button></div></div>
<div id="cartModal" class="modal"><div class="modal-content"><span style="float:right;font-size:22px;cursor:pointer;" onclick="closeCart()">&times;</span><h3>🛒 Корзина</h3><div id="cartItems"></div><div id="cartTotal" style="font-size:18px; text-align:right; margin:10px 0;"></div><button class="checkout-btn" onclick="checkout()">✅ Оформить</button></div></div>

<!-- Админка - видна только основателям и старшим админам -->
<div id="adminToggle" class="admin-toggle" style="display: none;" onclick="toggleAdmin()">⚙️</div>
<div id="adminPanel" class="admin-panel" style="display: none;">
    <h4 style="color:#ff44ff;">👑 АДМИН-ПАНЕЛЬ</h4>
    <div id="adminControls">
        <h5>👥 Управление ролями</h5>
        <div id="allUsersList"></div>
        <h5>⭐ Модерация отзывов</h5>
        <div id="moderateReviews"></div>
        <h5>➕ Добавить товар</h5>
        <input type="text" id="newName" placeholder="название">
        <input type="text" id="newGame" placeholder="игра (freefire, standoff, pubg, games)">
        <input type="number" id="newPrice" placeholder="цена">
        <input type="text" id="newIcon" placeholder="иконка">
        <button class="small" onclick="addProduct()">➕ Добавить</button>
        <h5>🗑 Удалить товар (ID)</h5>
        <input type="number" id="delId" placeholder="ID">
        <button class="small" onclick="deleteProduct()">🗑 Удалить</button>
        <p style="font-size:10px; color:#aaa;">Удаляют: Основатели, Старшие, Модераторы</p>
    </div>
</div>

<script>
    let products = JSON.parse(localStorage.getItem('vaynah_products')) || [];
    let users = JSON.parse(localStorage.getItem('vaynah_users')) || [];
    if(users.length === 0) {
        users = [
            { login: "vaynah", password: "vaynah2025", role: "founder1", orders: [] },
            { login: "vaynah2", password: "vaynah2025", role: "founder2", orders: [] }
        ];
        saveUsers();
    }
    let currentUser = JSON.parse(localStorage.getItem('vaynah_current')) || null;
    let cart = [];
    let reviews = JSON.parse(localStorage.getItem('vaynah_reviews')) || [];
    let chatMessages = JSON.parse(localStorage.getItem('vaynah_chat')) || [];
    let currentFilter = "all";
    
    function saveProducts() { localStorage.setItem('vaynah_products', JSON.stringify(products)); renderCatalog(); }
    function saveUsers() { localStorage.setItem('vaynah_users', JSON.stringify(users)); }
    function saveCurrent() { localStorage.setItem('vaynah_current', JSON.stringify(currentUser)); }
    function saveCart() { localStorage.setItem('vaynah_cart_' + (currentUser ? currentUser.login : 'guest'), JSON.stringify(cart)); updateCartCount(); }
    function saveReviews() { localStorage.setItem('vaynah_reviews', JSON.stringify(reviews)); }
    function saveChat() { localStorage.setItem('vaynah_chat', JSON.stringify(chatMessages)); }
    
    function loadCart() { cart = (currentUser ? JSON.parse(localStorage.getItem('vaynah_cart_' + currentUser.login)) || [] : []); updateCartCount(); }
    function updateCartCount() { let c = document.getElementById('cartCount'); if(c) c.innerText = cart.reduce((s,i)=> s + (i.qty||1), 0); }
    function canAccessAdmin() { return currentUser && (currentUser.role === "founder1" || currentUser.role === "founder2" || currentUser.role === "senior"); }
    function canAddProduct() { return currentUser && currentUser.role !== "user"; }
    function canDeleteProduct() { return currentUser && (currentUser.role === "founder1" || currentUser.role === "founder2" || currentUser.role === "senior" || currentUser.role === "moder"); }
    function canAssignRoles() { return currentUser && (currentUser.role === "founder1" || currentUser.role === "founder2" || currentUser.role === "senior"); }
    
    function getRoleBadge(r) {
        if(r === "founder1") return "<span class='role-badge role-founder'>Осн1</span>";
        if(r === "founder2") return "<span class='role-badge role-founder'>Осн2</span>";
        if(r === "senior") return "<span class='role-badge role-senior'>Ст.админ</span>";
        if(r === "junior") return "<span class='role-badge role-junior'>Мл.админ</span>";
        if(r === "moder") return "<span class='role-badge role-moder'>Модер</span>";
        return "";
    }
    
    function renderCatalog() {
        let container = document.getElementById('catalog');
        if(!container) return;
        if(products.length === 0) { container.innerHTML = `<div class="empty-catalog">📦 КАТАЛОГ ПУСТ<br><span style="font-size:12px;">Добавьте товары через админку</span></div>`; return; }
        let search = document.getElementById('searchInput')?.value.toLowerCase() || "";
        let filtered = products.filter(p => (currentFilter === "all" || p.game === currentFilter) && (!search || p.name.toLowerCase().includes(search)));
        container.innerHTML = filtered.map(p => `<div class="product-card"><div class="product-icon">${p.icon || '📦'}</div><div class="product-title">${p.name}</div><div class="product-price">${p.price} ₽</div><button class="add-to-cart" onclick="addToCart(${p.id})">🛒 В корзину</button></div>`).join('');
    }
    function setFilter(game) { currentFilter = game; document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active')); document.querySelector(`.filter-btn[data-game="${game}"]`).classList.add('active'); renderCatalog(); }
    function filterProducts() { renderCatalog(); }
    function addToCart(id) { if(!currentUser) { alert("Войдите"); openAuthModal(); return; } let p = products.find(p=>p.id===id); if(!p) return; let exist = cart.find(i=>i.id===id); if(exist) exist.qty = (exist.qty||1)+1; else cart.push({...p, qty:1}); saveCart(); alert(`✅ ${p.name} добавлен`); }
    function openCart() { let div = document.getElementById('cartItems'); if(!div) return; if(cart.length===0) div.innerHTML = "<p>Корзина пуста</p>"; else div.innerHTML = cart.map(i => `<div class="cart-item"><span>${i.icon} ${i.name} x${i.qty||1}</span><span>${i.price*(i.qty||1)} ₽</span><button class="delete-btn" onclick="removeFromCart(${i.id})">Удалить</button></div>`).join(''); document.getElementById('cartTotal').innerHTML = `ИТОГО: ${cart.reduce((s,i)=> s + (i.price*(i.qty||1)), 0)} ₽`; document.getElementById('cartModal').style.display = "flex"; }
    function closeCart() { document.getElementById('cartModal').style.display = "none"; }
    function removeFromCart(id) { cart = cart.filter(i=>i.id!==id); saveCart(); openCart(); }
    function checkout() { if(cart.length===0) { alert("Корзина пуста"); return; } if(!currentUser) { alert("Войдите"); return; } let total = cart.reduce((s,i)=> s + (i.price*(i.qty||1)), 0); let order = { date: new Date().toLocaleString(), items: [...cart], total: total }; currentUser.orders = currentUser.orders || []; currentUser.orders.push(order); let idx = users.findIndex(u => u.login === currentUser.login); if(idx !== -1) users[idx].orders = currentUser.orders; saveUsers(); saveCurrent(); alert(`✅ Заказ оформлен! Сумма: ${total} ₽`); cart = []; saveCart(); closeCart(); }
    
    function openAuthModal() { document.getElementById('authModal').style.display = "flex"; }
    function closeAuthModal() { document.getElementById('authModal').style.display = "none"; }
    function closeProfileModal() { document.getElementById('profileModal').style.display = "none"; }
    function register() { let login = document.getElementById('authLogin').value.trim(); let pass = document.getElementById('authPass').value; if(!login || !pass) { alert("Заполните"); return; } if(users.find(u => u.login === login)) { alert("Логин занят"); return; } users.push({ login, password: pass, role: "user", orders: [] }); saveUsers(); currentUser = { login, password: pass, role: "user", orders: [] }; saveCurrent(); cart = []; saveCart(); closeAuthModal(); updateUI(); alert("Регистрация успешна!"); }
    function login() { let login = document.getElementById('authLogin').value.trim(); let pass = document.getElementById('authPass').value; let user = users.find(u => u.login === login && u.password === pass); if(!user) { alert("Неверно"); return; } currentUser = { ...user }; saveCurrent(); loadCart(); closeAuthModal(); updateUI(); alert("Вход выполнен!"); }
    function logout() { currentUser = null; saveCurrent(); cart = []; saveCart(); updateUI(); closeProfileModal(); alert("Вы вышли"); }
    function openProfile() { if(!currentUser) { openAuthModal(); return; } document.getElementById('profileName').innerText = currentUser.login; document.getElementById('profileRole').innerHTML = getRoleBadge(currentUser.role); let ordersDiv = document.getElementById('userOrdersList'); if(!currentUser.orders || currentUser.orders.length === 0) ordersDiv.innerHTML = "<p>Нет заказов</p>"; else ordersDiv.innerHTML = currentUser.orders.map(o => `<div class="review-item"><b>${o.date}</b><br>${o.items.map(i=>`${i.name} x${i.qty||1}`).join(', ')}<br>💰 ${o.total} ₽</div>`).join(''); document.getElementById('profileModal').style.display = "flex"; }
    
    function updateUI() { let area = document.getElementById('userArea'); if(currentUser) area.innerHTML = `<button class="user-btn" onclick="openProfile()">👤 ${currentUser.login} ${getRoleBadge(currentUser.role)}</button>`; else area.innerHTML = `<button class="user-btn" onclick="openAuthModal()">👤 Войти</button>`; updateCartCount(); let adminToggle = document.getElementById('adminToggle'); if(adminToggle) adminToggle.style.display = canAccessAdmin() ? "flex" : "none"; renderReviews(); renderChat(); }
    
    function renderReviews() { let div = document.getElementById('reviewsList'); if(!div) return; if(reviews.length===0) div.innerHTML = "<p>Пока нет отзывов</p>"; else div.innerHTML = reviews.map((r, idx) => `<div class="review-item"><b>⭐ ${r.author}</b> (${r.date})<br>${r.text}${currentUser && (currentUser.role === "founder1" || currentUser.role === "founder2" || currentUser.role === "senior" || currentUser.role === "moder") ? `<button class="delete-btn" style="margin-top:5px;" onclick="deleteReview(${idx})">Удалить</button>` : ''}</div>`).join(''); }
    function addReview() { if(!currentUser) { alert("Войдите"); openAuthModal(); return; } let text = document.getElementById('reviewText').value.trim(); if(!text) { alert("Напишите отзыв"); return; } reviews.unshift({ author: currentUser.login, date: new Date().toLocaleString(), text: text }); saveReviews(); document.getElementById('reviewText').value = ''; renderReviews(); alert("Отзыв добавлен"); }
    function deleteReview(idx) { reviews.splice(idx,1); saveReviews(); renderReviews(); alert("Отзыв удален"); }
    
    function renderChat() { let div = document.getElementById('chatMessages'); if(!div) return; div.innerHTML = chatMessages.map(m => `<div class="chat-message"><b>${m.author}</b> <span style="font-size:10px; color:#aaa;">${m.time}</span><br>${m.text}</div>`).join(''); div.scrollTop = div.scrollHeight; }
    function sendMessage() { if(!currentUser) { alert("Войдите"); openAuthModal(); return; } let input = document.getElementById('chatInput'); let text = input.value.trim(); if(!text) return; chatMessages.push({ author: currentUser.login, time: new Date().toLocaleTimeString(), text: text }); saveChat(); input.value = ''; renderChat(); }
    
    function toggleAdmin() { let p = document.getElementById('adminPanel'); if(p.style.display === 'none') p.style.display = 'block'; else p.style.display = 'none'; if(canAccessAdmin()) { renderAllUsers(); renderModerateReviews(); } }
    function renderAllUsers() { let div = document.getElementById('allUsersList'); if(!div) return; div.innerHTML = users.map(u => `<div class="user-card"><span><b>${u.login}</b> ${getRoleBadge(u.role)}<br><small>Заказов: ${u.orders?.length||0}</small></span><div>${canAssignRoles() && u.role !== "founder1" && u.role !== "founder2" ? `<select onchange="changeRole('${u.login}', this.value)" style="width:100px; padding:2px;"><option value="user" ${u.role==="user"?"selected":""}>Юзер</option><option value="moder" ${u.role==="moder"?"selected":""}>Модер</option><option value="junior" ${u.role==="junior"?"selected":""}>Мл.админ</option><option value="senior" ${u.role==="senior"?"selected":""}>Ст.админ</option></select>` : ''}${canAssignRoles() && u.role !== "founder1" && u.role !== "founder2" ? `<button class="delete-btn" onclick="deleteUser('${u.login}')">🗑</button>` : ''}<button class="delete-btn" onclick="viewUserOrders('${u.login}')">📦</button></div></div>`).join(''); }
    function changeRole(login, newRole) { let u = users.find(u => u.login === login); if(!u || u.role === "founder1" || u.role === "founder2") return; u.role = newRole; if(currentUser && currentUser.login === login) { currentUser.role = newRole; saveCurrent(); updateUI(); } saveUsers(); renderAllUsers(); alert(`Роль ${login} изменена`); }
    function deleteUser(login) { let u = users.find(u => u.login === login); if(u.role === "founder1" || u.role === "founder2") { alert("Нельзя удалить основателя"); return; } if(confirm(`Удалить ${login}?`)) { users = users.filter(u => u.login !== login); if(currentUser && currentUser.login === login) logout(); saveUsers(); renderAllUsers(); } }
    function viewUserOrders(login) { let u = users.find(u => u.login === login); if(!u) return; let msg = `📦 Заказы ${login}:\n`; if(!u.orders || u.orders.length === 0) msg += "Нет заказов"; else u.orders.forEach((o,i) => { msg += `${i+1}. ${o.date} — ${o.total}₽\n`; }); alert(msg); }
    function renderModerateReviews() { let div = document.getElementById('moderateReviews'); if(!div) return; if(!reviews.length) { div.innerHTML = "<p>Нет отзывов</p>"; return; } div.innerHTML = reviews.map((r, idx) => `<div class="review-item" style="padding:5px;"><b>${r.author}</b>: ${r.text.substring(0,40)}...<button class="delete-btn" onclick="deleteReview(${idx})">🗑</button></div>`).join(''); }
    function addProduct() { if(!canAddProduct()) { alert("Нет прав"); return; } let name = document.getElementById('newName').value; let game = document.getElementById('newGame').value; let price = parseFloat(document.getElementById('newPrice').value); let icon = document.getElementById('newIcon').value; if(!name || !game || !price) { alert("Заполните"); return; } let newId = products.length ? Math.max(...products.map(p=>p.id)) + 1 : 1; products.push({ id: newId, name, game, price, icon: icon || '📦' }); saveProducts(); document.getElementById('newName').value = ''; document.getElementById('newGame').value = ''; document.getElementById('newPrice').value = ''; document.getElementById('newIcon').value = ''; alert("Товар добавлен"); }
    function deleteProduct() { if(!canDeleteProduct()) { alert("Нет прав"); return; } let id = parseInt(document.getElementById('delId').value); let idx = products.findIndex(p => p.id === id); if(idx === -1) { alert("Товар не найден"); return; } products.splice(idx,1); saveProducts(); document.getElementById('delId').value = ''; alert("Товар удален"); }
    
    function showTab(tab) {
        document.getElementById('shopTab').style.display = tab === 'shop' ? 'block' : 'none';
        document.getElementById('reviewsTab').style.display = tab === 'reviews' ? 'block' : 'none';
        document.getElementById('chatTab').style.display = tab === 'chat' ? 'block' : 'none';
        document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
        if(tab === 'shop') document.getElementById('tabShopBtn').classList.add('active');
        if(tab === 'reviews') document.getElementById('tabReviewsBtn').classList.add('active');
        if(tab === 'chat') document.getElementById('tabChatBtn').classList.add('active');
        if(tab === 'reviews') renderReviews();
        if(tab === 'chat') renderChat();
    }
    
    renderCatalog();
    loadCart();
    updateUI();
    renderReviews();
    renderChat();
</script>
</body>
</html>
