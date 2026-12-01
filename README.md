# Clinic Management System (OOP)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![GUI: Tkinter](https://img.shields.io/badge/GUI-Tkinter-2C3E50)](#features)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A desktop clinic administration app built with Python and Tkinter to apply object-oriented design patterns across patient registration, doctor scheduling, queue tracking, medication inventory, and prescription billing.

## OOP Architecture

The domain and persistence layers (`models.py` and `database.py`) separate business models from the Tkinter UI (`gui.py`):

| Concept | Implementation | Purpose |
| :--- | :--- | :--- |
| Abstract base class | `Pegawai(ABC)` in `models.py` | Enforces `hitung_biaya()` and `peran` across staff subclasses (`Dokter`, `Perawat`, `Admin`) |
| Inheritance and polymorphism | `DokterUmum` & `DokterSpesialis` | `DokterUmum` uses a flat rate (Rp 75,000); `DokterSpesialis` multiplies base rate (Rp 150,000) by `kelipatan` (default `2.5`) |
| Factory pattern | `DokterFactory.buat()` | Creates `DokterUmum` or `DokterSpesialis` instances from a type key |
| Singleton pattern | `DatabaseKlinik` in `database.py` | Guarantees one in-memory store persisted to `data_klinik.pkl` via `pickle` |
| Value records | `namedtuple` (`Alamat`, `JadwalPraktek`) | Groups structured address and clinic shift fields |

## Features

- Dashboard summarizing total patients, active doctors, waiting queue count, daily revenue, current queue table, and polymorphic consultation fee comparison.
- Patient management (`Pasien`) with date-picker input (`tkcalendar`), search/edit, delete, and bulk clear.
- Doctor management (`Dokter`) supporting general practitioners and specialists with custom rate multipliers and schedules.
- Queue management (`Antrian`) tracking status transitions (`menunggu`, `dalam perawatan`, `selesai`) with auto-incrementing queue numbers.
- Medication inventory (`Obat`) tracking unit, price, and stock levels.
- Prescription builder (`Resep`) that auto-populates patient and doctor from an active queue entry, manages a multi-item medication cart, and calculates consultation plus medication totals.

## Project Structure

```text
.
├── main.py            # Entry point, Windows DPI awareness, and Singleton database bootstrap
├── models.py          # Domain classes (Pegawai, Dokter, Pasien, Obat, Resep, Antrian, DokterFactory)
├── database.py        # Singleton DatabaseKlinik with pickle load/save operations
├── gui.py             # Tkinter desktop interface (KlinikApp)
├── data_klinik.pkl    # Sample persisted clinic records loaded on startup
├── Lambang UGM.png    # Institution emblem displayed in the sidebar and info tab
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Running Locally

1. Clone the repository and install the calendar widget dependency:
   ```bash
   git clone https://github.com/aVan1ty/PBO-Sistem-Manajemen-Klinik.git
   cd PBO-Sistem-Manajemen-Klinik
   pip install -r requirements.txt
   ```
2. Run the application:
   ```bash
   python main.py
   ```

`main.py` loads `data_klinik.pkl` on startup and saves changes automatically when records are modified or the window closes.

## License

Licensed under the [MIT License](LICENSE).
