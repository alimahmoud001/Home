# Home
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>حاسبة تكاليف الإكساء</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            color: #333;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 850px;
            margin: 0 auto;
            background: #fff;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }
        h1 {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 25px;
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
        .btn-delete {
            background-color: #e74c3c;
            padding: 6px 10px;
            font-size: 13px;
            width: auto;
        }
        .btn-delete:hover {
            background-color: #c0392b;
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
        tr:hover {
            background-color: #f9f9f9;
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
    </style>
</head>
<body>

<div class="container">
    <h1>حاسبة تكاليف إكساء المنزل</h1>

    <div class="form-grid">
        <input type="text" id="itemName" placeholder="اسم المادة أو العمل (مثال: سيراميك)">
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
    <button onclick="addItem()">+ إضافة إلى القائمة</button>

    <table>
        <thead>
            <tr>
                <th>المادة / البند</th>
                <th>القسم</th>
                <th>الكمية</th>
                <th>سعر الوحدة</th>
                <th>الإجمالي</th>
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

    <button class="btn-clear" onclick="clearAll()">مسح جميع البيانات</button>
</div>

<script>
    let items = JSON.parse(localStorage.getItem('finishingItems')) || [];

    function render() {
        const tbody = document.getElementById('itemsTable');
        const catSummary = document.getElementById('categorySummary');
        tbody.innerHTML = '';
        catSummary.innerHTML = '';

        let grandTotal = 0;
        let categoryTotals = {};

        items.forEach((item, index) => {
            const total = item.qty * item.price;
            grandTotal += total;
            categoryTotals[item.category] = (categoryTotals[item.category] || 0) + total;

            const row = `<tr>
                <td>${item.name}</td>
                <td>${item.category}</td>
                <td>${item.qty}</td>
                <td>${item.price.toLocaleString()}</td>
                <td><strong>${total.toLocaleString()}</strong></td>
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

    function addItem() {
        const name = document.getElementById('itemName').value.trim();
        const category = document.getElementById('itemCategory').value;
        const qty = parseFloat(document.getElementById('itemQty').value);
        const price = parseFloat(document.getElementById('itemPrice').value);

        if (!name || isNaN(qty) || isNaN(price) || qty <= 0 || price < 0) {
            alert('يرجى إدخال اسم المادة والكمية والسعر بشكل صحيح.');
            return;
        }

        items.push({ name, category, qty, price });
        
        document.getElementById('itemName').value = '';
        document.getElementById('itemQty').value = '';
        document.getElementById('itemPrice').value = '';
        
        render();
    }

    function deleteItem(index) {
        items.splice(index, 1);
        render();
    }

    function clearAll() {
        if (confirm('هل أنت متأكد من مسح جميع المواد؟')) {
            items = [];
            render();
        }
    }

    render();
</script>

</body>
</html>
