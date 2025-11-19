# Asteroid-game
Plain ol Old School game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Freedom Tracker</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fb;
        }
        .section-card {
            background-color: #ffffff;
            border-radius: 1rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.1);
        }
        .income { color: #10b981; } /* Emerald Green */
        .expense { color: #ef4444; } /* Red */
        .passive { color: #3b82f6; } /* Blue */
        .capital { color: #f59e0b; } /* Amber */
        .btn-primary {
            transition: all 0.1s ease-in-out;
        }
        .btn-primary:hover {
            transform: translateY(-1px);
            box-shadow: 0 5px 15px rgba(59, 130, 246, 0.4);
        }
        /* Custom modal styles */
        .modal {
            background-color: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(2px);
        }
    </style>
</head>
<body class="p-4">

    <!-- Main Game Container -->
    <div class="max-w-2xl mx-auto space-y-6">

        <!-- Header and Status -->
        <header class="text-center py-4 bg-white rounded-xl shadow-lg">
            <h1 class="text-3xl font-extrabold text-gray-900">Freedom Tracker</h1>
            <p id="game-date" class="text-lg font-medium text-gray-600 mt-1">Month 1, 2025</p>
        </header>

        <!-- Financial Overview Section -->
        <section class="section-card p-6 grid grid-cols-2 md:grid-cols-4 gap-4">
            <div class="text-center">
                <p class="text-sm font-semibold text-gray-500">Active Income</p>
                <p id="active-income" class="text-xl font-bold income">$4,000</p>
            </div>
            <div class="text-center">
                <p class="text-sm font-semibold text-gray-500">Monthly Expenses</p>
                <p id="expenses" class="text-xl font-bold expense">$3,000</p>
            </div>
            <div class="text-center">
                <p class="text-sm font-semibold text-gray-500">Passive Income</p>
                <p id="passive-income" class="text-xl font-bold passive">$0</p>
            </div>
            <div class="text-center col-span-2 md:col-span-1">
                <p class="text-sm font-semibold text-gray-500">Total Capital</p>
                <p id="capital" class="text-2xl font-extrabold capital">$5,000</p>
            </div>
        </section>

        <!-- Status Message and Controls -->
        <div class="flex flex-col md:flex-row gap-4">
            <div id="status-message" class="flex-grow section-card p-4 text-center font-semibold text-gray-700">
                Start investing to build your passive income stream!
            </div>
            <button id="next-month-btn" class="btn-primary w-full md:w-auto px-6 py-3 bg-blue-500 text-white font-bold rounded-xl shadow-md hover:bg-blue-600 transition duration-150 ease-in-out">
                Next Month & Payday
            </button>
        </div>

        <!-- Investment Options -->
        <section class="section-card p-6">
            <h2 class="text-2xl font-bold text-gray-800 mb-4">Investment Opportunities</h2>
            <div id="investment-options" class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Investment cards will be injected here by JS -->
            </div>
        </section>

        <!-- Owned Assets -->
        <section class="section-card p-6">
            <h2 class="text-2xl font-bold text-gray-800 mb-4">Your Assets</h2>
            <div id="asset-list" class="space-y-3">
                <p id="no-assets" class="text-gray-500 italic">You currently own no income-generating assets. Time to invest!</p>
                <!-- Owned assets will be listed here -->
            </div>
        </section>
        
        <!-- Modal for Game Over / Victory -->
        <div id="game-modal" class="modal fixed inset-0 z-50 flex items-center justify-center hidden">
            <div class="bg-white rounded-xl p-8 w-11/12 max-w-md text-center shadow-2xl">
                <h3 id="modal-title" class="text-3xl font-extrabold mb-4 text-blue-600"></h3>
                <p id="modal-message" class="text-gray-700 mb-6"></p>
                <button onclick="location.reload()" class="w-full py-3 bg-green-500 text-white font-bold rounded-xl hover:bg-green-600 transition duration-150">
                    Start New Game
                </button>
            </div>
        </div>

    </div>

    <script type="text/javascript">
        // --- Game State ---
        let state = {
            month: 1,
            year: 2025,
            activeIncome: 4000,
            monthlyExpenses: 3000,
            passiveIncome: 0,
            capital: 5000,
            assets: [], // { id, name, cost, returnRate, count }
            winConditionAchieved: false
        };

        const investmentCatalog = [
            { id: 1, name: "Index Fund", cost: 5000, returnRate: 0.008, emoji: "📈" },
            { id: 2, name: "Rental Property", cost: 50000, returnRate: 0.012, emoji: "🏡" },
            { id: 3, name: "Small Business Venture", cost: 20000, returnRate: 0.010, emoji: "🏪" },
            { id: 4, name: "High-Yield Savings", cost: 1000, returnRate: 0.002, emoji: "🏦" },
        ];

        // --- DOM Elements ---
        const DOMElements = {
            gameDate: document.getElementById('game-date'),
            activeIncome: document.getElementById('active-income'),
            expenses: document.getElementById('expenses'),
            passiveIncome: document.getElementById('passive-income'),
            capital: document.getElementById('capital'),
            statusMessage: document.getElementById('status-message'),
            nextMonthBtn: document.getElementById('next-month-btn'),
            investmentOptions: document.getElementById('investment-options'),
            assetList: document.getElementById('asset-list'),
            noAssets: document.getElementById('no-assets'),
            gameModal: document.getElementById('game-modal'),
            modalTitle: document.getElementById('modal-title'),
            modalMessage: document.getElementById('modal-message')
        };
        
        // --- Utility Functions ---

        /**
         * Formats a number as USD currency.
         * @param {number} amount
         * @returns {string} Formatted currency string.
         */
        const formatCurrency = (amount) => {
            return new Intl.NumberFormat('en-US', {
                style: 'currency',
                currency: 'USD',
                minimumFractionDigits: 0,
                maximumFractionDigits: 0,
            }).format(amount);
        };

        /**
         * Updates the UI to reflect the current game state.
         */
        function updateUI() {
            // Update Core Stats
            DOMElements.gameDate.textContent = `Month ${state.month}, ${state.year}`;
            DOMElements.activeIncome.textContent = formatCurrency(state.activeIncome);
            DOMElements.expenses.textContent = formatCurrency(state.monthlyExpenses);
            DOMElements.passiveIncome.textContent = formatCurrency(state.passiveIncome);
            DOMElements.capital.textContent = formatCurrency(state.capital);

            const netCashFlow = state.activeIncome + state.passiveIncome - state.monthlyExpenses;

            // Update Status Message and check for Win Condition
            if (state.passiveIncome > state.monthlyExpenses) {
                DOMElements.statusMessage.innerHTML = `
                    <span class="text-xl font-bold text-green-600">🎉 FINANCIAL FREEDOM ACHIEVED!</span>
                    <br>Your passive income now exceeds your expenses. You win!
                `;
                checkWinCondition();
            } else if (netCashFlow > 0) {
                DOMElements.statusMessage.textContent = `Net Cash Flow: ${formatCurrency(netCashFlow)}. You are building wealth!`;
                DOMElements.statusMessage.className = DOMElements.statusMessage.className.replace(/expense/g, 'passive');
            } else if (netCashFlow < 0) {
                DOMElements.statusMessage.textContent = `Net Cash Flow: ${formatCurrency(netCashFlow)}. Be careful! You are losing money each month.`;
                DOMElements.statusMessage.className = DOMElements.statusMessage.className.replace(/passive/g, 'expense');
                checkLossCondition(netCashFlow);
            } else {
                DOMElements.statusMessage.textContent = `Net Cash Flow: ${formatCurrency(netCashFlow)}. Break-even! Time to invest.`;
                DOMElements.statusMessage.className = DOMElements.statusMessage.className.replace(/expense|passive/g, 'text-gray-700');
            }
            
            // Re-render Asset List
            renderAssets();

            // Re-render Investment Options
            renderInvestmentOptions();
        }

        /**
         * Renders the list of owned assets.
         */
        function renderAssets() {
            DOMElements.assetList.innerHTML = '';
            if (state.assets.length === 0) {
                DOMElements.noAssets.style.display = 'block';
                return;
            }
            DOMElements.noAssets.style.display = 'none';

            state.assets.forEach(asset => {
                const monthlyReturn = asset.count * asset.cost * asset.returnRate;
                const assetElement = document.createElement('div');
                assetElement.className = 'flex justify-between items-center p-3 bg-gray-50 rounded-lg border border-gray-200';
                assetElement.innerHTML = `
                    <div>
                        <span class="text-2xl mr-2">${asset.emoji}</span>
                        <span class="font-bold text-gray-800">${asset.name} (x${asset.count})</span>
                    </div>
                    <p class="text-sm font-semibold passive">
                        +${formatCurrency(monthlyReturn)}/month
                    </p>
                `;
                DOMElements.assetList.appendChild(assetElement);
            });
        }

        /**
         * Renders the investment buttons.
         */
        function renderInvestmentOptions() {
            DOMElements.investmentOptions.innerHTML = '';
            investmentCatalog.forEach(item => {
                const canAfford = state.capital >= item.cost;
                const btnClass = canAfford 
                    ? 'bg-green-500 hover:bg-green-600' 
                    : 'bg-gray-400 cursor-not-allowed';
                
                const card = document.createElement('div');
                card.className = 'p-4 border border-gray-200 rounded-xl flex flex-col justify-between';
                card.innerHTML = `
                    <div class="mb-4">
                        <span class="text-3xl">${item.emoji}</span>
                        <h4 class="font-bold text-lg text-gray-800">${item.name}</h4>
                        <p class="text-sm text-gray-500">
                            Cost: <span class="capital font-bold">${formatCurrency(item.cost)}</span>
                        </p>
                        <p class="text-sm text-gray-500">
                            Return: <span class="income font-bold">${(item.returnRate * 100).toFixed(2)}% / month</span>
                        </p>
                    </div>
                    <button 
                        data-id="${item.id}"
                        ${canAfford ? '' : 'disabled'}
                        class="buy-asset-btn w-full py-2 text-white font-semibold rounded-lg transition duration-150 ${btnClass}"
                    >
                        ${canAfford ? 'Invest Now' : 'Too Expensive'}
                    </button>
                `;
                DOMElements.investmentOptions.appendChild(card);
            });
            
            // Attach event listeners to new buttons
            document.querySelectorAll('.buy-asset-btn').forEach(button => {
                button.addEventListener('click', handleInvestment);
            });
        }

        /**
         * Handles the click event for buying an asset.
         * @param {Event} event
         */
        function handleInvestment(event) {
            const assetId = parseInt(event.currentTarget.getAttribute('data-id'));
            const asset = investmentCatalog.find(a => a.id === assetId);

            if (!asset) return console.error("Asset not found.");

            if (state.capital >= asset.cost) {
                state.capital -= asset.cost;
                
                // Add or update asset in state.assets
                const existingAssetIndex = state.assets.findIndex(a => a.id === assetId);

                if (existingAssetIndex !== -1) {
                    state.assets[existingAssetIndex].count += 1;
                } else {
                    state.assets.push({ ...asset, count: 1 });
                }

                // Recalculate passive income
                calculatePassiveIncome();
                updateUI();
            } else {
                showModal("Insufficient Funds", "You do not have enough capital to purchase this asset.", "red-500");
            }
        }

        /**
         * Calculates the total passive income from all owned assets.
         */
        function calculatePassiveIncome() {
            let totalPassiveIncome = 0;
            state.assets.forEach(asset => {
                totalPassiveIncome += asset.count * asset.cost * asset.returnRate;
            });
            state.passiveIncome = Math.round(totalPassiveIncome); // Round to nearest dollar
        }

        /**
         * Advances the game state by one month.
         */
        function nextMonth() {
            // 1. Calculate Net Cash Flow
            const incomeThisMonth = state.activeIncome + state.passiveIncome;
            const cashFlow = incomeThisMonth - state.monthlyExpenses;

            // 2. Update Capital
            state.capital += cashFlow;

            // 3. Advance Date
            state.month += 1;
            if (state.month > 12) {
                state.month = 1;
                state.year += 1;
                
                // Optional: Increase salary and expenses annually (simulate inflation/raises)
                state.activeIncome = Math.round(state.activeIncome * 1.05); // 5% raise
                state.monthlyExpenses = Math.round(state.monthlyExpenses * 1.03); // 3% inflation
            }

            // 4. Update UI and check game conditions
            updateUI();
        }

        /**
         * Checks the winning condition (Passive Income > Expenses).
         */
        function checkWinCondition() {
            if (state.passiveIncome > state.monthlyExpenses && !state.winConditionAchieved) {
                state.winConditionAchieved = true;
                DOMElements.nextMonthBtn.disabled = true;
                showModal(
                    "CONGRATULATIONS!", 
                    `You achieved Financial Freedom in Month ${state.month}, ${state.year}. Your Passive Income (${formatCurrency(state.passiveIncome)}) now exceeds your Monthly Expenses (${formatCurrency(state.monthlyExpenses)}).`,
                    "blue-600"
                );
            }
        }
        
        /**
         * Checks the loss condition (Capital runs out).
         */
        function checkLossCondition(netCashFlow) {
            if (state.capital < 0) {
                DOMElements.nextMonthBtn.disabled = true;
                showModal(
                    "BANKRUPTCY!",
                    `You ran out of capital and your negative cash flow of ${formatCurrency(netCashFlow)} sealed your fate. Time to reset and try a new strategy.`,
                    "red-600"
                );
            }
        }

        /**
         * Displays a custom modal message.
         * @param {string} title
         * @param {string} message
         * @param {string} titleColor The tailwind color class for the title.
         */
        function showModal(title, message, titleColor) {
            DOMElements.modalTitle.textContent = title;
            DOMElements.modalTitle.className = `text-3xl font-extrabold mb-4 text-${titleColor}`;
            DOMElements.modalMessage.textContent = message;
            DOMElements.gameModal.classList.remove('hidden');
        }

        // --- Initialization ---

        window.onload = function() {
            // Attach main game loop event
            DOMElements.nextMonthBtn.addEventListener('click', nextMonth);
            
            // Initial UI update
            updateUI();
        };

    </script>
</body>
</html>

