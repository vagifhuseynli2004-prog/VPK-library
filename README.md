<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<title>VPK Story</title>

<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-auth-compat.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',sans-serif;}
body{
    background: linear-gradient(rgba(0,0,0,0.8), rgba(0,0,0,0.9)),
    url('https://images.unsplash.com/photo-1512820790803-83ca734da794');
    background-size: cover;
    color:white;
}
.screen{display:none;height:100vh;justify-content:center;align-items:center;flex-direction:column;text-align:center;}
.active{display:flex;}
#splash img{width:120px;margin-bottom:10px;}
.loading{margin-top:15px;opacity:0.7;}
.card{background: rgba(20,20,20,0.85);padding:25px;border-radius:20px;width:90%;max-width:350px;backdrop-filter: blur(10px);}
input{width:100%;padding:12px;margin:10px 0;border:none;border-radius:10px;background:#2a2a2a;color:white;}
button{width:100%;padding:12px;margin-top:10px;border:none;border-radius:10px;background:#4CAF50;color:white;cursor:pointer;}
.google{background:white;color:black;}
.header{position:absolute;top:15px;right:15px;font-size:20px;cursor:pointer;}
.settings{position:fixed;top:0;right:-260px;width:260px;height:100%;background:#111;padding:20px;transition:0.3s;}
.settings.open{right:0;}
</style>

</head>
<body>

<div id="splash" class="screen active">
    <img src="vpklogo.png">
    <h1>VPK Company</h1>
    <p class="loading">Yüklənir...</p>
</div>

<div id="login" class="screen">
    <div class="card">
        <h2>Giriş</h2>
        <input id="username" placeholder="Username">
        <button onclick="login()">Daxil ol</button>
        <button class="google" onclick="googleLogin()">Google ilə daxil ol</button>
    </div>
</div>

<div id="home" class="screen">
    <div class="header" onclick="toggleSettings()">⚙️</div>
    <h2 id="title">Ana səhifə</h2>
    <p>📚 Kitablar burada olacaq</p>
</div>

<div id="settings" class="settings">
    <h3>Ayarlar</h3>
    <button onclick="setLang('az')">Azərbaycan</button>
    <button onclick="setLang('en')">English</button>
    <br><br>
    <button onclick="changeName()">Ad dəyiş</button>
    <button onclick="logout()">Çıxış</button>
</div>

<script>
/* ======== Firebase Konfiqurasiya ======== */
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "SENDER_ID",
    appId: "APP_ID"
};
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();

/* ======== Dil mətnləri ======== */
const texts = {
    az: { loginTitle:"Giriş", username:"Username", loginBtn:"Daxil ol", googleBtn:"Google ilə daxil ol",
          homeTitle:"Ana səhifə", homeDesc:"📚 Kitablar burada olacaq", settingsTitle:"Ayarlar",
          langAZ:"Azərbaycan", langEN:"English", changeName:"Ad dəyiş", logout:"Çıxış",
          alerts:{shortName:"Ad yaz!", nameChanged:"Ad dəyişdi: "}, splashLoading:"Yüklənir..." },
    en: { loginTitle:"Login", username:"Username", loginBtn:"Sign In", googleBtn:"Sign in with Google",
          homeTitle:"Home", homeDesc:"📚 Your books will be here", settingsTitle:"Settings",
          langAZ:"Azerbaijani", langEN:"English", changeName:"Change Name", logout:"Logout",
          alerts:{shortName:"Enter your name!", nameChanged:"Name changed: "}, splashLoading:"Loading..." }
};
let currentLang = "az";

/* ======== SPLASH → LOGIN ======== */
setTimeout(()=>{
    document.getElementById("splash").classList.remove("active");
    checkLogin();
}, 2500);

/* ======== Daxil olma funksiyası ======== */
function login(){
    let user = document.getElementById("username").value;
    if(user.length < 2){ alert(texts[currentLang].alerts.shortName); return; }
    localStorage.setItem("username", user);
    goHome();
}

/* ======== Google Login ======== */
function googleLogin(){
    const provider = new firebase.auth.GoogleAuthProvider();
    auth.signInWithPopup(provider)
        .then((result) => {
            const user = result.user;
            localStorage.setItem("username", user.displayName);
            goHome();
        })
        .catch((err) => { alert(err.message); });
}

/* ======== Auto login yoxlama ======== */
function checkLogin(){
    const user = localStorage.getItem("username");
    if(user){ goHome(); }
    else{ document.getElementById("login").classList.add("active"); }
}

function goHome(){
    document.getElementById("login").classList.remove("active");
    document.getElementById("home").classList.add("active");
    const user = localStorage.getItem("username");
    if(user){ document.getElementById("title").innerText += " ("+user+")"; }
}

/* ======== SETTINGS ======== */
function toggleSettings(){ document.getElementById("settings").classList.toggle("open"); }
document.addEventListener('click', function(e){
    const settings = document.getElementById('settings');
    const header = document.querySelector('.header');
    if(settings.classList.contains('open') && !settings.contains(e.target) && !header.contains(e.target)){
        settings.classList.remove('open');
    }
});

function logout(){
    auth.signOut();
    localStorage.removeItem("username");
    location.reload();
}

function changeName(){
    let n = prompt(currentLang==="az"?"Yeni ad:":"New name:");
    if(n){
        alert(texts[currentLang].alerts.nameChanged+n);
        localStorage.setItem("username", n);
        goHome();
    }
}

/* ======== LANGUAGE ======== */
function setLang(l){
    currentLang = l;
    // SPLASH
    document.querySelector("#splash .loading").innerText = texts[l].splashLoading;
    // LOGIN
    document.querySelector("#login h2").innerText = texts[l].loginTitle;
    document.getElementById("username").placeholder = texts[l].username;
    document.querySelector("#login button:not(.google)").innerText = texts[l].loginBtn;
    document.querySelector("#login .google").innerText = texts[l].googleBtn;
    // HOME
    document.getElementById("title").innerText = texts[l].homeTitle;
    document.querySelector("#home p").innerText = texts[l].homeDesc;
    // SETTINGS
    document.querySelector("#settings h3").innerText = texts[l].settingsTitle;
    document.querySelector("#settings button:nth-child(2)").innerText = texts[l].langAZ;
    document.querySelector("#settings button:nth-child(3)").innerText = texts[l].langEN;
    document.querySelector("#settings button:nth-child(5)").innerText = texts[l].changeName;
    document.querySelector("#settings button:nth-child(6)").innerText = texts[l].logout;
}
</script>

</body>
</html>
