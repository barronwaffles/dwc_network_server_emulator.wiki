**Bahasa lainnya:** [[中文|Home (中文)]], [[Deutsch| Home (German)]], [[English|Home]], [[Polski|Home (Polish)]], [[Русский|Home (Русский)]]

Peladen (_server_) uji coba publik tersedia di **104.131.93.87**. Peladen ini dalam pengembangan aktif, jadi dapat mati atau dimulai ulang kapanpun.

Pastikan untuk menghapus profil WFC atau _save file_ Anda sebelum menghubungkan ke peladen, jika tidak, peladen akan memberikan pesan kesalahan saat menghubungkan. Untuk DS, sebuah Action Replay DS(i), _flashcard_, atau _emulator_ dibutuhkan. Untuk Wii/Wii U, konsol Anda harus dapat menjalankan homebrew.

## Pemecahan masalah
Jika Anda mempunyai masalah menghubungkan ke peladen dan mendapat kode kesalahan, coba lihat pada halaman [[Troubleshooting]] untuk melihat apa arti dari kode tersebut.

***

# Penyetelan Nintendo DS/DSi/3DS/2DS
1. Pastikan Anda menggunakan kode Action Replay DS(i) yang sesuai ([lihat di bawah](#action-replay-dsi)) atau Anda sudah mempatch ROM Anda dengan WfcPatcher ([lihat di bawah](#rom-patcher)).
2. Pergi ke Nintendo Wi-Fi Connection Setup. Jangan gunakan System Settings tetapi mulailah permainan yang menggunakan internet.
3. Pilih "Options".
4. Pilih "Erase Nintendo WFC Configuration". (Lihat gambar 1.) Ini akan membolehkan Anda untuk membuat Friend Code baru pada peladen baru untuk semua permainan. Ini hanya dilakukan sekali tiap konsol, bukan tiap permainan.
5. Atur sambungan titik akses nirkabel (_wireless access point connection_) baru.
6. Atur "Auto-obtain DNS" ke "No" dan masukkan **104.131.93.87** ke "Primary DNS" dan "Secondary DNS". Biarkan "Auto-obtain IP" ke "Yes". (Lihat gambar 2.)
7. Simpan pengaturan Anda dan keluar menu.

![Gambar 1](http://i.imgur.com/DurhBxs.png) ![Gambar 2](http://i.imgur.com/x7dfPVw.png)

#### Action Replay DS(i)
Kode Action Replay DS(i) merupakan cara paling 'legal' untuk menembus pelanden verifikasi. Ini akan membolehkan retail card untuk terhubung ke peladen baru. Anda akan butuh Action Replay DS(i) atau _flashcard_ untuk menggunakan ini. Untuk saat ini, Anda juga akan butuh ROM dari permainan yang akan Anda mainkan. Catat bahwa beberapa permainan tidak kompatibel dan membutuhkan cara patching yang berbeda.

1. Unduh Prof. 9's WfcReplay v0.7 (membutuhkan .NET 4.0): https://github.com/Prof9/wfcreplay/releases
2. Seret dan jatuhkan berkas ROM ke `WfcReplay.exe`.
3. Gunakan kode dari berkas teks yang dibuat dalam folder yang sama dengan ROM.

#### ROM patcher
Jika Anda tidak dapat atau tidak mau menggunakan _cheat_ Action Replay, Anda dapat mempatch permainan Anda langsung.

1. Unduh versi terkini dari WfcPatcher: https://github.com/AdmiralCurtiss/WfcPatcher/releases
2. Seret dan jatuhkan berkas ROM ke `WfcPatcher.exe`.
3. Gunakan berkas ROM yang memiliki (AltWfc) di akhir nama berkasnya.

#### NitroHax (3DS)
Catatan: ini untuk pengguna 3DS yang memiliki firmware sendiri dan mempunyai kemampuan untuk memasang berkas CIA.

1. Unduh berkas _cheat_ buatan PokeAcer: https://raw.githubusercontent.com/PokeAcer/wiimmfi-cheatcodes/master/cheats.xml  
DAN (jika permainan Anda tidak termasuk dalam berkas _cheat_ ini)
* Buat kode Action Replay untuk permainan yang diinginkan dengan Prof. 9's WfcReplay v0.7 (membutuhkan .NET 4.0): https://github.com/Prof9/wfcreplay/releases  
dan gunakan kode yang dibuat untuk membuat `cheats.xml` sendiri.
+ CATATAN: Agar dapat membuat `cheats.xml` sendiri, Anda akan butuh game ID, pada bagian atas berkas XML yang harus disunting. Disarankan untuk mengunduh berkasnya PokeAcer dan mengganti nama, id, dan cheat.
2. Unduh rilis terkini dari NitroHax (HANYA `NitroHax.cia`): https://github.com/ahezard/NitroHax3DS/releases
3. Taruh kedua berkas di bagian akar dari kartu SD.
4. Pasang dan hapus `NitroHax.cia`.
5. Jalankan NitroHax dari menu utama.
6. Pilih permainan Anda dari daftar (jika tidak dipilih otomatis) dan gunakan tombol <kbd>A</kbd> untuk menyalakan _cheat_. Saat dinyalakan, tekan <kbd>START</kbd> untuk menjalankan permainan. Setelah dijalankan, jangan buka pengaturan WFC, karena akan melepas _cheat_ yang dinyalakan.

***

# Penyetelan Nintendo Wii/Wii U

**PERHATIAN: Bagian ini belum diterjemahkan!**

**NOTE:** You must have a homebrew-capable Wii/Wii U to use the custom server; i.e., the Homebrew Channel must be installed (note that this voids your warranty). You must also delete any previous saves you have in a game. Ways around this might be possible in the future, so please make a full backup of your save data before deleting it if possible.

### General configuration
Regardless of the method chosen to boot your games the following steps are required for connection:
1. Go to the Wii/Wii U Internet settings and choose the connection you're using.
2. Set "Auto-obtain DNS" to "No".
3. Insert **104.131.93.87** into "Primary DNS" and "Secondary DNS".
4. Save Settings and perform a connection test. It should succeed. On the Wii U, you can choose "End" to skip the connection test.

### Playing via Disc
Install [brainslug](http://save-nintendo-wifi.com/brainslug.zip) to your SD card.
* Extract it to the root folder of the SD card (it doesn't seem to work from a USB drive.)
* Start Brainslug via the Homebrew Channel and insert the game you want to play when prompted.

### USB Loader
**USB Loader GX** has a built-in solution for enabling connections to custom servers located under the loader configuration settings menu.
* Find the "Private Server" option and change the associated value to "No-SSL".

Alternatively you can use the following Ocarina code (thanks to FIX94 on GBAtemp for making this code): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)

***

Jika Anda punya pertanyaan atau tidak dapat membuat permainan bekerja, Anda dapat gabung dengan kami dalam [#altwfc di Rizon](https://qchat.rizon.net/?channels=altwfc).