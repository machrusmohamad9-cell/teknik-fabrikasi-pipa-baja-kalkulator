# Panduan Teknik Fabrikasi Pipa Baja, Rumus Bentangan & Kalkulator Engineering (ASME / SNI)

[![Portal Teknik Machrus Notes](https://img.shields.io/badge/Portal%20Resmi-MachrusNotes.com-0f4c81?style=for-the-badge)](https://www.machrusnotes.com/)
[![Kalkulator Fabrikasi](https://img.shields.io/badge/Kalkulator%20Online-Fabrikasi%20%26%20Berat%20Baja-16a34a?style=for-the-badge)](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/)

Repositori referensi terbuka oleh **[Machrus Notes](https://www.machrusnotes.com/)** untuk *pipe fitter*, *steel fabricator*, *drafter* AutoCAD, *welding inspector*, dan *estimator* konstruksi industri di Indonesia. Dokumentasi ini merangkum rumus inti fabrikasi perpipaan (ASME B31.3 / B36.10M / B16.5 / ASME IX), perhitungan berat profil baja (SNI / JIS), serta tautan langsung menuju 20+ kalkulator teknik online gratis.

---

## 1. Rumus Inti Fabrikasi Pipa, Pengelasan & Perpipaan Industri

### A. Mitered Elbow Cut-Back Formula (Segmented Bend)
Untuk menghitung tinggi potong ordinat (*cut-back*) pada pembuatan *mitered elbow* multi-segmen:

```text
θ = α / (2 × N)
h(φ) = [ R - (D / 2) × cos(φ) ] × tan(θ)
C = r × tan(θ)
```

### B. Eccentric Reducer 3D Triangulation (Bentangan Kerucut Miring)
```text
x1 = R1 × cos(φ),   y1 = R1 × sin(φ)
x2 = e + R2 × cos(φ), y2 = R2 × sin(φ)
L_true = sqrt( (x1 - x2)^2 + (y1 - y2)^2 + H^2 )
```

### C. Berat Pipa Baja per Meter (ASME B36.10M / API 5L)
```text
W (kg/m) = 0.0246615 × (OD - t) × t
```

### D. 45° Rolling Offset Piping
```text
True Offset = sqrt(V^2 + H^2)
Travel (45°) = True Offset × 1.4142
```

### E. Tebal Dinding Pipa Minimum (ASME B31.3 — Rumus Barlow)
```text
t_m = [ P × D / (2 × (S × E × W + P × Y)) ] + c
```

### F. Carbon Equivalent (CE IIW & Ito-Bessyo Pcm) untuk Preheat Las
```text
CE_IIW = C + (Mn / 6) + ((Cr + Mo + V) / 5) + ((Ni + Cu) / 15)
Pcm    = C + (Si / 30) + ((Mn + Cu + Cr) / 20) + (Ni / 60) + (Mo / 15) + (V / 10) + (5 × B)
```

### G. Heat Input Pengelasan (ASME Section IX & ISO / EN 1011-1)
```text
HI (kJ/mm) = (V × I × 60 × k) / (Travel_Speed_mm_per_min × 1000)
HI (kJ/in) = HI (kJ/mm) × 25.4
```
*(ASME IX: `k = 1.0`; EN 1011-1: SMAW `0.8`, GTAW/TIG `0.6`, GMAW/FCAW `0.8`, SAW `1.0`)*

### H. Hydrotest Pipa (ASME B31.3 / B31.1) & Produktivitas Inch-Dia EPC
```text
P_test   = 1.5 × P_design × (St / Sd)
V_air    = (π / 4) × (ID / 1000)^2 × Panjang_Pipa (m³)
Inch-Dia = NPS (inch) × Jumlah_Sambungan_Las
```

---

## 2. Suite Kalkulator Fabrikasi, Welding QA/QC & Berat Baja Online (Gratis)

Gunakan kalkulator interaktif berbasis web di **[Machrus Notes](https://www.machrusnotes.com/)** langsung dari browser laptop maupun HP lapangan:

| Kategori | Nama Kalkulator | Tautan Langsung |
| :--- | :--- | :--- |
| **Hub Fabrikasi** | **Kalkulator Fabrikasi Baja Online (Hub)** | [Buka Hub Fabrikasi](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/) |
| **Layout Pipa** | **Kalkulator Elbow Pipa (Segmented Bend)** | [Hitung Mitered Elbow](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-elbow-pipa-segmented-bend/) |
| **Layout Plat** | **Kalkulator Fabrikasi Reducer (Concentric Flat Pattern)** | [Hitung Bentangan Reducer](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-fabrikasi-reducer-flat-pattern/) |
| **Cabang Pipa** | **Kalkulator Y Simetris (Model Celana / True Wye)** | [Hitung Pola Y-Pipa](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-y-simetris-model-celana/) |
| **Offset Pipa** | **Kalkulator Offset Pipa 45° & Rolling Offset 3D** | [Hitung Rolling Offset](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-offset-pipa-rolling-offset/) |
| **Tangki & Plat** | **Kalkulator Volume & Kebutuhan Plat Tangki Silinder** | [Hitung Tangki Vertikal & Horizontal](https://www.machrusnotes.com/kalkulator-volume-plat-tangki-silinder/) |
| **Tangga OSHA** | **Kalkulator Tangga Industri, Stringer UNP & Handrail** | [Desain Tangga OSHA 1910.25](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-tangga-industri-unp-handrail/) |
| **K3 Rigging** | **Kalkulator Tegangan Sling & Rigging (Sling Tension)** | [Hitung Load Factor & WLL](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-tegangan-sling-rigging/) |
| **Consumable Las** | **Kalkulator Kebutuhan Kawat Las (SMAW, GTAW & FCAW)** | [Hitung Kawat Las](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-kebutuhan-kawat-las/) |
| **Gas Las** | **Kalkulator Kebutuhan Gas Las & Oxy-Fuel Cutting** | [Hitung O2, LPG, Acetylene, CO2 & Argon](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-kebutuhan-gas-las-oxy-fuel/) |
| **Welding QA/QC** | **Kalkulator Carbon Equivalent (CE IIW & Pcm) & Preheat** | [Cek Weldability & Suhu Preheat](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-carbon-equivalent-preheat-las/) |
| **Welding QA/QC** | **Kalkulator Heat Input Las (ASME IX & EN 1011-1)** | [Cek Pass/Fail WPS & Log Pass](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-heat-input-las/) |
| **Commissioning** | **Kalkulator Hydrotest Pipa (Volume Air, Tekanan & Support)** | [Hitung Test Pack ASME B31.3](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-hydrotest-pipa/) |
| **EPC Planning** | **Kalkulator Produktivitas Fabrikasi Pipa (Inch-Dia & Man-Hour)** | [Hitung Inch-Dia, HO & JO Kru](https://www.machrusnotes.com/kalkulator-fabrikasi-baja/kalkulator-inch-dia-man-hour-pipa/) |
| **Hub Berat Baja** | **Kalkulator Hitung Berat Baja Online (Hub)** | [Buka Hub Berat Baja](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/) |
| **Pipa Baja** | **Kalkulator Hitung Berat Pipa Baja (ASME B36.10M)** | [Hitung Berat Pipa Sch 10–160](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-hitung-berat-pipa-baja/) |
| **Profil Struktur** | **Kalkulator Berat Baja IWF & H-Beam** | [IWF](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-hitung-berat-baja-iwf/) / [H-Beam](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-hitung-berat-baja-h-beam/) |
| **Material Plat** | **Kalkulator Hitung Berat Plat Baja, Stainless & Galvanis** | [Hitung Berat Plat](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-hitung-berat-plate/) |
| **Kanal & Hollow** | **Kalkulator Berat Besi UNP, CNP, Hollow & Beton SNI** | [Hitung Berat UNP/CNP/Hollow](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-berat-unp-cnp-hollow-besi-beton/) |
| **Painting & Luas** | **Kalkulator Luas Permukaan & Kebutuhan Cat Pipa Baja** | [Hitung Luas & Cat Pipa](https://www.machrusnotes.com/kalkulator-hitung-berat-baja/kalkulator-luas-permukaan-kebutuhan-cat-pipa-baja/) |

---

## 3. Indeks Lengkap Panduan Teknik Fabrikasi Pipa, Pengelasan & AutoCAD

### Panduan Utama (Pillar Guide)
- **[Panduan Lengkap Teknik Fabrikasi Pipa Baja: Rumus Layout, Bentangan & Standar Industri](https://www.machrusnotes.com/panduan-teknik-fabrikasi-pipa-baja/)**

### Layout, Bentangan, Insulasi & Geometri Fabrikasi Pipa
1. [Rumus & Cara Layout Mitered Elbow Pipa Multi-Segmen](https://www.machrusnotes.com/rumus-layout-mitered-elbow-pipa/)
2. [Rumus & Cara Membuat Bentangan Eccentric Reducer Pipa](https://www.machrusnotes.com/cara-membuat-eccentric-reducer-pipa/)
3. [Rumus & Cara Membuat Bentangan Cabang Pipa (Y-Branch Model Celana & Tee 90°/45°)](https://www.machrusnotes.com/rumus-bentangan-cabang-pipa-y-branch-tee/)
4. [Rumus Bentangan Kerucut Terpancung & Hopper Plat Baja (Cone Flat Pattern)](https://www.machrusnotes.com/rumus-bentangan-kerucut-terpancung-plat-baja/)
5. [Rumus Offset Pipa 45° & Rolling Offset 3D untuk Pipe Fitter](https://www.machrusnotes.com/rumus-offset-pipa-45-derajat-rolling-offset/)
6. [Cara Menghitung Luas & Kebutuhan Insulasi Pipa Industri (Rockwool + Jacketing Aluminium)](https://www.machrusnotes.com/cara-menghitung-kebutuhan-insulasi-pipa-rockwool-jacketing/)

### Tabel Standar Pipa, Flange, Material & Berat Baja (ASME / SNI)
7. [Tabel Ukuran Pipa Baja ASME B36.10M & B36.19M Lengkap (NPS, OD, Schedule 10–160)](https://www.machrusnotes.com/tabel-ukuran-pipa-baja-asme-b36-10m-schedule/)
8. [Tabel Ukuran Flange Pipa ASME B16.5 Class 150 & Class 300 Lengkap](https://www.machrusnotes.com/tabel-ukuran-flange-pipa-asme-b16-5-class-150-300/)
9. [Tabel Ukuran Kunci Pas Baut Flange ASME B16.5, Gasket & Nilai Torsi](https://www.machrusnotes.com/tabel-ukuran-kunci-pas-baut-flange-gasket-torsi/)
10. [Panduan Pemilihan Material Pipa Baja Industri (ASTM A106 Gr.B, A53, API 5L, SS304/316L)](https://www.machrusnotes.com/panduan-material-pipa-baja-astm-a106-api-5l-ss316/)
11. [Jenis Pipe Support & Tabel Jarak Tumpuan Pipa Maksimum (Pipe Span ASME B31.3)](https://www.machrusnotes.com/jenis-pipe-support-tabel-jarak-tumpuan-pipa-asme/)
12. [Tabel Berat Besi Baja Lengkap: IWF, H-Beam, Plat Baja & Besi Siku (SNI/JIS)](https://www.machrusnotes.com/tabel-berat-besi-baja-iwf-hbeam-plat-siku/)
13. [Tabel Berat Besi Kanal UNP & CNP Standar SNI/JIS (6 Meter) Beserta Rumus Hitungnya](https://www.machrusnotes.com/tabel-berat-besi-kanal-unp-cnp-standar-sni/)
14. [Tabel Berat Besi Hollow (RHS/SHS) & Besi Beton Polos/Ulir Standar SNI](https://www.machrusnotes.com/tabel-berat-besi-hollow-besi-beton-sni-rumus/)
15. [Analisis Komprehensif Teknologi Katup Industri (Valve Classification & Material)](https://www.machrusnotes.com/analisis-komprehensif-teknologi-katup-industri/)

### Pengelasan (Welding), MTC, Heat Input, NDT & Hydrotest (ASME IX & B31.3)
16. [Standar Bevel Pipa ASME B31.3, Fit-Up, Root Gap & Inspeksi NDT Las](https://www.machrusnotes.com/standar-bevel-pipa-asme-b31-3-fit-up-ndt-las/)
17. [Posisi Pengelasan Pipa 1G, 2G, 5G & 6G serta Cara Membaca WPS (ASME Section IX)](https://www.machrusnotes.com/posisi-pengelasan-pipa-1g-2g-5g-6g-wps-asme/)
18. [Rumus Menghitung Kebutuhan Kawat Las SMAW & GTAW (Consumable Estimation)](https://www.machrusnotes.com/rumus-menghitung-kebutuhan-kawat-las-smaw-gtaw/)
19. [10+ Jenis Cacat Las Pipa Baja, Penyebab & Kriteria Penerimaan ASME B31.3](https://www.machrusnotes.com/jenis-cacat-las-pipa-baja-penyebab-kriteria-asme/)
20. [Prosedur Hydrotest & Pneumatic Test Pipa Industri Standar ASME B31.3](https://www.machrusnotes.com/prosedur-hydrotest-pipa-industri-asme-b31-3/)
21. [Cara Membaca Mill Test Certificate (MTC) Baja & Menghitung Carbon Equivalent (CE IIW & Pcm)](https://www.machrusnotes.com/cara-membaca-mtc-baja-hitung-carbon-equivalent-las/)
22. [Cara Menghitung Heat Input Las (ASME IX vs EN 1011-1) & Contoh Pengisian WPS/PQR](https://www.machrusnotes.com/cara-menghitung-heat-input-las-asme-ix-en-1011-wps/)

### AutoCAD, Gambar Isometrik, Spool Drawing & P&ID
23. [Cara Menggambar Layout & Bentangan Pipa di AutoCAD untuk Fabrikasi](https://www.machrusnotes.com/cara-menggambar-layout-bentangan-pipa-autocad/)
24. [Cara Setting Skala Viewport, Kop Gambar & Plot CTB AutoCAD](https://www.machrusnotes.com/cara-setting-skala-viewport-kop-gambar-plot-ctb-autocad/)
25. [Cara Membaca Gambar Isometric Piping & Simbol Fitting Industri](https://www.machrusnotes.com/cara-membaca-gambar-isometric-piping-simbol/)
26. [Cara Membuat Gambar Spool Pipa (Isometric Spool Drawing) & Weld Map di AutoCAD](https://www.machrusnotes.com/cara-membuat-gambar-spool-pipa-weld-map-autocad/)
27. [Cara Membaca Gambar P&ID (Piping and Instrumentation Diagram) & Simbol ISA 5.1](https://www.machrusnotes.com/cara-membaca-gambar-pid-simbol-perpipaan/)
28. [Daftar Lengkap Shortcut & Perintah AutoCAD 2D/3D untuk Drafter Piping & Baja](https://www.machrusnotes.com/daftar-shortcut-perintah-autocad-2d-3d-drafter/)

---

## Portal & Jaringan Publikasi Resmi (Machrus Notes)
- **Website Utama**: [https://www.machrusnotes.com/](https://www.machrusnotes.com/)
- **Tentang Penulis**: [https://www.machrusnotes.com/tentang/](https://www.machrusnotes.com/tentang/)
- **GitHub Pages**: [https://machrusmohamad9-cell.github.io/teknik-fabrikasi-pipa-baja-kalkulator/](https://machrusmohamad9-cell.github.io/teknik-fabrikasi-pipa-baja-kalkulator/)
- **Medium**: [https://medium.com/@machrusmohamad9](https://medium.com/@machrusmohamad9)
- **DEV.to**: [https://dev.to/machrusmohamad9cell](https://dev.to/machrusmohamad9cell)
- **Pinterest Blueprint Gallery**: [https://id.pinterest.com/machrusmohamad9/teknik-fabrikasi-pipa-baja-autocad/](https://id.pinterest.com/machrusmohamad9/teknik-fabrikasi-pipa-baja-autocad/)
