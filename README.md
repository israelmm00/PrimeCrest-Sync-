# PrimeCrest-Sync-
My personal intelligent life planner
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#060F24">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="PrimeCrest">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">

<title>PrimeCrest Sync</title>

<style>
:root{
  color-scheme:dark;
  --navy:#060F24;
  --card:#101F3D;
  --blue:#00BFFF;
  --green:#39FF88;
  --white:#FFFFFF;
  --cyan:#00F5FF;
  --muted:#A7BAD5;
  --border:#233D60;
}

*{
  box-sizing:border-box;
  -webkit-tap-highlight-color:transparent;
}

body{
  margin:0;
  min-height:100vh;
  background:
    radial-gradient(ellipse at top right,#0D3055,transparent 45%),
    var(--navy);
  background-attachment:fixed;
  color:white;
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
}

main{
  max-width:650px;
  margin:auto;
  padding:calc(20px + env(safe-area-inset-top)) 18px
          calc(115px + env(safe-area-inset-bottom));
}

header{
  display:flex;
  align-items:center;
  gap:12px;
  margin-bottom:26px;
}

.logo{
  width:58px;
  height:58px;
  filter:drop-shadow(0 0 9px #00BFFF88);
}

.brand{
  font-size:23px;
  font-weight:850;
  letter-spacing:1px;
}

.sync{
  color:var(--green);
  font-size:12px;
  letter-spacing:7px;
  font-weight:800;
}

.version{
  margin-left:auto;
  font-size:11px;
  color:var(--muted);
}

h1{
  font-size:28px;
  margin:8px 0;
  letter-spacing:-.8px;
}

h2{
  font-size:19px;
  margin:5px 0 15px;
}

h3{
  margin:5px 0;
  font-size:17px;
}

p{
  line-height:1.5;
  margin:7px 0;
}

small,.muted{
  color:var(--muted);
  font-size:14px;
}

.card{
  background:linear-gradient(135deg,#14294A,#0D1A34);
  border:1px solid var(--border);
  border-radius:23px;
  padding:18px;
  margin:16px 0;
  box-shadow:0 10px 25px #0002;
}

.glow{
  border-color:#00BFFF66;
  box-shadow:0 0 24px #00BFFF10;
}

.row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
}

.grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:9px;
  margin:16px 0;
}

.stat{
  padding:16px 5px;
  text-align:center;
  background:#102142;
  border:1px solid var(--border);
  border-radius:18px;
}

.stat strong{
  display:block;
  font-size:25px;
  margin:7px 0;
}

.stat span{
  font-size:12px;
  color:var(--muted);
}

.eyebrow{
  color:var(--blue);
  font-size:11px;
  font-weight:800;
  letter-spacing:2px;
}

.percent{
  font-size:36px;
  font-weight:850;
  color:var(--green);
  text-shadow:0 0 18px #39FF8833;
}

.track{
  background:#071329;
  height:11px;
  border-radius:20px;
  overflow:hidden;
  margin:15px 0;
}

#progress{
  height:100%;
  width:0;
  background:linear-gradient(90deg,#0088FF,#00F5FF,#39FF88);
  border-radius:20px;
  transition:width .45s;
}

button,input,select,textarea{
  font:inherit;
  font-size:16px;
}

button{
  border:none;
  border-radius:14px;
  min-height:44px;
  padding:11px 15px;
  background:#19375C;
  color:white;
  font-weight:650;
  cursor:pointer;
  touch-action:manipulation;
}

button:active{
  transform:scale(.97);
}

.primary{
  background:linear-gradient(120deg,#00BFFF,#00F5FF);
  color:#041329;
  box-shadow:0 0 15px #00BFFF25;
}

.success{
  background:var(--green);
  color:#052416;
}

.danger{
  color:#FF879B;
  background:#421F36;
}

.full{
  width:100%;
}

input,select,textarea{
  display:block;
  color:white;
  width:100%;
  max-width:100%;
  min-width:0;
  padding:13px;
  margin:7px 0 15px;
  background:#08152D;
  border:1px solid #31537A;
  border-radius:13px;
  outline:none;
}

input:focus,textarea:focus,select:focus{
  border-color:var(--blue);
  box-shadow:0 0 10px #00BFFF22;
}

textarea{
  min-height:110px;
  resize:vertical;
}

label{
  color:var(--muted);
  font-size:14px;
}

.task{
  display:flex;
  align-items:center;
  gap:12px;
  padding:15px 12px;
  margin:10px 0;
  border-radius:17px;
  background:#101F3D;
  border-left:3px solid var(--blue);
}

.taskText{
  flex:1;
  min-width:0;
  overflow-wrap:anywhere;
}

.taskText strong{
  display:block;
  margin:5px 0;
}

.taskText p{
  font-size:13px;
  color:var(--muted);
  white-space:pre-wrap;
}

.time{
  font-size:13px;
  font-weight:750;
  color:var(--cyan);
}

.check{
  flex-shrink:0;
  width:44px;
  padding:0;
  font-size:22px;
  border:1px solid #31537A;
}

.completed .check{
  background:var(--green);
  color:#052416;
}

.completed .taskText strong{
  text-decoration:line-through;
  color:#8DA8C4;
}

.edit{
  background:transparent;
  color:var(--blue);
  padding:8px;
  font-size:14px;
}

.tag{
  display:inline-block;
  font-size:11px;
  font-weight:700;
  margin-top:4px;
}

.prime{
  border:1px solid #39FF8855;
  background:linear-gradient(135deg,#0D303D,#10203A);
}

.prime h3{
  color:var(--green);
  letter-spacing:1px;
}

nav{
  position:fixed;
  bottom:0;
  left:0;
  right:0;
  z-index:10;
  display:flex;
  justify-content:space-around;
  background:#071329F5;
  backdrop-filter:blur(18px);
  border-top:1px solid #254366;
  padding:8px 4px calc(8px + env(safe-area-inset-bottom));
}

nav button{
  background:transparent;
  color:var(--muted);
  flex:1;
  max-width:120px;
  font-size:11px;
  padding:6px 2px;
}

nav button b{
  display:block;
  font-size:23px;
  margin-bottom:4px;
}

nav button.active{
  color:var(--cyan);
}

nav .add{
  background:linear-gradient(135deg,#00BFFF,#39FF88);
  color:#041329;
  border-radius:20px;
  max-width:65px;
}

[hidden]{
  display:none!important;
}

.empty{
  color:var(--muted);
  text-align:center;
  padding:25px 10px;
  border:1px dashed #355377;
  border-radius:18px;
}

.note{
  white-space:pre-wrap;
  overflow-wrap:anywhere;
}

.mic{
  display:block;
  margin:20px auto;
  width:85px;
  height:85px;
  border-radius:50%;
  font-size:33px;
  background:linear-gradient(135deg,#006EFF,#00D9FF);
  box-shadow:0 0 28px #00BFFF55;
}

.recording{
  background:#FF4265;
  animation:pulse 1.2s infinite;
}

@keyframes pulse{
  50%{box-shadow:0 0 40px #FF426599}
}

audio{
  width:100%;
  margin:12px 0;
}

.center{text-align:center}

#status{
  position:fixed;
  top:calc(12px + env(safe-area-inset-top));
  left:5%;
  width:90%;
  z-index:30;
  border-radius:14px;
  padding:15px;
  color:#06172B;
  background:var(--green);
  font-weight:700;
  text-align:center;
}

.week{
  display:grid;
  grid-template-columns:repeat(7,1fr);
  gap:5px;
  margin:15px 0;
}

.week button{
  padding:12px 0;
  font-size:12px;
}

.week strong{
  display:block;
  font-size:17px;
  margin-top:7px;
}

.week .selected{
  background:var(--blue);
  color:#05172B;
}

footer{
  text-align:center;
  font-size:12px;
  color:#89A4C5;
  margin-top:28px;
}
</style>
</head>

<body>

<div id="status" role="status" hidden></div>

<main>

<header>
  <svg class="logo" viewBox="0 0 100 100" aria-hidden="true">
    <rect x="2" y="2" width="96" height="96"
      rx="25" fill="#0A1B36" stroke="#00BFFF" stroke-width="2"/>
    <path d="M12 72 L43 22 L61 51 L72 34 L90 72"
      fill="none" stroke="white" stroke-width="6"
      stroke-linejoin="round"/>
    <path d="M24 72 L43 42 L55 60"
      fill="none" stroke="#00BFFF" stroke-width="5"/>
    <path d="M40 68 L52 80 L81 49"
      fill="none" stroke="#39FF88" stroke-width="7"
      stroke-linecap="round" stroke-linejoin="round"/>
  </svg>
  <div>
    <div class="brand">PRIMECREST</div>
    <div class="sync">SYNC</div>
  </div>
  <div class="version">V1.0</div>
</header>

<section id="home">
  <div class="eyebrow" id="todayLabel"></div>
  <h1 id="greeting"></h1>
  <p class="muted">Work. School. Life. In Sync.</p>

  <div class="card glow">
    <div class="row">
      <div>
        <div class="eyebrow">DAILY PERFORMANCE</div>
        <p id="progressText"></p>
      </div>
      <div class="percent" id="percent">0%</div>
    </div>
    <div class="track">
      <div id="progress"></div>
    </div>
    <small id="motivation"></small>
  </div>

  <div class="grid">
    <div class="stat">
      🏗️
      <strong id="workCount">0</strong>
      <span>Work</span>
    </div>
    <div class="stat">
      🎓
      <strong id="schoolCount">0</strong>
      <span>School</span>
    </div>
    <div class="stat">
      🏠
      <strong id="lifeCount">0</strong>
      <span>Life</span>
    </div>
  </div>

  <div class="row">
    <h2>Today's Schedule</h2>
    <button class="primary" onclick="openTask()">＋ Add</button>
  </div>

  <div id="todayTasks"></div>

  <div class="card prime">
    <h3>✦ PRIME ASSISTANT</h3>
    <p id="suggestion"></p>
    <button onclick="showPage('calendar')">
      Review schedule →
    </button>
  </div>
</section>

<section id="calendar" hidden>
  <h1>Calendar</h1>
  <p class="muted">Plan your day, your week and your future.</p>

  <div class="card glow">
    <label for="calendarDate">Choose a date</label>
    <input type="date" id="calendarDate">

    <div class="row">
      <button onclick="moveDate(-7)">‹ Week</button>
      <button onclick="goToday()">Today</button>
      <button onclick="moveDate(7)">Week ›</button>
    </div>

    <div class="week" id="week"></div>
  </div>

  <div class="row">
    <h2 id="calendarTitle">Schedule</h2>
    <button class="primary" onclick="openTask(null, selectedDate)">
      ＋ Add
    </button>
  </div>

  <div id="calendarTasks"></div>
</section>

<section id="editor" hidden>
  <h1 id="editorTitle">New Activity</h1>

  <form class="card glow" id="taskForm">
    <label for="taskTitle">Activity name</label>
    <input id="taskTitle" required maxlength="150"
      placeholder="Jobsite meeting, homework...">

    <label for="taskCategory">Category</label>
    <select id="taskCategory">
      <option value="Work">🏗️ Construction / Work</option>
      <option value="School">🎓 School / Assignment</option>
      <option value="Personal">🏠 Personal</option>
      <option value="Fitness">🏋️ Fitness</option>
      <option value="Finance">💰 Finances</option>
      <option value="Urgent">🚨 Urgent</option>
    </select>

    <label for="taskDate">Date</label>
    <input type="date" id="taskDate" required>

    <label for="taskTime">Start time</label>
    <input type="time" id="taskTime" required>

    <label for="taskDuration">Duration in minutes</label>
    <input type="number" min="1" max="1440"
      id="taskDuration" value="60" required>

    <label for="taskDetails">Details / Location</label>
    <textarea id="taskDetails"
      placeholder="Jobsite address, materials, class details..."></textarea>

    <button class="primary full" type="submit">
      Save Activity
    </button>

    <br><br>

    <div class="row">
      <button type="button" onclick="cancelTask()">Cancel</button>
      <button type="button" class="danger"
        id="deleteTask" onclick="removeTask()" hidden>
        Delete
      </button>
    </div>
  </form>
</section>

<section id="notes" hidden>
  <h1>Notes & Voice</h1>
  <p class="muted">Capture ideas before you forget them.</p>

  <div class="card glow">
    <h2>Quick Note</h2>
    <textarea id="noteInput"
      placeholder="Write a note or use your iPhone keyboard microphone to dictate..."></textarea>
    <button class="primary full" onclick="saveNote()">
      Save Note
    </button>
  </div>

  <div class="card center">
    <h2>Voice Recorder</h2>
    <button class="mic" id="micButton"
      aria-label="Start or stop recording"
      onclick="toggleRecording()">🎙️</button>
    <p id="recordStatus">Tap to record a voice note</p>
    <small>Allow microphone access when prompted.</small>
  </div>

  <h2>Your Notes</h2>
  <div id="noteList"></div>

  <h2>Voice Recordings</h2>
  <div id="recordingList"></div>
</section>

<section id="stats" hidden>
  <h1>Productivity</h1>
  <p class="muted">Track your progress across every category.</p>

  <div class="card glow">
    <div class="eyebrow">ALL-TIME COMPLETION</div>
    <div class="percent" id="allPercent">0%</div>
    <p id="allStats"></p>
  </div>

  <div class="card">
    <h2>Category Breakdown</h2>
    <div id="categoryStats"></div>
  </div>

  <div class="card prime">
    <h3>✦ PRIME INSIGHTS</h3>
    <p id="insights"></p>
  </div>

  <div class="card">
    <h2>Data & Privacy</h2>
    <p class="muted">
      Your activities, notes and recordings are saved locally
      in this browser or web app. They are not uploaded to GitHub.
    </p>
    <p class="muted">
      Clearing website data can erase them. Export your schedule
      and notes regularly. Audio recordings are not included
      in the export.
    </p>
    <button class="primary full" onclick="exportData()">
      Export Schedule & Notes
    </button>
  </div>
</section>

<footer>
  PRIMECREST SYNC • PERSONAL PLANNER
</footer>

</main>

<nav>
  <button id="nav-home" onclick="showPage('home')">
    <b>⌂</b>Home
  </button>

  <button id="nav-calendar" onclick="showPage('calendar')">
    <b>▦</b>Calendar
  </button>

  <button class="add" onclick="openTask()">
    <b>＋</b>Add
  </button>

  <button id="nav-notes" onclick="showPage('notes')">
    <b>✎</b>Notes
  </button>

  <button id="nav-stats" onclick="showPage('stats')">
    <b>▥</b>Stats
  </button>
</nav>

<script>
const $ = id => document.getElementById(id);

const colors = {
  Work:"#00BFFF",
  School:"#00F5FF",
  Personal:"#FFFFFF",
  Fitness:"#39FF88",
  Finance:"#FFD166",
  Urgent:"#FF597B"
};

function dateKey(d = new Date()){
  return [
    d.getFullYear(),
    String(d.getMonth()+1).padStart(2,"0"),
    String(d.getDate()).padStart(2,"0")
  ].join("-");
}

function uid(){
  return Date.now().toString(36) +
    Math.random().toString(36).slice(2);
}

function load(key){
  try{
    const data = JSON.parse(localStorage.getItem(key) || "[]");
    if(!Array.isArray(data)) throw new Error();
    return data;
  }catch{
    alert("Saved data could not be loaded. Check browser storage.");
    return [];
  }
}

let tasks = load("primecrest_tasks");
let notes = load("primecrest_notes");
let selectedDate = dateKey();
let currentPage = "home";
let returnPage = "home";
let editingId = null;
let statusTimer;

function notify(message){
  $("status").textContent = message;
  $("status").hidden = false;
  clearTimeout(statusTimer);
  statusTimer = setTimeout(()=>{
    $("status").hidden = true;
  },3000);
}

function store(key,data){
  try{
    localStorage.setItem(key,JSON.stringify(data));
    return true;
  }catch{
    alert("Unable to save. Check available storage.");
    return false;
  }
}

function saveTasks(next){
  if(!store("primecrest_tasks",next)) return false;
  tasks = next;
  return true;
}

function element(tag,text,className){
  const el = document.createElement(tag);
  if(text !== undefined) el.textContent = text;
  if(className) el.className = className;
  return el;
}

function showPage(page){
  ["home","calendar","editor","notes","stats"].forEach(id=>{
    $(id).hidden = id !== page;
  });

  document.querySelectorAll("nav button").forEach(button=>{
    button.classList.remove("active");
  });

  const nav = $("nav-"+page);
  if(nav) nav.classList.add("active");

  currentPage = page;
  render();

  if(page === "notes") renderRecordings();

  window.scrollTo(0,0);
}

function formatTime(time){
  const [hours,minutes] = time.split(":").map(Number);
  return (hours%12 || 12) + ":" +
    String(minutes).padStart(2,"0") +
    (hours >= 12 ? " PM" : " AM");
}

function dayTasks(day){
  return tasks.filter(t=>t.date === day)
    .sort((a,b)=>a.time.localeCompare(b.time));
}

function render(){
  const now = new Date();
  const hour = now.getHours();

  $("greeting").textContent =
    hour < 12 ? "Good morning!" :
    hour < 18 ? "Good afternoon!" :
    "Good evening!";

  $("todayLabel").textContent =
    now.toLocaleDateString("en-US",{
      weekday:"long",
      month:"long",
      day:"numeric"
    }).toUpperCase();

  const today = dayTasks(dateKey());
  const done = today.filter(t=>t.done).length;
  const percent = today.length ?
    Math.round(done/today.length*100) : 0;

  $("percent").textContent = percent+"%";
  $("progress").style.width = percent+"%";
  $("progressText").textContent =
    done+" of "+today.length+" activities completed";

  $("motivation").textContent =
    !today.length ? "Your day is ready to plan." :
    percent === 100 ? "Everything completed. Great work!" :
    percent >= 50 ? "You're making solid progress." :
    "One activity at a time.";

  $("workCount").textContent =
    today.filter(t=>t.category === "Work").length;

  $("schoolCount").textContent =
    today.filter(t=>t.category === "School").length;

  $("lifeCount").textContent =
    today.filter(t=>!["Work","School"].includes(t.category)).length;

  renderTasks("todayTasks",today);
  renderCalendar();
  renderNotes();
  renderStats();
  renderSuggestion(today);
}

function renderTasks(container,list){
  const box = $(container);
  box.replaceChildren();

  if(!list.length){
    box.append(element("div",
      "No activities scheduled. Tap + Add to get started.",
      "empty"));
    return;
  }

  list.forEach(task=>{
    const row = element("div",undefined,
      "task"+(task.done ? " completed" : ""));

    row.style.borderLeftColor =
      colors[task.category] || "#00BFFF";

    const check = element("button",task.done ? "✓" : "○","check");
    check.setAttribute("aria-label",
      task.done ? "Mark incomplete" : "Mark complete");

    check.onclick = ()=>{
      const next = tasks.map(t=>
        t.id === task.id ? {...t,done:!t.done} : t
      );

      if(saveTasks(next)){
        render();
        notify(task.done ? "Activity reopened" : "Activity completed!");
      }
    };

    const body = element("div",undefined,"taskText");

    body.append(element("div",
      formatTime(task.time)+" • "+task.duration+" min","time"));

    body.append(element("strong",task.title));

    if(task.details){
      body.append(element("p",task.details));
    }

    const tag = element("span",task.category,"tag");
    tag.style.color = colors[task.category];
    body.append(tag);

    const edit = element("button","Edit","edit");
    edit.onclick = ()=>openTask(task.id);

    row.append(check,body,edit);
    box.append(row);
  });
}

function openTask(id = null,day = null){
  if(currentPage !== "editor"){
    returnPage = currentPage;
  }

  editingId = id;
  const task = tasks.find(t=>t.id === id);

  $("taskForm").reset();
  $("editorTitle").textContent = task ? "Edit Activity" : "New Activity";
  $("taskTitle").value = task?.title || "";
  $("taskCategory").value = task?.category || "Work";
  $("taskDate").value = task?.date || day ||
    (returnPage === "calendar" ? selectedDate : dateKey());

  $("taskTime").value = task?.time || "08:00";
  $("taskDuration").value = task?.duration || 60;
  $("taskDetails").value = task?.details || "";
  $("deleteTask").hidden = !task;

  showPage("editor");
}

$("taskForm").addEventListener("submit",event=>{
  event.preventDefault();

  const title = $("taskTitle").value.trim();

  if(!title){
    notify("Enter an activity name.");
    return;
  }

  const old = tasks.find(t=>t.id === editingId);

  const task = {
    id:editingId || uid(),
    title,
    category:$("taskCategory").value,
    date:$("taskDate").value,
    time:$("taskTime").value,
    duration:Number($("taskDuration").value),
    details:$("taskDetails").value.trim(),
    done:old?.done || false
  };

  const start = new Date(task.date+"T"+task.time).getTime();
  const end = start + task.duration*60000;

  const conflict = tasks.some(t=>{
    if(t.id === task.id) return false;
    const otherStart = new Date(t.date+"T"+t.time).getTime();
    const otherEnd = otherStart + t.duration*60000;
    return start < otherEnd && end > otherStart;
  });

  if(conflict && !confirm(
    "This overlaps another activity. Save anyway?"
  )) return;

  const next = tasks.filter(t=>t.id !== task.id);
  next.push(task);

  if(saveTasks(next)){
    selectedDate = task.date;
    showPage(task.date === dateKey() && returnPage === "home"
      ? "home" : "calendar");
    notify("Activity saved!");
  }
});

function cancelTask(){
  showPage(returnPage);
}

function removeTask(){
  if(!confirm("Delete this activity?")) return;

  if(saveTasks(tasks.filter(t=>t.id !== editingId))){
    showPage(returnPage);
    notify("Activity deleted.");
  }
}

$("calendarDate").addEventListener("change",event=>{
  if(event.target.value){
    selectedDate = event.target.value;
    renderCalendar();
  }
});

function moveDate(days){
  const date = new Date(selectedDate+"T12:00");
  date.setDate(date.getDate()+days);
  selectedDate = dateKey(date);
  renderCalendar();
}

function goToday(){
  selectedDate = dateKey();
  renderCalendar();
}

function renderCalendar(){
  $("calendarDate").value = selectedDate;

  const date = new Date(selectedDate+"T12:00");

  $("calendarTitle").textContent =
    date.toLocaleDateString("en-US",{
      month:"short",day:"numeric"
    });

  const monday = new Date(date);
  monday.setDate(date.getDate() - ((date.getDay()+6)%7));

  $("week").replaceChildren();

  for(let i=0;i<7;i++){
    const d = new Date(monday);
    d.setDate(monday.getDate()+i);

    const key = dateKey(d);
    const button = element("button",
      d.toLocaleDateString("en-US",{weekday:"short"}));

    button.append(element("strong",d.getDate()));

    if(key === selectedDate) button.classList.add("selected");

    button.onclick = ()=>{
      selectedDate = key;
      renderCalendar();
    };

    $("week").append(button);
  }

  renderTasks("calendarTasks",dayTasks(selectedDate));
}

function renderSuggestion(today){
  const remaining = today.filter(t=>!t.done);

  const now = Date.now();

  const late = remaining.filter(t=>
    new Date(t.date+"T"+t.time).getTime() +
    t.duration*60000 < now
  );

  const next = remaining.find(t=>
    new Date(t.date+"T"+t.time).getTime() >= now
  );

  let text;

  if(!today.length){
    text = "Your schedule is open. Start by adding your most important activity.";
  }else if(!remaining.length){
    text = "You've completed everything today. Consider planning tomorrow.";
  }else if(late.length){
    text = "You have "+late.length+
      " unfinished activities past their scheduled end time. Review them first.";
  }else if(next){
    text = "Next up: "+next.title+
      " at "+formatTime(next.time)+".";
  }else{
    text = "You have "+remaining.length+
      " activities left to complete today.";
  }

  $("suggestion").textContent = text;
}

function saveNote(){
  const text = $("noteInput").value.trim();

  if(!text){
    notify("Write a note first.");
    return;
  }

  const next = [{
    id:uid(),
    text,
    created:new Date().toISOString()
  },...notes];

  if(store("primecrest_notes",next)){
    notes = next;
    $("noteInput").value = "";
    renderNotes();
    notify("Note saved!");
  }
}

function renderNotes(){
  $("noteList").replaceChildren();

  if(!notes.length){
    $("noteList").append(element("div","No notes yet.","empty"));
  }

  notes.forEach(note=>{
    const card = element("div",undefined,"card");

    card.append(element("small",
      new Date(note.created).toLocaleString()));

    card.append(element("p",note.text,"note"));

    const button = element("button","Delete","danger");

    button.onclick = ()=>{
      if(!confirm("Delete this note?")) return;

      const next = notes.filter(n=>n.id !== note.id);

      if(store("primecrest_notes",next)){
        notes = next;
        renderNotes();
      }
    };

    card.append(button);
    $("noteList").append(card);
  });
}

function renderStats(){
  const completed = tasks.filter(t=>t.done).length;
  const percent = tasks.length ?
    Math.round(completed/tasks.length*100) : 0;

  $("allPercent").textContent = percent+"%";
  $("allStats").textContent =
    completed+" completed • "+(tasks.length-completed)+" remaining";

  $("categoryStats").replaceChildren();

  Object.keys(colors).forEach(category=>{
    const list = tasks.filter(t=>t.category === category);
    const done = list.filter(t=>t.done).length;

    const row = element("div",undefined,"row");
    const name = element("strong",category);
    name.style.color = colors[category];

    row.append(name,element("span",done+" / "+list.length));

    const track = element("div",undefined,"track");
    const fill = element("div");

    fill.style.height = "100%";
    fill.style.background = colors[category];
    fill.style.width = (list.length ? done/list.length*100 : 0)+"%";

    track.append(fill);
    $("categoryStats").append(row,track);
  });

  const minutes = tasks.filter(t=>t.done)
    .reduce((sum,t)=>sum+Number(t.duration),0);

  $("insights").textContent = tasks.length ?
    "Your completed activities account for "+
    (minutes/60).toFixed(1)+
    " scheduled hours. Keep building your routine." :
    "Add and complete activities to see your productivity insights.";
}

function exportData(){
  const blob = new Blob(
    [JSON.stringify({tasks,notes},null,2)],
    {type:"application/json"}
  );

  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = "PrimeCrest-"+dateKey()+".json";

  document.body.append(link);
  link.click();
  link.remove();

  setTimeout(()=>URL.revokeObjectURL(url),10000);
}

/* Voice recording storage */

let recorder = null;
let audioStream = null;
let audioUrls = [];
let startingRecording = false;

function openDatabase(){
  return new Promise((resolve,reject)=>{
    const request = indexedDB.open("PrimeCrestVoice",1);

    request.onupgradeneeded = ()=>{
      request.result.createObjectStore("recordings",{keyPath:"id"});
    };

    request.onsuccess = ()=>resolve(request.result);
    request.onerror = ()=>reject(request.error);
  });
}

async function audioOperation(mode,operation){
  const db = await openDatabase();

  try{
    return await new Promise((resolve,reject)=>{
      const transaction = db.transaction("recordings",mode);
      const request = operation(transaction.objectStore("recordings"));

      transaction.oncomplete = ()=>resolve(request.result);
      transaction.onabort = ()=>reject(transaction.error);
      transaction.onerror = ()=>reject(transaction.error);
    });
  }finally{
    db.close();
  }
}

function releaseMic(){
  if(audioStream){
    audioStream.getTracks().forEach(track=>track.stop());
  }

  audioStream = null;
  $("micButton").classList.remove("recording");
  $("micButton").textContent = "🎙️";
  $("recordStatus").textContent = "Tap to record a voice note";
}

async function toggleRecording(){
  if(startingRecording) return;

  if(recorder && recorder.state === "recording"){
    recorder.stop();
    $("micButton").disabled = true;
    $("recordStatus").textContent = "Saving recording...";
    return;
  }

  if(!navigator.mediaDevices?.getUserMedia ||
     !window.MediaRecorder){
    alert("Voice recording is unavailable. Open the published HTTPS site in Safari.");
    return;
  }

  startingRecording = true;

  try{
    audioStream = await navigator.mediaDevices.getUserMedia({
      audio:true
    });

    const chunks = [];
    recorder = new MediaRecorder(audioStream);
    const activeRecorder = recorder;

    activeRecorder.ondataavailable = event=>{
      if(event.data.size) chunks.push(event.data);
    };

    activeRecorder.onstop = async ()=>{
      releaseMic();

      try{
        const blob = new Blob(chunks,{
          type:activeRecorder.mimeType ||
            chunks[0]?.type || "audio/mp4"
        });

        if(!blob.size) throw new Error("Empty recording");

        const recording = {
          id:uid(),
          created:new Date().toISOString(),
          blob
        };

        await audioOperation("readwrite",
          store=>store.put(recording));

        await renderRecordings();
        notify("Voice recording saved!");
      }catch{
        alert("Recording could not be saved. Check device storage.");
      }finally{
        recorder = null;
        $("micButton").disabled = false;
      }
    };

    activeRecorder.onerror = ()=>{
      releaseMic();
      notify("Recording interrupted.");
    };

    activeRecorder.start();

    $("micButton").classList.add("recording");
    $("micButton").textContent = "■";
    $("recordStatus").textContent = "Recording... Tap to stop.";

  }catch{
    releaseMic();
    alert("Microphone unavailable. Check Safari microphone permissions.");
  }finally{
    startingRecording = false;
  }
}

async function renderRecordings(){
  const box = $("recordingList");

  try{
    const recordings = await audioOperation(
      "readonly",store=>store.getAll()
    );

    audioUrls.forEach(url=>URL.revokeObjectURL(url));
    audioUrls = [];

    box.replaceChildren();

    if(!recordings.length){
      box.append(element("div","No recordings yet.","empty"));
    }

    recordings.sort((a,b)=>b.created.localeCompare(a.created));

    recordings.forEach(recording=>{
      const card = element("div",undefined,"card");

      card.append(element("small",
        new Date(recording.created).toLocaleString()));

      const player = document.createElement("audio");
      const url = URL.createObjectURL(recording.blob);

      audioUrls.push(url);
      player.src = url;
      player.controls = true;
      player.preload = "metadata";

      const remove = element("button","Delete","danger");

      remove.onclick = async ()=>{
        if(!confirm("Delete this recording?")) return;

        try{
          await audioOperation("readwrite",
            store=>store.delete(recording.id));
          renderRecordings();
        }catch{
          notify("Unable to delete recording.");
        }
      };

      card.append(player,remove);
      box.append(card);
    });

  }catch{
    box.textContent = "Voice recording storage is unavailable.";
  }
}

document.addEventListener("visibilitychange",()=>{
  if(!document.hidden && currentPage === "home"){
    render();
  }
});

showPage("home");
</script>

</body>
</html>