PROJECT GITHUB ACTIONS — BUILD APK REKAP POLSEK

Project ini sudah disiapkan agar GitHub Actions membangun APK Android debug dari demo HTML melalui Capacitor.

CARA DARI HP ANDROID:
1. Buka https://github.com lalu login/daftar.
2. Tekan tombol + > New repository.
3. Nama repository: rekap-polsek-apk
4. Pilih Public atau Private, lalu Create repository.
5. Upload isi ZIP project ini ke repository (bukan upload ZIP sebagai satu file):
   - Extract ZIP di HP dengan aplikasi pengelola file.
   - Di GitHub repo, Add file > Upload files.
   - Upload folder/file project: www, .github, package.json, capacitor.config.json.
   - Jika HP tidak bisa upload folder, buka github.com lewat Chrome dan aktifkan Desktop site, lalu upload file satu per satu. Folder .github/workflows/build-apk.yml harus tetap berada pada path tersebut.
6. Pastikan branch bernama main dan file workflow ada di .github/workflows/build-apk.yml.
7. Buka tab Actions. Jika diminta, tekan "I understand my workflows, go ahead and enable them".
8. Pilih "Build Rekap Polsek APK" > Run workflow > Run workflow.
9. Tunggu job selesai dengan tanda hijau (sekitar beberapa menit).
10. Buka run yang sukses, scroll ke bagian Artifacts, download rekap-polsek-debug-apk.
11. Extract ZIP artifact, lalu instal app-debug.apk di HP. Android mungkin meminta izin "Install unknown apps".

CATATAN:
- Build ini menghasilkan DEBUG APK untuk tes, belum release/signature produksi.
- Demo login operator/1234, penyimpanan lokal browser/WebView, OCR otomatis belum aktif.
- APK ini belum layak dipakai menyimpan data pemohon sensitif sebelum fitur OCR, keamanan login, backup, dan pengujian diperkuat.
- Capacitor Android build flow mengandalkan project web assets dan proses Android build di runner GitHub.
