<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>حاسبة إكساء المنزل</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, Tahoma, sans-serif;
        }
        body {
            background-color: #f0f2f5;
            color: #1c1e21;
            width: 100%;
            overflow-x: hidden;
            padding-bottom: 40px;
        }
        .header {
            background: linear-gradient(135deg, #0088cc, #005f8f);
            color: white;
            padding: 16px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .header h1 {
            font-size: 1.2rem;
            margin-bottom: 4px;
        }
        .total-banner {
            background: rgba(255,255,255,0.15);
            padding: 8px;
            border-radius: 6px;
            font-size: 1.1rem;
            font-weight: bold;
            margin-top: 8px;
        }
        .card {
            background: white;
            width: 100%;
            padding: 16px;
            margin-bottom: 10px;
            border-top: 1px solid #e4e6eb;
            border-bottom: 1px solid #e4e6eb;
        }
        .form-group {
            margin-bottom: 12px;
        }
        label {
            display: block;
            font-weight: bold;
            margin-bottom: 6px;
            font-size: 0.9rem;
            color: #4b4f56;
        }
        input, select {
            width: 100%;
            padding: 12px;
            border: 1px solid #ccd0d5;
            border-radius: 8px;
            font-size: 1rem;
            background-color: #f5f6f7;
        }
        input:focus, select:focus {
            outline: none;
            border-color: #0088cc;
            background-color: #fff;
        }
        .row {
            display: flex;
            gap: 10px;
        }
        .row .form-group {
            flex: 1;
        }
        .btn {
            width: 100%;
            padding: 14px;
            border: none;
            border-radius: 8px;
            font-size: 1.05rem;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 8px;
            transition: background 0.2s;
        }
        .btn-primary {
            background-color: #0088cc;
            color: white;
        }
        .btn-primary:active {
            background-color: #006699;
        }
        .btn-secondary {
            background-color: #28a745;
            color: white;
            margin-top: 10px;
        }
        .btn-test {
            background-color: #6c757d;
            color: white;
            margin-top: 10px;
            padding: 10px;
            font-size: 0.9rem;
        }
        .btn-danger {
            background-color: #dc3545;
            color: white;
            padding: 6px 10px;
            font-size: 0.8rem;
            border-radius: 5px;
            width: auto;
        }
        .status {
            text-align: center;
            padding: 12px;
            margin-top: 12px;
            border-radius: 6px;
            font-size: 0.9rem;
            display: none;
            line-height: 1.4;
        }
        .status.success { background: #d4edda; color: #155724; display: block; border: 1px solid #c3e6cb; }
        .status.error { background: #f8d7da; color: #721c24; display: block; border: 1px solid #f5c6cb; }
        .status.loading { background: #cce5ff; color: #004085; display: block; border: 1px solid #b8daff; }

        .section-title {
            font-size: 1rem;
            font-weight: bold;
            margin-bottom: 10px;
            color: #0088cc;
            border-bottom: 2px solid #f0f2f5;
            padding-bottom: 6px;
        }
        .cat-summary-item {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px dashed #e4e6eb;
            font-size: 0.95rem;
        }
        .cat-summary-item:last-child { border-bottom: none; }
        
        .history-item {
            background: #f9f9f9;
            border: 1px solid #e4e6eb;
            border-radius: 8px;
            padding: 12px;
            margin-bottom: 10px;
        }
        .history-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 6px;
        }
        .badge {
            background: #e1f5fe;
            color: #0277bd;
            padding: 3px 8px;
            border-radius: 12px;
            font-size: 0.8rem;
            font-weight: bold;
        }
        .history-details {
            font-size: 0.85rem;
            color: #606770;
            line-height: 1.5;
        }
        .history-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 8px;
            padding-top: 6px;
            border-top: 1px solid #eee;
        }
        .history-total {
            font-weight: bold;
            color: #1c1e21;
            font-size: 0.95rem;
        }
    </style>
</head>
<body>

<div class="header">
    <h1>🏗️ سجل تكاليف إكساء المنزل</h1>
    <div class="total-banner">الإجمالي الكلي: <span id="grandTotal">0</span></div>
</div>

<div class="card">
    <form id="expenseForm">
        <div class="form-group">
            <label>القسم (اختر من متعدد)</label>
            <select id="category" required>
                <option value="العمار">🧱 العمار</option>
                <option value="الصحية">🚰 الصحية</option>
                <option value="الكهرباء">⚡ الكهرباء</option>
                <option value="البلاط">🔲 البلاط</option>
                <option value="الألمنيوم">🪟 الألمنيوم</option>
                <option value="الحديد">⛓️ الحديد</option>
                <option value="الخشب">🚪 الخشب</option>
                <option value="أعمال أخرى">🛠️ أعمال أخرى</option>
            </select>
        </div>

        <div class="form-group">
            <label>اسم المادة أو العمل</label>
            <input type="text" id="itemName" placeholder="مثال: اسمنت، تمديد أنابيب، أجرة معلم..." required>
        </div>

        <div class="row">
            <div class="form-group">
                <label>الكمية / العدد</label>
                <input type="number" id="quantity" step="any" min="0.01" placeholder="0" required>
            </div>
            <div class="form-group">
                <label>السعر الإفرادي</label>
                <input type="number" id="unitPrice" step="any" min="0" placeholder="0" required>
            </div>
        </div>

        <button type="submit" class="btn btn-primary">➕ إضافة وإرسال التقرير لتلجرام</button>
    </form>

    <button type="button" onclick="sendFullReportToTelegram()" class="btn btn-secondary">📤 إرسال التقرير الشامل الآن</button>
    <button type="button" onclick="testTelegram()" class="btn btn-test">🔔 اختبار الاتصال ببوت تلجرام</button>
    
    <div id="statusMsg" class="status"></div>
</div>

<div class="card">
    <div class="section-title">📊 ملخص المصاريف حسب الأقسام</div>
    <div id="categorySummary"></div>
</div>

<div class="card">
    <div class="section-title">📝 سجل العمليات المحفوظة (<span id="itemsCount">0</span>)</div>
    <div id="historyList"></div>
</div>

<script>
    const BOT_TOKEN = "9254319157:AAFKUt9d9N8bFCWNkP2Hn2EA2x4YI3Rey9s";
    const CHAT_ID = "910021564";
    const STORAGE_KEY = "home_finishing_expenses_v1";

    const CATEGORIES = [
        "العمار", "الصحية", "الكهرباء", "البلاط", 
        "الألمنيوم", "الحديد", "الخشب", "أعمال أخرى"
    ];

    let expenses = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];

    function formatNum(num) {
        return Number(num).toLocaleString('en-US', { maximumFractionDigits: 2 });
    }

    function getCurrentDateTime() {
        const now = new Date();
        const date = now.toLocaleDateString('ar-EG', { year: 'numeric', month: '2-digit', day: '2-digit' });
        const time = now.toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' });
        return `${date} - ${time}`;
    }

    function renderUI() {
        let grandTotal = 0;
        let catTotals = {};
        CATEGORIES.forEach(c => catTotals[c] = 0);

        expenses.forEach(item => {
            grandTotal += item.total;
            if (catTotals[item.category] !== undefined) {
                catTotals[item.category] += item.total;
            } else {
                catTotals["أعمال أخرى"] += item.total;
            }
        });

        document.getElementById('grandTotal').innerText = formatNum(grandTotal);
        document.getElementById('itemsCount').innerText = expenses.length;

        const summaryDiv = document.getElementById('categorySummary');
        summaryDiv.innerHTML = '';
        CATEGORIES.forEach(cat => {
            summaryDiv.innerHTML += `
                <div class="cat-summary-item">
                    <span>${cat}</span>
                    <strong>${formatNum(catTotals[cat])}</strong>
                </div>
            `;
        });

        const historyDiv = document.getElementById('historyList');
        historyDiv.innerHTML = '';
        if (expenses.length === 0) {
            historyDiv.innerHTML = '<p style="text-align:center; color:#888; font-size:0.9rem;">لا توجد مصاريف مسجلة بعد.</p>';
            return;
        }

        [...expenses].reverse().forEach((item) => {
            historyDiv.innerHTML += `
                <div class="history-item">
                    <div class="history-header">
