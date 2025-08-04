# clamav-install
### Langkah Langkah Install ClamAV Windows:
<code>1. Download ClamAV https://www.clamav.net/downloads</code>
<br/>
<code>2. Install dan jalankan file hasil download tadi</code>
<br/>
<code>3. Buka file sample config lalu edit dengan notepad lalu tambahkan tanda # di depan Example jangan lupa di rename juga<code>
<br/>
<code>4. Pindahkan file tadi ke folder install clamav C:\Program Files\ClamAV<code>
<br/>
### Langkah Langkah Menjalankan ClamAV:
<code>Buka CMD dan Run AS Administrator<code>
<br/>
<code>1. Ketik perintah: cd "C:\Program Files\ClamAV"<code>
<br/>
<code>2. Jalankan: freshclam.exe<code>
<br/>
<code>3. Scan dengan perintah: clamscan.exe -r "LOKASI YG DI SCAN" --move="LOKASI KARANTINA" --infected --log="scanlog.txt"<code>
