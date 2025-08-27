github_username: "majumapan5758-cell"
discord_id: "493735240544813056"
timestamp: "2025-08-27"
# vApp Proposal

## GitHub Username
majumapan5758-cell

## Discord ID
493735240544813056

## vApp Name
Real-Time DeFi Analytics Dashboard

## Deskripsi Arsitektur Teknis
Aplikasi ini menampilkan data real-time dari beberapa protokol DeFi di atas Soundness Layer (SL).  
Arsitektur:
- **Frontend:** Next.js + TailwindCSS untuk UI responsif
- **Backend:** Node.js API + Redis untuk caching data
- **Soundness Layer Integration:** 
  - Menggunakan SDK SL untuk memverifikasi data transaksi secara kriptografis.
  - SL Oracle untuk menjamin integritas harga token.
- **Database:** PostgreSQL untuk menyimpan riwayat transaksi
- **Infra:** Docker untuk containerization, deployment di testnet SL


## Timeline Pengembangan
| Minggu | Task |
|--------|------|
| 1 | Setup project, integrasi dasar SL SDK, desain UI awal |
| 2 | Implementasi backend API, koneksi data on-chain |
| 3 | Integrasi real-time price feed dan caching |
| 4 | Pengujian end-to-end, optimasi performa |
| 5 | Rilis PoC dan dokumentasi |

