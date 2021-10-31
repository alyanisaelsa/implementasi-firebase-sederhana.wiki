# **Technical Design Document**
#  **[Incremental Game]**


***
## **Content version history**
![table](https://drive.google.com/file/d/12UpxC3maWRrVd3Pt3lPdGb3Ibaew6kjk/view?usp=sharing)
![](https://drive.google.com/file/d/12UpxC3maWRrVd3Pt3lPdGb3Ibaew6kjk/view?usp=sharing)

[link tabel jika tabel tidak tampil](https://drive.google.com/file/d/12UpxC3maWRrVd3Pt3lPdGb3Ibaew6kjk/view?usp=sharing)


***


## **Table of Content**

> Template Version history1

> Content version history2

> Table of Content3

> 1Introduction4

> 2Technical Overview4

> 2.1Target System Requirements4

> 2.2Tools Used4

> 2.3Engines & Middleware5

> 2.4File Format5

> 2.5Technical Code5

> 3Technical Feature5

> 3.1Feature A5

> 3.2Feature B6

> 4Technical Design6

> 4.1System Architecture6

> 4.2Class Diagram7

> 4.3Database Diagram8

> 5Administrative Data8

> 5.1Server8

> 5.2Database8

> 5.3Other8

> 6Reusable Codes8

> 6.1FB Module8

> 6.2Blablabla Module9

> 7Other Notes9


***
## **1	Introduction**
Game Incremental yaitu sebuah game 2D simulasi dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. pemain berusaha mengumpulkan gold yang awalnya mereka tambahkan dengan mengklik koin tersebut lalu menghabiskan waktu untuk upgrade yang menghasilkan lebih banyak gold. Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).

## **1.1	Purpose & Objective**
Incremental game ditargetkan untuk pemain casual, terutama penggemar game idle clicker. Kategori permainan ini adalah Game Idle dimana pemain tidak perlu melakukan apapun untuk bermain. Target utama dalam game ini adalah untuk memperkaya player dengan upgrade dan unlock pada achievement dalam permainan. Pemain hanya menggunakan elemen tap-tap untuk menghasilkan gold.

## **1.2	Project Scope**
Pada game ini akan diimplementasikan fitur-fitur berikut:

•	Auto Collect Gold

•	Unlock Resource

•	Upgrade Resource

•	Tap to Collect Gold

•	Achievement

•	Local Save Game

•	Cloud Save Game


***


## **2	Technical Overview**
## **2.1	Target System Requirements**
Platform/OS: Android 4.1 API Level 16

RAM: 512 MB

![tabel](https://drive.google.com/file/d/1pw8tCZ945rIi0gEwc-b58WpklUBnSQj3/view?usp=sharing)

[link jika tabel tidak tampil](https://drive.google.com/file/d/1pw8tCZ945rIi0gEwc-b58WpklUBnSQj3/view)

## **2.3	Engines & Middleware**
Game ini akan dibuat dengan menggunakan Unity2D game engine. Game ini menggunakan fitur UI design untuk mempermudah pengerjaan. Untuk fitur save cloud menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.


## **2.4	File Format**
![file format](https://drive.google.com/file/d/1Y-N1f_l80G4SciiKxcCM-YRrkSLPozlB/view)

[link jika file format tidak tampil](https://drive.google.com/file/d/1Y-N1f_l80G4SciiKxcCM-YRrkSLPozlB/view)

## **2.5	Technical Code**
## **2.5.1	Technical specification**
![technical code](https://drive.google.com/file/d/1Ycso4SuUHDOJLJG1fNXbWFNgLaxcILIj/view)

[link jika technical code tidak tampil](https://drive.google.com/file/d/1Ycso4SuUHDOJLJG1fNXbWFNgLaxcILIj/view)

***

 
## **3	Technical Feature**

## **3.1	Auto Collect Gold**
Pada saat game dimulai, game akan melakukan auto collect gold sehingga gold akan bertambah sendiri tiap detik sehingga player akan mendapatkan gold juga tanpa melakukan tap pada koin.

## **3.1.1	Implementation**
Membuat script pada script game manager yang akan selalu mengeksekusi fungsi gold Collect PerSecond setiap detik. Dalam fungsi tersebut berisi menghitung jumlah gold yang didapat lalu ditambahkan pada property total gold dalam script game manager.

## **3.1.2	Selected Implementation**
Fitur auto collect gold menggunakan implementasi 3.1.1 Karena property total gold memiliki access private maka eksekusi gold collectperSecond harus dilakukan di dalam Game Manager.

## **3.2	Unlock Resource**
Pada game terdapat 4 resource, yaitu click, pegawai magang, pegawai tetap, dan manager. Pada resource tersebut dapat di unlock sesuai gold yang dicantumkan.

## **3.2.1	Solution**
Menambahkan kode pada script ResourceController dan Gamemanager untuk menambahkan sistem Unlock ketika Resource di klik pada waktu resource masih ter locked.

## **3.2.2	Selected Implementation**

Fitur unlock resource menggunakan implementasi 3.2.1 karena ditambahnya kode pada script ResourceController dapat menambahkan system unlock sedangkan  ditambahnya kode  pada script GameManager itu untuk memunculkan satu buah resource yang dapat di-unlock secara bertahap.

## **3.3	Upgrade resource**
Setiap resource dapat di upgrade sehingga gold yang di tap akan bertambah lebih banyak.

## **3.3.1	implementation**
Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private, lalu pada setiap button pada resource jika klik tombol upgrade maka dapat dinaikkan 1 level pada permainan.

## **3.3.2	Selected Implementation**
Fitur upgrade resource menggunakan implementasi 3.3.1 karena jika Menggunakan private property,   level tersebut tidak dapat diubah oleh class lain.

## **3.4	Tap to collect gold**
Pemain dapat men-tap ikon koin untuk mendapatkan lebih banyak gold

## **3.4.1	Implementation**
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.

## **3.4.2	Selected Implementation**
Fitur tap to collect gold menggunakan implementasi 3.4.1 karena dengan menggunakan Tap Area maka player tidak juga harus melakukan Tap pada ikon koin saja, tetapi dapat juga melakukan tap untuk mendapatkan gold pada area yang lain. 

## **3.5	Achievement**
Pemain akan mendapatkan achievement jika resource berhasil di unlock.

## **3.5.1	Implementation**
Membuat class singleton untuk membuat satu instance agar dapat menangani achievement pada saat pemain meng-unlock resource baru. 

## **3.5.2	Selected Implementation**
Fitur achievement menggunakan implementasi 3.5.1 


## **3.6	Local Save Game**
Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.

## **3.6.1	Implementation**
Menggunakan perintah PlayerPrefs untuk menyimpan data.

## **3.6.2	Selected Implementation**
Fitur local save game menggunakan implementasi 3.6.1 karena mempermudah dalam pengerjaan.


## **3.7	Cloud Save Game**
Save game lokal  dikirim ke server cloud pada firebase.

## **3.7.1	Implementation**
File save game akan dikirim ke Storage Firebase. Implementasi tersebut memerlukan Firebase Unity SDK.
## **3.7.2	Selected Implementation**

Fitur cloud save game menggunakan implementasi 3.7.1 karena mempermudah implementasinya dan firebase juga support digunakan dalam aplikasi mobile.


***

## **4	Technical Design**
## **4.1	Class Diagram**

![class diagram](https://drive.google.com/file/d/1ZRc_qzTpwS16ESE8n7CkXUgcAiCaa78x/view)

[link jika diagram tidak tampil](https://drive.google.com/file/d/1ZRc_qzTpwS16ESE8n7CkXUgcAiCaa78x/view)


## **4.2	Activity Diagram**

![Activity Diagram](https://drive.google.com/file/d/1L2M54CktDB6pCScqG3Xe8bBRbHyb9Pb4/view)

[link jika diagram tidak tampil](https://drive.google.com/file/d/1L2M54CktDB6pCScqG3Xe8bBRbHyb9Pb4/view)

***


## **5	Administrative Data**
## **5.1	Firebase**

[firebase](https://console.firebase.google.com/u/0/project/dilo---incremental-game-99a3b/storage/dilo---incremental-game-99a3b.appspot.com/files)

***


## **6	Other Notes**
submission Technical design document chapter 9 DILo academy

