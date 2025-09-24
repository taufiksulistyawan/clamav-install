# 🛡️ ClamAV Install & Scan di Windows

## ✅ Langkah-Langkah Install ClamAV di Windows

1. Download ClamAV dari situs resmi:  
   [https://www.clamav.net/downloads](https://www.clamav.net/downloads)

2. Jalankan installer dan ikuti proses instalasi.

3. Buka file sample config (`clamd.conf.sample` dan `freshclam.conf.sample`), edit dengan Notepad:
   - Tambahkan tanda `#` di depan baris `Example`
   - Simpan dan rename menjadi `clamd.conf` dan `freshclam.conf`

4. Pindahkan file hasil edit ke folder instalasi ClamAV:  
   ```
   C:\Program Files\ClamAV
   ```

---

## ⚙️ Menjalankan ClamAV

1. Buka **CMD** sebagai **Administrator**

2. Masuk ke direktori ClamAV:

```cmd
cd "C:\Program Files\ClamAV"
```

3. Update database virus:

```cmd
freshclam.exe
```

4. Jalankan scan (ganti sesuai folder milikmu):

```cmd
clamscan.exe -r "F:\dokumen\penting" --move="D:\ClamAV\karantina" --infected --log="scanlog.txt"
```

- `-r` = rekursif
- `--move` = pindahkan file yang terinfeksi
- `--infected` = hanya tampilkan file yang terinfeksi
- `--log` = simpan log hasil scan ke file

---

## 🧽 Membersihkan File Virus Langsung (Opsional)

```cmd
clamscan.exe -r --remove "F:\FolderTarget"
```

⚠️ **Hati-hati!** File terinfeksi akan dihapus permanen.

---

## 📂 Struktur Direktori Rekomendasi

```
C:\Program Files\ClamAV\
│
├── clamscan.exe
├── freshclam.exe
├── clamd.conf
└── freshclam.conf

F:\dokumen\penting\
D:\Karantina\
```

---

## 🔗 Referensi

- [Dokumentasi ClamAV](https://docs.clamav.net/)
- [ClamAV Test File (EICAR)](https://www.eicar.org/download-anti-malware-testfile/)


Kalau file hilang karena virus, ada beberapa kemungkinan:

1. **File hanya disembunyikan (hidden)**

   * Banyak virus tidak menghapus file, tapi hanya menyembunyikannya.
   * Coba tampilkan hidden file:

     * **Windows** → buka File Explorer → klik **View > Options > Change folder and search options** → tab **View** → centang **Show hidden files, folders, and drives**, lalu hilangkan centang **Hide protected operating system files**.
     * **Command Prompt** (buka CMD):

       ```bat
       attrib -s -h -r /s /d X:\*.*
       ```

       Ganti `X:` dengan drive tempat file hilang.
       Ini akan menghapus atribut *system, hidden, read-only* yang biasanya dipasang virus.

2. **File dipindahkan ke folder lain oleh virus**

   * Cari pakai fitur **Search** di File Explorer atau pakai `dir /s filename.ext` di CMD untuk memastikan file tidak terselip di folder lain.

3. **File terhapus permanen**

   * Coba cek **Recycle Bin**, kalau tidak ada bisa pakai **software recovery**:

     * Recuva
     * PhotoRec/TestDisk
     * EaseUS Data Recovery
     * Disk Drill

   Tips: jangan install software recovery di drive yang sama dengan file yang hilang, karena bisa menimpa data lama.
