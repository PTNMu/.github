<p align="center">
  <img src="profile/banner_ptnmu.png" alt="Banner Aplikasi" width="1000" />
</p>


# PTNMu

**Data dan API terbuka untuk PTN di Indonesia.**

PTNMu mengembangkan proyek open-source untuk membantu pelajar, peneliti, dan developer mengakses data Perguruan Tinggi Negeri secara transparan dan dapat diaudit—tanpa mengarang passing grade atau jaminan kelulusan.

## Proyek

### [Restful_PTN_API](https://github.com/PTNMu/Restful_PTN_API)

REST API data PTN dan program studi di Indonesia untuk eksplorasi serta perbandingan nilai **SNBP/SNBT**.

- **Teknologi:** Rust (Axum + SQLite)
- **API live:** https://restfulptnapi-production.up.railway.app
- **Dokumentasi:** https://restfulptnapi-production.up.railway.app/docs
- **Lisensi:** MIT

## Prinsip

- **Provenance-first:** setiap angka menyertakan `status` (`resmi`/`estimasi`), `sumber`, `diakses_pada`, dan `catatan` bila diperlukan.
- **Tidak mengarang angka:** hasil perbandingan adalah estimasi berbasis data rujukan, bukan ambang resmi kelulusan.
- **Transparan:** data resmi per rumpun/prodi dipisahkan dari data estimasi.
- **Privasi:** endpoint perbandingan bersifat stateless dan tidak menyimpan nilai atau data pribadi pengguna.

## Cakupan

- Jalur **SNBP** dan **SNBT**
- **Mandiri** tidak termasuk
- Perbandingan SNBP hanya membandingkan `rata_rata_rapor`; saran belajar hanya tersedia untuk SNBT

## Status

Pengembangan aktif. Data resmi per rumpun/prodi dan rujukan historis dilengkapi secara bertahap; lihat [README proyek](https://github.com/PTNMu/Restful_PTN_API#readme) untuk status data terbaru.

## Kontribusi

Kontribusi terbuka untuk kode, dokumentasi, dan data yang disertai sumber resmi. Silakan buka issue atau pull request di [Restful_PTN_API](https://github.com/PTNMu/Restful_PTN_API/issues).
