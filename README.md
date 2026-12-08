# Material Flask

Landing page e-commerce interaktif untuk produk botol insulasi **Material Flask** (*Built for altitude*), dibangun menggunakan **React 19**, **TypeScript**, **Vite**, **GSAP ScrollTrigger**, **Lenis**, dan **WebGL2**.

---

## Preview & Review Tampilan

### Hero & Konfigurasi Warna Cepat
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/f3c7ff2c-c79e-41e1-a6c3-72e0a0d5e42e" />

### Thermal Comparison Slider & Configurator
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/65743463-b68f-4aff-af70-01c63493c465" />

---

## Fitur Utama

1. **Asymmetric Split Hero + WebGL2 Alpine Contour Shader**
   - Latar belakang shader **WebGL2** prosedural (`src/webgl/heroCanvas.ts`) yang merender garis kontur topografi pegunungan serta efek cahaya reaktif terhadap gerakan kursor.
   - Efek *3D perspective tilt* interaktif pada foto botol dengan bayangan dinamis serta pilihan cepat *finish* (**Alpine Sage**, **Basalt Black**, **Glacier Silver**).

2. **Pinned 4-Angle Environmental Showcase**
   - Seksi *pinned* berbasis **GSAP ScrollTrigger** dengan transisi `clip-path` horizontal dan kontrol navigasi *dot* untuk 4 sudut visual (*Alpine Sage Matte*, *Made for the Outside*, *Machined Steel Collar*, *All-Day Carry*).

3. **Interactive Thermal Comparison Slider**
   - Slider perbandingan geser (*pointer drag* dan navigasi keyboard `ArrowLeft` / `ArrowRight`) yang membandingkan performa insulasi **24h Cold (4°C)** dan **12h Hot (85°C)** lengkap dengan tombol *segmented control*.

4. **Asymmetric Editorial Bento & 3D Wireframe Canvas**
   - Tata letak bento 3-tile yang menampilkan detail *Leakproof Chug Lid*, lapisan *Powder Coat*, serta kanvas wireframe 3D berputar (`src/webgl/specsCanvas.ts`) untuk spesifikasi **950 ml / 520 g / 18/8 Steel**.

5. **Interactive Finish & Capacity Configurator + Order Bag Drawer**
   - Konfigurator interaktif untuk memilih *finish* (**Alpine Sage**, **Basalt Black**, **Glacier Silver**) dan kapasitas (**750 ml** `$42`, **950 ml** `$48`, **1.2 L** `$54`) dengan skala visual botol yang menyesuaikan ukuran.
   - *Slide-over Bag Drawer* dengan kontrol tambah/kurang kuantitas, kalkulasi total otomatis, penutupan via tombol `Escape`, serta simulasi konfirmasi pesanan.

6. **Tema Light/Dark & Aksesibilitas**
   - Mendukung pergantian tema **Light** (*Cold Alpine Mineral*) dan **Dark** (*Alpine Basalt*) serta menghormati preferensi sistem `prefers-reduced-motion`.

---

## Tech Stack

- **Framework:** React `^19.0.1`, TypeScript `^7.0.2`
- **Build Tool:** Vite `^8.3.0` (`@vitejs/plugin-react`)
- **Animasi & Scroll:** GSAP `^3.12.7` (`ScrollTrigger`), Lenis `^1.1.20`
- **Grafis:** WebGL2 Fragment/Vertex Shader & HTML5 2D Canvas
- **Tipografi:** `DM Sans` & `DM Mono` (lokal di `/public/assets/fonts/`)

---

## Struktur Proyek

```text
├── index.html                  # Entry HTML & metadata halaman
├── package.json                # Dependensi dan skrip npm
├── vite.config.ts              # Konfigurasi server Vite (port 3000)
├── public/
│   ├── favicon.svg
│   └── assets/fonts/           # Font lokal DM Sans & DM Mono
└── src/
    ├── main.tsx                # Entry point React
    ├── App.tsx                 # Komponen utama, state configurator, GSAP & bag drawer
    ├── assets/images/          # Gambar preview / review aplikasi
    ├── styles/
    │   └── main.css            # Design tokens, tema light/dark, dan layout responsif
    └── webgl/
        ├── heroCanvas.ts       # Shader WebGL2 kontur topografi alpine
        └── specsCanvas.ts      # Wireframe 3D penampang botol pada bento specs
```

---

## Cara Menjalankan Secara Lokal

1. **Instal dependensi:**
   ```bash
   npm install
   ```

2. **Jalankan server pengembangan (port 3000):**
   ```bash
   npm run dev
   ```

3. **Pemeriksaan tipe TypeScript & build produksi:**
   ```bash
   npm run lint
   npm run build
   ```
