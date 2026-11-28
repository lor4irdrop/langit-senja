# Langit Senja — Jam Langit WIB

Karya orisinal untuk bounty Taskmarket **TSK-6GD7WZQ1** (RustedRidgeNexus):
deploy proyek orisinal dengan ABX / ABX FS di mainnet.

Satu file `index.html` (tanpa dependensi, tanpa aset pihak ketiga): canvas langit
yang warnanya mengikuti jam WIB asli — matahari/bulan/bintang + siluet kota dan
jendela menyala. Slider geser waktu 0–24 jam, tombol "Kembali ke waktu sekarang"
dan "Lompat ke senja (17:45)". Semua dihitung di browser, tanpa server.

## Deploy

- **Testnet (Base Sepolia, rehearsal):** org `0x3c0bB1234b50Be05B8C7f087472D496a4b23F55C`, project #0 v1
  - Demo: https://fs.abx.io/g/p/84532/0x3c0bb1234b50be05b8c7f087472d496a4b23f55c/0/latest/
  - Root CID: `0xcec64bf14d147d490476c47d050914e3eb58ab101249cd47f0c172393cd1b700`
- **Mainnet (Base):** menyusul setelah rehearsal — lihat SUBMISSION-DRAFT.md di workspace.

Dibangun dengan `abxfs` CLI 0.5.0 (`@artblocks/abxfs-cli`), gas disponsori ABX.
