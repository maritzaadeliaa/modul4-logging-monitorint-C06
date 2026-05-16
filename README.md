## SOAL 1

Jalankan Docker Compose
```
bashdocker compose up -d
```

Cek status container:
```
bashdocker compose ps
```

### Cek Target Prometheus Berstatus UP

Buka browser → http://localhost:9090
Klik menu Status → Targets
Pastikan target gurren-lagann-core berstatus UP ✅

![Ilustrasi target UP di Prometheus]

Kalau masih UNKNOWN atau DOWN, tunggu 10–15 detik lalu refresh. Prometheus butuh waktu beberapa detik setelah pertama jalan.

Login ke Grafana

Buka browser → http://localhost:3000
Masukkan credentials:

Username: simon
Password: gigadrillbreaker


Klik Log in

### Tambahkan Prometheus sebagai Data Source
Sesuai modul, Grafana perlu dihubungkan ke Prometheus dulu sebelum bisa membuat dashboard.

Di sidebar kiri, klik ikon Connections → Data Sources
Klik Add new data source
Pilih Prometheus
Pada kolom Prometheus server URL, isi:

   http://prometheus:9090

Gunakan nama container prometheus, bukan localhost, karena Grafana dan Prometheus berada di Docker network yang sama (dai-gurren-network)


Scroll ke bawah → klik Save & test
Harus muncul notifikasi ✅ "Successfully queried the Prometheus API"

### Buat Dashboard "Gurren Lagann Vitals"
8a. Buat Dashboard Baru

Di sidebar kiri, klik ikon Dashboards
Klik New → New dashboard
Klik ikon ⚙️ Dashboard settings (pojok kanan atas)
Ubah Name menjadi: Gurren Lagann Vitals
Klik Save

8b. Panel 1 — Spiral Power Output (CPU Usage)

Klik Add visualization
Pilih data source Prometheus
Di bagian bawah, pastikan mode Code aktif (bukan Builder) — klik tombol Code di pojok kanan query editor
Masukkan query PromQL berikut:

promql100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)

Penjelasan query: Metrik node_cpu_seconds_total{mode="idle"} adalah waktu CPU dalam keadaan idle. Kita hitung rate-nya lalu kurangi dari 100 untuk mendapatkan persentase CPU yang digunakan.


Klik Run queries untuk memastikan data muncul
Di panel kanan, ubah Title menjadi: Spiral Power Output (CPU Usage %)
Pastikan tipe visualisasi Time series sudah dipilih
Klik Apply (pojok kanan atas)

8c. Panel 2 — Core Structural Integrity (Memory Usage)

Klik Add visualization lagi
Pilih data source Prometheus
Aktifkan mode Code, lalu masukkan query:

promql(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

Penjelasan query: node_memory_MemAvailable_bytes adalah memori yang masih tersedia. Dibagi total memori (MemTotal) lalu dikurangi dari 1 untuk mendapat persentase memori yang terpakai.


Klik Run queries
Ubah Title menjadi: Core Structural Integrity (Memory Usage %)
Tipe visualisasi: Time series
Klik Apply

8d. Simpan Dashboard

Klik ikon 💾 Save dashboard (pojok kanan atas)
Klik Save

Dashboard kamu sekarang punya 2 panel aktif yang menampilkan data real-time dari sistem! 🎉

### Simulasi Serangan (Restart Sistem)
Ini untuk membuktikan data tidak hilang setelah sistem di-restart (poin 7 & 8 soal):
bash# Matikan semua container
docker compose down

# Nyalakan kembali
docker compose up -d

Setelah semua container kembali Up, buka lagi:

http://localhost:3000 → Login dengan simon / gigadrillbreaker
Buka dashboard "Gurren Lagann Vitals"
✅ Dashboard masih ada → karena volume grafana_data menyimpan konfigurasi
✅ Data historis masih tampil → karena volume prometheus_data menyimpan time-series data


