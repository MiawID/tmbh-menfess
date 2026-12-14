# Bot Pesan Anonim - versi Vercel

## 1. Deploy
    npm install
    npx vercel            # login, buat project
    
## 2. Environment Variables (Vercel > project > Settings > Environment Variables)
- DISCORD_TOKEN
- PUBLIC_KEY (Developer Portal > General Information)
- SPREADSHEET_ID
- SHEET_NAME (sama dengan nama tab)
- GOOGLE_SERVICE_ACCOUNT (tempel seluruh isi service-account.json)
- CATAT_PENGIRIM, COOLDOWN_DETIK (opsional)

Lalu jalankan:
    npx vercel --prod

## 3. Hubungkan ke Discord
Developer Portal > General Information > Interactions Endpoint URL:
    https://NAMA-PROJECT.vercel.app/api/interactions
Klik Save Changes.

`npm run deploy` hanya perlu diulang jika perintah slash berubah (butuh .env lokal).
Error bisa dilihat di Vercel > project > Logs.
