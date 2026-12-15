# Pemodelan dan Simulasi Dinamik Vertical Gas-Liquid Separator

Repositori ini berisi kode simulasi numerik dan laporan teknis untuk tugas studi kasus terbuka **Fisika Terapan (Departemen Teknik Instrumentasi, ITS)**. Model ini mensimulasikan dinamika parameter terpusat (*lumped-parameter*) pada *vertical gas-liquid separator*, mencakup neraca massa cairan dan gas, aliran orifice kompresibel (subkritik dan *choked*), kecepatan jatuh terminal tetesan cairan berbasis korelasi Schiller–Naumann, serta pemodelan *Differential Pressure* (DP) *level transmitter* 4–20 mA.

---

## Struktur Direktori

```text
vertical-gas-liquid-separator/
├── README.md                                        # Dokumentasi dan panduan menjalankan simulasi
├── requirements.txt                                 # Daftar dependensi Python
├── .gitignore                                       # Pengecualian file sementara Python & LaTeX
├── src/
│   └── vertical_gas_liquid_separator_model.py       # Skrip utama simulasi (integrator RK4 & plotting)
├── results/
│   ├── separator_simulation_results.csv             # Data keluaran deret waktu simulasi
│   └── figures/                                     # Kumpulan 7 grafik hasil simulasi
└── report/
    └── pemodelan_dan_simulasi_vertical_gas_liquid_separator.tex  # Naskah laporan LaTeX
```

---

## Prasyarat & Instalasi

Pastikan **Python 3.9+** sudah terpasang di sistem Anda.

1. **Kloning repositori ini:**
   ```bash
   git clone https://github.com/<username-anda>/vertical-gas-liquid-separator.git
   cd vertical-gas-liquid-separator
   ```

2. **(Opsional) Buat dan aktifkan *virtual environment*:**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux / macOS:
   source .venv/bin/activate
   ```

3. **Pasang pustaka yang dibutuhkan:**
   ```bash
   pip install -r requirements.txt
   ```

---

## Cara Menjalankan Simulasi

Jalankan skrip utama dari direktori akar repositori:

```bash
python src/vertical_gas_liquid_separator_model.py
```

### Keluaran yang Dihasilkan
Saat dijalankan dengan parameter bawaan ($t_{\text{end}} = 1800\text{ s}$, $\Delta t = 0{,}2\text{ s}$), program akan menghasilkan:
1. **Ringkasan Statistik di Terminal:** Menampilkan level cairan awal/akhir/min/maks, tekanan ruang gas, efisiensi pemisahan rata-rata/minimum, kecepatan superfisial gas maksimum, serta nilai residual RMS neraca massa cairan sebagai verifikasi numerik.
2. **Berkas Data CSV (`separator_simulation_results.csv`):** Menyimpan 17 variabel deret waktu (level aktual, massa & tekanan gas, laju aliran masuk/keluar, *carryover*, kecepatan superfisial gas, efisiensi pemisahan, serta pembacaan DP transmitter dan arus 4–20 mA).
3. **Tujuh Grafik Visualisasi:**
   - *Grafik 1:* Dinamika level cairan aktual terhadap waktu.
   - *Grafik 2:* Dinamika tekanan absolut ruang gas.
   - *Grafik 3:* Kecepatan superfisial gas dan estimasi efisiensi penangkapan tetesan.
   - *Grafik 4:* Neraca aliran cairan masuk, keluar, dan estimasi *carryover*.
   - *Grafik 5:* Distribusi kecepatan terminal tetesan terhadap diameter ($10\text{--}500\text{ }\mu\text{m}$).
   - *Grafik 6:* Perbandingan level aktual model vs. level terukur DP transmitter.
   - *Grafik 7:* Sinyal keluaran arus 4–20 mA pada DP level transmitter.

---

## Parameter Utama Model

Parameter geometri, fluida, dan kondisi operasi dapat diubah langsung pada bagian konstanta di awal berkas `src/vertical_gas_liquid_separator_model.py`:

| Parameter | Variabel di Kode | Nilai Bawaan | Satuan |
| :--- | :--- | :---: | :--- |
| Diameter bejana | `D_VESSEL` | `1.20` | $\text{m}$ |
| Tinggi bejana | `H_VESSEL` | `4.00` | $\text{m}$ |
| Densitas cairan | `RHO_L` | `998.0` | $\text{kg/m}^3$ |
| Massa molar gas | `MW_GAS` | `0.01604` | $\text{kg/mol}$ |
| Tekanan gas awal | `P_GAS_INITIAL` | `5.00e5` | $\text{Pa}$ |
| Diameter orifice cairan | `D_LIQUID_OUTLET` | `0.025` | $\text{m}$ |
| Diameter orifice gas | `D_GAS_OUTLET` | `0.0080` | $\text{m}$ |
| Laju massa gas masuk | `M_DOT_GAS_IN_BASE` | `0.0385` | $\text{kg/s}$ |
| Laju volumetrik cairan masuk | `Q_LIQUID_IN_BASE` | `0.0018` | $\text{m}^3\text{/s}$ |

---

## Batasan Model

Model ini menggunakan pendekatan **parameter terpusat (*lumped-parameter*)** dan penyaringan pemisahan gravitasi sederhana ($v_t > u_g$). Simulasi ini bukan pemodelan *Computational Fluid Dynamics* (CFD) dan tidak memperhitungkan geometri *internals* secara rinci, *foaming*, *slugging*, maupun efek turbulensi lokal.