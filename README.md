# 🥤 Nutri-Score Classification & Nutritional Analysis (Indonesia Dataset)

## 📌 Deskripsi Proyek
Proyek ini bertujuan untuk **menghitung Nutri-Score (A–E)** dari berbagai produk minuman di Indonesia berdasarkan kandungan nutrisi per 100 ml.  
Selain klasifikasi grade, proyek ini juga mencakup **analisis nutrisi**, **visualisasi data**, dan **rekomendasi konsumsi** berdasarkan standar internasional Nutri-Score.

Metode perhitungan Nutri-Score mengacu pada dokumentasi resmi:  
https://en.wikipedia.org/wiki/Nutri-Score

---

## 📦 Tujuan Proyek
- Melakukan **pengolahan data nutrisi minuman**
- Menghitung **poin negatif** (energi, gula, lemak jenuh, garam)
- Menghitung **poin positif** (buah/sayur %, serat, protein)
- Menentukan **grade Nutri-Score**
- Memberikan **rekomendasi konsumsi / hari**
- Membuat **analisis statistik** dan **visualisasi distribusi grade**

---

## 📊 Contoh Hasil Klasifikasi

| Produk | Grade | Penjelasan Singkat |
|--------|-------|---------------------|
| ABC Kopi Susu | E | Tinggi gula + energi |
| BearBrand | C | Protein tinggi, gula menengah |
| Benecol Lychee | D | Gula tinggi |
| Cimory Bebas Laktosa | B | Lemak & gula rendah |
| Cimory Coklat Cashew | E | Gula sangat tinggi |

> Semua perhitungan menggunakan formula Nutri-Score asli.

---

# 🧮 Metodologi Perhitungan
<img width="896" height="818" alt="image" src="https://github.com/user-attachments/assets/e0d6e39c-51ed-4afc-8bcc-e13b9de46af9" />

## **1. Poin Negatif (A–D)**
Diambil dari:
- Energi (kJ)
- Gula
- Lemak jenuh
- Garam  

Masing-masing diberi skor 0–10 sesuai tabel Nutri-Score.

## **2. Poin Positif (E–G)**
Diambil dari:
- Persentase buah & sayur
- Serat
- Protein  

Total skor positif = E + F + G

## **3. Rumus Utama**
Total Skor = (Poin Negatif) – (Poin Positif)

## **4. Penentuan Grade**
| Total | Grade |
|-------|--------|
| -15 s/d -1 | A |
| 0 – 2 | B |
| 3 – 10 | C |
| 11 – 18 | D |
| ≥ 19 | E |

---

# 📂 Struktur Projek

📁 nutriscore-project

│

├── nutrisi.csv 

├── nutriscore_calculation.ipynb

├── analysis_plots/

│   ├── distribusi_grade.png

│   └── korelasi_nutrisi.png

│

└── README.md 


---

# 🔬 Analisis Data

## **1. Distribusi Grade**
Analisis jumlah minuman yang masuk kategori A–E.

## **2. Analisis Nutrisi**
- Minuman grade D/E memiliki kandungan gula & energi tinggi.
- Grade A/B cenderung rendah gula serta lebih tinggi protein.

## **3. Rekomendasi Konsumsi / Hari**
- **Grade E → max 1 gelas/hari**
- **Grade D → max 2 gelas/hari**
- **Grade C → 3–4 gelas/hari**
- **Grade B → sampai 5 gelas/hari**

---

# 📈 Visualisasi yang Disertakan
- Distribusi grade Nutri-Score
  <img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/98b7c335-c560-427d-a49d-3e2591f4200d" />

- kandungan gula per grade
  <img width="841" height="547" alt="image" src="https://github.com/user-attachments/assets/dd6c04a1-6b2d-4dc8-953e-7d9f1762d441" />

- Energi vs total skor
- Heatmap korelasi nutrisi  

> Semua grafik tersedia dalam folder `analysis_plots/`.

---

# 🧪 Cara Menjalankan Projek

## **1. Clone Repository**
```bash
git clone https://github.com/username/nutriscore-project.git
cd nutriscore-project
```
## ** 2. Install Dependencies
```bash
pip install -r requirements.txt
```
## ** 3. Menjalankan Notebook
```bash
jupyter notebook nutriscore_calculation.ipynb
```
