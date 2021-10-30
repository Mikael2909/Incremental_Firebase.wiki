# Technical Design Document
## Incremental Firebase
> Oleh : Mikael Petrus Saragi

## Content Version History
| Time | Ver | Author | Changes |
|------|-----|--------|---------|
| 12 September 2021 | 1.0 | Mikael | Membuat game Incremental
| 3 Oktober 2021 | 1.1 | Mikael | Menambah fitur build game di android dan membuat penyimpanan lokal
| 3 Oktober 2021 | 1.2 | Mikael | Membuat fitur penyimpanan data pemain berbasis local dan cloud yang bisa diakses secara real time|

# Table Of Content
## 1. Introduction
Incremental Game adalah suatu game di mana player dapat mendapatkan gold tambahan Ketika player melakukan tap pada area yang ditentukan 
### 1.1 Purpose & Objective
Game Incremental ini bertujuan untuk mendapatkan gold tambahan di mana gold tersebut digunakan untuk membuka beberapa resources dan mendapatkan achievement Ketika membuka resource tersebut

### 1.2 Project Scope
Pada game akan dibuat dengan fitur-fitur berikut:

- Membuat fitur Tap to add gold
- Membuat fitur auto collect gold
- Membuat fitur Unlock Resource
- Membuat fitur unlock achievement ketika berhasil unlock resource
- Membuat penyimpanan local dan cloud

## 2. Technical Overview
### 2.1 Target System Requirement
**Platform/Os:** Android
**RAM**      : 512 MB
### 2.2 Tools Used
| Users | Tool | Use| 
|------|-----|--------|
| Programming | Unity Engine | Unity 2018.3.3f1
| Programming  | Android SDK+Open JDK | 1.8.0_512
| Programming | Visual studio| 2019
|Service | Firebase |8.3.0|
### 2.3 Engines & MiddleWare
Game Ini dibuat dengan Menggunakan Unity 2018.3.3f1 dengan menggunakan template 2D dan diimplementasikan menggunakan firebase
### 2.4 File Format
| File Type | Extension | Description | 
|------|-----|--------|
| Assets | .png | Gambar dalam game
| Script |.cs| Source Script dalam game
|Music | .wav , .mp3 | Untuk Sumber Sound dalam game
### 2.5 Technical Code
#### 2.5.1 Technical Specification
|  ||
|------|-----|
| **Platform** | Android
| **Programming Language** | C#
# 3. Technical Feature
## 3.1 Tap To add gold
Pada fitur tap to add gold koin akan bertambah jika player klik pada area yang telah dibuat 
### 3.1.1 Solution 1
mendefinisikan area gambar coin ketika di tap akan mendapatkan koin  
### 3.1.2 Solution 2
Membuat dua area yaitu area tap dan area resource di mana area tap akan lebih luas daripada area resource sehingga dapat meningkatkan pengalaman bermain
### 3.1.3 Selected Implementation
Membuat dua area yaitu area tap dan area resource sehingga player dapat melakukan tap di luar gambar coin sehingga menambah keleluasaan dalam bermain
## 3.2. Auto Collect Gold
Fitur Di mana game dapat melakukan auto collect secara otomatis sepanjang waktu
### 3.2.1 Solution 1
Mendefinisikan teks auto collect yang menambah skor koin seiring waktu
### 3.2.1 Selected Implementation
Membuat teks auto collect yang dapat menambah koin seiring dengan penambahan waktu sehingga tidak menambah kebosanan dalam bermain
## 3.3 Unlock Resource
Fitur di mana ketika jumlah koin mencapai jumlah tertentu maka dia akan melakukan unlock resource baru
### 3.3.1 Solution 1
Melakukan instantiate semua resource lalu menambahkan kondisi ketika gold tidak mencapai jumlah tertentu maka resource berikutnya tidak dapat diklik
### 3.3.2 Solution 2
Melakukan instantiate 1 resource ketika gold mencapai jumlah tertentu lalu dia akan memunculkan resource berikutnya ketika gold mencapai jumlah berikutnya
### 3.3.3 Selected Implementation
Melakukan instantiate sebanyak 1 resource agar dapat memunculkan rasa penasaran player ketika bermain game tersebut
## 3.4 Membuat fitur Unlock Achievement
Membuat sebuah penghargaan ketika player berhasil melakukan unlock resource 
### 3.4.1 Solution 1
Membuat teks achievement lalu melakukan disable object 
### 3.4.2 Solution 2
Membuat panel khusus achievement lalu diisi kondisi kapan achievement tersebut dapat muncul
### 3.4.3 Selected Implementation
Membuat panel khusus achievement lalu melakukan disable dan mengisi kondisi kapan panel achievement tersebut dapat aktif
## 3.5 Melakukan Penyimpanan Local dan Cloud 
Data pemain seperti jumlah gold akan disimpan dalam data local dan cloud(firebase)
### 3.5.1 Solution 1
Load data dari storage local.

Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

Load data dari storage cloud
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka dapat meload scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

### 3.5.2. Selected Implementation
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.
Note: Pemain harus terhubung dengan internet ketika meload scene dari cloud storage yang terdapat pada firebase
penyimpanan cloud yang mungkin yaitu firebase karena termasuk database yang ramah untuk pemula

# 4. Technical Design
## 4.1 Class Diagram
![alt text](https://github.com/Mikael2909/Incremental_Firebase/blob/main/Class%20Diagram.jpg)
## 4.2 Activity Diagram
![alt text](https://github.com/Mikael2909/Incremental_Firebase/blob/main/Activity20Diagram.png)
# 5. Administrative Data
## 5.1 Other
| Item | Value | Note | 
|------|-----|--------|
| Firebase Account | mikaelsaragi29@gmail.com | Akun gmail firebase
|Domain Name | https://console.firebase.google.com/dilo-incrementalgame/storage/dilo-incrementalgame.appspot.com | Domain Akses Storage Firebase
| Username | Mikael | Username Firebase
| Password | 1-9(bohongan)|Password Firebase
# 6. Reusable Codes
## 6.1 Game Manager Module
Modul ini untuk mengatur bagaimana mekanisme dalam game seperti kontrol achevement,menambah gold,mengoleksi koin setiap tap, mengoleksi koin setiap satuan waktu
Modul ini terdiri dari script gameManager.cs
# 6.1.2 How To Use
Hal yang harus dilakukan dalam game ini yaitu membuat tap area di mana ketika player melakukan tap maka koin akan bertambah.Kondisi ini menggunakan fungsi CollectByTap(vector3 tapPosition,Transform Parent) dan Addgold(output) untuk melakukan penambahan koin ketika di tap. Adapun Fungsi CollectByTap(vector3 tapPosition,Transform Parent) untuk menginsiasi text penambahan gold dan fungsi Addgold(output) yaitu untuk menambahkan gold ketika player melakukan tap. 
# 7. Other Notes
Modul ini digunakan untuk menggambarkan game Incremental






