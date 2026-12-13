<!DOCTYPE html>
<html lang="el">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Σπυροεκπομπή | Official Website</title>
<meta name="description" content="Η επίσημη ιστοσελίδα της Σπυροεκπομπής! Γνώρισε τον παρουσιαστή, παίξε παιχνίδια και ανακάλυψε τα επεισόδια και τα backstage.">
<meta name="google-site-verification" content="idhB52p2Mwy_oxVA0RYZUDwfEJjpnRHJ7GGSD10pNgM">
<meta name="theme-color" content="#090817">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box;scroll-behavior:smooth}

body{
 margin:0;
 background:#090817;
 color:white;
 font-family:'Outfit',Arial,sans-serif;
}

header{
 position:sticky;
 top:0;
 z-index:100;
 background:#100d20ee;
 backdrop-filter:blur(12px);
 border-bottom:1px solid #39304c;
 padding:14px 5%;
 display:flex;
 justify-content:space-between;
 align-items:center;
}

.logo{
 font-size:22px;
 font-weight:900;
 background:linear-gradient(90deg,#ff3b9d,#36dfff);
 background-clip:text;
 -webkit-background-clip:text;
 color:transparent;
}

.menuBtn{
 background:#211b36;
 border:1px solid #514064;
 color:white;
 border-radius:10px;
 padding:9px 14px;
 font-size:23px;
 cursor:pointer;
}

nav{
 display:none;
 position:absolute;
 right:5%;
 top:65px;
 background:#19142a;
 border:1px solid #514064;
 border-radius:14px;
 padding:12px;
 min-width:190px;
}

nav.open{display:block}

nav a{
 display:block;
 color:white;
 text-decoration:none;
 padding:12px;
 border-radius:8px;
}

nav a:hover{
 background:#342344;
 color:#ff6bb5;
}

.hero{
 min-height:560px;
 padding:75px 7%;
 display:flex;
 align-items:center;
 background:
 linear-gradient(90deg,#090817f2,#090817a8),
 url('https://images.unsplash.com/photo-1478720568477-152d9b164e26?auto=format&fit=crop&w=1800&q=85') center/cover;
}

.heroContent{max-width:680px}

.tag{
 color:#42e5ff;
 font-weight:800;
 letter-spacing:3px;
 font-size:13px;
}

h1{
 font-size:clamp(48px,10vw,90px);
 line-height:.98;
 margin:20px 0;
 font-weight:900;
}

h1 span{color:#ff3b9d}

.hero p{
 font-size:18px;
 color:#ded9eb;
 line-height:1.7;
}

.btn{
 display:inline-block;
 background:linear-gradient(90deg,#ff2996,#d20c77);
 border:0;
 border-radius:30px;
 padding:13px 22px;
 color:white;
 font-weight:800;
 text-decoration:none;
 cursor:pointer;
 margin-top:12px;
}

.btn:hover{filter:brightness(1.15)}

section{
 padding:65px 6%;
 max-width:1200px;
 margin:auto;
}

.eyebrow{
 color:#38dfff;
 font-size:13px;
 font-weight:800;
 letter-spacing:3px;
}

h2{
 font-size:clamp(29px,5vw,42px);
 margin:10px 0 15px;
}

p{
 color:#c6c1d5;
 line-height:1.7;
}

.panel{
 background:linear-gradient(145deg,#1b1730,#111022);
 border:1px solid #443453;
 border-radius:22px;
 padding:25px;
 margin-top:24px;
}

.grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
 gap:18px;
 margin-top:25px;
}

.card{
 background:#19162b;
 border:1px solid #403451;
 border-radius:18px;
 padding:22px;
}

.card h3{margin:10px 0}

.emoji{font-size:38px}

input{
 width:100%;
 padding:14px;
 border:1px solid #655374;
 background:#0d0b19;
 color:white;
 border-radius:10px;
 font-size:16px;
 margin:10px 0;
}

#episodeArea{display:none}

video{
 width:100%;
 border-radius:12px;
 margin:12px 0;
 background:black;
}

.gameBox{
 background:#151226;
 border:1px solid #4b3b62;
 padding:22px;
 border-radius:18px;
 margin-top:18px;
}

.gameBox button{margin:5px}

.answer{
 display:block;
 width:100%;
 text-align:left;
 background:#27203a;
 border:1px solid #514064;
 color:white;
 padding:13px;
 border-radius:10px;
 margin:9px 0;
 cursor:pointer;
}

.answer:hover{border-color:#ff3b9d}

#reactionButton{
 background:#39223e;
 color:white;
 border:2px solid #ff3b9d;
 border-radius:15px;
 padding:25px;
 width:100%;
 font-size:20px;
 font-weight:800;
 cursor:pointer;
}

.gallery{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:15px;
 margin-top:25px;
}

.gallery img{
 width:100%;
 height:220px;
 object-fit:cover;
 border-radius:15px;
 border:1px solid #4b3b62;
}

.presenterName{
 color:#ff4aa5;
 font-size:28px;
 font-weight:900;
}

.historyYear{
 font-size:55px;
 font-weight:900;
 color:#ff4aa5;
}

.small{
 font-size:13px;
 color:#9289a6;
}

footer{
 text-align:center;
 padding:35px 15px;
 border-top:1px solid #352b45;
 color:#9e96b2;
}

@media(min-width:850px){
 .menuBtn{display:none}
 nav{
  display:flex;
  position:static;
  background:none;
  border:0;
  padding:0;
  min-width:0;
  gap:4px;
 }
 nav a{padding:10px}
}

@media(max-width:500px){
 .hero{min-height:500px}
 header{padding:13px 4%}
 .logo{font-size:18px}
}
</style>
</head>

<body>

<header>
 <div class="logo">🎬 ΣΠΥΡΟΕΚΠΟΜΠΗ</div>

 <button class="menuBtn" onclick="toggleMenu()" aria-label="Μενού">☰</button>

 <nav id="menu">
  <a href="#home" onclick="closeMenu()">Αρχική</a>
  <a href="#episodes" onclick="closeMenu()">Επεισόδια</a>
  <a href="#games" onclick="closeMenu()">Παιχνίδια</a>
  <a href="#presenter" onclick="closeMenu()">Παρουσιαστής</a>
  <a href="#history" onclick="closeMenu()">Ιστορία</a>
  <a href="#backstage" onclick="closeMenu()">Backstage</a>
 </nav>
</header>

<main>

<!-- ΑΡΧΙΚΗ -->

<div class="hero" id="home">
 <div class="heroContent">
  <div class="tag">ΦΩΤΑ • ΚΑΜΕΡΑ • ΠΑΜΕ!</div>

  <h1>Η <span>ΣΠΥΡΟ</span><br>ΕΚΠΟΜΠΗ</h1>

  <p>
   Καλώς ήρθες στον κόσμο της Σπυροεκπομπής!
   Ψυχαγωγία, παιχνίδια, προκλήσεις και μοναδικές
   στιγμές από το 2022.
  </p>

  <a class="btn" href="#episodes">▶ ΕΠΕΙΣΟΔΙΑ</a>
  <a class="btn" href="#games">🎮 ΠΑΙΧΝΙΔΙΑ</a>
 </div>
</div>

<!-- ΕΚΠΟΜΠΗ -->

<section id="about">
 <div class="eyebrow">WELCOME TO THE SHOW</div>
 <h2>Καλώς ήρθες στη Σπυροεκπομπή!</h2>

 <p>
  Η Σπυροεκπομπή είναι μια ψυχαγωγική εκπομπή
  που δημιουργήθηκε για να προσφέρει διασκέδαση,
  γέλιο και ξεχωριστές στιγμές.
  Ο Σπύρος παίρνει θέση, η κάμερα γράφει
  και το πρόγραμμα ξεκινά!
 </p>

 <div class="grid">
  <div class="card">
   <div class="emoji">🎤</div>
   <h3>Παρουσίαση</h3>
   <p>Ο Σπύρος βρίσκεται στο επίκεντρο κάθε επεισοδίου.</p>
  </div>

  <div class="card">
   <div class="emoji">⚡</div>
   <h3>Προκλήσεις</h3>
   <p>Δοκιμασίες και διασκεδαστικές στιγμές.</p>
  </div>

  <div class="card">
   <div class="emoji">😂</div>
   <h3>Ψυχαγωγία</h3>
   <p>Μοναδικές στιγμές και πολύ γέλιο!</p>
  </div>
 </div>
</section>

<!-- ΕΠΕΙΣΟΔΙΑ VIP -->

<section id="episodes">
 <div class="eyebrow">EXCLUSIVE CONTENT</div>
 <h2>🔒 Τα επεισόδια της Σπυροεκπομπής</h2>

 <div class="panel">
  <h3>Έχεις κωδικό πρόσβασης;</h3>

  <p>
   Βάλε τον κωδικό που σου έδωσε ο Σπύρος
   για να δεις τα αποκλειστικά επεισόδια!
  </p>

  <input id="episodePassword" type="password"
   placeholder="Εισαγωγή κωδικού">

  <button class="btn" onclick="unlockEpisodes()">
   ▶ ΠΡΟΒΟΛΗ ΕΠΕΙΣΟΔΙΩΝ
  </button>

  <p id="passwordMessage"></p>

  <div id="episodeArea">
   <h3>🎬 Καλώς ήρθες στα αποκλειστικά επεισόδια!</h3>

   <!-- ΠΡΟΣΘΗΚΗ ΒΙΝΤΕΟ YOUTUBE -->
   <h4>🎬 Αποκλειστικό βίντεο</h4>
   <div style="position:relative;width:100%;padding-bottom:56.25%;height:0;overflow:hidden;border-radius:12px;margin:12px 0;background:black">
    <iframe
     src="https://www.youtube-nocookie.com/embed/7pmiXAT1blo"
     title="Αποκλειστικό επεισόδιο Σπυροεκπομπής"
     style="position:absolute;top:0;left:0;width:100%;height:100%;border:0"
     allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
     referrerpolicy="strict-origin-when-cross-origin"
     allowfullscreen>
    </iframe>
   </div>

   <h4>Επεισόδιο 1</h4>
   <video controls playsinline preload="metadata">
    <source src="video1.mp4" type="video/mp4">
   </video>

   <h4>Επεισόδιο 2</h4>
   <video controls playsinline preload="metadata">
    <source src="video2.mp4" type="video/mp4">
   </video>

   <p class="small">
    Για να εμφανιστούν τα βίντεο, ανέβασε τα αρχεία
    video1.mp4 και video2.mp4 στο ίδιο repository
    με το index.html.
   </p>
  </div>
 </div>
</section>

<!-- ΠΑΙΧΝΙΔΙΑ -->

<section id="games">
 <div class="eyebrow">PLAY ZONE</div>
 <h2>🎮 Παιχνίδια</h2>

 <p>Ώρα να δοκιμάσεις τις γνώσεις και τα αντανακλαστικά σου!</p>

 <div class="grid">
  <div class="card">
   <div class="emoji">🧠</div>
   <h3>Κουίζ Σπυροεκπομπής</h3>
   <p>Πόσο καλά γνωρίζεις την εκπομπή;</p>
   <button class="btn" onclick="showGame('quiz')">ΠΑΙΞΕ ΤΩΡΑ</button>
  </div>

  <div class="card">
   <div class="emoji">⚡</div>
   <h3>Δοκιμασία αντίδρασης</h3>
   <p>Πόσο γρήγορα αντιδράς;</p>
   <button class="btn" onclick="showGame('reaction')">ΠΑΙΞΕ ΤΩΡΑ</button>
  </div>

  <div class="card">
   <div class="emoji">🔢</div>
   <h3>Μάντεψε τον αριθμό</h3>
   <p>Βρες τον κρυφό αριθμό από το 1 έως το 10.</p>
   <button class="btn" onclick="showGame('number')">ΠΑΙΞΕ ΤΩΡΑ</button>
  </div>
 </div>

 <div class="gameBox" id="quiz" style="display:none">
  <h3>🧠 Κουίζ Σπυροεκπομπής</h3>
  <p id="question"></p>
  <div id="answers"></div>
  <p id="quizMessage"></p>
  <button class="btn" onclick="nextQuestion()">ΕΠΟΜΕΝΗ ΕΡΩΤΗΣΗ</button>
  <button class="btn" onclick="restartQuiz()">ΑΠΟ ΤΗΝ ΑΡΧΗ</button>
 </div>

 <div class="gameBox" id="reaction" style="display:none">
  <h3>⚡ Δοκιμασία αντίδρασης</h3>
  <p>Περίμενε να γίνει πράσινο και πάτησε όσο πιο γρήγορα μπορείς!</p>
  <button class="btn" id="reactionStart" onclick="startReaction()">ΕΝΑΡΞΗ</button>
  <button id="reactionButton" onclick="reactionClick()" disabled>ΠΕΡΙΜΕΝΕ...</button>
  <p id="reactionResult"></p>
 </div>

 <div class="gameBox" id="number" style="display:none">
  <h3>🔢 Μάντεψε τον αριθμό</h3>
  <p>Σκέφτηκα έναν αριθμό από το 1 έως το 10. Ποιος είναι;</p>
  <input id="numberGuess" type="number" min="1" max="10" placeholder="Γράψε έναν αριθμό">
  <button class="btn" onclick="guessNumber()">ΕΛΕΓΧΟΣ</button>
  <p id="numberMessage"></p>
  <button class="btn" onclick="newNumber()">ΝΕΟ ΠΑΙΧΝΙΔΙ</button>
 </div>
</section>

<!-- ΠΑΡΟΥΣΙΑΣΤΗΣ -->

<section id="presenter">
 <div class="eyebrow">MEET THE PRESENTER</div>
 <h2>🎤 Ο Παρουσιαστής</h2>

 <div class="panel">
  <div class="presenterName">Σπύρος Δημητρόπουλος</div>

  <h3>Ο δημιουργός και παρουσιαστής της εκπομπής!</h3>

  <p>
   Γνώρισε τον άνθρωπο πίσω από τη Σπυροεκπομπή.
   Τον δημιουργό που έδωσε ζωή σε αυτή την ιδέα!
  </p>

  <button class="btn" onclick="showPresenter()">
   ΜΑΘΕΤΕ ΠΕΡΙΣΣΟΤΕΡΑ
  </button>

  <div id="presenterInfo" style="display:none;margin-top:22px">
   <h3 style="color:#36dfff">Η ιστορία πίσω από την εκπομπή</h3>

   <p>
    Τη Σπυροεκπομπή δημιούργησε ο
    Σπύρος Δημητρόπουλος το 2022,
    με πολλή αγάπη, φαντασία και μεράκι.
   </p>

   <p>
    Όλα ξεκίνησαν από μια απλή ιδέα.
    Το πρώτο επεισόδιο γυρίστηκε στο μεγάλο
    μπαλκόνι της γιαγιάς, εκεί όπου ξεκίνησε
    η ιστορία της εκπομπής.
   </p>

   <p>
    Η αγάπη για την ψυχαγωγία, την παρουσίαση
    και τη δημιουργία έδωσε στην εκπομπή
    τη δική της ξεχωριστή ταυτότητα.
   </p>

   <p>
    Σήμερα η Σπυροεκπομπή συνεχίζει να
    δημιουργεί νέες ιδέες, παιχνίδια,
    προκλήσεις και διασκεδαστικές στιγμές.
   </p>

   <p style="color:#ff70b5;font-weight:800">
    Από το 2022 μέχρι σήμερα, η ιστορία συνεχίζεται!
   </p>
  </div>
 </div>
</section>

<!-- ΙΣΤΟΡΙΑ -->

<section id="history">
 <div class="eyebrow">OUR STORY</div>
 <h2>Η ιστορία μας</h2>

 <div class="panel">
  <div class="historyYear">2022</div>
  <h3>Όλα ξεκίνησαν τότε!</h3>

  <p>
   Η Σπυροεκπομπή υπάρχει από το 2022.
   Το πρώτο επεισόδιο γυρίστηκε στο μεγάλο
   μπαλκόνι της γιαγιάς.
   Από τότε, η ιστορία συνεχίζεται!
  </p>
 </div>
</section>

<!-- BACKSTAGE -->

<section id="backstage">
 <div class="eyebrow">BEHIND THE CAMERAS</div>
 <h2>📸 Backstage – Στα παρασκήνια</h2>

 <p>
  Μια ματιά στον μαγικό κόσμο της τηλεοπτικής παραγωγής:
  κάμερες, φώτα, στούντιο και control room!
 </p>

 <div class="gallery">
  <img src="https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=900&q=85"
   alt="Εξοπλισμός στούντιο παραγωγής">

  <img src="https://images.unsplash.com/photo-1478720568477-152d9b164e26?auto=format&fit=crop&w=900&q=85"
   alt="Φώτα και χώρος κινηματογραφικής παραγωγής">

  <img src="https://images.unsplash.com/photo-1492619375914-88005aa9e8fb?auto=format&fit=crop&w=900&q=85"
   alt="Κάμερα και εξοπλισμός παραγωγής">
 </div>

 <p class="small">
  Ενδεικτικές φωτογραφίες τηλεοπτικής και κινηματογραφικής παραγωγής.
  Δεν απεικονίζουν το πραγματικό πλατό της εκπομπής.
 </p>
</section>

<!-- ΕΠΙΚΟΙΝΩΝΙΑ -->

<section id="contact">
 <div class="panel" style="text-align:center">
  <div class="eyebrow">STAY TUNED</div>
  <h2>Η Σπυροεκπομπή συνεχίζεται!</h2>
  <p>Από το 2022 μέχρι σήμερα!</p>
  <a class="btn" href="#home">ΕΠΙΣΤΡΟΦΗ ΣΤΗΝ ΑΡΧΗ</a>
 </div>
</section>

</main>

<footer>
 <div class="logo">🎬 ΣΠΥΡΟΕΚΠΟΜΠΗ</div>
 <p>Η επίσημη ιστοσελίδα της Σπυροεκπομπής</p>
 © 2026 Σπυροεκπομπή
</footer>

<script>
function toggleMenu(){
 document.getElementById("menu").classList.toggle("open");
}

function closeMenu(){
 document.getElementById("menu").classList.remove("open");
}

function unlockEpisodes(){
 const password=document.getElementById("episodePassword").value;
 const message=document.getElementById("passwordMessage");

 if(password==="stonaera22"){
  document.getElementById("episodeArea").style.display="block";
  message.textContent="✅ Ο κωδικός είναι σωστός!";
  message.style.color="#43e5a0";
 }else{
  message.textContent="❌ Λάθος κωδικός. Δοκίμασε ξανά!";
  message.style.color="#ff5b83";
 }
}

function showPresenter(){
 const info=document.getElementById("presenterInfo");

 if(info.style.display==="none"){
  info.style.display="block";
 }else{
  info.style.display="none";
 }
}

function showGame(id){
 ["quiz","reaction","number"].forEach(x=>{
  document.getElementById(x).style.display="none";
 });

 document.getElementById(id).style.display="block";

 if(id==="quiz" && questionIndex===0 && !quizStarted){
  loadQuestion();
 }

 document.getElementById(id).scrollIntoView({
  behavior:"smooth",
  block:"center"
 });
}

let questionIndex=0;
let score=0;
let quizStarted=false;

const questions=[
 {
  q:"Πόσα χρόνια υπάρχει η Σπυροεκπομπή;",
  a:["Από το 2022","Από το 2020","Από το 2024"],
  correct:0
 },
 {
  q:"Πού γυρίστηκε το πρώτο επεισόδιο;",
  a:["Στο στούντιο","Στο μεγάλο μπαλκόνι της γιαγιάς","Στο σχολείο"],
  correct:1
 },
 {
  q:"Ποιος δημιούργησε τη Σπυροεκπομπή;",
  a:["Ο Σπύρος Δημητρόπουλος","Ένας τραγουδιστής","Ένας παρουσιαστής ειδήσεων"],
  correct:0
 }
];

function loadQuestion(){
 const q=questions[questionIndex];

 document.getElementById("question").textContent=q.q;
 document.getElementById("answers").innerHTML="";

 q.a.forEach((answer,i)=>{
  const button=document.createElement("button");
  button.className="answer";
  button.textContent=answer;
  button.onclick=()=>answerQuiz(i);
  document.getElementById("answers").appendChild(button);
 });

 document.getElementById("quizMessage").textContent="";
}

function answerQuiz(choice){
 const q=questions[questionIndex];

 if(choice===q.correct){
  score++;
  document.getElementById("quizMessage").textContent="✅ Σωστά! Μπράβο!";
 }else{
  document.getElementById("quizMessage").textContent=
   "❌ Η σωστή απάντηση είναι: "+q.a[q.correct];
 }

 document.querySelectorAll("#answers button").forEach(b=>{
  b.disabled=true;
 });
}

function nextQuestion(){
 if(!quizStarted){
  quizStarted=true;
  loadQuestion();
  return;
 }

 questionIndex++;

 if(questionIndex>=questions.length){
  document.getElementById("question").textContent=
   "Τέλος κουίζ! Το σκορ σου: "+score+"/"+questions.length;
  document.getElementById("answers").innerHTML="";
  document.getElementById("quizMessage").textContent="Μπράβο που έπαιξες!";
  return;
 }

 loadQuestion();
}

function restartQuiz(){
 questionIndex=0;
 score=0;
 quizStarted=true;
 loadQuestion();
}

let reactionTimer;
let reactionReady=false;
let reactionStartTime=0;

function startReaction(){
 clearTimeout(reactionTimer);
 reactionReady=false;

 document.getElementById("reactionResult").textContent="";
 document.getElementById("reactionButton").disabled=true;
 document.getElementById("reactionButton").style.background="#39223e";
 document.getElementById("reactionButton").textContent="ΠΕΡΙΜΕΝΕ...";
 document.getElementById("reactionStart").disabled=true;

 reactionTimer=setTimeout(()=>{
  reactionReady=true;
  reactionStartTime=Date.now();
  document.getElementById("reactionButton").disabled=false;
  document.getElementById("reactionButton").style.background="#168b54";
  document.getElementById("reactionButton").textContent="ΠΑΤΑ ΤΩΡΑ!";
 },1500+Math.random()*3000);
}

function reactionClick(){
 if(!reactionReady){
  clearTimeout(reactionTimer);
  document.getElementById("reactionResult").textContent="😅 Πολύ νωρίς! Ξεκίνα ξανά.";
  document.getElementById("reactionStart").disabled=false;
  document.getElementById("reactionButton").disabled=true;
  return;
 }

 const ms=Date.now()-reactionStartTime;

 document.getElementById("reactionResult").textContent=
  "⚡ Ο χρόνος σου: "+ms+" ms!";

 reactionReady=false;
 document.getElementById("reactionButton").disabled=true;
 document.getElementById("reactionStart").disabled=false;
 document.getElementById("reactionButton").style.background="#39223e";
 document.getElementById("reactionButton").textContent="ΠΕΡΙΜΕΝΕ...";
}

let secretNumber=Math.floor(Math.random()*10)+1;

function guessNumber(){
 const guess=Number(document.getElementById("numberGuess").value);
 const msg=document.getElementById("numberMessage");

 if(guess<1||guess>10||!Number.isInteger(guess)){
  msg.textContent="Γράψε έναν αριθμό από το 1 έως το 10.";
 }else if(guess===secretNumber){
  msg.textContent="🎉 Μπράβο! Βρήκες τον αριθμό!";
 }else if(guess<secretNumber){
  msg.textContent="⬆️ Δοκίμασε μεγαλύτερο αριθμό!";
 }else{
  msg.textContent="⬇️ Δοκίμασε μικρότερο αριθμό!";
 }
}

function newNumber(){
 secretNumber=Math.floor(Math.random()*10)+1;
 document.getElementById("numberGuess").value="";
 document.getElementById("numberMessage").textContent="Νέος αριθμός! Καλή τύχη!";
}

loadQuestion();
</script>

</body>
</html>
