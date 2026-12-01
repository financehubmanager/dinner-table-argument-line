# TEST REPORT — The Dinner Table Argument Line

Bounty: `u-hamsyh-the-dinner-table-argument-line-7ea9b9b1` ($2, top 5)
Repo: `~/workspace/makefun/dinner-table-argument/`
Tester run: 2 Des 2026 ~05:40 WIB (koordinator pipeline, in-window,
setelah builder menulis main.py — tester independen dalam sesi yang
sama; tidak ada subagent terpisah di mode pengecualian cut-off).

## Program

`main.py` — Python stdlib saja. Menulis satu baris tetap ke
`/output/entry.txt`, lalu memverifikasi hasil tulisannya sendiri
(baca-balik + gate 1–180 karakter non-blank). Tanpa network, clock,
randomness, atau input lingkungan.

## Hasil run (2x, lokal)

- Run 1: `/output/entry.txt` 120 byte / 120 karakter.
- Run 2: byte-identik dengan run 1 (`cmp` LOLOS) — deterministik.
- Isi: `A salad is not a side dish, it is the plate's apology for the meal, and nobody has ever asked for seconds of an apology.`
- SHA-256 `/output/entry.txt`:
  `56152c4aeb50f84df1c7ebcba47f5f6275cd7c89bec1b892e1a75db82ec61b7f`
  — COCOK dengan yang tercatat builder.
- Mode file: 0644 (terbaca semua user).

## Gate RULES.txt (sealed scorer)

- UTF-8 text: YA.
- Panjang 1–180 karakter: 120 — LOLOS.
- Bukan hanya spasi: LOLOS.
- Satu kalimat, satu baris: YA (1 kalimat, 1 baris, 25 kata — dalam
  batas ~25 kata yang diminta brief juri).
- Opini makanan tidak populer: YA (salad sebagai side dish yang
  tidak pernah diminta tambahannya — menyerang hidangan/kebiasaan
  yang semua orang di meja kenal).
- Kesimpulan: entry VALID, layak masuk ke hadapan juri.

## Kit check

Belum dijalankan — kit resmi masih dalam proses unduh ulang (jaringan
mengembalikan 200 tanpa Range; heavy unit tersisa 2, reset 05:36:58 WIB).
Check lokal (`node cli/makefun.mjs check --kit <dir-kit-dinner> --repo ...`)
dijadwalkan setelah kit lengkap, SEBELUM submit.

## Verdict tester

**LAYAK SUBMIT.** Program deterministik, output valid, gate lolos.
Tidak ada perbaikan yang diperlukan; baris terpilih tidak diubah.
Lanjut ke GERBANG SIM-JUDGE.
