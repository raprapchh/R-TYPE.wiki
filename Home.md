# R-Type: Advanced C++ Game Engine

Welcome to the official documentation of our **R-Type** project.
This project is a networked game engine built from scratch using a custom **Entity-Component-System (ECS)** architecture and modern **C++20** standards.

[![Windows MSVC Build](https://github.com/raprapchh/repo-r-type/actions/workflows/windows-msvc.yml/badge.svg)](https://github.com/raprapchh/repo-r-type/actions/workflows/windows-msvc.yml)
[![Linux Build](https://github.com/raprapchh/repo-r-type/actions/workflows/linux_build.yml/badge.svg)](https://github.com/raprapchh/repo-r-type/actions/workflows/linux_build.yml)

---

## 📚 Documentation Index

**Getting Started**
* **[[Installation and Build Guide]]**: Compilation instructions for Linux (GCC/Clang) and Windows (MSVC).

**Technical Documentation**
* **[[Developer & Contribution Guide]]**: Workflow, coding standards, and CI/CD pipelines.
* **[[Network Protocol Guide]]**: RFC-style specification of the binary UDP protocol.
* **[[Engine Architecture]]**: Deep dive into the ECS implementation and System logic.

---

## ⚙️ Technical Overview

The primary goal of this project is to implement a multithreaded, real-time game engine capable of handling network replication and latency management.

### Technology Stack
* **Core Language**: C++20 (Concepts, Modules support).
* **Architecture**: Custom **ECS** (Entity Component System) for cache-friendly performance and modularity.
* **Network**: Asynchronous UDP communication via `Asio`.
* **Graphics**: 2D Client rendering using `SFML`.
* **Build System**: CMake + Vcpkg.

### Engine Capabilities
* **Cross-Platform**: Native support for **Linux** and **Windows**.
* **Network Model**: Server-Authoritative with Client-Side Prediction.
* **Modularity**: Systems are decoupled from the core loop, allowing easy extension.

---

## 👥 Authors

**Epitech Paris**

- **Raphaël Chanliongco**
- **Hubert Touraine**
- **Jean-Baptiste Boshra**
- **Gabin Rudigoz**
- **Ylan Cuvier**
- **Swann Grandin**

---
<br>
<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/2d/Epitech.png/320px-Epitech.png" alt="Epitech Logo" width="200">
</p>