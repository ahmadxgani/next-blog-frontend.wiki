identifikasi proses pembuatan komponen tag

feature:
- update tag (tidak jadi, i think it's useless)
- drag and drop (figured out)
- delete tag
- insert tag
- suggestion on type
- support mouse, touch, and keyboard:
	- arrow key to support down and up selected suggestion
	- enter and comma key to insert new tag/category

3 jenis tag:
remote tag = fetch list kategori dari api [bersifat konstan]
suggestion/filtered tag = kategori/tag berdasarkan keyword dari input [bersifat temporary]
stored tag = tag yang sudah di pilih / di klik [bersifat mutable, dapat di add, update maupun delete]

jenis-jenis rule:
pengkondisian show & hide suggestion/filtered tag:
- input focus
- !array.length
- query input > minimum query length

max stored tag = 4

optimization:
- coming soon...

fix bug/problem solving
mencegah duplikasi pada stored tag:
- opsi 1: unshift suggestion tag dan append stored tag, begitu pula dengan sebaliknya, sehingga ketika mengetikkan query/keyword maka suggestion tag tidak akan menampilkan tag yang sudah ada pada stored tag
- opsi 2: menggunakan tipe data Set untuk menghindari duplikasi stored tag, kekurangannya: tidak support sorted item/data (for drag n drop purpose?)
- opsi 3: menggunakan array, identifikasi manual dengan menggunakan algoritma/logika untuk mengdeteksi / identifikasi duplikasi tag