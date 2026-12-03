# 🍞 Ekspedisi Sepotong Roti — Game Pembelajaran Biologi Kelas XI

Media pembelajaran interaktif berbasis web (*Single-File HTML5*) untuk mata pelajaran **Biologi SMA Kelas XI (Fase F)** pada materi **Sistem Pencernaan Manusia**. 

Dalam game ini, siswa berperan sebagai molekul makanan yang melakukan petualangan melintasi saluran pencernaan manusia—mulai dari rongga mulut hingga usus besar—sambil menyelesaikan simulasi mekanik-kimiawi, teka-teki enzim, eksplorasi penyerapan nutrisi, serta studi kasus diagnosis gangguan sistem pencernaan.

---

## 🎯 Capaian & Tujuan Pembelajaran
Setelah memainkan game ini selama ± 5 menit, siswa diharapkan mampu:
1. **Menjelaskan fungsi organ pencernaan** manusia secara mekanik maupun kimiawi (enzimatis).
2. **Menganalisis peran enzim dan sekret pencernaan** pada setiap organ (Mulut, Lambung, Usus Halus, dan Usus Besar).
3. **Mengidentifikasi dan mendiagnosis gangguan/kelainan** pada sistem pencernaan berdasarkan gejala klinis dan lokasi organnya.

---

## 🎮 Fitur & Alur Permainan
* **Pemilihan Karakter Makanan:** Siswa dapat memilih peran sebagai *Roti Gandum* (Karbohidrat), *Burger Daging* (Protein & Lemak), atau *Apel & Sayur* (Serat & Vitamin).
* **Zona 1 — Rongga Mulut (*Cavum Oris*):** Simulasi mengunyah interaktif dengan animasi rahang SVG untuk membentuk *bolus*, diikuti pemilihan enzim *ptialin (amilase saliva)*.
* **Zona 2 — Lambung (*Ventrikulus*):** Puzzle pencocokan dua kolom antara komponen getah lambung (*HCl, Pepsin, Renin*) dengan fungsi biologisnya.
* **Zona 3 — Usus Halus (*Intestinum Tenue*):** Eksplorasi tiga segmen usus halus (*Duodenum, Jejunum, Ileum*) mengenai peran empedu, enzim dinding usus, dan penyerapan sari makanan oleh vili & pembuluh kil.
* **Zona 4 — Usus Besar & Klinik Diagnosis:** Peta anatomi SVG interaktif yang dapat diklik untuk mendiagnosis 3 studi kasus gangguan pencernaan (*Gastritis, Apendisitis, dan Diare*).
* **Umpan Balik Biologis & Rapor Akhir:** Setiap aksi memberikan umpan balik ilmiah secara langsung, dilengkapi *timer* 5 menit, skor poin, efek suara sintetis (*Web Audio API*), dan rapor evaluasi akhir.

---

## 🚀 Cara Deploy ke GitHub Pages
Game ini dibangun dalam satu file mandiri (`index.html`) sehingga tidak memerlukan proses *build* atau server backend.

1. Buat repositori baru di [GitHub](https://github.com) (misalnya: `ekspedisi-sepotong-roti`).
2. Unggah (*upload*) file **`index.html`** dan **`README.md`** ke cabang utama (`main`).
3. Buka tab **Settings** pada repositori Anda, lalu pilih menu **Pages** di bilah sisi kiri.
4. Pada bagian **Build and deployment > Source**, pilih **Deploy from a branch**.
5. Pilih cabang **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
6. Tunggu 1–2 menit hingga tautan situs Anda aktif (contoh: `https://username.github.io/ekspedisi-sepotong-roti/`) dan siap dibagikan kepada siswa!

---

## 🛠️ Teknologi yang Digunakan
* **HTML5 & Inline SVG** — Struktur halaman dan ilustrasi anatomi organ interaktif.
* **Tailwind CSS (CDN)** — Tata letak responsif untuk perangkat laptop, tablet, maupun ponsel siswa.
* **Vanilla JavaScript & Web Audio API** — Logika permainan, *timer*, validasi jawaban, dan efek suara tanpa file audio eksternal.