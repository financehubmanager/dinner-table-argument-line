# SIM-JUDGE REPORT — The Dinner Table Argument Line

Bounty: `u-hamsyh-the-dinner-table-argument-line-7ea9b9b1` ($2, top 5)
Entry (NEW): "A salad is not a side dish, it is the plate's apology for
the meal, and nobody has ever asked for seconds of an apology."
(120 karakter, 25 kata, 1 kalimat)
Panel dijalankan: 2 Des 2026 ~05:00–06:10 WIB (koordinator pipeline).

## Provider — penyimpangan yang dicatat

Panel seharusnya memakai Gemini gemini-3.5-flash (default). Gemini
menjawab **HTTP 429 sepanjang sesi** (3× percobaan: QF1, panel penuh,
panel ulang). Panel akhirnya dijalankan dengan **DeepSeek V4.1 Flash
(Sandbase)** — provider cadangan yang sudah dikalibrasi 2/2 arah benar
(CALIBRATION.md) dan dipakai juga untuk seluruh braket kandidat.
Kalibrasi TIDAK mentransfer 1:1 antar provider; verdict ini adalah
opini DeepSeek, bukan Gemini. Dicatat apa adanya.

## Metode — panel dijalankan sebagai duel individual

`sim-judge.py panel` (8 panggilan berurutan) GAGAL 2× dengan TimeoutError
pada panggilan DeepSeek/Sandbase di tengah jalan — tidak ada laporan
yang tertulis. Sebagai gantinya, keempat duel panel dijalankan SATU PER
SATU dengan perintah `duel` yang sama (model, kriteria, dan format
prompt yang sama persis dengan yang dipakai panel), masing-masing 2
panggilan (dua urutan), tanpa seri, margin 1–5. Hasilnya dirangkum di
bawah ini; ini adalah eksekusi gerbang yang sama, hanya dipecah agar
tahan terhadap timeout provider.

## Hasil duel panel

| Duel | Hasil | Margin |
|------|-------|--------|
| NEW (C) vs OLD (E, runner-up braket) | C menang | final braket seri, rematch +2 (k2), +2 (k2) |
| NEW (C) vs REF Food-Scene-Quote (food-combo-ref1) | C menang | +4 (k1), +3 (k1) — avg +3,5 |
| NEW (C) vs REF Food-Numbers-Twist (food-combo-ref2) | C menang | +3 (k1), +3 (k2) — avg +3,0 |
| NEW (C) vs REF MondayCommit-v3-final (monday-excuse-ref-mondaycommit-v3) | C menang | +5 (k1), +5 (k1) — avg +5,0 |

Panel win rate: **4/4 = 1,00** (menang = 1, split = 0,5, kalah = 0).

## Kejujuran kalibrasi — baca ini sebelum percaya angka 1,00

Ketiga kemenangan atas referensi DIPUTUSKAN DI KRITERIA #1 (single
sentence, opini makanan tidak populer):

- Kedua referensi food-combo adalah DUA kalimat (scene + beat kedua),
  jadi kalah di k1 dari baris satu kalimat — bukan karena baris kita
  lebih lucu.
- Referensi Monday Commit v3 adalah commit message, BUKAN opini
  makanan — kalah di k1 dengan margin maksimal (+5/+5). Itu artefak
  kriteria, bukan bukti baris kita lebih kuat dari finalis #43.

Jadi panel 1,00 ini TIDAK membuktikan baris kita mengalahkan entry
makanan satu kalimat yang kuat — lawan seperti itulah yang akan dihadapi
di final (1.542 entry). Bukti yang lebih informatif adalah braket
internal: C mengalahkan 3 rival SATU KALIMAT yang on-brief (D, B, E)
dengan margin +2 di tiap duel penentuan, semuanya diputuskan di k2
(wit) — bukan k1. C menang karena belokan frasanya ("the plate's
apology" dipakai dua kali), bukan karena lawannya melanggar format.

## Verdict

**WORTH SUBMIT** — NEW menang lawan OLD dan panel win rate 1,00 > 0,5,
sesuai ambang panel. Lanjut ke push → bundle → check → submit.
Catatan: verdict ini TIDAK menjanjikan peringkat; 1,00 tanpa referensi
on-brief yang sepadan pernah memberi kepercayaan palsu (RMH, Physics,
Lullock). Entry ini layak submit karena tester bilang LAYAK SUBMIT dan
gerbang tidak menemukan alasan menolak — bukan karena panel bilang
entry ini yang terbaik.
