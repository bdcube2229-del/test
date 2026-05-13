<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>재윤의 학습 기록</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Pretendard', sans-serif;
    background:#0f172a;
    color:#e2e8f0;
    min-height:100vh;
    padding:40px 20px;
}

.container{
    max-width:900px;
    margin:auto;
}

header{
    text-align:center;
    margin-bottom:30px;
}

header h1{
    font-size:40px;
    color:#38bdf8;
    margin-bottom:10px;
}

header p{
    color:#94a3b8;
}

.grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:20px;
}

.card{
    background:#1e293b;
    border-radius:18px;
    padding:25px;
    box-shadow:0 8px 20px rgba(0,0,0,0.25);
}

.card h2{
    margin-bottom:20px;
    font-size:22px;
    color:#f8fafc;
}

input, button{
    border:none;
    outline:none;
    border-radius:10px;
    padding:12px;
    font-size:15px;
}

input{
    width:100%;
    background:#334155;
    color:white;
    margin-bottom:10px;
}

button{
    background:#38bdf8;
    color:#0f172a;
    font-weight:bold;
    cursor:pointer;
    transition:0.2s;
}

button:hover{
    transform:scale(1.03);
}

.todo-item{
    display:flex;
    align-items:center;
    gap:10px;
    background:#334155;
    padding:10px;
    border-radius:10px;
    margin-top:10px;
}

.todo-item.done{
    opacity:0.6;
    text-decoration:line-through;
}

.habit{
    display:flex;
    justify-content:space-between;
    background:#334155;
    padding:12px;
    border-radius:10px;
    margin-bottom:10px;
}

.progress-box{
    margin-top:20px;
}

.progress-bar{
    width:100%;
    height:18px;
    background:#334155;
    border-radius:20px;
    overflow:hidden;
}

.progress{
    height:100%;
    width:0%;
    background:#38bdf8;
    transition:0.3s;
}

#rateText{
    margin-top:8px;
    color:#cbd5e1;
}

.study-time{
    display:flex;
    gap:10px;
}

canvas{
    margin-top:20px;
}

footer{
    text-align:center;
    margin-top:40px;
    color:#64748b;
}

@media(max-width:700px){
    .grid{
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<div class="container">

<header>
    <h1>📘 재윤의 학습 기록</h1>
    <p>공부 시간 · 습관 · 할 일을 기록하는 공간</p>
</header>

<div class="grid">

    <!-- 할 일 -->
    <div class="card">
        <h2>✅ 오늘의 할 일</h2>

        <input type="text" id="todoInput" placeholder="할 일을 입력하세요">

        <button onclick="addTodo()">추가하기</button>

        <div id="todoList"></div>
    </div>

    <!-- 습관 -->
    <div class="card">
        <h2>🔥 습관 체크</h2>

        <div class="habit">
            <span>Python 공부</span>
            <input type="checkbox" class="habit-check">
        </div>

        <div class="habit">
            <span>C언어 공부</span>
            <input type="checkbox" class="habit-check">
        </div>

        <div class="habit">
            <span>복습하기</span>
            <input type="checkbox" class="habit-check">
        </div>

        <div class="habit">
            <span>운동하기</span>
            <input type="checkbox" class="habit-check">
        </div>

        <div class="progress-box">
            <div class="progress-bar">
                <div class="progress" id="progress"></div>
            </div>

            <p id="rateText">달성률 : 0%</p>
        </div>
    </div>

    <!-- 공부 시간 -->
    <div class="card">
        <h2>⏱ 공부 시간 기록</h2>

        <div class="study-time">
            <input type="date" id="studyDate">
            <input type="number" id="studyHours" placeholder="시간">
        </div>

        <button onclick="saveStudyTime()">저장하기</button>
    </div>

    <!-- 그래프 -->
    <div class="card">
        <h2>📊 공부 시간 그래프</h2>

        <canvas id="studyChart"></canvas>
    </div>

</div>

<footer>
    <p>Made by 고재윤 👨‍💻</p>
</footer>

</div>

<script>
// ======================
// 할 일 기능
// ======================

const todoInput = document.getElementById("todoInput");
const todoList = document.getElementById("todoList");

function addTodo(){

    if(todoInput.value.trim() === ""){
        return;
    }

    const div = document.createElement("div");
    div.classList.add("todo-item");

    div.innerHTML = `
        <input type="checkbox">
        <span>${todoInput.value}</span>
    `;

    const checkbox = div.querySelector("input");

    checkbox.addEventListener("change", () => {
        div.classList.toggle("done");
    });

    todoList.appendChild(div);

    todoInput.value = "";
}

// ======================
// 습관 달성률
// ======================

const checks = document.querySelectorAll(".habit-check");
const progress = document.getElementById("progress");
const rateText = document.getElementById("rateText");

checks.forEach(check => {
    check.addEventListener("change", updateProgress);
});

function updateProgress(){

    let checked = 0;

    checks.forEach(c => {
        if(c.checked){
            checked++;
        }
    });

    const percent = Math.round((checked / checks.length) * 100);

    progress.style.width = percent + "%";
    rateText.innerText = `달성률 : ${percent}%`;
}

// ======================
// 공부 시간 그래프
// ======================

const ctx = document.getElementById('studyChart');

let studyData = JSON.parse(localStorage.getItem("studyData")) || {};

const chart = new Chart(ctx, {
    type: 'line',
    data: {
        labels: Object.keys(studyData),
        datasets: [{
            label: '공부 시간',
            data: Object.values(studyData),
            borderWidth: 3,
            tension: 0.3
        }]
    },
    options: {
        responsive:true,
        scales: {
            y: {
                beginAtZero:true
            }
        }
    }
});

function saveStudyTime(){

    const date = document.getElementById("studyDate").value;
    const hours = document.getElementById("studyHours").value;

    if(date === "" || hours === ""){
        return;
    }

    studyData[date] = hours;

    localStorage.setItem("studyData", JSON.stringify(studyData));

    chart.data.labels = Object.keys(studyData);
    chart.data.datasets[0].data = Object.values(studyData);

    chart.update();

    document.getElementById("studyHours").value = "";
}

</script>

</body>
</html>