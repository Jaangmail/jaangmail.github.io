# jaangmail.github.io

Portofolio dan arsip akademik **Julian Arya Nugraha** — situs statis (HTML + CSS) yang di-host di GitHub Pages.

🔗 **Situs:** https://jaangmail.github.io

## Isi situs

- **Portofolio** — biodata, pendidikan, minat, dan kontak (`index.html`).
- **Arsip akademik** — materi, modul, dan tugas per kelas dan mata pelajaran (`akademikv2/`).
- **Arsip lama** — versi pertama arsip akademik, disimpan untuk referensi dan tidak diindeks mesin pencari (`arsip/`).

## Struktur folder

```text
.
├── index.html            # Beranda portofolio
├── 404.html              # Halaman galat kustom
├── akademikv2/           # Arsip akademik (aktif)
│   ├── index.html
│   ├── kelas-x/          # Mata pelajaran Kelas X
│   └── kelas-xi/         # Mata pelajaran Kelas XI
├── arsip/
│   └── akademik-v1/      # Arsip versi lama (noindex)
├── docs/
│   └── TODO-LINKS.md     # Daftar link placeholder yang belum diisi
├── robots.txt
├── sitemap.xml
└── .editorconfig
```

## Menjalankan secara lokal

Tidak perlu build. Cukup jalankan server statis dari folder repo:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000.

## Deploy

Setiap push ke branch `main` otomatis dipublikasikan oleh GitHub Pages
(*Settings → Pages → Deploy from a branch → `main` / root*).

## Konvensi

- Halaman baru memakai `lang="id"`, `<title>` yang jelas, dan meta description.
- Gunakan path relatif antarhalaman supaya tetap jalan di lokal maupun di Pages.
- Jangan commit rahasia (token, API key, file `.env`). Lihat `.gitignore`.
- Link `GANTI_LINK` yang masih tersisa tercatat di [`docs/TODO-LINKS.md`](docs/TODO-LINKS.md).

## Proyek terkait

- [**workflow-n8n**](https://github.com/Jaangmail/workflow-n8n) — tiga proyek otomasi pesan dengan n8n dan AI Agent.

## Kontak

Email: julianaryaadinugrahao@gmail.com
