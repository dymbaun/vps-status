# vps-status

Monitor eksternal untuk VPS `bpservice.web.id` (dijalankan GitHub Actions, tiap 5 menit).

- Cek `https://bpservice.web.id`, `https://kas.bpservice.web.id`, `https://hermes.bpservice.web.id`, dan TCP port 22.
- Kirim alert Telegram hanya saat status berubah (GAGAL / PULIH); tidak spam tiap 5 menit.
- `workflow_dispatch` dengan `force_alert=true` = kirim pesan tes.

Secrets: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.

Catatan: GitHub mematikan jadwal `schedule` setelah 60 hari tanpa aktivitas repo — buka tab Actions dan klik *Enable workflow* / lakukan satu commit bila itu terjadi.
