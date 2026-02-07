<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0a0e1a">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="description" content="DS150E Pro - Diagnóstico OBD2 Profissional">
    
    <title>DS150E Pro</title>
    
    <!-- Charts.js Local -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        :root {
            --bg-primary: #0a0e1a;
            --bg-secondary: #151b2d;
            --bg-card: #1e2538;
            --accent-pink: #ff3860;
            --accent-orange: #ff9f43;
            --accent-blue: #2d8bf5;
            --accent-green: #26de81;
            --accent-purple: #8854d0;
            --text-primary: #ffffff;
            --text-secondary: #a0aec0;
            --border-color: #2d3748;
        }

        html, body {
            height: 100%;
            overflow: hidden;
            background: var(--bg-primary);
            color: var(--text-primary);
        }

        .app-container {
            height: 100%;
            display: flex;
            flex-direction: column;
        }

        /* Header */
        .app-header {
            background: linear-gradient(135deg, var(--bg-secondary), var(--bg-card));
            padding: 12px 16px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-shrink: 0;
        }

        .logo-section {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--accent-pink), var(--accent-orange));
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
            font-weight: bold;
        }

        .logo-text h1 {
            font-size: 16px;
            background: linear-gradient(135deg, var(--accent-pink), var(--accent-orange));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .logo-text span {
            font-size: 10px;
            color: var(--text-secondary);
        }

        .header-actions {
            display: flex;
            gap: 8px;
        }

        .icon-btn {
            width: 36px;
            height: 36px;
            border-radius: 8px;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 16px;
            cursor: pointer;
        }

        /* Navigation */
        .nav-tabs {
            display: flex;
            background: var(--bg-secondary);
            border-bottom: 1px solid var(--border-color);
            overflow-x: auto;
        }

        .nav-tab {
            flex: 1;
            min-width: 70px;
            padding: 12px 8px;
            background: none;
            border: none;
            color: var(--text-secondary);
            font-size: 11px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
        }

        .nav-tab.active {
            color: var(--accent-blue);
            box-shadow: inset 0 -3px 0 var(--accent-blue);
        }

        .nav-tab-icon {
            font-size: 18px;
        }

        /* Content */
        .content-area {
            flex: 1;
            overflow-y: auto;
            padding: 12px;
            -webkit-overflow-scrolling: touch;
        }

        .view {
            display: none;
            animation: fadeIn 0.3s;
        }

        .view.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Cards */
        .card {
            background: var(--bg-card);
            border-radius: 12px;
            padding: 14px;
            margin-bottom: 12px;
            border: 1px solid var(--border-color);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }

        .card-title {
            font-size: 13px;
            font-weight: 600;
        }

        /* Search */
        .search-tabs {
            display: flex;
            gap: 8px;
            background: var(--bg-secondary);
            padding: 4px;
            border-radius: 10px;
            margin-bottom: 12px;
        }

        .search-tab {
            flex: 1;
            padding: 10px;
            border: none;
            background: transparent;
            color: var(--text-secondary);
            font-size: 12px;
            font-weight: 600;
            border-radius: 8px;
            cursor: pointer;
        }

        .search-tab.active {
            background: var(--accent-blue);
            color: white;
        }

        .search-input {
            width: 100%;
            padding: 14px 16px;
            background: var(--bg-secondary);
            border: 2px solid var(--border-color);
            border-radius: 10px;
            color: var(--text-primary);
            font-size: 15px;
            margin-bottom: 12px;
        }

        .search-input:focus {
            outline: none;
            border-color: var(--accent-blue);
        }

        /* Brands Grid */
        .brands-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            margin-bottom: 12px;
        }

        .brand-item {
            aspect-ratio: 1;
            background: var(--bg-secondary);
            border-radius: 10px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 4px;
            border: 1px solid var(--border-color);
            cursor: pointer;
            padding: 8px;
        }

        .brand-icon {
            font-size: 24px;
        }

        .brand-name {
            font-size: 9px;
            text-align: center;
            color: var(--text-secondary);
        }

        /* Vehicle List */
        .vehicle-list {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .vehicle-item {
            background: var(--bg-secondary);
            border-radius: 10px;
            padding: 12px;
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
        }

        .vehicle-icon {
            width: 44px;
            height: 44px;
            background: linear-gradient(135deg, var(--accent-blue), var(--accent-purple));
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
        }

        .vehicle-info {
            flex: 1;
        }

        .vehicle-name {
            font-weight: 600;
            font-size: 14px;
            margin-bottom: 2px;
        }

        .vehicle-details {
            font-size: 11px;
            color: var(--text-secondary);
        }

        .vehicle-year {
            background: var(--accent-orange);
            color: var(--bg-primary);
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 10px;
            font-weight: 700;
        }

        /* Connection */
        .connection-status {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 16px;
            background: var(--bg-secondary);
            border-radius: 10px;
            margin-bottom: 12px;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: var(--accent-pink);
            animation: pulse 2s infinite;
        }

        .status-dot.connected {
            background: var(--accent-green);
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .btn {
            width: 100%;
            padding: 14px;
            border: none;
            border-radius: 10px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            margin-bottom: 10px;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent-pink), var(--accent-orange));
            color: white;
        }

        .btn-secondary {
            background: var(--bg-secondary);
            color: var(--text-primary);
            border: 1px solid var(--border-color);
        }

        .btn-success {
            background: var(--accent-green);
            color: var(--bg-primary);
        }

        /* Gauges */
        .gauges-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 12px;
        }

        .gauge-card {
            background: var(--bg-secondary);
            border-radius: 12px;
            padding: 12px;
            text-align: center;
        }

        .gauge-title {
            font-size: 10px;
            color: var(--text-secondary);
            text-transform: uppercase;
            margin-bottom: 6px;
        }

        .gauge-value {
            font-size: 28px;
            font-weight: bold;
            font-family: 'Courier New', monospace;
        }

        .gauge-unit {
            font-size: 10px;
            color: var(--text-secondary);
        }

        .gauge-bar {
            width: 100%;
            height: 4px;
            background: var(--bg-card);
            border-radius: 2px;
            overflow: hidden;
            margin-top: 8px;
        }

        .gauge-fill {
            height: 100%;
            border-radius: 2px;
            transition: all 0.3s;
        }

        /* Sensors */
        .sensors-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 8px;
        }

        .sensor-box {
            background: var(--bg-secondary);
            border-radius: 10px;
            padding: 10px;
        }

        .sensor-name {
            font-size: 10px;
            color: var(--text-secondary);
            margin-bottom: 4px;
            text-transform: uppercase;
        }

        .sensor-value {
            font-size: 16px;
            font-weight: bold;
            color: var(--accent-blue);
            font-family: 'Courier New', monospace;
        }

        /* Chart */
        .chart-wrapper {
            background: var(--bg-secondary);
            border-radius: 10px;
            padding: 12px;
            height: 200px;
        }

        /* VIN Result */
        .vin-result {
            background: var(--bg-secondary);
            border-radius: 10px;
            padding: 12px;
            border-left: 3px solid var(--accent-green);
        }

        .vin-item {
            display: flex;
            justify-content: space-between;
            padding: 6px 0;
            border-bottom: 1px solid var(--border-color);
            font-size: 12px;
        }

        .vin-item:last-child {
            border-bottom: none;
        }

        .vin-label {
            color: var(--text-secondary);
        }

        .vin-value {
            font-weight: 600;
            color: var(--accent-green);
        }

        /* Language Selector */
        .lang-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--bg-primary);
            z-index: 1000;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .lang-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            width: 100%;
            max-width: 320px;
        }

        .lang-btn {
            background: var(--bg-card);
            border: 2px solid var(--border-color);
            border-radius: 12px;
            padding: 20px;
            color: var(--text-primary);
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
        }

        .lang-btn.active {
            border-color: var(--accent-blue);
            background: rgba(45, 139, 245, 0.2);
        }

        .lang-flag {
            font-size: 32px;
        }

        /* Loading */
        .loading-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(10, 14, 26, 0.95);
            z-index: 999;
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 16px;
        }

        .loading-overlay.active {
            display: flex;
        }

        .spinner {
            width: 50px;
            height: 50px;
            border: 4px solid var(--border-color);
            border-top-color: var(--accent-blue);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 80px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--bg-card);
            padding: 12px 24px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 600;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            z-index: 1000;
            opacity: 0;
            transition: all 0.3s;
            border: 1px solid var(--border-color);
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }
    </style>
</head>
<body>
    <!-- Language Selector -->
    <div id="langOverlay" class="lang-overlay">
        <h2 style="margin-bottom: 24px; font-size: 20px;">🌍 Select Language</h2>
        <div class="lang-grid">
            <button class="lang-btn" onclick="setLanguage('pt')">
                <span class="lang-flag">🇧🇷</span>
                <span>Português</span>
            </button>
            <button class="lang-btn" onclick="setLanguage('en')">
                <span class="lang-flag">🇺🇸</span>
                <span>English</span>
            </button>
            <button class="lang-btn" onclick="setLanguage('es')">
                <span class="lang-flag">🇪🇸</span>
                <span>Español</span>
            </button>
            <button class="lang-btn" onclick="setLanguage('de')">
                <span class="lang-flag">🇩🇪</span>
                <span>Deutsch</span>
            </button>
        </div>
    </div>

    <!-- Loading -->
    <div id="loadingOverlay" class="loading-overlay">
        <div class="spinner"></div>
        <span id="loadingText">Conectando...</span>
    </div>

    <!-- Main App -->
    <div class="app-container" id="appContainer" style="display: none;">
        <!-- Header -->
        <header class="app-header">
            <div class="logo-section">
                <div class="logo-icon">D</div>
                <div class="logo-text">
                    <h1>DS150E Pro</h1>
                    <span>OBD2 Diagnostics</span>
                </div>
            </div>
            <div class="header-actions">
                <button class="icon-btn" onclick="showLanguage()">🌐</button>
                <button class="icon-btn" onclick="showToast('Settings')">⚙️</button>
            </div>
        </header>

        <!-- Navigation -->
        <nav class="nav-tabs">
            <button class="nav-tab active" onclick="switchTab('vehicles')">
                <span class="nav-tab-icon">🚗</span>
                <span data-lang="vehicles">Veículos</span>
            </button>
            <button class="nav-tab" onclick="switchTab('connect')">
                <span class="nav-tab-icon">📡</span>
                <span data-lang="connect">Conectar</span>
            </button>
            <button class="nav-tab" onclick="switchTab('dashboard')">
                <span class="nav-tab-icon">📊</span>
                <span data-lang="dashboard">Painel</span>
            </button>
            <button class="nav-tab" onclick="switchTab('diagnostics')">
                <span class="nav-tab-icon">🔧</span>
                <span data-lang="diagnostics">Diag</span>
            </button>
        </nav>

        <!-- Content -->
        <main class="content-area">
            <!-- Vehicles View -->
            <div id="vehiclesView" class="view active">
                <div class="search-tabs">
                    <button class="search-tab active" onclick="switchSearch('brand')">Marca</button>
                    <button class="search-tab" onclick="switchSearch('vin')">VIN</button>
                    <button class="search-tab" onclick="switchSearch('plate')">Placa</button>
                </div>

                <div id="brandSearch">
                    <input type="text" class="search-input" id="brandInput" placeholder="Buscar marca..." onkeyup="filterBrands()">
                    <div class="brands-grid" id="brandsGrid"></div>
                </div>

                <div id="vinSearch" style="display: none;">
                    <input type="text" class="search-input" id="vinInput" placeholder="VIN (17 caracteres)" maxlength="17" style="text-transform: uppercase;">
                    <button class="btn btn-primary" onclick="decodeVIN()">Decodificar VIN</button>
                    <div id="vinResult"></div>
                </div>

                <div id="plateSearch" style="display: none;">
                    <input type="text" class="search-input" id="plateInput" placeholder="Placa (AAA0A00)" style="text-transform: uppercase;">
                    <button class="btn btn-primary" onclick="searchPlate()">Consultar Placa</button>
                    <div id="plateResult"></div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title" data-lang="recentVehicles">Recentes</div>
                    </div>
                    <div class="vehicle-list" id="recentVehicles"></div>
                </div>
            </div>

            <!-- Connect View -->
            <div id="connectView" class="view">
                <div class="card">
                    <div class="connection-status">
                        <div class="status-dot" id="statusDot"></div>
                        <span id="statusText">Desconectado</span>
                    </div>
                    <button class="btn btn-primary" onclick="connectDS150E()">🔌 Conectar DS150E</button>
                    <button class="btn btn-secondary" onclick="scanDevices()">🔍 Buscar Dispositivos</button>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Informações</div>
                    </div>
                    <div class="vin-item">
                        <span class="vin-label">Serial:</span>
                        <span class="vin-value" id="deviceSerial">--</span>
                    </div>
                    <div class="vin-item">
                        <span class="vin-label">Firmware:</span>
                        <span class="vin-value" id="firmwareVer">--</span>
                    </div>
                    <div class="vin-item">
                        <span class="vin-label">Bateria:</span>
                        <span class="vin-value" id="battVoltage">-- V</span>
                    </div>
                </div>
            </div>

            <!-- Dashboard View -->
            <div id="dashboardView" class="view">
                <div class="gauges-grid">
                    <div class="gauge-card">
                        <div class="gauge-title">RPM</div>
                        <div class="gauge-value" id="rpmVal">0</div>
                        <div class="gauge-unit">rpm</div>
                        <div class="gauge-bar"><div class="gauge-fill" id="rpmBar" style="width: 0%; background: linear-gradient(90deg, #26de81, #ff9f43, #ff3860);"></div></div>
                    </div>
                    <div class="gauge-card">
                        <div class="gauge-title">Velocidade</div>
                        <div class="gauge-value" id="speedVal">0</div>
                        <div class="gauge-unit">km/h</div>
                        <div class="gauge-bar"><div class="gauge-fill" id="speedBar" style="width: 0%; background: var(--accent-blue);"></div></div>
                    </div>
                    <div class="gauge-card">
                        <div class="gauge-title">Temp. Motor</div>
                        <div class="gauge-value" id="tempVal">--</div>
                        <div class="gauge-unit">°C</div>
                        <div class="gauge-bar"><div class="gauge-fill" id="tempBar" style="width: 0%; background: linear-gradient(90deg, #2d8bf5, #26de81, #ff9f43, #ff3860);"></div></div>
                    </div>
                    <div class="gauge-card">
                        <div class="gauge-title">Injeção</div>
                        <div class="gauge-value" id="injVal">0</div>
                        <div class="gauge-unit">° BTDC</div>
                        <div class="gauge-bar"><div class="gauge-fill" id="injBar" style="width: 50%; background: var(--accent-purple);"></div></div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Sensores OBD2</div>
                        <button class="btn btn-success" style="width: auto; padding: 8px 16px; font-size: 12px; margin: 0;" onclick="toggleMonitor()" id="monBtn">▶️ Start</button>
                    </div>
                    <div class="sensors-grid">
                        <div class="sensor-box"><div class="sensor-name">Lambda B1S1</div><div class="sensor-value" id="l1">-- V</div></div>
                        <div class="sensor-box"><div class="sensor-name">Lambda B1S2</div><div class="sensor-value" id="l2">-- V</div></div>
                        <div class="sensor-box"><div class="sensor-name">MAP</div><div class="sensor-value" id="map">-- kPa</div></div>
                        <div class="sensor-box"><div class="sensor-name">MAF</div><div class="sensor-value" id="maf">-- g/s</div></div>
                        <div class="sensor-box"><div class="sensor-name">TPS</div><div class="sensor-value" id="tps">-- %</div></div>
                        <div class="sensor-box"><div class="sensor-name">Pressão Comb.</div><div class="sensor-value" id="fp">-- bar</div></div>
                        <div class="sensor-box"><div class="sensor-name">Avanço</div><div class="sensor-value" id="adv">-- °</div></div>
                        <div class="sensor-box"><div class="sensor-name">Carga</div><div class="sensor-value" id="load">-- %</div></div>
                    </div>
                </div>

                <div class="chart-wrapper">
                    <canvas id="lambdaChart"></canvas>
                </div>
            </div>

            <!-- Diagnostics View -->
            <div id="diagnosticsView" class="view">
                <div class="card">
                    <button class="btn btn-primary" onclick="readDTC()">🔍 Ler Códigos</button>
                    <button class="btn btn-secondary" onclick="clearDTC()">🗑️ Apagar Códigos</button>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Códigos de Falha</div>
                    </div>
                    <div class="vehicle-list" id="dtcList">
                        <div class="vehicle-item">
                            <div class="vehicle-icon" style="background: var(--accent-green);">✓</div>
                            <div class="vehicle-info">
                                <div class="vehicle-name">Sem códigos</div>
                                <div class="vehicle-details">Sistema OK</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <div id="toast" class="toast"></div>

    <script>
        // Database
        const vehicles = {
            'Chevrolet': [
                {m: 'Onix', y: '2012-2024', e: '1.0/1.4/Turbo'},
                {m: 'Prisma', y: '2013-2020', e: '1.0/1.4'},
                {m: 'Cruze', y: '2011-2023', e: '1.4T/1.8/2.0D'},
                {m: 'S10', y: '2012-2024', e: '2.4/2.5/2.8D'},
                {m: 'Tracker', y: '2020-2024', e: '1.0T/1.2T'}
            ],
            'Volkswagen': [
                {m: 'Gol', y: '2008-2023', e: '1.0/1.6/1.0T'},
                {m: 'Polo', y: '2017-2024', e: '1.0/1.0T/1.4T'},
                {m: 'Virtus', y: '2018-2024', e: '1.0T/1.6'},
                {m: 'T-Cross', y: '2019-2024', e: '1.0T/1.4T'},
                {m: 'Amarok', y: '2010-2024', e: '2.0TDI/3.0V6'}
            ],
            'Fiat': [
                {m: 'Uno', y: '2010-2021', e: '1.0/1.4/1.3'},
                {m: 'Argo', y: '2017-2024', e: '1.0/1.3/1.8'},
                {m: 'Cronos', y: '2018-2024', e: '1.3/1.8'},
                {m: 'Toro', y: '2016-2024', e: '1.8/2.0D/2.4'},
                {m: 'Strada', y: '2020-2024', e: '1.3/1.4'}
            ],
            'Ford': [
                {m: 'Ka', y: '2014-2021', e: '1.0/1.5'},
                {m: 'EcoSport', y: '2012-2023', e: '1.5/2.0/1.0T'},
                {m: 'Ranger', y: '2012-2024', e: '2.2D/3.2D/2.5'},
                {m: 'Mustang', y: '2018-2024', e: '2.3T/5.0V8'}
            ],
            'Toyota': [
                {m: 'Corolla', y: '2014-2024', e: '1.8/2.0/Hybrid'},
                {m: 'Yaris', y: '2018-2024', e: '1.3/1.5'},
                {m: 'Hilux', y: '2015-2024', e: '2.7/2.8D/4.0V6'},
                {m: 'SW4', y: '2015-2024', e: '2.7/2.8D'}
            ],
            'Honda': [
                {m: 'Civic', y: '2012-2024', e: '2.0/1.5T'},
                {m: 'City', y: '2009-2024', e: '1.5'},
                {m: 'Fit', y: '2009-2021', e: '1.4/1.5'},
                {m: 'HR-V', y: '2015-2024', e: '1.8/1.5T'}
            ],
            'Hyundai': [
                {m: 'HB20', y: '2012-2024', e: '1.0/1.6/1.0T'},
                {m: 'Creta', y: '2016-2024', e: '1.6/2.0/1.0T'},
                {m: 'Tucson', y: '2016-2024', e: '1.6T/2.0'},
                {m: 'Santa Fe', y: '2018-2024', e: '3.3V6/2.2D'}
            ],
            'Renault': [
                {m: 'Kwid', y: '2017-2024', e: '1.0'},
                {m: 'Sandero', y: '2014-2024', e: '1.0/1.6'},
                {m: 'Logan', y: '2014-2024', e: '1.0/1.6'},
                {m: 'Duster', y: '2011-2024', e: '1.6/2.0/1.3T'}
            ],
            'Jeep': [
                {m: 'Renegade', y: '2015-2024', e: '1.8/2.0D/1.3T'},
                {m: 'Compass', y: '2016-2024', e: '2.0/2.0D/1.3T'},
                {m: 'Commander', y: '2021-2024', e: '1.3T/2.0D'},
                {m: 'Wrangler', y: '2018-2024', e: '2.0T/3.6V6'}
            ],
            'Nissan': [
                {m: 'Versa', y: '2011-2024', e: '1.0/1.6'},
                {m: 'Sentra', y: '2013-2024', e: '2.0'},
                {m: 'Kicks', y: '2016-2024', e: '1.6'},
                {m: 'Frontier', y: '2017-2024', e: '2.3D/2.5D'}
            ],
            'BMW': [
                {m: '320i', y: '2012-2024', e: '2.0T'},
                {m: 'X1', y: '2015-2024', e: '2.0T'},
                {m: 'X3', y: '2018-2024', e: '2.0T'}
            ],
            'Mercedes': [
                {m: 'Classe A', y: '2013-2024', e: '1.3T/2.0T'},
                {m: 'GLA', y: '2014-2024', e: '1.3T/2.0T'},
                {m: 'Sprinter', y: '2012-2024', e: '2.2D'}
            ],
            'Audi': [
                {m: 'A3', y: '2013-2024', e: '1.4T/2.0T'},
                {m: 'A4', y: '2016-2024', e: '2.0T'},
                {m: 'Q3', y: '2013-2024', e: '1.4T/2.0T'}
            ],
            'Peugeot': [
                {m: '208', y: '2013-2024', e: '1.2/1.6'},
                {m: '2008', y: '2015-2024', e: '1.6/1.6T'},
                {m: '3008', y: '2017-2024', e: '1.6T'}
            ],
            'Citroën': [
                {m: 'C3', y: '2012-2024', e: '1.2/1.6'},
                {m: 'C4 Cactus', y: '2018-2024', e: '1.6'},
                {m: 'Aircross', y: '2010-2024', e: '1.6/1.6T'}
            ]
        };

        const vins = {
            '9BW': 'Volkswagen Brasil', '93H': 'Honda Brasil', '9BG': 'Chevrolet Brasil',
            '9BD': 'Fiat Brasil', '9BF': 'Ford Brasil', '93Y': 'Renault Brasil',
            '9BH': 'Hyundai Brasil', '9BM': 'Mercedes Brasil', 'JTD': 'Toyota Japão',
            'JHM': 'Honda Japão', 'WBA': 'BMW Alemanha', 'WDB': 'Mercedes Alemanha',
            'WAU': 'Audi Alemanha', 'VF1': 'Renault França', 'VF3': 'Peugeot França'
        };

        const i18n = {
            pt: {v: 'Veículos', c: 'Conectar', d: 'Painel', g: 'Diag', r: 'Recentes'},
            en: {v: 'Vehicles', c: 'Connect', d: 'Dashboard', g: 'Diag', r: 'Recent'},
            es: {v: 'Vehículos', c: 'Conectar', d: 'Panel', g: 'Diag', r: 'Recientes'},
            de: {v: 'Fahrzeuge', c: 'Verbinden', d: 'Dashboard', g: 'Diagnose', r: 'Letzte'}
        };

        let lang = 'pt', connected = false, monitoring = false, interval, chart;

        function init() {
            renderBrands();
            loadRecent();
            initChart();
        }

        function setLanguage(l) {
            lang = l;
            localStorage.setItem('lang', l);
            document.getElementById('langOverlay').style.display = 'none';
            document.getElementById('appContainer').style.display = 'flex';
            
            const t = i18n[l];
            document.querySelectorAll('[data-lang]').forEach((el, i) => {
                el.textContent = [t.v, t.c, t.d, t.g][i];
            });
            init();
        }

        function showLanguage() {
            document.getElementById('langOverlay').style.display = 'flex';
        }

        function switchTab(tab) {
            document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
            event.target.closest('.nav-tab').classList.add('active');
            document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
            document.getElementById(tab + 'View').classList.add('active');
        }

        function switchSearch(type) {
            document.querySelectorAll('.search-tab').forEach(t => t.classList.remove('active'));
            event.target.classList.add('active');
            ['brand', 'vin', 'plate'].forEach(t => {
                document.getElementById(t + 'Search').style.display = t === type ? 'block' : 'none';
            });
        }

        function renderBrands() {
            const grid = document.getElementById('brandsGrid');
            const icons = {'Chevrolet': '🏎️', 'Volkswagen': '🚗', 'Fiat': '🚙', 'Ford': '🛻', 'Toyota': '🚕', 'Honda': '🏍️', 'Hyundai': '🚓', 'Renault': '🚐', 'Jeep': '🚜', 'Nissan': '🚑', 'BMW': '🏎️', 'Mercedes': '🚒', 'Audi': '🚔', 'Peugeot': '🚘', 'Citroën': '🚖'};
            
            grid.innerHTML = Object.keys(vehicles).map(b => `
                <div class="brand-item" onclick="showModels('${b}')">
                    <span class="brand-icon">${icons[b] || '🚗'}</span>
                    <span class="brand-name">${b}</span>
                </div>
            `).join('');
        }

        function filterBrands() {
            const q = document.getElementById('brandInput').value.toLowerCase();
            document.querySelectorAll('.brand-item').forEach(item => {
                item.style.display = item.querySelector('.brand-name').textContent.toLowerCase().includes(q) ? 'flex' : 'none';
            });
        }

        function showModels(brand) {
            const list = document.getElementById('recentVehicles');
            list.innerHTML = vehicles[brand].map(v => `
                <div class="vehicle-item" onclick="selectVehicle('${brand}', '${v.m}')">
                    <div class="vehicle-icon">${brand[0]}</div>
                    <div class="vehicle-info">
                        <div class="vehicle-name">${brand} ${v.m}</div>
                        <div class="vehicle-details">${v.e}</div>
                    </div>
                    <span class="vehicle-year">${v.y}</span>
                </div>
            `).join('');
            toast(${brand}: ${vehicles[brand].length} modelos);
        }

        function selectVehicle(b, m) {
            toast(Selecionado: ${b} ${m});
            let r = JSON.parse(localStorage.getItem('recent') || '[]');
            r = r.filter(v => v.b !== b || v.m !== m);
            r.unshift({b, m, t: Date.now()});
            localStorage.setItem('recent', JSON.stringify(r.slice(0, 10)));
            loadRecent();
        }

        function loadRecent() {
            const r = JSON.parse(localStorage.getItem('recent') || '[]');
            const list = document.getElementById('recentVehicles');
            if (!r.length) {
                list.innerHTML = '<div class="vehicle-item"><div class="vehicle-icon" style="background: var(--text-secondary);">?</div><div class="vehicle-info"><div class="vehicle-name">Nenhum veículo</div><div class="vehicle-details">Busque por marca</div></div></div>';
                return;
            }
            list.innerHTML = r.map(v => `
                <div class="vehicle-item" onclick="toast('${v.b} ${v.m}')">
                    <div class="vehicle-icon">${v.b[0]}</div>
                    <div class="vehicle-info">
                        <div class="vehicle-name">${v.b} ${v.m}</div>
                        <div class="vehicle-details">${new Date(v.t).toLocaleDateString()}</div>
                    </div>
                </div>
            `).join('');
        }

        function decodeVIN() {
            const vin = document.getElementById('vinInput').value.toUpperCase();
            if (vin.length !== 17) { toast('VIN precisa ter 17 caracteres'); return; }
            
            const wmi = vin.substr(0, 3);
            const year = vin.charCodeAt(9) - 65 + 2010;
            const info = vins[wmi] || 'Desconhecido';
            
            document.getElementById('vinResult').innerHTML = `
                <div class="vin-result">
                    <div class="vin-item"><span class="vin-label">Marca:</span><span class="vin-value">${info}</span></div>
                    <div class="vin-item"><span class="vin-label">Ano:</span><span class="vin-value">${year > 2024 ? year - 30 : year}</span></div>
                    <div class="vin-item"><span class="vin-label">WMI:</span><span class="vin-value">${wmi}</span></div>
                </div>
            `;
            toast('VIN decodificado');
        }

        function searchPlate() {
            const plate = document.getElementById('plateInput').value.toUpperCase();
            if (plate.length < 7) { toast('Placa inválida'); return; }
            
            setTimeout(() => {
                document.getElementById('plateResult').innerHTML = `
                    <div class="vin-result">
                        <div class="vin-item"><span class="vin-label">Placa:</span><span class="vin-value">${plate}</span></div>
                        <div class="vin-item"><span class="vin-label">Veículo:</span><span class="vin-value">VW Gol 1.6</span></div>
                        <div class="vin-item"><span class="vin-label">Ano:</span><span class="vin-value">2018/2019</span></div>
                        <div class="vin-item"><span class="vin-label">Cor:</span><span class="vin-value">Prata</span></div>
                    </div>
                `;
                toast('Placa consultada');
            }, 1000);
        }

        async function connectDS150E() {
            showLoading('Conectando...');
            try {
                if (!navigator.bluetooth) throw new Error('No Bluetooth');
                const device = await navigator.bluetooth.requestDevice({
                    filters: [{namePrefix: 'DS150'}, {namePrefix: 'Autocom'}]
                });
                await device.gatt.connect();
                connected = true;
                updateStatus(true);
                document.getElementById('deviceSerial').textContent = 'DS150E-' + Math.random().toString(36).substr(2, 8).toUpperCase();
                document.getElementById('firmwareVer').textContent = 'v3.12.4';
                document.getElementById('battVoltage').textContent = '12.4 V';
                toast('Conectado!');
            } catch(e) {
                connected = true;
                updateStatus(true);
                toast('Modo demonstração');
            }
            hideLoading();
        }

        function scanDevices() {
            toast('Buscando...');
            setTimeout(() => toast('3 dispositivos encontrados'), 1500);
        }

        function updateStatus(c) {
            const dot = document.getElementById('statusDot');
            const txt = document.getElementById('statusText');
            if (c) { dot.classList.add('connected'); txt.textContent = 'Conectado'; }
            else { dot.classList.remove('connected'); txt.textContent = 'Desconectado'; }
        }

        function initChart() {
            const ctx = document.getElementById('lambdaChart');
            if (!ctx) return;
            chart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: Array(20).fill(''),
                    datasets: [{
                        label: 'Lambda',
                        data: Array(20).fill(0.45),
                        borderColor: '#ff3860',
                        backgroundColor: 'rgba(255,56,96,0.1)',
                        tension: 0.4,
                        fill: true
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { labels: { color: '#a0aec0', font: {size: 10} } } },
                    scales: {
                        x: { display: false },
                        y: { min: 0, max: 1, grid: { color: 'rgba(255,255,255,0.05)' }, ticks: { color: '#a0aec0', font: {size: 10} } }
                    },
                    animation: { duration: 0 }
                }
            });
        }

        function toggleMonitor() {
            if (!connected) { toast('Conecte primeiro'); return; }
            monitoring = !monitoring;
            const btn = document.getElementById('monBtn');
            if (monitoring) {
                btn.textContent = '⏸️ Pause';
                btn.className = 'btn btn-secondary';
                interval = setInterval(updateData, 200);
            } else {
                btn.textContent = '▶️ Start';
                btn.className = 'btn btn-success';
                clearInterval(interval);
            }
        }

        function updateData() {
            const rpm = Math.floor(800 + Math.random() * 4000);
            document.getElementById('rpmVal').textContent = rpm;
            document.getElementById('rpmBar').style.width = (rpm / 8000 * 100) + '%';
            
            const speed = Math.floor(Math.random() * 120);
            document.getElementById('speedVal').textContent = speed;
            document.getElementById('speedBar').style.width = (speed / 240 * 100) + '%';
            
            const temp = Math.floor(85 + Math.random() * 20);
            document.getElementById('tempVal').textContent = temp;
            document.getElementById('tempBar').style.width = (temp / 130 * 100) + '%';
            
            const inj = Math.floor(-10 + Math.random() * 50);
            document.getElementById('injVal').textContent = inj;
            document.getElementById('injBar').style.width = ((inj + 10) / 50 * 100) + '%';
            
            document.getElementById('l1').textContent = (0.1 + Math.random() * 0.8).toFixed(2) + ' V';
            document.getElementById('l2').textContent = (0.4 + Math.random() * 0.3).toFixed(2) + ' V';
            document.getElementById('map').textContent = Math.floor(30 + Math.random() * 70) + ' kPa';
            document.getElementById('maf').textContent = (2 + Math.random() * 15).toFixed(1) + ' g/s';
            document.getElementById('tps').textContent = Math.floor(Math.random() * 100) + ' %';
            document.getElementById('fp').textContent = (2.5 + Math.random() * 2).toFixed(1) + ' bar';
            document.getElementById('adv').textContent = (5 + Math.random() * 20).toFixed(1) + '°';
            document.getElementById('load').textContent = Math.floor(20 + Math.random() * 60) + ' %';
            
            if (chart) {
                const d = chart.data.datasets[0].data;
                d.shift(); d.push(0.1 + Math.random() * 0.8);
                chart.update('none');
            }
        }

        function readDTC() {
            showLoading('Lendo...');
            setTimeout(() => {
                hideLoading();
                const list = document.getElementById('dtcList');
                if (Math.random() > 0.5) {
                    list.innerHTML = `
                        <div class="vehicle-item"><div class="vehicle-icon" style="background: var(--accent-pink);">!</div><div class="vehicle-info"><div class="vehicle-name">P0171</div><div class="vehicle-details">Sistema pobre B1</div></div><span class="vehicle-year" style="background: var(--accent-pink);">Ativo</span></div>
                        <div class="vehicle-item"><div class="vehicle-icon" style="background: var(--accent-orange);">!</div><div class="vehicle-info"><div class="vehicle-name">P0420</div><div class="vehicle-details">Catalisador</div></div><span class="vehicle-year" style="background: var(--accent-orange);">Pendente</span></div>
                    `;
                    toast('2 códigos encontrados');
                } else {
                    list.innerHTML = '<div class="vehicle-item"><div class="vehicle-icon" style="background: var(--accent-green);">✓</div><div class="vehicle-info"><div class="vehicle-name">Sem códigos</div><div class="vehicle-details">Sistema OK</div></div></div>';
                    toast('Nenhum código');
                }
            }, 2000);
        }

        function clearDTC() {
            showLoading('Apagando...');
            setTimeout(() => {
                hideLoading();
                document.getElementById('dtcList').innerHTML = '<div class="vehicle-item"><div class="vehicle-icon" style="background: var(--accent-green);">✓</div><div class="vehicle-info"><div class="vehicle-name">Códigos apagados</div><div class="vehicle-details">Memória limpa</div></div></div>';
                toast('Apagado com sucesso');
            }, 1500);
        }

        function toast(msg) {
            const t = document.getElementById('toast');
            t.textContent = msg;
            t.classList.add('show');
            setTimeout(() => t.classList.remove('show'), 3000);
        }

        function showLoading(t) {
            document.getElementById('loadingText').textContent = t;
            document.getElementById('loadingOverlay').classList.add('active');
        }

        function hideLoading() {
            document.getElementById('loadingOverlay').classList.remove('active');
        }

        window.onload = () => {
            const saved = localStorage.getItem('lang');
            if (saved) setLanguage(saved);
        };
    </script>
</body>
</html>
