
Conversation with Gemini
saya ingin membuat aplikasi label untuk postek c128/200s untuk label 100 x 150 mm dengan format seperti gambar nah saya ingin masternya ada di sheets itu ketika saya mengganti format yang ada di sheets jadi di web githubnya berubah tampilanya

Untuk membuat aplikasi cetak label 100 x 150 mm untuk Postek C168/200s (sering disebut C128/200s pada penulisan umum) yang tampilannya di GitHub Pages langsung berubah saat master/format di Google Sheets diubah, arsitektur paling stabil adalah Google Sheets (sebagai Master Data & Layout Config) → Apps Script Web App / Published CSV/JSON → Web App di GitHub Pages → Cetak via Browser (@page 100mm 150mm) atau Driver Postek.

Pemetaan Elemen Label (Sesuai Gambar 1 & 2)
No	Elemen di Label	Sumber / Aturan
1	QR Code Website	Statis: [https://greenrebelfoods.com/](https://greenrebelfoods.com/)
2	Brand	Statis: Green Rebel
3	Nama Barang	Dinamis dari Master Produk (B2B Sate Jamur Bumbu Maranggi...)
4	Barcode 1D (GTIN)	Dinamis dari Master Produk (mis. Code128/EAN-13)
5	Angka GTIN	Dinamis dari Master Produk (18991071680330)
6	QR Code Gabungan	Dinamis hasil template #: GTIN#NamaBarang#Best Before : ...#Lot : ...
7	Best Before	Input manual tanggal, prefix tetap Best Before : 
8	Lot	Input manual nomor lot, prefix tetap Lot : 
9–12	Nett, Gross, Contained, Storage	Dinamis dari Master Produk
13–14	Produced By & Alamat / Allergen	Statis / Master Layout di Sheets
15	Logo Halal Indonesia	
Aset gambar statis (lebih aman disimpan di repo GitHub agar tidak broken link saat cetak) 
WhatsApp Image 2026-12-31 at 15.09.47.jpeg
+ 1

Arsitektur Agar Perubahan di Sheets Langsung Mengubah Web GitHub
Google Sheets (2 Tab Utama):

Master_Produk: sku, nama_barang, gtin, nett_gr, gross_gr, contained, storage.

Layout_Config: menyimpan koordinat/ukuran/visibilitas & teks default (mis. qr_url, brand_text, produced_by, allergen_text, qr_pattern, font_scale, margin_mm) agar perubahan format di Sheets terbaca web.

Google Apps Script (Deploy as Web App - doGet):

Mengembalikan JSON (ContentService.MimeType.JSON) berisi products, config, dan updatedAt.

Tambahkan cache singkat (CacheService) dan tombol Refresh Master di web GitHub (plus polling ringan tiap beberapa detik jika perlu) agar perubahan tidak tertahan cache browser.

Web App di GitHub Pages (index.html + JS):

Render label di dalam kontainer 100mm x 150mm (gunakan JsBarcode untuk item 4/5 dan qrcode untuk item 1 & 6).

Terapkan aturan cetak CSS:

CSS
@page { size: 100mm 150mm; margin: 0; }
@media print {
  body { margin: 0; }
  .no-print { display: none; }
  .label { width: 100mm; height: 150mm; page-break-after: always; }
}
Catatan Khusus Postek C168/200s:

Cetak dari browser sangat bergantung pada driver Windows Postek (pastikan Paper Size di Printing Preferences diset 100 x 150 mm, Darkness/Speed sesuai ribbon & thermal paper, dan skala cetak 100% / Actual Size).

Jika hasil barcode 1D (no. 4) kurang tajam saat di-scan scanner industri, pertimbangkan opsi ekspor ZPL/PPLB/TSPL (bahasa printer Postek) atau gunakan resolusi tinggi/SVG di HTML.

Starter Code (Siap Taruh di Repo GitHub)
Simpan sebagai index.html (ganti API_URL dengan URL Apps Script Anda):

HTML
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Postek Label 100x150mm</title>
  <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
  <style>
    :root { --w: 100mm; --h: 150mm; }
    body { font-family: Arial, sans-serif; margin: 0; background: #f2f2f2; }
    .toolbar { padding: 12px; display: flex; gap: 8px; flex-wrap: wrap; background: #fff; border-bottom: 1px solid #ddd; }
    .stage { padding: 16px; display: flex; justify-content: center; }
    .label {
      width: var(--w); height: var(--h); background: #fff; box-sizing: border-box;
      padding: 4mm; display: flex; flex-direction: column; justify-content: space-between;
      border: 1px dashed #999;
    }
    .top { display: flex; gap: 3mm; align-items: center; }
    .brand { font-size: 22pt; font-weight: 800; line-height: 1; }
    .prod-name { font-size: 11pt; font-weight: 700; margin-top: 1.5mm; }
    .barcode-box { text-align: center; margin: 2mm 0; }
    .mid { display: flex; gap: 3mm; align-items: center; }
    .meta { font-size: 9pt; line-height: 1.35; }
    .specs { font-size: 9.5pt; line-height: 1.4; }
    .footer { display: flex; justify-content: space-between; align-items: flex-end; gap: 2mm; font-size: 7.5pt; }
    .halal { width: 14mm; height: auto; object-fit: contain; }
    @page { size: 100mm 150mm; margin: 0; }
    @media print {
      body { background: #fff; }
      .toolbar { display: none; }
      .stage { padding: 0; }
      .label { border: none; page-break-after: always; }
    }
  </style>
</head>
<body>
  <div class="toolbar">
    <select id="productSelect"></select>
    <input id="bestBefore" placeholder="Tanggal Best Before (mis. 02 JUN 2028)" />
    <input id="lotInput" placeholder="Nomor Lot (mis. BF120BA101)" />
    <button onclick="loadMaster(true)">Refresh Sheets</button>
    <button onclick="window.print()">Print 100x150</button>
  </div>

  <div class="stage">
    <div class="label" id="label">
      <div>
        <div class="top">
          <div id="qrWeb"></div>
          <div class="brand" id="brandText">Green Rebel</div>
        </div>
        <div class="prod-name" id="prodName">-</div>
        <div class="barcode-box"><svg id="barcode"></svg></div>
        <div class="mid">
          <div id="qrPayload"></div>
          <div class="meta">
            <div id="bbText">Best Before : </div>
            <div id="lotText">Lot : </div>
          </div>
        </div>
        <div class="specs" id="specsBox"></div>
      </div>
      <div class="footer">
        <div id="footerText"></div>
        <img class="halal" src="./assets/halal-indonesia.png" alt="Halal" />
      </div>
    </div>
  </div>

  <script>
    const API_URL = "GANTI_DENGAN_URL_WEB_APP_APPS_SCRIPT";
    let state = { products: [], config: {} };

    async function loadMaster(force = false) {
      const url = API_URL + (force ? (API_URL.includes("?") ? "&" : "?") + "t=" + Date.now() : "");
      const res = await fetch(url);
      state = await res.json();
      const sel = document.getElementById("productSelect");
      const prev = sel.value;
      sel.innerHTML = state.products.map((p, i) => `<option value="${i}">${p.nama_barang}</option>`).join("");
      if (prev && state.products[prev]) sel.value = prev;
      render();
    }

    function render() {
      const cfg = state.config || {};
      const p = state.products[document.getElementById("productSelect").value] || {};
      const bb = `Best Before : ${document.getElementById("bestBefore").value.trim()}`;
      const lot = `Lot : ${document.getElementById("lotInput").value.trim()}`;

      document.getElementById("brandText").textContent = cfg.brand_text || "Green Rebel";
      document.getElementById("prodName").textContent = p.nama_barang || "";
      document.getElementById("bbText").textContent = bb;
      document.getElementById("lotText").textContent = lot;

      document.getElementById("specsBox").innerHTML = `
        <div>Nett Weight (gr): ${p.nett_gr || ""}</div>
        <div>Gross Weight (gr): ${p.gross_gr || ""}</div>
        <div>Contained : ${p.contained || ""}</div>
        <div>Storage : ${p.storage || ""}</div>
      `;
      document.getElementById("footerText").innerHTML = `
        <div><strong>Produced By</strong><br>${(cfg.produced_by || "").replace(/\n/g, "<br>")}</div>
        <div>${(cfg.allergen_text || "").replace(/\n/g, "<br>")}</div>
      `;

      // QR 1 (Website)
      const qrWebEl = document.getElementById("qrWeb");
      qrWebEl.innerHTML = "";
      new QRCode(qrWebEl, { text: cfg.qr_url || "https://greenrebelfoods.com/", width: 76, height: 76 });

      // Barcode 1D (4 & 5)
      if (p.gtin) {
        JsBarcode("#barcode", String(p.gtin), { format: "CODE128", width: 2, height: 65, displayValue: true, fontSize: 13 });
      }

      // QR 6 (tampil bila komponen utama terisi)
      const qrPayEl = document.getElementById("qrPayload");
      qrPayEl.innerHTML = "";
      const ready = p.gtin && p.nama_barang && document.getElementById("bestBefore").value.trim() && document.getElementById("lotInput").value.trim();
      if (ready) {
        const payload = `${p.gtin}#${p.nama_barang}#${bb}#${lot}`;
        new QRCode(qrPayEl, { text: payload, width: 88, height: 88 });
      }
    }

    ["productSelect", "bestBefore", "lotInput"].forEach(id => {
      document.getElementById(id).addEventListener("input", render);
      document.getElementById(id).addEventListener("change", render);
    });

    loadMaster();
  </script>
</body>
</html>
Langkah Implementasi & Verifikasi
1
Siapkan Master di Google Sheets
10-15 mnt
Buat tab Master_Produk dan Layout_Config sesuai kolom di atas, lalu isi minimal 1 produk uji.
Verification: Baris produk dan konfigurasi terbaca jelas tanpa merge cell pada baris data.

2
Publikasikan Apps Script Web App
10 mnt
Buat endpoint doGet() yang mengembalikan JSON { products, config }, deploy sebagai Web app (Execute as: Me, Who has access: Anyone).
Verification: Membuka URL Web App di tab baru menampilkan JSON valid berisi daftar produk.

3
Upload ke GitHub Pages & Uji Cetak
10 mnt
Masukkan index.html dan aset logo halal ke repo GitHub, aktifkan GitHub Pages, lalu uji Refresh Sheets setelah mengubah nilai di Layout_Config.
Verification: Perubahan teks/format di Sheets muncul di halaman GitHub, dan Print Preview menunjukkan ukuran tepat 100mm x 150mm.

saya ingin membuat aplikasi label untuk postek c128/200s untuk label 100 x 150 mm dengan format seperti gambar nah saya ingin masternya ada di sheets itu ketika saya mengganti format yang ada di sheets jadi di web githubnya berubah tampilanya master produk ada di sheets berikut , master format nya ada di gambar 4 ,untuk hasil dari gambar 5 jadi ketika saya simpan hasil dari barcode yang saya buat bisa tampil di sheets format label besar , saya ingin agar di buatkan github nya 2 tampilan 1. adalah form buat 2, adalah hasil berisi data + label jadinya yang bisa di klik , lalu di form input formatnya di sesuaikan gambar 1 dan keterangan di gambar 2 jadi intinya saya hanya filter aja contoh saya ingin bikin barcode mushroom soup nah nanti tampilan di situ muncul langsung barcode nya sesuai gambar 1 dan saya hanya mengisi best befor dan lot

Siap! Alurnya sekarang sudah sangat jelas dan langsung nyambung dengan 3 tab di Google Sheets Anda: Master Produk, Master Format, dan Format Label Besar.   
image_254ae8.jpg
+ 4

Untuk memenuhi permintaan Anda—2 tampilan di GitHub Pages (1. Form Buat dengan filter produk seperti Mushroom Soup dan input Best Before + Lot, 2. Hasil berisi tabel data + label jadi yang bisa diklik untuk preview/print dan otomatis tersimpan ke tab Format Label Besar)—saya siapkan paket lengkap Google Apps Script (Code.gs) + Web App GitHub Pages (index.html).

1. Penyesuaian Skema Sheets Anda
Master Produk: Kolom yang terbaca di gambar Anda: GTIN Pack, GTIN Carton, Product Code, Product Name, Unit, Nett Weight (gr), Subcategory, ACTIVE, Strorage (saya dukung typo Strorage maupun Storage).   
image_2547ff.png

Master Format: Membaca baris No, Keterangan, dan ISI (baris 3–17) agar perubahan URL/brand/produced by/allergen/template QR langsung mengubah tampilan web.   
image_254ae8.jpg
+ 2

Format Label Besar: Menyimpan riwayat label yang disimpan dari web (termasuk Timestamp, Product Code, Nama Barang, GTIN, QR Payload, Best Before, Lot, Nett, Gross, Contained, Storage, Produced By, Allergen, Status).   
image_254ae8.jpg
+ 2

2. Google Apps Script (Code.gs)
Buka Extensions → Apps Script di spreadsheet Anda, tempel kode ini, lalu Deploy → New deployment → Web app (Execute as: Me, Who has access: Anyone).

JavaScript
const SS = SpreadsheetApp.getActiveSpreadsheet();
const SHEET_PRODUCTS = "Master Produk";
const SHEET_FORMAT = "Master Format";
const SHEET_OUTPUT = "Format Label Besar";

function doGet(e) {
  const action = (e && e.parameter && e.parameter.action) || "init";
  try {
    if (action === "init") {
      return jsonOut({
        ok: true,
        updatedAt: new Date().toISOString(),
        products: getProducts_(),
        format: getMasterFormat_(),
        history: getHistory_(100)
      });
    }
    if (action === "history") {
      return jsonOut({ ok: true, history: getHistory_(200) });
    }
    return jsonOut({ ok: false, error: "Unknown action" });
  } catch (err) {
    return jsonOut({ ok: false, error: err.message });
  }
}

function doPost(e) {
  try {
    const body = JSON.parse(e.postData.contents || "{}");
    if (body.action === "saveLabel") {
      const saved = appendLabelToSheet_(body.data || {});
      return jsonOut({ ok: true, saved });
    }
    return jsonOut({ ok: false, error: "Unknown POST action" });
  } catch (err) {
    return jsonOut({ ok: false, error: err.message });
  }
}

function getProducts_() {
  const sh = SS.getSheetByName(SHEET_PRODUCTS);
  if (!sh) return [];
  const rows = sh.getDataRange().getValues();
  if (rows.length < 2) return [];
  const headers = rows[0].map(h => String(h).trim());
  const idx = name => headers.findIndex(h => h.toLowerCase() === name.toLowerCase());

  const iGtinPack = idx("GTIN Pack");
  const iGtinCtn = idx("GTIN Carton");
  const iCode = idx("Product Code");
  const iName = idx("Product Name");
  const iUnit = idx("Unit");
  const iNett = idx("Nett Weight (gr)");
  const iSub = idx("Subcategory");
  const iActive = idx("ACTIVE");
  const iStorage = idx("Strorage") >= 0 ? idx("Strorage") : idx("Storage");

  const out = [];
  for (let r = 1; r < rows.length; r++) {
    const row = rows[r];
    const name = iName >= 0 ? String(row[iName] || "").trim() : "";
    if (!name) continue;
    const active = iActive >= 0 ? String(row[iActive] || "ACTIVE").trim().toUpperCase() : "ACTIVE";
    if (active === "INACTIVE") continue;

    const gtinCtn = iGtinCtn >= 0 ? String(row[iGtinCtn] || "").trim() : "";
    const gtinPack = iGtinPack >= 0 ? String(row[iGtinPack] || "").trim() : "";
    out.push({
      product_code: iCode >= 0 ? String(row[iCode] || "").trim() : "",
      product_name: name,
      unit: iUnit >= 0 ? String(row[iUnit] || "").trim() : "",
      gtin_carton: gtinCtn,
      gtin_pack: gtinPack,
      gtin: gtinCtn || gtinPack,
      nett_weight_gr: iNett >= 0 ? String(row[iNett] || "").trim() : "",
      subcategory: iSub >= 0 ? String(row[iSub] || "").trim() : "",
      storage: iStorage >= 0 ? String(row[iStorage] || "").trim() : ""
    });
  }
  return out;
}

function getMasterFormat_() {
  const sh = SS.getSheetByName(SHEET_FORMAT);
  const defaults = {
    qr_url: "https://greenrebelfoods.com/",
    brand_text: "Green Rebel",
    qr_template: "{{GTIN}}#{{NAMA_BARANG}}#Best Before : {{BEST_BEFORE}}#Lot : {{LOT}}",
    produced_by: "Produced By\nPT. Organik Adil Sejahtera\nTaman Tekno 2 Blok H9 No 03, Tangerang Selatan, Banten - 15314",
    allergen_text: "Manufactured at a facility that processes Wheat, Soy, Peanut, Tree nuts, and Sesame",
    halal_logo_url: "./assets/halal-indonesia.png"
  };
  if (!sh) return defaults;

  const rows = sh.getDataRange().getValues();
  const mapByNo = {};
  for (let r = 2; r < rows.length; r++) {
    const no = String(rows[r][0] || "").trim();
    const ket = String(rows[r][1] || "").trim();
    const isi = String(rows[r][2] || "").trim();
    if (no) mapByNo[no] = { ket, isi };
  }

  if (mapByNo["1"] && mapByNo["1"].isi) defaults.qr_url = mapByNo["1"].isi;
  if (mapByNo["2"] && mapByNo["2"].isi) defaults.brand_text = mapByNo["2"].isi;
  if (mapByNo["13"] && mapByNo["13"].isi) defaults.produced_by = mapByNo["13"].isi;
  if (mapByNo["14"] && mapByNo["14"].isi) defaults.allergen_text = mapByNo["14"].isi;
  if (mapByNo["15"] && mapByNo["15"].isi && /^https?:\/\//i.test(mapByNo["15"].isi)) {
    defaults.halal_logo_url = mapByNo["15"].isi;
  }
  return defaults;
}

function appendLabelToSheet_(d) {
  const sh = SS.getSheetByName(SHEET_OUTPUT);
  if (!sh) throw new Error("Sheet 'Format Label Besar' tidak ditemukan.");

  const now = new Date();
  const row = [
    Utilities.formatDate(now, Session.getScriptTimeZone(), "yyyy-MM-dd HH:mm:ss"),
    d.product_code || "",
    d.nama_barang || "",
    d.gtin || "",
    d.qr_payload || "",
    d.best_before || "",
    d.lot || "",
    d.nett_weight || "",
    d.gross_weight || "",
    d.contained || "",
    d.storage || "",
    d.produced_by || "",
    d.allergen_text || "",
    d.qr_url || "",
    d.brand_text || ""
  ];

  // Jika baris 2 masih kosong dan baris 1 adalah header/template lama, tulis mulai baris terakhir
  sh.appendRow(row);
  return { rowIndex: sh.getLastRow(), timestamp: row[0] };
}

function getHistory_(limit) {
  const sh = SS.getSheetByName(SHEET_OUTPUT);
  if (!sh) return [];
  const rows = sh.getDataRange().getValues();
  if (rows.length <= 1) return [];

  // Deteksi apakah baris 1 adalah header hasil simpanan atau template lama
  const firstCell = String(rows[0][0] || "").trim().toLowerCase();
  const startRow = (firstCell === "timestamp" || firstCell === "waktu") ? 1 : 2;
  const items = [];
  for (let r = rows.length - 1; r >= startRow && items.length < limit; r--) {
    const row = rows[r];
    if (!row.join("").trim()) continue;
    items.push({
      rowIndex: r + 1,
      timestamp: String(row[0] || ""),
      product_code: String(row[1] || ""),
      nama_barang: String(row[2] || ""),
      gtin: String(row[3] || ""),
      qr_payload: String(row[4] || ""),
      best_before: String(row[5] || ""),
      lot: String(row[6] || ""),
      nett_weight: String(row[7] || ""),
      gross_weight: String(row[8] || ""),
      contained: String(row[9] || ""),
      storage: String(row[10] || ""),
      produced_by: String(row[11] || ""),
      allergen_text: String(row[12] || ""),
      qr_url: String(row[13] || ""),
      brand_text: String(row[14] || "")
    });
  }
  return items;
}

function jsonOut(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
3. Web App GitHub Pages (index.html)
Fitur utama yang langsung sesuai permintaan Anda:

Tab 1 — Form Buat: Filter produk (ketik mushroom soup langsung menyaring), preview label 100 x 150 mm sesuai nomor 1–15, input Best Before (prefix Best Before :  tetap) dan Lot (prefix Lot :  tetap), QR gabungan (no. 6) otomatis muncul saat komponen utama terisi, serta tombol Simpan ke Sheets & Buka Hasil.

Tab 2 — Hasil: Daftar data tersimpan dari Format Label Besar + label jadinya yang bisa diklik untuk menampilkan/mencetak label 100 x 150 mm ke Postek.

HTML
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Postek Label Generator 100x150mm</title>
  <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
  <style>
    :root { --bg:#f4f5f7; --card:#fff; --line:#e2e6ec; --accent:#14532d; }
    * { box-sizing: border-box; }
    body { margin:0; font-family: Arial, sans-serif; background:var(--bg); color:#111; }
    header {
      background:#fff; border-bottom:1px solid var(--line); padding:12px 18px;
      display:flex; gap:10px; align-items:center; justify-content:space-between; flex-wrap:wrap;
    }
    .tabs { display:flex; gap:8px; }
    .tab-btn { padding:8px 14px; border:1px solid var(--line); background:#fff; border-radius:8px; cursor:pointer; font-weight:700; }
    .tab-btn.active { background:var(--accent); color:#fff; border-color:var(--accent); }
    .btn { padding:8px 12px; border:1px solid var(--line); background:#fff; border-radius:8px; cursor:pointer; font-weight:600; }
    .btn.primary { background:var(--accent); color:#fff; border-color:var(--accent); }
    .container { max-width:1280px; margin:16px auto; padding:0 16px; }
    .grid-form { display:grid; grid-template-columns: 380px 1fr; gap:18px; align-items:start; }
    .panel { background:#fff; border:1px solid var(--line); border-radius:12px; padding:14px; }
    .field { margin-bottom:10px; }
    .field label { display:block; font-size:12px; font-weight:700; margin-bottom:4px; color:#333; }
    .field input, .field select { width:100%; padding:8px 10px; border:1px solid #cbd5e1; border-radius:8px; font-size:13px; }
    .row2 { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
    .status { font-size:12px; color:#475569; margin-top:8px; min-height:18px; }

    /* Label 100x150mm */
    .preview-wrap { display:flex; flex-direction:column; align-items:center; gap:10px; }
    .label-sheet {
      width:100mm; height:150mm; background:#fff; padding:4mm;
      border:1px dashed #64748b; display:flex; flex-direction:column; justify-content:space-between;
      box-shadow:0 8px 24px rgba(0,0,0,.08);
    }
    .lbl-top { display:flex; gap:3mm; align-items:center; }
    .lbl-brand { font-size:22pt; font-weight:800; line-height:1; }
    .lbl-name { font-size:10.5pt; font-weight:700; margin-top:1.5mm; line-height:1.25; }
    .lbl-barcode { text-align:center; margin:1.5mm 0; }
    .lbl-mid { display:flex; gap:3mm; align-items:center; margin:1.5mm 0; }
    .lbl-meta { font-size:9pt; line-height:1.45; font-weight:600; }
    .lbl-specs { font-size:9.2pt; line-height:1.45; }
    .lbl-foot { display:flex; justify-content:space-between; align-items:flex-end; gap:2mm; font-size:7.2pt; line-height:1.25; }
    .lbl-halal { width:14mm; height:auto; object-fit:contain; }

    /* Tab Hasil */
    .grid-result { display:grid; grid-template-columns: 1.2fr 420px; gap:18px; align-items:start; }
    table { width:100%; border-collapse:collapse; font-size:12.5px; }
    th, td { border-bottom:1px solid var(--line); padding:8px; text-align:left; }
    tr.clickable:hover { background:#f0fdf4; cursor:pointer; }
    tr.selected { background:#dcfce7; }

    @page { size:100mm 150mm; margin:0; }
    @media print {
      body { background:#fff; }
      header, .no-print, .panel-form, .table-panel { display:none !important; }
      .container, .grid-form, .grid-result, .panel, .preview-wrap { margin:0; padding:0; border:none; box-shadow:none; display:block; }
      .label-sheet { border:none; box-shadow:none; page-break-after:always; }
    }
    @media (max-width: 960px) {
      .grid-form, .grid-result { grid-template-columns:1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="tabs">
      <button class="tab-btn active" id="tabFormBtn" onclick="switchTab('form')">1. Form Buat</button>
      <button class="tab-btn" id="tabResultBtn" onclick="switchTab('result')">2. Hasil & Label</button>
    </div>
    <div style="display:flex;gap:8px;align-items:center;">
      <span id="syncInfo" style="font-size:12px;color:#475569;">Belum sinkron</span>
      <button class="btn" onclick="loadAll(true)">Refresh Sheets</button>
    </div>
  </header>

  <div class="container">
    <!-- TAB 1: FORM BUAT -->
    <section id="tabForm" class="grid-form">
      <div class="panel panel-form">
        <div class="field">
          <label>Filter Nama Barang (contoh: mushroom soup)</label>
          <input id="filterInput" placeholder="Ketik untuk memfilter..." />
        </div>
        <div class="field">
          <label>Pilih Produk (Master Produk)</label>
          <select id="productSelect"></select>
        </div>
        <div class="row2">
          <div class="field">
            <label>Best Before (tanggal saja)</label>
            <input id="bestBeforeInput" placeholder="02 JUN 2028" />
          </div>
          <div class="field">
            <label>Lot (nomor saja)</label>
            <input id="lotInput" placeholder="BF120BA101" />
          </div>
        </div>
        <div class="row2">
          <div class="field">
            <label>Gross Weight (gr)</label>
            <input id="grossInput" placeholder="6,200" />
          </div>
          <div class="field">
            <label>Contained</label>
            <input id="containedInput" placeholder="10 Pack @ 18 pcs" />
          </div>
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px;">
          <button class="btn primary" onclick="saveAndOpenResult()">Simpan ke Sheets</button>
          <button class="btn" onclick="window.print()">Print 100x150</button>
        </div>
        <div class="status" id="formStatus"></div>
      </div>

      <div class="preview-wrap">
        <div id="labelCanvas" class="label-sheet"></div>
      </div>
    </section>

    <!-- TAB 2: HASIL -->
    <section id="tabResult" class="grid-result" style="display:none;">
      <div class="panel table-panel">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
          <strong>Riwayat Format Label Besar</strong>
          <input id="historyFilter" placeholder="Cari produk / lot..." style="padding:6px 10px;border:1px solid #cbd5e1;border-radius:8px;" />
        </div>
        <div style="overflow:auto;max-height:72vh;">
          <table>
            <thead>
              <tr>
                <th>Waktu</th>
                <th>Nama Barang</th>
                <th>GTIN</th>
                <th>Best Before</th>
                <th>Lot</th>
              </tr>
            </thead>
            <tbody id="historyBody"></tbody>
          </table>
        </div>
      </div>

      <div class="preview-wrap">
        <div style="display:flex;gap:8px;" class="no-print">
          <button class="btn primary" onclick="window.print()">Print Label Terpilih</button>
        </div>
        <div id="resultLabelCanvas" class="label-sheet"></div>
      </div>
    </section>
  </div>

  <script>
    const API_URL = "GANTI_DENGAN_URL_WEB_APP_APPS_SCRIPT";
    let state = { products: [], filtered: [], format: {}, history: [], selectedHistoryIdx: 0 };

    function switchTab(tab) {
      document.getElementById("tabForm").style.display = tab === "form" ? "grid" : "none";
      document.getElementById("tabResult").style.display = tab === "result" ? "grid" : "none";
      document.getElementById("tabFormBtn").classList.toggle("active", tab === "form");
      document.getElementById("tabResultBtn").classList.toggle("active", tab === "result");
      if (tab === "result") renderHistoryAndSelected();
      else renderFormLabel();
    }

    async function loadAll(force = false) {
      const url = API_URL + (force ? (API_URL.includes("?") ? "&" : "?") + "t=" + Date.now() : "");
      const res = await fetch(url);
      const data = await res.json();
      if (!data.ok) {
        document.getElementById("formStatus").textContent = "Error: " + data.error;
        return;
      }
      state.products = data.products || [];
      state.format = data.format || {};
      state.history = data.history || [];
      document.getElementById("syncInfo").textContent = "Sync: " + new Date().toLocaleTimeString("id-ID");
      applyProductFilter();
      renderHistoryAndSelected();
    }

    function applyProductFilter() {
      const q = document.getElementById("filterInput").value.trim().toLowerCase();
      state.filtered = state.products.filter(p =>
        !q || p.product_name.toLowerCase().includes(q) || p.product_code.toLowerCase().includes(q)
      );
      const sel = document.getElementById("productSelect");
      sel.innerHTML = state.filtered.map((p, i) =>
        `<option value="${i}">${p.product_name} (${p.unit || "-"})</option>`
      ).join("");
      onProductChange();
    }

    function onProductChange() {
      const p = state.filtered[document.getElementById("productSelect").value];
      if (p && !document.getElementById("containedInput").value) {
        document.getElementById("containedInput").value = p.unit || "";
      }
      renderFormLabel();
    }

    function buildLabelDataFromForm() {
      const p = state.filtered[document.getElementById("productSelect").value] || {};
      const bbRaw = document.getElementById("bestBeforeInput").value.trim();
      const lotRaw = document.getElementById("lotInput").value.trim();
      const bbText = `Best Before : ${bbRaw}`;
      const lotText = `Lot : ${lotRaw}`;
      const gtin = p.gtin || "";
      const nama = p.product_name || "";
      const readyQr = Boolean(gtin && nama && bbRaw && lotRaw);
      const qrPayload = readyQr ? `${gtin}#${nama}#${bbText}#${lotText}` : "";

      return {
        product_code: p.product_code || "",
        nama_barang: nama,
        gtin,
        qr_payload: qrPayload,
        best_before: bbText,
        lot: lotText,
        nett_weight: p.nett_weight_gr || "",
        gross_weight: document.getElementById("grossInput").value.trim(),
        contained: document.getElementById("containedInput").value.trim(),
        storage: p.storage || "",
        qr_url: state.format.qr_url || "https://greenrebelfoods.com/",
        brand_text: state.format.brand_text || "Green Rebel",
        produced_by: state.format.produced_by || "",
        allergen_text: state.format.allergen_text || "",
        halal_logo_url: state.format.halal_logo_url || "./assets/halal-indonesia.png"
      };
    }

    function renderLabelInto(containerId, d, prefixId) {
      const el = document.getElementById(containerId);
      el.innerHTML = `
        <div>
          <div class="lbl-top">
            <div id="${prefixId}_qrWeb"></div>
            <div class="lbl-brand">${esc(d.brand_text)}</div>
          </div>
          <div class="lbl-name">${esc(d.nama_barang)}</div>
          <div class="lbl-barcode"><svg id="${prefixId}_barcode"></svg></div>
          <div class="lbl-mid">
            <div id="${prefixId}_qrPayload"></div>
            <div class="lbl-meta">
              <div>${esc(d.best_before)}</div>
              <div>${esc(d.lot)}</div>
            </div>
          </div>
          <div class="lbl-specs">
            <div>Nett Weight (gr): ${esc(d.nett_weight)}</div>
            <div>Gross Weight (gr): ${esc(d.gross_weight)}</div>
            <div>Contained : ${esc(d.contained)}</div>
            <div>Storage : ${esc(d.storage)}</div>
          </div>
        </div>
        <div class="lbl-foot">
          <div>${nl2br(d.produced_by)}<br>${nl2br(d.allergen_text)}</div>
          <img class="lbl-halal" src="${esc(d.halal_logo_url)}" alt="Halal" />
        </div>
      `;

      new QRCode(document.getElementById(`${prefixId}_qrWeb`), {
        text: d.qr_url || "https://greenrebelfoods.com/",
        width: 72, height: 72
      });

      if (d.gtin) {
        JsBarcode(`#${prefixId}_barcode`, String(d.gtin), {
          format: "CODE128", width: 2, height: 60, displayValue: true, fontSize: 13
        });
      }

      if (d.qr_payload) {
        new QRCode(document.getElementById(`${prefixId}_qrPayload`), {
          text: d.qr_payload,
          width: 84, height: 84
        });
      }
    }

    function renderFormLabel() {
      renderLabelInto("labelCanvas", buildLabelDataFromForm(), "formLbl");
    }

    async function saveAndOpenResult() {
      const payload = buildLabelDataFromForm();
      if (!payload.nama_barang || !payload.gtin) {
        document.getElementById("formStatus").textContent = "Pilih produk yang memiliki GTIN terlebih dahulu.";
        return;
      }
      document.getElementById("formStatus").textContent = "Menyimpan ke Format Label Besar...";
      const res = await fetch(API_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify({ action: "saveLabel", data: payload })
      });
      const out = await res.json();
      if (!out.ok) {
        document.getElementById("formStatus").textContent = "Gagal simpan: " + out.error;
        return;
      }
      document.getElementById("formStatus").textContent = "Tersimpan ke Sheets!";
      await loadAll(true);
      state.selectedHistoryIdx = 0;
      switchTab("result");
    }

    function renderHistoryAndSelected() {
      const q = document.getElementById("historyFilter").value.trim().toLowerCase();
      const rows = state.history.filter(h =>
        !q || h.nama_barang.toLowerCase().includes(q) || h.lot.toLowerCase().includes(q) || h.gtin.toLowerCase().includes(q)
      );
      const tbody = document.getElementById("historyBody");
      tbody.innerHTML = rows.map((h, i) => `
        <tr class="clickable ${i === state.selectedHistoryIdx ? "selected" : ""}" onclick="selectHistory(${i})">
          <td>${esc(h.timestamp)}</td>
          <td>${esc(h.nama_barang)}</td>
          <td>${esc(h.gtin)}</td>
          <td>${esc(h.best_before)}</td>
          <td>${esc(h.lot)}</td>
        </tr>
      `).join("");

      const chosen = rows[state.selectedHistoryIdx] || rows[0];
      if (chosen) {
        renderLabelInto("resultLabelCanvas", {
          ...chosen,
          halal_logo_url: state.format.halal_logo_url || "./assets/halal-indonesia.png"
        }, "resLbl");
      } else {
        document.getElementById("resultLabelCanvas").innerHTML = "<div style='padding:12px;color:#64748b;'>Belum ada data tersimpan.</div>";
      }
    }

    function selectHistory(i) {
      state.selectedHistoryIdx = i;
      renderHistoryAndSelected();
    }

    function esc(s) {
      return String(s || "").replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m]));
    }
    function nl2br(s) { return esc(s).replace(/\n/g, "<br>"); }

    ["filterInput", "bestBeforeInput", "lotInput", "grossInput", "containedInput"].forEach(id => {
      document.getElementById(id).addEventListener("input", id === "filterInput" ? applyProductFilter : renderFormLabel);
    });
    document.getElementById("productSelect").addEventListener("change", onProductChange);
    document.getElementById("historyFilter").addEventListener("input", () => { state.selectedHistoryIdx = 0; renderHistoryAndSelected(); });

    loadAll();
  </script>
</body>
</html>
Catatan Penting Sebelum Go-Live
CORS Apps Script: fetch(..., { method: "POST", headers: { "Content-Type": "text/plain;charset=utf-8" } }) dipakai agar preflight CORS tidak memblokir penyimpanan ke Format Label Besar.

Logo Halal (assets/halal-indonesia.png): Simpan file PNG di repo GitHub Anda (atau isi URL publik di Master Format baris 15) agar tidak kosong saat print.   
image_254ae8.jpg
+ 1

Baris 1 Format Label Besar: Pada gambar ke-5 Anda, baris 1 masih berisi template angka 1–13; Anda bisa memindahkannya ke sheet arsip atau membiarkannya karena getHistory_() sudah otomatis membaca mulai baris 2.   
image_254461.png

Apakah Anda ingin saya sekalian buatkan struktur folder repo GitHub (termasuk .github/workflows atau panduan setting driver Postek 100×150 mm)?

ini web app sheets url nya saya ingin di buatkan ulang file siap download index 1 untuk html githubnya

Your HTML file is ready

HTML icon
index
 HTML 
File index.html sudah diisi langsung dengan URL Web App Google Apps Script Anda ([https://script.google.com/macros/s/AKfycbxB9cPrXdA2SpxIM85kSfLehHsSRva0iMf6PQh5aHPVbAnzUvx-yfPw_7RMepmmu0Qi/exec](https://script.google.com/macros/s/AKfycbxB9cPrXdA2SpxIM85kSfLehHsSRva0iMf6PQh5aHPVbAnzUvx-yfPw_7RMepmmu0Qi/exec)).   
image_2538a0.png

Langkah Cepat Upload ke GitHub Pages
Rename/upload file index.html ke root repository GitHub Anda (jika ingin bernama index 1.html, pastikan GitHub Pages diarahkan ke file tersebut—namun standar GitHub Pages adalah index.html).

Pastikan aset logo Halal ada di ./assets/halal-indonesia.png (atau isi URL gambar di Master Format baris 15).   
image_254ace.png
+ 1

Di Apps Script, pastikan akses Web App diset Who has access: Anyone agar browser di GitHub Pages bisa membaca & menyimpan data ke Format Label Besar.   
image_254461.png
+ 1






Your BURGREENS chats aren’t used to improve our models. Gemini is AI and can make mistakes. Your privacy & GeminiOpens in a new window

Analyzing
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Postek Label Generator 100x150mm</title>
  <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
  <style>
    :root { --bg:#f4f5f7; --card:#fff; --line:#e2e6ec; --accent:#14532d; }
    * { box-sizing: border-box; }
    body { margin:0; font-family: Arial, sans-serif; background:var(--bg); color:#111; }
    header {
      background:#fff; border-bottom:1px solid var(--line); padding:12px 18px;
      display:flex; gap:10px; align-items:center; justify-content:space-between; flex-wrap:wrap;
    }
    .tabs { display:flex; gap:8px; }
    .tab-btn { padding:8px 14px; border:1px solid var(--line); background:#fff; border-radius:8px; cursor:pointer; font-weight:700; }
    .tab-btn.active { background:var(--accent); color:#fff; border-color:var(--accent); }
    .btn { padding:8px 12px; border:1px solid var(--line); background:#fff; border-radius:8px; cursor:pointer; font-weight:600; }
    .btn.primary { background:var(--accent); color:#fff; border-color:var(--accent); }
    .container { max-width:1280px; margin:16px auto; padding:0 16px; }
    .grid-form { display:grid; grid-template-columns: 380px 1fr; gap:18px; align-items:start; }
    .panel { background:#fff; border:1px solid var(--line); border-radius:12px; padding:14px; }
    .field { margin-bottom:10px; }
    .field label { display:block; font-size:12px; font-weight:700; margin-bottom:4px; color:#333; }
    .field input, .field select { width:100%; padding:8px 10px; border:1px solid #cbd5e1; border-radius:8px; font-size:13px; }
    .row2 { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
    .status { font-size:12px; color:#475569; margin-top:8px; min-height:18px; }

    /* Label 100x150mm */
    .preview-wrap { display:flex; flex-direction:column; align-items:center; gap:10px; }
    .label-sheet {
      width:100mm; height:150mm; background:#fff; padding:4mm;
      border:1px dashed #64748b; display:flex; flex-direction:column; justify-content:space-between;
      box-shadow:0 8px 24px rgba(0,0,0,.08);
    }
    .lbl-top { display:flex; gap:3mm; align-items:center; }
    .lbl-brand { font-size:22pt; font-weight:800; line-height:1; }
    .lbl-name { font-size:10.5pt; font-weight:700; margin-top:1.5mm; line-height:1.25; }
    .lbl-barcode { text-align:center; margin:1.5mm 0; }
    .lbl-mid { display:flex; gap:3mm; align-items:center; margin:1.5mm 0; }
    .lbl-meta { font-size:9pt; line-height:1.45; font-weight:600; }
    .lbl-specs { font-size:9.2pt; line-height:1.45; }
    .lbl-foot { display:flex; justify-content:space-between; align-items:flex-end; gap:2mm; font-size:7.2pt; line-height:1.25; }
    .lbl-halal { width:14mm; height:auto; object-fit:contain; }

    /* Tab Hasil */
    .grid-result { display:grid; grid-template-columns: 1.2fr 420px; gap:18px; align-items:start; }
    table { width:100%; border-collapse:collapse; font-size:12.5px; }
    th, td { border-bottom:1px solid var(--line); padding:8px; text-align:left; }
    tr.clickable:hover { background:#f0fdf4; cursor:pointer; }
    tr.selected { background:#dcfce7; }

    @page { size:100mm 150mm; margin:0; }
    @media print {
      body { background:#fff; }
      header, .no-print, .panel-form, .table-panel { display:none !important; }
      .container, .grid-form, .grid-result, .panel, .preview-wrap { margin:0; padding:0; border:none; box-shadow:none; display:block; }
      .label-sheet { border:none; box-shadow:none; page-break-after:always; }
    }
    @media (max-width: 960px) {
      .grid-form, .grid-result { grid-template-columns:1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="tabs">
      <button class="tab-btn active" id="tabFormBtn" onclick="switchTab('form')">1. Form Buat</button>
      <button class="tab-btn" id="tabResultBtn" onclick="switchTab('result')">2. Hasil & Label</button>
    </div>
    <div style="display:flex;gap:8px;align-items:center;">
      <span id="syncInfo" style="font-size:12px;color:#475569;">Belum sinkron</span>
      <button class="btn" onclick="loadAll(true)">Refresh Sheets</button>
    </div>
  </header>

  <div class="container">
    <!-- TAB 1: FORM BUAT -->
    <section id="tabForm" class="grid-form">
      <div class="panel panel-form">
        <div class="field">
          <label>Filter Nama Barang (contoh: mushroom soup)</label>
          <input id="filterInput" placeholder="Ketik untuk memfilter..." />
        </div>
        <div class="field">
          <label>Pilih Produk (Master Produk)</label>
          <select id="productSelect"></select>
        </div>
        <div class="row2">
          <div class="field">
            <label>Best Before (tanggal saja)</label>
            <input id="bestBeforeInput" placeholder="02 JUN 2028" />
          </div>
          <div class="field">
            <label>Lot (nomor saja)</label>
            <input id="lotInput" placeholder="BF120BA101" />
          </div>
        </div>
        <div class="row2">
          <div class="field">
            <label>Gross Weight (gr)</label>
            <input id="grossInput" placeholder="6,200" />
          </div>
          <div class="field">
            <label>Contained</label>
            <input id="containedInput" placeholder="10 Pack @ 18 pcs" />
          </div>
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px;">
          <button class="btn primary" onclick="saveAndOpenResult()">Simpan ke Sheets</button>
          <button class="btn" onclick="window.print()">Print 100x150</button>
        </div>
        <div class="status" id="formStatus"></div>
      </div>

      <div class="preview-wrap">
        <div id="labelCanvas" class="label-sheet"></div>
      </div>
    </section>

    <!-- TAB 2: HASIL -->
    <section id="tabResult" class="grid-result" style="display:none;">
      <div class="panel table-panel">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
          <strong>Riwayat Format Label Besar</strong>
          <input id="historyFilter" placeholder="Cari produk / lot..." style="padding:6px 10px;border:1px solid #cbd5e1;border-radius:8px;" />
        </div>
        <div style="overflow:auto;max-height:72vh;">
          <table>
            <thead>
              <tr>
                <th>Waktu</th>
                <th>Nama Barang</th>
                <th>GTIN</th>
                <th>Best Before</th>
                <th>Lot</th>
              </tr>
            </thead>
            <tbody id="historyBody"></tbody>
          </table>
        </div>
      </div>

      <div class="preview-wrap">
        <div style="display:flex;gap:8px;" class="no-print">
          <button class="btn primary" onclick="window.print()">Print Label Terpilih</button>
        </div>
        <div id="resultLabelCanvas" class="label-sheet"></div>
      </div>
    </section>
  </div>

  <script>
    const API_URL = "https://script.google.com/macros/s/AKfycbxB9cPrXdA2SpxIM85kSfLehHsSRva0iMf6PQh5aHPVbAnzUvx-yfPw_7RMepmmu0Qi/exec";
    let state = { products: [], filtered: [], format: {}, history: [], selectedHistoryIdx: 0 };

    function switchTab(tab) {
      document.getElementById("tabForm").style.display = tab === "form" ? "grid" : "none";
      document.getElementById("tabResult").style.display = tab === "result" ? "grid" : "none";
      document.getElementById("tabFormBtn").classList.toggle("active", tab === "form");
      document.getElementById("tabResultBtn").classList.toggle("active", tab === "result");
      if (tab === "result") renderHistoryAndSelected();
      else renderFormLabel();
    }

    async function loadAll(force = false) {
      const url = API_URL + (force ? (API_URL.includes("?") ? "&" : "?") + "t=" + Date.now() : "");
      try {
        const res = await fetch(url);
        const data = await res.json();
        if (!data.ok) {
          document.getElementById("formStatus").textContent = "Error: " + data.error;
          return;
        }
        state.products = data.products || [];
        state.format = data.format || {};
        state.history = data.history || [];
        document.getElementById("syncInfo").textContent = "Sync: " + new Date().toLocaleTimeString("id-ID");
        applyProductFilter();
        renderHistoryAndSelected();
      } catch (err) {
        document.getElementById("formStatus").textContent = "Gagal memuat Sheets: " + err.message;
      }
    }

    function applyProductFilter() {
      const q = document.getElementById("filterInput").value.trim().toLowerCase();
      state.filtered = state.products.filter(p =>
        !q || p.product_name.toLowerCase().includes(q) || p.product_code.toLowerCase().includes(q)
      );
      const sel = document.getElementById("productSelect");
      sel.innerHTML = state.filtered.map((p, i) =>
        `<option value="${i}">${esc(p.product_name)} (${esc(p.unit || "-")})</option>`
      ).join("");
      onProductChange();
    }

    function onProductChange() {
      const p = state.filtered[document.getElementById("productSelect").value];
      if (p && !document.getElementById("containedInput").value) {
        document.getElementById("containedInput").value = p.unit || "";
      }
      renderFormLabel();
    }

    function buildLabelDataFromForm() {
      const p = state.filtered[document.getElementById("productSelect").value] || {};
      const bbRaw = document.getElementById("bestBeforeInput").value.trim();
      const lotRaw = document.getElementById("lotInput").value.trim();
      const bbText = `Best Before : ${bbRaw}`;
      const lotText = `Lot : ${lotRaw}`;
      const gtin = p.gtin || "";
      const nama = p.product_name || "";
      const readyQr = Boolean(gtin && nama && bbRaw && lotRaw);
      const qrPayload = readyQr ? `${gtin}#${nama}#${bbText}#${lotText}` : "";

      return {
        product_code: p.product_code || "",
        nama_barang: nama,
        gtin,
        qr_payload: qrPayload,
        best_before: bbText,
        lot: lotText,
        nett_weight: p.nett_weight_gr || "",
        gross_weight: document.getElementById("grossInput").value.trim(),
        contained: document.getElementById("containedInput").value.trim(),
        storage: p.storage || "",
        qr_url: state.format.qr_url || "https://greenrebelfoods.com/",
        brand_text: state.format.brand_text || "Green Rebel",
        produced_by: state.format.produced_by || "",
        allergen_text: state.format.allergen_text || "",
        halal_logo_url: state.format.halal_logo_url || "./assets/halal-indonesia.png"
      };
    }

    function renderLabelInto(containerId, d, prefixId) {
      const el = document.getElementById(containerId);
      el.innerHTML = `
        <div>
          <div class="lbl-top">
            <div id="${prefixId}_qrWeb"></div>
            <div class="lbl-brand">${esc(d.brand_text)}</div>
          </div>
          <div class="lbl-name">${esc(d.nama_barang)}</div>
          <div class="lbl-barcode"><svg id="${prefixId}_barcode"></svg></div>
          <div class="lbl-mid">
            <div id="${prefixId}_qrPayload"></div>
            <div class="lbl-meta">
              <div>${esc(d.best_before)}</div>
              <div>${esc(d.lot)}</div>
            </div>
          </div>
          <div class="lbl-specs">
            <div>Nett Weight (gr): ${esc(d.nett_weight)}</div>
            <div>Gross Weight (gr): ${esc(d.gross_weight)}</div>
            <div>Contained : ${esc(d.contained)}</div>
            <div>Storage : ${esc(d.storage)}</div>
          </div>
        </div>
        <div class="lbl-foot">
          <div>${nl2br(d.produced_by)}<br>${nl2br(d.allergen_text)}</div>
          <img class="lbl-halal" src="${esc(d.halal_logo_url)}" alt="Halal" />
        </div>
      `;

      new QRCode(document.getElementById(`${prefixId}_qrWeb`), {
        text: d.qr_url || "https://greenrebelfoods.com/",
        width: 72, height: 72
      });

      if (d.gtin) {
        JsBarcode(`#${prefixId}_barcode`, String(d.gtin), {
          format: "CODE128", width: 2, height: 60, displayValue: true, fontSize: 13
        });
      }

      if (d.qr_payload) {
        new QRCode(document.getElementById(`${prefixId}_qrPayload`), {
          text: d.qr_payload,
          width: 84, height: 84
        });
      }
    }

    function renderFormLabel() {
      renderLabelInto("labelCanvas", buildLabelDataFromForm(), "formLbl");
    }

    async function saveAndOpenResult() {
      const payload = buildLabelDataFromForm();
      if (!payload.nama_barang || !payload.gtin) {
        document.getElementById("formStatus").textContent = "Pilih produk yang memiliki GTIN terlebih dahulu.";
        return;
      }
      document.getElementById("formStatus").textContent = "Menyimpan ke Format Label Besar...";
      try {
        const res = await fetch(API_URL, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({ action: "saveLabel", data: payload })
        });
        const out = await res.json();
        if (!out.ok) {
          document.getElementById("formStatus").textContent = "Gagal simpan: " + out.error;
          return;
        }
        document.getElementById("formStatus").textContent = "Tersimpan ke Sheets!";
        await loadAll(true);
        state.selectedHistoryIdx = 0;
        switchTab("result");
      } catch (err) {
        document.getElementById("formStatus").textContent = "Gagal simpan: " + err.message;
      }
    }

    function renderHistoryAndSelected() {
      const q = document.getElementById("historyFilter").value.trim().toLowerCase();
      const rows = state.history.filter(h =>
        !q || h.nama_barang.toLowerCase().includes(q) || h.lot.toLowerCase().includes(q) || h.gtin.toLowerCase().includes(q)
      );
      const tbody = document.getElementById("historyBody");
      tbody.innerHTML = rows.map((h, i) => `
        <tr class="clickable ${i === state.selectedHistoryIdx ? "selected" : ""}" onclick="selectHistory(${i})">
          <td>${esc(h.timestamp)}</td>
          <td>${esc(h.nama_barang)}</td>
          <td>${esc(h.gtin)}</td>
          <td>${esc(h.best_before)}</td>
          <td>${esc(h.lot)}</td>
        </tr>
      `).join("");

      const chosen = rows[state.selectedHistoryIdx] || rows[0];
      if (chosen) {
        renderLabelInto("resultLabelCanvas", {
          ...chosen,
          halal_logo_url: state.format.halal_logo_url || "./assets/halal-indonesia.png"
        }, "resLbl");
      } else {
        document.getElementById("resultLabelCanvas").innerHTML = "<div style='padding:12px;color:#64748b;'>Belum ada data tersimpan.</div>";
      }
    }

    function selectHistory(i) {
      state.selectedHistoryIdx = i;
      renderHistoryAndSelected();
    }

    function esc(s) {
      return String(s || "").replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m]));
    }
    function nl2br(s) { return esc(s).replace(/\n/g, "<br>"); }

    ["filterInput", "bestBeforeInput", "lotInput", "grossInput", "containedInput"].forEach(id => {
      document.getElementById(id).addEventListener("input", id === "filterInput" ? applyProductFilter : renderFormLabel);
    });
    document.getElementById("productSelect").addEventListener("change", onProductChange);
    document.getElementById("historyFilter").addEventListener("input", () => { state.selectedHistoryIdx = 0; renderHistoryAndSelected(); });

    loadAll();
  </script>
</body>
</html>
index.html
Displaying index.html.
