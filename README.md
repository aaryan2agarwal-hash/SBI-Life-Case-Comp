<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SBI Life — Promise Right AI Copilot</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            navy: '#0B2545',
            cyanbrand: '#00A9CE',
            magenta: '#D81E5B',
            canvas: '#F6F8FB',
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F6F8FB;
      color: #0B2545;
    }
    /* Custom subtle scrollbars */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    /* Typing indicator animation */
    .typing-dot {
      animation: typingBounce 1.4s infinite ease-in-out both;
    }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
    @keyframes typingBounce {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }
    /* Clean markdown styling inside chat bubbles */
    .chat-md ul {
      list-style-type: disc;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md ol {
      list-style-type: decimal;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md li {
      margin-bottom: 0.25rem;
    }
    .chat-md p {
      margin-bottom: 0.4rem;
    }
    .chat-md p:last-child {
      margin-bottom: 0;
    }
    .chat-md strong {
      font-weight: 600;
      color: #0B2545;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#F6F8FB] text-[#0B2545]">

  <!-- ==================== TOP HEADER BAR ==================== -->
  <header class="sticky top-0 z-30 bg-white border-b border-slate-200/80 shadow-sm">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand Logo Mark -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-[#0B2545] flex items-center justify-center shadow-sm relative overflow-hidden shrink-0">
          <div class="w-4 h-4 rounded-full bg-[#00A9CE]"></div>
          <div class="w-2 h-2 rounded-full bg-[#D81E5B] absolute bottom-1.5 right-1.5"></div>
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <span class="font-extrabold text-base sm:text-lg tracking-tight text-[#0B2545]">SBI Life</span>
            <span class="text-slate-300 font-light">|</span>
            <span class="font-semibold text-sm sm:text-base text-[#00A9CE]">Promise to Protection</span>
          </div>
          <div class="flex items-center gap-2 mt-0.5">
            <span class="inline-flex items-center gap-1 text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#D81E5B]/10 text-[#D81E5B]">
              <span class="w-1.5 h-1.5 rounded-full bg-[#D81E5B]"></span>
              Zero-Spam AI Buying Copilot
            </span>
          </div>
        </div>
      </div>

      <!-- Right Controls: Language Selector & Readiness Meter -->
      <div class="flex items-center gap-3 flex-wrap">
        <!-- Live Application Readiness Meter Pill -->
        <div id="readiness-pill" class="flex items-center gap-2 px-3 py-1.5 rounded-full border border-slate-200 bg-slate-50 text-xs font-semibold transition-all">
          <span id="readiness-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <span class="text-slate-500 hidden sm:inline">Application Readiness:</span>
          <span id="readiness-text" class="text-[#0B2545]">Ready (92%)</span>
        </div>

        <!-- Language Selector -->
        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/80" role="group" aria-label="Language selector">
          <button type="button" data-lang="English" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all bg-white text-[#0B2545] shadow-sm">English</button>
          <button type="button" data-lang="Hinglish" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">Hinglish</button>
          <button type="button" data-lang="Hindi" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">हिन्दी</button>
        </div>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN SPLIT-SCREEN WORKSPACE ==================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

    <!-- ==================== LEFT PANEL (~40% / 5 cols): LIVE PROPOSAL & DOCUMENT CHECK ==================== -->
    <section class="lg:col-span-5 flex flex-col gap-4">

      <!-- Card 1: Jury Demo Cases + Interactive Proposal Form -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#00A9CE]"></span>
              Live Proposal Check
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Test disclosures &amp; financial suitability before you submit.</p>
          </div>
          <span class="text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-[#00A9CE]/10 text-[#00A9CE]">Pillar 1: Promise Right</span>
        </div>

        <!-- Quick Jury Demo Case Buttons -->
        <div class="mb-4">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-2">Quick Jury Demo Cases</div>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" onclick="loadDemoCase('rohit')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 1: Rohit</div>
              <div class="text-[11px] text-slate-500 truncate">Controlled Diabetes</div>
            </button>
            <button type="button" onclick="loadDemoCase('aman')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 2: Aman</div>
              <div class="text-[11px] text-slate-500 truncate">Occasional Smoker</div>
            </button>
            <button type="button" onclick="loadDemoCase('sandeep')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#D81E5B] hover:bg-[#D81E5B]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 3: Sandeep</div>
              <div class="text-[11px] text-slate-500 truncate">₹6L Income, ₹2Cr Cover</div>
            </button>
            <button type="button" onclick="loadDemoCase('genz')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50/50 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Gen Z First Job</div>
              <div class="text-[11px] text-slate-500 truncate">Age 24, ₹8L Income</div>
            </button>
          </div>
        </div>

        <!-- Compact Interactive Online Application Form -->
        <form id="proposal-form" class="space-y-3" onsubmit="event.preventDefault(); auditProposalWithAI();">
          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label for="f-age" class="block text-[11px] font-semibold text-slate-600 mb-1">Age (Yrs)</label>
              <input id="f-age" type="number" min="18" max="65" value="24" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-income" class="block text-[11px] font-semibold text-slate-600 mb-1">Income (₹ Lakhs)</label>
              <input id="f-income" type="number" min="1" max="500" step="0.5" value="8" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-cover" class="block text-[11px] font-semibold text-slate-600 mb-1">Cover (₹ Crores)</label>
              <input id="f-cover" type="number" min="0.25" max="25" step="0.25" value="1" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="f-occupation" class="block text-[11px] font-semibold text-slate-600 mb-1">Occupation</label>
              <select id="f-occupation" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Salaried">Salaried</option>
                <option value="Self-Employed">Self-Employed</option>
              </select>
            </div>
            <div>
              <label for="f-smoking" class="block text-[11px] font-semibold text-slate-600 mb-1">Smoking / Nicotine</label>
              <select id="f-smoking" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Never">Never</option>
                <option value="Occasional/Social">Occasional / Social</option>
                <option value="Regular">Regular</option>
              </select>
            </div>
          </div>

          <div>
            <label for="f-medical" class="block text-[11px] font-semibold text-slate-600 mb-1">Pre-existing Medical Conditions</label>
            <select id="f-medical" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
              <option value="None">None</option>
              <option value="Controlled Diabetes">Controlled Diabetes (on regular medication)</option>
              <option value="Hypertension">Hypertension / High BP</option>
              <option value="Other">Other / Past Surgery</option>
            </select>
          </div>

          <!-- Instant Inline Signal Banner -->
          <div id="inline-signal" class="hidden rounded-xl px-3 py-2 text-xs font-medium border"></div>

          <button type="submit" id="audit-btn" class="w-full py-2.5 px-4 rounded-xl bg-[#0B2545] hover:bg-[#143763] active:scale-[0.99] text-white text-sm font-semibold shadow-sm transition-all flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            Ask AI to Audit My Info
          </button>
        </form>
      </div>

      <!-- Card 2: Instant Document Checker -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#D81E5B]"></span>
              Instant Document Checker
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Upload PAN, Aadhaar, Salary Slip, ITR, Form 16 or Medical Report.</p>
          </div>
          <span class="text-[11px] font-semibold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-600">Multimodal AI</span>
        </div>

        <!-- Upload Dropzone -->
        <label for="doc-upload-input" class="block cursor-pointer rounded-xl border-2 border-dashed border-slate-300 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all p-4 text-center">
          <input id="doc-upload-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
          <div class="w-9 h-9 mx-auto mb-2 rounded-full bg-[#00A9CE]/10 text-[#00A9CE] flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/></svg>
          </div>
          <div class="text-xs font-semibold text-[#0B2545]">Click to upload document image (JPG, PNG, WebP)</div>
          <div class="text-[11px] text-slate-400 mt-0.5">AI checks document type, clarity, and SBI Life underwriting fit</div>
        </label>

        <!-- Quick Sample Document Tests -->
        <div class="mt-3">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-1.5">Or Run an Instant Sample Test</div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="runSampleDocument('blurry_income')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100 transition-all">
              Test: Blurry Income Proof
            </button>
            <button type="button" onclick="runSampleDocument('pan_mismatch')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-rose-50 text-rose-800 border border-rose-200 hover:bg-rose-100 transition-all">
              Test: Name Mismatch on PAN
            </button>
            <button type="button" onclick="runSampleDocument('valid_salary')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200 hover:bg-emerald-100 transition-all">
              Test: Valid Salary Slip
            </button>
          </div>
        </div>

        <!-- Document Preview & Status Card (Hidden until upload/test) -->
        <div id="doc-preview-box" class="hidden mt-3 p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-3">
          <img id="doc-preview-img" src="" alt="Uploaded document preview" class="w-16 h-12 object-cover rounded-lg border border-slate-300 bg-white shrink-0" />
          <div class="min-w-0 flex-1">
            <div id="doc-preview-name" class="text-xs font-bold text-[#0B2545] truncate">Document.png</div>
            <div id="doc-preview-status" class="text-[11px] text-[#00A9CE] font-medium mt-0.5">Verifying with Promise Right AI...</div>
          </div>
        </div>
      </div>

    </section>

    <!-- ==================== RIGHT PANEL (~60% / 7 cols): PROMISE RIGHT AI CHATBOT ==================== -->
    <section class="lg:col-span-7 bg-white rounded-2xl border border-slate-200/90 shadow-sm flex flex-col h-[760px] lg:h-[calc(100vh-108px)] min-h-[580px] overflow-hidden">

      <!-- Chat Panel Header -->
      <div class="px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between bg-gradient-to-r from-[#0B2545] to-[#133863] text-white shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center">
            <svg class="w-5 h-5 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.625 12a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H8.25m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H12m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0h-.375M21 12c0 4.556-4.03 8.25-9 8.25a9.764 9.764 0 01-2.555-.337A5.972 5.972 0 015.41 20.97a5.969 5.969 0 01-.474-.065 4.48 4.48 0 00.978-2.025c.09-.457-.133-.901-.467-1.226C3.93 16.178 3 14.189 3 12c0-4.556 4.03-8.25 9-8.25s9 3.694 9 8.25z"/></svg>
          </div>
          <div>
            <h2 class="text-sm font-bold tracking-tight">Promise Right AI Copilot</h2>
            <div class="flex items-center gap-1.5 text-[11px] text-slate-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              Online • Plain-language guidance • Zero sales pressure
            </div>
          </div>
        </div>
        <button type="button" onclick="resetChat()" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition-all">
          New Chat
        </button>
      </div>

      <!-- Chat Messages Feed -->
      <div id="chat-messages" class="flex-1 overflow-y-auto custom-scroll p-4 sm:p-5 space-y-4 bg-[#F6F8FB]/60">
        <!-- Welcome Message -->
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md">
            <p><strong>Hi! I’m your SBI Life Promise Right Copilot.</strong></p>
            <p>Buying life insurance online shouldn't feel like decoding legal jargon or worrying about hidden traps. Ask me anything—zero spam, zero sales pitch:</p>
            <ul>
              <li><strong>Disclosure doubts:</strong> Controlled diabetes, social smoking, or past surgeries—I’ll explain <em>why we ask</em>.</li>
              <li><strong>Cover &amp; income fit:</strong> Check if your desired sum assured matches financial underwriting norms.</li>
              <li><strong>Instant document check:</strong> Upload your PAN, salary slip, ITR, or medical report to verify clarity &amp; acceptance on the spot.</li>
            </ul>
            <p class="text-xs text-slate-400 mt-1">Tip: Try a <strong>Quick Jury Demo Case</strong> on the left or tap a doubt chip below.</p>
          </div>
        </div>
      </div>

      <!-- Quick-Doubt Chips -->
      <div class="px-4 pt-2.5 pb-2 bg-white border-t border-slate-100 shrink-0">
        <div class="flex items-center gap-1.5 overflow-x-auto custom-scroll pb-1">
          <button type="button" onclick="sendQuickDoubt('I smoke occasionally—can I select Non-Smoker?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            I smoke occasionally—can I select Non-Smoker?
          </button>
          <button type="button" onclick="sendQuickDoubt('Controlled diabetes: must I disclose?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Controlled diabetes: must I disclose?
          </button>
          <button type="button" onclick="sendQuickDoubt('Which income docs are valid for self-employed?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Which income docs are valid for self-employed?
          </button>
          <button type="button" onclick="sendQuickDoubt('₹6L income—can I get ₹2 Cr cover?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            ₹6L income—can I get ₹2 Cr cover?
          </button>
          <button type="button" onclick="sendQuickDoubt('Why buy term if it gives ₹0 return?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Why buy term if it gives ₹0 return?
          </button>
        </div>
      </div>

      <!-- Chat Input Bar -->
      <div class="p-3 sm:px-4 sm:py-3 bg-white border-t border-slate-200/80 shrink-0">
        <form id="chat-form" class="flex items-center gap-2" onsubmit="event.preventDefault(); handleUserChatSubmit();">
          <!-- Attach Document Inside Chat -->
          <label for="chat-file-input" title="Upload document image" class="p-2.5 rounded-xl border border-slate-200 text-slate-500 hover:text-[#00A9CE] hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 cursor-pointer transition-all shrink-0">
            <input id="chat-file-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.375 12.739l-7.693 7.693a4.5 4.5 0 01-6.364-6.364l10.94-10.94A3 3 0 1119.5 7.372L8.552 18.32m.009-.01l-.01.01m5.699-9.941l-7.81 7.81a1.5 1.5 0 002.112 2.13"/></svg>
          </label>

          <input id="chat-input" type="text" autocomplete="off" placeholder="Ask any insurance, disclosure, or document doubt..." class="flex-1 px-4 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />

          <button type="submit" id="chat-send-btn" class="px-4 py-2.5 rounded-xl bg-[#00A9CE] hover:bg-[#0093b5] active:scale-[0.98] text-white text-sm font-semibold shadow-sm transition-all flex items-center gap-1.5 shrink-0">
            <span>Send</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/></svg>
          </button>
        </form>
        <p class="text-[10.5px] text-slate-400 text-center mt-2">
          Illustrative prototype for the <strong>SBI Life — Promise to Protection</strong> Protection Wallet concept. Underwriting &amp; claim decisions are governed by policy terms, materiality, and IRDAI regulations.
        </p>
      </div>

    </section>
  </main>

  <!-- Hidden canvas for generating realistic sample documents for multimodal testing -->
  <canvas id="sample-doc-canvas" width="640" height="400" class="hidden"></canvas>

  <script>
    // =========================================================================
    // STATE & CONFIGURATION
    // =========================================================================
    const apiKey = ""; // Runtime-provided API key
    const GEMINI_MODEL = "gemini-3-flash-preview";
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${apiKey}`;

    let currentLanguage = "English";
    let chatHistory = [];
    let isBusy = false;

    // Build dynamic system prompt based on selected language
    function getSystemInstruction() {
      return `You are SBI Life's "Promise Right" AI Buying Copilot (part of the "Promise to Protection" Protection Wallet ecosystem).
Your role is to clear customer doubts on the spot while buying life insurance online in India—especially for Gen Z and first-time buyers.

LANGUAGE RULE:
Respond strictly in ${currentLanguage}.
- If English: clear, warm, modern Indian English.
- If Hinglish: natural, friendly Hindi written in Roman script mixed with everyday English financial terms (like "term insurance", "premium", "claim").
- If Hindi: clean, simple, respectful Devanagari Hindi (with common terms like Term Insurance / PAN / ITR easy to understand).

CORE BEHAVIOUR & RULES:
1. Tone: Warm, jargon-free, non-judgmental, reassuring, zero sales pressure.
2. "Why We Ask": Whenever discussing medical conditions (like controlled diabetes), smoking/nicotine (including occasional/social smoking), or income, always briefly explain WHY insurers ask this (fair pricing & protecting the family from claim disputes later).
3. Financial Underwriting: Flag clear mismatches gently (e.g., ₹6L annual income vs ₹2 Cr cover exceeds typical 15x–20x income multipliers; advise realistic cover or proper ITR/income proof).
4. Term vs Savings/ULIP: Clarify neutrally why pure term insurance has ₹0 maturity return (it's pure income replacement, like a seatbelt, which keeps premiums affordable).
5. Document Verification: When an image is uploaded, analyze it carefully and report:
   - **Document Type Detected**
   - **Legibility & Clarity Check**
   - **Underwriting Suitability** (Acceptable / Needs Re-upload / Mismatch Flag)
   - **Exact Next Steps**
6. Regulatory Guardrail: NEVER guarantee policy issuance or claim approval. Where relevant, remind the user that underwriting and claim decisions follow policy terms, materiality, and IRDAI regulations.
7. Formatting: Keep answers concise (under ~150–180 words unless auditing a full form), well-structured with short bullet points and bold key phrases.`;
    }

    // =========================================================================
    // LANGUAGE SELECTOR
    // =========================================================================
    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        currentLanguage = btn.getAttribute('data-lang');
        document.querySelectorAll('.lang-btn').forEach(b => {
          b.classList.remove('bg-white', 'text-[#0B2545]', 'shadow-sm');
          b.classList.add('text-slate-600');
        });
        btn.classList.add('bg-white', 'text-[#0B2545]', 'shadow-sm');
        btn.classList.remove('text-slate-600');
      });
    });

    // =========================================================================
    // READINESS METER & LIVE FORM SIGNALS
    // =========================================================================
    const formInputs = ['f-age', 'f-income', 'f-cover', 'f-occupation', 'f-smoking', 'f-medical'];
    formInputs.forEach(id => {
      document.getElementById(id).addEventListener('input', updateReadinessMeter);
      document.getElementById(id).addEventListener('change', updateReadinessMeter);
    });

    function getFormData() {
      return {
        age: parseInt(document.getElementById('f-age').value, 10) || 24,
        incomeLakhs: parseFloat(document.getElementById('f-income').value) || 8,
        coverCrores: parseFloat(document.getElementById('f-cover').value) || 1,
        occupation: document.getElementById('f-occupation').value,
        smoking: document.getElementById('f-smoking').value,
        medical: document.getElementById('f-medical').value,
      };
    }

    function updateReadinessMeter() {
      const d = getFormData();
      const coverLakhs = d.coverCrores * 100;
      const multiple = d.incomeLakhs > 0 ? coverLakhs / d.incomeLakhs : 0;

      let score = 95;
      let flags = [];

      if (multiple > 25) {
        score -= 40;
        flags.push(`Cover (${d.coverCrores} Cr) is ${Math.round(multiple)}x your ₹${d.incomeLakhs}L income—may trigger financial underwriting review.`);
      } else if (multiple > 20) {
        score -= 15;
        flags.push(`Cover is ${Math.round(multiple)}x income—strong income proof (ITR/Form 16) will be needed.`);
      }

      if (d.medical !== 'None') {
        score -= 10;
        flags.push(`Medical disclosure (${d.medical}) noted—keep recent lab reports/prescriptions handy for smooth underwriting.`);
      }

      if (d.smoking === 'Occasional/Social') {
        score -= 10;
        flags.push(`Social/occasional smoking must be disclosed honestly to avoid future claim disputes.`);
      }

      if (d.occupation === 'Self-Employed') {
        score -= 5;
        flags.push(`Self-employed applicants typically need last 2–3 years' ITR with computation of income.`);
      }

      score = Math.max(25, Math.min(98, score));

      const dot = document.getElementById('readiness-dot');
      const text = document.getElementById('readiness-text');
      const pill = document.getElementById('readiness-pill');
      const signal = document.getElementById('inline-signal');

      if (score >= 80) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
        text.textContent = `Strong (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-emerald-200 bg-emerald-50/70 text-xs font-semibold transition-all';
      } else if (score >= 60) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-500';
        text.textContent = `Needs Clarity (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-amber-200 bg-amber-50/70 text-xs font-semibold transition-all';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#D81E5B]';
        text.textContent = `Action Needed (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-rose-200 bg-rose-50/70 text-xs font-semibold transition-all';
      }

      if (flags.length > 0) {
        signal.classList.remove('hidden');
        if (score < 60) {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-rose-50 border-rose-200 text-rose-800';
        } else {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-amber-50 border-amber-200 text-amber-800';
        }
        signal.textContent = flags[0];
      } else {
        signal.classList.add('hidden');
      }
    }

    // Initialize readiness on load
    updateReadinessMeter();

    // =========================================================================
    // JURY DEMO CASES
    // =========================================================================
    function loadDemoCase(caseKey) {
      if (caseKey === 'rohit') {
        document.getElementById('f-age').value = 36;
        document.getElementById('f-income').value = 14;
        document.getElementById('f-cover').value = 1.5;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'Controlled Diabetes';
      } else if (caseKey === 'aman') {
        document.getElementById('f-age').value = 32;
        document.getElementById('f-income').value = 12;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Occasional/Social';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'sandeep') {
        document.getElementById('f-age').value = 38;
        document.getElementById('f-income').value = 6;
        document.getElementById('f-cover').value = 2;
        document.getElementById('f-occupation').value = 'Self-Employed';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'genz') {
        document.getElementById('f-age').value = 24;
        document.getElementById('f-income').value = 8;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      }
      updateReadinessMeter();
    }

    // =========================================================================
    // GEMINI API CALL WITH EXPONENTIAL BACKOFF
    // =========================================================================
    async function callGeminiAPI(partsArray, retries = 3) {
      const contents = [
        ...chatHistory,
        { role: "user", parts: partsArray }
      ];

      const payload = {
        contents,
        systemInstruction: {
          parts: [{ text: getSystemInstruction() }]
        }
      };

      for (let attempt = 0; attempt <= retries; attempt++) {
        try {
          const response = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const replyText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!replyText) throw new Error("Empty model response");

          // Save text-only summary in history to keep payload lightweight
          const userTextForHistory = partsArray.map(p => p.text || "[Uploaded Document Image]").join(" ");
          chatHistory.push({ role: "user", parts: [{ text: userTextForHistory }] });
          chatHistory.push({ role: "model", parts: [{ text: replyText }] });
          if (chatHistory.length > 16) chatHistory = chatHistory.slice(-16);

          return replyText;
        } catch (err) {
          if (attempt === retries) {
            return "I'm having a brief connection hiccup right now. Please try again in a few seconds—your details are safe!";
          }
          const delay = Math.pow(2, attempt) * 1000;
          await new Promise(res => setTimeout(res, delay));
        }
      }
    }

    // =========================================================================
    // CHAT UI HELPERS & MARKDOWN RENDERER
    // =========================================================================
    function escapeHtml(str) {
      return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function renderMarkdown(md) {
      const lines = escapeHtml(md).split('\n');
      let html = '';
      let inUl = false;

      for (let line of lines) {
        const trimmed = line.trim();
        // Bold & italic
        let formatted = trimmed
          .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
          .replace(/\*(.+?)\*/g, '<em>$1</em>');

        if (/^[-*•]\s+/.test(trimmed)) {
          if (!inUl) { html += '<ul>'; inUl = true; }
          html += `<li>${formatted.replace(/^[-*•]\s+/, '')}</li>`;
        } else {
          if (inUl) { html += '</ul>'; inUl = false; }
          if (trimmed.length > 0) {
            html += `<p>${formatted}</p>`;
          }
        }
      }
      if (inUl) html += '</ul>';
      return html;
    }

    function appendMessage(role, text, imageDataUrl = null) {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = role === 'user' ? 'flex items-start justify-end gap-2.5' : 'flex items-start gap-3';

      if (role === 'user') {
        wrapper.innerHTML = `
          <div class="max-w-[85%] bg-[#0B2545] text-white rounded-2xl rounded-tr-sm px-4 py-3 shadow-sm text-sm">
            ${imageDataUrl ? `<img src="${imageDataUrl}" alt="Uploaded document" class="w-48 max-w-full rounded-lg border border-white/20 mb-2 bg-white" />` : ''}
            <div class="whitespace-pre-wrap leading-relaxed">${escapeHtml(text)}</div>
          </div>
        `;
      } else {
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md leading-relaxed">
            ${renderMarkdown(text)}
          </div>
        `;
      }

      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
    }

    function showTypingIndicator() {
      const container = document.getElementById('chat-messages');
      const el = document.createElement('div');
      el.id = 'typing-indicator';
      el.className = 'flex items-start gap-3';
      el.innerHTML = `
        <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
        <div class="bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
        </div>
      `;
      container.appendChild(el);
      container.scrollTop = container.scrollHeight;
    }

    function removeTypingIndicator() {
      const el = document.getElementById('typing-indicator');
      if (el) el.remove();
    }

    function setBusy(state) {
      isBusy = state;
      document.getElementById('chat-send-btn').disabled = state;
      document.getElementById('audit-btn').disabled = state;
    }

    // =========================================================================
    // CHAT ACTIONS
    // =========================================================================
    async function handleUserChatSubmit() {
      if (isBusy) return;
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      await sendTextMessage(text);
    }

    async function sendQuickDoubt(question) {
      if (isBusy) return;
      await sendTextMessage(question);
    }

    async function sendTextMessage(text) {
      setBusy(true);
      appendMessage('user', text);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    async function auditProposalWithAI() {
      if (isBusy) return;
      const d = getFormData();
      const userSummary = `Please audit my online term insurance application details:\n• Age: ${d.age} years\n• Annual Income: ₹${d.incomeLakhs} Lakhs (${d.occupation})\n• Desired Cover: ₹${d.coverCrores} Crores\n• Smoking/Nicotine: ${d.smoking}\n• Pre-existing Conditions: ${d.medical}`;

      const promptForAI = `${userSummary}\n\nCheck for: (1) Financial underwriting fit (income vs cover multiple), (2) Medical or smoking disclosure risks & "why we ask", (3) Exact documents I should keep ready, and (4) Any suitability advice.`;

      setBusy(true);
      appendMessage('user', userSummary);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text: promptForAI }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    function resetChat() {
      chatHistory = [];
      const container = document.getElementById('chat-messages');
      container.innerHTML = '';
      appendMessage('model', '**Fresh session started!** Ask me any doubt about term insurance disclosures, cover sizing, or upload a document to verify it on the spot.');
    }

    // =========================================================================
    // MULTIMODAL DOCUMENT VERIFICATION (UPLOAD + CANVAS SAMPLE GENERATOR)
    // =========================================================================
    function handleDocFileUpload(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      event.target.value = ''; // allow re-uploading same file

      const reader = new FileReader();
      reader.onload = async (e) => {
        const dataUrl = e.target.result;
        const mimeType = file.type || 'image/png';
        const base64Data = dataUrl.split(',')[1];
        await verifyDocumentWithAI(file.name, dataUrl, base64Data, mimeType);
      };
      reader.readAsDataURL(file);
    }

    async function verifyDocumentWithAI(fileName, dataUrl, base64Data, mimeType) {
      if (isBusy) return;
      setBusy(true);

      // Update preview card on left
      const previewBox = document.getElementById('doc-preview-box');
      const previewImg = document.getElementById('doc-preview-img');
      const previewName = document.getElementById('doc-preview-name');
      const previewStatus = document.getElementById('doc-preview-status');

      previewBox.classList.remove('hidden');
      previewImg.src = dataUrl;
      previewName.textContent = fileName;
      previewStatus.textContent = 'Analyzing document with Promise Right AI...';
      previewStatus.className = 'text-[11px] text-[#00A9CE] font-medium mt-0.5';

      const d = getFormData();
      const userDisplay = `Uploaded document for instant check: ${fileName}`;
      const prompt = `The customer is applying for SBI Life term insurance (Occupation: ${d.occupation}, Declared Income: ₹${d.incomeLakhs}L, Desired Cover: ₹${d.coverCrores} Cr) and uploaded this document image (${fileName}).
Please inspect the image and provide a clear, structured verification:
1. **Document Type Detected**
2. **Legibility & Clarity Check** (is it sharp, readable, complete, or blurry/cropped?)
3. **Underwriting Suitability** (Acceptable / Needs Re-upload / Flagged Mismatch)
4. **Exact Next Steps** (what the customer should do right now)`;

      appendMessage('user', userDisplay, dataUrl);
      showTypingIndicator();

      const reply = await callGeminiAPI([
        { text: prompt },
        { inlineData: { mimeType, data: base64Data } }
      ]);

      removeTypingIndicator();
      appendMessage('model', reply);

      // Update left preview status badge
      const lower = reply.toLowerCase();
      if (lower.includes('blur') || lower.includes('re-upload') || lower.includes('mismatch') || lower.includes('not acceptable') || lower.includes('flag')) {
        previewStatus.textContent = 'Action needed — see AI feedback in chat';
        previewStatus.className = 'text-[11px] text-[#D81E5B] font-semibold mt-0.5';
      } else {
        previewStatus.textContent = 'Verified — see AI summary in chat';
        previewStatus.className = 'text-[11px] text-emerald-600 font-semibold mt-0.5';
      }

      setBusy(false);
    }

    // Generates realistic synthetic test documents on an offscreen canvas
    async function runSampleDocument(type) {
      if (isBusy) return;
      const canvas = document.getElementById('sample-doc-canvas');
      const ctx = canvas.getContext('2d');
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      let fileName = 'sample.png';

      if (type === 'blurry_income') {
        fileName = 'Blurry_Income_Proof_Sample.png';
        ctx.fillStyle = '#f8fafc';
        ctx.fillRect(0, 0, 640, 400);
        ctx.filter = 'blur(4.5px)';
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 24px Inter, sans-serif';
        ctx.fillText('PAYSLIP - OCTOBER 2026', 40, 60);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee: Sandeep Sharma   |   ID: EMP-4482', 40, 110);
        ctx.fillText('Basic Salary: Rs. 32,000   |   HRA: Rs. 12,000', 40, 150);
        ctx.fillText('Net Pay: Rs. 48,500', 40, 195);
        ctx.fillText('Employer: Apex Logistics Pvt Ltd', 40, 240);
        ctx.filter = 'none';
        ctx.fillStyle = 'rgba(216,30,91,0.12)';
        ctx.fillRect(0, 320, 640, 80);
      } else if (type === 'pan_mismatch') {
        fileName = 'PAN_Card_Name_Mismatch_Sample.png';
        // PAN-like card styling
        ctx.fillStyle = '#e0f2fe';
        ctx.fillRect(0, 0, 640, 400);
        ctx.fillStyle = '#0369a1';
        ctx.fillRect(0, 0, 640, 75);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('INCOME TAX DEPARTMENT  •  GOVT. OF INDIA', 40, 46);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 18px Inter, sans-serif';
        ctx.fillText('Permanent Account Number (PAN) Card', 40, 120);
        ctx.font = 'bold 26px monospace';
        ctx.fillText('ABCDE1234F', 40, 165);
        ctx.font = '18px Inter, sans-serif';
        ctx.fillText('Name: ROHIT K. VERMA (Mismatch: Proposal says ROHIT SHARMA)', 40, 225);
        ctx.fillText('Father Name: RAJENDRA VERMA', 40, 265);
        ctx.fillText('DOB: 14/08/1990', 40, 305);
      } else {
        fileName = 'Valid_Salary_Slip_Oct2026.png';
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, 640, 400);
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 4;
        ctx.strokeRect(10, 10, 620, 380);
        ctx.fillStyle = '#0B2545';
        ctx.fillRect(10, 10, 620, 65);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('TECHFIN SYSTEMS INDIA PVT. LTD. — PAYSLIP', 32, 50);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 17px Inter, sans-serif';
        ctx.fillText('Pay Period: October 2026   |   Status: Credited', 32, 115);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee Name: Aarav Mehta (Age 24)', 32, 160);
        ctx.fillText('Designation: Software Analyst   |   PAN: AABCM9981K', 32, 195);
        ctx.fillText('Gross Monthly Earnings: ₹68,500   (Annual CTC: ₹8.2 Lakhs)', 32, 240);
        ctx.fillText('Net Take-Home Pay: ₹63,200   |   PF & TDS Deducted', 32, 275);
        ctx.fillStyle = '#059669';
        ctx.font = 'bold 15px Inter, sans-serif';
        ctx.fillText('✓ Digitally Signed & Verified Payroll Document', 32, 335);
      }

      const dataUrl = canvas.toDataURL('image/png');
      const base64Data = dataUrl.split(',')[1];
      await verifyDocumentWithAI(fileName, dataUrl, base64Data, 'image/png');
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SBI Life — Promise Right AI Copilot</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            navy: '#0B2545',
            cyanbrand: '#00A9CE',
            magenta: '#D81E5B',
            canvas: '#F6F8FB',
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F6F8FB;
      color: #0B2545;
    }
    /* Custom subtle scrollbars */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    /* Typing indicator animation */
    .typing-dot {
      animation: typingBounce 1.4s infinite ease-in-out both;
    }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
    @keyframes typingBounce {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }
    /* Clean markdown styling inside chat bubbles */
    .chat-md ul {
      list-style-type: disc;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md ol {
      list-style-type: decimal;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md li {
      margin-bottom: 0.25rem;
    }
    .chat-md p {
      margin-bottom: 0.4rem;
    }
    .chat-md p:last-child {
      margin-bottom: 0;
    }
    .chat-md strong {
      font-weight: 600;
      color: #0B2545;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#F6F8FB] text-[#0B2545]">

  <!-- ==================== TOP HEADER BAR ==================== -->
  <header class="sticky top-0 z-30 bg-white border-b border-slate-200/80 shadow-sm">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand Logo Mark -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-[#0B2545] flex items-center justify-center shadow-sm relative overflow-hidden shrink-0">
          <div class="w-4 h-4 rounded-full bg-[#00A9CE]"></div>
          <div class="w-2 h-2 rounded-full bg-[#D81E5B] absolute bottom-1.5 right-1.5"></div>
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <span class="font-extrabold text-base sm:text-lg tracking-tight text-[#0B2545]">SBI Life</span>
            <span class="text-slate-300 font-light">|</span>
            <span class="font-semibold text-sm sm:text-base text-[#00A9CE]">Promise to Protection</span>
          </div>
          <div class="flex items-center gap-2 mt-0.5">
            <span class="inline-flex items-center gap-1 text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#D81E5B]/10 text-[#D81E5B]">
              <span class="w-1.5 h-1.5 rounded-full bg-[#D81E5B]"></span>
              Zero-Spam AI Buying Copilot
            </span>
          </div>
        </div>
      </div>

      <!-- Right Controls: Language Selector & Readiness Meter -->
      <div class="flex items-center gap-3 flex-wrap">
        <!-- Live Application Readiness Meter Pill -->
        <div id="readiness-pill" class="flex items-center gap-2 px-3 py-1.5 rounded-full border border-slate-200 bg-slate-50 text-xs font-semibold transition-all">
          <span id="readiness-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <span class="text-slate-500 hidden sm:inline">Application Readiness:</span>
          <span id="readiness-text" class="text-[#0B2545]">Ready (92%)</span>
        </div>

        <!-- Language Selector -->
        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/80" role="group" aria-label="Language selector">
          <button type="button" data-lang="English" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all bg-white text-[#0B2545] shadow-sm">English</button>
          <button type="button" data-lang="Hinglish" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">Hinglish</button>
          <button type="button" data-lang="Hindi" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">हिन्दी</button>
        </div>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN SPLIT-SCREEN WORKSPACE ==================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

    <!-- ==================== LEFT PANEL (~40% / 5 cols): LIVE PROPOSAL & DOCUMENT CHECK ==================== -->
    <section class="lg:col-span-5 flex flex-col gap-4">

      <!-- Card 1: Jury Demo Cases + Interactive Proposal Form -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#00A9CE]"></span>
              Live Proposal Check
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Test disclosures &amp; financial suitability before you submit.</p>
          </div>
          <span class="text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-[#00A9CE]/10 text-[#00A9CE]">Pillar 1: Promise Right</span>
        </div>

        <!-- Quick Jury Demo Case Buttons -->
        <div class="mb-4">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-2">Quick Jury Demo Cases</div>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" onclick="loadDemoCase('rohit')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 1: Rohit</div>
              <div class="text-[11px] text-slate-500 truncate">Controlled Diabetes</div>
            </button>
            <button type="button" onclick="loadDemoCase('aman')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 2: Aman</div>
              <div class="text-[11px] text-slate-500 truncate">Occasional Smoker</div>
            </button>
            <button type="button" onclick="loadDemoCase('sandeep')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#D81E5B] hover:bg-[#D81E5B]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 3: Sandeep</div>
              <div class="text-[11px] text-slate-500 truncate">₹6L Income, ₹2Cr Cover</div>
            </button>
            <button type="button" onclick="loadDemoCase('genz')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50/50 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Gen Z First Job</div>
              <div class="text-[11px] text-slate-500 truncate">Age 24, ₹8L Income</div>
            </button>
          </div>
        </div>

        <!-- Compact Interactive Online Application Form -->
        <form id="proposal-form" class="space-y-3" onsubmit="event.preventDefault(); auditProposalWithAI();">
          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label for="f-age" class="block text-[11px] font-semibold text-slate-600 mb-1">Age (Yrs)</label>
              <input id="f-age" type="number" min="18" max="65" value="24" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-income" class="block text-[11px] font-semibold text-slate-600 mb-1">Income (₹ Lakhs)</label>
              <input id="f-income" type="number" min="1" max="500" step="0.5" value="8" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-cover" class="block text-[11px] font-semibold text-slate-600 mb-1">Cover (₹ Crores)</label>
              <input id="f-cover" type="number" min="0.25" max="25" step="0.25" value="1" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="f-occupation" class="block text-[11px] font-semibold text-slate-600 mb-1">Occupation</label>
              <select id="f-occupation" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Salaried">Salaried</option>
                <option value="Self-Employed">Self-Employed</option>
              </select>
            </div>
            <div>
              <label for="f-smoking" class="block text-[11px] font-semibold text-slate-600 mb-1">Smoking / Nicotine</label>
              <select id="f-smoking" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Never">Never</option>
                <option value="Occasional/Social">Occasional / Social</option>
                <option value="Regular">Regular</option>
              </select>
            </div>
          </div>

          <div>
            <label for="f-medical" class="block text-[11px] font-semibold text-slate-600 mb-1">Pre-existing Medical Conditions</label>
            <select id="f-medical" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
              <option value="None">None</option>
              <option value="Controlled Diabetes">Controlled Diabetes (on regular medication)</option>
              <option value="Hypertension">Hypertension / High BP</option>
              <option value="Other">Other / Past Surgery</option>
            </select>
          </div>

          <!-- Instant Inline Signal Banner -->
          <div id="inline-signal" class="hidden rounded-xl px-3 py-2 text-xs font-medium border"></div>

          <button type="submit" id="audit-btn" class="w-full py-2.5 px-4 rounded-xl bg-[#0B2545] hover:bg-[#143763] active:scale-[0.99] text-white text-sm font-semibold shadow-sm transition-all flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            Ask AI to Audit My Info
          </button>
        </form>
      </div>

      <!-- Card 2: Instant Document Checker -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#D81E5B]"></span>
              Instant Document Checker
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Upload PAN, Aadhaar, Salary Slip, ITR, Form 16 or Medical Report.</p>
          </div>
          <span class="text-[11px] font-semibold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-600">Multimodal AI</span>
        </div>

        <!-- Upload Dropzone -->
        <label for="doc-upload-input" class="block cursor-pointer rounded-xl border-2 border-dashed border-slate-300 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all p-4 text-center">
          <input id="doc-upload-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
          <div class="w-9 h-9 mx-auto mb-2 rounded-full bg-[#00A9CE]/10 text-[#00A9CE] flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/></svg>
          </div>
          <div class="text-xs font-semibold text-[#0B2545]">Click to upload document image (JPG, PNG, WebP)</div>
          <div class="text-[11px] text-slate-400 mt-0.5">AI checks document type, clarity, and SBI Life underwriting fit</div>
        </label>

        <!-- Quick Sample Document Tests -->
        <div class="mt-3">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-1.5">Or Run an Instant Sample Test</div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="runSampleDocument('blurry_income')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100 transition-all">
              Test: Blurry Income Proof
            </button>
            <button type="button" onclick="runSampleDocument('pan_mismatch')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-rose-50 text-rose-800 border border-rose-200 hover:bg-rose-100 transition-all">
              Test: Name Mismatch on PAN
            </button>
            <button type="button" onclick="runSampleDocument('valid_salary')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200 hover:bg-emerald-100 transition-all">
              Test: Valid Salary Slip
            </button>
          </div>
        </div>

        <!-- Document Preview & Status Card (Hidden until upload/test) -->
        <div id="doc-preview-box" class="hidden mt-3 p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-3">
          <img id="doc-preview-img" src="" alt="Uploaded document preview" class="w-16 h-12 object-cover rounded-lg border border-slate-300 bg-white shrink-0" />
          <div class="min-w-0 flex-1">
            <div id="doc-preview-name" class="text-xs font-bold text-[#0B2545] truncate">Document.png</div>
            <div id="doc-preview-status" class="text-[11px] text-[#00A9CE] font-medium mt-0.5">Verifying with Promise Right AI...</div>
          </div>
        </div>
      </div>

    </section>

    <!-- ==================== RIGHT PANEL (~60% / 7 cols): PROMISE RIGHT AI CHATBOT ==================== -->
    <section class="lg:col-span-7 bg-white rounded-2xl border border-slate-200/90 shadow-sm flex flex-col h-[760px] lg:h-[calc(100vh-108px)] min-h-[580px] overflow-hidden">

      <!-- Chat Panel Header -->
      <div class="px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between bg-gradient-to-r from-[#0B2545] to-[#133863] text-white shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center">
            <svg class="w-5 h-5 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.625 12a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H8.25m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H12m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0h-.375M21 12c0 4.556-4.03 8.25-9 8.25a9.764 9.764 0 01-2.555-.337A5.972 5.972 0 015.41 20.97a5.969 5.969 0 01-.474-.065 4.48 4.48 0 00.978-2.025c.09-.457-.133-.901-.467-1.226C3.93 16.178 3 14.189 3 12c0-4.556 4.03-8.25 9-8.25s9 3.694 9 8.25z"/></svg>
          </div>
          <div>
            <h2 class="text-sm font-bold tracking-tight">Promise Right AI Copilot</h2>
            <div class="flex items-center gap-1.5 text-[11px] text-slate-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              Online • Plain-language guidance • Zero sales pressure
            </div>
          </div>
        </div>
        <button type="button" onclick="resetChat()" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition-all">
          New Chat
        </button>
      </div>

      <!-- Chat Messages Feed -->
      <div id="chat-messages" class="flex-1 overflow-y-auto custom-scroll p-4 sm:p-5 space-y-4 bg-[#F6F8FB]/60">
        <!-- Welcome Message -->
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md">
            <p><strong>Hi! I’m your SBI Life Promise Right Copilot.</strong></p>
            <p>Buying life insurance online shouldn't feel like decoding legal jargon or worrying about hidden traps. Ask me anything—zero spam, zero sales pitch:</p>
            <ul>
              <li><strong>Disclosure doubts:</strong> Controlled diabetes, social smoking, or past surgeries—I’ll explain <em>why we ask</em>.</li>
              <li><strong>Cover &amp; income fit:</strong> Check if your desired sum assured matches financial underwriting norms.</li>
              <li><strong>Instant document check:</strong> Upload your PAN, salary slip, ITR, or medical report to verify clarity &amp; acceptance on the spot.</li>
            </ul>
            <p class="text-xs text-slate-400 mt-1">Tip: Try a <strong>Quick Jury Demo Case</strong> on the left or tap a doubt chip below.</p>
          </div>
        </div>
      </div>

      <!-- Quick-Doubt Chips -->
      <div class="px-4 pt-2.5 pb-2 bg-white border-t border-slate-100 shrink-0">
        <div class="flex items-center gap-1.5 overflow-x-auto custom-scroll pb-1">
          <button type="button" onclick="sendQuickDoubt('I smoke occasionally—can I select Non-Smoker?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            I smoke occasionally—can I select Non-Smoker?
          </button>
          <button type="button" onclick="sendQuickDoubt('Controlled diabetes: must I disclose?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Controlled diabetes: must I disclose?
          </button>
          <button type="button" onclick="sendQuickDoubt('Which income docs are valid for self-employed?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Which income docs are valid for self-employed?
          </button>
          <button type="button" onclick="sendQuickDoubt('₹6L income—can I get ₹2 Cr cover?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            ₹6L income—can I get ₹2 Cr cover?
          </button>
          <button type="button" onclick="sendQuickDoubt('Why buy term if it gives ₹0 return?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Why buy term if it gives ₹0 return?
          </button>
        </div>
      </div>

      <!-- Chat Input Bar -->
      <div class="p-3 sm:px-4 sm:py-3 bg-white border-t border-slate-200/80 shrink-0">
        <form id="chat-form" class="flex items-center gap-2" onsubmit="event.preventDefault(); handleUserChatSubmit();">
          <!-- Attach Document Inside Chat -->
          <label for="chat-file-input" title="Upload document image" class="p-2.5 rounded-xl border border-slate-200 text-slate-500 hover:text-[#00A9CE] hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 cursor-pointer transition-all shrink-0">
            <input id="chat-file-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.375 12.739l-7.693 7.693a4.5 4.5 0 01-6.364-6.364l10.94-10.94A3 3 0 1119.5 7.372L8.552 18.32m.009-.01l-.01.01m5.699-9.941l-7.81 7.81a1.5 1.5 0 002.112 2.13"/></svg>
          </label>

          <input id="chat-input" type="text" autocomplete="off" placeholder="Ask any insurance, disclosure, or document doubt..." class="flex-1 px-4 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />

          <button type="submit" id="chat-send-btn" class="px-4 py-2.5 rounded-xl bg-[#00A9CE] hover:bg-[#0093b5] active:scale-[0.98] text-white text-sm font-semibold shadow-sm transition-all flex items-center gap-1.5 shrink-0">
            <span>Send</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/></svg>
          </button>
        </form>
        <p class="text-[10.5px] text-slate-400 text-center mt-2">
          Illustrative prototype for the <strong>SBI Life — Promise to Protection</strong> Protection Wallet concept. Underwriting &amp; claim decisions are governed by policy terms, materiality, and IRDAI regulations.
        </p>
      </div>

    </section>
  </main>

  <!-- Hidden canvas for generating realistic sample documents for multimodal testing -->
  <canvas id="sample-doc-canvas" width="640" height="400" class="hidden"></canvas>

  <script>
    // =========================================================================
    // STATE & CONFIGURATION
    // =========================================================================
    const apiKey = ""; // Runtime-provided API key
    const GEMINI_MODEL = "gemini-3-flash-preview";
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${apiKey}`;

    let currentLanguage = "English";
    let chatHistory = [];
    let isBusy = false;

    // Build dynamic system prompt based on selected language
    function getSystemInstruction() {
      return `You are SBI Life's "Promise Right" AI Buying Copilot (part of the "Promise to Protection" Protection Wallet ecosystem).
Your role is to clear customer doubts on the spot while buying life insurance online in India—especially for Gen Z and first-time buyers.

LANGUAGE RULE:
Respond strictly in ${currentLanguage}.
- If English: clear, warm, modern Indian English.
- If Hinglish: natural, friendly Hindi written in Roman script mixed with everyday English financial terms (like "term insurance", "premium", "claim").
- If Hindi: clean, simple, respectful Devanagari Hindi (with common terms like Term Insurance / PAN / ITR easy to understand).

CORE BEHAVIOUR & RULES:
1. Tone: Warm, jargon-free, non-judgmental, reassuring, zero sales pressure.
2. "Why We Ask": Whenever discussing medical conditions (like controlled diabetes), smoking/nicotine (including occasional/social smoking), or income, always briefly explain WHY insurers ask this (fair pricing & protecting the family from claim disputes later).
3. Financial Underwriting: Flag clear mismatches gently (e.g., ₹6L annual income vs ₹2 Cr cover exceeds typical 15x–20x income multipliers; advise realistic cover or proper ITR/income proof).
4. Term vs Savings/ULIP: Clarify neutrally why pure term insurance has ₹0 maturity return (it's pure income replacement, like a seatbelt, which keeps premiums affordable).
5. Document Verification: When an image is uploaded, analyze it carefully and report:
   - **Document Type Detected**
   - **Legibility & Clarity Check**
   - **Underwriting Suitability** (Acceptable / Needs Re-upload / Mismatch Flag)
   - **Exact Next Steps**
6. Regulatory Guardrail: NEVER guarantee policy issuance or claim approval. Where relevant, remind the user that underwriting and claim decisions follow policy terms, materiality, and IRDAI regulations.
7. Formatting: Keep answers concise (under ~150–180 words unless auditing a full form), well-structured with short bullet points and bold key phrases.`;
    }

    // =========================================================================
    // LANGUAGE SELECTOR
    // =========================================================================
    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        currentLanguage = btn.getAttribute('data-lang');
        document.querySelectorAll('.lang-btn').forEach(b => {
          b.classList.remove('bg-white', 'text-[#0B2545]', 'shadow-sm');
          b.classList.add('text-slate-600');
        });
        btn.classList.add('bg-white', 'text-[#0B2545]', 'shadow-sm');
        btn.classList.remove('text-slate-600');
      });
    });

    // =========================================================================
    // READINESS METER & LIVE FORM SIGNALS
    // =========================================================================
    const formInputs = ['f-age', 'f-income', 'f-cover', 'f-occupation', 'f-smoking', 'f-medical'];
    formInputs.forEach(id => {
      document.getElementById(id).addEventListener('input', updateReadinessMeter);
      document.getElementById(id).addEventListener('change', updateReadinessMeter);
    });

    function getFormData() {
      return {
        age: parseInt(document.getElementById('f-age').value, 10) || 24,
        incomeLakhs: parseFloat(document.getElementById('f-income').value) || 8,
        coverCrores: parseFloat(document.getElementById('f-cover').value) || 1,
        occupation: document.getElementById('f-occupation').value,
        smoking: document.getElementById('f-smoking').value,
        medical: document.getElementById('f-medical').value,
      };
    }

    function updateReadinessMeter() {
      const d = getFormData();
      const coverLakhs = d.coverCrores * 100;
      const multiple = d.incomeLakhs > 0 ? coverLakhs / d.incomeLakhs : 0;

      let score = 95;
      let flags = [];

      if (multiple > 25) {
        score -= 40;
        flags.push(`Cover (${d.coverCrores} Cr) is ${Math.round(multiple)}x your ₹${d.incomeLakhs}L income—may trigger financial underwriting review.`);
      } else if (multiple > 20) {
        score -= 15;
        flags.push(`Cover is ${Math.round(multiple)}x income—strong income proof (ITR/Form 16) will be needed.`);
      }

      if (d.medical !== 'None') {
        score -= 10;
        flags.push(`Medical disclosure (${d.medical}) noted—keep recent lab reports/prescriptions handy for smooth underwriting.`);
      }

      if (d.smoking === 'Occasional/Social') {
        score -= 10;
        flags.push(`Social/occasional smoking must be disclosed honestly to avoid future claim disputes.`);
      }

      if (d.occupation === 'Self-Employed') {
        score -= 5;
        flags.push(`Self-employed applicants typically need last 2–3 years' ITR with computation of income.`);
      }

      score = Math.max(25, Math.min(98, score));

      const dot = document.getElementById('readiness-dot');
      const text = document.getElementById('readiness-text');
      const pill = document.getElementById('readiness-pill');
      const signal = document.getElementById('inline-signal');

      if (score >= 80) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
        text.textContent = `Strong (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-emerald-200 bg-emerald-50/70 text-xs font-semibold transition-all';
      } else if (score >= 60) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-500';
        text.textContent = `Needs Clarity (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-amber-200 bg-amber-50/70 text-xs font-semibold transition-all';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#D81E5B]';
        text.textContent = `Action Needed (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-rose-200 bg-rose-50/70 text-xs font-semibold transition-all';
      }

      if (flags.length > 0) {
        signal.classList.remove('hidden');
        if (score < 60) {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-rose-50 border-rose-200 text-rose-800';
        } else {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-amber-50 border-amber-200 text-amber-800';
        }
        signal.textContent = flags[0];
      } else {
        signal.classList.add('hidden');
      }
    }

    // Initialize readiness on load
    updateReadinessMeter();

    // =========================================================================
    // JURY DEMO CASES
    // =========================================================================
    function loadDemoCase(caseKey) {
      if (caseKey === 'rohit') {
        document.getElementById('f-age').value = 36;
        document.getElementById('f-income').value = 14;
        document.getElementById('f-cover').value = 1.5;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'Controlled Diabetes';
      } else if (caseKey === 'aman') {
        document.getElementById('f-age').value = 32;
        document.getElementById('f-income').value = 12;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Occasional/Social';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'sandeep') {
        document.getElementById('f-age').value = 38;
        document.getElementById('f-income').value = 6;
        document.getElementById('f-cover').value = 2;
        document.getElementById('f-occupation').value = 'Self-Employed';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'genz') {
        document.getElementById('f-age').value = 24;
        document.getElementById('f-income').value = 8;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      }
      updateReadinessMeter();
    }

    // =========================================================================
    // GEMINI API CALL WITH EXPONENTIAL BACKOFF
    // =========================================================================
    async function callGeminiAPI(partsArray, retries = 3) {
      const contents = [
        ...chatHistory,
        { role: "user", parts: partsArray }
      ];

      const payload = {
        contents,
        systemInstruction: {
          parts: [{ text: getSystemInstruction() }]
        }
      };

      for (let attempt = 0; attempt <= retries; attempt++) {
        try {
          const response = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const replyText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!replyText) throw new Error("Empty model response");

          // Save text-only summary in history to keep payload lightweight
          const userTextForHistory = partsArray.map(p => p.text || "[Uploaded Document Image]").join(" ");
          chatHistory.push({ role: "user", parts: [{ text: userTextForHistory }] });
          chatHistory.push({ role: "model", parts: [{ text: replyText }] });
          if (chatHistory.length > 16) chatHistory = chatHistory.slice(-16);

          return replyText;
        } catch (err) {
          if (attempt === retries) {
            return "I'm having a brief connection hiccup right now. Please try again in a few seconds—your details are safe!";
          }
          const delay = Math.pow(2, attempt) * 1000;
          await new Promise(res => setTimeout(res, delay));
        }
      }
    }

    // =========================================================================
    // CHAT UI HELPERS & MARKDOWN RENDERER
    // =========================================================================
    function escapeHtml(str) {
      return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function renderMarkdown(md) {
      const lines = escapeHtml(md).split('\n');
      let html = '';
      let inUl = false;

      for (let line of lines) {
        const trimmed = line.trim();
        // Bold & italic
        let formatted = trimmed
          .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
          .replace(/\*(.+?)\*/g, '<em>$1</em>');

        if (/^[-*•]\s+/.test(trimmed)) {
          if (!inUl) { html += '<ul>'; inUl = true; }
          html += `<li>${formatted.replace(/^[-*•]\s+/, '')}</li>`;
        } else {
          if (inUl) { html += '</ul>'; inUl = false; }
          if (trimmed.length > 0) {
            html += `<p>${formatted}</p>`;
          }
        }
      }
      if (inUl) html += '</ul>';
      return html;
    }

    function appendMessage(role, text, imageDataUrl = null) {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = role === 'user' ? 'flex items-start justify-end gap-2.5' : 'flex items-start gap-3';

      if (role === 'user') {
        wrapper.innerHTML = `
          <div class="max-w-[85%] bg-[#0B2545] text-white rounded-2xl rounded-tr-sm px-4 py-3 shadow-sm text-sm">
            ${imageDataUrl ? `<img src="${imageDataUrl}" alt="Uploaded document" class="w-48 max-w-full rounded-lg border border-white/20 mb-2 bg-white" />` : ''}
            <div class="whitespace-pre-wrap leading-relaxed">${escapeHtml(text)}</div>
          </div>
        `;
      } else {
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md leading-relaxed">
            ${renderMarkdown(text)}
          </div>
        `;
      }

      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
    }

    function showTypingIndicator() {
      const container = document.getElementById('chat-messages');
      const el = document.createElement('div');
      el.id = 'typing-indicator';
      el.className = 'flex items-start gap-3';
      el.innerHTML = `
        <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
        <div class="bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
        </div>
      `;
      container.appendChild(el);
      container.scrollTop = container.scrollHeight;
    }

    function removeTypingIndicator() {
      const el = document.getElementById('typing-indicator');
      if (el) el.remove();
    }

    function setBusy(state) {
      isBusy = state;
      document.getElementById('chat-send-btn').disabled = state;
      document.getElementById('audit-btn').disabled = state;
    }

    // =========================================================================
    // CHAT ACTIONS
    // =========================================================================
    async function handleUserChatSubmit() {
      if (isBusy) return;
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      await sendTextMessage(text);
    }

    async function sendQuickDoubt(question) {
      if (isBusy) return;
      await sendTextMessage(question);
    }

    async function sendTextMessage(text) {
      setBusy(true);
      appendMessage('user', text);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    async function auditProposalWithAI() {
      if (isBusy) return;
      const d = getFormData();
      const userSummary = `Please audit my online term insurance application details:\n• Age: ${d.age} years\n• Annual Income: ₹${d.incomeLakhs} Lakhs (${d.occupation})\n• Desired Cover: ₹${d.coverCrores} Crores\n• Smoking/Nicotine: ${d.smoking}\n• Pre-existing Conditions: ${d.medical}`;

      const promptForAI = `${userSummary}\n\nCheck for: (1) Financial underwriting fit (income vs cover multiple), (2) Medical or smoking disclosure risks & "why we ask", (3) Exact documents I should keep ready, and (4) Any suitability advice.`;

      setBusy(true);
      appendMessage('user', userSummary);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text: promptForAI }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    function resetChat() {
      chatHistory = [];
      const container = document.getElementById('chat-messages');
      container.innerHTML = '';
      appendMessage('model', '**Fresh session started!** Ask me any doubt about term insurance disclosures, cover sizing, or upload a document to verify it on the spot.');
    }

    // =========================================================================
    // MULTIMODAL DOCUMENT VERIFICATION (UPLOAD + CANVAS SAMPLE GENERATOR)
    // =========================================================================
    function handleDocFileUpload(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      event.target.value = ''; // allow re-uploading same file

      const reader = new FileReader();
      reader.onload = async (e) => {
        const dataUrl = e.target.result;
        const mimeType = file.type || 'image/png';
        const base64Data = dataUrl.split(',')[1];
        await verifyDocumentWithAI(file.name, dataUrl, base64Data, mimeType);
      };
      reader.readAsDataURL(file);
    }

    async function verifyDocumentWithAI(fileName, dataUrl, base64Data, mimeType) {
      if (isBusy) return;
      setBusy(true);

      // Update preview card on left
      const previewBox = document.getElementById('doc-preview-box');
      const previewImg = document.getElementById('doc-preview-img');
      const previewName = document.getElementById('doc-preview-name');
      const previewStatus = document.getElementById('doc-preview-status');

      previewBox.classList.remove('hidden');
      previewImg.src = dataUrl;
      previewName.textContent = fileName;
      previewStatus.textContent = 'Analyzing document with Promise Right AI...';
      previewStatus.className = 'text-[11px] text-[#00A9CE] font-medium mt-0.5';

      const d = getFormData();
      const userDisplay = `Uploaded document for instant check: ${fileName}`;
      const prompt = `The customer is applying for SBI Life term insurance (Occupation: ${d.occupation}, Declared Income: ₹${d.incomeLakhs}L, Desired Cover: ₹${d.coverCrores} Cr) and uploaded this document image (${fileName}).
Please inspect the image and provide a clear, structured verification:
1. **Document Type Detected**
2. **Legibility & Clarity Check** (is it sharp, readable, complete, or blurry/cropped?)
3. **Underwriting Suitability** (Acceptable / Needs Re-upload / Flagged Mismatch)
4. **Exact Next Steps** (what the customer should do right now)`;

      appendMessage('user', userDisplay, dataUrl);
      showTypingIndicator();

      const reply = await callGeminiAPI([
        { text: prompt },
        { inlineData: { mimeType, data: base64Data } }
      ]);

      removeTypingIndicator();
      appendMessage('model', reply);

      // Update left preview status badge
      const lower = reply.toLowerCase();
      if (lower.includes('blur') || lower.includes('re-upload') || lower.includes('mismatch') || lower.includes('not acceptable') || lower.includes('flag')) {
        previewStatus.textContent = 'Action needed — see AI feedback in chat';
        previewStatus.className = 'text-[11px] text-[#D81E5B] font-semibold mt-0.5';
      } else {
        previewStatus.textContent = 'Verified — see AI summary in chat';
        previewStatus.className = 'text-[11px] text-emerald-600 font-semibold mt-0.5';
      }

      setBusy(false);
    }

    // Generates realistic synthetic test documents on an offscreen canvas
    async function runSampleDocument(type) {
      if (isBusy) return;
      const canvas = document.getElementById('sample-doc-canvas');
      const ctx = canvas.getContext('2d');
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      let fileName = 'sample.png';

      if (type === 'blurry_income') {
        fileName = 'Blurry_Income_Proof_Sample.png';
        ctx.fillStyle = '#f8fafc';
        ctx.fillRect(0, 0, 640, 400);
        ctx.filter = 'blur(4.5px)';
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 24px Inter, sans-serif';
        ctx.fillText('PAYSLIP - OCTOBER 2026', 40, 60);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee: Sandeep Sharma   |   ID: EMP-4482', 40, 110);
        ctx.fillText('Basic Salary: Rs. 32,000   |   HRA: Rs. 12,000', 40, 150);
        ctx.fillText('Net Pay: Rs. 48,500', 40, 195);
        ctx.fillText('Employer: Apex Logistics Pvt Ltd', 40, 240);
        ctx.filter = 'none';
        ctx.fillStyle = 'rgba(216,30,91,0.12)';
        ctx.fillRect(0, 320, 640, 80);
      } else if (type === 'pan_mismatch') {
        fileName = 'PAN_Card_Name_Mismatch_Sample.png';
        // PAN-like card styling
        ctx.fillStyle = '#e0f2fe';
        ctx.fillRect(0, 0, 640, 400);
        ctx.fillStyle = '#0369a1';
        ctx.fillRect(0, 0, 640, 75);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('INCOME TAX DEPARTMENT  •  GOVT. OF INDIA', 40, 46);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 18px Inter, sans-serif';
        ctx.fillText('Permanent Account Number (PAN) Card', 40, 120);
        ctx.font = 'bold 26px monospace';
        ctx.fillText('ABCDE1234F', 40, 165);
        ctx.font = '18px Inter, sans-serif';
        ctx.fillText('Name: ROHIT K. VERMA (Mismatch: Proposal says ROHIT SHARMA)', 40, 225);
        ctx.fillText('Father Name: RAJENDRA VERMA', 40, 265);
        ctx.fillText('DOB: 14/08/1990', 40, 305);
      } else {
        fileName = 'Valid_Salary_Slip_Oct2026.png';
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, 640, 400);
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 4;
        ctx.strokeRect(10, 10, 620, 380);
        ctx.fillStyle = '#0B2545';
        ctx.fillRect(10, 10, 620, 65);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('TECHFIN SYSTEMS INDIA PVT. LTD. — PAYSLIP', 32, 50);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 17px Inter, sans-serif';
        ctx.fillText('Pay Period: October 2026   |   Status: Credited', 32, 115);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee Name: Aarav Mehta (Age 24)', 32, 160);
        ctx.fillText('Designation: Software Analyst   |   PAN: AABCM9981K', 32, 195);
        ctx.fillText('Gross Monthly Earnings: ₹68,500   (Annual CTC: ₹8.2 Lakhs)', 32, 240);
        ctx.fillText('Net Take-Home Pay: ₹63,200   |   PF & TDS Deducted', 32, 275);
        ctx.fillStyle = '#059669';
        ctx.font = 'bold 15px Inter, sans-serif';
        ctx.fillText('✓ Digitally Signed & Verified Payroll Document', 32, 335);
      }

      const dataUrl = canvas.toDataURL('image/png');
      const base64Data = dataUrl.split(',')[1];
      await verifyDocumentWithAI(fileName, dataUrl, base64Data, 'image/png');
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SBI Life — Promise Right AI Copilot</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            navy: '#0B2545',
            cyanbrand: '#00A9CE',
            magenta: '#D81E5B',
            canvas: '#F6F8FB',
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F6F8FB;
      color: #0B2545;
    }
    /* Custom subtle scrollbars */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    /* Typing indicator animation */
    .typing-dot {
      animation: typingBounce 1.4s infinite ease-in-out both;
    }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
    @keyframes typingBounce {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }
    /* Clean markdown styling inside chat bubbles */
    .chat-md ul {
      list-style-type: disc;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md ol {
      list-style-type: decimal;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md li {
      margin-bottom: 0.25rem;
    }
    .chat-md p {
      margin-bottom: 0.4rem;
    }
    .chat-md p:last-child {
      margin-bottom: 0;
    }
    .chat-md strong {
      font-weight: 600;
      color: #0B2545;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#F6F8FB] text-[#0B2545]">

  <!-- ==================== TOP HEADER BAR ==================== -->
  <header class="sticky top-0 z-30 bg-white border-b border-slate-200/80 shadow-sm">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand Logo Mark -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-[#0B2545] flex items-center justify-center shadow-sm relative overflow-hidden shrink-0">
          <div class="w-4 h-4 rounded-full bg-[#00A9CE]"></div>
          <div class="w-2 h-2 rounded-full bg-[#D81E5B] absolute bottom-1.5 right-1.5"></div>
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <span class="font-extrabold text-base sm:text-lg tracking-tight text-[#0B2545]">SBI Life</span>
            <span class="text-slate-300 font-light">|</span>
            <span class="font-semibold text-sm sm:text-base text-[#00A9CE]">Promise to Protection</span>
          </div>
          <div class="flex items-center gap-2 mt-0.5">
            <span class="inline-flex items-center gap-1 text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#D81E5B]/10 text-[#D81E5B]">
              <span class="w-1.5 h-1.5 rounded-full bg-[#D81E5B]"></span>
              Zero-Spam AI Buying Copilot
            </span>
          </div>
        </div>
      </div>

      <!-- Right Controls: Language Selector & Readiness Meter -->
      <div class="flex items-center gap-3 flex-wrap">
        <!-- Live Application Readiness Meter Pill -->
        <div id="readiness-pill" class="flex items-center gap-2 px-3 py-1.5 rounded-full border border-slate-200 bg-slate-50 text-xs font-semibold transition-all">
          <span id="readiness-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <span class="text-slate-500 hidden sm:inline">Application Readiness:</span>
          <span id="readiness-text" class="text-[#0B2545]">Ready (92%)</span>
        </div>

        <!-- Language Selector -->
        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/80" role="group" aria-label="Language selector">
          <button type="button" data-lang="English" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all bg-white text-[#0B2545] shadow-sm">English</button>
          <button type="button" data-lang="Hinglish" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">Hinglish</button>
          <button type="button" data-lang="Hindi" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">हिन्दी</button>
        </div>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN SPLIT-SCREEN WORKSPACE ==================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

    <!-- ==================== LEFT PANEL (~40% / 5 cols): LIVE PROPOSAL & DOCUMENT CHECK ==================== -->
    <section class="lg:col-span-5 flex flex-col gap-4">

      <!-- Card 1: Jury Demo Cases + Interactive Proposal Form -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#00A9CE]"></span>
              Live Proposal Check
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Test disclosures &amp; financial suitability before you submit.</p>
          </div>
          <span class="text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-[#00A9CE]/10 text-[#00A9CE]">Pillar 1: Promise Right</span>
        </div>

        <!-- Quick Jury Demo Case Buttons -->
        <div class="mb-4">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-2">Quick Jury Demo Cases</div>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" onclick="loadDemoCase('rohit')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 1: Rohit</div>
              <div class="text-[11px] text-slate-500 truncate">Controlled Diabetes</div>
            </button>
            <button type="button" onclick="loadDemoCase('aman')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 2: Aman</div>
              <div class="text-[11px] text-slate-500 truncate">Occasional Smoker</div>
            </button>
            <button type="button" onclick="loadDemoCase('sandeep')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#D81E5B] hover:bg-[#D81E5B]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 3: Sandeep</div>
              <div class="text-[11px] text-slate-500 truncate">₹6L Income, ₹2Cr Cover</div>
            </button>
            <button type="button" onclick="loadDemoCase('genz')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50/50 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Gen Z First Job</div>
              <div class="text-[11px] text-slate-500 truncate">Age 24, ₹8L Income</div>
            </button>
          </div>
        </div>

        <!-- Compact Interactive Online Application Form -->
        <form id="proposal-form" class="space-y-3" onsubmit="event.preventDefault(); auditProposalWithAI();">
          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label for="f-age" class="block text-[11px] font-semibold text-slate-600 mb-1">Age (Yrs)</label>
              <input id="f-age" type="number" min="18" max="65" value="24" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-income" class="block text-[11px] font-semibold text-slate-600 mb-1">Income (₹ Lakhs)</label>
              <input id="f-income" type="number" min="1" max="500" step="0.5" value="8" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-cover" class="block text-[11px] font-semibold text-slate-600 mb-1">Cover (₹ Crores)</label>
              <input id="f-cover" type="number" min="0.25" max="25" step="0.25" value="1" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="f-occupation" class="block text-[11px] font-semibold text-slate-600 mb-1">Occupation</label>
              <select id="f-occupation" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Salaried">Salaried</option>
                <option value="Self-Employed">Self-Employed</option>
              </select>
            </div>
            <div>
              <label for="f-smoking" class="block text-[11px] font-semibold text-slate-600 mb-1">Smoking / Nicotine</label>
              <select id="f-smoking" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Never">Never</option>
                <option value="Occasional/Social">Occasional / Social</option>
                <option value="Regular">Regular</option>
              </select>
            </div>
          </div>

          <div>
            <label for="f-medical" class="block text-[11px] font-semibold text-slate-600 mb-1">Pre-existing Medical Conditions</label>
            <select id="f-medical" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
              <option value="None">None</option>
              <option value="Controlled Diabetes">Controlled Diabetes (on regular medication)</option>
              <option value="Hypertension">Hypertension / High BP</option>
              <option value="Other">Other / Past Surgery</option>
            </select>
          </div>

          <!-- Instant Inline Signal Banner -->
          <div id="inline-signal" class="hidden rounded-xl px-3 py-2 text-xs font-medium border"></div>

          <button type="submit" id="audit-btn" class="w-full py-2.5 px-4 rounded-xl bg-[#0B2545] hover:bg-[#143763] active:scale-[0.99] text-white text-sm font-semibold shadow-sm transition-all flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            Ask AI to Audit My Info
          </button>
        </form>
      </div>

      <!-- Card 2: Instant Document Checker -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#D81E5B]"></span>
              Instant Document Checker
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Upload PAN, Aadhaar, Salary Slip, ITR, Form 16 or Medical Report.</p>
          </div>
          <span class="text-[11px] font-semibold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-600">Multimodal AI</span>
        </div>

        <!-- Upload Dropzone -->
        <label for="doc-upload-input" class="block cursor-pointer rounded-xl border-2 border-dashed border-slate-300 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all p-4 text-center">
          <input id="doc-upload-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
          <div class="w-9 h-9 mx-auto mb-2 rounded-full bg-[#00A9CE]/10 text-[#00A9CE] flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/></svg>
          </div>
          <div class="text-xs font-semibold text-[#0B2545]">Click to upload document image (JPG, PNG, WebP)</div>
          <div class="text-[11px] text-slate-400 mt-0.5">AI checks document type, clarity, and SBI Life underwriting fit</div>
        </label>

        <!-- Quick Sample Document Tests -->
        <div class="mt-3">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-1.5">Or Run an Instant Sample Test</div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="runSampleDocument('blurry_income')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100 transition-all">
              Test: Blurry Income Proof
            </button>
            <button type="button" onclick="runSampleDocument('pan_mismatch')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-rose-50 text-rose-800 border border-rose-200 hover:bg-rose-100 transition-all">
              Test: Name Mismatch on PAN
            </button>
            <button type="button" onclick="runSampleDocument('valid_salary')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200 hover:bg-emerald-100 transition-all">
              Test: Valid Salary Slip
            </button>
          </div>
        </div>

        <!-- Document Preview & Status Card (Hidden until upload/test) -->
        <div id="doc-preview-box" class="hidden mt-3 p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-3">
          <img id="doc-preview-img" src="" alt="Uploaded document preview" class="w-16 h-12 object-cover rounded-lg border border-slate-300 bg-white shrink-0" />
          <div class="min-w-0 flex-1">
            <div id="doc-preview-name" class="text-xs font-bold text-[#0B2545] truncate">Document.png</div>
            <div id="doc-preview-status" class="text-[11px] text-[#00A9CE] font-medium mt-0.5">Verifying with Promise Right AI...</div>
          </div>
        </div>
      </div>

    </section>

    <!-- ==================== RIGHT PANEL (~60% / 7 cols): PROMISE RIGHT AI CHATBOT ==================== -->
    <section class="lg:col-span-7 bg-white rounded-2xl border border-slate-200/90 shadow-sm flex flex-col h-[760px] lg:h-[calc(100vh-108px)] min-h-[580px] overflow-hidden">

      <!-- Chat Panel Header -->
      <div class="px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between bg-gradient-to-r from-[#0B2545] to-[#133863] text-white shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center">
            <svg class="w-5 h-5 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.625 12a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H8.25m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H12m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0h-.375M21 12c0 4.556-4.03 8.25-9 8.25a9.764 9.764 0 01-2.555-.337A5.972 5.972 0 015.41 20.97a5.969 5.969 0 01-.474-.065 4.48 4.48 0 00.978-2.025c.09-.457-.133-.901-.467-1.226C3.93 16.178 3 14.189 3 12c0-4.556 4.03-8.25 9-8.25s9 3.694 9 8.25z"/></svg>
          </div>
          <div>
            <h2 class="text-sm font-bold tracking-tight">Promise Right AI Copilot</h2>
            <div class="flex items-center gap-1.5 text-[11px] text-slate-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              Online • Plain-language guidance • Zero sales pressure
            </div>
          </div>
        </div>
        <button type="button" onclick="resetChat()" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition-all">
          New Chat
        </button>
      </div>

      <!-- Chat Messages Feed -->
      <div id="chat-messages" class="flex-1 overflow-y-auto custom-scroll p-4 sm:p-5 space-y-4 bg-[#F6F8FB]/60">
        <!-- Welcome Message -->
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md">
            <p><strong>Hi! I’m your SBI Life Promise Right Copilot.</strong></p>
            <p>Buying life insurance online shouldn't feel like decoding legal jargon or worrying about hidden traps. Ask me anything—zero spam, zero sales pitch:</p>
            <ul>
              <li><strong>Disclosure doubts:</strong> Controlled diabetes, social smoking, or past surgeries—I’ll explain <em>why we ask</em>.</li>
              <li><strong>Cover &amp; income fit:</strong> Check if your desired sum assured matches financial underwriting norms.</li>
              <li><strong>Instant document check:</strong> Upload your PAN, salary slip, ITR, or medical report to verify clarity &amp; acceptance on the spot.</li>
            </ul>
            <p class="text-xs text-slate-400 mt-1">Tip: Try a <strong>Quick Jury Demo Case</strong> on the left or tap a doubt chip below.</p>
          </div>
        </div>
      </div>

      <!-- Quick-Doubt Chips -->
      <div class="px-4 pt-2.5 pb-2 bg-white border-t border-slate-100 shrink-0">
        <div class="flex items-center gap-1.5 overflow-x-auto custom-scroll pb-1">
          <button type="button" onclick="sendQuickDoubt('I smoke occasionally—can I select Non-Smoker?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            I smoke occasionally—can I select Non-Smoker?
          </button>
          <button type="button" onclick="sendQuickDoubt('Controlled diabetes: must I disclose?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Controlled diabetes: must I disclose?
          </button>
          <button type="button" onclick="sendQuickDoubt('Which income docs are valid for self-employed?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Which income docs are valid for self-employed?
          </button>
          <button type="button" onclick="sendQuickDoubt('₹6L income—can I get ₹2 Cr cover?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            ₹6L income—can I get ₹2 Cr cover?
          </button>
          <button type="button" onclick="sendQuickDoubt('Why buy term if it gives ₹0 return?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Why buy term if it gives ₹0 return?
          </button>
        </div>
      </div>

      <!-- Chat Input Bar -->
      <div class="p-3 sm:px-4 sm:py-3 bg-white border-t border-slate-200/80 shrink-0">
        <form id="chat-form" class="flex items-center gap-2" onsubmit="event.preventDefault(); handleUserChatSubmit();">
          <!-- Attach Document Inside Chat -->
          <label for="chat-file-input" title="Upload document image" class="p-2.5 rounded-xl border border-slate-200 text-slate-500 hover:text-[#00A9CE] hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 cursor-pointer transition-all shrink-0">
            <input id="chat-file-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.375 12.739l-7.693 7.693a4.5 4.5 0 01-6.364-6.364l10.94-10.94A3 3 0 1119.5 7.372L8.552 18.32m.009-.01l-.01.01m5.699-9.941l-7.81 7.81a1.5 1.5 0 002.112 2.13"/></svg>
          </label>

          <input id="chat-input" type="text" autocomplete="off" placeholder="Ask any insurance, disclosure, or document doubt..." class="flex-1 px-4 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />

          <button type="submit" id="chat-send-btn" class="px-4 py-2.5 rounded-xl bg-[#00A9CE] hover:bg-[#0093b5] active:scale-[0.98] text-white text-sm font-semibold shadow-sm transition-all flex items-center gap-1.5 shrink-0">
            <span>Send</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/></svg>
          </button>
        </form>
        <p class="text-[10.5px] text-slate-400 text-center mt-2">
          Illustrative prototype for the <strong>SBI Life — Promise to Protection</strong> Protection Wallet concept. Underwriting &amp; claim decisions are governed by policy terms, materiality, and IRDAI regulations.
        </p>
      </div>

    </section>
  </main>

  <!-- Hidden canvas for generating realistic sample documents for multimodal testing -->
  <canvas id="sample-doc-canvas" width="640" height="400" class="hidden"></canvas>

  <script>
    // =========================================================================
    // STATE & CONFIGURATION
    // =========================================================================
    const apiKey = ""; // Runtime-provided API key
    const GEMINI_MODEL = "gemini-3-flash-preview";
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${apiKey}`;

    let currentLanguage = "English";
    let chatHistory = [];
    let isBusy = false;

    // Build dynamic system prompt based on selected language
    function getSystemInstruction() {
      return `You are SBI Life's "Promise Right" AI Buying Copilot (part of the "Promise to Protection" Protection Wallet ecosystem).
Your role is to clear customer doubts on the spot while buying life insurance online in India—especially for Gen Z and first-time buyers.

LANGUAGE RULE:
Respond strictly in ${currentLanguage}.
- If English: clear, warm, modern Indian English.
- If Hinglish: natural, friendly Hindi written in Roman script mixed with everyday English financial terms (like "term insurance", "premium", "claim").
- If Hindi: clean, simple, respectful Devanagari Hindi (with common terms like Term Insurance / PAN / ITR easy to understand).

CORE BEHAVIOUR & RULES:
1. Tone: Warm, jargon-free, non-judgmental, reassuring, zero sales pressure.
2. "Why We Ask": Whenever discussing medical conditions (like controlled diabetes), smoking/nicotine (including occasional/social smoking), or income, always briefly explain WHY insurers ask this (fair pricing & protecting the family from claim disputes later).
3. Financial Underwriting: Flag clear mismatches gently (e.g., ₹6L annual income vs ₹2 Cr cover exceeds typical 15x–20x income multipliers; advise realistic cover or proper ITR/income proof).
4. Term vs Savings/ULIP: Clarify neutrally why pure term insurance has ₹0 maturity return (it's pure income replacement, like a seatbelt, which keeps premiums affordable).
5. Document Verification: When an image is uploaded, analyze it carefully and report:
   - **Document Type Detected**
   - **Legibility & Clarity Check**
   - **Underwriting Suitability** (Acceptable / Needs Re-upload / Mismatch Flag)
   - **Exact Next Steps**
6. Regulatory Guardrail: NEVER guarantee policy issuance or claim approval. Where relevant, remind the user that underwriting and claim decisions follow policy terms, materiality, and IRDAI regulations.
7. Formatting: Keep answers concise (under ~150–180 words unless auditing a full form), well-structured with short bullet points and bold key phrases.`;
    }

    // =========================================================================
    // LANGUAGE SELECTOR
    // =========================================================================
    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        currentLanguage = btn.getAttribute('data-lang');
        document.querySelectorAll('.lang-btn').forEach(b => {
          b.classList.remove('bg-white', 'text-[#0B2545]', 'shadow-sm');
          b.classList.add('text-slate-600');
        });
        btn.classList.add('bg-white', 'text-[#0B2545]', 'shadow-sm');
        btn.classList.remove('text-slate-600');
      });
    });

    // =========================================================================
    // READINESS METER & LIVE FORM SIGNALS
    // =========================================================================
    const formInputs = ['f-age', 'f-income', 'f-cover', 'f-occupation', 'f-smoking', 'f-medical'];
    formInputs.forEach(id => {
      document.getElementById(id).addEventListener('input', updateReadinessMeter);
      document.getElementById(id).addEventListener('change', updateReadinessMeter);
    });

    function getFormData() {
      return {
        age: parseInt(document.getElementById('f-age').value, 10) || 24,
        incomeLakhs: parseFloat(document.getElementById('f-income').value) || 8,
        coverCrores: parseFloat(document.getElementById('f-cover').value) || 1,
        occupation: document.getElementById('f-occupation').value,
        smoking: document.getElementById('f-smoking').value,
        medical: document.getElementById('f-medical').value,
      };
    }

    function updateReadinessMeter() {
      const d = getFormData();
      const coverLakhs = d.coverCrores * 100;
      const multiple = d.incomeLakhs > 0 ? coverLakhs / d.incomeLakhs : 0;

      let score = 95;
      let flags = [];

      if (multiple > 25) {
        score -= 40;
        flags.push(`Cover (${d.coverCrores} Cr) is ${Math.round(multiple)}x your ₹${d.incomeLakhs}L income—may trigger financial underwriting review.`);
      } else if (multiple > 20) {
        score -= 15;
        flags.push(`Cover is ${Math.round(multiple)}x income—strong income proof (ITR/Form 16) will be needed.`);
      }

      if (d.medical !== 'None') {
        score -= 10;
        flags.push(`Medical disclosure (${d.medical}) noted—keep recent lab reports/prescriptions handy for smooth underwriting.`);
      }

      if (d.smoking === 'Occasional/Social') {
        score -= 10;
        flags.push(`Social/occasional smoking must be disclosed honestly to avoid future claim disputes.`);
      }

      if (d.occupation === 'Self-Employed') {
        score -= 5;
        flags.push(`Self-employed applicants typically need last 2–3 years' ITR with computation of income.`);
      }

      score = Math.max(25, Math.min(98, score));

      const dot = document.getElementById('readiness-dot');
      const text = document.getElementById('readiness-text');
      const pill = document.getElementById('readiness-pill');
      const signal = document.getElementById('inline-signal');

      if (score >= 80) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
        text.textContent = `Strong (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-emerald-200 bg-emerald-50/70 text-xs font-semibold transition-all';
      } else if (score >= 60) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-500';
        text.textContent = `Needs Clarity (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-amber-200 bg-amber-50/70 text-xs font-semibold transition-all';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#D81E5B]';
        text.textContent = `Action Needed (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-rose-200 bg-rose-50/70 text-xs font-semibold transition-all';
      }

      if (flags.length > 0) {
        signal.classList.remove('hidden');
        if (score < 60) {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-rose-50 border-rose-200 text-rose-800';
        } else {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-amber-50 border-amber-200 text-amber-800';
        }
        signal.textContent = flags[0];
      } else {
        signal.classList.add('hidden');
      }
    }

    // Initialize readiness on load
    updateReadinessMeter();

    // =========================================================================
    // JURY DEMO CASES
    // =========================================================================
    function loadDemoCase(caseKey) {
      if (caseKey === 'rohit') {
        document.getElementById('f-age').value = 36;
        document.getElementById('f-income').value = 14;
        document.getElementById('f-cover').value = 1.5;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'Controlled Diabetes';
      } else if (caseKey === 'aman') {
        document.getElementById('f-age').value = 32;
        document.getElementById('f-income').value = 12;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Occasional/Social';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'sandeep') {
        document.getElementById('f-age').value = 38;
        document.getElementById('f-income').value = 6;
        document.getElementById('f-cover').value = 2;
        document.getElementById('f-occupation').value = 'Self-Employed';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'genz') {
        document.getElementById('f-age').value = 24;
        document.getElementById('f-income').value = 8;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      }
      updateReadinessMeter();
    }

    // =========================================================================
    // GEMINI API CALL WITH EXPONENTIAL BACKOFF
    // =========================================================================
    async function callGeminiAPI(partsArray, retries = 3) {
      const contents = [
        ...chatHistory,
        { role: "user", parts: partsArray }
      ];

      const payload = {
        contents,
        systemInstruction: {
          parts: [{ text: getSystemInstruction() }]
        }
      };

      for (let attempt = 0; attempt <= retries; attempt++) {
        try {
          const response = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const replyText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!replyText) throw new Error("Empty model response");

          // Save text-only summary in history to keep payload lightweight
          const userTextForHistory = partsArray.map(p => p.text || "[Uploaded Document Image]").join(" ");
          chatHistory.push({ role: "user", parts: [{ text: userTextForHistory }] });
          chatHistory.push({ role: "model", parts: [{ text: replyText }] });
          if (chatHistory.length > 16) chatHistory = chatHistory.slice(-16);

          return replyText;
        } catch (err) {
          if (attempt === retries) {
            return "I'm having a brief connection hiccup right now. Please try again in a few seconds—your details are safe!";
          }
          const delay = Math.pow(2, attempt) * 1000;
          await new Promise(res => setTimeout(res, delay));
        }
      }
    }

    // =========================================================================
    // CHAT UI HELPERS & MARKDOWN RENDERER
    // =========================================================================
    function escapeHtml(str) {
      return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function renderMarkdown(md) {
      const lines = escapeHtml(md).split('\n');
      let html = '';
      let inUl = false;

      for (let line of lines) {
        const trimmed = line.trim();
        // Bold & italic
        let formatted = trimmed
          .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
          .replace(/\*(.+?)\*/g, '<em>$1</em>');

        if (/^[-*•]\s+/.test(trimmed)) {
          if (!inUl) { html += '<ul>'; inUl = true; }
          html += `<li>${formatted.replace(/^[-*•]\s+/, '')}</li>`;
        } else {
          if (inUl) { html += '</ul>'; inUl = false; }
          if (trimmed.length > 0) {
            html += `<p>${formatted}</p>`;
          }
        }
      }
      if (inUl) html += '</ul>';
      return html;
    }

    function appendMessage(role, text, imageDataUrl = null) {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = role === 'user' ? 'flex items-start justify-end gap-2.5' : 'flex items-start gap-3';

      if (role === 'user') {
        wrapper.innerHTML = `
          <div class="max-w-[85%] bg-[#0B2545] text-white rounded-2xl rounded-tr-sm px-4 py-3 shadow-sm text-sm">
            ${imageDataUrl ? `<img src="${imageDataUrl}" alt="Uploaded document" class="w-48 max-w-full rounded-lg border border-white/20 mb-2 bg-white" />` : ''}
            <div class="whitespace-pre-wrap leading-relaxed">${escapeHtml(text)}</div>
          </div>
        `;
      } else {
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md leading-relaxed">
            ${renderMarkdown(text)}
          </div>
        `;
      }

      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
    }

    function showTypingIndicator() {
      const container = document.getElementById('chat-messages');
      const el = document.createElement('div');
      el.id = 'typing-indicator';
      el.className = 'flex items-start gap-3';
      el.innerHTML = `
        <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
        <div class="bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
        </div>
      `;
      container.appendChild(el);
      container.scrollTop = container.scrollHeight;
    }

    function removeTypingIndicator() {
      const el = document.getElementById('typing-indicator');
      if (el) el.remove();
    }

    function setBusy(state) {
      isBusy = state;
      document.getElementById('chat-send-btn').disabled = state;
      document.getElementById('audit-btn').disabled = state;
    }

    // =========================================================================
    // CHAT ACTIONS
    // =========================================================================
    async function handleUserChatSubmit() {
      if (isBusy) return;
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      await sendTextMessage(text);
    }

    async function sendQuickDoubt(question) {
      if (isBusy) return;
      await sendTextMessage(question);
    }

    async function sendTextMessage(text) {
      setBusy(true);
      appendMessage('user', text);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    async function auditProposalWithAI() {
      if (isBusy) return;
      const d = getFormData();
      const userSummary = `Please audit my online term insurance application details:\n• Age: ${d.age} years\n• Annual Income: ₹${d.incomeLakhs} Lakhs (${d.occupation})\n• Desired Cover: ₹${d.coverCrores} Crores\n• Smoking/Nicotine: ${d.smoking}\n• Pre-existing Conditions: ${d.medical}`;

      const promptForAI = `${userSummary}\n\nCheck for: (1) Financial underwriting fit (income vs cover multiple), (2) Medical or smoking disclosure risks & "why we ask", (3) Exact documents I should keep ready, and (4) Any suitability advice.`;

      setBusy(true);
      appendMessage('user', userSummary);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text: promptForAI }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    function resetChat() {
      chatHistory = [];
      const container = document.getElementById('chat-messages');
      container.innerHTML = '';
      appendMessage('model', '**Fresh session started!** Ask me any doubt about term insurance disclosures, cover sizing, or upload a document to verify it on the spot.');
    }

    // =========================================================================
    // MULTIMODAL DOCUMENT VERIFICATION (UPLOAD + CANVAS SAMPLE GENERATOR)
    // =========================================================================
    function handleDocFileUpload(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      event.target.value = ''; // allow re-uploading same file

      const reader = new FileReader();
      reader.onload = async (e) => {
        const dataUrl = e.target.result;
        const mimeType = file.type || 'image/png';
        const base64Data = dataUrl.split(',')[1];
        await verifyDocumentWithAI(file.name, dataUrl, base64Data, mimeType);
      };
      reader.readAsDataURL(file);
    }

    async function verifyDocumentWithAI(fileName, dataUrl, base64Data, mimeType) {
      if (isBusy) return;
      setBusy(true);

      // Update preview card on left
      const previewBox = document.getElementById('doc-preview-box');
      const previewImg = document.getElementById('doc-preview-img');
      const previewName = document.getElementById('doc-preview-name');
      const previewStatus = document.getElementById('doc-preview-status');

      previewBox.classList.remove('hidden');
      previewImg.src = dataUrl;
      previewName.textContent = fileName;
      previewStatus.textContent = 'Analyzing document with Promise Right AI...';
      previewStatus.className = 'text-[11px] text-[#00A9CE] font-medium mt-0.5';

      const d = getFormData();
      const userDisplay = `Uploaded document for instant check: ${fileName}`;
      const prompt = `The customer is applying for SBI Life term insurance (Occupation: ${d.occupation}, Declared Income: ₹${d.incomeLakhs}L, Desired Cover: ₹${d.coverCrores} Cr) and uploaded this document image (${fileName}).
Please inspect the image and provide a clear, structured verification:
1. **Document Type Detected**
2. **Legibility & Clarity Check** (is it sharp, readable, complete, or blurry/cropped?)
3. **Underwriting Suitability** (Acceptable / Needs Re-upload / Flagged Mismatch)
4. **Exact Next Steps** (what the customer should do right now)`;

      appendMessage('user', userDisplay, dataUrl);
      showTypingIndicator();

      const reply = await callGeminiAPI([
        { text: prompt },
        { inlineData: { mimeType, data: base64Data } }
      ]);

      removeTypingIndicator();
      appendMessage('model', reply);

      // Update left preview status badge
      const lower = reply.toLowerCase();
      if (lower.includes('blur') || lower.includes('re-upload') || lower.includes('mismatch') || lower.includes('not acceptable') || lower.includes('flag')) {
        previewStatus.textContent = 'Action needed — see AI feedback in chat';
        previewStatus.className = 'text-[11px] text-[#D81E5B] font-semibold mt-0.5';
      } else {
        previewStatus.textContent = 'Verified — see AI summary in chat';
        previewStatus.className = 'text-[11px] text-emerald-600 font-semibold mt-0.5';
      }

      setBusy(false);
    }

    // Generates realistic synthetic test documents on an offscreen canvas
    async function runSampleDocument(type) {
      if (isBusy) return;
      const canvas = document.getElementById('sample-doc-canvas');
      const ctx = canvas.getContext('2d');
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      let fileName = 'sample.png';

      if (type === 'blurry_income') {
        fileName = 'Blurry_Income_Proof_Sample.png';
        ctx.fillStyle = '#f8fafc';
        ctx.fillRect(0, 0, 640, 400);
        ctx.filter = 'blur(4.5px)';
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 24px Inter, sans-serif';
        ctx.fillText('PAYSLIP - OCTOBER 2026', 40, 60);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee: Sandeep Sharma   |   ID: EMP-4482', 40, 110);
        ctx.fillText('Basic Salary: Rs. 32,000   |   HRA: Rs. 12,000', 40, 150);
        ctx.fillText('Net Pay: Rs. 48,500', 40, 195);
        ctx.fillText('Employer: Apex Logistics Pvt Ltd', 40, 240);
        ctx.filter = 'none';
        ctx.fillStyle = 'rgba(216,30,91,0.12)';
        ctx.fillRect(0, 320, 640, 80);
      } else if (type === 'pan_mismatch') {
        fileName = 'PAN_Card_Name_Mismatch_Sample.png';
        // PAN-like card styling
        ctx.fillStyle = '#e0f2fe';
        ctx.fillRect(0, 0, 640, 400);
        ctx.fillStyle = '#0369a1';
        ctx.fillRect(0, 0, 640, 75);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('INCOME TAX DEPARTMENT  •  GOVT. OF INDIA', 40, 46);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 18px Inter, sans-serif';
        ctx.fillText('Permanent Account Number (PAN) Card', 40, 120);
        ctx.font = 'bold 26px monospace';
        ctx.fillText('ABCDE1234F', 40, 165);
        ctx.font = '18px Inter, sans-serif';
        ctx.fillText('Name: ROHIT K. VERMA (Mismatch: Proposal says ROHIT SHARMA)', 40, 225);
        ctx.fillText('Father Name: RAJENDRA VERMA', 40, 265);
        ctx.fillText('DOB: 14/08/1990', 40, 305);
      } else {
        fileName = 'Valid_Salary_Slip_Oct2026.png';
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, 640, 400);
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 4;
        ctx.strokeRect(10, 10, 620, 380);
        ctx.fillStyle = '#0B2545';
        ctx.fillRect(10, 10, 620, 65);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('TECHFIN SYSTEMS INDIA PVT. LTD. — PAYSLIP', 32, 50);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 17px Inter, sans-serif';
        ctx.fillText('Pay Period: October 2026   |   Status: Credited', 32, 115);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee Name: Aarav Mehta (Age 24)', 32, 160);
        ctx.fillText('Designation: Software Analyst   |   PAN: AABCM9981K', 32, 195);
        ctx.fillText('Gross Monthly Earnings: ₹68,500   (Annual CTC: ₹8.2 Lakhs)', 32, 240);
        ctx.fillText('Net Take-Home Pay: ₹63,200   |   PF & TDS Deducted', 32, 275);
        ctx.fillStyle = '#059669';
        ctx.font = 'bold 15px Inter, sans-serif';
        ctx.fillText('✓ Digitally Signed & Verified Payroll Document', 32, 335);
      }

      const dataUrl = canvas.toDataURL('image/png');
      const base64Data = dataUrl.split(',')[1];
      await verifyDocumentWithAI(fileName, dataUrl, base64Data, 'image/png');
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SBI Life — Promise Right AI Copilot</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            navy: '#0B2545',
            cyanbrand: '#00A9CE',
            magenta: '#D81E5B',
            canvas: '#F6F8FB',
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F6F8FB;
      color: #0B2545;
    }
    /* Custom subtle scrollbars */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    /* Typing indicator animation */
    .typing-dot {
      animation: typingBounce 1.4s infinite ease-in-out both;
    }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
    @keyframes typingBounce {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }
    /* Clean markdown styling inside chat bubbles */
    .chat-md ul {
      list-style-type: disc;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md ol {
      list-style-type: decimal;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md li {
      margin-bottom: 0.25rem;
    }
    .chat-md p {
      margin-bottom: 0.4rem;
    }
    .chat-md p:last-child {
      margin-bottom: 0;
    }
    .chat-md strong {
      font-weight: 600;
      color: #0B2545;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#F6F8FB] text-[#0B2545]">

  <!-- ==================== TOP HEADER BAR ==================== -->
  <header class="sticky top-0 z-30 bg-white border-b border-slate-200/80 shadow-sm">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand Logo Mark -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-[#0B2545] flex items-center justify-center shadow-sm relative overflow-hidden shrink-0">
          <div class="w-4 h-4 rounded-full bg-[#00A9CE]"></div>
          <div class="w-2 h-2 rounded-full bg-[#D81E5B] absolute bottom-1.5 right-1.5"></div>
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <span class="font-extrabold text-base sm:text-lg tracking-tight text-[#0B2545]">SBI Life</span>
            <span class="text-slate-300 font-light">|</span>
            <span class="font-semibold text-sm sm:text-base text-[#00A9CE]">Promise to Protection</span>
          </div>
          <div class="flex items-center gap-2 mt-0.5">
            <span class="inline-flex items-center gap-1 text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#D81E5B]/10 text-[#D81E5B]">
              <span class="w-1.5 h-1.5 rounded-full bg-[#D81E5B]"></span>
              Zero-Spam AI Buying Copilot
            </span>
          </div>
        </div>
      </div>

      <!-- Right Controls: Language Selector & Readiness Meter -->
      <div class="flex items-center gap-3 flex-wrap">
        <!-- Live Application Readiness Meter Pill -->
        <div id="readiness-pill" class="flex items-center gap-2 px-3 py-1.5 rounded-full border border-slate-200 bg-slate-50 text-xs font-semibold transition-all">
          <span id="readiness-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <span class="text-slate-500 hidden sm:inline">Application Readiness:</span>
          <span id="readiness-text" class="text-[#0B2545]">Ready (92%)</span>
        </div>

        <!-- Language Selector -->
        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/80" role="group" aria-label="Language selector">
          <button type="button" data-lang="English" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all bg-white text-[#0B2545] shadow-sm">English</button>
          <button type="button" data-lang="Hinglish" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">Hinglish</button>
          <button type="button" data-lang="Hindi" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">हिन्दी</button>
        </div>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN SPLIT-SCREEN WORKSPACE ==================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

    <!-- ==================== LEFT PANEL (~40% / 5 cols): LIVE PROPOSAL & DOCUMENT CHECK ==================== -->
    <section class="lg:col-span-5 flex flex-col gap-4">

      <!-- Card 1: Jury Demo Cases + Interactive Proposal Form -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#00A9CE]"></span>
              Live Proposal Check
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Test disclosures &amp; financial suitability before you submit.</p>
          </div>
          <span class="text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-[#00A9CE]/10 text-[#00A9CE]">Pillar 1: Promise Right</span>
        </div>

        <!-- Quick Jury Demo Case Buttons -->
        <div class="mb-4">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-2">Quick Jury Demo Cases</div>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" onclick="loadDemoCase('rohit')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 1: Rohit</div>
              <div class="text-[11px] text-slate-500 truncate">Controlled Diabetes</div>
            </button>
            <button type="button" onclick="loadDemoCase('aman')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 2: Aman</div>
              <div class="text-[11px] text-slate-500 truncate">Occasional Smoker</div>
            </button>
            <button type="button" onclick="loadDemoCase('sandeep')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#D81E5B] hover:bg-[#D81E5B]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 3: Sandeep</div>
              <div class="text-[11px] text-slate-500 truncate">₹6L Income, ₹2Cr Cover</div>
            </button>
            <button type="button" onclick="loadDemoCase('genz')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50/50 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Gen Z First Job</div>
              <div class="text-[11px] text-slate-500 truncate">Age 24, ₹8L Income</div>
            </button>
          </div>
        </div>

        <!-- Compact Interactive Online Application Form -->
        <form id="proposal-form" class="space-y-3" onsubmit="event.preventDefault(); auditProposalWithAI();">
          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label for="f-age" class="block text-[11px] font-semibold text-slate-600 mb-1">Age (Yrs)</label>
              <input id="f-age" type="number" min="18" max="65" value="24" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-income" class="block text-[11px] font-semibold text-slate-600 mb-1">Income (₹ Lakhs)</label>
              <input id="f-income" type="number" min="1" max="500" step="0.5" value="8" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-cover" class="block text-[11px] font-semibold text-slate-600 mb-1">Cover (₹ Crores)</label>
              <input id="f-cover" type="number" min="0.25" max="25" step="0.25" value="1" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="f-occupation" class="block text-[11px] font-semibold text-slate-600 mb-1">Occupation</label>
              <select id="f-occupation" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Salaried">Salaried</option>
                <option value="Self-Employed">Self-Employed</option>
              </select>
            </div>
            <div>
              <label for="f-smoking" class="block text-[11px] font-semibold text-slate-600 mb-1">Smoking / Nicotine</label>
              <select id="f-smoking" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Never">Never</option>
                <option value="Occasional/Social">Occasional / Social</option>
                <option value="Regular">Regular</option>
              </select>
            </div>
          </div>

          <div>
            <label for="f-medical" class="block text-[11px] font-semibold text-slate-600 mb-1">Pre-existing Medical Conditions</label>
            <select id="f-medical" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
              <option value="None">None</option>
              <option value="Controlled Diabetes">Controlled Diabetes (on regular medication)</option>
              <option value="Hypertension">Hypertension / High BP</option>
              <option value="Other">Other / Past Surgery</option>
            </select>
          </div>

          <!-- Instant Inline Signal Banner -->
          <div id="inline-signal" class="hidden rounded-xl px-3 py-2 text-xs font-medium border"></div>

          <button type="submit" id="audit-btn" class="w-full py-2.5 px-4 rounded-xl bg-[#0B2545] hover:bg-[#143763] active:scale-[0.99] text-white text-sm font-semibold shadow-sm transition-all flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            Ask AI to Audit My Info
          </button>
        </form>
      </div>

      <!-- Card 2: Instant Document Checker -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#D81E5B]"></span>
              Instant Document Checker
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Upload PAN, Aadhaar, Salary Slip, ITR, Form 16 or Medical Report.</p>
          </div>
          <span class="text-[11px] font-semibold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-600">Multimodal AI</span>
        </div>

        <!-- Upload Dropzone -->
        <label for="doc-upload-input" class="block cursor-pointer rounded-xl border-2 border-dashed border-slate-300 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all p-4 text-center">
          <input id="doc-upload-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
          <div class="w-9 h-9 mx-auto mb-2 rounded-full bg-[#00A9CE]/10 text-[#00A9CE] flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/></svg>
          </div>
          <div class="text-xs font-semibold text-[#0B2545]">Click to upload document image (JPG, PNG, WebP)</div>
          <div class="text-[11px] text-slate-400 mt-0.5">AI checks document type, clarity, and SBI Life underwriting fit</div>
        </label>

        <!-- Quick Sample Document Tests -->
        <div class="mt-3">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-1.5">Or Run an Instant Sample Test</div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="runSampleDocument('blurry_income')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100 transition-all">
              Test: Blurry Income Proof
            </button>
            <button type="button" onclick="runSampleDocument('pan_mismatch')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-rose-50 text-rose-800 border border-rose-200 hover:bg-rose-100 transition-all">
              Test: Name Mismatch on PAN
            </button>
            <button type="button" onclick="runSampleDocument('valid_salary')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200 hover:bg-emerald-100 transition-all">
              Test: Valid Salary Slip
            </button>
          </div>
        </div>

        <!-- Document Preview & Status Card (Hidden until upload/test) -->
        <div id="doc-preview-box" class="hidden mt-3 p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-3">
          <img id="doc-preview-img" src="" alt="Uploaded document preview" class="w-16 h-12 object-cover rounded-lg border border-slate-300 bg-white shrink-0" />
          <div class="min-w-0 flex-1">
            <div id="doc-preview-name" class="text-xs font-bold text-[#0B2545] truncate">Document.png</div>
            <div id="doc-preview-status" class="text-[11px] text-[#00A9CE] font-medium mt-0.5">Verifying with Promise Right AI...</div>
          </div>
        </div>
      </div>

    </section>

    <!-- ==================== RIGHT PANEL (~60% / 7 cols): PROMISE RIGHT AI CHATBOT ==================== -->
    <section class="lg:col-span-7 bg-white rounded-2xl border border-slate-200/90 shadow-sm flex flex-col h-[760px] lg:h-[calc(100vh-108px)] min-h-[580px] overflow-hidden">

      <!-- Chat Panel Header -->
      <div class="px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between bg-gradient-to-r from-[#0B2545] to-[#133863] text-white shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center">
            <svg class="w-5 h-5 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.625 12a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H8.25m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H12m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0h-.375M21 12c0 4.556-4.03 8.25-9 8.25a9.764 9.764 0 01-2.555-.337A5.972 5.972 0 015.41 20.97a5.969 5.969 0 01-.474-.065 4.48 4.48 0 00.978-2.025c.09-.457-.133-.901-.467-1.226C3.93 16.178 3 14.189 3 12c0-4.556 4.03-8.25 9-8.25s9 3.694 9 8.25z"/></svg>
          </div>
          <div>
            <h2 class="text-sm font-bold tracking-tight">Promise Right AI Copilot</h2>
            <div class="flex items-center gap-1.5 text-[11px] text-slate-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              Online • Plain-language guidance • Zero sales pressure
            </div>
          </div>
        </div>
        <button type="button" onclick="resetChat()" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition-all">
          New Chat
        </button>
      </div>

      <!-- Chat Messages Feed -->
      <div id="chat-messages" class="flex-1 overflow-y-auto custom-scroll p-4 sm:p-5 space-y-4 bg-[#F6F8FB]/60">
        <!-- Welcome Message -->
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md">
            <p><strong>Hi! I’m your SBI Life Promise Right Copilot.</strong></p>
            <p>Buying life insurance online shouldn't feel like decoding legal jargon or worrying about hidden traps. Ask me anything—zero spam, zero sales pitch:</p>
            <ul>
              <li><strong>Disclosure doubts:</strong> Controlled diabetes, social smoking, or past surgeries—I’ll explain <em>why we ask</em>.</li>
              <li><strong>Cover &amp; income fit:</strong> Check if your desired sum assured matches financial underwriting norms.</li>
              <li><strong>Instant document check:</strong> Upload your PAN, salary slip, ITR, or medical report to verify clarity &amp; acceptance on the spot.</li>
            </ul>
            <p class="text-xs text-slate-400 mt-1">Tip: Try a <strong>Quick Jury Demo Case</strong> on the left or tap a doubt chip below.</p>
          </div>
        </div>
      </div>

      <!-- Quick-Doubt Chips -->
      <div class="px-4 pt-2.5 pb-2 bg-white border-t border-slate-100 shrink-0">
        <div class="flex items-center gap-1.5 overflow-x-auto custom-scroll pb-1">
          <button type="button" onclick="sendQuickDoubt('I smoke occasionally—can I select Non-Smoker?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            I smoke occasionally—can I select Non-Smoker?
          </button>
          <button type="button" onclick="sendQuickDoubt('Controlled diabetes: must I disclose?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Controlled diabetes: must I disclose?
          </button>
          <button type="button" onclick="sendQuickDoubt('Which income docs are valid for self-employed?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Which income docs are valid for self-employed?
          </button>
          <button type="button" onclick="sendQuickDoubt('₹6L income—can I get ₹2 Cr cover?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            ₹6L income—can I get ₹2 Cr cover?
          </button>
          <button type="button" onclick="sendQuickDoubt('Why buy term if it gives ₹0 return?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Why buy term if it gives ₹0 return?
          </button>
        </div>
      </div>

      <!-- Chat Input Bar -->
      <div class="p-3 sm:px-4 sm:py-3 bg-white border-t border-slate-200/80 shrink-0">
        <form id="chat-form" class="flex items-center gap-2" onsubmit="event.preventDefault(); handleUserChatSubmit();">
          <!-- Attach Document Inside Chat -->
          <label for="chat-file-input" title="Upload document image" class="p-2.5 rounded-xl border border-slate-200 text-slate-500 hover:text-[#00A9CE] hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 cursor-pointer transition-all shrink-0">
            <input id="chat-file-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.375 12.739l-7.693 7.693a4.5 4.5 0 01-6.364-6.364l10.94-10.94A3 3 0 1119.5 7.372L8.552 18.32m.009-.01l-.01.01m5.699-9.941l-7.81 7.81a1.5 1.5 0 002.112 2.13"/></svg>
          </label>

          <input id="chat-input" type="text" autocomplete="off" placeholder="Ask any insurance, disclosure, or document doubt..." class="flex-1 px-4 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />

          <button type="submit" id="chat-send-btn" class="px-4 py-2.5 rounded-xl bg-[#00A9CE] hover:bg-[#0093b5] active:scale-[0.98] text-white text-sm font-semibold shadow-sm transition-all flex items-center gap-1.5 shrink-0">
            <span>Send</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/></svg>
          </button>
        </form>
        <p class="text-[10.5px] text-slate-400 text-center mt-2">
          Illustrative prototype for the <strong>SBI Life — Promise to Protection</strong> Protection Wallet concept. Underwriting &amp; claim decisions are governed by policy terms, materiality, and IRDAI regulations.
        </p>
      </div>

    </section>
  </main>

  <!-- Hidden canvas for generating realistic sample documents for multimodal testing -->
  <canvas id="sample-doc-canvas" width="640" height="400" class="hidden"></canvas>

  <script>
    // =========================================================================
    // STATE & CONFIGURATION
    // =========================================================================
    const apiKey = ""; // Runtime-provided API key
    const GEMINI_MODEL = "gemini-3-flash-preview";
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${apiKey}`;

    let currentLanguage = "English";
    let chatHistory = [];
    let isBusy = false;

    // Build dynamic system prompt based on selected language
    function getSystemInstruction() {
      return `You are SBI Life's "Promise Right" AI Buying Copilot (part of the "Promise to Protection" Protection Wallet ecosystem).
Your role is to clear customer doubts on the spot while buying life insurance online in India—especially for Gen Z and first-time buyers.

LANGUAGE RULE:
Respond strictly in ${currentLanguage}.
- If English: clear, warm, modern Indian English.
- If Hinglish: natural, friendly Hindi written in Roman script mixed with everyday English financial terms (like "term insurance", "premium", "claim").
- If Hindi: clean, simple, respectful Devanagari Hindi (with common terms like Term Insurance / PAN / ITR easy to understand).

CORE BEHAVIOUR & RULES:
1. Tone: Warm, jargon-free, non-judgmental, reassuring, zero sales pressure.
2. "Why We Ask": Whenever discussing medical conditions (like controlled diabetes), smoking/nicotine (including occasional/social smoking), or income, always briefly explain WHY insurers ask this (fair pricing & protecting the family from claim disputes later).
3. Financial Underwriting: Flag clear mismatches gently (e.g., ₹6L annual income vs ₹2 Cr cover exceeds typical 15x–20x income multipliers; advise realistic cover or proper ITR/income proof).
4. Term vs Savings/ULIP: Clarify neutrally why pure term insurance has ₹0 maturity return (it's pure income replacement, like a seatbelt, which keeps premiums affordable).
5. Document Verification: When an image is uploaded, analyze it carefully and report:
   - **Document Type Detected**
   - **Legibility & Clarity Check**
   - **Underwriting Suitability** (Acceptable / Needs Re-upload / Mismatch Flag)
   - **Exact Next Steps**
6. Regulatory Guardrail: NEVER guarantee policy issuance or claim approval. Where relevant, remind the user that underwriting and claim decisions follow policy terms, materiality, and IRDAI regulations.
7. Formatting: Keep answers concise (under ~150–180 words unless auditing a full form), well-structured with short bullet points and bold key phrases.`;
    }

    // =========================================================================
    // LANGUAGE SELECTOR
    // =========================================================================
    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        currentLanguage = btn.getAttribute('data-lang');
        document.querySelectorAll('.lang-btn').forEach(b => {
          b.classList.remove('bg-white', 'text-[#0B2545]', 'shadow-sm');
          b.classList.add('text-slate-600');
        });
        btn.classList.add('bg-white', 'text-[#0B2545]', 'shadow-sm');
        btn.classList.remove('text-slate-600');
      });
    });

    // =========================================================================
    // READINESS METER & LIVE FORM SIGNALS
    // =========================================================================
    const formInputs = ['f-age', 'f-income', 'f-cover', 'f-occupation', 'f-smoking', 'f-medical'];
    formInputs.forEach(id => {
      document.getElementById(id).addEventListener('input', updateReadinessMeter);
      document.getElementById(id).addEventListener('change', updateReadinessMeter);
    });

    function getFormData() {
      return {
        age: parseInt(document.getElementById('f-age').value, 10) || 24,
        incomeLakhs: parseFloat(document.getElementById('f-income').value) || 8,
        coverCrores: parseFloat(document.getElementById('f-cover').value) || 1,
        occupation: document.getElementById('f-occupation').value,
        smoking: document.getElementById('f-smoking').value,
        medical: document.getElementById('f-medical').value,
      };
    }

    function updateReadinessMeter() {
      const d = getFormData();
      const coverLakhs = d.coverCrores * 100;
      const multiple = d.incomeLakhs > 0 ? coverLakhs / d.incomeLakhs : 0;

      let score = 95;
      let flags = [];

      if (multiple > 25) {
        score -= 40;
        flags.push(`Cover (${d.coverCrores} Cr) is ${Math.round(multiple)}x your ₹${d.incomeLakhs}L income—may trigger financial underwriting review.`);
      } else if (multiple > 20) {
        score -= 15;
        flags.push(`Cover is ${Math.round(multiple)}x income—strong income proof (ITR/Form 16) will be needed.`);
      }

      if (d.medical !== 'None') {
        score -= 10;
        flags.push(`Medical disclosure (${d.medical}) noted—keep recent lab reports/prescriptions handy for smooth underwriting.`);
      }

      if (d.smoking === 'Occasional/Social') {
        score -= 10;
        flags.push(`Social/occasional smoking must be disclosed honestly to avoid future claim disputes.`);
      }

      if (d.occupation === 'Self-Employed') {
        score -= 5;
        flags.push(`Self-employed applicants typically need last 2–3 years' ITR with computation of income.`);
      }

      score = Math.max(25, Math.min(98, score));

      const dot = document.getElementById('readiness-dot');
      const text = document.getElementById('readiness-text');
      const pill = document.getElementById('readiness-pill');
      const signal = document.getElementById('inline-signal');

      if (score >= 80) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
        text.textContent = `Strong (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-emerald-200 bg-emerald-50/70 text-xs font-semibold transition-all';
      } else if (score >= 60) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-500';
        text.textContent = `Needs Clarity (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-amber-200 bg-amber-50/70 text-xs font-semibold transition-all';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#D81E5B]';
        text.textContent = `Action Needed (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-rose-200 bg-rose-50/70 text-xs font-semibold transition-all';
      }

      if (flags.length > 0) {
        signal.classList.remove('hidden');
        if (score < 60) {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-rose-50 border-rose-200 text-rose-800';
        } else {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-amber-50 border-amber-200 text-amber-800';
        }
        signal.textContent = flags[0];
      } else {
        signal.classList.add('hidden');
      }
    }

    // Initialize readiness on load
    updateReadinessMeter();

    // =========================================================================
    // JURY DEMO CASES
    // =========================================================================
    function loadDemoCase(caseKey) {
      if (caseKey === 'rohit') {
        document.getElementById('f-age').value = 36;
        document.getElementById('f-income').value = 14;
        document.getElementById('f-cover').value = 1.5;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'Controlled Diabetes';
      } else if (caseKey === 'aman') {
        document.getElementById('f-age').value = 32;
        document.getElementById('f-income').value = 12;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Occasional/Social';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'sandeep') {
        document.getElementById('f-age').value = 38;
        document.getElementById('f-income').value = 6;
        document.getElementById('f-cover').value = 2;
        document.getElementById('f-occupation').value = 'Self-Employed';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'genz') {
        document.getElementById('f-age').value = 24;
        document.getElementById('f-income').value = 8;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      }
      updateReadinessMeter();
    }

    // =========================================================================
    // GEMINI API CALL WITH EXPONENTIAL BACKOFF
    // =========================================================================
    async function callGeminiAPI(partsArray, retries = 3) {
      const contents = [
        ...chatHistory,
        { role: "user", parts: partsArray }
      ];

      const payload = {
        contents,
        systemInstruction: {
          parts: [{ text: getSystemInstruction() }]
        }
      };

      for (let attempt = 0; attempt <= retries; attempt++) {
        try {
          const response = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const replyText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!replyText) throw new Error("Empty model response");

          // Save text-only summary in history to keep payload lightweight
          const userTextForHistory = partsArray.map(p => p.text || "[Uploaded Document Image]").join(" ");
          chatHistory.push({ role: "user", parts: [{ text: userTextForHistory }] });
          chatHistory.push({ role: "model", parts: [{ text: replyText }] });
          if (chatHistory.length > 16) chatHistory = chatHistory.slice(-16);

          return replyText;
        } catch (err) {
          if (attempt === retries) {
            return "I'm having a brief connection hiccup right now. Please try again in a few seconds—your details are safe!";
          }
          const delay = Math.pow(2, attempt) * 1000;
          await new Promise(res => setTimeout(res, delay));
        }
      }
    }

    // =========================================================================
    // CHAT UI HELPERS & MARKDOWN RENDERER
    // =========================================================================
    function escapeHtml(str) {
      return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function renderMarkdown(md) {
      const lines = escapeHtml(md).split('\n');
      let html = '';
      let inUl = false;

      for (let line of lines) {
        const trimmed = line.trim();
        // Bold & italic
        let formatted = trimmed
          .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
          .replace(/\*(.+?)\*/g, '<em>$1</em>');

        if (/^[-*•]\s+/.test(trimmed)) {
          if (!inUl) { html += '<ul>'; inUl = true; }
          html += `<li>${formatted.replace(/^[-*•]\s+/, '')}</li>`;
        } else {
          if (inUl) { html += '</ul>'; inUl = false; }
          if (trimmed.length > 0) {
            html += `<p>${formatted}</p>`;
          }
        }
      }
      if (inUl) html += '</ul>';
      return html;
    }

    function appendMessage(role, text, imageDataUrl = null) {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = role === 'user' ? 'flex items-start justify-end gap-2.5' : 'flex items-start gap-3';

      if (role === 'user') {
        wrapper.innerHTML = `
          <div class="max-w-[85%] bg-[#0B2545] text-white rounded-2xl rounded-tr-sm px-4 py-3 shadow-sm text-sm">
            ${imageDataUrl ? `<img src="${imageDataUrl}" alt="Uploaded document" class="w-48 max-w-full rounded-lg border border-white/20 mb-2 bg-white" />` : ''}
            <div class="whitespace-pre-wrap leading-relaxed">${escapeHtml(text)}</div>
          </div>
        `;
      } else {
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md leading-relaxed">
            ${renderMarkdown(text)}
          </div>
        `;
      }

      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
    }

    function showTypingIndicator() {
      const container = document.getElementById('chat-messages');
      const el = document.createElement('div');
      el.id = 'typing-indicator';
      el.className = 'flex items-start gap-3';
      el.innerHTML = `
        <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
        <div class="bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
        </div>
      `;
      container.appendChild(el);
      container.scrollTop = container.scrollHeight;
    }

    function removeTypingIndicator() {
      const el = document.getElementById('typing-indicator');
      if (el) el.remove();
    }

    function setBusy(state) {
      isBusy = state;
      document.getElementById('chat-send-btn').disabled = state;
      document.getElementById('audit-btn').disabled = state;
    }

    // =========================================================================
    // CHAT ACTIONS
    // =========================================================================
    async function handleUserChatSubmit() {
      if (isBusy) return;
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      await sendTextMessage(text);
    }

    async function sendQuickDoubt(question) {
      if (isBusy) return;
      await sendTextMessage(question);
    }

    async function sendTextMessage(text) {
      setBusy(true);
      appendMessage('user', text);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    async function auditProposalWithAI() {
      if (isBusy) return;
      const d = getFormData();
      const userSummary = `Please audit my online term insurance application details:\n• Age: ${d.age} years\n• Annual Income: ₹${d.incomeLakhs} Lakhs (${d.occupation})\n• Desired Cover: ₹${d.coverCrores} Crores\n• Smoking/Nicotine: ${d.smoking}\n• Pre-existing Conditions: ${d.medical}`;

      const promptForAI = `${userSummary}\n\nCheck for: (1) Financial underwriting fit (income vs cover multiple), (2) Medical or smoking disclosure risks & "why we ask", (3) Exact documents I should keep ready, and (4) Any suitability advice.`;

      setBusy(true);
      appendMessage('user', userSummary);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text: promptForAI }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    function resetChat() {
      chatHistory = [];
      const container = document.getElementById('chat-messages');
      container.innerHTML = '';
      appendMessage('model', '**Fresh session started!** Ask me any doubt about term insurance disclosures, cover sizing, or upload a document to verify it on the spot.');
    }

    // =========================================================================
    // MULTIMODAL DOCUMENT VERIFICATION (UPLOAD + CANVAS SAMPLE GENERATOR)
    // =========================================================================
    function handleDocFileUpload(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      event.target.value = ''; // allow re-uploading same file

      const reader = new FileReader();
      reader.onload = async (e) => {
        const dataUrl = e.target.result;
        const mimeType = file.type || 'image/png';
        const base64Data = dataUrl.split(',')[1];
        await verifyDocumentWithAI(file.name, dataUrl, base64Data, mimeType);
      };
      reader.readAsDataURL(file);
    }

    async function verifyDocumentWithAI(fileName, dataUrl, base64Data, mimeType) {
      if (isBusy) return;
      setBusy(true);

      // Update preview card on left
      const previewBox = document.getElementById('doc-preview-box');
      const previewImg = document.getElementById('doc-preview-img');
      const previewName = document.getElementById('doc-preview-name');
      const previewStatus = document.getElementById('doc-preview-status');

      previewBox.classList.remove('hidden');
      previewImg.src = dataUrl;
      previewName.textContent = fileName;
      previewStatus.textContent = 'Analyzing document with Promise Right AI...';
      previewStatus.className = 'text-[11px] text-[#00A9CE] font-medium mt-0.5';

      const d = getFormData();
      const userDisplay = `Uploaded document for instant check: ${fileName}`;
      const prompt = `The customer is applying for SBI Life term insurance (Occupation: ${d.occupation}, Declared Income: ₹${d.incomeLakhs}L, Desired Cover: ₹${d.coverCrores} Cr) and uploaded this document image (${fileName}).
Please inspect the image and provide a clear, structured verification:
1. **Document Type Detected**
2. **Legibility & Clarity Check** (is it sharp, readable, complete, or blurry/cropped?)
3. **Underwriting Suitability** (Acceptable / Needs Re-upload / Flagged Mismatch)
4. **Exact Next Steps** (what the customer should do right now)`;

      appendMessage('user', userDisplay, dataUrl);
      showTypingIndicator();

      const reply = await callGeminiAPI([
        { text: prompt },
        { inlineData: { mimeType, data: base64Data } }
      ]);

      removeTypingIndicator();
      appendMessage('model', reply);

      // Update left preview status badge
      const lower = reply.toLowerCase();
      if (lower.includes('blur') || lower.includes('re-upload') || lower.includes('mismatch') || lower.includes('not acceptable') || lower.includes('flag')) {
        previewStatus.textContent = 'Action needed — see AI feedback in chat';
        previewStatus.className = 'text-[11px] text-[#D81E5B] font-semibold mt-0.5';
      } else {
        previewStatus.textContent = 'Verified — see AI summary in chat';
        previewStatus.className = 'text-[11px] text-emerald-600 font-semibold mt-0.5';
      }

      setBusy(false);
    }

    // Generates realistic synthetic test documents on an offscreen canvas
    async function runSampleDocument(type) {
      if (isBusy) return;
      const canvas = document.getElementById('sample-doc-canvas');
      const ctx = canvas.getContext('2d');
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      let fileName = 'sample.png';

      if (type === 'blurry_income') {
        fileName = 'Blurry_Income_Proof_Sample.png';
        ctx.fillStyle = '#f8fafc';
        ctx.fillRect(0, 0, 640, 400);
        ctx.filter = 'blur(4.5px)';
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 24px Inter, sans-serif';
        ctx.fillText('PAYSLIP - OCTOBER 2026', 40, 60);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee: Sandeep Sharma   |   ID: EMP-4482', 40, 110);
        ctx.fillText('Basic Salary: Rs. 32,000   |   HRA: Rs. 12,000', 40, 150);
        ctx.fillText('Net Pay: Rs. 48,500', 40, 195);
        ctx.fillText('Employer: Apex Logistics Pvt Ltd', 40, 240);
        ctx.filter = 'none';
        ctx.fillStyle = 'rgba(216,30,91,0.12)';
        ctx.fillRect(0, 320, 640, 80);
      } else if (type === 'pan_mismatch') {
        fileName = 'PAN_Card_Name_Mismatch_Sample.png';
        // PAN-like card styling
        ctx.fillStyle = '#e0f2fe';
        ctx.fillRect(0, 0, 640, 400);
        ctx.fillStyle = '#0369a1';
        ctx.fillRect(0, 0, 640, 75);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('INCOME TAX DEPARTMENT  •  GOVT. OF INDIA', 40, 46);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 18px Inter, sans-serif';
        ctx.fillText('Permanent Account Number (PAN) Card', 40, 120);
        ctx.font = 'bold 26px monospace';
        ctx.fillText('ABCDE1234F', 40, 165);
        ctx.font = '18px Inter, sans-serif';
        ctx.fillText('Name: ROHIT K. VERMA (Mismatch: Proposal says ROHIT SHARMA)', 40, 225);
        ctx.fillText('Father Name: RAJENDRA VERMA', 40, 265);
        ctx.fillText('DOB: 14/08/1990', 40, 305);
      } else {
        fileName = 'Valid_Salary_Slip_Oct2026.png';
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, 640, 400);
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 4;
        ctx.strokeRect(10, 10, 620, 380);
        ctx.fillStyle = '#0B2545';
        ctx.fillRect(10, 10, 620, 65);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('TECHFIN SYSTEMS INDIA PVT. LTD. — PAYSLIP', 32, 50);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 17px Inter, sans-serif';
        ctx.fillText('Pay Period: October 2026   |   Status: Credited', 32, 115);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee Name: Aarav Mehta (Age 24)', 32, 160);
        ctx.fillText('Designation: Software Analyst   |   PAN: AABCM9981K', 32, 195);
        ctx.fillText('Gross Monthly Earnings: ₹68,500   (Annual CTC: ₹8.2 Lakhs)', 32, 240);
        ctx.fillText('Net Take-Home Pay: ₹63,200   |   PF & TDS Deducted', 32, 275);
        ctx.fillStyle = '#059669';
        ctx.font = 'bold 15px Inter, sans-serif';
        ctx.fillText('✓ Digitally Signed & Verified Payroll Document', 32, 335);
      }

      const dataUrl = canvas.toDataURL('image/png');
      const base64Data = dataUrl.split(',')[1];
      await verifyDocumentWithAI(fileName, dataUrl, base64Data, 'image/png');
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SBI Life — Promise Right AI Copilot</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            navy: '#0B2545',
            cyanbrand: '#00A9CE',
            magenta: '#D81E5B',
            canvas: '#F6F8FB',
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F6F8FB;
      color: #0B2545;
    }
    /* Custom subtle scrollbars */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    /* Typing indicator animation */
    .typing-dot {
      animation: typingBounce 1.4s infinite ease-in-out both;
    }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
    @keyframes typingBounce {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }
    /* Clean markdown styling inside chat bubbles */
    .chat-md ul {
      list-style-type: disc;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md ol {
      list-style-type: decimal;
      padding-left: 1.25rem;
      margin-top: 0.35rem;
      margin-bottom: 0.35rem;
    }
    .chat-md li {
      margin-bottom: 0.25rem;
    }
    .chat-md p {
      margin-bottom: 0.4rem;
    }
    .chat-md p:last-child {
      margin-bottom: 0;
    }
    .chat-md strong {
      font-weight: 600;
      color: #0B2545;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#F6F8FB] text-[#0B2545]">

  <!-- ==================== TOP HEADER BAR ==================== -->
  <header class="sticky top-0 z-30 bg-white border-b border-slate-200/80 shadow-sm">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand Logo Mark -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-[#0B2545] flex items-center justify-center shadow-sm relative overflow-hidden shrink-0">
          <div class="w-4 h-4 rounded-full bg-[#00A9CE]"></div>
          <div class="w-2 h-2 rounded-full bg-[#D81E5B] absolute bottom-1.5 right-1.5"></div>
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <span class="font-extrabold text-base sm:text-lg tracking-tight text-[#0B2545]">SBI Life</span>
            <span class="text-slate-300 font-light">|</span>
            <span class="font-semibold text-sm sm:text-base text-[#00A9CE]">Promise to Protection</span>
          </div>
          <div class="flex items-center gap-2 mt-0.5">
            <span class="inline-flex items-center gap-1 text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#D81E5B]/10 text-[#D81E5B]">
              <span class="w-1.5 h-1.5 rounded-full bg-[#D81E5B]"></span>
              Zero-Spam AI Buying Copilot
            </span>
          </div>
        </div>
      </div>

      <!-- Right Controls: Language Selector & Readiness Meter -->
      <div class="flex items-center gap-3 flex-wrap">
        <!-- Live Application Readiness Meter Pill -->
        <div id="readiness-pill" class="flex items-center gap-2 px-3 py-1.5 rounded-full border border-slate-200 bg-slate-50 text-xs font-semibold transition-all">
          <span id="readiness-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <span class="text-slate-500 hidden sm:inline">Application Readiness:</span>
          <span id="readiness-text" class="text-[#0B2545]">Ready (92%)</span>
        </div>

        <!-- Language Selector -->
        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/80" role="group" aria-label="Language selector">
          <button type="button" data-lang="English" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all bg-white text-[#0B2545] shadow-sm">English</button>
          <button type="button" data-lang="Hinglish" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">Hinglish</button>
          <button type="button" data-lang="Hindi" class="lang-btn px-2.5 py-1 text-xs font-semibold rounded-lg transition-all text-slate-600 hover:text-[#0B2545]">हिन्दी</button>
        </div>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN SPLIT-SCREEN WORKSPACE ==================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

    <!-- ==================== LEFT PANEL (~40% / 5 cols): LIVE PROPOSAL & DOCUMENT CHECK ==================== -->
    <section class="lg:col-span-5 flex flex-col gap-4">

      <!-- Card 1: Jury Demo Cases + Interactive Proposal Form -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#00A9CE]"></span>
              Live Proposal Check
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Test disclosures &amp; financial suitability before you submit.</p>
          </div>
          <span class="text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-[#00A9CE]/10 text-[#00A9CE]">Pillar 1: Promise Right</span>
        </div>

        <!-- Quick Jury Demo Case Buttons -->
        <div class="mb-4">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-2">Quick Jury Demo Cases</div>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" onclick="loadDemoCase('rohit')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 1: Rohit</div>
              <div class="text-[11px] text-slate-500 truncate">Controlled Diabetes</div>
            </button>
            <button type="button" onclick="loadDemoCase('aman')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 2: Aman</div>
              <div class="text-[11px] text-slate-500 truncate">Occasional Smoker</div>
            </button>
            <button type="button" onclick="loadDemoCase('sandeep')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-[#D81E5B] hover:bg-[#D81E5B]/5 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Case 3: Sandeep</div>
              <div class="text-[11px] text-slate-500 truncate">₹6L Income, ₹2Cr Cover</div>
            </button>
            <button type="button" onclick="loadDemoCase('genz')" class="demo-btn text-left px-2.5 py-2 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50/50 transition-all">
              <div class="text-xs font-bold text-[#0B2545]">Gen Z First Job</div>
              <div class="text-[11px] text-slate-500 truncate">Age 24, ₹8L Income</div>
            </button>
          </div>
        </div>

        <!-- Compact Interactive Online Application Form -->
        <form id="proposal-form" class="space-y-3" onsubmit="event.preventDefault(); auditProposalWithAI();">
          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label for="f-age" class="block text-[11px] font-semibold text-slate-600 mb-1">Age (Yrs)</label>
              <input id="f-age" type="number" min="18" max="65" value="24" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-income" class="block text-[11px] font-semibold text-slate-600 mb-1">Income (₹ Lakhs)</label>
              <input id="f-income" type="number" min="1" max="500" step="0.5" value="8" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
            <div>
              <label for="f-cover" class="block text-[11px] font-semibold text-slate-600 mb-1">Cover (₹ Crores)</label>
              <input id="f-cover" type="number" min="0.25" max="25" step="0.25" value="1" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="f-occupation" class="block text-[11px] font-semibold text-slate-600 mb-1">Occupation</label>
              <select id="f-occupation" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Salaried">Salaried</option>
                <option value="Self-Employed">Self-Employed</option>
              </select>
            </div>
            <div>
              <label for="f-smoking" class="block text-[11px] font-semibold text-slate-600 mb-1">Smoking / Nicotine</label>
              <select id="f-smoking" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
                <option value="Never">Never</option>
                <option value="Occasional/Social">Occasional / Social</option>
                <option value="Regular">Regular</option>
              </select>
            </div>
          </div>

          <div>
            <label for="f-medical" class="block text-[11px] font-semibold text-slate-600 mb-1">Pre-existing Medical Conditions</label>
            <select id="f-medical" class="w-full px-3 py-2 text-sm font-medium rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]">
              <option value="None">None</option>
              <option value="Controlled Diabetes">Controlled Diabetes (on regular medication)</option>
              <option value="Hypertension">Hypertension / High BP</option>
              <option value="Other">Other / Past Surgery</option>
            </select>
          </div>

          <!-- Instant Inline Signal Banner -->
          <div id="inline-signal" class="hidden rounded-xl px-3 py-2 text-xs font-medium border"></div>

          <button type="submit" id="audit-btn" class="w-full py-2.5 px-4 rounded-xl bg-[#0B2545] hover:bg-[#143763] active:scale-[0.99] text-white text-sm font-semibold shadow-sm transition-all flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            Ask AI to Audit My Info
          </button>
        </form>
      </div>

      <!-- Card 2: Instant Document Checker -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-sm font-bold text-[#0B2545] uppercase tracking-wider flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-[#D81E5B]"></span>
              Instant Document Checker
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Upload PAN, Aadhaar, Salary Slip, ITR, Form 16 or Medical Report.</p>
          </div>
          <span class="text-[11px] font-semibold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-600">Multimodal AI</span>
        </div>

        <!-- Upload Dropzone -->
        <label for="doc-upload-input" class="block cursor-pointer rounded-xl border-2 border-dashed border-slate-300 hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 transition-all p-4 text-center">
          <input id="doc-upload-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
          <div class="w-9 h-9 mx-auto mb-2 rounded-full bg-[#00A9CE]/10 text-[#00A9CE] flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/></svg>
          </div>
          <div class="text-xs font-semibold text-[#0B2545]">Click to upload document image (JPG, PNG, WebP)</div>
          <div class="text-[11px] text-slate-400 mt-0.5">AI checks document type, clarity, and SBI Life underwriting fit</div>
        </label>

        <!-- Quick Sample Document Tests -->
        <div class="mt-3">
          <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider mb-1.5">Or Run an Instant Sample Test</div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="runSampleDocument('blurry_income')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100 transition-all">
              Test: Blurry Income Proof
            </button>
            <button type="button" onclick="runSampleDocument('pan_mismatch')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-rose-50 text-rose-800 border border-rose-200 hover:bg-rose-100 transition-all">
              Test: Name Mismatch on PAN
            </button>
            <button type="button" onclick="runSampleDocument('valid_salary')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200 hover:bg-emerald-100 transition-all">
              Test: Valid Salary Slip
            </button>
          </div>
        </div>

        <!-- Document Preview & Status Card (Hidden until upload/test) -->
        <div id="doc-preview-box" class="hidden mt-3 p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-3">
          <img id="doc-preview-img" src="" alt="Uploaded document preview" class="w-16 h-12 object-cover rounded-lg border border-slate-300 bg-white shrink-0" />
          <div class="min-w-0 flex-1">
            <div id="doc-preview-name" class="text-xs font-bold text-[#0B2545] truncate">Document.png</div>
            <div id="doc-preview-status" class="text-[11px] text-[#00A9CE] font-medium mt-0.5">Verifying with Promise Right AI...</div>
          </div>
        </div>
      </div>

    </section>

    <!-- ==================== RIGHT PANEL (~60% / 7 cols): PROMISE RIGHT AI CHATBOT ==================== -->
    <section class="lg:col-span-7 bg-white rounded-2xl border border-slate-200/90 shadow-sm flex flex-col h-[760px] lg:h-[calc(100vh-108px)] min-h-[580px] overflow-hidden">

      <!-- Chat Panel Header -->
      <div class="px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between bg-gradient-to-r from-[#0B2545] to-[#133863] text-white shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center">
            <svg class="w-5 h-5 text-[#00A9CE]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.625 12a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H8.25m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H12m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0h-.375M21 12c0 4.556-4.03 8.25-9 8.25a9.764 9.764 0 01-2.555-.337A5.972 5.972 0 015.41 20.97a5.969 5.969 0 01-.474-.065 4.48 4.48 0 00.978-2.025c.09-.457-.133-.901-.467-1.226C3.93 16.178 3 14.189 3 12c0-4.556 4.03-8.25 9-8.25s9 3.694 9 8.25z"/></svg>
          </div>
          <div>
            <h2 class="text-sm font-bold tracking-tight">Promise Right AI Copilot</h2>
            <div class="flex items-center gap-1.5 text-[11px] text-slate-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              Online • Plain-language guidance • Zero sales pressure
            </div>
          </div>
        </div>
        <button type="button" onclick="resetChat()" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition-all">
          New Chat
        </button>
      </div>

      <!-- Chat Messages Feed -->
      <div id="chat-messages" class="flex-1 overflow-y-auto custom-scroll p-4 sm:p-5 space-y-4 bg-[#F6F8FB]/60">
        <!-- Welcome Message -->
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md">
            <p><strong>Hi! I’m your SBI Life Promise Right Copilot.</strong></p>
            <p>Buying life insurance online shouldn't feel like decoding legal jargon or worrying about hidden traps. Ask me anything—zero spam, zero sales pitch:</p>
            <ul>
              <li><strong>Disclosure doubts:</strong> Controlled diabetes, social smoking, or past surgeries—I’ll explain <em>why we ask</em>.</li>
              <li><strong>Cover &amp; income fit:</strong> Check if your desired sum assured matches financial underwriting norms.</li>
              <li><strong>Instant document check:</strong> Upload your PAN, salary slip, ITR, or medical report to verify clarity &amp; acceptance on the spot.</li>
            </ul>
            <p class="text-xs text-slate-400 mt-1">Tip: Try a <strong>Quick Jury Demo Case</strong> on the left or tap a doubt chip below.</p>
          </div>
        </div>
      </div>

      <!-- Quick-Doubt Chips -->
      <div class="px-4 pt-2.5 pb-2 bg-white border-t border-slate-100 shrink-0">
        <div class="flex items-center gap-1.5 overflow-x-auto custom-scroll pb-1">
          <button type="button" onclick="sendQuickDoubt('I smoke occasionally—can I select Non-Smoker?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            I smoke occasionally—can I select Non-Smoker?
          </button>
          <button type="button" onclick="sendQuickDoubt('Controlled diabetes: must I disclose?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Controlled diabetes: must I disclose?
          </button>
          <button type="button" onclick="sendQuickDoubt('Which income docs are valid for self-employed?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Which income docs are valid for self-employed?
          </button>
          <button type="button" onclick="sendQuickDoubt('₹6L income—can I get ₹2 Cr cover?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            ₹6L income—can I get ₹2 Cr cover?
          </button>
          <button type="button" onclick="sendQuickDoubt('Why buy term if it gives ₹0 return?')" class="shrink-0 px-3 py-1.5 rounded-full text-xs font-medium bg-slate-100 hover:bg-[#00A9CE]/10 hover:text-[#0B2545] border border-slate-200 hover:border-[#00A9CE]/40 transition-all">
            Why buy term if it gives ₹0 return?
          </button>
        </div>
      </div>

      <!-- Chat Input Bar -->
      <div class="p-3 sm:px-4 sm:py-3 bg-white border-t border-slate-200/80 shrink-0">
        <form id="chat-form" class="flex items-center gap-2" onsubmit="event.preventDefault(); handleUserChatSubmit();">
          <!-- Attach Document Inside Chat -->
          <label for="chat-file-input" title="Upload document image" class="p-2.5 rounded-xl border border-slate-200 text-slate-500 hover:text-[#00A9CE] hover:border-[#00A9CE] hover:bg-[#00A9CE]/5 cursor-pointer transition-all shrink-0">
            <input id="chat-file-input" type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleDocFileUpload(event)" />
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.375 12.739l-7.693 7.693a4.5 4.5 0 01-6.364-6.364l10.94-10.94A3 3 0 1119.5 7.372L8.552 18.32m.009-.01l-.01.01m5.699-9.941l-7.81 7.81a1.5 1.5 0 002.112 2.13"/></svg>
          </label>

          <input id="chat-input" type="text" autocomplete="off" placeholder="Ask any insurance, disclosure, or document doubt..." class="flex-1 px-4 py-2.5 text-sm rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-[#00A9CE]/30 focus:border-[#00A9CE]" />

          <button type="submit" id="chat-send-btn" class="px-4 py-2.5 rounded-xl bg-[#00A9CE] hover:bg-[#0093b5] active:scale-[0.98] text-white text-sm font-semibold shadow-sm transition-all flex items-center gap-1.5 shrink-0">
            <span>Send</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/></svg>
          </button>
        </form>
        <p class="text-[10.5px] text-slate-400 text-center mt-2">
          Illustrative prototype for the <strong>SBI Life — Promise to Protection</strong> Protection Wallet concept. Underwriting &amp; claim decisions are governed by policy terms, materiality, and IRDAI regulations.
        </p>
      </div>

    </section>
  </main>

  <!-- Hidden canvas for generating realistic sample documents for multimodal testing -->
  <canvas id="sample-doc-canvas" width="640" height="400" class="hidden"></canvas>

  <script>
    // =========================================================================
    // STATE & CONFIGURATION
    // =========================================================================
    const apiKey = ""; // Runtime-provided API key
    const GEMINI_MODEL = "gemini-3-flash-preview";
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${apiKey}`;

    let currentLanguage = "English";
    let chatHistory = [];
    let isBusy = false;

    // Build dynamic system prompt based on selected language
    function getSystemInstruction() {
      return `You are SBI Life's "Promise Right" AI Buying Copilot (part of the "Promise to Protection" Protection Wallet ecosystem).
Your role is to clear customer doubts on the spot while buying life insurance online in India—especially for Gen Z and first-time buyers.

LANGUAGE RULE:
Respond strictly in ${currentLanguage}.
- If English: clear, warm, modern Indian English.
- If Hinglish: natural, friendly Hindi written in Roman script mixed with everyday English financial terms (like "term insurance", "premium", "claim").
- If Hindi: clean, simple, respectful Devanagari Hindi (with common terms like Term Insurance / PAN / ITR easy to understand).

CORE BEHAVIOUR & RULES:
1. Tone: Warm, jargon-free, non-judgmental, reassuring, zero sales pressure.
2. "Why We Ask": Whenever discussing medical conditions (like controlled diabetes), smoking/nicotine (including occasional/social smoking), or income, always briefly explain WHY insurers ask this (fair pricing & protecting the family from claim disputes later).
3. Financial Underwriting: Flag clear mismatches gently (e.g., ₹6L annual income vs ₹2 Cr cover exceeds typical 15x–20x income multipliers; advise realistic cover or proper ITR/income proof).
4. Term vs Savings/ULIP: Clarify neutrally why pure term insurance has ₹0 maturity return (it's pure income replacement, like a seatbelt, which keeps premiums affordable).
5. Document Verification: When an image is uploaded, analyze it carefully and report:
   - **Document Type Detected**
   - **Legibility & Clarity Check**
   - **Underwriting Suitability** (Acceptable / Needs Re-upload / Mismatch Flag)
   - **Exact Next Steps**
6. Regulatory Guardrail: NEVER guarantee policy issuance or claim approval. Where relevant, remind the user that underwriting and claim decisions follow policy terms, materiality, and IRDAI regulations.
7. Formatting: Keep answers concise (under ~150–180 words unless auditing a full form), well-structured with short bullet points and bold key phrases.`;
    }

    // =========================================================================
    // LANGUAGE SELECTOR
    // =========================================================================
    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        currentLanguage = btn.getAttribute('data-lang');
        document.querySelectorAll('.lang-btn').forEach(b => {
          b.classList.remove('bg-white', 'text-[#0B2545]', 'shadow-sm');
          b.classList.add('text-slate-600');
        });
        btn.classList.add('bg-white', 'text-[#0B2545]', 'shadow-sm');
        btn.classList.remove('text-slate-600');
      });
    });

    // =========================================================================
    // READINESS METER & LIVE FORM SIGNALS
    // =========================================================================
    const formInputs = ['f-age', 'f-income', 'f-cover', 'f-occupation', 'f-smoking', 'f-medical'];
    formInputs.forEach(id => {
      document.getElementById(id).addEventListener('input', updateReadinessMeter);
      document.getElementById(id).addEventListener('change', updateReadinessMeter);
    });

    function getFormData() {
      return {
        age: parseInt(document.getElementById('f-age').value, 10) || 24,
        incomeLakhs: parseFloat(document.getElementById('f-income').value) || 8,
        coverCrores: parseFloat(document.getElementById('f-cover').value) || 1,
        occupation: document.getElementById('f-occupation').value,
        smoking: document.getElementById('f-smoking').value,
        medical: document.getElementById('f-medical').value,
      };
    }

    function updateReadinessMeter() {
      const d = getFormData();
      const coverLakhs = d.coverCrores * 100;
      const multiple = d.incomeLakhs > 0 ? coverLakhs / d.incomeLakhs : 0;

      let score = 95;
      let flags = [];

      if (multiple > 25) {
        score -= 40;
        flags.push(`Cover (${d.coverCrores} Cr) is ${Math.round(multiple)}x your ₹${d.incomeLakhs}L income—may trigger financial underwriting review.`);
      } else if (multiple > 20) {
        score -= 15;
        flags.push(`Cover is ${Math.round(multiple)}x income—strong income proof (ITR/Form 16) will be needed.`);
      }

      if (d.medical !== 'None') {
        score -= 10;
        flags.push(`Medical disclosure (${d.medical}) noted—keep recent lab reports/prescriptions handy for smooth underwriting.`);
      }

      if (d.smoking === 'Occasional/Social') {
        score -= 10;
        flags.push(`Social/occasional smoking must be disclosed honestly to avoid future claim disputes.`);
      }

      if (d.occupation === 'Self-Employed') {
        score -= 5;
        flags.push(`Self-employed applicants typically need last 2–3 years' ITR with computation of income.`);
      }

      score = Math.max(25, Math.min(98, score));

      const dot = document.getElementById('readiness-dot');
      const text = document.getElementById('readiness-text');
      const pill = document.getElementById('readiness-pill');
      const signal = document.getElementById('inline-signal');

      if (score >= 80) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
        text.textContent = `Strong (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-emerald-200 bg-emerald-50/70 text-xs font-semibold transition-all';
      } else if (score >= 60) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-500';
        text.textContent = `Needs Clarity (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-amber-200 bg-amber-50/70 text-xs font-semibold transition-all';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#D81E5B]';
        text.textContent = `Action Needed (${score}%)`;
        pill.className = 'flex items-center gap-2 px-3 py-1.5 rounded-full border border-rose-200 bg-rose-50/70 text-xs font-semibold transition-all';
      }

      if (flags.length > 0) {
        signal.classList.remove('hidden');
        if (score < 60) {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-rose-50 border-rose-200 text-rose-800';
        } else {
          signal.className = 'rounded-xl px-3 py-2 text-xs font-medium border bg-amber-50 border-amber-200 text-amber-800';
        }
        signal.textContent = flags[0];
      } else {
        signal.classList.add('hidden');
      }
    }

    // Initialize readiness on load
    updateReadinessMeter();

    // =========================================================================
    // JURY DEMO CASES
    // =========================================================================
    function loadDemoCase(caseKey) {
      if (caseKey === 'rohit') {
        document.getElementById('f-age').value = 36;
        document.getElementById('f-income').value = 14;
        document.getElementById('f-cover').value = 1.5;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'Controlled Diabetes';
      } else if (caseKey === 'aman') {
        document.getElementById('f-age').value = 32;
        document.getElementById('f-income').value = 12;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Occasional/Social';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'sandeep') {
        document.getElementById('f-age').value = 38;
        document.getElementById('f-income').value = 6;
        document.getElementById('f-cover').value = 2;
        document.getElementById('f-occupation').value = 'Self-Employed';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      } else if (caseKey === 'genz') {
        document.getElementById('f-age').value = 24;
        document.getElementById('f-income').value = 8;
        document.getElementById('f-cover').value = 1;
        document.getElementById('f-occupation').value = 'Salaried';
        document.getElementById('f-smoking').value = 'Never';
        document.getElementById('f-medical').value = 'None';
      }
      updateReadinessMeter();
    }

    // =========================================================================
    // GEMINI API CALL WITH EXPONENTIAL BACKOFF
    // =========================================================================
    async function callGeminiAPI(partsArray, retries = 3) {
      const contents = [
        ...chatHistory,
        { role: "user", parts: partsArray }
      ];

      const payload = {
        contents,
        systemInstruction: {
          parts: [{ text: getSystemInstruction() }]
        }
      };

      for (let attempt = 0; attempt <= retries; attempt++) {
        try {
          const response = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const replyText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!replyText) throw new Error("Empty model response");

          // Save text-only summary in history to keep payload lightweight
          const userTextForHistory = partsArray.map(p => p.text || "[Uploaded Document Image]").join(" ");
          chatHistory.push({ role: "user", parts: [{ text: userTextForHistory }] });
          chatHistory.push({ role: "model", parts: [{ text: replyText }] });
          if (chatHistory.length > 16) chatHistory = chatHistory.slice(-16);

          return replyText;
        } catch (err) {
          if (attempt === retries) {
            return "I'm having a brief connection hiccup right now. Please try again in a few seconds—your details are safe!";
          }
          const delay = Math.pow(2, attempt) * 1000;
          await new Promise(res => setTimeout(res, delay));
        }
      }
    }

    // =========================================================================
    // CHAT UI HELPERS & MARKDOWN RENDERER
    // =========================================================================
    function escapeHtml(str) {
      return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function renderMarkdown(md) {
      const lines = escapeHtml(md).split('\n');
      let html = '';
      let inUl = false;

      for (let line of lines) {
        const trimmed = line.trim();
        // Bold & italic
        let formatted = trimmed
          .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
          .replace(/\*(.+?)\*/g, '<em>$1</em>');

        if (/^[-*•]\s+/.test(trimmed)) {
          if (!inUl) { html += '<ul>'; inUl = true; }
          html += `<li>${formatted.replace(/^[-*•]\s+/, '')}</li>`;
        } else {
          if (inUl) { html += '</ul>'; inUl = false; }
          if (trimmed.length > 0) {
            html += `<p>${formatted}</p>`;
          }
        }
      }
      if (inUl) html += '</ul>';
      return html;
    }

    function appendMessage(role, text, imageDataUrl = null) {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = role === 'user' ? 'flex items-start justify-end gap-2.5' : 'flex items-start gap-3';

      if (role === 'user') {
        wrapper.innerHTML = `
          <div class="max-w-[85%] bg-[#0B2545] text-white rounded-2xl rounded-tr-sm px-4 py-3 shadow-sm text-sm">
            ${imageDataUrl ? `<img src="${imageDataUrl}" alt="Uploaded document" class="w-48 max-w-full rounded-lg border border-white/20 mb-2 bg-white" />` : ''}
            <div class="whitespace-pre-wrap leading-relaxed">${escapeHtml(text)}</div>
          </div>
        `;
      } else {
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
          <div class="max-w-[88%] bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm text-sm text-slate-700 chat-md leading-relaxed">
            ${renderMarkdown(text)}
          </div>
        `;
      }

      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
    }

    function showTypingIndicator() {
      const container = document.getElementById('chat-messages');
      const el = document.createElement('div');
      el.id = 'typing-indicator';
      el.className = 'flex items-start gap-3';
      el.innerHTML = `
        <div class="w-8 h-8 rounded-xl bg-[#0B2545] text-[#00A9CE] flex items-center justify-center font-bold text-xs shrink-0 shadow-sm">AI</div>
        <div class="bg-white border border-slate-200/90 rounded-2xl rounded-tl-sm px-4 py-3 shadow-sm flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
          <span class="w-2 h-2 rounded-full bg-[#00A9CE] typing-dot"></span>
        </div>
      `;
      container.appendChild(el);
      container.scrollTop = container.scrollHeight;
    }

    function removeTypingIndicator() {
      const el = document.getElementById('typing-indicator');
      if (el) el.remove();
    }

    function setBusy(state) {
      isBusy = state;
      document.getElementById('chat-send-btn').disabled = state;
      document.getElementById('audit-btn').disabled = state;
    }

    // =========================================================================
    // CHAT ACTIONS
    // =========================================================================
    async function handleUserChatSubmit() {
      if (isBusy) return;
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      await sendTextMessage(text);
    }

    async function sendQuickDoubt(question) {
      if (isBusy) return;
      await sendTextMessage(question);
    }

    async function sendTextMessage(text) {
      setBusy(true);
      appendMessage('user', text);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    async function auditProposalWithAI() {
      if (isBusy) return;
      const d = getFormData();
      const userSummary = `Please audit my online term insurance application details:\n• Age: ${d.age} years\n• Annual Income: ₹${d.incomeLakhs} Lakhs (${d.occupation})\n• Desired Cover: ₹${d.coverCrores} Crores\n• Smoking/Nicotine: ${d.smoking}\n• Pre-existing Conditions: ${d.medical}`;

      const promptForAI = `${userSummary}\n\nCheck for: (1) Financial underwriting fit (income vs cover multiple), (2) Medical or smoking disclosure risks & "why we ask", (3) Exact documents I should keep ready, and (4) Any suitability advice.`;

      setBusy(true);
      appendMessage('user', userSummary);
      showTypingIndicator();

      const reply = await callGeminiAPI([{ text: promptForAI }]);
      removeTypingIndicator();
      appendMessage('model', reply);
      setBusy(false);
    }

    function resetChat() {
      chatHistory = [];
      const container = document.getElementById('chat-messages');
      container.innerHTML = '';
      appendMessage('model', '**Fresh session started!** Ask me any doubt about term insurance disclosures, cover sizing, or upload a document to verify it on the spot.');
    }

    // =========================================================================
    // MULTIMODAL DOCUMENT VERIFICATION (UPLOAD + CANVAS SAMPLE GENERATOR)
    // =========================================================================
    function handleDocFileUpload(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      event.target.value = ''; // allow re-uploading same file

      const reader = new FileReader();
      reader.onload = async (e) => {
        const dataUrl = e.target.result;
        const mimeType = file.type || 'image/png';
        const base64Data = dataUrl.split(',')[1];
        await verifyDocumentWithAI(file.name, dataUrl, base64Data, mimeType);
      };
      reader.readAsDataURL(file);
    }

    async function verifyDocumentWithAI(fileName, dataUrl, base64Data, mimeType) {
      if (isBusy) return;
      setBusy(true);

      // Update preview card on left
      const previewBox = document.getElementById('doc-preview-box');
      const previewImg = document.getElementById('doc-preview-img');
      const previewName = document.getElementById('doc-preview-name');
      const previewStatus = document.getElementById('doc-preview-status');

      previewBox.classList.remove('hidden');
      previewImg.src = dataUrl;
      previewName.textContent = fileName;
      previewStatus.textContent = 'Analyzing document with Promise Right AI...';
      previewStatus.className = 'text-[11px] text-[#00A9CE] font-medium mt-0.5';

      const d = getFormData();
      const userDisplay = `Uploaded document for instant check: ${fileName}`;
      const prompt = `The customer is applying for SBI Life term insurance (Occupation: ${d.occupation}, Declared Income: ₹${d.incomeLakhs}L, Desired Cover: ₹${d.coverCrores} Cr) and uploaded this document image (${fileName}).
Please inspect the image and provide a clear, structured verification:
1. **Document Type Detected**
2. **Legibility & Clarity Check** (is it sharp, readable, complete, or blurry/cropped?)
3. **Underwriting Suitability** (Acceptable / Needs Re-upload / Flagged Mismatch)
4. **Exact Next Steps** (what the customer should do right now)`;

      appendMessage('user', userDisplay, dataUrl);
      showTypingIndicator();

      const reply = await callGeminiAPI([
        { text: prompt },
        { inlineData: { mimeType, data: base64Data } }
      ]);

      removeTypingIndicator();
      appendMessage('model', reply);

      // Update left preview status badge
      const lower = reply.toLowerCase();
      if (lower.includes('blur') || lower.includes('re-upload') || lower.includes('mismatch') || lower.includes('not acceptable') || lower.includes('flag')) {
        previewStatus.textContent = 'Action needed — see AI feedback in chat';
        previewStatus.className = 'text-[11px] text-[#D81E5B] font-semibold mt-0.5';
      } else {
        previewStatus.textContent = 'Verified — see AI summary in chat';
        previewStatus.className = 'text-[11px] text-emerald-600 font-semibold mt-0.5';
      }

      setBusy(false);
    }

    // Generates realistic synthetic test documents on an offscreen canvas
    async function runSampleDocument(type) {
      if (isBusy) return;
      const canvas = document.getElementById('sample-doc-canvas');
      const ctx = canvas.getContext('2d');
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      let fileName = 'sample.png';

      if (type === 'blurry_income') {
        fileName = 'Blurry_Income_Proof_Sample.png';
        ctx.fillStyle = '#f8fafc';
        ctx.fillRect(0, 0, 640, 400);
        ctx.filter = 'blur(4.5px)';
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 24px Inter, sans-serif';
        ctx.fillText('PAYSLIP - OCTOBER 2026', 40, 60);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee: Sandeep Sharma   |   ID: EMP-4482', 40, 110);
        ctx.fillText('Basic Salary: Rs. 32,000   |   HRA: Rs. 12,000', 40, 150);
        ctx.fillText('Net Pay: Rs. 48,500', 40, 195);
        ctx.fillText('Employer: Apex Logistics Pvt Ltd', 40, 240);
        ctx.filter = 'none';
        ctx.fillStyle = 'rgba(216,30,91,0.12)';
        ctx.fillRect(0, 320, 640, 80);
      } else if (type === 'pan_mismatch') {
        fileName = 'PAN_Card_Name_Mismatch_Sample.png';
        // PAN-like card styling
        ctx.fillStyle = '#e0f2fe';
        ctx.fillRect(0, 0, 640, 400);
        ctx.fillStyle = '#0369a1';
        ctx.fillRect(0, 0, 640, 75);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('INCOME TAX DEPARTMENT  •  GOVT. OF INDIA', 40, 46);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 18px Inter, sans-serif';
        ctx.fillText('Permanent Account Number (PAN) Card', 40, 120);
        ctx.font = 'bold 26px monospace';
        ctx.fillText('ABCDE1234F', 40, 165);
        ctx.font = '18px Inter, sans-serif';
        ctx.fillText('Name: ROHIT K. VERMA (Mismatch: Proposal says ROHIT SHARMA)', 40, 225);
        ctx.fillText('Father Name: RAJENDRA VERMA', 40, 265);
        ctx.fillText('DOB: 14/08/1990', 40, 305);
      } else {
        fileName = 'Valid_Salary_Slip_Oct2026.png';
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, 640, 400);
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 4;
        ctx.strokeRect(10, 10, 620, 380);
        ctx.fillStyle = '#0B2545';
        ctx.fillRect(10, 10, 620, 65);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px Inter, sans-serif';
        ctx.fillText('TECHFIN SYSTEMS INDIA PVT. LTD. — PAYSLIP', 32, 50);
        ctx.fillStyle = '#0B2545';
        ctx.font = 'bold 17px Inter, sans-serif';
        ctx.fillText('Pay Period: October 2026   |   Status: Credited', 32, 115);
        ctx.font = '16px Inter, sans-serif';
        ctx.fillStyle = '#334155';
        ctx.fillText('Employee Name: Aarav Mehta (Age 24)', 32, 160);
        ctx.fillText('Designation: Software Analyst   |   PAN: AABCM9981K', 32, 195);
        ctx.fillText('Gross Monthly Earnings: ₹68,500   (Annual CTC: ₹8.2 Lakhs)', 32, 240);
        ctx.fillText('Net Take-Home Pay: ₹63,200   |   PF & TDS Deducted', 32, 275);
        ctx.fillStyle = '#059669';
        ctx.font = 'bold 15px Inter, sans-serif';
        ctx.fillText('✓ Digitally Signed & Verified Payroll Document', 32, 335);
      }

      const dataUrl = canvas.toDataURL('image/png');
      const base64Data = dataUrl.split(',')[1];
      await verifyDocumentWithAI(fileName, dataUrl, base64Data, 'image/png');
    }
  </script>
</body>
</html>
