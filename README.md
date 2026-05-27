<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>簡易組合餐計算器 Demo</title>
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.8; max-width: 500px; margin: 50px auto; }
        label { margin-right: 8px; }
        select, input[type="checkbox"] { margin-right: 16px; }
        .result { margin-top: 20px; font-size: 1.25em; }
        .price-label { display: inline-block; width: 130px; }
    </style>
</head>
<body>
    <h2>組合餐價格計算器</h2>

    <div>
        <label class="price-label">選擇主食：</label>
        <select id="food-select">
            <option value="0" data-orig="0">-- 請選擇 --</option>
            <option value="99" data-orig="120">雞腿堡餐（組合$99, 原價$120）</option>
            <option value="109" data-orig="135">牛肉堡餐（組合$109, 原價$135）</option>
        </select>
        <span>主食原價：<span id="food-orig">$0</span></span>
    </div>

    <div>
        <label class="price-label">選擇飲料：</label>
        <select id="drink-select">
            <option value="0" data-orig="0">-- 請選擇 --</option>
            <option value="30" data-orig="30">紅茶（$30）</option>
            <option value="45" data-orig="45">珍奶（$45）</option>
        </select>
        <span>飲料原價：<span id="drink-orig">$0</span></span>
    </div>

    <div style="margin-top:8px;">
        <label>
            <input type="checkbox" id="drink-upgrade" /> 飲品升級加價 +$10
        </label>
    </div>

    <div class="result">
        <div>總價：<span id="total-price">$0</span></div>
        <div>省下金額：<span id="save-price">$0</span></div>
    </div>

    <script>
        const foodSelect = document.getElementById('food-select');
        const drinkSelect = document.getElementById('drink-select');
        const drinkUpgradeCheckbox = document.getElementById('drink-upgrade');
        const foodOrigSpan = document.getElementById('food-orig');
        const drinkOrigSpan = document.getElementById('drink-orig');
        const totalPriceSpan = document.getElementById('total-price');
        const savePriceSpan = document.getElementById('save-price');

        function updatePrices() {
            // 取得目前選擇
            const foodGroupType = parseInt(foodSelect.value); // 組合價(0為未選)
            const foodOrigPrice = parseInt(foodSelect.selectedOptions[0].getAttribute('data-orig')) || 0;

            const drinkOrigPrice = parseInt(drinkSelect.selectedOptions[0].getAttribute('data-orig')) || 0;
            const drinkUpgrade = drinkUpgradeCheckbox.checked ? 10 : 0;

            // 顯示原價
            foodOrigSpan.innerText = '$' + foodOrigPrice;
            drinkOrigSpan.innerText = '$' + drinkOrigPrice;

            // 計算邏輯
            let finalComboPrice = 0;
            let totalSaved = 0;

            if (foodGroupType > 0 && drinkOrigPrice > 0) {
                // 有選主食且有選飲料，計算組合價格
                finalComboPrice = foodGroupType + drinkUpgrade;
                totalSaved = (foodOrigPrice + drinkOrigPrice) - finalComboPrice;
            } else {
                // 尚未選擇完整組合，顯示原價合計
                finalComboPrice = foodOrigPrice + drinkOrigPrice;
                totalSaved = 0;
            }

            // 更新顯示
            totalPriceSpan.innerText = '$' + finalComboPrice;
            savePriceSpan.innerText = '$' + (totalSaved > 0 ? totalSaved : 0);
        }

        foodSelect.addEventListener('change', updatePrices);
        drinkSelect.addEventListener('change', updatePrices);
        drinkUpgradeCheckbox.addEventListener('change', updatePrices);

        // 預設初始化
        updatePrices();
    </script>
</body>
</html>
