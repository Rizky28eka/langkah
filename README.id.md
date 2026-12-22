<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Langkah: pelacak jalan kaki beranimasi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Langkah adalah antarmuka pelacak jalan kaki. Animasi urutan gambar seorang pejalan diputar di atas cincin progres, dan pengguna menggeser antara halaman beranda, tantangan, dan profil dengan transisi kubus.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi animasi dengan angka contoh, tidak terhubung ke sensor langkah.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi kebugaran memberi penghargaan lewat gerak. Proyek ini mencoba figur berjalan bingkai demi bingkai, cincin progres, dan transisi halaman kubus 3D, dengan Provider yang mencatat halaman aktif.

## Fitur

**Gerak**
- Figur berjalan dari urutan gambar.
- Cincin progres.
- Transisi kubus antara Beranda, Tantangan, dan Profil.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| Manajemen state | Provider |
| Antarmuka | flutter_screenutil, flutter_svg, Google Fonts |
| Animasi | image_sequence_animator |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.0 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/langkah.git
cd langkah
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
