<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>차곡차곡 일지</title>
<style>
:root{--accent:#61745a;--accent-dark:#40563d;--accent-soft:#e8eee5;--paper:#fffefa;--bg:#f5f6f0;--ink:#263129;--muted:#768078;--line:#e4e9e1;--shadow:0 12px 36px rgba(48,67,49,.06)}*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,BlinkMacSystemFont,"Malgun Gothic",sans-serif;line-height:1.55}button,input,textarea,select{font:inherit}button{cursor:pointer}button:focus-visible,input:focus-visible,textarea:focus-visible,select:focus-visible{outline:3px solid #c8a15d;outline-offset:2px}.shell{max-width:1200px;margin:auto;padding:0 24px 60px}.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;padding:26px 0 24px}.brand{display:flex;align-items:center;gap:11px}.brand-mark{width:42px;height:42px;display:grid;place-items:center;border-radius:14px;background:var(--accent);color:white;font-size:22px}.brand strong{display:block;font-size:18px;letter-spacing:-.04em}.brand small{display:block;color:var(--muted);font-size:11px;letter-spacing:.1em}.admin-toggle,.quiet-btn{border:1px solid var(--line);background:var(--paper);color:var(--ink);border-radius:10px;padding:9px 14px;font-weight:650}.admin-toggle:hover,.quiet-btn:hover{border-color:var(--accent)}.hero{display:flex;justify-content:space-between;align-items:end;gap:20px;margin:17px 0 25px}.eyebrow{color:var(--accent);font-size:12px;font-weight:800;letter-spacing:.14em}.hero h1{font-size:clamp(27px,4vw,39px);line-height:1.25;letter-spacing:-.06em;margin:9px 0}.hero p{color:var(--muted);margin:0;font-size:14px}.today-chip{white-space:nowrap;background:var(--paper);border:1px solid var(--line);border-radius:30px;padding:9px 15px;color:var(--accent-dark);font-size:13px;font-weight:700}.notice{background:#eef5ec;border:1px solid #d5e5d1;color:#3d543a;border-radius:12px;padding:11px 15px;font-size:12px;margin-bottom:18px}.layout{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:20px;align-items:start}.main-col,.side-col{display:grid;gap:20px}.card{background:var(--paper);border:1px solid var(--line);border-radius:19px;box-shadow:var(--shadow)}.card-inner{padding:24px}.section-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:18px}.section-head h2,.section-head h3{margin:0;font-size:17px;letter-spacing:-.04em}.section-head p{margin:3px 0 0;color:var(--muted);font-size:12px}.tag{font-size:11px;font-weight:700;color:var(--accent);background:var(--accent-soft);border-radius:20px;padding:5px 9px}.schedule-card{padding:20px 24px;display:flex;gap:22px;align-items:flex-start}.schedule-icon{flex:none;width:42px;height:42px;border-radius:13px;background:var(--accent-soft);display:grid;place-items:center;color:var(--accent);font-size:19px}.schedule-content{min-width:0;flex:1}.schedule-content .section-head{margin-bottom:8px}.schedule-list{display:flex;flex-wrap:wrap;gap:8px}.schedule-item{background:var(--bg);border-radius:9px;padding:7px 10px;font-size:13px;overflow-wrap:anywhere}.schedule-item b{color:var(--accent-dark);margin-right:7px}.empty{color:var(--muted);font-size:13px;margin:0}.tabs{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;background:var(--bg);padding:5px;border-radius:13px;margin-bottom:24px}.tab{border:0;background:transparent;color:var(--muted);border-radius:10px;padding:11px 6px;font-weight:750}.tab[aria-selected="true"]{background:var(--paper);color:var(--accent-dark);box-shadow:0 2px 8px rgba(35,50,35,.08)}.tab span{margin-right:5px}.form-heading{display:flex;align-items:center;gap:12px;margin-bottom:20px}.form-icon{width:44px;height:44px;display:grid;place-items:center;background:var(--accent-soft);border-radius:14px;font-size:21px}.form-heading h2{font-size:19px;letter-spacing:-.04em;margin:0}.form-heading p{font-size:12px;color:var(--muted);margin:2px 0 0}.fields{display:grid;grid-template-columns:1fr 1fr;gap:17px}.field{display:flex;flex-direction:column;gap:7px;min-width:0}.field.full{grid-column:1/-1}.field label,.field-label{font-size:13px;font-weight:750}.field input,.field select,.field textarea,.admin-form input,.admin-form select{width:100%;border:1px solid var(--line);border-radius:10px;background:#fff;color:var(--ink);padding:11px 12px}.field textarea{resize:vertical;min-height:95px}.field textarea.tall{min-height:130px}.field input::placeholder,.field textarea::placeholder,.admin-form input::placeholder{color:#a6aea7}.submit-row{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:20px}.submit-row small{font-size:12px;color:var(--muted)}.primary{border:0;border-radius:10px;padding:11px 19px;background:var(--accent);color:#fff;font-weight:750}.primary:hover{background:var(--accent-dark)}.status{font-size:13px;color:var(--accent-dark);min-height:1.5em;margin:12px 0 0}.calendar-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}.calendar-top strong{font-size:15px}.calendar-nav{display:flex;gap:5px}.icon-btn{width:31px;height:31px;border:1px solid var(--line);background:var(--paper);border-radius:9px;color:var(--ink);font-size:18px;line-height:1}.calendar-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:3px;text-align:center}.weekday{font-size:11px;color:var(--muted);padding:5px 0}.day{border:0;background:transparent;border-radius:9px;min-height:35px;color:var(--ink);font-size:12px;position:relative}.day:hover{background:var(--accent-soft)}.day.selected{background:var(--accent);color:#fff;font-weight:800}.day.has-event:after{content:"";position:absolute;width:4px;height:4px;border-radius:50%;background:#c69258;bottom:3px;left:calc(50% - 2px)}.day.selected:after{background:#fff}.calendar-note{border-top:1px solid var(--line);margin-top:15px;padding-top:14px}.calendar-note strong{font-size:12px}.calendar-note p{font-size:12px;color:var(--muted);margin:5px 0 0;overflow-wrap:anywhere}.tip{padding:20px 22px;background:var(--accent-soft);border:0;color:var(--accent-dark)}.tip strong{font-size:13px}.tip p{font-size:12px;line-height:1.8;margin:7px 0 0;opacity:.85}.entry-list{display:grid;gap:10px}.entry{border:1px solid var(--line);border-radius:12px;padding:15px}.entry summary{cursor:pointer;list-style:none;display:flex;justify-content:space-between;gap:10px;align-items:center}.entry summary::-webkit-details-marker{display:none}.entry-title{font-size:14px;font-weight:750;overflow-wrap:anywhere}.entry-meta{color:var(--muted);font-size:12px;margin-top:3px}.entry-arrow{color:var(--accent);font-size:18px}.entry-body{border-top:1px solid var(--line);margin-top:12px;padding-top:12px}.entry-body div+div{margin-top:12px}.entry-body strong{font-size:12px;color:var(--accent-dark)}.entry-body p{white-space:pre-wrap;overflow-wrap:anywhere;margin:3px 0 0;font-size:13px}.admin-panel{margin-bottom:20px;padding:22px 24px}.admin-panel[hidden],.admin-content[hidden],.journal-form[hidden],.login-form[hidden]{display:none}.admin-form{display:flex;flex-wrap:wrap;gap:9px;align-items:end}.admin-form .field{flex:1 1 150px}.admin-form label{font-size:12px;font-weight:700}.admin-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}.danger{color:#a5483f}.admin-help{font-size:12px;color:var(--muted);margin:10px 0 0}.admin-divider{border:0;border-top:1px solid var(--line);margin:18px 0}.theme-label{font-size:13px;font-weight:700;margin-right:7px}.theme-button{border:1px solid var(--line);border-radius:20px;background:var(--paper);padding:7px 12px;color:var(--ink);font-size:12px}.theme-button[aria-pressed="true"]{border-color:var(--accent);background:var(--accent-soft);font-weight:750}.user-heading{font-size:14px;margin:0 0 12px}.admin-form .color-field{flex:0 0 95px}.admin-form input[type=color],.user-row input[type=color]{height:44px;padding:4px;cursor:pointer}.user-list{display:grid;gap:8px;margin-top:14px}.user-row{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:10px;padding:8px 10px;flex-wrap:wrap}.user-name{font-size:13px;font-weight:700;overflow-wrap:anywhere;flex:1;min-width:90px}.user-row label{font-size:12px;color:var(--muted)}.user-row input[type=color]{width:48px;border:1px solid var(--line);border-radius:8px;background:#fff}.user-row .quiet-btn{font-size:12px;padding:7px 10px}.writer-select{margin-bottom:20px;padding:13px;background:var(--bg);border-radius:12px}.writer-select select{max-width:320px}.writer-hint{font-size:12px;color:var(--muted);margin:0}.user-dot{display:inline-block;width:10px;height:10px;border-radius:50%;vertical-align:middle;margin-right:5px;border:1px solid rgba(0,0,0,.18)}.cloud-info{margin-top:18px;padding:15px;border-radius:12px;background:var(--bg);font-size:13px}.cloud-info h3{font-size:14px;margin:0 0 6px}.cloud-info p{margin:5px 0}.cloud-info .online{color:#3d6b39;font-weight:750}.footer{color:var(--muted);font-size:12px;text-align:center;margin-top:28px}@media(max-width:800px){.layout{grid-template-columns:1fr}.side-col{grid-row:1;grid-template-columns:1fr 1fr}.tip{align-self:stretch}.hero{margin-top:10px}}@media(max-width:540px){.shell{padding:0 15px 35px}.topbar{padding:18px 0}.hero{align-items:start;flex-direction:column;gap:12px}.side-col{grid-template-columns:1fr}.tip{display:none}.card-inner{padding:19px}.schedule-card{padding:18px;gap:12px}.fields{grid-template-columns:1fr}.field.full{grid-column:auto}.submit-row{align-items:flex-start;flex-direction:column}.submit-row .primary{width:100%}.admin-panel{padding:19px}.today-chip{font-size:12px}}
</style>
</head>
<body>
<div class="shell">
<header class="topbar"><div class="brand"><div class="brand-mark" aria-hidden="true">✳</div><div><strong>차곡차곡</strong><small>MY DAILY JOURNAL</small></div></div><button class="admin-toggle" id="adminToggle" type="button" aria-expanded="false" aria-controls="adminPanel">⚙ 관리자</button></header>
<section class="hero"><div><span class="eyebrow">A LITTLE EVERY DAY</span><h1>오늘의 나를 기록해요.</h1><p>작은 하루가 모여 멋진 나의 이야기가 됩니다.</p></div><div class="today-chip" id="todayLabel"></div></section>
<div class="notice" id="storageNotice">안내 · 작성한 일지와 일정, 사용자 설정은 현재 사용 중인 브라우저에 자동 저장됩니다. (시크릿 모드나 브라우저 캐시 삭제 시 초기화될 수 있습니다.)</div>
<section class="card admin-panel" id="adminPanel" hidden aria-labelledby="adminTitle"><div class="section-head"><div><h2 id="adminTitle">관리자 설정</h2><p>사용자와 일정, 화면을 관리할 수 있어요.</p></div><span class="tag">관리자</span></div>
<form id="loginForm" class="admin-form login-form"><div class="field"><label for="password">관리자 비밀번호</label><input id="password" type="password" autocomplete="off" inputmode="numeric" placeholder="비밀번호 입력" required aria-describedby="passwordHelp"></div><button class="quiet-btn" id="showPassword" type="button" aria-pressed="false" aria-controls="password">비밀번호 보기</button><button class="primary" type="submit">확인</button></form>
<p class="admin-help" id="passwordHelp">기존 시연용 비밀번호는 <strong>20140710</strong>입니다. 앞뒤 공백은 자동으로 제외합니다. 이 확인은 실제 보안을 제공하지 않습니다.</p>
<div class="admin-content" id="adminContent" hidden>
<h3 class="user-heading">사용자 관리</h3><form class="admin-form" id="userForm"><div class="field"><label for="userName">새 사용자 이름</label><input id="userName" maxlength="30" placeholder="이름을 입력해 주세요" required></div><div class="field color-field"><label for="userColor">사용자 색상</label><input id="userColor" type="color" value="#61745a"></div><button class="primary" type="submit">사용자 추가</button></form><div class="user-list" id="userList"></div><p class="admin-help">색상을 눌러 변경할 수 있어요. 사용자를 삭제해도 작성한 일지는 남으며, 삭제된 사용자로 표시됩니다.</p>
<hr class="admin-divider"><h3 class="user-heading">일정 관리</h3><form class="admin-form" id="scheduleForm"><div class="field"><label for="scheduleDate">일정 날짜</label><input id="scheduleDate" type="date" required></div><div class="field" style="flex-grow:2"><label for="scheduleText">일정 내용</label><input id="scheduleText" maxlength="100" placeholder="예: 도서관에 가기" required></div><button class="primary" type="submit">일정 저장</button></form><p class="admin-help">같은 날짜에 다시 저장하면 해당 날짜의 일정이 바뀝니다.</p><div class="admin-actions"><button class="quiet-btn" type="button" id="clearSchedule">선택 날짜 일정 삭제</button><button class="quiet-btn danger" type="button" id="resetSchedules">일정 전체 초기화</button></div><hr class="admin-divider"><div class="admin-actions" style="align-items:center"><span class="theme-label">화면 색상</span><button type="button" class="theme-button" data-theme="green" aria-pressed="true">숲</button><button type="button" class="theme-button" data-theme="blue" aria-pressed="false">하늘</button><button type="button" class="theme-button" data-theme="rose" aria-pressed="false">살구</button></div><div class="admin-actions"><button type="button" class="quiet-btn" id="undoButton">되돌리기</button><button type="button" class="quiet-btn danger" id="resetAll">전체 초기화</button><button type="button" class="quiet-btn" id="logout">관리자 나가기</button></div><p class="admin-help">되돌리기는 마지막 변경 한 가지에 적용됩니다. 전체 초기화는 브라우저에 저장된 모든 데이터를 초기 상태로 되돌립니다.</p></div>
<p class="status" id="adminStatus" role="status" aria-live="polite"></p>
<div class="cloud-info"><h3>데이터 저장 방식</h3><p class="online">브라우저 로컬 저장소(localStorage) 활성화됨</p><p>작성한 모든 기록과 설정은 외부 서버로 전송되지 않으며, 현재 기기의 웹 브라우저 내부에 안전하게 보관됩니다. 새로고침하거나 창을 닫았다가 다시 열어도 기록이 유지됩니다.</p></div></section>
<div class="layout"><main class="main-col">
<section class="card schedule-card" aria-labelledby="scheduleHeading"><div class="schedule-icon" aria-hidden="true">✧</div><div class="schedule-content"><div class="section-head"><div><h2 id="scheduleHeading">다가오는 일정</h2><p>오늘부터 예정된 일정을 확인해요.</p></div><span class="tag">SCHEDULE</span></div><div class="schedule-list" id="upcoming"></div></div></section>
<section class="card card-inner" aria-label="일지 작성"><div class="tabs" role="tablist" aria-label="일지 종류"><button class="tab" type="button" role="tab" id="tab-study" aria-selected="true" aria-controls="form-study" data-tab="study"><span aria-hidden="true">✎</span> 공부일지</button><button class="tab" type="button" role="tab" id="tab-exercise" aria-selected="false" aria-controls="form-exercise" data-tab="exercise" tabindex="-1"><span aria-hidden="true">♧</span> 운동</button><button class="tab" type="button" role="tab" id="tab-reading" aria-selected="false" aria-controls="form-reading" data-tab="reading" tabindex="-1"><span aria-hidden="true">▤</span> 독서</button></div>
<div class="writer-select field"><label for="writer">작성자</label><select id="writer" aria-describedby="writerHint"></select><p class="writer-hint" id="writerHint">일지를 작성할 사용자를 선택해 주세요.</p></div>
<form class="journal-form" id="form-study" role="tabpanel" aria-labelledby="tab-study"><div class="form-heading"><div class="form-icon" aria-hidden="true">✏️</div><div><h2>공부일지 쓰기</h2><p>오늘 배운 것들을 천천히 정리해 봐요.</p></div></div><div class="fields"><div class="field"><label for="study-date">날짜</label><input id="study-date" name="date" type="date" required></div><div class="field"><label for="subject">과목</label><select id="subject" name="subject" required><option value="">과목을 골라주세요</option><option>국어</option><option>수학</option><option>사회</option><option>과학</option><option>영어</option></select></div><div class="field full"><label for="study-summary">어떤 공부를 했나요?</label><input id="study-summary" name="summary" maxlength="150" placeholder="예: 수학 분수의 덧셈" required></div><div class="field full"><label for="study-detail">무엇을 배우고 무엇을 했나요?</label><textarea class="tall" id="study-detail" name="detail" placeholder="배운 내용과 공부한 과정을 자세히 적어주세요." required></textarea></div></div><div class="submit-row"><small>오늘의 배움도 차곡차곡 쌓이고 있어요.</small><button class="primary" type="submit">일지 제출하기 →</button></div></form>
<form class="journal-form" id="form-exercise" role="tabpanel" aria-labelledby="tab-exercise" hidden><div class="form-heading"><div class="form-icon" aria-hidden="true">🏃</div><div><h2>운동일지 쓰기</h2><p>몸을 움직인 오늘을 기록해 봐요.</p></div></div><div class="fields"><div class="field"><label for="exercise-date">날짜</label><input id="exercise-date" name="date" type="date" required></div><div class="field"><label for="exercise-name">어떤 운동을 했나요?</label><input id="exercise-name" name="name" maxlength="150" placeholder="예: 줄넘기" required></div><div class="field full"><label for="exercise-how">어떻게 운동했나요?</label><textarea id="exercise-how" name="how" placeholder="운동한 방법과 시간을 적어주세요." required></textarea></div><div class="field"><label for="exercise-good">좋았던 점</label><textarea id="exercise-good" name="good" placeholder="잘한 점이나 즐거웠던 점" required></textarea></div><div class="field"><label for="exercise-lacking">아쉬웠던 점</label><textarea id="exercise-lacking" name="lacking" placeholder="다음에 더 해보고 싶은 점" required></textarea></div></div><div class="submit-row"><small>움직인 만큼 건강한 하루!</small><button class="primary" type="submit">일지 제출하기 →</button></div></form>
<form class="journal-form" id="form-reading" role="tabpanel" aria-labelledby="tab-reading" hidden><div class="form-heading"><div class="form-icon" aria-hidden="true">📚</div><div><h2>독서일지 쓰기</h2><p>책에서 만난 생각을 담아 봐요.</p></div></div><div class="fields"><div class="field"><label for="reading-date">날짜</label><input id="reading-date" name="date" type="date" required></div><div class="field"><label for="book">책 제목</label><input id="book" name="book" maxlength="150" placeholder="읽은 책의 제목" required></div><div class="field full"><label for="author">작가 이름</label><input id="author" name="author" maxlength="100" placeholder="책을 쓴 작가" required></div><div class="field full"><label for="reading-summary">책의 내용</label><textarea id="reading-summary" name="summary" placeholder="책의 내용을 간단히 줄여 적어주세요." required></textarea></div><div class="field full"><label for="reading-thoughts">느낀 점, 알게 된 점과 내 생각</label><textarea class="tall" id="reading-thoughts" name="thoughts" placeholder="책을 읽고 든 생각을 자유롭게 적어주세요." required></textarea></div></div><div class="submit-row"><small>한 권의 책이 새로운 생각을 열어줘요.</small><button class="primary" type="submit">일지 제출하기 →</button></div></form><p class="status" id="formStatus" role="status" aria-live="polite"></p></section>
<section class="card card-inner" aria-labelledby="entriesHeading"><div class="section-head"><div><h2 id="entriesHeading">작성한 일지</h2><p>사용자들이 남긴 기록이에요.</p></div><span class="tag" id="entryCount">0개</span></div><div id="entries" class="entry-list"></div></section>
</main><aside class="side-col"><section class="card card-inner" aria-labelledby="calendarHeading"><div class="section-head"><div><h2 id="calendarHeading">나의 달력</h2><p>날짜를 눌러 일정을 확인해요.</p></div></div><div class="calendar-top"><strong id="monthLabel"></strong><div class="calendar-nav"><button class="icon-btn" type="button" id="prevMonth" aria-label="이전 달">‹</button><button class="icon-btn" type="button" id="nextMonth" aria-label="다음 달">›</button></div></div><div class="calendar-grid" aria-hidden="true"><span class="weekday">일</span><span class="weekday">월</span><span class="weekday">화</span><span class="weekday">수</span><span class="weekday">목</span><span class="weekday">금</span><span class="weekday">토</span></div><div class="calendar-grid" id="calendarDays" aria-label="달력 날짜"></div><div class="calendar-note"><strong id="selectedLabel"></strong><p id="selectedSchedule"></p></div></section><section class="card tip"><strong>✳ &nbsp;기록하는 작은 습관</strong><p>완벽하게 쓰지 않아도 괜찮아요.<br>오늘의 생각을 한 줄씩 채워보세요.</p></section></aside></div><footer class="footer">오늘의 작은 기록이 내일의 나에게 닿기를.</footer></div>
<script>
(function(){
'use strict';
const STORAGE_KEY = 'chagok_journal_data_v1';
const $=id=>document.getElementById(id);
const pad=n=>String(n).padStart(2,'0');
const dateString=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const today=dateString(new Date());
let selected=today, view=new Date(new Date().getFullYear(),new Date().getMonth(),1);

function initialState(){
  return {entries:[],schedules:{},theme:'green',users:[{id:'default',name:'나',color:'#61745a'}],writer:'default'};
}

function loadState(){
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return initialState();
    const parsed = JSON.parse(raw);
    return {
      entries: Array.isArray(parsed.entries) ? parsed.entries : [],
      schedules: parsed.schedules && typeof parsed.schedules === 'object' ? parsed.schedules : {},
      theme: parsed.theme || 'green',
      users: Array.isArray(parsed.users) ? parsed.users : [{id:'default',name:'나',color:'#61745a'}],
      writer: typeof parsed.writer === 'string' ? parsed.writer : 'default'
    };
  } catch (e) {
    $('storageNotice').textContent = '안내 · 브라우저 저장소 접근이 제한되어 현재 세션 동안만 기록이 유지됩니다.';
    return initialState();
  }
}

function saveState(){
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  } catch (e) {
    console.warn('저장 실패:', e);
  }
}

let state=loadState(), previous=null;
let nextUserId = state.users.reduce((max, u) => {
  const m = String(u.id).match(/^user-(\d+)$/);
  return m ? Math.max(max, Number(m[1]) + 1) : max;
}, 1);

const themes={green:['#61745a','#40563d','#e8eee5','#f5f6f0'],blue:['#617f94','#405f73','#e8f0f4','#f3f7f8'],rose:['#ae786b','#85574d','#f5eae5','#faf5f1']};

function snapshot(){
  previous=JSON.parse(JSON.stringify(state));
}

function formatDate(s){
  const p=s.split('-');
  return Number(p[0])+'년 '+Number(p[1])+'월 '+Number(p[2])+'일';
}

$('todayLabel').textContent='TODAY  ·  '+formatDate(today);
document.querySelectorAll('.journal-form input[type="date"]').forEach(el=>el.value=today);
$('scheduleDate').value=today;

function applyTheme(){
  const t=themes[state.theme]||themes.green;
  ['--accent','--accent-dark','--accent-soft','--bg'].forEach((k,i)=>document.documentElement.style.setProperty(k,t[i]));
  document.querySelectorAll('.theme-button').forEach(b=>b.setAttribute('aria-pressed',String(b.dataset.theme===state.theme)));
}

function renderUsers(){
  const list=$('userList');list.replaceChildren();
  if(!state.users.length){
    const p=document.createElement('p');p.className='empty';p.textContent='등록된 사용자가 없어요. 새 사용자를 추가해 주세요.';list.append(p);
  }
  state.users.forEach(user=>{
    const row=document.createElement('div');row.className='user-row';
    const name=document.createElement('span');name.className='user-name';
    const dot=document.createElement('span');dot.className='user-dot';dot.style.backgroundColor=user.color;dot.setAttribute('aria-hidden','true');
    name.append(dot,document.createTextNode(user.name));
    const label=document.createElement('label');label.textContent='색상';
    const color=document.createElement('input');color.type='color';color.value=user.color;color.setAttribute('aria-label',user.name+' 사용자 색상');
    color.addEventListener('change',()=>{
      if(color.value===user.color)return;
      snapshot();
      user.color=color.value;
      saveState();
      $('adminStatus').textContent=user.name+' 사용자의 색상을 변경했어요.';
      render();
    });
    label.append(' ',color);
    const del=document.createElement('button');del.type='button';del.className='quiet-btn danger';del.textContent='삭제';del.setAttribute('aria-label',user.name+' 사용자 삭제');
    del.addEventListener('click',()=>{
      snapshot();
      state.users=state.users.filter(u=>u.id!==user.id);
      if(state.writer===user.id)state.writer=state.users.length?state.users[0].id:'';
      saveState();
      $('adminStatus').textContent=user.name+' 사용자를 삭제했어요. 일지는 유지되며 되돌릴 수 있어요.';
      render();
    });
    row.append(name,label,del);list.append(row);
  });

  const select=$('writer');select.replaceChildren();
  if(!state.users.some(u=>u.id===state.writer))state.writer=state.users.length?state.users[0].id:'';
  if(!state.users.length){
    const option=document.createElement('option');option.value='';option.textContent='사용자를 먼저 추가해 주세요';select.append(option);
  } else {
    state.users.forEach(user=>{
      const option=document.createElement('option');option.value=user.id;option.textContent=user.name;select.append(option);
    });
  }
  select.value=state.writer;
  select.disabled=!state.users.length;
  $('writerHint').textContent=state.users.length?'일지를 작성할 사용자를 선택해 주세요.':'관리자 설정에서 사용자를 추가하면 일지를 작성할 수 있어요.';
}

function renderCalendar(){
  $('monthLabel').textContent=view.getFullYear()+'년 '+(view.getMonth()+1)+'월';
  const grid=$('calendarDays');grid.replaceChildren();
  const first=new Date(view.getFullYear(),view.getMonth(),1).getDay();
  const count=new Date(view.getFullYear(),view.getMonth()+1,0).getDate();
  for(let i=0;i<first;i++){
    const blank=document.createElement('span');blank.setAttribute('aria-hidden','true');grid.append(blank);
  }
  for(let n=1;n<=count;n++){
    const d=dateString(new Date(view.getFullYear(),view.getMonth(),n));
    const b=document.createElement('button');b.type='button';
    b.className='day'+(d===selected?' selected':'')+(state.schedules[d]?' has-event':'');
    b.textContent=n;
    b.setAttribute('aria-label',formatDate(d)+(state.schedules[d]?', 일정 있음':''));
    b.setAttribute('aria-pressed',String(d===selected));
    b.addEventListener('click',()=>{
      selected=d;$('scheduleDate').value=d;$('scheduleText').value=state.schedules[d]||'';renderCalendar();
    });
    grid.append(b);
  }
  $('selectedLabel').textContent=formatDate(selected);
  $('selectedSchedule').textContent=state.schedules[selected]||'등록된 일정이 없어요.';
}

function renderUpcoming(){
  const box=$('upcoming');box.replaceChildren();
  const dates=Object.keys(state.schedules).filter(d=>d>=today).sort();
  if(!dates.length){
    const p=document.createElement('p');p.className='empty';p.textContent='예정된 일정이 없어요. 관리자 설정에서 추가할 수 있어요.';box.append(p);return;
  }
  dates.slice(0,5).forEach(d=>{
    const item=document.createElement('div');item.className='schedule-item';
    const b=document.createElement('b');b.textContent=d.slice(5).replace('-','.');
    item.append(b,document.createTextNode(state.schedules[d]));box.append(item);
  });
}

function renderEntries(){
  const box=$('entries');box.replaceChildren();
  $('entryCount').textContent=state.entries.length+'개';
  if(!state.entries.length){
    const p=document.createElement('p');p.className='empty';p.textContent='아직 기록이 없어요. 첫 번째 일지를 작성해 볼까요?';box.append(p);return;
  }
  state.entries.slice().reverse().forEach(e=>{
    const details=document.createElement('details');details.className='entry';
    const summary=document.createElement('summary');
    const head=document.createElement('div');
    const title=document.createElement('div');title.className='entry-title';title.textContent=e.title;
    const meta=document.createElement('div');meta.className='entry-meta';
    const user=state.users.find(u=>u.id===e.userId);
    const dot=document.createElement('span');dot.className='user-dot';dot.style.backgroundColor=user?user.color:e.userColor;dot.setAttribute('aria-hidden','true');
    meta.append(dot,document.createTextNode((user?user.name:e.userName+' (삭제된 사용자)')+' · '+e.type+' · '+formatDate(e.date)));
    head.append(title,meta);
    const arrow=document.createElement('span');arrow.className='entry-arrow';arrow.setAttribute('aria-hidden','true');arrow.textContent='⌄';
    summary.append(head,arrow);
    const body=document.createElement('div');body.className='entry-body';
    e.fields.forEach(pair=>{
      const row=document.createElement('div');
      const label=document.createElement('strong');label.textContent=pair[0];
      const value=document.createElement('p');value.textContent=pair[1];
      row.append(label,value);body.append(row);
    });
    details.append(summary,body);box.append(details);
  });
}

function render(){
  applyTheme();
  renderUsers();
  renderCalendar();
  renderUpcoming();
  renderEntries();
}

$('writer').addEventListener('change',()=>{
  state.writer=$('writer').value;
  saveState();
  $('formStatus').textContent='';
});

$('userForm').addEventListener('submit',e=>{
  e.preventDefault();
  const name=$('userName').value.trim();
  if(!name){$('adminStatus').textContent='사용자 이름을 입력해 주세요.';return;}
  if(state.users.some(u=>u.name.toLocaleLowerCase()===name.toLocaleLowerCase())){$('adminStatus').textContent='같은 이름의 사용자가 이미 있어요.';return;}
  snapshot();
  const user={id:'user-'+nextUserId++,name:name,color:$('userColor').value};
  state.users.push(user);
  if(!state.writer)state.writer=user.id;
  saveState();
  $('userName').value='';
  $('adminStatus').textContent=name+' 사용자를 추가했어요.';
  render();
});

const tabs=Array.from(document.querySelectorAll('.tab'));
function activateTab(tab){
  tabs.forEach(b=>{
    const active=b===tab;
    b.setAttribute('aria-selected',String(active));
    b.tabIndex=active?0:-1;
    $('form-'+b.dataset.tab).hidden=!active;
  });
  $('formStatus').textContent='';
}
tabs.forEach((tab,i)=>{
  tab.addEventListener('click',()=>activateTab(tab));
  tab.addEventListener('keydown',e=>{
    let next;
    if(e.key==='ArrowRight')next=(i+1)%tabs.length;
    else if(e.key==='ArrowLeft')next=(i+tabs.length-1)%tabs.length;
    else if(e.key==='Home')next=0;
    else if(e.key==='End')next=tabs.length-1;
    else return;
    e.preventDefault();
    activateTab(tabs[next]);
    tabs[next].focus();
  });
});

document.querySelectorAll('.journal-form').forEach(form=>form.addEventListener('submit',e=>{
  e.preventDefault();
  const user=state.users.find(u=>u.id===state.writer);
  if(!user){$('formStatus').textContent='관리자 설정에서 사용자를 먼저 추가해 주세요.';return;}
  const data=new FormData(form);
  const get=k=>String(data.get(k)||'').trim();
  let entry;
  if(form.id==='form-study')entry={type:'공부일지',date:get('date'),title:get('subject')+' · '+get('summary'),fields:[['과목',get('subject')],['어떤 공부를 했나요?',get('summary')],['배운 내용과 공부한 과정',get('detail')]]};
  else if(form.id==='form-exercise')entry={type:'운동',date:get('date'),title:get('name'),fields:[['어떻게 운동했나요?',get('how')],['좋았던 점',get('good')],['아쉬웠던 점',get('lacking')]]};
  else entry={type:'독서',date:get('date'),title:get('book'),fields:[['작가',get('author')],['책의 내용',get('summary')],['느낀 점, 알게 된 점과 내 생각',get('thoughts')]]};
  if(entry.fields.some(x=>!x[1])||!entry.title.trim()){$('formStatus').textContent='내용을 빈칸 없이 입력해 주세요.';return;}
  entry.userId=user.id;entry.userName=user.name;entry.userColor=user.color;
  snapshot();
  state.entries.push(entry);
  saveState();
  const date=entry.date;
  form.reset();
  form.querySelector('input[type="date"]').value=date;
  $('formStatus').textContent='일지를 제출했어요. 브라우저에 안전하게 저장되었습니다.';
  renderEntries();
}));

$('prevMonth').addEventListener('click',()=>{view=new Date(view.getFullYear(),view.getMonth()-1,1);renderCalendar();});
$('nextMonth').addEventListener('click',()=>{view=new Date(view.getFullYear(),view.getMonth()+1,1);renderCalendar();});

$('adminToggle').addEventListener('click',()=>{const open=$('adminPanel').hidden;$('adminPanel').hidden=!open;$('adminToggle').setAttribute('aria-expanded',String(open));});
$('showPassword').addEventListener('click',()=>{const show=$('password').type==='password';$('password').type=show?'text':'password';$('showPassword').setAttribute('aria-pressed',String(show));$('showPassword').textContent=show?'비밀번호 숨기기':'비밀번호 보기';});
$('loginForm').addEventListener('submit',e=>{
  e.preventDefault();
  if($('password').value.trim()==='20140710'){
    $('loginForm').hidden=true;$('adminContent').hidden=false;$('adminStatus').textContent='관리자 설정을 열었어요.';$('password').value='';
  } else {
    $('adminStatus').textContent='비밀번호가 일치하지 않습니다. 안내된 숫자 8자리를 확인해 주세요.';$('password').focus();
  }
});
$('logout').addEventListener('click',()=>{
  $('adminContent').hidden=true;$('loginForm').hidden=false;$('password').value='';$('password').type='password';$('showPassword').setAttribute('aria-pressed','false');$('showPassword').textContent='비밀번호 보기';$('adminStatus').textContent='관리자 설정에서 나왔어요.';
});

$('scheduleDate').addEventListener('change',()=>{
  if(!$('scheduleDate').value)return;
  selected=$('scheduleDate').value;
  const parts=selected.split('-').map(Number);
  view=new Date(parts[0],parts[1]-1,1);
  $('scheduleText').value=state.schedules[selected]||'';
  renderCalendar();
});

$('scheduleForm').addEventListener('submit',e=>{
  e.preventDefault();
  const date=$('scheduleDate').value,text=$('scheduleText').value.trim();
  if(!date||!text){$('adminStatus').textContent='날짜와 일정 내용을 입력해 주세요.';return;}
  snapshot();
  state.schedules[date]=text;
  saveState();
  selected=date;
  const p=date.split('-').map(Number);
  view=new Date(p[0],p[1]-1,1);
  $('adminStatus').textContent='일정을 브라우저에 저장했어요.';
  render();
});

$('clearSchedule').addEventListener('click',()=>{
  const d=$('scheduleDate').value;
  if(!state.schedules[d]){$('adminStatus').textContent='해당 날짜에 삭제할 일정이 없어요.';return;}
  snapshot();
  delete state.schedules[d];
  saveState();
  $('scheduleText').value='';
  $('adminStatus').textContent='선택 날짜의 일정을 삭제했어요.';
  render();
});

$('resetSchedules').addEventListener('click',()=>{
  if(!Object.keys(state.schedules).length){$('adminStatus').textContent='초기화할 일정이 없어요.';return;}
  snapshot();
  state.schedules={};
  saveState();
  $('scheduleText').value='';
  $('adminStatus').textContent='모든 일정을 초기화했어요. 되돌리기로 복구할 수 있어요.';
  render();
});

document.querySelectorAll('.theme-button').forEach(b=>b.addEventListener('click',()=>{
  if(state.theme===b.dataset.theme)return;
  snapshot();
  state.theme=b.dataset.theme;
  saveState();
  $('adminStatus').textContent='화면 색상을 변경했어요.';
  render();
}));

$('resetAll').addEventListener('click',()=>{
  snapshot();
  state=initialState();
  saveState();
  $('scheduleText').value='';
  $('adminStatus').textContent='모든 데이터를 초기화했어요. 되돌리기로 복구할 수 있어요.';
  render();
});

$('undoButton').addEventListener('click',()=>{
  if(!previous){$('adminStatus').textContent='되돌릴 변경이 없어요.';return;}
  state=previous;
  previous=null;
  saveState();
  $('scheduleText').value=state.schedules[$('scheduleDate').value]||'';
  $('adminStatus').textContent='마지막 변경을 되돌렸어요.';
  render();
});

render();
})();
</script>
</body>
</html>
