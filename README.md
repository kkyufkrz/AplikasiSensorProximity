# 📱 AplikasiSensorProximity

Aplikasi Android sederhana yang memanfaatkan **sensor proximity** pada perangkat untuk mendeteksi jarak objek di sekitar perangkat.  
Selain aplikasi Android, proyek ini juga dilengkapi dengan **dashboard berbasis web** untuk visualisasi sederhana.

---

## ✨ Fitur Utama
- 📡 Membaca data sensor proximity secara real-time
- 🔔 Menampilkan notifikasi/peringatan jika objek terdeteksi dekat
- 📊 Dashboard web sederhana (`index.html`, `dashboard.html`) untuk monitoring
- 🗄️ Penyimpanan data lokal menggunakan SQLite (opsional jika dihubungkan)

---

## 🛠️ Teknologi yang Digunakan
- **Android (Java/Kotlin)**
- **Sensor Proximity API**
- **Gradle** (build system)
- **HTML, CSS, JavaScript** 
---

## 📂 Struktur Proyek
```bash
AplikasiSensorProximity/
├── app/               
├── gradle/             
├── .idea/             
├── dashboard.html       
├── index.html         
├── .gitignore
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle
