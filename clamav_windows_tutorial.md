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
clamscan.exe -r "F:\Backup\Backup Rudi PJOK" --move="D:\Taufik (IT Support)\Software\Anti Virus\Karantina" --infected --log="scanlog.txt"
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

F:\Backup\
D:\Taufik (IT Support)\Software\Anti Virus\Karantina\
```

---

## 🔗 Referensi

- [Dokumentasi ClamAV](https://docs.clamav.net/)
- [ClamAV Test File (EICAR)](https://www.eicar.org/download-anti-malware-testfile/)
