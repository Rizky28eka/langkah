<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Langkah: animated walking tracker

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Langkah is a walking tracker interface. An image-sequence animation of a walker plays above progress rings, and the user swipes between home, challenge and profile pages with a cube transition.

**Product form:** a mobile app for Android and iOS. It is an animation study with sample numbers, not connected to step sensors.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Fitness apps reward users with motion. This project tries a frame-by-frame walking figure, progress rings and a 3D cube page transition, with Provider tracking the current page.

## Features

**Motion**
- Walking figure from an image sequence.
- Progress rings.
- Cube transition between Home, Challenge and Profile.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| State management | Provider |
| Interface | flutter_screenutil, flutter_svg, Google Fonts |
| Animation | image_sequence_animator |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.0 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/langkah.git
cd langkah
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
