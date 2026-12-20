<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>حاسبة تكاليف الإكساء + تليجرام</title>
    <style>
        * {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            overflow-x: hidden;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #ffffff;
            color: #333;
        }
        .container {
            width: 100%;
            margin: 0;
            padding: 12px;
            background: #fff;
        }
        h1 {
            text-align: center;
            color: #2c3e50;
            font-size: 20px;
            margin: 5px 0 15px 0;
        }
        .form-grid {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 12px;
        }
        .row-split {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }
        input, select, button {
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 16px;
            width: 100%;
        }
        button {
            background-color: #27ae60;
            color: white;
            border: none;
            font-weight: bold;
            cursor: pointer;
        }
        button:active {
            opacity: 0.85;
        }
        .btn-tg {
            background-color: #0088cc;
            margin-top: 10px;
        }
        .btn-test {
            background-color: #f39c12;
            margin-bottom: 12px;
            padding: 10px;
            font-size: 14px;
        }
        .btn-delete {
            background-color: #e74c3c;
            padding: 6px 8px;
            font-size: 12px;
            width: auto;
        }
        .btn-clear {
            background-color: #7f8c8d;
            margin-top: 10px;
            padding: 10px;
            font-size: 14px;
        }
        .table-wrapper {
            width: 100%;
            overflow-x: auto;
            margin-top: 15px;
            border-top: 1px solid #ddd;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 13px;
        }
        th, td {
            padding: 8px 6px;
            text-align: right;
            border-bottom: 1px solid #ddd;
            white-space: nowrap;
        }
        th {
            background-color: #2c3e50;
            color: white;
        }
        .summary {
            margin-top: 15px;
            padding: 15px;
            background-color: #ecf0f1;
            border-radius: 6px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .total-box {
            font-size: 20px;
            font-weight: bold;
            color: #27ae60;
        }
        .category-summary {
            margin-top: 12px;
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
        }
        .cat-badge {
            background: #34495e;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 12px;
        }
        .status-msg {
            margin-top: 8px;
            font-size: 14px;
            font-weight: bold;
            text-align: center;
            padding: 6px;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>حاسبة تكاليف إكساء المنزل</h1>

    <button class="btn-test" onclick="testConnection()">🔔 اختبار الاتصال بالبوت أولاً</button>

    <div class="form-grid">
        <input type="text" id="itemName" placeholder="اسم المادة أو العمل">
        <select id="itemCategory">
            <option value="بلاط وجرانيت">بلاط وجرانيت</option>
            <option value="كهرباء">كهرباء</option>
            <option value="صحية">صحية</option>
            <option value="طينة ودهان">طينة ودهان</option>
            <option value="ألمنيوم">ألمنيوم</option>
            <option value="خشب وأبواب">خشب وأبواب</option>
            <option value="أجور يد عاملة">أجور يد عاملة</option>
            <option value="أخرى">أخرى</option>
        </select>
        <div class="row-split">
            <input type="number" id="itemQty" placeholder="الكمية" min="0" step="any">
            <input type="number" id="itemPrice" placeholder="سعر الوحدة" min="0" step="any">
        </div>
    </div>
    <button onclick="addItem()">+ إضافة وإرسال تقرير لتليجرام</button>
    <div id="statusMsg" class="status-msg"></div>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>البند</th>
                    <th>القسم</th>
                    <th>الكمية</th>
                    <th>السعر</th>
                    <th>الإجمالي</th>
                    <th>التاريخ</th>
                    <th>حذف</th>
                </tr>
            </thead>
            <tbody id="itemsTable"></tbody>
        </table>
    </div>

    <div class="category-summary" id="categorySummary"></div>

    <div class="summary">
        <div>الإجمالي الكلي:</div>
        <div class="total-box" id="grandTotal">0</div>
    </div>

    <button class="btn-tg" onclick="sendFullReport()">📤 إرسال التقرير الشامل لتليجرام</button>
    <button class="btn-clear" onclick="clearAll()">مسح جميع البيانات</button>
</div>

<script>
    const BOT_TOKEN = "9254319157:AAFKUt9d9N8bFCWNkP2Hn2EA2x4YI3Rey9s";
    const CHAT_ID = "910021564";
    let items = JSON.parse(localStorage.getItem('finishingItems')) || [];

    function getCurrentDate() {
        const now = new Date();
        return now.toLocaleDateString('ar-SY', {
            year: 'numeric',
            month: '2-digit',
            day: '2-digit',
            hour: '2-digit',
            minute: '2-digit'
        });
    }

    function getCalculations() {
        let grandTotal = 0;
        let categoryTotals = {};
        items.forEach(item => {
            const total = item.qty * item.price;
            grandTotal += total;
            categoryTotals[item.category] = (categoryTotals[item.category] || 0) + total;
        });
        return { grandTotal, categoryTotals };
    }

    function render() {
        const tbody = document.getElementById('itemsTable');
        const catSummary = document.getElementById('categorySummary');
        tbody.innerHTML = '';
        catSummary.innerHTML = '';

        const { grandTotal, categoryTotals } = getCalculations();

        items.forEach((item, index) => {
            const total = item.qty * item.price;
            const row = `<tr>
                <td>${item.name}</td>
                <td>${item.category}</td>
                <td>${item.qty}</td>
                <td>${item.price.toLocaleString()}</td>
                <td><strong>${total.toLocaleString()}</strong></td>
                <td>${item.date || '-'}</td>
                <td><button class="btn-delete" onclick="deleteItem(${index})">حذف</button></td>
            </tr>`;
            tbody.innerHTML += row;
        });

        for (const [cat, total] of Object.entries(categoryTotals)) {
            catSummary.innerHTML += `<span class="cat-badge">${cat}: ${total.toLocaleString()}</span>`;
        }

        document.getElementById('grandTotal').innerText = grandTotal.toLocaleString();
        localStorage.setItem('finishingItems', JSON.stringify(items));
    }

    async function sendToTelegram(messageText) {
        const statusEl = document.getElementById('statusMsg');
        statusEl.style.color = "#0088cc";
        statusEl.innerText = "⏳ جاري الإرسال إلى تليجرام...";

        const url = `https://telegram.org{BOT_TOKEN}/sendMessage`;

        try {
            const response = await fetch(url, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    chat_id: CHAT_ID,
                    text: messageText,
                    parse_mode: 'HTML'
                })
            });

            const data = await response.json();
            if (data.ok) {
                statusEl.style.color = "#27ae60";
                statusEl.innerText = "✅ تم الإرسال إلى تليجرام بنجاح!";
            } else {
                statusEl.style.color = "#e74c3c";
                statusEl.innerText = "❌ خطأ من تليجرام: " + data.description;
            }
        } catch (error) {
            statusEl.style.color = "#e74c3c";
            statusEl.innerText = "❌ فشل الاتصال: تأكد من الإنترنت أو تشغيل VPN.";
        }
    }

    function testConnection() {
        sendToTelegram("✅ <b>نجح الربط!</b> البوت جاهز لاستقبال تقارير مصاريف الإكساء.");
    }

    function addItem() {
        const name = document.getElementById('itemName').value.trim();
        const category = document.getElementById('itemCategory').value;
        const qty = parseFloat(document.getElementById('itemQty').value);
        const price = parseFloat(document.getElementById('itemPrice').value);

        if (!name || isNaN(qty) || isNaN(price) || qty <= 0 || price < 0) {
            alert('يرجى إدخال اسم المادة والكمية والسعر بشكل صحيح.');
            return;
        }

        const date = getCurrentDate();
        const itemTotal = qty * price;

        items.push({ name, category, qty, price, date });
        render();

        const { grandTotal, categoryTotals } = getCalculations();

        let msg = `🧾 <b>مصروف إكساء جديد</b>\n`;
        msg += `📅 <b>التاريخ:</b> ${date}\n`;
        msg += `──────────────\n`;
        msg += `🔹 <b>البند:</b> ${name}\n`;
        msg += `📂 <b>القسم:</b> ${category}\n`;
        msg += `🔢 <b>الكمية:</b> ${qty} × ${price.toLocaleString()}\n`;
