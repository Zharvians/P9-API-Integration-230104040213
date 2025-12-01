# ☁️ P9 - API Integration – 230104040213
# Integrasi OpenWeatherMap + REST Countries API

###############################################################
# 👨‍🏫 Dosen Pembimbing
# GitHub: https://github.com/muhayat-lab
###############################################################

###############################################################
# 👨‍💻 Developer
# Nama  : Muhammad Ade Ramadhani
# NPM   : 230104040213
# Kelas : TI23A
# GitHub: https://github.com/Zharvians
###############################################################

###############################################################
# 🧠 Deskripsi Proyek
# API ini mengintegrasikan dua layanan eksternal:
# - REST Countries API
# - OpenWeatherMap API
#
# Fitur:
# - Caching (mempercepat request berulang)
# - Error handler profesional
# - Struktur modular (routes, controllers, services)
# - HTTP client custom
# - Dokumentasi OpenAPI
###############################################################

###############################################################
# 🚀 Cara Menjalankan Proyek
###############################################################
git clone https://github.com/Zharvians/P9-API-Integration-230104040213.git
cd P9-API-Integration-230104040213
npm install

# Buat file .env
cat <<EOF > .env
PORT=3000
OPENWEATHER_API_KEY=ISI_API_KEY_KAMU
EOF

# Jalankan server
npm run dev

# Akses:
# http://localhost:3000
###############################################################

###############################################################
# 🌐 Endpoint API
###############################################################
# Countries:
# GET /api/countries
# GET /api/countries/:name

# Weather (OpenWeatherMap):
# GET /api/weather/:city
# GET /api/weather/coord?lat=XX&lon=YY
###############################################################

###############################################################
# 📦 Contoh Response Weather
###############################################################
# {
#   "city": "Tokyo",
#   "temperature": 18.4,
#   "feels_like": 17.2,
#   "humidity": 62,
#   "condition": "Cloudy",
#   "wind_speed": 3.2
# }
###############################################################

###############################################################
# 📂 Struktur Folder
###############################################################
# P9-API-Integration-230104040213
# ├── server.js
# ├── package.json
# ├── .env
# ├── README.md
# ├── src
# │   ├── routes
# │   │   ├── countries.routes.js
# │   │   └── weather.routes.js
# │   ├── controllers
# │   │   ├── countries.controller.js
# │   │   └── weather.controller.js
# │   ├── services
# │   │   ├── countries.service.js
# │   │   └── weather.service.js
# │   ├── middleware
# │   │   ├── error.middleware.js
# │   │   └── notfound.middleware.js
# │   ├── utils
# │   │   ├── cache.js
# │   │   └── httpClient.js
# │   └── docs
# │       └── openapi.js
###############################################################

###############################################################
# 🧪 Contoh CURL Request
###############################################################

# Cuaca Kota:
curl http://localhost:3000/api/weather/Tokyo

# Cuaca Koordinat:
curl "http://localhost:3000/api/weather/coord?lat=35.6895&lon=139.6917"

# Cari Negara:
curl http://localhost:3000/api/countries/japan
###############################################################

###############################################################
# 🔥 Error Handler (server)
###############################################################
# module.exports = (err, req, res, next) => {
#   res.status(err.status || 500).json({
#     status: "error",
#     message: err.message || "Internal Server Error"
#   });
# };
###############################################################

###############################################################
# 📘 Dokumentasi OpenAPI
###############################################################
# Endpoint:
# GET /api/docs
###############################################################

###############################################################
# 🛡 Middleware Summary
###############################################################
# ✔ Caching (cache.js)
# ✔ Global Error Handler
# ✔ Not Found Middleware
# ✔ Modular Routes / Controllers / Services
###############################################################

###############################################################
# 📜 Lisensi
###############################################################
# Lisensi ini dibuat untuk keperluan akademik pada mata kuliah
# Web Service Engineering — Praktikum 9 (API Integration).
#
# Dilarang menjual atau mendistribusikan ulang tanpa izin.
# © 2025 — 230104040213. Semua hak dilindungi.
###############################################################
