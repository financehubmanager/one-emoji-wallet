# BUILD_REPORT — One Emoji for Your Wallet Today

Bounty: **One Emoji for Your Wallet Today**
(`u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9`, $2, winner-take-all,
program/v1, FREE, sponsor u-jackxyz72). Akun make.fun @budi-hertanto.
Repo: `financehubmanager/one-emoji-wallet` (dibuat SETELAH bounty dibuka
3 Des 2026 21:21 WIB — terverifikasi: created_at 2026-12-03T18:52:58Z /
4 Des 01:52:58 WIB, HTTP 201 via PAT). Koordinator: sesi subagent mode pengecualian cut-off
(R1 4 Des 05:20 WIB). SUBMIT DITANGGUHKAN dari VM ini (keputusan user
3 Des 19:23 WIB) — pipeline berakhir di handoff siap-submit.

## 1. Workflow bounty ini (dibaca dari kit — RULES.txt + competition.yaml)

Kit diunduh 3 Des 2026 ~22:23 WIB via curl (tarball 8.555.098 byte;
kit.json bundle_sha256 = RULES.txt rules_sha256 = escrow rules_sha256 =
`57830ff134d66cc40067f1fcf57e3496d7444973557958301308cd4392e769e9`;
8/8 file kit cocok sha256). Catatan: dl-kit.py (Range/resume) MACET di
~3,2/8,5 MB — server tidak melayani resume dengan baik; curl full download
langsung berhasil ~6 detik.

- **Tugas:** program menulis TEPAT SATU emoji ke `/output/entry.txt` —
  emoji yang menunjukkan kondisi dompet hari ini. Tanpa kata, huruf, angka,
  tanda baca, atau emoji kedua. Mood dompet apa pun boleh (rich, broke,
  bleeding, mooning, frozen in fear), asal tepat satu emoji.
- **Gate:** `/output/entry.txt` UTF-8, 1–280 karakter, bukan hanya whitespace.
  Hanya entry valid yang dinilai juri.
- **Juri:** z-ai/glm-5.3-flash (superbot, reasoning high, max 12.100 output
  token/verdict). Duel berpasangan tanpa seri, margin 1–5, 2 panggilan (dua
  urutan). 3 fixed house texts (weak→strong) dinilai bersama entry di setiap
  heat — TIDAK dipublikasi di kit (sealed). Entry yang byte-identik dengan
  salah satu fixed text = main sebagai teks itu, berbagi ratenya, dan TIDAK
  PERNAH masuk playoff (tidak dapat hadiah).
- **Heats:** dev = 3 game vs 3 fixed texts saja → provisional rate → top 500
  dev board masuk final heat (3 ronde Swiss + playoff top 3). Final heat
  menilai ulang dari nol. Tie-break: playoff games → teks lebih kecil (byte)
  → receipt lebih awal.
- **Ronde (blind):** R1 4 Des 05:20:50 WIB, R2 4 Des 13:20:25 WIB, final
  4 Des 21:20 WIB. Hadiah: #1 saja $2 (winner-take-all).
- **Teks ke juri DIIZINKAN** (RULES.txt eksplisit) — TIDAK RELEVAN: entry
  hanya satu emoji.
- **Live Feed:** teks entry tampil publik di Feed bounty sejak dev grade
  tercatat (blind: tanpa rank/skor).
- **Kuota (terverifikasi 3 Des 22:18 WIB):** can_submit=true, day cap 5/5,
  hard limit 40/40, 0 entry dibuat; blind-round slot tersedia s.d. R1.
  Max 5 submission/hari, Force_Last, transcripts_required=true,
  repo_created_after_open=true, handed_over_places=none.
- **Entry program:** main.py di root repo, deterministik, stdlib saja, tanpa
  network/clock/random/env; 2x run byte-identik; chmod output 0644.

## 2. Kriteria juri — BERURUTAN (dari §90 judge-briefs.md; brief adalah otoritas)

1. Emoji yang tidak menunjukkan kondisi dompet hari ini kalah dari emoji
   apa pun yang menunjukkannya.
2. Emoji terlucu, dengan pukulan komik tertajam pada mood dompet.
3. Emoji paling menyakitkan akurat untuk kondisi dompet hari ini.
4. Emoji yang langsung dipahami setiap trader sebagai mood dompet tanpa
   penjelasan.
5. Tepat satu emoji dan tidak ada yang lain — tanpa kata, huruf, angka,
   tanda baca, atau emoji kedua.
"Obscurity for its own sake does not count." Kriteria pertama yang berbeda
memutuskan, kecuali kriteria berikutnya berbeda jauh lebih besar.

Desain melawan kriteria: emoji harus membawa SATU keadaan dompet spesifik
yang terbaca seketika (k1+k4), dengan pukulan komik (k2) + akurasi menyakitkan
(k3) dalam satu gambar. Emoji generik/obvious berisiko (a) kalah k2/k3 dari
emoji yang lebih tajam, (b) byte-identik dengan fixed text house → tidak
masuk playoff.

## 3. Cara main entry top leaderboard (bounty blind → top-10 terpublikasi bounty teks tertutup terdekat)

Referensi: Last Words at 1 Percent edisi 1, top-10 final (dibaca dari
`lb-lastwords-prev.json` / §82 judge-briefs.md — HANYA dibaca, TIDAK disalin):

- #1 (83,1%, 84 byte): "1%. Turn left in 400 feet. In 401, your date asks
  why your wife is saved as Dentist." — detail terukur (400 feet) + adegan
  spesifik (navigasi) + twist reveal (istri tersimpan sebagai "Dentist").
- #2 (81,1%, 97 byte): "I spent my last 1% sending your 3 a.m. drafts to
  Emma. All 214 of them. She replied in 4 seconds." — angka (214 draft,
  3 a.m.) + adegan (kirim draft) + twist (dibalas 4 detik).
- #3 (74,6%, 68 byte): "I've been on 1% for forty minutes. I just wanted
  to watch you panic." — durasi (40 menit) + adegan + twist (sengaja).

Pola pemenang: detail terukur + adegan spesifik + twist akhir berupa fakta
baru/reveal; PENDEK (68–125 byte, median ~90). Yang dilakukan top entries:
SATU momen konkret dengan angka/jam/nama yang membuat adegan itu nyata, lalu
satu belokan di akhir yang membingkai ulang semuanya.

**Di mana entry kita berbeda:** bounty ini hanya mengizinkan SATU emoji —
tidak ada ruang untuk angka, adegan, atau twist verbal. Jadi seluruh "detail
terukur + adegan + twist" harus dikompres ke DALAM satu glyph: emoji yang
dipilih harus (a) menggambarkan keadaan dompet yang spesifik (bukan perasaan
umum), (b) membawa muatan komik yang tajam, (c) langsung terbaca tanpa
penjelasan. Emoji wajah (🫠/🥲) membawa perasaan tapi bukan dompetnya;
emoji objek-uang (💸/🪫/🕳️/🩸) membawa dompetnya secara langsung.
Duel uji awal (DeepSeek proxy, kriteria §90): 🫠 vs 💸 → 💸 menang +5,0 k1
dua arah — proxy membaca k1 secara literal: wajah meleleh dinilai "bukan
dompet". Round-robin penuh menguji apakah pola ini konsisten.

## 4. Kandidat (≥8 draf — lihat CANDIDATES.md)

Finalis round-robin (6): E1 🫠, E2 💸, E3 🪫, E4 🕳️, E5 🩸, E7 🥲.
Cadangan: E6 📉, E8 🪦, E9 🫥, E10 💀.

## 5. Round-robin (DeepSeek proxy, kriteria §90 berurut, 15 pasang)

SELESAI 4 Des 2026 ~01:41 WIB (rr-emoji-wallet.py; 2 panggilan/pasang, dua
urutan; 1 pasang sempat gagal RemoteDisconnected lalu diulang; 1 restart
proses karena service restart — hasil per pasang tersimpan per baris di
rr-results.jsonl, tidak ada yang hilang).

| Pasang | Hasil | Margin | Kriteria penentu |
|---|---|---|---|
| E1 🫠 vs E2 💸 | E2 menang | +4,0 | k1 dua arah |
| E1 🫠 vs E3 🪫 | E3 menang | +3,5 | k1 dua arah |
| E1 🫠 vs E4 🕳️ | E1 menang | +3,5 | k2 dua arah |
| E1 🫠 vs E5 🩸 | E5 menang | +3,0 | k1 dua arah |
| E1 🫠 vs E7 🥲 | split | 0,0 | k1 lalu k2 |
| E2 💸 vs E3 🪫 | E2 menang | +4,0 | k1 dua arah |
| E2 💸 vs E4 🕳️ | E2 menang | +3,5 | k1 dua arah |
| E2 💸 vs E5 🩸 | E2 menang | +4,0 | k1 dua arah |
| E2 💸 vs E7 🥲 | E2 menang | +4,5 | k1 dua arah |
| E3 🪫 vs E4 🕳️ | E3 menang | +3,0 | k1 dua arah |
| E3 🪫 vs E5 🩸 | split | 0,0 | k1 dua arah berlawanan |
| E3 🪫 vs E7 🥲 | E3 menang | +3,5 | k1 dua arah |
| E4 🕳️ vs E5 🩸 | E5 menang | +3,0 | k1 lalu k2 |
| E4 🕳️ vs E7 🥲 | E4 menang | +3,0 | k1 dua arah |
| E5 🩸 vs E7 🥲 | E5 menang | +3,0 | k1 dua arah |

Klasemen (menang=1, split=0,5): **E2 💸 5,0 (5-0)** · E3 🪫 3,5 · E5 🩸 3,5
(head-to-head E3–E5 split, seri runner-up) · E1 🫠 1,5 · E4 🕳️ 1,0 ·
E7 🥲 0,5.

**Keputusan: entry = E2 💸 (Money With Wings).** Satu-satunya kandidat tak
terkalahkan; semua kemenangannya diputus k1 (proxy membaca 💸 sebagai dompet
paling literal — "uang terbang pergi") dengan margin +3,5 s.d. +4,5. Pola
k1-literal konsisten: dari 13 pasang decisif, 11 diputus murni k1, 1 campuran
k1/k2 (E4–E5), 1 murni k2 (E1–E4); emoji objek-uang mengalahkan emoji wajah. E1 🫠 hanya menang dari E4 🕳️ (k2), mengonfirmasi
wajah kalah k1 dari objek. Risiko anchor (💸 paling obvious → kemungkinan
tertinggi byte-identik dengan fixed text house, sealed) DICATAT jujur di
main.py dan CANDIDATES.md — tidak ada cara memeriksanya; bukti duel adalah
satu-satunya dasar pilih, dan bukti itu bulat untuk 💸.

## 6. Entry final (main.py)

`main.py` menulis tepat `💸` (U+1F4B8, 1 karakter, 4 byte UTF-8, TANPA
newline akhir — bentuk k5 paling murni + tie-break byte terkecil) ke
`/output/entry.txt`, chmod 0644. Terverifikasi lokal 4 Des 01:2x WIB:
2 run byte-identik, mode 0644, gate 1–280 karakter lolos (1 karakter).
