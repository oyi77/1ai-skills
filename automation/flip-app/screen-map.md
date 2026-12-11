# Flip App — Secondary Screen Catalog

Supporting reference for [SKILL.md](SKILL.md). Verified live 2026-12-11,
Flip 4.31.0, Android 16, 720×1640. Structure only — no personal values.
Action classes: **READ-ONLY** · **MONEY-MOVING** · **ACCOUNT-CHANGING**.
Anything marked WebView/SDK dumps as `WEBVIEW_SCENE` or empty: screenshot/OCR
only, never blind-tap.

## Beranda (home) sections

- Header: avatar initials (→ Akun), savings banner "🎉 Kamu udah hemat Rp…",
  inbox icon with badge (→ Notifikasi).
- Balance card: "Super Flip by Aladin ›", balance "Rp…" (eye toggle),
  "Koin Flip <count>", **Top Up** and **QRIS** buttons.
- "Pinjaman Tunai · Cair dalam 5 menit / Limit hingga 100juta" banner +
  **Ajukan** (ACCOUNT-CHANGING — never tap).
- Rotating promo banner (e.g. "Menangkan iPhone, emas, & saldo di Waktu
  Indonesia Transfer!" + "Ikutan Sekarang").
- Product grid 3×4, tiles rotate between sessions: Flip Deals · TikTok Shop ·
  Flip Globe · Pulsa & Bills / Cashback · Pinjaman · Dana Tunai · Flip Emas /
  E-Wallet · Flip Voucher · Play & Earn · Semua Produk. (Skor Kredit seen in
  an earlier session, rotated off; not in catalog — unobserved.)
- Mission section "Selesaikan misi, dapetin Rp…🔥" + "Lihat detail".
- Daily coin card "Yay, dapet 10 Koin / Besok main lagi ya 😉".
- Cards: **Promo** ("Lebih hemat lagi pakai promo") and **Paket Aktif**
  ("Sisa <n> transfer · Aktif sampai <date>").
- Footer "Flip berizin dan diawasi oleh: BANK INDONESIA".
- Offline: banner "Tidak terhubung ke Flip" + "Muat Ulang"; content cached.

### Notifikasi (inbox)
Title "Notifikasi"; items: category (e.g. "Promo"), timestamp, headline,
body. Scene descs `NOTIFICATION_INBOX_SCENE-LIST` / `-ITEM`. READ-ONLY.

### Promo / Misi (Promo card)
Title "Hemat terus bareng Flip!", tabs **Promo** | **Misi**, code input
"Masukkan kode promo" + "Cari". Voucher cards: title, "Khusus Langganan"
badge, "x<n>", benefit ("Gratis Transfer Bank", "Top-Up Gratis", …),
"Tidak ada min. transaksi" / "Min. transaksi Rp…", "Berlaku hingga <date>",
**Pakai** button (applies voucher — ACCOUNT-CHANGING in effect; don't tap).

### Langganan (Paket Aktif card)
Title "Langganan", plan name, "Aktif sampai <date>", "Sisa Voucher":
"Transfer Bank: <n>/<quota>", "Top Up E-Wallet: <n>/<quota>",
"Lihat Voucher", "Cara Pakai Langganan", "Info Penting". READ-ONLY.
Quota state determines disbursement cost.

### QRIS (home button)
Title "Bayar pakai QRIS", camera scanner, "Pilih QR dari galeri".
MONEY-MOVING after scan; READ-ONLY to open.

## Flip Deals (nav / tile)

Landing (native, nav persists, dump idle-fails): title "Flip Deals", history
icon, "Total" cashback-coin balance, "Pakai Koin Cashback", subscription
cashback banner, campaign cards with "Tempel Link" (Shopee / TikTok),
category chips (Rekomendasi, E-Commerce, Travel, …), merchant tiles,
"Lihat Semua +4", product rails.

Voucher claim page (WebView): "Klaim voucher Shopee gratis dari Flip Deals",
voucher code, "Salin Kode Voucher", "Cara Pakai Voucher Shopee".
**Trap**: back key, in-page Back, and edge-swipe are no-ops; escape is
force-stop + relaunch.

Cashback / TikTok Shop / Flip Voucher tiles route to affiliate pages:
Shopee ("Cashback diterima dalam: 3 Hari", paste-link flow, "Tempel Link
Shopee Di Sini"), TikTok Shop ("Estimasi cashback diterima dalam: 7 Hari").
Dump idle-fails; screenshot/OCR only.

## Semua Produk (catalog sheet)

- **Transfer Uang**: Flip Globe, E-Wallet, Multi Transfer, Flip to Flip
- **Pembayaran**: Pay with CC, Bayar Pinjol, Virtual Account
- **Belanja Hemat**: Flip Deals, TikTok Shop, Cashback, Flip Voucher
- **Top Up & Tagihan**: E-SIM Travel, Token PLN, Paket Data,
  Pulsa Pascabayar, Roaming, Tagihan CC, Tagihan PLN, Air PDAM, BPJS Kes.,
  Internet & TV, Telkom, Tagihan Kredit
- **Layanan Finansial**: Pinjaman, Dana Tunai, Flip Emas, Antam & UBS,
  Super Flip
- **Game & Hiburan**: Play & Earn
- **Lainnya**: Refund, A+ Rewards, Sedekah

Sheet remembers scroll position between opens.

### Flip Globe
International transfer: "Hi, <name>! Mau transfer ke mana?", search
"Cari negara atau mata uang", **Popular** (Malaysia, China, Singapore,
Thailand, Philippines, South Korea), **All** alphabetical. MONEY-MOVING path.

### Flip to Flip
"Transfer ke Saldo di Flip": instant, no admin fee; "Buat Tujuan Baru"
(empty state). MONEY-MOVING path.

### Pay with CC (WebView)
Pay invoice by credit-card installments: upload invoice + amount + recipient
account; admin fee 1,7%; "Bayar Invoice" CTA; WhatsApp help float.
Dump: `WEBVIEW_SCENE` only.

### Bayar Pinjol
"Bayar Tagihan Pinjol" via Virtual Account. Lenders: Pinjam Yuk, UATAS,
AdaKami, BantuSaku, Pinjam Duit, FinPlus, Adapundi, Platform Lainnya.

### Virtual Account
"Bayar apa, <name>?" / "Bayar ini-itu paling gampang pakai VA!", search
"Cari nama, bank atau nomor rekening", **Tujuan Tersimpan** rows
(name + "<Bank> VA • <number>"), floating "Pembayaran Baru".

### Pulsa & Bills
Title "Pulsa, PLN & Tagihan". **Top Up** grid: Pulsa, Paket Data, Token PLN,
Free Fire, Mobile Legends, Roblox Instant, Travel E-SIM, Roaming,
#Hemat Lengkap. **Tagihan** grid: Tagihan PLN, Air PDAM, BPJS Kesehatan,
Internet TV, Telkom, Angsuran Kredit, …

### Pinjaman (Adapundi) / Dana Tunai (Easycash)
Both titled "Pinjaman Tunai", partner WebViews. Pinjaman opens Adapundi
login: phone input (+62), "Daftar/Masuk", pre-checked promo consent,
privacy/terms links, OJK/AFPI badges. ACCOUNT-CHANGING — never enter data
or apply. Dump: `WEBVIEW_SCENE` only.

### Flip Emas
Gold investment onboarding (Treasury partner): "Jual beli emas mulai dari
Rp…", benefits, terms naming Treasury, "Mulai Sekarang" CTA (account
creation — don't tap).

### Antam & UBS (Emas Antam)
Physical gold COD: tabs **Beli COD** / **Jual COD**, "Layanan VIP Beli Emas
Antam & UBS" (Gratis Ongkir, Cek langsung keaslian Emas, Bayar di tempat),
3-step COD (details via WA, appointment, pay on delivery), hours
07.00–16.00 WIB, Antam/UBS tabs, product cards. Dump idle-fails.

### Play & Earn
Adjoe SDK activity (`io.adjoe.sdk…AdjoeActivity`): tracking consent
"Izinkan Pelacakan dan Buka Hadiah" / "Izinkan Pelacakan" / "Nanti".
No text nodes. Never consent.

### Refund
Title "Refund" + "Bantuan". "Ada transaksi yang mau di-refund?" with eligible
(cancelled) rows, "Lihat Lebih Banyak", problem categories ("Transfer tidak
sesuai nominal transaksi", "Transfer dua kali untuk satu transaksi",
"Transaksi saya masih diproses", …). ACCOUNT-CHANGING beyond viewing.

### A+ Rewards
Griver mini-program activity, loading screen; cashback history rows are
subtitled "A+ Rewards". Dump nearly empty.

### Sedekah (WebView)
"Beramal Lewat Flip": tabs Zakat · Sedekah · Fidyah · Wakaf; "Pilih Program",
"Lembaga Penyalur" (e.g. Kitabisa), "Jumlah Sedekah" (min. Rp10.000),
"Bayar Sedekah". Dump: `WEBVIEW_SCENE` only.

## Bantuan (nav)
"Pusat Bantuan" WebView (`WEBVIEW_SCENE` only): "Ada yang bisa kami bantu?",
AI search "Temukan solusi instan dengan AI ✨", quick chips ("Transaksi
diproses >7 menit", "Salah jumlah transfer", "Transfer berhasil tapi belum
masuk", "Ganti nomor hp"), "Pengumuman" carousel, refund card, recent
transaction rows.

## Akun (avatar)
Title "Akun". Savings banner; name/email/phone (never report values);
subscription card; **Akun dan Keamanan**: "Kelola Akun", "Bahasa" ID/EN,
"Masuk dengan Biometrik" toggle; referral card; **Info Lainnya**:
"Beri Rating" + version, "Flip for Business", "Syarat dan Ketentuan",
"Kebijakan Privasi", "Keluar" (logout — never tap), social icons.
View only.

### Kelola Akun
Email row, Nomor HP row, **"Ubah PIN Masuk"**, **"Ubah PIN Transaksi"**,
"Hapus Akun". Two distinct PINs; never open the change flows.
