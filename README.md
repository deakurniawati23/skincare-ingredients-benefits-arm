# skincare-ingredients-benefits-arm
# Association Rule Mining of Active Ingredient Combinations and Benefit Claims in Skincare Products: A Comparative Study of Apriori and FP-Growth
# Association Rule Mining pada Kombinasi Bahan Aktif Skincare dan Label Manfaat

Universitas Negeri Surabaya
## Deskripsi
Penelitian ini bertujuan untuk mengidentifikasi pola hubungan antara kombinasi bahan aktif dalam produk skincare dengan label manfaat yang tercantum pada produk menggunakan metode Association Rule Mining.

Metode yang digunakan adalah **Apriori** dan **FP-Growth**. Kedua algoritma dibandingkan berdasarkan hasil aturan asosiasi dan efisiensi komputasi.

## Authors

1. Dea Kurnia Wati
2. Kartika Chandra Dewi2

Program Studi Sains Data  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Surabaya

## Dataset
Dataset yang digunakan adalah SkinSort yang diperoleh dari Kaggle.

Tahapan pengolahan dataset:
- Data awal: 19.050 produk.
- Setelah pemfilteran kategori skincare: 12.043 produk.
- Setelah pembersihan data: 11.419 produk.
- Transaksi akhir yang digunakan: 4.372 produk.

Transaksi akhir merupakan produk yang memiliki minimal dua bahan aktif terpilih dan minimal satu label manfaat.

**Bahan aktif yang dianalisis:**
1. Hyaluronic Acid
2. Niacinamide
3. Retinoid
4. Vitamin C
5. Ceramide
6. Glycolic Acid
7. Lactic Acid
8. Salicylic Acid
9. Kojic Acid

## Metode Penelitian
Tahapan penelitian meliputi:
1. Pengumpulan dataset SkinSort.
2. Exploratory Data Analysis (EDA).
3. Pembersihan dan preprocessing data.
4. Ekstraksi bahan aktif dan label manfaat.
5. Pembentukan transaksi.
6. Penerapan algoritma Apriori dan FP-Growth.
7. Pembentukan aturan asosiasi.
8. Evaluasi dan perbandingan hasil kedua algoritma.

## Parameter
| Parameter | Nilai |
|---|---:|
| Minimum Support | 5% |
| Minimum Confidence | 50% |
| Minimum Lift | 1,1 |
| Maksimum Panjang Itemset | 4 |
| Panjang Antecedent | 2–3 bahan aktif |
| Panjang Consequent | 1 label manfaat |

## Hasil
Berdasarkan proses Association Rule Mining, diperoleh:
- 2.395 frequent itemsets.
- 97 kandidat aturan asosiasi.
- 16 aturan asosiasi akhir setelah penghapusan aturan redundan.
- Aturan asosiasi mencakup 8 label manfaat.
- Rata-rata confidence sebesar 0,8646.
- Rata-rata lift sebesar 1,4263.

Dengan parameter yang sama, algoritma Apriori dan FP-Growth menghasilkan frequent itemsets dan aturan asosiasi yang identik.

## Teknologi
Penelitian ini menggunakan:
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Mlxtend
- SciPy
- Statsmodels
- Jupyter Notebook

