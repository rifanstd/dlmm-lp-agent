# LP Screening Agent: Spesifikasi Desain

Dokumen ini hasil sesi desain di claude.ai dan jadi pegangan utama buat membangun repo ini. Kalau ada yang ambigu, tanya Rifan dulu, jangan menebak. Bagian yang ditandai **[turunan]** adalah aturan yang disusun saat desain (bukan dari materi yunus atau komunitasnya) dan nilainya memang diharapkan berubah setelah dievaluasi.

---

## 1. Tujuan dan batasan

Agent ini asisten riset untuk liquidity providing di Meteora DLMM (Solana).

- Agent **menyaring** token dan pool, lalu **menyarankan** pool, setup posisi, dan kapan menutup posisi.
- **Keputusan membuka posisi selalu di tangan Rifan.**
- Agent **read-only**: tidak pernah meminta, menyimpan, atau memakai private key, dan tidak pernah membuat transaksi.
- Quote token **hanya SOL**. Semua PnL dihitung dalam SOL.

## 2. Versi

| | Versi 1 (dibangun sekarang) | Versi 2 (nanti) |
| --- | --- | --- |
| Cara pakai | Manual: Rifan ngobrol dengan Claude Code di terminal | Nyala 24 jam di VPS (region Singapura) |
| Otak | Claude Code dengan langganan Rifan | Harness oh-my-pi, provider model ditentukan nanti |
| Posisi | Posisi Playground, diinput manual (ketikan atau screenshot) | Dibaca dari alamat wallet lewat API portofolio Meteora |
| Penjadwalan | Tidak ada, semua jalan saat perintah dipanggil | Scan dan cek posisi terjadwal |

Konsekuensi untuk desain versi 1: **semua logika ada di CLI TypeScript yang berdiri sendiri**, lepas dari Claude Code. Versi 2 cukup memanggil CLI yang sama dari harness lain.

## 3. Arsitektur

### 3.1 Prinsip

1. **CLI menghitung, Claude bicara.** Semua angka, filter, ranking, setup, rencana exit, status posisi, dan evaluasi dihitung oleh kode. Claude hanya menambah lapisan kualitatif (sosial, berita, alasan) dan menyajikan hasil.
2. **Semua angka ambang di config** (`config/modes.json`), tidak ada yang ditanam di kode.
3. **Semua kandidat dicatat**, termasuk yang tidak masuk 10 besar dan sampel yang gagal gerbang, supaya kualitas screening bisa diukur.
4. **Rencana exit dihitung saat rekomendasi dibuat** dan disimpan bersama rekomendasi.

### 3.2 Stack

- Node.js (LTS) dengan **pnpm**
- TypeScript mode `strict`
- **tsx** untuk menjalankan tanpa build
- **zod** untuk validasi config dan respons API
- **Vitest** untuk tes
- **SQLite** (misalnya `better-sqlite3`) untuk penyimpanan lokal
- `@meteora-ag/dlmm` (SDK resmi) dan `@solana/web3.js` untuk baca data on-chain

### 3.3 Struktur repo

```
dlmm-lp-agent/
├── CLAUDE.md                 aturan agent saat dipakai sehari-hari
├── docs/DESIGN.md            dokumen ini
├── .env.example              JUPITER_API_KEY, RPC_URL
├── config/
│   └── modes.json            semua angka ambang per mode dan preset
├── .claude/commands/         perintah slash Claude Code
├── src/
│   ├── sources/              klien API + cache: meteora, jupiter, defillama, rpc
│   ├── metrics/              volatilitas, trend, RSI, Bollinger, support, skor aktivitas,
│   │                         tiruan JupShield, active TVL, jumlah LP
│   ├── screening/            gerbang, filter per mode, ranking, pilih pool, setup, rencana exit
│   ├── exits/                aturan status posisi per mode
│   ├── evaluation/           titik cek, kategori hasil, rangkuman mingguan
│   ├── store/                skema SQLite dan akses data
│   └── cli/                  pintu masuk tunggal: pnpm lp <perintah>
├── data/                     database SQLite dan cache (masuk .gitignore)
└── tests/
    └── fixtures/             respons API yang direkam untuk tes
```

## 4. Sumber data

| Sumber | Dipakai untuk | Akses |
| --- | --- | --- |
| Meteora DLMM Data API (`https://dlmm.datapi.meteora.ag`) | Daftar pool, metrik per jendela waktu, config pool, data token dasar, candle OHLCV, volume historis. Versi 2: portofolio dan posisi per wallet | Publik, tanpa key, batas sekitar 30 request/detik |
| Jupiter Tokens API v2 (`https://api.jup.ag/tokens/v2`) | Organic score, holder, audit token, mcap, pool pertama (umur token), token trending dan baru | Header `x-api-key` (gratis dari portal Jupiter) |
| DefiLlama (`https://api.llama.fi`) | Pendapatan protokol untuk mode mingguan | Publik |
| RPC Solana (`RPC_URL`) | Jumlah LP unik per pool dan active TVL | Paket gratis (misalnya Helius) cukup untuk versi 1 |
| Web search Claude Code | Berita dan sosial | Bawaan Claude Code |

### 4.1 Meteora

- `GET /pools` mendukung `sort_by` (`<metric>_<window>:<asc|desc>`, metric `volume`, `fee`, `fee_tvl_ratio`, `apr`; juga `tvl`, `fee_pct`, `bin_step`, `pool_created_at`) dan `filter_by` (misalnya `is_blacklisted=false && volume_24h>=50000`). `page_size` maksimal 1000.
- Respons pool berisi antara lain `tvl`, `current_price`, `volume`, `fees`, `fee_tvl_ratio` (per jendela `30m`, `1h`, `2h`, `4h`, `12h`, `24h`), `pool_config` (`bin_step`, `base_fee_pct`, `max_fee_pct`), `dynamic_fee_pct`, `is_blacklisted`, `launchpad`, `created_at`, dan `token_x`/`token_y` (holders, market cap, verified, freeze authority).
- `GET /pools/{address}/ohlcv?timeframe=...&start_time=...&end_time=...` dengan timeframe `5m`, `30m`, `1h`, `2h`, `4h`, `12h`, `24h`. **Tidak ada 15m**: candle 15 menit dibentuk dari tiga candle 5 menit.
- `GET /pools/{address}/historical-volume` untuk volume per bucket.

Hal yang harus diverifikasi saat implementasi:

- `sort_by` menyebut jendela `5m`, tapi skema respons hanya mulai dari `30m`. Untuk volume 5 menit, pakai volume candle 5 menit terakhir dari OHLCV.
- `fee_tvl_ratio` dihitung terhadap **total TVL**, sedangkan halaman Meteora memakai **active TVL**. Lihat 4.4.

### 4.2 Jupiter

`GET /tokens/v2/search?query=<mint>` (bisa banyak mint dipisah koma, maksimal 100). Field yang dipakai: `holderCount`, `organicScore`, `organicScoreLabel`, `isVerified`, `mcap`, `fdv`, `liquidity`, `stats5m`/`stats1h`/`stats6h`/`stats24h`, `firstPool.createdAt`, `audit` (`isSus`, `mintAuthorityDisabled`, `freezeAuthorityDisabled`, `topHoldersPercentage`, `devBalancePercentage`). Semua sub-field `audit` bersifat kondisional: `isSus` hanya muncul kalau `true`.

Untuk menemukan kandidat juga tersedia `GET /tokens/v2/{category}/{interval}` (misalnya `toptrending/1h`) dan `GET /tokens/v2/recent`.

### 4.3 Penanda trader manusia vs bot (pengganti GMGN)

Rencana awal memakai total fees dari GMGN, tapi API key gratis GMGN mensyaratkan saldo minimal 100 USD di akun, jadi **GMGN tidak dipakai di versi 1**. Fungsinya diganti data organik dari Jupiter `stats5m`/`stats1h` `[turunan]`:

- **Porsi volume organik** = `(buyOrganicVolume + sellOrganicVolume) / (buyVolume + sellVolume)`.
- **Jumlah pembeli organik** = `numOrganicBuyers`, dibanding `numTraders`.

Ambang keduanya di config. GMGN bisa ditambahkan lagi nanti sebagai sumber opsional kalau Rifan sudah memenuhi syarat saldo; desain sumber data harus memungkinkan itu tanpa mengubah logika screening.

### 4.4 RPC (dipakai sejak versi 1)

- **Jumlah LP**: hitung **pemilik posisi unik** di pool (bukan jumlah akun posisi) lewat `getProgramAccounts` pada program DLMM dengan filter alamat pool. Utamakan versi berhalaman (`getProgramAccountsV2` di Helius) kalau tersedia.
- **Active TVL**: jumlahkan likuiditas di bin sekitar harga aktif lewat SDK `@meteora-ag/dlmm`. Lebar "sekitar" diatur di config `[turunan]`.
- **Dihitung hanya untuk pool di daftar pendek** (setelah filter lain lolos), dan **di-cache** (TTL di config, misalnya 30 menit untuk jumlah LP, 5 menit untuk active TVL).
- Kalau RPC gagal: pakai `fee_tvl_ratio` dari API sebagai cadangan, tandai di output.

### 4.5 Aturan umum klien

- Semua respons divalidasi dengan zod. Field hilang tidak boleh bikin crash: catat dan lanjut.
- Retry dengan backoff untuk 429 dan 5xx, hormati batas rate tiap sumber.
- Setiap angka yang disimpan menyertakan waktu pengambilan.

## 5. Gerbang keamanan

Berlaku untuk semua mode. Semua ambang ada di config.

| Syarat | Default | Sumber data |
| --- | --- | --- |
| JupShield on (tiruan) | Lihat bawah | Jupiter `audit` |
| Organic score | ≥ 60 | Jupiter |
| Supply tidak menumpuk | `topHoldersPercentage` < 20 `[turunan]` | Jupiter |
| Mcap | ≥ 200.000 USD | Jupiter / Meteora |
| Holders | ≥ 791 | Jupiter |
| Volume (jendela mode) | ≥ 2.000 USD | Meteora |
| Active TVL | ≥ 2.000 USD | RPC (cadangan: TVL) |
| Total LPs | ≥ 20 | RPC |

**Tiruan JupShield `[turunan]`**: lolos kalau `isSus` tidak ada, `mintAuthorityDisabled` true, `freezeAuthorityDisabled` true, dan `devBalancePercentage` di bawah ambang config.

Perilaku per mode:

- Mode jam dan mingguan: token yang gagal gerbang tidak masuk daftar.
- **Mode menit**: token yang gagal gerbang **tetap boleh tampil**, diberi label `RISIKO_TINGGI` beserta syarat yang gagal.

Simpan sampel token yang gagal gerbang (misalnya 20 per scan, acak) beserta alasannya ke log, supaya nanti bisa dicek apakah filter terlalu ketat.

## 6. Mode dan preset

Empat konfigurasi: `menit`, `jam_standar`, `jam_tidur`, `mingguan`.

### 6.1 Mode menit (Quick In-Out)

- Hold 2–15 menit, Rifan harus standby.
- Kandidat: token baru dan trending.
- Jendela data: 5 menit.
- Pemicu: volume 5 menit > 200.000 USD. Aktivitas organik tinggi (porsi volume organik dan pembeli organik, lihat 4.3).
- Ranking: volume.
- Setup: single sided SOL, shape **spot** `[turunan]`, range tetap sekitar −30% dari harga sekarang.

### 6.2 Mode jam, preset standar (multihours)

- Beberapa jam, posisi ditinggal kerja.
- Kandidat: kategori Top (volume dan fee terbesar).
- Jendela data: 30 menit (opsi versi aman: 1 jam atau 4 jam).
- Pemicu: fees/active TVL > 0,2%, volatilitas 2–4%, trend naik atau baru ATH.
- Ranking: fees/active TVL.
- Setup: single sided SOL, shape **bid-ask** (default yunus; spot sebagai alternatif di config), range sampai support (lihat 8).

### 6.3 Mode jam, preset ditinggal tidur (multiday memecoin, 1–3 hari)

- Kandidat: mcap mulai sekitar 2 juta USD, token sudah migrasi minimal 6 jam (dari `firstPool.createdAt`).
- Pool fee 2–10%, volume tetap hidup.
- Setup: single sided SOL, range dalam −74% sampai −95% (nilai di config).
- Ranking: fees/active TVL jendela 1 jam `[turunan]`.

### 6.4 Mode mingguan (token besar)

- Berminggu-minggu, dicek 2–3 kali sehari.
- Kandidat: mcap ≥ 50 juta USD, volume harian ≥ 5 juta USD, fee/TVL menarik, swap konsisten (tidak lebih dari satu candle 5 menit kosong berturut-turut).
- **Protokol harus punya pendapatan**: dicek lewat DefiLlama, lalu dinilai Claude. Token meme spekulatif tidak masuk.
- Pool: bin step 20, base fee 0,2%.
- Setup: range sampai support, maksimal −70%.
- Jendela data: 24 jam. Watchlist di-refresh harian.
- Ranking: fees/active TVL 24 jam plus kestabilan `[turunan]`.

## 7. Memilih pool

Untuk satu token, kumpulkan semua pool pair SOL yang tidak di-blacklist, lalu:

1. **Base fee terendah dulu**, karena router seperti Jupiter mengarahkan trade ke pool yang paling murah untuk trader.
2. Buang pool tanpa volume berarti (ambang di config).
3. Urutkan sisanya dengan fees, fees/active TVL, dan TVL. Volume besar dengan TVL kecil berarti bagian fee untuk LP lebih besar.
4. Bin step harus cocok dengan volatilitas dan mode. Patokan awal di config: mode jam standar 100 dengan fee 2% (patokan yunus untuk SOL); menit dan ditinggal tidur 80–125; mingguan 20.
5. **Peringatan rent**: kalau bin array untuk range yang disarankan belum ada (biasanya pool baru), beri peringatan bahwa pembuatannya butuh rent yang tidak kembali. Cara deteksi diverifikasi lewat SDK.
6. Tampilkan pool pilihan plus 1–2 alternatif dengan alasan.

## 8. Analisa chart

Semua dihitung dari candle, bukan dari gambar. Parameter ada di config.

- **Candle 15 menit** dibentuk dari tiga candle 5 menit.
- **Volatilitas** `[turunan]`: rata-rata `(high − low) / close` candle 5 menit di jendela mode. Bisa berbeda dengan angka volatilitas di halaman Meteora: pada minggu pertama, bandingkan dengan UI Meteora untuk beberapa pool dan catat selisihnya.
- **Trend naik** `[turunan]`: close di atas SMA 20 candle 15 menit dan perubahan harga 1 jam positif.
- **Baru ATH** `[turunan]`: close dalam jarak 5% dari high tertinggi pada data yang tersedia.
- **Sinyal Evil Panda**: RSI(2) candle 15 menit > 90 **dan** close di atas Bollinger Band atas (20, 2) pada candle yang sama.

### 8.1 Menentukan support `[turunan]`

1. Cari **swing low** di candle 15 menit dan 1 jam pada periode lookback (mode jam: 3 hari; mingguan: 14 hari). Swing low = low yang lebih rendah dari N candle di kiri dan kanannya (N di config, default 3).
2. Pilih swing low **terdekat di bawah harga sekarang** yang sudah **dites minimal 2 kali** (ada low lain dalam ±1,5% dari level itu setelah terbentuk).
3. Batas bawah range = support dikurangi buffer (default 2%).
4. Batasi dengan aturan mode: menit tidak memakai support (range tetap −30%); jam standar antara −10% dan −60%; mingguan maksimal −70%.
5. Kalau tidak ada swing low yang memenuhi syarat: pakai range default mode dan beri catatan "support belum kebentuk".

Jumlah bin: `ceil( ln(batas_atas / batas_bawah) / ln(1 + bin_step / 10000) )`. Tampilkan bersama range.

## 9. Rencana exit dan status posisi

Setiap rekomendasi menyimpan rencana exit: target untung, batas cut, sinyal waspada, dan jadwal cek ulang. Setiap cek posisi menghasilkan satu status: `TAHAN`, `TUTUP` (ambil untung), `CUT`, `REBALANCE`, atau `WASPADA`, plus alasan singkat.

Berlaku semua mode:

- Pertanyaan cut loss yunus selalu disertakan: "kalau tidak punya posisi, mau deposit di harga ini?"
- PnL dalam SOL. Di versi 1, PnL dan fee diambil dari screenshot terakhir Rifan.

| Mode | Ambil untung | Cut | Waspada |
| --- | --- | --- | --- |
| Menit | PnL 10–20%, atau setelah beberapa kali naik-turun | Harga jebol bawah range | Volume 5 menit < 200.000 USD `[turunan]`; lewat 15 menit `[turunan]` |
| Jam standar | PnL 3–5% | Harga jebol bawah range | Fees/active TVL 30 menit < 0,1% `[turunan]` |
| Jam ditinggal tidur | Sinyal Evil Panda saat posisi hijau; kalau harga sempat masuk range, exit di pantulan pertama atau kedua | −74%, kecuali mcap masih > 4 juta USD dan volume masih bagus | Skor aktivitas turun (lihat bawah); pengingat cek berita sebelum ditinggal tidur |
| Mingguan | Return sekitar 10–20% | Jebol bawah range, atau Claude menilai cerita fundamental berubah | Lihat REBALANCE |

**Skor aktivitas `[turunan]`**: fee/TVL 1 jam pool saat ini dibanding saat posisi dibuka. Status `WASPADA` kalau turun di bawah 25% dari nilai awal. Ambang disetel dari hasil evaluasi.

**REBALANCE (mingguan) `[turunan]`**: kalau harga sudah turun melewati setengah range, atau harga keluar range di atas. Saran rebalance: tarik semua likuiditas, SOL dipasang ulang dengan bid-ask, token dibagi 50% bid-ask dan 50% spot.

## 10. Posisi

Versi 1:

- Rifan memberi data posisi lewat **ketikan ringkas atau screenshot**. Claude membaca, menampilkan hasil bacaan, dan **menyimpan hanya setelah Rifan mengonfirmasi**.
- Data posisi: token, pool, mode/preset, shape, batas atas dan bawah range, modal (SOL), waktu masuk, id rekomendasi asal (kalau ada).
- Harga Playground mengikuti pasar asli, jadi status posisi dihitung dari data pool Meteora yang sebenarnya.
- `/tutup-posisi` mencatat waktu tutup, PnL dalam SOL, dan fee dari screenshot.
- Tabel posisi sekaligus menjadi sumber jurnal simulasi.

## 11. Log rekomendasi dan evaluasi

### 11.1 Yang dicatat

Untuk setiap scan: waktu, mode/preset, jumlah pool dinilai, jumlah lolos gerbang, versi config. Untuk setiap kandidat yang dinilai (bukan hanya 10 besar): token, pool, peringkat, snapshot metrik, alasan lolos, setup, rencana exit, catatan dan peringatan Claude, label risiko. Sampel token gagal gerbang beserta alasannya.

**Peringatan Claude tidak membuang token dari daftar.** Token tetap tampil dengan tanda peringatan. Evaluasi nanti mengukur apakah peringatan itu membantu.

### 11.2 Titik cek

| Mode | Dicek setelah |
| --- | --- |
| Menit | 15 menit dan 1 jam |
| Jam standar | 4 jam dan 24 jam |
| Jam ditinggal tidur | 24 jam dan 3 hari |
| Mingguan | 7 hari dan 14 hari |

Versi 1 tidak nyala terus. `/evaluasi` memproses semua titik cek yang sudah lewat waktunya memakai candle historis, jadi terlambat mengecek tidak masalah.

### 11.3 Kategori hasil

Berdasarkan pergerakan harga dibanding range yang disarankan, dari waktu rekomendasi sampai titik cek. Dicek berurutan:

1. **Mati**: token rug (harga turun > 90%) atau volume habis (ambang di config).
2. **Tembus bawah**: harga jebol di bawah batas bawah range dan close di titik cek masih di bawahnya.
3. **Ideal**: harga sempat masuk range lalu close di titik cek kembali di atas titik masuk.
4. **Di dalam range** `[turunan]`: harga masuk range dan close di titik cek masih di dalam range. Tambahan saat penulisan spesifikasi, supaya kasus ini tidak dipaksa masuk kategori lain.
5. **Aman tapi nganggur**: harga tidak pernah masuk range.

### 11.4 Rangkuman mingguan

Per mode: jumlah rekomendasi, sebaran kategori, perbandingan token yang diambil vs dilewati, apakah peringatan Claude berkorelasi dengan hasil buruk, dan metrik yang paling sering muncul pada hasil ideal vs tembus bawah. Agent **hanya mengusulkan** perubahan angka config. Config diubah hanya setelah Rifan menyetujui secara eksplisit.

## 12. Config

`config/modes.json` divalidasi zod saat start. Garis besar:

```json
{
  "version": 1,
  "quote": "SOL",
  "outputTopN": 10,
  "gate": {
    "organicScoreMin": 60,
    "topHoldersPctMax": 20,
    "devBalancePctMax": 5,
    "mcapMin": 200000,
    "holdersMin": 791,
    "volumeMin": 2000,
    "activeTvlMin": 2000,
    "lpCountMin": 20,
    "failedSampleSize": 20
  },
  "cache": { "lpCountTtlMin": 30, "activeTvlTtlMin": 5 },
  "support": { "swingN": 3, "touchTolerancePct": 1.5, "minTouches": 2, "bufferPct": 2 },
  "modes": {
    "menit": { "window": "5m", "volume5mMin": 200000, "organicVolumeShareMin": 0.2, "organicBuyersMin": 20, "gateFailBehavior": "label", "shape": "spot", "rangePct": -30, "takeProfitPct": [10, 20], "maxHoldMin": 15, "checkpoints": ["15m", "1h"] },
    "jam_standar": { "window": "30m", "feeActiveTvlMinPct": 0.2, "volatilityPct": [2, 4], "shape": "bid-ask", "rangeClampPct": [-10, -60], "takeProfitPct": [3, 5], "warnFeeActiveTvlPct": 0.1, "binStep": 100, "baseFeePct": 2, "checkpoints": ["4h", "24h"] },
    "jam_tidur": { "window": "1h", "mcapMin": 2000000, "minAgeHours": 6, "poolFeePct": [2, 10], "rangePct": [-74, -95], "cutPct": -74, "holdIfMcapAbove": 4000000, "activityWarnRatio": 0.25, "checkpoints": ["24h", "3d"] },
    "mingguan": { "window": "24h", "mcapMin": 50000000, "volume24hMin": 5000000, "binStep": 20, "baseFeePct": 0.2, "rangeMaxPct": -70, "takeProfitPct": [10, 20], "checkpoints": ["7d", "14d"] }
  }
}
```

Nilai di atas adalah titik awal. Nama field boleh disesuaikan, asal semua angka yang disebut di dokumen ini ada di config.

## 13. CLI dan perintah slash

### 13.1 CLI

Pintu masuk tunggal `pnpm lp <perintah>`. Setiap perintah mendukung `--json` (untuk Claude) dan tampilan tabel (untuk manusia). Contoh:

- `pnpm lp scan <mode> [--preset standar|tidur] --json`
- `pnpm lp token <mint> --json`
- `pnpm lp note <candidate-id> --flag <teks> --note <teks>` (simpan catatan dan peringatan Claude)
- `pnpm lp position add|list|check|close ...`
- `pnpm lp evaluate --json`
- `pnpm lp summary --json`

### 13.2 Perintah slash (`.claude/commands/`)

| Perintah | Fungsi |
| --- | --- |
| `/scan-menit` | Scan mode menit |
| `/scan-jam` | Scan mode jam, preset standar atau ditinggal tidur |
| `/scan-mingguan` | Refresh watchlist token besar |
| `/cek-token <alamat>` | Cek satu token: gerbang, pool yang cocok, setup. Boleh disertai screenshot chart sebagai opini tambahan |
| `/catat-posisi` | Catat posisi baru dari ketikan atau screenshot, dengan konfirmasi |
| `/cek-posisi` | Status semua posisi yang masih terbuka |
| `/tutup-posisi` | Catat posisi ditutup, PnL dari screenshot |
| `/evaluasi` | Proses semua titik cek yang sudah lewat waktunya |
| `/rangkuman` | Rangkuman mingguan dan usulan angka config |

## 14. Format output

### 14.1 Hasil scan

Baris ringkasan di atas, contoh: `MODE JAM · STANDAR · 23 Nov 21:40` lalu `412 pool dinilai → 37 lolos gerbang → 10 teratas`.

Tabel 10 baris dengan kolom: `#`, `Token` (plus umur), `Pool` (bin step / base fee), `Fee/aTVL`, `Vol`, `Mcap`, `Setup` (shape + range, misalnya "bid-ask −18%"), `Exit` (target / cut), `Catatan` (label risiko tinggi, peringatan Claude, "support belum kebentuk").

Di bawah tabel: 2–3 kalimat Claude tentang pola hari itu.

### 14.2 Detail satu token

1. Gerbang: tiap syarat dengan angka aslinya, lolos atau tidak.
2. Kenapa masuk: metrik yang menaikkan peringkat.
3. Pool: pilihan dan 1–2 alternatif dengan alasan.
4. Setup: shape, harga batas atas dan bawah, persentase ke bawah, support yang dipakai (berapa kali dites), jumlah bin.
5. Rencana exit: target, cut, sinyal waspada, jadwal cek ulang.
6. Kata Claude: temuan sosial dan berita.
7. Risiko.

### 14.3 Status posisi

Satu baris per posisi: token, mode, umur posisi, status, alasan singkat, PnL dari screenshot terakhir. Status selain `TAHAN` di urutan teratas.

## 15. Penyimpanan

SQLite di `data/lp-agent.db`. Tabel minimal: `scans`, `candidates` (termasuk sampel gagal gerbang), `recommendations` (setup, rencana exit, catatan Claude), `positions`, `position_checks`, `evaluations`, `config_changes` (riwayat perubahan config yang disetujui Rifan). Setiap baris punya timestamp dan versi config yang dipakai.

## 16. Aturan pengembangan

- Rahasia hanya di `.env`. Jangan pernah commit key.
- Tes memakai **respons API yang direkam** di `tests/fixtures/`, tanpa akses internet.
- Logika metrik (volatilitas, RSI, Bollinger, support, jumlah bin, kategori evaluasi) wajib punya unit test dengan kasus batas.
- Fungsi screening murni (input data, output hasil) supaya mudah dites dan dipakai ulang di versi 2.
- Satu sumber data gagal tidak boleh menggagalkan seluruh scan: tandai kolom yang kosong dan lanjut.

## 17. Urutan pengerjaan yang disarankan

Semua mode tetap selesai di versi 1. Urutan ini hanya untuk mengurangi risiko:

1. Klien sumber data + rekaman fixture + validasi zod.
2. Config dan skema SQLite.
3. Metrik chart (volatilitas, trend, RSI, Bollinger, support) dengan unit test.
4. Gerbang dan filter keempat mode, ranking, pemilihan pool, setup, rencana exit.
5. RPC: jumlah LP dan active TVL, dengan cache.
6. CLI `scan` dan `token`, lalu perintah slash dan `CLAUDE.md` untuk alur scan.
7. Posisi: catat, cek, tutup, aturan status per mode.
8. Evaluasi dan rangkuman mingguan.

## 18. Yang harus diverifikasi saat implementasi

- Ketersediaan jendela 5 menit di respons `/pools` Meteora.
- Rumus active TVL yang paling mendekati angka di halaman Meteora.
- Cara mendeteksi bin array yang belum ada (peringatan rent) lewat SDK.
- Batas jumlah bin per posisi di SDK saat ini, terutama untuk range dalam preset ditinggal tidur.
- Field DefiLlama untuk pendapatan protokol dan cara memetakan token ke protokol.

## 19. Catatan versi 2

- Harness oh-my-pi memanggil CLI yang sama.
- Provider model belum diputuskan. Surplus Intelligence masih opsi dengan catatan risiko (asal diskon, kepastian model yang melayani, offer bisa hilang). Alternatif: API resmi Anthropic.
- Pemakaian kredit RPC perlu dihitung ulang karena scan berjalan terjadwal. Cache jadi lebih penting.
- Posisi dibaca dari alamat wallet lewat endpoint portofolio dan posisi Meteora, menggantikan input manual.
