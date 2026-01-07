<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>منصة مجتبى للاختبارات الذكية</title>

<style>
body{font-family:Tahoma;background:#f4fffb;margin:0}
header{background:#1fa37a;color:#fff;padding:15px;text-align:center}
.box{max-width:900px;margin:auto;padding:15px}
.card{background:#fff;border-radius:12px;padding:15px;margin-bottom:12px;box-shadow:0 4px 12px rgba(0,0,0,.1)}
button{background:#1fa37a;color:#fff;border:0;border-radius:8px;padding:10px 14px;margin:5px;cursor:pointer}
input,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #ccc}
.choice{background:#eef;border-radius:8px;padding:8px;margin:6px 0;cursor:pointer}
.choice:hover{background:#dff}
#timer{color:#c00;font-weight:bold}
.comment{background:#f0fffb;border-right:4px solid #1fa37a;padding:8px;margin-top:6px}
</style>
</head>

<body>

<header>
<h2>منصة مجتبى للاختبارات الذكية</h2>
<p>رياضيات السادس العلمي – الأعداد المركبة (وزاري)</p>
</header>

<div class="box">

<!-- البداية -->
<div class="card" id="startBox">
<input id="studentName" placeholder="اكتب اسمك">
<br><br>
<button onclick="startTest()">ابدأ الاختبار</button>
</div>

<!-- الاختبار -->
<div class="card" id="quizBox" style="display:none">
<div id="timer"></div>
<p id="counter"></p>
<h3 id="question"></h3>
<div id="choices"></div>
</div>

<!-- النتيجة -->
<div class="card" id="resultBox" style="display:none">
<h3 id="resultText"></h3>
<p id="msg"></p>
<button onclick="restart()">إعادة الاختبار</button>
<button onclick="goHome()">الرجوع للبداية</button>
</div>

<!-- الآراء -->
<div class="card">
<h3>🗣️ شاركنا رأيك</h3>
<input id="fbName" placeholder="اسمك">
<textarea id="fbText" placeholder="اكتب رأيك عن المنصة"></textarea>
<button onclick="addComment()">إرسال الرأي</button>
<div id="comments"></div>
</div>

</div>

<script>
// ===== أسئلة وزارية =====
const questions = [
{q:"(3+2i)+(1+4i)=؟",c:["4+6i","4+2i","3+6i"],a:0},
{q:"i×i = ؟",c:["-1","1","0"],a:0},
{q:"|2+3i| = ؟",c:["√13","5","√12"],a:0},
{q:"(1+i)² = ؟",c:["2i","-1+2i","1+2i"],a:0},
{q:"إذا z=3-4i فما مرافقه؟",c:["3+4i","-3+4i","3-4i"],a:0},
{q:"(2+i)(1-i)=؟",c:["3-i","1+i","2+3i"],a:0},
{q:"عدد تخيلي صرف هو:",c:["5i","3+2i","4"],a:0},
{q:"إذا z=1+i فما z(1-i)=؟",c:["2","0","1+i"],a:0}
];

let index=0,score=0,time=60,timer;

// ===== بدء =====
function startTest(){
let name=document.getElementById("studentName").value.trim();
if(!name)return alert("اكتب اسمك");
localStorage.setItem("student",name);

index=0;score=0;time=60;
document.getElementById("startBox").style.display="none";
document.getElementById("resultBox").style.display="none";
document.getElementById("quizBox").style.display="block";

timer=setInterval(()=>{
document.getElementById("timer").textContent="الوقت: "+time;
time--;
if(time<0) finish();
},1000);

show();
}

function show(){
document.getElementById("counter").textContent=
`سؤال ${index+1} من ${questions.length}`;

let q=questions[index];
question.textContent=q.q;
choices.innerHTML="";
q.c.forEach((x,i)=>{
let d=document.createElement("div");
d.className="choice";
d.textContent=x;
d.onclick=()=>answer(i);
choices.appendChild(d);
});
}

function answer(i){
if(i===questions[index].a)score++;
index++;
index<questions.length?show():finish();
}

function finish(){
clearInterval(timer);
quizBox.style.display="none";
resultBox.style.display="block";

let name=localStorage.getItem("student");
resultText.textContent=`${name} درجتك ${score}/${questions.length}`;

msg.textContent=
score>=6?"🔥 ممتاز استمر":"📘 راجع الفصل وتعيدها وتنجح";
}

function restart(){startTest();}
function goHome(){
resultBox.style.display="none";
startBox.style.display="block";
}

// ===== آراء =====
function addComment(){
let n=fbName.value.trim();
let t=fbText.value.trim();
if(!n||!t)return;

let arr=JSON.parse(localStorage.getItem("comments")||"[]");
arr.unshift({n,t});
localStorage.setItem("comments",JSON.stringify(arr));
fbName.value="";fbText.value="";
loadComments();
}

function loadComments(){
comments.innerHTML="";
let arr=JSON.parse(localStorage.getItem("comments")||"[]");
arr.forEach(c=>{
let d=document.createElement("div");
d.className="comment";
d.textContent=`${c.n}: ${c.t}`;
comments.appendChild(d);
});
}
loadComments();
</script>

</body>
</html>
