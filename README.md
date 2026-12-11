# Post-Mining Reclamation & Vegetation Recovery Assessment (2020–2026)

* **Study Area:** **Mt Arthur & Maxwell Coal Mining Complex, Hunter Valley, NSW, Australia**
* **Software & Data:** **QGIS 3.44** | Copernicus Sentinel-2 L2A | OpenStreetMap

![NDVI Map](Hunter%20Valley%20Reclamation.jpeg)

> 🌐 **Language / Bahasa:** [English Version](#english-version) | [Versi Bahasa Indonesia](#versi-bahasa-indonesia)

---

## English Version

### 1. Project Overview
This spatial analysis project was created to assess multi-temporal land cover changes—specifically comparing active mining expansion against successful post-mining vegetation recovery. Located within a coal mining complex covering an analyzed area of **9,321.78 Hectares** in the Hunter Valley region, New South Wales, Australia, this observation spans a 6-year period (September 2020 to September 2026).

### 2. Data Sources & Coordinate System
* **Satellite Imagery:** Sentinel-2 Level-2A (*Surface Reflectance*, 10-meter spatial resolution) acquired on **16 September 2020** and **25 September 2026** (<10% cloud cover) via Copernicus Data Space Ecosystem [copernicus.eu](https://browser.dataspace.copernicus.eu/?zoom=13&lat=-32.3448&lng=150.88108&themeId=DEFAULT-THEME&visualizationUrl=U2FsdGVkX1%2FkpjaEPiYu4LJC6J1zLoGCfHH7g7n2ThZrW7dvaTxLmhXdKtxjiUsehANL8823oPY%2BCiOnyMqoDm7Y90FbScDThV2yKh5H2YJ6gp7S%2FX8%2F60b92wus%2B9V7&datasetId=S2_L2A_CDAS&fromTime=2020-09-16T00%3A00%3A00.000Z&toTime=2020-09-16T23%3A59%3A59.999Z&layerId=1_TRUE_COLOR&demSource3D=%22MAPZEN%22&cloudCoverage=10&dateMode=SINGLE&panel=layers).
* **Basemap:** OpenStreetMap (OSM).
* **Coordinate Reference System (CRS):** WGS 84 / UTM Zone 56S (`EPSG:32756`).

### 3. Methodology & GIS Workflow

#### 3.1. Preprocessing & Area of Interest (AOI) Extraction
Delineated the boundary of the analysis area across the mining complex along with its surrounding buffer zone (`AOI_Study_Boundary`), and clipped the spectral bands (**Band 4 Red** and **Band 8 NIR**) for the years 2020 and 2026.

#### 3.2. Vegetation Index Calculation (NDVI)
Computed the Normalized Difference Vegetation Index (NDVI) values for 2020 and 2026 using the Raster Calculator in QGIS:

$$
\text{NDVI} = \frac{\text{Band 8 (NIR)} - \text{Band 4 (Red)}}{\text{Band 8 (NIR)} + \text{Band 4 (Red)}}
$$

#### 3.3. Change Detection & Reclassification
Performed raster subtraction (`NDVI 2026 - NDVI 2020`) to map shifts in vegetation density, then reclassified the output into three operational zones (*Reclassify by Table*) to quantitatively calculate area statistics.

### 4. Quantitative Results & Key Conclusions

| NDVI Change Classification (2020–2026) | Area (Hectares) | Percentage (%) | Operational Interpretation |
| :--- | :---: | :---: | :--- |
| **Land Clearing / Vegetation Loss** | 3,366.87 Ha | 36.12% | Active open-pit expansion and topsoil stripping |
| **No Significant Change / Stable** | 4,850.41 Ha | 52.03% | Natural buffer zones and existing mine infrastructure |
| **Reclamation / Vegetation Gain** | 1,104.49 Ha | 11.85% | Successful revegetation on overburden waste dumps |
| **Total Study Area (AOI)** | **9,321.78 Ha** | **100%** | **Entire analyzed footprint of the mining complex** |

### Key Findings
Multi-temporal spectral analysis demonstrates measurable vegetation recovery covering **1,104.49 Ha (11.85%)**, concentrated along rehabilitated overburden waste dumps in the eastern sector (*Maxwell Mine*), indicating active progressive rehabilitation alongside ongoing mining operations.

---

## Versi Bahasa Indonesia

<details>
<summary><b>Klik di sini untuk membuka dokumentasi lengkap dalam Bahasa Indonesia</b></summary>
<br>

### 1. Ringkasan Proyek
Proyek analisis spasial ini dibuat untuk mengetahui perubahan tutupan lahan multi-waktu—khususnya perbandingan antara perluasan area bukaan tambang aktif dengan keberhasilan pemulihan vegetasi pascatambang. Berlokasi di kompleks pertambangan batu bara, luas area yang dianalisis yaitu **9.321,78 Hektar** yang berada di wilayah Hunter Valley, New South Wales, Australia. Periode pengamatan ini berada pada rentang 6 tahun (September 2020 hingga September 2026).

### 2. Sumber Data & Sistem Koordinat
* **Citra Satelit:** Sentinel-2 Level-2A (*Surface Reflectance*, resolusi spasial 10 meter) yang diakuisisi pada tanggal **16 September 2020** dan **25 September 2026** (tutupan awan <10%) melalui Copernicus Data Space Ecosystem.
* **Peta Dasar:** OpenStreetMap (OSM).
* **Sistem Referensi Koordinat (CRS):** WGS 84 / UTM Zone 56S (`EPSG:32756`).

### 3. Metodologi & Alur Kerja GIS

#### 3.1. Pra-pemrosesan & Ekstraksi Area Studi (AOI)
Membuat garis batas area yang akan menjadi area analisis di kompleks pertambangan beserta zona penyangga yang ada di sekitarnya (`AOI_Study_Boundary`) serta memotong pita spektral (*Clip*) pada **Band 4 (Red)** dan **Band 8 (NIR)** di tahun 2020 dan 2026.

#### 3.2. Perhitungan Indeks Vegetasi (NDVI)
Menghitung nilai *Normalized Difference Vegetation Index* (NDVI) di tahun 2020 dan 2026 menggunakan *Raster Calculator* di QGIS:

$$
\text{NDVI} = \frac{\text{Band 8 (NIR)} - \text{Band 4 (Red)}}{\text{Band 8 (NIR)} + \text{Band 4 (Red)}}
$$

#### 3.3. Deteksi Perubahan & Reklasifikasi
Melakukan pengurangan nilai raster (`NDVI 2026 - NDVI 2020`) untuk memetakan pergeseran kerapatan vegetasi, lalu mengklasifikasikannya ke dalam tiga zona operasional (*Reclassify by Table*) untuk menghitung nilai statistik luas area secara kuantitatif.

### 4. Hasil Kuantitatif & Kesimpulan Utama

| Klasifikasi Perubahan NDVI (2020–2026) | Luas Area (Hektar) | Persentase (%) | Interpretasi Operasional |
| :--- | :---: | :---: | :--- |
| **Bukaan Lahan / Penurunan Vegetasi** | 3.366,87 Ha | 36,12% | Perluasan lubang galian (*pit*) aktif dan pengupasan tanah pucuk |
| **Tidak Ada Perubahan Signifikan / Stabil** | 4.850,41 Ha | 52,03% | Zona penyangga alami dan infrastruktur tambang yang sudah ada |
| **Reklamasi / Peningkatan Vegetasi** | 1.104,49 Ha | 11,85% | Keberhasilan penghijauan ulang pada area timbunan (*waste dump*) |
| **Total Area Studi (AOI)** | **9.321,78 Ha** | **100%** | **Keseluruhan cakupan area studi kompleks tambang** |

### Temuan Utama
Analisis spektral multi-waktu membuktikan adanya pemulihan vegetasi terukur seluas **1.104,49 Ha (11,85%)** yang terkonsentrasi pada area timbunan tanah penutup yang telah direhabilitasi di sektor timur (*Maxwell Mine*), menunjukkan berjalannya program reklamasi progresif secara berdampingan dengan aktivitas penambangan.

</details>

---
**Compiled by:** Dik Tri Martini | *Mine Geologist*

> **Note:** *This project was created as a practice exercise and as a learning portfolio for spatial analysis using QGIS.*
