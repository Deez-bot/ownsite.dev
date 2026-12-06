
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Heftech Hub</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://unpkg.com/lightweight-charts/dist/lightweight-charts.standalone.production.js"></script>
    <script src="app.js" defer></script>
</head>
<body>

<div class="app">
    <aside class="sidebar">
        <h2 class="logo">HEFTECH <span>HUB</span></h2>

        <div class="user">
            <div class="avatar">U</div>
            <div>
                <strong>Demo User</strong>
                <small>Personal Account</small>
            </div>
        </div>

        <nav>
            <button class="nav-link active" data-page="dashboard">⌂ Dashboard</button>
            <button class="nav-link" data-page="wallet">▣ Wallet</button>
            <button class="nav-link" data-page="trading">▥ Trading Area</button>
            <button class="nav-link" data-page="updates">♢ Updates</button>
            <button class="nav-link" data-page="social">◎ Social Links</button>
            <button class="nav-link" data-page="affiliate">♧ Affiliate</button>
            <button class="nav-link" data-page="support">? AI Support</button>
            <button class="nav-link" data-page="messages">✉ Messages</button>
            <hr>
            <button class="nav-link admin-link" data-page="admin">⚙ Admin Panel</button>
        </nav>

        <button id="logoutBtn" class="logout">Sign Out</button>
    </aside>

    <main class="main">
        <header class="topbar">
            <button id="menuBtn" class="menu-btn">☰</button>
            <h2 id="pageTitle">Dashboard</h2>
            <span class="demo-label">DEMO ACCOUNT</span>
        </header>

        <!-- DASHBOARD -->
        <section id="dashboard" class="page active">
            <h2>Welcome to Heftech Hub 👋</h2>
            <p class="muted">Your trading platform overview.</p>

            <div class="stats">
                <div class="card">
                    <p>Available Balance</p>
                    <h2 id="balance">$10,000.00</h2>
                </div>
                <div class="card">
                    <p>Total Trades</p>
                    <h2 id="tradeCount">0</h2>
                </div>
                <div class="card">
                    <p>Pending Requests</p>
                    <h2 id="pendingCount">0</h2>
                </div>
                <div class="card">
                    <p>Affiliate Earnings</p>
                    <h2 id="earnings">$0.00</h2>
                </div>
            </div>

            <div class="card">
                <h3>Account Overview</h3>
                <h1 id="overviewBalance">$10,000.00</h1>
                <button class="gold-btn" data-goto="wallet">Deposit Funds</button>
                <button class="outline-btn" data-goto="trading">Start Trading</button>
            </div>

            <div class="card">
                <h3>Latest Updates</h3>
                <div id="dashboardUpdates">No updates available.</div>
            </div>
        </section>

        <!-- WALLET -->
        <section id="wallet" class="page">
            <h2>My Wallet</h2>
            <div class="card">
                <p>Demo Balance</p>
                <h1 id="walletBalance">$10,000.00</h1>
            </div>

            <div class="columns">
                <div class="card">
                    <h3>Deposit Funds</h3>
                    <form id="depositForm">
                        <label>Amount (USD)</label>
                        <input type="number" name="amount" min="1" required>

                        <label>Payment Method</label>
                        <select name="method" required>
                            <option value="">Select Method</option>
                            <option>Binance Pay / USDT</option>
                            <option>Bybit / USDT</option>
                            <option>Bitget / USDT</option>
                            <option>OKX / USDT</option>
                            <option>M-Pesa</option>
                        </select>

                        <label>Transaction Reference</label>
                        <input name="reference" required>

                        <button class="gold-btn">Submit Deposit</button>
                    </form>
                </div>

                <div class="card">
                    <h3>Withdraw Funds</h3>
                    <form id="withdrawForm">
                        <label>Amount (USD)</label>
                        <input type="number" name="amount" min="1" required>

                        <label>Withdrawal Method</label>
                        <select name="method" required>
                            <option value="">Select Method</option>
                            <option>Binance / USDT</option>
                            <option>Bybit / USDT</option>
                            <option>Bitget / USDT</option>
                            <option>OKX / USDT</option>
                            <option>M-Pesa</option>
                        </select>

                        <label>Wallet Address / M-Pesa Number</label>
                        <input name="destination" required>

                        <button class="outline-btn">Request Withdrawal</button>
                    </form>
                </div>
            </div>

            <div class="card">
                <h3>Payment History</h3>
                <div id="paymentHistory"></div>
            </div>
        </section>

        <!-- TRADING -->
        <section id="trading" class="page">
            <h2>Trading Area</h2>
            <p class="muted">Simulated binary-options trading environment.</p>

            <div class="columns trading-layout">
                <div class="card">
                    <h3>Volatility 100 Index</h3>
                    <div id="chart"></div>
                    <small>Illustrative simulated market data.</small>
                </div>

                <div class="card">
                    <h3>Trade Panel</h3>

                    <label>Market</label>
                    <select id="market">
                        <option>Volatility 100 Index</option>
                        <option>Volatility 75 Index</option>
                        <option>Volatility 50 Index</option>
                        <option>Volatility 25 Index</option>
                        <option>Volatility 10 Index</option>
                    </select>

                    <label>Stake (USD)</label>
                    <input type="number" id="stake" value="10" min="1">

                    <label>Duration</label>
                    <select id="duration">
                        <option>1 Minute</option>
                        <option>5 Minutes</option>
                        <option>10 Minutes</option>
                    </select>

                    <button class="green-btn" id="riseBtn">▲ RISE</button>
                    <button class="red-btn" id="fallBtn">▼ FALL</button>

                    <p>Potential payout: <strong id="payout">$18.00</strong></p>
                </div>
            </div>

            <div class="card">
                <h3>Trade History</h3>
                <div id="tradeHistory"></div>
            </div>
        </section>

        <!-- UPDATES -->
        <section id="updates" class="page">
            <h2>Platform Updates</h2>
            <div class="card" id="updatesFeed">
                No announcements yet.
            </div>
        </section>

        <!-- SOCIAL -->
        <section id="social" class="page">
            <h2>Follow Heftech Hub</h2>
            <div class="stats">
                <a class="card social" href="https://www.instagram.com/" target="_blank">Instagram</a>
                <a class="card social" href="https://www.facebook.com/" target="_blank">Facebook</a>
                <a class="card social" href="https://t.me/" target="_blank">Telegram</a>
                <a class="card social" href="https://www.youtube.com/" target="_blank">YouTube</a>
            </div>
            <p class="muted">Replace these links with your official social media accounts.</p>
        </section>

        <!-- AFFILIATE -->
        <section id="affiliate" class="page">
            <h2>Affiliate Programme</h2>

            <div class="stats">
                <div class="card">
                    <p>Referral Visits</p>
                    <h2 id="refVisits">0</h2>
                </div>
                <div class="card">
                    <p>Commission Rate</p>
                    <h2>10%</h2>
                </div>
                <div class="card">
                    <p>Demo Earnings</p>
                    <h2 id="affiliateBalance">$0.00</h2>
                </div>
            </div>

            <div class="card">
                <h3>Your Referral Link</h3>
                <input id="refLink" readonly>
                <button class="gold-btn" id="copyRef">Copy Referral Link</button>
                <p class="muted">The example commission is 10% of eligible verified deposits, subject to programme terms and fraud checks.</p>
            </div>
        </section>

        <!-- AI SUPPORT -->
        <section id="support" class="page">
            <h2>AI Customer Support</h2>

            <div class="card chat-box">
                <div id="aiMessages" class="chat-messages">
                    <p class="bot">Hello! Welcome to Heftech Hub. How can I help you?</p>
                </div>

                <form id="aiForm">
                    <input id="aiInput" placeholder="Ask your question..." required>
                    <button class="gold-btn">Send</button>
                </form>
            </div>
        </section>

        <!-- MESSAGES -->
        <section id="messages" class="page">
            <h2>Message Heftech Team</h2>

            <div class="card">
                <form id="messageForm">
                    <label>Subject</label>
                    <input name="subject" required>

                    <label>Category</label>
                    <select name="category">
                        <option>Account</option>
                        <option>Deposit</option>
                        <option>Withdrawal</option>
                        <option>Trading</option>
                        <option>Technical Issue</option>
                    </select>

                    <label>Message</label>
                    <textarea name="message" rows="5" required></textarea>

                    <button class="gold-btn">Send Message</button>
                </form>
            </div>

            <div class="card">
                <h3>My Support Tickets</h3>
                <div id="userMessages"></div>
            </div>
        </section>

        <!-- ADMIN -->
        <section id="admin" class="page">
            <h2>Administrator Panel</h2>

            <div id="adminLogin" class="card">
                <h3>Admin Login</h3>
                <p>Demo username: admin</p>
                <p>Demo password: HubAdmin!2026</p>

                <form id="adminLoginForm">
                    <label>Username</label>
                    <input name="username" required>

                    <label>Password</label>
                    <input name="password" type="password" required>

                    <button class="gold-btn">Login as Admin</button>
                </form>
            </div>

            <div id="adminContent" hidden>
                <div class="card">
                    <h3>Publish Announcement</h3>
                    <form id="announcementForm">
                        <label>Title</label>
                        <input name="title" required>
                        <label>Announcement</label>
                        <textarea name="body" rows="4" required></textarea>
                        <button class="gold-btn">Publish Update</button>
                    </form>
                </div>

                <div class="card">
                    <h3>Manage Deposits & Withdrawals</h3>
                    <div id="adminPaymentList"></div>
                </div>

                <div class="card">
                    <h3>Support Inbox</h3>
                    <div id="adminMessageList"></div>
                </div>

                <div class="card">
                    <h3>User Account Management</h3>
                    <button class="outline-btn" id="freezeBtn">Freeze / Unfreeze Account</button>
                    <button class="outline-btn" id="warnBtn">Warn User</button>
                    <button class="red-btn" id="terminateBtn">Terminate Account</button>
                    <p id="accountState">Account status: Active</p>
                </div>

                <div class="card">
                    <h3>Reply to Support Ticket</h3>
                    <form id="replyForm">
                        <label>Ticket ID</label>
                        <input name="ticketId" required>
                        <label>Response</label>
                        <textarea name="reply" rows="3" required></textarea>
                        <button class="gold-btn">Send Reply</button>
                    </form>
                </div>

                <button class="outline-btn" id="adminLogout">Lock Admin Panel</button>
            </div>
        </section>

        <footer>© 2026 Heftech Hub. Independent demo platform.</footer>
    </main>
</div>

<div id="toast" class="toast"></div>

</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --background: #0c110d;
    --panel: #172019;
    --gold: #d8b45d;
    --gold-light: #f0d48c;
    --text: #f4f4f4;
    --muted: #9ba89e;
    --border: #304034;
    --green: #24a967;
    --red: #d94b4b;
}

body {
    background: var(--background);
    color: var(--text);
    font-family: Arial, sans-serif;
}

button, input, select, textarea {
    font: inherit;
}

button {
    cursor: pointer;
}

.app {
    display: flex;
    min-height: 100vh;
}

/* SIDEBAR */

.sidebar {
    width: 250px;
    background: #111912;
    border-right: 1px solid var(--border);
    padding: 25px 15px;
    position: fixed;
    height: 100vh;
    display: flex;
    flex-direction: column;
    z-index: 10;
}

.logo {
    color: white;
    font-size: 21px;
    margin-bottom: 30px;
}

.logo span {
    color: var(--gold);
}

.user {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px;
    border: 1px solid var(--border);
    border-radius: 10px;
    margin-bottom: 25px;
}

.avatar {
    background: #594925;
    color: var(--gold-light);
    padding: 12px;
    border-radius: 50%;
}

.user small {
    display: block;
    color: var(--muted);
    margin-top: 5px;
}

nav {
    display: flex;
    flex-direction: column;
    gap: 6px;
}

.nav-link {
    padding: 13px;
    background: transparent;
    color: #c5cec7;
    border: none;
    border-radius: 8px;
    text-align: left;
    transition: .2s;
}

.nav-link:hover,
.nav-link.active {
    background: #29372c;
    color: var(--gold-light);
}

.admin-link {
    color: var(--gold);
}

.logout {
    margin-top: auto;
    padding: 12px;
    background: transparent;
    border: 1px solid var(--border);
    color: white;
    border-radius: 8px;
}

/* MAIN CONTENT */

.main {
    margin-left: 250px;
    width: calc(100% - 250px);
    padding: 25px 30px;
}

.topbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 20px;
    margin-bottom: 25px;
    border-bottom: 1px solid var(--border);
}

.topbar h2 {
    font-size: 23px;
}

.demo-label {
    color: var(--gold-light);
    border: 1px solid #66562f;
    padding: 8px 12px;
    border-radius: 20px;
    font-size: 11px;
}

.menu-btn {
    display: none;
    color: white;
    background: none;
    border: none;
    font-size: 22px;
}

/* PAGE NAVIGATION */

.page {
    display: none;
}

.page.active {
    display: block;
}

.page > h2 {
    margin-bottom: 12px;
}

.muted {
    color: var(--muted);
    margin-bottom: 20px;
}

/* CARDS */

.card {
    background: var(--panel);
    border: 1px solid var(--border);
    padding: 22px;
    border-radius: 13px;
    margin-bottom: 18px;
}

.card h3 {
    margin-bottom: 16px;
}

.card p {
    color: var(--muted);
    margin-bottom: 12px;
}

.card h1 {
    font-size: 30px;
    color: var(--gold-light);
    margin-bottom: 18px;
}

.stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 15px;
    margin: 22px 0;
}

.stats .card {
    margin-bottom: 0;
}

.stats h2 {
    color: var(--gold-light);
    margin-top: 12px;
}

.columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px;
}

/* FORMS */

form {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

label {
    color: #d1d9d2;
    font-size: 13px;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    background: #0e150f;
    color: white;
    border: 1px solid var(--border);
    border-radius: 8px;
    outline: none;
}

input:focus, select:focus, textarea:focus {
    border-color: var(--gold);
}

textarea {
    resize: vertical;
}

input[type="number"] {
    appearance: textfield;
}

/* BUTTONS */

.gold-btn,
.outline-btn,
.green-btn,
.red-btn {
    padding: 12px 16px;
    border-radius: 8px;
    font-weight: bold;
    margin-top: 5px;
}

.gold-btn {
    background: linear-gradient(135deg, var(--gold-light), var(--gold));
    color: #211b0e;
    border: none;
}

.outline-btn {
    border: 1px solid var(--gold);
    background: transparent;
    color: var(--gold-light);
}

.green-btn {
    background: var(--green);
    color: white;
    border: none;
}

.red-btn {
    background: var(--red);
    color: white;
    border: none;
}

button:hover {
    filter: brightness(1.12);
}

/* TRADING */

.trading-layout {
    grid-template-columns: 2fr 1fr;
}

#chart {
    width: 100%;
    height: 350px;
}

.social {
    color: var(--gold-light);
    text-decoration: none;
    text-align: center;
    font-weight: bold;
}

/* CHAT */

.chat-box {
    max-width: 750px;
}

.chat-messages {
    height: 300px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-bottom: 15px;
}

.chat-messages p {
    padding: 12px;
    border-radius: 9px;
    max-width: 85%;
    line-height: 1.5;
}

.bot {
    background: #29372c;
    align-self: flex-start;
}

.user-message {
    background: #665329;
    align-self: flex-end;
    color: white !important;
}

/* TABLES */

.table-container {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 520px;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid var(--border);
    text-align: left;
    font-size: 12px;
}

th {
    color: var(--gold);
}

td {
    color: #d4ddd5;
}

.status-pending {
    color: var(--gold-light);
}

.status-approved {
    color: #45cf88;
}

.status-rejected {
    color: #ef7777;
}

.table-action {
    padding: 7px;
    margin: 2px;
    background: #29372c;
    border: 1px solid var(--border);
    color: white;
    border-radius: 5px;
}

/* ADMIN */

#adminContent[hidden],
#adminLogin[hidden] {
    display: none;
}

#adminContent {
    margin-top: 20px;
}

/* FOOTER */

footer {
    text-align: center;
    color: var(--muted);
    font-size: 11px;
    padding: 25px;
}

/* TOAST NOTIFICATION */

.toast {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #26372a;
    border: 1px solid var(--gold);
    padding: 14px 20px;
    border-radius: 8px;
    display: none;
    z-index: 100;
}

.toast.show {
    display: block;
}

/* MOBILE RESPONSIVENESS */

@media(max-width: 1000px) {
    .stats {
        grid-template-columns: repeat(2, 1fr);
    }

    .trading-layout {
        grid-template-columns: 1fr;
    }
}

@media(max-width: 750px) {
    .sidebar {
        transform: translateX(-100%);
        transition: .3s;
    }

    .sidebar.open {
        transform: translateX(0);
    }

    .main {
        margin-left: 0;
        width: 100%;
        padding: 18px;
    }

    .menu-btn {
        display: block;
    }

    .columns {
        grid-template-columns: 1fr;
    }

    .topbar h2 {
        font-size: 18px;
    }

    .stats {
        gap: 9px;
    }

    .card {
        padding: 16px;
    }
}

@media(max-width: 400px) {
    .demo-label {
        font-size: 9px;
    }

    .stats h2 {
        font-size: 18px;
    }
}
/* =====================================
   HEFTECH HUB - JAVASCRIPT
   FRONT-END DEMONSTRATION ONLY
===================================== */

const $ = selector => document.querySelector(selector);

const storageKey = "heftechHubDemo";

let state = JSON.parse(localStorage.getItem(storageKey)) || {
    balance: 10000,
    trades: [],
    payments: [],
    updates: [],
    messages: [],
    commission: 0,
    referrals: [],
    frozen: false,
    terminated: false,
    admin: false
};

function save() {
    localStorage.setItem(storageKey, JSON.stringify(state));
    updateDashboard();
    renderPayments();
    renderUpdates();
    renderTrades();
    renderMessages();
    renderAdmin();
}

function money(value) {
    return "$" + Number(value).toFixed(2);
}

function escapeHTML(value) {
    return String(value).replace(/[&<>"']/g, c => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
    })[c]);
}

function notify(message) {
    const toast = $("#toast");

    toast.textContent = message;
    toast.classList.add("show");

    setTimeout(() => {
        toast.classList.remove("show");
    }, 2500);
}

function createID() {
    return "HH-" + Math.random()
        .toString(36)
        .substring(2, 8)
        .toUpperCase();
}

/* =====================================
   PAGE NAVIGATION
===================================== */

const pageNames = {
    dashboard: "Dashboard",
    wallet: "Wallet",
    trading: "Trading Area",
    updates: "Updates",
    social: "Social Links",
    affiliate: "Affiliate",
    support: "AI Support",
    messages: "Messages",
    admin: "Admin Panel"
};

function openPage(page) {

    document.querySelectorAll(".page").forEach(section => {
        section.classList.remove("active");
    });

    document.querySelectorAll(".nav-link").forEach(button => {
        button.classList.remove("active");
    });

    const section = document.getElementById(page);

    if (!section) return;

    section.classList.add("active");

    const nav = document.querySelector(
        `[data-page="${page}"]`
    );

    if (nav) nav.classList.add("active");

    $("#pageTitle").textContent = pageNames[page];

    $(".sidebar").classList.remove("open");

    if (page === "trading") {
        setTimeout(startChart, 100);
    }

    if (page === "admin") {
        renderAdmin();
    }
}

document.querySelectorAll("[data-page]").forEach(button => {
    button.addEventListener("click", () => {
        openPage(button.dataset.page);
    });
});

$("#menuBtn").addEventListener("click", () => {
    $(".sidebar").classList.toggle("open");
});

/* =====================================
   DASHBOARD
===================================== */

function updateDashboard() {

    $("#balance").textContent = money(state.balance);

    $("#overviewBalance").textContent =
        money(state.balance);

    $("#walletBalance").textContent =
        money(state.balance);

    $("#tradeCount").textContent =
        state.trades.length;

    $("#pendingCount").textContent =
        state.payments.filter(p => p.status === "Pending").length;

    $("#earnings").textContent =
        money(state.commission);

    $("#affiliateBalance").textContent =
        money(state.commission);

    $("#refVisits").textContent =
        state.referrals.length;

    $("#accountState").textContent =
        "Account status: " +
        (state.terminated ? "Terminated" :
        state.frozen ? "Frozen" : "Active");
}

/* =====================================
   WALLET - DEPOSITS
===================================== */

$("#depositForm").addEventListener("submit", function(e) {

    e.preventDefault();

    if (state.frozen || state.terminated) {
        notify("Your demo account cannot submit requests.");
        return;
    }

    const form = new FormData(this);

    const amount = Number(form.get("amount"));

    if (!Number.isFinite(amount) || amount <= 0) {
        notify("Enter a valid amount.");
        return;
    }

    const payment = {
        id: createID(),
        type: "Deposit",
        amount: amount,
        method: form.get("method"),
        reference: form.get("reference"),
        status: "Pending",
        date: new Date().toISOString()
    };

    state.payments.push(payment);

    this.reset();

    save();

    notify("Deposit request submitted successfully.");
});

/* =====================================
   WALLET - WITHDRAWALS
===================================== */

$("#withdrawForm").addEventListener("submit", function(e) {

    e.preventDefault();

    if (state.frozen || state.terminated) {
        notify("Your demo account cannot withdraw.");
        return;
    }

    const form = new FormData(this);

    const amount = Number(form.get("amount"));

    if (!Number.isFinite(amount) || amount <= 0) {
        notify("Enter a valid withdrawal amount.");
        return;
    }

    if (amount > state.balance) {
        notify("Insufficient demo balance.");
        return;
    }

    const payment = {
        id: createID(),
        type: "Withdrawal",
        amount: amount,
        method: form.get("method"),
        destination: form.get("destination"),
        status: "Pending",
        date: new Date().toISOString()
    };

    state.payments.push(payment);

    this.reset();

    save();

    notify("Withdrawal request submitted.");
});

/* =====================================
   PAYMENT HISTORY
===================================== */

function renderPayments() {

    const rows = state.payments.slice().reverse();

    const html = rows.length ? `
        <div class="table-container">
        <table>
            <tr>
                <th>ID</th>
                <th>Type</th>
                <th>Method</th>
                <th>Amount</th>
                <th>Status</th>
            </tr>

            ${rows.map(p => `
                <tr>
                    <td>${escapeHTML(p.id)}</td>
                    <td>${escapeHTML(p.type)}</td>
                    <td>${escapeHTML(p.method)}</td>
                    <td>${money(p.amount)}</td>
                    <td class="status-${p.status.toLowerCase()}">
                        ${escapeHTML(p.status)}
                    </td>
                </tr>
            `).join("")}
        </table>
        </div>
    ` : "<p>No payment history available.</p>";

    $("#paymentHistory").innerHTML = html;

    renderAdminPayments();
}

/* =====================================
   TRADING AREA
===================================== */

function placeTrade(direction) {

    if (state.frozen || state.terminated) {
        notify("Trading is disabled for this account.");
        return;
    }

    const stake = Number($("#stake").value);

    if (!Number.isFinite(stake) || stake < 1 || stake > 1000) {
        notify("Stake must be between $1 and $1,000.");
        return;
    }

    if (stake > state.balance) {
        notify("Insufficient demo balance.");
        return;
    }

    // This is a simulated result, not a real trade.

    const won = Math.random() > 0.48;

    const payout = won ? stake * 1.8 : 0;

    state.balance -= stake;

    if (won) {
        state.balance += payout;
    }

    state.trades.push({
        id: createID(),
        market: $("#market").value,
        direction: direction,
        stake: stake,
        payout: payout,
        result: won ? "Won (Demo)" : "Lost (Demo)",
        date: new Date().toISOString()
    });

    save();

    notify(
        won
        ? "Congratulations! Demo trade won."
        : "Demo trade lost."
    );
}

$("#riseBtn").addEventListener("click", () => {
    placeTrade("RISE");
});

$("#fallBtn").addEventListener("click", () => {
    placeTrade("FALL");
});

$("#stake").addEventListener("input", function() {

    const stake = Number(this.value) || 0;

    $("#payout").textContent =
        money(stake * 1.8);
});

function renderTrades() {

    const rows = state.trades.slice().reverse();

    $("#tradeHistory").innerHTML = rows.length ? `
        <div class="table-container">
        <table>
            <tr>
                <th>Market</th>
                <th>Direction</th>
                <th>Stake</th>
                <th>Result</th>
            </tr>

            ${rows.map(t => `
                <tr>
                    <td>${escapeHTML(t.market)}</td>
                    <td>${escapeHTML(t.direction)}</td>
                    <td>${money(t.stake)}</td>
                    <td>${escapeHTML(t.result)}</td>
                </tr>
            `).join("")}
        </table>
        </div>
    ` : "<p>No trades available.</p>";
}

/* =====================================
   CANDLESTICK CHART
===================================== */

let chart = null;
let candleSeries = null;
let chartTimer = null;
let currentPrice = 1000;

function startChart() {

    const container = $("#chart");

    if (!container || !window.LightweightCharts) {
        container.textContent =
            "Chart library unavailable. Check your internet connection.";
        return;
    }

    if (chart) return;

    chart = LightweightCharts.createChart(container, {
        width: container.clientWidth,
        height: 350,

        layout: {
            background: { color: "#172019" },
            textColor: "#d0d8d0"
        },

        grid: {
            vertLines: { color: "#304034" },
            horzLines: { color: "#304034" }
        },

        timeScale: {
            timeVisible: true
        }
    });

    candleSeries = chart.addCandlestickSeries({
        upColor: "#24a967",
        downColor: "#d94b4b",
        borderUpColor: "#24a967",
        borderDownColor: "#d94b4b",
        wickUpColor: "#24a967",
        wickDownColor: "#d94b4b"
    });

    const data = [];

    let price = 1000;

    const now = Math.floor(Date.now() / 1000);

    for (let i = 40; i > 0; i--) {

        const open = price;

        const close =
            open + (Math.random() - 0.5) * 8;

        data.push({
            time: now - i * 60,
            open: open,
            high: Math.max(open, close) + 2,
            low: Math.min(open, close) - 2,
            close: close
        });

        price = close;
    }

    candleSeries.setData(data);

    chart.timeScale().fitContent();

    chartTimer = setInterval(() => {

        const open = currentPrice;

        const close =
            open + (Math.random() - 0.5) * 4;

        currentPrice = close;

        candleSeries.update({
            time: Math.floor(Date.now() / 60000) * 60,
            open: open,
            high: Math.max(open, close) + 1,
            low: Math.min(open, close) - 1,
            close: close
        });

    }, 4000);

    new ResizeObserver(() => {
        if (chart) {
            chart.applyOptions({
                width: container.clientWidth
            });
        }
    }).observe(container);
}

/* =====================================
   ADMIN LOGIN
===================================== */

$("#adminLoginForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const form = new FormData(this);

    const username = form.get("username");
    const password = form.get("password");

    // DEMO CREDENTIALS ONLY.
    // Production authentication belongs on the server.

    if (
        username === "admin" &&
        password === "HubAdmin!2026"
    ) {

        state.admin = true;
        save();

        $("#adminLogin").hidden = true;
        $("#adminContent").hidden = false;

        notify("Administrator login successful.");

    } else {

        notify("Incorrect administrator credentials.");
    }
});

function renderAdmin() {

    $("#adminLogin").hidden = !!state.admin;
    $("#adminContent").hidden = !state.admin;

    if (state.admin) {
        renderAdminPayments();
        renderAdminMessages();
    }
}

$("#adminLogout").addEventListener("click", function() {

    state.admin = false;

    save();

    notify("Admin panel locked.");
});

/* =====================================
   ADMIN PAYMENT APPROVAL
===================================== */

function renderAdminPayments() {

    const pending = state.payments;

    $("#adminPaymentList").innerHTML = pending.length ? `
        <div class="table-container">
        <table>
            <tr>
                <th>ID</th>
                <th>Type</th>
                <th>Method</th>
                <th>Amount</th>
                <th>Status</th>
                <th>Actions</th>
            </tr>

            ${pending.map(p => `
                <tr>
                    <td>${escapeHTML(p.id)}</td>
                    <td>${escapeHTML(p.type)}</td>
                    <td>${escapeHTML(p.method)}</td>
                    <td>${money(p.amount)}</td>
                    <td>${escapeHTML(p.status)}</td>
                    <td>
                        ${p.status === "Pending" ? `
                            <button class="table-action"
                                data-payment="${p.id}"
                                data-status="Approved">
                                Approve
                            </button>

                            <button class="table-action"
                                data-payment="${p.id}"
                                data-status="Rejected">
                                Reject
                            </button>

                            <button class="table-action"
                                data-payment="${p.id}"
                                data-status="On hold">
                                Hold
                            </button>
                        ` : "Completed"}
                    </td>
                </tr>
            `).join("")}
        </table>
        </div>
    ` : "<p>No payment requests available.</p>";

    document.querySelectorAll("[data-payment]").forEach(button => {

        button.addEventListener("click", () => {

            changePaymentStatus(
                button.dataset.payment,
                button.dataset.status
            );

        });

    });
}

function changePaymentStatus(id, status) {

    const payment = state.payments.find(p => p.id === id);

    if (!payment || payment.status !== "Pending") return;

    if (status === "Approved") {

        if (payment.type === "Deposit") {

            state.balance += payment.amount;

        } else if (payment.type === "Withdrawal") {

            if (payment.amount > state.balance) {
                notify("Insufficient demo balance to approve.");
                return;
            }

            state.balance -= payment.amount;
        }
    }

    payment.status = status;

    save();

    notify("Payment status updated.");
}

/* =====================================
   ADMIN ACCOUNT CONTROLS
===================================== */

$("#freezeBtn").addEventListener("click", function() {

    state.frozen = !state.frozen;

    save();

    notify(
        state.frozen
        ? "Demo account frozen."
        : "Demo account unfrozen."
    );

    this.textContent = state.frozen
        ? "Unfreeze Account"
        : "Freeze / Unfreeze Account";
});

$("#warnBtn").addEventListener("click", function() {

    state.updates.push({
        title: "Account Warning",
        body: "The administrator has issued an account warning.",
        date: new Date().toISOString()
    });

    save();

    notify("User warning published.");
});

$("#terminateBtn").addEventListener("click", function() {

    if (!confirm("Terminate this demo account?")) return;

    state.terminated = true;

    save();

    notify("Demo account marked as terminated.");
});

/* =====================================
   ADMIN ANNOUNCEMENTS
===================================== */

$("#announcementForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const form = new FormData(this);

    state.updates.push({
        title: form.get("title"),
        body: form.get("body"),
        date: new Date().toISOString()
    });

    this.reset();

    save();

    notify("Announcement published successfully.");
});

function renderUpdates() {

    const html = state.updates.length
        ? state.updates.slice().reverse().map(update => `
            <div class="card">
                <h3>${escapeHTML(update.title)}</h3>
                <p>${escapeHTML(update.body)}</p>
                <small>${new Date(update.date).toLocaleString()}</small>
            </div>
        `).join("")
        : "<p>No announcements yet.</p>";

    $("#updatesFeed").innerHTML = html;
    $("#dashboardUpdates").innerHTML = html;
}

/* =====================================
   AFFILIATE PROGRAMME
===================================== */

const referralCode = "HH-DEMO-001";

$("#refLink").value =
    location.origin + location.pathname +
    "?ref=" + referralCode;

$("#copyRef").addEventListener("click", async function() {

    try {

        await navigator.clipboard.writeText(
            $("#refLink").value
        );

        notify("Referral link copied.");

    } catch {

        $("#refLink").select();

        notify("Copy the selected referral link.");
    }
});

// Track demo visits from referral links.
// This does not prove a real registration or deposit.

const params = new URLSearchParams(location.search);

if (
    params.has("ref") &&
    params.get("ref") === referralCode &&
    !sessionStorage.getItem("refVisitRecorded")
) {
    state.referrals.push({
        date: new Date().toISOString()
    });

    sessionStorage.setItem("refVisitRecorded", "yes");

    save();
}

/* =====================================
   AI SUPPORT - DEMO RESPONSES
===================================== */

function getAIResponse(question) {

    const q = question.toLowerCase();

    if (q.includes("deposit")) {

        return "To deposit, open Wallet, select your preferred payment method, enter the amount and transaction reference, then submit your request. The admin will review it.";

    }

    if (q.includes("withdraw")) {

        return "Open Wallet and complete the withdrawal request. Your request will appear as pending until reviewed by the administrator.";

    }

    if (q.includes("trade")) {

        return "Open Trading Area, choose your market, enter your stake and select Rise or Fall. Remember that this version uses simulated trading results.";

    }

    if (q.includes("affiliate") || q.includes("referral")) {

        return "Go to Affiliate and copy your referral link. The example programme uses a 10% commission on eligible verified deposits, subject to its terms and fraud checks.";

    }

    if (q.includes("password") || q.includes("account")) {

        return "For account issues, send a message to Heftech Team using the Messages section. Never share your password or verification codes.";

    }

    return "Thank you for contacting Heftech Hub. I can assist with deposits, withdrawals, trading and referrals. For more complicated problems, please message Heftech Team.";
}

$("#aiForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const question = $("#aiInput").value.trim();

    if (!question) return;

    const chat = $("#aiMessages");

    chat.insertAdjacentHTML(
        "beforeend",
        `<p class="user-message">${escapeHTML(question)}</p>`
    );

    $("#aiInput").value = "";

    setTimeout(() => {

        const answer = getAIResponse(question);

        chat.insertAdjacentHTML(
            "beforeend",
            `<p class="bot">${escapeHTML(answer)}</p>`
        );

        chat.scrollTop = chat.scrollHeight;

    }, 400);
});

/* =====================================
   USER MESSAGES
===================================== */

$("#messageForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const form = new FormData(this);

    state.messages.push({

        id: createID(),

        subject: form.get("subject"),

        category: form.get("category"),

        message: form.get("message"),

        reply: "",

        status: "Open",

        date: new Date().toISOString()

    });

    this.reset();

    save();

    notify("Message sent to Heftech Team.");
});

function renderMessages() {

    const html = state.messages.length
        ? state.messages.slice().reverse().map(m => `
            <div class="card">
                <h3>${escapeHTML(m.subject)}</h3>
                <p>${escapeHTML(m.message)}</p>
                <small>Ticket: ${escapeHTML(m.id)}</small>
                <p>Status: ${escapeHTML(m.status)}</p>
                ${m.reply
                    ? `<p>Team response: ${escapeHTML(m.reply)}</p>`
                    : ""}
            </div>
        `).join("")
        : "<p>No support messages yet.</p>";

    $("#userMessages").innerHTML = html;

    renderAdminMessages();
}

/* =====================================
   ADMIN SUPPORT INBOX
===================================== */

function renderAdminMessages() {

    const container = $("#adminMessageList");

    if (!container) return;

    container.innerHTML = state.messages.length
        ? state.messages.map(m => `
            <div class="card">
                <h3>${escapeHTML(m.subject)}</h3>
                <p>${escapeHTML(m.message)}</p>
                <small>
                    Ticket: ${escapeHTML(m.id)}
                    | ${escapeHTML(m.status)}
                </small>
            </div>
        `).join("")
        : "<p>No support messages.</p>";
}

/* =====================================
   ADMIN REPLIES
===================================== */

$("#replyForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const form = new FormData(this);

    const ticket = state.messages.find(m =>
        m.id.toLowerCase() ===
        String(form.get("ticketId")).toLowerCase()
    );

    if (!ticket) {
        notify("Ticket not found.");
        return;
    }

    ticket.reply = form.get("reply");

    ticket.status = "Replied";

    this.reset();

    save();

    notify("Reply sent successfully.");
});

/* =====================================
   SIGN OUT
===================================== */

$("#logoutBtn").addEventListener("click", function() {

    state.admin = false;

    save();

    openPage("dashboard");

    notify("Demo session signed out.");
});

/* =====================================
   START WEBSITE
===================================== */

updateDashboard();

renderPayments();

renderUpdates();

renderTrades();

renderMessages();

renderAdmin();

$("#payout").textContent = money(
    Number($("#stake").value) * 1.8
);


