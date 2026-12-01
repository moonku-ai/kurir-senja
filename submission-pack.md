# Submission Pack — "Kurir Senja" (Meshy Z-Axis Awards, Gaming #2)

> **STATUS: SIAP SUBMIT — menunggu browser (upload YouTube + TikTok + form Meshy + BiP).**
> Dibuat 1 Des 2026. Entry Gaming kedua; yang pertama "Kiki the Courier" (PJ-1190, IN REVIEW).

## 1. Judul & Track
- **Judul:** Kurir Senja
- **Track:** Gaming
- **Tagline:** Antar paket keliling desa sebelum malam — kayuh sepeda, hindari lubang, gerobak, dan ayam menyeberang.

## 2. Link
- **Playable (GitHub Pages):** https://moonku-ai.github.io/kurir-senja/
- **Repo:** https://github.com/moonku-ai/kurir-senja (publik)
- **Video demo (YouTube — diisi parent setelah upload):** _
- **Video demo (TikTok — diisi parent setelah upload):** _
- **Cover 16:9:** `cover-16x9.png` (1280×720, di folder karya)
- **Video demo file:** `video/demo-vertical.mp4` (1080×1920, 30fps, h264+AAC, **49,7 detik**, 14,5 MB — terverifikasi: title 4 dtk + gameplay 38,7 dtk + layar menang 3 dtk + end 4 dtk; frame dicek visual)

## 3. Deskripsi (EN — untuk form Meshy)
**Kurir Senja (Dusk Courier)** is a playable 3D web game built with three.js. You are a bicycle courier in an Indonesian village at dusk: pick up 6 parcels at the post office and deliver each one to the right colour-flagged house before the 150-second sunset timer runs out. Dodge potholes, crossing carts and chickens, boost with Shift, brake and reverse with S, and keep your 3 hearts. Keyboard (WASD/arrows) and touch controls (joystick + boost button), synthesized WebAudio sound effects, Indonesian UI, best-score saving, and adaptive quality scaling.

The courier and bicycle are currently procedural three.js geometry; a Meshy AI-generated hero model (courier + bicycle) will be swapped in as soon as daily credits allow (queue: 4 Dec 2026) — the code already has a GLB loader with automatic procedural fallback at the marked MESHY_SWAP point, and this entry can be edited until 24 Jan 2027.

## 4. Deskripsi (ID — untuk caption YouTube/TikTok)
**Kurir Senja** — game web 3D (three.js): jadi kurir sepeda di desa Indonesia saat senja. Ambil 6 paket di kantor pos, antar ke rumah berbendera warna sebelum timer senja 150 detik habis. Hindari lubang, gerobak melintas, dan ayam menyeberang. Kontrol keyboard (WASD/panah, Shift genjot, S rem/mundur) atau sentuh (joystick + tombol GENJOT). Suara efek sintetis, antarmuka Bahasa Indonesia, skor terbaik tersimpan. Main gratis di https://moonku-ai.github.io/kurir-senja/ — #ZAxisAwards #ad @MeshyAI

## 5. Cara main (untuk form Meshy — "How to play")
1. Buka https://moonku-ai.github.io/kurir-senja/ di browser (desktop atau HP).
2. Klik "MULAI" — ambil paket pertama di kantor pos (tanda 📦).
3. Kayuh dengan W/↑ atau joystick; belok A/D atau ←/→; Shift/Spasi atau tombol GENJOT untuk genjot cepat; S/↓ rem, lalu mundur bila sudah berhenti.
4. Antar paket ke rumah dengan bendera warna yang sama dengan paket (Merah, Hijau, Kuning, Ungu, Biru, Oranye).
5. Hindari lubang (berbahaya bila laju > 6), gerobak melintas, dan ayam menyeberang — tabrakan mengurangi nyawa (3 nyawa).
6. Antar semua 6 paket sebelum timer 150 detik habis untuk menang; skor = ambil +100, antar +300, menang +500 + bonus waktu.

## 6. Workflow & tools (JUJUR — untuk form Meshy Step 3)
- **Kode & game:** ditulis dengan bantuan AI (Muse) — three.js r187 (vendored lokal karena CDN gagal di lingkungan build), HTML/CSS/JS single-file, WebAudio SFX sintetis (bel, ambil, antar, kokok ayam, tabrakan, fanfare, loop angin), adaptive quality (turun pixel ratio/shadow bila FPS rendah), localStorage best score.
- **Hero 3D:** SAAT INI prosedural (sepeda + pengendara dari geometri three.js). **Model Meshy BELUM ada** — saldo kredit 1, antrean generate mulai 2 Des, posisi antrean ke-3 (setelah swap Robotics + Tabletop), target pasang 4 Des 2026. Kode sudah siap: loader GLB + fallback prosedural otomatis di titik MESHY_SWAP (`assets/hero.glb`, HERO_YAW_FIX = Math.PI — orientasi WAJIB diverifikasi visual saat model tiba).
- **Kartu video:** title/end card dibuat dengan Python PIL (gradien senja, teks Indonesia).
- **Video demo:** gameplay asli dimainkan autopilot Playwright sampai menang (skor 4010, 6/6 paket), dirakit ffmpeg (dedupe frame + minterpolate 30fps), bed suara sine-pad sintetis — TANPA musik berlisensi.
- **Playtest:** 21/21 lolos (Playwright — menang, tanpa error console, sentuh mobile jalan).

## 7. Atribusi
- Model hero Meshy (bila sudah terpasang): lisensi **CC BY 4.0** — atribusi "3D model generated with Meshy AI (CC BY 4.0)" di deskripsi entry.
- three.js: MIT. Semua aset lain (kode, kartu, video) karya sendiri.

## 8. Catatan internal (JANGAN disubmit apa adanya)
- Perbedaan dari Kiki (Gaming #1): mekanik DARAT (sepeda, bukan terbang), desa Indonesia saat senja (bukan langit), rintangan darat (lubang/gerobak/ayam), sistem bendera warna rumah.
- Cek mundur khusus (reverse) BELUM diulang setelah perbaikan rem (commit e71c724) — autopilot memakai pemulihan mundur tanpa STUCK di take menang, tapi verifikasi eksplisit masih terbuka.
- Hero GLB menyusul 4 Des — setelah model terpasang + verifikasi visual, edit entry (bisa diedit s.d. 24 Jan 2027) dan perbarui deskripsi ini.
- Video final: terverifikasi 49,7 detik, 1080×1920, 30fps, h264+AAC, 14,5 MB; frame title/gameplay/menang/end dicek visual — semua teks Indonesia, watermark "Moonku AI", #ZAxisAwards + @MeshyAI + #ad di end card.

## 9. Langkah browser untuk parent (agen browser)
1. **YouTube** (@moonku-ai): upload `video/demo-vertical.mp4` sebagai Short PUBLIK. Judul: "Kurir Senja — Game Kurir Sepeda Desa Saat Senja | Meshy Z-Axis Awards #ad". Deskripsi + hashtag dari `caption.txt` (ID, #ZAxisAwards, @MeshyAI, #ad, link playable).
2. **Form Meshy** (meshy.ai, akun amsalpranata): Track Gaming → Title "Kurir Senja" → Cover `cover-16x9.png` → link playable https://moonku-ai.github.io/kurir-senja/ → deskripsi EN (bagian 3) → cara main (bagian 5) → Tools (bagian 6) → simpan. Catat entry ID + kode publik di `entries-2.md`.
3. **TikTok** (@moonkuai): upload video yang sama + caption dari `caption.txt`. Catat URL/ID video.
4. **Build in Public (Meshy):** ajukan link video YouTube (atau TikTok) sebagai BiP — slot jadi 6/10. Catat post ID.
5. Laporkan ke user: entry ID, kode publik, URL YouTube + TikTok, post ID BiP.
