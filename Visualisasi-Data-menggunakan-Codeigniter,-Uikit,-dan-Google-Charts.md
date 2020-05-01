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
> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> ?><!DOCTYPE html>
> <html lang="en">
> <head>
> <meta charset="utf-8">
> <title>Visin Google Charts</title>
> <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
> </head>
> <body>
> <div class="uk-flex uk-flex-column uk-flex-middle uk-flex-center uk-height-viewport" style="background-color:#ccc; height:300px;">
> <span>Hello</span>  
> <div uk-spinner></div>
> </div>
> <script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"></script>
> </body>
> </html>

7. Membuat file application/controllers/Visin.php dan diisi dengan kode berikut ini.
`<?php`
`defined('BASEPATH') OR exit('No direct script access allowed');`
`class Visin extends CI_Controller {`
`public function index()`
`{`
	`$this->load->view('visin');`
`}`
`}`

8. Membuat default controller mengarah ke Visin.php
* Membuka file application/config/routes.php. Ubah baris kode `$route['default_controller'] = 'welcome';` menjadi `$route['default_controller'] = 'visin';`

9. Memasang Google Charts kedalam Codeigniter.
* Mengupdate file application/views/visin.php  menjadi seperti berikut :
`...`
`<head>`
`<meta charset="utf-8">`
`<title>Visin Google Charts</title>`
`<link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">`
`<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>    `
`</head>`
`...`

10. Mengkonversi/mengubah data json menjadi Array PHP.
* Update file application/controllers/Visin.php menjadi seperti berikut ini:
`<?php`
`defined('BASEPATH') OR exit('No direct script access allowed');`
`class Visin extends CI_Controller {`
	`public function index()`
	`{`
        `$dataUrl=base_url('assets/sale.json');`
	 `$dataStringJson=file_get_contents($dataUrl);`
	 `$dataJson=json_decode($dataStringJson);`
        `$data=$dataJson[2]->data;`
        `echo json_encode($data);`
        `//$this->load->view('visin');`
    `}`
    
`}`

11. Menyusun Problem Statement
Problem statement yang diperoleh dari data row terebut diantaranya adalah:
a. Bagaimana data penjualan berdasarkan region.
b. Bagaimana data penjualan berdasdarkan sales.
c. Bagaimana data penjualan berdasarkan produk.
d. Bagaimana data penjualan berdasarkan bulan di tahun tertentu.
Problem statement ini yang akan divisualisasikan.

12. Menentukan Layout Visualisasi berdasarkan hasil penyususunan problem statement.
* Mengupdate file application/views/visin.php  menjadi seperti kode berikut:
`<nav class="uk-navbar-container uk-margin" uk-navbar>`
    `<div class="uk-navbar-left">`
        `<a class="uk-navbar-item uk-logo" href="#">Analisis Penjualan</a>`
    `</div>`
`</nav>`
`<div class="uk-container">`
    `<div class="uk-child-width-1-2@s" uk-grid uk-height-match="target: > div > .uk-card">    `
        `<div>`
            `<div class="uk-card uk-card-default uk-card-small uk-card-body" >`
                `<h3 class="uk-card-title">Penjualan Berdasarkan Region</h3>`
                `<div id="region" style="height:350px;"></div>`
            `</div>`
        `</div>`
        `<div>`
            `<div class="uk-card uk-card-default uk-card-small uk-card-body" >`
                `<h3 class="uk-card-title">Hasil Penjualan Oleh Sales</h3>`
                `<div id="sales" style="height:350px;"></div>`
            `</div>`
        `</div>`
        `<div>`
            `<div class="uk-card uk-card-default uk-card-small uk-card-body" >`
                `<h3 class="uk-card-title">Produk Terlaris</h3>`
                `<div id="produk" style="height:350px;"></div>`
            `</div>`
        `</div>`
        `<div>`
            `<div class="uk-card uk-card-default uk-card-small uk-card-body" >`
                `<h3 class="uk-card-title">Penjualan Bulanan</h3>`
                `<div id="bulanan" style="height:350px;"></div>`
            `</div>`
        `</div>`
    `</div>`
`</div>`

13. Memvisualisasikan Problem Statement.
a. Memvisualisasikan data penjualan berdasarkan Region dengan diagram Pie (Lingkaran).
* Memastikan kode pada file controllers/Visin.php seperti berikut :
`<?php`
`defined('BASEPATH') OR exit('No direct script access allowed');`
`class Visin extends CI_Controller {`
	`public function index()`
	`{`
        `$dataUrl=base_url('assets/sales.json');`
        `$dataStringJson=file_get_contents($dataUrl);`
        `$dataJson=json_decode($dataStringJson);`
        `//mengambil data row`
        `$data=$dataJson[2]->data;`
        `//memanggil fungsi region()`
        `$output['region']=$this->region($data);`
        `//mengirim variabel $output ke view      `
        `$this->load->view('visin',$output);`
        `//echo json_encode($output['bulanan']);`
    `}`
    `function region($data)`
    `{`
        `$result=array();`
        `foreach($data as $row)`
        `{`
            `if(isset($result[$row->Region]) == false)`
            `{`
                `$result[$row->Region]=$row->Units;`
            `}else{`
                `$units=$result[$row->Region];`
                `$result[$row->Region]=$units + $row->Units;`
            `}`
        `};`
        `//konversi dalam format tabulasi`
        `$keys=array_keys($result);`
        `$tabs=[['Region','Units']];`
        `foreach($keys as $row)`
        `{`
            `$dt=[$row,$result[$row]];`
            `array_push($tabs,$dt);`
        `}`
        `return json_encode($tabs);`
    `}`
`}`

* update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:
`<script type="text/javascript">`
    `// Mengambil API visualisasi.`
    `google.charts.load('current', {'packages':['corechart']});`
    `//mengambil data dari variabel PHP`
    `var region=[];`
    `region['dataStr'] = '<?php echo $region;?>';        `
    `region['dataArray'] = JSON.parse(region['dataStr']);   `
    `//menggambar grafik`
    `google.charts.setOnLoadCallback(function(){`
        `drawChart(region['dataArray'], 'pie','region');       `
    `});`
    `// Menentukan data yang akan ditampilkan`
    `function drawChart(dataArray,type,container) {`
        `// Membuat data tabel yang sesuai dengan format google chart dari sumber data array javascript`
        `var data = new google.visualization.arrayToDataTable(dataArray,false);      `
        `// Tentukan pengaturan chart`
        `var options = {`
            `legend:'bottom',            `
            `titlePosition:'none',`
            `titleTextStyle:{fontSize:18},`
            `chartArea:{width:'80%',height:'70%'}                      `
            `};`
        `if(type == 'pie')`
        `{`
            `var chart = new google.visualization.PieChart(document.getElementById(container));`
        `}`
        `if(type == 'column')`
        `{`
            `var chart = new google.visualization.ColumnChart(document.getElementById(container));`
        `}`
        `if(type == 'bar')`
        `{`
            `var chart = new google.visualization.BarChart(document.getElementById(container));`
        `}`
        `chart.draw(data, options);`
    `}`
`</script>`

![image](https://user-images.githubusercontent.com/43957606/80770078-6204b200-8b79-11ea-85eb-d2c686e79e67.png)

b. Memvisualisasikan data penjualan berdasarkan Sales dengan diagram Bar.
* Mengupdate file controllers/Visin.php sehigga menjadi seperti berikut ini:
`...`
`public function index()`
	`{`
        `$dataUrl=base_url('assets/sales.json');`
        `$dataStringJson=file_get_contents($dataUrl);`
        `$dataJson=json_decode($dataStringJson);`
        `$data=$dataJson[2]->data;      `
        `$output['region']=$this->region($data);`
        `$output['sales']=$this->sales($data);        `
        `$this->load->view('visin',$output);        `
    `}`
`.`
`.`
`.`
`function sales($data)`
    `{`
        `$result=array();`
        `foreach($data as $row)`
        `{`
            `if(isset($result[$row->Rep]) == false)`
            `{`
                `$result[$row->Rep]=$row->Units;`
            `}else{`
                `$units=$result[$row->Rep];`
                `$result[$row->Rep]=$units + $row->Units;`
            `}`
        `};`
        `//sorting data berdasarkan value array secara menurun`
        `arsort($result);`
        `//konversi dalam format tabulasi`
        `$keys=array_keys($result);`
        `$tabs=[['Sales','Units']];`
        `foreach($keys as $row)`
        `{`
            `$dt=[$row,$result[$row]];`
            `array_push($tabs,$dt);`
        `}`
        `return json_encode($tabs);`
    `}`
`...`

* Mengupdate file view/visin.php menjadi seperti berikut ini:
`.`
`.`
`var sales=[];`
`sales['dataStr'] = '<?php echo $sales;?>';        `
`sales['dataArray'] = JSON.parse(sales['dataStr']);`
`.`
`.`
`google.charts.setOnLoadCallback(function(){`
	`drawChart(region['dataArray'], 'pie','region');`
	`drawChart(sales['dataArray'],'bar','sales');        `
`});`
`...`

![image](https://user-images.githubusercontent.com/43957606/80770145-a6904d80-8b79-11ea-9a78-5ab63b6abcef.png)

c. Memvisualisasikan data penjualan berdasarkan Produk dengan diagram Bar.
* Mengupdate file controllers/Visin.php sehigga menjadi seperti berikut ini:
`public function index()`
	`{`
        `$dataUrl=base_url('assets/sales.json');`
        `$dataStringJson=file_get_contents($dataUrl);`
        `$dataJson=json_decode($dataStringJson);`
        `$data=$dataJson[2]->data;      `
        `$output['region']=$this->region($data);`
        `$output['sales']=$this->sales($data);`
        `$output['produk']=$this->produk($data);        `
        `$this->load->view('visin',$output);        `
    `}`
`.`
`.`
`.`
`function produk($data)`
    `{`
        `$result=array();`
        `foreach($data as $row)`
        `{`
            `if(isset($result[$row->Item]) == false)`
            `{`
                `$result[$row->Item]=$row->Units;`
            `}else{`
                `$units=$result[$row->Item];`
                `$result[$row->Item]=$units + $row->Units;`
            `}`
        `};`
        `//sorting data berdasarkan value array secara menurun`
        `arsort($result);`
        `//konversi dalam format tabulasi`
        `$keys=array_keys($result);`
        `$tabs=[['Produk','Units']];`
        `foreach($keys as $row)`
        `{`
            `$dt=[$row,$result[$row]];`
            `array_push($tabs,$dt);`
        `}`
        `return json_encode($tabs);`
    `}`
`...`

* Mengupdate file view/visin.php menjadi seperti berikut ini:
`.`
`.`
`var produk=[];`
`produk['dataStr'] = '<?php echo $produk;?>';        `
`produk['dataArray'] = JSON.parse(produk['dataStr']);    `
`//menggambar grafik`
`google.charts.setOnLoadCallback(function(){`
    `drawChart(region['dataArray'], 'pie','region');`
    `drawChart(sales['dataArray'],'bar','sales');`
    `drawChart(produk['dataArray'],'bar','produk');        `
`});`
`.`
`.`

![image](https://user-images.githubusercontent.com/43957606/80770211-e3f4db00-8b79-11ea-8f56-a9c05011d1a7.png)

d. Memvisualisasikan data penjualan berdasarkan Bulanan di Tahun tertentu dengan diagram Bar.
* Mengupdate file controllers/Visin.php sehigga menjadi seperti berikut ini:
`.`
`.`
`public function index()`
`{`
    `$dataUrl=base_url('assets/sales.json');`
    `$dataStringJson=file_get_contents($dataUrl);`
    `$dataJson=json_decode($dataStringJson);`
    `$data=$dataJson[2]->data;      `
    `$output['region']=$this->region($data);`
    `$output['sales']=$this->sales($data);`
    `$output['produk']=$this->produk($data);`
    `$output['bulanan']=$this->bulanan($data);`
    `$this->load->view('visin',$output);   `
`}`
`.`
`.`
`function bulanan($data)`
`{`
    `$result=array();`
    `foreach($data as $row)`
    `{`
    		`//mengambil data tanggal`
        `$time=strtotime($row->OrderDate);`
        `$bulan=date('n',$time);`
        `$tahun=date('Y',$time);		`
        `if(isset($result[$tahun]) == false)`
        `{`
            `$result[$tahun][$bulan]=$row->Units;                `
        `}else{`
            `if(isset($result[$tahun][$bulan]) == false)`
            `{`
                `$result[$tahun][$bulan]=(int)$row->Units;`
            `}else{`
                `$result[$tahun][$bulan]=$result[$tahun][$bulan]+ (int) $row->Units;`
            `}`
        `}`
    `}; `
    `//mengkonversi index data $result kedalam array  `
    `$keys=array_keys($result);`
    `//membuat data inisial`
    `$tabs=[['Bulan']];`
    `//menambahkan header data sesuai dengan tahun yang ditemukan`
    `foreach($keys as $row)`
    `{`
        `array_push($tabs[0],(string)$row);`
    `}`
    `//membuat data bulan dalam satu tahun`
    `$bulan=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nop','Des'];`
    `//memasukkan data penjualan bulanan kedalam tabulasi`
    `for($i=1; $i<=12; $i++)`
    `{`
        `$dt=[$bulan[$i-1]];`
        `foreach($keys as $row)`
        `{`
            `array_push($dt,(int)$result[$row][$i]);`
        `}`
        `array_push($tabs,$dt);`
    `}`
    `return json_encode($tabs);   `
`}`

* Mengupdate file view/visin.php menjadi seperti berikut ini:
`.`
`.`
`var bulanan=[];`
`bulanan['dataStr'] = '<?php echo $bulanan;?>';        `
`bulanan['dataArray'] = JSON.parse(bulanan['dataStr']);`
`//menggambar grafik`
`google.charts.setOnLoadCallback(function(){`
    `drawChart(region['dataArray'], 'pie','region');`
    `drawChart(sales['dataArray'],'bar','sales');`
    `drawChart(produk['dataArray'],'bar','produk');`
    `drawChart(bulanan['dataArray'],'bar','bulanan');`
`});`
`.`
`.`

![image](https://user-images.githubusercontent.com/43957606/80770327-2dddc100-8b7a-11ea-86be-e20b32267f82.png)

14. Tampilan Hasil pemvisualisasian Analisis Penjualan.
![image](https://user-images.githubusercontent.com/43957606/80770373-51a10700-8b7a-11ea-809d-3ec95f55c46a.png)
![image](https://user-images.githubusercontent.com/43957606/80770383-582f7e80-8b7a-11ea-9b50-60ce15f8b6cd.png)

TERIMA KASIH :)
