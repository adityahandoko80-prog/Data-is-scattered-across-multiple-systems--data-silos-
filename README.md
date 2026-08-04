# Data Silo Solution - n8n Workflow

Workflow n8n untuk mengatasi masalah **data silo** yang umum terjadi di perusahaan: data lead/inquiry baru tersebar di banyak tools dan harus diinput manual satu per satu.

## Apa yang dilakukan workflow ini?

Ketika ada lead baru masuk (misalnya dari form website), workflow ini otomatis:

1. **Menerima data** lewat Webhook
2. **Merapikan/normalisasi** format data (email, nama, dll)
3. **Mengecek duplikat** di Google Sheets (sebagai database pusat)
4. **Menyimpan/update** data ke Google Sheets
5. **Mengirim notifikasi** ke channel Slack tim sales
6. **Mengirim auto-reply email** ke lead via Gmail

Satu titik masuk data → otomatis terdistribusi ke semua sistem yang butuh, tanpa staf harus copy-paste manual.

## Diagram Alur

```
Webhook → Normalisasi Data → Cek Duplikat (Google Sheets)
                                    │
                        ┌───────────┴───────────┐
                     Ada (Update)          Baru (Simpan)
                                                  │
                                    ┌─────────────┴─────────────┐
                              Notifikasi Slack            Auto-Reply Gmail
```

## Requirements

- Instance n8n (self-hosted atau n8n Cloud)
- Akun Google (Google Sheets) dengan OAuth2 credential
- Akun Slack dengan Bot Token / OAuth2 credential
- Akun Gmail dengan OAuth2 credential

## Cara Instalasi

1. Clone atau download repo ini
2. Buka n8n → **Workflows** → **Import from File**
3. Pilih file `data-silo-solution-workflow.json`
4. Buat Google Sheet baru bernama **Leads** dengan kolom:
   `nama | email | telepon | pesan | sumber | tanggal_masuk`
5. Di setiap node (Google Sheets, Slack, Gmail), pasang credential akun kamu
6. Ganti `GANTI_DENGAN_ID_SPREADSHEET` dengan ID spreadsheet kamu
7. Sesuaikan nama channel Slack (default: `sales-leads`)
8. Aktifkan workflow (toggle **Active**)
9. Pasang URL webhook ke form website kamu (Typeform, WordPress, custom form, dll)

## Kustomisasi

- Ganti Google Sheets dengan CRM asli (HubSpot, Pipedrive, Salesforce) menggunakan node HTTP Request atau node CRM khusus
- Tambahkan logic assign lead ke sales tertentu (round-robin)
- Tambahkan validasi/filter spam sebelum data disimpan

## Lisensi

MIT License — bebas digunakan dan dimodifikasi.
