# Penilaian Reklamasi Pasca Tambang & Pemulihan Vegetasi (2020-2026)

**Lokasi Studi:** **Komplek Pertambangan Batu Bara Mt Arthur & Maxwell, Hunter Valley, NSW, Australia**   
**Perangkat Lunak & Data:** **QGIS 3.44** | Copernicus Sentinel-2 L2A | OpenStreetMap

![NDVI Map](Hunter%20Valley%20Reclamation.jpeg)

## 1. Ringkasan Proyek
   Proyek analiss spasial ini dibuat untuk mengetahui perubahan tutupan lahan multi-waktu-khususnya perbandingan antara perluasan area bukaan tambang aktif dengan keberhasilan pemulihan vegetasi pasca tambang. Berlokasi di kompleks pertambangan batubara, seluas area yang di analisis yaitu 9.321,78 Hektar yang berada di wilayah Hunter Valley, New South Wales, Australia. Periode pengamatan ini pada rentang 6 tahun (September 2020 hingga September 2026).

## 2. Sumber Data & Sistem Koordinate
   * **Citra Satelit:** Sentinel-2 Level-2A (Surface Reflectance, resolusi spasial 10 meter) yang diakuisisi pada tanggal 16 September 2020 dan 20 September 2026 (tutupan awan <10%) melalui Copernicus Data Space Ecosystem.
   * **Peta Dasar:** OpenStreetMap (OSM).
   * **Sistem Referensi Koordinat (CRS):** WGS 84 / UTM Zone 56S (EPSG:32756).

## 3. Metodologi & Alur Kerja GIS
   ### 3.1. Pra-pemrosesan & Esktraksi Are Studi (AOI)
   Membuat garis batas area yang akan menjadi area yang akan di anaisis di komplek pertambaangan beserta zona penyangga yang ada disekitarnya (AOI_Study_Boundary) serta memotong pita spektral (Clip) pada Band 4 Red dan Band 8 NIR di tahun 2020 dan 2026.
   ### 3.2. Perhitungan Indeks Vegetasi (NDVI)
   Menghitung nlai Normalized Difference Vegetation Index (NDVI) di tahun 2020 dan 2026 menggunakan Raster Calculator di QGIS.
   
   $$
   \text{NDVI} = \frac{\text{Band 8 (NIR)} - \text{Band 4 (Red)}}{\text{Band 8 (NIR)} + \text {Band 4 (Red)}}
   $$
   
   ### 3.4. Deteksi Perubahan & Reklasifikasi
   Melakukan pengurangan nilai raster (NDVI 2026 - NDVI 2020) untuk memetakan pergeseran kerapatan vegetasi, lalu mengklasifikasinya ke dalam tiga zona operasional (Reclassify by Tale) gunanya untuk menghatung nilai statistik luas area secara kuantitatif.
                 
## 4. Hasil Kuantitatif & Kesimpulan Utama
| Klasifikasi Perubahan NDVI (2020-2026) | Luas Area (Hektar) | Persentase (%) | Interpretasi Operasional |
| :--- | :---: | :---: | :--- |
| **Bukaan Lahan / Penurunan Vegetasi** | 3,366.87 Ha | 36.12% | Perluasan lubang galian (pit) aktif dan pengupasan tanah pucuk |
| **Tidak Ada Perubahan Signifikan / Stabil** | 4,850.41 | 52.03% | Zona penyangga alami dan infrastruktur tambang yang sudah ada |
| **Reklamasi / Peningkatan Vegetasi** | 1,104.49 Ha | 11.85% | Keberhasilan penghijauan ulang pada area timbunan (waste dump) |
| **Total Area Studi (AOI)** | 9,321.78 Ha | 100% | Keseluruhan cakupan area studi kompleks tambang |

## Temuan Utama:
Analisis spektral multiwaktu membuktikan adanya pemulihan vegetasi terukur seluas 1,104,49 Ha (11.85%) yang terkonsentrasi pada area timbunan tanah penutup yang telah direhabilitasi di sektor timur (Maxwell Mine), menunjukkan berjalannya program reklamasi progresif secara berdampingan dengan aktivitas penambangan.

---
Compiled by: Dik Tri Martini | Mine Geologist

>**Note:** This project was created as a practice exercise and as a learning portfolio for spatial analysis using QGIS.
