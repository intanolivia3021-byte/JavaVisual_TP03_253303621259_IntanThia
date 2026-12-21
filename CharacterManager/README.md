## Identitas Mahasiswa

Nama: Intan Thia Olivia Br Hutabarat
NIM: 253303621259
Kelas: Semester 3 Pagi A
Mata Kuliah: Java Visual (SIH-6406)

# Character Manager — TP3 (Java Visual SIH-6406)
Deskripsi Project

Character Manager merupakan aplikasi berbasis Java yang dibuat untuk memenuhi tugas TP3 mata kuliah Java Visual (SIH-6406). Project ini menerapkan konsep Object-Oriented Programming (OOP), seperti class, object, constructor, encapsulation, dan enum. Project ini juga dikembangkan dengan menambahkan atribut mana, validasi nilai mana, serta method isAlive() untuk mengetahui apakah karakter masih hidup berdasarkan nilai mana.

## Fitur Program

Program Character Manager memiliki beberapa fitur berikut:

Membuat objek karakter menggunakan dua constructor: constructor dengan nama dan tipe (level awal 1), serta constructor dengan nama, level, dan tipe.

Menentukan jenis karakter menggunakan enum CharacterType.

Menggunakan atribut dengan akses private.

Mengakses dan mengubah atribut melalui getter dan setter.

Meningkatkan level karakter menggunakan method setLevel().

Menghitung statistik karakter berdasarkan level sesuai implementasi program.

Menambahkan atribut mana bertipe int yang bersifat private dan dapat diakses melalui getMana().

Mengubah mana melalui setMana(), yang menolak nilai negatif menggunakan IllegalArgumentException.

Memeriksa kondisi karakter melalui method isAlive(), yang bernilai true jika mana lebih dari 0.

Menampilkan informasi karakter menggunakan method toString().

## Teknologi yang Digunakan

Bahasa pemrograman: Java

Java Development Kit: JDK 17

Code editor: Visual Studio Code

Version control: Git

Repository: GitHub

## Screenshot Output Program

Berikut adalah screenshot hasil program Character Manager yang dijalankan melalui terminal.

![alt text](image.png)
![alt text](image-1.png)

Screenshot menampilkan informasi tiga karakter, hasil level up, informasi karakter dengan mana, serta hasil pemanggilan method isAlive().

## Struktur Folder Project

javavisual-tp03-253303621259/
├── README.md
├── screenshot/
│   └── output.png
└── CharacterManager/
    └── src/
        ├── Main.java
        └── com/
            └── unpri/
                └── charactermanager/
                    └── model/
                        ├── Character.java
                        └── CharacterType.java

## Dokumentasi Analisis Desain

Dokumentasi analisis desain dan ekosistem Java dapat diakses melalui Google Docs berikut:

https://docs.google.com/document/d/1Ind54ZV1oFgpNIN0NcqxErw7WG3I-7n4y2Cuwza9s6k/edit?usp=sharing