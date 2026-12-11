# TenqiPay — Kasir USDC untuk toko kecil

**One-liner:** TenqiPay lets small Indonesian shops accept USDC payments through Solana Pay QR codes, so customers pay in seconds without a card terminal.

## Problem
- Toko kecil di Indonesia (seperti Tenqi Sport di Jogja) tidak punya cara mudah menerima pembayaran kripto.
- Pelanggan yang memegang USDC/SOL tidak bisa belanja langsung; mesin EDC mahal dan ribet untuk toko kecil.
- Pembayaran tunai/transfer bank tetap dominan, padahal sebagian pelanggan sudah memakai wallet Solana.

## Solution
Web app sederhana untuk kasir toko:
1. Kasir memasukkan nominal belanja (rupiah) — app mengubahnya ke USDC dan menampilkan QR Solana Pay.
2. Pelanggan scan QR dengan wallet Solana apa pun, bayar USDC.
3. App mendeteksi pembayaran masuk secara real-time dan mencatatnya di log penjualan sederhana.

Tanpa backend berat, tanpa mesin EDC, tanpa biaya langganan.

## For whom
Toko kecil di Indonesia, dimulai dari Tenqi Sport (toko sepatu sport, Jogja) sebagai toko pertama.

## Tech
- Solana Pay + USDC (Solana)
- Web app statis (HTML/JS), deteksi pembayaran on-chain
- Tanpa server, tanpa database — log penjualan lokal dulu

## MVP scope (Winter Challenge)
- Generate QR Solana Pay dari nominal rupiah → USDC
- Deteksi pembayaran masuk + tampilkan status "Lunas"
- Log penjualan harian sederhana
- (Bila sempat) struk digital + rekap mingguan

## Status
Idea stage — dibangun selama Superteam Vietnam Winter Challenge (Race Weeks 1 Des 2026 – 16 Jan 2027). Office Hour 15 Des 2026: review scope MVP untuk solo builder.

## Contact
Telegram: @surabos19 — Suranto (Bantul, Yogyakarta, Indonesia)
