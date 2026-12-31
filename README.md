<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CROWDROOM — Preview</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = { darkMode: 'class' };
  </script>
  <style>
    :root {
      --bg-primary: #f8fafc;
      --bg-surface: #ffffff;
      --bg-elevated: #f1f5f9;
      --text-primary: #0f172a;
      --text-muted: #64748b;
      --border-subtle: #e2e8f0;
    }
    .dark {
      --bg-primary: #09090b;
      --bg-surface: #111116;
      --bg-elevated: #18181f;
      --text-primary: #f4f4f5;
      --text-muted: #a1a1aa;
      --border-subtle: #27272f;
    }
    body {
      background: var(--bg-primary);
      color: var(--text-primary);
      font-family: Inter, system-ui, -apple-system, sans-serif;
    }
  </style>
</head>
<body class="min-h-screen">
  <div id="app" class="min-h-screen flex flex-col">
    <!-- Top Bar -->
    <header class="sticky top-0 z-30 border-b border-[var(--border-subtle)] bg-[var(--bg-surface)]/90 backdrop-blur">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3">
        <div class="flex items-center gap-3">
          <span class="bg-gradient-to-r from-violet-500 to-blue-500 bg-clip-text text-xl font-extrabold tracking-tight text-transparent">
            CROWDROOM
          </span>
          <span class="hidden sm:inline-block rounded-full border border-violet-500/30 bg-violet-500/10 px-2.5 py-0.5 text-[11px] font-medium text-violet-300">
            Interactive Preview
          </span>
        </div>
        <div class="flex items-center gap-2">
          <button id="roleBtn" class="rounded-lg border border-[var(--border-subtle)] bg-[var(--bg-elevated)] px-3 py-1.5 text-xs font-medium hover:border-violet-500/50">
            Mode: Public Visitor
          </button>
          <button id="themeBtn" class="rounded-lg border border-[var(--border-subtle)] bg-[var(--bg-elevated)] px-3 py-1.5 text-xs font-medium hover:border-blue-500/50">
            Light Theme
          </button>
        </div>
      </div>
    </header>

    <!-- Shell -->
    <div class="mx-auto flex w-full max-w-7xl flex-1">
      <!-- Left Nav -->
      <aside class="hidden w-60 shrink-0 border-r border-[var(--border-subtle)] p-4 md:block">
        <p class="mb-3 px-2 text-[11px] uppercase tracking-wider text-[var(--text-muted)]">Navigation</p>
        <nav id="navList" class="space-y-1 text-sm"></nav>
      </aside>

      <!-- Main Column -->
      <main id="mainView" class="min-w-0 flex-1 p-4 sm:p-6 pb-20 md:pb-8"></main>

      <!-- Right Panel -->
      <aside class="hidden w-72 shrink-0 border-l border-[var(--border-subtle)] p-4 xl:block space-y-4">
        <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
          <h3 class="text-sm font-semibold">Security & Readiness</h3>
          <ul class="mt-2 space-y-1.5 text-xs text-[var(--text-muted)]">
            <li>• RLS enforced on 20+ tables</li>
            <li>• Admin check via <code>admin_roles</code></li>
            <li>• LiveKit: <span class="text-amber-400">503 Guarded</span></li>
            <li>• Paystack: <span class="text-amber-400">Webhook Stub</span></li>
          </ul>
        </div>
        <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
          <h3 class="text-sm font-semibold">Trending Rooms</h3>
          <div class="mt-2 space-y-2 text-xs">
            <button data-tab="rooms" class="w-full rounded-xl bg-[var(--bg-elevated)] p-2.5 text-left hover:ring-1 hover:ring-violet-500/40">
              <div class="font-medium">Creator Stage · Public</div>
              <div class="text-[var(--text-muted)]">142 participants</div>
            </button>
            <button data-tab="live" class="w-full rounded-xl bg-[var(--bg-elevated)] p-2.5 text-left hover:ring-1 hover:ring-blue-500/40">
              <div class="font-medium">Late Night Broadcast</div>
              <div class="text-[var(--text-muted)]">Requires LiveKit secrets</div>
            </button>
          </div>
        </div>
      </aside>
    </div>

    <!-- Mobile Bottom Nav -->
    <nav id="mobileNav" class="fixed bottom-0 inset-x-0 z-30 flex justify-around border-t border-[var(--border-subtle)] bg-[var(--bg-surface)]/95 py-2 md:hidden"></nav>
  </div>

  <script>
    const state = {
      tab: 'feed',
      isAuth: false,
      isDark: true,
      likes: { p1: 28, p2: 64 },
      liked: {},
      messages: [
        { user: 'Ada', text: 'Welcome to the room — public visitors can read, members can post.' },
        { user: 'Tunde', text: 'Testing RLS isolation before wiring Supabase keys.' }
      ],
      posts: [
        { id: 'p1', author: 'Adaeze', handle: '@ada_builds', time: '14m', body: 'Shipped the Crowdroom 3-column shell with electric violet/blue tokens and strict server-side admin checks.', tag: 'Architecture' },
        { id: 'p2', author: 'Crowdroom Stage', handle: '@crowdroom', time: '1h', body: 'Your Crowd. Your Room. Your Stage. Public communities and rooms are open to browse before signing in.', tag: 'Announcement' }
      ]
    };

    const tabs = [
      { id: 'feed', label: 'Home Feed' },
      { id: 'communities', label: 'Communities' },
      { id: 'rooms', label: 'Rooms' },
      { id: 'live', label: 'Live Stage' },
      { id: 'messages', label: 'Messages' },
      { id: 'admin', label: 'Admin' }
    ];

    function renderNav() {
      document.getElementById('navList').innerHTML = tabs.map(t => `
        <button data-tab="${t.id}" class="w-full flex items-center justify-between rounded-xl px-3 py-2 text-left font-medium transition ${
          state.tab === t.id
            ? 'bg-gradient-to-r from-violet-600/20 to-blue-600/15 text-violet-300 border border-violet-500/30'
            : 'text-[var(--text-muted)] hover:bg-[var(--bg-elevated)] hover:text-[var(--text-primary)]'
        }">
          <span>${t.label}</span>
          ${t.id === 'admin' && !state.isAuth ? '<span class="text-[10px] opacity-60">Locked</span>' : ''}
        </button>
      `).join('');

      document.getElementById('mobileNav').innerHTML = tabs.slice(0, 5).map(t => `
        <button data-tab="${t.id}" class="px-2 py-1 text-[11px] font-medium ${
          state.tab === t.id ? 'text-violet-400' : 'text-[var(--text-muted)]'
        }">${t.label.split(' ')[0]}</button>
      `).join('');

      document.querySelectorAll('[data-tab]').forEach(el => {
        el.onclick = () => { state.tab = el.dataset.tab; render(); };
      });
    }

    function renderMain() {
      const el = document.getElementById('mainView');
      if (state.tab === 'feed') {
        el.innerHTML = `
          <div class="mb-5 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h1 class="text-xl font-bold">Home Feed</h1>
              <p class="text-xs text-[var(--text-muted)]">Your Crowd. Your Room. Your Stage.</p>
            </div>
            <span class="rounded-lg bg-[var(--bg-elevated)] px-3 py-1 text-xs text-[var(--text-muted)]">
              ${state.isAuth ? 'Registered Member (Write Enabled)' : 'Public Visitor (Read-Only)'}
            </span>
          </div>

          ${state.isAuth ? `
            <div class="mb-5 rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
              <textarea id="postInput" rows="2" placeholder="Share an update with your crowd..." class="w-full rounded-xl border border-[var(--border-subtle)] bg-[var(--bg-elevated)] p-3 text-sm outline-none focus:border-violet-500"></textarea>
              <div class="mt-3 flex justify-end">
                <button id="publishBtn" class="rounded-xl bg-gradient-to-r from-violet-600 to-blue-600 px-4 py-2 text-xs font-semibold text-white hover:opacity-95">Publish Post</button>
              </div>
            </div>
          ` : `
            <div class="mb-5 flex items-center justify-between rounded-2xl border border-violet-500/30 bg-violet-500/10 p-4 text-xs">
              <span>Sign in to publish posts, join private rooms, or send messages.</span>
              <button id="quickSignIn" class="rounded-lg bg-violet-600 px-3 py-1.5 font-semibold text-white">Switch to Member</button>
            </div>
          `}

          <div class="space-y-4">
            ${state.posts.map(p => `
              <article class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
                <div class="flex items-center justify-between">
                  <div>
                    <span class="font-semibold text-sm">${p.author}</span>
                    <span class="ml-1.5 text-xs text-[var(--text-muted)]">${p.handle} · ${p.time}</span>
                  </div>
                  <span class="rounded-md bg-[var(--bg-elevated)] px-2 py-0.5 text-[11px] text-blue-400">${p.tag}</span>
                </div>
                <p class="mt-2.5 text-sm leading-relaxed">${p.body}</p>
                <div class="mt-4 flex items-center gap-4 text-xs text-[var(--text-muted)]">
                  <button data-like="${p.id}" class="rounded-lg px-2.5 py-1 hover:bg-[var(--bg-elevated)] ${state.liked[p.id] ? 'text-violet-400 font-semibold' : ''}">
                    ♥ ${state.likes[p.id] ?? 0}
                  </button>
                  <span>${state.isAuth ? 'Reply unlocked' : 'Sign in to reply'}</span>
                </div>
              </article>
            `).join('')}
          </div>
        `;

        document.getElementById('quickSignIn')?.addEventListener('click', () => { state.isAuth = true; render(); });
        document.getElementById('publishBtn')?.addEventListener('click', () => {
          const val = document.getElementById('postInput').value.trim();
          if (!val) return;
          const id = 'p' + (state.posts.length + 1);
          state.posts.unshift({ id, author: 'You', handle: '@member', time: 'now', body: val, tag: 'Member' });
          state.likes[id] = 0;
          render();
        });
        document.querySelectorAll('[data-like]').forEach(btn => {
          btn.onclick = () => {
            if (!state.isAuth) return alert('Public visitors must sign in to like posts.');
            const id = btn.dataset.like;
            state.liked[id] = !state.liked[id];
            state.likes[id] += state.liked[id] ? 1 : -1;
            render();
          };
        });
      } else if (state.tab === 'rooms') {
        el.innerHTML = `
          <h1 class="text-xl font-bold mb-1">Public Rooms</h1>
          <p class="text-xs text-[var(--text-muted)] mb-4">Simulated Supabase Realtime room_messages stream.</p>
          <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
            <div class="space-y-2.5 max-h-72 overflow-y-auto mb-4">
              ${state.messages.map(m => `
                <div class="rounded-xl bg-[var(--bg-elevated)] px-3 py-2 text-sm">
                  <span class="font-semibold text-violet-400">${m.user}:</span> ${m.text}
                </div>
              `).join('')}
            </div>
            <div class="flex gap-2">
              <input id="roomMsg" ${state.isAuth ? '' : 'disabled'} placeholder="${state.isAuth ? 'Send a message to the room...' : 'Sign in to chat in rooms'}" class="flex-1 rounded-xl border border-[var(--border-subtle)] bg-[var(--bg-elevated)] px-3 py-2 text-sm outline-none disabled:opacity-60" />
              <button id="sendRoomMsg" ${state.isAuth ? '' : 'disabled'} class="rounded-xl bg-gradient-to-r from-violet-600 to-blue-600 px-4 py-2 text-xs font-semibold text-white disabled:opacity-40">Send</button>
            </div>
          </div>
        `;
        document.getElementById('sendRoomMsg')?.addEventListener('click', () => {
          const input = document.getElementById('roomMsg');
          const txt = input.value.trim();
          if (!txt) return;
          state.messages.push({ user: 'You', text: txt });
          render();
        });
      } else if (state.tab === 'live') {
        el.innerHTML = `
          <h1 class="text-xl font-bold mb-1">Live Stage</h1>
          <p class="text-xs text-[var(--text-muted)] mb-4">Guarded LiveKit integration state.</p>
          <div class="rounded-2xl border border-amber-500/40 bg-amber-500/10 p-6">
            <div class="text-sm font-semibold text-amber-300">503 — LiveKit Credentials Not Configured</div>
            <p class="mt-2 text-xs text-[var(--text-muted)] leading-relaxed">
              CROWDROOM never fakes a live broadcast when credentials are absent. Set <code>LIVEKIT_URL</code>,
              <code>LIVEKIT_API_KEY</code>, and <code>LIVEKIT_API_SECRET</code> in Supabase Edge Function secrets to enable
              server-issued tokens.
            </p>
          </div>
        `;
      } else if (state.tab === 'communities') {
        el.innerHTML = `
          <h1 class="text-xl font-bold mb-4">Communities</h1>
          <div class="grid gap-4 sm:grid-cols-2">
            <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
              <div class="flex items-center justify-between"><h2 class="font-semibold">Builders & Founders</h2><span class="text-[11px] text-emerald-400">Public</span></div>
              <p class="mt-1.5 text-xs text-[var(--text-muted)]">Architecture, shipping checklists, and product launches.</p>
            </div>
            <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-4">
              <div class="flex items-center justify-between"><h2 class="font-semibold">Inner Circle</h2><span class="text-[11px] text-violet-400">Private · RLS</span></div>
              <p class="mt-1.5 text-xs text-[var(--text-muted)]">Membership verified server-side via <code>is_community_member()</code>.</p>
            </div>
          </div>
        `;
      } else if (state.tab === 'messages') {
        el.innerHTML = `
          <h1 class="text-xl font-bold mb-2">Private Messaging</h1>
          <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-5 text-sm">
            ${state.isAuth
              ? 'Conversation isolation active via <code>is_conversation_member(id, auth.uid())</code>.'
              : 'Authentication required. Anonymous visitors cannot read private conversations.'}
          </div>
        `;
      } else {
        el.innerHTML = `
          <h1 class="text-xl font-bold mb-2">Admin Dashboard</h1>
          <div class="rounded-2xl border border-[var(--border-subtle)] bg-[var(--bg-surface)] p-5 text-sm">
            ${state.isAuth
              ? 'Authenticated preview shell. Production access requires a row in <code>admin_roles</code>—never a profile flag.'
              : '403 Protected Route: Sign in and hold server-verified <code>admin_roles</code> privileges.'}
          </div>
        `;
      }
    }

    function render() {
      document.documentElement.classList.toggle('dark', state.isDark);
      document.getElementById('themeBtn').textContent = state.isDark ? 'Light Theme' : 'Dark Theme';
      document.getElementById('roleBtn').textContent = state.isAuth ? 'Mode: Registered User' : 'Mode: Public Visitor';
      renderNav();
      renderMain();
    }

    document.getElementById('themeBtn').onclick = () => { state.isDark = !state.isDark; render(); };
    document.getElementById('roleBtn').onclick = () => { state.isAuth = !state.isAuth; render(); };

    render();
  </script>
</body>
</html>
