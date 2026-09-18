<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nandus - Household Protein Tracker Prototype</title>
    <style>
        :root {
            --nandus-red: #d32f2f;
            --nandus-dark-red: #9a0007;
            --bg-gray: #f5f5f5;
            --text-dark: #212121;
            --border-color: #e0e0e0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-gray);
            margin: 0;
            padding: 0;
            color: var(--text-dark);
        }

        header {
            background-color: var(--nandus-red);
            color: white;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        header h1 { margin: 0; font-size: 1.5rem; }

        .container {
            max-width: 1000px;
            margin: 2rem auto;
            display: grid;
            grid-template-columns: 1fr 350px;
            gap: 1.5rem;
            padding: 0 1rem;
        }

        .card {
            background: white;
            border-radius: 8px;
            padding: 1.5rem;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            margin-bottom: 1.5rem;
        }

        h2 { font-size: 1.2rem; margin-top: 0; color: var(--nandus-dark-red); }

        /* Catalog Grid */
        .catalog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1rem;
        }

        .product-card {
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 1rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .product-title { font-weight: bold; font-size: 0.95rem; }
        .product-meta { color: #666; font-size: 0.85rem; margin: 0.5rem 0; }
        .protein-badge {
            background-color: #e8f5e9;
            color: #2e7d32;
            font-size: 0.8rem;
            font-weight: bold;
            padding: 2px 6px;
            border-radius: 4px;
            display: inline-block;
            margin-bottom: 0.5rem;
        }

        .btn {
            background-color: var(--nandus-red);
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            width: 100%;
        }

        .btn:hover { background-color: var(--nandus-dark-red); }

        /* Protein Health Bar Widget */
        .protein-widget {
            background: #fff8e1;
            border: 1px solid #ffe082;
            border-radius: 6px;
            padding: 1rem;
            margin-bottom: 1rem;
        }

        .progress-bar-container {
            background: #e0e0e0;
            border-radius: 10px;
            height: 12px;
            width: 100%;
            overflow: hidden;
            margin: 0.5rem 0;
        }

        .progress-bar {
            background: #4caf50;
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
            border-bottom: 1px dashed var(--border-color);
            padding-bottom: 0.5rem;
        }

        /* Modal Overlay */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5);
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: white;
            padding: 2rem;
            border-radius: 8px;
            width: 400px;
            max-width: 90%;
        }

        .form-group { margin-bottom: 1rem; }
        .form-group label { display: block; font-size: 0.9rem; margin-bottom: 0.3rem; }
        .form-group input, .form-group select {
            width: 100%; padding: 0.5rem; border: 1px solid var(--border-color); border-radius: 4px;
        }
    </style>
</head>
<body>

<header>
    <h1>Nandus Fresh Meat</h1>
    <button style="background:white; color:var(--nandus-red); border:none; padding: 0.5rem 1rem; border-radius:4px; cursor:pointer; font-weight:bold;" onclick="openModal()">⚙️ Set Household Protein Target</button>
</header>

<div class="container">
    <!-- Main Product Catalog -->
    <div>
        <div class="card">
            <h2>Fresh Meats & High-Protein Products</h2>
            <div class="catalog-grid" id="catalog"></div>
        </div>
    </div>

    <!-- Shopping Cart & Protein Intelligence Widget -->
    <div>
        <div class="card">
            <h2>Your Shopping Cart</h2>
            
            <!-- Dynamic Protein Intelligence Widget -->
            <div class="protein-widget">
                <div style="display: flex; justify-content: space-between; font-weight: bold; font-size: 0.85rem;">
                    <span>Household Weekly Target:</span>
                    <span id="target-display">875g</span>
                </div>
                
                <div class="progress-bar-container">
                    <div class="progress-bar" id="progress-bar"></div>
                </div>

                <div style="font-size: 0.85rem; color: #555;">
                    Current Order Protein: <strong id="cart-protein">0g</strong>
                </div>
                <div id="deficit-msg" style="font-size: 0.8rem; color: #c62828; font-weight: bold; margin-top: 0.4rem;">
                    ⚠️ You are 875g short of your weekly goal.
                </div>
            </div>

            <!-- Cart Items -->
            <div id="cart-items">
                <p style="font-size: 0.85rem; color: #888;">Your cart is empty.</p>
            </div>

            <hr style="border: 0; border-top: 1px solid var(--border-color); margin: 1rem 0;">
            
            <div style="display: flex; justify-content: space-between; font-weight: bold; margin-bottom: 1rem;">
                <span>Total Amount:</span>
                <span id="cart-total">₹0</span>
            </div>

            <button class="btn" onclick="alert('Proceeding to Checkout with Protein Summary!')">Proceed to Checkout</button>
        </div>
    </div>
</div>

<!-- Household Config Modal -->
<div class="modal" id="config-modal">
    <div class="modal-content">
        <h2>Household Protein Calculator</h2>
        <div class="form-group">
            <label>Number of Adults:</label>
            <input type="number" id="adults" value="2" min="1">
        </div>
        <div class="form-group">
            <label>Number of Children:</label>
            <input type="number" id="kids" value="1" min="0">
        </div>
        <div class="form-group">
            <label>Activity Level:</label>
            <select id="activity">
                <option value="1">Moderate (0.8g protein/kg)</option>
                <option value="1.2" selected>Active / Fitness Focused (1.2g protein/kg)</option>
            </select>
        </div>
        <button class="btn" onclick="saveTarget()">Save Profile & Calculate</button>
    </div>
</div>

<script>
    const products = [
        { id: 1, name: "Fresh Chicken Breast", weight: "500g", price: 270, protein: 110 },
        { id: 2, name: "Farm Fresh Eggs", weight: "6 Pack", price: 55, protein: 36 },
        { id: 3, name: "Mutton Boneless", weight: "250g", price: 340, protein: 50 },
        { id: 4, name: "Ready-to-Cook Tandoori Chicken", weight: "400g", price: 290, protein: 72 }
    ];

    let cart = [];
    let weeklyTarget = 875; // Default Target in grams

    function renderCatalog() {
        const catalogEl = document.getElementById('catalog');
        catalogEl.innerHTML = products.map(p => `
            <div class="product-card">
                <div>
                    <div class="product-title">${p.name}</div>
                    <div class="product-meta">${p.weight} - ₹${p.price}</div>
                    <span class="protein-badge">+${p.protein}g Protein</span>
                </div>
                <button class="btn" onclick="addToCart(${p.id})">Add to Cart</button>
            </div>
        `).join('');
    }

    function addToCart(id) {
        const item = products.find(p => p.id === id);
        cart.push(item);
        updateCartUI();
    }

    function updateCartUI() {
        const cartItemsEl = document.getElementById('cart-items');
        const totalProteinEl = document.getElementById('cart-protein');
        const totalPriceEl = document.getElementById('cart-total');
        const progressBar = document.getElementById('progress-bar');
        const deficitMsg = document.getElementById('deficit-msg');

        if (cart.length === 0) {
            cartItemsEl.innerHTML = `<p style="font-size: 0.85rem; color: #888;">Your cart is empty.</p>`;
            totalProteinEl.innerText = "0g";
            totalPriceEl.innerText = "₹0";
            progressBar.style.width = "0%";
            deficitMsg.innerText = `⚠️ You are ${weeklyTarget}g short of your weekly goal.`;
            return;
        }

        let totalProtein = 0;
        let totalPrice = 0;

        cartItemsEl.innerHTML = cart.map(item => {
            totalProtein += item.protein;
            totalPrice += item.price;
            return `
                <div class="cart-item">
                    <span>${item.name}</span>
                    <span>₹${item.price} (+${item.protein}g)</span>
                </div>
            `;
        }).join('');

        totalProteinEl.innerText = totalProtein + "g";
        totalPriceEl.innerText = "₹" + totalPrice;

        // Calculate progress & deficit gap
        const percentage = Math.min((totalProtein / weeklyTarget) * 100, 100);
        progressBar.style.width = percentage + "%";

        const gap = weeklyTarget - totalProtein;
        if (gap > 0) {
            deficitMsg.innerText = `⚠️ You are ${gap}g short of your family's weekly protein goal.`;
            deficitMsg.style.color = "#c62828";
        } else {
            deficitMsg.innerText = `🎉 Weekly Protein Goal Met!`;
            deficitMsg.style.color = "#2e7d32";
        }
    }

    function openModal() { document.getElementById('config-modal').style.display = 'flex'; }
    
    function saveTarget() {
        const adults = parseInt(document.getElementById('adults').value) || 1;
        const kids = parseInt(document.getElementById('kids').value) || 0;
        const multiplier = parseFloat(document.getElementById('activity').value);

        // Simple calculation logic: (Adults * 60g + Kids * 30g) * 7 days * multiplier
        const dailyTarget = (adults * 50 + kids * 25) * multiplier;
        weeklyTarget = Math.round(dailyTarget * 7);

        document.getElementById('target-display').innerText = weeklyTarget + "g";
        document.getElementById('config-modal').style.display = 'none';
        updateCartUI();
    }

    renderCatalog();
</script>

</body>
</html>
