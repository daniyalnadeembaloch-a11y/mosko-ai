<!DOCTYPE html>


<html lang="en" dir="ltr">


<head>


<meta charset="UTF-8">


<meta name="viewport" content="width=device-width, initial-scale=1.0">


<title>Mosko — AI Assistant</title>


<style>


  :root{


    --bg:#ffffff;


    --bg-2:#f0f4f9;


    --text:#1f1f1f;


    --text-dim:#5f6368;


    --bubble-user:#e8effe;


    --bubble-ai:#f0f4f9;


    --accent1:#4285f4;


    --accent2:#9b72cb;


    --accent3:#d96570;


    --border:#e3e6ea;


    --sidebar-w:260px;


  }


  [data-theme="dark"]{


    --bg:#131314;


    --bg-2:#1e1f20;


    --text:#e3e3e3;


    --text-dim:#9aa0a6;


    --bubble-user:#2b3a55;


    --bubble-ai:#1e1f20;


    --border:#2d2f31;


  }


  *{box-sizing:border-box;}


  html,body{


    margin:0;padding:0;height:100%;


    font-family:"Segoe UI",Roboto,"Noto Nastaliq Urdu",Tahoma,Arial,sans-serif;


    background:var(--bg);


    color:var(--text);


    transition:background .25s ease,color .25s ease;


  }


  #app{


    display:flex;


    height:100vh;


    overflow:hidden;


  }





  /* Sidebar */


  #sidebar{


    width:var(--sidebar-w);


    flex-shrink:0;


    background:var(--bg-2);


    border-right:1px solid var(--border);


    display:flex;


    flex-direction:column;


    padding:16px 12px;


  }


  .logo-row{


    display:flex;align-items:center;gap:10px;


    padding:8px 10px 20px 10px;


  }


  .logo-mark{


    width:32px;height:32px;border-radius:50%;


    background:conic-gradient(from 180deg,var(--accent1),var(--accent2),var(--accent3),var(--accent1));


    flex-shrink:0;


  }


  .logo-text{


    font-size:20px;font-weight:600;


    background:linear-gradient(90deg,var(--accent1),var(--accent2),var(--accent3));


    -webkit-background-clip:text;background-clip:text;color:transparent;


  }


  .new-chat-btn{


    display:flex;align-items:center;gap:8px;


    border:1px solid var(--border);


    background:var(--bg);


    color:var(--text);


    padding:10px 14px;border-radius:20px;


    cursor:pointer;font-size:14px;


    width:fit-content;


    margin-bottom:20px;


    transition:background .15s;


  }


  .new-chat-btn:hover{background:var(--bubble-ai);}


  .history-label{font-size:12px;color:var(--text-dim);padding:6px 12px;}


  .history-item{


    padding:9px 12px;border-radius:14px;font-size:13.5px;


    color:var(--text-dim);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;


    cursor:default;


  }


  .sidebar-footer{


    margin-top:auto;


    display:flex;align-items:center;gap:10px;


    padding:10px 12px;border-radius:20px;cursor:pointer;


    font-size:13.5px;color:var(--text-dim);


  }


  .sidebar-footer:hover{background:var(--bubble-ai);}





  /* Main */


  #main{


    flex:1;


    display:flex;flex-direction:column;


    position:relative;


    min-width:0;


  }


  #topbar{


    display:flex;align-items:center;justify-content:space-between;


    padding:14px 24px;


  }


  #topbar .title{font-size:16px;font-weight:500;color:var(--text-dim);}


  #topbar .actions{display:flex;gap:10px;align-items:center;}


  .icon-btn{


    width:38px;height:38px;border-radius:50%;


    border:none;background:transparent;color:var(--text-dim);


    display:flex;align-items:center;justify-content:center;


    cursor:pointer;font-size:16px;


    transition:background .15s;


  }


  .icon-btn:hover{background:var(--bubble-ai);}





  #chat-scroll{


    flex:1;


    overflow-y:auto;


    padding:10px 0 20px 0;


  }


  #chat-inner{


    max-width:760px;margin:0 auto;padding:0 24px;


  }





  .empty-state{


    display:flex;flex-direction:column;


    align-items:center;justify-content:center;


    height:100%;text-align:center;gap:14px;


    padding-top:12vh;


  }


  .empty-state .greet{


    font-size:34px;font-weight:500;


    background:linear-gradient(90deg,var(--accent1),var(--accent2),var(--accent3));


    -webkit-background-clip:text;background-clip:text;color:transparent;


  }


  .empty-state .sub{color:var(--text-dim);font-size:15px;max-width:420px;line-height:1.7;}





  .msg-row{


    display:flex;gap:14px;margin:22px 0;


    animation:fadeIn .25s ease;


  }


  @keyframes fadeIn{from{opacity:0;transform:translateY(6px);}to{opacity:1;transform:translateY(0);}}


  .msg-row.user{flex-direction:row-reverse;}


  .avatar{


    width:30px;height:30px;border-radius:50%;flex-shrink:0;margin-top:2px;


  }


  .avatar.ai{background:conic-gradient(from 180deg,var(--accent1),var(--accent2),var(--accent3),var(--accent1));}


  .avatar.user{background:var(--text-dim);opacity:.6;}


  .bubble-wrap{max-width:80%;display:flex;flex-direction:column;}


  .msg-row.user .bubble-wrap{align-items:flex-end;}


  .bubble{


    padding:12px 16px;border-radius:18px;


    font-size:15.5px;line-height:2;


    white-space:pre-wrap;word-wrap:break-word;


    direction:rtl;text-align:right;


    font-family:"Noto Nastaliq Urdu","Jameel Noori Nastaleeq",Tahoma,sans-serif;


  }


  .msg-row.ai .bubble{background:var(--bubble-ai);border-top-left-radius:4px;}


  .msg-row.user .bubble{background:var(--bubble-user);border-top-right-radius:4px;}


  .msg-row.ai .bubble.error{background:#3d1f22;color:#f4a3a8;}





  .typing-dots{display:flex;gap:5px;padding:14px 6px;}


  .typing-dots span{


    width:7px;height:7px;border-radius:50%;


    background:var(--accent2);


    animation:bounce 1.2s infinite ease-in-out;


  }


  .typing-dots span:nth-child(2){animation-delay:.15s;}


  .typing-dots span:nth-child(3){animation-delay:.3s;}


  @keyframes bounce{0%,60%,100%{transform:translateY(0);opacity:.5;}30%{transform:translateY(-5px);opacity:1;}}





  #composer-wrap{


    padding:6px 24px 18px 24px;


  }


  #composer{


    max-width:760px;margin:0 auto;


    display:flex;align-items:flex-end;gap:8px;


    background:var(--bg-2);


    border:1px solid var(--border);


    border-radius:28px;


    padding:8px 8px 8px 18px;


  }


  #composer textarea{


    flex:1;border:none;background:transparent;outline:none;resize:none;


    font-size:15.5px;color:var(--text);


    max-height:160px;padding:8px 0;


    font-family:inherit;


    direction:rtl;text-align:right;


  }


  #composer textarea::placeholder{color:var(--text-dim);direction:rtl;}


  #send-btn{


    width:40px;height:40px;border-radius:50%;border:none;flex-shrink:0;


    background:linear-gradient(135deg,var(--accent1),var(--accent2));


    color:#fff;font-size:16px;cursor:pointer;


    display:flex;align-items:center;justify-content:center;


    transition:transform .15s, opacity .15s;


  }


  #send-btn:disabled{opacity:.4;cursor:default;}


  #send-btn:not(:disabled):hover{transform:scale(1.06);}





  .foot-note{


    text-align:center;font-size:11.5px;color:var(--text-dim);


    max-width:760px;margin:8px auto 0 auto;


  }





  /* Disclaimer corner */


  #disclaimer{


    position:fixed;bottom:12px;right:16px;


    font-size:11px;color:var(--text-dim);


    background:var(--bg-2);


    border:1px solid var(--border);


    padding:5px 12px;border-radius:14px;


    z-index:50;


    opacity:.85;


  }





  @media (max-width:760px){


    #sidebar{display:none;}


    #chat-inner,#composer,.foot-note{padding-left:12px;padding-right:12px;}


  }


</style>


</head>


<body>


<div id="app">





  <aside id="sidebar">


    <div class="logo-row">


      <div class="logo-mark"></div>


      <div class="logo-text">Mosko</div>


    </div>


    <button class="new-chat-btn" onclick="newChat()">


      <span>＋</span><span>New chat</span>


    </button>


    <div class="history-label">History</div>


    <div class="history-item" id="history-placeholder">Your conversations will appear here</div>


  </aside>





  <main id="main">


    <div id="topbar">


      <div class="title">Mosko</div>


      <div class="actions">


        <button class="icon-btn" title="Toggle theme" onclick="toggleTheme()">🌓</button>


      </div>


    </div>





    <div id="chat-scroll">


      <div id="chat-inner">


        <div class="empty-state" id="empty-state">


          <div class="logo-mark" style="width:56px;height:56px;"></div>


          <div class="greet">Hi, I’m Mosko</div>


          <div class="sub">Ask me anything, in any language — I’ll always reply to you in Urdu.</div>


        </div>


      </div>


    </div>





    <div id="composer-wrap">


      <div id="composer">


        <textarea id="input" rows="1" placeholder="Ask Mosko something..." onkeydown="handleKey(event)" oninput="autoGrow(this)"></textarea>


        <button id="send-btn" onclick="sendMessage()" title="Send">➤</button>


      </div>


      <div class="foot-note">Mosko can make mistakes —Powered by OpenRouter.</div>


    </div>


  </main>





</div>





<div id="disclaimer">Made by Daniyal Baloch</div>





<script>


  // ---------- API key (hardcoded) ----------


  // Paste your OpenRouter API key between the quotes below.

  const OPENROUTER_API_KEY = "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";





  const THEME_KEY = 'mosko_theme';




  // Using a free model below so it works with zero account balance:


  const MODEL = 'openrouter/free';


  let messages = []; // {role: 'user'|'model', text}





  // ---------- Theme ----------


  function applyTheme(t){


    document.documentElement.setAttribute('data-theme', t);


  }


  (function initTheme(){


    const saved = localStorage.getItem(THEME_KEY) || 'light';


    applyTheme(saved);


  })();


  function toggleTheme(){


    const cur = document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';


    applyTheme(cur);


    localStorage.setItem(THEME_KEY, cur);


  }





  // ---------- Chat UI ----------


  function newChat(){


    messages = [];


    document.getElementById('chat-inner').innerHTML = `


      <div class="empty-state" id="empty-state">


        <div class="logo-mark" style="width:56px;height:56px;"></div>


        <div class="greet">Hi, I’m Mosko</div>


        <div class="sub">Ask me anything, in any language — I’ll always reply to you in Urdu.</div>


      </div>`;


  }





  function autoGrow(el){


    el.style.height = 'auto';


    el.style.height = Math.min(el.scrollHeight, 160) + 'px';


  }





  function handleKey(e){


    if(e.key === 'Enter' && !e.shiftKey){


      e.preventDefault();


      sendMessage();


    }


  }





  function escapeHtml(str){


    const d = document.createElement('div');


    d.textContent = str;


    return d.innerHTML;


  }





  function appendMessage(role, text, isError){


    const empty = document.getElementById('empty-state');


    if(empty) empty.remove();





    const inner = document.getElementById('chat-inner');


    const row = document.createElement('div');


    row.className = 'msg-row ' + (role === 'user' ? 'user' : 'ai');





    const avatar = document.createElement('div');


    avatar.className = 'avatar ' + (role === 'user' ? 'user' : 'ai');





    const wrap = document.createElement('div');


    wrap.className = 'bubble-wrap';


    const bubble = document.createElement('div');


    bubble.className = 'bubble' + (isError ? ' error' : '');


    bubble.innerHTML = escapeHtml(text).replace(/\n/g,'<br>');


    wrap.appendChild(bubble);





    row.appendChild(avatar);


    row.appendChild(wrap);


    inner.appendChild(row);





    document.getElementById('chat-scroll').scrollTop = 999999;


    return bubble;


  }





  function appendTyping(){


    const inner = document.getElementById('chat-inner');


    const row = document.createElement('div');


    row.className = 'msg-row ai';


    row.id = 'typing-row';


    const avatar = document.createElement('div');


    avatar.className = 'avatar ai';


    const wrap = document.createElement('div');


    wrap.className = 'bubble-wrap';


    const bubble = document.createElement('div');


    bubble.className = 'bubble';


    bubble.innerHTML = '<div class="typing-dots"><span></span><span></span><span></span></div>';


    wrap.appendChild(bubble);


    row.appendChild(avatar);


    row.appendChild(wrap);


    inner.appendChild(row);


    document.getElementById('chat-scroll').scrollTop = 999999;


  }


  function removeTyping(){


    const t = document.getElementById('typing-row');


    if(t) t.remove();


  }





  // ---------- Sending ----------


  async function sendMessage(){


    const input = document.getElementById('input');


    const text = input.value.trim();


    if(!text) return;





    const apiKey = OPENROUTER_API_KEY;


    if(!apiKey || apiKey === "PASTE_YOUR_OPENROUTER_API_KEY_HERE"){


      appendMessage('model', 'No API key is set. Open the HTML file and paste your OpenRouter API key into the OPENROUTER_API_KEY constant near the top of the script.', true);


      return;


    }





    input.value = '';


    autoGrow(input);


    document.getElementById('send-btn').disabled = true;





    appendMessage('user', text);


    messages.push({ role: 'user', text: text });





    appendTyping();





    try{


      const reply = await callOpenRouter(apiKey, messages);


      removeTyping();


      appendMessage('model', reply);


      messages.push({ role: 'model', text: reply });


    }catch(err){


      removeTyping();


      appendMessage('model', 'Sorry, something went wrong: ' + err.message, true);


    }finally{


      document.getElementById('send-btn').disabled = false;


    }


  }





  async function callOpenRouter(apiKey, history){


    const systemMessage = {


      role: 'system',


      content:


        'Your name is Mosko, a helpful AI assistant. ' +


        'No matter what language the user asks in (Urdu, English, Roman Urdu, etc.), ' +


        'you must always reply only in fluent, clear Urdu, written in the Urdu script. ' +


        'Answers should be polite, accurate, and helpful. Never reply in English unless the user specifically asks for an English reply.'


    };





    const chatMessages = [


      systemMessage,


      ...history.map(m => ({


        role: m.role === 'user' ? 'user' : 'assistant',


        content: m.text


      }))


    ];





    const url = 'https://openrouter.ai/api/v1/chat/completions';





    const res = await fetch(url, {


      method: 'POST',


      headers: {


        'Content-Type': 'application/json',


        'Authorization': 'Bearer ' + apiKey


      },


      body: JSON.stringify({


        model: MODEL,


        messages: chatMessages,


        temperature: 0.8,


        max_tokens: 1024


      })


    });





    if(!res.ok){


      let msg = 'API request failed (' + res.status + ')';


      try{


        const errJson = await res.json();


        if(errJson && errJson.error && errJson.error.message){


          msg = errJson.error.message;


        }


      }catch(e){}


      throw new Error(msg);


    }





    const data = await res.json();


    const choice = data && data.choices && data.choices[0];


    const text = choice && choice.message && choice.message.content


      ? choice.message.content


      : null;





    if(!text){


      throw new Error('No response was received. Please try again.');


    }


    return text.trim();


  }


  


</script>


</body>


</html>


