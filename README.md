
Percakapan dengan Gemini
Saya guru [Fisika] kelas [XI]. Saya butuh lembar kerja yang membuat murid berpikir, bukan sekadar

menyalin dari buku.

FITUR

Form: TP, jenis kegiatan (pengamatan, percobaan, diskusi, proyek mini), waktu, kerja individu atau
kelompok.

2. Hasil LKPD: identitas, tujuan, petunjuk, langkah kegiatan, tabel pengamatan, pertanyaan, dan refleksi.

3. Ruang jawaban berupa garis atau kotak yang cukup.

4. Bisa diedit sebelum dicetak.

5. Cetak A4 dan unduh Word.

DATA CONTOH

LKPD pengamatan tentang [Gelombang Mekanik].

TAMPILAN

Warna [cerah penuh semangat] di layar, rapi saat dicetak hitam putih. Semua dalam SATU file bernama index.html, tanpa library dari luar. Sediakan kotak "Kunci API Gemini"

dengan tombol Simpan dan Hapus Kunci; kunci disimpan di localStorage, TIDAK ditulis di kode; beri tautan

https://aistudio.google.com/apikey. Panggil

https://generativelanguage.googleapis.com/v1beta/models/NAMA_MODEL:generateContent dengan

header x-goog-api-key, memakai cadangan model berurutan: gemini-2.5-flash, gemini-2.5-flash-lite,

gemini-flash-latest. Pindah ke model berikutnya jika gagal (404, 429, 500, 503); berhenti jika kunci ditolak

(401, 403, "API key not valid"). Tampilkan tanda proses dan pesan error ramah ditambah kode error asli.

Jangan meminta nama atau data pribadi murid. Beri kode lengkap dalam satu blok

Berikut adalah kode lengkap dalam satu file index.html untuk generator LKPD Fisika kelas XI yang dapat diedit, dicetak ke ukuran A4, dan diunduh sebagai file Word (.doc), tanpa library eksternal.

HTML
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Generator LKPD Fisika Kelas XI</title>
  <style>
    :root {
      --primary: #ff5e00;
      --secondary: #00b4d8;
      --accent: #ffb703;
      --success: #06d6a0;
      --danger: #ef476f;
      --bg: #fff8f0;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #fff3e6 0%, #e0f7fa 50%, #fff9c4 100%);
      color: var(--text);
      min-height: 100vh;
    }

    header {
      background: linear-gradient(90deg, var(--primary), #ff8800, var(--secondary));
      color: #fff;
      padding: 20px 16px;
      text-align: center;
      box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    }

    header h1 {
      margin: 0 0 6px;
      font-size: 1.6rem;
      letter-spacing: 0.3px;
    }

    header p {
      margin: 0;
      font-size: 0.95rem;
      opacity: 0.95;
    }

    .container {
      max-width: 1120px;
      margin: 24px auto;
      padding: 0 16px 40px;
      display: grid;
      grid-template-columns: 360px 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 900px) {
      .container {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--card);
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.08);
      border-top: 5px solid var(--primary);
    }

    .panel.secondary {
      border-top-color: var(--secondary);
    }

    .panel h2 {
      margin: 0 0 14px;
      font-size: 1.15rem;
      color: var(--primary);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .panel.secondary h2 {
      color: #0077b6;
    }

    .form-group {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-weight: 600;
      font-size: 0.88rem;
      margin-bottom: 6px;
      color: #374151;
    }

    input[type="text"],
    input[type="password"],
    select,
    textarea {
      width: 100%;
      padding: 10px 12px;
      border: 2px solid var(--border);
      border-radius: 10px;
      font-size: 0.92rem;
      font-family: inherit;
      transition: border-color 0.2s, box-shadow 0.2s;
      background: #fff;
    }

    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--secondary);
      box-shadow: 0 0 0 3px rgba(0, 180, 216, 0.18);
    }

    textarea {
      resize: vertical;
      min-height: 76px;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    button {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.1s, opacity 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    button:active {
      transform: scale(0.98);
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .btn-primary {
      background: linear-gradient(90deg, var(--primary), #ff8800);
      color: #fff;
      flex: 1;
    }

    .btn-secondary {
      background: var(--secondary);
      color: #fff;
    }

    .btn-success {
      background: var(--success);
      color: #064e3b;
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .btn-warning {
      background: var(--accent);
      color: #422006;
    }

    .btn-outline {
      background: #fff;
      color: #374151;
      border: 2px solid var(--border);
    }

    .api-box {
      background: #fffbeb;
      border: 2px dashed var(--accent);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 16px;
    }

    .api-box small {
      display: block;
      margin-top: 6px;
      color: var(--muted);
      font-size: 0.8rem;
      line-height: 1.4;
    }

    .api-box a {
      color: #0077b6;
      font-weight: 600;
      text-decoration: none;
    }

    .api-box a:hover {
      text-decoration: underline;
    }

    .status {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.86rem;
      display: none;
      line-height: 1.45;
    }

    .status.show {
      display: block;
    }

    .status.loading {
      background: #e0f2fe;
      color: #075985;
      border: 1px solid #7dd3fc;
    }

    .status.error {
      background: #ffe4e6;
      color: #9f1239;
      border: 1px solid #fda4af;
    }

    .status.ok {
      background: #d1fae5;
      color: #065f46;
      border: 1px solid #6ee7b7;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
      padding-bottom: 12px;
      border-bottom: 2px dashed var(--border);
    }

    .edit-badge {
      background: #fef3c7;
      color: #92400e;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
    }

    /* Area LKPD (A4 Preview) */
    #lkpdPaper {
      background: #ffffff;
      border: 2px solid #cbd5e1;
      border-radius: 12px;
      padding: 28px 32px;
      min-height: 600px;
      line-height: 1.55;
      color: #111827;
    }

    #lkpdPaper[contenteditable="true"]:focus {
      outline: 2px solid var(--secondary);
      outline-offset: 2px;
    }

    .lkpd-header {
      border: 2px solid var(--primary);
      border-radius: 10px;
      padding: 14px 16px;
      margin-bottom: 18px;
      background: #fff7ed;
    }

    .lkpd-title {
      margin: 0 0 6px;
      font-size: 1.35rem;
      text-transform: uppercase;
      color: var(--primary);
      text-align: center;
      letter-spacing: 0.5px;
    }

    .lkpd-subtitle {
      margin: 0 0 12px;
      text-align: center;
      font-size: 0.95rem;
      font-weight: 600;
      color: #374151;
    }

    .identitas-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    .identitas-table td {
      padding: 4px 8px;
      border: 1px solid #d1d5db;
      background: #fff;
    }

    .lkpd-section {
      margin-top: 16px;
      page-break-inside: avoid;
    }

    .lkpd-section h3 {
      margin: 0 0 8px;
      font-size: 1.02rem;
      padding: 6px 10px;
      border-left: 5px solid var(--secondary);
      background: #ecfeff;
      color: #0e7490;
    }

    .lkpd-table {
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0;
      font-size: 0.9rem;
    }

    .lkpd-table th,
    .lkpd-table td {
      border: 1px solid #374151;
      padding: 8px;
      text-align: left;
      vertical-align: top;
    }

    .lkpd-table th {
      background: #fef3c7;
      color: #111827;
      font-weight: 700;
    }

    .lkpd-table td.space-cell {
      height: 46px;
    }

    .answer-lines {
      margin: 8px 0 14px;
    }

    .answer-line {
      border-bottom: 1px dashed #6b7280;
      height: 28px;
      width: 100%;
    }

    .answer-box {
      border: 1px solid #4b5563;
      border-radius: 6px;
      min-height: 90px;
      padding: 8px;
      margin: 8px 0 14px;
      background: #fff;
    }

    .question-item {
      margin-bottom: 14px;
      page-break-inside: avoid;
    }

    /* Mode Cetak A4 Hitam Putih Rapi */
    @page {
      size: A4 portrait;
      margin: 15mm;
    }

    @media print {
      body {
        background: #fff !important;
        color: #000 !important;
      }

      header,
      .no-print {
        display: none !important;
      }

      .container {
        display: block !important;
        margin: 0 !important;
        padding: 0 !important;
        max-width: 100% !important;
      }

      .panel.secondary {
        border: none !important;
        box-shadow: none !important;
        padding: 0 !important;
        margin: 0 !important;
      }

      #lkpdPaper {
        border: none !important;
        padding: 0 !important;
        border-radius: 0 !important;
      }

      .lkpd-header {
        background: #fff !important;
        border: 2px solid #000 !important;
        border-radius: 0 !important;
      }

      .lkpd-title,
      .lkpd-subtitle,
      .lkpd-section h3 {
        color: #000 !important;
      }

      .lkpd-section h3 {
        background: #f2f2f2 !important;
        border-left: 4px solid #000 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .lkpd-table th {
        background: #efefef !important;
        color: #000 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .lkpd-table th,
      .lkpd-table td,
      .identitas-table td,
      .answer-box {
        border-color: #000 !important;
      }

      .answer-line {
        border-bottom: 1px solid #555 !important;
      }
    }
  </style>
</head>
<body>
  <header class="no-print">
    <h1>Generator LKPD Fisika Kelas XI</h1>
    <p>Rancang lembar kerja berbasis berpikir kritis — siap diedit, dicetak A4, dan diunduh ke Word</p>
  </header>

  <main class="container">
    <!-- PANEL KIRI: KONTROL & FORM -->
    <section class="panel no-print">
      <h2>⚙️ Pengaturan LKPD</h2>

      <div class="api-box">
        <label for="apiKeyInput">Kunci API Gemini</label>
        <input type="password" id="apiKeyInput" placeholder="Masukkan API Key Gemini...">
        <div class="btn-row">
          <button type="button" class="btn-secondary" id="saveKeyBtn">Simpan</button>
          <button type="button" class="btn-danger" id="deleteKeyBtn">Hapus Kunci</button>
        </div>
        <small>
          Kunci disimpan di <code>localStorage</code> browser Anda dan tidak ditulis di dalam kode.
          Dapatkan kunci di
          <a href="https://aistudio.google.com/apikey" target="_blank" rel="noopener noreferrer">aistudio.google.com/apikey</a>.
        </small>
      </div>

      <div class="form-group">
        <label for="tpInput">Tujuan Pembelajaran (TP)</label>
        <textarea id="tpInput">Menganalisis karakteristik gelombang mekanik (gelombang transversal dan longitudinal) serta besaran-besarannya (amplitudo, panjang gelombang, frekuensi, periode, dan cepat rambat) melalui pengamatan gejala nyata di sekitar.</textarea>
      </div>

      <div class="form-group">
        <label for="kegiatanInput">Jenis Kegiatan</label>
        <select id="kegiatanInput">
          <option value="pengamatan" selected>Pengamatan</option>
          <option value="percobaan">Percobaan</option>
          <option value="diskusi">Diskusi</option>
          <option value="proyek mini">Proyek Mini</option>
        </select>
      </div>

      <div class="form-group">
        <label for="waktuInput">Alokasi Waktu</label>
        <input type="text" id="waktuInput" value="2 x 45 menit" placeholder="Contoh: 2 x 45 menit">
      </div>

      <div class="form-group">
        <label for="modeKerjaInput">Bentuk Kerja</label>
        <select id="modeKerjaInput">
          <option value="individu">Individu</option>
          <option value="kelompok" selected>Kelompok</option>
        </select>
      </div>

      <div class="btn-row">
        <button type="button" class="btn-primary" id="generateBtn">✨ Buat LKPD dengan AI</button>
      </div>
      <div class="btn-row">
        <button type="button" class="btn-warning" id="sampleBtn">📄 Muat Contoh Gelombang Mekanik</button>
      </div>

      <div id="statusBox" class="status" role="status" aria-live="polite"></div>
    </section>

    <!-- PANEL KANAN: HASIL LKPD -->
    <section class="panel secondary">
      <div class="toolbar no-print">
        <div>
          <h2 style="margin:0;">📝 Pratinjau &amp; Edit LKPD</h2>
        </div>
        <div class="btn-row" style="margin:0;">
          <span class="edit-badge">Klik teks untuk mengedit</span>
          <button type="button" class="btn-outline" id="printBtn">🖨️ Cetak A4</button>
          <button type="button" class="btn-success" id="wordBtn">⬇️ Unduh Word</button>
        </div>
      </div>

      <article id="lkpdPaper" contenteditable="true" spellcheck="false"></article>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "gemini_api_key_lkpd_fisika";
    const MODELS = [
      "gemini-2.5-flash",
      "gemini-2.5-flash-lite",
      "gemini-flash-latest"
    ];

    const apiKeyInput = document.getElementById("apiKeyInput");
    const saveKeyBtn = document.getElementById("saveKeyBtn");
    const deleteKeyBtn = document.getElementById("deleteKeyBtn");
    const tpInput = document.getElementById("tpInput");
    const kegiatanInput = document.getElementById("kegiatanInput");
    const waktuInput = document.getElementById("waktuInput");
    const modeKerjaInput = document.getElementById("modeKerjaInput");
    const generateBtn = document.getElementById("generateBtn");
    const sampleBtn = document.getElementById("sampleBtn");
    const printBtn = document.getElementById("printBtn");
    const wordBtn = document.getElementById("wordBtn");
    const statusBox = document.getElementById("statusBox");
    const lkpdPaper = document.getElementById("lkpdPaper");

    function showStatus(message, type) {
      statusBox.textContent = message;
      statusBox.className = "status show " + type;
    }

    function clearStatus() {
      statusBox.textContent = "";
      statusBox.className = "status";
    }

    // Load saved API key
    const savedKey = localStorage.getItem(STORAGE_KEY);
    if (savedKey) {
      apiKeyInput.value = savedKey;
    }

    saveKeyBtn.addEventListener("click", () => {
      const key = apiKeyInput.value.trim();
      if (!key) {
        showStatus("Silakan masukkan Kunci API Gemini terlebih dahulu.", "error");
        return;
      }
      localStorage.setItem(STORAGE_KEY, key);
      showStatus("Kunci API Gemini berhasil disimpan di browser Anda.", "ok");
    });

    deleteKeyBtn.addEventListener("click", () => {
      localStorage.removeItem(STORAGE_KEY);
      apiKeyInput.value = "";
      showStatus("Kunci API Gemini telah dihapus dari browser.", "ok");
    });

    function getActiveApiKey() {
      return (apiKeyInput.value.trim() || localStorage.getItem(STORAGE_KEY) || "").trim();
    }

    function getSampleLKPD() {
      const waktu = waktuInput.value.trim() || "2 x 45 menit";
      const kegiatan = kegiatanInput.value || "pengamatan";
      const modeKerja = modeKerjaInput.value || "kelompok";

      return `
        <div class="lkpd-header">
          <h2 class="lkpd-title">LEMBAR KERJA PESERTA DIDIK (LKPD)</h2>
          <p class="lkpd-subtitle">Fisika Kelas XI &bull; Gelombang Mekanik</p>
          <table class="identitas-table">
            <tr>
              <td style="width:50%;"><strong>Mata Pelajaran:</strong> Fisika</td>
              <td style="width:50%;"><strong>Jenis Kegiatan:</strong> ${capitalize(kegiatan)}</td>
            </tr>
            <tr>
              <td><strong>Kelas / Semester:</strong> XI / ................</td>
              <td><strong>Alokasi Waktu:</strong> ${escapeHtml(waktu)}</td>
            </tr>
            <tr>
              <td><strong>Bentuk Kerja:</strong> ${capitalize(modeKerja)}</td>
              <td><strong>Kode / Kelompok:</strong> ............................</td>
            </tr>
          </table>
        </div>

        <div class="lkpd-section">
          <h3>A. Tujuan Pembelajaran</h3>
          <p>${escapeHtml(tpInput.value.trim() || "Menganalisis karakteristik gelombang mekanik dan besaran-besarannya melalui pengamatan gejala nyata.")}</p>
        </div>

        <div class="lkpd-section">
          <h3>B. Petunjuk Kegiatan</h3>
          <ol>
            <li>Bacalah setiap instruksi dengan saksama sebelum melakukan pengamatan.</li>
            <li>Siapkan alat sederhana: seutas tali (sekitar 2 meter) atau slinki, baskom berisi air, dan benda kecil ringan (misal potongan kertas/gabus) sebagai pelampung.</li>
            <li>Lakukan pengamatan secara jujur dan teliti. Catat apa yang benar-benar terjadi, bukan yang seharusnya menurut buku.</li>
            <li>Diskusikan setiap pertanyaan analisis dengan menggunakan bukti dari hasil pengamatanmu.</li>
          </ol>
        </div>

        <div class="lkpd-section">
          <h3>C. Langkah Kegiatan (Pengamatan)</h3>
          <ol>
            <li><strong>Pengamatan 1 (Tali/Slinki):</strong> Rentangkan tali di lantai atau meja datar. Getarkan salah satu ujungnya ke kiri–kanan secara perlahan lalu lebih cepat. Amati arah getaran tanganmu dan arah rambat bentuk gelombang.</li>
            <li><strong>Pengamatan 2 (Gelombang Dorongan):</strong> Jika menggunakan slinki, dorong dan tarik ujungnya searah panjang slinki. Bandingkan pola yang muncul dengan Pengamatan 1.</li>
            <li><strong>Pengamatan 3 (Permukaan Air):</strong> Letakkan potongan kertas kecil di permukaan air yang tenang. Jatuhkan satu tetes air atau ketuk permukaan air di sisi lain baskom. Amati gerakan kertas tersebut saat gelombang lewat.</li>
            <li><strong>Prediksi &amp; Uji:</strong> Jika kamu menggetarkan tali lebih cepat tanpa mengubah tegangannya, apa yang berubah pada jarak antar puncak gelombang? Uji dugaanmu dan catat hasilnya.</li>
          </ol>
        </div>

        <div class="lkpd-section">
          <h3>D. Tabel Pengamatan</h3>
          <table class="lkpd-table">
            <thead>
              <tr>
                <th style="width:6%;">No</th>
                <th style="width:24%;">Objek &amp; Perlakuan</th>
                <th style="width:24%;">Arah Getar Medium</th>
                <th style="width:22%;">Arah Rambat Gelombang</th>
                <th style="width:24%;">Hal Menarik yang Terlihat</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>1</td>
                <td>Tali digetarkan perlahan ke kiri–kanan</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
              <tr>
                <td>2</td>
                <td>Tali digetarkan lebih cepat ke kiri–kanan</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
              <tr>
                <td>3</td>
                <td>Slinki didorong–tarik searah panjangnya</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
              <tr>
                <td>4</td>
                <td>Air ditetesi + kertas kecil di permukaan</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="lkpd-section">
          <h3>E. Pertanyaan Analisis (Berpikir Kritis)</h3>

          <div class="question-item">
            <strong>1.</strong> Berdasarkan Pengamatan 3, apakah potongan kertas ikut berpindah jauh bersama gelombang air? Jelaskan apa yang sebenarnya berpindah dalam sebuah gelombang mekanik!
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>

          <div class="question-item">
            <strong>2.</strong> Bandingkan arah getar dan arah rambat pada Pengamatan 1 dan Pengamatan 2. Buatlah klasifikasi dengan bahasamu sendiri!
            <div class="answer-box"></div>
          </div>

          <div class="question-item">
            <strong>3.</strong> Ketika frekuensi getaran tali diperbesar (digetarkan lebih cepat), bagaimana perubahan jarak antar puncak gelombang (panjang gelombang)? Menurutmu, apakah cepat rambat gelombang di tali ikut berubah secara drastis? Berikan alasanmu!
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>

          <div class="question-item">
            <strong>4.</strong> Jika tali digetarkan di ruang hampa (tanpa udara), apakah gelombang pada tali tetap dapat merambat? Bagaimana dengan bunyi tepuk tangan di ruang hampa? Jelaskan perbedaannya!
            <div class="answer-box"></div>
          </div>
        </div>

        <div class="lkpd-section">
          <h3>F. Refleksi</h3>
          <div class="question-item">
            <strong>1.</strong> Konsep apa yang awalnya terasa membingungkan, tetapi mulai kamu pahami setelah pengamatan hari ini?
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>
          <div class="question-item">
            <strong>2.</strong> Tuliskan satu pertanyaan baru tentang gelombang yang masih membuatmu penasaran!
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>
        </div>
      `;
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function capitalize(str) {
      return str ? str.charAt(0).toUpperCase() + str.slice(1) : "";
    }

    // Load sample on startup
    lkpdPaper.innerHTML = getSampleLKPD();

    sampleBtn.addEventListener("click", () => {
      lkpdPaper.innerHTML = getSampleLKPD();
      showStatus("Contoh LKPD Gelombang Mekanik berhasil dimuat. Anda bisa langsung mengedit, mencetak, atau mengunduh.", "ok");
    });

    function buildPrompt() {
      const tp = tpInput.value.trim();
      const kegiatan = kegiatanInput.value;
      const waktu = waktuInput.value.trim();
      const modeKerja = modeKerjaInput.value;

      return `Anda adalah guru Fisika kelas XI yang merancang Lembar Kerja Peserta Didik (LKPD) bermakna yang membuat murid berpikir kritis, bukan sekadar menyalin definisi dari buku.

Buatlah LKPD lengkap dalam format HTML murni (hanya isi di dalam container LKPD, TANPA tag <html>, <head>, <body>, <style>, dan TANPA markdown code fence \`\`\`html).

Data input guru:
- Mata pelajaran: Fisika Kelas XI
- Tujuan Pembelajaran (TP): ${tp}
- Jenis kegiatan: ${kegiatan}
- Alokasi waktu: ${waktu}
- Bentuk kerja: ${modeKerja}

Aturan WAJIB:
1. JANGAN meminta nama lengkap, NIS, alamat, atau data pribadi murid. Untuk identitas cukup gunakan Mata Pelajaran, Kelas/Semester, Jenis Kegiatan, Alokasi Waktu, Bentuk Kerja, dan Kode/Kelompok.
2. Struktur wajib menggunakan kelas CSS berikut agar rapi saat tampil & dicetak:
   - Header: <div class="lkpd-header"> berisi <h2 class="lkpd-title">LEMBAR KERJA PESERTA DIDIK (LKPD)</h2>, <p class="lkpd-subtitle">...</p>, dan <table class="identitas-table">...</table>
   - Setiap bagian: <div class="lkpd-section"> dengan judul <h3>...</h3> untuk:
     A. Tujuan Pembelajaran
     B. Petunjuk Kegiatan
     C. Langkah Kegiatan
     D. Tabel Pengamatan (gunakan <table class="lkpd-table"> dengan sel kosong <td class="space-cell"></td> untuk diisi murid)
     E. Pertanyaan (minimal 4 pertanyaan analisis/HOTS yang merujuk ke hasil pengamatan/kegiatan, bukan hafalan)
     F. Refleksi (minimal 2 pertanyaan refleksi bermakna)
3. Setiap pertanyaan harus punya ruang jawaban yang cukup menggunakan:
   - <div class="answer-lines"><div class="answer-line"></div><div class="answer-line"></div><div class="answer-line"></div></div>
   atau
   - <div class="answer-box"></div>
4. Gunakan Bahasa Indonesia yang jelas, komunikatif, dan cocok untuk siswa SMA kelas XI.
5. Jangan sertakan kunci jawaban.`;
    }

    async function callGeminiWithFallback(apiKey, prompt) {
      let lastError = null;

      for (let i = 0; i < MODELS.length; i++) {
        const model = MODELS[i];
        showStatus(`Sedang menyusun LKPD menggunakan model ${model} (${i + 1}/${MODELS.length})...`, "loading");

        try {
          const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent`;
          const response = await fetch(url, {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
              "x-goog-api-key": apiKey
            },
            body: JSON.stringify({
              contents: [{ parts: [{ text: prompt }] }],
              generationConfig: {
                temperature: 0.7
              }
            })
          });

          const rawText = await response.text();
          let data = null;
          try {
            data = JSON.parse(rawText);
          } catch (_) {
            data = null;
          }

          if (!response.ok) {
            const errMsg = (data && data.error && data.error.message) ? data.error.message : rawText || response.statusText;
            const errStatus = response.status;

            // Berhenti segera jika kunci ditolak
            if (errStatus === 401 || errStatus === 403 || /api key not valid/i.test(errMsg)) {
              throw {
                stop: true,
                friendly: "Kunci API Gemini ditolak atau tidak valid. Periksa kembali kunci Anda lalu klik Simpan.",
                raw: `HTTP ${errStatus}: ${errMsg}`
              };
            }

            // Pindah ke model berikutnya jika 404, 429, 500, 503
            if ([404, 429, 500, 503].includes(errStatus)) {
              lastError = {
                friendly: `Model ${model} sedang tidak tersedia atau sibuk.`,
                raw: `HTTP ${errStatus}: ${errMsg}`
              };
              continue;
            }

            // Error lain yang tidak terduga
            throw {
              stop: true,
              friendly: "Terjadi kendala saat menghubungi layanan Gemini.",
              raw: `HTTP ${errStatus}: ${errMsg}`
            };
          }

          const candidateText = data &&
            data.candidates &&
            data.candidates[0] &&
            data.candidates[0].content &&
            data.candidates[0].content.parts &&
            data.candidates[0].content.parts.map(p => p.text || "").join("\n");

          if (!candidateText) {
            lastError = {
              friendly: `Model ${model} mengembalikan respons kosong.`,
              raw: "Empty candidate text"
            };
            continue;
          }

          return { html: cleanGeneratedHtml(candidateText), model };
        } catch (err) {
          if (err && err.stop) {
            throw err;
          }
          lastError = {
            friendly: `Gagal terhubung ke model ${model}. Periksa koneksi internet Anda.`,
            raw: err && err.message ? err.message : String(err)
          };
        }
      }

      throw lastError || {
        friendly: "Semua model cadangan gagal merespons. Coba beberapa saat lagi.",
        raw: "All fallback models failed"
      };
    }

    function cleanGeneratedHtml(text) {
      return text
        .replace(/^```html\s*/i, "")
        .replace(/^```\s*/i, "")
        .replace(/\s*```$/i, "")
        .trim();
    }

    generateBtn.addEventListener("click", async () => {
      const apiKey = getActiveApiKey();
      if (!apiKey) {
        showStatus("Masukkan dan simpan Kunci API Gemini terlebih dahulu, atau klik 'Muat Contoh Gelombang Mekanik'.", "error");
        return;
      }
      if (!tpInput.value.trim()) {
        showStatus("Tujuan Pembelajaran (TP) tidak boleh kosong.", "error");
        return;
      }

      generateBtn.disabled = true;
      try {
        const result = await callGeminiWithFallback(apiKey, buildPrompt());
        lkpdPaper.innerHTML = result.html;
        showStatus(`LKPD berhasil dibuat dengan model ${result.model}. Silakan periksa dan edit jika diperlukan sebelum dicetak.`, "ok");
      } catch (err) {
        const friendly = err.friendly || "Gagal membuat LKPD.";
        const raw = err.raw || "Unknown error";
        showStatus(`${friendly} [Kode/Detail: ${raw}]`, "error");
      } finally {
        generateBtn.disabled = false;
      }
    });

    printBtn.addEventListener("click", () => {
      window.print();
    });

    wordBtn.addEventListener("click", () => {
      const content = lkpdPaper.innerHTML;
      const wordHtml = `
        <html xmlns:o="urn:schemas-microsoft-com:office:office"
              xmlns:w="urn:schemas-microsoft-com:office:word"
              xmlns="[http://www.w3.org/TR/REC-html40](http://www.w3.org/TR/REC-html40)">
        <head>
          <meta charset="utf-8">
          <title>LKPD Fisika Kelas XI</title>
          <style>
            body { font-family: Calibri, Arial, sans-serif; font-size: 11pt; color: #000; line-height: 1.4; }
            .lkpd-header { border: 1.5pt solid #000; padding: 10pt; margin-bottom: 12pt; }
            .lkpd-title { text-align: center; font-size: 14pt; margin: 0 0 4pt; }
            .lkpd-subtitle { text-align: center; font-size: 11pt; margin: 0 0 8pt; font-weight: bold; }
            table { width: 100%; border-collapse: collapse; margin: 8pt 0; }
            th, td { border: 1pt solid #000; padding: 6pt; vertical-align: top; text-align: left; }
            th { background-color: #efefef; font-weight: bold; }
            td.space-cell { height: 34pt; }
            h3 { font-size: 11.5pt; margin: 12pt 0 6pt; padding: 3pt 6pt; background-color: #f2f2f2; border-left: 3pt solid #000; }
            .answer-line { border-bottom: 1pt dashed #555; height: 20pt; margin-bottom: 2pt; }
            .answer-box { border: 1pt solid #000; height: 70pt; margin: 6pt 0 10pt; }
            .question-item { margin-bottom: 10pt; }
          </style>
        </head>
        <body>${content}</body>
        </html>
      `;

      const blob = new Blob(["\ufeff", wordHtml], { type: "application/msword" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "LKPD_Fisika_Kelas_XI.doc";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showStatus("File Word (LKPD_Fisika_Kelas_XI.doc) berhasil diunduh.", "ok");
    });
  </script>
</body>
</html>
buatkan biar bisa diunduh file HTML-nya

File HTML Anda sudah siap diunduh:

Ikon HTML
index
 HTML 
Anda tinggal mengklik tautan di atas untuk mengunduh file index.html, lalu buka langsung di browser (Chrome, Edge, atau Firefox).

saya ingin aplikasinya tidak menggunakan netyfay tapi tetap bisa digunakan orang lain mungkin tidak

Sangat mungkin. Karena aplikasi Anda hanya berupa satu file index.html tanpa server khusus atau library eksternal, orang lain bisa langsung menggunakannya tanpa Netlify sama sekali.

Berikut beberapa cara mudah untuk membagikannya:

Kirim file langsung (Paling praktis, tanpa hosting)

Kirim file index.html lewat WhatsApp, Telegram, email, atau Google Drive.

Penerima cukup mengunduhnya lalu klik dua kali file tersebut—aplikasi akan langsung terbuka di browser (Chrome, Edge, atau Firefox) dan semua fiturnya (termasuk simpan API Key di localStorage, cetak A4, dan unduh Word) tetap berjalan normal.

Hosting gratis selain Netlify (Agar bisa dibuka lewat tautan)

GitHub Pages: Buat repositori gratis di GitHub, unggah index.html, lalu aktifkan Pages di menu Settings. Anda akan mendapatkan tautan [https://username.github.io/nama-repo](https://username.github.io/nama-repo).

Cloudflare Pages atau Vercel: Sama-sama gratis dan mudah—cukup hubungkan ke GitHub atau seret-dan-lepas (drag & drop) file index.html.

Google Sites: Meski tidak bisa mengunggah .html sebagai file langsung, Anda bisa menempelkan seluruh kode ke fitur Embed → Embed code (catatan: fitur localStorage dan unduh file terkadang dibatasi oleh iframe di Google Sites, jadi cara 1 atau GitHub Pages lebih disarankan).

Catatan penting soal Kunci API:
Karena kunci disimpan di localStorage browser masing-masing pengguna (tidak tertanam di kode), setiap guru/pengguna lain perlu memasukkan Kunci API Gemini mereka sendiri saat pertama kali membuka aplikasi—atau tetap bisa memakai tombol Muat Contoh Gelombang Mekanik tanpa kunci sama sekali.

Kalau Anda ingin, saya bisa bantu pandukan langkah demi langkah cara mengunggahnya ke GitHub Pages agar langsung jadi tautan siap pakai.

iya boleh

Berikut panduan langkah demi langkah mengunggah file index.html ke GitHub Pages hingga menjadi tautan aktif yang bisa dibagikan ke guru lain:

1. Siapkan Akun GitHub
Buka github.com lalu klik Sign up (gratis) jika belum punya akun, atau Sign in jika sudah punya.

2. Buat Repositori Baru
Setelah masuk, klik tombol + di pojok kanan atas → pilih New repository.

Isi Repository name, misalnya lkpd-fisika.

Pilih Public (wajib agar GitHub Pages gratis bisa aktif).

Centang Add a README file (opsional, tapi memudahkan).

Klik Create repository.

3. Unggah File index.html
Di halaman repositori yang baru dibuat, klik Add file → Upload files.

Seret dan lepas file index.html yang sudah Anda unduh tadi (atau klik choose your files).

Catatan: Pastikan namanya persis index.html (huruf kecil semua).

Gulir ke bawah, lalu klik tombol hijau Commit changes.

4. Aktifkan GitHub Pages
Di halaman repositori Anda, klik tab Settings.

Di menu samping kiri, klik Pages.

Pada bagian Build and deployment → Branch:

Ubah None menjadi main (atau master).

Pastikan folder di sebelahnya tetap / (root).

Klik Save.

5. Ambil Tautan Aplikasi Anda
Tunggu sekitar 1–2 menit, lalu muat ulang (refresh) halaman Settings → Pages.

Di bagian atas akan muncul pesan: "Your site is live at..." diikuti tautan seperti:
[https://username-anda.github.io/lkpd-fisika/](https://username-anda.github.io/lkpd-fisika/)

Tautan tersebut sudah bisa langsung Anda bagikan lewat WhatsApp atau grup guru. Setiap pengguna tinggal membuka tautan itu di HP atau laptop, memasukkan Kunci API Gemini mereka sendiri (atau langsung memakai contoh Gelombang Mekanik), lalu mengedit, mencetak A4, atau mengunduh ke Word.

Jika di tengah jalan ada tampilan yang membingungkan, kabari saja di langkah nomor berapa.







Percakapan Direktorat Jenderal Pendidikan Islam Kementerian Agama RI Anda tidak digunakan untuk meningkatkan kualitas model kami. Gemini adalah AI dan dapat melakukan kesalahan. Privasi Anda & GeminiTerbuka di jendela baru

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Generator LKPD Fisika Kelas XI</title>
  <style>
    :root {
      --primary: #ff5e00;
      --secondary: #00b4d8;
      --accent: #ffb703;
      --success: #06d6a0;
      --danger: #ef476f;
      --bg: #fff8f0;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #fff3e6 0%, #e0f7fa 50%, #fff9c4 100%);
      color: var(--text);
      min-height: 100vh;
    }

    header {
      background: linear-gradient(90deg, var(--primary), #ff8800, var(--secondary));
      color: #fff;
      padding: 20px 16px;
      text-align: center;
      box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    }

    header h1 {
      margin: 0 0 6px;
      font-size: 1.6rem;
      letter-spacing: 0.3px;
    }

    header p {
      margin: 0;
      font-size: 0.95rem;
      opacity: 0.95;
    }

    .container {
      max-width: 1120px;
      margin: 24px auto;
      padding: 0 16px 40px;
      display: grid;
      grid-template-columns: 360px 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 900px) {
      .container {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--card);
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.08);
      border-top: 5px solid var(--primary);
    }

    .panel.secondary {
      border-top-color: var(--secondary);
    }

    .panel h2 {
      margin: 0 0 14px;
      font-size: 1.15rem;
      color: var(--primary);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .panel.secondary h2 {
      color: #0077b6;
    }

    .form-group {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-weight: 600;
      font-size: 0.88rem;
      margin-bottom: 6px;
      color: #374151;
    }

    input[type="text"],
    input[type="password"],
    select,
    textarea {
      width: 100%;
      padding: 10px 12px;
      border: 2px solid var(--border);
      border-radius: 10px;
      font-size: 0.92rem;
      font-family: inherit;
      transition: border-color 0.2s, box-shadow 0.2s;
      background: #fff;
    }

    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--secondary);
      box-shadow: 0 0 0 3px rgba(0, 180, 216, 0.18);
    }

    textarea {
      resize: vertical;
      min-height: 76px;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    button {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.1s, opacity 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    button:active {
      transform: scale(0.98);
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .btn-primary {
      background: linear-gradient(90deg, var(--primary), #ff8800);
      color: #fff;
      flex: 1;
    }

    .btn-secondary {
      background: var(--secondary);
      color: #fff;
    }

    .btn-success {
      background: var(--success);
      color: #064e3b;
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .btn-warning {
      background: var(--accent);
      color: #422006;
    }

    .btn-outline {
      background: #fff;
      color: #374151;
      border: 2px solid var(--border);
    }

    .api-box {
      background: #fffbeb;
      border: 2px dashed var(--accent);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 16px;
    }

    .api-box small {
      display: block;
      margin-top: 6px;
      color: var(--muted);
      font-size: 0.8rem;
      line-height: 1.4;
    }

    .api-box a {
      color: #0077b6;
      font-weight: 600;
      text-decoration: none;
    }

    .api-box a:hover {
      text-decoration: underline;
    }

    .status {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.86rem;
      display: none;
      line-height: 1.45;
    }

    .status.show {
      display: block;
    }

    .status.loading {
      background: #e0f2fe;
      color: #075985;
      border: 1px solid #7dd3fc;
    }

    .status.error {
      background: #ffe4e6;
      color: #9f1239;
      border: 1px solid #fda4af;
    }

    .status.ok {
      background: #d1fae5;
      color: #065f46;
      border: 1px solid #6ee7b7;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
      padding-bottom: 12px;
      border-bottom: 2px dashed var(--border);
    }

    .edit-badge {
      background: #fef3c7;
      color: #92400e;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
    }

    /* Area LKPD (A4 Preview) */
    #lkpdPaper {
      background: #ffffff;
      border: 2px solid #cbd5e1;
      border-radius: 12px;
      padding: 28px 32px;
      min-height: 600px;
      line-height: 1.55;
      color: #111827;
    }

    #lkpdPaper[contenteditable="true"]:focus {
      outline: 2px solid var(--secondary);
      outline-offset: 2px;
    }

    .lkpd-header {
      border: 2px solid var(--primary);
      border-radius: 10px;
      padding: 14px 16px;
      margin-bottom: 18px;
      background: #fff7ed;
    }

    .lkpd-title {
      margin: 0 0 6px;
      font-size: 1.35rem;
      text-transform: uppercase;
      color: var(--primary);
      text-align: center;
      letter-spacing: 0.5px;
    }

    .lkpd-subtitle {
      margin: 0 0 12px;
      text-align: center;
      font-size: 0.95rem;
      font-weight: 600;
      color: #374151;
    }

    .identitas-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    .identitas-table td {
      padding: 4px 8px;
      border: 1px solid #d1d5db;
      background: #fff;
    }

    .lkpd-section {
      margin-top: 16px;
      page-break-inside: avoid;
    }

    .lkpd-section h3 {
      margin: 0 0 8px;
      font-size: 1.02rem;
      padding: 6px 10px;
      border-left: 5px solid var(--secondary);
      background: #ecfeff;
      color: #0e7490;
    }

    .lkpd-table {
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0;
      font-size: 0.9rem;
    }

    .lkpd-table th,
    .lkpd-table td {
      border: 1px solid #374151;
      padding: 8px;
      text-align: left;
      vertical-align: top;
    }

    .lkpd-table th {
      background: #fef3c7;
      color: #111827;
      font-weight: 700;
    }

    .lkpd-table td.space-cell {
      height: 46px;
    }

    .answer-lines {
      margin: 8px 0 14px;
    }

    .answer-line {
      border-bottom: 1px dashed #6b7280;
      height: 28px;
      width: 100%;
    }

    .answer-box {
      border: 1px solid #4b5563;
      border-radius: 6px;
      min-height: 90px;
      padding: 8px;
      margin: 8px 0 14px;
      background: #fff;
    }

    .question-item {
      margin-bottom: 14px;
      page-break-inside: avoid;
    }

    /* Mode Cetak A4 Hitam Putih Rapi */
    @page {
      size: A4 portrait;
      margin: 15mm;
    }

    @media print {
      body {
        background: #fff !important;
        color: #000 !important;
      }

      header,
      .no-print {
        display: none !important;
      }

      .container {
        display: block !important;
        margin: 0 !important;
        padding: 0 !important;
        max-width: 100% !important;
      }

      .panel.secondary {
        border: none !important;
        box-shadow: none !important;
        padding: 0 !important;
        margin: 0 !important;
      }

      #lkpdPaper {
        border: none !important;
        padding: 0 !important;
        border-radius: 0 !important;
      }

      .lkpd-header {
        background: #fff !important;
        border: 2px solid #000 !important;
        border-radius: 0 !important;
      }

      .lkpd-title,
      .lkpd-subtitle,
      .lkpd-section h3 {
        color: #000 !important;
      }

      .lkpd-section h3 {
        background: #f2f2f2 !important;
        border-left: 4px solid #000 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .lkpd-table th {
        background: #efefef !important;
        color: #000 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .lkpd-table th,
      .lkpd-table td,
      .identitas-table td,
      .answer-box {
        border-color: #000 !important;
      }

      .answer-line {
        border-bottom: 1px solid #555 !important;
      }
    }
  </style>
</head>
<body>
  <header class="no-print">
    <h1>Generator LKPD Fisika Kelas XI</h1>
    <p>Rancang lembar kerja berbasis berpikir kritis — siap diedit, dicetak A4, dan diunduh ke Word</p>
  </header>

  <main class="container">
    <!-- PANEL KIRI: KONTROL & FORM -->
    <section class="panel no-print">
      <h2>⚙️ Pengaturan LKPD</h2>

      <div class="api-box">
        <label for="apiKeyInput">Kunci API Gemini</label>
        <input type="password" id="apiKeyInput" placeholder="Masukkan API Key Gemini...">
        <div class="btn-row">
          <button type="button" class="btn-secondary" id="saveKeyBtn">Simpan</button>
          <button type="button" class="btn-danger" id="deleteKeyBtn">Hapus Kunci</button>
        </div>
        <small>
          Kunci disimpan di <code>localStorage</code> browser Anda dan tidak ditulis di dalam kode.
          Dapatkan kunci di
          <a href="https://aistudio.google.com/apikey" target="_blank" rel="noopener noreferrer">aistudio.google.com/apikey</a>.
        </small>
      </div>

      <div class="form-group">
        <label for="tpInput">Tujuan Pembelajaran (TP)</label>
        <textarea id="tpInput">Menganalisis karakteristik gelombang mekanik (gelombang transversal dan longitudinal) serta besaran-besarannya (amplitudo, panjang gelombang, frekuensi, periode, dan cepat rambat) melalui pengamatan gejala nyata di sekitar.</textarea>
      </div>

      <div class="form-group">
        <label for="kegiatanInput">Jenis Kegiatan</label>
        <select id="kegiatanInput">
          <option value="pengamatan" selected>Pengamatan</option>
          <option value="percobaan">Percobaan</option>
          <option value="diskusi">Diskusi</option>
          <option value="proyek mini">Proyek Mini</option>
        </select>
      </div>

      <div class="form-group">
        <label for="waktuInput">Alokasi Waktu</label>
        <input type="text" id="waktuInput" value="2 x 45 menit" placeholder="Contoh: 2 x 45 menit">
      </div>

      <div class="form-group">
        <label for="modeKerjaInput">Bentuk Kerja</label>
        <select id="modeKerjaInput">
          <option value="individu">Individu</option>
          <option value="kelompok" selected>Kelompok</option>
        </select>
      </div>

      <div class="btn-row">
        <button type="button" class="btn-primary" id="generateBtn">✨ Buat LKPD dengan AI</button>
      </div>
      <div class="btn-row">
        <button type="button" class="btn-warning" id="sampleBtn">📄 Muat Contoh Gelombang Mekanik</button>
      </div>

      <div id="statusBox" class="status" role="status" aria-live="polite"></div>
    </section>

    <!-- PANEL KANAN: HASIL LKPD -->
    <section class="panel secondary">
      <div class="toolbar no-print">
        <div>
          <h2 style="margin:0;">📝 Pratinjau &amp; Edit LKPD</h2>
        </div>
        <div class="btn-row" style="margin:0;">
          <span class="edit-badge">Klik teks untuk mengedit</span>
          <button type="button" class="btn-outline" id="printBtn">🖨️ Cetak A4</button>
          <button type="button" class="btn-success" id="wordBtn">⬇️ Unduh Word</button>
        </div>
      </div>

      <article id="lkpdPaper" contenteditable="true" spellcheck="false"></article>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "gemini_api_key_lkpd_fisika";
    const MODELS = [
      "gemini-2.5-flash",
      "gemini-2.5-flash-lite",
      "gemini-flash-latest"
    ];

    const apiKeyInput = document.getElementById("apiKeyInput");
    const saveKeyBtn = document.getElementById("saveKeyBtn");
    const deleteKeyBtn = document.getElementById("deleteKeyBtn");
    const tpInput = document.getElementById("tpInput");
    const kegiatanInput = document.getElementById("kegiatanInput");
    const waktuInput = document.getElementById("waktuInput");
    const modeKerjaInput = document.getElementById("modeKerjaInput");
    const generateBtn = document.getElementById("generateBtn");
    const sampleBtn = document.getElementById("sampleBtn");
    const printBtn = document.getElementById("printBtn");
    const wordBtn = document.getElementById("wordBtn");
    const statusBox = document.getElementById("statusBox");
    const lkpdPaper = document.getElementById("lkpdPaper");

    function showStatus(message, type) {
      statusBox.textContent = message;
      statusBox.className = "status show " + type;
    }

    function clearStatus() {
      statusBox.textContent = "";
      statusBox.className = "status";
    }

    // Load saved API key
    const savedKey = localStorage.getItem(STORAGE_KEY);
    if (savedKey) {
      apiKeyInput.value = savedKey;
    }

    saveKeyBtn.addEventListener("click", () => {
      const key = apiKeyInput.value.trim();
      if (!key) {
        showStatus("Silakan masukkan Kunci API Gemini terlebih dahulu.", "error");
        return;
      }
      localStorage.setItem(STORAGE_KEY, key);
      showStatus("Kunci API Gemini berhasil disimpan di browser Anda.", "ok");
    });

    deleteKeyBtn.addEventListener("click", () => {
      localStorage.removeItem(STORAGE_KEY);
      apiKeyInput.value = "";
      showStatus("Kunci API Gemini telah dihapus dari browser.", "ok");
    });

    function getActiveApiKey() {
      return (apiKeyInput.value.trim() || localStorage.getItem(STORAGE_KEY) || "").trim();
    }

    function getSampleLKPD() {
      const waktu = waktuInput.value.trim() || "2 x 45 menit";
      const kegiatan = kegiatanInput.value || "pengamatan";
      const modeKerja = modeKerjaInput.value || "kelompok";

      return `
        <div class="lkpd-header">
          <h2 class="lkpd-title">LEMBAR KERJA PESERTA DIDIK (LKPD)</h2>
          <p class="lkpd-subtitle">Fisika Kelas XI &bull; Gelombang Mekanik</p>
          <table class="identitas-table">
            <tr>
              <td style="width:50%;"><strong>Mata Pelajaran:</strong> Fisika</td>
              <td style="width:50%;"><strong>Jenis Kegiatan:</strong> ${capitalize(kegiatan)}</td>
            </tr>
            <tr>
              <td><strong>Kelas / Semester:</strong> XI / ................</td>
              <td><strong>Alokasi Waktu:</strong> ${escapeHtml(waktu)}</td>
            </tr>
            <tr>
              <td><strong>Bentuk Kerja:</strong> ${capitalize(modeKerja)}</td>
              <td><strong>Kode / Kelompok:</strong> ............................</td>
            </tr>
          </table>
        </div>

        <div class="lkpd-section">
          <h3>A. Tujuan Pembelajaran</h3>
          <p>${escapeHtml(tpInput.value.trim() || "Menganalisis karakteristik gelombang mekanik dan besaran-besarannya melalui pengamatan gejala nyata.")}</p>
        </div>

        <div class="lkpd-section">
          <h3>B. Petunjuk Kegiatan</h3>
          <ol>
            <li>Bacalah setiap instruksi dengan saksama sebelum melakukan pengamatan.</li>
            <li>Siapkan alat sederhana: seutas tali (sekitar 2 meter) atau slinki, baskom berisi air, dan benda kecil ringan (misal potongan kertas/gabus) sebagai pelampung.</li>
            <li>Lakukan pengamatan secara jujur dan teliti. Catat apa yang benar-benar terjadi, bukan yang seharusnya menurut buku.</li>
            <li>Diskusikan setiap pertanyaan analisis dengan menggunakan bukti dari hasil pengamatanmu.</li>
          </ol>
        </div>

        <div class="lkpd-section">
          <h3>C. Langkah Kegiatan (Pengamatan)</h3>
          <ol>
            <li><strong>Pengamatan 1 (Tali/Slinki):</strong> Rentangkan tali di lantai atau meja datar. Getarkan salah satu ujungnya ke kiri–kanan secara perlahan lalu lebih cepat. Amati arah getaran tanganmu dan arah rambat bentuk gelombang.</li>
            <li><strong>Pengamatan 2 (Gelombang Dorongan):</strong> Jika menggunakan slinki, dorong dan tarik ujungnya searah panjang slinki. Bandingkan pola yang muncul dengan Pengamatan 1.</li>
            <li><strong>Pengamatan 3 (Permukaan Air):</strong> Letakkan potongan kertas kecil di permukaan air yang tenang. Jatuhkan satu tetes air atau ketuk permukaan air di sisi lain baskom. Amati gerakan kertas tersebut saat gelombang lewat.</li>
            <li><strong>Prediksi &amp; Uji:</strong> Jika kamu menggetarkan tali lebih cepat tanpa mengubah tegangannya, apa yang berubah pada jarak antar puncak gelombang? Uji dugaanmu dan catat hasilnya.</li>
          </ol>
        </div>

        <div class="lkpd-section">
          <h3>D. Tabel Pengamatan</h3>
          <table class="lkpd-table">
            <thead>
              <tr>
                <th style="width:6%;">No</th>
                <th style="width:24%;">Objek &amp; Perlakuan</th>
                <th style="width:24%;">Arah Getar Medium</th>
                <th style="width:22%;">Arah Rambat Gelombang</th>
                <th style="width:24%;">Hal Menarik yang Terlihat</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>1</td>
                <td>Tali digetarkan perlahan ke kiri–kanan</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
              <tr>
                <td>2</td>
                <td>Tali digetarkan lebih cepat ke kiri–kanan</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
              <tr>
                <td>3</td>
                <td>Slinki didorong–tarik searah panjangnya</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
              <tr>
                <td>4</td>
                <td>Air ditetesi + kertas kecil di permukaan</td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
                <td class="space-cell"></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="lkpd-section">
          <h3>E. Pertanyaan Analisis (Berpikir Kritis)</h3>

          <div class="question-item">
            <strong>1.</strong> Berdasarkan Pengamatan 3, apakah potongan kertas ikut berpindah jauh bersama gelombang air? Jelaskan apa yang sebenarnya berpindah dalam sebuah gelombang mekanik!
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>

          <div class="question-item">
            <strong>2.</strong> Bandingkan arah getar dan arah rambat pada Pengamatan 1 dan Pengamatan 2. Buatlah klasifikasi dengan bahasamu sendiri!
            <div class="answer-box"></div>
          </div>

          <div class="question-item">
            <strong>3.</strong> Ketika frekuensi getaran tali diperbesar (digetarkan lebih cepat), bagaimana perubahan jarak antar puncak gelombang (panjang gelombang)? Menurutmu, apakah cepat rambat gelombang di tali ikut berubah secara drastis? Berikan alasanmu!
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>

          <div class="question-item">
            <strong>4.</strong> Jika tali digetarkan di ruang hampa (tanpa udara), apakah gelombang pada tali tetap dapat merambat? Bagaimana dengan bunyi tepuk tangan di ruang hampa? Jelaskan perbedaannya!
            <div class="answer-box"></div>
          </div>
        </div>

        <div class="lkpd-section">
          <h3>F. Refleksi</h3>
          <div class="question-item">
            <strong>1.</strong> Konsep apa yang awalnya terasa membingungkan, tetapi mulai kamu pahami setelah pengamatan hari ini?
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>
          <div class="question-item">
            <strong>2.</strong> Tuliskan satu pertanyaan baru tentang gelombang yang masih membuatmu penasaran!
            <div class="answer-lines">
              <div class="answer-line"></div>
              <div class="answer-line"></div>
            </div>
          </div>
        </div>
      `;
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function capitalize(str) {
      return str ? str.charAt(0).toUpperCase() + str.slice(1) : "";
    }

    // Load sample on startup
    lkpdPaper.innerHTML = getSampleLKPD();

    sampleBtn.addEventListener("click", () => {
      lkpdPaper.innerHTML = getSampleLKPD();
      showStatus("Contoh LKPD Gelombang Mekanik berhasil dimuat. Anda bisa langsung mengedit, mencetak, atau mengunduh.", "ok");
    });

    function buildPrompt() {
      const tp = tpInput.value.trim();
      const kegiatan = kegiatanInput.value;
      const waktu = waktuInput.value.trim();
      const modeKerja = modeKerjaInput.value;

      return `Anda adalah guru Fisika kelas XI yang merancang Lembar Kerja Peserta Didik (LKPD) bermakna yang membuat murid berpikir kritis, bukan sekadar menyalin definisi dari buku.

Buatlah LKPD lengkap dalam format HTML murni (hanya isi di dalam container LKPD, TANPA tag <html>, <head>, <body>, <style>, dan TANPA markdown code fence \`\`\`html).

Data input guru:
- Mata pelajaran: Fisika Kelas XI
- Tujuan Pembelajaran (TP): ${tp}
- Jenis kegiatan: ${kegiatan}
- Alokasi waktu: ${waktu}
- Bentuk kerja: ${modeKerja}

Aturan WAJIB:
1. JANGAN meminta nama lengkap, NIS, alamat, atau data pribadi murid. Untuk identitas cukup gunakan Mata Pelajaran, Kelas/Semester, Jenis Kegiatan, Alokasi Waktu, Bentuk Kerja, dan Kode/Kelompok.
2. Struktur wajib menggunakan kelas CSS berikut agar rapi saat tampil & dicetak:
   - Header: <div class="lkpd-header"> berisi <h2 class="lkpd-title">LEMBAR KERJA PESERTA DIDIK (LKPD)</h2>, <p class="lkpd-subtitle">...</p>, dan <table class="identitas-table">...</table>
   - Setiap bagian: <div class="lkpd-section"> dengan judul <h3>...</h3> untuk:
     A. Tujuan Pembelajaran
     B. Petunjuk Kegiatan
     C. Langkah Kegiatan
     D. Tabel Pengamatan (gunakan <table class="lkpd-table"> dengan sel kosong <td class="space-cell"></td> untuk diisi murid)
     E. Pertanyaan (minimal 4 pertanyaan analisis/HOTS yang merujuk ke hasil pengamatan/kegiatan, bukan hafalan)
     F. Refleksi (minimal 2 pertanyaan refleksi bermakna)
3. Setiap pertanyaan harus punya ruang jawaban yang cukup menggunakan:
   - <div class="answer-lines"><div class="answer-line"></div><div class="answer-line"></div><div class="answer-line"></div></div>
   atau
   - <div class="answer-box"></div>
4. Gunakan Bahasa Indonesia yang jelas, komunikatif, dan cocok untuk siswa SMA kelas XI.
5. Jangan sertakan kunci jawaban.`;
    }

    async function callGeminiWithFallback(apiKey, prompt) {
      let lastError = null;

      for (let i = 0; i < MODELS.length; i++) {
        const model = MODELS[i];
        showStatus(`Sedang menyusun LKPD menggunakan model ${model} (${i + 1}/${MODELS.length})...`, "loading");

        try {
          const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent`;
          const response = await fetch(url, {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
              "x-goog-api-key": apiKey
            },
            body: JSON.stringify({
              contents: [{ parts: [{ text: prompt }] }],
              generationConfig: {
                temperature: 0.7
              }
            })
          });

          const rawText = await response.text();
          let data = null;
          try {
            data = JSON.parse(rawText);
          } catch (_) {
            data = null;
          }

          if (!response.ok) {
            const errMsg = (data && data.error && data.error.message) ? data.error.message : rawText || response.statusText;
            const errStatus = response.status;

            // Berhenti segera jika kunci ditolak
            if (errStatus === 401 || errStatus === 403 || /api key not valid/i.test(errMsg)) {
              throw {
                stop: true,
                friendly: "Kunci API Gemini ditolak atau tidak valid. Periksa kembali kunci Anda lalu klik Simpan.",
                raw: `HTTP ${errStatus}: ${errMsg}`
              };
            }

            // Pindah ke model berikutnya jika 404, 429, 500, 503
            if ([404, 429, 500, 503].includes(errStatus)) {
              lastError = {
                friendly: `Model ${model} sedang tidak tersedia atau sibuk.`,
                raw: `HTTP ${errStatus}: ${errMsg}`
              };
              continue;
            }

            // Error lain yang tidak terduga
            throw {
              stop: true,
              friendly: "Terjadi kendala saat menghubungi layanan Gemini.",
              raw: `HTTP ${errStatus}: ${errMsg}`
            };
          }

          const candidateText = data &&
            data.candidates &&
            data.candidates[0] &&
            data.candidates[0].content &&
            data.candidates[0].content.parts &&
            data.candidates[0].content.parts.map(p => p.text || "").join("\n");

          if (!candidateText) {
            lastError = {
              friendly: `Model ${model} mengembalikan respons kosong.`,
              raw: "Empty candidate text"
            };
            continue;
          }

          return { html: cleanGeneratedHtml(candidateText), model };
        } catch (err) {
          if (err && err.stop) {
            throw err;
          }
          lastError = {
            friendly: `Gagal terhubung ke model ${model}. Periksa koneksi internet Anda.`,
            raw: err && err.message ? err.message : String(err)
          };
        }
      }

      throw lastError || {
        friendly: "Semua model cadangan gagal merespons. Coba beberapa saat lagi.",
        raw: "All fallback models failed"
      };
    }

    function cleanGeneratedHtml(text) {
      return text
        .replace(/^```html\s*/i, "")
        .replace(/^```\s*/i, "")
        .replace(/\s*```$/i, "")
        .trim();
    }

    generateBtn.addEventListener("click", async () => {
      const apiKey = getActiveApiKey();
      if (!apiKey) {
        showStatus("Masukkan dan simpan Kunci API Gemini terlebih dahulu, atau klik 'Muat Contoh Gelombang Mekanik'.", "error");
        return;
      }
      if (!tpInput.value.trim()) {
        showStatus("Tujuan Pembelajaran (TP) tidak boleh kosong.", "error");
        return;
      }

      generateBtn.disabled = true;
      try {
        const result = await callGeminiWithFallback(apiKey, buildPrompt());
        lkpdPaper.innerHTML = result.html;
        showStatus(`LKPD berhasil dibuat dengan model ${result.model}. Silakan periksa dan edit jika diperlukan sebelum dicetak.`, "ok");
      } catch (err) {
        const friendly = err.friendly || "Gagal membuat LKPD.";
        const raw = err.raw || "Unknown error";
        showStatus(`${friendly} [Kode/Detail: ${raw}]`, "error");
      } finally {
        generateBtn.disabled = false;
      }
    });

    printBtn.addEventListener("click", () => {
      window.print();
    });

    wordBtn.addEventListener("click", () => {
      const content = lkpdPaper.innerHTML;
      const wordHtml = `
        <html xmlns:o="urn:schemas-microsoft-com:office:office"
              xmlns:w="urn:schemas-microsoft-com:office:word"
              xmlns="http://www.w3.org/TR/REC-html40">
        <head>
          <meta charset="utf-8">
          <title>LKPD Fisika Kelas XI</title>
          <style>
            body { font-family: Calibri, Arial, sans-serif; font-size: 11pt; color: #000; line-height: 1.4; }
            .lkpd-header { border: 1.5pt solid #000; padding: 10pt; margin-bottom: 12pt; }
            .lkpd-title { text-align: center; font-size: 14pt; margin: 0 0 4pt; }
            .lkpd-subtitle { text-align: center; font-size: 11pt; margin: 0 0 8pt; font-weight: bold; }
            table { width: 100%; border-collapse: collapse; margin: 8pt 0; }
            th, td { border: 1pt solid #000; padding: 6pt; vertical-align: top; text-align: left; }
            th { background-color: #efefef; font-weight: bold; }
            td.space-cell { height: 34pt; }
            h3 { font-size: 11.5pt; margin: 12pt 0 6pt; padding: 3pt 6pt; background-color: #f2f2f2; border-left: 3pt solid #000; }
            .answer-line { border-bottom: 1pt dashed #555; height: 20pt; margin-bottom: 2pt; }
            .answer-box { border: 1pt solid #000; height: 70pt; margin: 6pt 0 10pt; }
            .question-item { margin-bottom: 10pt; }
          </style>
        </head>
        <body>${content}</body>
        </html>
      `;

      const blob = new Blob(["\ufeff", wordHtml], { type: "application/msword" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "LKPD_Fisika_Kelas_XI.doc";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showStatus("File Word (LKPD_Fisika_Kelas_XI.doc) berhasil diunduh.", "ok");
    });
  </script>
</body>
</html>
index.html
Menampilkan index.html.
