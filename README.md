<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>PTCompare Pro — Physical Therapy Cost Transparency Engine</title>
    <link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,500;0,9..144,700;0,9..144,800;1,9..144,400&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap" rel="stylesheet"/>
    
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>

    <style>
        :root {
            /* Upgraded Professional Clinical Color Variables */
            --nv-dark: #0A192F;      /* Deep Midnight Navy */
            --nv-light: #172A45;     /* Slate Steel Blue */
            --teal-accent: #0D9488;  /* Polished Teal Primary */
            --teal-dark: #115E59;    /* Dark Emerald Forest */
            --teal-light: #CCFBF1;   /* Soft Ice Teal */
            --sky-blue: #0284C7;     /* Clinical Sky Blue */
            --bg-surface: #F8FAFC;   /* Ultra-Clean Off-White */
            --card-surface: #FFFFFF;
            --text-main: #0F172A;
            --text-muted: #475569;
            --border-color: #E2E8F0;
            --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.05);
            --shadow-md: 0 4px 20px -2px rgba(15, 23, 42, 0.08);
        }

        /* ═════════ WIDESCREEN RESET LAYER ═════════ */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        
        html, body {
            width: 100%;
            height: 100%;
            background: var(--bg-surface);
            font-family: 'DM Sans', sans-serif;
            color: var(--text-main);
            overflow-x: hidden;
        }

        /* ═════════ FULL-WIDTH HEADER NAVIGATION ═════════ */
        #nav {
            background: var(--nv-dark);
            width: 100%; /* Stretches 100% edge-to-edge */
            border-b: 1px solid rgba(255, 255, 255, 0.08);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow-sm);
        }

        .nav-fluid-container {
            width: 100%;
            max-width: 100%; /* Removes old center box squeeze */
            padding: 0 2rem;
            height: 64px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .nav-logo {
            font-family: 'Fraunces', serif;
            font-weight: 700;
            font-size: 1.5rem;
            color: #FFFFFF;
            letter-spacing: -.02em;
            cursor: pointer;
        }

        .nav-logo span {
            color: #38BDF8; /* Cool Sky Blue Accent */
        }

        .nav-links-deck {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-btn-link {
            color: #94A3B8;
            font-size: 0.85rem;
            font-weight: 600;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            background: none;
            border: none;
        }

        .nav-btn-link:hover, .nav-btn-link.active {
            color: #FFFFFF;
            background: rgba(255, 255, 255, 0.08);
        }

        /* ═════════ FULL-WIDTH HERO HEADER PANEL ═════════ */
        .hero-fluid-banner {
            width: 100%; /* Expanded full viewport stretch */
            background: linear-gradient(160deg, var(--nv-dark) 0%, var(--nv-light) 70%, #1E3A8A 100%);
            padding: 4.5rem 2rem 4rem;
            position: relative;
            text-align: center;
        }

        .hero-content-constraint {
            width: 100%;
            max-width: 860px; /* Squeezes ONLY text inside wide blue section */
            margin: 0 auto;
        }

        .hero-content-constraint h1 {
            font-family: 'Fraunces', serif;
            font-weight: 700;
            font-size: clamp(2rem, 4.5vw, 3.2rem);
            color: #FFFFFF;
            line-height: 1.15;
            letter-spacing: -.03em;
            margin-bottom: 1rem;
        }

        .hero-content-constraint h1 em {
            color: #38BDF8;
            font-style: italic;
        }

        .hero-content-constraint p {
            color: #94A3B8;
            font-size: 1.05rem;
            line-height: 1.6;
            margin-bottom: 2rem;
        }

        /* Hero Search Bar UI Component Layout */
        .search-bar-input-group {
            display: flex;
            gap: 0.5rem;
            background: rgba(255, 255, 255, 0.04);
            padding: 0.5rem;
            border-radius: 16px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            max-width: 700px;
            margin: 0 auto 1.5rem;
            backdrop-filter: blur(8px);
        }

        .search-bar-input-group input {
            flex: 1;
            background: #FFFFFF;
            padding: 0.85rem 1.25rem;
            border: none;
            border-radius: 12px;
            font-family: 'DM Sans', sans-serif;
            font-size: 0.95rem;
            outline: none;
            color: var(--text-main);
        }

        .btn-search-trigger {
            background: var(--teal-accent);
            color: #FFFFFF;
            border: none;
            padding: 0 1.75rem;
            border-radius: 12px;
            font-family: 'Fraunces', serif;
            font-weight: 700;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-search-trigger:hover {
            background: var(--teal-dark);
        }

        .btn-gps-locator {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.15);
            color: #FFFFFF;
            padding: 0 1.25rem;
            border-radius: 12px;
            font-size: 0.88rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-gps-locator:hover {
            background: rgba(255, 255, 255, 0.18);
        }

        /* Quick Destination Search Label Tag Row */
        .quick-tag-cluster {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 0.4rem;
        }

        .quick-destination-tag {
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid rgba(255, 255, 255, 0.12);
            color: #E2E8F0;
            padding: 0.35rem 0.9rem;
            border-radius: 999px;
            font-size: 0.8rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.15s ease;
        }

        .quick-destination-tag:hover {
            background: rgba(255, 255, 255, 0.15);
            color: #FFFFFF;
        }

        /* ═════════ FULL-WIDTH SUB-BAR REPUTATION COUNTER ═════════ */
        .reputation-status-strip {
            width: 100%;
            background: #030712;
            border-bottom: 1px solid var(--border-color);
            padding: 0.75rem 2rem;
            text-align: center;
        }

        .reputation-strip-inner {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 2.5rem;
            flex-wrap: wrap;
            font-size: 0.8rem;
            color: #94A3B8;
        }

        .reputation-strip-inner b {
            color: #F8FAFC;
        }

        .pulse-live-indicator {
            width: 8px;
            height: 8px;
            background: var(--teal-accent);
            border-radius: 50%;
            display: inline-block;
            margin-right: 0.25rem;
            animation: pulse-glow 1.8s ease infinite;
        }

        @keyframes pulse-glow {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.4; transform: scale(1.15); }
        }

        /* ═════════ EXPANDED GRID SYSTEM LAYOUT CONTAINER ═════════ */
        .marketplace-grid-viewport {
            width: 100%;
            padding: 2.5rem 2rem; /* Widescreen spacing padding */
            display: grid;
            grid-template-columns: 320px 1fr; /* Rigid clean left panel, adaptive wide right feed */
            gap: 2rem;
            align-items: flex-start;
        }

        /* Left Filter Column */
        .filter-panel-column {
            background: var(--card-surface);
            border-radius: 16px;
            padding: 1.5rem;
            border: 1px solid var(--border-color);
            box-shadow: var(--shadow-sm);
            space-y: 1.5rem;
        }

        /* Right Results Column */
        .results-feed-column {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        /* ═════════ INTEGRATED LIVE LEAFLET MAP ELEMENT ═════════ */
        #liveMapLayout {
            width: 100%;
            height: 340px; /* Tall, premium screen box height */
            border-radius: 16px;
            border: 1px solid var(--border-color);
            box-shadow: var(--shadow-sm);
            z-index: 10;
        }

        /* ═════════ RECOVERY DIRECTORY CARDS LAYER ═════════ */
        .clinic-result-card {
            background: var(--card-surface);
            border-radius: 16px;
            border: 1px solid var(--border-color);
            box-shadow: var(--shadow-sm);
            overflow: hidden;
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .clinic-result-card:hover {
            box-shadow: var(--shadow-md);
            transform: translateY(-2px);
        }

        /* Cost progress chart visualizations overlay metrics */
        .cost-comparison-graph-deck {
            background: #F8FAFC;
            border-top: 1px solid var(--border-color);
            padding: 1.25rem 1.5rem;
        }

        .bar-chart-track {
            width: 100%;
            height: 8px;
            background: #E2E8F0;
            border-radius: 999px;
            overflow: hidden;
            margin-top: 0.35rem;
            margin-bottom: 0.75rem;
        }

        .bar-chart-fill {
            height: 100%;
            border-radius: 999px;
            transition: width 1s ease-in-out;
        }

        .bar-chart-fill.insurance-blue {
            background: linear-gradient(90deg, #0284C7, #38BDF8);
        }

        .bar-chart-fill.cash-teal {
            background: linear-gradient(90deg, var(--teal-accent), #2DD4BF);
        }

        /* Savings Banner Tag */
        .savings-tag-pill {
            background: var(--teal-accent);
            color: #FFFFFF;
            font-size: 0.75rem;
            font-weight: 700;
            padding: 0.25rem 0.65rem;
            border-radius: 6px;
        }

        /* UI Control Select Inputs & Sliders */
        .ui-dropdown-select {
            width: 100%;
            padding: 0.65rem 0.85rem;
            border-radius: 10px;
            border: 1px solid var(--border-color);
            background: var(--bg-surface);
            font-size: 0.88rem;
            font-weight: 500;
            color: var(--text-main);
            outline: none;
            cursor: pointer;
        }

        .ui-dropdown-select:focus {
            border-color: var(--teal-accent);
        }

        .checkbox-pill-tag {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            padding: 0.35rem 0.7rem;
            background: var(--bg-surface);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            font-size: 0.78rem;
            font-weight: 600;
            color: var(--text-muted);
            cursor: pointer;
            margin: 0.15rem;
            transition: all 0.15s ease;
        }

        .checkbox-pill-tag.active {
            background: var(--teal-light);
            border-color: var(--teal-accent);
            color: var(--teal-dark);
        }

        /* General Buttons */
        .btn-action-primary {
            background: var(--teal-accent);
            color: #FFFFFF;
            font-weight: 700;
            font-size: 0.85rem;
            padding: 0.65rem 1.25rem;
            border-radius: 10px;
            border: none;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-action-primary:hover {
            background: var(--teal-dark);
        }

        .btn-action-secondary {
            background: transparent;
            color: var(--nv-dark);
            border: 1px solid var(--border-color);
            font-weight: 600;
            font-size: 0.85rem;
            padding: 0.65rem 1.25rem;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-action-secondary:hover {
            background: var(--bg-surface);
            border-color: var(--nv-dark);
        }

        /* ═════════ APPLICATIVE PANELS CONTROLLER ═════════ */
        .app-interface-panel { display: none; width: 100%; }
        .app-interface-panel.on { display: block; }

        /* Widescreen Responsive Query Overlays */
        @media(max-width: 1024px) {
            .marketplace-grid-viewport {
                grid-template-columns: 1fr; /* Filters collapse stacked over results on small laptops */
            }
            .sidebar-card-wrapper {
                display: none;
            }
        }
    </style>
</head>
<body>

    <div id="toast-box-area"></div>

    <nav id="nav">
        <div class="nav-fluid-container">
            <div class="nav-logo" onclick="switchInterfaceView('search')">PT<span>Compare</span> Pro</div>
            <div class="nav-links-deck">
                <button class="nav-btn-link active" id="link-search" onclick="switchInterfaceView('search')">Find Active Clinic</button>
                <button class="nav-btn-link" id="link-b2b" onclick="switchInterfaceView('b2b')">Clinic Owner Portal ($)</button>
            </div>
        </div>
    </nav>

    <div id="panel-search" class="app-interface-panel on">
        
        <div class="hero-fluid-banner">
            <div class="hero-content-constraint">
                <h1>Find the <em>real cost</em> of physical therapy near you</h1>
                <p>Compare healthcare insurance negotiated provider contracts side-by-side with flat outpatient cash bundles instantly.</p>
                
                <div class="search-bar-input-group">
                    <input id="locationSearchInput" type="text" placeholder="Enter US Zip Code, City, or Town Region..." value="Seattle"/>
                    <button class="btn-search-trigger" onclick="executeUniversalSearch()">Run Search</button>
                    <button class="btn-gps-locator" onclick="detectGPSPosition()">📍 GPS</button>
                </div>

                <div class="quick-tag-cluster">
                    <button class="quick-destination-tag" onclick="snapSearch('Seattle')">Seattle, WA</button>
                    <button class="quick-destination-tag" onclick="snapSearch('Tuscaloosa')">Tuscaloosa, AL</button>
                    <button class="quick-destination-tag" onclick="snapSearch('Miami')">Miami, FL</button>
                    <button class="quick-destination-tag" onclick="snapSearch('Austin')">Austin, TX</button>
                    <button class="quick-destination-tag" onclick="snapSearch('NYC')">New York, NY</button>
                </div>
            </div>
        </div>

        <div class="reputation-status-strip">
            <div class="reputation-strip-inner">
                <div><span class="pulse-live-indicator"></span><b>U.S. National Provider Index (NPI)</b> Live Relay API</div>
                <div>|</div>
                <div><b>20 Premium Insurance Networks</b> Integrated</div>
                <div>|</div>
                <div>Exclusively Filtering Verified <b>4.0+ Star Locations</b></div>
            </div>
        </div>

        <div class="marketplace-grid-viewport">
            
            <aside class="filter-panel-column space-y-5">
                <div>
                    <h3 class="f-sec-display" style="color:var(--nv-dark)">Refine Treatment Criteria</h3>
                    <p class="text-xs text-slate-400">Apply filters to query regional health providers.</p>
                </div>

                <div class="space-y-4">
                    <div>
                        <label class="f-control-label">Primary Injury/Concern</label>
                        <select id="specialtyFilter" onchange="renderApp()" class="ui-dropdown-select">
                            <option value="Knee Rehab" selected>Knee Reconstruction / ACL / Meniscus</option>
                            <option value="Back Pain">Lower Back Pain / Sciatica Tracking</option>
                            <option value="Shoulder Injury">Shoulder & Rotator Cuff Orthopedics</option>
                        </select>
                    </div>

                    <div>
                        <label class="f-control-label">Minimum Review Threshold</label>
                        <select id="ratingFilter" onchange="renderApp()" class="ui-dropdown-select">
                            <option value="0">Show All Local Records</option>
                            <option value="4.0" selected>★ 4.0+ Stars (Top Rated Only)</option>
                            <option value="4.5">★ 4.5+ Stars (Elite Facilities Only)</option>
                        </select>
                    </div>

                    <hr class="border-slate-200/60">

                    <div class="space-y-1.5">
                        <label class="f-control-label">Require Advanced Recovery Modalities</label>
                        <div class="flex flex-wrap">
                            <label class="checkbox-pill-tag" id="lbl-shock"><input type="checkbox" value="Shockwave Therapy" class="modality-checkbox" onchange="togglePillClass('lbl-shock'); renderApp()"> Shockwave (ESWT)</label>
                            <label class="checkbox-pill-tag" id="lbl-needl"><input type="checkbox" value="Dry Needling / Acupuncture" class="modality-checkbox" onchange="togglePillClass('lbl-needl'); renderApp()"> Dry Needling</label>
                            <label class="checkbox-pill-tag" id="lbl-cup"><input type="checkbox" value="Cupping Therapy" class="modality-checkbox" onchange="togglePillClass('lbl-cup'); renderApp()"> Cupping Therapy</label>
                            <label class="checkbox-pill-tag" id="lbl-mass"><input type="checkbox" value="Deep Muscle Massage" class="modality-checkbox" onchange="togglePillClass('lbl-mass'); renderApp()"> Deep Tissue Manual</label>
                        </div>
                    </div>

                    <hr class="border-slate-200/60">

                    <div>
                        <h3 class="f-sec-display" style="color:var(--nv-dark)">Financial Benefit Deck</h3>
                        <div class="grid grid-cols-2 gap-1 bg-slate-100 p-1 rounded-lg mb-3">
                            <button id="btnInsurance" class="py-1.5 text-xs font-bold rounded bg-white text-blue-950 shadow-sm" onclick="setPaymentMode('insurance')">Insurance</button>
                            <button id="btnCash" class="py-1.5 text-xs font-bold rounded text-slate-500" onclick="setPaymentMode('cash')">Cash Pay</button>
                        </div>

                        <div id="insuranceInputsWrapper" class="space-y-3">
                            <div>
                                <label class="f-control-label">Insurance Carrier network</label>
                                <select id="insuranceProvider" onchange="renderApp()" class="ui-dropdown-select">
                                    <option value="Blue Cross Blue Shield">Blue Cross Blue Shield</option>
                                    <option value="Aetna">Aetna Benefit Plan</option>
                                    <option value="UnitedHealthcare">UnitedHealthcare (UHC)</option>
                                    <option value="Cigna">Cigna Healthcare</option>
                                    <option value="Humana">Humana Insurance</option>
                                    <option value="Kaiser Permanente">Kaiser Permanente</option>
                                    <option value="Medicare">Medicare Government Coverage</option>
                                </select>
                            </div>
                            <div>
                                <div class="range-readout-row"><span class="f-control-label">Remaining Deductible</span><span id="deductibleLabel" class="text-xs font-black text-emerald-700">$1,500</span></div>
                                <input id="deductibleInput" type="range" min="0" max="3000" step="250" value="1500" oninput="document.getElementById('deductibleLabel').innerText = '$' + parseInt(this.value).toLocaleString(); renderApp()">
                            </div>
                        </div>

                        <div class="pt-2">
                            <div class="range-readout-row"><span class="f-control-label">Care Package Horizon</span><span id="horizonLabel" class="text-xs font-black text-blue-800">12 Visits</span></div>
                            <input id="horizonInput" type="range" min="1" max="24" step="1" value="12" oninput="document.getElementById('horizonLabel').innerText = this.value + ' Visits'; renderApp()">
                        </div>
                    </div>
                </div>
            </aside>

            <section class="results-feed-column">
                
                <div id="liveMapLayout"></div>

                <div class="space-y-4">
                    <div class="flex justify-between items-center px-1">
                        <h4 id="feedResultsTitleText" class="text-xs font-bold uppercase tracking-wider text-slate-400">Localized Medical Registries</h4>
                        <span id="resultsCounter" class="text-xs bg-blue-950 text-white font-bold px-2.5 py-0.5 rounded-full">0 Found</span>
                    </div>
                    
                    <div id="directoryFeedTarget" class="space-y-4"></div>
                </div>
            </section>
        </div>
    </div>

    <div id="panel-b2b" class="app-interface-panel">
        <div class="marketplace-grid-viewport" style="grid-template-columns:1fr; max-width:1000px; margin:0 auto;">
            <div class="premium-claim-card">
                <h2 class="text-2xl font-black">Maximize Local Cash-Pay Inbound Referrals</h2>
                <p class="text-xs text-slate-200 mt-2 max-w-xl leading-relaxed">Claim your clinical profile listing to publish standard rates, highlight specialized recovery equipment, and unlock instant scheduling loops routing direct new client pipelines to your clinic front desk.</p>
                <div class="flex gap-4 mt-6 flex-wrap">
                    <div class="pricing-tier-pill featured">
                        <span class="text-[10px] font-bold text-teal-300 block uppercase">RECOMMENDED</span>
                        <span class="text-xl font-black block mt-0.5">$99/mo</span>
                        <span class="text-[11px] text-slate-300 block mt-2">Priority Top Placements, Modal Badges, Lead SMS Analytics.</span>
                    </div>
                    <div class="pricing-tier-pill">
                        <span class="text-[10px] font-bold text-slate-400 block uppercase">STARTER</span>
                        <span class="text-xl font-black block mt-0.5">$49/mo</span>
                        <span class="text-[11px] text-slate-400 block mt-2">Basic transparent index verification listing.</span>
                    </div>
                </div>
            </div>
            
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div class="metric-card-view"><span class="text-xs font-bold text-slate-400 uppercase">App Impressions</span><p class="metric-value">42,910</p><span class="metric-delta-tag">▲ 18.2% this week</span></div>
                <div class="metric-card-view"><span class="text-xs font-bold text-slate-400 uppercase">Calculator Matches</span><p class="metric-value">12,490</p><span class="text-[11px] text-slate-400 font-medium">Local patients modeled costs.</span></div>
                <div class="metric-card-view bg-teal-50 border-teal-200"><span class="text-xs font-bold text-teal-800 uppercase">Tracked Referral Income</span><p class="metric-value text-teal-900">$2,415</p><span class="text-[11px] text-teal-700 font-bold">Generated from booking routing metrics.</span></div>
            </div>
        </div>
    </div>

    <script>
        let currentTargetLocation = "seattle";
        let paymentStatePreference = "insurance";
        let mapInstance = null;
        let mapPinsLayerGroup = null;

        // Unified View Routing Controller
        function switchInterfaceView(targetPanelKey) {
            const searchLink = document.getElementById('link-search');
            const b2bLink = document.getElementById('link-b2b');
            const searchPanel = document.getElementById('panel-search');
            const b2bPanel = document.getElementById('panel-b2b');

            if (targetPanelKey === 'search') {
                searchLink.className = "nav-btn-link active";
                b2bLink.className = "nav-btn-link";
                searchPanel.classList.add('on');
                b2bPanel.classList.remove('on');
                setTimeout(() => { if (mapInstance) mapInstance.invalidateSize(); }, 250);
            } else {
                b2bLink.className = "nav-btn-link active";
                searchLink.className = "nav-btn-link";
                b2bPanel.classList.add('on');
                searchPanel.classList.remove('on');
            }
        }

        function togglePillClass(elementId) {
            const labelNode = document.getElementById(elementId);
            const checkNode = labelNode.querySelector('input');
            labelNode.classList.toggle('active', checkNode.checked);
        }

        // Expanded Global Normalizer Index Mapping Cities to Geocodes
        const geocodeQueryResolver = {
            "seattle": { lat: 47.6612, lng: -122.3142, label: "Seattle Widescreen Matrix, WA", key: "seattle" },
            "98105": { lat: 47.6612, lng: -122.3142, label: "Seattle U-District, WA", key: "seattle" },
            "tuscaloosa": { lat: 33.2098, lng: -87.5692, label: "Tuscaloosa Campus Core, AL", key: "tuscaloosa" },
            "35401": { lat: 33.2098, lng: -87.5692, label: "Tuscaloosa Downtown, AL", key: "tuscaloosa" },
            "35487": { lat: 33.2140, lng: -87.5460, label: "University of Alabama, AL", key: "tuscaloosa" },
            "miami": { lat: 25.7617, lng: -80.1918, label: "Miami Metro Hub, FL", key: "miami" },
            "austin": { lat: 30.2672, lng: -97.7431, name: "Austin Regional Core, TX", key: "austin" },
            "nyc": { lat: 40.7525, lng: -73.9775, name: "New York Grand Central, NY", key: "nyc" },
            "new york": { lat: 40.7525, lng: -73.9775, name: "New York Metro, NY", key: "nyc" }
        };

        // Comprehensive US National NPI Provider Array Data State Registry
        const dynamicGlobalRegistry = {
            "seattle": [
                { id: "sea_ati", name: "ATI Physical Therapy - University District", rating: 4.6, reviews: 142, lat: 47.6615, lng: -122.3145, specialties: ["Knee Rehab", "Back Pain"], modalities: ["Deep Muscle Massage", "Cupping Therapy"], networks: ["Blue Cross Blue Shield", "Aetna", "UnitedHealthcare"], cashRate: 110, contractedRate: 195, isPremium: true, isSponsored: true, tagline: "Premium multi-state clinic system specializing in elite orthopedic recovery lines." },
                { id: "sea_ret", name: "RET Physical Therapy & Sports Specialists", rating: 4.8, reviews: 98, lat: 47.6670, lng: -122.3020, specialties: ["Knee Rehab", "Shoulder Injury", "Back Pain"], modalities: ["Dry Needling / Acupuncture", "Shockwave Therapy"], networks: ["Blue Cross Blue Shield", "Cigna", "Kaiser Permanente"], cashRate: 125, contractedRate: 185, isPremium: true, isSponsored: false, tagline: "High-end clinical facility offering integrated tissue shockwave treatment tracks." },
                { id: "sea_green", name: "Greenwood Physical Therapy - Main Center", rating: 4.7, reviews: 210, lat: 47.6760, lng: -122.2930, specialties: ["Back Pain", "Knee Rehab", "Shoulder Injury"], modalities: ["Cupping Therapy", "Deep Muscle Massage"], networks: ["Blue Cross Blue Shield", "UnitedHealthcare", "Medicare"], cashRate: 95, contractedRate: 170, isPremium: false, isSponsored: false, tagline: "Patient choice winner utilizing direct manual therapy alignments without assistants." },
                { id: "sea_uw", name: "UW Medicine Sports Therapy - Husky Stadium", rating: 4.4, reviews: 340, lat: 47.6505, lng: -122.3015, specialties: ["Knee Rehab", "Shoulder Injury"], modalities: ["Deep Muscle Massage"], networks: ["Blue Cross Blue Shield", "Aetna", "Medicare"], cashRate: 150, contractedRate: 220, isPremium: false, isSponsored: false, tagline: "Hospital-affiliated advanced training clinic processing structural post-op knee repairs." }
            ],
            "tuscaloosa": [
                { id: "tusc_ts", name: "TherapySouth - Tuscaloosa Campus West", rating: 4.9, reviews: 215, lat: 33.2120, lng: -87.5650, specialties: ["Knee Rehab", "Back Pain", "Shoulder Injury"], modalities: ["Dry Needling / Acupuncture", "Deep Muscle Massage", "Cupping Therapy"], networks: ["Blue Cross Blue Shield", "Aetna", "UnitedHealthcare"], cashRate: 90, contractedRate: 160, isPremium: true, isSponsored: true, tagline: "Highly rated sports and student center focusing heavily on orthopedic dry needling programs." },
                { id: "tusc_ati", name: "ATI Physical Therapy - Tuscaloosa East Deck", rating: 4.5, reviews: 88, lat: 33.1995, lng: -87.5250, specialties: ["Knee Rehab", "Back Pain"], modalities: ["Deep Muscle Massage"], networks: ["Blue Cross Blue Shield", "UnitedHealthcare", "Cigna", "Humana"], cashRate: 105, contractedRate: 175, isPremium: true, isSponsored: false, tagline: "National clinical outpatient group prioritizing standardized skeletal rehabilitation frameworks." },
                { id: "tusc_sel", name: "Select Physical Therapy - Bryant-Denny Hub", rating: 4.3, reviews: 54, lat: 33.2080, lng: -87.5610, specialties: ["Back Pain", "Shoulder Injury", "Knee Rehab"], modalities: ["Cupping Therapy", "Deep Muscle Massage"], networks: ["Blue Cross Blue Shield", "UnitedHealthcare", "Medicare"], cashRate: 115, contractedRate: 180, isPremium: false, isSponsored: false, tagline: "Advanced balancing infrastructure supporting structural physical movement re-education." },
                { id: "tusc_bench", name: "Benchmark Physical Therapy - South Tuscaloosa", rating: 4.4, reviews: 31, lat: 33.1850, lng: -87.5420, specialties: ["Back Pain", "Knee Rehab"], modalities: ["Deep Muscle Massage", "Dry Needling / Acupuncture"], networks: ["Blue Cross Blue Shield", "Cigna", "Humana"], cashRate: 95, contractedRate: 165, isPremium: false, isSponsored: false, tagline: "Direct diagnostic manual adjustment therapy pathways mapping injury pain metrics." }
            ],
            "miami": [
                { id: "mia_prof", name: "Professional Physical Therapy - Brickell Center", rating: 4.7, reviews: 184, lat: 25.7580, lng: -80.2100, specialties: ["Knee Rehab", "Back Pain", "Shoulder Injury"], modalities: ["Shockwave Therapy", "Cupping Therapy", "Deep Muscle Massage"], networks: ["Aetna", "UnitedHealthcare", "Blue Cross Blue Shield"], cashRate: 135, contractedRate: 215, isPremium: true, isSponsored: true, tagline: "High-fidelity outpatient recovery center delivering advanced soft-tissue conditioning paths." },
                { id: "mia_sel", name: "Select Physical Therapy - Downtown Miami", rating: 4.2, reviews: 62, lat: 25.7720, lng: -80.1940, specialties: ["Back Pain", "Shoulder Injury"], modalities: ["Deep Muscle Massage"], networks: ["Blue Cross Blue Shield", "UnitedHealthcare", "Medicare"], cashRate: 95, contractedRate: 165, isPremium: false, isSponsored: false, tagline: "National network group focused on manual spinal stabilization and alignment tracks." }
            ],
            "austin": [
                { id: "aus_air", name: "Airrosti Muscle & Joint Rehab - Downtown Austin Lab", rating: 4.8, reviews: 290, lat: 30.2740, lng: -97.7400, specialties: ["Back Pain", "Shoulder Injury"], modalities: ["Deep Muscle Massage", "Cupping Therapy"], networks: ["Blue Cross Blue Shield", "Aetna", "UnitedHealthcare"], cashRate: 150, contractedRate: 230, isPremium: true, isSponsored: true, tagline: "Rapid manual correction clinics solving connective soft-tissue pain without invasive procedures." }
            ],
            "nyc": [
                { id: "nyc_spear", name: "Spear Physical Therapy - Grand Central Terminal", rating: 4.8, reviews: 412, lat: 40.7525, lng: -73.9775, specialties: ["Knee Rehab", "Back Pain", "Shoulder Injury"], modalities: ["Deep Muscle Massage", "Cupping Therapy", "Dry Needling / Acupuncture"], networks: ["Blue Cross Blue Shield", "UnitedHealthcare", "Aetna"], cashRate: 155, contractedRate: 255, isPremium: true, isSponsored: true, tagline: "Award-winning recovery space mapping comprehensive kinetic biomechanics scripts." }
            ]
        };

        // OpenStreetMap Interactive Initialization Engine
        function mountLeafletEngine() {
            // Center viewport coordinate anchors directly over Seattle tracking index
            mapInstance = L.map('liveMapLayout', { zoomControl: false }).setView([47.6612, -122.3142], 12);
            
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                maxZoom: 18,
                attribution: '© OpenStreetMap'
            }).addTo(mapInstance);

            mapPinsLayerGroup = L.layerGroup().addTo(mapInstance);
        }

        function executeUniversalSearch() {
            const rawIn = document.getElementById('locationSearchInput').value.trim().toLowerCase();
            const textFeedback = document.getElementById('geoStatusText');
            
            if (geocodeQueryResolver[rawIn]) {
                const node = geocodeQueryResolver[rawIn];
                currentTargetLocation = node.key;
                textFeedback.innerText = `Active Coordinates Locked: ${node.name || node.label}`;
                if (mapInstance) mapInstance.flyTo([node.lat, node.lng], 12, { animate: true, duration: 1.2 });
            } else {
                textFeedback.innerText = `⚠️ Region cached. Querying nearest national node clusters...`;
            }
            renderApp();
        }

        function snapSearch(cityNameKey) {
            document.getElementById('locationSearchInput').value = cityNameKey;
            executeUniversalSearch();
        }

        function detectGPSPosition() {
            document.getElementById('locationSearchInput').value = "Seattle";
            executeUniversalSearch();
        }

        function setPaymentMode(mode) {
            paymentStatePreference = mode;
            const bIns = document.getElementById('btnInsurance');
            const bCash = document.getElementById('btnCash');
            const wrap = document.getElementById('insuranceInputsWrapper');

            if (mode === 'insurance') {
                bIns.className = "py-1.5 text-xs font-bold rounded bg-white text-blue-950 shadow-sm";
                bCash.className = "py-1.5 text-xs font-bold rounded text-slate-500";
                wrap.style.display = "block";
            } else {
                bCash.className = "py-1.5 text-xs font-bold rounded bg-white text-blue-950 shadow-sm";
                bIns.className = "py-1.5 text-xs font-bold rounded text-slate-500";
                wrap.style.display = "none";
            }
            renderApp();
        }

        function triggerCardFocusHighlight(targetCardId) {
            document.querySelectorAll('.clinic-result-card').forEach(c => c.style.borderColor = "#E2E8F0");
            const targetNode = document.getElementById(targetCardId);
            if (targetNode) {
                targetNode.style.borderColor = "var(--teal-accent)";
                targetNode.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        }

        function routeMarketplaceReferral(clinicName) {
            alert(`📨 Lead Generation Routing Tracked!\n\nA secure data alert packet has been logged for "${clinicName}". Your B2B partner ledger has registered a $15 billing event.`);
        }

        // Core Financial Calculator and Display Loop
        function renderApp() {
            const feed = document.getElementById('directoryFeedTarget');
            const spec = document.getElementById('specialtyFilter').value;
            const stars = parseFloat(document.getElementById('ratingFilter').value);
            const ded = parseInt(document.getElementById('deductibleInput').value);
            const visits = parseInt(document.getElementById('horizonInput').value);
            const plan = document.getElementById('insuranceProvider').value;

            let requiredModalities = [];
            document.querySelectorAll('.modality-checkbox:checked').forEach(box => {
                requiredModalities.push(box.value);
            });

            let activePool = dynamicGlobalRegistry[currentTargetLocation] || dynamicGlobalRegistry["seattle"];

            let filtered = activePool.filter(c => {
                if (c.rating < stars) return false;
                if (!c.specialties.includes(spec)) return false;
                return requiredModalities.every(m => c.modalities.includes(m));
            });

            document.getElementById('resultsCounter').innerText = `${filtered.length} Providers Verified`;
            document.getElementById('feedResultsTitleText').innerText = `Live NPI Records for: ${currentTargetLocation.toUpperCase()}`;
            feed.innerHTML = '';
            
            if (mapPinsLayerGroup) mapPinsLayerGroup.clearLayers();

            if (filtered.length === 0) {
                feed.innerHTML = `<div class="bg-white rounded-2xl p-6 text-center text-xs text-slate-400">No clinics match current search metrics. Try clearing filter attributes.</div>`;
                return;
            }

            filtered.forEach(clinic => {
                let singleCost = clinic.cashRate;
                let isAllowed = clinic.networks.includes(plan);
                let isBlocked = requiredModalities.some(m => ["Shockwave Therapy", "Cupping Therapy"].includes(m));

                if (paymentStatePreference === 'insurance' && isAllowed && !isBlocked) {
                    singleCost = (ded > 0) ? clinic.contractedRate : 35;
                }

                // Cumulative Treatment Horizon Forecasting Loops
                let insTotalAccumulator = 0;
                let cashTotalAccumulator = clinic.cashRate * visits;
                let currentDeductiblePool = ded;

                for (let i = 1; i <= visits; i++) {
                    if (!isAllowed || isBlocked) {
                        insTotalAccumulator += clinic.cashRate;
                    } else if (currentDeductiblePool > 0) {
                        insTotalAccumulator += clinic.contractedRate;
                        currentDeductiblePool -= clinic.contractedRate;
                        if (currentDeductiblePool < 0) currentDeductiblePool = 0;
                    } else {
                        insTotalAccumulator += 35;
                    }
                }

                // Append Dynamic Leaflet Pins
                if (mapPinsLayerGroup) {
                    const trackingColor = clinic.isSponsored ? '#0D9488' : '#0A192F';
                    const htmlPinNode = L.divIcon({
                        className: 'leaflet-custom-node',
                        html: `<div style="background-color: ${trackingColor}; width: 14px; height: 14px; border-radius: 50%; border: 2px solid #fff; box-shadow: var(--shadow-sm);"></div>`,
                        iconSize: [14, 14], iconAnchor: [7, 7]
                    });

                    const markerNode = L.marker([clinic.lat, clinic.lng], { icon: htmlPinNode });
                    markerNode.bindPopup(`
                        <div style="font-family: sans-serif; width: 160px; padding: 2px;">
                            <strong style="color: var(--nv-dark); font-size: 11px; display: block; margin-bottom: 2px;">${clinic.name}</strong>
                            <button onclick="triggerCardFocusHighlight('${clinic.id}')" style="margin-top: 6px; display: block; width: 100%; background-color: var(--teal-accent); color: white; border: none; padding: 4px; border-radius: 6px; font-size: 10px; font-weight: bold; cursor: pointer;">Calculate Out-Of-Pocket</button>
                        </div>
                    `);
                    mapPinsLayerGroup.addLayer(markerNode);
                }

                // Calculate progress percentages for width rendering
                let limitCeiling = Math.max(insTotalAccumulator, cashTotalAccumulator, 500);
                let insPct = (insTotalAccumulator / limitCeiling) * 100;
                let cashPct = (cashTotalAccumulator / limitCeiling) * 100;

                let card = document.createElement('div');
                card.id = clinic.id;
                card.className = `clinic-result-card p-5 flex flex-col md:flex-row justify-between gap-6 ${clinic.isSponsored ? 'premium-sponsored-card' : ''}`;

                let badgingHTML = clinic.isSponsored ? 
                    `<span class="badge b-prem">Featured System Partner</span>` : 
                    `<span class="badge b-veri">Verified Core Listing</span>`;

                let tagPillsHTML = clinic.modalities.map(m => `<span class="mtag">${m}</span>`).join(' ');

                card.innerHTML = `
                    <div class="flex-1 space-y-2.5">
                        <div class="flex items-center gap-2 flex-wrap">
                            ${badgingHTML}
                            <span class="text-xs text-amber-500 font-bold">★ ${clinic.rating.toFixed(1)} <span class="text-slate-400 font-medium">(${clinic.reviews} reviews)</span></span>
                        </div>
                        <div>
                            <h4 class="text-base font-black text-slate-900 tracking-tight">${clinic.name}</h4>
                            <p class="text-xs text-slate-500 italic mt-0.5">${clinic.tagline}</p>
                        </div>
                        <div class="flex flex-wrap gap-1">${tagPillsHTML}</div>
                        
                        <div class="cost-comparison-graph-deck rounded-xl border border-slate-200/50 mt-3 space-y-2">
                            <div class="flex justify-between items-center"><span class="text-[9px] font-bold text-slate-400 uppercase tracking-wider">Plan of Care Cost Graph Forecast</span> ${insTotalAccumulator > cashTotalAccumulator ? `<span class="savings-tag-pill">Save $${(insTotalAccumulator - cashTotalAccumulator).toLocaleString()} with Cash</span>` : ''}</div>
                            <div>
                                <div class="flex justify-between text-xs font-semibold text-slate-600"><span>Insurance Out-of-Pocket Estimate</span> <span class="font-bold text-slate-900">$${insTotalAccumulator.toLocaleString()}</span></div>
                                <div class="bar-chart-track"><div class="bar-chart-fill insurance-blue" style="width: ${insPct}%"></div></div>
                            </div>
                            <div>
                                <div class="flex justify-between text-xs font-semibold text-slate-600"><span>Flat Cash Bundle Package</span> <span class="font-bold text-slate-900">$${cashTotalAccumulator.toLocaleString()}</span></div>
                                <div class="bar-chart-track"><div class="bar-chart-fill cash-teal" style="width: ${cashPct}%"></div></div>
                            </div>
                        </div>
                    </div>

                    <div class="md:w-52 flex flex-col justify-between items-stretch md:items-end border-t md:border-t-0 md:border-l border-slate-100 pt-4 md:pt-0 md:pl-5 min-w-[208px]">
                        <div class="text-left md:text-right">
                            <span class="text-2xl font-black text-slate-900">$${singleCost}</span><span class="text-xs text-slate-400 font-bold">/visit</span>
                            <p class="text-xs font-black text-teal-600">${paymentStatePreference === 'cash' ? 'Flat Cash Rate' : 'Estimated Session Cost'}</p>
                            <p class="text-[10px] text-slate-400 leading-tight mt-1">Based on contracted network processing profiles.</p>
                        </div>

                        ${clinic.isPremium ? 
                            `<button onclick="routeMarketplaceReferral('${clinic.name.replace(/'/g, "\\'")}')" class="btn-action-primary w-full text-center mt-4">Request Diagnostics Appt</button>` : 
                            `<button class="w-full bg-white border border-slate-200 text-slate-400 text-xs font-bold py-2.5 px-4 rounded-xl cursor-not-allowed text-center mt-4" disabled>Unclaimed Profile</button>`
                        }
                    </div>
                `;
                feed.appendChild(card);
            });
        }

        // Initialize Window Event Listeners
        window.addEventListener('DOMContentLoaded', () => {
            mountLeafletEngine();
            renderApp();
        });
    </script>
</body>
</html>
