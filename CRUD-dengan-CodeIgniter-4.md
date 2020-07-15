Melanjutkan Pertemuan sebelum dengan membuat form login dan sekarang membuat CRUD dan di gabungkan dengan form login. Sebelum melanjutkan dengan menggabungkan form login, harus menambahkan tabel dalam data base yang sama seperti dibawah ini: ![Untitled](https://user-images.githubusercontent.com/62317026/87511024-de019700-c69e-11ea-8e0f-4548fa261e0a.png)

Langkah - langkah membuat CRUD :

1. Membuat fungsi untuk menampilkan data, dengan file baru M_update.php dalam folder Models untuk menampung fungsi get_user untuk mengambil data dalam database dengan menginisialisasi id_us, saveUser untuk menyimpan data yang sudah di edit atau ditambahkan, deleteUser untuk menghapus data dan updateUser untuk melakukan tambah data. Maka dengan skrip seperti dibawah ini : ![Untitled](https://user-images.githubusercontent.com/62317026/87513632-38045b80-c6a3-11ea-9fb3-0ec6b182a5e7.png)

2. Kemudian bagian Controllers menambahkan fungsi indek untuk menampilkan halaman user_dasbor dan melihat apakah sudah login atau belum, fungsi tambahdata untuk menampilkan halaman menambahkan data, fungsi save untuk menyimpan data di database, fungsi delete untuk menghapus susui id dalam database, fungsi edit untuk mengubah data yang sudah ada dengan memanggila id data dalam data base, fungsi updateData untuk mnambhakan data dengan menyesuikan kolom dalam tabel database : ![Untitled](https://user-images.githubusercontent.com/62317026/87514965-4b182b00-c6a5-11ea-981b-c9fa0c27c64b.png) ![Untitled](https://user-images.githubusercontent.com/62317026/87515114-89154f00-c6a5-11ea-92ec-9e3264b92622.png)

3. Membuat file dalam folder Views dengan nama user_dasbor.php dengan kode seperti dibawah ini: ![Untitled](https://user-images.githubusercontent.com/62317026/87515985-dfcf5880-c6a6-11ea-8e22-3efec2165164.png) ![Untitled](https://user-images.githubusercontent.com/62317026/87516120-0f7e6080-c6a7-11ea-8db4-aa26e7265ce9.png)
Menambahkan alert untuk melakukan peringatan apakah ingin menghapus data yang di ingin kan pada bagian script fungsi hapus.

4. Membuat file dalam folder Views dengan nama tambah.php, agar dapat masuk ke halaman tambah data dengan kode seperti dibawah ini : ![Untitled](https://user-images.githubusercontent.com/62317026/87517434-0c846f80-c6a9-11ea-871b-308835c554ff.png)

5. Membuat file dalam folder Views dengan nama editdata.php untuk masuk ke halaman edit dengan kode seperti dibawah ini : ![Untitled](https://user-images.githubusercontent.com/62317026/87517921-c5e34500-c6a9-11ea-875b-7d297ddc4c8e.png)