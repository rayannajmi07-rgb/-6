<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>المستشار الجامعي الذكي حسب الجامعة</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f2f4f7;
  direction: rtl;
  margin: 0;
  padding: 0;
}
.container {
  background: #fff;
  max-width: 700px;
  margin: 30px auto;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
h1 { text-align: center; color: #2c3e50; }
label {
  display: block;
  margin-top: 10px;
  font-weight: bold;
}
input, select, button {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  font-size: 16px;
  box-sizing: border-box;
}
button {
  background: #2c3e50;
  color: #fff;
  border: none;
  cursor: pointer;
  transition: background 0.3s;
}
button:hover {
  background: #34495e;
}
.result {
  background: #eef;
  padding: 15px;
  border-radius: 8px;
  margin-top: 15px;
  font-size: 16px;
}
</style>
</head>
<body>

<div class="container">
<h1>🎓 المستشار الجامعي الذكي حسب الجامعة</h1>

<label for="university">اختر الجامعة:</label>
<select id="university">
  <option value="kingabd">جامعة الملك عبدالعزيز</option>
  <option value="kingkhalid">جامعة الملك خالد</option>
  <option value="imamu">جامعة الإمام محمد بن سعود</option>
  <option value="taibah">جامعة طيبة</option>
  <option value="kfupm">جامعة الملك فهد للبترول والمعادن</option>
</select>

<label for="gpa">معدل الثانوية:</label>
<input id="gpa" type="number" placeholder="مثال: 95" min="0" max="100">

<label for="qudrat">درجة القدرات:</label>
<input id="qudrat" type="number" placeholder="مثال: 85" min="0" max="100">

<label for="tahsili">درجة التحصيلي:</label>
<input id="tahsili" type="number" placeholder="مثال: 90" min="0" max="100">

<button id="calculateBtn">تحليل فرص القبول</button>

<div class="result" id="result"></div>
</div>

<script>
document.getElementById("calculateBtn").addEventListener("click", function(){
  let gpa = Number(document.getElementById("gpa").value);
  let q = Number(document.getElementById("qudrat").value);
  let t = Number(document.getElementById("tahsili").value);
  let uni = document.getElementById("university").value;

  if(isNaN(gpa) || isNaN(q) || isNaN(t)){
    alert("الرجاء إدخال جميع الدرجات بشكل صحيح!");
    return;
  }

  // تعيين الأوزان حسب الجامعة
  let weightGPA, weightQ, weightT;
  switch(uni){
    case "kingabd":
      weightGPA = 0.4; weightQ = 0.4; weightT = 0.2; break;
    case "kingkhalid":
      weightGPA = 0.3; weightQ = 0.3; weightT = 0.4; break;
    case "imamu":
      weightGPA = 0.5; weightQ = 0.4; weightT = 0.1; break;
    case "taibah":
      weightGPA = 0.4; weightQ = 0.3; weightT = 0.3; break;
    case "kfupm":
      weightGPA = 0.1; weightQ = 0.5; weightT = 0.4; break;
    default:
      weightGPA = 0.3; weightQ = 0.3; weightT = 0.4;
  }

  // حساب النسبة الموزونة حسب أوزان الجامعة
  let weighted = (gpa*weightGPA) + (q*weightQ) + (t*weightT);

  // اقتراح التخصصات حسب النسبة
  let suggestions = [];
  if(weighted >= 95){ suggestions.push("الطب"); }
  if(weighted >= 92){ suggestions.push("الصيدلة"); }
  if(weighted >= 90){ suggestions.push("الهندسة"); }
  if(weighted >= 88){ suggestions.push("علوم الحاسوب"); }
  if(weighted >= 85){ suggestions.push("إدارة أعمال"); }
  if(weighted >= 80){ suggestions.push("علوم اجتماعية"); }
  if(weighted >= 70 && weighted < 80){ suggestions.push("تربية، فنون، حاسوب مبتدئ"); }
  if(weighted >= 60 && weighted < 70){ suggestions.push("أدبي عام، معهد مهني"); }

  let uniName = document.getElementById("university").selectedOptions[0].text;

  // إخراج النتيجة
  document.getElementById("result").innerHTML = `
  🏛️ الجامعة: <b>${uniName}</b><br>
  📊 النسبة الموزونة التقريبية: <b>${weighted.toFixed(2)}%</b><br><br>
  🤖 تحليل الذكاء الاصطناعي:<br>
  - النسبة تعتبر <b>${weighted >= 85 ? "قوية للقبول" : "تحتاج تحسين"}</b><br>
  - ${weighted < 85 ? "ينصح برفع درجات القدرات والتحصيلي لزيادة فرصة القبول." : "يمكنك التفكير في التخصص المناسب."}<br><br>
  💡 التخصصات المناسبة لك: <b>${suggestions.length > 0 ? suggestions.join(", ") : "لا يوجد تخصص مطابق للنسبة الحالية"}</b><br><br>
  ⚠️ ملاحظة: النسب تقريبية وقد تختلف حسب الجامعة والتخصص والسنة.
  `;
});
</script>

</body>
</html>
