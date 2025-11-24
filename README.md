# mfe-vue

Contoh sederhana arsitektur micro-frontend berbasis Vue 3 menggunakan Module Federation Webpack 5. Repo ini berisi dua aplikasi terpisah:

- **Host (`host/`)** – aplikasi shell yang melakukan bootstrap UI dan memuat remote secara dinamis.
- **Remote (`remote/`)** – aplikasi mandiri yang mengekspor komponen `HelloWorld` agar dapat dikonsumsi oleh host.

## Isi Proyek

```
.
├─ host/          # Aplikasi host Vue 3 + Module Federation (port 3000)
├─ remote/        # Aplikasi remote Vue 3 yang diekspos (port 3001)
├─ LICENSE
└─ README.md
```

## Prasyarat

- Node.js ≥ 18.x (disarankan LTS terbaru).
- npm ≥ 9.x.
- Browser modern untuk menguji integrasi host–remote.

## Instalasi

Jalankan instalasi dependensi di masing-masing folder karena host dan remote berdiri sendiri.

```bash
cd remote
npm install

cd ../host
npm install
```

## Menjalankan Aplikasi

1. **Start remote terlebih dahulu** (wajib karena host akan menarik bundle dari remote).
   ```bash
   cd remote
   npm start
   # berjalan di http://localhost:3001
   ```
2. **Start host** pada terminal lain.
   ```bash
   cd host
   npm start
   # berjalan di http://localhost:3000
   ```
3. Buka `http://localhost:3000` dan pastikan komponen `HelloWorld` dari remote ditampilkan di halaman host.

## Konfigurasi Module Federation

| Lokasi                      | Plugin Config                                                                 | Penjelasan                                                                                |
| --------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `host/webpack.config.cjs`   | `remotes: { vueRemote: "vueRemote@http://localhost:3001/remoteEntry.js" }`    | Host memetakan remote bernama `vueRemote`.                                                |
| `remote/webpack.config.cjs` | `name: "vueRemote"` dan `exposes: { "./HelloWorld": "./src/HelloWorld.vue" }` | Remote mengekspos komponen agar dapat di-import sebagai `import('vueRemote/HelloWorld')`. |

Kedua aplikasi berbagi dependensi `vue` sebagai singleton untuk menghindari multiple instance runtime.

## Skrip Penting

| Folder    | Skrip       | Deskripsi                                           |
| --------- | ----------- | --------------------------------------------------- |
| `host/`   | `npm start` | Menjalankan webpack dev server host di port 3000.   |
| `remote/` | `npm start` | Menjalankan webpack dev server remote di port 3001. |

## Tips Pengembangan

- Tambahkan expose baru di `remote` melalui `ModuleFederationPlugin` lalu konsumsi di host dengan `defineAsyncComponent`.
- Gunakan `vue-loader` + `babel-loader` yang sudah dikonfigurasi bila menambah fitur baru.
- Jika membutuhkan komunikasi dua arah, pertimbangkan event bus ringan atau shared state khusus.

## Troubleshooting

- **Komponen remote tidak muncul** – pastikan server remote aktif dan URL `remoteEntry.js` sesuai di konfigurasi host.
- **Versi Vue dobel** – jangan lupa menjaga konfigurasi `shared: { vue: { singleton: true, eager: true } }`.
- **Cache build lama** – hentikan dev server lalu hapus folder `dist/` jika build terasa tidak sinkron.

## Lisensi

Distribusikan sesuai ketentuan pada berkas `LICENSE`.
