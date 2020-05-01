1. Mendownload Framework dibawah ini pada web resminnya.
   * Codeigniter v3.1.11 (PHP Framework) (https://codeigniter.com/)
   * Uikit v3.4.0 (UI Framework) (https://getuikit.com/)

   ![image](https://user-images.githubusercontent.com/43957606/80769595-e8b88f80-8b77-11ea-8aec-4d05ec91fba7.png)

2. Mengekstrak file Codeigniter dan meletakkannya pada folder XAMPP htdoc dengan nama folder visin-gcharts. 
   * Untuk menjalankan/menampilkan visin-gchart dengan cara menjalankan xampp dan mengakses http://localhost/visin-gcharts/

3. Mengekstrak file Uikit dan memindahkan file tersebut ke dalam folder baru dengan nama vendor yang diletakkan didalam folder visin-gchars.

4. Menyiapkan data json yang akan di olah, dengan mendownload file json di https://github.com/faridsurya/dataset.

5. Membuat fungsi yang berkaitan dengan URL dan URI agar dapat berfungsi seperti base url.
   * Membuka file application/config/autoload.php dan ubah baris kode` $autoload['helper']=array()` menjadi `$autoload['helper']=array('url').`

6. Membuat file application/views/visin.php dan diisi dengan kode berikut;

   ![image](https://user-images.githubusercontent.com/43957606/80771298-2ec42200-8b7d-11ea-8cd3-4a95969d2e26.png)

7. Membuat file application/controllers/Visin.php dan diisi dengan kode berikut ini.
  ![image](https://user-images.githubusercontent.com/43957606/80771498-e0635300-8b7d-11ea-94d9-f3abd14a3af4.png)

8. Membuat default controller mengarah ke Visin.php
   * Membuka file application/config/routes.php. Ubah baris kode `$route['default_controller'] = 'welcome';` menjadi `$route['default_controller'] = 'visin';`

9. Memasang Google Charts kedalam Codeigniter.
   * Mengupdate file application/views/visin.php  menjadi seperti berikut :
   
   ![image](https://user-images.githubusercontent.com/43957606/80771730-8747ef00-8b7e-11ea-8226-b42c457c2d7c.png)

10. Mengkonversi/mengubah data json menjadi Array PHP.
    * Update file application/controllers/Visin.php menjadi seperti berikut ini:

    ![image](https://user-images.githubusercontent.com/43957606/80771807-c5dda980-8b7e-11ea-9c16-0ce960d67fe7.png)

11. Menyusun Problem Statement
    Problem statement yang diperoleh dari data row terebut diantaranya adalah:
    a. Bagaimana data penjualan berdasarkan region.

    b. Bagaimana data penjualan berdasdarkan sales.

    c. Bagaimana data penjualan berdasarkan produk.

    d. Bagaimana data penjualan berdasarkan bulan di tahun tertentu.

    Problem statement ini yang akan divisualisasikan.

12. Menentukan Layout Visualisasi berdasarkan hasil penyususunan problem statement.
    * Mengupdate file application/views/visin.php  menjadi seperti kode berikut:
   
    ![image](https://user-images.githubusercontent.com/43957606/80772079-a3985b80-8b7f-11ea-8155-4f4a19ee63b8.png)

13. Memvisualisasikan Problem Statement.
    
    a. Memvisualisasikan data penjualan berdasarkan Region dengan diagram Pie (Lingkaran).
       
       * Memastikan kode pada file controllers/Visin.php seperti berikut :

       ![image](https://user-images.githubusercontent.com/43957606/80772215-2de0bf80-8b80-11ea-8755-fef8a72ca455.png)

       * update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:

       ![image](https://user-images.githubusercontent.com/43957606/80772323-83b56780-8b80-11ea-82dd-9f593310a967.png)

       * Hasil :

       ![image](https://user-images.githubusercontent.com/43957606/80770078-6204b200-8b79-11ea-85eb-d2c686e79e67.png)

    b. Memvisualisasikan data penjualan berdasarkan Sales dengan diagram Bar.
       * Mengupdate file controllers/Visin.php sehigga menjadi seperti berikut ini:

       ![image](https://user-images.githubusercontent.com/43957606/80773902-86ff2200-8b85-11ea-91cc-adc2c5318e54.png)

       * Mengupdate file view/visin.php menjadi seperti berikut ini:

       ![image](https://user-images.githubusercontent.com/43957606/80773956-b57cfd00-8b85-11ea-95a8-5e5f3520d2cc.png)

       * Hasil : 

       ![image](https://user-images.githubusercontent.com/43957606/80773986-d1809e80-8b85-11ea-9e1b-b9c4bc4e25fc.png)

    c. Memvisualisasikan data penjualan berdasarkan Produk dengan diagram Bar.
      
       * Mengupdate file controllers/Visin.php sehigga menjadi seperti berikut ini:

       ![image](https://user-images.githubusercontent.com/43957606/80774033-02f96a00-8b86-11ea-8dd2-caa8d5b6ffb2.png)

       * Mengupdate file view/visin.php menjadi seperti berikut ini:

       ![image](https://user-images.githubusercontent.com/43957606/80774128-510e6d80-8b86-11ea-97bc-34d6a6a50b63.png)

       * Hasil : 

       ![image](https://user-images.githubusercontent.com/43957606/80774173-6e433c00-8b86-11ea-91f7-fe815a27f577.png)

    d. Memvisualisasikan data penjualan berdasarkan Bulanan di Tahun tertentu dengan diagram Bar.
       * Mengupdate file controllers/Visin.php sehigga menjadi seperti berikut ini:

       ![image](https://user-images.githubusercontent.com/43957606/80774235-9b8fea00-8b86-11ea-9523-b927c6ceb58d.png)
       ![image](https://user-images.githubusercontent.com/43957606/80774243-a0ed3480-8b86-11ea-9ac1-ff5d4eb2d6a2.png)

      * Mengupdate file view/visin.php menjadi seperti berikut ini:

      ![image](https://user-images.githubusercontent.com/43957606/80774294-ce39e280-8b86-11ea-9b9d-8f49256d696b.png)

      * Hasil : 

      ![image](https://user-images.githubusercontent.com/43957606/80774327-e9a4ed80-8b86-11ea-8f32-ada65785bd77.png)

14. Tampilan Hasil pemvisualisasian Analisis Penjualan.
![image](https://user-images.githubusercontent.com/43957606/80770373-51a10700-8b7a-11ea-809d-3ec95f55c46a.png)
![image](https://user-images.githubusercontent.com/43957606/80770383-582f7e80-8b7a-11ea-9b50-60ce15f8b6cd.png)

                                                   TERIMA KASIH 
