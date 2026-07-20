[index.html](https://github.com/user-attachments/files/30199984/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Dana — English Tutor</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=IBM+Plex+Sans+KR:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --paper:#FAF6ED;      /* 공책 종이 */
  --paper-deep:#F1EBDD;
  --ink:#2B2A26;        /* 본문 잉크 */
  --ink-soft:#6E6A5E;
  --pen-red:#C4442E;    /* 선생님 빨간펜 */
  --pen-red-bg:#FBEDE9;
  --dana:#1E6E54;       /* Dana 초록 */
  --dana-bg:#E9F2EC;
  --rule:#D8D2C2;       /* 공책 줄 */
  --user-bg:#EDE7D8;
  --tip-bg:#FDF4DC;
  --tip-edge:#C99A2E;
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{height:100%;}
body{
  font-family:'IBM Plex Sans KR',-apple-system,sans-serif;
  background:var(--paper-deep);
  color:var(--ink);
  display:flex;flex-direction:column;
  height:100dvh;overflow:hidden;
}
.serif{font-family:'Fraunces',serif;}

/* ── 상단 바 ── */
header{
  background:var(--paper);
  border-bottom:2px solid var(--ink);
  padding:10px 14px;
  display:flex;align-items:center;gap:10px;flex-shrink:0;
}
header h1{font-family:'Fraunces',serif;font-size:20px;font-weight:700;letter-spacing:-0.01em;}
header .sub{font-size:11px;color:var(--ink-soft);}
header .spacer{flex:1;}
.iconbtn{
  border:1.5px solid var(--ink);background:var(--paper);color:var(--ink);
  border-radius:8px;padding:6px 10px;font-size:13px;font-weight:600;cursor:pointer;
  font-family:inherit;
}
.iconbtn:active{transform:translateY(1px);}

/* ── 설정 화면 ── */
#setup{
  flex:1;overflow-y:auto;padding:20px 18px 40px;
  background:
    repeating-linear-gradient(transparent,transparent 27px,var(--rule) 27px,var(--rule) 28px),
    var(--paper);
}
#setup .inner{max-width:520px;margin:0 auto;}
#setup h2{font-family:'Fraunces',serif;font-size:30px;font-weight:700;line-height:1.15;margin:8px 0 4px;}
#setup .lede{font-size:13.5px;color:var(--ink-soft);margin-bottom:22px;}
.field{margin-bottom:18px;}
.field label{display:block;font-size:12px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:var(--ink-soft);margin-bottom:6px;}
.field input[type=password],.field input[type=text]{
  width:100%;padding:11px 12px;font-size:15px;border:1.5px solid var(--ink);
  border-radius:8px;background:#fff;font-family:inherit;color:var(--ink);
}
.chips{display:flex;flex-wrap:wrap;gap:8px;}
.chip{
  border:1.5px solid var(--ink);border-radius:999px;padding:8px 14px;
  font-size:14px;font-weight:500;background:var(--paper);cursor:pointer;font-family:inherit;color:var(--ink);
}
.chip.on{background:var(--ink);color:var(--paper);}
.chip small{display:block;font-size:10px;font-weight:400;opacity:.75;}
.note{font-size:12px;color:var(--ink-soft);margin-top:6px;line-height:1.5;}
.startbtn{
  width:100%;margin-top:10px;padding:15px;font-size:16px;font-weight:700;
  background:var(--dana);color:#fff;border:none;border-radius:10px;cursor:pointer;font-family:inherit;
}
.startbtn:disabled{opacity:.4;}
.rowflex{display:flex;gap:8px;align-items:center;}

/* ── 채팅 화면 ── */
#chat{flex:1;display:none;flex-direction:column;overflow:hidden;}
#msgs{
  flex:1;overflow-y:auto;padding:16px 14px 8px;
  background:
    repeating-linear-gradient(transparent,transparent 27px,rgba(216,210,194,.55) 27px,rgba(216,210,194,.55) 28px),
    var(--paper);
}
.msg{max-width:86%;margin-bottom:12px;animation:pop .18s ease;}
@keyframes pop{from{opacity:0;transform:translateY(5px);}to{opacity:1;transform:none;}}
.msg .who{font-size:10.5px;font-weight:600;letter-spacing:.07em;text-transform:uppercase;color:var(--ink-soft);margin-bottom:3px;}
.msg .bubble{
  padding:10px 13px;border-radius:12px;font-size:15px;line-height:1.55;
  border:1.5px solid transparent;white-space:pre-wrap;word-break:break-word;
}
.msg.user{margin-left:auto;}
.msg.user .bubble{background:var(--user-bg);border-color:#D6CDB6;border-bottom-right-radius:4px;}
.msg.user .who{text-align:right;}
.msg.dana .bubble{background:var(--dana-bg);border-color:#BDD8C8;border-bottom-left-radius:4px;}
.msg.dana .who{color:var(--dana);}
.replay{
  border:none;background:none;color:var(--dana);font-size:12px;font-weight:600;
  cursor:pointer;padding:4px 0 0;font-family:inherit;
}

/* 빨간펜 교정 카드 — 시그니처 */
.correction{
  max-width:92%;margin:0 0 12px 6px;background:var(--pen-red-bg);
  border-left:3px solid var(--pen-red);border-radius:0 10px 10px 0;
  padding:10px 12px;font-size:13.5px;line-height:1.55;
  transform:rotate(-0.4deg);
}
.correction .tag{font-family:'Fraunces',serif;font-weight:700;color:var(--pen-red);font-size:12px;letter-spacing:.04em;margin-bottom:4px;}
.correction .orig{text-decoration:line-through;text-decoration-color:var(--pen-red);text-decoration-thickness:1.5px;color:var(--ink-soft);}
.correction .fixed{color:var(--pen-red);font-weight:600;}
.correction .why{margin-top:4px;color:var(--ink);}

.tip{
  max-width:92%;margin:0 0 12px 6px;background:var(--tip-bg);
  border-left:3px solid var(--tip-edge);border-radius:0 10px 10px 0;
  padding:9px 12px;font-size:13px;line-height:1.5;
}
.tip .tag{font-weight:700;color:var(--tip-edge);font-size:11.5px;margin-bottom:3px;}

.typing{display:inline-block;padding:10px 14px;background:var(--dana-bg);border-radius:12px;border:1.5px solid #BDD8C8;}
.typing span{display:inline-block;width:6px;height:6px;border-radius:50%;background:var(--dana);margin:0 2px;animation:blink 1s infinite;}
.typing span:nth-child(2){animation-delay:.2s;}
.typing span:nth-child(3){animation-delay:.4s;}
@keyframes blink{0%,80%,100%{opacity:.25;}40%{opacity:1;}}

/* ── 입력 영역 ── */
#inputbar{
  flex-shrink:0;background:var(--paper);border-top:2px solid var(--ink);
  padding:10px 12px calc(10px + env(safe-area-inset-bottom));
  display:flex;gap:8px;align-items:flex-end;
}
#inp{
  flex:1;border:1.5px solid var(--ink);border-radius:12px;background:#fff;
  padding:11px 12px;font-size:15px;font-family:inherit;color:var(--ink);
  resize:none;max-height:110px;line-height:1.4;
}
.micbtn,.sendbtn{
  width:46px;height:46px;border-radius:12px;border:1.5px solid var(--ink);
  font-size:19px;cursor:pointer;flex-shrink:0;display:flex;align-items:center;justify-content:center;
  font-family:inherit;
}
.micbtn{background:var(--paper);}
.micbtn.rec{background:var(--pen-red);color:#fff;border-color:var(--pen-red);animation:pulse 1.2s infinite;}
@keyframes pulse{0%,100%{box-shadow:0 0 0 0 rgba(196,68,46,.45);}50%{box-shadow:0 0 0 9px rgba(196,68,46,0);}}
.sendbtn{background:var(--dana);color:#fff;border-color:var(--dana);font-weight:700;}
.sendbtn:disabled{opacity:.4;}

/* 에러 배너 (지속 표시 + 닫기) */
#errbar{
  display:none;background:var(--pen-red);color:#fff;font-size:13px;line-height:1.5;
  padding:10px 40px 10px 14px;position:relative;flex-shrink:0;
}
#errbar b{display:block;}
#errclose{position:absolute;right:8px;top:8px;background:none;border:none;color:#fff;font-size:18px;cursor:pointer;}

/* 상태 pill */
#statusline{
  flex-shrink:0;background:var(--paper);font-size:11.5px;color:var(--ink-soft);
  padding:4px 14px;border-top:1px solid var(--rule);display:none;
}
</style>
</head>
<body>

<header>
  <div>
    <h1>Dana<span style="color:var(--dana)">.</span></h1>
    <div class="sub" id="hdsub">English Tutor</div>
  </div>
  <div class="spacer"></div>
  <button class="iconbtn" id="btnSettings" style="display:none">설정</button>
</header>

<div id="errbar"><button id="errclose">×</button><b id="errtitle"></b><span id="errbody"></span></div>

<!-- ══ 설정 화면 ══ -->
<div id="setup">
  <div class="inner">
    <h2 class="serif">오늘도 한 줄,<br>빨간펜 받으러 왔어요?</h2>
    <p class="lede">말하면 Dana가 듣고, 답하고, 틀린 곳은 빨간펜으로 고쳐줍니다.</p>

    <div class="field">
      <label>Anthropic API 키</label>
      <input type="password" id="apikey" placeholder="sk-ant-...">
      <p class="note">console.anthropic.com → API Keys에서 발급. 이 기기 브라우저에만 저장됩니다(서버 전송 없음).</p>
    </div>

    <div class="field">
      <label>모델</label>
      <div class="chips" id="modelChips">
        <button class="chip on" data-v="claude-haiku-4-5">Haiku 4.5<small>저렴 · 회화 충분</small></button>
        <button class="chip" data-v="claude-sonnet-4-6">Sonnet 4.6<small>더 자연스러움</small></button>
      </div>
    </div>

    <div class="field">
      <label>토픽</label>
      <div class="chips" id="modeChips">
        <button class="chip on" data-v="free">💬 Free Talk</button>
        <button class="chip" data-v="restaurant">🍽️ 식당 영어</button>
        <button class="chip" data-v="trading">📈 트레이딩</button>
        <button class="chip" data-v="travel">✈️ 여행</button>
      </div>
    </div>

    <div class="field">
      <label>레벨</label>
      <div class="chips" id="levelChips">
        <button class="chip" data-v="Beginner">Beginner</button>
        <button class="chip on" data-v="Intermediate">Intermediate</button>
        <button class="chip" data-v="Advanced">Advanced</button>
      </div>
    </div>

    <div class="field">
      <label>Dana 말하기 속도</label>
      <div class="chips" id="rateChips">
        <button class="chip" data-v="0.75">느리게</button>
        <button class="chip on" data-v="0.9">보통</button>
        <button class="chip" data-v="1.05">원어민</button>
      </div>
    </div>

    <div class="field rowflex">
      <button class="chip on" id="hintChip">한국어 설명 켜기</button>
      <button class="chip on" id="ttsChip">음성 자동 재생</button>
    </div>

    <button class="startbtn" id="btnStart">수업 시작</button>
    <p class="note" id="supportNote"></p>
  </div>
</div>

<!-- ══ 채팅 화면 ══ -->
<div id="chat">
  <div id="msgs"></div>
  <div id="statusline"></div>
  <div id="inputbar">
    <button class="micbtn" id="btnMic" title="말하기">🎤</button>
    <textarea id="inp" rows="1" placeholder="영어로 말하거나 입력하세요"></textarea>
    <button class="sendbtn" id="btnSend">➤</button>
  </div>
</div>

<script>
"use strict";
// ─────────────────────────── 상태
const S = {
  apiKey: localStorage.getItem("dana_key") || "",
  model: localStorage.getItem("dana_model") || "claude-haiku-4-5",
  mode: "free",
  level: "Intermediate",
  rate: 0.9,
  hints: true,
  autoTTS: true,
  history: [],       // API용 messages
  busy: false,
};

const MODES = {
  free:       {label:"Free Talk", sys:"casual everyday conversation on any topic the learner brings up"},
  restaurant: {label:"식당 영어", sys:"roleplay as a customer, supplier, or business partner at the learner's restaurant; cover ordering, complaints, reservations, supplier phone calls"},
  trading:    {label:"트레이딩 영어", sys:"discuss algorithmic trading, Expert Advisors, prop firms, MQL5 marketplace, and finance; help the learner describe their trading products and results in professional English"},
  travel:     {label:"여행 영어", sys:"roleplay travel scenarios: airport check-in, immigration, hotel, asking directions, restaurants abroad, booking"},
};

// ─────────────────────────── DOM
const $ = id => document.getElementById(id);
const msgs = $("msgs"), inp = $("inp");

// 칩 그룹 공통 처리
function chipGroup(el, cb){
  el.addEventListener("click", e=>{
    const b = e.target.closest(".chip"); if(!b) return;
    el.querySelectorAll(".chip").forEach(c=>c.classList.remove("on"));
    b.classList.add("on"); cb(b.dataset.v);
  });
}
chipGroup($("modelChips"), v=>S.model=v);
chipGroup($("modeChips"),  v=>S.mode=v);
chipGroup($("levelChips"), v=>S.level=v);
chipGroup($("rateChips"),  v=>S.rate=parseFloat(v));
$("hintChip").onclick = e=>{S.hints=!S.hints; e.target.classList.toggle("on",S.hints);};
$("ttsChip").onclick  = e=>{S.autoTTS=!S.autoTTS; e.target.classList.toggle("on",S.autoTTS);};

if(S.apiKey) $("apikey").value = S.apiKey;
document.querySelectorAll("#modelChips .chip").forEach(c=>{
  c.classList.toggle("on", c.dataset.v===S.model);
});

// 브라우저 지원 체크
const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
(function(){
  const n = $("supportNote");
  const tts = "speechSynthesis" in window;
  if(!SR && !tts) n.textContent = "⚠️ 이 브라우저는 음성 기능을 지원하지 않습니다. Chrome을 권장합니다.";
  else if(!SR) n.textContent = "⚠️ 마이크 음성 인식(STT)이 지원되지 않는 브라우저입니다. Chrome을 권장합니다.";
  else n.textContent = "✓ 이 브라우저에서 음성 대화(듣기+말하기)가 모두 지원됩니다.";
})();

// ─────────────────────────── 에러 배너
function showErr(title, body){
  $("errtitle").textContent = title;
  $("errbody").textContent = body;
  $("errbar").style.display = "block";
}
$("errclose").onclick = ()=> $("errbar").style.display="none";

// ─────────────────────────── TTS
let voices = [];
function loadVoices(){ voices = speechSynthesis.getVoices(); }
if("speechSynthesis" in window){
  loadVoices();
  speechSynthesis.onvoiceschanged = loadVoices;
}
function pickVoice(){
  const en = voices.filter(v=>v.lang.startsWith("en"));
  return en.find(v=>/Google US English/i.test(v.name))
      || en.find(v=>v.lang==="en-US")
      || en[0] || null;
}
let resumeTimer = null;
function speak(text){
  if(!("speechSynthesis" in window)) return;
  speechSynthesis.cancel();
  clearInterval(resumeTimer);
  const u = new SpeechSynthesisUtterance(text);
  u.lang = "en-US";
  u.rate = S.rate;
  const v = pickVoice(); if(v) u.voice = v;
  // Android Chrome 장문 끊김 방지
  resumeTimer = setInterval(()=>{
    if(!speechSynthesis.speaking) clearInterval(resumeTimer);
    else { speechSynthesis.pause(); speechSynthesis.resume(); }
  }, 12000);
  u.onend = ()=> clearInterval(resumeTimer);
  speechSynthesis.speak(u);
}
// 모바일 오디오 언락 (첫 터치)
let unlocked = false;
document.addEventListener("touchstart", ()=>{
  if(unlocked || !("speechSynthesis" in window)) return;
  const u = new SpeechSynthesisUtterance(" ");
  u.volume = 0; speechSynthesis.speak(u);
  unlocked = true;
}, {once:true});

// ─────────────────────────── STT
let rec = null, recording = false;
if(SR){
  rec = new SR();
  rec.lang = "en-US";
  rec.continuous = false;
  rec.interimResults = true;
  rec.onresult = e=>{
    let final = "", interim = "";
    for(const r of e.results){
      if(r.isFinal) final += r[0].transcript;
      else interim += r[0].transcript;
    }
    inp.value = (final + interim).trim();
    autoGrow();
  };
  rec.onend = ()=>{
    recording = false;
    $("btnMic").classList.remove("rec");
    setStatus("");
    if(inp.value.trim()) send();   // 말 끝나면 자동 전송
  };
  rec.onerror = e=>{
    recording = false;
    $("btnMic").classList.remove("rec");
    const map = {
      "not-allowed":["마이크 권한 거부됨","주소창 왼쪽 자물쇠 아이콘 → 사이트 설정 → 마이크 → 허용으로 바꾼 뒤 새로고침하세요."],
      "no-speech":["음성이 감지되지 않았어요","마이크 버튼을 누르고 바로 말해보세요."],
      "audio-capture":["마이크를 찾을 수 없음","다른 앱이 마이크를 사용 중인지 확인하세요."],
      "network":["음성 인식 네트워크 오류","인터넷 연결을 확인하세요. (음성 인식은 구글 서버를 경유합니다)"],
      "service-not-allowed":["음성 인식 서비스 차단됨","브라우저 설정에서 음성 인식이 차단되어 있습니다. Chrome 사용을 권장합니다."],
    };
    const [t,b] = map[e.error] || ["음성 인식 오류: "+e.error,"다시 시도해보세요."];
    if(e.error !== "no-speech") showErr(t,b); else setStatus("🎤 "+t);
  };
}
$("btnMic").onclick = ()=>{
  if(!rec){ showErr("음성 인식 미지원","이 브라우저는 STT를 지원하지 않습니다. Chrome으로 열어주세요."); return; }
  if(recording){ rec.stop(); return; }
  speechSynthesis.cancel();
  inp.value = "";
  try{ rec.abort(); }catch(_){}   // 이전 세션 잔여 상태 강제 초기화
  setTimeout(()=>{
    try{
      rec.start();
      recording = true;
      $("btnMic").classList.add("rec");
      setStatus("🎤 듣고 있어요... 말이 끝나면 자동 전송됩니다");
    }catch(err){
      if(err.name === "InvalidStateError"){
        // 이미 시작된 상태 → 상태만 동기화
        recording = true;
        $("btnMic").classList.add("rec");
        setStatus("🎤 듣고 있어요... 말이 끝나면 자동 전송됩니다");
      } else {
        showErr("마이크 시작 실패", String(err));
      }
    }
  }, 150);
};

function setStatus(t){
  const el = $("statusline");
  el.textContent = t; el.style.display = t ? "block":"none";
}

// ─────────────────────────── 시스템 프롬프트
function buildSystem(){
  return `You are Dana, a friendly professional English conversation tutor for a Korean adult learner (level: ${S.level}).
Conversation context: ${MODES[S.mode].sys}.

ALWAYS respond ONLY with valid JSON. No markdown fences, no preamble, no trailing text:
{
  "correction": null OR {"original":"user's sentence containing the error","corrected":"fixed version","explain":"${S.hints?"짧은 한국어 설명 한 문장":"one short English explanation"}"},
  "reply": "your conversational English reply (2-3 sentences max; end with a follow-up question to keep the conversation going)",
  "tip": null OR "${S.hints?"더 자연스러운 네이티브 표현 + 짧은 한국어 설명":"a more natural alternative expression"}"
}

Rules:
- Include "correction" ONLY for real grammar or word-choice errors. Minor style differences: leave null.
- "tip" only when there is a clearly more natural expression worth teaching. Usually null.
- Match vocabulary difficulty to the learner's level.
- "reply" is plain conversational text (it will be read aloud by TTS), so no emoji, no markdown.`;
}

// ─────────────────────────── 렌더링
function addMsg(role, text){
  const d = document.createElement("div");
  d.className = "msg "+role;
  d.innerHTML = `<div class="who">${role==="dana"?"Dana":"You"}</div><div class="bubble"></div>`;
  d.querySelector(".bubble").textContent = text;
  if(role==="dana"){
    const b = document.createElement("button");
    b.className = "replay"; b.textContent = "▶ 다시 듣기";
    b.onclick = ()=>speak(text);
    d.appendChild(b);
  }
  msgs.appendChild(d); scrollDown();
}
function addCorrection(c){
  const d = document.createElement("div");
  d.className = "correction";
  d.innerHTML = `<div class="tag">✎ 빨간펜</div>
    <span class="orig"></span> → <span class="fixed"></span>
    <div class="why"></div>`;
  d.querySelector(".orig").textContent = c.original;
  d.querySelector(".fixed").textContent = c.corrected;
  d.querySelector(".why").textContent = c.explain || "";
  msgs.appendChild(d); scrollDown();
}
function addTip(t){
  const d = document.createElement("div");
  d.className = "tip";
  d.innerHTML = `<div class="tag">💡 이렇게 말하면 더 자연스러워요</div><div></div>`;
  d.querySelector("div:last-child").textContent = t;
  msgs.appendChild(d); scrollDown();
}
let typingEl = null;
function showTyping(on){
  if(on && !typingEl){
    typingEl = document.createElement("div");
    typingEl.className = "msg dana";
    typingEl.innerHTML = `<div class="who">Dana</div><div class="typing"><span></span><span></span><span></span></div>`;
    msgs.appendChild(typingEl); scrollDown();
  } else if(!on && typingEl){ typingEl.remove(); typingEl = null; }
}
function scrollDown(){ msgs.scrollTop = msgs.scrollHeight; }

// ─────────────────────────── API 호출
async function callDana(){
  const ctrl = new AbortController();
  const to = setTimeout(()=>ctrl.abort(), 60000);
  try{
    const res = await fetch("https://api.anthropic.com/v1/messages",{
      method:"POST",
      signal: ctrl.signal,
      headers:{
        "Content-Type":"application/json",
        "x-api-key": S.apiKey,
        "anthropic-version":"2023-06-01",
        "anthropic-dangerous-direct-browser-access":"true",
      },
      body: JSON.stringify({
        model: S.model,
        max_tokens: 700,
        system: buildSystem(),
        messages: S.history,
      }),
    });
    clearTimeout(to);
    if(!res.ok){
      const body = await res.text().catch(()=> "");
      if(res.status===401) throw new Error("API 키가 올바르지 않습니다. 설정에서 키를 다시 확인하세요.");
      if(res.status===429) throw new Error("요청 한도 초과. 잠시 후 다시 시도하세요.");
      if(res.status===400 && /credit/i.test(body)) throw new Error("크레딧 잔액이 부족합니다. console.anthropic.com에서 충전하세요.");
      throw new Error(`API 오류 (${res.status}): ${body.slice(0,200)}`);
    }
    const data = await res.json();
    const text = (data.content||[]).filter(b=>b.type==="text").map(b=>b.text).join("\n");
    const clean = text.replace(/```json|```/g,"").trim();
    return JSON.parse(clean);
  } finally { clearTimeout(to); }
}

// ─────────────────────────── 전송
async function send(){
  const text = inp.value.trim();
  if(!text || S.busy) return;
  S.busy = true; $("btnSend").disabled = true;
  inp.value = ""; autoGrow();
  addMsg("user", text);
  S.history.push({role:"user", content:text});
  showTyping(true);
  try{
    const r = await callDana();
    showTyping(false);
    if(r.correction && r.correction.original) addCorrection(r.correction);
    addMsg("dana", r.reply || "(no reply)");
    if(r.tip) addTip(r.tip);
    S.history.push({role:"assistant", content: JSON.stringify(r)});
    if(S.autoTTS && r.reply) speak(r.reply);
  }catch(err){
    showTyping(false);
    S.history.pop(); // 실패한 user 턴 롤백
    const isAbort = err.name==="AbortError";
    showErr(isAbort?"응답 시간 초과":"전송 실패", isAbort?"60초 내에 응답이 없었습니다. 다시 시도하세요.":String(err.message||err));
  }finally{
    S.busy = false; $("btnSend").disabled = false;
  }
}
$("btnSend").onclick = send;
inp.addEventListener("keydown", e=>{
  if(e.key==="Enter" && !e.shiftKey){ e.preventDefault(); send(); }
});
function autoGrow(){
  inp.style.height="auto";
  inp.style.height = Math.min(inp.scrollHeight,110)+"px";
}
inp.addEventListener("input", autoGrow);

// ─────────────────────────── 시작 / 설정 전환
$("btnStart").onclick = async ()=>{
  const key = $("apikey").value.trim();
  if(!key){ showErr("API 키 필요","Anthropic API 키를 입력해야 시작할 수 있습니다."); return; }
  S.apiKey = key;
  localStorage.setItem("dana_key", key);
  localStorage.setItem("dana_model", S.model);
  $("errbar").style.display="none";
  $("setup").style.display = "none";
  $("chat").style.display = "flex";
  $("btnSettings").style.display = "inline-block";
  $("hdsub").textContent = `${MODES[S.mode].label} · ${S.level} · ${S.model.includes("haiku")?"Haiku":"Sonnet"}`;

  if(S.history.length===0){
    // Dana가 먼저 인사
    S.history.push({role:"user", content:"(The lesson is starting. Greet me briefly and ask an opening question for our topic. Remember: JSON only.)"});
    showTyping(true);
    try{
      const r = await callDana();
      showTyping(false);
      addMsg("dana", r.reply);
      S.history.push({role:"assistant", content: JSON.stringify(r)});
      if(S.autoTTS) speak(r.reply);
    }catch(err){
      showTyping(false);
      S.history = [];
      showErr("연결 실패", String(err.message||err));
    }
  }
};
$("btnSettings").onclick = ()=>{
  $("chat").style.display = "none";
  $("setup").style.display = "block";
  $("btnSettings").style.display = "none";
  speechSynthesis.cancel();
};
</script>
</body>
</html>
