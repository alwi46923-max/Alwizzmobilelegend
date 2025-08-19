<!DOCTYPE html><html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Alwizz Top Up</title>
  <!-- TailwindCSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bangers&family=Orbitron:wght@500;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Orbitron', 'Bangers', system-ui, sans-serif; }
    .glass { backdrop-filter: blur(12px); background: rgba(255,255,255,0.85); }
    .whatsapp-fab { display:none; position: fixed; right: 16px; bottom: 16px; z-index: 50; }/* Animasi kilau teks */
.shiny-text {
  background: linear-gradient(90deg, #ffea00, #ff00ff, #00e5ff, #ffea00);
  background-size: 300% auto;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: shine 4s linear infinite;
}
@keyframes shine {
  0% { background-position: 0% center; }
  100% { background-position: 300% center; }
}

/* Tombol berkilau */
.glow-btn {
  position: relative;
  overflow: hidden;
}
.glow-btn::before {
  content: "";
  position: absolute;
  top: 0;
  left: -75%;
  width: 50%;
  height: 100%;
  background: linear-gradient(120deg, transparent, rgba(255,255,255,0.6), transparent);
  animation: shimmer 2s infinite;
}
@keyframes shimmer {
  100% { left: 125%; }
}

  </style>
</head>
<body class="min-h-screen bg-gradient-to-br from-indigo-900 via-slate-900 to-black text-white">
  <header class="py-10">
    <div class="max-w-3xl mx-auto px-4 text-center">
      <h1 class="text-4xl md:text-6xl font-bold shiny-text drop-shadow-lg" style="font-family: 'Bangers', cursive;">Alwizz <span class="text-indigo-400">Top Up</span></h1>
      <p class="mt-2 text-2xl shiny-text font-bold">✨ Cepat • Murah • Aman ✨</p>
      <p class="mt-4 text-lg md:text-xl text-gray-200 font-semibold">Masukkan data akun, pilih diamond, dan metode pembayaran.<br> Tekan <span class="text-yellow-300">CONFIRM</span> untuk lanjut ke WhatsApp.</p>
    </div>
  </header>  <main class="px-4 pb-16">
    <div class="max-w-3xl mx-auto">
      <form id="topupForm" class="glass rounded-2xl shadow-2xl p-6 md:p-10 text-gray-900">
        <!-- ID & Zone -->
        <div class="grid md:grid-cols-2 gap-8">
          <div>
            <label for="id" class="block text-lg font-bold text-indigo-700">Masukkan ID</label>
            <input id="id" name="id" type="text" inputmode="numeric" placeholder="Masukkan ID Game Anda" class="mt-3 w-full rounded-xl border-2 border-indigo-500 px-5 py-4 text-lg focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:border-transparent" required />
          </div>
          <div>
            <label for="zone" class="block text-lg font-bold text-indigo-700">Masukkan Zone ID</label>
            <input id="zone" name="zone" type="text" inputmode="numeric" placeholder="Masukkan Zone ID" class="mt-3 w-full rounded-xl border-2 border-indigo-500 px-5 py-4 text-lg focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:border-transparent" required />
          </div>
        </div><!-- Diamond List -->
    <div class="mt-8">
      <label for="diamond" class="block text-lg font-bold text-indigo-700">List Diamond</label>
      <select id="diamond" name="diamond" class="mt-3 w-full rounded-xl border-2 border-indigo-500 px-5 py-4 text-lg focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:border-transparent" required>
        <option value="" disabled selected>Pilih nominal diamond…</option>
        <option value="Weekly Diamond Pass - Rp 30.000">Weekly Diamond Pass - Rp 30.000</option>
        <option value="3 Diamond - Rp 1.200">3 Diamond - Rp 1.200</option>
        <option value="5 Diamond - Rp 1.700">5 Diamond - Rp 1.700</option>
        <option value="10 Diamond - Rp 3.200">10 Diamond - Rp 3.200</option>
        <option value="28 Diamond - Rp 8.500">28 Diamond - Rp 8.500</option>
        <option value="59 Diamond - Rp 16.800">59 Diamond - Rp 16.800</option>
        <option value="110 Diamond - Rp 32.000">110 Diamond - Rp 32.000</option>
        <option value="240 Diamond - Rp 67.000">240 Diamond - Rp 67.000</option>
      </select>
    </div>

    <!-- Metode Pembayaran -->
    <div class="mt-8">
      <span class="block text-lg font-bold text-indigo-700 mb-3">Metode Pembayaran</span>
      <div class="grid grid-cols-2 gap-4">
        <label class="flex items-center gap-4 border-2 border-indigo-500 rounded-xl px-5 py-4 text-lg font-semibold cursor-pointer hover:border-yellow-400 bg-white">
          <input type="radio" name="payment" value="Dana" class="w-5 h-5 text-indigo-600 focus:ring-indigo-500" required>
          <span>Dana</span>
        </label>
        <label class="flex items-center gap-4 border-2 border-indigo-500 rounded-xl px-5 py-4 text-lg font-semibold cursor-pointer hover:border-yellow-400 bg-white">
          <input type="radio" name="payment" value="QRIS AllPay" class="w-5 h-5 text-indigo-600 focus:ring-indigo-500" required>
          <span>QRIS AllPay</span>
        </label>
      </div>
    </div>

    <!-- Confirm Button -->
    <div class="mt-10 flex items-center gap-4">
      <button type="submit" class="glow-btn inline-flex items-center justify-center gap-3 rounded-2xl bg-yellow-400 text-black text-xl font-bold px-8 py-4 shadow-2xl hover:bg-yellow-500 focus:outline-none focus:ring-4 focus:ring-indigo-500">
        CONFIRM
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" /></svg>
      </button>
      <p id="hint" class="text-base text-gray-700 font-medium">Anda akan diarahkan ke WhatsApp untuk mengirim detail pesanan.</p>
    </div>
  </form>
</div>

  </main>  <!-- WhatsApp Floating Button -->  <a id="waFab" class="whatsapp-fab" href="#" target="_blank" aria-label="Chat WhatsApp">
    <div class="rounded-full p-5 shadow-xl bg-green-500 hover:bg-green-600 transition glow-btn">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="34" height="34" fill="white" aria-hidden="true">
        <path d="M19.11 17.46c-.27-.14-1.6-.8-1.85-.9-.25-.1-.43-.14-.62.14-.18.27-.71.9-.88 1.1-.16.2-.33.2-.6.07-.27-.14-1.15-.42-2.2-1.33-.81-.72-1.35-1.6-1.51-1.87-.16-.27-.02-.41.12-.55.12-.12.27-.33.4-.5.14-.16.18-.27.27-.45.09-.18.05-.34-.02-.48-.07-.14-.62-1.5-.85-2.06-.22-.52-.45-.45-.62-.45-.16 0-.34-.02-.52-.02s-.48.07-.73.34c-.25.27-.96.94-.96 2.3 0 1.37.98 2.7 1.12 2.88.14.18 1.92 2.94 4.65 4.12.65.28 1.16.45 1.56.58.65.2 1.24.17 1.7.1.52-.08 1.6-.65 1.83-1.28.23-.63.23-1.17.16-1.28-.07-.11-.25-.18-.52-.32z"/>
        <path d="M27.27 4.73A13.87 13.87 0 0016 0C7.16 0 0 7.16 0 16c0 2.82.76 5.58 2.2 7.98L0 32l8.22-2.14A15.93 15.93 0 0016 32c8.84 0 16-7.16 16-16 0-3.76-1.26-7.33-4.73-11.27zM16 29.33c-2.74 0-5.35-.8-7.6-2.32l-.55-.35-4.87 1.27 1.3-4.75-.36-.58A13.35 13.35 0 012.67 16c0-7.36 5.98-13.33 13.33-13.33 3.57 0 6.92 1.4 9.43 3.9A13.26 13.26 0 0129.33 16c0 7.35-5.98 13.33-13.33 13.33z"/>
      </svg>
    </div>
  </a>  <script>
    (function(){
      const form = document.getElementById('topupForm');
      const waFab = document.getElementById('waFab');
      const hint = document.getElementById('hint');
      const WA_NUMBER = '6285189283822';

      function buildMessage({ id, zone, diamond, payment }) {
        const lines = [
          '🔥 *Alwizz Top Up* 🔥',
          '',
          `👤 ID: ${id}`,
          `🌍 Zone ID: ${zone}`,
          `💎 Paket: ${diamond}`,
          `💰 Metode Pembayaran: ${payment}`,
          '',
          '⚡ Mohon diproses ya min, terima kasih 🙏✨🎮💎🔥'
        ];
        return lines.join('\n');
      }

      function goWhatsApp(url){
        const win = window.open(url, '_blank');
        if (win && typeof win.focus === 'function') { win.focus(); }
        else { window.location.href = url; }
      }

      form.addEventListener('submit', function(e){
        e.preventDefault();
        const id = (document.getElementById('id').value || '').trim();
        const zone = (document.getElementById('zone').value || '').trim();
        const diamond = document.getElementById('diamond').value;
        const payment = (document.querySelector('input[name="payment"]:checked') || {}).value;

        if(!id || !zone || !diamond || !payment){
          hint.textContent = 'Harap lengkapi semua field terlebih dahulu.';
          hint.className = 'text-base text-red-500 font-bold';
          return;
        }

        const numOnly = /^\d+$/;
        if(!numOnly.test(id) || !numOnly.test(zone)){
          hint.textContent = 'ID dan Zone ID harus berupa angka.';
          hint.className = 'text-base text-red-500 font-bold';
          return;
        }

        const message = buildMessage({ id, zone, diamond, payment });
        const waUrl = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(message)}`;

        waFab.href = waUrl;
        waFab.style.display = 'block';

        hint.textContent = 'Membuka WhatsApp… Jika tidak terbuka, klik tombol hijau di kanan bawah.';
        hint.className = 'text-base text-yellow-300 font-bold';

        goWhatsApp(waUrl);
      });
    })();
  </script></body>
</html>
