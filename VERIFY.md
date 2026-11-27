# VERIFY — One Emoji, One Dream Vacation (Batch 13, 27 Nov 2026)

## Bounty (API-verified 27 Nov 2026 ~12:20 WIB)
- slug: u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35
- prize: $2 (1st place only) — deadline: 2026-11-28T11:55:00Z (28 Nov 18:55 WIB)
- opensAt/publishedAt: 2026-11-24T11:56:16Z (sudah lewat sebelum sesi ini mulai 27 Nov 12:19 WIB)
- entryFeeUsd: null (FREE — entryFeesUsd "0.00", entryFeePayers 0)
- status: open — submissionCount 3815 saat dicek
- kit bundle_sha256: 75050ec0a475a96e4706b75cebaf9bd072a3ce6fa57557d004fe3109c084c70c
- account: @rapid-pika-70 ONLY; wallet 8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr
- Entrypoint contract (dibaca dari harness kit): grader menyetel
  MAKEFUN_OUTPUT_DIR=/output di container; entry membaca env itu dengan
  fallback "/output". Tidak ada kontrak argv[1]/$OUTPUT_PATH/$MAKEFUN_OUTPUT.

## Entry
- Teks: 🎈 (U+1F388 BALLOON) — 1 karakter, 4 byte UTF-8, tanpa trailing newline
- Gate: 1–8 karakter → LULUS (1).

## Kalibrasi top-1 (perintah Romi 25 Nov; bounty blind, tanpa leaderboard)
- Pilihan 🎈 dinilai setara standar juara di brief kit: (1) tepat satu emoji
  yang plainly liburan impian — naik balon udara di Cappadocia saat fajar;
  (2) vivid seperti kartu pos — balon warna-warni di atas lembah;
  (3) spesifik/personal — satu mimpi tertentu, bukan "liburan apa saja";
  (4) segar/lucu — melawan klise pantai/pesawat/pulau yang mendominasi
  3815 entri; (5) langsung terbaca lintas budaya dan di ukuran kecil.
- Menghindari emoji paling umum (🏝️/🌴/✈️/🏖️/🌅) karena entri
  byte-identik berbagi satu rate dan receipt lebih awal menang — submit
  27 Nov atas emoji umum akan kalah dari ratusan salinan 24–26 Nov —
  dan karena satu dari 3 fixed text house bisa saja emoji umum itu
  (salinan byte-identik fixed text tidak pernah masuk playoff).
- Penilaian jujur: blind, tidak ada leaderboard untuk dibandingkan;
  tidak ada klaim juara. Hasil final ditentukan judge (GLM-5.3-flash)
  lewat Swiss + playoff; peluang menang tetap kecil di field 3815
  dengan hadiah $2 untuk 1 pemenang.

## Fresh run (27 Nov 2026 ~12:22 WIB)
- `MAKEFUN_OUTPUT_DIR=/tmp/mf-verify-fresh python3 main.py` → exit 0
- `cmp entry.txt /tmp/mf-verify-fresh/entry.txt` → byte-identik
- Output: 4 byte, 1 karakter.

## Simulasi read-only (27 Nov 2026 ~12:22 WIB)
- `MAKEFUN_OUTPUT_DIR=/proc/readonly-test` (filesystem read-only, makedirs gagal OSError) → exit 0, fallback `output/entry.txt` byte-identik dengan entry.txt.
- `MAKEFUN_OUTPUT_DIR=/tmp/mf-verify-ro/blocker` (path sudah berupa file, makedirs gagal OSError) → exit 0, fallback `output/entry.txt` byte-identik dengan entry.txt.
- Tidak ada file `output/` nyasar di entry dir (dibersihkan setelah tes).

## Repo checks
- README: 3 badge make.fun LIVE ter-link (Markdown link) ke halaman bounty; tanpa shields.io.
- GitHub About: homepage https://make.fun/bounty/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35, topic makefun (diatur setelah repo dibuat).
- LICENSE: MIT, berisi SPDX-License-Identifier: MIT.
- .makefun/owner.json: {"wallet":"8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr"}.
- Kit tarball sha256: 9055e3a76d82a28ec8d4fd4a9bf717f508d3838a99981d4a75b94bd34d50f57b

## Repo (27 Nov 2026 ~12:23 WIB)
- Repo: https://github.com/Shanumameyra/one-emoji-dream-vacation
- Commit: d5ab7a27cf687f7a8fdc2ece82e8c6ba82a85785 (branch main, pushed)
- GitHub About terverifikasi: homepage https://make.fun/bounty/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35, topic makefun.
