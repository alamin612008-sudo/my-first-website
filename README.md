
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ALAMIN | Personal Website</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
 background:#080817;
 color:white;
 font-family:Arial,sans-serif;
 text-align:center;
 overflow-x:hidden;
}
header{padding:25px;color:#00eaff;font-size:25px;font-weight:bold}
.hero{padding:100px 15px 70px}
h1{
 font-size:55px;
 background:linear-gradient(90deg,#00eaff,#a855f7);
 color:transparent;
 background-clip:text;
}
.hero p{margin:20px;font-size:18px;color:#ccc}
.orb{
 width:180px;height:180px;margin:35px auto;
 border-radius:50%;
 background:radial-gradient(circle at 30% 30%,#fff,#00eaff 25%,#5425db 60%,#09091c 80%);
 box-shadow:0 0 60px #7b2cff;
 animation:float 3s ease-in-out infinite;
}
@keyframes float{
 0%,100%{transform:translateY(0) rotate(0)}
 50%{transform:translateY(-20px) rotate(15deg)}
}
button{
 padding:14px 28px;border:0;border-radius:30px;
 background:#00eaff;color:#080817;font-weight:bold;
}
section{padding:45px 20px}
h2{color:#00eaff;margin-bottom:20px}
.card{
 background:#17172d;padding:25px;margin:15px auto;
 max-width:500px;border-radius:18px;
 border:1px solid #39395d;
}
footer{padding:30px;color:#aaa}
</style>
</head>
<body>
<header>ALAMIN.</header>
<div class="hero">
 <div class="orb"></div>
 <h1>HELLO, I'M ALAMIN</h1>
 <p>Welcome to my personal website.</p>
 <p>Dream Big. Work Hard. Become a Developer.</p>
 <button onclick="document.getElementById('about').scrollIntoView({behavior:'smooth'})">Explore More</button>
</div>
<section id="about">
 <h2>ABOUT ME</h2>
 <div class="card">Hello! My name is Alamin. I am learning programming and creating my digital world.</div>
</section>
<section>
 <h2>MY SKILLS</h2>
 <div class="card">HTML • CSS • JavaScript</div>
</section>
<section>
 <h2>MY PROJECTS</h2>
 <div class="card">My First Personal Website 🚀</div>
</section>
<section>
 <h2>CONTACT ME</h2>
 <div class="card">Welcome to my digital world!</div>
</section>
<footer>© 2026 ALAMIN. All Rights Reserved.</footer>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alamin | Personal Website</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Arial, sans-serif;
  background: #080817;
  color: white;
  overflow-x: hidden;
}

header {
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: rgba(15,15,40,0.8);
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  color: #a78bfa;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 15px;
  font-size: 13px;
}

.hero {
  min-height: 85vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 40px 20px;
  background: radial-gradient(circle, #29205d, #080817 70%);
}

.hero h1 {
  font-size: clamp(48px, 12vw, 85px);
  background: linear-gradient(90deg,#a78bfa,#38bdf8,#f0abfc);
  -webkit-background-clip: text;
  color: transparent;
  animation: glow 3s infinite alternate;
}

.hero h2 {
  font-size: 23px;
  margin: 15px;
}

.hero p {
  color: #c4c4df;
  line-height: 1.7;
  max-width: 500px;
}

.btn {
  display: inline-block;
  margin-top: 28px;
  padding: 14px 28px;
  background: linear-gradient(90deg,#7c3aed,#2563eb);
  border-radius: 30px;
  color: white;
  text-decoration: none;
  box-shadow: 0 0 25px #6d28d9;
}

section {
  padding: 75px 8%;
  text-align: center;
}

section h2 {
  color: #a78bfa;
  font-size: 32px;
  margin-bottom: 25px;
}

.card {
  max-width: 650px;
  margin: 20px auto;
  padding: 30px;
  background: linear-gradient(145deg,#211d48,#101027);
  border: 1px solid #6251a8;
  border-radius: 22px;
  box-shadow: 0 15px 40px #0008;
  transition: 0.4s;
  line-height: 1.8;
}

.card:hover {
  transform: perspective(800px) rotateY(5deg) translateY(-8px);
  box-shadow: 0 20px 45px #6d28d955;
}

footer {
  text-align: center;
  padding: 30px;
  color: #aaa;
  border-top: 1px solid #29234b;
}

@keyframes glow {
  from { filter: drop-shadow(0 0 5px #8b5cf6); }
  to { filter: drop-shadow(0 0 25px #38bdf8); }
}

@media(max-width:500px) {
  nav a { margin-left: 7px; font-size: 11px; }
  header { padding: 18px 4%; }
  section { padding: 55px 5%; }
}
</style>
</head>

<body>

<header>
  <div class="logo">ALAMIN.</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>ALAMIN</h1>
  <h2>Welcome to My World</h2>
  <p>Hello! I am Alamin. I am learning programming and building my own digital world.</p>
  <a href="#about" class="btn">Explore My Website</a>
</div>

<section id="about">
  <h2>About Me</h2>
  <div class="card">
    <h3>Hello, I'm Alamin 👋</h3>
    <p>I am a beginner web developer.</p>
    <p>My dream is to become a professional developer.</p>
    <p>I love technology, creativity and learning new things.</p>
  </div>
</section>

<section id="projects">
  <h2>My Projects</h2>
  <div class="card">
    <h3>🚀 My First Website</h3>
    <p>This is my personal website, built with HTML and CSS.</p>
  </div>
  <div class="card">
    <h3>✨ My Future Projects</h3>
    <p>More amazing projects are coming soon!</p>
  </div>
</section>

<section id="contact">
  <h2>Contact Me</h2>
  <div class="card">
    <h3>Let's Connect!</h3>
    <p>Welcome to my personal website.</p>
    <p>Thank you for visiting ❤️</p>
  </div>
</section>

<footer>
  © 2026 ALAMIN | All Rights Reserved
</footer>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Alamin Website</title>
<style>
body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial;
  color: white;
  background: linear-gradient(135deg,#090925,#4b1685,#007b9e);
}
.card {
  width: 85%;
  padding: 30px 20px;
  text-align: center;
  border-radius: 25px;
  background: rgba(255,255,255,.12);
  border: 1px solid rgba(255,255,255,.3);
  box-shadow: 0 20px 50px #0008;
  backdrop-filter: blur(12px);
  animation: float 3s ease-in-out infinite;
}
h1 {
  color: #55eaff;
  text-shadow: 0 0 20px #00dfff;
}
p {
  line-height: 1.8;
}
button {
  padding: 14px 25px;
  border: 0;
  border-radius: 30px;
  background: linear-gradient(90deg,#00d4ff,#a34cff);
  color: white;
  font-size: 16px;
}
@keyframes float {
  50% { transform: translateY(-12px); }
}
</style>
</head>
<body>
<div class="card">
  <h1>Welcome Alamin!</h1>
  <h2>My First Website</h2>
  <p>I am learning programming.</p>
  <p>My dream is to become a developer.</p>
  <button onclick="alert('Welcome Alamin!')">
    Explore More
  </button>
</div>
</body>
</html>
-first-website
My first programming proje
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Alamin Website</title>
<style>
body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial;
  color: white;
  background: linear-gradient(135deg,#090925,#4b1685,#007b9e);
}
.card {
  width: 85%;
  padding: 30px 20px;
  text-align: center;
  border-radius: 25px;
  background: rgba(255,255,255,.12);
  border: 1px solid rgba(255,255,255,.3);
  box-shadow: 0 20px 50px #0008;
  backdrop-filter: blur(12px);
  animation: float 3s ease-in-out infinite;
}
h1 {
  color: #55eaff;
  text-shadow: 0 0 20px #00dfff;
}
p {
  line-height: 1.8;
}
button {
  padding: 14px 25px;
  border: 0;
  border-radius: 30px;
  background: linear-gradient(90deg,#00d4ff,#a34cff);
  color: white;
  font-size: 16px;
}
@keyframes float {
  50% { transform: translateY(-12px); }
}
</style>
</head>
<body>
<div class="card">
  <h1>Welcome Alamin!</h1>
  <h2>My First Website</h2>
  <p>I am learning programming.</p>
  <p>My dream is to become a developer.</p>
  <button onclick="alert('Welcome Alamin!')">
    Explore More
  </button>
</div>
</body>
</html>
ct
