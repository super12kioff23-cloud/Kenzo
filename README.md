<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Kenzo Football Simulator</title>
<style>
body{
    font-family: Arial;
    background:#0f1c2e;
    color:white;
    text-align:center;
}
.container{
    margin-top:30px;
}
.score{
    font-size:40px;
    margin:20px;
}
.stats{
    margin-top:20px;
}
button{
    padding:10px 20px;
    font-size:18px;
    background:orange;
    border:none;
    margin:10px;
}
.slider{
    width:200px;
}
.log{
    background:#1e2f47;
    padding:10px;
    height:150px;
    overflow:auto;
    margin-top:15px;
}
</style>
</head>
<body>

<h1>KENZO FOOTBALL SIM</h1>

<div class="container">

<div class="score" id="score">Burkina Faso 0 - 0 Chad</div>
<div id="time">Minute: 0</div>

<h3>Tactic</h3>
<input type="range" min="1" max="10" value="5" id="tactic" class="slider">

<br>

<button onclick="startMatch()">Start Match</button>

<div class="stats">
<p>Shots: <span id="shotsHome">0</span> - <span id="shotsAway">0</span></p>
<p>Possession: <span id="posHome">50</span>% - <span id="posAway">50</span>%</p>
</div>

<div class="log" id="log"></div>

</div>

<script>

let home = 0;
let away = 0;
let minute = 0;
let shotsHome = 0;
let shotsAway = 0;

function updateUI(){
document.getElementById("score").innerHTML =
"Burkina Faso " + home + " - " + away + " Chad";
document.getElementById("time").innerHTML =
"Minute: " + minute;
document.getElementById("shotsHome").innerHTML = shotsHome;
document.getElementById("shotsAway").innerHTML = shotsAway;

let possession = 40 + Math.floor(Math.random()*20);
document.getElementById("posHome").innerHTML = possession;
document.getElementById("posAway").innerHTML = 100-possession;
}

function logEvent(text){
let log = document.getElementById("log");
log.innerHTML += "<p>"+text+"</p>";
log.scrollTop = log.scrollHeight;
}

function startMatch(){

home = 0;
away = 0;
minute = 0;
shotsHome = 0;
shotsAway = 0;
document.getElementById("log").innerHTML = "";

let tactic = document.getElementById("tactic").value;

let interval = setInterval(function(){

minute++;

let chance = Math.random();

if(chance < 0.4 + (tactic/50)){
shotsHome++;
if(Math.random() < 0.3){
home++;
logEvent("⚽ Goal Burkina Faso!");
}
}else if(chance < 0.7){
shotsAway++;
if(Math.random() < 0.25){
away++;
logEvent("⚽ Goal Chad!");
}
}

updateUI();

if(minute >= 90){
clearInterval(interval);
logEvent("🏁 FULL TIME");
}

}, 300);

}

</script>

</body>
</html>
