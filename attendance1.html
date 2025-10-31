<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Student Attendance Tracker</title>
<style>
  :root{
    --bg:#f6f8fb; --card:#ffffff; --accent:#4f46e5; --muted:#6b7280;
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background:linear-gradient(180deg, #eef2ff 0%, var(--bg) 100%);
    color:#111827;
    padding:20px;
  }

  .container{max-width:980px;margin:0 auto;}
  header{display:flex;gap:16px;align-items:center;justify-content:space-between;margin-bottom:18px;}
  h1{font-size:20px;margin:0;}
  .top-controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}

  .card{
    background:var(--card);
    border-radius:10px;
    box-shadow:0 6px 18px rgba(15,23,42,0.06);
    padding:14px;
  }

  button, input[type="date"], select{
    font:inherit;
    padding:8px 10px;
    border-radius:8px;
    border:1px solid #e6e9f2;
    background:transparent;
    cursor:pointer;
  }
  .btn-primary{background:var(--accent);color:white;border:none;}
  .btn-danger{background:#ef4444;color:white;border:none;}
  .muted{color:var(--muted);font-size:13px}

  .students-table{width:100%;border-collapse:collapse;margin-top:12px}
  .students-table th, .students-table td{
    text-align:left;padding:10px 8px;border-bottom:1px solid #f1f5f9;
  }
  .students-table th{font-size:13px;color:var(--muted)}
  .status-pill{padding:6px 8px;border-radius:999px;font-weight:600;font-size:13px}
  .present{background:#ecfdf5;color:#065f46}
  .absent{background:#fff1f2;color:#7f1d1d}
  .unknown{background:#f8fafc;color:#475569}

  .search{padding:8px 10px;border-radius:8px;border:1px solid #e6e9f2}
  .small{padding:6px 8px;font-size:13px;border-radius:8px}

  .stats{display:flex;gap:16px;margin-top:12px;flex-wrap:wrap}
  .stat{padding:10px 12px;border-radius:8px;background:#fbfafc;min-width:140px}

  .mobile-hide{display:inherit}
  @media (max-width:720px){
    .mobile-hide{display:none}
  }

  .modal-backdrop{position:fixed;inset:0;background:rgba(2,6,23,0.45);display:flex;align-items:center;justify-content:center;z-index:40}
  .modal{width:100%;max-width:520px;background:var(--card);padding:16px;border-radius:10px}
  label{display:block;margin-bottom:6px;font-size:13px;color:var(--muted)}
  input[type="text"]{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9f2}
  .actions{display:flex;gap:8px;justify-content:flex-end;margin-top:12px}
  .footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
</style>
</head>
<body>
<div class="container">
  <header>
    <div>
      <h1>Student Attendance Tracker</h1>
      <div class="muted">Frontend-only project using HTML, CSS, and JavaScript (localStorage)</div>
    </div>

    <div class="top-controls">
      <div class="card" style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
        <label style="margin:0 8px 0 0;font-size:13px;color:var(--muted)">Date</label>
        <input id="datePicker" type="date" />
        <select id="filterSelect" class="small">
          <option value="all">All students</option>
          <option value="present">Only present</option>
          <option value="absent">Only absent</option>
        </select>
        <input id="searchInput" class="search" placeholder="Search student name..." />
      </div>

      <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
        <button id="addStudentBtn" class="btn-primary">+ Add Student</button>
        <button id="clearDataBtn" class="btn-danger">Clear All</button>
      </div>
    </div>
  </header>

  <section class="card">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
      <div class="muted">Attendance for <strong id="dateLabel"></strong></div>
      <div class="stats">
        <div class="stat">
          <div class="muted">Total Students</div>
          <div id="totalCount">0</div>
        </div>
        <div class="stat">
          <div class="muted">Present</div>
          <div id="presentCount">0</div>
        </div>
        <div class="stat">
          <div class="muted">Absent</div>
          <div id="absentCount">0</div>
        </div>
        <div class="stat">
          <div class="muted">Attendance %</div>
          <div id="percentage">0%</div>
        </div>
      </div>
    </div>

    <table class="students-table" id="studentsTable">
      <thead>
        <tr>
          <th>#</th>
          <th>Name</th>
          <th>Roll</th>
          <th>Status</th>
          <th class="mobile-hide">Actions</th>
        </tr>
      </thead>
      <tbody id="studentsBody"></tbody>
    </table>

    <div class="footer">You can add students, mark attendance, search, filter, and clear data. Data is stored in your browser.</div>
  </section>
</div>

<div id="modalRoot" style="display:none"></div>

<script>
const LS_KEY_STUDENTS = 'att_students_v1';
const LS_KEY_ATT = 'att_records_v1';

const datePicker = document.getElementById('datePicker');
const todayISO = new Date().toISOString().slice(0,10);
datePicker.value = todayISO;

const studentsBody = document.getElementById('studentsBody');
const totalCountEl = document.getElementById('totalCount');
const presentCountEl = document.getElementById('presentCount');
const absentCountEl = document.getElementById('absentCount');
const percentageEl = document.getElementById('percentage');
const dateLabel = document.getElementById('dateLabel');
const filterSelect = document.getElementById('filterSelect');
const searchInput = document.getElementById('searchInput');
const addStudentBtn = document.getElementById('addStudentBtn');
const clearDataBtn = document.getElementById('clearDataBtn');
const modalRoot = document.getElementById('modalRoot');

function loadStudents(){
  const raw = localStorage.getItem(LS_KEY_STUDENTS);
  if(!raw){
    const demo = [
      {id: genId(), name:'Aarav Singh', roll:'EC101'},
      {id: genId(), name:'Maya Patel', roll:'EC102'},
      {id: genId(), name:'Rohit Kumar', roll:'EC103'},
      {id: genId(), name:'Sana Khan', roll:'EC104'}
    ];
    localStorage.setItem(LS_KEY_STUDENTS, JSON.stringify(demo));
    return demo;
  }
  try{ return JSON.parse(raw) }catch(e){ return [] }
}

function loadAttendance(){
  const raw = localStorage.getItem(LS_KEY_ATT);
  if(!raw){ localStorage.setItem(LS_KEY_ATT, JSON.stringify({})); return {} }
  try{ return JSON.parse(raw) }catch(e){ return {} }
}

function saveStudents(arr){ localStorage.setItem(LS_KEY_STUDENTS, JSON.stringify(arr)); }
function saveAttendance(obj){ localStorage.setItem(LS_KEY_ATT, JSON.stringify(obj)); }

function genId(){ return 'id_' + Math.random().toString(36).slice(2,9) }
function getSelectedDate(){ return datePicker.value || todayISO }

function render(){
  const students = loadStudents();
  const attendance = loadAttendance();
  const date = getSelectedDate();
  dateLabel.textContent = new Date(date).toDateString();

  if(!attendance[date]) attendance[date] = {};
  let rows = '', presentCount=0, absentCount=0;
  const search = searchInput.value.trim().toLowerCase();
  const filter = filterSelect.value;

  const visible = students.filter(s=>{
    if(search && !(`${s.name} ${s.roll}`.toLowerCase().includes(search))) return false;
    const st = attendance[date][s.id] || 'unknown';
    if(filter==='present' && st!=='present') return false;
    if(filter==='absent' && st!=='absent') return false;
    return true;
  });

  visible.forEach((s,i)=>{
    const state = attendance[date][s.id] || 'unknown';
    if(state==='present') presentCount++;
    if(state==='absent') absentCount++;
    const statusClass = state==='present'?'present':state==='absent'?'absent':'unknown';
    rows += `<tr>
      <td>${i+1}</td>
      <td>${escapeHtml(s.name)}</td>
      <td>${escapeHtml(s.roll)}</td>
      <td>
        <div style="display:flex;gap:8px;align-items:center">
          <div class="status-pill ${statusClass}">${state==='unknown'?'—':capitalize(state)}</div>
          <div>
            <button class="small" data-action="mark" data-id="${s.id}" data-val="present">P</button>
            <button class="small" data-action="mark" data-id="${s.id}" data-val="absent">A</button>
            <button class="small" data-action="mark" data-id="${s.id}" data-val="unknown">U</button>
          </div>
        </div>
      </td>
      <td class="mobile-hide">
        <button class="small" data-action="edit" data-id="${s.id}">Edit</button>
        <button class="small" data-action="delete" data-id="${s.id}">Delete</button>
      </td>
    </tr>`;
  });

  studentsBody.innerHTML = rows || `<tr><td colspan="5" style="text-align:center;color:#6b7280;padding:18px">No students to show</td></tr>`;
  totalCountEl.textContent = students.length;
  presentCountEl.textContent = presentCount;
  absentCountEl.textContent = absentCount;
  const percent = students.length ? Math.round((presentCount/students.length)*100):0;
  percentageEl.textContent = percent+'%';
  saveAttendance(attendance);
}

document.getElementById('studentsTable').addEventListener('click', e=>{
  const btn = e.target.closest('button');
  if(!btn) return;
  const action = btn.dataset.action, id = btn.dataset.id;
  if(action==='mark') markAttendance(id, btn.dataset.val);
  else if(action==='edit') openStudentModal('edit', id);
  else if(action==='delete') deleteStudent(id);
});

function markAttendance(studentId, state){
  const attendance = loadAttendance();
  const date = getSelectedDate();
  if(!attendance[date]) attendance[date] = {};
  if(state==='unknown') delete attendance[date][studentId];
  else attendance[date][studentId]=state;
  saveAttendance(attendance);
  render();
}

addStudentBtn.addEventListener('click', ()=>openStudentModal('add'));

function openStudentModal(mode,id){
  const students = loadStudents();
  let initial = {name:'',roll:''};
  if(mode==='edit') initial = students.find(s=>s.id===id)||initial;

  modalRoot.innerHTML = `
    <div class="modal-backdrop" id="modalBackdrop">
      <div class="modal">
        <h3>${mode==='add'?'Add Student':'Edit Student'}</h3>
        <label>Name</label>
        <input id="modalName" type="text" value="${escapeHtml(initial.name)}" />
        <label>Roll Number</label>
        <input id="modalRoll" type="text" value="${escapeHtml(initial.roll)}" />
        <div class="actions">
          <button id="closeModal" class="small">Cancel</button>
          <button id="saveStudent" class="btn-primary">${mode==='add'?'Add':'Save'}</button>
        </div>
      </div>
    </div>`;
  modalRoot.style.display='block';
  document.getElementById('closeModal').addEventListener('click',closeModal);
  document.getElementById('modalBackdrop').addEventListener('click',ev=>{
    if(ev.target.id==='modalBackdrop') closeModal();
  });
  document.getElementById('saveStudent').addEventListener('click',()=>{
    const name=document.getElementById('modalName').value.trim();
    const roll=document.getElementById('modalRoll').value.trim();
    if(!name){alert('Enter name');return;}
    if(mode==='add'){
      const arr=loadStudents();arr.push({id:genId(),name,roll});saveStudents(arr);
    }else{
      const arr=loadStudents().map(s=>s.id===id?{...s,name,roll}:s);saveStudents(arr);
    }
    closeModal();render();
  });
}

function closeModal(){modalRoot.style.display='none';modalRoot.innerHTML='';}

function deleteStudent(id){
  if(!confirm('Delete this student? This will remove all attendance entries for them.'))return;
  let students=loadStudents().filter(s=>s.id!==id);saveStudents(students);
  const attendance=loadAttendance();
  for(const d of Object.keys(attendance)) delete attendance[d][id];
  saveAttendance(attendance);
  render();
}

clearDataBtn.addEventListener('click',()=>{
  if(!confirm('Clear all students and attendance data?'))return;
  localStorage.removeItem(LS_KEY_STUDENTS);
  localStorage.removeItem(LS_KEY_ATT);
  render();
});

filterSelect.addEventListener('change',render);
searchInput.addEventListener('input',render);
datePicker.addEventListener('change',render);

function capitalize(s){return s?s.charAt(0).toUpperCase()+s.slice(1):s;}
function escapeHtml(s){return String(s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/"/g,'&quot;');}

render();
</script>
</body>
</html>
