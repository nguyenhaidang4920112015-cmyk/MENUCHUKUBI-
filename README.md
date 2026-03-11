# MENUCHUKUBI-
Hổ Trợ Kéo Tâm FF
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>MENU CHUKUBI🔥</title>

<style>
body{
margin:0;
font-family:Arial;
background:linear-gradient(135deg,#141e30,#243b55);
display:flex;
justify-content:center;
align-items:center;
height:100vh;
color:white;
}

.box{
width:340px;
background:rgba(0,0,0,0.8);
border-radius:15px;
padding:20px;
box-shadow:0 0 25px black;
}

.title{
text-align:center;
font-size:22px;
font-weight:bold;
margin-bottom:20px;
}

input{
width:100%;
padding:10px;
border:none;
border-radius:8px;
margin-top:10px;
}

button{
width:100%;
padding:10px;
margin-top:10px;
border:none;
border-radius:8px;
background:#ff5722;
color:white;
font-size:15px;
cursor:pointer;
}

.section{
margin-top:15px;
}

.switch{
position:relative;
display:inline-block;
width:50px;
height:24px;
}

.switch input{
opacity:0;
width:0;
height:0;
}

.slider{
position:absolute;
cursor:pointer;
top:0;
left:0;
right:0;
bottom:0;
background:#555;
transition:0.4s;
border-radius:24px;
}

.slider:before{
position:absolute;
content:"";
height:18px;
width:18px;
left:3px;
bottom:3px;
background:white;
transition:0.4s;
border-radius:50%;
}

input:checked + .slider{
background:#00ff88;
}

input:checked + .slider:before{
transform:translateX(26px);
}

.range{
width:100%;
margin-top:10px;
}

.note{
margin-top:20px;
text-align:center;
color:#00ff9d;
}

.alert{
position:fixed;
top:20px;
left:50%;
transform:translateX(-50%);
padding:10px 20px;
border-radius:8px;
display:none;
color:white;
font-weight:bold;
}
</style>
</head>

<body>

<!-- LOGIN -->
<div class="box" id="loginBox">

<div class="title">Đăng Nhập Key 🔑</div>

<input type="text" id="keyInput" placeholder="Nhập key...">

<button onclick="login()">Đăng nhập</button>

</div>

<!-- MENU -->
<div class="box" id="menuBox" style="display:none">

<div class="title">MENU CHUKUBI🔥</div>

<div class="section">
<b>Tăng Nhạy 🎯</b><br><br>

<label class="switch">
<input type="checkbox" id="sensToggle">
<span class="slider"></span>
</label>

<div id="sensBox" style="display:none">
<input type="range" min="1" max="100" value="50" class="range" id="sensRange">
<p>Độ nhạy: <span id="sensValue">50</span>%</p>
</div>

</div>

<div class="section">
<b>Fix Lag ⚡</b><br><br>

<label class="switch">
<input type="checkbox" id="lagToggle">
<span class="slider"></span>
</label>

</div>

<div class="section">
<b>Mở Game 🎮</b><br><br>

<button onclick="openFF()">Mở Free Fire</button>

</div>

<div class="note">
Gia Đình Chukubi✅<br>
FB Anh Đăng DZ
</div>

</div>

<div class="alert" id="alert"></div>

<script>

let KEY = "CHUKUBI2026"

function showAlert(text,color){
let a=document.getElementById("alert")
a.innerText=text
a.style.background=color
a.style.display="block"

setTimeout(()=>{
a.style.display="none"
},2000)
}

function login(){

let input=document.getElementById("keyInput").value

if(input===KEY){

showAlert("✅ Đăng nhập thành công","#00c853")

setTimeout(()=>{
document.getElementById("loginBox").style.display="none"
document.getElementById("menuBox").style.display="block"
},1000)

}else{

showAlert("❌ Sai key","#d50000")

}

}

let sensToggle=document.getElementById("sensToggle")
let sensBox=document.getElementById("sensBox")

sensToggle.onchange=function(){

if(this.checked){
sensBox.style.display="block"
showAlert("Đã bật tăng nhạy","#00c853")
}else{
sensBox.style.display="none"
showAlert("Đã tắt tăng nhạy","#d50000")
}

}

let lagToggle=document.getElementById("lagToggle")

lagToggle.onchange=function(){

if(this.checked){
showAlert("Đã bật Fix Lag","#00c853")
}else{
showAlert("Đã tắt Fix Lag","#d50000")
}

}

let range=document.getElementById("sensRange")
let value=document.getElementById("sensValue")

range.oninput=function(){
value.innerText=this.value
}

function openFF(){
window.location.href="garena.freefire://"
}

</script>

</body>
</html>
