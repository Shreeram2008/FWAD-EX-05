Ex.05 Complex Problem: Restaurant Website

AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vanga Sapduvom</title>
<style>
*,*::before,*::after{box-sizing:border-box}
body{margin:0;font-family:Arial,Helvetica,sans-serif;color:rgb(114,74,225);
  background-color:#6a4fd6;background-image:linear-gradient(160deg,#8e6cf0 0%,#5a3fc0 50%,#3b2a8f 100%);background-attachment:fixed}
.nav{background:pink;width:100%;padding:10px;text-align:center;position:fixed;top:0;left:0;z-index:5}
.nav a{color:darkblue;margin:0 20px;text-decoration:underline;font-size:16px}
.nav a[aria-current="page"]{font-weight:bold}
.footer{background:coral;color:black;width:100%;text-align:center;padding:3px;position:fixed;bottom:0;left:0;font-size:14px}
main{padding:60px 0 60px}
section{display:none}
section.on{display:block}
h1{color:whitesmoke;font-size:clamp(40px,10vw,80px);margin:50px 0 0 20px}
h2{font-weight:normal;font-size:clamp(24px,5vw,35px);margin:0 0 0 25px;color:#ffe1f0}
p{text-align:center;font-size:18px;color:#f0e8ff}
.quote{color:#fff}
.pics{text-align:center}
.pic{display:inline-flex;align-items:center;justify-content:center;width:min(286px,80vw);height:350px;margin:20px;background:rgba(255,255,255,.18);border:3px solid rebeccapurple;font-size:90px;color:#fff}
.cards{display:flex;flex-wrap:wrap;justify-content:center;gap:30px;padding:20px 10px 60px}
.card{background:blueviolet;text-align:center;font-size:18px;border-radius:10px;padding:20px;width:190px;border:3px solid rebeccapurple;color:#fff}
.card .img{height:150px;border-radius:10px;background:rgba(255,255,255,.2);display:flex;align-items:center;justify-content:center;font-size:64px}
.card h3{margin:12px 0 4px}
.card p{margin:0;color:#fff}
.info{padding:10px}
.info h2{margin-top:24px}
.info a{color:#ffe1f0}
</style>
</head>
<body>
<div class="nav">
  <a href="#home">HOME</a>
  <a href="#menu">MENU</a>
  <a href="#admin">ADMIN</a>
  <a href="#contact">CONTACT</a>
</div>

<main>
<section id="home">
  <h1>VANGA SAPDUVOM</h1>
  <h2>Sooru than Mukkiyam!</h2>
  <p class="quote"><b>EAT HEALTHY, STAY HEALTHY!!!</b></p>
  <p>One who knows hunger knows the value of a handful of rice; do not waste food.</p>
  <div class="pics">
    <div class="pic" role="img" aria-label="Chef">&#128104;&#8205;&#127859;</div>
    <div class="pic" role="img" aria-label="Restaurant">&#127869;&#65039;</div>
  </div>
</section>

<section id="menu">
  <h1>MENU</h1>
  <div class="cards">
    <div class="card"><div class="img">&#129374;</div><h3>Dosa</h3><p>Rs. 50</p></div>
    <div class="card"><div class="img">&#9898;</div><h3>Idly</h3><p>Rs. 10</p></div>
    <div class="card"><div class="img">&#129371;</div><h3>Parotta</h3><p>Rs. 20</p></div>
    <div class="card"><div class="img">&#127790;</div><h3>Chapathi</h3><p>Rs. 20</p></div>
    <div class="card"><div class="img">&#127835;</div><h3>Chicken Biriyani</h3><p>Rs. 170</p></div>
  </div>
</section>

<section id="admin">
  <h1>ADMINISTRATION TEAM</h1>
  <div class="cards">
    <div class="card"><div class="img">&#128100;</div><h3>ARUMUGAM</h3><p>FOUNDER</p></div>
    <div class="card"><div class="img">&#128100;</div><h3>MURUGAN</h3><p>Manager</p></div>
    <div class="card"><div class="img">&#128100;</div><h3>SELVI</h3><p>CEO</p></div>
    <div class="card"><div class="img">&#128104;&#8205;&#127859;</div><h3>KARTHIK</h3><p>Executive Chef</p></div>
  </div>
</section>

<section id="contact">
  <h1>CONTACT</h1>
  <div class="info">
    <h2>Visit us at:</h2>
    <p>Vanga Sapduvom<br>123, teacher&rsquo;s colony,<br>kodungaiyur, chennai-118</p>
    <h2>Phone:</h2>
    <p><a href="tel:+917397343738">+91 7397343738</a></p>
    <h2>Email ID:</h2>
    <p><a href="mailto:sooru123@gmail.com">sooru123@gmail.com</a></p>
  </div>
</section>
</main>

<div class="footer">&copy; VANGA SAPDUVOM</div>

<script>
(function(){
  var names=["home","menu","admin","contact"];
  var links=document.querySelectorAll(".nav a");
  function show(){
    var h=(location.hash||"").slice(1);
    if(names.indexOf(h)<0)h="home";
    names.forEach(function(n){document.getElementById(n).classList.toggle("on",n===h)});
    links.forEach(function(a){
      if(a.getAttribute("href")==="#"+h)a.setAttribute("aria-current","page");
      else a.removeAttribute("aria-current");
    });
    window.scrollTo(0,0);
  }
  window.addEventListener("hashchange",show);
  show();
})();
</script>
</body>
</html>

OUTPUT:
<img width="1280" height="800" alt="screenshot-home" src="https://github.com/user-attachments/assets/c6859b7b-6fd8-40ae-a43e-bbae1ec58057" />
<img width="1280" height="800" alt="screenshot-menu" src="https://github.com/user-attachments/assets/151ad6af-3939-4616-ada8-3a11dd280b96" />
<img width="1280" height="800" alt="screenshot-admin" src="https://github.com/user-attachments/assets/373077ed-7002-4224-a88f-eea56f09ed6d" />
<img width="1280" height="800" alt="screenshot-contact" src="https://github.com/user-attachments/assets/592e2852-4685-450c-8a3f-0070f84c0f9b" />





RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
