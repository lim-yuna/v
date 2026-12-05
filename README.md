Here is the complete `htdocs/messages.html` followed by the remaining dedicated pages (`explore.html`, `showcase.html`, `notifications.html`, `bookmarks.html`, and `studio.html`).

---

### 1. `htdocs/messages.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Encrypted Messages — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 flex border-r border-zinc-200 dark:border-zinc-800 h-screen overflow-hidden">
            <div class="w-72 border-r border-zinc-200 dark:border-zinc-800 flex flex-col shrink-0">
                <div class="p-4 border-b border-zinc-200 dark:border-zinc-800 space-y-2">
                    <div class="flex items-center justify-between">
                        <h1 class="font-bold text-base flex items-center gap-1.5"><i class="ph-fill ph-lock-simple text-emerald-500"></i> E2E Chat</h1>
                    </div>
                    <input id="chat-new-user" placeholder="Start chat by @username..." onkeydown="if(event.key==='Enter') ChatPage.openThread(this.value.replace(/^@/,'').trim())" class="w-full px-3 py-1.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-xs outline-none">
                </div>
                <div id="conv-list" class="flex-1 overflow-y-auto divide-y divide-zinc-100 dark:divide-zinc-900"></div>
            </div>

            <div class="flex-1 flex flex-col min-w-0">
                <div id="chat-header" class="p-4 border-b border-zinc-200 dark:border-zinc-800 text-sm font-semibold text-zinc-500">Select a creator to start an end-to-end encrypted conversation</div>
                <div id="chat-messages" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
                <div id="chat-composer" class="hidden p-3 border-t border-zinc-200 dark:border-zinc-800 space-y-2">
                    <div id="chat-media-preview" class="flex gap-2 flex-wrap"></div>
                    <div class="flex items-center gap-1">
                        <button type="button" onclick="ChatPage.fmt('**','**')" title="Bold" class="p-1.5 rounded hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-text-b"></i></button>
                        <button type="button" onclick="ChatPage.fmt('*','*')" title="Italic" class="p-1.5 rounded hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-text-italic"></i></button>
                        <button type="button" onclick="ChatPage.fmt('`','`')" title="Code" class="p-1.5 rounded hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-code"></i></button>
                        <label title="Upload Image" class="cursor-pointer p-1.5 rounded hover:bg-flinch-500/10 text-flinch-500"><i class="ph ph-image"></i><input type="file" accept="image/*" class="hidden" onchange="ChatPage.upload(this)"></label>
                        <label title="Upload Video" class="cursor-pointer p-1.5 rounded hover:bg-flinch-500/10 text-flinch-500"><i class="ph ph-video-camera"></i><input type="file" accept="video/mp4,video/webm,video/quicktime" class="hidden" onchange="ChatPage.upload(this)"></label>
                    </div>
                    <div class="flex gap-2 items-end">
                        <textarea id="chat-input" rows="2" placeholder="Encrypted message (drag/paste images or video)..." class="flex-1 px-3.5 py-2 rounded-2xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none resize-none"></textarea>
                        <button onclick="ChatPage.send()" class="px-5 py-2.5 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white text-sm font-semibold">Send</button>
                    </div>
                </div>
            </div>
        </main>
    </div>
    <div id="toast-root" class="fixed bottom-5 right-5 z-50 space-y-2"></div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const ChatPage = {
            peer: null,
            pendingMedia: [],
            pollTimer: null,
            async init() {
                const ok = await FlinchShell.boot('messages', true);
                if (!ok) return;
                await this.loadConversations();
                const to = new URLSearchParams(window.location.search).get('to');
                if (to) await this.openThread(to);
                const ta = document.getElementById('chat-input');
                FlinchShell.bindDropAndPaste(ta, (res) => {
                    this.pendingMedia.push(res.url);
                    this.renderPendingMedia();
                });
                ta.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter' && !e.shiftKey) {
                        e.preventDefault();
                        this.send();
                    }
                });
            },
            b64Encode(buf) {
                const bytes = new Uint8Array(buf);
                let binary = '';
                for (let i = 0; i < bytes.length; i++) {
                    binary += String.fromCharCode(bytes[i]);
                }
                return btoa(binary);
            },
            b64Decode(str) {
                const bin = atob(str);
                const bytes = new Uint8Array(bin.length);
                for (let i = 0; i < bin.length; i++) {
                    bytes[i] = bin.charCodeAt(i);
                }
                return bytes;
            },
            async deriveAesKey(peerPubJwkStr) {
                const myPrivStr = localStorage.getItem(`flinch_e2e_priv_${FlinchShell.state.user.id}`);
                const myPriv = await crypto.subtle.importKey('jwk', JSON.parse(myPrivStr), { name: 'ECDH', namedCurve: 'P-256' }, false, ['deriveKey']);
                const peerPub = await crypto.subtle.importKey('jwk', JSON.parse(peerPubJwkStr), { name: 'ECDH', namedCurve: 'P-256' }, false, []);
                return crypto.subtle.deriveKey({ name: 'ECDH', public: peerPub }, myPriv, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
            },
            async encryptPayload(obj, peerPubStr) {
                const aes = await this.deriveAesKey(peerPubStr);
                const iv = crypto.getRandomValues(new Uint8Array(12));
                const encoded = new TextEncoder().encode(JSON.stringify(obj));
                const cipher = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, aes, encoded);
                return { ciphertext: this.b64Encode(cipher), iv: this.b64Encode(iv) };
            },
            async decryptMessage(m) {
                try {
                    const isMine = m.sender_id === FlinchShell.state.user.id;
                    const peerPubStr = isMine ? m.recipient_public_key : m.sender_public_key;
                    const aes = await this.deriveAesKey(peerPubStr);
                    const plain = await crypto.subtle.decrypt({ name: 'AES-GCM', iv: this.b64Decode(m.iv) }, aes, this.b64Decode(m.ciphertext));
                    return JSON.parse(new TextDecoder().decode(plain));
                } catch (e) {
                    return { text: '[Encrypted with another device key]', media: [] };
                }
            },
            async loadConversations() {
                const data = await FlinchShell.api('/messages/conversations');
                const box = document.getElementById('conv-list');
                box.innerHTML = data.conversations.map((c) => `
                    <button onclick="ChatPage.openThread('${FlinchShell.esc(c.peer.username)}')" class="w-full p-3.5 text-left hover:bg-zinc-100 dark:hover:bg-zinc-900 flex items-center gap-3">
                        ${FlinchShell.avatarHtml(c.peer.avatar_url, c.peer.display_name, 'w-10 h-10')}
                        <div class="min-w-0 flex-1">
                            <div class="font-bold text-sm truncate">${FlinchShell.esc(c.peer.display_name)}${FlinchShell.verifiedBadge(c.peer.is_verified, c.peer.verification_tier)}</div>
                            <div class="text-xs text-zinc-500 truncate">@${FlinchShell.esc(c.peer.username)}</div>
                        </div>
                        ${c.unread_count > 0 ? `<span class="px-2 py-0.5 rounded-full bg-flinch-500 text-white text-[10px] font-bold">${c.unread_count}</span>` : ''}
                    </button>`).join('') || '<div class="p-6 text-xs text-zinc-500 text-center">No conversations yet.</div>';
            },
            async openThread(username) {
                if (!username) return;
                try {
                    const data = await FlinchShell.api(`/messages/thread/${encodeURIComponent(username)}`);
                    this.peer = data.peer;
                    document.getElementById('chat-header').innerHTML = `
                        <div class="flex items-center justify-between">
                            <a href="/@${FlinchShell.esc(this.peer.username)}" class="flex items-center gap-2.5 text-zinc-900 dark:text-white">
                                ${FlinchShell.avatarHtml(this.peer.avatar_url, this.peer.display_name, 'w-8 h-8')}
                                <span>${FlinchShell.esc(this.peer.display_name)}${FlinchShell.verifiedBadge(this.peer.is_verified, this.peer.verification_tier)}</span>
                            </a>
                            <span class="text-xs text-emerald-500 flex items-center gap-1"><i class="ph-fill ph-shield-check"></i> End-to-End Encrypted</span>
                        </div>`;
                    if (!this.peer.e2e_public_key) {
                        document.getElementById('chat-composer').classList.add('hidden');
                        document.getElementById('chat-messages').innerHTML = '<div class="p-8 text-center text-sm text-zinc-500">This creator has not initialized their end-to-end encryption key yet. They need to sign in once to receive encrypted messages.</div>';
                        return;
                    }
                    document.getElementById('chat-composer').classList.remove('hidden');
                    await this.renderMessages(data.messages);
                    clearInterval(this.pollTimer);
                    this.pollTimer = setInterval(() => this.refreshThread(), 4000);
                } catch (e) {
                    FlinchShell.toast(e.message, true);
                }
            },
            async refreshThread() {
                if (!this.peer) return;
                try {
                    const data = await FlinchShell.api(`/messages/thread/${encodeURIComponent(this.peer.username)}`);
                    await this.renderMessages(data.messages);
                } catch (e) {}
            },
            async renderMessages(messages) {
                const box = document.getElementById('chat-messages');
                const items = [];
                for (const m of messages) {
                    const dec = await this.decryptMessage(m);
                    const isMine = m.sender_id === FlinchShell.state.user.id;
                    const mediaHtml = (dec.media || []).length
                        ? `<div class="space-y-1.5 mt-1.5">${dec.media.map((u) => FlinchShell.isVideoUrl(u)
                            ? `<video src="${FlinchShell.esc(u)}" controls playsinline class="rounded-xl max-h-56 w-full bg-black"></video>`
                            : `<img src="${FlinchShell.esc(u)}" class="rounded-xl max-h-56 object-cover">`).join('')}</div>`
                        : '';
                    items.push(`
                        <div class="flex ${isMine ? 'justify-end' : 'justify-start'}">
                            <div class="max-w-md px-4 py-2.5 rounded-2xl text-sm ${isMine ? 'bg-flinch-500 text-white' : 'bg-zinc-100 dark:bg-zinc-900 text-zinc-900 dark:text-zinc-100'}">
                                ${dec.text ? `<div class="whitespace-pre-wrap break-words">${FlinchShell.formatRichText(dec.text)}</div>` : ''}
                                ${mediaHtml}
                                <div class="text-[10px] opacity-70 mt-1 text-right">${FlinchShell.esc(m.created_at)}</div>
                            </div>
                        </div>`);
                }
                box.innerHTML = items.join('') || '<div class="text-center text-xs text-zinc-500 py-10">No messages yet. Say hello securely!</div>';
                box.scrollTop = box.scrollHeight;
            },
            fmt(before, after) {
                FlinchShell.insertTextFormat(document.getElementById('chat-input'), before, after);
            },
            async upload(input) {
                if (!input.files?.[0]) return;
                try {
                    FlinchShell.toast('Uploading media...');
                    const res = await FlinchShell.uploadFile(input.files[0]);
                    this.pendingMedia.push(res.url);
                    this.renderPendingMedia();
                } catch (e) {
                    FlinchShell.toast(e.message, true);
                }
                input.value = '';
            },
            renderPendingMedia() {
                const box = document.getElementById('chat-media-preview');
                box.innerHTML = this.pendingMedia.map((u, i) => `
                    <div class="relative">
                        ${FlinchShell.isVideoUrl(u)
                            ? `<video src="${FlinchShell.esc(u)}" class="h-16 rounded-lg bg-black"></video>`
                            : `<img src="${FlinchShell.esc(u)}" class="h-16 rounded-lg object-cover">`}
                        <button onclick="ChatPage.removeMedia(${i})" class="absolute -top-1.5 -right-1.5 w-4 h-4 rounded-full bg-black text-white text-[10px] flex items-center justify-center">&times;</button>
                    </div>`).join('');
            },
            removeMedia(i) {
                this.pendingMedia.splice(i, 1);
                this.renderPendingMedia();
            },
            async send() {
                if (!this.peer || !this.peer.e2e_public_key) return;
                const ta = document.getElementById('chat-input');
                const text = ta.value.trim();
                if (!text && !this.pendingMedia.length) return;

                try {
                    const myPubStr = localStorage.getItem(`flinch_e2e_pub_${FlinchShell.state.user.id}`);
                    const encrypted = await this.encryptPayload({ text, media: this.pendingMedia }, this.peer.e2e_public_key);
                    await FlinchShell.api('/messages', {
                        method: 'POST',
                        body: JSON.stringify({
                            recipient_id: this.peer.id,
                            ciphertext: encrypted.ciphertext,
                            iv: encrypted.iv,
                            sender_public_key: myPubStr,
                            recipient_public_key: this.peer.e2e_public_key,
                        }),
                    });
                    ta.value = '';
                    this.pendingMedia = [];
                    this.renderPendingMedia();
                    await this.refreshThread();
                    await this.loadConversations();
                } catch (e) {
                    FlinchShell.toast(e.message, true);
                }
            }
        };
        document.addEventListener('DOMContentLoaded', () => ChatPage.init());
    </script>
</body>
</html>
```

---

### 2. `htdocs/explore.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Explore Creators & Tags — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 space-y-3">
                <div class="relative">
                    <i class="ph ph-magnifying-glass absolute left-4 top-3 text-zinc-400"></i>
                    <input id="explore-input" type="text" autocomplete="off" placeholder="Search creators, #tags, projects, updates..." class="w-full bg-zinc-100 dark:bg-zinc-900 rounded-full pl-11 pr-4 py-2.5 text-sm outline-none focus:ring-2 focus:ring-flinch-500">
                    <div id="explore-suggestions" class="hidden absolute left-0 right-0 mt-1.5 bg-white dark:bg-zinc-950 border border-zinc-200 dark:border-zinc-800 rounded-2xl shadow-xl overflow-hidden z-30"></div>
                </div>
                <div id="trending-tags" class="flex gap-2 overflow-x-auto pb-1"></div>
            </div>

            <div id="explore-results"></div>
        </main>
        <div id="shell-right"></div>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const ExplorePage = {
            q: '',
            tag: '',
            sugTimer: null,
            async init() {
                await FlinchShell.boot('explore');
                const params = new URLSearchParams(window.location.search);
                this.q = params.get('q') || '';
                this.tag = params.get('tag') || '';
                const input = document.getElementById('explore-input');
                input.value = this.q;

                this.bindAutocomplete(input);
                await this.load();
                window.addEventListener('flinch:refresh', () => this.load());
            },
            bindAutocomplete(input) {
                const box = document.getElementById('explore-suggestions');
                const fetchSug = async (val) => {
                    try {
                        const data = await FlinchShell.api(`/explore/suggestions?q=${encodeURIComponent(val)}`);
                        if (!data.suggestions.length) {
                            box.classList.add('hidden');
                            return;
                        }
                        box.innerHTML = data.suggestions.map((s) => `
                            <button type="button" onclick="ExplorePage.applyQuery('${FlinchShell.esc(s.keyword)}')" class="w-full flex items-center justify-between px-4 py-2.5 text-sm text-left hover:bg-zinc-100 dark:hover:bg-zinc-900">
                                <span class="flex items-center gap-2"><i class="ph ph-trend-up text-flinch-500"></i>${FlinchShell.esc(s.keyword)}</span>
                                <span class="text-xs text-zinc-400">${s.hits} searches</span>
                            </button>`).join('');
                        box.classList.remove('hidden');
                    } catch (e) {}
                };
                input.addEventListener('focus', () => fetchSug(input.value.trim()));
                input.addEventListener('input', () => {
                    clearTimeout(this.sugTimer);
                    this.sugTimer = setTimeout(() => fetchSug(input.value.trim()), 180);
                });
                input.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        box.classList.add('hidden');
                        this.applyQuery(input.value.trim());
                    }
                });
                document.addEventListener('click', (e) => {
                    if (!box.contains(e.target) && e.target !== input) box.classList.add('hidden');
                });
            },
            applyQuery(q) {
                this.q = q;
                this.tag = '';
                document.getElementById('explore-input').value = q;
                document.getElementById('explore-suggestions').classList.add('hidden');
                this.load();
            },
            applyTag(tag) {
                this.tag = this.tag === tag ? '' : tag;
                this.load();
            },
            async load() {
                const box = document.getElementById('explore-results');
                box.innerHTML = FlinchShell.skeletonPostsHtml(4);
                try {
                    const data = await FlinchShell.api(`/explore?q=${encodeURIComponent(this.q)}&tag=${encodeURIComponent(this.tag)}`);
                    const tagsEl = document.getElementById('trending-tags');
                    tagsEl.innerHTML = (data.trending_tags || []).map((t) => `
                        <button onclick="ExplorePage.applyTag('${FlinchShell.esc(t.tag)}')" class="px-3 py-1 rounded-full text-xs font-medium shrink-0 ${this.tag === t.tag ? 'bg-flinch-500 text-white' : 'bg-zinc-100 dark:bg-zinc-900 text-zinc-600 dark:text-zinc-400'}">
                            #${FlinchShell.esc(t.tag)} (${t.count})
                        </button>`).join('');

                    let html = '';
                    if (data.creators.length) {
                        html += '<div class="px-4 py-2.5 text-xs font-bold uppercase tracking-wider text-zinc-500 border-b border-zinc-200 dark:border-zinc-800">Creators</div>';
                        html += data.creators.map((c) => `
                            <a href="/@${FlinchShell.esc(c.username)}" class="flex items-center justify-between p-4 border-b border-zinc-200 dark:border-zinc-800 hover:bg-zinc-50 dark:hover:bg-zinc-950">
                                <div class="flex items-center gap-3 min-w-0">
                                    ${FlinchShell.avatarHtml(c.avatar_url, c.display_name)}
                                    <div class="min-w-0">
                                        <div class="font-bold text-sm truncate">${FlinchShell.esc(c.display_name)}${FlinchShell.verifiedBadge(c.is_verified, c.verification_tier)}</div>
                                        <div class="text-xs text-zinc-500 truncate">@${FlinchShell.esc(c.username)} · ${FlinchShell.esc(c.creator_role)} · ${c.followers_count} followers</div>
                                    </div>
                                </div>
                            </a>`).join('');
                    }
                    if (data.projects.length) {
                        html += '<div class="px-4 py-2.5 text-xs font-bold uppercase tracking-wider text-zinc-500 border-b border-zinc-200 dark:border-zinc-800">Featured Projects</div>';
                        html += `<div class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-4 border-b border-zinc-200 dark:border-zinc-800">${data.projects.map(FlinchShell.renderProjectCard).join('')}</div>`;
                    }
                    if (data.posts.length) {
                        html += '<div class="px-4 py-2.5 text-xs font-bold uppercase tracking-wider text-zinc-500 border-b border-zinc-200 dark:border-zinc-800">Updates</div>';
                        html += data.posts.map(FlinchShell.renderPostCard).join('');
                    }
                    box.innerHTML = html || '<div class="p-10 text-center text-sm text-zinc-500">No creators, projects, or posts matched your search.</div>';
                } catch (e) {
                    box.innerHTML = `<div class="p-8 text-sm text-red-500">${FlinchShell.esc(e.message)}</div>`;
                }
            }
        };
        document.addEventListener('DOMContentLoaded', () => ExplorePage.init());
    </script>
</body>
</html>
```

---

### 3. `htdocs/showcase.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creator Showcase — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 space-y-3">
                <div class="flex items-center justify-between">
                    <h1 class="text-lg font-bold">Creator Showcase</h1>
                    <a href="/studio#new-project" class="px-3.5 py-1.5 rounded-full bg-flinch-500 text-white text-xs font-semibold">+ Publish Project</a>
                </div>
                <div id="discipline-bar" class="flex gap-2 overflow-x-auto pb-1"></div>
            </div>
            <div id="showcase-body"></div>
        </main>
        <div id="shell-right"></div>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const ShowcasePage = {
            discipline: '',
            disciplines: ['', 'Designer', 'Artist', 'Actor', 'Filmmaker', '3D Creator', 'Photographer', 'Musician', 'Writer'],
            async init() {
                await FlinchShell.boot('showcase');
                const params = new URLSearchParams(window.location.search);
                const slug = params.get('project');
                this.renderBar();
                if (slug) {
                    await this.loadDetail(slug);
                } else {
                    await this.loadGrid();
                }
                window.addEventListener('flinch:refresh', () => slug ? this.loadDetail(slug) : this.loadGrid());
            },
            renderBar() {
                document.getElementById('discipline-bar').innerHTML = this.disciplines.map((d) => `
                    <button onclick="ShowcasePage.setDiscipline('${d}')" class="px-3 py-1 rounded-full text-xs font-medium shrink-0 ${this.discipline === d ? 'bg-zinc-900 dark:bg-white text-white dark:text-black' : 'bg-zinc-100 dark:bg-zinc-900 text-zinc-600 dark:text-zinc-400'}">${d || 'All'}</button>
                `).join('');
            },
            setDiscipline(d) {
                this.discipline = d;
                history.replaceState(null, '', '/showcase');
                this.renderBar();
                this.loadGrid();
            },
            async loadGrid() {
                const box = document.getElementById('showcase-body');
                box.innerHTML = FlinchShell.skeletonPostsHtml(3);
                try {
                    const data = await FlinchShell.api(`/projects?discipline=${encodeURIComponent(this.discipline)}`);
                    box.innerHTML = data.projects.length
                        ? `<div class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-4">${data.projects.map(FlinchShell.renderProjectCard).join('')}</div>`
                        : '<div class="p-10 text-center text-sm text-zinc-500">No projects found in this discipline.</div>';
                } catch (e) {
                    box.innerHTML = `<div class="p-8 text-sm text-red-500">${FlinchShell.esc(e.message)}</div>`;
                }
            },
            async loadDetail(slug) {
                const box = document.getElementById('showcase-body');
                box.innerHTML = FlinchShell.skeletonPostsHtml(2);
                try {
                    const data = await FlinchShell.api(`/projects/${encodeURIComponent(slug)}`);
                    const pr = data.project;
                    box.innerHTML = `
                        <div class="p-5 space-y-5">
                            <a href="/showcase" class="inline-flex items-center gap-1.5 text-xs font-semibold text-flinch-500 hover:underline"><i class="ph ph-arrow-left"></i> Back to Showcase</a>
                            ${pr.cover_url ? `<img src="${FlinchShell.esc(pr.cover_url)}" class="w-full max-h-96 object-cover rounded-2xl border border-zinc-200 dark:border-zinc-800">` : ''}
                            <div>
                                <div class="text-xs font-semibold text-flinch-500">${FlinchShell.esc(pr.discipline)} · ${pr.views_count} views</div>
                                <h2 class="text-2xl font-bold mt-1">${FlinchShell.esc(pr.title)}</h2>
                                <a href="/@${FlinchShell.esc(pr.username)}" class="inline-flex items-center gap-2 mt-2 text-sm">
                                    ${FlinchShell.avatarHtml(pr.avatar_url, pr.display_name, 'w-7 h-7')}
                                    <span class="font-semibold">${FlinchShell.esc(pr.display_name)}${FlinchShell.verifiedBadge(pr.is_verified, pr.verification_tier)}</span>
                                </a>
                            </div>
                            <p class="text-sm leading-relaxed whitespace-pre-wrap">${FlinchShell.esc(pr.description || pr.summary)}</p>
                            ${pr.external_url ? `<a href="${FlinchShell.esc(pr.external_url)}" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-full bg-zinc-900 dark:bg-white text-white dark:text-black text-xs font-semibold">View Live Project <i class="ph ph-arrow-up-right"></i></a>` : ''}
                            <div class="flex items-center gap-5 pt-3 border-t border-zinc-200 dark:border-zinc-800 text-sm text-zinc-500">
                                <button onclick="FlinchShell.quickAction('like', '${pr.id}', 'project')" class="flex items-center gap-1.5 ${pr.is_liked ? 'text-rose-500' : ''}"><i class="${pr.is_liked ? 'ph-fill' : 'ph'} ph-heart text-lg"></i> ${pr.likes_count}</button>
                                <button onclick="FlinchShell.quickAction('bookmark', '${pr.id}', 'project')" class="flex items-center gap-1.5 ${pr.is_bookmarked ? 'text-flinch-500' : ''}"><i class="${pr.is_bookmarked ? 'ph-fill' : 'ph'} ph-bookmark-simple text-lg"></i> Save</button>
                            </div>
                            <div class="pt-4 border-t border-zinc-200 dark:border-zinc-800 space-y-3">
                                <h3 class="font-bold text-sm">Critiques & Comments (${data.comments.length})</h3>
                                <div class="space-y-2.5">
                                    ${data.comments.map((cm) => `
                                        <div class="p-3 rounded-xl bg-zinc-50 dark:bg-zinc-950 text-xs">
                                            <a href="/@${FlinchShell.esc(cm.username)}" class="font-bold hover:underline">${FlinchShell.esc(cm.display_name)}</a>
                                            <p class="mt-1 text-zinc-700 dark:text-zinc-300">${FlinchShell.esc(cm.content)}</p>
                                        </div>`).join('') || '<div class="text-xs text-zinc-500">No comments yet.</div>'}
                                </div>
                                ${FlinchShell.state.user ? `
                                    <div class="flex gap-2">
                                        <input id="proj-comment" placeholder="Share constructive feedback..." class="flex-1 px-4 py-2 rounded-full bg-zinc-100 dark:bg-zinc-900 text-xs outline-none">
                                        <button onclick="ShowcasePage.addComment('${pr.id}', '${FlinchShell.esc(pr.slug)}')" class="px-4 py-2 rounded-full bg-flinch-500 text-white text-xs font-semibold">Post</button>
                                    </div>` : '<a href="/login" class="inline-block text-xs text-flinch-500 hover:underline">Sign in to comment</a>'}
                            </div>
                        </div>`;
                } catch (e) {
                    box.innerHTML = `<div class="p-8 text-sm text-red-500">${FlinchShell.esc(e.message)}</div>`;
                }
            },
            async addComment(id, slug) {
                const input = document.getElementById('proj-comment');
                const content = input.value.trim();
                if (!content) return;
                await FlinchShell.api(`/projects/${id}/comments`, { method: 'POST', body: JSON.stringify({ content }) });
                this.loadDetail(slug);
            }
        };
        document.addEventListener('DOMContentLoaded', () => ShowcasePage.init());
    </script>
</body>
</html>
```

---

### 4. `htdocs/notifications.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Notifications — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 flex items-center justify-between">
                <h1 class="font-bold text-lg">Notifications</h1>
                <button onclick="NotifPage.markAll()" class="text-xs font-semibold text-flinch-500 hover:underline">Mark all read</button>
            </div>
            <div id="notif-list"></div>
        </main>
        <div id="shell-right"></div>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const NotifPage = {
            iconMap: {
                like: 'ph-heart text-rose-500',
                repost: 'ph-repeat text-emerald-500',
                reply: 'ph-chat-circle text-flinch-500',
                comment: 'ph-chat-text text-flinch-500',
                follow: 'ph-user-plus text-purple-500',
                new_post: 'ph-sparkle text-amber-500',
                security: 'ph-shield-warning text-orange-500',
                message: 'ph-lock-simple text-emerald-500',
                verification: 'ph-seal-check text-flinch-500',
                system: 'ph-bell-ringing text-flinch-500',
            },
            async init() {
                const ok = await FlinchShell.boot('notifications', true);
                if (!ok) return;
                await this.load();
            },
            async load() {
                const box = document.getElementById('notif-list');
                box.innerHTML = FlinchShell.skeletonPostsHtml(4);
                try {
                    const data = await FlinchShell.api('/notifications');
                    box.innerHTML = data.notifications.length ? data.notifications.map((n) => {
                        const ic = this.iconMap[n.type] || 'ph-bell text-zinc-400';
                        const href = n.type === 'message' && n.entity_id ? `/messages?to=${encodeURIComponent(n.entity_id)}` : (n.actor_username ? `/@${FlinchShell.esc(n.actor_username)}` : '#');
                        return `
                            <a href="${href}" onclick="NotifPage.readOne('${n.id}')" class="p-4 border-b border-zinc-200 dark:border-zinc-800 flex items-start gap-3 hover:bg-zinc-50 dark:hover:bg-zinc-950 ${n.is_read ? '' : 'bg-flinch-500/5'}">
                                <div class="w-9 h-9 rounded-full bg-zinc-100 dark:bg-zinc-900 flex items-center justify-center shrink-0"><i class="ph-fill ${ic} text-lg"></i></div>
                                <div class="flex-1 text-sm">
                                    <p>${FlinchShell.esc(n.message)}</p>
                                    <span class="text-xs text-zinc-500">${FlinchShell.esc(n.created_at)}</span>
                                </div>
                            </a>`;
                    }).join('') : '<div class="p-10 text-center text-sm text-zinc-500">All caught up! No notifications yet.</div>';
                } catch (e) {
                    box.innerHTML = `<div class="p-8 text-sm text-red-500">${FlinchShell.esc(e.message)}</div>`;
                }
            },
            async readOne(id) {
                try { await FlinchShell.api(`/notifications/${id}/read`, { method: 'PATCH' }); } catch (e) {}
            },
            async markAll() {
                await FlinchShell.api('/notifications/read-all', { method: 'POST' });
                FlinchShell.state.unreadCount = 0;
                this.load();
            }
        };
        document.addEventListener('DOMContentLoaded', () => NotifPage.init());
    </script>
</body>
</html>
```

---

### 5. `htdocs/bookmarks.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bookmarks — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 font-bold text-lg">Saved Bookmarks</div>
            <div id="bookmarks-body"></div>
        </main>
        <div id="shell-right"></div>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const BookmarksPage = {
            async init() {
                const ok = await FlinchShell.boot('bookmarks', true);
                if (!ok) return;
                await this.load();
                window.addEventListener('flinch:refresh', () => this.load());
            },
            async load() {
                const box = document.getElementById('bookmarks-body');
                box.innerHTML = FlinchShell.skeletonPostsHtml(3);
                try {
                    const data = await FlinchShell.api('/interactions/bookmarks');
                    const projHtml = data.projects.length
                        ? `<div class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-4 border-b border-zinc-200 dark:border-zinc-800">${data.projects.map(FlinchShell.renderProjectCard).join('')}</div>`
                        : '';
                    const postsHtml = data.posts.map(FlinchShell.renderPostCard).join('');
                    box.innerHTML = (projHtml + postsHtml) || '<div class="p-10 text-center text-sm text-zinc-500">You have not saved any posts or projects yet.</div>';
                } catch (e) {
                    box.innerHTML = `<div class="p-8 text-sm text-red-500">${FlinchShell.esc(e.message)}</div>`;
                }
            }
        };
        document.addEventListener('DOMContentLoaded', () => BookmarksPage.init());
    </script>
</body>
</html>
```

---

### 6. `htdocs/studio.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creator Studio — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800 pb-16">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 flex items-center justify-between">
                <div>
                    <h1 class="font-bold text-lg">Creator Studio</h1>
                    <p class="text-xs text-zinc-500">Portfolio performance, projects & verification</p>
                </div>
                <div id="verify-status-pill"></div>
            </div>

            <div id="studio-metrics" class="p-4 grid grid-cols-2 sm:grid-cols-4 gap-3"></div>

            <section id="new-project" class="p-4 border-t border-zinc-200 dark:border-zinc-800">
                <h2 class="font-bold text-base mb-3">Publish New Project</h2>
                <form id="project-form" class="space-y-3 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4">
                    <input name="title" required placeholder="Project Title" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <input name="summary" required placeholder="One-line summary" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <div class="grid grid-cols-2 gap-3">
                        <select name="discipline" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                            <option value="Designer">Designer</option>
                            <option value="Artist">Artist</option>
                            <option value="Actor">Actor</option>
                            <option value="Filmmaker">Filmmaker</option>
                            <option value="3D Creator">3D Creator</option>
                            <option value="Photographer">Photographer</option>
                            <option value="Musician">Musician</option>
                            <option value="Writer">Writer</option>
                        </select>
                        <select name="status" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                            <option value="published">Published</option>
                            <option value="draft">Save as Draft</option>
                        </select>
                    </div>
                    <div>
                        <input name="cover_url" id="proj-cover" placeholder="Cover Image URL (or upload below)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <input type="file" accept="image/*" onchange="StudioPage.uploadCover(this)" class="text-xs text-zinc-500 mt-1.5">
                    </div>
                    <textarea name="description" rows="4" placeholder="Project breakdown, tools, cast, or process notes..." class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none"></textarea>
                    <input name="tags_csv" placeholder="Project tags (comma separated)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <input name="external_url" placeholder="External Link / Reel / Demo URL" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <button type="submit" class="px-6 py-2.5 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white text-sm font-semibold">Save Project</button>
                </form>
            </section>

            <section class="p-4 border-t border-zinc-200 dark:border-zinc-800 space-y-3">
                <h2 class="font-bold text-base">Manage Portfolio Projects</h2>
                <div id="studio-projects" class="space-y-2"></div>
            </section>

            <section id="verification-section" class="p-4 border-t border-zinc-200 dark:border-zinc-800 space-y-3">
                <h2 class="font-bold text-base">Creator Verification</h2>
                <form id="verify-form" class="space-y-3 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4">
                    <select name="tier" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <option value="creator">Creator Badge</option>
                        <option value="notable">Notable Artist / Actor</option>
                        <option value="studio">Verified Studio</option>
                    </select>
                    <input name="discipline" id="ver-discipline" required placeholder="Primary Discipline" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <input name="portfolio_url" type="url" required placeholder="Official Portfolio / IMDb / Behance URL" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <textarea name="notes" rows="2" placeholder="Notable credits or projects..." class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none"></textarea>
                    <button type="submit" class="px-5 py-2 rounded-full border border-flinch-500 text-flinch-500 hover:bg-flinch-500 hover:text-white text-xs font-semibold transition">Request Verification</button>
                </form>
            </section>
        </main>
        <div id="shell-right"></div>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const StudioPage = {
            async init() {
                const ok = await FlinchShell.boot('studio', true);
                if (!ok) return;
                document.getElementById('ver-discipline').value = FlinchShell.state.user.creator_role || 'Creator';
                await this.loadOverview();
                this.bindForms();
            },
            async loadOverview() {
                const [ov, ver] = await Promise.all([
                    FlinchShell.api('/dashboard/overview'),
                    FlinchShell.api('/verification/status'),
                ]);
                const m = ov.metrics;
                document.getElementById('studio-metrics').innerHTML = `
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Followers</div><div class="text-2xl font-bold mt-1">${m.followers_count}</div></div>
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Project Views</div><div class="text-2xl font-bold mt-1">${m.project_views}</div></div>
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Total Likes</div><div class="text-2xl font-bold mt-1">${m.project_likes + m.post_likes}</div></div>
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Bookmarks</div><div class="text-2xl font-bold mt-1">${m.project_bookmarks}</div></div>`;

                const pill = document.getElementById('verify-status-pill');
                if (ver.is_verified) {
                    pill.innerHTML = `<span class="px-3 py-1 rounded-full bg-flinch-500/15 text-flinch-500 text-xs font-semibold">Verified (${FlinchShell.esc(ver.verification_tier)})</span>`;
                    document.getElementById('verification-section').classList.add('hidden');
                } else if (ver.latest_request?.status === 'pending') {
                    pill.innerHTML = '<span class="px-3 py-1 rounded-full bg-amber-500/15 text-amber-500 text-xs font-semibold">Verification Pending</span>';
                }

                document.getElementById('studio-projects').innerHTML = ov.projects.map((pr) => `
                    <div class="p-3.5 rounded-xl border border-zinc-200 dark:border-zinc-800 flex items-center justify-between gap-3">
                        <div class="min-w-0">
                            <a href="/showcase?project=${encodeURIComponent(pr.slug)}" class="font-semibold text-sm hover:underline truncate block">${FlinchShell.esc(pr.title)}</a>
                            <div class="text-xs text-zinc-500">${FlinchShell.esc(pr.discipline)} · ${FlinchShell.esc(pr.status)} · ${pr.views_count} views · ${pr.likes_count} likes</div>
                        </div>
                        <div class="flex items-center gap-3 shrink-0">
                            <button onclick="StudioPage.toggleStatus('${pr.id}', '${pr.status}')" class="text-xs text-flinch-500 hover:underline">${pr.status === 'published' ? 'Unpublish' : 'Publish'}</button>
                            <button onclick="StudioPage.delProject('${pr.id}')" class="text-xs text-red-500 hover:underline">Delete</button>
                        </div>
                    </div>`).join('') || '<div class="text-sm text-zinc-500">No projects yet.</div>';
            },
            async uploadCover(input) {
                if (!input.files?.[0]) return;
                try {
                    const res = await FlinchShell.uploadFile(input.files[0]);
                    document.getElementById('proj-cover').value = res.url;
                    FlinchShell.toast('Cover uploaded');
                } catch (e) { FlinchShell.toast(e.message, true); }
            },
            async toggleStatus(id, current) {
                const next = current === 'published' ? 'draft' : 'published';
                await FlinchShell.api(`/projects/${id}`, { method: 'PATCH', body: JSON.stringify({ status: next }) });
                this.loadOverview();
            },
            async delProject(id) {
                await FlinchShell.api(`/projects/${id}`, { method: 'DELETE' });
                FlinchShell.toast('Project deleted');
                this.loadOverview();
            },
            bindForms() {
                document.getElementById('project-form').addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const payload = Object.fromEntries(new FormData(e.target).entries());
                    payload.tags = (payload.tags_csv || '').split(',').map((s) => s.trim()).filter(Boolean);
                    delete payload.tags_csv;
                    try {
                        await FlinchShell.api('/projects', { method: 'POST', body: JSON.stringify(payload) });
                        e.target.reset();
                        FlinchShell.toast('Project saved');
                        this.loadOverview();
                    } catch (err) { FlinchShell.toast(err.message, true); }
                });

                document.getElementById('verify-form').addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const payload = Object.fromEntries(new FormData(e.target).entries());
                    try {
                        await FlinchShell.api('/verification/request', { method: 'POST', body: JSON.stringify(payload) });
                        FlinchShell.toast('Verification request submitted');
                        this.loadOverview();
                    } catch (err) { FlinchShell.toast(err.message, true); }
                });
            }
        };
        document.addEventListener('DOMContentLoaded', () => StudioPage.init());
    </script>
</body>
</html>
```
