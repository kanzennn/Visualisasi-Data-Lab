# Visualisasi Data Lab: Indikator ASEAN dan Indonesia

Praktikum Web Visualization (deploy ke Vercel): tiga chart Chart.js dalam satu file `index.html`, dengan data dari World Bank.

## Isi

- Bar: jumlah penduduk 10 negara ASEAN, 2024
- Pie: komposisi usia penduduk Indonesia, 2024
- Line: PDB Indonesia, 2000–2024

## Sumber Data

World Bank Open Data, https://data.worldbank.org

| Indikator | Kode |
|---|---|
| Penduduk total | SP.POP.TOTL |
| PDB (US$ saat ini) | NY.GDP.MKTP.CD |
| Penduduk usia 0–14 tahun (% total) | SP.POP.0014.TO.ZS |
| Penduduk usia 15–64 tahun (% total) | SP.POP.1564.TO.ZS |
| Penduduk usia 65 tahun ke atas (% total) | SP.POP.65UP.TO.ZS |

Nilai dibulatkan dan disimpan langsung di `index.html`.

## Cara Jalankan

Buka `index.html` di browser. Perlu internet untuk memuat Chart.js dari CDN.

## Teknologi

- HTML, CSS, JavaScript
- Chart.js 4 (CDN)
- Vercel
