Welcome to the afderk-cv wiki!
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>Afderk for CV</title>

<link rel="stylesheet" href="style.css">

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

</head>

<body>

<header>
<h1>Afderk for CV</h1>
<nav>
<button onclick="showPage('home')">الرئيسية</button>
<button onclick="showPage('templates')">قوالب CV</button>
<button onclick="showPage('create')">إنشاء السيرة</button>
<button onclick="showPage('payment')">الدفع</button>
</nav>
</header>

<!-- الصفحة الرئيسية -->

<section id="home" class="page">

<h2>متجر قوالب السيرة الذاتية</h2>

<p>
أنشئ سيرتك الذاتية بسهولة واختر قالب احترافي ثم قم بتحميله بصيغة PDF.
</p>

</section>

<!-- القوالب -->

<section id="templates" class="page hidden">

<h2>قوالب السيرة الذاتية</h2>

<div class="templates">

<div class="template">
<h3>قالب احترافي</h3>
<p>السعر: 1000 أوقية</p>
<button onclick="selectTemplate('professional')">
اختيار
</button>
</div>

<div class="template">
<h3>قالب حديث</h3>
<p>السعر: 1000 أوقية</p>
<button onclick="selectTemplate('modern')">
اختيار
</button>
</div>

<div class="template">
<h3>قالب بسيط</h3>
<p>السعر: 1000 أوقية</p>
<button onclick="selectTemplate('simple')">
اختيار
</button>
</div>

</div>

</section>

<!-- إنشاء السيرة -->

<section id="create" class="page hidden">

<h2>إنشاء السيرة الذاتية</h2>

<input id="name" placeholder="الاسم الكامل">

<input id="age" placeholder="العمر">

<input id="city" placeholder="المدينة">

<input id="job" placeholder="المهنة">

<input id="skills" placeholder="المهارات">

<input id="education" placeholder="التعليم">

<input id="phone" placeholder="رقم الهاتف">

<input id="email" placeholder="البريد الإلكتروني">

<textarea id="about" placeholder="نبذة عنك"></textarea>

<input type="file" id="photo">

<select id="color">
<option value="black">أسود</option>
<option value="blue">أزرق</option>
<option value="green">أخضر</option>
</select>

<button onclick="saveCV()">
حفظ البيانات
</button>

</section>

<!-- الدفع -->

<section id="payment" class="page hidden">

<h2>الدفع</h2>

<p>قم بالتحويل إلى الرقم التالي:</p>

<div class="pay-number">

<span id="paynum">48552753</span>

<button onclick="copyNumber()">نسخ</button>

<p>Bankily / Masrivi</p>

</div>

<p>المبلغ: <b>1000 أوقية موريتانية</b></p>

<input id="sender" placeholder="رقم هاتف المرسل">

<input id="trs" placeholder="Trs ID (20 رقم)">

<input type="file" id="proof">

<button onclick="verifyPayment()">
تحقق من الدفع
</button>

<p id="paymsg"></p>

</section>

<!-- تحميل -->

<section id="download" class="page hidden">

<h2>تحميل السيرة الذاتية</h2>

<button onclick="downloadPDF()">
تحميل PDF
</button>

</section>

<script src="script.js"></script>

</body>
</html>