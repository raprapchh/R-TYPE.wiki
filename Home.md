# Welcome to the repo-r-type wiki !

# R-Type: Advanced C++ Game Engine

Welcome to the official documentation of our **R-Type** project.
This project represents a networked implementation of the classic horizontal shooter game, built upon a custom **Entity-Component-System (ECS)** engine written in modern **C++20**.

---

## Documentation Index

Navigate through the project documentation using the links below:

### Getting Started
* **[[Installation and Build]]**: How to compile the project on Linux using CMake and Vcpkg. Includes quick-start scripts and dependencies.

### Architecture & Design
* **[[Software Architecture]]**: Deep dive into our custom Game Engine, the ECS (Entity-Component-System) implementation, and the Server/Client decoupling.
* **[[Network Protocol]]**: Full specification of the UDP binary protocol used for communication (RFC-style documentation).

### For Developers
* **[[Developer Guide]]**: Contribution workflow, coding standards, git conventions, and CI/CD details.

---

## Project Overview

The goal of this project is to create a fully functional, multithreaded game engine capable of handling real-time network interactions.

### Key Technical Features
* **Engine**: Custom ECS (Entity Component System) using `EnTT`.
* **Network**: Asynchronous UDP communication via `Asio`.
* **Graphics**: 2D Rendering Client using `SFML`.
* **Build System**: CMake with `Vcpkg` dependency management.
* **Platform**: Native Linux support (Windows compatible).

### Current Status
* **Core Engine**: Functional ECS.
* **Networking**: Binary UDP protocol implemented.
* **Gameplay**: Basic movement and shooting.
* **Advanced Features**: Interpolation and prediction (In Progress).

---

## Authors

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