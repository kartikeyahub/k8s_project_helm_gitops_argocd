## **1. Replace&#x20;**`frontend/fdata/index.html`

Open the file:

```
notepad frontend/fdata/index.html
```

Replace its complete contents with:

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#0b0d12">
    <meta name="description" content="KartikeyaSoft Micro_App microservices management dashboard">
    <title>KartikeyaSoft | Micro_App Platform</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>

<header class="topbar">
    <a href="/" class="brand">
        <span class="brand-logo">KS</span>
        <span class="brand-copy">
            <strong>KartikeyaSoft</strong>
            <small>MICRO_APP PLATFORM</small>
        </span>
    </a>

    <div class="topbar-right">
        <span class="environment"><span class="live-dot"></span> DEV ENVIRONMENT</span>
        <span class="topbar-label">KUBERNETES · GITOPS</span>
    </div>
</header>

<main class="container">

    <section class="hero">
        <div class="hero-content">
            <span class="eyebrow">MICROSERVICES DEVELOPMENT CONSOLE</span>
            <h1>One platform.<br><span>Three powerful services.</span></h1>
            <p>
                A unified workspace to manage authentication, user profiles
                and inventory through your microservices architecture.
            </p>

            <div class="hero-actions">
                <a href="#workspace" class="button button-primary">Explore workspace</a>
                <button type="button" class="button button-outline"
                        onclick="checkServices()">Check services</button>
            </div>

            <div class="hero-tags">
                <span>JAVA 17</span>
                <span>SPRING BOOT</span>
                <span>NGINX</span>
                <span>POSTGRESQL</span>
            </div>
        </div>

        <aside class="hero-status">
            <div class="status-heading">
                <span class="eyebrow">DEPLOYMENT OVERVIEW</span>
                <span class="live-indicator"><span class="live-dot"></span> LIVE</span>
            </div>

            <div class="status-number" id="healthyCount">Checking...</div>
            <div class="status-description" id="healthSummary">
                Checking microservice connectivity
            </div>

            <div class="status-divider"></div>

            <div class="deployment-info">
                <div><span>Platform</span><strong>Micro_App</strong></div>
                <div><span>Deployment</span><strong>Argo CD GitOps</strong></div>
                <div><span>Registry</span><strong>Azure Container Registry</strong></div>
            </div>

            <div class="gitops-footer">
                <span class="gold-dot"></span>
                Continuous delivery enabled
            </div>
        </aside>
    </section>

    <section class="health-section" id="services">
        <div class="section-heading">
            <div>
                <span class="eyebrow">PLATFORM STATUS</span>
                <h2>Services at a glance</h2>
                <p>Live connectivity checks through the NGINX gateway.</p>
            </div>
            <button type="button" class="button button-outline refresh-button"
                    onclick="checkServices()">↻ Refresh health</button>
        </div>

        <div class="health-grid">

            <article class="health-card">
                <div class="health-icon auth-icon">A</div>
                <div class="health-details">
                    <h3>Auth Service</h3>
                    <span class="service-description">Authentication & access</span>
                    <span id="authStatus" class="status-badge checking">Checking</span>
                    <p id="authHealthText">Waiting for health check...</p>
                </div>
            </article>

            <article class="health-card">
                <div class="health-icon user-icon">U</div>
                <div class="health-details">
                    <h3>User Service</h3>
                    <span class="service-description">User profile management</span>
                    <span id="userStatus" class="status-badge checking">Checking</span>
                    <p id="userHealthText">Waiting for health check...</p>
                </div>
            </article>

            <article class="health-card">
                <div class="health-icon item-icon">I</div>
                <div class="health-details">
                    <h3>Item Service</h3>
                    <span class="service-description">Inventory management</span>
                    <span id="itemStatus" class="status-badge checking">Checking</span>
                    <p id="itemHealthText">Waiting for health check...</p>
                </div>
            </article>

        </div>
    </section>

    <section class="workspace-section" id="workspace">
        <div class="section-heading">
            <div>
                <span class="eyebrow">APPLICATION WORKSPACE</span>
                <h2>Manage your microservices</h2>
                <p>Use the connected APIs to perform application operations.</p>
            </div>
            <span class="workspace-tag">DEVELOPMENT LAB</span>
        </div>

        <div class="workspace-grid">

            <!-- AUTH SERVICE -->
            <section class="workspace-card auth-card" id="auth-panel">
                <div class="card-header">
                    <div class="service-title">
                        <span class="card-icon auth-icon">A</span>
                        <div>
                            <span class="eyebrow">SERVICE 01</span>
                            <h2>Authentication</h2>
                        </div>
                    </div>
                    <span class="api-label">POST /auth</span>
                </div>

                <p class="card-description">
                    Register a new account or log in to your application.
                </p>

                <div class="form-grid">
                    <div class="field">
                        <label for="username">Username</label>
                        <input id="username" type="text" placeholder="Enter username"
                               autocomplete="username">
                    </div>

                    <div class="field">
                        <label for="email">Email address</label>
                        <input id="email" type="email" placeholder="Enter email"
                               autocomplete="email">
                    </div>

                    <div class="field full-width">
                        <label for="password">Password</label>
                        <input id="password" type="password" placeholder="Enter password"
                               autocomplete="current-password">
                    </div>
                </div>

                <div class="button-row">
                    <button type="button" class="button button-primary"
                            onclick="register()">Create account</button>
                    <button type="button" class="button button-outline"
                            onclick="login()">Login</button>
                </div>

                <div class="result-heading">AUTH RESPONSE <span>API OUTPUT</span></div>
                <pre id="authResult" class="output" aria-live="polite">Waiting for request...</pre>
            </section>

            <!-- USER SERVICE -->
            <section class="workspace-card user-card" id="user-panel">
                <div class="card-header">
                    <div class="service-title">
                        <span class="card-icon user-icon">U</span>
                        <div>
                            <span class="eyebrow">SERVICE 02</span>
                            <h2>User Profile</h2>
                        </div>
                    </div>
                    <span class="api-label">/users</span>
                </div>

                <p class="card-description">
                    Create a user profile and retrieve saved profiles.
                </p>

                <div class="form-grid">
                    <div class="field full-width">
                        <label for="userId">Auth User ID</label>
                        <input id="userId" type="number" placeholder="Enter authenticated user ID">
                    </div>

                    <div class="field">
                        <label for="firstName">First name</label>
                        <input id="firstName" type="text" placeholder="First name">
                    </div>

                    <div class="field">
                        <label for="lastName">Last name</label>
                        <input id="lastName" type="text" placeholder="Last name">
                    </div>

                    <div class="field">
                        <label for="phone">Phone</label>
                        <input id="phone" type="text" placeholder="Phone number">
                    </div>

                    <div class="field">
                        <label for="address">Address</label>
                        <input id="address" type="text" placeholder="Address">
                    </div>
                </div>

                <div class="button-row">
                    <button type="button" class="button button-primary"
                            onclick="createUser()">Create profile</button>
                    <button type="button" class="button button-outline"
                            onclick="loadUsers()">List users</button>
                </div>

                <div class="result-heading">USER RESPONSE <span>API OUTPUT</span></div>
                <pre id="userResult" class="output" aria-live="polite">Waiting for request...</pre>
            </section>

            <!-- ITEM SERVICE -->
            <section class="workspace-card item-card" id="item-panel">
                <div class="card-header">
                    <div class="service-title">
                        <span class="card-icon item-icon">I</span>
                        <div>
                            <span class="eyebrow">SERVICE 03</span>
                            <h2>Inventory & Items</h2>
                        </div>
                    </div>
                    <span class="api-label">/items</span>
                </div>

                <p class="card-description">
                    Add products to inventory and retrieve the item catalogue.
                </p>

                <div class="form-grid">
                    <div class="field full-width">
                        <label for="itemName">Item name</label>
                        <input id="itemName" type="text" placeholder="Enter item name">
                    </div>

                    <div class="field full-width">
                        <label for="itemDescription">Description</label>
                        <input id="itemDescription" type="text" placeholder="Item description">
                    </div>

                    <div class="field">
                        <label for="itemPrice">Price</label>
                        <input id="itemPrice" type="number" step="0.01" placeholder="Price">
                    </div>

                    <div class="field">
                        <label for="itemQuantity">Quantity</label>
                        <input id="itemQuantity" type="number" placeholder="Quantity">
                    </div>
                </div>

                <div class="button-row">
                    <button type="button" class="button button-primary"
                            onclick="createItem()">Add item</button>
                    <button type="button" class="button button-outline"
                            onclick="loadItems()">List items</button>
                </div>

                <div class="result-heading">ITEM RESPONSE <span>API OUTPUT</span></div>
                <pre id="itemResult" class="output" aria-live="polite">Waiting for request...</pre>
            </section>

        </div>
    </section>

    <footer class="footer">
        <div>
            <strong>KartikeyaSoft</strong>
            <span>Micro_App Development Platform</span>
        </div>
        <div class="footer-right">
            <span class="live-dot"></span>
            Powered by NGINX · Kubernetes · Azure DevOps · Argo CD
        </div>
    </footer>

</main>

<script src="/js/app.js"></script>
</body>
</html>

```

## **2. Replace&#x20;**`frontend/fdata/css/style.css`

Open:

```
notepad frontend/fdata/css/style.css
```

Replace the complete stylesheet with:

```

:root {
    --bg: #0b0d12;
    --bg-soft: #11141b;
    --card: #151820;
    --card-hover: #1a1e28;
    --gold: #c8a45d;
    --gold-light: #e5ca91;
    --gold-dark: #806331;
    --text: #f4f1e9;
    --muted: #9a9ca6;
    --border: #2b2e38;
    --success: #42c78a;
    --danger: #ef7070;
    --radius: 16px;
}

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 90px;
}

body {
    font-family: Inter, "Segoe UI", Arial, sans-serif;
    background:
        radial-gradient(ellipse at 10% 0%, rgba(200,164,93,.12), transparent 36%),
        radial-gradient(ellipse at 95% 30%, rgba(105,83,43,.10), transparent 35%),
        var(--bg);
    color: var(--text);
    margin: 0;
    min-height: 100vh;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    opacity: .14;
    z-index: -1;
    background-image:
        linear-gradient(rgba(255,255,255,.035) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,.035) 1px, transparent 1px);
    background-size: 42px 42px;
}

button,
input {
    font: inherit;
}

button,
a {
    -webkit-tap-highlight-color: transparent;
}

a {
    color: inherit;
    text-decoration: none;
}

/* TOP NAVIGATION */

.topbar {
    min-height: 76px;
    padding: 12px max(28px, calc((100% - 1180px) / 2));
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid rgba(200,164,93,.18);
    background: rgba(11,13,18,.88);
    backdrop-filter: blur(18px);
    position: sticky;
    top: 0;
    z-index: 10;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}

.brand-logo {
    width: 43px;
    height: 43px;
    display: grid;
    place-items: center;
    border-radius: 12px;
    background: linear-gradient(145deg, var(--gold-light), var(--gold-dark));
    color: #111218;
    font-size: 17px;
    font-weight: 900;
    letter-spacing: -1px;
    box-shadow: 0 5px 24px rgba(200,164,93,.20);
}

.brand-copy {
    display: flex;
    flex-direction: column;
    gap: 3px;
}

.brand-copy strong {
    color: var(--text);
    font-size: 17px;
    letter-spacing: .2px;
}

.brand-copy small {
    color: var(--gold);
    font-size: 9px;
    font-weight: 800;
    letter-spacing: 1.8px;
}

.topbar-right {
    display: flex;
    align-items: center;
    gap: 20px;
}

.environment,
.live-indicator {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
    border: 1px solid rgba(66,199,138,.27);
    border-radius: 30px;
    color: #8ee1b8;
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 1px;
}

.live-dot {
    width: 7px;
    height: 7px;
    display: inline-block;
    border-radius: 50%;
    background: var(--success);
    box-shadow: 0 0 10px rgba(66,199,138,.8);
}

.topbar-label {
    color: var(--muted);
    font-size: 10px;
    letter-spacing: 1.1px;
}

/* LAYOUT */

.container {
    width: min(1180px, calc(100% - 40px));
    margin: 42px auto 55px;
}

.eyebrow {
    color: var(--gold);
    display: block;
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 1.9px;
}

/* HERO */

.hero {
    position: relative;
    isolation: isolate;
    overflow: hidden;
    display: grid;
    grid-template-columns: minmax(0, 1.6fr) minmax(270px, .8fr);
    gap: 32px;
    padding: 42px;
    border: 1px solid rgba(200,164,93,.32);
    border-radius: 23px;
    background:
        radial-gradient(ellipse at 15% 0%, rgba(200,164,93,.15), transparent 50%),
        linear-gradient(125deg, #171a22, #101218 70%);
    box-shadow: 0 22px 70px rgba(0,0,0,.25);
}

.hero::after {
    content: "KS";
    position: absolute;
    z-index: -1;
    right: 29%;
    top: -100px;
    color: rgba(200,164,93,.035);
    font-size: 300px;
    font-weight: 900;
    letter-spacing: -25px;
}

.hero-content {
    max-width: 680px;
}

.hero h1 {
    margin: 16px 0;
    color: var(--text);
    font-size: clamp(34px, 5vw, 57px);
    line-height: 1.11;
    letter-spacing: -2px;
}

.hero h1 span {
    color: var(--gold-light);
}

.hero-content > p {
    max-width: 570px;
    color: var(--muted);
    font-size: 15px;
    line-height: 1.8;
}

.hero-actions,
.button-row {
    display: flex;
    gap: 11px;
    flex-wrap: wrap;
    margin-top: 23px;
}

.button {
    min-height: 42px;
    border-radius: 9px;
    padding: 11px 17px;
    cursor: pointer;
    font-size: 12px;
    font-weight: 750;
    transition: .22s ease;
}

.button-primary {
    background: linear-gradient(130deg, var(--gold-light), var(--gold));
    border: 1px solid var(--gold);
    color: #17130c;
    box-shadow: 0 6px 20px rgba(200,164,93,.14);
}

.button-primary:hover {
    background: #f0d7a2;
    transform: translateY(-2px);
    box-shadow: 0 9px 25px rgba(200,164,93,.23);
}

.button-outline {
    color: var(--gold-light);
    background: rgba(200,164,93,.04);
    border: 1px solid rgba(200,164,93,.5);
}

.button-outline:hover {
    background: rgba(200,164,93,.13);
    border-color: var(--gold-light);
    transform: translateY(-2px);
}

.button:focus-visible,
input:focus-visible,
a:focus-visible {
    outline: 2px solid var(--gold-light);
    outline-offset: 3px;
}

.hero-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 29px;
}

.hero-tags span {
    border: 1px solid #353844;
    color: #aeb0b8;
    border-radius: 30px;
    padding: 7px 10px;
    font-size: 9px;
    font-weight: 800;
    letter-spacing: .7px;
}

/* HERO STATUS PANEL */

.hero-status {
    align-self: stretch;
    padding: 23px;
    border-radius: 16px;
    border: 1px solid #3a3327;
    background: rgba(10,12,17,.72);
}

.status-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
}

.live-indicator {
    padding: 5px 9px;
    font-size: 9px;
}

.status-number {
    color: var(--gold-light);
    font-size: 43px;
    font-weight: 850;
    letter-spacing: -2px;
    margin-top: 22px;
}

.status-description {
    color: var(--muted);
    font-size: 12px;
    margin-top: 3px;
}

.status-divider {
    border-top: 1px solid #31313a;
    margin: 22px 0 16px;
}

.deployment-info {
    display: grid;
    gap: 13px;
}

.deployment-info div {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    font-size: 11px;
}

.deployment-info span {
    color: var(--muted);
}

.deployment-info strong {
    color: var(--text);
    text-align: right;
    font-size: 10px;
}

.gitops-footer {
    display: flex;
    align-items: center;
    gap: 9px;
    margin-top: 22px;
    color: var(--gold-light);
    font-size: 10px;
    font-weight: 700;
}

.gold-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--gold);
}

/* SECTION HEADINGS */

.health-section,
.workspace-section {
    margin-top: 48px;
}

.section-heading {
    display: flex;
    justify-content: space-between;
    align-items: end;
    gap: 20px;
    margin-bottom: 19px;
}

.section-heading h2 {
    font-size: 23px;
    letter-spacing: -.5px;
    margin: 7px 0 5px;
}

.section-heading p {
    color: var(--muted);
    font-size: 12px;
    margin: 0;
}

.refresh-button {
    white-space: nowrap;
}

.workspace-tag {
    color: var(--gold-light);
    border: 1px solid rgba(200,164,93,.3);
    border-radius: 30px;
    padding: 9px 13px;
    font-size: 9px;
    font-weight: 800;
    letter-spacing: 1px;
    white-space: nowrap;
}

/* SERVICE HEALTH CARDS */

.health-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 15px;
}

.health-card {
    display: flex;
    align-items: flex-start;
    gap: 15px;
    min-width: 0;
    padding: 19px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: linear-gradient(145deg, #171a22, #11141a);
    transition: .25s ease;
}

.health-card:hover {
    border-color: rgba(200,164,93,.48);
    transform: translateY(-3px);
}

.health-icon,
.card-icon {
    flex-shrink: 0;
    display: grid;
    place-items: center;
    border-radius: 12px;
    font-weight: 900;
}

.health-icon {
    width: 43px;
    height: 43px;
    font-size: 17px;
}

.auth-icon {
    color: #e6c98d;
    background: rgba(200,164,93,.15);
}

.user-icon {
    color: #91c4f4;
    background: rgba(69,142,207,.15);
}

.item-icon {
    color: #c2a7f8;
    background: rgba(148,111,216,.16);
}

.health-details {
    display: grid;
    gap: 5px;
    min-width: 0;
}

.health-details h3 {
    margin: 1px 0 0;
    font-size: 14px;
}

.service-description {
    color: var(--muted);
    font-size: 10px;
}

.status-badge {
    width: fit-content;
    padding: 4px 8px;
    border-radius: 20px;
    font-size: 9px;
    font-weight: 800;
    letter-spacing: .4px;
}

.status-badge.online {
    color: #71dfaa;
    background: rgba(66,199,138,.13);
}

.status-badge.offline {
    color: #ff8b8b;
    background: rgba(239,112,112,.13);
}

.status-badge.checking {
    color: var(--gold-light);
    background: rgba(200,164,93,.12);
}

.health-details p {
    margin: 1px 0 0;
    font-size: 10px;
    color: var(--muted);
    overflow-wrap: anywhere;
}

/* WORKSPACE */

.workspace-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 17px;
}

.workspace-card {
    min-width: 0;
    padding: 23px;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    background: linear-gradient(155deg, #181b23, #11141a);
    box-shadow: 0 12px 35px rgba(0,0,0,.15);
    transition: border-color .25s ease;
}

.workspace-card:hover {
    border-color: #51432d;
}

.item-card {
    grid-column: 1 / -1;
}

.card-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
}

.service-title {
    display: flex;
    align-items: center;
    gap: 13px;
}

.card-icon {
    width: 47px;
    height: 47px;
    font-size: 18px;
}

.service-title h2 {
    margin: 4px 0 0;
    font-size: 18px;
}

.api-label {
    color: var(--gold-light);
    border: 1px solid #4c402c;
    border-radius: 6px;
    background: rgba(200,164,93,.07);
    font-size: 9px;
    font-weight: 750;
    padding: 7px 9px;
    white-space: nowrap;
}

.card-description {
    color: var(--muted);
    font-size: 12px;
    line-height: 1.6;
    margin: 15px 0 20px;
}

/* FORMS */

.form-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 14px;
}

.field {
    display: grid;
    gap: 7px;
    min-width: 0;
}

.full-width {
    grid-column: 1 / -1;
}

.field label {
    color: #c2c3ca;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: .2px;
}

input {
    width: 100%;
    min-width: 0;
    height: 43px;
    padding: 10px 12px;
    color: var(--text);
    background: #0e1016;
    border: 1px solid #30333e;
    border-radius: 8px;
    font-size: 12px;
    transition: .2s ease;
}

input::placeholder {
    color: #656873;
}

input:focus {
    outline: none;
    border-color: var(--gold);
    box-shadow: 0 0 0 3px rgba(200,164,93,.09);
    background: #12151d;
}

.button-row {
    margin: 19px 0 22px;
}

.button-row .button {
    flex: 0 0 auto;
}

/* API OUTPUT */

.result-heading {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    color: var(--gold-light);
    font-size: 9px;
    font-weight: 850;
    letter-spacing: 1px;
    margin-bottom: 8px;
}

.result-heading span {
    color: #696b75;
    font-size: 8px;
}

.output {
    margin: 0;
    min-height: 64px;
    max-height: 230px;
    overflow: auto;
    padding: 14px;
    color: #d0d1d6;
    background: #0b0d12;
    border: 1px solid #282b35;
    border-radius: 9px;
    font-family: "Cascadia Code", Consolas, monospace;
    font-size: 11px;
    line-height: 1.65;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.output.error {
    border-color: rgba(239,112,112,.4);
    color: #ff9e9e;
}

.output.success {
    border-color: rgba(66,199,138,.25);
}

/* FOOTER */

.footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 18px;
    padding: 25px 3px 0;
    margin-top: 45px;
    border-top: 1px solid #292c35;
}

.footer > div:first-child {
    display: grid;
    gap: 4px;
}

.footer strong {
    color: var(--gold-light);
    font-size: 12px;
}

.footer span {
    color: var(--muted);
    font-size: 10px;
}

.footer-right {
    display: flex;
    align-items: center;
    gap: 9px;
    color: var(--muted);
    text-align: right;
}

/* RESPONSIVE */

@media (max-width: 850px) {
    .hero {
        grid-template-columns: 1fr;
    }

    .hero-status {
        max-width: 100%;
    }

    .health-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 620px) {
    .topbar {
        padding: 12px 18px;
    }

    .topbar-label {
        display: none;
    }

    .environment {
        font-size: 8px;
        padding: 7px 9px;
    }

    .container {
        width: calc(100% - 26px);
        margin-top: 23px;
    }

    .hero {
        padding: 24px 20px;
        border-radius: 16px;
    }

    .hero h1 {
        font-size: 38px;
    }

    .hero-content > p {
        font-size: 13px;
    }

    .health-grid,
    .workspace-grid {
        grid-template-columns: 1fr;
    }

    .item-card {
        grid-column: auto;
    }

    .section-heading {
        align-items: flex-start;
        flex-direction: column;
    }

    .workspace-card {
        padding: 18px;
    }

    .footer {
        align-items: flex-start;
        flex-direction: column;
    }

    .footer-right {
        text-align: left;
    }
}

@media (max-width: 380px) {
    .form-grid {
        grid-template-columns: 1fr;
    }

    .full-width {
        grid-column: auto;
    }

    .button-row .button {
        flex: 1;
    }
}

```

## **3. Replace&#x20;**`frontend/fdata/js/app.js`

Open:

```
notepad frontend/fdata/js/app.js
```

Replace the complete JavaScript with:

```

/*
 * KartikeyaSoft Micro_App
 * Frontend API integration
 * Auth, User and Item services through NGINX
 */

const API = {
    authHealth: "/api/auth/health",
    userHealth: "/api/users/health",
    itemHealth: "/api/items/health"
};

const byId = (id) => document.getElementById(id);
const val = (id) => byId(id).value;

function displayData(data) {
    return typeof data === "string"
        ? data
        : JSON.stringify(data, null, 2);
}

function showResult(id, data, isError = false) {
    const element = byId(id);

    element.textContent = displayData(data);
    element.classList.toggle("error", isError);
    element.classList.toggle("success", !isError);
}

/*
 * Shared API request function
 */
async function req(url, options = {}) {
    const response = await fetch(url, {
        cache: "no-store",
        ...options
    });

    const responseText = await response.text();

    let data = responseText;

    try {
        data = responseText ? JSON.parse(responseText) : "";
    } catch {
        // Keep plain-text responses as strings.
    }

    if (!response.ok) {
        const message = typeof data === "string"
            ? data
            : JSON.stringify(data);

        throw new Error(message || `HTTP ${response.status}`);
    }

    return data;
}

/*
 * Authentication Service
 */
async function register() {
    try {
        const payload = {
            username: val("username"),
            email: val("email"),
            password: val("password")
        };

        const data = await req("/api/auth/register", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify(payload)
        });

        showResult("authResult", data);

    } catch (error) {
        showResult("authResult", error.message, true);
    }
}

async function login() {
    try {
        const payload = {
            username: val("username"),
            password: val("password")
        };

        const data = await req("/api/auth/login", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify(payload)
        });

        if (data && typeof data === "object" && data.userId) {
            byId("userId").value = data.userId;
        }

        showResult("authResult", data);

    } catch (error) {
        showResult("authResult", error.message, true);
    }
}

/*
 * User Service
 */
async function createUser() {
    try {
        const payload = {
            userId: Number(val("userId")),
            firstName: val("firstName"),
            lastName: val("lastName"),
            phone: val("phone"),
            address: val("address")
        };

        const data = await req("/api/users", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify(payload)
        });

        showResult("userResult", data);

    } catch (error) {
        showResult("userResult", error.message, true);
    }
}

async function loadUsers() {
    try {
        const data = await req("/api/users");
        showResult("userResult", data);

    } catch (error) {
        showResult("userResult", error.message, true);
    }
}

/*
 * Item Service
 */
async function createItem() {
    try {
        const payload = {
            name: val("itemName"),
            description: val("itemDescription"),
            price: Number(val("itemPrice")),
            quantity: Number(val("itemQuantity"))
        };

        const data = await req("/api/items", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify(payload)
        });

        showResult("itemResult", data);

    } catch (error) {
        showResult("itemResult", error.message, true);
    }
}

async function loadItems() {
    try {
        const data = await req("/api/items");
        showResult("itemResult", data);

    } catch (error) {
        showResult("itemResult", error.message, true);
    }
}

/*
 * Microservice health monitoring
 */
async function checkOneService(url, statusId, textId) {
    const badge = byId(statusId);
    const message = byId(textId);

    badge.className = "status-badge checking";
    badge.textContent = "Checking";
    message.textContent = "Checking service connectivity...";

    try {
        const response = await fetch(url, {
            method: "GET",
            cache: "no-store"
        });

        const responseText = await response.text();

        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }

        badge.className = "status-badge online";
        badge.textContent = "● ONLINE";
        message.textContent = responseText || "Service is responding";

        return true;

    } catch (error) {
        badge.className = "status-badge offline";
        badge.textContent = "● OFFLINE";
        message.textContent = error.message;

        return false;
    }
}

async function checkServices() {
    const summary = byId("healthSummary");
    const count = byId("healthyCount");

    summary.textContent = "Checking Auth, User and Item services...";
    count.textContent = "...";

    const results = await Promise.all([
        checkOneService(
            API.authHealth,
            "authStatus",
            "authHealthText"
        ),
        checkOneService(
            API.userHealth,
            "userStatus",
            "userHealthText"
        ),
        checkOneService(
            API.itemHealth,
            "itemStatus",
            "itemHealthText"
        )
    ]);

    const healthy = results.filter(Boolean).length;

    count.textContent = `${healthy}/3`;
    summary.textContent =
        healthy === 3
            ? "All microservices are responding"
            : `${healthy} of 3 microservices are responding`;
}

/*
 * Automatically check service health when page loads.
 */
document.addEventListener("DOMContentLoaded", () => {
    checkServices();
});

```

This preserves the existing API endpoints and form operations. It also adds a live health check for all three backend services when the page loads.

## **4. Validate the new Frontend**

After saving all three files, run in Git Bash:

**Check 1 — Whitespace validation**

```
git diff --check
```

**Check 2 — Review changed files**

```
git status --short

git diff --stat -- frontend/fdata/
```

Expected modified files:

```
frontend/fdata/index.html
frontend/fdata/css/style.css
frontend/fdata/js/app.js
```

**Check 3 — Confirm existing API functions are retained**

```
grep -nE 'function (register|login|createUser|loadUsers|createItem|loadItems|checkServices)' \
  frontend/fdata/js/app.js
```

## **5. Commit and trigger Frontend CI/CD**

Once the changes are reviewed, stage only these three files:

```
git add \
  frontend/fdata/index.html \
  frontend/fdata/css/style.css \
  frontend/fdata/js/app.js
```

Review:

```
git diff --cached --check
git diff --cached --stat
git status --short
```

Then commit:

```
git commit -m "feat: redesign Micro_App frontend dashboard"

git push origin main
```

Do not use `git add .`, because we want to exclude any unrelated files in your working directory.

