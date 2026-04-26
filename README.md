# 🏎️ F1 Race Strategy Simulator

> **UAS — Pemodelan & Simulasi**  
> Simulasi strategi balapan Formula 1 menggunakan Discrete-Event Simulation model.

## 🌐 Live Demo
Buka `index.html` langsung di browser — **tidak perlu server, tidak perlu install apapun!**

Atau deploy ke GitHub Pages:
1. Push repo ke GitHub
2. Masuk ke Settings → Pages → Source: `main branch / root`
3. Website langsung online di `https://username.github.io/repo-name`

---

## 📋 Tentang Project

### Real-World Problem
Tim Formula 1 harus memutuskan *kapan pit stop* dan *ban apa yang dipakai*. Keputusan yang salah bisa mengubah kemenangan menjadi kekalahan meski mobil paling cepat. Dengan 20+ driver, safety car, dan degradasi ban — ruang keputusan sangat besar dan kompleks.

### Tujuan Pemodelan
Membangun simulasi yang dapat memprediksi total waktu balapan berdasarkan strategi pit stop yang dipilih, sehingga tim dapat membandingkan alternatif dan menemukan strategi optimal di bawah ketidakpastian (safety car, variasi ban).

### Tipe Model
- **Discrete-Event Simulation (DES)**: Event utama = pit stop, safety car, retirement driver
- **Hybrid**: Antara event, lap time berevolusi secara kontinu via fungsi degradasi ban
- **Monte Carlo**: Dijalankan N kali untuk menghasilkan distribusi statistik

---

## 📐 Model Matematika

```
// Lap time model
T(n) = T_base + T_fuel(n) + T_deg(n, compound) + T_noise

// Fuel effect (berkurang seiring lap)
T_fuel(n) = fuel_rate × (total_laps - n) / total_laps

// Tire degradation per compound
Soft:   T_deg = 0.07 × age²
Medium: T_deg = 0.04 × age²  
Hard:   T_deg = 0.02 × age²

// Pit stop event (Discrete Event)
if lap == pit_lap:
    T(n) += pit_loss_time
    tire_age = 0, compound = new_compound

// Safety car (stochastic event)
if random() < p_sc:
    T(n) += SC_delta ~ Uniform(15, 25)s
```

---

## 🗂️ Fitur Website

| Halaman | Fitur |
|---------|-------|
| **Simulate** | Konfigurasi race, bangun strategi pit, jalankan simulasi + Monte Carlo |
| **What-If Scenarios** | Bandingkan 3 strategi berbeda side-by-side |
| **Analysis** | Histogram distribusi MC, degradasi ban, pit window optimal, safety car sensitivity |
| **Model Info** | Dokumentasi framework pemodelan lengkap + checklist UAS |

---

## ✅ Checklist Kriteria Dosen

- [x] Jelaskan real-world problem
- [x] Tujuan pemodelan didefinisikan  
- [x] Scope & boundary model
- [x] Model type: Discrete-Event + Hybrid
- [x] What-if scenario (halaman dedicated)
- [x] Analisis statistik: mean, std deviation, 95% CI
- [x] Time response / dynamic output: lap time profile chart

---

## 🔗 Data Source

Website ini menggunakan **simulation engine berbasis parameter** yang dapat diintegrasikan dengan:
- [**FastF1**](https://github.com/theOehrly/Fast-F1) — Python library untuk data lap time, telemetri, dan strategi ban dari F1 official timing
- [**Jolpica-F1 API**](https://jolpi.ca/ergast/) — REST API untuk data historis F1 (menggantikan Ergast)

Untuk integrasi FastF1 penuh, diperlukan Python backend (Flask/FastAPI) yang di-call dari frontend via fetch API.

---

## 🛠️ Tech Stack

- **Pure HTML/CSS/JavaScript** — tidak ada framework, tidak ada build step
- **Chart.js** — visualisasi data (CDN)
- **Google Fonts** — Syne + DM Sans + DM Mono
- **GitHub Pages** — hosting gratis

---

## 👥 Tim

| Nama | NIM | Peran |
|------|-----|-------|
| ... | ... | ... |

> Mata Kuliah: Pemodelan & Simulasi  
> Dosen: ...  
> Semester Genap 2024/2025
