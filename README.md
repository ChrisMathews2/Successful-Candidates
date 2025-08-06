# Successful-Candidates
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Auckland Council 2025 Election Scenario Planner</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #0a0a1a 0%, #1a1a3e 100%);
            color: #e0e0e0;
            min-height: 100vh;
            overflow-x: hidden;
        }
        
        .container {
            max-width: 1600px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            text-align: center;
            padding: 30px 0;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 20px;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        h1 {
            font-size: 2.5em;
            background: linear-gradient(45deg, #00ffff, #ff00ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 1.1em;
            color: #b0b0b0;
        }
        
        .main-layout {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .sidebar {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 15px;
            padding: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            height: fit-content;
            position: sticky;
            top: 20px;
        }
        
        .content-area {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 15px;
            padding: 25px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .scenario-controls {
            margin-bottom: 25px;
        }
        
        .scenario-select {
            width: 100%;
            padding: 10px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 8px;
            color: #fff;
            margin-bottom: 15px;
            cursor: pointer;
        }
        
        .btn {
            padding: 10px 20px;
            background: linear-gradient(45deg, #00ffff, #ff00ff);
            border: none;
            border-radius: 25px;
            color: #000;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 5px;
            display: inline-block;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(0, 255, 255, 0.4);
        }
        
        .btn-secondary {
            background: rgba(0, 255, 255, 0.2);
            border: 1px solid rgba(0, 255, 255, 0.5);
            color: #00ffff;
        }
        
        .btn-danger {
            background: rgba(255, 0, 0, 0.2);
            border: 1px solid rgba(255, 0, 0, 0.5);
            color: #ff6666;
        }
        
        .ward-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .ward-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 20px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }
        
        .ward-card.modified {
            border-color: rgba(255, 255, 0, 0.5);
            box-shadow: 0 0 20px rgba(255, 255, 0, 0.2);
        }
        
        .ward-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .ward-name {
            font-size: 1.2em;
            font-weight: 600;
            color: #00ffff;
        }
        
        .seats-info {
            background: rgba(255, 255, 255, 0.1);
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 0.85em;
            color: #ffcc00;
        }
        
        .winner-slot {
            background: rgba(0, 255, 0, 0.1);
            border: 1px solid rgba(0, 255, 0, 0.3);
            border-radius: 8px;
            padding: 12px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .winner-info {
            flex: 1;
        }
        
        .winner-name {
            font-weight: 600;
            color: #66ff66;
            margin-bottom: 3px;
        }
        
        .winner-affiliation {
            font-size: 0.85em;
            color: #b0b0b0;
        }
        
        .change-btn {
            padding: 5px 12px;
            background: rgba(255, 165, 0, 0.2);
            border: 1px solid rgba(255, 165, 0, 0.5);
            border-radius: 20px;
            color: #ffa500;
            font-size: 0.85em;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .change-btn:hover {
            background: rgba(255, 165, 0, 0.3);
            transform: scale(1.05);
        }
        
        .candidate-selector {
            margin-top: 10px;
            display: none;
        }
        
        .candidate-select {
            width: 100%;
            padding: 8px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 6px;
            color: #fff;
            margin-bottom: 8px;
        }
        
        .council-summary {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 15px;
            padding: 25px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            margin-top: 30px;
        }
        
        .summary-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .summary-card {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0.02));
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .summary-number {
            font-size: 2em;
            font-weight: bold;
            background: linear-gradient(45deg, #00ffff, #ff00ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .summary-label {
            color: #b0b0b0;
            font-size: 0.9em;
            margin-top: 5px;
        }
        
        .affiliation-breakdown {
            margin-top: 20px;
        }
        
        .affiliation-bar {
            display: flex;
            height: 40px;
            border-radius: 20px;
            overflow: hidden;
            margin: 15px 0;
            background: rgba(255, 255, 255, 0.05);
        }
        
        .affiliation-segment {
            display: flex;
            align-items: center;
            justify-content: center;
            color: #000;
            font-weight: 600;
            font-size: 0.85em;
            transition: all 0.3s ease;
        }
        
        .affiliation-legend {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 10px;
        }
        
        .legend-item {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9em;
        }
        
        .legend-color {
            width: 20px;
            height: 20px;
            border-radius: 4px;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(5px);
            z-index: 1000;
        }
        
        .modal-content {
            position: relative;
            background: linear-gradient(135deg, #1a1a2e, #0a0a1a);
            margin: 50px auto;
            padding: 30px;
            width: 90%;
            max-width: 600px;
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            max-height: 80vh;
            overflow-y: auto;
        }
        
        .close {
            position: absolute;
            top: 15px;
            right: 20px;
            font-size: 30px;
            cursor: pointer;
            color: #fff;
            transition: all 0.3s ease;
        }
        
        .close:hover {
            color: #ff00ff;
            transform: rotate(90deg);
        }
        
        .candidate-list {
            margin-top: 20px;
        }
        
        .candidate-option {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            padding: 12px;
            margin-bottom: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .candidate-option:hover {
            background: rgba(255, 255, 255, 0.08);
            border-color: rgba(0, 255, 255, 0.5);
            transform: translateX(5px);
        }
        
        .candidate-details {
            flex: 1;
        }
        
        .candidate-option-name {
            font-weight: 600;
            color: #fff;
            margin-bottom: 3px;
        }
        
        .candidate-option-affiliation {
            font-size: 0.85em;
            color: #b0b0b0;
        }
        
        .select-btn {
            padding: 6px 15px;
            background: rgba(0, 255, 0, 0.2);
            border: 1px solid rgba(0, 255, 0, 0.5);
            border-radius: 20px;
            color: #66ff66;
            font-size: 0.85em;
            cursor: pointer;
        }
        
        .scenario-name-input {
            width: 100%;
            padding: 10px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 8px;
            color: #fff;
            margin-bottom: 15px;
        }
        
        .comparison-view {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }
        
        .comparison-column {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 12px;
            padding: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .comparison-header {
            font-size: 1.1em;
            font-weight: 600;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .difference-indicator {
            background: rgba(255, 255, 0, 0.2);
            border: 1px solid rgba(255, 255, 0, 0.5);
            border-radius: 6px;
            padding: 8px;
            margin: 10px 0;
            color: #ffff00;
            font-size: 0.9em;
        }
        
        @media (max-width: 1024px) {
            .main-layout {
                grid-template-columns: 1fr;
            }
            
            .sidebar {
                position: static;
            }
            
            .ward-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Auckland Council 2025 Election Scenario Planner</h1>
            <p class="subtitle">Model different election outcomes and council compositions</p>
        </header>
        
        <div class="main-layout">
            <div class="sidebar">
                <div class="scenario-controls">
                    <h3 style="color: #00ffff; margin-bottom: 15px;">Scenarios</h3>
                    <select class="scenario-select" id="scenarioSelect" onchange="loadScenario()">
                        <option value="baseline">Baseline Prediction</option>
                    </select>
                    
                    <button class="btn btn-secondary" onclick="saveCurrentScenario()" style="width: 100%; margin: 10px 0;">Save Current Scenario</button>
                    <button class="btn btn-secondary" onclick="createNewScenario()" style="width: 100%; margin: 10px 0;">New Scenario</button>
                    <button class="btn btn-secondary" onclick="compareScenarios()" style="width: 100%; margin: 10px 0;">Compare Scenarios</button>
                    <button class="btn btn-danger" onclick="deleteScenario()" style="width: 100%; margin: 10px 0;">Delete Scenario</button>
                </div>
                
                <div style="margin-top: 30px;">
                    <h4 style="color: #00ffff; margin-bottom: 10px;">Quick Stats</h4>
                    <div style="background: rgba(255, 255, 255, 0.05); padding: 15px; border-radius: 8px;">
                        <div style="margin-bottom: 10px;">
                            <div style="color: #b0b0b0; font-size: 0.85em;">Total Councillors</div>
                            <div style="font-size: 1.5em; color: #00ffff; font-weight: bold;">20</div>
                        </div>
                        <div style="margin-bottom: 10px;">
                            <div style="color: #b0b0b0; font-size: 0.85em;">Wards</div>
                            <div style="font-size: 1.5em; color: #ff00ff; font-weight: bold;">13</div>
                        </div>
                        <div>
                            <div style="color: #b0b0b0; font-size: 0.85em;">Modified Wards</div>
                            <div style="font-size: 1.5em; color: #ffcc00; font-weight: bold;" id="modifiedCount">0</div>
                        </div>
                    </div>
                </div>
                
                <div style="margin-top: 30px;">
                    <h4 style="color: #00ffff; margin-bottom: 10px;">Actions</h4>
                    <button class="btn" onclick="exportScenario()" style="width: 100%; margin: 5px 0;">Export Results</button>
                    <button class="btn" onclick="printScenario()" style="width: 100%; margin: 5px 0;">Print Report</button>
                    <button class="btn" onclick="resetToBaseline()" style="width: 100%; margin: 5px 0;">Reset to Baseline</button>
                </div>
            </div>
            
            <div class="content-area">
                <h2 style="color: #00ffff; margin-bottom: 20px;">Ward Council Predictions</h2>
                <div id="wardGrid" class="ward-grid">
                    <!-- Ward cards will be populated here -->
                </div>
                
                <div class="council-summary">
                    <h2 style="color: #00ffff; margin-bottom: 20px;">Council Composition Summary</h2>
                    
                    <div class="summary-grid" id="summaryGrid">
                        <!-- Summary cards will be populated here -->
                    </div>
                    
                    <div class="affiliation-breakdown">
                        <h3 style="color: #00ffff; margin-bottom: 15px;">Political Affiliation Breakdown</h3>
                        <div class="affiliation-bar" id="affiliationBar">
                            <!-- Affiliation segments will be populated here -->
                        </div>
                        <div class="affiliation-legend" id="affiliationLegend">
                            <!-- Legend items will be populated here -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Candidate Selection Modal -->
    <div id="candidateModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeCandidateModal()">&times;</span>
            <h2 style="color: #00ffff; margin-bottom: 20px;">Select Councillor for <span id="modalWardName"></span></h2>
            <p style="color: #b0b0b0; margin-bottom: 15px;">Seat <span id="modalSeatNumber"></span></p>
            <div class="candidate-list" id="candidateList">
                <!-- Candidates will be populated here -->
            </div>
        </div>
    </div>
    
    <!-- Save Scenario Modal -->
    <div id="saveModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeSaveModal()">&times;</span>
            <h2 style="color: #00ffff; margin-bottom: 20px;">Save Scenario</h2>
            <input type="text" class="scenario-name-input" id="scenarioNameInput" placeholder="Enter scenario name...">
            <button class="btn" onclick="confirmSaveScenario()">Save Scenario</button>
            <button class="btn btn-secondary" onclick="closeSaveModal()">Cancel</button>
        </div>
    </div>
    
    <script>
        // Ward data with candidates
        const wardData = {
            "Albany Ward": {
                seats: 2,
                candidates: [
                    { name: "BLAIR, Callum", affiliation: "Independent" },
                    { name: "BROWN, Gary Martyn", affiliation: "Fix Auckland" },
                    { name: "DAVEY, Dylan Peter", affiliation: "" },
                    { name: "MCCALLUM, John Stockan William", affiliation: "" },
                    { name: "MILLS, Samuel Raymond", affiliation: "ACT Local" },
                    { name: "PARKER, Kyle Matthew", affiliation: "" },
                    { name: "SHORT, Victoria", affiliation: "Fix Auckland" },
                    { name: "WALKER, Wayne Desmond", affiliation: "Affiliation under review" },
                    { name: "WATSON, John", affiliation: "Putting People First" }
                ]
            },
            "Albert-Eden-Puketāpapa Ward": {
                seats: 2,
                candidates: [
                    { name: "CALVERT, Jacob", affiliation: "" },
                    { name: "CLARKE, Samuel", affiliation: "Independent" },
                    { name: "FAIREY, Julie", affiliation: "City Vision" },
                    { name: "FLETCHER, Christine Elizabeth", affiliation: "C&R - Communities and Residents" },
                    { name: "PERVAN, Mark Michael", affiliation: "Affiliation under review" },
                    { name: "SUN, Paul", affiliation: "Independent" },
                    { name: "TURNER, Jon", affiliation: "City Vision" },
                    { name: "ZWARTZ, Matt", affiliation: "" }
                ]
            },
            "Franklin Ward": {
                seats: 1,
                candidates: [
                    { name: "BAKER, Andy", affiliation: "Team Franklin" },
                    { name: "GREEN, Dene William", affiliation: "ACT Local" },
                    { name: "THOMAS, Leslie Russell", affiliation: "Independent" }
                ]
            },
            "Howick Ward": {
                seats: 2,
                candidates: [
                    { name: "BURNS, Bo Pamela Andrea Peterson", affiliation: "" },
                    { name: "DAHCHE, Ali", affiliation: "ACT Local" },
                    { name: "HILL, Stephen", affiliation: "" },
                    { name: "JENSEN, Barry", affiliation: "" },
                    { name: "LIGHT, Damian", affiliation: "Independent" },
                    { name: "SENILOLI, Leanne", affiliation: "" },
                    { name: "WILLIAMSON, Maurice", affiliation: "Independent" },
                    { name: "YOUNG, Paul", affiliation: "Independent" }
                ]
            },
            "Manukau Ward": {
                seats: 2,
                candidates: [
                    { name: "AH-VOA, Carol", affiliation: "" },
                    { name: "DEVOE, Henrietta", affiliation: "ACT Local" },
                    { name: "FILIPAINA, Alf", affiliation: "Labour" },
                    { name: "FULI, Lotu", affiliation: "Labour" },
                    { name: "HAU, Vicky", affiliation: "Fix Auckland" },
                    { name: "HUGHES, Christopher Stephen", affiliation: "Independent" },
                    { name: "MEALAMU, Luke Dwaine", affiliation: "Fix Auckland" },
                    { name: "NELSON, Swanie", affiliation: "" },
                    { name: "TURNER, Malcolm Mu Sakaria Harry", affiliation: "Affiliation under review" }
                ]
            },
            "Manurewa-Papakura Ward": {
                seats: 2,
                candidates: [
                    { name: "ALLAN, Joseph", affiliation: "#LoveManurewaPapakura" },
                    { name: "ARCHIBALD, Glenn William", affiliation: "Independent" },
                    { name: "CUNNINGHAM-MARINO, Angela", affiliation: "#LoveManurewaPapakura" },
                    { name: "KERR, Karin Elizabeth", affiliation: "Independent" },
                    { name: "NEWMAN, Daniel", affiliation: "Manurewa-Papakura Action Team" },
                    { name: "WINIATA, Matt", affiliation: "Manurewa-Papakura Action Team" },
                    { name: "WINTERSTEIN, Tofa", affiliation: "" }
                ]
            },
            "Maungakiekie-Tāmaki Ward": {
                seats: 1,
                candidates: [
                    { name: "ALCOCK, John Ronald", affiliation: "" },
                    { name: "BARTLEY, Josephine Ruth", affiliation: "Labour" },
                    { name: "ELLIOTT, Tabetha", affiliation: "C&R - Communities and Residents" },
                    { name: "FIA, FaAfuhia Michael", affiliation: "Independent" },
                    { name: "O'MEARA, Patrick Gordon", affiliation: "Independent" }
                ]
            },
            "North Shore Ward": {
                seats: 2,
                candidates: [
                    { name: "CHUAH, Eric Boon Leong", affiliation: "Independent" },
                    { name: "GILLON, John", affiliation: "Putting the North Shore First" },
                    { name: "GRANT, Danielle", affiliation: "The Shore Choice" },
                    { name: "HILLS, Richard", affiliation: "Positive Leadership for the Shore" },
                    { name: "ROZA, Helena", affiliation: "ACT Local" }
                ]
            },
            "Ōrākei Ward": {
                seats: 1,
                candidates: [
                    { name: "SIMPSON, Desley", affiliation: "Fix Auckland" }
                ]
            },
            "Rodney Ward": {
                seats: 1,
                candidates: [
                    { name: "SAYERS, Greg", affiliation: "Independent" }
                ]
            },
            "Waitākere Ward": {
                seats: 2,
                candidates: [
                    { name: "CHAN, Peter", affiliation: "Independent" },
                    { name: "COOPER, Linda", affiliation: "" },
                    { name: "COOTE, Michael", affiliation: "Independent" },
                    { name: "CORNES, James Alan", affiliation: "Independent" },
                    { name: "HENDERSON, Shane", affiliation: "Labour" },
                    { name: "KAUSHAL, Sunil", affiliation: "WestWards" },
                    { name: "LAL, Seamus Sambhu", affiliation: "" },
                    { name: "LUV, Kay", affiliation: "" },
                    { name: "PAPAU, Ingrid", affiliation: "Independent" },
                    { name: "ROSE, Jessica Ellen", affiliation: "Future West" },
                    { name: "ROUD, Serge", affiliation: "" },
                    { name: "TURNER, Ken", affiliation: "WestWards" }
                ]
            },
            "Waitematā and Gulf Ward": {
                seats: 1,
                candidates: [
                    { name: "BRYANT, Lester", affiliation: "" },
                    { name: "LEE, Mike", affiliation: "Auckland Independents" },
                    { name: "LOAN, Ian", affiliation: "" },
                    { name: "RENNER, Selena Yanpei-Lu", affiliation: "" },
                    { name: "REYNOLDS, Patrick", affiliation: "City Vision" },
                    { name: "SAGE, Genevieve", affiliation: "Independent" }
                ]
            },
            "Whau Ward": {
                seats: 1,
                candidates: [
                    { name: "DAVIE, Paul", affiliation: "Voice of The People" },
                    { name: "IYER, Anjana Subramaniam", affiliation: "Green Party" },
                    { name: "LORD, Craig", affiliation: "WestWards" },
                    { name: "LUXTON, Morgan", affiliation: "" },
                    { name: "PATERSON-HAMLIN, Sarah", affiliation: "Labour" },
                    { name: "XU, Bruce", affiliation: "Independent" }
                ]
            }
        };
        
        // Baseline predictions (you can adjust these based on your analysis)
        const baselinePredictions = {
            "Albany Ward": [
                { name: "BROWN, Gary Martyn", affiliation: "Fix Auckland" },
                { name: "WATSON, John", affiliation: "Putting People First" }
            ],
            "Albert-Eden-Puketāpapa Ward": [
                { name: "FAIREY, Julie", affiliation: "City Vision" },
                { name: "FLETCHER, Christine Elizabeth", affiliation: "C&R - Communities and Residents" }
            ],
            "Franklin Ward": [
                { name: "BAKER, Andy", affiliation: "Team Franklin" }
            ],
            "Howick Ward": [
                { name: "WILLIAMSON, Maurice", affiliation: "Independent" },
                { name: "YOUNG, Paul", affiliation: "Independent" }
            ],
            "Manukau Ward": [
                { name: "FILIPAINA, Alf", affiliation: "Labour" },
                { name: "FULI, Lotu", affiliation: "Labour" }
            ],
            "Manurewa-Papakura Ward": [
                { name: "ALLAN, Joseph", affiliation: "#LoveManurewaPapakura" },
                { name: "CUNNINGHAM-MARINO, Angela", affiliation: "#LoveManurewaPapakura" }
            ],
            "Maungakiekie-Tāmaki Ward": [
                { name: "BARTLEY, Josephine Ruth", affiliation: "Labour" }
            ],
            "North Shore Ward": [
                { name: "HILLS, Richard", affiliation: "Positive Leadership for the Shore" },
                { name: "GRANT, Danielle", affiliation: "The Shore Choice" }
            ],
            "Ōrākei Ward": [
                { name: "SIMPSON, Desley", affiliation: "Fix Auckland" }
            ],
            "Rodney Ward": [
                { name: "SAYERS, Greg", affiliation: "Independent" }
            ],
            "Waitākere Ward": [
                { name: "HENDERSON, Shane", affiliation: "Labour" },
                { name: "TURNER, Ken", affiliation: "WestWards" }
            ],
            "Waitematā and Gulf Ward": [
                { name: "LEE, Mike", affiliation: "Auckland Independents" }
            ],
            "Whau Ward": [
                { name: "PATERSON-HAMLIN, Sarah", affiliation: "Labour" }
            ]
        };
        
        // Scenario management
        let scenarios = {
            baseline: JSON.parse(JSON.stringify(baselinePredictions))
        };
        
        let currentScenario = 'baseline';
        let modifiedWards = new Set();
        
        // Affiliation colors
        const affiliationColors = {
            "Labour": "#d73502",
            "Fix Auckland": "#0066cc",
            "Independent": "#666666",
            "City Vision": "#00a652",
            "C&R - Communities and Residents": "#005eb8",
            "ACT Local": "#ffd400",
            "Green Party": "#098137",
            "Auckland Independents": "#444444",
            "WestWards": "#9b59b6",
            "#LoveManurewaPapakura": "#e91e63",
            "Team Franklin": "#ff6600",
            "Putting People First": "#3498db",
            "Positive Leadership for the Shore": "#2ecc71",
            "The Shore Choice": "#1abc9c",
            "Voice of The People": "#e74c3c",
            "Manurewa-Papakura Action Team": "#f39c12",
            "": "#999999",
            "Affiliation under review": "#cccccc",
            "Putting the North Shore First": "#16a085"
        };
        
        function initializeDashboard() {
            renderWardGrid();
            updateSummary();
            updateScenarioSelect();
        }
        
        function renderWardGrid() {
            const wardGrid = document.getElementById('wardGrid');
            wardGrid.innerHTML = '';
            
            const currentPredictions = scenarios[currentScenario];
            
            Object.entries(wardData).forEach(([wardName, data]) => {
                const wardCard = document.createElement('div');
                wardCard.className = 'ward-card';
                if (modifiedWards.has(wardName)) {
                    wardCard.classList.add('modified');
                }
                
                const winners = currentPredictions[wardName] || [];
                
                let wardHTML = `
                    <div class="ward-header">
                        <div class="ward-name">${wardName}</div>
                        <div class="seats-info">${data.seats} seat${data.seats > 1 ? 's' : ''}</div>
                    </div>
                `;
                
                for (let i = 0; i < data.seats; i++) {
                    const winner = winners[i];
                    wardHTML += `
                        <div class="winner-slot">
                            <div class="winner-info">
                                ${winner ? `
                                    <div class="winner-name">${winner.name}</div>
                                    <div class="winner-affiliation">${winner.affiliation || 'No affiliation'}</div>
                                ` : `
                                    <div style="color: #999;">No prediction</div>
                                `}
                            </div>
                            <button class="change-btn" onclick="openCandidateModal('${wardName}', ${i})">Change</button>
                        </div>
                    `;
                }
                
                wardCard.innerHTML = wardHTML;
                wardGrid.appendChild(wardCard);
            });
            
            document.getElementById('modifiedCount').textContent = modifiedWards.size;
        }
        
        function updateSummary() {
            const currentPredictions = scenarios[currentScenario];
            
            // Count affiliations
            const affiliationCount = {};
            let totalCouncillors = 0;
            
            Object.values(currentPredictions).forEach(winners => {
                winners.forEach(winner => {
                    if (winner) {
                        totalCouncillors++;
                        const affiliation = winner.affiliation || 'No affiliation';
                        affiliationCount[affiliation] = (affiliationCount[affiliation] || 0) + 1;
                    }
                });
            });
            
            // Update summary cards
            const summaryGrid = document.getElementById('summaryGrid');
            summaryGrid.innerHTML = '';
            
            // Sort affiliations by count
            const sortedAffiliations = Object.entries(affiliationCount)
                .sort((a, b) => b[1] - a[1])
                .slice(0, 6); // Top 6
            
            sortedAffiliations.forEach(([affiliation, count]) => {
                const card = document.createElement('div');
                card.className = 'summary-card';
                card.innerHTML = `
                    <div class="summary-number">${count}</div>
                    <div class="summary-label">${affiliation}</div>
                `;
                summaryGrid.appendChild(card);
            });
            
            // Update affiliation bar
            const affiliationBar = document.getElementById('affiliationBar');
            affiliationBar.innerHTML = '';
            
            Object.entries(affiliationCount).forEach(([affiliation, count]) => {
                const percentage = (count / totalCouncillors) * 100;
                const segment = document.createElement('div');
                segment.className = 'affiliation-segment';
                segment.style.width = percentage + '%';
                segment.style.background = affiliationColors[affiliation] || '#999999';
                segment.textContent = count > 1 ? count : '';
                affiliationBar.appendChild(segment);
            });
            
            // Update legend
            const affiliationLegend = document.getElementById('affiliationLegend');
            affiliationLegend.innerHTML = '';
            
            Object.entries(affiliationCount).forEach(([affiliation, count]) => {
                const legendItem = document.createElement('div');
                legendItem.className = 'legend-item';
                legendItem.innerHTML = `
                    <div class="legend-color" style="background: ${affiliationColors[affiliation] || '#999999'}"></div>
                    <div>${affiliation} (${count})</div>
                `;
                affiliationLegend.appendChild(legendItem);
            });
        }
        
        function openCandidateModal(wardName, seatIndex) {
            const modal = document.getElementById('candidateModal');
            const modalWardName = document.getElementById('modalWardName');
            const modalSeatNumber = document.getElementById('modalSeatNumber');
            const candidateList = document.getElementById('candidateList');
            
            modalWardName.textContent = wardName;
            modalSeatNumber.textContent = seatIndex + 1;
            
            candidateList.innerHTML = '';
            
            wardData[wardName].candidates.forEach(candidate => {
                const candidateOption = document.createElement('div');
                candidateOption.className = 'candidate-option';
                candidateOption.innerHTML = `
                    <div class="candidate-details">
                        <div class="candidate-option-name">${candidate.name}</div>
                        <div class="candidate-option-affiliation">${candidate.affiliation || 'No affiliation'}</div>
                    </div>
                    <button class="select-btn" onclick="selectCandidate('${wardName}', ${seatIndex}, '${candidate.name}', '${candidate.affiliation || ''}')">Select</button>
                `;
                candidateList.appendChild(candidateOption);
            });
            
            modal.style.display = 'block';
        }
        
        function selectCandidate(wardName, seatIndex, candidateName, affiliation) {
            if (!scenarios[currentScenario][wardName]) {
                scenarios[currentScenario][wardName] = [];
            }
            
            scenarios[currentScenario][wardName][seatIndex] = {
                name: candidateName,
                affiliation: affiliation
            };
            
            // Mark ward as modified if not baseline
            if (currentScenario !== 'baseline') {
                const baselineWinner = scenarios.baseline[wardName][seatIndex];
                if (!baselineWinner || baselineWinner.name !== candidateName) {
                    modifiedWards.add(wardName);
                } else {
                    // Check if all seats match baseline
                    let allMatch = true;
                    for (let i = 0; i < wardData[wardName].seats; i++) {
                        const current = scenarios[currentScenario][wardName][i];
                        const baseline = scenarios.baseline[wardName][i];
                        if (!current || !baseline || current.name !== baseline.name) {
                            allMatch = false;
                            break;
                        }
                    }
                    if (allMatch) {
                        modifiedWards.delete(wardName);
                    }
                }
            }
            
            closeCandidateModal();
            renderWardGrid();
            updateSummary();
        }
        
        function closeCandidateModal() {
            document.getElementById('candidateModal').style.display = 'none';
        }
        
        function saveCurrentScenario() {
            if (currentScenario === 'baseline') {
                alert('Cannot modify baseline scenario. Create a new scenario first.');
                return;
            }
            document.getElementById('saveModal').style.display = 'block';
            document.getElementById('scenarioNameInput').value = currentScenario;
        }
        
        function confirmSaveScenario() {
            const scenarioName = document.getElementById('scenarioNameInput').value.trim();
            if (!scenarioName) {
                alert('Please enter a scenario name');
                return;
            }
            
            if (scenarioName === 'baseline') {
                alert('Cannot overwrite baseline scenario');
                return;
            }
            
            // Save current scenario with new name
            scenarios[scenarioName] = JSON.parse(JSON.stringify(scenarios[currentScenario]));
            
            // If renaming, delete old scenario
            if (scenarioName !== currentScenario && currentScenario !== 'baseline') {
                delete scenarios[currentScenario];
            }
            
            currentScenario = scenarioName;
            updateScenarioSelect();
            closeSaveModal();
            
            alert(`Scenario "${scenarioName}" saved successfully!`);
        }
        
        function closeSaveModal() {
            document.getElementById('saveModal').style.display = 'none';
        }
        
        function createNewScenario() {
            const name = prompt('Enter name for new scenario:');
            if (!name || name.trim() === '') return;
            
            if (scenarios[name]) {
                alert('A scenario with this name already exists');
                return;
            }
            
            // Copy current scenario
            scenarios[name] = JSON.parse(JSON.stringify(scenarios[currentScenario]));
            currentScenario = name;
            modifiedWards.clear();
            
            updateScenarioSelect();
            renderWardGrid();
            updateSummary();
        }
        
        function loadScenario() {
            const select = document.getElementById('scenarioSelect');
            currentScenario = select.value;
            modifiedWards.clear();
            
            // Find modifications from baseline
            if (currentScenario !== 'baseline') {
                Object.entries(wardData).forEach(([wardName, data]) => {
                    for (let i = 0; i < data.seats; i++) {
                        const current = scenarios[currentScenario][wardName]?.[i];
                        const baseline = scenarios.baseline[wardName]?.[i];
                        if (!current || !baseline || current.name !== baseline.name) {
                            modifiedWards.add(wardName);
                            break;
                        }
                    }
                });
            }
            
            renderWardGrid();
            updateSummary();
        }
        
        function updateScenarioSelect() {
            const select = document.getElementById('scenarioSelect');
            select.innerHTML = '';
            
            Object.keys(scenarios).forEach(scenarioName => {
                const option = document.createElement('option');
                option.value = scenarioName;
                option.textContent = scenarioName.charAt(0).toUpperCase() + scenarioName.slice(1);
                if (scenarioName === currentScenario) {
                    option.selected = true;
                }
                select.appendChild(option);
            });
        }
        
        function deleteScenario() {
            if (currentScenario === 'baseline') {
                alert('Cannot delete baseline scenario');
                return;
            }
            
            if (confirm(`Are you sure you want to delete the "${currentScenario}" scenario?`)) {
                delete scenarios[currentScenario];
                currentScenario = 'baseline';
                modifiedWards.clear();
                updateScenarioSelect();
                renderWardGrid();
                updateSummary();
            }
        }
        
        function compareScenarios() {
            alert('Comparison feature:\nThis would open a side-by-side view comparing different scenarios, showing:\n- Changes in party representation\n- Seat gains/losses by affiliation\n- Ward-by-ward differences\n- Coalition possibilities');
        }
        
        function exportScenario() {
            const currentPredictions = scenarios[currentScenario];
            let exportData = `Auckland Council 2025 Election Scenario: ${currentScenario}\n\n`;
            
            Object.entries(currentPredictions).forEach(([ward, winners]) => {
                exportData += `${ward}:\n`;
                winners.forEach((winner, index) => {
                    exportData += `  Seat ${index + 1}: ${winner.name} (${winner.affiliation || 'No affiliation'})\n`;
                });
                exportData += '\n';
            });
            
            // Create download
            const blob = new Blob([exportData], { type: 'text/plain' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `auckland-council-scenario-${currentScenario}.txt`;
            a.click();
            window.URL.revokeObjectURL(url);
        }
        
        function printScenario() {
            window.print();
        }
        
        function resetToBaseline() {
            if (confirm('Reset current scenario to baseline predictions? This will lose any changes.')) {
                scenarios[currentScenario] = JSON.parse(JSON.stringify(baselinePredictions));
                modifiedWards.clear();
                renderWardGrid();
                updateSummary();
            }
        }
        
        // Close modals when clicking outside
        window.onclick = function(event) {
            if (event.target.className === 'modal') {
                event.target.style.display = 'none';
            }
        }
        
        // Initialize on load
        initializeDashboard();
    </script>
</body>
</html>
