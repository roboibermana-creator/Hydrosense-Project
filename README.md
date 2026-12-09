# HydroSense

Sistem monitoring dan kontrol kolam berbasis ESP32-S3 (komunikasi GSM SIM7600) dengan dashboard web dan backend Supabase.

## Struktur folder

| Folder / file | Isi |
|---|---|
| `src/`, `include/` | Firmware ESP32-S3 (PlatformIO, framework Arduino) |
| `platformio.ini` | Konfigurasi build; env `esp32-s3-devkitc-1` (USB) dan `ota` (WiFi) |
| `dashboardmonitoringhydrosense/` | Dashboard web statis (HTML/CSS/JS modul, Supabase via CDN). Dashboard utama proyek ini |
| `supabase/migrations/` | Skema database, urutan `0001` sampai `0019` |
| `docs/` | Wiring, register sensor TSS, rain gauge, flowchart dan state machine |
| `tools/` | Skrip diagnosa sensor TSS lewat USB-RS485 (Python, tanpa ESP32) |
| `test/` | Backtest pipeline (Python) |

## Build firmware

```
pio run                      # build
pio run -t upload            # upload via USB
pio run -e ota -t upload     # upload via WiFi (password = OTA_PASSWORD di include/Config.h)
```

## Konfigurasi

- `include/Config.h`: ID perangkat, pin, URL dan kunci publishable Supabase, APN GSM.
- `include/Secrets.h`: password WiFi dan OTA. Tidak ikut git; salin dari `include/Secrets.example.h` dan isi sendiri.
- `.env.example`: daftar variabel lingkungan. Salin ke `.env` dan isi sendiri. Jangan commit `.env`.

## Dokumentasi

Lihat folder `docs/`: `WIRING.md`, `REGISTER_TSS.md`, `RAINGAUGE.md`, serta `state_machine.workflow.json` yang menjadi acuan lane pada `src/Mode*.cpp`.

## Batasan yang diketahui

- `src/Hardware.cpp`: flag "stop" dari kolom terpisah di `device_commands` belum diimplementasikan (ada TODO).

## Jadwal siklus otomatis

- Siklus dimulai tepat di jam mulai + k x jeda (diatur dari dashboard).
- Valve buang dibuka **5 menit sebelum** siklus baru dimulai (`VALVE_BUKA_SEBELUM_MS` di `include/Config.h`). Valve ditutup lagi saat batas waktu valve habis (float switch LOW tidak memengaruhi) atau slot siklus tiba, lalu pompa mengisi chamber tepat di jadwal.
- Sampel siklus sebelumnya dibiarkan di chamber sampai valve dibuka, supaya probe pH/TSS tetap terendam.

## Kredit

Dibuat oleh **roboibermana-creator**.
