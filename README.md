<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>حاسبة تكاليف الإكساء + تليجرام</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            color: #333;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
            background: #fff;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }
        h1 {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 20px;
        }
        .tg-settings {
            background: #e8f4fd;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border: 1px solid #b6d4fe;
        }
        .tg-settings label {
            display: block;
            font-weight: bold;
            margin-bottom: 6px;
            color: #084298;
        }
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 12px;
            margin-bottom: 15px;
        }
        input, select, button {
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 15px;
            width: 100%;
            box-sizing: border-box;
        }
        button {
            background-color: #27ae60;
            color: white;
            border: none;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }
        button:hover {
            background-color: #219150;
        }
        .btn-tg {
            background-color: #0088cc;
            margin-top: 10px;
        }
        .btn-tg:hover {
            background-color: #006699;
        }
        .btn-delete {
            background-color: #e74c3c;
            padding: 6px 10px;
            font-size: 13px;
            width: auto;
        }
        .btn-clear {
            background-color: #7f8c8d;
            margin-top: 15px;
            width: auto;
            padding: 8px 15px;
            font-size: 14px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            padding: 12px;
            text-align: right;
            border-bottom: 1px solid #ddd;
        }
        th {
            background-color: #2c3e50;
            color: white;
        }
        .summary {
            margin-top: 25px;
            padding: 20px;
            background-color: #ecf0f1;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        .total-box {
            font-size: 22px;
            font-weight: bold;
            color: #27ae60;
        }
        .category-summary {
            margin-top: 15px;
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        .cat-badge {
            background: #34495e;
            color: white;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 14px;
        }
        .status-msg {
            margin-top: 10px;
            font-size: 14px;
            font-weight: bold;
            text-align: center;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>حاسبة تكاليف إكساء المنزل</h1>

    <div class="tg-settings">
        <label for="chatId">معرّف محادثة تليجرام (Chat ID):</label>
        <input type="text" id="chatId" placeholder="أدخل معرّف المحادثة هنا (مثال: 123456789)" onchange="saveChatId()">
    </div>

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
        <input type="number" id="itemQty" placeholder="الكمية" min="0" step="any">
        <input type="number" id="itemPrice" placeholder="سعر الوحدة" min="0" step="any">
    </div>
    <button onclick="addItem()">+ إضافة وإرسال تقرير لتليجرام</button>
    <div id="statusMsg" class="status-msg"></div>

    <table>
        <thead>
            <tr>
                <th>المادة / البند</th>
                <th>القسم</th>
                <th>الكمية</th>
                <th>سعر الوحدة</th>
                <th>الإجمالي</th>
                <th>التاريخ</th>
                <th>حذف</th>
            </tr>
        </thead>
        <tbody id="itemsTable"></tbody>
    </table>

    <div class="category-summary" id="categorySummary"></div>

    <div class="summary">
        <div>التكلفة الإجمالية للإكساء:</div>
        <div class="total-box" id="grandTotal">0</div>
    </div>

    <button class="btn-tg" onclick="sendFullReport()">📤 إرسال التقرير الشامل الآن إلى تليجرام</button>
    <button class="btn-clear" onclick="clearAll()">مسح جميع البيانات</button>
</div>

<script>
    const BOT_TOKEN = "9254319157:AAFKUt9d9N8bFCWNkP2Hn2EA2x4YI3Rey9s";
    let items = JSON.parse(localStorage.getItem('finishingItems')) || [];

    // استرجاع Chat ID المحفوظ
    document.getElementById('chatId').value = localStorage.getItem('tgChatId') || "";

    function saveChatId() {
        const chatId = document.getElementById('chatId').value.trim();
        localStorage.setItem('tgChatId', chatId);
    }

    function getCurrentDate() {
        const now = new Date();
        return now.toLocaleDateString('ar-EG', {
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
        const chatId = document.getElementById('chatId').value.trim();
        const statusEl = document.getElementById('statusMsg');

        if (!chatId) {
            statusEl.style.color = "#e74c3c";
            statusEl.innerText = "⚠️ تم الحفظ محلياً، لكن يرجى إدخال معرّف المحادثة (Chat ID) للإرسال إلى تليجرام.";
            return;
        }

        statusEl.style.color = "#0088cc";
        statusEl.innerText = "⏳ جاري إرسال التقرير إلى تليجرام...";

        const url = `https://telegram.org{BOT_TOKEN}/sendMessage`;

        try {
            const response = await fetch(url, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    chat_id: chatId,
                    text: messageText,
                    parse_mode: 'HTML'
                })
            });

            const data = await response.json();
            if (data.ok) {
                statusEl.style.color = "#27ae60";
                statusEl.innerText = "✅ تم إرسال التقرير إلى تليجرام بنجاح!";
            } else {
                statusEl.style.color = "#e74c3c";
                statusEl.innerText = "❌ فشل الإرسال: " + (data.description || "تأكد من Chat ID ومن تفعيل البوت.");
            }
        } catch (error) {
            statusEl.style.color = "#e74c3c";
            statusEl.innerText = "❌ خطأ في الاتصال بالإنترنت أو تليجرام.";
        }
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
